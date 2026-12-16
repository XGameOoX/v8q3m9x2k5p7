# Resumen técnico — Capítulo 12: Generación de informes de escaneo

[← Cap. 11](11%20-%20Resumen%20-%20Cap%C3%ADtulo%2011%20-%20Optimizaci%C3%B3n%20de%20escaneos.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 12 completo](../12%20-%20Cap%C3%ADtulo%2012%20-%20Generaci%C3%B3n%20de%20informes%20de%20escaneo.md) | [Cap. 13 →](13%20-%20Resumen%20-%20Cap%C3%ADtulo%2013%20-%20Escribiendo%20tus%20propios%20scripts%20NSE.md)

## 1. Formatos de salida nativos de Nmap

Nmap soporta salida **normal**, **XML** y ***grepable*** (además del modo *script kiddie*). Las opciones de salida se pueden combinar en un mismo comando y no alteran la técnica de escaneo.

| Flag | Formato | Uso principal | Soporte NSE | Salida a `stdout` |
| --- | --- | --- | --- | --- |
| `-oN <archivo>` | Normal (predeterminado en pantalla) | Lectura humana; omite advertencias en tiempo de ejecución y comenta marcas de tiempo | Sí | — |
| `-oX <archivo>` | XML | *Parsing* programático, integración con terceros y transformación XSL | Sí (incluye salida estructurada desde Nmap 6) | `-oX -` |
| `-oG <archivo>` | *Grepable* (obsoleto / *deprecated*) | Filtrado rápido con herramientas Unix estándar | **No** | `-oG -` |
| `-v` / `-v<n>` | Verbosidad | Incrementa el detalle incluido en la salida (p. ej. `-vv` o `-v2`) | Aplica | — |
| `-d` / `-d<n>` | Depuración | Añade información de depuración (p. ej. `-dd` o `-d2`) | Aplica | — |

```bash
# Combinación de formatos y niveles de detalle
nmap -oN normal-output.txt -oX xml-output.xml scanme.nmap.org
nmap -vv -oN nmapscan.txt scanme.nmap.org
nmap -d2 -oN nmapscan-debug.txt scanme.nmap.org

# Salida XML o grepable directamente a stdout
nmap -oX - scanme.nmap.org
nmap -oG - scanme.nmap.org
```

### 1.1 Salida XML y hojas de estilo XSL

El formato XML almacena estados de *hosts* y puertos, marcas de tiempo de servicios, comandos ejecutados, salida de NSE, estadísticas de ejecución e información de depuración. Por defecto referencia la hoja de estilo local `nmap.xsl`.

| Flag | Función |
| --- | --- |
| `--stylesheet <ruta_o_url>` | Especifica una hoja de estilo XSL alternativa en la cabecera del XML |
| `--webxml` | Referencia la hoja de estilo XSL en línea oficial de Nmap |
| `--no-stylesheet` | Omite la referencia XSL del archivo XML para reducir tamaño |

```bash
nmap -oX results.xml --stylesheet /usr/local/share/nmap/nmap.xsl scanme.nmap.org
nmap -oX results.xml --webxml scanme.nmap.org
nmap -oX results.xml --no-stylesheet scanme.nmap.org
```

- **Salida estructurada NSE en XML**: introducida en Nmap 6; los scripts compatibles generan nodos `<elem>` y `<table>` anidados dentro de `<script id="..." output="...">` además del texto plano. No todos los scripts NSE implementan aún esta salida.

> [!warning] Restricciones SOP en navegadores
> Los navegadores modernos bloquean hojas de estilo XSL remotas debido a la **Same Origin Policy (SOP)**. Para visualizar informes XML directamente, coloca `nmap.xsl` en la misma carpeta o transforma el XML a HTML con `xsltproc`.

### 1.2 Estructura del formato *grepable* (`-oG`)

Cada *host* se escribe en una línea con pares `<campo>:<valor>` separados por tabuladores (`\t`). Existen 8 campos posibles según los flags empleados:

| Campo | Condición / Contenido |
| --- | --- |
| `Host` | Siempre presente; IP y nombre DNS inverso si existe |
| `Status` | Valores posibles: `up`, `down`, `unknown` |
| `Ports` | Entradas separadas por `, `; cada entrada tiene 7 subcampos separados por `/` |
| `Protocols` | Solo con escaneo de protocolo IP (`-sO`) |
| `Ignored` | Cantidad de estados de puerto ignorados |
| `OS` | Solo con detección de SO (`-O`) |
| `Seq index` | Índice de secuencia; solo con `-O` |
| `IP ID seq` | Secuencia de IP ID; solo con `-O` |

