# Capítulo 4: Tareas de reconocimiento

[← Capítulo 3](03%20-%20Cap%C3%ADtulo%203%20-%20Escaneo%20de%20redes.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 5 →](05%20-%20Cap%C3%ADtulo%205%20-%20Escaneo%20de%20servidores%20web.md)

El proceso más importante durante una evaluación de seguridad es la fase de recopilación de información, como probablemente hayas escuchado de innumerables cazadores de recompensas (*bug bounty hunters*) en la actualidad. En esta fase descubrimos activos y enumeramos la superficie de ataque de nuestro objetivo para aprender tanto como sea posible, ya que cada dato puede resultar útil. Por lo general, en esta fase recopilamos toda la información que podemos encontrar, incluidos nombres de usuario, posibles contraseñas, *hostnames*, direcciones IP, proveedores externos y servicios internos —incluidos los *banners* de versión—, entre muchos otros datos interesantes. La información que descubrimos puede ser invaluable en etapas posteriores de nuestra evaluación de seguridad.

Existen miles de tareas de reconocimiento que puedes realizar durante las evaluaciones. Sin embargo, el **Nmap Scripting Engine** (**NSE**) ofrece la ventaja de contar con los resultados internos obtenidos en los escaneos, además de fuentes de datos externas que complementan las numerosas herramientas independientes que nos ayudan a completar esta fase. La eficacia de esta fase depende de utilizar todos los recursos a nuestra disposición. Si ignoras o descuidas cualquiera de ellos, podrías perderte el dato clave que necesitabas para comprometer el objetivo. La atención a los pequeños detalles da frutos en esta fase.

Nmap es bien conocido por sus capacidades de recopilación de información, como el *OS fingerprinting*, la enumeración de puertos y el descubrimiento de servicios, pero gracias a NSE ahora es posible realizar varias tareas nuevas de recopilación de información, como obtener datos adicionales de direcciones IP, comprobar en bases de datos externas si un *host* es conocido por realizar actividades maliciosas, descubrir nuevos objetivos mediante bases de datos externas, aplicar *brute-force* sobre registros DNS o analizar certificados SSL y recopilar cuentas de correo electrónico válidas, entre muchas otras técnicas y fuentes de datos.

En este capítulo cubriré una combinación de opciones de Nmap y scripts NSE para consultar servidores WHOIS, obtener información de geolocalización de objetivos remotos y recopilar diversos datos útiles durante pruebas de penetración, como descubrir nuevos objetivos e incluso contrastar servicios con vulnerabilidades de seguridad públicas.

Este capítulo cubre las siguientes recetas:

- Geolocalización de direcciones IP
- Obtención de información a partir de registros WHOIS
- Obtención de información de geolocalización de *traceroute*
- Consulta a Shodan para obtener información del objetivo
- Recopilación de cuentas de correo electrónico válidas y direcciones IP desde servidores web
- Descubrimiento de *hostnames* que apuntan a la misma dirección IP
- Descubrimiento de *hostnames* mediante *brute-force* de registros DNS
- Contraste de servicios con avisos públicos de vulnerabilidades y detección de objetivos fáciles (*low-hanging fruit*)

## Geolocalización de direcciones IP

Identificar la ubicación de una dirección IP puede ayudar a los administradores de sistemas o analistas de *threat intelligence* a determinar el origen de una conexión de red. Nmap incluye varios scripts NSE que nos ayudan a geolocalizar una dirección IP remota: `ip-geolocation-maxmind`, `ip-geolocation-ipinfodb`, `ip-geolocation-geoplugin`, `ip-geolocation-map-bing`, `ip-geolocation-map-google` e `ip-geolocation-map-kml`.

Esta receta te mostrará cómo configurar y utilizar los scripts de geolocalización incluidos en NSE.

### Preparación

De los scripts mencionados anteriormente, solo `ip-geolocation-geoplugin` no requiere una clave de API (*API key*). El script `ip-geolocation-maxmind` depende de una base de datos que no se incluye en Nmap de forma predeterminada. Regístrate y descarga la base de datos *Maxmind's GeoLite City* desde <http://dev.maxmind.com/geoip/legacy/geolite/> y colócala en tu carpeta local `data` de Nmap (`/nselib/data/`). Ten en cuenta que el formato de la base de datos ha cambiado y ya no es un archivo `.dat` en texto plano. Para usar el nuevo formato (`mmdb`), debes convertirlo con el script de Python `geolite2legacy.py`, disponible en <https://github.com/sherpya/geolite2legacy>, o descargar una base de datos *legacy* no oficial desde <https://www.miyuru.lk/geoiplegacy>.

