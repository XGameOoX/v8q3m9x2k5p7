# Resumen técnico — Capítulo 4: Tareas de reconocimiento

[← Cap. 3](03%20-%20Resumen%20-%20Cap%C3%ADtulo%203%20-%20Escaneo%20de%20redes.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 4 completo](../04%20-%20Cap%C3%ADtulo%204%20-%20Tareas%20de%20reconocimiento.md) | [Cap. 5 →](05%20-%20Resumen%20-%20Cap%C3%ADtulo%205%20-%20Escaneo%20de%20servidores%20web.md)

## 1. Geolocalización de direcciones IP

Nmap permite geolocalizar IPs remotas mediante scripts NSE (`ip-geolocation-*`) y representar los marcadores en mapas (`ip-geolocation-map-*`).

| Script NSE | Tipo | Requisitos / Dependencias |
| --- | --- | --- |
| `ip-geolocation-geoplugin` | Consulta remota | Sin API key (servicio público gratuito). |
| `ip-geolocation-maxmind` | Base de datos local | Requiere **MaxMind GeoLite City** en `/nselib/data/`. El formato `mmdb` actual debe convertirse a formato *legacy* `.dat` con `geolite2legacy.py` o usar una BD *legacy* no oficial. |
| `ip-geolocation-ipinfodb` | Consulta remota | Requiere API key gratuita (`ipinfodb.com`). Sin límite de consultas, pero restringida a una única IP registrada durante el alta. |
| `ip-geolocation-map-bing` | Mapeo gráfico | Requiere API key gratuita (registro previo). |
| `ip-geolocation-map-google` | Mapeo gráfico | Requiere API key gratuita (registro previo). |
| `ip-geolocation-map-kml` | Exportación KML | Genera representación de marcadores obtenidos por los scripts de geolocalización. |

```bash
# Ejecutar todos los scripts de geolocalización omitiendo escaneo de puertos
nmap -sn --script ip-geolocation-* <target>
```

- **Mecánica**: `-sn` omite el escaneo de puertos y `--script ip-geolocation-*` ejecuta todos los scripts con ese prefijo. Devuelven al menos latitud y longitud, además de país, estado y ciudad si están disponibles.
- **Precisión**: la geolocalización de IP no garantiza un 100 % de exactitud; varía según la metodología de cada proveedor, por lo que conviene contrastar los resultados de múltiples scripts.

> [!warning] Límites de uso
> `ip-geolocation-geoplugin` depende de un servicio público gratuito; un volumen excesivo de consultas puede provocar restricciones o bloqueos del proveedor.

## 2. Obtención de información mediante registros WHOIS

Nmap permite consultar registros WHOIS por lotes sobre rangos de IP o listas de objetivos.

| Script NSE | Fuente consultada | Información típica |
| --- | --- | --- |
| `whois-domain` | `iana.org/whois` (sigue *referral records*) | Registrador, fechas de creación/expiración/actualización, contactos, servidores DNS (`NS`) y registros DNSSEC. |
| `whois-ip` | Bases de datos RIR (usando asignaciones de IANA) | `netrange`, `netname`, `orgname`, `orgid`, país/estado y contacto técnico/abuso. |

| Argumento `--script-args` (`whois-ip`) | Efecto |
| --- | --- |
| `whois.whodb=arin+ripe+afrinic` | Sobrescribe la selección automática de RIR y fija el orden de proveedores a consultar. |
| `whois.whodb=nofollow` | Ignora los registros de referencia (*referral records*). |
| `whois.whodb=nocache` | Deshabilita la caché local de respuestas WHOIS. |

```bash
# Consultar WHOIS de dominio e IP sin escanear puertos
nmap -sn --script whois-* <target>

# Definir orden específico de proveedores RIR
nmap --script whois-ip --script-args whois.whodb=arin+ripe+afrinic <target>

# Ignorar registros de referencia
nmap --script whois-ip --script-args whois.whodb=nofollow <target>

# Deshabilitar la caché local
nmap -sn --script whois-ip --script-args whois.whodb=nocache <target>
```

- **Mecánica**: `whois-ip` consulta proveedores de forma secuencial hasta encontrar el registro o una referencia y almacena resultados en caché por defecto. Deshabilitar la caché (`nocache`) evita perder asignaciones IP recientes.

