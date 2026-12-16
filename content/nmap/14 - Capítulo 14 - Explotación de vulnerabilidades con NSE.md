# Capítulo 14: Explotación de vulnerabilidades con NSE

[← Capítulo 13](13%20-%20Cap%C3%ADtulo%2013%20-%20Escribiendo%20tus%20propios%20scripts%20NSE.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Apéndice A →](15%20-%20Ap%C3%A9ndice%20A%20-%20Opciones%20de%20HTTP%2C%20HTTP%20pipelining%20y%20web%20crawling.md)

Aunque Nmap nunca ha pretendido convertirse en un *framework* de explotación, cuenta con varias características que lo convierten en una opción viable. El paralelismo transparente en las operaciones de E/S de red aporta velocidad y eficiencia. El prototipado rápido en Lua permite a quienes escriben *exploits* trabajar con protocolos o aplicaciones aprovechando las numerosas librerías del **Nmap Scripting Engine** (**NSE**) disponibles para ahorrar tiempo de desarrollo. Los scripts NSE estarán listos para ejecutarse en cualquier sistema capaz de ejecutar Nmap. Además, pueden ejecutarse contra rangos de red completos o grandes listas de objetivos, lo que los hace ideales para la detección de vulnerabilidades.

Con suerte, el capítulo anterior te habrá introducido al formato de los scripts NSE, sus funciones comunes y sus librerías. Este capítulo te enseñará cómo aplicar esos conocimientos a la detección y explotación de vulnerabilidades dentro de Nmap.

En este capítulo aprenderás sobre los siguientes temas:

- Generación de informes de vulnerabilidades en scripts NSE
- Escritura de scripts de auditoría de contraseñas por fuerza bruta
- Rastreo de servidores web para detectar vulnerabilidades
- Explotación de vulnerabilidades SMB

## Generación de informes de vulnerabilidades en scripts NSE

NSE es ideal para detectar vulnerabilidades y, por ese motivo, Nmap ya incluye varios scripts de explotación. No hace mucho tiempo, cada desarrollador aplicaba su propio criterio sobre qué salida incluir al informar de estas vulnerabilidades. Para resolver este problema y unificar tanto el formato de salida como la cantidad de información proporcionada, se introdujo una nueva librería NSE.

Esta receta te enseñará a generar informes de vulnerabilidades en tus scripts NSE con la librería `vulns`.

### Cómo hacerlo...

La forma correcta de informar sobre vulnerabilidades en NSE es mediante la librería `vulns`. Revisemos el proceso para informar de una vulnerabilidad:

1. Carga la librería `vulns` en tu script:

   ```lua
   local vulns = require 'vulns'
   ```
2. Crea una tabla de objeto `vuln`. Presta especial atención al campo `state`:

   ```lua
   local vuln = {
    title = '<TITLE GOES HERE>',
    state = vulns.STATE.NOT_VULN,
    references = {'<URL1>', 'URL2'},
    description = [[<DESCRIPTION GOES HERE> ]],
    IDS = {CVE = '<CVE ID>', BID = 'BID ID'},
    risk_factor = 'High/Medium/Low'
   }
   ```
3. Crea un objeto `report` e informa de la vulnerabilidad:

   ```lua
   local vuln_report = new vulns.Report:new(SCRIPT_NAME, host, port)
   return vuln_report:make_output(vuln)
   ```
