# Capítulo 9: Escaneo de sistemas ICS-SCADA

[← Capítulo 8](08%20-%20Cap%C3%ADtulo%208%20-%20Escaneo%20de%20sistemas%20Windows.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 10 →](10%20-%20Cap%C3%ADtulo%2010%20-%20Escaneo%20de%20mainframes.md)

Los **sistemas de control industrial** (**ICS**, *Industrial Control System*) y de **supervisión, control y adquisición de datos** (**SCADA**, *Supervisory Control and Data Acquisition*) forman parte de la infraestructura crítica presente en centrales eléctricas, plantas químicas, refinerías de petróleo y otros grandes complejos industriales. A medida que la tecnología de monitorización ha madurado, las capacidades de red incorporadas para mejorar la conectividad entre componentes han introducido un nuevo tipo de riesgo: los ataques de red. Para empeorar la situación, se han encontrado sistemas que se creían aislados conectados directamente a internet y totalmente accesibles de forma remota. Lamentablemente, el número de sistemas críticos expuestos en línea ha crecido de forma constante y, aún hoy, es muy habitual encontrar organizaciones con redes interconectadas que permiten el acceso a los segmentos de red donde residen los sistemas ICS/SCADA.

Los investigadores de seguridad han demostrado que muchos protocolos y productos ICS/SCADA son extremadamente vulnerables, ya que gran parte de ellos se diseñaron sin contemplar la seguridad. Nmap debe utilizarse con sumo cuidado al escanear infraestructura crítica, puesto que muchas pilas de red son muy frágiles y susceptibles a condiciones de denegación de servicio (*DoS*) ante algunos de los paquetes generados por las distintas técnicas de escaneo. Por ello, se recomienda utilizar siempre el escaneo TCP connect (`-sT`) para abrir y cerrar correctamente cada conexión de sondeo de puerto, además de limitar la lista de puertos sondeados y la tasa de paquetes, tal como mostraremos a lo largo de este capítulo.

Las sondas de detección de versiones y de sistema operativo envían paquetes malformados, por lo que también debemos ser cautelosos al usar ese modo. En su lugar, muchos productos ofrecen interfaces de administración que pueden emplearse para realizar el *fingerprinting* de los dispositivos mediante escaneos menos intensivos. Por ejemplo, las **interfaces hombre-máquina** (**HMI**, *Human-Machine Interface*) suelen estar instaladas en sistemas Microsoft Windows con SMBv1 habilitado, lo que nos permite identificar de forma segura esos *hosts* sin recurrir a escaneos intrusivos.

Este capítulo aborda distintos aspectos relacionados con el escaneo de sistemas ICS/SCADA. Comenzaremos aprendiendo a identificar los diferentes protocolos existentes en redes ICS/SCADA y luego pasaremos a ejemplos concretos de recopilación de información para dispositivos compatibles con BACnet, EtherNet/IP, PCWorx, Modbus y muchos otros protocolos. No te saltes este capítulo, ya que algún día podría ahorrarte tener que explicar por qué se detuvo la línea de producción cuando empezaste a escanear la fábrica.

Ten en cuenta que es muy probable que los escaneos provoquen fallos en estos entornos. Sé prudente e intenta dejar el escaneo de puertos como último recurso para elaborar el inventario de red. Dejar un sistema fuera de servicio podría resultar fatal y causar daños físicos a los equipos, poniendo incluso en peligro la vida de las personas.

Si tienes acceso a hardware ICS/SCADA y puedes probar de forma segura su comportamiento durante los escaneos con Nmap, te animo encarecidamente a compartir tus resultados e incluso a enviar algunas firmas (*fingerprints*) de sistemas operativos o servicios al equipo de Nmap.

Este capítulo cubre las siguientes recetas:

- Localización de puertos comunes utilizados en sistemas ICS/SCADA
- Localización de sistemas HMI
- Enumeración de PLC Siemens SIMATIC S7
- Enumeración de dispositivos Modbus
- Enumeración de dispositivos BACnet
- Enumeración de dispositivos Ethernet/IP
- Enumeración de dispositivos Niagara Fox
- Enumeración de dispositivos ProConOS
- Enumeración de dispositivos PLC Omrom
- Enumeración de dispositivos PCWorx

