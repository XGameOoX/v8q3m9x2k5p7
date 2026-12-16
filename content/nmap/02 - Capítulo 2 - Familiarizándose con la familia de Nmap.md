# Capítulo 2: Familiarizándose con la familia de Nmap

[← Capítulo 1](01%20-%20Cap%C3%ADtulo%201%20-%20Fundamentos%20de%20Nmap.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 3 →](03%20-%20Cap%C3%ADtulo%203%20-%20Escaneo%20de%20redes.md)

A medida que se añadían nuevas funcionalidades a Nmap, se crearon e incorporaron nuevas herramientas a la familia de Nmap como subproyectos —tales como Ndiff, Ncat, Ncrack, Zenmap, Nping e incluso el propio Nmap Scripting Engine— para complementar y ampliar la cobertura de las tareas relacionadas con redes. Estos subproyectos se introdujeron a lo largo de los años de participación del proyecto Nmap en el programa Google Summer of Code y se han vuelto invaluables para la comunidad, ya que resuelven necesidades específicas.

Este capítulo sirve de introducción para quienes no están familiarizados con todas las herramientas de la familia de Nmap y también muestra ejemplos prácticos de uso para quienes las conocen pero no suelen utilizarlas. En este capítulo cubriremos las siguientes recetas:

- Monitorización remota de servidores con Nmap y Ndiff
- Creación de respuestas *ICMP echo reply* con Nping
- Gestión de múltiples perfiles de escaneo con Zenmap
- Ejecución de *scripts* Lua contra una conexión de red con Ncat
- Descubrimiento de sistemas con contraseñas débiles con Ncrack
- Uso de Ncat para diagnosticar un cliente de red
- Defensa contra escaneos de detección de servicios de Nmap

## Monitorización remota de servidores con Nmap y Ndiff

Con las herramientas del proyecto Nmap podemos montar un sistema de monitorización sencillo pero eficaz. Como nuestro sistema de monitorización dependerá de Nmap, podremos vigilar no solo puertos abiertos, sino cualquier información que el Nmap Scripting Engine sea capaz de recopilar. Para detectar cambios en la red, tendremos que comparar los resultados de dos escaneos: el estado base (o estado conocido correcto) y el resultado del escaneo actual. Considera como tu estado base los puertos que sabes que deben permanecer abiertos.

Ndiff se diseñó para resolver los problemas que plantea usar el comando `diff` tradicional con dos resultados de escaneo de Nmap en formato XML. Compara los archivos eliminando los falsos positivos que introducen campos dinámicos como las marcas de tiempo (*timestamps*) y produce una salida más legible.

Esta receta describe cómo combinar *scripting* en Bash, `cron`, Nmap y Ndiff para configurar un sistema de monitorización que envíe alertas por correo electrónico si se detectan cambios en una red o un *host*.

### Preparación

En esta receta asumimos que el sistema está configurado para enviar correos electrónicos mediante el comando `mail`. Si deseas cambiar el método de notificación, solo tienes que actualizar el *script* Bash y sustituir el comando `mail` por el método que prefieras. Por ejemplo, podrías usar `curl` para enviar una petición HTTP a tu servicio favorito o ejecutar un *script* que reinicie el servicio afectado.

### Cómo hacerlo...

Para configurar un sistema básico de monitorización con Nmap, debemos seguir varios pasos:

1. Crea el directorio `/usr/local/share/nmap-mon/` (o cualquier otra ubicación que prefieras) para almacenar todos los archivos necesarios de nuestro sistema de monitorización.
2. Escanea tus objetivos y guarda el resultado en formato XML en el directorio que acabas de crear:

   ```bash
   nmap -oX base_results.xml -sV -n <target>
   ```

   El archivo `base_results.xml` resultante se utilizará como archivo base, es decir, debe reflejar el estado correcto conocido de tu red o *host*.