El script `ip-geolocation-ipinfodb` requiere una clave de API para consultar su servicio externo. El servicio es gratuito y solo necesitas registrarte en <http://ipinfodb.com/register.php> para obtener una. Este servicio no limita el número de consultas, pero las conexiones solo se procesan desde una única dirección IP que debes registrar durante el proceso de alta.

### Cómo hacerlo...

1. Abre una terminal e introduce el siguiente comando:

   ```bash
   $nmap -sn --script ip-geolocation-* <target>
   ```
2. Por ejemplo, localicemos la dirección IP que resuelve `scanme.nmap.org`:

   ```bash
   $nmap -sn --script ip-geolocation-* scanme.nmap.org
   ```
3. La información de geolocalización disponible en las bases de datos se mostrará para cada uno de los objetivos:

   ```text
   Nmap scan report for scanme.nmap.org (45.33.32.156)
   Host is up, received reset ttl 53 (0.090s latency).
   Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
   Host script results:
   | ip-geolocation-geoplugin: coordinates: 37.5625, -122.0004
   |_location: California, United States
   | ip-geolocation-ipinfodb: coordinates: 37.5483, -121.989
   |_location: Fremont, California, United States of America
   | ip-geolocation-maxmind: coordinates: 37.5625, -122.0004
   |_location: Fremont, San Francisco, CA, United States
   Final times for host: srtt: 90360 rttvar: 90360  to: 451800
   ```

### Cómo funciona...

Las opciones `--script ip-geolocation-*` inicializan todos los scripts cuyo nombre de archivo comienza con el patrón `ip-geolocation-`. En este momento, hay tres scripts disponibles para geolocalizar direcciones IP:

- `ip-geolocation-geoplugin`
- `ip-geolocation-maxmind`
- `ip-geolocation-ipinfodb`

Los proveedores de servicios no devolverán información sobre ciertas direcciones IP, por lo que se recomienda usarlos todos y comparar los resultados. La información devuelta por estos scripts incluye al menos las coordenadas de latitud y longitud, además de otros campos como país, estado y ciudad cuando están disponibles.

### Hay más...

El script NSE `ip-geolocation-geoplugin` funciona consultando un servicio público gratuito. Ten en cuenta el número de consultas que necesitas enviar y haz un uso considerado; de lo contrario, el proveedor restringirá el servicio como han hecho otros proveedores en el pasado.

Es un error común pensar que los servicios de geolocalización de IP proporcionan una ubicación con un 100 % de precisión del equipo o dispositivo. La precisión de la ubicación depende en gran medida de la base de datos, y cada proveedor de servicios puede haber utilizado métodos diferentes para recopilar los datos. Tenlo presente al interpretar resultados de proveedores externos.

#### Representación en mapas de los marcadores de geolocalización

Los scripts `ip-geolocation-map-*` pueden usarse para generar representaciones gráficas de los marcadores obtenidos por los scripts anteriores. De manera similar, requieren claves de API que son gratuitas pero exigen registrarse para obtenerlas. Considera utilizarlos para visualizar e interpretar resultados con facilidad. Después de todo, la mayoría de nosotros ya estamos familiarizados con Google Maps o Bing.

#### Envío de un nuevo proveedor de geolocalización

Si conoces un proveedor de geolocalización de IP mejor, no dudes en enviar tu script de geolocalización a la lista de correo oficial. No olvides documentar si el script requiere una API externa o una base de datos. Si conoces un servicio excelente pero no tienes experiencia desarrollando scripts, puedes añadir tu idea a la lista de deseos de scripts NSE en <https://secwiki.org/w/Nmap/Script_Ideas>.

## Obtención de información a partir de registros WHOIS

Los registros **WHOIS** contienen información útil, como el nombre del registrador u organización, las fechas de creación y expiración, la ubicación geográfica y la información de contacto de abuso, entre otros campos potencialmente interesantes. Los administradores de sistemas, el personal de TI y otros profesionales de la seguridad llevan años utilizando registros WHOIS y, aunque existen muchas herramientas y sitios web para consultar esta información, Nmap puede procesar rangos de IP o listas de objetivos en múltiples formatos para realizar esta tarea por lotes.

Esta receta te mostrará cómo recuperar los registros WHOIS de una dirección IP o un nombre de dominio con Nmap.

### Cómo hacerlo...

