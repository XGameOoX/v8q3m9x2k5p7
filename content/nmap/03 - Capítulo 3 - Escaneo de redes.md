# Capítulo 3: Escaneo de redes

[← Capítulo 2](02%20-%20Cap%C3%ADtulo%202%20-%20Familiariz%C3%A1ndose%20con%20la%20familia%20de%20Nmap.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 4 →](04%20-%20Cap%C3%ADtulo%204%20-%20Tareas%20de%20reconocimiento.md)

En la industria de la seguridad de la información, Nmap sigue siendo la herramienta de facto para el escaneo de redes y deja muy atrás a los demás escáneres gracias a sus prestaciones avanzadas, como el soporte para IPv6, cientos de scripts NSE, opciones avanzadas de configuración y varios modos de escaneo. Nmap integra numerosas técnicas de *ping scan* y *port scanning* aportadas por investigadores de seguridad de todo el mundo para el descubrimiento de *hosts* y servicios.

Los *hosts* protegidos por sistemas de filtrado de paquetes, como *firewalls* o **sistemas de prevención de intrusiones** (**IPS**), pueden devolver resultados incorrectos debido a reglas que bloquean ciertos tipos de protocolos. En estas situaciones, Nmap destaca porque permite probar con facilidad distintas técnicas de escaneo, o una combinación de ellas, para sortear dichas restricciones e incluso ajustar el escaneo para que el tráfico resulte menos sospechoso. Conocer estas técnicas de escaneo y saber cómo combinarlas es indispensable para realizar escaneos exhaustivos.

Los administradores de sistemas comprenderán el funcionamiento interno de las distintas técnicas de escaneo y, con suerte, valorarán la importancia de endurecer sus reglas de filtrado de tráfico para proteger mejor sus redes.

Este capítulo presenta las principales técnicas de *ping scan*: `TCP SYN`, `TCP ACK`, UDP, IP, ICMP y *broadcast* para el descubrimiento de *hosts*. También se describen otros trucos útiles para el escaneo, como forzar la resolución DNS, aleatorizar el orden de los *hosts*, añadir datos aleatorios y escanear direcciones IPv6.

> [!important] Nota importante
> No olvides visitar también la guía de referencia oficial sobre descubrimiento de *hosts* en <https://nmap.org/book/man-host-discovery.html>, que abarca más técnicas de escaneo.

Este capítulo cubre las siguientes recetas:

- Descubrimiento de *hosts* con *ping scans* TCP SYN
- Descubrimiento de *hosts* con *ping scans* TCP ACK
- Descubrimiento de *hosts* con *ping scans* UDP
- Descubrimiento de *hosts* con *ping scans* ICMP
- Descubrimiento de *hosts* con *ping scans* SCTP INIT
- Descubrimiento de *hosts* con *ping scans* de protocolo IP
- Descubrimiento de *hosts* con *ping scans* ARP
- Ejecución de *ping scans* avanzados
- Descubrimiento de *hosts* con *ping scans* *broadcast*
- Escaneo de direcciones IPv6
- Suplantación (*spoofing*) de la IP de origen de un escaneo
- Uso de *port scanning* para el descubrimiento de *hosts*

## Descubrimiento de *hosts* con *ping scans* TCP SYN

Los *ping scans* se utilizan para detectar *hosts* activos en una red. El proceso predeterminado de descubrimiento de *hosts* de Nmap envía paquetes TCP SYN, TCP ACK e ICMP para determinar si un *host* responde, pero si un *firewall* bloquea estas solicitudes, el equipo se marcará como desconectado. Por suerte, Nmap admite una técnica denominada *TCP SYN ping scan*, muy útil para sondear distintos puertos con el fin de averiguar si un *host* está en línea o, al menos, si cuenta con reglas de filtrado más permisivas.

Esta receta explica el *TCP SYN ping scan* y sus opciones relacionadas.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando:

```bash
# nmap -sn -PS <target>
```

Deberías ver una lista de *hosts* detectados en el rango objetivo mediante *TCP SYN ping scanning*:

```bash
# nmap -sn -PS 192.1.1/24
Nmap scan report for 192.168.0.1
Host is up (0.060s latency).
Nmap scan report for 192.168.0.2
Host is up (0.0059s latency).
Nmap scan report for 192.168.0.3
Host is up (0.063s latency).
Nmap scan report for 192.168.0.5
Host is up (0.062s latency).
Nmap scan report for 192.168.0.7
Host is up (0.063s latency).
Nmap scan report for 192.168.0.22
Host is up (0.039s latency).
Nmap scan report for 192.168.0.59
Host is up (0.00056s latency).
Nmap scan report for 192.168.0.60
Host is up (0.00014s latency).
Nmap done: 256 IP addresses (8 hosts up) scanned in 8.51 seconds
```

### Cómo funciona...

La opción `-sn` indica a Nmap que omita la fase de *port scanning* y realice únicamente el descubrimiento de *hosts*. El flag `-PS` le indica a Nmap que utilice un *TCP SYN ping scan*. Este tipo de *ping scan* funciona de la siguiente manera:

1. Nmap envía un paquete TCP SYN al puerto `80`.
2. Si el puerto está cerrado, el *host* responde con un paquete RST.
3. Si el puerto está abierto, el *host* responde con un paquete TCP SYN/ACK, lo que indica que se puede establecer una conexión.
4. A continuación, se envía un paquete RST para restablecer esa conexión.

El bloque CIDR `/24` en `192.168.1.1/24` indica que queremos escanear las 254 direcciones IP del rango de red comprendido entre `192.168.1.1` y `192.168.1.254`.

### Hay más...

Los *ping scans* TCP SYN pueden resultar muy eficaces para determinar si hay *hosts* activos en una red. Aunque Nmap envía más sondas de forma predeterminada, su comportamiento es configurable y podemos elegir qué puertos sondear. Veamos más detalles sobre el descubrimiento de *hosts* con *ping scans* TCP SYN.

#### *Ping scans* TCP SYN con privilegios frente a sin privilegios

Ejecutar un *TCP SYN ping scan* como usuario sin privilegios, que no puede enviar *raw packets*, hace que Nmap utilice la llamada al sistema `connect()` para enviar el paquete TCP SYN. En este caso, Nmap interpreta un paquete `SYN`/`ACK` cuando la función finaliza correctamente, y un paquete RST cuando recibe el mensaje de error `ECONNREFUSED`.

#### *Firewalls* y filtrado de tráfico

Muchos sistemas están protegidos por algún tipo de filtrado de tráfico, por lo que conviene probar siempre distintas técnicas de *ping scan*. En el siguiente ejemplo se muestra un escaneo en el que un *host* en línea aparece como desconectado, pero en realidad solo se encontraba detrás de un sistema de filtrado de tráfico que bloqueaba las solicitudes TCP ACK e ICMP:

```bash
# nmap -sn 0xdeadbeefcafe.com
Note: Host seems down. If it is really up, but blocking our ping probes, try -Pn
Nmap done: 1 IP address (0 hosts up) scanned in 4.68 seconds
# nmap -sn -PS 0xdeadbeefcafe.com
Nmap scan report for 0xdeadbeefcafe.com (52.20.139.72) Host is up (0.062s latency).
rDNS record for 52.20.139.72: ec2-52-20-139-72.compute- 1.amazonaws.com
Nmap done: 1 IP address (1 host up) scanned in 0.10 seconds
```

Durante un *TCP SYN ping scan*, Nmap utiliza las respuestas SYN/ACK y RST para determinar si el *host* responde. Conviene tener en cuenta que existen *firewalls* configurados para descartar paquetes RST. En ese caso, la técnica de *TCP SYN ping scan* fallaría a menos que enviemos las sondas a puertos abiertos:

```bash
# nmap -sn -PS80 <target>
```

Puedes especificar la lista de puertos que se utilizará con `-PS` (una lista de puertos, un rango o una combinación) de la siguiente forma:

```bash
# nmap -sn -PS80,21,53 <target>
# nmap -sn -PS1-1000 <target>
# nmap -sn -PS80,100-1000 <target>
```

Por ejemplo, al escanear redes Microsoft Windows, tendría sentido personalizar la sonda SYN para usar los puertos `139` y `445`, dos puertos muy habituales en ese sistema operativo.

## Descubrimiento de *hosts* con *ping scans* TCP ACK

De forma similar al *TCP SYN ping scan*, el *TCP ACK ping scan* determina si un *host* responde. Puede emplearse para detectar *hosts* que bloquean paquetes SYN y solicitudes *ICMP echo*, aunque lo más probable es que los *firewalls* modernos con seguimiento de estado (*stateful*) bloqueen esta técnica porque envía paquetes TCP ACK falsos asociados a conexiones inexistentes.

Esta receta muestra cómo realizar un *TCP ACK ping scan* y sus opciones relacionadas.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando:

```bash
# nmap -sn -PA <target>
```

El resultado es una lista de *hosts* que respondieron a los paquetes TCP ACK enviados y que, por tanto, están en línea:

```bash
# nmap -sn -PA 192.168.0.1/24
Nmap scan report for 192.168.0.1 Host is up (0.060s latency).
Nmap scan report for 192.168.0.60 Host is up (0.00014s latency).
Nmap done: 256 IP addresses (2 hosts up) scanned in 6.11 seconds
```

### Cómo funciona...

La opción `-sn` indica a Nmap que omita la fase de escaneo de puertos y realice solo el descubrimiento de *hosts*. El flag `-PA` le indica a Nmap que use un *TCP ACK ping scan*. Un *TCP ACK ping scan* funciona de la siguiente manera:

- Nmap envía un paquete TCP vacío con el flag ACK activado al puerto `80` (el puerto predeterminado, aunque se puede asignar una lista de puertos alternativa).
- Si el *host* está desconectado, no debería responder a esta solicitud. En caso contrario, devolverá un paquete RST y se considerará en línea. Los paquetes RST se envían porque el paquete TCP ACK recibido no corresponde a ninguna conexión válida existente.

### Hay más...

Los *ping scans* TCP ACK utilizan el puerto `80` de forma predeterminada, pero este comportamiento puede configurarse. Además, esta técnica de escaneo requiere privilegios para crear *raw packets*. A continuación, veremos más detalles sobre las limitaciones de los escaneos sin privilegios y sus opciones de configuración.

#### *Ping scans* TCP ACK con privilegios frente a sin privilegios

Los *ping scans* TCP ACK deben ejecutarse como usuario con privilegios. De lo contrario, se utiliza la llamada al sistema `connect()` para enviar un paquete TCP SYN vacío. Por consiguiente, cuando se ejecuta sin privilegios, el *TCP ACK ping scan* no aplicará la técnica TCP ACK descrita anteriormente, sino que realizará un *TCP SYN ping scan* en su lugar.

#### Selección de puertos en *ping scans* TCP ACK

Además, puedes elegir qué puertos sondear con esta técnica indicándolos a continuación de la opción `-PA` (una lista separada por comas, un rango o una combinación):

```bash
# nmap -sn -PA21,22,80 <target>
# nmap -sn -PA80-150 <target>
# nmap -sn -PA22,1000-65535 <target>
```

## Descubrimiento de *hosts* con *ping scans* UDP

Los *ping scans* se utilizan para determinar si un *host* responde y puede considerarse en línea. Los *ping scans* UDP tienen la ventaja de poder detectar sistemas situados detrás de *firewalls* con filtrado TCP estricto pero que han dejado UDP expuesto.

Esta receta describe cómo realizar un *UDP ping scan* con Nmap y sus opciones relacionadas.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando:

```bash
# nmap -sn -PU <target>
```

Nmap determinará si el objetivo es accesible mediante un *UDP ping scan*:

```bash
# nmap -sn -PU scanme.nmap.org
Nmap scan report for scanme.nmap.org (45.33.32.156) Host is up (0.13s latency).
Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
Nmap done: 1 IP address (1 host up) scanned in 7.92 seconds
```

### Cómo funciona...

La opción `-sn` indica a Nmap que omita la fase de escaneo de puertos y realice únicamente el descubrimiento de *hosts*, y `-PU` le indica que utilice un *UDP ping scan*. El *UDP ping scanning* funciona de la siguiente manera:

1. Nmap envía un paquete UDP vacío al puerto objetivo.
2. Si el *host* está en línea, debería devolver un error ICMP de puerto inalcanzable (*port unreachable*).
3. Si el *host* está desconectado, podrían devolverse distintos mensajes de error ICMP.

### Hay más...

Los puertos abiertos que no responden a paquetes UDP vacíos generarán falsos positivos al ser sondeados. Esos servicios simplemente ignorarán los paquetes UDP y el *host* quedará marcado erróneamente como desconectado. Por ello, conviene seleccionar puertos cerrados como objetivo para obtener mejores resultados.

### Selección de puertos en *ping scans* UDP

Para especificar los puertos que se van a sondear, añade la lista o el rango de puertos después de la opción `-PU`, como se muestra a continuación:

```bash
# nmap -sn -PU1337,11111 scanme.nmap.org
# nmap -sn -PU1337 scanme.nmap.org
# nmap -sn -PU1337-1339 scanme.nmap.org
```

## Descubrimiento de *hosts* con *ping scans* ICMP

Los *ping scans* se utilizan para determinar si un *host* está en línea. Los mensajes *ICMP echo request* se diseñaron específicamente para esta tarea y, como es natural, los *ping scans* ICMP utilizan estos paquetes para detectar de forma fiable el estado de un *host*.

Esta receta describe cómo realizar un *ICMP ping scan* con Nmap y los flags disponibles para los distintos tipos de mensajes ICMP admitidos.

### Cómo hacerlo...

Para enviar una solicitud *ICMP echo request*, abre tu terminal e introduce el siguiente comando:

```bash
# nmap -sn -PE <target>
```

Si el *host* respondió, deberías ver algo similar a lo siguiente:

```bash
# nmap -sn -PE scanme.nmap.org
Nmap scan report for scanme.nmap.org (74.207.244.221) Host is up (0.089s latency).
Nmap done: 1 IP address (1 host up) scanned in 13.25 seconds
```

### Cómo funciona...

Las opciones `-sn -PE` indican a Nmap que envíe un paquete *ICMP echo request* al *host* `scanme.nmap.org`. Podemos determinar que un *host* está en línea si recibimos un *ICMP echo reply* como respuesta a esta sonda. Mediante la opción `--packet-trace`, podemos ver qué ocurre entre bastidores:

```text
SENT (0.0775s) ICMP 192.168.1.102 > 74.207.244.221 Echo request
(type=8/code=0) ttl=56 id=58419 iplen=28
RCVD (0.1671s) ICMP 74.207.244.221 > 192.168.1.102 Echo reply
(type=0/code=0) ttl=53 id=24879 iplen=28
Nmap scan report for scanme.nmap.org (74.207.244.221) Host is up (0.090s latency).
Nmap done: 1 IP address (1 host up) scanned in 0.23 seconds
```

### Hay más...