## 3. Geolocalización de *traceroute*

El script `traceroute-geolocation` enriquece cada salto intermedio del *traceroute* de Nmap con sus coordenadas y ubicación geográfica.

```bash
# Trazar ruta y geolocalizar saltos (requiere privilegios de root para --traceroute)
nmap --traceroute --script traceroute-geolocation <target>

# Exportar resultados a formato KML (compatible con Google Maps / Google Earth)
nmap --traceroute --script traceroute-geolocation \
  --script-args traceroute-geolocation.kmlfile=<output_file.kml> <target>
```

- **Dependencias**: exige el flag `--traceroute`, ya que Nmap genera los saltos que el script consume posteriormente.
- **Proveedor**: consulta `geoplugin.com` sin necesidad de API key ni límite de consultas.

## 4. Reconocimiento pasivo con Shodan (`shodan-api`)

Permite obtener puertos abiertos, protocolos, productos y versiones (equivalente a `-sV`) consultando la base de datos de **ShodanHQ** sin enviar tráfico directo al objetivo.

| Flag / Argumento | Función |
| --- | --- |
| `-sn -Pn -n` | Desactiva escaneo de puertos, descubrimiento de *host* y resolución DNS para evitar contacto con el objetivo. |
| `shodan-api.apikey=<KEY>` | Clave de API obligatoria (planes gratuitos disponibles en `developer.shodan.io`). |
| `shodan-api.outfile=<archivo.csv>` | Exporta los resultados en formato CSV. |
| `shodan-api.target=<IP>` | Consulta un único objetivo específico (debe ser dirección IP si se usa `-n`). |

```bash
# Consulta pasiva básica a Shodan
nmap -sn -Pn -n --script shodan-api \
  --script-args shodan-api.apikey=<ShodanAPI_KEY> <target>

# Guardar resultados en CSV
nmap -sn -Pn -n --script shodan-api \
  --script-args shodan-api.apikey='<ShodanAPI_KEY>',shodan-api.outfile=results.csv <target>

# Especificar un objetivo único por IP
nmap -sn -Pn -n --script shodan-api \
  --script-args shodan-api.apikey='<ShodanAPI_KEY>',shodan-api.target=<IP_target>
```

- **Ventaja operativa**: devuelve resultados instantáneos sin interacción directa con el objetivo, útil como fase inicial mientras se ejecutan escaneos activos más lentos.

## 5. Recopilación de correos electrónicos, IPs y patrones desde servidores web

El script `http-grep` rastrea (*crawls*) aplicaciones web y extrae coincidencias agrupadas por URL. Por defecto busca direcciones de correo electrónico y direcciones IP.

| Argumento `--script-args` | Uso |
| --- | --- |
| `http-grep.builtins` | Sin valor, habilita todos los patrones integrados. Con una tabla Lua (`'{"mastercard", "discover"}'`), selecciona solo los indicados. |
| `http-grep.match` / `match` | Define un patrón personalizado (expresión Lua) para la extracción. |

**Patrones integrados disponibles (`http-grep.builtins`)**: `email`, `phone`, `mastercard`, `discover`, `visa`, `amex`, `ssn`, `ip`.

```bash
# Extracción por defecto (correos electrónicos e IPs)
nmap -p <Web_Server_Port> --script http-grep <target>

# Patrón personalizado (ejemplo para correos electrónicos)
nmap -p <Web_Server_Port> <target> --script http-grep \
  --script-args='match="[A-Za-z0-9%.%%%+%-]+@[A-Za-z0-9%.%%%+%-]+%.%w%w%w?%w?"'

# Selección de patrones integrados específicos
nmap -sV <target> --script http-grep \
  --script-args http-grep.builtins='{"mastercard", "discover"}'

# Habilitar todos los patrones integrados
nmap -sV --script http-grep --script-args http-grep.builtins <target>
```

- **Nota**: el rastreo depende de la librería `http` de NSE (opciones avanzadas de *HTTP pipelining* y *crawling* en el Apéndice A).

## 6. Descubrimiento de *hostnames* en una misma dirección IP (`hostmap-*`)

