# Resumen técnico — Capítulo 13: Escribiendo tus propios scripts NSE

[← Cap. 12](12%20-%20Resumen%20-%20Cap%C3%ADtulo%2012%20-%20Generaci%C3%B3n%20de%20informes%20de%20escaneo.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 13 completo](../13%20-%20Cap%C3%ADtulo%2013%20-%20Escribiendo%20tus%20propios%20scripts%20NSE.md) | [Cap. 14 →](14%20-%20Resumen%20-%20Cap%C3%ADtulo%2014%20-%20Explotaci%C3%B3n%20de%20vulnerabilidades%20con%20NSE.md)

---

## 1. Arquitectura de un script NSE (Lua 5.3)

Todo script NSE se ejecuta sobre **Lua 5.3** y recibe las tablas `host` y `port` con los datos recopilados en fases previas de Nmap.

### Estructura mínima y argumentos de `action(host, port)`

```lua
description = [[Descripción del script]]
author = "Nombre"
license = "Same as Nmap--See http://nmap.org/book/man-legal.html"
categories = { "safe", "discovery" }

local shortport = require "shortport"
local stdnse = require "stdnse"

portrule = shortport.portnumber(49152, "tcp")

action = function(host, port)
  local arg = stdnse.get_script_args(SCRIPT_NAME .. ".arg") or "default"
  stdnse.debug(1, "Mensaje de depuración nivel 1")
  return "Resultado"
end
```

| Tabla | Campos principales | Notas |
| :--- | :--- | :--- |
| `host` | `host.ip`, `host.name` (rDNS), `host.os` | `host.os` requiere `-O`. |
| `port` | `port.number`, `port.protocol`, `port.service`, `port.version`, `port.state` | `port.version` requiere `-sV`. |

---

## 2. Peticiones HTTP, detección de 404 falsos y *pipelining* (`http`)

### Métodos y tabla de respuesta

- Métodos: `http.get()`, `http.head()`, `http.post()`, `http.generic_request()`.
- Campos devueltos: `status`, `status-line`, `body`, `cookies`, `header["<nombre>"]` (asociativa), `rawheader` (arreglo ordenado), `location` (redirecciones).

### Evitar falsos positivos de HTTP 200 y personalizar *User-Agent*

```lua
-- Identificar comportamiento 404 real del servidor
local status_404, req_404, page_404 = http.identify_404(host, port)
if status_404 and http.page_exists(data, req_404, page_404, uri, true) then
  stdnse.debug(1, "Page exists: %s", uri)
end

-- User-Agent programático (alternativa a --script-args http.useragent="...")
local options = { header = { ["User-Agent"] = "Mozilla/9.1 (...)" } }
local req = http.get(host, port, uri, options)
```

### *HTTP Pipelining* (por defecto hasta 40 peticiones encadenadas; ajustable con `http.pipeline=N`)

```lua
local reqs = nil
reqs = http.pipeline_add("/Trace.axd", nil, reqs)
reqs = http.pipeline_add("/Web.config.old", nil, reqs)
local results = http.pipeline(host, port, reqs)
for i, res in pairs(results) do
  stdnse.debug(1, "Req #%d -> %d", i, res.status)
end
```

---

## 3. Sockets NSE (Nsock) y *raw packets* (`nmap`, `packet`)

### Socket UDP / TCP estándar

```lua
local payload_path = nmap.fetchfile(PAYLOAD_LOCATION)
local fh = io.open(payload_path, "rb")
local payload = fh:read("*a"); fh:close()

local socket = nmap.new_socket("udp")
socket:set_timeout(3000)
if socket:connect(host.ip, 43690, "udp") and socket:send(payload) then
  local ok, data = socket:receive()
  socket:close()
  if ok then return data:gsub("%z", "|") end
end
```

- Regla típica para puertos UDP: `shortport.portnumber(43690, "udp", {"open", "open|filtered", "filtered"})`.

### Captura y envío de *raw packets*

| Operación | API NSE | Uso |
| :--- | :--- | :--- |
| **Lectura (`libpcap`)** | `pcap_open()`, `pcap_receive()`, `pcap_close()` | Capturar paquetes sin procesar (ej. `sniffer-detect`, `firewalk`, `ipidseq`). |
| **Envío (`dnet`)** | `nmap.new_dnet()` → `ip_open()`/`ethernet_open()` → `ip_send()`/`ethernet_send()` → `ip_close()` | Construir y enviar paquetes en capa IP o Ethernet junto con la librería `packet` (`packet.Packet:new(...)`). |

---

## 4. Concurrencia: hilos NSE, *mutexes* y variables de condición

Cada script corre en una *coroutine* Lua que cede control (*yield*) automáticamente en E/S de red. Para paralelismo explícito dentro de un script:

```lua
local co = stdnse.new_thread(worker_fn, arg1, arg2) -- Devuelve coroutine base y función de estado
local mutex = nmap.mutex(shared_obj)
local condvar = nmap.condvar(shared_obj)
```

- Los valores de retorno del hilo trabajador se ignoran; devolver resultados al hilo principal vía *upvalues*, tablas compartidas o argumentos. `stdnse.base()` devuelve la *coroutine* base del script.

| Primitiva | Operaciones | Comportamiento |
| :--- | :--- | :--- |
| `nmap.mutex(obj)` | `lock`, `trylock`, `done`, `running` | `lock` bloquea/cede hasta liberar; `trylock` no bloquea (devuelve `false` si ocupado); `done` libera; `running` solo depuración. |
| `nmap.condvar(obj)` | `wait`, `signal`, `broadcast` | `wait` encola el hilo; `signal` despierta uno; `broadcast` despierta todos. |

---

## 5. Librerías NSE de seguridad (`vulns`, `brute`, `httpspider`, `smb`)

Este capítulo introduce también las cuatro librerías clave de evaluación y explotación (desarrolladas en detalle en el [Capítulo 14](14%20-%20Resumen%20-%20Cap%C3%ADtulo%2014%20-%20Explotaci%C3%B3n%20de%20vulnerabilidades%20con%20NSE.md)):

| Librería | Patrón esencial |
| :--- | :--- |
| `vulns` | Tabla `vuln` (`title`, `state = vulns.STATE.*`, `IDS`, `references`) + `vulns.Report:new(...):make_output(vuln)`; `--script-args vulns.showall`. |
| `brute` + `creds` | Clase `Driver` (`new`, `connect`, `login`, `disconnect`) + `brute.Engine:new(...)` + `creds.Credentials:new(...):add(...)`. |
| `httpspider` | `httpspider.Crawler:new(...)` + bucle `crawler:crawl()` + `crawler:getLimitations()`. |
| `smb` | `smb.start_ex()` + `smb.smb_encode_header()` + `string.pack()` + `smb.smb_send()` / `smb.smb_read()` + `string.unpack()`. |

---

## 6. Creación de bibliotecas NSE en Lua y en C/C++

### Biblioteca en Lua (`/nselib/<nombre>.lua`)

```lua
local stdnse = require "stdnse"
_ENV = stdnse.module("mylibrary", stdnse.seeall)

function hello_world()
  return "Hello World!"
end

return _ENV
```

- Uso desde scripts: `local mylibrary = require "mylibrary"`.
- Incluir `strict.lua` para detectar accesos o escrituras accidentales a variables globales no declaradas.

### Biblioteca en C/C++ (API C de Lua)

Recomendada solo por rendimiento extremo o integración de librerías nativas (como PCRE, BIT u OpenSSL).

1. Crear `nse_<nombre>.cc` y `nse_<nombre>.h` (prefijo obligatorio `nse_`) implementando funciones `Lua_CFunction`, la tabla `luaL_Reg` y `LUALIB_API int luaopen_<nombre>(lua_State *L)` con `luaL_newlib`.
2. Registrar `#include <nse_<nombre>.h>` y añadir `{LIBNAME, luaopen_<nombre>}` en `set_nmap_libraries()` dentro de `nse_main.cc`.
3. Añadir `.cc`, `.h` y `.o` a `NSE_SRC`, `NSE_HDRS` y `NSE_OBJS` en `Makefile.in` y recompilar Nmap.

---

## 7. Estándares de código y envío de contribuciones

Directrices de `Nmap/Code_Standards` para scripts NSE:
- Documentar con etiquetas **NSEDoc**.
- Indentar con **2 espacios** (sin tabulaciones).
- Declarar todas las variables y funciones como **`local`**.
- Soportar **salida estructurada**.
- Especificar siempre ***endianness* explícita** (`>` o `<`) en cadenas de formato (`string.pack`/`unpack`).

**Validación y envío:** ejecutar `nmap-check.sh` sobre el script, corregir advertencias y abrir *Pull Request* en `https://github.com/nmap/nmap/pulls` (opcionalmente notificando a la lista `nmap-dev`).

---

[← Cap. 12](12%20-%20Resumen%20-%20Cap%C3%ADtulo%2012%20-%20Generaci%C3%B3n%20de%20informes%20de%20escaneo.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 13 completo](../13%20-%20Cap%C3%ADtulo%2013%20-%20Escribiendo%20tus%20propios%20scripts%20NSE.md) | [Cap. 14 →](14%20-%20Resumen%20-%20Cap%C3%ADtulo%2014%20-%20Explotaci%C3%B3n%20de%20vulnerabilidades%20con%20NSE.md)
