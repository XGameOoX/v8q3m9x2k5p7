---
title: "Problemas y preguntas de repaso"
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 4
section: "4.7"
tags:
  - redes
  - kurose-ross
  - capitulo-4
---

# Problemas y preguntas de repaso

[← 4.6 Resumen](06%20-%204.6%20-%20Resumen.md) | [Índice Cap. 4](00%20-%20Cap%C3%ADtulo%204%20-%20Capa%20de%20red%20plano%20de%20datos.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Laboratorios y entrevista →](08%20-%20Laboratorios%20y%20entrevista.md)

## Preguntas de repaso del Capítulo 4

### Sección 4.1

**R1.** Repasemos parte de la terminología utilizada en este libro de texto. Recuerde que el nombre de un paquete de la capa de transporte es *segmento* (*segment*) y que el nombre de un paquete de la capa de enlace es *trama* (*frame*). ¿Cuál es el nombre de un paquete de la capa de red? Recuerde que tanto los *routers* como los *switches* de la capa de enlace se denominan *conmutadores de paquetes* (*packet switches*). ¿Cuál es la diferencia fundamental entre un *router* y un *switch* de la capa de enlace?

**R2.** Señalamos que la funcionalidad de la capa de red puede dividirse a grandes rasgos en funcionalidad del *data plane* (plano de datos) y funcionalidad del *control plane* (plano de control). ¿Cuáles son las funciones principales del *data plane*? ¿Y las del *control plane*?

**R3.** Hicimos una distinción entre la función de reenvío (*forwarding*) y la función de enrutamiento (*routing*) que se realizan en la capa de red. ¿Cuáles son las diferencias clave entre *routing* y *forwarding*?

**R4.** ¿Cuál es el papel de la tabla de reenvío (*forwarding table*) dentro de un *router*?

**R5.** Dijimos que el modelo de servicio de una capa de red «define las características del transporte de extremo a extremo de paquetes entre *hosts* emisores y receptores». ¿Cuál es el modelo de servicio de la capa de red de Internet? ¿Qué garantías ofrece el modelo de servicio de Internet respecto a la entrega de datagramas de *host* a *host*?

### Sección 4.2

**R6.** En la Sección 4.2 vimos que un *router* suele constar de puertos de entrada, puertos de salida, una matriz de conmutación (*switching fabric*) y un procesador de enrutamiento (*routing processor*). ¿Cuáles de estos componentes se implementan en hardware y cuáles se implementan en software? ¿Por qué? Volviendo a la noción del *data plane* y del *control plane* de la capa de red, ¿cuál se implementa en hardware y cuál se implementa en software? ¿Por qué?

**R7.** Analice por qué cada puerto de entrada en un *router* de alta velocidad almacena una copia sombra (*shadow copy*) de la tabla de reenvío.

**R8.** ¿Qué se entiende por reenvío basado en el destino (*destination-based forwarding*)? ¿En qué se diferencia del reenvío generalizado (*generalized forwarding*)? (Suponiendo que ya haya leído la Sección 4.4, ¿cuál de los dos enfoques adopta *Software-Defined Networking*?).

**R9.** Suponga que un paquete entrante coincide con dos o más entradas en la tabla de reenvío de un *router*. Con el reenvío tradicional basado en el destino, ¿qué regla aplica un *router* para determinar cuál de estas entradas debe utilizarse con el fin de decidir el puerto de salida al que debe conmutarse el paquete entrante?

**R10.** En la Sección 4.2 se analizan tres tipos de matrices de conmutación (*switching fabrics*). Enumere y describa brevemente cada tipo. ¿Cuál de ellos, si es que alguno, puede enviar varios paquetes a través de la matriz en paralelo?

**R11.** Describa cómo puede producirse pérdida de paquetes en los puertos de entrada. Describa cómo puede eliminarse la pérdida de paquetes en los puertos de entrada (sin utilizar *buffers* infinitos).