Permite identificar *virtual hosts* y subdominios adicionales que comparten IP para ampliar la superficie de ataque en servidores web que responden según la cabecera HTTP `Host`.

```bash
# Descubrir hostnames asociados al objetivo
nmap -sn --script hostmap-* <target>

# Guardar hostnames descubiertos en el archivo <prefix><target> (uno por línea)
nmap -sn --script hostmap-* --script-args prefix=HOSTSFILE <target>
```

- **Mecánica**: actualmente el script funcional bajo este patrón es `hostmap-crtsh`, que consulta la base de datos pública externa `https://crt.sh` (otros scripts `hostmap` dejaron de funcionar por cambios en sus APIs).

## 7. Descubrimiento de *hostnames* por *brute-force* de registros DNS

El script `dns-brute` enumera subdominios y registros DNS válidos probando entradas de un diccionario contra el dominio objetivo.

| Opción / Argumento | Función |
| --- | --- |
| `dns-brute.hostlist=<archivo>` | Especifica un diccionario personalizado (por defecto usa la lista embebida en `/scripts/dns-brute.nse`). |
| `dns-brute.threads=<N>` | Configura el número de hilos de ejecución en NSE. |
| `--dns-servers <serv1[,serv2],...>` | Opción de Nmap para indicar los servidores DNS a consultar. |

```bash
# Brute-force DNS con diccionario por defecto
nmap -sn --script dns-brute <target>

# Usar diccionario personalizado y ajustar hilos
nmap -sn --script dns-brute \
  --script-args dns-brute.hostlist=wordlist.txt,dns-brute.threads=8 <target>

# Especificar servidores DNS personalizados
nmap --dns-servers 8.8.8.8,8.8.4.4 <target>
```

- **Integración con librería `target`**: los nuevos objetivos descubiertos por `dns-brute` pueden añadirse dinámicamente a la cola de escaneo mediante la librería `target` de NSE (Apéndice C).

> [!warning] Detección
> El *brute-force* DNS genera múltiples respuestas **NXDOMAIN**, por lo que es fácilmente detectable por sistemas de monitorización y defensa de red.

## 8. Contraste de servicios con avisos de vulnerabilidades y *low-hanging fruit*

El script NSE `vulners` cruza los *banners* y versiones detectados por `-sV` contra la base de datos remota de `https://vulners.com` para listar CVEs, puntuaciones y referencias a *exploits* públicos (Exploit-DB, PacketStorm, Metasploit, ExploitPack, 1337day).

```bash
# Detectar versiones y cruzar con avisos públicos de vulnerabilidades
nmap -sV --script vulners <target>
```

- **Limitaciones**: la precisión depende por completo de la detección de versiones de Nmap (`-sV`) y la coincidencia de nombres no siempre es exacta.
- **Alternativa local**: el script no oficial `vulscan` utilizaba bases de datos locales, pero dejó de funcionar de serie (requiere actualización manual desde `github.com/scipag/vulscan`).

> [!important] Privacidad de los datos de escaneo
> `vulners` envía los nombres y versiones de servicios detectados al servidor externo `vulners.com`. Si los *banners* contienen información sensible de la organización auditada, evalúa el riesgo de exposición antes de ejecutarlo.

### Estrategia para localizar *low-hanging fruit*

Para identificar servicios desactualizados, mal configurados o activos ocultos fácilmente explotables, combinar:
1. **Scripts de la categoría `discovery`**: descubrimiento de *hostnames*, subdominios, directorios ocultos y aplicaciones.
2. **Scripts de detección de vulnerabilidades específicos**: detección de fallos conocidos y malas configuraciones por servicio/aplicación.
3. **Cruce de versiones (`-sV --script vulners`)**: punto de partida rápido para priorizar vulnerabilidades y *exploits* públicos disponibles.

---

[← Cap. 3](03%20-%20Resumen%20-%20Cap%C3%ADtulo%203%20-%20Escaneo%20de%20redes.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 4 completo](../04%20-%20Cap%C3%ADtulo%204%20-%20Tareas%20de%20reconocimiento.md) | [Cap. 5 →](05%20-%20Resumen%20-%20Cap%C3%ADtulo%205%20-%20Escaneo%20de%20servidores%20web.md)
