---
title: "Capítulo 8: Configuración de Redes"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 01 - Tareas Básicas de Administración del Sistema"
chapter: 8
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - redes
  - nmcli
---

# Capítulo 8: Configuración de Redes

[← Cap. 07](07%20-%20Gesti%C3%B3n%20de%20Permisos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 09 →](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/09%20-%20Gesti%C3%B3n%20de%20Software.md)

En este capítulo se cubren los siguientes temas:

- Fundamentos de redes
- Administración de direcciones e interfaces de red
- Validación de la configuración de red
- Administración de la configuración de red con **`nmtui`** y **`nmcli`**
- Configuración del *hostname* y la resolución de nombres

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Configurar direcciones IPv4 e IPv6
- Configurar la resolución de *hostname*

La configuración de red es uno de los elementos más esenciales en un servidor moderno. En RHEL 10, la red se administra mediante el servicio NetworkManager. El antiguo servicio `network` ya no existe, lo que significa que las herramientas modernas asociadas a NetworkManager, como **`nmcli`** y **`nmtui`**, son la única forma de administrar los ajustes de red.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer este capítulo completo en profundidad o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia valoración de tus conocimientos de los temas, lee el capítulo completo. La Tabla 8-1 enumera los encabezados principales de este capítulo y las preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 8-1** Correspondencia entre secciones y preguntas del cuestionario «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Fundamentos de redes | 1–2 |
| Administración de direcciones e interfaces de red | 3 |
| Validación de la configuración de red | 4 |
| Administración de la configuración de red con **`nmtui`** y **`nmcli`** | 5–8 |
| Configuración del *hostname* y la resolución de nombres | 9–10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que1)**. ¿Cuáles de las siguientes direcciones IP pertenecen a la misma red? ^ch08que1a

- **I**. 192.168.4.17/26
- **II**. 192.168.4.94/26
- **III**. 192.168.4.97/26
- **IV**. 192.168.4.120/26

- **a**. I y II
- **b**. II y III
- **c**. III y IV
- **d**. II, III y IV

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que2)**. ¿Cuál de las siguientes *no* es una dirección IP privada? ^ch08que2a

- **a**. 10.10.10.10
- **b**. 169.254.11.23
- **c**. 172.19.18.17
- **d**. 192.168.192.192

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que3)**. ¿Cuál de los siguientes podría ser el nombre de una interfaz de red en un sistema RHEL 10? ^ch08que3a

- **a**. `p6p1`
- **b**. `eth0`
- **c**. `eno1677783`
- **d**. `e0`

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que4)**. ¿Qué comando muestra la forma recomendada de visualizar información sobre la interfaz de red así como su configuración IP? ^ch08que4a

- **a**. **`ifconfig -all`**
- **b**. **`ipconfig`**
- **c**. **`ip link show`**
- **d**. **`ip addr show`**

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que5)**. ¿Qué afirmación sobre NetworkManager *no* es cierta? ^ch08que5a

- **a**. Es seguro deshabilitar NetworkManager y trabajar en su lugar con el servicio `network`.
- **b**. NetworkManager administra conexiones de red que se aplican a las interfaces de red.
- **c**. NetworkManager cuenta con una interfaz de usuario en modo texto con el nombre **`nmtui`**.
- **d**. NetworkManager es el servicio predeterminado para administrar las redes en RHEL 10.

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que6)**. ¿Qué página `man` contiene excelentes ejemplos sobre el uso de **`nmcli`**? ^ch08que6a

- **a**. `nmcli`
- **b**. `nmcli-examples`
- **c**. `nm-config`
- **d**. `nm-tools`

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que7)**. ¿Cuál de los siguientes es el nombre de la interfaz de usuario en modo texto para especificar las propiedades de una conexión de red? ^ch08que7a

- **a**. `system-config-network`
- **b**. `system-config-networkmanager`
- **c**. `nmtui`
- **d**. `nmcli`

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que8)**. ¿Cuál de los siguientes comandos muestra la sintaxis correcta para asignar una dirección IP fija a una conexión usando **`nmcli`**? ^ch08que8a

- **a**. **`nmcli con add con-name "static" ifname eth0 autoconnect no type ethernet ipv4 10.0.0.10/24 gw4 10.0.0.1`**
- **b**. **`nmcli con add con-name "static" ifname eth0 autoconnect no type ethernet ipv4 10.0.0.10/24 gwv4 10.0.0.1`**
- **c**. **`nmcli con add con-name "static" ifname eth0 type ethernet ipv4 10.0.0.10/24 gw4 10.0.0.1`**
- **d**. **`nmcli con add con-name "static" ifname eth0 autoconnect no type ethernet ip4 10.0.0.10/24 gw4 10.0.0.1`**

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que9)**. ¿Cuál de las siguientes *no* es una forma recomendada de especificar qué servidores DNS utilizar? ^ch08que9a

- **a**. Editar `/etc/resolv.conf`.
- **b**. Establecer las opciones de DNS en `/etc/sysconfig/network-scripts/ifcfg-<ID>`.
- **c**. Establecer los nombres de los servidores DNS usando **`nmcli`**.
- **d**. Usar **`nmtui`** para establecer los nombres de los servidores DNS.

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que10)**. ¿En qué archivo de configuración establecerías el *hostname*? ^ch08que10a

- **a**. `/etc/sysconfig/network`
- **b**. `/etc/sysconfig/hostname`
- **c**. `/etc/hostname`
- **d**. `/etc/defaults/hostname`

---

## Temas fundamentales

## Fundamentos de redes