**R12.** Describa cómo puede producirse pérdida de paquetes en los puertos de salida. ¿Puede evitarse esta pérdida aumentando la velocidad de la matriz de conmutación (*switch fabric*)?

**R13.** ¿Qué es el bloqueo HOL (*head-of-the-line blocking*)? ¿Ocurre en los puertos de entrada o en los puertos de salida?

**R14.** En la Sección 4.2 estudiamos las disciplinas de planificación de paquetes FIFO, por prioridad (*Priority*), *Round Robin* (RR) y *Weighted Fair Queueing* (WFQ). ¿Cuáles de estas disciplinas de gestión de colas garantizan que todos los paquetes salgan en el mismo orden en que llegaron?

**R15.** Dé un ejemplo que muestre por qué un operador de red podría querer que una clase de paquetes tenga prioridad sobre otra clase de paquetes.

**R16.** ¿Cuál es una diferencia esencial entre la planificación de paquetes RR y WFQ? ¿Existe algún caso (*Sugerencia*: Considere los pesos de WFQ) en el que RR y WFQ se comporten exactamente igual?

### Sección 4.3

**R17.** Suponga que el *Host* A envía al *Host* B un segmento TCP encapsulado en un datagrama IP. Cuando el *Host* B recibe el datagrama, ¿cómo sabe la capa de red en el *Host* B que debe pasar el segmento (es decir, el *payload* del datagrama) a TCP y no a UDP o a algún otro protocolo de capa superior?

**R18.** ¿Qué campo de la cabecera IP puede utilizarse para garantizar que un paquete no sea reenviado a través de más de $N$ *routers*?

**R19.** Recuerde que vimos el *checksum* de Internet utilizándose tanto en el segmento de la capa de transporte (en las cabeceras UDP y TCP, Figuras 3.7 y 3.29 respectivamente) como en los datagramas de la capa de red (cabecera IP, Figura 4.17). Considere ahora un segmento de la capa de transporte encapsulado en un datagrama IP. ¿Se calculan los *checksums* de la cabecera del segmento y de la cabecera del datagrama sobre algún byte en común dentro del datagrama IP? Explique su respuesta.

**R20.** Cuando un datagrama grande se fragmenta en varios datagramas más pequeños, ¿dónde se reensamblan estos datagramas más pequeños en un único datagrama más grande?

**R21.** ¿Tienen los *routers* direcciones IP? De ser así, ¿cuántas?

**R22.** ¿Cuál es el equivalente binario de 32 bits de la dirección IP `223.1.3.27`?

**R23.** Acceda a un *host* que utilice DHCP para obtener su dirección IP, máscara de red, *router* predeterminado (*default router*) y la dirección IP de su servidor DNS local. Indique estos valores.

**R24.** Suponga que hay tres *routers* entre un *host* de origen y un *host* de destino. Ignorando la fragmentación, ¿por cuántas interfaces viajará un datagrama IP enviado desde el *host* de origen hasta el *host* de destino? ¿Cuántas tablas de reenvío se consultarán para llevar el datagrama desde el origen hasta el destino?

**R25.** Suponga que una aplicación genera bloques de 40 bytes de datos cada $20\text{ ms}$, y que cada bloque se encapsula en un segmento TCP y después en un datagrama IP. ¿Qué porcentaje de cada datagrama corresponderá a *overhead* y qué porcentaje corresponderá a datos de la aplicación?

**R26.** Suponga que compra un *router* inalámbrico y lo conecta a su cablemódem. Suponga también que su ISP asigna dinámicamente una sola dirección IP a su dispositivo conectado (es decir, a su *router* inalámbrico). Suponga además que tiene cinco PC en casa que utilizan 802.11 para conectarse de forma inalámbrica a su *router* inalámbrico. ¿Cómo se asignan las direcciones IP a los cinco PC? ¿Utiliza NAT el *router* inalámbrico? ¿Por qué sí o por qué no?

**R27.** ¿Qué significa el término «agregación de rutas» (*route aggregation*)? ¿Por qué resulta útil que un *router* realice agregación de rutas?

