---
title: "Redes (Networking)"
aliases:
  - "Networking"
  - "eJPT - Redes"
course: eJPT
module: "Prerrequisitos de Pentesting"
type: note
tags:
  - ine/ejpt/prerequisites
  - tipo/note
lang: es
---

# Redes (Networking)

> **Navegación:** [Inicio](../../README.md) › [eJPT](../README.md) › [Prerrequisitos de Pentesting](README.md)

## Protocolos

### Paquetes (*Packets*)

Los **`paquetes`** (*packets*) transportan la información intercambiada en una red.

* Son flujos de bits, señales eléctricas que viajan por medios físicos como un **cable** en una red LAN o **el aire** en una conexión inalámbrica.
* Se interpretan como bits (0, 1).

La estructura de un paquete consta de una **`cabecera`** (*header*) y una **`carga útil`** (*payload*).

* El *header* tiene una estructura específica del protocolo, lo que asegura que el *payload* se interprete correctamente.
* El *payload* son los datos, el contenido o el cuerpo del paquete.

La _cabecera **IP** (Internet Protocol)_ (IPv4) tiene una longitud de 160 bits (20 bytes).

* Primeros 4 bits: versión del protocolo IP.
* Dirección de origen (*Source Address*): 32 bits (4 bytes), en la posición 96.
* Dirección de destino (*Destination Address*): 32 bits (4 bytes) a continuación de la dirección de origen.

![](assets/image-20220203230835178.png)

### Capas de protocolos

Un protocolo proporciona diversas funcionalidades, tales como:

* Hacer que una _aplicación_ funcione (correos electrónicos, llamadas VoIP, FTP, navegador)
* Conectar un servidor y un cliente, _transportando_ datos entre ellos
* Identificar e interconectar computadoras/*hosts* en una _red_
* Transmitir datos a través de medios _físicos_

Estas funcionalidades se estructuran como una pila de protocolos (*protocol stack*) organizada en capas.

* TCP/IP es una implementación real de una pila de protocolos de red.

| Pila de protocolos TCP/IP |
| :-----------------------: |
|        Aplicación         |
|        Transporte         |
|      Red / Internet       |
|       Interfaz Física     |

### Modelo ISO/OSI

El modelo *Open Systems Interconnection* (**`OSI`**) es un modelo lógico y conceptual publicado por la *International Organization for Standardization* (**`ISO`**) en 1984, utilizado como referencia.

| Pila de protocolos ISO/OSI |
| :------------------------: |
|         Aplicación         |
|        Presentación        |
|           Sesión           |
|         Transporte         |
|            Red             |
|      Enlace de Datos       |
|           Física           |

* Modelo TCP/IP frente al modelo ISO/OSI:

![](assets/image-20220204000600475.png)

### Encapsulación (*Encapsulation*)

Durante el proceso de **`encapsulación`** (*encapsulation*), un protocolo de capa inferior coloca el paquete completo del protocolo superior (*header* + *payload*) dentro de su propia sección de *payload* y añade su propia cabecera al paquete.

* Todo paquete enviado por un *host* pasa por este proceso de encapsulación.
* El *host* receptor realiza la misma operación en orden inverso (desencapsulación).

***

## Internet Protocol (IP)

El *Internet Protocol* (**`IP`**) opera en la capa de Internet de la pila TCP/IP, encargándose de entregar los **datagramas** (paquetes IP) a los *hosts* que participan en la comunicación.

* Cada *host* se identifica mediante una **`dirección IP`** (*IP address*) única.

### IPv4

**`IP versión 4`** es ampliamente utilizado en redes y se considera el protocolo de Internet principal.

* Una **dirección IPv4** es una dirección de 32 bits compuesta por 4 bytes/octetos separados por un punto (**.**).

$$
1\ \text{Byte} = 8\ \text{bits} \\
2^8 = 256\ \text{valores representables del } 0 \text{ al } 255 \\
\text{Ejemplo de IP} \dashrightarrow 216.58.208.142
$$

* Existen direcciones IPv4 con rangos reservados:

$$
10.0.0.0/8\ (10.0.0.0 \to 10.255.255.255) \dashrightarrow \text{Redes privadas} \\
127.0.0.0/8\ (127.0.0.0 \to 127.255.255.255) \dashrightarrow \text{Loopback de host de Internet - Localhost} \\
192.168.0.0/16\ (192.168.0.0 \to 192.168.255.255) \dashrightarrow \text{Redes privadas}
$$

* Consulta el [RFC 5735](https://datatracker.ietf.org/doc/html/rfc5735) para más ejemplos y detalles.

### IP/Máscara (*IP/Mask*)

La **`red`** (*network*) a la que pertenece un *host* se identifica mediante una **`máscara de red`** (*netmask* o *subnet mask*) emparejada con la IP.

* La parte de red de la IP se obtiene aplicando una operación *bitwise* AND entre la IP y la máscara.
* La parte de dirección/*host* de la IP se obtiene aplicando una operación *bitwise* AND entre la IP y la inversa de la máscara de red.
* Por ejemplo, `192.168.44.22` con máscara de subred `255.255.224.0` pertenece a la red `192.168.32.0/19`.
* Notación **`CIDR`** = **C**lassless **I**nter-**D**omain **R**outing.

$$
\text{Notación} \to 192.168.32.0/255.255.224.0 \\
\text{Notación CIDR} \to 192.168.32.0/19 \\
192.168.32.0 \to \text{dirección de red} \\
192.168.63.255 \to \text{dirección de broadcast} \\
\text{Número total de hosts contenidos} = 2^{13} = 8192 \\
\text{Número total de hosts utilizables} = 8190
$$

> [!tip] Nota clave
> Practica con una [Calculadora de Subredes IP en línea](https://www.calculator.net/ip-subnet-calculator.html).

### IPv6

* Una **dirección IPv6** es una dirección de 128 bits formada por números hexadecimales de 16 bits (sin distinción entre mayúsculas y minúsculas) agrupados en 8 segmentos separados por dos puntos (**:**).
* Los ceros consecutivos pueden omitirse.
* La primera mitad de la dirección corresponde a la parte de _red_ y la otra mitad a la parte del _dispositivo_:
  * Los primeros 3 segmentos (48 bits superiores) se utilizan para las direcciones globales de red en Internet.
  * El 4.º segmento de 16 bits es el *Subnet ID*, que define las subredes.
  * Los últimos 4 segmentos de 64 bits corresponden al *Interface/Device ID*.

$$
\text{Ejemplo IPv6} \\
\text{Forma regular} \dashrightarrow 2001:0db8:0000:0000:0000:ff00:0042:7879 \\
\text{Forma comprimida} \dashrightarrow 2001:0db8::ff00:0042:7879
$$

* Direcciones reservadas:

$$
\text{Dirección de loopback} \dashrightarrow ::1/128 \\
\text{Direcciones IPv4 mapeadas} \dashrightarrow ::FFFF:0:0/96
$$

* Tipos de formatos de direcciones IPv6:
  * **`Global Unicast`**: comienzan por `2001:`, son enrutables en Internet (equivalentes a las direcciones IPv4 públicas).
  * **`Unique Local`**: se utilizan dentro de una red interna y solo se enrutan internamente.
  * **`Link Local`**: comienzan por `fe80:`, se utilizan dentro de una red interna, no son enrutables y se autoasignan (sin servidor DHCP).
* El número de bits utilizados para el prefijo se denomina **`prefix length`** (longitud de prefijo), equivalente a la máscara de subred en IPv4.

$$
2001:1234:5678:1234:5678:ABCD:EF12:1234/64 \\
\text{El prefijo es} \dashrightarrow 2001:1234:5678:1234::/64 \\
\text{Host} \dashrightarrow 5678:ABCD:EF12:1234
$$

* Consulta el [RFC 3513](https://datatracker.ietf.org/doc/html/rfc3513) para más ejemplos y detalles.

> [!tip] Nota clave
> Practica con una [Calculadora de Subredes IPv6](https://www.vultr.com/resources/subnet-calculator-ipv6).

***

## Enrutamiento (*Routing*)

La política de _reenvío_ (*forwarding*) de los datagramas IP a través de **`routers`** se basa en **protocolos de enrutamiento**, los cuales determinan la mejor ruta para alcanzar una red.

* La dirección de destino de cada paquete entrante se _inspecciona_ y se _reenvía_ por una interfaz del *router*.
* Las asociaciones entre direcciones IP e interfaces se registran en la **`tabla de enrutamiento`** (*routing table*).
* El *router* consulta la tabla de enrutamiento y selecciona la interfaz adecuada para reenviar los paquetes.
* Cuando el destino pertenece a una red desconocida, se utiliza la **dirección por defecto** (*default address*) para el reenvío (**0.0.0.0**). Esta entrada está contenida en la tabla de enrutamiento.

### Tabla de enrutamiento (*Routing table*)

Supongamos un *router* con 3 interfaces distintas y la siguiente tabla de enrutamiento:

|    IP (CIDR)    |    Netmask    |     Interfaz #     |
| :-------------: | :-----------: | :----------------: |
|  210.95.0.0/16  |  255.255.0.0  |         1          |
| 192.168.15.0/24 | 255.255.255.0 |         2          |
|    0.0.0.0/0    |    0.0.0.0    | 3 "ruta por defecto" |

* Un paquete que llega por la interfaz #3 con destino a _192.168.15.100_ se reenvía por la interfaz #2, ya que coincide con la segunda entrada de la tabla.
* Un paquete que llega por la interfaz #1 con destino a _2.215.47.3_ se enruta a través de la interfaz #3, la **ruta por defecto** (*default route*).

Durante el descubrimiento de rutas se asigna una **`métrica`** (*metric*) a cada enlace para asegurar que se seleccione la _ruta más rápida_ cuando dos o más caminos tienen el mismo número de saltos (*hops*), en función del ancho de banda estimado y la congestión del canal.

> [!info] Comandos útiles
> Todos los *hosts* almacenan tablas de enrutamiento. Los siguientes comandos permiten consultar la tabla de enrutamiento en distintos sistemas operativos:

|      Comando      | Sistema Operativo |
| :---------------: | :---------------: |
|   **`ip route`**  |       Linux       |
| **`route print`** |      Windows      |
|  **`netstat -r`** | Mac OS X / Linux  |

 _Linux OS_

![](assets/image-20220223110129363.png)

 _Windows OS_

![](assets/image-20220223111446780.png)

 _Mac OS X / Linux_

![](assets/image-20220223110040133.png)

***

## Dispositivos y Protocolos de Capa de Enlace (*Link Layer*)

> [!info] Uso en Pentesting
>
> * MAC Spoofing
> * Técnicas de *sniffing*
> * Ataques MITM (*Man-in-the-Middle*)
> * Evaluación de la seguridad en *switches*

Los dispositivos y protocolos de la **`capa de enlace`** (*link layer*) solo gestionan el siguiente salto (*next-hop*) dentro de la capa de enlace de la pila TCP/IP, trabajando con **`tramas`** (*frames*, paquetes de capa 2).

* Los *hubs* y *switches* reenvían tramas dentro de una red local.
* Operan utilizando direcciones MAC.

### Direcciones MAC (*MAC Addresses*)

Mientras que las direcciones IP constituyen el esquema de direccionamiento de Capa 3 (capa de red), las **`direcciones MAC`** _identifican de forma única a una tarjeta de red_ en la **Capa 2**.

* La dirección **MAC** (**M**edia **A**ccess **C**ontrol) se conoce como la **dirección física**.
* Una dirección MAC tiene una longitud de 48 bits (6 bytes) y se expresa en formato hexadecimal: `00:0C:AA:4F:79:6E`.
* Cada *host* en una red dispone de una dirección MAC y una dirección IP.

> [!info] Comandos útiles
> Descubre la dirección MAC de las tarjetas de red con los siguientes comandos:

|       Comando       |                         Sistema Operativo                          |
| :-----------------: | :----------------------------------------------------------------: |
|      **`ip a`**     |                               Linux                                |
| **`ipconfig /all`** |                              Windows                               |
|    **`ifconfig`**   |                          \*nix / Mac OS X                          |
|  **`ip -br -c a`**  | Linux (útil para localizar rápidamente las interfaces y sus IPs)   |

 _Linux OS_

![](assets/image-20220223122209696.png)

![](assets/image-20220223122244901.png)

### Uso de direcciones IP y MAC

* Un *router* posee múltiples interfaces (por ejemplo, dos), cada una con su propia dirección IP y su propia dirección MAC.
* Cada *host* tiene una dirección IP y una dirección MAC.
* El *router* _no modifica_ las direcciones IP de origen y destino.
* Cuando un dispositivo envía un paquete:
  * **Dirección IP de destino = Dirección IP del *host* de destino** (permanece igual, es información global).
  * **Dirección MAC de destino = Dirección MAC del siguiente salto (*next hop*)** (así la red sabe hacia dónde reenviar el paquete).
* Dirección MAC de *broadcast*: `FF:FF:FF:FF:FF:FF`
  * Una trama con esta dirección se entrega a todos los *hosts* de la red local.

### Hubs

* Los *hubs* son repetidores que simplemente reenvían paquetes (repitiendo las señales eléctricas) por todos sus puertos.
* No inspeccionan ninguna cabecera.
* Todos los *hosts* reciben exactamente los mismos paquetes.
* Son muy poco comunes hoy en día y han sido reemplazados por *switches*.

### Switches

Los **Switches de Capa 2** operan con direcciones MAC.

* Los *switches* pueden tener múltiples interfaces (4 puertos en *switches* domésticos, 64 puertos en *switches* corporativos).
* Distintas velocidades de reenvío de paquetes: desde 10 Mbps (megabits por segundo) hasta 10 Gbps.
* Las redes corporativas suelen emplear topologías con múltiples *switches* para conectar más *hosts*.
  * Al usar *switches* sin VLANs, las redes no están segmentadas.
  * En esos casos, los *routers* se encargan de la **`segmentación`**, ya que cada interfaz está conectada a subredes distintas.

### Tabla CAM / Tabla de Reenvío (*Forwarding Table*)

Los *switches* mantienen una _tabla de reenvío_ que asocia direcciones MAC con interfaces, conocida como **`tabla CAM`** (**C**ontent **A**ddressable **M**emory table).

* Contiene: direcciones MAC, interfaz utilizada para la entrega y TTL (*Time to Live*).
* Se almacena en la memoria RAM del dispositivo.
* Se actualiza constantemente con nueva información.
* Varios *hosts* pueden estar conectados a una misma interfaz (a través de otro *switch*).
* Pueden existir interfaces sin ningún *host* conectado.
* Dado que la tabla CAM _tiene un **tamaño finito**_, el TTL determina _cuánto tiempo permanecerá una entrada_ en la tabla.
  * Cuando una entrada expira, se elimina automáticamente de la tabla.

Los *switches* aprenden nuevas direcciones MAC de forma _dinámica_, inspeccionando la cabecera de cada paquete que reciben para poblar la tabla CAM. Utilizan únicamente la dirección MAC de origen para determinar qué interfaz emplear en el reenvío.

* **Poblado de la tabla CAM**: la dirección MAC de origen se compara con la tabla CAM:
  1. Si la dirección MAC _no está en la tabla_, se añade como una **nueva asociación MAC-Interfaz** en la tabla del *switch*.
  2. Si la MAC _ya está en la tabla_, se **actualiza su TTL**.
  3. Si la MAC _está en la tabla_, pero asociada a otra interfaz distinta, el ***switch* actualiza la tabla**.

Para **`reenviar un paquete`** (*forward a packet*), el *switch*:

1. Lee la dirección MAC de destino de la trama.
2. Realiza una búsqueda (*lookup*) en la tabla CAM.
3. Reenvía el paquete a la interfaz correspondiente.
4. Si no encuentra ninguna entrada con esa dirección MAC, reenvía la trama por todas sus interfaces (*flooding*).

### ARP

**`ARP`** (**A**ddress **R**esolution **P**rotocol) se utiliza para construir la asociación correcta entre _Dirección IP y Dirección MAC_ cuando un *host* desconoce la dirección MAC de otros nodos de la red.

* Por ejemplo, cuando HostA quiere enviar tráfico a HostB y solo conoce la dirección IP de HostB:
  1. HostA construye una **`ARP request`** con la dirección IP de HostB y `FF:FF:FF:FF:FF:FF` como dirección MAC de destino.
  2. El *switch* reenvía el paquete a todos los *hosts* de la red.
  3. HostB responde con un **`ARP reply`** que contiene su dirección MAC.
  4. HostA guarda la asociación IP - MAC de HostB en su **`caché ARP`** (*ARP cache*).
  5. No será necesaria una nueva resolución ARP para el tráfico posterior de HostA hacia HostB.
* Las entradas de la caché ARP también tienen un TTL. Un *host* descarta las entradas al apagarse o cuando expira el TTL de la entrada.

> [!info] Comandos útiles
> Consulta la caché ARP en un *host* con los siguientes comandos:

|       Comando      | Sistema Operativo |
| :----------------: | :---------------: |
| **`ip neighbour`** |       Linux       |
|    **`arp -a`**    |      Windows      |
|      **`arp`**     | \*nix / Mac OS X  |

 _Linux_

![](assets/image-20220223135730926.png)

![](assets/image-20220223135721627.png)

 _Windows_

![](assets/image-20220223135559163.png)

***

## TCP y UDP

> [!info] Uso en Pentesting
>
> * Ataques a sesiones TCP
> * Ataques DoS (*Denial of Service*) avanzados
> * Escaneo de redes (*Network scanning*)

**`TCP`** (**T**ransmission **C**ontrol **P**rotocol) y **`UDP`** (**U**ser **D**atagram **P**rotocol) son los protocolos de **capa de transporte** más comunes utilizados en Internet.

> [!note] Consideraciones
>
> * Las redes informáticas pueden ser **no confiables**.
> * La congestión de red, la pérdida de conexión y otros problemas técnicos pueden provocar _pérdida de paquetes_ durante la comunicación.

* Diferencias clave:

|                                      TCP                                       |                                     UDP                                      |
| :----------------------------------------------------------------------------: | :--------------------------------------------------------------------------: |
|                       Protocolo orientado a la conexión                        |                       Protocolo sin conexión (*connectionless*)              |
|                   Confiable, garantiza la entrega de paquetes                  |                     No garantiza la entrega de los datos                     |
|         Menor velocidad, menor *throughput*, mayor sobrecarga (*heavy-weight*) |       Más rápido que TCP, mejor *throughput*, ligero (*lightweight*)         |
|                     Retrasos cuando la red está congestionada                  |               Menor latencia, posibilidad de pérdida de datos                |
|                        Segmentos de confirmación (ACK)                         |                      Sin segmentos de confirmación (ACK)                     |
| Usado por la mayoría de aplicaciones (clientes de correo, navegadores web, FTP)| Usado por aplicaciones multimedia (VoIP, *streaming* de audio/video)         |

### Puertos (*Ports*)

Los **`puertos`** (*ports*) se utilizan para identificar un único **proceso de red**, asegurando que la capa de transporte sepa cuál es el proceso de destino.

* El par **`<IP>:<Port>`** identifica un proceso en una red. Por ejemplo: `192.168.13.2:80`.
* Los **1024 puertos bien conocidos** (*well-known ports*) se emplean para los servicios más comunes: del 0 al 1023. Están asignados por la IANA en [este registro](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml).
* Un **`daemon`** es un programa que ejecuta un servicio en segundo plano. Su configuración puede modificarse para cambiar el puerto de escucha del servicio y dificultar su identificación.
* Las aplicaciones cliente-servidor saben qué puerto utilizar porque la cabecera TCP/UDP incluye dos campos para los puertos de origen y destino.
* Puertos comunes:

|     Puerto    |        Servicio       |
| :-----------: | :-------------------: |
|       21      |          FTP          |
|       22      |          SSH          |
|       23      |         Telnet        |
|       25      |          SMTP         |
|       80      |          HTTP         |
|      110      |          POP3         |
| 137, 138, 139 |        NetBIOS        |
|      143      |          IMAP         |
|      443      | HTTPS (HTTP sobre SSL)|
|   1433-1434   |  Microsoft SQL Server |
|      3306     |         MySQL         |
|      3389     | RDP (Terminal Server) |

![](assets/image-20220223180555807.png)

> [!info] Comandos útiles
> Comprueba los _puertos en escucha_ y las conexiones TCP en un *host* con los siguientes comandos:

|                                                     Comando                                                     | Sistema Operativo |
| :-------------------------------------------------------------------------------------------------------------: | :---------------: |
| <p><strong><code>netstat -tunp</code></strong><br><strong><code>netstat -tulpn</code></strong> (incluye puertos en escucha)<br><strong><code>ss -tnl</code></strong></p> |       Linux       |
|                                                **`netstat -ano`**                                               |      Windows      |
|      <p><strong><code>netstat -p tcp -p udp</code></strong><br><strong><code>lsof -n -i4TCP -i4UDP</code></strong></p>      | \*nix / Mac OS X  |

 _Linux_

![](assets/image-20220223182314590.png)

 _Windows_

* La herramienta [TCPView](https://docs.microsoft.com/en-us/sysinternals/downloads/tcpview) de Microsoft Sysinternals muestra listados detallados de todas las conexiones TCP y UDP.

![](assets/image-20220223182357033.png)

### TCP 3-Way Handshake

El proceso de **`three-way handshake`** es necesario para establecer una conexión entre dos *hosts* que ejecutan TCP (servidor y cliente).

* Los campos de la cabecera TCP involucrados en el *handshake* son:
  * Número de secuencia (*Sequence number*)
  * Número de confirmación (*Acknowledgment number*)
  * Flag ACK
  * Flag SYN
* Los 3 pasos del *handshake* sincronizan los números de secuencia y confirmación entre el servidor y el cliente:
  1. El cliente envía un paquete TCP (**`segmento SYN`**) al servidor con:
     * `SYN=1` (*flag* activado): solicitud para establecer conexión y sincronizar datos con el servidor
     * `ACK=0` (*flag* desactivado): sin confirmación de solicitud
     * `ISN=7001`: número de secuencia inicial aleatorio (*Initial Sequence Number*)
     * `ACK # = NULL`: número de confirmación establecido en nulo
  2. El servidor responde enviando un paquete TCP (**`segmento SYN/ACK`**) con:
     * `SYN=1` (*flag* activado): solicitud para establecer conexión y sincronizar datos con el cliente
     * `ACK=1` (*flag* activado): confirmación de la solicitud
     * `ISN=3001`: número de secuencia inicial aleatorio
     * `ACK # = [client ISN + 1] = 7002`: suma 1 al ISN del cliente para confirmar su solicitud
  3. El cliente responde con un paquete TCP (**`segmento ACK`**) con:
     * `SYN=0` (*flag* desactivado): no hay más solicitudes de sincronización
     * `ACK=1` (*flag* activado): confirmación de la solicitud
     * `ISN=7002`: número de secuencia esperado por el servidor
     * `ACK # = [server ISN + 1] = 3002`: suma 1 al ISN del servidor para confirmar su solicitud

![](assets/image-20220223194102388.png)

> [!tip] Nota clave
> _Al completarse el 3-way handshake descrito, la conexión cliente-servidor queda totalmente establecida y puede comenzar la transferencia de datos. TCP finaliza automáticamente la conexión una vez concluida la transmisión._

***

## Firewall y Defensa

> [!info] Uso en Pentesting
>
> * Evasión de *firewall* (*Firewall evasion*)
> * Escaneo sigiloso avanzado (*Advanced stealth scanning*)
> * Evasión de filtrado (*Filtering evasion*)

Existen distintos dispositivos y *appliances* dedicados a proteger la red mediante diversas técnicas (control de acceso, detección de ataques y prevención de ataques).

Un **`Firewall`** es un módulo de software especializado que se ejecuta en un equipo o un dispositivo de hardware dedicado.

* Proporciona **control de acceso** a recursos y servicios de red.
* Puede operar en **distintas capas** del modelo OSI (ofreciendo diferentes características y niveles de protección).

### Firewalls de filtrado de paquetes (*Packet Filtering Firewalls*)

* Monitorizan y **filtran** todo el tráfico y los datos que entran y salen de una red.
* Los administradores de sistemas pueden crear _reglas con filtros específicos_ sobre los paquetes: IP de origen/destino, puerto de origen/destino y protocolo.
* Los _filtros de paquetes inspeccionan la cabecera_ de cada paquete, pero no su contenido.
* Las **acciones** habituales tras la inspección de paquetes son:
  * **`Allow`**: permite el paso del paquete.
  * **`Drop`**: descarta el paquete silenciosamente, sin enviar ningún mensaje de diagnóstico al *host* de origen.
  * **`Deny`**: impide el paso del paquete, pero notifica al *host* de origen.

> [!tip] Nota clave
> _Cualquier tipo de tráfico de capa de aplicación pasará_, por lo que **el filtrado de paquetes no basta para detener ataques de capa 7** como:
>
> * Exploits de XSS
> * Buffer overflow
> * SQL injection
> * Otros...

### Firewalls de capa de aplicación (*Application Layer Firewalls*)

* Los *firewalls* de aplicación inspeccionan las 7 capas del modelo OSI y ofrecen una protección más completa:
  * Control de la ejecución de archivos o código por parte de aplicaciones específicas.
  * Inspección del _contenido de los paquetes_.
  * Filtrado de tráfico no deseado y protección de la red frente a ataques externos.

### IDS

Los **`IDS`** (**I**ntrusion **D**etection **S**ystems) inspeccionan el *payload* de aplicación intentando detectar cualquier ataque potencial.

* _Detectan intrusiones en curso_ y vectores de ataque (*ping sweeps*, escaneos de puertos, inyecciones SQL, *buffer overflows*, etc.).
* La _detección_ la realizan múltiples **sensores** que inspeccionan la actividad de la red.
* Identifican el tráfico generado por un gusano (*worm*) o virus mediante patrones de **firmas** (*signatures*, de forma similar a un antivirus) actualizados con frecuencia por el fabricante.
* Un IDS no puede detectar intrusiones si no las conoce previamente.
* Los _falsos positivos_ ocurren cuando el tráfico legítimo se marca erróneamente como malicioso.
* Las intrusiones interceptadas se comunican al **IDS manager**, un software encargado de gestionar las políticas que incluye una consola de administración para el *sysadmin*.

> [!warning] Advertencia
> ¡Los IDS **no sustituyen a los firewalls**!
>
> * Complementan al *firewall* con una capa adicional de seguridad, monitorizando el tráfico y reportando actividad maliciosa conocida.
> * La actividad sospechosa se registra (*logs*) para su análisis posterior, pero **no se bloquea**.

|                   Categoría IDS                 |                                                                                                                Descripción                                                                                                                |
| :---------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| **`NIDS`** - Network Intrusion Detection System | <p>Identifica intrusiones examinando el tráfico de red y monitoriza múltiples <em>hosts</em>.<br>Utiliza sensores ubicados en un <em>router</em> o en una red con alto riesgo de intrusión (DMZ).<br>Ejemplo: <a href="https://www.snort.org/snort3">Snort</a></p> |
|  **`HIDS`** - Host Intrusion Detection System   |         <p>Identifica intrusiones analizando llamadas al sistema, <em>logs</em> de aplicaciones, cambios en el sistema de archivos y actividad local.<br>Utiliza sensores/agentes instalados en el <em>host</em>.<br>Ejemplo: <a href="https://www.ossec.net">OSSEC</a></p>         |

### IPS

Los **`IPS`** (**I**ntrusion **P**revention **S**ystems) detectan actividad maliciosa y la bloquean impidiendo que el tráfico acceda a la red objetivo.

* Los IPS **descartan** (*drop*) las peticiones maliciosas cuando una amenaza presenta una _clasificación de riesgo_ superior a un umbral predefinido.
* Es una tecnología tanto de detección como de prevención.
* El IPS _inspecciona el tráfico en tiempo real, lo detecta y clasifica, y previene el ataque en el momento de la detección_.

### Detectar un obstáculo en la red

La presencia de un mecanismo tipo *firewall* en el entorno puede comprobarse observando el *TCP 3-way handshake*.

Es probable que exista una restricción en el entorno (FW, IPS, IDS, etc.) cuando:

* Se envían paquetes TCP **SYN**, pero _no se reciben respuestas TCP **`SYN/ACK`**_.
* Se envían paquetes TCP **SYN**, pero _se recibe una respuesta TCP **`RST/ACK`**_.

### NAT e IP Masquerading

Los *firewalls* pueden utilizarse para implementar **`NAT`** (**N**etwork **A**ddress **T**ranslation) e **`IP masquerading`** (enmascaramiento de IP).

Considera una máquina dentro de una red privada que utiliza el dispositivo NAT como su puerta de enlace predeterminada (*default gateway*). La máquina puede acceder a Internet si el dispositivo NAT permite el paso del tráfico.

* NAT _reescribe la dirección IP de origen_ de cada paquete, sustituyéndola por la IP pública del *default gateway* (por ejemplo) y _enmascarando la dirección IP original del cliente_.

> [!tip] Nota clave
> Una máquina en Internet nunca conocerá la dirección IP original del cliente. Un *router* doméstico es el ejemplo más común.

![](assets/image-20220224002545971.png)

> [!example] Laboratorio de práctica
> Consulta el laboratorio [_Find the Secret Server_](../exam-preparation-labs/p.t.-prerequisites-labs/find-the-secret-server.md).

***

## DNS

### Estructura y jerarquía DNS

- El **`FQDN`** (**F**ully **Q**ualified **D**omain **N**ame) es el nombre de dominio completo. Indica la ubicación exacta de un equipo dentro de la jerarquía DNS.
- Se lee de **derecha a izquierda**, de lo más general a lo más específico:
  1. **Raíz** (*root*): el punto final `.` (normalmente se omite).
  2. **`TLD`** (**T**op **L**evel **D**omain): `com`, `org`, `net`, `mx`, `es`...
  3. **Dominio de segundo nivel** (*SLD*): el nombre registrado por la organización.
  4. **Subdominio(s)** (opcional): divisiones internas que la organización crea libremente.
  5. **Nombre de *host***: el equipo o servicio concreto.

```
            . (raíz)
            │
     ┌──────┼──────┐
    com    org     mx          ← TLD
     │      │      │
   google wikipedia unam       ← Dominio de segundo nivel
     │      │      │
   mail    es     dgae         ← Subdominio / host
```

#### Ejemplos

| FQDN | Host | Subdominio | Dominio (SLD) | TLD |
| ---- | ---- | ---------- | ------------- | --- |
| `www.google.com.` | `www` | (no hay) | `google` | `com` |
| `mail.google.com.` | `mail` | (no hay) | `google` | `com` |
| `es.wikipedia.org.` | `es` | (no hay) | `wikipedia` | `org` |
| `vpn.corp.empresa.com.` | `vpn` | `corp` | `empresa` | `com` |
| `dc01.ad.lab.empresa.local.` | `dc01` | `ad.lab` | `empresa` | `local` |
| `www.bbc.co.uk.` | `www` | (no hay) | `bbc` | `co.uk` (*) |

> (*) En `co.uk` o `com.mx`, el TLD real es `uk` o `mx`. Sin embargo, `co` y `com` funcionan como "segundo nivel público": nadie registra `co.uk`, se registra `bbc.co.uk`.

#### FQDN vs. nombre relativo

| Nombre | Tipo | Comentario |
| ------ | ---- | ---------- |
| `dc01` | Relativo | El sistema le agrega el sufijo DNS de búsqueda (p. ej., `lab.empresa.local`) |
| `dc01.lab.empresa.local` | Casi FQDN | Funciona en la práctica |
| `dc01.lab.empresa.local.` | FQDN estricto | El punto final indica que no hay que agregar nada |

> En pentesting esto importa: en un Directorio Activo, `dc01` a secas puede resolverse solo desde dentro del dominio. Desde tu máquina atacante necesitas el FQDN completo o una entrada en `/etc/hosts`.

#### Transporte: UDP y TCP (puerto 53)

| Protocolo | Cuándo se usa |
| --------- | ------------- |
| **UDP/53** | Consultas normales (`A`, `AAAA`, `MX`...). Es rápido y no requiere conexión. |
| **TCP/53** | Transferencias de zona (`AXFR`/`IXFR`) y respuestas demasiado grandes para UDP (más de 512 bytes, o del límite de EDNS). |
| **TCP/853** | DNS over TLS (DoT) |
| **TCP/443** | DNS over HTTPS (DoH) |

```bash
# Consulta normal (UDP)
dig www.google.com A

# Forzar TCP
dig +tcp www.google.com A

# Intento de transferencia de zona (siempre TCP), típico en enumeración
dig axfr @ns1.empresa.com empresa.com
```

### Resolución de Nombres DNS

El sistema operativo del cliente debe contactar con un servidor **`resolver`** para llevar a cabo la resolución DNS. Estos servidores son públicos o proporcionados por el ISP, y convierten el nombre DNS en una dirección IP:

1. El *resolver* contacta con uno de los `root name servers`, que contienen información sobre los dominios de nivel superior (TLD).
2. El servidor raíz devuelve la dirección IP de los `TLD nameservers`.
3. El *resolver* consulta al servidor TLD por la dirección IP del `Authoritative Name Server` (servidor de nombres autoritativo), que posee la información del dominio.
4. Por cada subdominio, se repite el paso 3 sobre el servidor DNS autoritativo correspondiente.
5. Finalmente, el *resolver* solicita la `resolución del nombre de host`, almacena la respuesta en caché y la devuelve al cliente.

> [!tip] Nota clave
> Las direcciones IP de los 13 [servidores raíz DNS](https://www.cloudflare.com/learning/dns/glossary/dns-root-server/) están codificadas de forma fija (*hardcoded*) en la configuración del *resolver* y son [públicamente accesibles](https://root-servers.org/).

### Resolución DNS Inversa (*Reverse DNS Resolution*)

- DNS también puede *convertir una IP en un nombre DNS*: **`Reverse DNS lookup`** (rDNS).
- Esta función debe ser habilitada y configurada manualmente por el administrador del dominio.
- Muchas herramientas utilizan el DNS inverso cuando está disponible, como la utilidad **`ping`**.

![](assets/image-20220314221253986.png)

- Consulta los documentos [RFC 1034](https://www.ietf.org/rfc/rfc1034.txt) y [RFC 1035](https://www.ietf.org/rfc/rfc1035.txt) para más ejemplos y detalles sobre DNS.

> [!tip] Nota clave
> Para una explicación más avanzada, consulta el [Glosario DNS de Cloudflare](https://www.cloudflare.com/learning/dns/dns-server-types/).

------

## Wireshark

**Wireshark** es una herramienta *sniffer* de red y analizador de protocolos.

- Permite capturar y analizar todo el tráfico que atraviesa las interfaces de red del equipo donde se ejecuta.
- La mayoría de las **`NIC`** (**N**etwork **I**nterface **C**ards) pueden operar en *modo promiscuo* (*promiscuous mode*) o en *modo monitor* (*monitor mode*).

En **modo promiscuo**, una tarjeta de red *acepta y procesa cualquier paquete que recibe* (por ejemplo, en una red con *hub*), en lugar de descartar los paquetes dirigidos a otra NIC (comportamiento normal).

- Interceptar (*sniffing*) el tráfico de otras máquinas en redes conmutadas (*switched networks*) es más difícil que en redes basadas en *hubs*. Para lograrlo es necesario ejecutar un ataque de *ARP poisoning* o *MAC flooding*.
- El medio WiFi (el aire) es *broadcast* por naturaleza, por lo que es posible detectar tráfico destinado a un *host* diferente.

### Captura de tráfico (*Capturing*)

- Abre **`wireshark`** como usuario administrador/`root`.
- Selecciona la interfaz de captura desde la pantalla principal e inicia la captura haciendo doble clic sobre ella:

![](assets/image-20220315234807994.png)

- Para revisar las opciones de captura antes de iniciarla, haz clic en "*Capture*" en el menú. En la ventana que se abre encontrarás información útil:
  - Interfaz utilizada
  - NIC en modo promiscuo
  - **`capture filtering`** (filtrado en captura)

![](assets/image-20220315235625728.png)

- El tráfico capturado puede guardarse en archivos **`PCAP`**, que luego se pueden abrir con Wireshark mostrando esta vista:
  - Panel superior: información clave como *Source*, *Destination*, *Protocol* e *Info* (específica del protocolo).
  - Panel central: desglose del paquete capa por capa con todos los protocolos utilizados.
  - Panel inferior: *payload* del paquete.

![](assets/image-20220316000934546.png)

### Filtrado (*Filtering*)

- Wireshark permite **filtrar** el tráfico tanto en el momento de la captura como durante su visualización.
- Los ***Capture filters*** (filtros de captura) se configuran antes de iniciar la captura y Wireshark solo capturará los paquetes que coincidan con ellos.
  - Ventaja: reducen la cantidad de tráfico recopilado, generando una captura final *más pequeña*.
  - Desventaja: no se pueden ajustar durante la captura; es necesario reiniciarla desde cero.

![](assets/image-20220316002351606.png)

- Los ***Display filters*** (filtros de visualización) permiten inspeccionar y aplicar filtros granulares sobre cualquier campo de los paquetes.
  - Ventaja: siempre se puede eliminar o ajustar el filtro de visualización sin perder tráfico potencialmente interesante.
  - Desventaja: el archivo PCAP resultante es *más grande*.
  - Ejemplos de *display filters* y capturas:

![](assets/image-20220316003841454.png)

![](assets/image-20220316003150791.png)

- Ejemplo de petición **`arp`**:

![](assets/image-20220319104543984.png)

- Ejemplo de **`ping my.ine.com`** / consulta DNS:

![](assets/image-20220319102044060.png)

- *3-way handshake* de **`TCP`**:
  - El primer paquete tiene activo el *flag* SYN.
  - El segundo paquete tiene activos los *flags* SYN + ACK.
  - El tercer paquete tiene activo el *flag* ACK.

![](assets/image-20220319105641201.png)

> [!tip] Nota clave
> Consulta la [Guía de usuario de Wireshark](https://www.wireshark.org/docs/wsug_html_chunked/) para obtener información más detallada.

> [!example] Laboratorio de práctica
> Consulta el laboratorio [_Data-Exfiltration_](../exam-preparation-labs/p.t.-prerequisites-labs/data-exfiltration.md).

------