1. Abre una terminal e introduce el siguiente comando:

   ```bash
   $nmap -sn --script whois-* <target>
   ```
2. La salida será similar a la siguiente:

   ```text
   Host script results:
   | whois-domain:
   |
   | Domain name record found at whois.mx
   | \x0D
   | Domain Name:       websec.mx\x0D
   | \x0D
   | Created On:        2010-04-14\x0D
   | Expiration Date:   2021-04-13\x0D
   | Last Updated On:   2020-04-09\x0D
   | Registrar:         Akky (Una division de NIC Mexico)\x0D
   | URL:               http://www.akky.mx\x0D
   | Whois TCP URI:     whois.akky.mx\x0D
   | Whois Web URL:     http://www.akky.mx/jsf/whois/whois.jsf\x0D
   | \x0D
   | Registrant:\x0D
   |    Name:           Pedro Vapo Rub\x0D
   |    City:           Cozumel\x0D
   |    State:          Quintana Roo\x0D
   |    Country:        Mexico\x0D
   | \x0D
   | Administrative Contact:\x0D
   |    Name:           Pedro Vapo Rub\x0D
   |    City:           Cozumel\x0D
   |    State:          Quintana Roo\x0D
   |    Country:        Mexico\x0D
   | \x0D
   | Technical Contact:\x0D
   |    Name:           Pedro Vapo Rub\x0D
   |    City:           Cozumel\x0D
   |    State:          Quintana Roo\x0D
   |    Country:        Mexico\x0D
   | \x0D
   | Billing Contact:\x0D
   |    Name:           Pedro Vapo Rub\x0D
   |    City:           Cozumel\x0D
   |    State:          Quintana Roo\x0D
   |    Country:        Mexico\x0D
   | \x0D
   | Name Servers:\x0D
   |    DNS:            dora.ns.cloudflare.com       \x0D
   |    DNS:            rick.ns.cloudflare.com       \x0D
   | \x0D
   | DNSSEC DS Records:\x0D
   | \x0D
   | \x0D
   | whois-ip: Record found at whois.arin.net
   | netrange: 104.16.0.0 - 104.31.255.255
   | netname: CLOUDFLARENET
   | orgname: Cloudflare, Inc.
   | orgid: CLOUD14
   | country: US stateprov: CA
   | orgtechname: Admin
   |_orgtechemail: rir@cloudflare.com
   ```

### Cómo funciona...

El comando de Nmap `-sn --script whois-*` omite la fase de escaneo de puertos (`-sn`) y ejecuta los scripts NSE que coinciden con el patrón de nombre de archivo `whois-*`. Hay dos scripts que coinciden con esta expresión: `whois-ip` y `whois-domain`.

El script `whois-ip` consulta una base de datos WHOIS regional de internet y el script `whois-domain` consulta <http://www.iana.org/whois> para obtener registros de referencia (*referral records*) hasta encontrar la información solicitada.

### Hay más...

El comportamiento del script NSE `whois-ip` puede configurarse para habilitar o deshabilitar la caché de consultas, seleccionar un proveedor de servicios específico e ignorar los registros de referencia. Veamos cómo usar estas opciones.

#### Selección de proveedores de servicios

El script `whois-ip` utiliza los datos de asignaciones de IANA para seleccionar el RIR (*Regional Internet Registry*) y almacena en caché los resultados localmente. Como alternativa, puedes sobrescribir este comportamiento y seleccionar el orden de los proveedores de servicios a utilizar mediante el argumento `whodb`:

```bash
$nmap --script whois-ip --script-args whois.whodb=arin+ripe+afrinic <target>
```

#### Omisión de registros de referencia

El script `whois-ip` consulta una lista de proveedores WHOIS en orden secuencial hasta encontrar el registro o una referencia al registro. Para ignorar los registros de referencia, utiliza el argumento de script `nofollow`:

```bash
$nmap --script whois-ip --script-args whois.whodb=nofollow <target>
```

#### Deshabilitación de la caché

En ocasiones se preferirán las respuestas almacenadas en caché frente a consultar el servicio WHOIS, lo que podría impedir descubrir una asignación de dirección IP. Para deshabilitar la caché, puedes establecer el argumento de script `whodb` en `nocache` de la siguiente manera:

```bash
$nmap -sn --script whois-ip --script-args whois.whodb=nocache <target>
```

Como ocurre con todo servicio gratuito, debemos tener en cuenta el número de consultas que necesitamos realizar para evitar alcanzar el límite diario y ser bloqueados o, peor aún, perjudicar los servicios gratuitos para los demás.