**R28.** ¿Qué se entiende por un protocolo «*plug-and-play*» o «*zeroconf*»?

**R29.** ¿Qué es una dirección de red privada? ¿Debería estar presente alguna vez un datagrama con una dirección de red privada en la Internet pública? Explique.

**R30.** Compare y contraste los campos de cabecera de IPv4 y de IPv6. ¿Tienen algún campo en común?

**R31.** Se ha dicho que cuando IPv6 realiza tunelización (*tunneling*) a través de *routers* IPv4, IPv6 trata los túneles IPv4 como protocolos de la capa de enlace. ¿Está de acuerdo con esta afirmación? ¿Por qué sí o por qué no?

### Sección 4.4

**R32.** ¿En qué se diferencia el reenvío generalizado (*generalized forwarding*) del reenvío basado en el destino (*destination-based forwarding*)?

**R33.** ¿Cuál es la diferencia entre la tabla de reenvío (*forwarding table*) que vimos en el reenvío basado en el destino en la Sección 4.1 y la tabla de flujos (*flow table*) de OpenFlow que vimos en la Sección 4.4?

**R34.** ¿Qué se entiende por la operación «coincidencia más acción» (*match plus action*) de un *router* o *switch*? En el caso de un conmutador de paquetes con reenvío basado en el destino, ¿con qué se busca coincidencia y qué acción se realiza? En el caso de una red SDN, nombre tres campos con los que se puede buscar coincidencia y tres acciones que pueden realizarse.

**R35.** Nombre tres campos de cabecera de un datagrama IP con los que se puede buscar coincidencia (*match*) en el reenvío generalizado de OpenFlow 1.0. ¿Cuáles son tres campos de cabecera de un datagrama IP con los que *no* se puede buscar coincidencia en OpenFlow?

## Problemas

**P1.** Considere la siguiente red.

- **a.** Muestre la tabla de reenvío en el *router* A de modo que todo el tráfico destinado al *host* H3 se reenvíe a través de la interfaz 3.
- **b.** ¿Puede escribir una tabla de reenvío en el *router* A de modo que todo el tráfico procedente de H1 destinado al *host* H3 se reenvíe a través de la interfaz 3, mientras que todo el tráfico procedente de H2 destinado al *host* H3 se reenvíe a través de la interfaz 4? (*Sugerencia*: Esta es una pregunta capciosa).

```text
                      1 [ B ] 2
                     /         \
[H1] ---\  1       3/           \1       3
         +--- [ A ]             [ D ] ----- [H3]
[H2] ---/  2       4\           /2
                     \         /
                      1 [ C ] 2
```

> [!info] Conexiones de la topología de P1
> - `H1` está conectado a la interfaz `1` del *router* **A**.
> - `H2` está conectado a la interfaz `2` del *router* **A**.
> - El *router* **A** (interfaz `3`) se conecta al *router* **B** (interfaz `1`).
> - El *router* **A** (interfaz `4`) se conecta al *router* **C** (interfaz `1`).
> - El *router* **B** (interfaz `2`) se conecta al *router* **D** (interfaz `1`).
> - El *router* **C** (interfaz `2`) se conecta al *router* **D** (interfaz `2`).
> - El *router* **D** (interfaz `3`) se conecta al *host* `H3`.

**P2.** Suponga que dos paquetes llegan a dos puertos de entrada distintos de un *router* exactamente al mismo tiempo. Suponga también que no hay otros paquetes en ninguna otra parte del *router*.

- **a.** Suponga que los dos paquetes deben reenviarse a dos puertos de salida distintos. ¿Es posible reenviar los dos paquetes a través de la matriz de conmutación (*switch fabric*) al mismo tiempo cuando la matriz utiliza un bus compartido?
- **b.** Suponga que los dos paquetes deben reenviarse a dos puertos de salida distintos. ¿Es posible reenviar los dos paquetes a través de la matriz de conmutación al mismo tiempo cuando la matriz utiliza conmutación a través de memoria?
- **c.** Suponga que los dos paquetes deben reenviarse al mismo puerto de salida. ¿Es posible reenviar los dos paquetes a través de la matriz de conmutación al mismo tiempo cuando la matriz utiliza un *crossbar*?