4. Si el estado se establece como vulnerable, Nmap incluirá un informe de vulnerabilidad similar al siguiente:

   ```text
   PORT STATE SERVICE REASON
   80/tcp open     http  syn-ack http-vuln-cve2012-1823:
   VULNERABLE:
   PHP-CGI Remote code execution and source code disclosure
   State: VULNERABLE (Exploitable) IDs:  CVE:2012-1823
   Description:
   According to PHP's website, 'PHP is a widely-used general-purpose
   scripting language that is especially suited for Web development and
   can be embedded into HTML.' When PHP is used in a CGI-based setup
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

La librería `vulns` fue introducida por *Djalal Harouni* y *Henri Doreau* para unificar la salida devuelta por los scripts NSE que realizan comprobaciones de vulnerabilidades. Esta librería también mantiene un registro de las comprobaciones de seguridad realizadas, una función muy útil para los usuarios que desean listar las pruebas efectuadas incluso si el objetivo no resultó vulnerable.

La tabla de vulnerabilidad puede contener los siguientes campos:

- `title`: esta cadena indica el título de la vulnerabilidad. Este campo es obligatorio.
- `state`: este campo indica los distintos estados posibles de la comprobación de vulnerabilidad. Este campo es obligatorio. Consulta la tabla `vulns.STATE` para ver todos los valores posibles.
- `IDS`: el campo que almacena los identificadores CVE y BID. Se utiliza para generar automáticamente las URL de los avisos de seguridad.
- `risk_factor`: esta cadena indica el factor de riesgo: High/Medium/Low.
- `scores`: este campo almacena las puntuaciones CVSS y CVSSv2.
- `description`: es la descripción de la vulnerabilidad.
- `dates`: es el campo con las fechas relevantes para esta vulnerabilidad.
- `check_results`: es la cadena o lista de cadenas utilizada para almacenar los resultados devueltos.
- `exploit_results`: es la cadena o lista de cadenas utilizada para almacenar los resultados de la explotación.
- `extra_info`: es la cadena o lista de cadenas utilizada para almacenar información adicional.
- `references`: es la lista de URI que se incluirán como referencias. La librería generará automáticamente las URI para los enlaces CVE y BID si se ha definido la tabla `IDS`.

En primer lugar, creamos una tabla que contiene toda la información de la vulnerabilidad:

```lua
local vuln = { title = '<TITLE GOES HERE>', state = vulns.STATE.NOT_VULN, ... }
```

Para devolver el informe a los usuarios, necesitamos un objeto `report`:

```lua
local vuln_report = new vulns.Report:new(SCRIPT_NAME, host, port)
```

La última función que debes utilizar en los scripts NSE que incluyan esta librería es `make_output()`. Esta función generará y mostrará el informe si se determinó que el objetivo es vulnerable, o devolverá `nil` si no lo es:

```text
return vuln_report:make_output(vuln)
```

> [!important] Nota importante
> Si deseas estudiar más scripts NSE que utilizan esta librería, visita <http://nmap.org/nsedoc/categories/vuln.html>.

### Hay más...

Puedes indicar a Nmap que informe de todas las comprobaciones de vulnerabilidades realizadas mediante el argumento de librería `vulns.showall`:

```bash
# nmap -sV --script vuln --script-args vulns.showall <target>
```

Se mostrará una lista con todas las comprobaciones de vulnerabilidades:

```text
| http-vuln-cve2011-3192:
|     VULNERABLE:
|     Apache byterange filter DoS
|     State: VULNERABLE
|     IDs:  CVE:CVE-2011-3192   OSVDB:74721
|     Description:
|     The Apache web server is vulnerable to a denial of service attack when numerous
|     overlapping byte ranges are requested.
|     Disclosure date: 2011-08-19
|     References:
|     http://nessus.org/plugins/index.php?view=single&id=55976
|     http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2011-3192
|     http://osvdb.org/74721
|_    http://seclists.org/fulldisclosure/2011/Aug/175
| http-vuln-cve2011-3368:
|     NOT VULNERABLE:
|     Apache mod_proxy Reverse Proxy Security Bypass
|     State: NOT VULNERABLE
|     IDs:  CVE:CVE-2011-3368   OSVDB:76079
|     References:
|     http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2011-3368
|_    http://osvdb.org/76079
```

Esta librería también puede combinarse con acciones `pre-rule` y `post-rule` si necesitas mayor flexibilidad. La documentación en línea de la librería NSE `vulns` se encuentra disponible en <http://nmap.org/nsedoc/lib/vulns.html>.

#### Estados de vulnerabilidad de la librería vulns

La librería NSE `vulns` puede marcar los *hosts* con un estado de explotabilidad, que sirve para indicar a NSE si existen determinadas vulnerabilidades en un *host*.

El siguiente fragmento de la librería `vulns` muestra los estados admitidos y el mensaje de cadena correspondiente utilizado en los informes:

```text
STATE_MSG = {
[STATE.LIKELY_VULN] = 'LIKELY VULNERABLE', [STATE.NOT_VULN] = 'NOT VULNERABLE', [STATE.VULN] = 'VULNERABLE',
[STATE.DoS] = 'VULNERABLE (DoS)', [STATE.EXPLOIT] = 'VULNERABLE (Exploitable)',
[bit.bor(STATE.DoS,STATE.VULN)] = 'VUNERABLE (DoS)', [bit.bor(STATE.EXPLOIT,STATE.VULN)] = 'VULNERABLE (Exploitable)',
}
```

Ten en cuenta que no todos los scripts utilizan internamente la librería `vulns`.

## Escritura de scripts de auditoría de contraseñas por fuerza bruta

La auditoría de contraseñas por fuerza bruta se ha convertido en uno de los puntos fuertes de NSE. La librería `brute` permite a los desarrolladores escribir scripts rápidamente para realizar ataques de fuerza bruta personalizados. Nmap ofrece librerías como `unpwd`, que da acceso a una base de datos flexible de nombres de usuario y contraseñas para personalizar aún más los ataques, y la librería `creds`, que proporciona una interfaz para gestionar las credenciales válidas encontradas.

Esta receta te guiará paso a paso en el proceso de escribir tu script de fuerza bruta con las librerías NSE `brute`, `unpwdb` y `creds` para realizar auditorías de contraseñas por fuerza bruta en aplicaciones web.

### Cómo hacerlo...

Escribamos un script NSE para realizar fuerza bruta contra cuentas de WordPress:

1. Crea el archivo `http-wordpress-brute.nse` y completa las etiquetas de información requeridas:

   ```lua
   description = [[
   performs brute force password auditing against Wordpress CMS/blog installations.
   This script uses the unpwdb and brute libraries to perform password guessing. Any successful guesses arestored using the credentials library.
   Wordpress default uri and form names:
   *     Default uri:<code>wp-login.php</code>
   *     Default uservar: <code>log</code>
   *     Default passvar: <code>pwd</code>
   ]]
   author = 'Paulino Calderon <calderon()websec.mx>'
   license = 'Same as Nmap—See http://nmap.org/book/man-legal.html'
   categories = {'intrusive', 'brute'}
   ```
2. Carga las librerías requeridas:

   ```lua
   local brute = require 'brute'
   local creds = require 'creds'
   local http = require 'http'
   local shortport = require 'shortport'
   local stdnse = require 'stdnse'
   ```
3. Los scripts NSE que usan el motor `brute` necesitan implementar su clase `Driver` de la siguiente manera:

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
4. Creemos las funciones correspondientes relevantes para nuestro script. La función constructora se encarga de leer los argumentos del script y establecer cualquier otra opción que el script pueda necesitar:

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
5. La función `connect` puede dejarse vacía porque, en este caso, no es necesario conectarse a un *socket*; estamos realizando un ataque de auditoría de contraseñas por fuerza bruta contra un servicio HTTP y la librería NSE `http` se encarga de abrir y cerrar los *sockets* necesarios por nosotros:

   ```lua
   connect = function( self ) return true
   end,
   ```
6. La función `disconnect` también puede dejarse vacía para este script por la misma razón:

   ```lua
   disconnect = function( self ) return true
   end,
   ```
7. La función `check` se usa como una comprobación de validez (*sanity check*) antes de iniciar nuestro ataque de contraseñas por fuerza bruta. Ten en cuenta que esta función fue marcada como obsoleta (*deprecated*), y es mejor mover estas comprobaciones a la sección principal de tu script:

   ```lua
   check = function( self )
     local response = http.get( self.host, self.port, self.uri )     stdnse.debug(1, 'HTTP GET %s%s', stdnse.get_hostname(self.host),self.uri)
   -- Comprobar si existe el campo de contraseña
   if ( response.status == 200 and response.body:match('type= [\'']password[\'']')) then
     stdnse.debug(1, 'Initial check passed. Launching brute force attack')
   return true else
     stdnse.debug(1, 'Initial check failed. Password field wasn't found')
   end
   return false
   ```
8. Y finalmente, tenemos la función `login`:

   ```lua
   login = function( self, username, password )
   -- Observa la directiva no_cache
     stdnse.print_debug(2, 'HTTP POST %s%s\n', self.host, self.uri)
     local response = http.post( self.host, self.port, self.uri,
   {no_cache = true }, nil, { [self.options.uservar] = username, [self.options.passvar]= password } )
   -- Esta redirección nos lleva a /wp-admin if response.status == 302 then
   local c = creds.Credentials:new( SCRIPT_NAME, self.host, self.port )
   c:add(username, password, creds.State.VALID ) return true, brute.Account:new( username, password, 'OPEN')
   end
   return false, brute.Error:new( 'Incorrect password' ) end,
   ```
9. Dejamos la sección principal del código para inicializar, configurar e iniciar el motor `brute`:

   ```lua
   action = function( host, port ) local status, result, engine
     local uservar = stdnse.get_script_args('http-wordpress- brute.uservar') or DEFAULT_WP_USERVAR
     local passvar = stdnse.get_script_args('http-wordpress- brute.passvar') or DEFAULT_WP_PASSVAR
     local thread_num = stdnse.get_script_args('http-wordpress- brute.threads') or DEFAULT_THREAD_NUM
     engine = brute.Engine:new( Driver, host, port, { uservar = uservar, passvar = passvar } )
     engine:setMaxThreads(thread_num) engine.options.script_name = SCRIPT_NAME status, result = engine:start()
   return result end
   ```

### Cómo funciona...

La librería `brute` permite a los desarrolladores escribir scripts NSE para realizar auditorías de contraseñas por fuerza bruta. El número de scripts `brute` ha crecido mucho y, actualmente, NSE puede realizar ataques de fuerza bruta contra muchas aplicaciones, servicios y protocolos, como **Apache Jserv**, **Back Orifice**, **Joomla**, **Cassandra**, **Citrix WEM agent XML**, **CICS**, **CVS**, **DNS**, **Domino Console**, **DPAP**, **IBM DB2**, **WordPress**, **FTP**, **HTTP**, **Asterisk IAX2**, **IMAP**, **Informix Dynamic Server**, **IRC**, **iSCSI**, **IPMI RPC**, **LDAP**, **LibreOffice Impress**, **Couchbase Membase**, **RPA Tech Mobile Mouse**, **Metasploit msgrpc**, **Metasploit XMLRPC**, **MongoDB**, **MSSQL**, **MySQL**, **Nessus daemon**, **Netbus**, **Nexpose**, **Nping Echo**, **NJE**, **OpenVAS**, **Oracle**, **pc Anywhere**, **PostgreSQL**, **POP3**, **Redis**, **rlogin**, **rsync**, **rpcap**, **RTSP**, **SIP**, **Samba**, **SMTP**, **SNMP**, **SOCKS**, **SVN**, **Telnet**, **TSO**, **VMware Auth Daemon**, **VNC**, **VTAM screens** y **XMPP**.

Para usar esta librería, necesitamos crear una clase `Driver` y pasarla al motor `brute` como argumento. Cada intento de inicio de sesión creará una nueva instancia de esta clase:

```lua
Driver:login = function( self, username, password )
Driver:check = function( self ) [Deprecated]
Driver:connect = function( self )
Driver:disconnect = function( self )
```

En el script `http-wordpress-brute`, las funciones `connect()` y `disconnect()` devuelven verdadero todo el tiempo porque no era necesario establecer una conexión de antemano, ya que los *sockets* eran gestionados directamente por la librería NSE para peticiones HTTP.

La función `login` debe devolver un booleano para indicar su estado. Si el intento de inicio de sesión tuvo éxito, también debe devolver un objeto `Account`:

```text
brute.Account:new( username, password, 'OPEN')
```

En este script, también estamos almacenando las credenciales usando la librería NSE `creds`. Esto permite que otros scripts NSE accedan a ellas, y los usuarios incluso pueden generar informes adicionales basados en los resultados:

```lua
local c = creds.Credentials:new( SCRIPT_NAME, self.host, self.port ) c:add(username, password, creds.State.VALID )
```

Esta es una característica útil al ejecutar múltiples scripts dirigidos al mismo protocolo, ya que cuando un script añade credenciales, el resto puede realizar llamadas autenticadas dinámicamente aunque no hayamos establecido ninguna credencial en nuestro comando.

### Hay más...

Las librerías NSE `unpwdb` y `brute` tienen varios argumentos de script que los usuarios pueden ajustar para sus ataques de auditoría de contraseñas por fuerza bruta.

Para usar diferentes listas de nombres de usuario y contraseñas, establece los argumentos `userdb` y `passdb`, respectivamente:

```bash
$ nmap -sV --script http-wordpress-brute --script-args userdb=/var/usernames.txt,passdb=/var/passwords.txt <target>
```

Para detenerse tras encontrar una cuenta válida, usa el argumento `brute.firstOnly`:

```bash
$ nmap -sV --script http-wordpress-brute --script-args brute.firstOnly <target>
```

Para establecer un límite de tiempo de espera diferente, usa el argumento `unpwd.timelimit`. Para ejecutarlo indefinidamente, establécelo en `0`:

```bash
$ nmap -sV --script http-wordpress-brute --script-args unpwdb.timelimit=0 <target>
$ nmap -sV --script http-wordpress-brute --script-args unpwdb.timelimit=60m <target>
```

> [!important] Nota importante
> La documentación oficial de estas librerías se puede encontrar en los siguientes sitios:
>
> <http://nmap.org/nsedoc/lib/brute.html>
>
> <http://nmap.org/nsedoc/lib/creds.html>
>
> <http://nmap.org/nsedoc/lib/unpwdb.html>

Consulta el *Apéndice B*, *Opciones de auditoría de contraseñas por fuerza bruta*, para conocer más sobre las opciones de configuración disponibles al realizar ataques de auditoría de contraseñas por fuerza bruta.

## Rastreo de servidores web para detectar vulnerabilidades

Al evaluar la seguridad de aplicaciones web, ciertas comprobaciones deben realizarse sobre cada archivo de un servidor web. Por ejemplo, buscar archivos de respaldo olvidados puede revelar el código fuente de la aplicación o las contraseñas de la base de datos. NSE soporta *web crawling* (rastreo web) para ayudarnos con tareas que requieren una lista de archivos existentes en un servidor web.

Esta receta te mostrará cómo escribir un script NSE que rastreará un servidor web buscando archivos con extensión `.php` y realizará una prueba de inyección mediante la variable `$_SERVER['PHP_SELF']` para encontrar vulnerabilidades de *cross-site scripting* reflejado (*reflected XSS*).

### Cómo hacerlo...

Una tarea habitual que algunos grandes escáneres de seguridad pasan por alto es localizar vulnerabilidades de *cross-site scripting* reflejado en archivos PHP mediante la variable `$_SERVER['PHP_SELF']`. La librería de rastreo web `httpspider` resulta muy útil para automatizar esta tarea. Veamos cómo podemos escribir un script:

1. Crea el archivo de script `http-phpself-xss.nse` y completa las etiquetas de información requeridas:

   ```text
   description=[[
   Crawls a web server and attempts to find PHP files vulnerable to reflected cross site scripting via the variable
   $_SERVER['PHP_SELF'].
   This script crawls the web server to create a list of PHP files and then sends an attack vector/probe to identify PHP_SELF cross site scripting vulnerabilities
   PHP_SELF XSS refers to reflected cross site scripting vulnerabilities caused by the lack of sanitation of the variable
   <code>$_SERVER['PHP_SELF']</code> in PHP scripts. This variable is commonly used in php scripts that display forms and when the script file name is needed.
   Examples of Cross Site Scripting vulnerabilities in the variable
   $_SERVER[PHP_SELF]:
   *http://www.securityfocus.com/bid/37351
   *http://software-security.sans.org/blog/2011/05/02/spot-vuln- percentage
   *http://websec.ca/advisories/view/xss-vulnerabilities-mantisbt- 1.2.x
   The attack vector/probe used is: <code>/''/><script>alert(1)
   </script></code>
   ]]
   author = 'Paulino Calderon <calderon()websec.mx>'
   license = 'Same as Nmap--See http://nmap.org/book/man-legal.html'
   categories = {'fuzzer', 'intrusive', 'vuln'}
   ```
2. Carga las librerías requeridas:

   ```lua
   local http = require 'http'
   local httpspider = require 'httpspider'
   local shortport = require 'shortport'
   local url = require 'url'
   local stdnse = require 'stdnse'
   local vulns = require 'vulns'
   ```
3. Define que el script debe ejecutarse cada vez que encuentre un servidor HTTP con el alias `shortport.http`:

   ```text
   portrule = shortport.http
   ```
4. Escribe la función que recibirá una URI del rastreador y enviará una sonda de inyección:

   ```lua
   local PHP_SELF_PROBE = '/%27%22/%3E%3Cscript%3Ealert(1)%3C/script%3E'
   local probes = {}
   local function launch_probe(host, port, uri)
     local probe_response
     --Evitamos repetir sondas porque el crawler puede encontrar la misma URI más de una vez
       if probes[uri] then return false end
   stdnse.debug(1, '%s:HTTP GET %s%s', SCRIPT_NAME, uri, PHP_SELF_PROBE)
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
   stdnse.debug(3, 'Probe response:\n%s', response.body)
   if string.find(response.body,
   ''\'/><script>alert(1)</script>', 1, true) ~= nil then return true
   end
   return false
   end
   ```
6. En la sección principal del script, añadiremos el código que lee los argumentos del script e inicializa el rastreador `http`:

   ```lua
   action = function(host, port)
   local uri = stdnse.get_script_args(SCRIPT_NAME..'.uri') or '/'
   local timeout = stdnse.get_script_args (SCRIPT_NAME..'.timeout')
   or 10000
   local crawler = httpspider.Crawler:new(host, port, uri, { scriptname = SCRIPT_NAME } )
   crawler:set_timeout(timeout)
   ```
7. Establece la información de la vulnerabilidad:

   ```lua
   local vuln = {
   title = 'Unsafe use of $_SERVER['PHP_SELF'] in PHP files',
   state = vulns.STATE.NOT_VULN, description = [[
   PHP files are not handling safely the variable
   $_SERVER['PHP_SELF'] causing Reflected Cross Site Scripting vulnerabilities.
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
         return stdnse.format_output(true, 'ERROR: %s', r.reason)
       else break end
   end
   local parsed = url.parse(tostring(r.url))
   --Trabajar únicamente con archivos .php
   if ( parsed.path and parsed.path:match('.*.php') ) then
   --El siguiente código de puerto/esquema se tomó de http-backup-finder y es muy práctico =)
   local host, port = parsed.host, parsed.port
   if ( not(port) ) then
     port = (parsed.scheme == 'https') and 443
     port = port or ((parsed.scheme == 'http') and 80)
   end
   local escaped_link = parsed.path:gsub(' ', '%%20')
   if launch_probe(host,port,escaped_link) then
     table.insert(vulnpages,   parsed.scheme..'://'..host..escaped_link..PHP_SELF_PROBE)
   end
   end
   end
   ```
9. Después de esto, nuestra tabla `vulnpages` debería contener nuestra lista de scripts vulnerables. Comprobamos si la tabla contiene al menos un resultado, marcamos el *host* como vulnerable y rellenamos la lista de páginas afectadas en la columna de información adicional:

   ```lua
   if ( #vulnpages > 0 ) then
     vuln.state = vulns.STATE.EXPLOIT
     vulnpages.name = 'Vulnerable files with proof of concept:'
     vuln.extra_info = stdnse.format_output(true, vulnpages)..crawler:getLimitations()
   end
   return vuln_report:make_output(vuln)
   end
   ```
10. Para ejecutar el script, usa el siguiente comando:

   ```bash
   $ nmap -p80 --script http-phpself-xss.nse <target>
   ```
11. Si un archivo PHP es vulnerable a *cross-site scripting* mediante inyección en `$_SERVER['PHP_SELF']`, la salida del script se verá algo así:

   ```text
   PORT STATE SERVICE REASON
   80/tcp open     http  syn-ack
   http-phpself-xss:
   VULNERABLE:
   Unsafe use of $_SERVER['PHP_SELF'] in PHP files
   State: VULNERABLE (Exploitable)
   Description:
   PHP files are not handling safely the variable
   $_SERVER['PHP_SELF'] causing Reflected Cross Site Scripting vulnerabilities.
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

El script `http-phpself-xss` depende de la librería `httpspider`. Esta librería proporciona una interfaz hacia un rastreador web (*web crawler*) que devuelve un iterador sobre las URI descubiertas. Esta librería es extremadamente útil al realizar pruebas de penetración web, ya que reduce el tiempo de ejecución de varias pruebas que de otro modo deberían hacerse manualmente o con una herramienta de terceros.

PHP ofrece a los desarrolladores una variable llamada `$_SERVER['PHP_SELF']` para obtener el nombre de archivo del script PHP en ejecución. Desafortunadamente, es un valor que puede manipularse usando datos proporcionados por el usuario y muchos desarrolladores lo usan de forma insegura en sus scripts, provocando vulnerabilidades de *cross-site scripting* reflejado.

Primero, inicializamos un rastreador web. Establecemos la ruta inicial y el valor de *timeout* (tiempo de espera):

```lua
local timeout = stdnse.get_script_args(SCRIPT_NAME..'.timeout') or 10000
local crawler = httpspider.Crawler:new(host, port, uri, { scriptname
= SCRIPT_NAME } )
crawler:set_timeout(timeout)
```

El comportamiento del rastreador web puede modificarse con los siguientes argumentos de librería:

- `url`: La URL base desde la que iniciar el *spidering* (rastreo).
- `maxpagecount`: El número máximo de páginas a visitar antes de detenerse.
- `useheadfornonwebfiles`: Ahorra ancho de banda usando `HEAD` cuando se encuentra un archivo binario. La lista de archivos que no se tratan como binarios está definida en el archivo `/nselib/data/http-web-file-extensions.lst`.
- `noblacklist`: No carga las reglas de la lista negra (*blacklist*). Esta opción no se recomienda, ya que descargará todos los archivos, incluidos los binarios.
- `withinhost`: Filtra las URI fuera del mismo *host*.
- `withindomain`: Filtra las URI fuera del mismo dominio.

Iteramos por las URI para encontrar archivos con la extensión `.php`:

```lua
while(true) do
  local status, r = crawler:crawl()
  local parsed = url.parse(tostring(r.url))
  if ( parsed.path and parsed.path:match('.*.php') ) then
    ...
  end
end
```

Cada URI con la extensión `.php` se procesa y se envía una sonda de inyección para cada una de ellas usando la función `http.get()`:

```lua
local PHP_SELF_PROBE = '/%27%22/%3E%3Cscript%3Ealert(1)%3C/script%3E' probe_response = http.get(host, port, uri .. PHP_SELF_PROBE)
```

La función `check_probe_response()` simplemente busca el texto inyectado en la respuesta con algo de ayuda de `string.find()`:

```lua
if string.find(response.body, ''\'/><script>alert(1)</script>', 1, true) ~= nil then
  return true
end
return false
```

Tras la ejecución, comprobamos la tabla donde almacenamos las URI vulnerables y las notificamos como información adicional:

```lua
if ( #vulnpages > 0 ) then
vuln.state = vulns.STATE.EXPLOIT
vulnpages.name = 'Vulnerable files with proof of concept:' vuln.extra_info = stdnse.format_output(true, vulnpages)..crawler:getLimitations()
end
return vuln_report:make_output(vuln)
```

Al aprovechar la librería NSE `vulns`, podemos generar el informe de vulnerabilidades automáticamente. Si se hubiera habilitado el modo detallado (*verbosity*), podríamos haber añadido información adicional en la misma tabla.

### Hay más...

Se recomienda que incluyas un mensaje para notificar a los usuarios sobre la configuración utilizada por el rastreador web, ya que podría haberse detenido antes de completar una prueba. La función `crawler:getLimitations()` devolverá una cadena que muestra la configuración del rastreador:

```text
 Spidering limited to: maxdepth=3; maxpagecount=20; withinhost=scanme.nmap.org
```

La documentación oficial de la librería `httpspider` se puede encontrar en <http://nmap.org/nsedoc/lib/httpspider.html>.

## Explotación de vulnerabilidades SMB

NSE permite el prototipado rápido de código de prueba de concepto (*proof-of-concept*, PoC) para explotar una vulnerabilidad gracias a las robustas librerías disponibles para protocolos y aplicaciones. SMB ha sido fuertemente atacado en el pasado debido a la cantidad de vulnerabilidades críticas públicas que salieron a la luz. Dado que Nmap cuenta con una librería para SMB, podemos usarla para crear paquetes especiales y escribir *exploits* fácilmente.

Esta receta te enseñará cómo escribir un script de detección de vulnerabilidades para la tristemente célebre vulnerabilidad de SMB conocida como **EternalBlue (MS17-010)**.

### Cómo hacerlo...

1. Empieza escribiendo los campos obligatorios como `description`, `author`, `license` y `categories`, y cargando las librerías requeridas para SMB y otras tareas comunes:

   ```lua
   local nmap = require 'nmap'
   local smb = require 'smb'
   local vulns = require 'vulns'
   local stdnse = require 'stdnse'
   local string = require 'string'
   ```
2. Crea una función para encapsular el código relacionado con la comprobación de la vulnerabilidad. En esta función, iniciaremos la sesión SMB, nos conectaremos a un recurso compartido (*share*) y enviaremos nuestro comando SMB especialmente diseñado para detectar la vulnerabilidad. En este caso, solo necesitamos crear un paquete personalizado para el comando especial, pero todo lo demás lo gestionará la librería SMB internamente. Podemos iniciar una sesión SMB y conectarnos a un recurso compartido con `smb.start_ex()`:

   ```lua
   local function check_ms17010(host, port, sharename)
     local status, smbstate = smb.start_ex(host, true, true, '\\\\'.. host.ip .. '\\' .. sharename, nil, nil, nil)
     if not status then
       stdnse.debug1('Could not connect to '%s'', sharename)
       return false, string.format('Could not connect to '%s'', sharename)
     else
       -- Estamos conectados y listos para continuar
   ```
3. Ahora necesitas definir la cabecera del paquete SMB. En la cabecera, especificamos el *opcode* (código de operación) del comando y la longitud de los parámetros. En MS17-010, se usa la operación `SMB_COM_TRANSACTION` con un valor de `opcode` igual a `0x25` para provocar una respuesta que difiere entre sistemas parcheados y vulnerables:

   ```lua
       local overrides = {}
       local smb_header, smb_params, smb_cmd
       stdnse.debug1('Connected to share '%s'', sharename)
       overrides['parameters_length'] = 0x10
       --El opcode de SMB_COM_TRANSACTION es 0x25
       smb_header = smb.smb_encode_header(smbstate, 0x25, overrides)
   ```
4. Para construir el cuerpo de nuestro mensaje SMB, usamos la función `string.pack()` de la siguiente manera. Presta mucha atención a la estructura del protocolo y a la *endianness* (orden de bytes) de los mensajes y campos:

   ```text
   smb_params = string.pack('>I2 I2 I2 I2 B B I2 I4 I2 I2 I2 I2 I2 B B I2 I2 I2 I2 I2 I2',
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
         0x0,     -- Reserved (1 byte)
         0x0700,  -- BCC (Length of '\PIPE\')
         0x5c50,  -- \P
         0x4950,  -- IP
         0x455c   -- E\
         )
   ```
5. De manera similar, puedes construir el cuerpo del mensaje de otros *opcodes*. Ahora, usamos `smb_send()` para enviar nuestra cabecera y cuerpo a la sesión SMB que iniciamos:

   ```lua
   local result, err = smb.smb_send(smbstate, smb_header, smb_params, '', overrides)
       if(result == false) then
         stdnse.debug1('There was an error in the SMB_COM_TRANSACTION request')
         return false, err
       end
   ```
6. El estado de respuesta SMB `STATUS_INSUFF_SERVER_RESOURCES` indica que un sistema no está parcheado. Para determinar que un *host* es vulnerable, buscamos ese código de estado en el mensaje de respuesta SMB. Para leer paquetes SMB, usa la función `smb_read()`:

   ```lua
   local result, smb_header, _, _ = smb.smb_read(smbstate)
       if not result then
         stdnse.debug1('Error reading SMB response: %s', smb_header)
         -- puede ocurrir un error si un (H)IPS restablece la conexión
         return false, smb_header
       end
   ```
7. Lo último que hay que hacer es analizar (*parse*) la respuesta y compararla para detectar el código de estado correspondiente a `STATUS_INSUFF_SERVER_RESOURCES`:

   ```lua
       local _ , smb_cmd, err = string.unpack('<c4 B I4', smb_header)
       if smb_cmd == 37 then -- El comando SMB para Trans es 0x25
         stdnse.debug1('Valid SMB_COM_TRANSACTION response received')
         --STATUS_INSUFF_SERVER_RESOURCES indica que la máquina no está parcheada
         if err == 0xc0000205 then
           stdnse.debug1('STATUS_INSUFF_SERVER_RESOURCES response received')
           return true
         elseif err == 0xc0000022 then
           stdnse.debug1('STATUS_ACCESS_DENIED response received. This system is likely patched.')
           return false, 'This system is patched.'
         elseif err == 0xc0000008 then
           stdnse.debug1('STATUS_INVALID_HANDLE response received. This system is likely patched.')
           return false, 'This system is patched.'
         end
         stdnse.debug1('Error code received:%s', stdnse.tohex(err))
       else
         stdnse.debug1('Received invalid command id.')
         return false, string.format('Unexpected SMB response:%s', stdnse.tohex(err))
       end
   ```
8. Para completar nuestro script, completamos nuestra función principal `action` con el informe de detección de vulnerabilidades y llamando a nuestra nueva función `check_ms17010()`:

   ```lua
   action = function(host,port)
     local vuln_status, err
     local vuln = {
       title = 'Remote Code Execution vulnerability in Microsoft SMBv1 servers (ms17-010)',
       IDS = {CVE = 'CVE-2017-0143'},
       risk_factor = 'HIGH',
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
     local sharename = stdnse.get_script_args(SCRIPT_NAME .. '.sharename') or 'IPC$'
     local report = vulns.Report:new(SCRIPT_NAME, host, port)
     vuln.state = vulns.STATE.NOT_VULN
     vuln_status, err = check_ms17010(host, port, sharename)
     if vuln_status then
       stdnse.debug1('This host is missing the patch for ms17-010!')
       vuln.state = vulns.STATE.VULN
     else
       vuln.state = vulns.STATE.NOT_VULN
       vuln.check_results = err
     end
     return report:make_output(vuln)
   end
   ```

### Cómo funciona...

La vulnerabilidad crítica conocida como **EternalBlue** (**MS17-010**) conduce a una **ejecución remota de código** (**RCE**, *Remote Code Execution*) y se propagó rápidamente debido a la cantidad de servicios SMB expuestos. Debido a la complejidad del protocolo, SMB se ha visto afectado por numerosos fallos de seguridad a lo largo de los años. Nmap soporta SMB1/2/3 y dispone de varios scripts NSE para ataques de fuerza bruta, detección de configuración e incluso detección de vulnerabilidades, como se mostró anteriormente.

El script NSE `smb-vuln-ms17-010.nse` usa la librería SMB para iniciar una sesión SMB y conectarse al recurso compartido por defecto `IPC$`. Utiliza el comando SMB `SMB_COM_TRANSACTION` para generar una respuesta específica en sistemas sin parchear que puede usarse para determinar si un *host* es vulnerable o no. Si la respuesta contiene el código de estado `STATUS_INSUFF_SERVER_RESOURCES`, marcamos el *host* como vulnerable y usamos la librería `vulns` para generar el informe de vulnerabilidades:

```text
-- | smb-vuln-ms17-010:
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

Por el momento, la mayoría de los scripts en Nmap solo soportan SMB1. Aunque se ha añadido soporte para SMB2/3 a algunos scripts, aún puedes proteger tus servidores SMB contra ataques deshabilitando SMB1 tal como recomienda Microsoft. La mayoría de los scripts fallarán con errores que no indican que SMB1 no está soportado, frenando así a los *script kiddies*.

Escribir comprobaciones de vulnerabilidades a veces puede ser muy sencillo. Antes de la actualización **Fall Creators Update**, la negociación del protocolo SMB2/3 incluía un campo con la hora exacta de arranque del sistema. Esta información también podía resultar útil para determinar si faltaba un parche que requería reiniciar el equipo. Por ello, se deshabilitó poco después de que se publicara el script `smb2-vuln-uptime.nse`. ¡Experimenta con ataques SMB y vulnerabilidades más recientes para encontrar buenas opciones para Nmap!

---

[← Capítulo 13](13%20-%20Cap%C3%ADtulo%2013%20-%20Escribiendo%20tus%20propios%20scripts%20NSE.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Apéndice A →](15%20-%20Ap%C3%A9ndice%20A%20-%20Opciones%20de%20HTTP%2C%20HTTP%20pipelining%20y%20web%20crawling.md)