## Obtención de información de geolocalización de *traceroute*

Nmap puede mapear rutas de red trazando los saltos entre el origen y el destino. La información geográfica puede ser útil al rastrear eventos, y podemos incluirla en la funcionalidad de *traceroute* de Nmap con la ayuda del script NSE `traceroute-geolocation`.

En esta receta utilizaremos Nmap para obtener la información de geolocalización de *traceroute* de un objetivo remoto.

### Cómo hacerlo...

1. Para obtener la información de geolocalización de *traceroute* de los saltos intermedios, utiliza el siguiente comando:

   ```bash
   # nmap --traceroute --script traceroute-geolocation <target>
   ```
2. Los saltos remotos incluirán la información de geolocalización junto al *hostname* y la dirección IP en la salida del script:

   ```text
   Host script results:
   | traceroute-geolocation:
   |   HOP  RTT    ADDRESS                                                  GEOLOCATION
   |   1    1.80   10.0.4.1                                                 - ,-
   |   2    1.88   192.168.1.254                                            - ,-
   |   3    5.33   dsl-servicio-l200.uninet.net.mx (200.38.193.226)         19.437,-99.011 Mexico ()
   |   4    19.03  bb-miami-americas-25-be6.uninet.net.mx (201.154.156.49)  19.437,-99.011 Mexico ()
   |   5    17.62  mai-b1-link.telia.net (62.115.186.140)                   - ,-
   |   6    32.74  atl-b24-link.telia.net (62.115.113.48)                   - ,-
   |   7    50.73  dls-b23-link.telia.net (80.91.246.75)                    - ,-
   |   8    82.46  las-b21-link.telia.net (62.115.123.137)                  - ,-
   |   9    87.09  sjo-b21-link.telia.net (62.115.116.40)                   - ,-
   |   10   87.23  linode-ic-342731-sjo-b21.c.telia.net (62.115.172.133)    - ,-
   |   11   88.31  173.230.159.69                                           37.562,-122.000 United States (California)
   |_  12   87.90  scanme.nmap.org (45.33.32.156)                           37.562,-122.000 United States (California)
   ```

### Cómo funciona...

El script NSE `traceroute-geolocation` muestra las coordenadas de geolocalización de cada salto a partir de los resultados de *traceroute*. Depende de un servicio externo de <http://www.geoplugin.com/>, no requiere clave de API y no tiene limitaciones en el número de consultas permitidas. El script debe ejecutarse junto con `--traceroute`, ya que Nmap es quien realmente se encarga de generar la información de *traceroute* que utiliza el script.

### Hay más...

Puedes guardar los resultados en formato KML y representarlos posteriormente en Google Maps o Google Earth utilizando el argumento de script `traceroute-geolocation.kmlfile` de la siguiente manera:

```bash
$nmap --traceroute --script traceroute-geolocation --script-args traceroute-geolocation.kmlfile=<output file> <target>
```

La salida debería ser similar a la siguiente:

![Figura 4.1 – Resultados de traceroute representados con Google Maps](assets/fig-04-01.jpg)

## Consulta a Shodan para obtener información del objetivo

Shodan es uno de los motores de búsqueda para dispositivos conectados a internet. Es una fuente útil de información que incluye incluso datos de puertos y *banners* de objetivos remotos, entre otros detalles interesantes. Una de las ventajas de realizar un escaneo pasivo de puertos con Shodan es que no necesitamos comunicarnos directamente con el objetivo para obtener la lista de puertos abiertos, protocolos y *banners* de servicio.

En esta receta aprenderás a utilizar Shodan para enumerar servicios y sus versiones en *hosts* remotos con Nmap.

### Preparación

El script NSE `shodan-api` necesita una clave de API antes de poder utilizarse. Shodan ofrece planes gratuitos de API para desarrolladores que puedes obtener registrándote en <https://developer.shodan.io/>.

Una vez registrado, copia tu clave de API de Shodan antes de continuar.

### Cómo hacerlo...

1. Para obtener información de un *host* objetivo remoto desde Shodan, utiliza el siguiente comando:

   ```bash
   $nmap -sn -Pn -n --script shodan-api --script-args shodan-api.apikey=<ShodanAPI KEY> <target>
   ```