**P3.** En la Sección 4.2.4 se indicó que si $R_{\text{switch}}$ es $N$ veces más rápida que $R_{\text{line}}$, entonces solo se producirá una formación de colas despreciable en los puertos de entrada, incluso si todos los paquetes deben reenviarse al mismo puerto de salida. Suponga ahora que $R_{\text{switch}} = R_{\text{line}}$, pero todos los paquetes deben reenviarse a puertos de salida distintos. Sea $D$ el tiempo necesario para transmitir un paquete. En función de $D$, ¿cuál es el retardo máximo de cola en entrada para un paquete con las matrices de conmutación de tipo (a) memoria, (b) bus y (c) *crossbar*?

**P4.** Considere el *switch* mostrado a continuación. Suponga que todos los datagramas tienen la misma longitud fija, que el *switch* opera de manera síncrona por ranuras de tiempo (*slotted*) y que en una ranura de tiempo puede transferirse un datagrama desde un puerto de entrada hasta un puerto de salida. La matriz de conmutación es un *crossbar*, de modo que a lo sumo puede transferirse un datagrama a un puerto de salida dado en una ranura de tiempo, pero distintos puertos de salida pueden recibir datagramas desde distintos puertos de entrada en una misma ranura de tiempo. ¿Cuál es el número mínimo de ranuras de tiempo necesarias para transferir los paquetes mostrados desde los puertos de entrada hacia sus puertos de salida, suponiendo cualquier orden de planificación de las colas de entrada que usted desee (es decir, sin necesidad de sufrir bloqueo HOL)? ¿Cuál es el mayor número de ranuras necesarias, asumiendo el peor orden de planificación que pueda idear, bajo el supuesto de que una cola de entrada no vacía nunca permanece inactiva?

```text
Entrada 1:  [     | X ] ----+----------------+---- Puerto de salida X -->
                            |                |
Entrada 2:  [   X | Y ] ----+    Matriz de   +---- Puerto de salida Y -->
                            |   conmutación  |
Entrada 3:  [   Z | Y ] ----+----------------+---- Puerto de salida Z -->
               ^     ^
             cola  cabeza
```

> [!info] Contenido de las colas de entrada en P4 (de izquierda a derecha, siendo la derecha la cabeza de la cola)
> - **Puerto de entrada 1 (superior):** `[X]` (un paquete destinado al puerto de salida `X`).
> - **Puerto de entrada 2 (central):** `[X, Y]` (cabeza de la cola: paquete `Y`; detrás: paquete `X`).
> - **Puerto de entrada 3 (inferior):** `[Z, Y]` (cabeza de la cola: paquete `Y`; detrás: paquete `Z`).

**P5.** Suponga que se aplica la política de planificación WFQ a un *buffer* que admite tres clases, y suponga que los pesos son $0.5$, $0.25$ y $0.25$ para las tres clases.

- **a.** Suponga que cada clase tiene un gran número de paquetes en el *buffer*. ¿En qué secuencia podrían atenderse las tres clases para lograr los pesos de WFQ? (Para la planificación *round robin*, una secuencia natural es `123123123...`).
- **b.** Suponga que las clases 1 y 2 tienen un gran número de paquetes en el *buffer*, y que no hay paquetes de la clase 3 en el *buffer*. ¿En qué secuencia podrían atenderse las clases para lograr los pesos de WFQ?

**P6.** Considere la figura siguiente. Responda a las preguntas a continuación:

```text
Llegadas (Arrivals):
       [2]  [4]       [7]       [9]            [12]
       [1]  [3]  [6]  [5]       [8]      [10]  [11]
        |    |    |    |         |         |    |
        v    v    v    v         v         v    v
-------+----+----+----+----+----+----+----+----+----+----+----+----+----+----+---> Tiempo
      t=0  t=1  t=2  t=3  t=4  t=5  t=6  t=7  t=8  t=9 t=10 t=11 t=12 t=13 t=14

Paquete en servicio:
       [ 1 ]
-------+----+----+----+----+----+----+----+----+----+----+----+----+----+----+---> Tiempo
      t=0  t=1  t=2  t=3  t=4  t=5  t=6  t=7  t=8  t=9 t=10 t=11 t=12 t=13 t=14
            |
            v
Salidas:   [1]
```

| Instante de tiempo | Paquetes que llegan (de abajo hacia arriba) | Evento de servicio / salida ilustrado |
| --- | --- | --- |
| $t = 0$ | Paquetes 1, 2 | Paquete 1 entra en servicio en la ranura $[0, 1]$ |
| $t = 1$ | Paquetes 3, 4 | Paquete 1 sale del sistema en $t = 1$ |
| $t = 2$ | Paquete 6 | — |
| $t = 3$ | Paquetes 5, 7 | — |
| $t = 4$ | Ninguno | — |
| $t = 5$ | Paquetes 8, 9 | — |
| $t = 6$ | Ninguno | — |
| $t = 7$ | Paquete 10 | — |
| $t = 8$ | Paquetes 11, 12 | — |

- **a.** Suponiendo servicio FIFO, indique el instante en que cada uno de los paquetes del 2 al 12 sale de la cola. Para cada paquete, ¿cuál es el retardo entre su llegada y el inicio de la ranura en la que se transmite? ¿Cuál es el promedio de este retardo sobre los 12 paquetes?
- **b.** Suponga ahora un servicio por prioridad, y asuma que los paquetes con número impar tienen prioridad alta y los paquetes con número par tienen prioridad baja. Indique el instante en que cada uno de los paquetes del 2 al 12 sale de la cola. Para cada paquete, ¿cuál es el retardo entre su llegada y el inicio de la ranura en la que se transmite? ¿Cuál es el promedio de este retardo sobre los 12 paquetes?
- **c.** Suponga ahora un servicio *round robin*. Asuma que los paquetes 1, 2, 3, 6, 11 y 12 pertenecen a la clase 1, y que los paquetes 4, 5, 7, 8, 9 y 10 pertenecen a la clase 2. Indique el instante en que cada uno de los paquetes del 2 al 12 sale de la cola. Para cada paquete, ¿cuál es el retardo entre su llegada y su salida? ¿Cuál es el retardo promedio sobre los 12 paquetes?
- **d.** Suponga ahora un servicio de *weighted fair queueing* (WFQ). Asuma que los paquetes con número impar pertenecen a la clase 1 y los paquetes con número par pertenecen a la clase 2. La clase 1 tiene un peso WFQ de 2, mientras que la clase 2 tiene un peso WFQ de 1. Tenga en cuenta que puede no ser posible lograr una planificación WFQ idealizada como la descrita en el texto, por lo que debe indicar por qué eligió ese paquete concreto para entrar en servicio en cada ranura de tiempo. Para cada paquete, ¿cuál es el retardo entre su llegada y su salida? ¿Cuál es el retardo promedio sobre los 12 paquetes?
- **e.** ¿Qué observa acerca del retardo promedio en los cuatro casos (FIFO, RR, prioridad y WFQ)?

**P7.** Considere nuevamente la figura del problema P6.

- **a.** Suponga un servicio por prioridad, en el que los paquetes 1, 4, 5, 6 y 11 son paquetes de alta prioridad. Los paquetes restantes son de baja prioridad. Indique las ranuras en las que cada uno de los paquetes del 2 al 12 sale de la cola.
- **b.** Suponga ahora que se utiliza un servicio *round robin*, en el que los paquetes 1, 4, 5, 6 y 11 pertenecen a una clase de tráfico y los paquetes restantes pertenecen a la segunda clase de tráfico. Indique las ranuras en las que cada uno de los paquetes del 2 al 12 sale de la cola.
- **c.** Suponga ahora que se utiliza un servicio WFQ, en el que los paquetes 1, 4, 5, 6 y 11 pertenecen a una clase de tráfico y los paquetes restantes pertenecen a la segunda clase de tráfico. La clase 1 tiene un peso WFQ de 1, mientras que la clase 2 tiene un peso WFQ de 2 (observe que estos pesos son diferentes a los de la pregunta anterior). Indique las ranuras en las que cada uno de los paquetes del 2 al 12 sale de la cola. Véase también la aclaración del problema anterior respecto al servicio WFQ.