3. Crea el archivo `nmap-mon.sh` en el directorio anterior y pega el siguiente código:

   ```bash
   #!/bin/bash
   # Script Bash para enviar un correo al administrador cuando se detectan cambios en una red con Nmap y Ndiff.
   #
   # No olvides ajustar las variables de CONFIGURACIÓN.
   #Paulino Calderon <calderon@websec.mx>
   #
   # CONFIGURACIÓN
   #
   NETWORK="YOURTARGET"
   ADMIN=YOUR@EMAIL.COM
   NMAP_FLAGS="-n -sV"
   BASE_PATH=/usr/local/share/nmap-mon/
   BIN_PATH=/usr/local/bin/
   BASE_FILE=base.xml
   NDIFF_FILE=ndiff.log
   NEW_RESULTS_FILE=newscanresults.xml
   BASE_RESULTS="$BASE_PATH$BASE_FILE"
   NEW_RESULTS="$BASE_PATH$NEW_RESULTS_FILE"
   NDIFF_RESULTS="$BASE_PATH$NDIFF_FILE"
   if [ -f $BASE_RESULTS ]; then
     echo "Checking host $NETWORK"
     ${BIN_PATH}nmap -oX $NEW_RESULTS $NMAP_FLAGS $NETWORK
     ${BIN_PATH}ndiff $BASE_RESULTS $NEW_RESULTS > $NDIFF_RESULTS
     if [ $(cat $NDIFF_RESULTS | wc -l) -gt 0 ]; then
       echo "Network changes detected in $NETWORK"
       cat $NDIFF_RESULTS
       echo "Alerting admin $ADMIN"
       mail -s "Network changes detected in $NETWORK" $ADMIN < $NDIFF_RESULTS
     fi
   fi
   ```
4. Actualiza los valores de configuración del *script* Bash anterior según tu sistema y tus necesidades:

   ```bash
   NETWORK="YOURTARGET"
   ADMIN=YOUR@EMAIL.COM
   NMAP_FLAGS="-sV -n -p-"
   BASE_PATH=/usr/local/share/nmap-mon/
   BIN_PATH=/usr/local/bin/
   BASE_FILE=base.xml
   NDIFF_FILE=ndiff.log
   NEW_RESULTS_FILE=newscanresults.xml
   ```
5. Haz que `nmap-mon.sh` sea ejecutable con el siguiente comando:

   ```bash
   # chmod +x /usr/local/share/nmap-mon/nmap-mon.sh
   ```
6. Ahora ejecuta el *script* `nmap-mon.sh` para comprobar que funciona correctamente:

   ```bash
   # /usr/local/share/nmap-mon/nmap-mon.sh
   ```
7. Abre el editor de `crontab` para ejecutar el *script* de forma automática y periódica:

   ```bash
   # crontab -e
   ```
8. Añade la siguiente línea:

   ```text
   0 * * * * /usr/local/share/nmap-mon/nmap-mon.sh
   ```

A partir de ahora recibirás alertas por correo electrónico cada vez que Ndiff detecte un cambio en tu red.

### Cómo funciona...

Ndiff es una herramienta para comparar dos escaneos de Nmap. Piensa en el `diff` tradicional, pero adaptado a informes de escaneo de Nmap. Con algo de ayuda de Bash y `cron`, configuramos una tarea que se ejecuta a intervalos regulares para escanear la red y comparar el estado actual con uno anterior con el fin de identificar diferencias entre ambos. Usamos un *script* Bash sencillo para lanzar el escaneo de monitorización y luego ejecutamos Ndiff para comparar los resultados:

```text
if [ $(cat $NDIFF_RESULTS | wc -l) -gt 0 ] then
  echo "Network changes detected in $NETWORK"
  cat $NDIFF_RESULTS
  echo "Alerting admin $ADMIN"
  mail -s "Network changes detected in $NETWORK" $ADMIN < $NDIFF_RESULTS
fi
```

### Hay más...

Puedes ajustar el intervalo entre escaneos modificando la línea de `cron`:

```text
0 * * * * /usr/local/share/nmap-mon/nmap-mon.sh
```

Para actualizar el archivo base, solo tienes que sobrescribir el archivo ubicado en `/usr/local/share/nmap-mon/`. Recuerda que si cambias los parámetros de escaneo al generar el archivo base, también debes actualizarlos en `nmap-mon.sh`.

#### Monitorización de servicios específicos

Para monitorizar servicios concretos, actualiza los parámetros de escaneo en `nmap-mon.sh`:

```text
NMAP_FLAGS="-sV -Pn"
```

Por ejemplo, si quieres monitorizar un servidor web, puedes utilizar la siguiente configuración:

```text
NMAP_FLAGS="-sV --script http-google-safe -Pn -p80,443"
```

Estas opciones limitan el escaneo de puertos a `80` y `443`, y ejecutan el *script* `http-google-safe` para comprobar si tu servidor web ha sido marcado como malicioso por el servicio *Google Safe Browsing*.

## Creación de respuestas ICMP echo reply con Nping

**Nping** es una utilidad diseñada para facilitar la construcción manual de paquetes de red. Resulta muy útil para depurar y resolver problemas en comunicaciones de red, así como para realizar análisis de tráfico.

Esta receta presenta Nping y recorre el proceso de creación y transmisión de paquetes ICMP personalizados.

### Cómo hacerlo...

Supongamos que queremos responder a un paquete *ICMP echo request* con un *echo reply* utilizando Nping. Supón que el paquete *ICMP echo request* inicial tiene la dirección IP de origen `192.168.0.10`, un ID ICMP de `520` y la cadena de datos `ping`. Con esa información, podemos construir la respuesta mediante el siguiente comando:

```bash
#nping --icmp -c 1 --icmp-type 0 --icmp-code 0 --source-ip 192.168.0.5 --dest-ip 192.168.0.10 --icmp-id 520 --icmp-seq 0 --data-string 'ping'
```

En la salida verás el paquete *ICMP echo reply* enviado con los valores tomados de los paquetes *ICMP echo request*:

```text
SENT (0.0060s) ICMP [192.168.0.5 > 192.168.0.10 Echo reply (type=0/code=0) id=520 seq=0] IP [ttl=64 id=10898 iplen=32 ]
Max rtt: N/A | Min rtt: N/A | Avg rtt: N/A
Raw packets sent: 1 (32B) | Rcvd: 0 (0B) | Lost: 1 (100.00%) Nping done: 1 IP address pinged in 1.01 seconds
```

### Cómo funciona...

Nping permite configurar fácilmente los valores de la mayoría de los campos en paquetes TCP, UDP, ARP e ICMP. El comando siguiente envía un paquete *ICMP echo reply* con los valores obtenidos del paquete *ICMP echo request*:

```bash
#nping --icmp -c 1 --icmp-type 0 --icmp-code 0 --source-ip 192.168.0.5 --dest-ip 192.168.0.10 --icmp-id 520 --icmp-seq 0 --data-string 'ping'
```

Veamos el significado de cada argumento:

- `--icmp`: establece ICMP como el protocolo que se va a utilizar.
- `-c 1`: recuento de paquetes. Envía un único paquete.
- `--icmp-type 0 --icmp-code 0`: define el tipo y el código ICMP. Este tipo corresponde a un mensaje *echo reply*.
- `--source-ip 192.168.0.5 --dest-ip 192.168.0.10`: establece las direcciones IP de origen y destino.
- `--icmp-id 520`: establece el identificador ICMP del paquete de solicitud.
- `--icmp-seq 0`: establece el número de secuencia ICMP.
- `--data-string 'ping'`: establece la cadena de datos.

### Hay más...

Nping puede configurar mediante argumentos la mayoría de los campos de paquetes TCP, UDP, ARP e ICMP, y ofrece mucha más personalización de la que mostramos aquí. Además de sus interesantes opciones de temporización y rendimiento, Nping incluye un modo llamado `echo` que resulta muy práctico al diagnosticar problemas de *firewall* o enrutamiento. Te recomiendo revisar la documentación en <https://nmap.org/nping/> para familiarizarte con esta potente herramienta y conocer más escenarios en los que puede resultarte útil.

