# Capítulo 1: Fundamentos de Nmap

[← Prefacio](00a%20-%20Prefacio.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 2 →](02%20-%20Cap%C3%ADtulo%202%20-%20Familiariz%C3%A1ndose%20con%20la%20familia%20de%20Nmap.md)

**Network Mapper** (**Nmap**) fue publicado originalmente por *Gordon Lyon*, conocido en internet como *Fyodor*, en la célebre revista *Phrack Magazine Vol. 7 Issue 51* (<https://nmap.org/p51-11.html>). Todavía hoy se reconoce como una de las mejores herramientas de reconocimiento de redes y auditoría de seguridad en ciberseguridad. La primera versión pública se presentó como un escáner de puertos avanzado acompañado de un artículo que describía técnicas novedosas para el descubrimiento de puertos, pero desde entonces ha recorrido un largo camino y se ha convertido en mucho más. El propio proyecto Nmap evolucionó hasta convertirse en una familia de herramientas avanzadas de red que incluye proyectos destacados como Ncrack, Ncat, Nping, Zenmap y, integrado en el propio Nmap, el **Nmap Scripting Engine** (**NSE**). La descripción del propio Fyodor en el sitio web oficial es la siguiente:

> «Nmap (Network Mapper) es una utilidad gratuita y de código abierto (bajo licencia) para el descubrimiento de redes y la auditoría de seguridad. Muchos administradores de sistemas y redes también la encuentran útil para tareas como el inventario de red, la gestión de calendarios de actualización de servicios y la monitorización del tiempo de actividad de *hosts* o servicios. Nmap utiliza paquetes IP sin procesar (*raw IP packets*) de formas novedosas para determinar qué *hosts* están disponibles en la red, qué servicios (nombre y versión de la aplicación) ofrecen esos *hosts*, qué sistemas operativos (y versiones de SO) ejecutan, qué tipo de filtros de paquetes o *firewalls* están en uso y decenas de otras características. Fue diseñado para escanear rápidamente redes grandes, pero funciona igual de bien contra *hosts* individuales. Nmap se ejecuta en todos los principales sistemas operativos y dispone de paquetes binarios oficiales para Linux, Windows y Mac OS X.»

La comunidad de Nmap es muy activa, por lo que te animo a mantenerte siempre al día con las últimas versiones estables y parches. Los anuncios y debates tienen lugar en la lista de correo de desarrollo; si deseas contribuir al proyecto, te recomiendo suscribirte en <https://nmap.org/mailman/listinfo/dev>. Hoy en día también existe un repositorio en GitHub que actúa como *mirror* oficial del repositorio de código en Subversion. Para *issues* y *pull requests*, se recomienda crearlos en GitHub y enviar un breve recordatorio a la lista de correo para facilitar su seguimiento y evitar que se pierdan entre el volumen de mensajes.
## Requisitos técnicos

Las siguientes herramientas forman parte oficial del proyecto Nmap y se crearon para resolver tareas habituales de diagnóstico de redes y escaneo de seguridad:

- **Nping** (<https://nmap.org/nping/>) se especializa en la generación personalizada de paquetes de red (*packet crafting*) para diagnóstico y resolución de problemas.
- **Ncrack** (<https://nmap.org/ncrack/>) se centra en el craqueo de autenticación de red y soporta las aplicaciones y protocolos más populares.
- **Ncat** (<https://nmap.org/ncat/>) es una versión mejorada de Netcat que admite cifrado de serie y se puede extender mediante scripts Lua.
- **Zenmap** (<https://nmap.org/zenmap/>) es una interfaz gráfica (GUI) multiplataforma para Nmap centrada en la usabilidad.
- **NSE** (<https://nmap.org/book/nse.html>) toma la información obtenida de los objetivos escaneados y proporciona una interfaz para que los usuarios programen tareas adicionales en Lua.

## Compilación del código fuente de Nmap

A lo largo de este libro utilizarás todas las herramientas del proyecto Nmap, por lo que conviene empezar instalando ahora mismo las versiones más recientes. No trabajaremos con binarios precompilados como simples mortales, sino que los compilaremos a partir del código fuente más reciente disponible en el repositorio oficial. Esta receta muestra cómo descargar la última copia del código fuente desde los repositorios de desarrollo, además de compilar e instalar Nmap y las herramientas relacionadas en un sistema basado en Unix.

Siempre preferimos trabajar con la instantánea más reciente del repositorio porque los paquetes precompilados tardan en prepararse y a menudo nos harían perder parches importantes o nuevos scripts NSE. La siguiente receta muestra el proceso de descarga del código fuente, configuración, compilación, instalación y mantenimiento de una copia actualizada del proyecto Nmap en tu arsenal.

### Preparación

Antes de continuar, necesitas tener instalado el cliente de Subversion. Las plataformas basadas en Unix incluyen un cliente de línea de comandos llamado **Subversion** (**svn**). Para comprobar si ya está instalado en tu sistema, abre una terminal y escribe el siguiente comando:

```bash
$ svn
```

Si el sistema indica que el comando no se encuentra, instala `svn` con tu gestor de paquetes favorito o compílalo desde el código fuente. Las instrucciones para compilar `svn` desde el código fuente quedan fuera del alcance de este libro, pero están ampliamente documentadas en línea. Usa tu buscador preferido para encontrar las instrucciones específicas para tu sistema.

Al compilar Nmap también necesitaremos librerías adicionales, como las cabeceras de desarrollo de **OpenSSL** o el comando `make`. En sistemas basados en Debian, ejecuta el siguiente comando para instalar las dependencias faltantes:

```bash
#apt-get install libssl-dev autoconf make g++ subversion
```

Ten en cuenta que OpenSSL es opcional y que Nmap puede compilarse sin él; sin embargo, sin OpenSSL Nmap quedará limitado, ya que lo emplea para funciones relacionadas con enteros, *hashing* y codificación/decodificación de peticiones SSL para la detección de servicios y NSE.

### Cómo hacerlo...

1. Empieza descargando una copia del código fuente desde el repositorio oficial de Subversion. Para obtener la última rama de desarrollo, utiliza el comando `svn checkout`. Este comando también puede invocarse mediante el alias `co`:

   ```bash
   $svn co https://svn.nmap.org/nmap
   ```
2. Este comando comenzará a descargar y listar los archivos y, al finalizar, mostrará el mensaje **Checked out revision <Revision number>**. Ahora tendrás un nuevo directorio con el código fuente en tu directorio de trabajo actual. Llegado a este punto, deberías tener instaladas todas las dependencias necesarias y estar listo para compilar Nmap mediante el procedimiento estándar de compilación en Unix ejecutando `configure`, `make` y `make install`. Entra en el directorio que contiene el código fuente y empieza con el comando `configure`:

   ```bash
   $./configure
   ```
3. Si el proceso de configuración finaliza correctamente, verás también las opciones de configuración aplicadas:

   ```text
   Configured with: ndiff zenmap nping openssl zlib libssh2 lua ncat
   Configured without: localdirs nmap-update
   Type make (or gmake on some *BSD machines) to compile.
   ```
4. Compila Nmap con `make`:

   ```bash
   $make
   ```
5. Cuando termine de compilar Nmap y el resto de herramientas, encontrarás el binario `nmap` en tu directorio de trabajo actual. Por último, hazlo disponible en todo el sistema instalando Nmap:

   ```bash
   #make install
   ```

   Tras instalar la aplicación, deberías ver el mensaje **NMAP SUCCESSFULLY INSTALLED** y podrás ejecutar Nmap desde cualquier ruta del sistema. Prueba la instalación de Nmap y consulta las técnicas de escaneo y opciones soportadas mediante el comando de ayuda:

   ```bash
   $nmap -h
   ```

### Cómo funciona...

El repositorio `svn`, alojado en <https://svn.nmap.org/nmap>, contiene la última versión de desarrollo de Nmap y ofrece acceso de lectura público para que cualquiera pueda descargar una copia del código fuente. Compilamos el proyecto desde cero para disponer de los últimos parches y funciones. El proceso de instalación descrito en esta receta también instaló Ncat, Zenmap, Ndiff y Nping.

### Hay más...

El proceso de compilación de Nmap es similar al de otras aplicaciones basadas en Unix, pero existen varias variables de tiempo de compilación que se pueden ajustar para personalizar la instalación. Los binarios precompilados son recomendables para quienes no puedan compilar Nmap desde el código fuente. Se recomiendan sistemas basados en Unix debido a ciertas limitaciones de Windows que afectan al rendimiento, descritas en <https://nmap.org/book/inst-windows.html>.

#### Ramas experimentales

Si quieres probar las últimas creaciones del equipo de desarrollo, existe una carpeta llamada `nmap-exp` que contiene varias ramas experimentales del proyecto. No se garantiza que el código almacenado en esta carpeta funcione siempre, ya que los desarrolladores la utilizan como *sandbox*, aunque de vez en cuando se encuentran verdaderas joyas. Estas ramas se alojan en <https://svn.nmap.org/nmap-exp/>.

#### Actualización de tu copia de trabajo local

El proyecto Nmap es bastante activo, sobre todo durante el verano gracias a Google Summer of Code, así que no olvides actualizar con regularidad tu copia instalada. Si conservas una copia de trabajo del repositorio `svn` (<https://svn.nmap.org/nmap>), puedes actualizarla con los siguientes comandos desde tu directorio de trabajo de `svn`:

```bash
$svn up
$make -j4
#make install
```

#### Personalización del proceso de compilación

Si no necesitas las demás utilidades de Nmap, como Nping, Ncat, Ndiff o Zenmap, puedes usar distintas directivas de `configure` para omitir su instalación durante la fase de configuración:

```bash
./configure --without-ndiff
./configure --without-ncat
./configure --without-zenmap
./configure --without-nping
```

Para obtener una lista completa de las directivas de configuración, usa el argumento `--help`:

```bash
$./configure --help
```

#### Paquetes precompilados

Quienes prefieran no configurar un entorno de compilación pueden descargar paquetes precompilados de Nmap para todas las plataformas principales en <https://nmap.org/download.html>. Al trabajar con paquetes precompilados, asegúrate de descargar la última versión para no perder correcciones o mejoras importantes. Esto resulta especialmente relevante en Windows y con el controlador Npcap, que ha recibido mejoras sustanciales.

## Detección de *hosts* en línea

Encontrar *hosts* activos en redes internas o en internet es una tarea habitual entre *pentesters* y administradores de sistemas. Nmap ofrece una mejor detección de *hosts* porque envía más sondas que la petición ICMP *echo request* de la utilidad tradicional `ping`.

Esta receta describe cómo determinar si un *host* está en línea con Nmap.

### Cómo hacerlo...

Lanza un *ping scan* contra un objetivo para comprobar si está en línea con el siguiente comando:

```bash
#nmap -sn <target>
```

Los resultados incluirán todos los *hosts* que respondieron a alguno de los paquetes enviados por Nmap durante el *ping scan*, es decir, las máquinas activas en el segmento de red objetivo o en internet. Nmap interpreta como objetivo cualquier argumento que no reconozca como opción y admite direcciones IPv4/IPv6, nombres de *host* y rangos de red definidos mediante comodines y notación **Classless Inter-Domain Routing** (**CIDR**). Por ejemplo, para escanear la red local `192.168.0.1/24`, puedes ejecutar el siguiente comando:

```bash
#nmap -sn 192.168.0.1/24
Nmap scan report for 192.168.0.1 Host is up (0.0025s latency).
MAC Address: F4:B7:E2:0A:DA:18 (Hon Hai Precision Ind.) Nmap scan report for 192.168.0.2
Host is up (0.0065s latency).
MAC Address: 00:18:F5:0F:AD:01 (Shenzhen Streaming Video Technology Company Limited)
Nmap scan report for 192.168.0.3 Host is up (0.00015s latency).
MAC Address: 9C:2A:70:10:84:BF (Hon Hai Precision Ind.) Nmap scan report for 192.168.0.8
Host is up (0.029s latency).
MAC Address: C8:02:10:39:54:D2 (LG Innotek) Nmap scan report for 192.168.0.10
Host is up (0.0072s latency).
MAC Address: 90:F6:52:EE:77:E9 (Tp-link Technologies) Nmap scan report for 192.168.0.11
Host is up (0.030s latency).
MAC Address: 80:D2:1D:2C:20:55 (AzureWave Technology) Nmap scan report for 192.168.0.18
Host is up (-0.054s latency).
MAC Address: 78:31:C1:C1:9C:0A (Apple)
Nmap scan report for 192.168.0.22 Host is up (0.030s latency).
MAC Address: F0:25:B7:EB:DD:21 (Samsung Electro Mechanics) Nmap scan report for 192.168.0.5
Host is up.
Nmap done: 256 IP addresses (9 hosts up) scanned in 27.86 seconds
```

Los *ping scans* en Nmap también pueden identificar direcciones MAC y fabricantes a partir del identificador de dirección MAC si se ejecutan como usuario privilegiado en redes Ethernet locales.

### Cómo funciona...

La opción `-sn` de Nmap deshabilita el escaneo de puertos y deja habilitada únicamente la fase de descubrimiento de *hosts*, lo que hace que Nmap realice un **ping scan** o **ping sweep**. Según los privilegios, Nmap utiliza distintas técnicas por defecto: envía un paquete `TCP SYN` al puerto `443`, un paquete `TCP ACK` al puerto `80` y peticiones ICMP *echo* y *timestamp* si se ejecuta como usuario privilegiado. Si el usuario que ejecuta Nmap no puede enviar *raw packets*, envía un paquete `SYN` a los puertos `80` y `443` mediante la llamada al sistema `connect()`. También se activa **ARP/Neighbor Discovery** al escanear redes Ethernet locales como usuario privilegiado. Las direcciones MAC y los fabricantes se identifican a partir de las peticiones ARP enviadas durante la fase de ARP/Neighbor Discovery.

### Hay más...

Nmap soporta varias técnicas de descubrimiento de *hosts* y puertos, y sus sondas pueden personalizarse para escanear *hosts* de forma eficaz incluso en los entornos más restringidos. Comprender cómo funcionan estas técnicas de escaneo de red resulta fundamental. Veamos más detalles sobre el descubrimiento de *hosts* con Nmap.

#### Trazado de rutas

Los *ping scans* permiten incluir información de *traceroute* de los objetivos. Utiliza la opción `--traceroute` de Nmap para trazar la ruta desde la máquina que escanea hasta el *host* objetivo:

```bash
$ nmap -sn --traceroute google.com microsoft.com
Nmap scan report for google.com (216.58.193.46) Host is up (0.16s latency).
Other addresses for google.com (not scanned): 2607:f8b0:4012:805::200e
rDNS record for 216.58.193.46: qro01s13-in-f14.1e100.net
TRACEROUTE (using port 443/tcp) HOP RTT     ADDRESS
1     1.28 ms  192.168.0.1
2     ...
3     158.85 ms 10.165.1.9
4     ... 5
6     165.50 ms 10.244.158.13
7     171.18 ms 10.162.0.254
8     175.33 ms 200.79.231.81.static.cableonline.com.mx
(200.79.231.81)
9     183.16 ms 10.19.132.97
10    218.60 ms 72.14.203.70
11    223.35 ms 209.85.240.177
12    242.60 ms 209.85.142.47
13    ...
14    234.79 ms 72.14.233.237
15    235.17 ms qro01s13-in-f14.1e100.net (216.58.193.46)
Nmap scan report for microsoft.com (23.96.52.53) Host is up (0.27s latency).
Other addresses for microsoft.com (not scanned): 23.100.122.175 104.40.211.35 104.43.195.251 191.239.213.197
TRACEROUTE (using port 443/tcp) HOP RTT    ADDRESS
-    Hops 1-9 are the same as for 216.58.193.46 10         183.27 ms 10.19.132.30
11   231.26 ms 206.41.108.25
12   236.77 ms ae5-0.atb-96cbe-1c.ntwk.msn.net (104.44.224.230)
13   226.22 ms be-3-0.ibr01.bn1.ntwk.msn.net (104.44.4.49)
14   226.89 ms be-1-0.ibr02.bn1.ntwk.msn.net (104.44.4.63)
15   213.92 ms be-3-0.ibr02.was05.ntwk.msn.net (104.44.4.26)
16   251.91 ms ae71-0.bl2-96c-1b.ntwk.msn.net (104.44.8.173)
17   ... 19
20   220.70 ms 23.96.52.53
Nmap done: 2 IP addresses (2 hosts up) scanned in 67.85 seconds
```

#### Ejecución de NSE durante el descubrimiento de *hosts*

NSE puede habilitarse durante la fase de descubrimiento de *hosts* para obtener información adicional sobre un objetivo. Como ocurre con cualquier otro script NSE, su ejecución dependerá de la regla **`hostrule`** especificada. Para ejecutar un script NSE sin escanear puertos en nuestros objetivos, omitimos el escaneo de puertos con `-sn` y usamos `--script <file,folder,category>` para seleccionar el script deseado:

```bash
$ nmap -sn --script dns-brute websec.mx
Nmap scan report for websec.mx (54.210.49.18) Host is up.
rDNS record for 54.210.49.18: ec2-54-210-49-18.compute- 1.amazonaws.com
Host script results:
| dns-brute:
|     DNS Brute-force hostnames:
|     ipv6.websec.mx - 54.210.49.18
|     web.websec.mx - 198.58.116.134
|     www.websec.mx - 54.210.49.18
|_    beta.websec.mx - 54.210.49.18
```

Un script NSE interesante para descubrir *hosts* activos en redes es `broadcast-ping`, que utiliza una petición *ping* de *broadcast* para intentar descubrir *hosts* en línea:

```bash
$ nmap -sn --script broadcast-ping 192.168.0.1/24
Pre-scan script results:
| broadcast-ping:
|     IP: 192.168.0.11    MAC: 80:d2:1d:2c:20:55
|     IP: 192.168.0.18    MAC: 78:31:c1:c1:9c:0a
|_    Use --script-args=newtargets to add the results as targets
```

#### Exploración de más técnicas de escaneo para el descubrimiento de *hosts*

Nmap admite varias técnicas de descubrimiento de *hosts* mediante distintos protocolos. Por defecto, la fase de descubrimiento de *hosts* (`nmap -sn <target>`) ejecutada como usuario privilegiado invoca internamente Nmap con las opciones `-PS443 -PA80 -PE -PP`, que corresponden a `TCP SYN` al puerto `443`, `TCP ACK` al puerto `80` y peticiones ICMP *echo* y *timestamp*.

En el [*Capítulo 3*](03%20-%20Cap%C3%ADtulo%203%20-%20Escaneo%20de%20redes.md), *Escaneo de redes*, aprenderás más sobre las siguientes técnicas de *ping scanning* compatibles con Nmap:

- `-PS/PA/PU/PY [portlist]`: descubrimiento TCP SYN/ACK, UDP o SCTP hacia los puertos indicados
- `-PE/PP/PM`: sondas de descubrimiento ICMP *echo*, *timestamp* y *netmask request*
- `-PO [protocol list]`: *ping* de protocolo IP

## Listado de puertos abiertos en un objetivo

Esta receta describe cómo usar Nmap para determinar el estado de los puertos de un objetivo, un proceso utilizado para identificar servicios en ejecución conocido habitualmente como *port scanning*. Esta es una de las tareas en las que Nmap sobresale, por lo que conviene dominar las opciones esenciales relacionadas con el escaneo de puertos.

### Cómo hacerlo...

Para lanzar un escaneo por defecto, lo mínimo imprescindible es un objetivo. Un objetivo puede ser una dirección IP, un nombre de *host* o un rango de red:

```bash
$ nmap scanme.nmap.org
```

Los resultados del escaneo mostrarán toda la información obtenida del *host*, como la dirección IPv4 (e IPv6 si está disponible), el nombre de *reverse DNS* y los puertos relevantes con los nombres de servicio. Todos los puertos listados tienen un estado. Los puertos marcados como abiertos (*open*) o filtrados (*filtered*) revisten especial interés porque representan servicios en ejecución en el *host* objetivo:

```text
Nmap scan report for scanme.nmap.org (45.33.32.156)
Host is up (0.16s latency).
Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
Not shown: 995 closed ports PORT STATE SERVICE
22/tcp    open  ssh 25/tcp filtered smtp 80/tcp open http
9929/tcp  open nping-echo 31337/tcp open   Elite
Nmap done: 1 IP address (1 host up) scanned in 333.35 seconds
```

### Cómo funciona...

El escaneo por defecto de Nmap devuelve una lista de puertos. Además, proporciona el nombre del servicio tomado de una base de datos distribuida con Nmap y el estado de cada uno de los puertos listados.

Nmap clasifica los puertos en los siguientes estados:

- **Open** (*Abierto*): indica que hay un servicio escuchando conexiones en ese puerto.
- **Closed** (*Cerrado*): indica que las sondas se recibieron, pero se concluyó que no hay ningún servicio ejecutándose en ese puerto.
- **Filtered** (*Filtrado*): indica que no hubo señales de que las sondas se recibieran y no se pudo establecer el estado. Esto suele señalar que algún tipo de filtrado está descartando las sondas.
- **Unfiltered** (*No filtrado*): indica que las sondas se recibieron, pero no fue posible determinar el estado.
- **Open/Filtered** (*Abierto/Filtrado*): indica que el puerto está filtrado o abierto, pero no se pudo establecer su estado exacto.
- **Closed/Filtered** (*Cerrado/Filtrado*): indica que el puerto está filtrado o cerrado, pero no se pudo establecer su estado exacto.

Incluso en este escaneo de puertos sencillo, Nmap realiza muchas operaciones en segundo plano que también pueden configurarse. Nmap empieza convirtiendo el nombre de *host* en una dirección IPv4 mediante resolución de nombres DNS. Si deseas usar un servidor DNS distinto, utiliza `--dns-servers` `<serv1[,serv2],...>`, o emplea `-n` para omitir este paso, como se muestra a continuación:

```bash
$ nmap --dns-servers 8.8.8.8,8.8.4.4 scanme.nmap.org
```

Después, ejecuta el proceso de descubrimiento de *hosts* para comprobar si el objetivo está en línea (consulta la receta *Detección de hosts en línea*). Para omitir este paso, usa la opción sin *ping* `-Pn`:

```bash
$ nmap -Pn scanme.nmap.org
```

A continuación, Nmap vuelve a convertir la dirección IPv4 o IPv6 en un nombre de *host* mediante una consulta *reverse DNS*. Usa `-n` para omitir también este paso si no necesitas esa información:

```bash
$ nmap -n scanme.nmap.org
```

El comando anterior lanzará un *SYN stealth scan* o un *TCP connect scan* en función de los privilegios del usuario que ejecute Nmap.

### Hay más...

El escaneo de puertos es una de las funciones más potentes disponibles, y conviene entender las distintas técnicas y opciones que modifican el comportamiento de Nmap durante el escaneo.

#### Usuario privilegiado frente a usuario sin privilegios

Ejecutar el comando de escaneo de puertos más sencillo, `nmap <target>`, como usuario privilegiado lanza por defecto un **SYN stealth scan**, mientras que los usuarios sin privilegios que no pueden crear *raw packets* utilizan la técnica **TCP connect scan**. La diferencia entre ambas técnicas es que un *TCP connect scan* usa la llamada al sistema de alto nivel `connect()` para obtener el estado del puerto, lo que implica completar por entero cada conexión TCP y resulta más lento. Los *SYN stealth scans* emplean *raw packets* para enviar paquetes TCP especialmente diseñados y detectar el estado de los puertos mediante una técnica conocida como **half-open** (medio abierta).

#### Escaneo de rangos de puertos específicos

Definir correctamente los rangos de puertos durante tus escaneos es una tarea habitual al trabajar con Nmap. También puedes aprovecharlo para filtrar máquinas que ejecutan un servicio en un puerto concreto; por ejemplo, localizar todos los servidores SMB con el puerto `445` abierto. Acotar la lista de puertos mejora además el rendimiento, algo clave al escanear múltiples objetivos.

Existen varias formas de utilizar la opción `-p` de Nmap:

- Lista de puertos separados por comas: `$ nmap -p80,443 localhost`
- Rango de puertos indicado con guion: `$ nmap -p1-100 localhost`
- Alias para todos los puertos del `1` al `65535`: `# nmap -p- localhost`
- Puertos específicos por protocolo: `# nmap -pT:25,U:53 <target>`
- Nombre de servicio: `# nmap -p smtp <target>`
- Nombre de servicio con comodines: `# nmap -p smtp* <target>`
- Solo puertos registrados en la base de datos de servicios de Nmap: `# nmap -p[1-65535] <target>`

#### Selección de una interfaz de red

Nmap intenta detectar automáticamente tu interfaz de red activa; sin embargo, existen situaciones en las que esto falla o en las que necesitas seleccionar una interfaz distinta para probar problemas de red. Para forzar a Nmap a escanear mediante otra interfaz de red, usa el argumento `-e`:

```bash
#nmap -e <interface> <target>
#nmap -e eth2 scanme.nmap.org
```

Esto solo es necesario si tienes problemas con scripts de *broadcast* o ves el mensaje **WARNING: Unable to find appropriate interface for system route to**.

#### Más técnicas de escaneo de puertos

En esta receta hemos tratado los dos métodos de escaneo por defecto en Nmap: *SYN stealth scan* y *TCP connect scan*. No obstante, Nmap soporta varias técnicas *más avanzadas de port scanning*. Ejecuta `nmap -h` o visita <https://nmap.org/book/man-port-scanning-techniques.html> para conocerlas a fondo, ya que Fyodor ha documentado su funcionamiento con gran detalle.

#### Especificación de objetivos

Nmap admite varios formatos de objetivos que permiten trabajar con **rangos de direcciones IP**. Lo más habitual es especificar la IP o el *host* del objetivo, pero también permite leer objetivos desde archivos y rangos, e incluso generar una lista de objetivos aleatorios, como veremos más adelante.

Cualquier argumento que no sea una opción válida se interpreta como un objetivo. Esto permite indicar a Nmap que escanee más de un rango en un único comando, como en el siguiente ejemplo:

```bash
# nmap -p25,80 -O -T4 192.168.1.1/24 scanme.nmap.org/24
```

Existen varias formas de especificar rangos IP en Nmap:

- Especificación de múltiples *hosts*
- Direccionamiento por rangos de octetos (también admite comodines)
- Notación CIDR

Para escanear las direcciones IP `192.168.1.1`, `192.168.1.2` y `192.168.1.3`, se puede usar el siguiente comando:

```bash
$ nmap 192.168.1.1 192.168.1.2 192.168.1.3
```

También podemos especificar rangos de octetos usando `-`. Por ejemplo, para escanear los *hosts* `192.168.1.1`, `192.168.1.2` y `192.168.1.3`, podemos emplear la expresión `192.168.1.1-3`:

```bash
$ nmap 192.168.1.1-3
```

La **notación de rango de octetos** también admite comodines, de modo que podemos escanear desde `192.168.1.0` hasta `192.168.1.255` con la expresión `192.168.1.*`:

```bash
$ nmap 192.168.1.*
```

#### Exclusión de *hosts* en los escaneos

Además, puedes excluir *hosts* de los rangos especificando la opción `--exclude`, como se muestra a continuación:

```bash
$ nmap 192.168.1.1-255 --exclude 192.168.1.1
$ nmap 192.168.1.1-255 --exclude 192.168.1.1,192.168.1.2
```

Como alternativa, puedes escribir la lista de exclusiones en un archivo y pasarla mediante la opción `--exclude-file`:

```bash
$ cat dontscan.txt
192.168.1.1
192.168.1.254
$ nmap --exclude-file dontscan.txt 192.168.1.1-255
```

#### Notación CIDR para objetivos

La notación CIDR (pronunciada *cider* en inglés) es un método compacto para especificar direcciones IP y sus sufijos de enrutamiento. Esta notación ganó popularidad por su granularidad frente al direccionamiento con clases, ya que permite máscaras de subred de longitud variable.

La notación CIDR se compone de una dirección IP y un sufijo de red. El sufijo de red o de IP representa el número de bits de red. Las direcciones IPv4 tienen 32 bits, por lo que la parte de red puede estar entre 0 y 32. Los sufijos más frecuentes son `/8`, `/16`, `/24` y `/32`.

Para visualizarlo, observa las siguientes equivalencias entre CIDR y máscara de red:

- `/8`: `255.0.0.0`
- `/16`: `255.255.0.0`
- `/24`: `255.255.255.0`
- `/32`: `255.255.255.255`

Por ejemplo, `192.168.1.0/24` representa las 256 direcciones IP comprendidas entre `192.168.1.0` y `192.168.1.255`. `50.116.1.121/8` representa todas las direcciones IP entre `50.0-255.0-255.0-255`. El sufijo `/32` también es válido y representa una única dirección IP.

La notación CIDR también sirve para especificar objetivos. Para escanear los 256 *hosts* de `192.168.1.0-255` con notación CIDR, necesitas el sufijo `/24`:

```bash
$ nmap 192.168.1.0/24
```

#### Trabajo con listas de objetivos

En muchas ocasiones necesitarás trabajar con múltiples objetivos y escribirlos uno por uno en la línea de comandos no resulta práctico. Por suerte, Nmap permite cargar objetivos desde un archivo externo. Escribe la lista de objetivos en un archivo, separados por saltos de línea, tabulaciones o espacios:

```bash
$cat targets.txt
192.168.1.23
192.168.1.12
```

Para cargar los objetivos desde el archivo `targets.txt`, utiliza la opción `-iL <filename>` de Nmap:

```bash
$ nmap -iL targets.txt
```

> [!important] Nota importante
> Esta función puede combinarse con cualquier opción o método de escaneo, excepto las reglas de exclusión definidas con `--exclude` o `--exclude-file`. Las opciones `--exclude` y `--exclude-file` se ignoran cuando se utiliza `-iL`.

También puedes combinar distintos formatos de objetivos dentro del mismo archivo. En el siguiente archivo especificamos una dirección IP y un rango IP juntos:

```bash
$ cat targets.txt
192.168.1.1
192.168.1.20-30
```

Puedes añadir comentarios en tu lista de objetivos iniciando la línea con el carácter `#`:

```bash
$ cat targets.txt
# FTP servers 192.168.10.3
192.168.10.7
192.168.10.11
```

## *Fingerprinting* de sistemas operativos y servicios en ejecución en un objetivo

La **detección de versiones** y la **detección de sistemas operativos** son dos de las funciones más potentes de Nmap. Nmap destaca por contar con las bases de datos de huellas (*fingerprints*) de sistemas operativos y servicios más completas, enriquecidas a lo largo de los años por millones de usuarios. Conocer el sistema operativo y la versión exacta del software de un servicio resulta muy valioso para identificar vulnerabilidades de seguridad o supervisar redes en busca de cambios no autorizados. El *fingerprinting* de servicios también puede revelar información adicional sobre un objetivo, como módulos disponibles, última fecha de actualización, versión de base de datos y, en ocasiones, datos adicionales de protocolo.

Esta receta muestra cómo realizar *fingerprinting* del sistema operativo y de los servicios en ejecución en un *host* remoto con Nmap.

### Cómo hacerlo...

1. Para habilitar la detección de servicios, añade la opción `-sV` de Nmap a tu comando de escaneo de puertos:

   ```bash
   $ nmap -sV <target>
   ```
2. La opción `-sV` añade una columna adicional llamada `VERSION` que muestra la versión concreta del software. La información complementaria aparece entre paréntesis:

   ```bash
   $ nmap -sV scanme.nmap.org
   Nmap scan report for scanme.nmap.org (45.33.32.156) Host is up (1.4s latency).
   Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
   Not shown: 994 closed ports
   PORT     STATE      SERVICE  VERSION
   22/tcp    open      ssh    OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.3
   (Ubuntu Linux; protocol 2.0) 25/tcp   filtered smtp
   80/tcp    open  http  Apache httpd 2.4.7 ((Ubuntu)) 514/tcp   filtered shell
   9929/tcp   open  nping-echo Nping echo 31337/tcp open  tcpwrapped
   Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
   Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
   Nmap done: 1 IP address (1 host up) scanned in 137.71 seconds
   ```
3. Para habilitar la detección de sistema operativo, añade la opción `-O` de Nmap a tu comando de escaneo. Ten en cuenta que la detección de sistema operativo requiere ejecutar Nmap como usuario privilegiado:

   ```bash
   # nmap -O <target>
   ```
4. El resultado incluirá ahora la información del sistema operativo al final de la lista de puertos:

   ```bash
   # nmap -O scanme.nmap.org
   Nmap scan report for scanme.nmap.org (45.33.32.156)
   Host is up (0.25s latency).
   Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
   Not shown: 994 closed ports
   PORT      STATE   SERVICE
   22/tcp   open     ssh
   25/tcp   filtered smtp
   80/tcp   open     http
   514/tcp  filtered shell
   9929/tcp open    nping-echo
   31337/tcp open  Elite
   Device type: WAP|general purpose|storage-misc
   Running (JUST GUESSING): Actiontec embedded (99%), Linux 2.4.X|3.X (99%), Microsoft Windows 7|2012|XP (96%), BlueArc embedded (91%)
   OS CPE: cpe:/h:actiontec:mi424wr-gen3i cpe:/o:linux:linux_kernel cpe:/o:linux:linux_kernel:2.4.37 cpe:/o:linux:linux_kernel:3.2 cpe:/o:microsoft:windows_7 cpe:/o:microsoft:windows_server_2012
   cpe:/o:microsoft:windows_xp::sp3 cpe:/h:bluearc:titan_2100 Aggressive OS guesses: Actiontec MI424WR-GEN3I WAP (99%), DD-WRT v24-sp2 (Linux 2.4.37) (98%), Linux 3.2 (98%), Microsoft Windows
   7 or Windows Server 2012 (96%), Microsoft Windows XP SP3 (96%),
   BlueArc Titan 2100 NAS device (91%)
   No exact OS matches for host (test conditions non-ideal).
   OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
   Nmap done: 1 IP address (1 host up) scanned in 114.03 seconds
   ```

### Cómo funciona...

La opción `-sV` de Nmap activa la detección de servicios, que devuelve información adicional sobre el servicio y su versión. La detección de servicios es una de las prestaciones más apreciadas de Nmap por su utilidad en múltiples escenarios, como identificar vulnerabilidades de seguridad, verificar qué servicio escucha en un puerto determinado o comprobar si un parche o paquete de actualización se ha aplicado correctamente.

Esta función envía varias sondas definidas en el archivo `nmap-service-probes` a la lista de puertos abiertos detectados. Las sondas se eligen según la probabilidad de identificar un servicio en función del número de puerto y de una puntuación que refleja la rareza del servicio.

> [!important] Nota importante
> Si te interesa el funcionamiento interno, encontrarás documentación muy detallada sobre el modo de detección de servicios y el formato de sus archivos en <https://nmap.org/book/vscan.html>.

De forma similar, la opción `-O` indica a Nmap que intente detectar el sistema operativo enviando varias sondas mediante los protocolos TCP, UDP e ICMP contra puertos abiertos y cerrados. El modo de detección de SO es muy potente gracias a la comunidad de usuarios de Nmap, que aporta *fingerprints* capaces de identificar una gran variedad de sistemas, incluidos *routers* domésticos, cámaras web IP, sistemas operativos y muchos otros dispositivos de hardware. Ten presente que la detección de SO requiere *raw packets*, por lo que Nmap debe ejecutarse en modo privilegiado.

> [!important] Nota importante
> La documentación completa de las pruebas y sondas enviadas durante la detección de SO está disponible en <https://nmap.org/book/osdetect-methods.html>.

Nmap emplea **Common Platform Enumeration** (**CPE**) como esquema de nomenclatura para la detección de servicios y sistemas operativos. Esta convención se utiliza en la industria de la seguridad de la información para identificar paquetes, plataformas y sistemas.

### Hay más...

Las opciones de escaneo para la detección de sistema operativo y versiones se pueden personalizar a fondo y resultan muy útiles para ajustar el rendimiento. Veamos algunas opciones adicionales de Nmap relacionadas con estos modos de escaneo.

#### Aumento de la intensidad de detección de versiones para detectar servicios poco comunes

Puedes aumentar o reducir las sondas que se envían durante la detección de versiones modificando el nivel de intensidad del escaneo con el parámetro `--version-intensity <level from 0 to 9>`:

```bash
$ nmap -sV --version-intensity 9 <target>
```

Esta opción de Nmap resulta muy eficaz frente a servicios que escuchan en puertos no predeterminados por cambios de configuración o servicios muy poco comunes que normalmente se omitirían durante un escaneo.

#### Modo de detección agresiva

Nmap cuenta con el parámetro especial `-A` para activar el modo de detección agresiva. Este modo habilita la detección de SO (`-O`), la detección de versiones (`-sV`), el escaneo con scripts (`-sC`) y *traceroute* (`--traceroute`). Envía un gran número de sondas diseñadas específicamente, por lo que tiene más probabilidades de ser detectado, pero aporta abundante información valiosa sobre el objetivo. Puedes probar la detección agresiva con el siguiente comando:

```bash
# nmap -A <target>
Nmap scan report for scanme.nmap.org (45.33.32.156) Host is up (0.071s latency).
Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
Not shown: 994 closed ports
PORT STATE SERVICE    VERSION
22/tcp    open  ssh   OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.3 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey:
|    1024 ac:00:a0:1a:82:ff:cc:55:99:dc:67:2b:34:97:6b:75 (DSA)
|    2048 20:3d:2d:44:62:2a:b0:5a:9d:b5:b3:05:14:c2:a6:b2 (RSA)
|_   256 96:02:bb:5e:57:54:1c:4e:45:2f:56:4c:4a:24:b2:57 (ECDSA)
25/tcp     filtered smtp
80/tcp     open  http      Apache httpd 2.4.7 ((Ubuntu))
|_http-server-header: Apache/2.4.7 (Ubuntu)
|_http-title: Go ahead and ScanMe! 514/tcp  filtered shell
9929/tcp  open nping-echo Nping echo 31337/tcp open         tcpwrapped
Device type: WAP|general purpose|storage-misc
Running (JUST GUESSING): Actiontec embedded (98%), Linux 2.4.X|3.X (98%), Microsoft Windows 7|2012|XP (96%), BlueArc embedded (91%) OS CPE: cpe:/h:actiontec:mi424wr-gen3i cpe:/o:linux:linux_kernel cpe:/o:linux:linux_kernel:2.4.37 cpe:/o:linux:linux_kernel:3.2 cpe:/o:microsoft:windows_7 cpe:/o:microsoft:windows_server_2012
cpe:/o:microsoft:windows_xp::sp3 cpe:/h:bluearc:titan_2100 Aggressive OS guesses: Actiontec MI424WR-GEN3I WAP (98%), DD-WRT v24-sp2 (Linux 2.4.37) (98%), Linux 3.2 (98%), Microsoft Windows 7 or Windows Server 2012 (96%), Microsoft Windows XP SP3 (96%), BlueArc Titan 2100 NAS device (91%)
No exact OS matches for host (test conditions non-ideal). Network Distance: 2 hops
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel TRACEROUTE (using port 80/tcp)
HOP RTT    ADDRESS
1     0.08 ms 192.168.254.2
2     0.03 ms scanme.nmap.org (45.33.32.156)
OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 208.05 seconds
```

#### Configuración de la detección de SO

Si la detección de sistema operativo falla, puedes usar `--osscan-guess` para forzar a Nmap a estimar el SO:

```bash
# nmap -O --osscan-guess <target>
```

Para lanzar la detección de SO únicamente cuando las condiciones de escaneo sean ideales, utiliza `--osscan-limit`:

```bash
# nmap -O --osscan-limit <target>
```

#### Detección de SO en modo detallado (*verbose*)

Prueba la detección de SO en modo *verbose* para ver información adicional sobre el objetivo, como los valores de los números de secuencia TCP e IP ID:

```bash
# nmap -O -v <target>
```

El número de secuencia IP ID aparece bajo la etiqueta **IP ID Sequence Generation**. Ten en cuenta que los números de secuencia IP ID incrementales pueden aprovecharse mediante técnicas de escaneo de puertos como el **idle scan**, que utiliza este valor para predecir si un servicio está abierto al suplantar el origen real de la conexión:

```bash
# nmap -O -v 192.168.0.1
Initiating Ping Scan at 11:14 Scanning 192.168.0.1 [4 ports]
Completed Ping Scan at 11:14, 0.00s elapsed (1 total hosts) Initiating Parallel DNS resolution of 1 host. at 11:14
Completed Parallel DNS resolution of 1 host. at 11:14, 0.02s elapsed
Initiating SYN Stealth Scan at 11:14 Scanning 192.168.0.1 [1000 ports] Discovered open port 80/tcp on 192.168.0.1
Completed SYN Stealth Scan at 11:14, 13.80s elapsed (1000 total ports)
Initiating OS detection (try #1) against 192.168.0.1 Retrying OS detection (try #2) against 192.168.0.1 Nmap scan report for 192.168.0.1
Host is up (0.11s latency). Not shown: 998 closed ports PORT   STATE   SERVICE
80/tcp     open  http 514/tcp filtered shell
Device type: WAP|general purpose|storage-misc
Running (JUST GUESSING): Actiontec embedded (99%), Linux 2.4.X|3.X (99%), Microsoft Windows 7|2012|XP (96%), BlueArc embedded (91%) OS CPE: cpe:/h:actiontec:mi424wr-gen3i cpe:/o:linux:linux_kernel cpe:/o:linux:linux_kernel:2.4.37 cpe:/o:linux:linux_kernel:3.2 cpe:/o:microsoft:windows_7 cpe:/o:microsoft:windows_server_2012 cpe:/o:microsoft:windows_xp::sp3 cpe:/h:bluearc:titan_2100 Aggressive OS guesses: Actiontec MI424WR-GEN3I WAP (99%), DD-WRT v24-sp2 (Linux 2.4.37) (98%), Linux 3.2 (97%),
Microsoft Windows 7 or Windows Server 2012 (96%), Microsoft Windows XP SP3 (96%),
BlueArc Titan 2100 NAS device (91%)
No exact OS matches for host (test conditions non-ideal). TCP Sequence Prediction: Difficulty=259 (Good luck!)
IP ID Sequence Generation: Incremental
Read data files from: /usr/local/bin/../share/nmap
OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 32.40 seconds
Raw packets sent: 1281 (59.676KB) | Rcvd: 1249 (50.520KB)
```

#### Envío de nuevos *fingerprints* para detección de SO y servicios

La precisión de los resultados de Nmap proviene de una base de datos recopilada a lo largo de los años mediante las aportaciones de los usuarios. Mantener esta base de datos actualizada es muy valioso. Nmap te avisará cuando encuentre una firma desconocida y te invitará a colaborar con el proyecto enviando el sistema operativo, dispositivo o servicio sin identificar.

Dedica un momento a enviar tus contribuciones, ya que las capacidades de detección de Nmap dependen directamente de estas bases de datos. Visita <https://nmap.org/cgi-bin/submit.cgi?> para enviar nuevos *fingerprints* o correcciones.

## Uso de scripts NSE contra un *host* objetivo

El proyecto Nmap incorporó una función llamada Nmap Scripting Engine que permite a los usuarios ampliar las capacidades de Nmap mediante scripts en Lua. Los scripts NSE son muy potentes y se han convertido en uno de los puntos fuertes de Nmap, abarcando desde detección avanzada de versiones hasta explotación de vulnerabilidades. Actualmente existen más de 600 scripts que ayudan a realizar una amplia variedad de tareas a partir de la información obtenida en el escaneo. Mediante reglas de *host* y puerto, incluso pueden configurarse para ejecutarse sin escanear puertos en el objetivo, algo muy práctico en tareas de reconocimiento.

Esta receta describe cómo ejecutar scripts NSE y las distintas opciones disponibles para configurar su ejecución.

### Cómo hacerlo...

Habilita el **escaneo con scripts** (*script scan*) con la opción `-sC` de Nmap. Este modo selecciona todos los scripts NSE pertenecientes a la categoría `default` y los ejecuta contra nuestros objetivos en función de sus reglas de *host* y puerto:

```bash
$ nmap -sC <target>
$ nmap -sC scanme.nmap.org
Nmap scan report for scanme.nmap.org (45.33.32.156)
Host is up (0.14s latency).
Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
Not shown: 995 closed ports
PORT       STATE      SERVICE
22/tcp     open       ssh
| ssh-hostkey:
|     1024 ac:00:a0:1a:82:ff:cc:55:99:dc:67:2b:34:97:6b:75 (DSA)
|     2048 20:3d:2d:44:62:2a:b0:5a:9d:b5:b3:05:14:c2:a6:b2 (RSA)
|_    256 96:02:bb:5e:57:54:1c:4e:45:2f:56:4c:4a:24:b2:57 (ECDSA)
25/tcp     filtered smtp 80/tcp  open  http
|_http-title: Go ahead and ScanMe! 9929/tcp open  nping-echo 31337/tcp open  Elite
Nmap done: 1 IP address (1 host up) scanned in 24.42 seconds
```

En este caso, los resultados incluyeron la salida de los scripts `ssh-hostkey` y `http-title`. Cuando un script se ejecuta y encuentra información adicional, incluye sus resultados en la salida. Es probable que Nmap ejecute más scripts de los que aparecen en pantalla, pero los scripts NSE solo muestran salida cuando obtienen resultados.

### Cómo funciona...

La opción `-sC` de Nmap activa el modo de escaneo con scripts, lo que indica a Nmap que seleccione los scripts predeterminados y los ejecute si se cumple la regla de *host* o de puerto.

Los scripts NSE se dividen en las siguientes categorías:

- **auth**: scripts relacionados con la autenticación de usuarios.
- **broadcast**: una categoría muy interesante de scripts que emplean peticiones de *broadcast* para recopilar información.
- **brute**: scripts que realizan ataques de auditoría de contraseñas por fuerza bruta.
- **default**: scripts que se ejecutan al lanzar un escaneo con scripts (`-sC`). Los scripts de esta categoría se consideran seguros y no intrusivos.
- **discovery**: scripts relacionados con el descubrimiento de *hosts* y servicios.
- **dos**: scripts relacionados con ataques de denegación de servicio (*denial-of-service*).
- **exploit**: scripts que explotan vulnerabilidades de seguridad.
- **external**: scripts que dependen de un servicio de terceros.
- **fuzzer**: scripts NSE centrados en *fuzzing*.
- **intrusive**: scripts que podrían provocar caídas o generar mucho ruido de red; pertenecen a esta categoría los scripts que los administradores de sistemas suelen considerar intrusivos.
- **malware**: scripts relacionados con la detección de *malware*.
- **safe**: scripts considerados seguros en cualquier situación.
- **version**: scripts utilizados para el versionado avanzado de servicios.
- **vuln**: scripts relacionados con vulnerabilidades de seguridad.

### Hay más...

Veamos algunas opciones de Nmap necesarias para personalizar NSE. Algunos scripts requieren una configuración adecuada, por lo que conviene familiarizarse con todas las opciones de NSE.

#### Argumentos de scripts NSE

El parámetro `--script-args` de Nmap sirve para establecer argumentos en los scripts NSE. Por ejemplo, si quieres definir el argumento `useragent` de la librería HTTP, añade el siguiente parámetro:

```bash
$ nmap --script http-title --script-args http.useragent="Mozilla 4.20" <target>
```

Una función poco conocida son los alias de argumentos de scripts. Puedes usar alias al pasar argumentos a scripts NSE. Por ejemplo, supongamos que estás configurando el argumento `path` del script de la siguiente forma:

```bash
$ nmap -p80 --script http-trace --script-args http-trace.path <target>
```

En su lugar, puedes escribir simplemente lo siguiente:

```bash
$ nmap -p80 --script http-trace --script-args path <target>
```

Aunque en este ejemplo concreto no ahorres demasiado texto, resulta muy útil en comandos más largos y complejos.

#### Selección de scripts

Los usuarios pueden seleccionar scripts específicos al escanear mediante la opción `--script <filename or path/folder/category/expression>` de Nmap:

```bash
$nmap --script <filename or path/folder/category/expression> <target>
```

Por ejemplo, el comando para ejecutar el script NSE `dns-brute` es el siguiente:

```bash
$nmap --script dns-brute <target>
```

NSE también permite ejecutar varios scripts de forma simultánea separándolos con comas:

```bash
$ nmap --script http-headers,http-title scanme.nmap.org
Nmap scan report for scanme.nmap.org (74.207.244.221) Host is up (0.096s latency).
Not shown: 995 closed ports PORT STATE SERVICE
22/tcp    open  ssh 25/tcp filtered smtp 80/tcp  open  http
| http-headers:
|     Date: Mon, 24 Oct 2011 07:12:09 GMT
|     Server: Apache/2.2.14 (Ubuntu)
|     Accept-Ranges: bytes
|     Vary: Accept-Encoding
|     Connection: close
|     Content-Type: text/html
|
|_    (Request type: HEAD)
|_http-title: Go ahead and ScanMe! 646/tcp  filtered ldp
9929/tcp open   nping-echo
```

Además, los scripts NSE pueden seleccionarse por categoría, expresión o carpeta. Por ejemplo, puedes hacer lo siguiente:

- Ejecutar todos los scripts de la categoría `vuln` con el siguiente comando:

  ```bash
  $ nmap -sV --script vuln <target>
  ```
- Ejecutar todos los scripts de las categorías `version` o `discovery` con una lista de categorías separadas por comas:

  ```bash
  $ nmap -sV --script="version,discovery" <target>
  ```
- Aplicar selecciones negativas, como ejecutar todos los scripts excepto los de la categoría `exploit`, mediante la expresión `not`:

  ```bash
  $ nmap -sV --script "not exploit" <target>
  ```
- Ejecutar todos los scripts HTTP cuyo nombre siga el patrón `http-<algo>` excepto `http-brute` y `http-slowloris`, combinando el comodín `*` y las expresiones `and`, `or` y `not`:

  ```bash
  $ nmap -sV --script "(http-*) and not(http-slowloris or http- brute)" <target>
  ```

Las expresiones son muy prácticas porque permiten una selección granular de scripts, como se aprecia en el ejemplo anterior.

#### Depuración de scripts NSE

Para depurar scripts NSE, utiliza `--script-trace`. Esto habilita una traza de ejecución del script que facilita el diagnóstico. Recuerda que en ocasiones necesitarás subir el nivel de depuración con `-d[1-9]` para encontrar la causa raíz del problema:

```bash
$ nmap -sC --script-trace <target>
$ nmap --script http-headers --script-trace scanme.nmap.org
NSOCK INFO [18.7370s] nsock_trace_handler_callback(): Callback: CONNECT SUCCESS for EID 8 [45.33.32.156:80]
NSE: TCP 192.168.0.5:47478 > 45.33.32.156:80 | CONNECT NSE: TCP 192.168.0.5:47478 > 45.33.32.156:80 | 00000000:
48 45 41 44 20 2f 20 48 54 54 50 2f 31 2e 31 0d HEAD / HTTP/1.1
00000010: 0a 43 6f 6e 6e 65 63 74 69 6f 6e 3a 20 63 6c 6f
Connection: clo
00000020: 73 65 0d 0a 55 73 65 72 2d 41 67 65 6e 74 3a 20 se
User- Agent:
00000030: 4d 6f 7a 69 6c 6c 61 2f 35 2e 30 20 28 63 6f 6d
Mozilla/5.0 (com
00000040: 70 61 74 69 62 6c 65 3b 20 4e 6d 61 70 20 53 63 patible;
Nmap Sc
00000050: 72 69 70 74 69 6e 67 20 45 6e 67 69 6e 65 3b 20 ripting
Engine;
00000060: 68 74 74 70 73 3a 2f 2f 6e 6d 61 70 2e 6f 72 67
https://nmap.org
00000070: 2f 62 6f 6f 6b 2f 6e 73 65 2e 68 74 6d 6c 29 0d
/book/nse.html)
00000080: 0a 48 6f 73 74 3a 20 73 63 61 6e 6d 65 2e 6e 6d    Host:
scanme.nm
00000090: 61 70 2e 6f 72 67 0d 0a 0d 0a     ap.org [Output removed to save space]Nmap scan report for scanme.nmap.org (45.33.32.156)
Host is up (0.14s latency).
Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
Not shown: 995 closed ports PORT STATE SERVICE
22/tcp     open  ssh 25/tcp filtered smtp 80/tcp open  http
| http-headers:
|     Date: Sun, 24 Apr 2016 19:52:13 GMT
|     Server: Apache/2.4.7 (Ubuntu)
|     Accept-Ranges: bytes
|     Vary: Accept-Encoding
|     Connection: close
|     Content-Type: text/html
|
|_    (Request type: HEAD) 9929/tcp   open  nping-echo 31337/tcp open  Elite
Nmap done: 1 IP address (1 host up) scanned in 18.89 seconds
```

#### Adición de nuevos scripts

A menudo querrás probar scripts que no vienen incluidos oficialmente con Nmap. Para probar scripts nuevos, solo tienes que copiarlos a tu carpeta de scripts dentro del directorio de Nmap y ejecutar el siguiente comando para actualizar la base de datos de scripts:

```bash
# nmap --script-updatedb
```

Tras actualizar la base de datos de scripts, solo tienes que seleccionarlos como de costumbre con la opción `--script`. También puedes ejecutar scripts sin incluirlos en la base de datos pasando su ruta relativa o absoluta como argumento:

```bash
# nmap --script /root/loot/non-official.nse <target>
```

He creado un repositorio en GitHub en <https://github.com/cldrn/nmap-nse-scripts> para recopilar todos los scripts NSE no oficiales que, por distintos motivos, no forman parte oficial de Nmap. Hay scripts para todo tipo de software y dispositivos. Que un script no sea oficial no significa necesariamente que no funcione. Te recomiendo descargar una copia para ampliar tu arsenal de scripts.

## Escaneo de objetivos aleatorios en internet

Nmap incluye una función muy interesante que permite lanzar escaneos contra objetivos aleatorios en internet con fines de investigación. Aunque no es recomendable (y en algunos países es ilegal) lanzar escaneos agresivos a ciegas, puedes generar una muestra de *hosts* aleatorios al investigar *hosts* expuestos en internet.

Esta receta muestra cómo generar *hosts* aleatorios como objetivos para tus escaneos con Nmap.

### Cómo hacerlo...

1. Para generar una lista aleatoria de *n* *hosts* objetivo, utiliza el siguiente comando de Nmap:

   ```bash
   $ nmap -iR <n>
   ```

   Por ejemplo, para generar una lista de 100 *hosts*, usa lo siguiente:

   ```bash
   $ nmap -iR 100
   ```
2. Ahora comprobemos cuán habitual es ICMP en servidores remotos. Lancemos un descubrimiento de *hosts* contra tres objetivos aleatorios:

   ```bash
   $ nmap -sn -iR 3
   Nmap scan report for host86-190-227-45.wlms-broadband.com (86.190.227.45)
   Host is up (0.000072s latency).
   Nmap scan report for 126.182.245.207
   Host is up (0.00023s latency).
   Nmap scan report for 158.sub-75-225-31.myvzw.com (75.225.31.158) Host is up (0.00017s latency).
   Nmap done: 3 IP addresses (3 hosts up) scanned in 0.78 seconds
   ```

### Cómo funciona...

La opción `-iR 3` indica a Nmap que genere tres direcciones IP externas y las utilice como objetivos en el escaneo. Esta asignación de objetivos puede combinarse con cualquiera de las opciones habituales de escaneo.

Aunque se trata de una función útil para la investigación en internet, te recomiendo actuar con cautela al usar esta *flag*. Nmap no tiene control sobre las direcciones IP externas que genera; esto significa que la lista generada podría incluir una máquina crítica sometida a monitorización estricta. Para evitar problemas, utiliza esta función con criterio.

### Hay más...

Puedes hacer que Nmap genere un número ilimitado de direcciones IP y se ejecute de forma indefinida con la opción `-iR 0`:

```bash
$ nmap -iR 0
```

Por ejemplo, para localizar recursos compartidos NFS aleatorios en línea, podrías ejecutar el siguiente comando:

```bash
$ nmap -p2049 --open -iR 0
```

#### Aspectos legales del escaneo de puertos

Escanear puertos sin autorización no suele ser bien recibido e incluso es ilegal en algunos países. Te recomiendo investigar las leyes locales para saber qué está permitido y si el escaneo de puertos está mal visto o penalizado en tu país. También debes consultar con tu ISP, ya que puede tener sus propias normas al respecto.

La documentación oficial de Nmap incluye un excelente artículo sobre los aspectos legales del escaneo de puertos, disponible en <https://nmap.org/book/legal-issues.html>. Recomiendo su lectura a cualquiera que se plantee realizar escaneos de investigación a escala de internet. Aunque hoy en día es normal e incluso esperable recibir escaneos desde internet, debes tomar todas las precauciones necesarias al investigar.

## Recolección de firmas de servidores web

Nmap es una herramienta excelente para la recopilación de información, y la variedad de tareas que pueden realizarse con NSE es notable. El popular servicio **ShodanHQ** (<https://www.shodan.io/>) ofrece una base de datos con una interfaz gráfica cuidada de *banners* HTTP, muy útil para analizar el impacto de vulnerabilidades. Sus usuarios pueden conocer cuántos dispositivos están en línea por país, identificados a partir de sus *banners* de servicio y geolocalización IP. ShodanHQ utiliza sus propias herramientas internas para recolectar datos, pero Nmap puede emplearse fácilmente para esta tarea aprovechando NSE.

En esta receta veremos cómo escanear servidores web de forma indefinida y recopilar sus cabeceras HTTP con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando:

```bash
$ nmap -p80,443 -Pn -T4 --open --script http-headers,http-title,ssl-cert --script-args http.useragent="A friendly web crawler (http://calderonpale.com)",http-headers.useget -oX random-webservers.xml -iR 0
```

Este comando lanzará una instancia de Nmap que generará objetivos indefinidamente, buscará servidores web en los puertos `80` y `443` y guardará la salida en el archivo `random-webservers.xml`. Cada *host* con el puerto `80` o `443` abierto devolverá algo similar a lo siguiente:

```text
Nmap scan report for XXXX Host is up (0.23s latency). PORT  STATE SERVICE
80/tcp open      http
|_http-title: Protected Object
| http-headers:
|    WWW-Authenticate: Basic realm="TD-8840T"
|    Content-Type: text/html
|    Transfer-Encoding: chunked
|    Server: RomPager/4.07 UPnP/1.0
|    Connection: close
|    EXT:
|
|_   (Request type: GET)
```

### Cómo funciona...

El siguiente comando indica a Nmap que compruebe únicamente los puertos `80` o `443` (`-p80,443`), omita la fase de descubrimiento de *hosts* (`-Pn`) y utilice la plantilla de temporización agresiva al haber gran cantidad de servidores por escanear (`-T4`). Si el puerto `80` o el `443` están abiertos, Nmap ejecutará los scripts NSE `http-title`, `http-headers` y `ssl-cert` (`--script http-headers,http-title,ssl-cert`) para recopilar las cabeceras del servidor y el título de la página; si se detecta HTTPS, también extraerá información de los certificados SSL:

```bash
$nmap -p80 -Pn -T4 --open --script http-headers,http-title --script-args http.useragent="A friendly web crawler
(http://calderonpale.com)",http-headers.useget -oX random-webservers.xml -iR 0
```

Los argumentos de script pasados establecen el *user agent* HTTP en las peticiones (`--script-args http.useragent="A friendly web crawler (http://calderonpale.com)"`) y utilizan una petición `GET HTTP` para recuperar las cabeceras (`-- script-args http-headers.useget`).

Por último, el argumento `-iR 0` de Nmap genera direcciones IP externas indefinidamente y guarda los resultados en un archivo en formato XML (`-oX random-webservers.xml`).

### Hay más...

La librería HTTP de Nmap dispone de soporte de *cache*, pero si planeas escanear muchos *hosts* debes vigilar su tamaño. La *cache* se almacena en un archivo temporal que crece con cada nueva petición. Si este archivo se vuelve demasiado grande, las búsquedas en *cache* empiezan a consumir un tiempo considerable.

Puedes deshabilitar el sistema de *cache* de la librería HTTP estableciendo el argumento de librería `http-max-cache-size`, como se muestra en el siguiente comando:

```bash
$ nmap -p80 --script http-headers --script-args http-max-cache-size=0    -iR 0
```

> [!important] Nota importante
> La **librería HTTP de NSE** es muy configurable. Consulta el *Apéndice A*, *Opciones de configuración de HTTP, HTTP Pipelining y Web Crawling*, para conocer las opciones avanzadas disponibles.



---

[← Prefacio](00a%20-%20Prefacio.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 2 →](02%20-%20Cap%C3%ADtulo%202%20-%20Familiariz%C3%A1ndose%20con%20la%20familia%20de%20Nmap.md)