**P8.** Considere una red de datagramas que utiliza direcciones de *host* de 32 bits. Suponga que un *router* tiene cuatro enlaces, numerados del 0 al 3, y que los paquetes deben reenviarse a las interfaces de enlace de la siguiente manera:

| Rango de direcciones de destino | Interfaz de enlace |
| --- | :---: |
| `11100000 00000000 00000000 00000000` hasta `11100000 00111111 11111111 11111111` | 0 |
| `11100000 01000000 00000000 00000000` hasta `11100000 01000000 11111111 11111111` | 1 |
| `11100000 01000001 00000000 00000000` hasta `11100001 01111111 11111111 11111111` | 2 |
| En cualquier otro caso | 3 |

- **a.** Proporcione una tabla de reenvío que tenga cinco entradas, utilice *longest prefix matching* (coincidencia de prefijo más largo) y reenvíe los paquetes a las interfaces de enlace correctas.
- **b.** Describa cómo determina su tabla de reenvío la interfaz de enlace adecuada para los datagramas con las siguientes direcciones de destino:
  - `11001000 10010001 01010001 01010101`
  - `11100001 01000000 11000011 00111100`
  - `11100001 10000000 00010001 01110111`

**P9.** Considere una red de datagramas que utiliza direcciones de *host* de 8 bits. Suponga que un *router* utiliza *longest prefix matching* y tiene la siguiente tabla de reenvío:

| Coincidencia de prefijo | Interfaz |
| --- | :---: |
| `00` | 0 |
| `010` | 1 |
| `011` | 2 |
| `10` | 2 |
| `11` | 3 |

Para cada una de las cuatro interfaces, indique el rango asociado de direcciones de *host* de destino y el número de direcciones en dicho rango.

**P10.** Considere una red de datagramas que utiliza direcciones de *host* de 8 bits. Suponga que un *router* utiliza *longest prefix matching* y tiene la siguiente tabla de reenvío:

| Coincidencia de prefijo | Interfaz |
| --- | :---: |
| `1` | 0 |
| `10` | 1 |
| `111` | 2 |
| En cualquier otro caso | 3 |

Para cada una de las cuatro interfaces, indique el rango asociado de direcciones de *host* de destino y el número de direcciones en dicho rango.

**P11.** Considere un *router* que interconecta tres subredes: Subred 1, Subred 2 y Subred 3. Suponga que todas las interfaces en cada una de estas tres subredes deben tener el prefijo `223.1.17/24`. Suponga también que la Subred 1 debe admitir al menos 60 interfaces, la Subred 2 debe admitir al menos 90 interfaces y la Subred 3 debe admitir al menos 12 interfaces. Proporcione tres direcciones de red (de la forma `a.b.c.d/x`) que satisfagan estas restricciones.

**P12.** En la Sección 4.2.2 se proporciona un ejemplo de tabla de reenvío (que utiliza *longest prefix matching*). Reescriba esa tabla de reenvío utilizando la notación `a.b.c.d/x` en lugar de la notación de cadenas binarias.

**P13.** En el Problema P8 se le pide proporcionar una tabla de reenvío (utilizando *longest prefix matching*). Reescriba esa tabla de reenvío utilizando la notación `a.b.c.d/x` en lugar de la notación de cadenas binarias.