## Gestión de múltiples perfiles de escaneo con Zenmap

Los perfiles de escaneo son combinaciones de opciones de Nmap que permiten ahorrar tiempo al lanzar escaneos.

Esta receta explica cómo añadir, editar y eliminar un perfil de escaneo en Zenmap.

### Cómo hacerlo...

Añadamos un nuevo perfil para escanear servidores web:

1. Inicia Zenmap.
2. Haz clic en **Profile** en la barra de herramientas principal.
3. Haz clic en **New Profile** o pulsa *Ctrl* + *P*. Se abrirá el **Profile Editor**.
4. Introduce un nombre de perfil y una descripción en la pestaña **Profile**.
5. Activa **Version detection** y selecciona **TCP connect scan** (`-sT`) en la pestaña **Scan**.
6. Activa **Don't ping before scanning** (-`Pn`) en la pestaña **Ping**.
7. Habilita los siguientes *scripts* en la pestaña **Scripting**:

   **http-backup-finder**

   **http-config-backup**

   **http-cors**

   **http-cross-domain-policy**

   **http-csrf**

   **http-dombased-xss**

   **http-enum**

   **http-favicon**

   **http-headers**

   **http-methods**

   **http-open-redirect**

   **http-robots.txt**

   **http-server-header**

   **http-svn-info**

   **http-title**
8. A continuación, ve a la pestaña **Target**, haz clic en **Ports to scan** (`-p`) e introduce `80`, `443`.
9. Guarda los cambios haciendo clic en **Save Changes**:

![Figura 2.1 – Selección de scripts NSE en Zenmap](assets/fig-02-01.jpg)

Tu nuevo perfil de escaneo debería aparecer disponible en el menú desplegable **Profile**. Hemos seleccionado algunos de los *scripts* disponibles para darte una idea, pero puedes ajustar el escaneo según tus necesidades.

### Cómo funciona...

Tras usar el editor para crear nuestro perfil, obtenemos el siguiente comando de Nmap:

```bash
$ nmap -sT -sV -p 80,443 -T4 -v -Pn --script http-backup-finder,http-config-backup,http-cors,http-cross-domain-policy,http-csrf,http-dombased-xss,http-enum,http-headers,http-methods,http-open-redirect,http-robots.txt,http-server-header,http-title <target>
```

Mediante el asistente de **Profile**, hemos activado el escaneo de servicios (`-sV`), limitado los puertos de escaneo a `80` y `443`, deshabilitado el descubrimiento de *hosts* (`-Pn`) y seleccionado varios *scripts* relacionados con HTTP para recopilar la máxima información posible de este servidor web. Ahora tenemos este comando guardado y accesible para futuros escaneos contra nuevos objetivos.

### Hay más...

La personalización de perfiles de escaneo puede realizarse desde la interfaz gráfica. Los perfiles predeterminados sirven como plantillas para crear otros nuevos. Veamos cómo trabajar con los perfiles de escaneo.

#### Perfiles de escaneo de Zenmap

Los perfiles predefinidos de Zenmap ayudan a los usuarios nuevos a familiarizarse con Nmap. Te recomiendo analizarlos para comprender las técnicas de escaneo disponibles en Nmap junto con algunas combinaciones útiles de sus opciones:

- Intense scan: `nmap -T4 -A -v`
- Intense scan plus UDP: `nmap -sS -sU -T4 -A -v`
- Intense scan, all TCP ports: `nmap -p 1-65535 -T4 -A -v`
- Intense scan, no ping: `nmap -T4 -A -v -Pn`
- Ping scan: `nmap -sn`
- Quick scan: `nmap -T4 -F`
- Quick scan plus: `nmap -sV -T4 -O -F --version-light`
- Quick traceroute: `nmap -sn --traceroute`
- Regular scan: `nmap`
- Slow comprehensive scan: `nmap -sS -sU -T4 -A -v -PE -PP -PS80,443 - PA3389 -PU40125 -PY -g 53 --script "default or discovery and safe"`

  > [!important] Nota importante
  > Puedes encontrar otros perfiles de escaneo en la base de datos de Rainmap Lite en <https://github.com/cldrn/rainmap-lite/wiki/Scanning-profiles>.

#### Edición o eliminación de un perfil de escaneo

Para editar o eliminar un perfil de escaneo, selecciona la entrada que deseas modificar en el menú desplegable **Profile**. Haz clic en **Profile** en la barra de herramientas principal y selecciona **Edit Selected Profile** (*Ctrl* + *E*).

Se abrirá el editor, donde podrás modificar o eliminar el perfil seleccionado.

## Ejecución de scripts Lua contra una conexión de red con Ncat

**Ncat** permite a los usuarios leer, escribir, redirigir y modificar datos de red de formas muy versátiles. Piensa en esta herramienta como una versión mejorada del tradicional **netcat**. Ncat ofrece la posibilidad de ejecutar comandos externos una vez que la conexión se ha establecido correctamente. Los usuarios pueden emplear *scripts* Lua para realizar acciones sobre los *sockets* de red creados por Ncat.

La siguiente receta muestra cómo ejecutar con Ncat un servidor HTTP contenido en un *script* Lua.

### Cómo hacerlo...

1. Ejecutar *scripts* Lua contra conexiones de red en Ncat es muy sencillo: basta con usar la opción `--lua-exec` para indicar el *script* Lua que quieres ejecutar y el puerto de escucha o el *host* al que conectarte:

   ```bash
   $ncat --lua-exec <path to Lua script> --listen <port>
   ```
2. Para iniciar un servidor web con Ncat, localiza el *script* `httpd.lua` dentro de la carpeta de *scripts* de Ncat y utiliza el siguiente comando:

   ```bash
   $ncat --lua-exec /path/to/httpd.lua --listen 8080 --keep-open
   ```
3. Ncat comenzará a escuchar en el puerto `8080` y ejecutará el *script* Lua especificado. Puedes verificar que el *script* funciona correctamente apuntando un navegador web a esa dirección y comprobando si en la salida aparece el mensaje **Got a request for**.

### Cómo funciona...

Si ya has utilizado netcat antes, tienes medio camino recorrido. Al igual que netcat, Ncat puede configurarse en modo escucha (`--listen`) y en modo conexión. Sin embargo, netcat carece de la opción `--lua-exec`, cuyo propósito es ejecutar un *script* Lua externo contra el *socket* de red. Esta opción resulta muy práctica para tareas de *scripting* orientadas a probar o depurar una gran variedad de servicios. La principal ventaja de este modo de ejecución es que los programas son multiplataforma, ya que se ejecutan sobre el mismo intérprete integrado.

El *script* `httpd.lua` es un ejemplo distribuido con Ncat para ilustrar la emulación de servicios, pero las posibilidades son prácticamente ilimitadas. Lua es un lenguaje muy potente y muchas tareas pueden automatizarse en muy pocas líneas.

### Hay más...

Ncat ofrece una amplia gama de opciones documentadas en detalle en <https://nmap.org/ncat/guide/index.html>. No dejes de consultar la documentación completa.

#### Otras formas de ejecutar comandos externos con Ncat

Ncat admite tres opciones para ejecutar programas externos:

- `--exec`: ejecuta comandos sin interpretación de *shell*.
- `--sh-exec`: ejecuta comandos pasando una cadena al *shell* del sistema.
- `--lua-exec`: ejecuta un *script* Lua mediante el intérprete integrado.


## Descubrimiento de sistemas con contraseñas débiles con Ncrack