## Localización de puertos comunes utilizados en sistemas ICS/SCADA

La infraestructura crítica debe tratarse con especial precaución, ya que se han documentado casos en los que escaneos —e incluso barridos de *ping*— han reiniciado dispositivos o los han dejado fuera de servicio. Esto resulta especialmente peligroso en redes de producción, donde los daños o la interrupción del servicio pueden costar cientos de miles o incluso millones de dólares a la organización. Por este motivo, no podemos escanear de forma agresiva ni inundar la red —o, peor aún, la pila TCP/IP del dispositivo—; en su lugar, debemos utilizar una lista de sondas cuidadosamente seleccionada.

Esta receta muestra cómo identificar de forma segura los protocolos ICS/SCADA más comunes con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -Pn -sT --scan-delay 1s --max-parallelism 1 - p80,102,443,502,530,593,789,1089-1091,1911,1962,2222,2404,4000,4840,4843,49 11,9600,19999,20000,20547,34962-34964,34980,44818,46823,46824,55000-55003 <target>
```

Cada puerto de la lista corresponde a un protocolo ICS/SCADA conocido. Ten en cuenta que podría tratarse de un falso positivo, ya que cualquier otro servicio puede estar ejecutándose en el mismo puerto. Este es únicamente el escaneo de reconocimiento inicial para identificar posibles protocolos ICS/SCADA en la red. Si Nmap devuelve un servicio abierto, es probable que estés ante un protocolo ICS/SCADA:

```text
PORT STATE SERVICE
502/tcp open    modbus
```

### Cómo funciona...

El comando anterior está diseñado para detectar los puertos comunes utilizados por los protocolos ICS/SCADA. El descubrimiento de *hosts* está deshabilitado (`-Pn`), ya que emplea paquetes SYN, ACK e ICMP especialmente diseñados, y en su lugar se prefiere un único sondeo TCP de conexión completa (`-sT`). Como hemos mencionado antes, los dispositivos ICS/SCADA son muy frágiles y nunca debes escanearlos de forma agresiva (`--scan-delay 1s --max-parallelism 1`). Se han reportado casos en los que la detección de sistema operativo, la detección de versiones, los escaneos NSE agresivos e incluso los barridos de *ping* han provocado efectos adversos en los dispositivos. La lista de puertos especificada (`-p <port list>`) cubre los puertos más habituales empleados por distintos fabricantes ICS/SCADA y, siempre que sea posible, debemos reducirla para dirigirnos únicamente a los fabricantes conocidos.

Recuerda que muchos de estos sistemas están muy desactualizados. La siguiente lista de puertos se basa en la lista de puertos de sistemas de control de DigitalBond (<https://github.com/digitalbond>), aunque he añadido más puertos procedentes de diversas fuentes:

![Figura 9.1 – Puertos comunes utilizados por fabricantes de ICS/SCADA](assets/table-09-01.jpg)

### Hay más...

Existe una enorme variedad de protocolos utilizados en muchos tipos distintos de sistemas, y algunos fabricantes no publican documentación que indique qué puertos emplean para operar. Esto puede complicar la identificación de protocolos ICS/SCADA en la red. La siguiente lista es una excelente recopilación elaborada por el equipo de DigitalBond que abarca numerosos puertos específicos de fabricante, los cuales suelen ser utilizados por uno o muy pocos fabricantes:

![Figura 9.2 – Lista de puertos específicos de fabricante (Parte A)](assets/table-09-02a.jpg)

![Figura 9.2 – Lista de puertos específicos de fabricante (Parte B)](assets/table-09-02b.jpg)

## Localización de sistemas HMI

Los sistemas de **interfaz hombre-máquina** (**HMI**, *Human Machine Interface*) se encuentran con frecuencia en redes SCADA y no operan necesariamente en los mismos puertos que otros dispositivos ICS/SCADA. Sin embargo, algunos HMI sí utilizan protocolos ICS. Por ejemplo, Sielco Sistemi Winlog es un software HMI sencillo pero muy popular para PC que cuenta con *exploits* remotos disponibles públicamente.

Esta receta muestra cómo identificar instancias de Sielco Sistemi Winlog (y sistemas HMI en general) en la red con Nmap.

### Cómo hacerlo...

Para localizar instancias de Sielco Sistemi Winlog, ejecuta el siguiente comando:

```bash
$ nmap -Pn -sT -p46824 <target>
```

Las instancias de servidor en ejecución en el puerto TCP `46824` podrían indicar que se trata de un servidor Sielco Winlog.

### Cómo funciona...

El servidor Sielco Sistemi Winlog se ejecuta en el puerto TCP `46824` y es susceptible a una vulnerabilidad crítica de ejecución remota de código (*RCE*). Utilizamos el comando `nmap-Pn -sT -p46824 <target>` para comprobar si el objetivo ejecuta un servidor en el puerto `46824` (`-p 46824`). Una vez identificado este servicio, puedes intentar explotar la vulnerabilidad mediante el módulo de Metasploit `winlog_runtime_2` (<https://www.rapid7.com/db/modules/exploit/windows/scada/winlog_runtime_2>).

Los sistemas HMI se presentan en muchos tamaños y variantes diferentes, así que mantente atento a esos servicios desconocidos en puertos altos.

### Hay más...

Hoy en día existen muchas opciones diferentes de software HMI. Si logramos determinar que el HMI se ejecuta en un PC relativamente moderno, podemos escanear de forma algo más agresiva en busca de esos puertos altos inusuales de HMI, ya que su pila de red es más robusta. No olvides enviar la firma de servicio de los servicios HMI que encuentres. Además, recuerda que Metasploit dispone de una carpeta repleta de *exploits* HMI para todo tipo de servidores.

#### Creación de una base de datos de puertos de servicios HMI

Al intentar crear una lista de puertos comunes para HMI, observé que la información está dispersa en manuales de documentación de fabricantes y sitios web poco conocidos. Por ese motivo, intentaré recopilar todos los puertos HMI conocidos y crear una base de datos en la siguiente URL (por favor, contribuye a este proyecto): <https://github.com/cldrn/hmi-port-list>.

## Enumeración de PLC Siemens SIMATIC S7

Los dispositivos PLC Siemens S7 de la familia S7 300/400 utilizan el protocolo S7comm para la programación del PLC, el intercambio de datos entre PLC y sistemas SCADA, y tareas de diagnóstico. Estos dispositivos suelen escuchar en el puerto `102` (iso-tsap), y podemos aprovechar algunas de sus funciones de diagnóstico para obtener información de los equipos con ayuda del motor de scripts (*Nmap Scripting Engine*).

Esta receta muestra cómo enumerar dispositivos PLC Siemens S7 con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -Pn -sT -p102 --script s7-info <target>
```