**P14.** Considere una subred con el prefijo `128.119.40.128/26`. Dé un ejemplo de una dirección IP (de la forma `xxx.xxx.xxx.xxx`) que pueda asignarse a esta red. Suponga que un ISP posee el bloque de direcciones de la forma `128.119.40.64/26`. Suponga que desea crear cuatro subredes a partir de este bloque, de modo que cada bloque tenga el mismo número de direcciones IP. ¿Cuáles son los prefijos (de la forma `a.b.c.d/x`) para las cuatro subredes?

**P15.** Considere la topología mostrada en la Figura 4.20. Denote las tres subredes con *hosts* (comenzando en sentido horario a las 12:00) como Redes A, B y C. Denote las subredes sin *hosts* como Redes D, E y F.

- **a.** Asigne direcciones de red a cada una de estas seis subredes con las siguientes restricciones: todas las direcciones deben asignarse a partir de `214.97.254/23`; la Subred A debe tener suficientes direcciones para admitir 250 interfaces; la Subred B debe tener suficientes direcciones para admitir 120 interfaces; y la Subred C debe tener suficientes direcciones para admitir 120 interfaces. Por supuesto, las subredes D, E y F deben poder admitir dos interfaces cada una. Para cada subred, la asignación debe tener la forma `a.b.c.d/x` o `a.b.c.d/x – e.f.g.h/y`.
- **b.** Utilizando su respuesta al apartado (a), proporcione las tablas de reenvío (utilizando *longest prefix matching*) para cada uno de los tres *routers*.

**P16.** Utilice el servicio `whois` del American Registry for Internet Numbers (`http://www.arin.net/whois`) para determinar los bloques de direcciones IP de tres universidades. ¿Pueden utilizarse los servicios `whois` para determinar con certeza la ubicación geográfica de una dirección IP específica? Utilice `www.maxmind.com` para determinar las ubicaciones de los servidores web de cada una de estas universidades.

**P17.** Suponga que los datagramas están limitados a 1,500 bytes (incluyendo la cabecera) entre el *Host* A de origen y el *Host* B de destino. Asumiendo una cabecera IP de 20 bytes, ¿cuántos datagramas se necesitarían para enviar un archivo MP3 compuesto por 5 millones de bytes? Explique cómo calculó su respuesta.

**P18.** Considere la configuración de red de la Figura 4.25. Suponga que, en su lugar, el ISP asigna al *router* la dirección `24.34.112.235` y que la dirección de red de la red doméstica es `192.168.1/24`.

- **a.** Asigne direcciones a todas las interfaces de la red doméstica.
- **b.** Suponga que cada *host* mantiene dos conexiones TCP activas, todas dirigidas al puerto 80 del *host* `128.119.40.86`. Proporcione las seis entradas correspondientes en la tabla de traducción NAT.

**P19.** Suponga que le interesa detectar el número de *hosts* que hay detrás de un NAT. Usted observa que la capa IP estampa un número de identificación de forma secuencial en cada paquete IP. El número de identificación del primer paquete IP generado por un *host* es un número aleatorio, y los números de identificación de los paquetes IP subsiguientes se asignan de manera secuencial. Asuma que todos los paquetes IP generados por los *hosts* detrás del NAT se envían al mundo exterior.

- **a.** Con base en esta observación, y suponiendo que puede capturar (*sniff*) todos los paquetes enviados por el NAT hacia el exterior, ¿puede esbozar una técnica sencilla que detecte el número de *hosts* únicos detrás de un NAT? Justifique su respuesta.
- **b.** Si los números de identificación no se asignaran secuencialmente sino de forma aleatoria, ¿funcionaría su técnica? Justifique su respuesta.

**P20.** En este problema exploraremos el impacto de los NAT en las aplicaciones P2P. Suponga que un par (*peer*) con el nombre de usuario Arnold descubre mediante una consulta que un par con el nombre de usuario Bernard tiene un archivo que desea descargar. Suponga también que tanto Bernard como Arnold se encuentran detrás de un NAT. Intente idear una técnica que permita a Arnold establecer una conexión TCP con Bernard sin una configuración de NAT específica para la aplicación. Si tiene dificultades para idear tal técnica, analice por qué.