El *ICMP ping scanning* admite varios tipos de mensajes ICMP. Aunque el tráfico ICMP remoto suele estar bloqueado, por lo general está permitido en redes locales. En la siguiente sección puedes conocer más sobre las opciones de configuración del *ICMP ping scan*.

#### Redes locales frente a redes remotas

Por desgracia, ICMP lleva mucho tiempo en uso y los administradores de sistemas suelen bloquear los paquetes ICMP remotos. Sin embargo, sigue siendo una técnica de *ping* muy útil para monitorizar redes locales.

#### Tipos de ICMP

Se pueden utilizar otros mensajes ICMP para el descubrimiento de *hosts*, y Nmap admite los mensajes *ICMP timestamp reply* (`-PP`) y *address mask reply* (`-PM`). Estas variantes pueden eludir *firewalls* mal configurados que solo bloquean solicitudes *ICMP echo*:

```bash
$ nmap -sn -PP <target>
$ nmap -sn -PM <target>
```

## Descubrimiento de *hosts* con *ping scans* SCTP INIT

Los paquetes SCTP pueden utilizarse para determinar si un *host* está en línea enviando paquetes SCTP INIT y buscando respuestas `ABORT` o INIT ACK. Nmap implementa una técnica eficaz denominada *SCTP INIT ping scan*.

Esta receta describe cómo lanzar *ping scans* SCTP INIT desde Nmap.

### Cómo hacerlo...

Abre tu terminal y utiliza la opción `-PY`:

```bash
# nmap -sn -PY <target>
```

La salida sigue el mismo formato que los demás tipos de *ping scans*:

```bash
# nmap -sn -PY scanme.nmap.org
Nmap scan report for scanme.nmap.org (45.33.32.156) Host is up (0.15s latency).
Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
Nmap done: 1 IP address (1 host up) scanned in 4.31 seconds
```

### Cómo funciona...

Las opciones `-sn -PY` indican a Nmap que envíe un *SCTP INIT ping scan* contra el *host* `scanme.nmap.org` para determinar si está en línea. Nmap intenta iniciar una conexión hacia un servicio enviando un paquete SCTP INIT y espera un mensaje `ABORT` o SCTP ACK, que indican que el servicio está cerrado o abierto, respectivamente. Cualquiera de ambos mensajes revela que el *host* está en línea. Usemos la opción `--packet-trace` para ver todos los paquetes enviados:

```text
SENT (0.0194s) SCTP 192.168.0.14:41354 > 45.33.32.156:80 ttl=50
id=7028 iplen=52
RCVD (0.1604s) SCTP 45.33.32.156:80 > 192.168.0.14:41354 ttl=49 id=0
iplen=36
NSOCK INFO [0.1610s] nsock_iod_new2(): nsock_iod_new (IOD #1) NSOCK INFO [0.1610s] nsock_connect_udp(): UDP connection requested to 127.0.1.1:53 (IOD #1) EID 8
NSOCK INFO [0.1610s] nsock_read(): Read request from IOD #1 [127.0.1.1:53] (timeout: -1ms) EID 18
NSOCK INFO [0.1610s] nsock_write(): Write request for 43 bytes to IOD #1 EID 27 [127.0.1.1:53]
NSOCK INFO [0.1610s] nsock_trace_handler_callback(): Callback: CONNECT SUCCESS for EID 8 [127.0.1.1:53]
NSOCK INFO [0.1610s] nsock_trace_handler_callback(): Callback: WRITE SUCCESS for EID 27 [127.0.1.1:53]
NSOCK INFO [0.1850s] nsock_trace_handler_callback(): Callback: READ SUCCESS for EID 18 [127.0.1.1:53] (316 bytes)
NSOCK INFO [0.1850s] nsock_read(): Read request from IOD #1 [127.0.1.1:53] (timeout: -1ms) EID 34
NSOCK INFO [0.1850s] nsock_iod_delete(): nsock_iod_delete (IOD #1) NSOCK INFO [0.1850s] nevent_delete(): nevent_delete on event #34 (type READ)
Nmap scan report for scanme.nmap.org (45.33.32.156) Host is up (0.14s latency).
Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
Nmap done: 1 IP address (1 host up) scanned in 0.19 seconds
```

Las dos primeras líneas muestran el mensaje SCTP y la respuesta utilizada para determinar que el *host* estaba en línea:

```text
SENT (0.0194s) SCTP 192.168.0.14:41354 > 45.33.32.156:80 ttl=50
id=7028 iplen=52
RCVD (0.1604s) SCTP 45.33.32.156:80 > 192.168.0.14:41354 ttl=49 id=0
iplen=36
```

### Hay más...

El escaneo SCTP INIT puede personalizarse igual que los demás métodos de escaneo. Repasemos algunas de las opciones disponibles para esta técnica.

#### *Ping scans* SCTP INIT sin privilegios

Los *ping scans* SCTP INIT requieren ejecutarse como usuario con privilegios en equipos Unix. Esta técnica de escaneo no cuenta con un método alternativo (*fallback*) como ocurre con el *ACK ping scan*; simplemente no se ejecutará si intentas lanzarla sin privilegios.

#### Selección de puertos en *ping scans* SCTP INIT

Puedes elegir los puertos que deseas sondear indicándolos después de la opción `-PY`:

```bash
# nmap -sn -PY21,22,80 <target>
# nmap -sn -PY80-81 <target>
# nmap -sn -PY22,1000-1005 <target>
```

## Descubrimiento de *hosts* con *ping scans* de protocolo IP

Nmap admite una técnica de escaneo interesante llamada *IP protocol ping scan*. Intenta determinar si un *host* está en línea enviando paquetes IP con distintos protocolos.

Esta receta describe cómo realizar *ping scans* de protocolo IP.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando:

```bash
# nmap -sn -PO <target>
```

Si el *host* respondió a cualquiera de las solicitudes, deberías ver algo parecido a lo siguiente:

```bash
# nmap -sn -PO scanme.nmap.org
Nmap scan report for scanme.nmap.org (45.33.32.156) Host is up (0.18s latency).
Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
Nmap done: 1 IP address (1 host up) scanned in 0.40 seconds
```

### Cómo funciona...

Las opciones `-sn -PO` indican a Nmap que realice un *IP protocol ping scan* sobre el *host* `scanme.nmap.org`.

De forma predeterminada, esta técnica utiliza los protocolos IGMP, IP-in-IP e ICMP para intentar determinar si el *host* está en línea. El uso de `--packet-trace` mostrará más detalles de lo que ocurrió entre bastidores:

```bash
# nmap -sn -PO --packet-trace scanme.nmap.org
SENT (5.0337s) ICMP [192.168.0.5 > 45.33.32.156 Echo request
(type=8/code=0) id=33907 seq=0] IP [ttl=47 id=28320 iplen=28 ]
SENT (5.0338s) IGMP (2) 192.168.0.5 > 45.33.32.156: ttl=37 id=41324
iplen=28
SENT (5.0340s) IP (4) 192.168.0.5 > 45.33.32.156: ttl=42 id=42854
iplen=20
RCVD (5.2153s) ICMP [45.33.32.156 > 192.168.0.5 Echo reply
(type=0/code=0) id=33907 seq=0] IP [ttl=49 id=39869 iplen=28 ] NSOCK INFO [5.2160s] nsock_iod_new2(): nsock_iod_new (IOD #1) NSOCK INFO [5.2160s] nsock_connect_udp(): UDP connection requested to 127.0.1.1:53 (IOD #1) EID 8
NSOCK INFO [5.2160s] nsock_read(): Read request from IOD #1 [127.0.1.1:53] (timeout: -1ms) EID 18
NSOCK INFO [5.2160s] nsock_write(): Write request for 43 bytes to IOD #1 EID 27 [127.0.1.1:53]
NSOCK INFO [5.2160s] nsock_trace_handler_callback(): Callback: CONNECT SUCCESS for EID 8 [127.0.1.1:53]
NSOCK INFO [5.2160s] nsock_trace_handler_callback(): Callback: WRITE SUCCESS for EID 27 [127.0.1.1:53]
NSOCK INFO [5.3930s] nsock_trace_handler_callback(): Callback: READ SUCCESS for EID 18 [127.0.1.1:53] (288 bytes)
NSOCK INFO [5.3930s] nsock_read(): Read request from IOD #1 [127.0.1.1:53] (timeout: -1ms) EID 34
NSOCK INFO [5.3930s] nsock_iod_delete(): nsock_iod_delete (IOD #1) NSOCK INFO [5.3930s] nevent_delete(): nevent_delete on event #34 (type READ)
Nmap scan report for scanme.nmap.org (45.33.32.156)
Host is up (0.18s latency).
Other addresses for scanme.nmap.org (not scanned): 2600:3c01::f03c:91ff:fe18:bb2f
Nmap done: 1 IP address (1 host up) scanned in 5.39 seconds
```

Fíjate en las tres líneas que comienzan con la palabra clave `SENT`, donde se muestran los paquetes ICMP, IGMP e IP-in-IP:

```text
SENT (5.0337s) ICMP [192.168.0.5 > 45.33.32.156 Echo request
(type=8/code=0) id=33907 seq=0] IP [ttl=47 id=28320 iplen=28 ]
SENT (5.0338s) IGMP (2) 192.168.0.5 > 45.33.32.156: ttl=37 id=41324
iplen=28
SENT (5.0340s) IP (4) 192.168.0.5 > 45.33.32.156: ttl=42 id=42854
iplen=20
```

De los tres, solo ICMP respondió. Sin embargo, esto fue suficiente para revelar que el *host* está en línea:

```text
RCVD (5.2153s) ICMP [45.33.32.156 > 192.168.0.5 Echo reply
(type=0/code=0) id=33907 seq=0] IP [ttl=49 id=39869 iplen=28 ]
```

### Hay más...

El *IP protocol ping scan* es una técnica interesante que puede configurarse mediante unas pocas opciones de Nmap. Veamos cómo cambiar el protocolo utilizado, añadir datos aleatorios adicionales y qué protocolos son compatibles.

#### Configuración de protocolos IP alternativos

También puedes indicar los protocolos IP que se utilizarán listándolos después de la opción `-PO`. Por ejemplo, para usar los protocolos ICMP (número de protocolo 1), IGMP (número de protocolo 2) y UDP (número de protocolo 17), se puede emplear el siguiente comando:

```bash
# nmap -sn -PO1,2,17 scanme.nmap.org
```

#### Generación de datos aleatorios para los paquetes IP

Todos los paquetes enviados con esta técnica estarán vacíos. Recuerda que puedes generar datos aleatorios para incluirlos en estos paquetes mediante la opción `--data-length`:

```bash
# nmap -sn -PO --data-length 100 scanme.nmap.org
```

#### Protocolos IP compatibles y sus *payloads*

Los protocolos que rellenan todas sus cabeceras de protocolo cuando se utilizan son los siguientes:

- **TCP**: número de protocolo 6
- **UDP**: número de protocolo 17
- **ICMP**: número de protocolo 1
- **IGMP**: número de protocolo 2
- **IP-in-IP**: número de protocolo 4
- **SCTP**: número de protocolo 132

Para cualquiera de los demás protocolos IP, se enviará un paquete que contiene únicamente la cabecera IP.

## Descubrimiento de *hosts* con *ping scans* ARP

Los *ping scans* ARP son la forma más eficaz de detectar *hosts* en redes LAN. Esto los convierte en la técnica preferida al escanear redes Ethernet locales, y Nmap los utilizará incluso si se han especificado otras opciones de *ping*. Otra ventaja interesante es que Nmap emplea su propio algoritmo para optimizar esta técnica de escaneo. Esta receta recorre el proceso de lanzar un *ARP ping scan* y sus opciones disponibles.

### Cómo hacerlo...

Abre tu terminal favorito e introduce el siguiente comando:

```bash
# nmap -sn -PR <target>
```

Deberías ver una lista de *hosts* que respondieron a las solicitudes ARP:

```bash
# nmap -sn -PR 192.168.0.1/24
Nmap scan report for 192.168.0.1 Host is up (0.0039s latency).
MAC Address: F4:B7:E2:0A:DA:18 (Hon Hai Precision Ind.) Nmap scan report for 192.168.0.2
Host is up (0.0037s latency).
MAC Address: 00:18:F5:0F:AD:01 (Shenzhen Streaming Video Technology Company Limited)
Nmap scan report for 192.168.0.3 Host is up (0.00010s latency).
MAC Address: 9C:2A:70:10:84:BF (Hon Hai Precision Ind.) Nmap scan report for 192.168.0.6
Host is up (0.0034s latency).
MAC Address: 50:1A:C5:90:20:23 (Microsoft) Nmap scan report for 192.168.0.7
Host is up (0.00015s latency).
MAC Address: 00:0C:29:EC:38:A9 (VMware)
Nmap scan report for 192.168.0.8 Host is up (0.027s latency).
MAC Address: 78:31:C1:C1:9C:0A (Apple)
Nmap scan report for 192.168.0.5 Host is up.
Nmap done: 256 IP addresses (7 hosts up) scanned in 1.91 seconds
```

### Cómo funciona...

Las opciones `-sn -PR` hacen que Nmap inicie un *ARP ping scan*. El *ARP ping scanning* funciona de forma muy sencilla:

1. Se envían solicitudes ARP al objetivo.
2. Si el *host* responde con una respuesta ARP (*ARP reply*), está en línea.

Para enviar una solicitud ARP, se utiliza el siguiente comando:

```bash
# nmap -sn -PR --packet-trace 192.168.1.254
```

El resultado de este comando sería el siguiente:

```text
SENT (0.0734s) ARP who-has 192.168.1.254 tell 192.168.1.102 RCVD (0.0842s) ARP reply 192.168.1.254 is-at 5C:4C:A9:F2:DC:7C
NSOCK (0.1120s) UDP connection requested to 192.168.1.254:53 (IOD
#1) EID 8
NSOCK (0.1120s) Read request from IOD #1 [192.168.1.254:53]
(timeout:  -1ms) EID 18
NSOCK (0.1120s) Write request for 44 bytes to IOD #1 EID 27 [192.168.1.254:53]: .............254.1.168.192.in-addr.arpa..... NSOCK (0.1120s) Callback: CONNECT SUCCESS for EID 8 [192.168.1.254:53]
NSOCK (0.1120s) Callback: WRITE SUCCESS for EID 27 [192.168.1.254:53]
NSOCK (0.2030s) Callback: READ SUCCESS for EID 18 [192.168.1.254:53] (44 bytes): .............254.1.168.192.in-addr.arpa.....
NSOCK (0.2030s) Read request from IOD #1 [192.168.1.254:53]
(timeout: -1ms) EID 34
Nmap scan report for 192.168.1.254 Host is up (0.011s latency).
MAC Address: 5C:4C:A9:F2:DC:7C (Huawei Device Co.)
Nmap done: 1 IP address (1 host up) scanned in 0.22 seconds
```

Fíjate en las solicitudes ARP al principio de la salida del escaneo:

```text
SENT (0.0734s) ARP who-has 192.168.1.254 tell 192.168.1.102 RCVD (0.0842s) ARP reply 192.168.1.254 is-at 5C:4C:A9:F2:DC:7C
```

La respuesta ARP revela que el *host* `192.168.1.254` está en línea y tiene la dirección MAC `5C:4C:A9:F2:DC:7C`.

### Hay más...

Cada vez que Nmap escanea una dirección privada, inevitablemente necesita realizar una solicitud ARP porque requiere el destino objetivo antes de enviar cualquier sonda. Dado que las respuestas ARP revelan que un *host* está en línea, no es necesario efectuar más comprobaciones después de este paso. Esta es la razón por la que Nmap utiliza automáticamente esta técnica siempre que ejecutas un *ping scan* en una red LAN privada, sin importar qué opciones se hayan pasado:

```bash
# nmap -sn -PS --packet-trace 192.168.1.254
SENT (0.0609s) ARP who-has 192.168.1.254 tell 192.168.1.102 RCVD (0.0628s) ARP reply 192.168.1.254 is-at 5C:4C:A9:F2:DC:7C
NSOCK (0.1370s) UDP connection requested to 192.168.1.254:53 (IOD
#1) EID 8
NSOCK (0.1370s) Read request from IOD #1 [192.168.1.254:53]
(timeout: -1ms) EID 18
NSOCK (0.1370s) Write request for 44 bytes to IOD #1 EID 27 [192.168.1.254:53]: 1............254.1.168.192.in-addr.arpa..... NSOCK (0.1370s) Callback: CONNECT SUCCESS for EID 8 [192.168.1.254:53]
NSOCK (0.1370s) Callback: WRITE SUCCESS for EID 27 [192.168.1.254:53]
NSOCK (0.1630s) Callback: READ SUCCESS for EID 18 [192.168.1.254:53] (44 bytes): 1............254.1.168.192.in-addr.arpa.....
NSOCK (0.1630s) Read request from IOD #1 [192.168.1.254:53]
(timeout: -1ms) EID 34
Nmap scan report for 192.168.1.254 Host is up (0.0019s latency).
MAC Address: 5C:4C:A9:F2:DC:7C (Huawei Device Co.)
Nmap done: 1 IP address (1 host up) scanned in 0.18 seconds
```

Para forzar a Nmap a no realizar un *ARP ping scan* al escanear una dirección privada, utiliza la opción `--send-IP`. Esto producirá una salida similar a la siguiente:

```bash
# nmap -sn -PS --packet-trace --send-ip 192.168.1.254
SENT (0.0574s) TCP 192.168.1.102:63897 > 192.168.1.254:80 S ttl=53
id=435 iplen=44  seq=128225976 win=1024 <mss 1460>
RCVD (0.0592s) TCP 192.168.1.254:80 > 192.168.1.102:63897 SA ttl=254
id=3229 iplen=44 seq=4067819520 win=1536 <mss 768>
NSOCK (0.1360s) UDP connection requested to 192.168.1.254:53 (IOD
#1)  EID 8
NSOCK (0.1360s) Read request from IOD #1 [192.168.1.254:53]
(timeout: -1ms) EID 18
NSOCK (0.1360s) Write request for 44 bytes to IOD #1 EID 27 [192.168.1.254:53]: d~...........254.1.168.192.in-addr.arpa..... NSOCK (0.1360s) Callback: CONNECT SUCCESS for EID 8 [192.168.1.254:53]
NSOCK (0.1360s) Callback: WRITE SUCCESS for EID 27 [192.168.1.254:53]
NSOCK (0.1610s) Callback: READ SUCCESS for EID 18 [192.168.1.254:53]
(44 bytes): d~...........254.1.168.192.in-addr.arpa..... NSOCK (0.1610s) Read request from IOD #1 [192.168.1.254:53]
(timeout: -1ms) EID 34
Nmap scan report for 192.168.1.254 Host is up (0.0019s latency).
MAC Address: 5C:4C:A9:F2:DC:7C (Huawei Device Co.)
Nmap done: 1 IP address (1 host up) scanned in 0.17 seconds
```

#### Suplantación (*spoofing*) de dirección MAC

El *MAC spoofing* falsifica el origen de nuestras conexiones y puede resultar útil para evadir **sistemas de detección de intrusiones** (**IDS**). Es posible suplantar tu dirección MAC al realizar un *ARP ping scan*. Utiliza `--spoof-mac` para establecer una nueva dirección MAC:

```bash
# nmap -sn -PR --spoof-mac <mac address> <target>
```

#### Escaneo IPv6

Si la opción `-PR` para escaneo ARP se utiliza al escanear direcciones IPv6, Nmap empleará el descubrimiento de vecinos ICMPv6 (*ICMPv6 neighbor discovery*), que es el equivalente de ARP para IPv6.

## Ejecución de *ping scans* avanzados

En este capítulo has aprendido todas las técnicas de *ping scan* admitidas por Nmap. Hasta ahora las hemos utilizado de forma independiente en distintos escenarios, pero uno de los puntos fuertes de Nmap es su capacidad para combinarlas. Los escaneos de descubrimiento pueden ofrecer mejores resultados al ampliar el conjunto de sondas enviadas a la red, aunque depende de nosotros combinar de manera óptima las técnicas de escaneo y los puertos sondeados. Esta receta recorre el proceso de lanzar *ping scans* avanzados.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando:

```bash
# nmap -sn --send-ip -PS21,22,23,25,80,445,443,3389,8080 -PA80,443,8080 - PO1,2,4,6 -PU631,161,137,123 <target>
```

Deberías ver una lista de *hosts* que respondieron a alguna de las sondas:

```bash
# nmap --send-ip -sn -PS21,22,23,25,80,445,443,3389,8080 -PA80,443,8080 - PO1,2,4,6 -PU631,161,137,123 192.168.1.1/24
Nmap scan report for 192.168.1.67 Host is up (0.093s latency).
MAC Address: 78:31:C1:C1:9C:0A (Apple)
Nmap scan report for 192.168.1.69 Host is up (0.041s latency).
MAC Address: 9C:2A:70:10:84:BF (Hon Hai Precision Ind.) Nmap scan report for 192.168.1.254
Host is up (0.0077s latency).
MAC Address: 7C:B1:5D:4D:09:68 (Huawei Technologies) Nmap scan report for 192.168.1.70
Host is up.
Nmap done: 256 IP addresses (4 hosts up) scanned in 98.43 seconds
```

> [!important] Nota importante
> Los resultados variarán en función de las sondas seleccionadas; conviene pensar con detenimiento antes de lanzar un escaneo de descubrimiento de *hosts* contra un nuevo objetivo si nos interesa mantener el sigilo.

### Cómo funciona...

En el comando `nmap --send-ip -sn -PS21,22,23,25,80,445,443,3389,8080 -PA80,443,8080 -PO1,2,4,6 -PU631,161,137,123 192.168.1.1/24`, configuramos múltiples sondas de *ping scan* de forma simultánea para mejorar su eficacia.

Repasemos brevemente las opciones utilizadas en el escaneo anterior:

- `-PS<Ports>`: emplea *SYN ping scanning* contra los puertos especificados.
- `-PA<Ports>`: emplea *ACK ping scanning* contra los puertos especificados.
- `-PO<IP protocol>`: emplea *IP protocol ping scanning* contra los protocolos especificados.
- `-PU<Ports>`: emplea *UDP ping scanning* contra los puertos especificados.

