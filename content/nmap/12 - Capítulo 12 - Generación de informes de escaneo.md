# Capítulo 12: Generación de informes de escaneo

[← Capítulo 11](11%20-%20Cap%C3%ADtulo%2011%20-%20Optimizaci%C3%B3n%20de%20escaneos.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 13 →](13%20-%20Cap%C3%ADtulo%2013%20-%20Escribiendo%20tus%20propios%20scripts%20NSE.md)

Los informes de escaneo son útiles tanto para los *penetration testers* como para los administradores de sistemas en numerosas situaciones, como inventariar activos o comunicar posibles problemas. Por desgracia, un error común en ambos perfiles es no aprovechar las capacidades de generación de informes integradas en Nmap para agilizar la elaboración de la documentación.

Nmap puede guardar los resultados del escaneo en varios formatos, y queda en manos del usuario decidir si generar un informe HTML, leerlos desde un lenguaje de *scripting* o importarlos en una herramienta de seguridad de terceros para continuar las pruebas de seguridad. En este capítulo cubriremos distintas tareas relacionadas con el almacenamiento y el procesamiento de informes de escaneo. Comenzaremos presentando los diferentes formatos de archivo soportados por Nmap. Después, pasaremos a consejos prácticos, como usar Zenmap para generar un gráfico de topología de red, informar sobre comprobaciones de vulnerabilidades y generar informes en formatos no soportados oficialmente, así como visualizar informes con herramientas de terceros. Al completar las tareas de este capítulo, dominarás la generación del informe adecuado para cada necesidad.

Este capítulo cubre las siguientes recetas:

- Guardar resultados de escaneo en formato normal
- Guardar resultados de escaneo en formato XML
- Guardar resultados de escaneo en una base de datos SQLite
- Guardar resultados de escaneo en formato *grepable*
- Generar un gráfico de topología de red con Zenmap
- Generar informes de escaneo en HTML
- Informar sobre comprobaciones de vulnerabilidades
- Generar informes en PDF con `fop`
- Guardar informes NSE en Elasticsearch
- Visualizar resultados de escaneo de Nmap con IVRE

## Guardar resultados de escaneo en formato normal

Nmap soporta diferentes formatos para guardar los resultados de un escaneo. Según tus necesidades, puedes elegir entre salida normal, XML y *grepable*. Si no especificas explícitamente una opción de salida, se utiliza el modo de salida normal de forma predeterminada. El modo normal guarda la salida tal como la ves en pantalla, pero la información de tiempo de ejecución aparece comentada y se eliminan las advertencias. Este modo presenta los hallazgos de forma bien estructurada y fácil de entender para una persona. Ten en cuenta que existen mejores opciones si necesitas realizar *parsing* de la información de un informe. Esta receta muestra cómo guardar los resultados de un escaneo de Nmap en un archivo en modo normal.

### Cómo hacerlo...

Para guardar los resultados del escaneo en un archivo en formato de salida normal, añade la opción `-oN <filename>`. Esta opción solo afecta al formato de salida y puede combinarse con cualquier técnica de escaneo de puertos o *hosts*:

```bash
$ nmap -oN <output file> <target>
```

Una vez finalizado el escaneo, la salida se guardará en el archivo especificado:

```bash
$ nmap -oN scanme.txt scanme.nmap.org
```

Inspecciona la salida imprimiendo el contenido del archivo que acabas de generar:

```bash
# Nmap 7.91 scan initiated Sat Jan  2 17:26:00 2021 as: nmap -oN test.txt scanme.nmap.org
Nmap scan report for scanme.nmap.org (45.33.32.156)
Host is up (2.5s latency).
Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
Not shown: 994 closed ports
PORT      STATE    SERVICE
22/tcp    open     ssh
25/tcp    filtered smtp
80/tcp    open     http
514/tcp   filtered shell
9929/tcp  open     nping-echo
31337/tcp open     Elite
# Nmap done at Sat Jan  2 17:30:48 2021 -- 1 IP address (1 host up) scanned in 288.46 seconds
```

### Cómo funciona...

Nmap soporta varios formatos de salida, como normal, XML y *grepable*, e incluso existe un modo llamado *script kiddie* por diversión. El modo normal es fácil de leer y resulta recomendable si no planeas procesar ni realizar *parsing* de los resultados. El archivo de salida generado contendrá la misma información que se mostró en pantalla, pero sin las advertencias de tiempo de ejecución. La opción `-oN <filename>` guarda la salida en modo normal en el archivo `<filename>`.

### Hay más...

La opción de salida normal (`-oN`) se puede combinar con cualquiera de las demás opciones de salida disponibles. Por ejemplo, podríamos querer generar los resultados en formato XML para importarlos en una herramienta de terceros y en modo normal para compartirlos con un compañero de trabajo:

```bash
$ nmap -oN normal-output.txt -oX xml-output.xml scanme.nmap.org
```

El *flag* de verbosidad (`-v`) y el *flag* de depuración (`-d`) alteran la cantidad de información incluida. Puedes usar números enteros o repetir la cantidad de caracteres `v` o `d` para establecer el nivel de verbosidad o depuración:

```bash
$ nmap -v2 -oN nmapscan.txt scanme.nmap.org
$ nmap -vv -oN nmapscan.txt scanme.nmap.org
$ nmap -d2 -oN nmapscan-debug.txt scanme.nmap.org
$ nmap -dd -oN nampscan-debug.txt scanme.nmap.org
```

Consulta el *Apéndice D*, *Opciones adicionales de salida*, para conocer otras opciones de Nmap relacionadas con esta tarea.