**P21.** Considere la red SDN OpenFlow mostrada en la Figura 4.30. Suponga que el comportamiento de reenvío deseado para los datagramas que llegan a `s2` es el siguiente:

- Cualquier datagrama que llegue por el puerto de entrada 1 desde los *hosts* `h5` o `h6` y esté destinado a los *hosts* `h1` o `h2` debe reenviarse por el puerto de salida 2;
- Cualquier datagrama que llegue por el puerto de entrada 2 desde los *hosts* `h1` o `h2` y esté destinado a los *hosts* `h5` o `h6` debe reenviarse por el puerto de salida 1;
- Cualquier datagrama que llegue por los puertos de entrada 1 o 2 y esté destinado a los *hosts* `h3` o `h4` debe entregarse al *host* especificado;
- Los *hosts* `h3` y `h4` deben poder enviarse datagramas entre sí.

Especifique las entradas de la tabla de flujos (*flow table*) en `s2` que implementan este comportamiento de reenvío.

**P22.** Considere nuevamente la red SDN OpenFlow mostrada en la Figura 4.30. Suponga que el comportamiento de reenvío deseado para los datagramas que llegan a `s2` procedentes de los *hosts* `h3` o `h4` es el siguiente:

- Cualquier datagrama procedente del *host* `h3` y destinado a `h1`, `h2`, `h5` o `h6` debe reenviarse en sentido horario en la red;
- Cualquier datagrama procedente del *host* `h4` y destinado a `h1`, `h2`, `h5` o `h6` debe reenviarse en sentido antihorario en la red.

Especifique las entradas de la tabla de flujos en `s2` que implementan este comportamiento de reenvío.

**P23.** Considere nuevamente el escenario de P21 anterior. Indique las entradas de las tablas de flujos en los conmutadores de paquetes `s1` y `s3` de modo que cualquier datagrama entrante con dirección de origen `h3` o `h4` se enrute hacia los *hosts* de destino especificados en el campo de dirección de destino del datagrama IP. (*Sugerencia*: Sus reglas de tabla de reenvío deben incluir los casos en que un datagrama entrante esté destinado a un *host* conectado directamente o deba reenviarse a un *router* vecino para su entrega posterior al *host* allí ubicado).

**P24.** Considere nuevamente la red SDN OpenFlow mostrada en la Figura 4.30. Suponga que deseamos que el *switch* `s2` funcione como un *firewall*. Especifique la tabla de flujos en `s2` que implementa los siguientes comportamientos de *firewall* (especifique una tabla de flujos distinta para cada uno de los cuatro comportamientos de filtrado que figuran a continuación) para la entrega de datagramas destinados a `h3` y `h4`. No es necesario especificar el comportamiento de reenvío en `s2` que reenvía tráfico hacia otros *routers*.

- Solo debe entregarse a los *hosts* `h3` o `h4` el tráfico procedente de los *hosts* `h1` y `h6` (es decir, el tráfico entrante procedente de los *hosts* `h2` y `h5` se bloquea).
- Solo se permite entregar tráfico TCP a los *hosts* `h3` o `h4` (es decir, el tráfico UDP se bloquea).
- Solo debe entregarse tráfico destinado a `h3` (es decir, todo el tráfico hacia `h4` se bloquea).
- Solo debe entregarse tráfico UDP procedente de `h1` y destinado a `h3`. Todo el resto del tráfico se bloquea.

**P25.** Considere la pila de protocolos de Internet de las Figuras 1.23 y 4.31. ¿Consideraría al protocolo ICMP un protocolo de la capa de red o un protocolo de la capa de transporte? Justifique su respuesta.

---

[← 4.6 Resumen](06%20-%204.6%20-%20Resumen.md) | [Índice Cap. 4](00%20-%20Cap%C3%ADtulo%204%20-%20Capa%20de%20red%20plano%20de%20datos.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Laboratorios y entrevista →](08%20-%20Laboratorios%20y%20entrevista.md)