El script `s7-info` obtendrá información del dispositivo, como se muestra a continuación:

```text
PORT STATE SERVICE
102/tcp open    iso-tsap
| s7-info:
|     Module: 6ES7 420-2FK14-1DB3
|     Basic Hardware: 6ES7 420-2FK14-1DB3
|     Version: 3.2.11
|     System Name: SIMATIC 300(1)
|     Module Type: CPU 317F-2 PN/DP
|     Serial Number: S C-F1UB42002417
|_    Copyright: Original Siemens Equipment Service Info: Device: specialized
```

### Cómo funciona...

El script `s7-info` detecta dispositivos PLC sobre `s7comm`, un protocolo utilizado por la familia Siemens S7 300/400 desde 1994. Recopila información sobre el dispositivo, como el tipo, el nombre del sistema, el número de serie y la versión. En el comando anterior, comprobamos el puerto TCP `102` (`- p102`), utilizamos una conexión TCP completa (`-sT`) y deshabilitamos el descubrimiento de *hosts* (`-Pn`).

### Hay más...

El script `s7-info` se diseñó para ofrecer en Nmap la misma funcionalidad que la herramienta PLCScan (<https://code.google.com/archive/p/plcscan/>). Además de la capacidad de detectar PLC sobre otros protocolos como Modbus, PLCScan también muestra algunos campos de información que no aparecen en el script. Si has identificado un dispositivo S7, puede merecer la pena utilizar también PLCScan para obtener información adicional.

## Enumeración de dispositivos Modbus

Modbus TCP/IP es un protocolo de comunicación utilizado por numerosos dispositivos SCADA para transmitir información. Se considera uno de los protocolos abiertos más populares y permite descubrir identificadores de esclavo válidos y obtener información sobre el dispositivo y el software de forma remota.

Esta receta muestra cómo enumerar los **Slave ID** (**SID**) de Modbus con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -Pn -sT -p502 --script modbus-discover <target>
```

De forma predeterminada, el script `modbus-discover` obtendrá la información del primer dispositivo SID, como se muestra a continuación. La información mostrada depende de la respuesta del dispositivo:

```text
PORT STATE SERVICE
502/tcp open    modbus
| modbus-discover:
|    sid0x0:
|_   Slave ID data: \xB4\xFFLMB3.0.3
```

### Cómo funciona...

El script `modbus-discover` enumera dispositivos Modbus y su información de SID. Fue escrito por *Alexander Rudakov* para mejorar la conocida herramienta Modscan (<https://code.google.com/archive/p/modscan/>). De forma predeterminada, el script devuelve el primer SID, pero es configurable. En el comando anterior, sondeamos el puerto TCP `502` (`-p502`) mediante un escaneo TCP connect (`-sT`) con el descubrimiento de *hosts* deshabilitado (`-Pn`). Cada SID puede identificarse mediante la cadena `sid<id>`:

```text
PORT STATE SERVICE
502/tcp open    modbus
| modbus-discover:
|    sid0x0:
|_   Slave ID data: \xB4\xFFLMB3.0.3
```

Con frecuencia, los dispositivos ICS/SCADA devuelven información adicional útil para realizar el *fingerprinting* del equipo:

```text
PORT STATE SERVICE
502/tcp open    modbus
| modbus-discover:
|     sid0x64:
|     Slave ID data: \xFA\xFFPM710PowerMeter
|_    Device identification: Schneider Electric PM710 v03.110
```

### Hay más...

El script puede configurarse para intentar enumerar todos los SID estableciendo el argumento de script `aggressive`, de la siguiente manera:

```bash
$nmap -sT -Pn -p502 --script modbus-discover --script-args modbus- discover.aggresive=true <target>
```

El modo `aggressive` hará que el script intente recuperar información de los primeros 256 SID:

```text
PORT STATE SERVICE
502/tcp open    modbus
| modbus-discover:
|    sid0x0:
|    Slave ID data: \xB4\xFFLMB3.0.3
|    sid0x1:
|    Slave ID data: \xFA\xFFPM710PowerMeter
<edited for conciseness>
|    sid0x64:
|    Slave ID data: \xFA\xFFPM710PowerMeter
|_   Device identification: Schneider Electric PM710v03.110
```

## Enumeración de dispositivos BACnet

Los dispositivos BACnet son muy habituales para interconectar y controlar sistemas de climatización (HVAC), energía, ventilación y muchos otros componentes en sistemas de automatización de edificios. Es posible recopilar información de ellos —como fabricante, nombre del dispositivo, número de serie, descripción, ubicación e incluso la versión de firmware— con la ayuda del Nmap Scripting Engine.

Esta receta muestra cómo detectar y recopilar información de dispositivos BACnet con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -Pn -sU -p47808 --script bacnet-info <target>
```

El script `bacnet-info` obtendrá información del dispositivo, como se muestra a continuación:

```lua
PORT STATE SERVICE
47808/udp open  bacnet
| bacnet-info:
|    Vendor ID: CarelS.p.A. (77)
|    Vendor Name: CarelS.p.A.
|    Object-identifier: 77000
|    Firmware: A1.4.9 - B1.2.4
|    Application Software: 2.15.2
|    Object Name: pCOWeb77000
|    Description: CarelBACnet Gateway
|_   Location: Unknown
```

### Cómo funciona...

El script `bacnet-info` fue escrito por *Stephen Hilt* para detectar dispositivos BACnet y recopilar información de ellos. La información disponible sobre el dispositivo incluye ubicación, nombre, descripción, identificador de fabricante y versión de firmware. En el comando anterior, comprobamos el puerto `47808` (`-p47808`), utilizamos un escaneo UDP (`-sU`) y deshabilitamos el descubrimiento de *hosts* (`-Pn`) para reducir el número de paquetes anómalos enviados al dispositivo.

### Hay más...

Si los dispositivos utilizan una versión anterior del protocolo o no cumplen con la especificación, se devuelve un error. Sin embargo, el error en sí mismo indica que efectivamente estamos tratando con un dispositivo BACnet. Busca la siguiente cadena para determinar que, a pesar del error, se trata de un dispositivo BACnet:

```text
BACNetADPU Type: Error (5)
```

#### Descubrimiento del dispositivo de gestión de broadcast BACnet

El script `bacnet-info` también admite el descubrimiento del **BACnet Broadcast Management Device** (**BBMD**). El BBMD se instala para permitir solicitudes de *broadcast* entre redes. Sin embargo, esta funcionalidad no se incluyó en el script oficial `bacnet-info`. El script original se llamaba `BACnet-discover-enumerate` y puede encontrarse en el *repositorio Redpoint de DigitalBond*: <https://github.com/digitalbond/Redpoint/blob/master/BACnet-discover-enumerate.nse>.

## Enumeración de dispositivos Ethernet/IP

Ethernet/IP es un protocolo muy popular en sistemas industriales que utiliza Ethernet como capa de transporte y el **Common Industrial Protocol** (**CIP**) para proporcionar los servicios y perfiles necesarios a las aplicaciones. Los dispositivos Ethernet/IP de diversos fabricantes suelen operar en el puerto UDP `44818`, y podemos recopilar información como el nombre del fabricante, el nombre del producto, el número de serie, el tipo de dispositivo, el código de producto, la dirección IP interna y la versión.

Esta receta muestra cómo enumerar dispositivos Ethernet/IP con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -Pn -sU -p44818 --script enip-info <target>
```

El script `enip-info` obtendrá información del dispositivo como se muestra a continuación:

```text
PORT STATE SERVICE
44818/udp open  EtherNet-IP-2
| enip-info:
|    Vendor: Rockwell Automation/Allen-Bradley (1)
|    Product Name: PanelViewPlus_6 1500
|    Serial Number: 0x00123456
|    Device Type: Human-Machine Interface (24)
|    Product Code: 51
|    Revision: 3.1
|_   Device IP: 10.19.130.20
```

### Cómo funciona...

El script `enip-info` fue enviado por *Stephen Hilt* para enumerar y recopilar información de dispositivos Ethernet/IP mediante el envío de un paquete de solicitud de identidad (*request identity*). En el comando anterior, utilizamos un escaneo UDP (`-sU`) para sondear el puerto `44818` (`-p44818`) con el descubrimiento de *hosts* deshabilitado (`- Pn`). La información devuelta por el dispositivo incluye el nombre del fabricante, el nombre del producto, el número de serie, el tipo de dispositivo (útil para identificar HMI), la versión y la IP del dispositivo.

### Hay más...

La respuesta a un paquete de solicitud de identidad incluye un dato muy útil para identificar dispositivos Ethernet/IP: el tipo de dispositivo. Por ejemplo, un adaptador de comunicaciones devuelve la siguiente información:

```text
| enip-info:
|    Vendor: Rockwell Automation/Allen-Bradley (1)
|    Product Name: 1769-L32E Ethernet Port
|    Serial Number: 0x000000
|    Device Type: Communications Adapter (12)
|    Product Code: 158
|    Revision: 3.7
|_   Device IP: 192.168.1.1
```

## Enumeración de dispositivos Niagara Fox

Los dispositivos que utilizan el protocolo Niagara Fox suelen operar en los puertos TCP `1911` y `4911`. Nos permiten recopilar información de forma remota, como el nombre de la aplicación, la versión de Java, el sistema operativo del *host*, la zona horaria, la dirección IP local y las versiones de software implicadas en la pila. El script NSE `fox-info` es una de las muy pocas herramientas disponibles que nos permiten trabajar con este protocolo y extraer esta información con facilidad.

Esta receta muestra cómo detectar y recopilar información de dispositivos que utilizan el protocolo Niagara Fox con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -Pn -sT -p1911,4911 --script fox-info <target>
```

El script `fox-info` obtendrá información del dispositivo, como se muestra a continuación:

```text
PORT STATE SERVICE
1911/tcp open   niagara-fox
| fox-info:
fox.version: 1.0.1
|    hostName: 192.168.1.128
|    hostAddress: 192.168.1.128
|    app.name: Station
|    app.version: 3.7.106.1
|    vm.name: Java HotSpot(TM) Client VM
|    vm.version: 1.5.0_34-b28
|    os.name: Windows XP
|    timeZone: America/Mexico_City
|    hostId: QAQ-APX1-0000-420A-AB21
|    vmUuid: 32d6faaa-1111-xxxx-0000-000000001a12
|_   brandId: Webs
```

> [!important] Nota importante
> El nombre del campo `osfield` y el campo `vmversion` son excelentes para realizar el *fingerprinting* y llevar a cabo ataques posteriores contra el objetivo.

### Cómo funciona...

El script `fox-info` fue escrito por Stephen Hilt para enumerar y recuperar información de sistemas Tridium Niagara. El protocolo suele operar en el puerto TCP `1911` o `4911` y se puede obtener una gran cantidad de información de los dispositivos que lo emplean.

En el comando anterior, utilizamos un escaneo TCP connect para sondear los puertos `1911` y `4911` y ejecutar el script `fox-info` si están abiertos. Se deshabilitó el descubrimiento de *hosts* para reducir el número de paquetes especialmente diseñados enviados al dispositivo.

### Hay más...

La información devuelta por el script `fox-info` incluye la versión del protocolo, el nombre del *host*, la dirección del *host*, el nombre de la aplicación, la versión de la aplicación, el nombre de la máquina virtual, la versión de la máquina virtual, el sistema operativo, la zona horaria y algunos identificadores del dispositivo. Esta información se obtiene sin autenticación y puede utilizarse para realizar el *fingerprinting* del sistema operativo del *host* sin recurrir a un escaneo de detección de sistema operativo (`-O`) ni a otros posibles ataques del lado del cliente dirigidos a la JVM.

## Enumeración de dispositivos ProConOS

**ProConOS** es un motor de ejecución (*runtime engine*) de PLC diseñado para aplicaciones de control embebidas o basadas en PC. El protocolo puede consultarse para obtener información del sistema sin autenticación y devuelve datos como el tipo de PLC, el nombre del proyecto, el nombre del código fuente del proyecto e información del *runtime* de lógica en escalera (*ladder logic*).

Esta receta muestra cómo enumerar PLC ProConOS con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$nmap -Pn -sT -p20547 --script proconos-info <target>
```

El script `proconos-info` obtendrá información del dispositivo, como se muestra a continuación:

```text
PORT STATE SERVICE
20547/tcp open  ProConOS
| proconos-info:
|    LadderLogicRuntime: ProConOS V4.1.0230 Feb 4 2011
|    PLC Type: Bristol: CWM V05:40:00 02/04
|    Project Name: Test
|    Boot Project:
|_   Project Source Code: Test_2
```

### Cómo funciona...

El script `proconos-info` detecta PLC que utilizan el protocolo ProConOS. Recopila información sobre el dispositivo, incluida la información del *runtime* de lógica en escalera, el tipo de PLC y los nombres de proyecto. En el comando `nmap -Pn -sT -p20547 --script proconos-info <target>`, comprobamos el puerto TCP `20547` (`-p 20547`) mediante una conexión TCP completa (`-sT`) y deshabilitamos el descubrimiento de *hosts* (`-Pn`) para reducir el número de paquetes anómalos enviados al dispositivo. Si se detecta correctamente un PLC ProConOS, se mostrará una salida similar a la anterior.

### Hay más...

Las aplicaciones ProConOS de Phoenix Contact Software no cuentan con un sistema de autenticación implementado y se consideran vulnerables, ya que los atacantes pueden modificar la lógica en escalera de forma remota. Esto resulta muy peligroso para los PLC accesibles remotamente o situados en redes que no están segmentadas. Puedes leer más sobre este aviso de seguridad en la siguiente URL:

<https://ics-cert.us-cert.gov/advisories/ICSA-15-013-03>

## Enumeración de dispositivos PLC Omrom

Los dispositivos PLC Omrom utilizan el protocolo FINS, que se comunica sobre UDP o TCP para controlar máquinas en la red. El Nmap Scripting Engine puede enumerar estos dispositivos y obtener información adicional.

Esta receta muestra cómo enumerar dispositivos PLC Omrom con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -Pn -sU -p9600 --script omrom-info <target>
```

El script `omrom-info` obtendrá información del dispositivo, como se muestra a continuación:

```text
9600/udp open   OMRON FINS
| omron-info:
|    Controller Model: CJ2M-CPU32    02.01
|    Controller Version: 02.01
|    For System Use:
|    Program Area Size: 20
|    IOM size: 23
|    No. DM Words: 32768
|    Timer/Counter: 8
|    Expansion DM Size: 1
|    No. of steps/transitions: 0
|    Kind of Memory Card: 0
|_   Memory Card Size: 0
```

### Cómo funciona...

El script `omrom-info` detecta dispositivos PLC Omrom que utilizan el protocolo FINS enviando un comando de lectura de datos del controlador. Recopila información sobre el dispositivo, como el modelo del controlador, la versión del controlador e información del sistema. En el comando anterior, comprobamos el puerto UDP `9600` (`-p9600`) y deshabilitamos el descubrimiento de *hosts* (`-Pn`) para reducir el número de paquetes malformados enviados al dispositivo.

Los dispositivos PLC Omrom también pueden operar sobre TCP. Es recomendable comprobar ambos protocolos al intentar enumerar los dispositivos.

### Hay más...

En el pasado se ha descubierto que los productos de Omrom son vulnerables al transmitir información sensible en texto plano. Si te encuentras en el mismo segmento de red que los dispositivos Omrom, inicia una captura de paquetes de inmediato. Consulta el aviso de seguridad en la siguiente URL:

<https://ics-cert.us-cert.gov/advisories/ICSA-15-274-01>

## Enumeración de dispositivos PCWorx

Los dispositivos PCWorx pueden mapearse en la red porque permiten solicitudes sin autenticación que devuelven información del sistema, como el tipo de PLC, el número de modelo y los detalles del firmware.

Esta receta muestra cómo enumerar dispositivos PCWorx con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -Pn -sT -p1962 --script pcworx-info <target>
```

El script `pcworx-info` obtendrá información del dispositivo, como se muestra a continuación:

```text
PORT STATE SERVICE
1962/tcp open   pcworx
| pcworx-info:
|    PLC Type: ILC 330 ETH
|    Model Number: 2737193
|    Firmware Version: 3.95T
|    Firmware Date: Mar   2 2012
|_   Firmware Time: 09:39:02
```

### Cómo funciona...

El script `pcworx-info` detecta dispositivos PCWorx y recopila información sobre el equipo, como el tipo, el número de modelo y la información del firmware. En el comando anterior, comprobamos el puerto TCP `1962` (`-p1962`), utilizamos una conexión TCP completa (`-sT`) y deshabilitamos el descubrimiento de *hosts* (`-Pn`) para reducir el número de paquetes personalizados enviados al dispositivo.

---

[← Capítulo 8](08%20-%20Cap%C3%ADtulo%208%20-%20Escaneo%20de%20sistemas%20Windows.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 10 →](10%20-%20Cap%C3%ADtulo%2010%20-%20Escaneo%20de%20mainframes.md)
