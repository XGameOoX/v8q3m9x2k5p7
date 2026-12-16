# Resumen técnico — Capítulo 14: Explotación de vulnerabilidades con NSE

[← Cap. 13](13%20-%20Resumen%20-%20Cap%C3%ADtulo%2013%20-%20Escribiendo%20tus%20propios%20scripts%20NSE.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 14 completo](../14%20-%20Cap%C3%ADtulo%2014%20-%20Explotaci%C3%B3n%20de%20vulnerabilidades%20con%20NSE.md)

---

## 1. Informes estandarizados de vulnerabilidades (`vulns`)

La librería `vulns` unifica la salida de scripts de detección/explotación y registra todas las comprobaciones realizadas.

```lua
local vulns = require 'vulns'

local vuln = {
  title = '<Título>',
  state = vulns.STATE.NOT_VULN,
  IDS = { CVE = 'CVE-XXXX-XXXX', BID = '...' },
  risk_factor = 'High', -- High / Medium / Low
  description = [[Descripción técnica]],
  references = { 'https://...' }
}

local report = vulns.Report:new(SCRIPT_NAME, host, port)
return report:make_output(vuln) -- Devuelve nil si no es vulnerable (salvo vulns.showall)
```

### Campos y estados de `vulns`

| Campo de tabla `vuln` | Uso |
| :--- | :--- |
| `title` / `state` | **Obligatorios.** Título y estado (`vulns.STATE.*`). |
| `IDS` / `references` | Identificadores (`CVE`, `BID`, genera URLs automáticamente) y enlaces adicionales. |
| `risk_factor` / `scores` | Nivel de riesgo y puntuaciones CVSS/CVSSv2. |
| `description` / `dates` | Descripción y fechas (p. ej. `disclosure = {year=..., month=..., day=...}`). |
| `check_results` / `exploit_results` / `extra_info` | Cadenas o tablas con evidencia de comprobación, explotación o PoC. |

| Constante `vulns.STATE` | Etiqueta impresa |
| :--- | :--- |
| `STATE.NOT_VULN` | `NOT VULNERABLE` |
| `STATE.LIKELY_VULN` | `LIKELY VULNERABLE` |
| `STATE.VULN` | `VULNERABLE` |
| `STATE.DoS` | `VULNERABLE (DoS)` |
| `STATE.EXPLOIT` | `VULNERABLE (Exploitable)` |

```bash
# Mostrar también los resultados NOT VULNERABLE de todas las pruebas ejecutadas
# nmap -sV --script vuln --script-args vulns.showall <target>
```

---

## 2. Escritura de scripts de auditoría por fuerza bruta (`brute`, `unpwdb`, `creds`)

Todo script basado en `brute` define una clase `Driver` que el motor instancia por cada intento y guarda los hallazgos en `creds` para que otros scripts puedan reutilizarlos dinámicamente.

```lua
local brute = require 'brute'
local creds = require 'creds'
local http  = require 'http'

Driver = {
  new = function(self, host, port, options)
    local o = { host = host, port = port, options = options }
    setmetatable(o, self); self.__index = self
    return o
  end,
  connect = function(self) return true end,    -- Vacío si la librería (ej. http) gestiona sockets
  disconnect = function(self) return true end,
  login = function(self, username, password)
    local res = http.post(self.host, self.port, self.uri, { no_cache = true }, nil,
      { [self.options.uservar] = username, [self.options.passvar] = password })
    if res.status == 302 then
      local c = creds.Credentials:new(SCRIPT_NAME, self.host, self.port)
      c:add(username, password, creds.State.VALID)
      return true, brute.Account:new(username, password, 'OPEN')
    end
    return false, brute.Error:new('Incorrect password')
  end
}

action = function(host, port)
  local engine = brute.Engine:new(Driver, host, port, { uservar = 'log', passvar = 'pwd' })
  engine:setMaxThreads(thread_num)
  engine.options.script_name = SCRIPT_NAME
  local status, result = engine:start()
  return result
end
```

