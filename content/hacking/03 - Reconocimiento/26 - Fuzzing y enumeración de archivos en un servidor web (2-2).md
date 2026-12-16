---
title: "Fuzzing y enumeración de archivos en un servidor web (2/2)"
source_video: "26 - Fuzzing y enumeración de archivos en un servidor web (2-2).mp4"
duration: "00:26:17"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - reconocimiento
  - fuzzing
  - wfuzz
  - ffuf
  - burpsuite
  - hack4u
---

# Fuzzing y enumeración de archivos en un servidor web (2/2)

Esta segunda parte profundiza en **wfuzz**: filtros por líneas, palabras y caracteres, y los payloads de tipo **file**, **list** y **range**. También presenta **ffuf**, un *fuzzer* en Go muy rápido; la enumeración pasiva de URLs con **phonebook.cz**; y **Burp Suite** como proxy para registrar todas las rutas y peticiones que genera la navegación.

## Objetivos de aprendizaje

- Filtrar las respuestas de wfuzz por código, líneas, palabras y caracteres (`--sc/--hc`, `--sl/--hl`, `--sw/--hw`, `--sh/--hh`).
- Usar los payloads `-z file`, `-z list` y `-z range`, y combinar varios con `FUZZ`, `FUZ2Z`…
- Enumerar identificadores numéricos (por ejemplo, IDs de producto).
- Usar ffuf con `-mc` y `-v`.
- Configurar Burp Suite + FoxyProxy e instalar el certificado de Burp.

## Un 301 que no lleva a nada (⏱️ 00:00:06)

La ruta `/connect` aparecía como 301, pero el destino no carga. Por eso deja de aparecer al poner `FUZZ/`.

## Filtros de wfuzz (⏱️ 00:00:39)

Cada respuesta muestra **código**, **líneas (L)**, **palabras (W)** y **caracteres (Ch)**. Todos son filtrables:

| Campo | Mostrar | Ocultar |
|---|---|---|
| Código de estado | `--sc` | `--hc` |
| Líneas | `--sl` | `--hl` |
| Palabras | `--sw` | `--hw` |
| Caracteres | `--sh` | `--hh` |

```bash
# Solo respuestas con 216 líneas (en el vídeo, únicamente /tw)
wfuzz -c -t 200 --sl=216 -w /usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt https://miwifi.com/FUZZ
```

> [!note]
> Para los caracteres se usa **`h`** (`--hh`/`--sh`) porque `--hc` ya significa *hide code* (⏱️ 00:02:20).

## Tipos de payload (⏱️ 00:02:30)

### `-z file`: diccionario

Equivale a `-w`:

```bash
wfuzz -c -t 200 --hc=404,403 -z file,/usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt https://miwifi.com/FUZZ
```

Con una extensión fija (⏱️ 00:03:28):

```bash
wfuzz -c -t 200 --hc=404,403 -w <diccionario> https://miwifi.com/FUZZ.html
```

Aparecen `hr.html`, `wap.html` (un catálogo de routers)…

### `-z list`: lista de valores (⏱️ 00:04:30)

Valores separados por guiones. Cada payload adicional se referencia con **`FUZ2Z`**, **`FUZ3Z`**…:

```bash
wfuzz -c -t 200 --hc=404,403 -w <diccionario> -z list,html-txt-php https://miwifi.com/FUZZ.FUZ2Z
```

Para cada palabra del diccionario prueba las tres extensiones, y la salida indica qué combinación existe, como `index - html` o `jobs - html` (⏱️ 00:05:19).

### `-z range`: rangos numéricos (⏱️ 00:06:10)

`mi.com` (`*.mi.com` está en el scope) tiene URLs con `product_id=15032`. Algunos IDs existen y otros devuelven "el producto no existe o no está a la venta" (⏱️ 00:06:32 – 00:07:31):

```bash
wfuzz -c -t 200 -z range,1-20000 "https://<url>?product_id=FUZZ"
```

Todas las respuestas inexistentes tienen **6515 palabras**, así que se ocultan (⏱️ 00:08:23):

```bash
wfuzz -c -t 200 -z range,1-20000 --hw=6515 "https://<url>?product_id=FUZZ"
```

Aparecen IDs válidos como 701, 1281, 1314 o 2582, que corresponden a productos reales. No es una vulnerabilidad, pero muestra cómo **enumerar identificadores**.

> [!tip]
> En parámetros como `product_id` también se probarían inyecciones SQL (por ejemplo, una comilla para provocar un error). Se verá en la parte de hacking web (⏱️ 00:06:32).

## ffuf (⏱️ 00:10:18)

*Fuzzer* escrito en **Go**: muy rápido y con muchos parámetros de filtrado.

```bash
cd /opt
git clone https://github.com/ffuf/ffuf
cd ffuf
go build -ldflags "-s -w" .
upx ffuf
```

```bash
ffuf -c -t 200 -w /usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt -u https://miwifi.com/FUZZ/ -mc 200
```

| Parámetro | Función |
|---|---|
| `-u` | URL, con la palabra `FUZZ`. |
| `-w` | Diccionario. |
| `-t` | Hilos. |
| `-c` | Colores. |
| `-v` | *Verbose*: muestra a dónde lleva cada redirección (⏱️ 00:13:02). |
| `-mc 200` | *Match code*: solo muestra los 200. |

Unas 10 000 rutas en 18 segundos (⏱️ 00:13:55).

> [!note]
> El instructor usa sobre todo **wfuzz** en las máquinas, y **gobuster** o **ffuf** cuando la web responde lenta o está congestionada (⏱️ 00:14:18).