Utilizamos el argumento `--send-ip` al trabajar con redes LAN para anular el comportamiento predeterminado de Nmap de usar *ping scans* ARP.

### Hay más...

Utiliza el comando anterior como punto de partida para personalizar las sondas según tu entorno. Esto no solo te ayudará a mejorar el rendimiento del escaneo, sino que también reducirá los falsos negativos y falsos positivos. Piensa en el objetivo: enviar más sondas puede ofrecer mejores resultados, pero quizá no sea la mejor opción si buscas actuar con sigilo. Por ejemplo, si se trata de una red basada en Windows, conviene incluir los puertos habituales de SMB.

#### Eficacia de las sondas de *ping*

David Fifield y Fyodor han llevado a cabo una extensa investigación sobre la eficacia de las sondas de *ping*. Es una lectura muy interesante y te dará una buena referencia para elegir un conjunto inicial de sondas. Puedes consultar sus notas de investigación y resultados en esta URL: <https://www.bamsoftware.com/wiki/Nmap/EffectivenessOfPingProbes>.

## Descubrimiento de *hosts* con *ping scans* *broadcast*

Los *broadcast pings* envían solicitudes *ICMP echo request* a la dirección de *broadcast* local y, aunque no funcionan en todos los casos, constituyen una buena manera de descubrir *hosts* en una red sin enviar sondas directamente a cada equipo.

Esta receta describe cómo descubrir nuevos *hosts* mediante un *broadcast ping* utilizando Nmap NSE.

### Cómo hacerlo...

Abre tu terminal y escribe el siguiente comando:

```bash
# nmap --script broadcast-ping
```

Deberías ver una lista de *hosts* que respondieron al *broadcast ping*:

```text
Pre-scan script results:
| broadcast-ping:
|     IP: 192.168.0.8  MAC: 78:31:c1:c1:9c:0a
|_    Use --script-args=newtargets to add the results as targets WARNING: No targets were specified, so 0 hosts scanned.
Nmap done: 0 IP addresses (0 hosts up) scanned in 3.37 seconds
```

### Cómo funciona...

Un *broadcast ping* funciona enviando una solicitud *ICMP echo request* a la dirección de *broadcast* local `255.255.255.255` y esperando a que los *hosts* respondan con un *ICMP echo reply*. Analicemos el tráfico con ayuda de la opción `--packet-trace`:

```bash
# nmap --script broadcast-ping --packet-trace
NSOCK INFO [0.1740s] nsock_iod_new2(): nsock_iod_new (IOD #1) NSOCK INFO [0.1740s] nsock_pcap_open(): PCAP requested on device 'ens33' with berkeley filter 'dst host 192.168.0.5 and icmp[icmptype]==icmp-echoreply' (promisc=0 snaplen=104 to_ms=200) (IOD #1)
NSOCK INFO [0.1740s] nsock_pcap_open(): PCAP created successfully on device 'ens33' (pcap_desc=5 bsd_hack=0 to_valid=1 l3_offset=14) (IOD
#1)
NSOCK INFO [0.1750s] nsock_pcap_read_packet(): Pcap read request from IOD #1   EID 13
NSOCK INFO [0.3710s] nsock_trace_handler_callback(): Callback: READ- PCAP SUCCESS for EID 13
NSOCK INFO [0.3710s] nsock_pcap_read_packet(): Pcap read request from IOD #1   EID 21
NSOCK INFO [0.3710s] nsock_trace_handler_callback(): Callback: READ- PCAP SUCCESS for EID 21
NSOCK INFO [0.3710s] nsock_pcap_read_packet(): Pcap read request from IOD #1   EID 29
NSOCK INFO [3.3710s] nsock_trace_handler_callback(): Callback: READ- PCAP TIMEOUT for EID 29
NSE: > | CLOSE
NSOCK INFO [3.3720s] nsock_iod_delete(): nsock_iod_delete (IOD #1) Pre-scan script results:
| broadcast-ping:
|     IP: 192.168.0.8     MAC: 78:31:c1:c1:9c:0a
|     IP: 192.168.0.54    MAC: 80:d2:1d:31:48:d0
|_    Use --script-args=newtargets to add the results as targets WARNING: No targets were specified, so 0 hosts scanned.
Nmap done: 0 IP addresses (0 hosts up) scanned in 3.38 seconds
```

### Hay más...

Los scripts de *broadcast* son muy interesantes y permiten ejecutar escaneos de Nmap sin definir un objetivo específico. Nmap también puede añadir objetivos de forma dinámica durante un escaneo a través de NSE. Repasemos algunas opciones útiles de Nmap para scripts de *broadcast*.

#### Opciones de *broadcast ping*

Para aumentar el número de solicitudes *ICMP echo request*, utiliza el argumento de script `broadcast-ping.num_probes`:

```bash
# nmap --script broadcast-ping --script-args broadcast-ping.num_probes=5
```

Al escanear redes grandes, puede resultar útil aumentar el tiempo de espera límite mediante `--script-args broadcast-ping.timeout=<time in ms>`, para evitar perder *hosts* con alta latencia:

```bash
# nmap --script broadcast-ping --script-args broadcast-ping.timeout=10000
```

Puedes especificar la interfaz de red con `broadcast-ping.interface`. Si no indicas ninguna interfaz, `broadcast-ping` enviará sondas a través de todas las interfaces que tengan una dirección IPv4:

```bash
# nmap --script broadcast-ping --script-args broadcast-ping.interface=wlan3
```

#### Biblioteca `target`

El argumento `--script-args=newtargets` obliga a Nmap a utilizar estos *hosts* recién descubiertos como objetivos y los añade dinámicamente a la cola de escaneo:

```bash
# nmap --script broadcast-ping --script-args=newtargets
Pre-scan script results:
| broadcast-ping:
|     IP: 192.168.1.105    MAC: 08:00:27:16:4f:71
|_    IP: 192.168.1.106    MAC: 40:25:c2:3f:c7:24
Nmap scan report for 192.168.1.105 Host is up (0.00022s latency).
Not shown: 997 closed ports PORT STATE SERVICE
22/tcp     open  ssh 80/tcp open  http 111/tcp open       rpcbind
MAC Address: 08:00:27:16:4F:71 (Cadmus Computer Systems)
Nmap scan report for 192.168.1.106 Host is up (0.49s latency).
Not shown: 999 closed ports PORT  STATE SERVICE
80/tcp open      http
MAC Address: 40:25:C2:3F:C7:24 (Intel Corporate)
Nmap done: 2 IP addresses (2 hosts up) scanned in 7.25 seconds
```

Observa que no especificamos ningún objetivo, pero el argumento `newtargets` añadió igualmente las direcciones IP `192.168.1.106` y `192.168.1.105` a la cola de escaneo.

El argumento `max-newtargets` establece el número máximo de *hosts* que se añadirán a la cola de escaneo:

```bash
# nmap --script broadcast-ping --script-args max-newtargets=3
```

## Escaneo de direcciones IPv6

Una de las actualizaciones más importantes de Nmap es su soporte para IPv6. Todas las técnicas de *port scanning* y descubrimiento de *hosts* aceptan direcciones IPv6, incluida la detección de sistemas operativos, y además existen algunas técnicas de descubrimiento nuevas muy interesantes que abordan el problema de escanear por fuerza bruta el espacio de direcciones IPv6.

Esta receta describe cómo escanear una dirección IPv6 con Nmap.

### Cómo hacerlo...

Abre tu terminal y escribe el comando de Nmap que desees añadiendo la opción `-6`:

```bash
# nmap -6 <target>
# nmap -6 scanme.nmap.org
Nmap scan report for scanme.nmap.org (2600:3c01::f03c:91ff:fe18:bb2f) Host is up (0.065s latency).
Other addresses for scanme.nmap.org (not scanned): 45.33.32.156
Not shown: 997 closed ports PORT STATE SERVICE
22/tcp     open  ssh 80/tcp open http 31337/tcp open  Elite
Nmap done: 1 IP address (1 host up) scanned in 1.20 seconds
```

### Cómo funciona...

La opción `-6` habilita el escaneo IPv6. En modo IPv6 son compatibles el *port scanning* TCP (incluido el escaneo con *raw packets*), la detección de servicios, la detección de sistemas operativos, los scripts del Nmap Scripting Engine (NSE) y una nueva técnica de *ping scan* denominada descubrimiento de vecinos IPv6 (*IPv6 neighbor discovery*).

Añade siempre la opción `-6` al principio para indicar a Nsock cuanto antes que trabajarás con IPv6:

```bash
# nmap -6 -sT <target>
# nmap -6 -O <target>
# nmap -6 -A <target>
```

### Hay más...

Además del soporte IPv6 integrado directamente en Nmap, existen varios scripts NSE que emplean técnicas de descubrimiento. Veamos más detalles sobre el escaneo IPv6 en Nmap.

#### *Fingerprinting* de IPv6

Internamente, la base de datos de huellas (*fingerprints*) de servicios tiene un formato distinto al de la base de datos IPv4. Si necesitas crear nuevas huellas IPv6, puedes encontrar todos los detalles sobre su estructura en <https://nmap.org/book/osdetect-ipv6-methods.html>.

#### Descubrimiento de nuevos objetivos IPv6

Dado que aplicar fuerza bruta al espacio de direcciones IPv6 resulta inviable, debemos utilizar técnicas distintas para superar esta limitación al escanear espacios de direcciones desconocidos.

El script NSE `targets-ipv6-multicast-mld` utiliza solicitudes **Multicast Listener Discovery** (**MLD**) para encontrar nuevos *hosts* IPv6 en nuestra LAN:

```bash
# nmap -6 --script targets-ipv6-multicast-mld --script
-args interface=en0
Pre-scan script results:
| targets-ipv6-multicast-mld:
|     IP: fe80::c1cc:1d6b:5e79:d690   MAC: 50:1a:c5:90:20:23     IFACE:
en0
|     IP: fe80::c057:f6a4:8ae1:70e6   MAC: 9c:2a:70:10:84:bf     IFACE:
en0
|     IP: fe80::82d2:1dff:fe2c:2055   MAC: 80:d2:1d:2c:20:55     IFACE:
en0
|_    IP: fe80::f6b7:e2ff:fe0a:da18   MAC: f4:b7:e2:0a:da:18     IFACE: en0
```

Otra técnica implementada en el script NSE `targets-ipv6-multicast-slaac` utiliza solicitudes ICMPv6 Router Advertisements para activar **Stateless Address Autoconfiguration** (**SLAAC**) y así descubrir *hosts* IPv6:

```bash
#nmap -6 --script targets-ipv6-multicast-slaac --script-args interface=en0
-sn
Pre-scan script results:
| targets-ipv6-multicast-slaac:
|     IP: fe80::62f1:89ff:fe24:6af7   MAC: 60:f1:89:24:6a:f7     IFACE:
en0
|     IP: fe80::fda9:bc5b:ceb1:e785   MAC: 60:f1:89:24:6a:f7     IFACE:
en0
|     IP: fe80::15f5:623:af0d:3a7b    MAC: 80:d2:1d:2c:20:55     IFACE:
en0
|     IP: fe80::c057:f6a4:8ae1:70e6    MAC: 9c:2a:70:10:84:bf     IFACE:
en0
|     IP: fe80::fda7:e7f0:7e20:e754    MAC: 9c:2a:70:10:84:bf     IFACE:
en0
|_    IP: fe80::82d2:1dff:fe2c:2055    MAC: 80:d2:1d:2c:20:55     IFACE:
en0
```

El script NSE `targets-ipv6-multicast-echo` envía una solicitud *ICMPv6 echo request* a la dirección *multicast* de alcance local para todos los nodos (`ff02::1`):

```bash
# nmap -6 --script targets-ipv6-multicast-echo --script-args 'newtargets,interface=eth0' -sL
Pre-scan script results:
| targets-ipv6-multicast-echo:
|    IP: 2001:0db8:0000:0000:0000:0000:0000:0001  MAC: 11:22:33:44:55:66     IFACE: eth0
|_    Use --script-args=newtargets to add the results as targets
```

Por último, otro script *multicast* IPv6 interesante es `targets-ipv6-multicast-invalid-dst`, que envía solicitudes ICMPv6 con una cabecera de extensión no válida a la dirección *multicast* de alcance local para todos los nodos (`ff02::1`):

```bash
# nmap -6 --script=targets-ipv6-multicast-invalid-dst.nse --script-args 'newtargets,interface=eth0' -sn
Pre-scan script results:
| targets-ipv6-multicast-invalid-dst:
|     IP: 2001:0db8:0000:0000:0000:0000:0000:0001 MAC: 11:22:33:44:55:66     IFACE: eth0
|_    Use --script-args=newtargets to add the results as targets
```

## Suplantación (*spoofing*) de la IP de origen de un escaneo

El ***idle scanning*** es una técnica muy antigua mediante la cual Nmap aprovecha un *host* inactivo con un número de secuencia IP ID predecible para suplantar la IP de origen de un escaneo de puertos.

Esta receta ilustra cómo encontrar *zombie hosts* y utilizarlos para suplantar tu dirección IP al escanear un *host* remoto con Nmap.

### Preparación

Para lanzar un *idle scan*, necesitamos un ***zombie host***. Un *zombie host* es una máquina con un número de secuencia IP ID predecible que se utilizará como dirección IP suplantada. Un buen candidato no debe estar comunicándose con otros *hosts* para mantener intacta la secuencia del número IP ID y evitar falsos positivos.

Para localizar *hosts* con una secuencia IP ID incremental, puedes usar el script `ipidseq` de la siguiente manera:

```bash
#nmap -p80 --script ipidseq <your ip>/24
#nmap -p80 --script ipidseq -iR 1000
```

Los candidatos válidos devolverán `Incremental` en la sección de resultados del script:

```text
Host is up (0.28s latency). PORT STATE SERVICE
80/tcp open     http Host script results:
|_ipidseq: Incremental!
```

### Cómo hacerlo...

1. Para lanzar un *idle scan*, abre tu terminal y escribe el siguiente comando:

   ```bash
   #nmap -Pn -sI <zombie host> <target>
   ```
2. La salida tendrá un aspecto similar al siguiente:

   ```text
   Idle scan using zombie 93.88.107.55 (93.88.107.55:80); Class: Incremental
   Nmap scan report for meil.0xdeadbeefcafe.com (106.187.35.219) Host is up (0.67s latency).
   Not shown: 98 closed|filtered ports
   PORT      STATE   SERVICE
   465/tcp   open       smtps
   993/tcp   open       imaps
   993/tcp   open       imaps
   ```
3. El *idle scanning* debería funcionar si el *zombie host* cumple los requisitos comentados anteriormente. Si algo no salió como se esperaba, el mensaje de error devuelto te dará una pista de qué falló:

   ```text
   Idle scan zombie XXX.XXX.XX.XX (XXX.XXX.XX.XX) port 80 cannot be used because it has not returned any of our probes -- perhaps it is down or firewalled.
   QUITTING!
   Idle scan zombie 0xdeadbeefcafe.com (50.116.1.121) port 80 cannot be used because IP ID sequencability class is: All zeros. Try another proxy.
   QUITTING!
   ```