Cuando deseas configurar la red en un servidor, este necesita una dirección única en la red. Para este propósito, utilizas direcciones *[Internet Protocol (IP)](../Ap%C3%A9ndices/Glosario.md#^gloss110)*. Actualmente, existen dos versiones relevantes de direcciones IP:

> [!important] Tema clave

- **Direcciones *[IPv4](../Ap%C3%A9ndices/Glosario.md#^gloss113)*:** Se basan en direcciones de 32 bits y tienen cuatro octetos separados por puntos, como 192.168.10.100.
- **Direcciones *[IPv6](../Ap%C3%A9ndices/Glosario.md#^gloss114)*:** Se basan en direcciones de 128 bits y se escriben en ocho grupos de números hexadecimales de 16 bits cada uno, separados por dos puntos. Una dirección IPv6 puede tener el aspecto de `fe80:badb:abe01:45bc:34ad:1313:6723:8798`.

En este capítulo aprenderás a trabajar con direcciones IPv4. Las direcciones IPv6 se describen solo brevemente (pero con el detalle suficiente para que puedas manejar este protocolo en el examen), ya que IPv4 sigue siendo el protocolo utilizado por la mayoría de los administradores.

### Direcciones IP

Originalmente, las direcciones IP se asignaban a equipos y *routers*. Hoy en día, muchos otros dispositivos también necesitan direcciones IP para comunicarse, como teléfonos inteligentes, equipos industriales y casi todos los demás dispositivos conectados a Internet. En este capítulo nos referimos a todos esos dispositivos mediante la palabra *nodo*. También encontrarás ocasionalmente la palabra *host*. Un *host* suele ser un servidor que proporciona servicios en la red.

Para facilitar la comunicación de los equipos entre sí, cada dirección IP pertenece a una red específica y, para comunicarse con equipos de otra red, se utiliza un *router*. Un *router* es una máquina (a menudo hardware dedicado creado para ese propósito) que conecta redes entre sí.

Para comunicarse en Internet, cada equipo necesita una dirección IP única a nivel mundial. Estas direcciones son escasas; existe un máximo teórico disponible de 4000 millones de direcciones IP, lo cual no es suficiente para proporcionar una dirección IP a cada dispositivo del planeta. IPv6 es la solución definitiva a ese problema porque permite crear un número muy grande de direcciones IP. Sin embargo, dado que muchas redes aún funcionan con IPv4, existe otra solución: las direcciones de red privadas.

Las direcciones de red privadas son únicamente para su uso en redes internas. Se han reservado algunas direcciones de red IP específicas para este fin:

> [!important] Tema clave

- 10.0.0.0/8 (una sola red de clase A)
- 172.16.0.0/12 (16 redes de clase B)
- 192.168.0.0/16 (256 redes de clase C)

Cuando se utilizan direcciones privadas, los nodos que las emplean no pueden acceder directamente a Internet, y los nodos de Internet no pueden acceder fácilmente a ellos. Como esto no resulta muy práctico, habitualmente se utiliza Network Address Translation (NAT) en el *router* que conecta la red privada a Internet. Con NAT, los nodos utilizan una dirección IP privada, pero al acceder a Internet esta dirección IP privada se reemplaza por la dirección IP del *router* NAT. Por consiguiente, los nodos en Internet creen que se están comunicando con el *router* NAT y no con los *hosts* individuales.

A su vez, el *router* NAT utiliza tablas para llevar un registro de todas las conexiones que existen actualmente para los *hosts* de la red. Basándose en estas tablas, el *router* NAT permite que los equipos con una dirección IP privada puedan conectarse igualmente a *hosts* en Internet. El uso de NAT es muy común; está integrado en la mayoría de los *routers* utilizados en redes domésticas y de pequeñas empresas para conectar equipos y otros dispositivos de esas redes a Internet.

### Direcciones IPv6

Debido a los 32 bits de IPv4, solo se pueden utilizar alrededor de 4000 millones de direcciones IP; por lo tanto, se introdujo IPv6. Este utiliza 128 bits para el direccionamiento IP, lo que significa que permite direccionar una cantidad prácticamente ilimitada de direcciones IP. Debido a este enorme espacio de direcciones, las direcciones IPv6 se escriben en formato hexadecimal.

Veamos una dirección IPv6 válida, como `02fb:0000:0000:0000:90ff:fe23:8998:1234`. En esta dirección puedes ver la larga secuencia de ceros. Para hacer que las direcciones IPv6 sean más legibles, puedes reemplazar una secuencia de ceros por `::`. Además, si una dirección IPv6 comienza con un cero a la izquierda, puedes omitirlo. Así, esta dirección IPv6 se puede reescribir como `2fb::90ff:fe23:8998:1234`.

### Máscaras de red IPv4

Para saber a qué red pertenece un equipo, se utiliza una máscara de subred junto con cada dirección IP. La *[máscara de subred](../Ap%C3%A9ndices/Glosario.md#^gloss250)* define qué parte de la dirección de red indica la red y qué parte indica el nodo. Las máscaras de subred pueden escribirse en notación Classless Inter-Domain Routing (CIDR), que indica el número de bits de la máscara de subred, o en notación clásica, y siempre deben especificarse junto con la dirección de red. Entre los ejemplos se incluyen 192.168.10.100/24 (notación CIDR), que indica que se utiliza una dirección de red de 24 bits, y 192.168.10.100/255.255.255.0 (notación clásica), que indica exactamente lo mismo.

Con frecuencia, las máscaras de red utilizan múltiples bytes. En el ejemplo que emplea 192.168.10.100/24, los primeros 3 bytes (la parte 192.168.10) forman la parte de red, y el último byte (el número 100) es la parte de *host* dentro de esa red.

Cuando se habla de direcciones de red, también se utiliza un número de 4 bytes en el que la dirección del nodo se establece en 0. Así, en el ejemplo de 192.168.10.100/24, la dirección de red es 192.168.10.0. En las redes IPv4 también existe siempre una *dirección de broadcast*. Esta dirección puede utilizarse para dirigirse a todos los nodos de la red. En la dirección de *broadcast*, todos los bits de nodo se establecen en 1, lo que equivale al número decimal 255 si se trata de un byte completo. Por lo tanto, en la dirección 192.168.10.100/24, la dirección de *broadcast* es 192.168.10.255.

### Notación binaria

Dado que el número de direcciones IPv4 es limitado, las redes IPv4 modernas utilizan máscaras de red de longitud variable. Son máscaras de red como 212.209.113.33/27. En una máscara de subred de longitud variable, solo una parte del byte se usa para direccionar nodos y otra parte se usa para direccionar la red. En la máscara de subred /27, los primeros 3 bits del último byte se utilizan para direccionar la red y los últimos 5 bits se utilizan para direccionar nodos. Este esquema de direccionamiento queda más claro si escribes la dirección en notación binaria:

**Dirección IP:**

```text
212.209.113.33 = 11010100.11010001.00001010.00100001
```

**Máscara de subred:**

```text
/27 = 11111111.11111111.11111111.11100000
```

Al aplicar la máscara de subred a la dirección IP, puedes observar que los primeros 3 bits de la dirección IP pertenecen a la red, de modo que la red es `00100000`. Si utilizas una calculadora binaria, verás que esto corresponde a la dirección IP decimal 32. El uso de la máscara de subred /27 permite la creación de múltiples redes. La Tabla 8-2 ofrece una visión general.

> [!important] Tema clave

**Tabla 8-2** Resumen de conversión binario-decimal

| Valor binario | Valor decimal |
| --- | --- |
| 00000000 | 0 |
| 00100000 | 32 |
| 01000000 | 64 |
| 01100000 | 96 |
| 10000000 | 128 |
| 10100000 | 160 |
| 11000000 | 192 |
| 11100000 | 224 |

Así pues, con base en esta información, si vuelves a considerar la dirección IP 212.209.113.33/27, puedes ver que pertenece a la red 212.209.113.32/27 y que, en esta red, la dirección de *broadcast* (que tiene la parte de nodo de la dirección IP establecida con todos los bits a 1) es 212.209.113.63; por lo tanto, con una máscara de subred /27 se pueden direccionar 30 nodos por red. Obtendrás 32 direcciones IP, pero 2 de ellas son la dirección de red y la dirección de *broadcast*, que no pueden utilizarse como dirección IP de un *host*.

> [!tip] Consejo para el examen
> No necesitas realizar este tipo de cálculo en el examen RHCSA, pero ayuda a comprender cómo funciona el direccionamiento de redes IP. Además, los servidores que están conectados directamente a Internet utilizan con frecuencia máscaras de subred de longitud variable.

### Direcciones MAC

Las direcciones IP permiten a los nodos comunicarse con cualquier otro nodo en Internet. Sin embargo, no son las únicas direcciones en uso. Cada tarjeta de red también tiene una dirección MAC de 12 bytes. Las direcciones MAC se utilizan en la red local (es decir, la red física local o la WLAN local, únicamente hasta el primer *router* que se encuentre); no pueden usarse para comunicaciones entre nodos que están en redes diferentes. No obstante, las direcciones MAC son importantes porque ayudan a los equipos a encontrar la tarjeta de red específica a la que pertenece una dirección IP.

Un ejemplo de dirección MAC es `00:0c:29:7d:9b:17`. Observa que cada dirección MAC consta de dos partes. Los primeros 6 bytes conforman el identificador de fabricante (*vendor ID*), y los segundos 6 bytes conforman el identificador único de nodo (*node ID*). Los identificadores de fabricante están registrados y, cuando se utilizan identificadores de fabricante registrados, es posible asignar direcciones MAC únicas.

### Protocolo y puertos

En la sección anterior aprendiste a usar direcciones IP para identificar nodos individuales. En estos nodos, normalmente estarás ejecutando servicios, como un servidor web o un servidor FTP. Para identificar estos servicios se utilizan direcciones de *[puerto](../Ap%C3%A9ndices/Glosario.md#^gloss178)*. Cada servicio tiene una dirección de puerto específica, como el puerto 80 para Hypertext Transfer Protocol (HTTP) o el puerto 22 para un servidor Secure Shell (SSH), y en la comunicación de red tanto el emisor como el receptor utilizan direcciones de puerto. Además, en las comunicaciones de red intervienen una dirección de puerto de destino y una dirección de puerto de origen.

Dado que no todos los servicios se direccionan de la misma manera, se utiliza un *[protocolo](../Ap%C3%A9ndices/Glosario.md#^gloss193)* específico entre la dirección IP y la dirección de puerto, como Transfer Control Protocol (TCP), User Datagram Protocol (UDP) o Internet Control Message Protocol (ICMP). Cada protocolo tiene propiedades específicas: TCP se utiliza normalmente cuando la comunicación de red debe ser fiable y la entrega debe estar garantizada; UDP se utiliza cuando debe ser rápida y no es necesaria una entrega garantizada.

## Administración de direcciones e interfaces de red

Como administrador de servidores Linux, necesitas administrar direcciones de red e *[interfaces](../Ap%C3%A9ndices/Glosario.md#^gloss108)* de red. Las direcciones de red pueden asignarse de dos maneras:

> [!important] Tema clave

- **Direcciones IP fijas:** Útiles para servidores y otros equipos que siempre deben estar disponibles en la misma dirección IP.
- **Direcciones IP asignadas dinámicamente:** Útiles para dispositivos de usuarios finales y para instancias en un entorno de nube. Para asignar direcciones IP dinámicamente, por lo general se utiliza un servidor *[Dynamic Host Configuration Protocol (DHCP)](../Ap%C3%A9ndices/Glosario.md#^gloss064)*. Debido a sus capacidades de administración centralizada, hoy en día los servidores DHCP también se usan habitualmente para asignar direcciones IP de forma permanente a los servidores.

Durante mucho tiempo, las tarjetas de red en Linux tuvieron nombres predeterminados, como `eth0`, `eth1` y `eth2`. Esta nomenclatura se asignaba según el orden de detección de la tarjeta de red. Así, `eth0` es la primera tarjeta de red detectada, `eth1` la segunda, y así sucesivamente. Este sistema de nomenclatura funciona bien en un entorno donde un nodo tiene solo una o dos tarjetas de red. Sin embargo, si un nodo tiene varias tarjetas de red que necesitan añadirse y retirarse dinámicamente, este enfoque no funciona tan bien porque resulta muy difícil identificar qué tarjeta de red física está usando qué nombre.

Desde RHEL 7, los nombres predeterminados de las tarjetas de red se basan en el firmware, la topología de dispositivos y los tipos de dispositivos. Estos nombres también se conocen como nombres de dispositivo de BIOS o nombres de dispositivo de firmware. Este enfoque da lugar a nombres de tarjetas de red que siempre constan de las siguientes partes:

- Las interfaces Ethernet comienzan con *en*, las interfaces WLAN comienzan con *wl* y las interfaces WWAN comienzan con *ww*.
- La siguiente parte del nombre representa el tipo de adaptador. Se utiliza *o* para integrado en placa (*onboard*), *s* para una ranura de conexión en caliente (*hotplug*) y *p* para una ubicación PCI. Los administradores también pueden usar *x* para crear un nombre de dispositivo basado en la dirección MAC de la tarjeta de red.
- A continuación sigue un número, que se utiliza para representar un índice, un ID o un puerto.
- Si no se puede determinar el nombre fijo, se utilizan los nombres tradicionales como `eth0`.

Con base en esta información, pueden utilizarse nombres de dispositivo como `eno16777734`; este ejemplo corresponde a un dispositivo Ethernet integrado en placa (*onboard*) con su número de índice único.

## Validación de la configuración de red

Antes de aprender a establecer la información de red, debes saber cómo verificar la información de red actual. En esta sección aprenderás a hacerlo y a comprobar los siguientes elementos de red:

- Dirección IP y máscara de subred
- Enrutamiento
- Disponibilidad de puertos y servicios

### Validación de la configuración de direcciones de red

Para verificar la configuración de las direcciones de red, debes usar la utilidad **`ip`**, una herramienta moderna capaz de contemplar las funciones avanzadas de red introducidas en las últimas décadas. Con la utilidad **`ip`** puedes supervisar muchos aspectos de la red:

- Usa **`ip addr`** para configurar y supervisar direcciones de red.
- Usa **`ip route`** para configurar y supervisar información de enrutamiento.
- Usa **`ip link`** para configurar y supervisar el estado de los enlaces de red.

Aparte de estos elementos, la utilidad **`ip`** puede gestionar muchos otros aspectos de red, pero no necesitas conocerlos para el examen RHCSA.

> [!warning] Advertencia
> En versiones anteriores de Linux y en algunos otros sistemas operativos tipo UNIX, se utilizaba (y se utiliza) la utilidad **`ifconfig`** para validar la configuración de red. No utilices esta utilidad en distribuciones Linux modernas. Dado que Linux se ha convertido en un actor clave en la computación en la nube (*cloud computing*), las redes han evolucionado considerablemente para adaptarse a sus requisitos y se han añadido muchas funciones nuevas a la pila de red de Linux. Con la utilidad **`ifconfig`** no puedes gestionar ni validar estos conceptos. Aunque **`ifconfig`** siga siendo la herramienta predeterminada en algunos sistemas operativos (como macOS), ya no deberías volver a usarla en Linux.

Para mostrar la configuración de red actual, puedes usar el comando **`ip addr show`** (que puede abreviarse como **`ip a s`** o incluso como **`ip a`**). El comando **`ip`** es relativamente inteligente y no siempre requiere que escribas la opción completa.

El resultado del comando **`ip addr show`** tiene el aspecto del Ejemplo 8-1.

**Ejemplo 8-1** Supervisión de la configuración de red actual con **`ip addr show`**

```bash
[root@server1 ~]# ip addr show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN
group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel
state UP group default qlen 1000
    link/ether 00:0c:29:50:9e:c9 brd ff:ff:ff:ff:ff:ff
    inet 192.168.4.210/24 brd 192.168.4.255 scope global dynamic
       noprefixroute ens33
       valid_lft 1370sec preferred_lft 1370sec
    inet6 fe80::959:3b1a:9607:8928/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

En el resultado de este comando ves un listado de todas las interfaces de red de tu equipo. Normalmente verás al menos dos interfaces, pero en configuraciones específicas puede haber muchas más. En el Ejemplo 8-1 se muestran dos interfaces: la interfaz de *loopback* `lo` y la tarjeta Ethernet integrada `ens33`.

La interfaz de *loopback* puede utilizarse para la comunicación entre procesos (*inter-process communication*, IPC). Algunos procesos utilizan el protocolo IP para comunicaciones internas. Por ese motivo, siempre encontrarás una interfaz de *loopback* y su dirección IP estará siempre establecida en `127.0.0.1`. Ten en cuenta que en el Linux moderno existen muchas otras formas de realizar la comunicación entre procesos.

La parte importante de la salida del comando **`ip`** corresponde a la tarjeta de red Ethernet. El comando muestra los siguientes elementos sobre su estado actual:

- **Estado actual:** La parte más importante de esta línea es el texto `state UP`, que indica que esta tarjeta de red está actualmente activa y disponible.
- **Configuración de dirección MAC:** Cada tarjeta de red tiene asignada esta dirección MAC única. Puedes ver la propia dirección MAC (`00:0c:29:50:9e:c9`), así como la dirección de *broadcast* correspondiente.
- **Configuración IPv4:** Esta línea muestra la dirección IP configurada actualmente, así como la máscara de subred que se utiliza. También puedes ver la dirección de *broadcast* empleada para esta configuración de red. Ten en cuenta que en algunas interfaces puedes encontrar múltiples direcciones IPv4.
- **Configuración IPv6:** Esta línea muestra la dirección IPv6 actual y su configuración. Incluso si no has configurado nada, cada interfaz obtiene automáticamente una dirección IPv6 que solo puede utilizarse para la comunicación dentro de la red local.

Si únicamente te interesa el estado del enlace de las interfaces de red, puedes utilizar el comando **`ip link show`**. Este comando (cuya salida puedes ver en el Ejemplo 8-2) repite la información del estado del enlace del comando **`ip addr show`**. Si añades la opción **`-s`**, también podrás ver las estadísticas actuales del enlace, que proporcionan información sobre los paquetes transmitidos y recibidos, así como un resumen de los errores ocurridos durante la transmisión de paquetes.

**Ejemplo 8-2** Salida de **`ip link show`**

```bash
[root@server1 ~]# ip -s link show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN
mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    RX: bytes  packets  errors    dropped overrun mcast
    0           0         0        0        0         0
    TX: bytes  packets  errors    dropped carrier collsns
    0           0         0        0        0         0
2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel
state UP mode DEFAULT group default qlen 1000
    link/ether 00:0c:29:50:9e:c9 brd ff:ff:ff:ff:ff:ff
    RX: bytes  packets  errors    dropped overrun    mcast
    143349     564        0       0        0        0
    TX: bytes  packets  errors    dropped carrier    collsns
    133129     541        0       0         0       0
```

En caso de que el comando **`ip link show`** muestre el estado actual del enlace como inactivo (`DOWN`), puedes volver a levantarlo temporalmente usando **`ip link set`**, seguido de **`dev devicename`** y **`up`** (por ejemplo, **`ip link set dev ens33 up`**).

En el Ejercicio 8-1 aprenderás a supervisar la red con la utilidad **`ip`**.

> [!example] Ejercicio 8-1: Validación de la configuración de red
> 1. Abre una *shell* de `root`.
> 2. Escribe **`ip -s link show`**. Esto muestra todas las conexiones de red existentes, además de estadísticas sobre el número de paquetes enviados y los mensajes de error asociados.
> 3. Escribe **`ip addr show`**. Verás las asignaciones de direcciones actuales de las interfaces de red en tu servidor.

### Validación del enrutamiento

Un aspecto importante de las redes es el enrutamiento. En toda red que necesite comunicarse con nodos de otras redes, el enrutamiento es un requisito indispensable. Toda red tiene configurado, al menos, un enrutador predeterminado (también llamado puerta de enlace predeterminada o *default gateway*). Puedes ver qué enrutador se utiliza como enrutador predeterminado mediante el comando **`ip route show`** (consulta el Ejemplo 8-3). Siempre debes realizar una comprobación rápida para verificar que tu enrutador esté configurado correctamente: el enrutador predeterminado debe estar en todo momento en la misma red que la dirección IP local que utiliza tu tarjeta de red.

**Ejemplo 8-3** Salida de **`ip route show`**

```bash
[root@server1 ~]# ip route show
default via 192.168.4.2 dev ens33 proto dhcp metric 100
192.168.4.0/24 dev ens33 proto kernel scope link src 192.168.4.210
metric 100
192.168.122.0/24 dev virbr0 proto kernel scope link src 192.168.122.1
linkdown
```

En el Ejemplo 8-3, la parte más importante es la primera línea. Muestra que la ruta predeterminada pasa a través de (`via`) la dirección IP `192.168.4.2` y también indica que debe utilizarse la interfaz de red `ens33` para alcanzar dicha dirección IP. La línea señala que esta ruta predeterminada fue asignada por un servidor DHCP. La métrica (`metric`) se utiliza en caso de que existan múltiples rutas disponibles hacia el mismo destino; en ese caso, se utilizará la ruta con la métrica más baja. El parámetro de métrica es importante en dispositivos enrutadores, pero en equipos que no actúan como enrutadores la métrica no resulta realmente relevante.

A continuación, puedes ver líneas que identifican las redes conectadas localmente. Durante el arranque también se añade una entrada para cada red local y, en este ejemplo, esto se aplica a las redes `192.168.4.0` y `192.168.122.0`. Estas rutas se generan automáticamente y no es necesario gestionarlas.

### Validación de la disponibilidad de puertos y servicios

Los problemas de red pueden estar relacionados con la dirección IP local y la configuración del enrutador, pero también pueden deberse a puertos de red que no están disponibles en tu servidor o en un servidor remoto. Para verificar la disponibilidad de puertos en tu servidor, puedes usar el comando **`ss`**. En distribuciones Linux más antiguas también se utilizaba el comando **`netstat`** con este fin, pero este comando está ahora obsoleto. El Ejercicio 8-2 muestra cómo verificar la configuración de red. Al escribir **`ss -lt`**, puedes ver todos los puertos TCP en estado de escucha en el sistema local (consulta el Ejemplo 8-4).

**Ejemplo 8-4** Uso de **`ss -lt`** para mostrar todos los puertos en escucha en el sistema local

```bash
[root@server1 ~]# ss -lt
State       Recv-Q     Send-Q         Local Address:Port        Peer
  Address:Port
LISTEN      0          32             192.168.122.1:domain      0.0.0.0:*
LISTEN      0          128            0.0.0.0:ssh               0.0.0.0:*
LISTEN      0          5              127.0.0.1:ipp             0.0.0.0:*
LISTEN      0          128            0.0.0.0:sunrpc            0.0.0.0:*
LISTEN      0          128            [::]:ssh                  [::]:*
LISTEN      0          5              [::1]:ipp                 [::]:*
LISTEN      0          128            [::]:sunrpc               [::]:*
```

Fíjate en la dirección IP en la que escucha el puerto. Algunos puertos solo escuchan en la dirección de *loopback* IPv4 `127.0.0.1` o en la dirección de *loopback* IPv6 `::1`, lo que significa que solo son accesibles localmente y no se puede llegar a ellos desde máquinas externas. Otros puertos escuchan en `*`, que representa todas las direcciones IPv4, o en `:::*`, que representa todos los puertos en todas las direcciones IPv6.

> [!example] Ejercicio 8-2: Verificación de los parámetros de red
> 1. Abre una *shell* de `root` en tu servidor y escribe **`ip addr show`**. Esto muestra la configuración de red actual. Anota la dirección IPv4 utilizada y los nombres de los dispositivos de red en uso; los necesitarás más adelante en este ejercicio.
> 2. Escribe **`ip route show`** para verificar la configuración de enrutamiento.
> 3. Si tu equipo está conectado a Internet, ahora puedes usar el comando **`ping`** para verificar que la conexión a Internet funciona correctamente. Escribe **`ping -c 4 8.8.8.8`**, por ejemplo, para enviar cuatro paquetes a la dirección IP `8.8.8.8`. Si tu conexión a Internet está activa y funcionando, deberías recibir respuestas de tipo *echo reply*.
> 4. Escribe **`ip addr add 10.0.0.10/24 dev <yourdevicename>`**. Esto configurará temporalmente una nueva dirección IP.
> 5. Escribe **`ip addr show`**. Verás la nueva dirección IP configurada, además de la dirección IP que ya estaba en uso.
> 6. Escribe **`ifconfig`**. Observa que no ves la nueva dirección IP configurada (y no hay ninguna opción en el comando **`ifconfig`** que te permita verla). Este es un ejemplo de por qué ya no deberías usar el comando **`ifconfig`**.
> 7. Escribe **`ss -tul`**. Ahora verás una lista de todos los puertos UDP y TCP que están escuchando en tu servidor.

## Gestión de la configuración de red con nmtui y nmcli

Como se mencionó anteriormente en este capítulo, el servicio `NetworkManager` gestiona las redes en las versiones recientes de RHEL. Puedes usar el comando **`systemctl status NetworkManager`** para verificar su estado actual. Cuando `NetworkManager` arranca, lee los scripts de configuración de las tarjetas de red, que se encuentran en `/etc/NetworkManager/system-connections`; su nombre comienza con el nombre de la interfaz de red a la que se aplica la configuración, como `ens160.nmconnection`.

Al trabajar con las herramientas de `NetworkManager`, debes conocer la diferencia entre un dispositivo y una conexión:

- Un dispositivo (*device*) es una tarjeta de interfaz de red.
- Una *[conexión](../Ap%C3%A9ndices/Glosario.md#^gloss038)* (*connection*) es la configuración que se utiliza en un dispositivo.

Puedes crear múltiples conexiones para un mismo dispositivo. Este enfoque tiene sentido en equipos portátiles, por ejemplo, para diferenciar entre la configuración utilizada para conectarse a la red doméstica y la configuración utilizada para conectarse a la red corporativa. Cambiar entre conexiones en los dispositivos es habitual en equipos de usuario final, pero no tan frecuente en servidores. Para gestionar las conexiones de red que deseas asignar a los dispositivos, utilizas el comando **`nmtui`** o el comando **`nmcli`**.

> [!tip] Consejo para el examen
> La herramienta **`nmcli`** es genial y potente, pero no es la más sencilla disponible. Para cambiar configuraciones de red de forma rápida y eficiente, deberías usar la utilidad basada en menús **`nmtui`**. Puede que no parezca tan sofisticada como **`nmcli`**, pero te permite hacer lo que necesitas en menos de un minuto, tras lo cual puedes continuar con las demás tareas del examen.

### Permisos necesarios para cambiar la configuración de red

Obviamente, el usuario `root` puede realizar modificaciones en la configuración de red actual. Sin embargo, si un usuario normal ha iniciado sesión en la consola local, también puede realizar cambios en la configuración de red. Siempre que el usuario esté utilizando el teclado del sistema para acceder a una consola gráfica o a una consola en modo texto, se le conceden estos permisos. La razón es que los usuarios deben poder conectar su sistema local a una red. Ten en cuenta que los usuarios normales que se han conectado a un servidor mediante **`ssh`** no tienen permiso para cambiar la configuración de red. Para comprobar tus permisos actuales, utiliza el comando **`nmcli general permissions`**, como se muestra en la Figura 8-1.

![Figura 8-1 Verificación de los permisos actuales para cambiar la configuración de red](../assets/08fig01.jpg)

***Figura 8-1** Verificación de los permisos actuales para cambiar la configuración de red*

### Configuración de la red con nmcli

Anteriormente en este capítulo aprendiste a utilizar **`ip`** para verificar la configuración de red. También aplicaste el comando **`ip addr add`** para asignar temporalmente una dirección IP a una interfaz de red. Sin embargo, todo lo que haces con el comando **`ip`** no es persistente. Si deseas que tu configuración sea persistente, utiliza **`nmtui`** o **`nmcli`**.

Un buen punto de partida es utilizar **`nmcli`** para mostrar todas las conexiones. Este comando muestra tanto las conexiones activas *como* las inactivas. Puedes ver fácilmente la diferencia porque las conexiones inactivas no están asignadas actualmente a ningún dispositivo (consulta el Ejemplo 8-5).

**Ejemplo 8-5** Visualización del estado actual de las conexiones

```bash
[root@server1 ~]# nmcli con show
NAME    UUID                                    TYPE       DEVICE
ens33   db6f53bd-654e-45dd-97ef-224514f8050a    ethernet  ens33
```

Una vez encontrado el nombre de la conexión, puedes usar **`nmcli con show`** seguido del nombre de la conexión para ver todas sus propiedades. Ten en cuenta que este comando muestra numerosas propiedades. El Ejemplo 8-6 muestra una salida parcial de este comando.

**Ejemplo 8-6** Visualización de las propiedades de una conexión

```bash
[root@server1 ~]# nmcli con show ens33
connection.id:                          ens33
connection.uuid:                        db6f53bd-654e-45dd-97ef-
                                          224514f8050a
connection.stable-id:                      --
connection.type:                        802-3-ethernet
connection.interface-name:              ens33
connection.autoconnect:                    yes
connection.autoconnect-priority:           0
connection.autoconnect-retries:            -1 (default)
connection.multi-connect:                  0 (default)
…
DHCP4.OPTION[21]:                       requested_wpad = 1
DHCP4.OPTION[22]:                       routers = 192.168.4.2
DHCP4.OPTION[23]:                       subnet_mask = 255.255.255.0
IP6.ADDRESS[1]:                         fe80::959:3b1a:9607:8928/64
IP6.GATEWAY:                            --
IP6.ROUTE[1]:                           dst = fe80::/64, nh = ::,
                                           mt = 100
IP6.ROUTE[2]:                           dst = ff00::/8, nh = ::,
                                           mt = 256, table=255
```

Para averiguar qué hace exactamente cada uno de estos parámetros, ejecuta **`man 5 nm-settings`**. También puedes utilizar **`nmcli`** para mostrar una vista general de los dispositivos configurados actualmente y su estado. Escribe, por ejemplo, el comando **`nmcli dev status`** para mostrar una lista de todos los dispositivos y **`nmcli dev show <devicename>`** para mostrar la configuración de un dispositivo específico.

> [!tip] Consejo
> Utilizar **`nmcli`** puede parecer difícil, pero no lo es porque ofrece excelentes funciones de autocompletado en la línea de comandos. Solo asegúrate de que el paquete **`bash-completion`** esté instalado. Pruébalo escribiendo **`nmcli`**, ¡pero no pulses Intro! En su lugar, pulsa la tecla Tab dos veces; verás todas las opciones disponibles que **`nmcli`** espera en ese momento. Elige una opción, como **`connection`**, y vuelve a pulsar la tecla Tab dos veces. Usar este enfoque te ayuda a componer comandos largos sin necesidad de memorizar nada.

En el Ejercicio 8-3 aprenderás a crear conexiones y a alternar entre ellas utilizando el comando **`nmcli`**, pero antes de realizar este ejercicio para explorar las funciones de **`nmcli`**, ¡no olvides que en el examen te resultará mucho más práctico utilizar la utilidad basada en menús **`nmtui`**!

> [!example] Ejercicio 8-3: Gestión de conexiones de red con nmcli
> En este ejercicio crearás una nueva conexión y gestionarás su estado. Esta conexión debe estar vinculada a un dispositivo de red. Aquí se utiliza el dispositivo `ens33`. Si es necesario, cámbialo por el nombre del dispositivo de red en uso en tu equipo. Ejecuta este ejercicio desde una sesión de consola, no mediante una conexión SSH.
>
> 1. Desde una *shell* de `root`, crea una nueva conexión de red escribiendo **`nmcli con add con-name dhcp type ethernet ifname ens33 ipv4.method auto`**.
> 2. Crea una conexión con el nombre *static* para definir una dirección IP estática y una puerta de enlace: **`nmcli con add con-name static ifname ens33 autoconnect no type ethernet ip4 10.0.0.10/24 gw4 10.0.0.1 ipv4.method manual`**. Es posible que la puerta de enlace no exista en tu configuración, pero eso no importa.
> 3. Escribe **`nmcli con show`** para ver las conexiones y utiliza **`nmcli con up static`** para activar la conexión `static`. Vuelve a cambiar a la conexión DHCP usando **`nmcli con up dhcp`**.

En este ejercicio has creado conexiones de red utilizando **`nmcli con add`**. También puedes modificar las propiedades de una conexión existente mediante **`nmcli con mod`**.

En el Ejercicio 8-4 aprenderás a modificar parámetros de conexión con **`nmcli`**.

> [!example] Ejercicio 8-4: Modificación de parámetros de conexión con nmcli
> 1. Asegúrate de que la conexión `static` no se conecte automáticamente usando **`nmcli con mod static connection.autoconnect no`**.
> 2. Añade un servidor DNS a la conexión `static` mediante **`nmcli con mod static ipv4.dns 10.0.0.10`**. Observa que al añadir una conexión de red se utiliza **`ip4`**, mientras que al modificar parámetros de una conexión existente suele utilizarse **`ipv4`**. No es una errata; simplemente funciona así.
> 3. Para añadir un segundo elemento a los mismos parámetros, utiliza el signo `+`. Pruébalo añadiendo un segundo servidor DNS mediante **`nmcli con mod static +ipv4.dns 8.8.8.8`**.
> 4. Con **`nmcli con mod`** también puedes cambiar parámetros como la dirección IP existente. Pruébalo ejecutando **`nmcli con mod static ipv4.addresses 10.0.0.100/24`**.
> 5. Para añadir una segunda dirección IP, vuelve a usar el signo `+`: **`nmcli con mod static +ipv4.addresses 10.20.30.40/16`**.
> 6. Después de modificar las propiedades de una conexión, debes activarlas. Para ello, puedes usar **`nmcli con up static`**.

Como habrás comprobado, **`nmcli`** es un comando muy completo. Su sintaxis exacta puede resultar difícil de recordar. Por suerte, existe una excelente página de manual con ejemplos. Escribe **`man nmcli-examples`** para abrir esta página de manual; notarás que, si sabes dónde encontrarla, puedes hacer prácticamente cualquier cosa con **`nmcli`**. Además, no olvides utilizar el autocompletado con Tab al trabajar con **`nmcli`**.

### Configuración de la red con nmtui

Si no te gusta la compleja sintaxis de la línea de comandos de **`nmcli`**, es probable que prefieras **`nmtui`**. Se trata de una interfaz de usuario en modo texto (*text user interface*) que te permite crear conexiones de red fácilmente. La Figura 8-2 muestra el aspecto de la interfaz de **`nmtui`**.

![Figura 8-2 La interfaz de nmtui](../assets/08fig02.jpg)

***Figura 8-2** La interfaz de `nmtui`*

La interfaz de **`nmtui`** consta de cuatro opciones de menú:

- **Edit a Connection:** Usa esta opción para crear nuevas conexiones o editar conexiones existentes.
- **Activate a Connection:** Usa esta opción para activar o reactivar una conexión.
- **Set System Hostname:** Usa esta opción para establecer el *hostname* de tu equipo.
- **Radio:** Aquí encontrarás opciones para configurar conexiones basadas en radio. No te preocupes por ellas; no las necesitarás en el examen.

La opción para editar una conexión ofrece prácticamente todas las funciones que puedas necesitar al trabajar con conexiones de red. Sin duda te permite realizar todo lo necesario en el examen RHCSA. Puedes usarla para añadir cualquier tipo de conexión: no solo conexiones Ethernet, sino también tipos de conexión avanzados como puentes de red (*network bridges*) y controladores de red agrupados (*teamed network drivers*).

Cuando seleccionas la opción **Edit a Connection**, accedes a una interfaz completa que te permite editar la mayoría de las propiedades de las conexiones de red. Después de editar la conexión, debes desactivarla y volver a activarla.

> [!tip] Consejo
> Si te gustan las herramientas con interfaz gráfica de usuario (GUI), estás de suerte. El menú de configuración del escritorio GNOME te permite gestionar un número limitado de parámetros de red desde su opción de configuración. No incluye opciones avanzadas como la creación de interfaces de agrupación de red (*network team*) ni la gestión de interfaces puente (*network bridge*). Sin embargo, ofrece todo lo necesario para gestionar la configuración de direcciones en una conexión de red. La Figura 8-3 muestra algunas de las opciones que ofrece esta herramienta para gestionar una interfaz de red.

![Figura 8-3 El editor de red de Configuración de GNOME](../assets/08fig03.jpg)

***Figura 8-3** El editor de red de Configuración de GNOME*

### Trabajo con archivos de configuración de red

Cada conexión que creas se guarda como un archivo de configuración en el directorio `/etc/NetworkManager/system-connections`. El nombre de los archivos de configuración comienza con el nombre de la conexión, seguido de `.nmconnection`. En el Ejemplo 8-7 puedes ver el aspecto de uno de estos archivos de configuración.

En versiones anteriores de RHEL, las conexiones de red se almacenaban en el directorio `/etc/sysconfig/network-scripts`. Si `NetworkManager` encuentra scripts de conexión heredados en este directorio, seguirá utilizándolos, pero los scripts de conexión de `NetworkManager` ya no se almacenan de forma predeterminada en esa ubicación.

**Ejemplo 8-7** Ejemplo de un archivo de conexión de NetworkManager

```ini
[root@server1 ~]# cat /etc/NetworkManager/system-connections/
  ens160.nmconnection
[connection]
id=ens160
uuid=5e4ddb28-2a00-3c27-9ba6-c773de3d7bcb
type=ethernet
autoconnect-priority=-999
interface-name=ens160
timestamp=1663070258

[ethernet]

[ipv4]
address1=192.168.29.5/24,192.168.29.2
dns=8.8.8.8;8.8.4.4;
method=manual

[ipv6]
addr-gen-mode=eui64
method=auto
```

## Configuración del hostname y la resolución de nombres

Para comunicarse con otros hosts, se utilizan *hostnames*. Como administrador, debes saber cómo establecer el hostname. También debes asegurarte de que los hosts puedan contactarse entre sí a partir de sus hostnames configurando la resolución de nombres de host. En esta sección aprenderás cómo hacerlo.

### Hostnames

Dado que los hostnames se utilizan para acceder a los servidores y a los servicios que ofrecen, es importante saber cómo configurar el hostname del sistema. Un hostname suele constar de distintas partes: el nombre del host y el dominio del *[Domain Name System (DNS)](../Ap%C3%A9ndices/Glosario.md#^gloss062)* en el que reside dicho host. Estas dos partes juntas conforman el *[nombre de dominio completamente cualificado (FQDN)](../Ap%C3%A9ndices/Glosario.md#^gloss088)*, que tiene un aspecto similar a `server1.example.com`. Es una buena práctica especificar siempre un FQDN, y no solo el hostname corto, porque el FQDN proporciona una identidad única en Internet. Existen distintas formas de cambiar el hostname:

- Usar `nmtui` y seleccionar la opción **Change Hostname**.
- Usar `hostnamectl set-hostname`.
- Editar el contenido del archivo de configuración `/etc/hostname`.

Para configurar el hostname con `hostnamectl`, puedes usar un comando como `hostnamectl hostname myhost.example.com`. Después de establecer el hostname, puedes usar `hostnamectl status` para mostrar el hostname actual. El Ejemplo 8-8 muestra la salida de este comando.

**Ejemplo 8-8** Visualización de la configuración actual del hostname

```bash
root@server1:~# hostnamectl status
 Static hostname : server1.example.com
       Icon name : computer-vm
         Chassis : vm
      Machine ID : 4fdeb16ba09d4638a7be23802593a0a4
         Boot ID : 26bc62a4b64a40b6b1da9f07082e0b73
    Product UUID : 37e64d56-0c1c-702a-693b-d145e67c3281
    AF_VSOCK CID : 3866899073
  Virtualization : vmware
Operating System : Red Hat Enterprise Linux 10.0 (Coughlan)
     CPE OS Name : cpe:/o:redhat:enterprise_linux:10::baseos
          Kernel : Linux 6.12.0-55.9.1.el10_0.aarch64
    Architecture : arm64
 Hardware Vendor : VMware, Inc.
  Hardware Model : VMware20,1
 Hardware Serial : 702A0C1C37E64D56
Firmware Version : VMW201.00V.24006586.BA64.2406042154
   Firmware Date : Tue 2024-06-04
    Firmware Age : 1y 4month 1w 4d
```

Al usar `hostnamectl status`, no solo ves información sobre el hostname, sino también sobre el kernel de Linux, el tipo de virtualización y muchos otros datos.

Como alternativa, puedes establecer el hostname mediante la interfaz de `nmtui`. La Figura 8-4 muestra la pantalla desde la cual se puede realizar esta tarea.

![Figura 8-4 Cambio del hostname mediante nmtui](../assets/08fig04.jpg)

***Figura 8-4** Cambio del hostname mediante `nmtui`*

Para configurar la resolución de hostnames, normalmente se utiliza DNS. Configurar un servidor DNS no es un objetivo del examen RHCSA, pero debes saber cómo configurar tu servidor para que utilice un servidor DNS existente para resolver hostnames. Aparte de DNS, puedes configurar la resolución de hostnames en el archivo `/etc/hosts`. En este archivo suelen incluirse líneas que comienzan con la dirección IP específica del host, seguida de todos los nombres que puedes usar para dirigirte a él. El Ejemplo 8-9 muestra el contenido de un archivo `/etc/hosts` tal como se genera de forma predeterminada tras la instalación.

**Ejemplo 8-9** Contenido de ejemplo de `/etc/hosts`

```bash
[root@server1 ~]# cat /etc/hosts
127.0.0.1    localhost localhost.localdomain localhost4
  localhost4.  localdomain4
::1          localhost localhost.localdomain localhost6
  localhost6.  localdomain6
```

Todas las definiciones de hostname y dirección IP establecidas en `/etc/hosts` se aplicarán antes de consultar el hostname en DNS. Este comportamiento está configurado de manera predeterminada en la línea `hosts` de `/etc/nsswitch.conf`, que por defecto tiene el siguiente aspecto:

```text
hosts: files dns myhostname
```

Configurar un archivo `/etc/hosts` es sencillo; solo asegúrate de que contenga al menos dos columnas. La primera columna incluye la dirección IP del host específico y la segunda columna especifica el hostname. El hostname puede proporcionarse como un nombre corto (como `server1`) o como un FQDN. En un FQDN se incluyen el hostname y el nombre DNS completo, como en `server1.example.com`.

Si un host tiene más de un nombre, como un nombre corto y un nombre DNS completamente cualificado, puedes especificar ambos en `/etc/hosts`. En ese caso, la segunda columna debe contener el FQDN y la tercera columna puede contener el alias. El Ejemplo 8-10 muestra un ejemplo de configuración de hostnames.

**Ejemplo 8-10** Ejemplo de configuración de `/etc/hosts`

```bash
[root@server2 ~]# cat /etc/hosts
127.0.0.1    localhost localhost.localdomain localhost4
  localhost4.  localdomain4
::1          localhost localhost.localdomain localhost6
  localhost6.  localdomain6
10.0.0.10     server1.example.com server1
10.0.0.20     server2.example.com server2
```

### Resolución de nombres DNS

Usar únicamente un archivo `/etc/hosts` no basta para la resolución de nombres si deseas poder comunicarte con otros hosts en Internet. También debes usar DNS. Para especificar qué servidor DNS debe utilizarse, configura el servidor DNS mediante `nmcli` o `nmtui` tal como se explicó anteriormente. La configuración de NetworkManager almacena la información DNS en el archivo de configuración de la conexión de red, que se encuentra en `/etc/sysconfig/network-scripts`, y desde allí transfiere la configuración al archivo `/etc/resolv.conf`, que se utiliza para la resolución de servidores de nombres DNS. No edites `/etc/resolv.conf` directamente, ya que se sobrescribirá la próxima vez que reinicies NetworkManager.

Se recomienda configurar siempre al menos dos servidores de nombres DNS para consultar. Si el primer servidor de nombres no responde, se contacta al segundo. Para especificar qué servidores de nombres DNS deseas usar, dispones de varias opciones:

- Usar `nmtui` para establecer los servidores de nombres DNS. La Figura 8-5 muestra la interfaz desde la cual puedes hacerlo.
- Usar un servidor DHCP configurado para entregar la dirección del servidor de nombres DNS.
- Usar `nmcli con mod <connection-id> [+]ipv4.dns <ip-of-dns>`.

![Figura 8-5 Configuración de servidores DNS desde la interfaz de nmtui](../assets/08fig05.jpg)

***Figura 8-5** Configuración de servidores DNS desde la interfaz de `nmtui`*

Ten en cuenta que si tu equipo está configurado para obtener la configuración de red desde un servidor DHCP, el servidor DNS también se asigna a través del servidor DHCP. Si no deseas que esto suceda, utiliza el siguiente comando: `nmcli con mod <con-name> ipv4.ignore-auto-dns yes`.

Para verificar la resolución de hostnames, puedes utilizar el comando `getent hosts <servername>`. Este comando busca tanto en `/etc/hosts` como en DNS para resolver el hostname especificado.

> [!tip] Consejo para el examen
> *No* especifiques los servidores DNS directamente en `/etc/resolv.conf`. NetworkManager los sobrescribirá cuando se inicie o reinicie.

## Resumen

En este capítulo has aprendido a configurar redes en RHEL 10. En primer lugar, viste cómo se utiliza el protocolo IP para conectar equipos y qué técnicas se emplean para hacer accesibles los servicios entre hosts. A continuación, aprendiste a verificar la configuración de red mediante la utilidad `ip` y algunas utilidades relacionadas. En la última parte del capítulo, aprendiste a configurar direcciones IP y otros parámetros del host de forma permanente utilizando las utilidades `nmcli` o `nmtui`.

---

## Tareas de preparación para el examen

Como se mencionó en la sección «Cómo usar este libro» de la Introducción, tienes varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria en el [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación Final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 8-3 ofrece una referencia de estos temas clave y el número de página donde se encuentra cada uno.

> [!important] Tema clave

**Tabla 8-3** Temas clave del Capítulo 8

| Elemento de tema clave | Descripción |
| --- | --- |
| Lista | Descripciones breves de IPv4 e IPv6 |
| Lista | Direcciones de red privadas |
| Tabla 8-2 | Resumen de conversión binario-decimal |
| Lista | Tipos de direcciones IP |

## Completar tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de Memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de Respuestas de Tablas de Memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas resueltas para comprobar tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[Internet Protocol (IP)](../Ap%C3%A9ndices/Glosario.md#^gloss110)

[IPv4](../Ap%C3%A9ndices/Glosario.md#^gloss113)

[IPv6](../Ap%C3%A9ndices/Glosario.md#^gloss114)

[máscara de subred (subnet mask)](../Ap%C3%A9ndices/Glosario.md#^gloss250)

[puerto (port)](../Ap%C3%A9ndices/Glosario.md#^gloss178)

[protocolo (protocol)](../Ap%C3%A9ndices/Glosario.md#^gloss193)

[interfaz (interface)](../Ap%C3%A9ndices/Glosario.md#^gloss108)

[Dynamic Host Configuration Protocol (DHCP)](../Ap%C3%A9ndices/Glosario.md#^gloss064)

[conexión (connection)](../Ap%C3%A9ndices/Glosario.md#^gloss038)

[Domain Name System (DNS)](../Ap%C3%A9ndices/Glosario.md#^gloss062)

[nombre de dominio completamente cualificado (FQDN)](../Ap%C3%A9ndices/Glosario.md#^gloss088)

## Preguntas de repaso

Las siguientes preguntas están diseñadas para ayudarte a evaluar tu dominio de los conceptos, la terminología y la amplitud de tus conocimientos. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que-R1)**. ¿Cuál es la dirección de red en la dirección `213.214.215.99/29`? ^ch08que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que-R2)**. ¿Qué comando muestra solo el estado del enlace y no la dirección IP? ^ch08que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que-R3)**. Has editado manualmente el archivo `/etc/resolv.conf` para incluir servidores DNS. Tras un reinicio, tus modificaciones han desaparecido. ¿Qué está ocurriendo? ^ch08que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que-R4)**. ¿Qué archivo contiene el hostname en RHEL 10? ^ch08que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que-R5)**. ¿Qué comando te permite establecer el hostname de forma sencilla? ^ch08que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que-R6)**. ¿Dónde almacena NetworkManager la configuración que genera? ^ch08que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que-R7)**. ¿Qué archivo de configuración puedes modificar para habilitar la resolución de hostname para una dirección IP específica? ^ch08que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que-R8)**. ¿Tiene permiso un usuario sin privilegios de administrador para modificar conexiones de NetworkManager? ^ch08que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que-R9)**. ¿Cómo verificas el estado actual del servicio `NetworkManager`? ^ch08que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch08que-R10)**. ¿Qué comando te permite cambiar la dirección IP actual y la puerta de enlace predeterminada (*default gateway*) en tu conexión de red? ^ch08que-R10a

---

## Laboratorio de fin de capítulo

Para los ejercicios de capítulos posteriores de este libro, se recomienda disponer de un entorno de pruebas con al menos dos servidores. Para realizar los ejercicios de este laboratorio, asegúrate de tener un segundo servidor instalado.

## Laboratorio 8.1

1. Si no lo hiciste antes, configura el primer servidor para usar el FQDN **`server1.example.com`**. Configura el segundo servidor para usar **`server2.example.com`**.
2. En `server1.example.com`, usa `nmtui` y configura tu tarjeta de red principal para obtener automáticamente una dirección IP mediante DHCP. Establece también una dirección IP fija en `192.168.4.210`. En `server2`, establece la dirección IP fija en `192.168.4.220`.
3. Asegúrate de que desde `server1` puedas hacer `ping` a `server2`, y viceversa.
4. Para permitir el acceso a servidores en Internet, asegúrate de que tu servidor DHCP local proporcione el router predeterminado y los servidores DNS.

---

[← Cap. 07](07%20-%20Gesti%C3%B3n%20de%20Permisos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 09 →](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/09%20-%20Gesti%C3%B3n%20de%20Software.md)