**Ncrack** es una herramienta de auditoría y *cracking* de autenticación en red diseñada para identificar sistemas con credenciales débiles. Es muy flexible y admite protocolos de red populares como FTP, SSH, Telnet, HTTP(S), POP3(S), SMB, RDP, VNC, SIP, Redis, PostgreSQL y MySQL.

En esta receta aprenderás a instalar Ncrack para encontrar sistemas con contraseñas débiles.

### Preparación

Descarga la última versión estable de Ncrack desde <https://nmap.org/ncrack/>. En este momento, la última versión es la 0.7:

```bash
$wget https://nmap.org/ncrack/dist/ncrack-0.7.tar.gz
```

Descomprime el archivo y entra en el nuevo directorio:

```bash
$ tar -zxf ncrack-0.7.tar.gz
$ cd ncrack-0.7
```

Configura y compila Ncrack con el siguiente comando:

```bash
$./configure && make
```

Por último, instálalo en tu sistema:

```bash
#make install
```

Ahora deberías poder usar Ncrack desde cualquier ruta del sistema.

### Cómo hacerlo...

Para iniciar un ataque de diccionario básico contra un servidor SSH, utiliza el siguiente comando:

```bash
$ncrack ssh://<target>:<port>
```

Ncrack usará la configuración por defecto para probar el servidor SSH que se ejecuta en la dirección IP y el puerto especificados. Esto puede tardar un tiempo según las condiciones de la red:

```text
Discovered credentials for ssh on 192.168.1.2 22/tcp:
192.168.1.2 22/tcp ssh: guest 12345
Ncrack done: 1 service scanned in 56 seconds. Ncrack finished.
```

En este caso, encontramos con éxito las credenciales de la cuenta `guest`. Alguien debería haber sabido que `12345` no es una buena contraseña.

### Cómo funciona...

Ncrack recibe como argumentos el *hostname* o la dirección IP del objetivo y el servicio a auditar. Los objetivos y servicios pueden definirse así:

```text
<[service-name]>://<target>:<[port-number]>
```

El comando más simple requiere un objetivo y la especificación del servicio. Otra forma de ejecutar el escaneo anterior es la siguiente:

```bash
$ncrack 192.168.1.2:22
Starting Ncrack 0.7 ( http://ncrack.org ) at 2020-10-08 22:10 EST Discovered credentials for ssh on 192.168.1.2 22/tcp:
192.168.1.2 22/tcp ssh: guest 12345 192.168.1.2 22/tcp ssh: admin money$
Ncrack done: 1 service scanned in 156.03 seconds. Ncrack finished.
```

En este caso, Ncrack detectó automáticamente el servicio SSH a partir del número de puerto indicado en el objetivo y realizó una auditoría de contraseñas utilizando los diccionarios por defecto incluidos en Ncrack. Por suerte, esta vez encontramos dos cuentas con contraseñas débiles.

### Hay más...

Como hemos visto, Ncrack ofrece varias formas de especificar objetivos, pero va un paso más allá con funciones muy útiles, como la capacidad de pausar y reanudar sesiones. Exploraremos brevemente algunas de sus opciones, aunque te recomiendo consultar la documentación oficial en <https://nmap.org/ncrack/man.html> para ver la lista completa.

#### Configuración de opciones de autenticación

Ncrack no sería una buena herramienta de auditoría de inicios de sesión en red sin opciones para ajustar el proceso de autenticación. Los usuarios de Ncrack pueden emplear sus propias listas de usuarios y contraseñas con las opciones `-U` y `-P`, respectivamente, si las listas incluidas (dentro del directorio `/lists`) no resultan adecuadas:

```bash
$ ncrack -U <user list file> -P <password list file> <[service- name]>://<target>:<[port-number]>
```

De lo contrario, si tenemos un nombre de usuario o una contraseña específicos que deseamos probar, podemos usar las opciones `--user` y `--pass`:

```bash
$ ncrack --user <username> <[service-name]>://<target>:<[port-number]>
$ ncrack --pass <password> <[service-name]>://<target>:<[port-number]>
```