## Enumeración pasiva de URLs: phonebook.cz (⏱️ 00:14:43)

Pestaña **URLs** → `miwifi.com` → *Submit*. Aparecen rutas y subdominios indexados, entre ellos muchos **`/cgi-bin/`**.

> [!important]
> Un `/cgi-bin/` con scripts `.cgi` o `.sh` podría ser vulnerable a **Shellshock**. Se verá más adelante (⏱️ 00:15:11 – 00:15:26).

## Burp Suite como proxy (⏱️ 00:15:54)

Burp Suite se coloca **en medio** (proxy) entre el navegador y el servidor. Permite ver, manipular y registrar todas las peticiones.

### Arranque (⏱️ 00:16:09)

Como usuario no privilegiado, independizando el proceso de la terminal:

```bash
burpsuite &>/dev/null & disown
```

*Next* → *Start Burp*. En **Proxy**, desactiva *Intercept* para que no se detengan las peticiones. Por defecto escucha en **`127.0.0.1:8080`** (⏱️ 00:17:35 – 00:18:01).

### FoxyProxy (⏱️ 00:18:01)

1. Instala la extensión **FoxyProxy** en Firefox o LibreWolf.
2. *Options* → *Add*: tipo **HTTP**, IP `127.0.0.1`, puerto **`8080`**, nombre "Burpsuite" y color naranja (⏱️ 00:19:05).
3. Selecciona el perfil "Burpsuite" para que el tráfico pase por Burp.

### Certificado de Burp para HTTPS (⏱️ 00:20:00)

Al navegar por HTTPS aparece "Software is preventing … from safely connecting".

1. Con el proxy activo, abre `http://burp` → **CA Certificate** → guarda `cacert.der`.
2. Navegador: *Settings* → busca "Certificates" → **View Certificates** → *Import* → `cacert.der`.
3. Marca **Trust this CA to identify websites** → OK (⏱️ 00:20:30 – 00:20:58).

> [!tip]
> **Open Browser** (en la pestaña Proxy) abre un Chromium integrado que ya pasa por Burp. No hace falta instalar el certificado (⏱️ 00:21:25).

### Qué aporta (⏱️ 00:21:52)

- **Intercept**: detiene cada petición para verla o modificarla. Por ejemplo, un `GET /` a `miwifi.com` o llamadas a `api.miwifi.com` (`/upgrade/log/latest`) (⏱️ 00:22:21).
- **HTTP history**: historial de todas las peticiones (⏱️ 00:22:46).
- **Target → Site map**: árbol de dominios y rutas descubiertos al navegar, incluidas las peticiones invisibles que hace la web por detrás (⏱️ 00:23:11 – 00:25:09).

> [!important]
> Navega por toda la web con Burp activo: aparecerán dominios relacionados (como `dev.mi.com`, dentro de `*.mi.com`) y rutas que no verías como usuario.

## Práctica Guiada (Manos a la Obra)

> [!warning]
> Solo contra objetivos del scope o laboratorios propios.

1. Lanza wfuzz y localiza una respuesta "por defecto". Ocúltala por palabras o caracteres:
   ```bash
   wfuzz -c -t 50 --hc=404 --hw=<palabras> -w <diccionario> http://<objetivo>/FUZZ
   ```
2. Combina diccionario y extensiones:
   ```bash
   wfuzz -c -t 50 --hc=404 -w <diccionario> -z list,html-php-txt http://<objetivo>/FUZZ.FUZ2Z
   ```
3. Enumera un parámetro numérico de tu laboratorio:
   ```bash
   wfuzz -c -z range,1-1000 --hw=<palabras> "http://<objetivo>/item.php?id=FUZZ"
   ```
4. Compila ffuf y repite el escaneo de directorios con `-mc 200`.
5. Configura Burp Suite + FoxyProxy, instala el certificado, navega por tu laboratorio y revisa el *Site map*.

- [ ] Filtros `--hw`/`--hh`/`--hl` usados.
- [ ] Payloads `list` y `range` probados.
- [ ] ffuf funcionando.
- [ ] Burp Suite registrando el tráfico HTTPS.

## Preguntas de Repaso

> [!question]- ¿Por qué el filtro de caracteres de wfuzz es `--hh` y no `--hc`?
> Porque `--hc` ya significa *hide code* (código de estado). Para los caracteres se usa la letra `h`.

> [!question]- ¿Cómo se usan dos payloads a la vez en wfuzz?
> Se define cada uno (`-w`, `-z list,…`) y se referencian con `FUZZ`, `FUZ2Z`, `FUZ3Z`…

> [!question]- ¿Cómo se enumeran identificadores con wfuzz?
> Con `-z range,1-20000` en el parámetro (`?id=FUZZ`), ocultando el tamaño de la respuesta de los IDs inexistentes (por ejemplo, `--hw`).

> [!question]- ¿Qué ventaja tiene ffuf?
> Está escrito en Go y es muy rápido. Además tiene muchos filtros (`-mc`, etc.) y modo *verbose* para ver las redirecciones.

> [!question]- ¿Por qué hay que instalar el certificado de Burp Suite?
> Porque Burp intercepta el HTTPS con su propia CA. Si el navegador no confía en ella, muestra errores de conexión segura.

> [!question]- ¿Qué muestra el *Site map* de Burp?
> Todos los dominios, rutas y peticiones registrados durante la navegación, incluidas las llamadas a la API que el usuario no ve.