> [!important] Limitación de `-oG`
> El formato *grepable* está obsoleto y **no guarda ninguna salida de scripts NSE**. Si necesitas ambos, combínalo con XML: `nmap -oX results-with-nse.xml -oG results.grep <target>`.

## 2. Informes de vulnerabilidades con la librería `vuln` de NSE

La categoría `vuln` agrupa scripts NSE de detección de vulnerabilidades cuya salida unifica la librería `vuln`.

- **Campos reportados**: nombre, descripción, estado (`LIKELY VULNERABLE`, `NOT VULNERABLE`, etc.), identificadores **CVE** y **OSVDB**, fecha de divulgación, factor de riesgo, resultados de explotación, puntuaciones CVSS y enlaces de referencia.
- **Comportamiento por defecto**: solo se muestran los resultados cuando se confirma una vulnerabilidad; los *hosts* no vulnerables se omiten silenciosamente.
- **Mostrar todas las comprobaciones**: el argumento `vulns.showall` fuerza a reportar también los resultados `NOT VULNERABLE`.

```bash
# Reportar únicamente vulnerabilidades detectadas
nmap -sV --script vuln <target>

# Reportar todas las comprobaciones (incluyendo NOT VULNERABLE)
nmap -sV --script vuln --script-args vulns.showall <target>
```

## 3. Transformación de XML a HTML, PDF y PNG

### 3.1 HTML con `xsltproc`

`xsltproc` aplica la hoja de estilo XSL referenciada dentro del archivo XML (por defecto `nmap.xsl`, que debe existir y ser legible en la ruta indicada). En Windows, una alternativa multiplataforma basada en Java es **Saxon**.

```bash
# 1. Generar XML
nmap -A -oX results.xml scanme.nmap.org

# 2. Convertir a HTML/CSS
xsltproc results.xml -o results.html
```

### 3.2 PDF y PNG con Apache `fop`

**Apache FOP** (*Format Object Printer*) convierte XML a PDF u otros formatos gráficos mediante **XSL-FO**, usando la hoja de estilo `nmap-fo.xsl` incluida con Nmap.

```bash
# 1. Generar XML
nmap -oX scanme.xml scanme.nmap.org

# 2. Convertir a PDF
fop -xml scanme.xml -xsl nmap-fo.xsl -pdf report.pdf

# 3. Convertir a imagen PNG con la misma hoja de estilo
fop -xml scanme.xml -xsl nmap-fo.xsl -png report.png
```

## 4. Gráficos de topología de red con Zenmap

La pestaña **Topology** de Zenmap (basada en **RadialNet**) representa *hosts* como nodos y rutas de red como aristas.

```bash
nmap -sV --traceroute scanme.nmap.org
```

- **`--traceroute`**: recopila la información de saltos necesaria para construir las conexiones del grafo.
- **Codificación visual**: el color y tamaño de los nodos reflejan el estado del *host* y sus puertos; iconos específicos distinguen *routers*, *firewalls* y puntos de acceso.
- **Controles y acumulación**: permite agrupar, resaltar, animar y reubicar nodos; nuevos escaneos en Zenmap se incorporan automáticamente al grafo activo.
- **Exportación**: mediante **Save Graphic** en formatos de imagen, **PDF**, **SVG** o **PostScript**.

## 5. Almacenamiento en bases de datos SQL con PBNJ

Nmap no escribe de forma nativa en bases de datos SQL. **PBNJ** ejecuta escaneos de Nmap y almacena los resultados en **SQLite** (por defecto) o **MySQL**.

```bash
# Instalación en sistemas basados en Debian
cpan -i Shell
apt-get install pbnj

# Escaneo con argumentos de Nmap (-a)
scanpbnj -a "-F" 0xdeadbeefcafe.com
```

- **Archivos por defecto**: base de datos SQLite `data.dbl` en el directorio actual y configuración en `$HOME/.pbnj-2.0/config.yaml` (donde se cambia el *driver* y credenciales para usar MySQL).
- **Esquema SQLite de PBNJ**:
  - `machines(mid, ip, host, localh, os, machine_created, created_on)`
  - `services(mid, service, state, port, protocol, version, banner, machine_updated, updated_on)`

### Consultas y exportación CSV con `outputpbnj`

```bash
outputpbnj --list               # Listar consultas disponibles
outputpbnj -q machines          # Listar máquinas registradas
outputpbnj -q services          # Listar inventario de servicios
outputpbnj -t csv -q machines   # Exportar consulta en formato CSV
```

> [!warning] Mantenimiento y corrección de `outputpbnj`
> PBNJ ya no se mantiene activamente y no reconoce funciones recientes de Nmap (como OS CPE). Si `outputpbnj -v` devuelve `Error in option spec: "test|=s" Error in option spec: "debug|=s"`, haz copia de seguridad de `/usr/local/bin/outputpbnj` y reemplaza `'test|=s', 'debug|=s'` por `'test=s', 'debug=s'`.