#### Pausa y reanudación de sesiones

Ncrack permite reanudar escaneos incompletos mediante la opción `--resume`. Si tuviste que detener una sesión, basta con reanudarla pasando el nombre de archivo de la sesión anterior:

```bash
$ncrack --resume cracking-session <[service-name]>://<target>:<[port-number]>
```

Si quieres definir el nombre del archivo de sesión para poder reanudarla más adelante en caso necesario, utiliza la opción `--save`:

```bash
$ncrack --save cracking-session <[service-name]>://<target>:<[port-number]>
```

## Uso de Ncat para diagnosticar un cliente de red

Ncat puede utilizarse para una amplia variedad de tareas, incluido el diagnóstico de comunicaciones de red. La facilidad para configurarlo como *proxy* resulta muy útil cuando necesitamos analizar el tráfico enviado por un cliente de red. Con la ayuda de Ncat podemos inspeccionar los datos intercambiados e identificar posibles errores.

Esta receta describe cómo usar Ncat para analizar las comunicaciones de red entre un servidor remoto y nuestro cliente local.

### Cómo hacerlo...

Inicia un *listener* local con Ncat:

```bash
$ncat -l -k 5555 --hex-dump client.txt
```

Ahora tenemos un *listener* en el puerto `5555` de `localhost`. Es momento de configurar nuestro cliente para que se conecte a nuestra dirección IP local (también funciona con direcciones IP remotas). Conéctate al *listener* para ver el tráfico que envía el cliente. Por ejemplo, para ver qué sondas se envían durante un escaneo de detección de servicios, usamos:

```bash
$nmap -sV -p 5555 localhost
```

El tráfico enviado se mostrará en la salida de nuestro primer comando `ncat`:

```bash
$ncat -l -k 5555 --hex-dump client.txt
versionbind??SMB@@?PC NETWORK PROGRAM 1.0MICROSOFT NETWORKS 1.03MICROSOFT NETWORKS 3.0LANMAN1.0LM1.2X002SambaNT LANMAN 1.0NT LM 0.12CNXN2????host::GET / HTTP/1.0
OPTIONS / HTTP/1.0
OPTIONS / RTSP/1.0
?(r????|
```

Según el cliente, la configuración puede admitir *proxies* de forma nativa. Si no es así, utiliza la dirección IP del *host* donde se ejecuta tu *listener*. Ten en cuenta que quizá no puedas cambiar el puerto, pero puedes usar el mismo puerto en tu máquina local como alternativa. El volcado hexadecimal se guardará en el archivo `client.txt`:

![Figura 2.2 – Volcado hexadecimal del tráfico enviado por el cliente](assets/fig-02-02.jpg)

### Cómo funciona...

El comando `ncat` inicia un *listener* en el puerto `5555` de `localhost` (`-l 5555`) que acepta múltiples conexiones (`-k`) y guarda la salida en formato hexadecimal (`--hex-dump client.txt`). En este caso, Ncat actúa como un *proxy* entre el servidor local o remoto y nuestro cliente (Nmap), al que se le indica conectarse al *proxy*. En este ejemplo no estamos reenrutando el tráfico de red, aunque es posible hacerlo. La salida que muestra Ncat corresponde al tráfico enviado por el cliente.

La opción clave aquí es `--hex-dump`, que nos permite ver aquellos caracteres no imprimibles habituales en el tráfico de red. El formato hexadecimal facilita el análisis y la comparación con los resultados esperados. Si algo no se está enviando correctamente, lo detectaremos al leer esa salida.

### Hay más...

Dado que Ncat admite canales cifrados de serie, una solución sencilla para proteger servicios que se comunican en texto plano consiste en tunelizar el tráfico por un canal cifrado con Ncat. Ncat puede encadenar varios comandos para lograrlo, como en este ejemplo:

```bash
ncat -l localhost 143 --sh-exec "ncat --ssl imap.packtpub.com 993"
```