- `Driver:check()` está obsoleto (*deprecated*); realizar comprobaciones previas en `action`.
- En peticiones HTTP dentro de `brute`, usar siempre `{ no_cache = true }`.
- **Argumentos de ejecución habituales:** `userdb=<file>`, `passdb=<file>`, `brute.firstOnly`, `unpwdb.timelimit=0` (o `60m`).

---

## 3. Rastreo web y detección automatizada de vulnerabilidades (`httpspider`)

Patrón de referencia (`http-phpself-xss.nse`): combinar `httpspider.Crawler` + `url.parse` + `http.get` + `vulns.Report`.

```lua
local httpspider = require 'httpspider'
local crawler = httpspider.Crawler:new(host, port, uri, { scriptname = SCRIPT_NAME })
crawler:set_timeout(10000)

while true do
  local status, r = crawler:crawl()
  if not status then break end
  local parsed = url.parse(tostring(r.url))
  if parsed.path and parsed.path:match('.*%.php') then
    -- Deduplicar URIs ya probadas y lanzar sonda con http.get()
  end
end
-- Informar límites aplicados del crawler en el reporte
vuln.extra_info = stdnse.format_output(true, vulnpages) .. crawler:getLimitations()
```

### Argumentos de configuración de `httpspider`

| Argumento | Efecto |
| :--- | :--- |
| `url` | URL base inicial para el rastreo. |
| `maxpagecount` | Límite máximo de páginas a visitar. |
| `useheadfornonwebfiles` | Usa `HEAD` para binarios (extensiones web definidas en `/nselib/data/http-web-file-extensions.lst`). |
| `noblacklist` | Desactiva lista negra (no recomendado; descarga binarios). |
| `withinhost` / `withindomain` | Restringe el rastreo al mismo *host* o dominio. |

---

## 4. Detección y prototipado de vulnerabilidades SMB (`smb`, `string.pack`/`unpack`)

Patrón de referencia (`smb-vuln-ms17-010.nse`): construir paquetes SMB personalizados sobre una sesión iniciada con la librería `smb`.

### Flujo técnico para MS17-010 (`CVE-2017-0143`)

1. **Conectar al recurso compartido (`IPC$` por defecto):**
   ```lua
   local status, smbstate = smb.start_ex(host, true, true, '\\\\' .. host.ip .. '\\' .. sharename, nil, nil, nil)
   ```
2. **Codificar cabecera `SMB_COM_TRANSACTION` (`opcode 0x25`):**
   ```lua
   local overrides = { parameters_length = 0x10 }
   local smb_header = smb.smb_encode_header(smbstate, 0x25, overrides)
   ```
3. **Empaquetar cuerpo con `string.pack('>I2 ...', ...)`** respetando *endianness* (incluyendo `PeekNamedPipe` `0x2300` y `\PIPE\`).
4. **Enviar y leer respuesta:**
   ```lua
   smb.smb_send(smbstate, smb_header, smb_params, '', overrides)
   local ok, resp_header = smb.smb_read(smbstate)
   local _, smb_cmd, err = string.unpack('<c4 B I4', resp_header)
   ```
5. **Evaluar código NTSTATUS cuando `smb_cmd == 37` (`0x25`):**

| Código `err` | Constante NTSTATUS | Interpretación |
| :--- | :--- | :--- |
| `0xc0000205` | `STATUS_INSUFF_SERVER_RESOURCES` | **Vulnerable** (sin parche MS17-010) |
| `0xc0000022` | `STATUS_ACCESS_DENIED` | Probablemente parcheado |
| `0xc0000008` | `STATUS_INVALID_HANDLE` | Probablemente parcheado |

> [!important] Alcance SMBv1
> La mayoría de scripts SMB de Nmap dependen de **SMBv1**. Deshabilitar SMBv1 mitiga gran parte de los scripts clásicos y reduce la superficie expuesta.

---

[← Cap. 13](13%20-%20Resumen%20-%20Cap%C3%ADtulo%2013%20-%20Escribiendo%20tus%20propios%20scripts%20NSE.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 14 completo](../14%20-%20Cap%C3%ADtulo%2014%20-%20Explotaci%C3%B3n%20de%20vulnerabilidades%20con%20NSE.md)