## 6. Exportación de resultados NSE a Elasticsearch con `xmlstarlet`

`xmlstarlet` permite consultar y transformar el árbol XML de Nmap mediante expresiones **XPath** para generar JSON o extraer campos puntuales.

```bash
# Instalación en Debian
apt-get install xmlstarlet

# 1. Generar XML con scripts NSE por defecto
nmap -sC -oX scanme.xml scanme.nmap.org

# 2. Extraer salida NSE en formato JSON
xmlstarlet sel -t -m "//host/ports/port/script" \
  -o "{ip:'" -v "ancestor::host/address[@addrtype='ipv4']/@addr" \
  -o "', proto:'" -v "../@protocol" \
  -o "', port:" -v "../@portid" \
  -o ", service:'" -v "../service/@name" \
  -o "', script:'" -v "@id" \
  -o "', script-output:'" -v "@output" -o "'}" -n scanme.xml > test-data.json

# 3. Insertar en Elasticsearch vía HTTP POST
curl -s -XPOST <elasticsearch_url>/<index>/<type> -d @test-data.json -v
```

### Filtros XPath rápidos con `xmlstarlet`

```bash
# Listar IPs con al menos un puerto abierto
xmlstarlet sel -t -m "//host[ports/port/state/@state='open']" \
  -v "address[@addrtype='ipv4']/@addr" -n scanme.xml

# Listar IPs con el puerto TCP 443 abierto
xmlstarlet sel -t -m "//host[ports/port[@protocol='tcp' and @portid='443']/state/@state='open']" \
  -v "address[@addrtype='ipv4']/@addr" -n scanme.xml
```

## 7. Visualización de escaneos masivos con IVRE

**IVRE** es un *framework* de reconocimiento de red orientado a grandes volúmenes de datos que integra Nmap (vía XML), ZGrab2, ZDNS, MASSCAN, Zeek, Argus y nfdump, con interfaz web (puerto `80` por defecto).

### 7.1 Despliegue con Docker y Vagrant

```bash
# Descargar imágenes de los componentes
for img in agent base client db web ; do
  docker pull "ivre/$img"
done

# Preparar directorios compartidos y Vagrantfile (ej. desde /usr/share/ivre/docker)
mkdir -m 1777 var_{lib,log}_mongodb ivre-share
cp /usr/share/ivre/docker/Vagrantfile .

# Levantar contenedores (ivredb, ivreweb, ivreclient)
vagrant up --no-parallel
```

### 7.2 Inicialización, importación y escaneo

| Comando IVRE | Función |
| --- | --- |
| `ivre ipinfo --init` / `scancli --init` / `view --init` / `flowcli --init` / `runscansagentdb --init` | Inicializa las colecciones de la base de datos (primera ejecución) |
| `ivre ipdata --download` | Descarga datos auxiliares de IP |
| `ivre scan2db -c <CATEGORIA> -s <ORIGEN> -r <DIR>` | Importa archivos XML de Nmap etiquetados por categoría (`-c`, admite varias) y origen (`-s`) |
| `ivre db2view nmap` | Crea/actualiza la vista de resultados de Nmap para la interfaz web |
| `ivre runscans --routable --limit <N>` | Lanza escaneos directos contra `<N>` direcciones IP enrutables aleatorias |

```bash
# 1. Copiar archivos XML de Nmap al volumen compartido
cp scans*.xml /path/to/ivre-share/

# 2. Acceder al contenedor cliente
docker attach ivreclient

# 3. Inicializar BD (solo la primera vez)
yes | ivre ipinfo --init
yes | ivre scancli --init
yes | ivre view --init
yes | ivre flowcli --init
yes | ivre runscansagentdb --init
ivre ipdata --download

# 4. Importar resultados XML y generar vista web
ivre scan2db -c CAMPAIGN-1 -s Test -r ivre-share/
ivre db2view nmap

# Escaneo masivo opcional desde IVRE
ivre runscans --routable --limit 1000
```

- La interfaz web ofrece filtros integrados (sistemas operativos, protocolos, errores de autenticación) y generación de gráficos de línea de tiempo, puertos/IPs y espacio de direcciones.

---

[← Cap. 11](11%20-%20Resumen%20-%20Cap%C3%ADtulo%2011%20-%20Optimizaci%C3%B3n%20de%20escaneos.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 12 completo](../12%20-%20Cap%C3%ADtulo%2012%20-%20Generaci%C3%B3n%20de%20informes%20de%20escaneo.md) | [Cap. 13 →](13%20-%20Resumen%20-%20Cap%C3%ADtulo%2013%20-%20Escribiendo%20tus%20propios%20scripts%20NSE.md)