## Guardar resultados de escaneo en formato XML

**Extensible Markup Language** (**XML**) es un formato de archivo estructurado en árbol muy conocido y soportado por Nmap. Los resultados de escaneo pueden exportarse o escribirse en un archivo XML y utilizarse para análisis u otras tareas adicionales. Es uno de los formatos preferidos porque todos los lenguajes de programación disponen de librerías muy sólidas para hacer *parsing* de XML y cuenta con amplio soporte en herramientas de seguridad de terceros.

La siguiente receta te enseña cómo guardar los resultados de escaneo en formato XML.

### Cómo hacerlo...

Para guardar los resultados del escaneo en un archivo en formato XML, añade la opción `-oX <filename>`, tal como se muestra en el siguiente comando:

```bash
$ nmap -oX <filename> <target>
```

Una vez finalizado el escaneo, se escribirá el nuevo archivo con los resultados:

```bash
$ nmap -p80 -oX scanme.xml scanme.nmap.org
$ cat scanme.xml
```

Obtendrás la siguiente salida:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE nmaprun>
<?xml-stylesheet href="file:///usr/bin/../share/nmap/nmap.xsl" type="text/xsl"?>
<!-- Nmap 7.91 scan initiated Sat Jan  2 18:18:49 2021 as: nmap -p80 -oX scanme.xml scanme.nmap.org -->
<nmaprun scanner="nmap" args="nmap -p80 -oX scanme.xml scanme.nmap.org" start="1609629529" startstr="Sat Jan  2 18:18:49 2021" version="7.91" xmloutputversion="1.05">
<scaninfo type="syn" protocol="tcp" numservices="1" services="80"/>
<verbose level="0"/>
<debugging level="0"/>
<hosthint><status state="up" reason="unknown-response" reason_ttl="0"/>
<address addr="45.33.32.156" addrtype="ipv4"/>
<hostnames>
<hostname name="scanme.nmap.org" type="user"/>
</hostnames>
</hosthint>
<host starttime="1609629529" endtime="1609629530"><status state="up" reason="reset" reason_ttl="128"/>
<address addr="45.33.32.156" addrtype="ipv4"/>
<hostnames>
<hostname name="scanme.nmap.org" type="user"/>
<hostname name="scanme.nmap.org" type="PTR"/>
</hostnames>
<ports><port protocol="tcp" portid="80"><state state="open" reason="syn-ack" reason_ttl="128"/><service name="http" method="table" conf="3"/></port>
</ports>
<times srtt="24528" rttvar="44952" to="204336"/>
</host>
<runstats><finished time="1609629530" timestr="Sat Jan  2 18:18:50 2021" summary="Nmap done at Sat Jan  2 18:18:50 2021; 1 IP address (1 host up) scanned in 0.44 seconds" elapsed="0.44" exit="success"/><hosts up="1" down="0" total="1"/>
</runstats>
</nmaprun>
```

### Cómo funciona...

El formato XML está ampliamente adoptado y todos los lenguajes de programación disponen de librerías robustas de *parsing*. Por este motivo, Nmap recomienda el formato XML cuando se guardan resultados de escaneo para su posprocesamiento. Nmap también incluye información adicional de depuración cuando guardas los resultados en este formato.

El archivo XML generado por Nmap contiene la siguiente información:

- Estados de *hosts* y puertos
- Marcas de tiempo de los servicios
- Comandos ejecutados
- Salida de **Nmap Scripting Engine** (**NSE**)
- Estadísticas de ejecución e información de depuración

### Hay más...

Si deseas imprimir los resultados en XML en lugar de escribirlos en un archivo, establece la opción `-oX` en `-`, como se muestra en el siguiente comando:

```bash
$ nmap -oX - scanme.nmap.org
```

Los archivos XML producidos por Nmap hacen referencia a una hoja de estilo XSL. XSL se utiliza para visualizar archivos XML en navegadores web. De forma predeterminada, apunta a tu copia local de `nmap.xsl`, pero puedes indicar una hoja de estilo alternativa mediante la opción `--stylesheet`:

```bash
$ nmap -oX results.xml --stylesheet <stylesheet url> <target>
```

Sin embargo, los navegadores web modernos no te permitirán usar hojas de estilo XSL remotas debido a las restricciones de **Same Origin Policy** (**SOP**). Te recomiendo colocar la hoja de estilo en la misma carpeta que el archivo XML que intentas visualizar para evitar problemas.

Si no planeas visualizar el archivo XML en un navegador web, ahorra unos cuantos bytes eliminando la referencia a la hoja de estilo XSL con la opción `--no-stylesheet`, como se muestra en el siguiente comando:

```bash
$ nmap -oX results.xml --no-stylesheet scanme.nmap.org
```

Es momento de conocer la estructura de la salida generada por la mayoría de los scripts.

#### Salida estructurada de scripts para NSE

Una funcionalidad introducida a partir de Nmap 6 es la salida estructurada en XML para NSE. Esta característica permite que los scripts NSE generen automáticamente una tabla estructurada de valores en el árbol XML:

```xml
<script id="test" output=" id: nse
uris:
index.php test.php">
<elem key="id">nse</elem>
<table key="uris">
<elem>index.php</elem>
<elem>test.php</elem>
</table>
</script>
```

Sin embargo, todavía no todos los scripts NSE se han actualizado para soportar esta funcionalidad. Si escribes tus propios scripts, te recomiendo encarecidamente aprender todas las formas posibles de soportar salida estructurada en XML.

> [!important] Nota importante
> Consulta el *Apéndice D*, *Opciones adicionales de salida*, para conocer otras opciones de Nmap relacionadas con esta tarea.

## Guardar resultados de escaneo en una base de datos SQLite

Los desarrolladores almacenan información en bases de datos SQL porque resulta cómodo manipular y extraer datos mediante consultas SQL flexibles. Sin embargo, Nmap no soporta de forma nativa almacenar resultados en bases de datos SQL. PBNJ es un conjunto de herramientas para monitorización de red que utiliza Nmap para detectar *hosts*, puertos y servicios.

La siguiente receta te mostrará cómo almacenar resultados de escaneo en bases de datos SQLite y MySQL.

### Preparación

PBNJ es un conjunto de herramientas diseñado para monitorizar la integridad de la red, escrito por *Joshua D. Abraham*. Si utilizas un sistema basado en Debian, puedes instalarlo con los siguientes comandos:

```bash
#cpan -i Shell
#apt-get install pbnj
```

Para consultar los requisitos y cómo instalar PBNJ en otros sistemas que soporten Perl, visita <http://pbnj.sourceforge.net/docs.html>.

### Cómo hacerlo...

Ejecuta `scanpbnj` y utiliza la opción `-a` para indicar los argumentos de Nmap:

```bash
#scanpbnj -a <Nmap arguments> <target>
```

Para ejecutar un escaneo rápido contra el objetivo `0xdeadbeefcafe.com`, usaríamos el siguiente comando:

```bash
#scanpbnj -a "-F" 0xdeadbeefcafe.com
```

Obtendrás la siguiente salida:

```text
--------------------------------------
Starting Scan of 52.20.139.72 Inserting Machine
Scan Complete for 52.20.139.72
--------------------------------------
```

`scanpbnj` almacenará los resultados en la base de datos configurada en el archivo `config.yaml` o indicada en los parámetros. De forma predeterminada, `scanpbnj` escribirá el archivo `data.dbl` en el directorio de trabajo actual.

### Cómo funciona...

PBNJ fue escrito para ayudar a los administradores de sistemas a monitorizar los activos de su red. Ejecuta escaneos de Nmap y almacena la información devuelta en la base de datos SQLite o MySQL configurada.

El esquema de base de datos SQLite utilizado por PBNJ es el siguiente:

```text
CREATE TABLE machines (
mid INTEGER PRIMARY KEY AUTOINCREMENT, ip TEXT,
host TEXT, localh INTEGER, os TEXT,
machine_created TEXT, created_on TEXT);
CREATE TABLE services (
mid INTEGER,
service TEXT, state TEXT, port INTEGER, protocol TEXT, version TEXT, banner TEXT,
machine_updated TEXT, updated_on TEXT);
```

El script `scanpbnj` se encarga de escanear y almacenar los resultados en la base de datos configurada por el usuario. De forma predeterminada, utiliza SQLite y no necesitas modificar el archivo de configuración para que funcione. La base de datos se guarda en el archivo `data.dbl`, y el archivo de configuración se encuentra en `$HOME/.pbnj-2.0/config.yaml`. Para usar una base de datos MySQL, solo tienes que cambiar el controlador (*driver*) y los datos de la base de datos en el archivo de configuración.

En el ejemplo anterior, usamos el argumento `-a` para pasar los parámetros a Nmap. Por desgracia, PBNJ no soporta todas las funciones más recientes de Nmap, así que ten en cuenta que existen algunas limitaciones.

### Hay más...

PBNJ también incluye un script llamado `outputpbnj` para extraer y mostrar la información almacenada en la base de datos. Para listar las consultas disponibles, ejecuta el siguiente comando:

```bash
$ outputpbnj --list
```

Por ejemplo, para ejecutar una consulta que liste las máquinas registradas, utiliza el siguiente comando:

```bash
$ outputpbnj -q machines
```

Para recuperar el inventario de servicios, utiliza el siguiente comando:

```bash
# outputpbnj -q services
```

Aunque `outputpbnj` ya no se mantiene de forma activa, sigue funcionando bastante bien para nuestros objetivos. Utiliza esta herramienta con precaución.

#### Volcar la base de datos en formato CSV

`outputpbnj` también soporta varios formatos de salida distintos. Para mostrar los resultados de una consulta en formato **Comma-Separated Values** (**CSV**), utiliza el siguiente comando:

```bash
$outputpbnj -t cvs -q <query name>
The output will be extracted from the database and formatted in a CSV format:# outputpbnj -t csv -q machines
```

Obtendrás la siguiente salida:

```text
Wed Jul   4 20:38:27 2012,74.207.244.221,scanme.nmap.org,0,unknown os
Wed Jul   4 20:38:27 2012,192.168.0.1,,0,unknownos
```

Ten en cuenta que este software no se actualiza desde hace tiempo. Algunos campos no se reconocen correctamente, como el campo OS CPE. Sin embargo, esta herramienta sigue siendo útil para tareas de inventario, por lo que decidí incluirla en este capítulo.

#### Corregir `outputpbnj`

Para comprobar si tu versión de `outputpbnj` está dañada, intenta mostrar el número de versión con el siguiente comando:

```bash
$ outputpbnj -v
```

Si tienes una versión con fallos, verás el siguiente mensaje de error:

```text
Error in option spec: "test|=s" Error in option spec: "debug|=s"
```

Antes de intentar corregirlo, creemos una copia de seguridad del script con el siguiente comando:

```bash
# cp /usr/local/bin/outputpbnj outputpbnj-original
```

Ahora abre el script con tu editor favorito y localiza la siguiente línea:

```text
'test|=s', 'debug|=s'
```

Reemplázala por la siguiente:

```text
'test=s', 'debug=s'
```

Ahora deberías poder ejecutar `outputpbnj`:

```bash
$outputpbnj -v
outputpbnj version 2.04 by Joshua D. Abraham
```

Después de esto, deberías tener una versión funcional de `outputpbnj`.

## Guardar resultados de escaneo en formato *grepable*

Nmap soporta distintos formatos de archivo al guardar los resultados de un escaneo. Según tus necesidades, puedes elegir entre los formatos normal, *grepable* y XML. El formato *grepable* se incluyó para ayudar a los usuarios a extraer información de los *logs* sin tener que escribir un *parser*, ya que está pensado para leerse y analizarse con herramientas estándar de Unix. Aunque esta característica está obsoleta (*deprecated*), algunas personas siguen encontrándola útil para tareas rápidas. En la siguiente receta te mostraremos cómo generar escaneos de Nmap en formato *grepable*.

### Cómo hacerlo...

Para guardar los resultados del escaneo en un archivo en formato *grepable*, añade la opción `-oG <filename>`, como se muestra en el siguiente comando:

```bash
$ nmap -oG <output file> <target>
```

El archivo de salida debería aparecer una vez finalizado el escaneo:

```bash
$ nmap -F -oG scanme.grep scanme.nmap.org
$ cat nmap.grep
# Nmap 7.40SVN scan initiated Thu Dec 29 15:21:44 2016 as: nmap -F - oG scanme.grep scanme.nmap.org
Host: 45.33.32.156 (scanme.nmap.org)Status: Up
Host: 45.33.32.156 (scanme.nmap.org)Ports: 22/open/tcp//ssh///, 25/filtered/tcp//smtp///, 80/open/tcp//http///Ignored State: closed (97)
# Nmap done at Thu Dec 29 15:21:56 2016 -- 1 IP address (1 host up) scanned in 11.38 seconds
```

### Cómo funciona...

En modo *grepable*, cada *host* se coloca en la misma línea con el formato `<field name>:<value>`, y los campos se separan mediante tabuladores (`\t`). El número de campos depende de las opciones de Nmap utilizadas durante el escaneo.

Existen ocho posibles campos de salida:

- **Host**: Este campo siempre se incluye y consta de la dirección IP y el nombre DNS inverso, si está disponible.
- **Status**: Este campo tiene tres valores posibles: `up`, `down` o `unknown`.
- **Ports**: En este campo, las entradas de puertos están separadas por una coma y un espacio, y cada entrada se divide en siete campos separados por barras inclinadas (`/`).
- **Protocols**: Este campo se muestra cuando se utiliza un escaneo de protocolo IP (`-sO`).
- **Ignored**: Este campo muestra el número de estados de puerto que se ignoraron.
- **OS**: Información del sistema operativo. Este campo solo se muestra si se utilizó la detección de SO (`-O`).
- **Seq index**: Índice de secuencia. Este campo solo se muestra si se utilizó la detección de SO (`-O`).
- **IP ID seq**: Número de secuencia de IP ID. Este campo solo se muestra si se utilizó la detección de SO (`-O`).

### Hay más...

Como se mencionó antes, el modo *grepable* está obsoleto. Cualquier salida procedente de NSE no se incluye en este formato, por lo que no deberías utilizar este modo si trabajas con NSE. Como alternativa, puedes especificar una opción de salida adicional para almacenar esa información en otro archivo:

```bash
$ nmap -oX results-with-nse.xml -oG results.grep scanme.nmap.org
```

Si deseas imprimir los resultados *grepable* en lugar de escribirlos en un archivo, establece la opción `-oG` de la siguiente manera:

```bash
$ nmap -oG - scanme.nmap.org
```

Consulta el *Apéndice D*, *Opciones adicionales de salida*, para conocer otras opciones de Nmap relacionadas con esta tarea.

## Generar un gráfico de topología de red con Zenmap

La pestaña **Topology** de Zenmap permite a los usuarios obtener una representación gráfica de la red. Los diagramas de red se utilizan en diversas tareas de TI, y podemos evitarnos dibujar la topología con herramientas de terceros exportando el gráfico de topología de las redes directamente con Nmap. Esta pestaña incluye varias opciones de visualización para ajustar el aspecto del gráfico.

Esta receta te mostrará cómo generar una imagen de la topología de tu red con Zenmap.

### Cómo hacerlo...

Escanea la red que deseas mapear añadiendo la opción `--traceroute` en Zenmap:

```bash
# nmap -sV --traceroute scanme.nmap.org
```

Ve a la pestaña llamada **Topology**. Ahora deberías ver el gráfico de topología, tal como se muestra en la siguiente captura de pantalla:

![Figura 12.1 – Ejemplo de vista de topología de red](assets/fig-12-01.jpg)

En esta vista, puedes reorganizar la ubicación de los nodos y aplicar varios estilos de visualización diferentes. Cuando estés satisfecho con la distribución, haz clic en **Save Graphic** para guardar la visualización como un archivo de imagen, PDF, SVG o PostScript.

### Cómo funciona...

La pestaña **Topology** es una adaptación de RadialNet (<http://www.dca.ufrn.br/~joaomedeiros/radialnet/>), desarrollada por *João Paulo S. Medeiros*. Ofrece a los usuarios un gráfico de la topología de red que los departamentos de TI pueden emplear con múltiples fines, desde el inventario hasta el trazado de rutas de red.

En el gráfico de topología de Zenmap, los *hosts* se representan mediante nodos y las aristas representan las conexiones entre ellos. Esta característica funciona mejor con la directiva `--traceroute`, ya que permite a Nmap recopilar información sobre las rutas de red. Además, los nodos tienen distintos colores y tamaños para representar el estado del *host* y sus puertos. También existen iconos especiales que representan diferentes tipos de dispositivos, como *routers*, *firewalls* o puntos de acceso.

### Hay más...

Si necesitas añadir un *host* a tu gráfico actual, solo tienes que escanear el objetivo. Zenmap realiza un seguimiento de todos los escaneos efectuados y añadirá automáticamente las nuevas redes a la vista de topología. La pestaña **Topology** de Zenmap también ofrece varios controles de visualización que pueden ajustarse, entre ellos agrupación, resaltado y animación.

Para obtener más información sobre los controles de visualización, consulta la documentación oficial en <http://nmap.org/book/zenmap-topology.html>.

## Generar informes de escaneo en HTML

Las páginas HTML resultan a veces más cómodas que otros formatos de archivo; pueden visualizarse en los navegadores web que vienen instalados en la mayoría de los dispositivos actuales. Por este motivo, puede ser útil generar informes de escaneo en HTML y subirlos a algún servidor para acceder a ellos con facilidad.

La siguiente receta te mostrará cómo generar un informe HTML a partir de un archivo de resultados en XML.

### Preparación

Para esta tarea utilizaremos un procesador XSLT. Existen varias opciones disponibles para distintas plataformas, pero la más popular en sistemas Unix se llama `xsltproc`; si utilizas una distribución moderna de Linux, es muy probable que ya la tengas instalada. `xsltproc` también funciona en Windows, pero requiere añadir algunas librerías adicionales al sistema.

Si buscas otros procesadores XSLT (y XQuery) multiplataforma más sencillos de instalar en Windows, visita <http://saxon.sourceforge.net/>. Allí ofrecen una versión gratuita de una solución basada en Java llamada **Saxon**.

### Cómo hacerlo...

1. Primero, guarda los resultados del escaneo en formato XML mediante el siguiente comando:

   ```bash
   # nmap -A -oX results.xml scanme.nmap.org
   ```
2. Ahora, ejecuta `xsltproc` para transformar el archivo XML generado en HTML/CSS:

   ```bash
   $ xsltproc results.xml -o results.html
   ```
3. El archivo HTML debería haberse creado en tu directorio de trabajo. Ahora solo tienes que abrirlo con tu navegador web favorito:

![Figura 12.2 – Informe HTML](assets/fig-12-02.jpg)

### Cómo funciona...

Las hojas de estilo XSL se utilizan para visualizar archivos XML directamente desde navegadores web. Por desgracia, los navegadores web modernos aplican restricciones SOP más estrictas, por lo que resulta más práctico generar informes HTML en lugar de intentar abrir el archivo XML directamente.

La utilidad `xsltproc` recibe los siguientes argumentos:

```bash
$xsltproc <input file> -o <output file>
```

La referencia a la hoja de estilo XSL se incluye dentro del archivo XML, y la hoja de estilo se lee desde esa ubicación. Debes asegurarte de que la hoja de estilo XSL referenciada sea legible; de lo contrario, `xsltproc` fallará. De forma predeterminada, Nmap incluye la hoja de estilo `nmap.xsl` en tu directorio de instalación. Si no la tienes en tu sistema, puedes descargarla, colocarla en tu directorio de trabajo y utilizar la directiva `--stylesheet`:

```bash
$nmap --stylesheet /usr/local/share/nmap/nmap.xsl <target>
```

### Hay más...

Si no tienes la hoja de estilo XSL en tu sistema, puedes usar la directiva `--webxml` para que Nmap haga referencia a la copia en línea mediante el siguiente comando:

```bash
# nmap -oX results.xml --webxml scanme.nmap.org
```

Para personalizar el aspecto del informe, puedes editar la hoja de estilo XSL. Te recomiendo empezar por el archivo `nmap.xsl` para conocer los nombres de los campos.

## Informar sobre comprobaciones de vulnerabilidades

Nmap puede utilizarse como escáner de vulnerabilidades con la ayuda de algunos scripts NSE. Aunque este no es el objetivo principal de Nmap, los scripts disponibles para detección de vulnerabilidades son excelentes. La librería `vuln` de NSE gestiona y unifica la salida de las comprobaciones de vulnerabilidades realizadas por NSE.

Esta receta te mostrará cómo hacer que Nmap informe sobre las comprobaciones de vulnerabilidades ejecutadas durante un escaneo.

### Cómo hacerlo...

Lanza los scripts NSE de la categoría `vuln` contra tu objetivo:

```bash
$nmap -sV --script vuln <target>
```

Si Nmap encuentra una vulnerabilidad, la incluirá en el informe:

```text
| smb2-vuln-uptime:
|   VULNERABLE:
|   MS17-010: Security update for Windows SMB Server
|     State: LIKELY VULNERABLE
|     IDs:  ms:ms17-010  CVE:2017-0147
|       This system is missing a security update that resolves vulnerabilities in
|        Microsoft Windows SMB Server.
|
|     References:
|       https://cve.mitre.org/cgi-bin/cvename.cgi?name=2017-0147
|_      https://technet.microsoft.com/en-us/library/security/ms17-010.aspx
```

Por diseño, solo verás el resultado si se confirma una vulnerabilidad. Es fácil pensar que un script de vulnerabilidades no se ejecutó cuando, en realidad, la comprobación se completó correctamente pero el *host* se marcó como no vulnerable.

### Cómo funciona...

La opción `--script vuln` de Nmap lanza todos los scripts NSE pertenecientes a la categoría `vuln`. La librería `vuln` devuelve al usuario varios campos cuando se confirma una vulnerabilidad, como el nombre, la descripción, el identificador **Common Vulnerabilities and Exposures** (**CVE**), **Open Source Vulnerability Database** (**OSVDB**), la fecha de divulgación, el factor de riesgo, los resultados de explotación, las puntuaciones CVSS, enlaces de referencia y otra información adicional.

La librería `vuln` fue creada por *Djalal Harouni* y *Henri Doreau* para informar y almacenar las vulnerabilidades encontradas con Nmap. La información devuelta por la librería nos ayuda a generar informes de forma automática y proporciona a los usuarios detalles sobre la vulnerabilidad.

### Hay más...

Si deseas que Nmap informe de todas las comprobaciones de seguridad, incluso aquellas que indicaron que un objetivo no era vulnerable, establece el argumento de librería `vulns.showall`:

```bash
# nmap -sV --script vuln --script-args vulns.showall <target>
```

Ahora cada script NSE de tipo `vuln` informará de su estado:

```text
http-phpself-xss:
NOT VULNERABLE:
Unsafe use of $_SERVER["PHP_SELF"] in PHP files
State: NOT VULNERABLE
References: http://php.net/manual/en/reserved.variables.server.php https://www.owasp.org/index.php/Cross-site_Scripting_(XSS)
```

## Generar informes en PDF con `fop`

Los usuarios también pueden generar informes de escaneo de Nmap en formato PDF. Aunque Nmap no soporta la generación de informes en PDF de forma nativa, podemos utilizar una herramienta llamada `fop` para lograrlo.

La siguiente receta te mostrará cómo generar informes de escaneo en PDF.

### Preparación

**Format Object Printer** (**fop**) es un proyecto de Apache que utilizamos en esta tarea para convertir documentos de **XSL Formatting Objects** (**XSL-FO**) a archivos PDF. Debes instalar este software antes de continuar. Descárgalo desde <http://www.apache.org/dyn/closer.cgi/xmlgraphics/fop> y añade el binario a la variable `PATH` de tu sistema.

También necesitarás una hoja de estilo incluida con Nmap. Localiza el archivo `nmap-fo.xsl` en tu directorio de instalación de Nmap. Si no lo tienes, puedes descargarlo desde <https://github.com/nmap/nmap/blob/master/docs/nmap-fo.xsl>.

### Cómo hacerlo...

Escanea tu objetivo y guarda la salida en modo XML:

```bash
$nmap -oX scanme.xml scanme.nmap.org
```

Ahora utilizamos `fop` para aplicar la hoja de estilo XSL y generar nuestro informe PDF con el siguiente comando:

```bash
$fop -xml <nmap input xml> -xsl <nmap style sheet> -pdf <output file>
```

El informe PDF se generará con el nombre especificado en el argumento `-pdf`.

### Cómo funciona...

XSL-FO forma parte de XSL y fue diseñado para dar formato a documentos XML y generar archivos PDF. La utilidad `fop` pertenece a la Fundación Apache y la empleamos para transformar nuestro informe de escaneo XML utilizando la hoja de estilo XSL proporcionada.

El proceso de generación de un informe de escaneo en PDF consiste primero en generar un informe XML. Ese informe sirve como entrada para `fop`. Además del formato PDF, `fop` soporta numerosas opciones de salida que merece la pena probar.

### Hay más...

Puedes personalizar el informe editando la hoja de estilo XSL existente o creando una nueva. Para más información sobre transformaciones XSL, XPath y XSL-FO, visita <https://www.w3.org/Style/XSL/>.

#### Generar informes en otros formatos

La utilidad `fop` soporta varios formatos de salida que pueden generarse con la misma hoja de estilo XSL. Por ejemplo, para generar un archivo de imagen PNG con el informe del escaneo, utiliza el siguiente comando:

```bash
$fop -xml <nmap input xml> -xsl <nmap style sheet> -png <output file>
```

Consulta la documentación para conocer todos los formatos de archivo soportados.

## Guardar informes NSE en Elasticsearch

**Elasticsearch** es una base de datos NoSQL distribuida diseñada para gestionar grandes volúmenes de registros. En escaneos a escala de Internet, puede ser una buena idea almacenar nuestros resultados en una instancia de Elasticsearch. Nmap no soporta exportar resultados directamente a Elasticsearch; sin embargo, podemos lograrlo con un poco de ayuda de `xmlstarlet`.

La siguiente receta te mostrará cómo generar objetos JSON que pueden insertarse en una instancia de Elasticsearch.

### Preparación

Para esta tarea necesitamos utilizar un conjunto de herramientas llamado XMLStarlet para trabajar con documentos XML. En sistemas basados en Debian, puedes instalarlo con el siguiente comando:

```bash
# apt-get install xmlstarlet
```

Para otros sistemas, visita el sitio web oficial de XMLStarlet para consultar las instrucciones de instalación en <http://xmlstar.sourceforge.net/>.

### Cómo hacerlo...

1. Escanea tu objetivo y guarda la salida en modo XML:

   ```bash
   $nmap -sC -oX scanme.xml scanme.nmap.org
   ```
2. Ahora ejecuta el siguiente comando de `xmlstarlet` utilizando como entrada el archivo generado anteriormente (puedes copiar el comando desde <https://secwiki.org/w/Xmlstarlet_commands>):

   ```bash
   $xmlstarlet sel -t -m "//host/ports/port/script" -o "{ip:'" -v "ancestor::host/address[@addrtype='ipv4']/@addr" -o "', proto:'" -v "../@protocol" -o "', port:" -v
   "../@portid" -o ", service:'" -v
   "../service/@name" -o "', script:'" -v "@id" -o "', script- output:'" -v "@output" -o "'}" -n scanme.xml
   ```

   Este comando generará un objeto JSON como el siguiente:

   ```text
   {ip:'45.33.32.156', proto:'tcp', port:80, service:'http', script:'http-title', script-output:'Go ahead and ScanMe!'}
   ```
3. Guárdalo en un archivo de texto e insértalo en la instancia de Elasticsearch con el siguiente comando:

   ```bash
   $ curl -s -XPOST <ElasticSearch instance> -d @<input file> -v
   ```
4. Si la operación tiene éxito, deberías ver una respuesta similar a esta:

   ```bash
   $ curl -s -XPOST search-test-gmoopxkvyojuoqqvklzp3lghbu.us-east-1.es.amazonaws.com/scans/1 -d @test-data.json -v
   *     Trying 52.204.89.67...
   *     Connected to search-test-gmoopxkvyojuoqqvklzp3lghbu.us-east- 1.es.amazonaws.com (52.204.89.67) port 80 (#0)
   > POST /scans/1 HTTP/1.1
   > Host: search-test-gmoopxkvyojuoqqvklzp3lghbu.us-east- 1.es.amazonaws.com
   > User-Agent: curl/7.47.0
   > Accept: */*
   > Content-Length: 116
   > Content-Type: application/x-www-form-urlencoded
   >
   *     upload completely sent off: 116 out of 116 bytes
   < HTTP/1.1 201 Created
   < Access-Control-Allow-Origin: *
   < Content-Type: application/json; charset=UTF-8
   < Content-Length: 135
   < Connection: keep-alive
   <
   *     Connection #0 to host search-test- gmoopxkvyojuoqqvklzp3lghbu.us-east-1.es.amazonaws.com left
   intact
   {"_index":"scans","_type":"1","_id":"AVlQ6vkuClDyoPd9vuBS","_versio n":1,"_shards":
   {"total":2,"successful":1,"failed":0},"created":true}
   ```

### Cómo funciona...

Este es un ejemplo de lo flexible que resulta la salida XML. En este capítulo hemos transformado informes XML para obtener informes en HTML, PDF e incluso PNG. En esta ocasión, XMLStarlet generó un objeto JSON válido para insertarlo en una instancia de Elasticsearch a partir de los resultados de escaneo en XML. XMLStarlet resulta muy útil para consultar, editar y transformar documentos XML. Es una herramienta potente que puede parecer intimidante al principio, pero invaluable una vez que la dominamos.

En el ejemplo anterior, extrajimos específicamente información de servicios y scripts NSE mediante expresiones XPath y cadenas de salida para darle formato de objeto JSON e insertarlo directamente en Elasticsearch:

```text
{ip:'45.33.32.156', proto:'tcp', port:80, service:'http', script:'http-title', script-output:'Go ahead and ScanMe!'}
```

### Hay más...

XMLStarlet se puede utilizar fácilmente para otras tareas de *parsing*. Filtremos las direcciones IP con puertos abiertos:

```bash
$xmlstarlet sel -t -m "//host[ports/port/state/@state='open']" -v "address[@addrtype='ipv4']/@addr" -n scanme.xml
```

Por ejemplo, averigüemos qué *hosts* tienen accesible el puerto `443`:

```bash
$xmlstarlet sel -t -m "//host[ports/port[@protocol='tcp' and
@portid='443']/state/@state='open']" -v "address[@addrtype='ipv4']/@addr" - n scanme.xml
```

Como puedes ver, las posibilidades son infinitas. Seguiré publicando más comandos útiles de XMLStarlet en **SecWiki**, así que te animo a visitar esta página de vez en cuando: <https://secwiki.org/w/Xmlstarlet_commands>.

## Visualizar resultados de escaneo de Nmap con IVRE

**IVRE** (<https://ivre.rocks/>) es un *framework* de código abierto para reconocimiento de red. Fue diseñado especialmente para escaneos masivos e integra varias herramientas como Nmap, ZGrab2, ZDNS, MASSCAN, Zeek, Argus y nfdump. Los resultados están pensados para analizarse a través de una interfaz web, mientras que los escaneos se realizan e importan mediante clientes.

La siguiente receta muestra cómo instalar, escanear, importar y visualizar resultados de escaneo de Nmap con IVRE.

### Preparación

La forma más rápida de empezar a trabajar con IVRE es utilizar **imágenes de Docker** y **Vagrant**. Comienza descargando las imágenes de todos los componentes:

```bash
# for img in agent base client db web ; do
> docker pull "ivre/$img"
> done
```

Localiza el archivo `Vagrantfile` en el directorio `docker` del código fuente. Si instalaste el paquete del sistema, debería estar en `/usr/share/ivre/docker`. Copia el archivo `Vagrantfile` a tu directorio de trabajo para IVRE y crea los siguientes directorios:

```bash
# mkdir -m 1777 var_{lib,log}_mongodb ivre-share
# cp [path to ivre source]/docker/Vagrantfile .
```

Ejecuta Vagrant para levantar todos los sistemas:

```bash
# vagrant up --no-parallel
Bringing machine 'ivredb' up with 'docker' provider...
Bringing machine 'ivreweb' up with 'docker' provider...
Bringing machine 'ivreclient' up with 'docker' provider...
==> ivredb: Creating and configuring docker networks...
==> ivredb: Creating the container...
    ivredb:   Name: ivredb
    ivredb:  Image: ivre/db
    ivredb: Volume: /home/calderpwn/tools/ivre/var_lib_mongodb:/var/lib/mongodb
    ivredb: Volume: /home/calderpwn/tools/ivre/var_log_mongodb:/var/log/mongodb
    ivredb:
    ivredb: Container created: 129fbf1c3207492a
==> ivredb: Enabling network interfaces...
==> ivredb: Starting container...
==> ivredb: Provisioners will not be run since container doesn't support SSH.
==> ivreweb: Creating and configuring docker networks...
==> ivreweb: Creating the container...
    ivreweb:   Name: ivreweb
    ivreweb:  Image: ivre/web
    ivreweb:   Port: 80:80
    ivreweb:   Link: ivredb:ivredb
    ivreweb:
    ivreweb: Container created: 4167a99b1eeaaa3c
==> ivreweb: Enabling network interfaces...
==> ivreweb: Starting container...
==> ivreweb: Provisioners will not be run since container doesn't support SSH.
==> ivreclient: Creating and configuring docker networks...
==> ivreclient: Creating the container...
    ivreclient:   Name: ivreclient
    ivreclient:  Image: ivre/client
    ivreclient: Volume: /home/calderpwn/tools/ivre/ivre-share:/ivre-share
    ivreclient:   Link: ivredb:ivredb
    ivreclient:
    ivreclient: Container created: 470333a5b6625fd0
==> ivreclient: Enabling network interfaces...
==> ivreclient: Starting container...
==> ivreclient: Provisioners will not be run since container doesn't support SSH.
```

La interfaz web debería estar ejecutándose en el puerto `80` si se utilizó la configuración predeterminada. Para consultar las instrucciones de instalación en otros sistemas, visita <https://ivre.rocks/#get-started>.

### Cómo hacerlo...

1. Una vez que IVRE esté en funcionamiento, importa tus escaneos en IVRE copiando los resultados de escaneo XML de Nmap en el directorio `ivre-share` de tu directorio de trabajo:

   ```bash
   $ cp scans* /path/to/ivre-share
   ```
2. Conéctate a un cliente (el contenedor `ivreclient`) y obtén una *shell* mediante el siguiente comando:

   ```bash
   # docker attach ivreclient
   root@470333a5b662:/#
   ```
3. Inicializa la base de datos si es la primera vez que importas datos:

   ```bash
   # yes | ivre ipinfo --init
   # yes | ivre scancli --init
   # yes | ivre view --init
   # yes | ivre flowcli --init
   # yes | ivre runscansagentdb --init
   # ivre ipdata --download
   ```
4. Ahora que la base de datos está lista, es momento de importar tus resultados de escaneo en IVRE con el comando `scan2db`:

   ```bash
   $ root@470333a5b662:/# ivre scan2db -c CAMPAIGN-1 -s Test -r ivre-share/
   INFO:ivre:2 results imported.
   ```
5. Por último, crea una vista:

   ```bash
   $ root@470333a5b662:/# ivre db2view nmap
   ```

Tus resultados deberían cargarse automáticamente en la interfaz web que se ejecuta en el puerto `80`:

![Figura 12.3 – Interfaz de IVRE con algunos resultados de prueba](assets/fig-12-03.jpg)

### Cómo funciona...

Después de inicializar IVRE, debemos importar los resultados de escaneo que queremos visualizar con el comando `scan2db`:

```bash
$ivre scan2db -c CAMPAIGN -s SOURCE -r <SCAN RESULTS>
```

El argumento `-c` se utiliza para crear categorías para los resultados de escaneo que luego pueden usarse como filtros. Puedes definir más de una categoría. El argumento `-s` define el origen del escaneo; este campo también se puede usar como filtro. La idea detrás de estos dos argumentos es ofrecerte flexibilidad para visualizar los datos al trabajar con grandes conjuntos de datos (*datasets*).

Dado que IVRE fue diseñado para visualizar resultados de escaneo de grandes *datasets*, soporta varias herramientas y métodos para importar nuestros datos. Para Nmap, se requiere salida en formato XML, y puedes lanzar los escaneos desde el propio IVRE si lo deseas.

### Hay más...

Puedes ejecutar un escaneo contra direcciones enrutables aleatorias con el comando `runscans`. El siguiente comando escaneará 1000 direcciones IP accesibles en un solo proceso:

```bash
#ivre runscans --routable --limit 1000
```

La interfaz web resulta muy intuitiva y permite explorar los datos de forma muy eficiente. La barra superior también incluye varios filtros integrados para sistemas operativos, protocolos populares, errores de autenticación comunes y algunos otros. Además, desde la misma interfaz web puedes generar gráficos para visualizar la línea de tiempo, los puertos y direcciones IP, y el espacio de direcciones general de tus escaneos:

![Figura 12.4 – IVRE cuenta con numerosas funciones integradas muy útiles para filtrar resultados](assets/fig-12-03.jpg)

IVRE es una herramienta invaluable para visualizar grandes conjuntos de *hosts*, por lo que resulta ideal para investigación. Revisa la documentación para conocer más sobre los filtros y las opciones de visualización soportadas.

---

[← Capítulo 11](11%20-%20Cap%C3%ADtulo%2011%20-%20Optimizaci%C3%B3n%20de%20escaneos.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 13 →](13%20-%20Cap%C3%ADtulo%2013%20-%20Escribiendo%20tus%20propios%20scripts%20NSE.md)