### Cómo funciona...

El *idle scanning* fue creado por Salvatore Sanfilipo (el autor de *hping*) en 1998. Es una técnica de escaneo ingeniosa y muy sigilosa en la que se suplanta la IP de origen falsificando paquetes y analizando los números de secuencia IP ID de un *host* inactivo, denominado habitualmente *zombie host*.

El flag `-sI <zombie>` indica a Nmap que inicie un *idle port scan* utilizando `<zombie>` como IP de origen. El *idle scanning* funciona de la siguiente manera:

1. Nmap determina la secuencia IP ID del *zombie host*.
2. Nmap envía un paquete SYN falsificado al objetivo como si procediera del *zombie host*.
3. Si el puerto está abierto, el objetivo envía un paquete SYN/ACK al *zombie host*, que incrementa su número de secuencia IP ID.
4. Nmap analiza el incremento del número de secuencia IP ID del *zombie* para comprobar si recibió un paquete SYN/ACK del objetivo y determinar así el estado del puerto.

### Hay más...

La técnica de *idle scan* solo funciona si elegimos correctamente nuestro objetivo. Repasemos algunos conceptos importantes relacionados con el número de secuencia IP ID y veamos cómo escoger los mejores *zombie hosts*.

#### Elegir bien tu *zombie host*

Otros *hosts* que se comuniquen con la máquina *zombie* incrementarán su número de secuencia IP ID, lo que provocará falsos positivos en tus escaneos. Por tanto, esta técnica solo funciona si el *zombie host* permanece inactivo, de modo que acertar en la selección es fundamental.

También es importante comprobar que tu proveedor de servicios de Internet (ISP) no esté filtrando activamente paquetes suplantados. Muchos ISP actuales bloquean e incluso modifican los paquetes falsificados, sustituyendo la dirección suplantada por tu dirección IP real, lo que inutiliza esta técnica porque el objetivo recibirá tu IP verdadera. Lamentablemente, Nmap no puede detectar esta situación, y esto podría hacerte creer que estás escaneando un *host* sin dejar rastro cuando, en realidad, todos tus paquetes llevan tu dirección IP de origen real. Además, los sistemas operativos modernos no utilizan números de secuencia IP ID incrementales.

#### El número de secuencia IP ID

El campo ID de la cabecera IP se utiliza principalmente para rastrear paquetes durante el reensamblado, pero dado que muchos sistemas implementan este número de formas distintas, los profesionales de la seguridad lo han aprovechado para realizar *fingerprinting*, analizar y recopilar información de esos sistemas.

Los *routers* domésticos, impresoras, cámaras web IP y dispositivos sencillos suelen emplear números de secuencia IP ID incrementales y son excelentes candidatos para actuar como *zombie hosts*. Además, tienden a permanecer inactivos la mayor parte del tiempo, un requisito esencial para el *idle scanning*. Para averiguar si un *host* tiene una secuencia IP ID incremental, existen dos opciones:

- Usar el modo detallado (*verbose*) junto con la detección de sistema operativo, como sigue:

  ```bash
  #nmap -sV -v -O <target>
  ```
- Usar el script NSE `ipidseq` de Kriss Katterjon, como sigue:

  ```bash
  $nmap -p80 --script ipidseq <target>
  ```

## Uso de *port scanning* para el descubrimiento de *hosts*

Aunque el *port scanning* es una de las fases posteriores de un escaneo, puedes apoyarte exclusivamente en él para determinar si un *host* está en línea. Por ejemplo, si estamos escaneando un rango que solo contiene servidores web, tiene sentido localizar los *hosts* que ejecutan ese servicio usando únicamente *port scanning*. Internamente, esto logra el mismo resultado que un *SYN ping scan* dirigido a puertos específicos.

En esta receta aprenderás a utilizar únicamente el *port scanning* para determinar si un *host* está en línea.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando para buscar *hosts* con el puerto `80` abierto:

```bash
# nmap -Pn -p80 -n <target>
```

Si el servicio está abierto, Nmap marcará el *host* como en línea. Puedes usar la opción `--packet-trace` para ver cómo se omite el descubrimiento de *hosts* y solo se ejecuta el proceso de descubrimiento de puertos:

```text
% nmap -Pn -n -p80 --packet-trace scanme.nmap.org
CONN (0.0357s) TCP localhost > 45.33.32.156:80 => Operation now in progress
CONN (0.1341s) TCP localhost > 45.33.32.156:80 => Connected
Nmap scan report for scanme.nmap.org (45.33.32.156)
Host is up (0.099s latency).
PORT   STATE SERVICE
80/tcp open  http
Nmap done: 1 IP address (1 host up) scanned in 0.13 seconds
```

### Cómo funciona...

La opción `-Pn` indica a Nmap que omita la fase de descubrimiento de *hosts* y `-n` desactiva la resolución DNS inversa para evitar enviar paquetes innecesarios. El flag `-p80` limita el escaneo al puerto `80` y, de forma predeterminada, Nmap utilizará *SYN port scanning*. Este escaneo funciona de la siguiente manera:

1. Nmap envía un paquete TCP SYN al puerto `80`.
2. Si el puerto está cerrado, el *host* responde con un paquete RST.
3. Si el puerto está abierto, el *host* responde con un paquete TCP SYN/ACK, indicando que se puede establecer una conexión.
4. A continuación, se envía un paquete RST para restablecer esta conexión.

Si el puerto está abierto, podemos concluir con seguridad que el *host* está en línea. Ahora comparémoslo con la técnica de descubrimiento de *hosts* SYN:

```bash
# nmap -sn -PS80 -n --packet-trace scanme.nmap.org
CONN (0.0357s) TCP localhost > 45.33.32.156:80 => Operation now in progress
CONN (0.1341s) TCP localhost > 45.33.32.156:80 => Connected
Nmap scan report for scanme.nmap.org (45.33.32.156)
Host is up (0.099s latency).
PORT   STATE SERVICE
80/tcp open  http
Nmap done: 1 IP address (1 host up) scanned in 0.13 seconds
```

Podemos observar que el tráfico enviado mediante esta combinación de opciones es idéntico al generado al realizar un escaneo de puertos limitado al puerto `80`. Esta es otra razón por la que conviene comprender todas las técnicas que operan entre bastidores.

### Hay más...

En comparación, los *ping scans* TCP SYN y los *port scans* con privilegios generan el mismo tráfico de red. Sin embargo, esto no siempre ocurre con todas las técnicas y debemos tener en cuenta las sutiles diferencias entre la ejecución con privilegios y los mecanismos alternativos (*fallbacks*) cuando se ejecuta sin privilegios.

#### *Ping scans* TCP SYN con privilegios frente a sin privilegios

Para el *port scanning* y el descubrimiento de *hosts*, Nmap se comporta de forma similar. Cuando un usuario sin privilegios no puede enviar *raw packets*, Nmap utiliza la llamada al sistema `connect()` para enviar el paquete TCP SYN. Estas técnicas producen los mismos resultados en ambos casos, ya que la respuesta con un paquete RST o un SYN/ACK se utiliza para determinar si el *host* está en línea.

---

[← Capítulo 2](02%20-%20Cap%C3%ADtulo%202%20-%20Familiariz%C3%A1ndose%20con%20la%20familia%20de%20Nmap.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 4 →](04%20-%20Cap%C3%ADtulo%204%20-%20Tareas%20de%20reconocimiento.md)