Una vez que el cliente se conecta al puerto local `143`, Ncat establece la conexión con `imap.packtpub.com` a través de un canal cifrado (`--ssl`). Cuando el tráfico de red sale de la máquina, viaja protegido por el canal SSL.

## Defensa frente a escaneos de detección de servicios de Nmap

Si formas parte del *blue team* de una organización, es probable que ya mantengas algún *host* señuelo (*decoy*) en tu red. ¿Pero qué hay de implementar algo que ralentice a los atacantes? Como Nmap es una de las herramientas más populares para *port scanning*, conviene desplegar mecanismos que dificulten los escaneos.

En esta receta aprenderás cómo hacer que Nmap quede escaneando indefinidamente cuando se ejecuta un escaneo de detección de servicios contra un objetivo.

### Cómo hacerlo...

Para iniciar un servicio HTTP falso que envíe datos aleatorios indefinidamente en un *host* Linux, utiliza el siguiente comando de Ncat:

```bash
$ncat -l 127.0.0.1 8080 -c "echo 'HTTP/1.1 200 OK\r\n\r\n'; cat /dev/urandom" -k
```

Se iniciará un nuevo servicio en el puerto `8080` de tu `localhost`. Si un atacante ejecuta un escaneo de detección de servicios con Nmap (`-sV`), el servicio impedirá que Nmap cierre el *socket* de red y, por tanto, el escaneo nunca finalizará.

### Cómo funciona...

El comando Ncat anterior simplemente escucha en el puerto TCP `8080` de la dirección IP local (`-l 127.0.0.1 8080`) y ejecuta un comando del sistema con la opción `-c`. También se usa la opción `-k` para permitir múltiples conexiones, de modo que el *socket* no se cierre tras conectarse el primer cliente. El comando ejecutado se compone de dos partes:

- Una cabecera de protocolo falsa: `echo 'HTTP/1.1 200 OK\r\n\r\n'`
- Un flujo de datos aleatorios: `cat /dev/urandom`

La cabecera de protocolo de aplicación falsa confunde al escáner, haciendo que inicie una operación de lectura que solo terminará cuando concluya la transmisión de datos, algo que nunca ocurre. Además, Nmap imprime los resultados únicamente cuando termina de procesar todos los *hosts* del grupo, por lo que, si un *host* no finaliza, no se muestra ningún resultado de ese grupo y el atacante no podrá ver el informe parcial. Mediante el pseudodispositivo `/dev/urandom` generamos un cuerpo de mensaje infinito que se añade a la respuesta y produce esta condición de respuesta infinita.

### Hay más...

Aunque es básica, esta técnica resulta bastante efectiva y no solo funciona contra Nmap. Te sorprendería lo frágiles que son algunos escáneres de vulnerabilidades, y este es solo un método para entorpecer sus resultados. Conviene ser creativo y analizar cómo funciona el escáner para identificar posibles vectores de defensa. En esta receta usamos una cabecera HTTP para engañar al escáner, pero otros protocolos también pueden ser susceptibles.

#### Ataques a los web crawlers de los escáneres de seguridad

Programar *web crawlers* y gestionar la combinación infinita de etiquetas y campos presentes en HTML mal formado es complejo. Los escáneres suelen incorporar *web crawlers* para enumerar la superficie de ataque e incluso detectar vulnerabilidades. Al apuntar contra el motor de *web crawling* de los escáneres podemos alterar su comportamiento. Entre las tácticas habituales contra *web crawlers* se incluyen servidores web con bucles de enlaces, páginas con gran profundidad de enlaces anidados y generación dinámica de contenido, entre muchas otras. Prueba estas técnicas frente a escáneres de seguridad para descubrir estrategias defensivas interesantes.

---

[← Capítulo 1](01%20-%20Cap%C3%ADtulo%201%20-%20Fundamentos%20de%20Nmap.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 3 →](03%20-%20Cap%C3%ADtulo%203%20-%20Escaneo%20de%20redes.md)