2. Los resultados contendrán toda la información del *host* disponible en Shodan, incluidos el número de puerto, el protocolo, el producto y la versión:

   ```text
   Host script results:
   | shodan-api: Report for 45.33.32.156 (scanme.nmap.org)
   | PORT  PROTO  PRODUCT       VERSION
   | 123   udp
   | 80    tcp    Apache httpd  2.4.7
   |_22    tcp    OpenSSH       6.6.1p1 Ubuntu-2ubuntu2.13
   ```

### Cómo funciona...

Con el comando anterior obtuvimos la misma información que si hubiéramos realizado un escaneo de puertos con el motor de detección de versiones (`-sV`) habilitado, sin comunicarnos directamente con el objetivo en ningún momento. **ShodanHQ** (<https://www.shodan.io/>) escanea internet con regularidad para recopilar información de puertos y servicios, y sondea vulnerabilidades importantes y comunes. Durante las evaluaciones de seguridad, esta información es valiosa porque los resultados son instantáneos. Por lo tanto, es una excelente opción para iniciar nuestras tareas de reconocimiento mientras ejecutamos escaneos más exhaustivos.

Si necesitas escanear una gran cantidad de *hosts* o si valoras todo el trabajo invertido en este proyecto, te recomiendo considerar la compra de la licencia que se ajuste a tus necesidades: <https://developer.shodan.io/pricing>.

### Hay más...

El script NSE `shodan-api` admite opciones de configuración que nos permiten guardar los resultados en distintos formatos de archivo o establecer un objetivo específico. Revisemos brevemente los argumentos de script disponibles para ello.

#### Guardado de los resultados en archivos CSV

Puedes guardar los resultados en formato CSV estableciendo el argumento de script `shodan-api.outfile` de la siguiente manera:

```bash
$nmap -sn -Pn -n --script shodan-api --script-args shodan-api.apikey='<ShodanAPI KEY>',shodan-api.outfile=results.csv <target>
```

#### Especificación de un único objetivo

Utiliza el argumento de script `shodan-api.target` para establecer un único objetivo a consultar en la base de datos. Recuerda utilizar una dirección IP como objetivo, ya que estamos deshabilitando la resolución DNS (`-n`):

```bash
$nmap -sn -Pn -n --script shodan-api --script-args shodan-api.apikey='<ShodanAPI KEY>',shodan-api.target=<IP target>
```

## Recopilación de cuentas de correo electrónico válidas y direcciones IP desde servidores web

Las cuentas de correo electrónico válidas resultan útiles en ejercicios de pruebas de penetración porque pueden emplearse para evaluar relaciones de confianza en simulaciones de *phishing*, auditorías de contraseñas de servidores de correo y como nombres de usuario en muchos sistemas diferentes.

Esta receta ilustra cómo encontrar una lista de cuentas de correo electrónico públicas con Nmap.

### Cómo hacerlo...

1. Abre tu terminal e introduce el siguiente comando:

   ```bash
   $ nmap -p <Web Server Port> --script http-grep <target>
   ```
2. Nmap rastreará la aplicación web y devolverá cualquier información interesante que encuentre, incluidas las direcciones de correo electrónico:

   ```text
   PORT    STATE SERVICE
   443/tcp open  https
   | http-grep:
   |   (1) https://websec.mx:443/js/browser.min.js:
   |     (1) email:
   |       + sebmck@gmail.com
   |   (1) https://websec.mx:443/rss/advisories:
   |     (1) email:
   |_      + info@websec.mx
   ```

### Cómo funciona...

El script `http-grep` rastrea (*crawls*) una aplicación web y busca coincidencias con patrones para extraer información interesante de todas las páginas. De forma predeterminada, el script busca cuentas de correo electrónico y direcciones IP, pero existen otros patrones integrados para datos como **números de seguridad social** (**SSNs**) o números de tarjetas de crédito. Los resultados se agrupan por URL.

El script también tiene la capacidad de buscar coincidencias con patrones personalizados estableciendo el argumento de script `http-grep.match` de la siguiente manera:

```bash
$nmap -p <Web Server port> <target> --script http-grep --script-args='match="[A-Za- z0-9%.%%%+%-]+@[A-Za-z0-9%.%%%+%-]+%.%w%w%w?%w?"'
```

### Hay más...

El script `http-grep` permite seleccionar diferentes patrones para la extracción mediante el argumento de script `http-grep.builtins`. Los patrones integrados son los siguientes:

- `email`
- `phone`
- `mastercard`
- `discover`
- `visa`
- `amex`
- `ssn`
- `ip`

Pasa una tabla de patrones a `http-grep.builtins` para seleccionar cualquiera de los patrones integrados:

```bash
$nmap -sV <target> --script http-grep --script-args http-grep.builtins='{"mastercard", "discover"}'
```

Con solo establecer `http-grep.builtins`, se habilitarán todos los patrones:

```bash
$nmap -sV --script http-grep --script-args http-grep.builtins <target>
```

> [!important] Nota importante
> La librería `http` de NSE es altamente configurable. Lee el *Apéndice A*, *Opciones de configuración de HTTP, HTTP Pipelining y rastreo web*, para conocer más sobre las opciones avanzadas disponibles.

## Descubrimiento de *hostnames* que apuntan a la misma dirección IP

Los servidores web devuelven contenido distinto según el *hostname* utilizado en la cabecera `Host` de la petición HTTP. Al descubrir nuevos *hostnames*, los *penetration testers* pueden acceder a nuevas aplicaciones web objetivo que resultaban inaccesibles usando únicamente la IP del servidor, ampliando así la superficie de ataque.

Esta receta muestra cómo descubrir nuevos *hostnames* que apuntan a la misma dirección IP.

### Cómo hacerlo...

1. Para descubrir *hostnames* que apuntan a la misma dirección IP, utiliza el siguiente comando de Nmap:

   ```bash
   $nmap -sn --script hostmap-* <target>
   ```
2. El script `hostmap-crtsh` devuelve todos los registros que coinciden con la dirección IP indicada consultando un servicio externo en <https://crt.sh>. Existían otros scripts `hostmap` que en este momento no funcionan debido a cambios en la API, aunque se espera que vuelvan a funcionar en el futuro. Si existen registros en la base de datos pública, se incluirán en los resultados:

   ```text
   Host script results:
   | hostmap-crtsh:
   |   subdomains:
   |     svn.nmap.org
   |     issues.nmap.org
   |     www.svn.nmap.org
   |_    www.nmap.org
   ```

### Cómo funciona...

El comando `-sn --script hostmap-* <target>` indica a Nmap que ejecute todos los scripts NSE cuyo nombre de archivo coincida con `hostmap-*`. En este momento solo está disponible `hostmap-crtsh`. Por lo general, los scripts que coinciden con este patrón dependen de servicios externos que emplean diferentes técnicas para obtener la información.

Recuerda que estos servicios son gratuitos y abusar de ellos probablemente hará que te bloqueen; el servicio incluso podría cerrarse por abuso excesivo.

### Hay más...

Los scripts `hostmap` pueden guardar los *hostnames* descubiertos en una lista separada por saltos de línea. Utiliza el argumento `prefix` para crear un archivo llamado `<prefix><target>` en tu directorio de trabajo:

```bash
$nmap -sn --script hostmap-* --script-args prefix=HOSTSFILE <target>
```

## Descubrimiento de *hostnames* mediante *brute-force* de registros DNS

Los registros DNS albergan una cantidad sorprendente de información y, al aplicar *brute-force* o adivinarlos, podemos revelar objetivos adicionales. Los nombres de entrada DNS suelen delatar información; por ejemplo, un registro DNS de tipo A llamado `mail` indica que estamos tratando con un servidor de correo, o hace unos años la entrada DNS predeterminada de Cloudflare llamada `direct` solía apuntar a la dirección IP que intentaban proteger.

Esta receta muestra cómo descubrir registros DNS utilizando listas de palabras (*wordlists*) con Nmap.

### Cómo hacerlo...

1. Para descubrir nuevas entradas DNS, ejecuta el siguiente comando de Nmap:

   ```bash
   $nmap -sn --script dns-brute <target>
   ```
2. Las entradas DNS se listarán para cada uno de los objetivos:

   ```text
   Host script results:
   | dns-brute:
   |   DNS Brute-force hostnames:
   |     ipv6.websec.mx - 104.28.4.21
   |     ipv6.websec.mx - 104.28.5.21
   |     ipv6.websec.mx - 172.67.129.81
   |     ipv6.websec.mx - 2606:4700:3031::ac43:8151
   |     ipv6.websec.mx - 2606:4700:3032::681c:515
   |     ipv6.websec.mx - 2606:4700:3034::681c:415
   |     web.websec.mx - 104.28.4.21
   |     web.websec.mx - 104.28.5.21
   |     web.websec.mx - 172.67.129.81
   |     web.websec.mx - 2606:4700:3031::ac43:8151
   |     web.websec.mx - 2606:4700:3032::681c:515
   |     web.websec.mx - 2606:4700:3034::681c:415
   |     www.websec.mx - 104.28.4.21
   |     www.websec.mx - 104.28.5.21
   |     www.websec.mx - 172.67.129.81
   |     www.websec.mx - 2606:4700:3031::ac43:8151
   |     www.websec.mx - 2606:4700:3032::681c:515
   |_    www.websec.mx - 2606:4700:3034::681c:415
   ```

### Cómo funciona...

El argumento `-sn --script dns-brute` inicia el script NSE `dns-brute` sin ejecutar la fase de escaneo de puertos (`-sn`).

`dns-brute` fue desarrollado por **Cirrus** e intenta descubrir nuevos *hostnames* aplicando *brute-force* sobre los registros DNS del objetivo. El script recorre una lista de palabras y comprueba si la entrada DNS existe o no para encontrar registros válidos.

Este ataque de *brute-force* o de diccionario es detectado fácilmente por los mecanismos de seguridad que monitorizan las respuestas **NXDOMAIN**.

### Hay más...

El comportamiento del script NSE `dns-brute` puede personalizarse mediante algunos argumentos de script. Ahora revisemos las opciones de configuración disponibles para el script y las librerías NSE.

#### Personalización del diccionario

El diccionario predeterminado que utiliza `dns-brute` está codificado directamente en el archivo NSE ubicado en tu carpeta local de scripts, `/scripts/dns-brute.nse`. Para utilizar tu propio archivo de diccionario, emplea el argumento `dns-brute.hostlist`:

```bash
$nmap -sn --script dns-brute --script-args dns-brute.hostlist=wordlist.txt <target>
```

#### Ajuste del número de hilos

Para establecer el número de hilos (*threads*) de NSE, utiliza el argumento de script `dns-brute.threads`:

```bash
$nmap -sn --script dns-brute --script-args dns-brute.threads=8 <target>
```

#### Especificación de un servidor DNS

Puedes establecer el servidor DNS a consultar con la opción de Nmap `--dns-servers <serv1[,serv2],...>`:

```bash
$nmap --dns-servers 8.8.8.8,8.8.4.4 scanme.nmap.org
```

#### Uso de la librería `target` de NSE

La librería `target` de NSE nos ayuda a añadir nuevos objetivos encontrados durante los escaneos. Esto resulta especialmente útil al combinar scripts como `dns-brute`. Consulta el *Apéndice C*, *Depuración de NSE*, para obtener más información.

## Contraste de servicios con avisos públicos de vulnerabilidades y detección de objetivos fáciles (*low-hanging fruit*)

El descubrimiento de versiones es esencial para los *penetration testers* y administradores de sistemas, ya que pueden usar los *banners* de versión para encontrar vulnerabilidades de seguridad públicas que afecten a un servicio. NSE nos permite contrastar automáticamente bases de datos populares de vulnerabilidades con las versiones de servicios obtenidas en nuestro escaneo.

Esta receta muestra cómo listar avisos públicos de seguridad que podrían afectar a un servicio descubierto con Nmap.

### Cómo hacerlo...

1. Para contrastar avisos de seguridad con las versiones de servicio obtenidas por el motor de detección de versiones, utiliza el siguiente comando:

   ```bash
   # nmap -sV --script vulners <target>
   ```
2. El script NSE `vulners` devolverá todos los avisos de seguridad que coincidan con la versión del servicio en la base de datos existente de `https://vulners.com`:

   ```text
   Nmap scan report for scanme.nmap.org (45.33.32.156)
   Host is up (0.090s latency).
   Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
   Not shown: 995 closed ports
   PORT      STATE    SERVICE    VERSION
   22/tcp    open     ssh        OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (Ubuntu Linux; protocol 2.0)
   25/tcp    filtered smtp
   80/tcp    open     http       Apache httpd 2.4.7 ((Ubuntu))
   |_http-server-header: Apache/2.4.7 (Ubuntu)
   | vulners:
   |   cpe:/a:apache:http_server:2.4.7:
   |       CVE-2020-11984  7.5     https://vulners.com/cve/CVE-2020-11984
   |       CVE-2017-7679   7.5     https://vulners.com/cve/CVE-2017-7679
   |       EXPLOITPACK:44C5118F831D55FAF4259C41D8BDA0AB     7.2     https://vulners.com/exploitpack/EXPLOITPACK:44C5118F831D55FAF4259C41D8BDA0AB    *EXPLOIT*
   …
   |       PACKETSTORM:140265      0.0     https://vulners.com/packetstorm/PACKETSTORM:140265      *EXPLOIT*
   |       MSF:AUXILIARY/SPOOF/DNS/COMPARE_RESULTS 0.0     https://vulners.com/metasploit/MSF:AUXILIARY/SPOOF/DNS/COMPARE_RESULTS  *EXPLOIT*
   |       EDB-ID:46676    0.0     https://vulners.com/exploitdb/EDB-ID:46676      *EXPLOIT*
   |       EDB-ID:42745    0.0     https://vulners.com/exploitdb/EDB-ID:42745      *EXPLOIT*
   |       EDB-ID:40961    0.0     https://vulners.com/exploitdb/EDB-ID:40961      *EXPLOIT*
   |       1337DAY-ID-663  0.0     https://vulners.com/zdt/1337DAY-ID-663  *EXPLOIT*
   |       1337DAY-ID-601  0.0     https://vulners.com/zdt/1337DAY-ID-601  *EXPLOIT*
   |       1337DAY-ID-4533 0.0     https://vulners.com/zdt/1337DAY-ID-4533 *EXPLOIT*
   |       1337DAY-ID-3109 0.0     https://vulners.com/zdt/1337DAY-ID-3109 *EXPLOIT*
   |       1337DAY-ID-2237 0.0     https://vulners.com/zdt/1337DAY-ID-2237 *EXPLOIT*
   |       1337DAY-ID-1415 0.0     https://vulners.com/zdt/1337DAY-ID-1415 *EXPLOIT*
   |_      1337DAY-ID-1161 0.0     https://vulners.com/zdt/1337DAY-ID-1161 *EXPLOIT*
   ```

### Cómo funciona...

En el comando anterior, el flag `-sV` habilita la detección de servicios y el argumento `--script vulnersscan` inicia el script NSE `vulners`. Este script utiliza la información de versión para buscar coincidencias con avisos públicos de vulnerabilidades, añadiendo datos adicionales como si existe un *exploit* público o un módulo de Metasploit.

El script `vulners` analiza cada nombre y versión de servicio y los compara con un servicio remoto alojado en <https://vulners.com>. Este método dista de ser perfecto, ya que la coincidencia de nombres no es exacta y, por supuesto, depende de la detección de versiones de Nmap, pero sigue siendo enormemente útil para localizar posibles vulnerabilidades públicas y *exploits* que afecten a los servicios.

### Hay más...

Recuerda que la base de datos está alojada de forma remota, por lo que la información de versión de tus escaneos se envía al servicio externo. Si el *banner* de versión contiene información sensible, debes valorar si este servicio podría exponer datos confidenciales de la organización que estás escaneando. En el pasado existía un script llamado **vulscan** que utilizaba una base de datos local en lugar de un servicio externo. Sin embargo, ese script no es oficial y actualmente no funciona. Si te interesa realizar esta tarea con una base de datos local, te animo a actualizarlo desde https://github.com/scipag/vulscan.

#### Detección de objetivos fáciles (*low-hanging fruit*)

Por *low-hanging fruit* entendemos objetivos fácilmente explotables que pueden aprovecharse para obtener acceso a un sistema o red. A lo largo de este capítulo hemos visto cómo enumerar la superficie de ataque de un objetivo, incluidos *hosts* que quizá no estaban pensados para ser descubiertos. Estos servicios desactualizados y mal configurados son los objetivos fáciles que debemos buscar para empezar con buen pie y obtener algún nivel de acceso. Para lograrlo, Nmap dispone de varios scripts que pueden facilitarnos el trabajo, como los siguientes:

- Todos los scripts de la categoría `discovery`, especialmente los que permiten encontrar nuevos *hostnames*, subdominios, directorios ocultos o aplicaciones. Ya hemos cubierto algunos de ellos en este capítulo.
- Scripts de detección de vulnerabilidades para servicios y aplicaciones específicos. Esta categoría de scripts NSE también puede incluir configuraciones incorrectas.
- Detecciones de versiones contrastadas con bases de datos públicas de vulnerabilidades. Aunque nuestros scripts actuales no funcionan a la perfección para esto, representan un buen punto de partida para listar las vulnerabilidades y *exploits* más importantes disponibles para servicios populares.

---

[← Capítulo 3](03%20-%20Cap%C3%ADtulo%203%20-%20Escaneo%20de%20redes.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 5 →](05%20-%20Cap%C3%ADtulo%205%20-%20Escaneo%20de%20servidores%20web.md)
