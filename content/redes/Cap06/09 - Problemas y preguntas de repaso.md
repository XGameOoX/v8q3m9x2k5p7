---
title: "Problemas y preguntas de repaso"
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 6
section: "6.9"
tags:
  - redes
  - kurose-ross
  - capitulo-6
---

# Problemas y preguntas de repaso

[← 6.8 Resumen](08%20-%206.8%20-%20Resumen.md) | [Índice Cap. 6](00%20-%20Cap%C3%ADtulo%206%20-%20Capa%20de%20enlace%20y%20redes%20LAN.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Laboratorios y entrevista →](10%20-%20Laboratorios%20y%20entrevista.md)

## Preguntas de repaso del Capítulo 6

### Secciones 6.1–6.2

**R1.** Considere la analogía del transporte en la Sección 6.1.1. Si el pasajero es análogo a un datagrama, ¿qué es análogo al *frame* de la capa de enlace?

**R2.** Si todos los enlaces en Internet ofrecieran un servicio de entrega fiable (*reliable delivery service*), ¿sería redundante el servicio de entrega fiable de TCP? ¿Por qué sí o por qué no?

**R3.** ¿Cuáles son algunos de los posibles servicios que un protocolo de capa de enlace puede ofrecer a la capa de red? ¿Cuál de estos servicios de capa de enlace tiene servicios correspondientes en IP? ¿Y en TCP?

### Sección 6.3

**R4.** Suponga que dos nodos comienzan a transmitir al mismo tiempo un paquete de longitud $L$ a través de un canal de difusión (*broadcast*) con una tasa $R$. Denote el retardo de propagación entre ambos nodos como $d_{\text{prop}}$. ¿Habrá una colisión si $d_{\text{prop}} < L/R$? ¿Por qué sí o por qué no?

**R5.** En la Sección 6.3 enumeramos cuatro características deseables de un canal de difusión. ¿Cuáles de estas características posee *slotted* ALOHA (ALOHA ranurado)? ¿Cuáles de estas características posee el paso de testigo (*token passing*)?

**R6.** En CSMA/CD, después de la quinta colisión, ¿cuál es la probabilidad de que un nodo elija $K = 4$? ¿A un retardo de cuántos segundos corresponde el resultado $K = 4$ en una red Ethernet de 10 Mbps?

**R7.** Describa los protocolos de sondeo (*polling*) y de paso de testigo (*token passing*) utilizando la analogía de las interacciones en un cóctel (*cocktail party*).

**R8.** ¿Por qué sería ineficiente el protocolo *token-ring* si una LAN tuviera un perímetro muy grande?

### Sección 6.4

**R9.** ¿Qué tamaño tiene el espacio de direcciones MAC? ¿El espacio de direcciones IPv4? ¿El espacio de direcciones IPv6?

**R10.** Suponga que los nodos A, B y C están conectados a la misma LAN de difusión (a través de sus adaptadores). Si A envía miles de datagramas IP a B y cada *frame* que los encapsula está dirigido a la dirección MAC de B, ¿procesará el adaptador de C estos *frames*? De ser así, ¿pasará el adaptador de C los datagramas IP contenidos en estos *frames* a la capa de red de C? ¿Cómo cambiarían sus respuestas si A envía *frames* con la dirección MAC de difusión (*broadcast*)?

**R11.** ¿Por qué se envía una consulta ARP dentro de un *frame* de difusión (*broadcast*)? ¿Por qué se envía una respuesta ARP dentro de un *frame* con una dirección MAC de destino específica?

**R12.** Para la red de la Figura 6.19, el *router* dispone de dos módulos ARP, cada uno con su propia tabla ARP. ¿Es posible que la misma dirección MAC aparezca en ambas tablas?

**R13.** Compare las estructuras de *frame* de 10BASE-T, 100BASE-T y Gigabit Ethernet. ¿En qué se diferencian?

**R14.** Considere la Figura 6.15. ¿Cuántas subredes hay, en el sentido de direccionamiento de la Sección 4.3?

**R15.** ¿Cuál es el número máximo de VLANs que se pueden configurar en un *switch* que soporte el protocolo 802.1Q? ¿Por qué?

**R16.** Suponga que $N$ *switches* que soportan $K$ grupos VLAN deben conectarse mediante un protocolo de *trunking*. ¿Cuántos puertos se necesitan para conectar los *switches*? Justifique su respuesta.

## Problemas

**P1.** Suponga que el contenido de información de un paquete es el patrón de bits `1110 0110 1001 0101` y que se está utilizando un esquema de paridad par. ¿Cuál sería el valor del campo que contiene los bits de paridad para el caso de un esquema de paridad bidimensional? Su respuesta debe ser tal que se utilice un campo de *checksum* de longitud mínima.

**P2.** Demuestre (dando un ejemplo distinto al de la Figura 6.5) que las comprobaciones de paridad bidimensional pueden corregir y detectar un error de un solo bit. Muestre (dando un ejemplo) un error de dos bits que pueda detectarse pero no corregirse.

**P3.** Suponga que la porción de información de un paquete ($D$ en la Figura 6.3) contiene 10 bytes que consisten en la representación ASCII binaria sin signo de 8 bits de la cadena `"Internet."`. Calcule el *checksum* de Internet para estos datos.

**P4.** Considere el problema anterior, pero suponga en su lugar que estos 10 bytes contienen:

- **a.** la representación binaria de los números del 1 al 10.
- **b.** la representación ASCII de las letras de la B a la K (mayúsculas).
- **c.** la representación ASCII de las letras de la b a la k (minúsculas).
- **d.** Calcule el *checksum* de Internet para estos datos.

**P5.** Considere el generador de 5 bits $G = 10011$, y suponga que $D$ tiene el valor `1010101010`. ¿Cuál es el valor de $R$?

**P6.** Considere el problema anterior, pero suponga que $D$ tiene el valor:

- **a.** `1000100101`.
- **b.** `0101101010`.
- **c.** `0110100011`.

**P7.** En este problema exploramos algunas de las propiedades del CRC. Para el generador $G$ ($= 1001$) dado en la Sección 6.2.3, responda las siguientes preguntas:

- **a.** ¿Por qué puede detectar cualquier error de un solo bit en los datos $D$?
- **b.** ¿Puede el generador $G$ anterior detectar cualquier número impar de errores de bit? ¿Por qué?

**P8.** En la Sección 6.3 proporcionamos un esquema de la derivación de la eficiencia de *slotted* ALOHA. En este problema completaremos la derivación.

- **a.** Recuerde que cuando hay $N$ nodos activos, la eficiencia de *slotted* ALOHA es $Np(1 - p)^{N-1}$. Encuentre el valor de $p$ que maximiza esta expresión.
- **b.** Utilizando el valor de $p$ encontrado en (a), halle la eficiencia de *slotted* ALOHA haciendo tender $N$ a infinito. *Pista*: $(1 - 1/N)^N$ tiende a $1/e$ cuando $N$ tiende a infinito.

**P9.** Demuestre que la eficiencia máxima de ALOHA puro (*pure* ALOHA) es $1/(2e)$. *Nota*: ¡Este problema es sencillo si ha completado el problema anterior!

**P10.** Considere dos nodos, A y B, que utilizan el protocolo *slotted* ALOHA para competir por un canal. Suponga que el nodo A tiene más datos para transmitir que el nodo B, y que la probabilidad de retransmisión del nodo A, $p_A$, es mayor que la probabilidad de retransmisión del nodo B, $p_B$.

- **a.** Proporcione una fórmula para el *throughput* promedio del nodo A. ¿Cuál es la eficiencia total del protocolo con estos dos nodos?
- **b.** Si $p_A = 2p_B$, ¿es el *throughput* promedio del nodo A el doble de grande que el del nodo B? ¿Por qué sí o por qué no? En caso negativo, ¿cómo se pueden elegir $p_A$ y $p_B$ para que eso ocurra?
- **c.** En general, suponga que hay $N$ nodos, entre los cuales el nodo A tiene una probabilidad de retransmisión $2p$ y todos los demás nodos tienen una probabilidad de retransmisión $p$. Proporcione expresiones para calcular el *throughput* promedio del nodo A y de cualquier otro nodo.

**P11.** Suponga que cuatro nodos activos —los nodos A, B, C y D— compiten por el acceso a un canal utilizando *slotted* ALOHA. Asuma que cada nodo tiene un número infinito de paquetes para enviar. Cada nodo intenta transmitir en cada ranura (*slot*) con probabilidad $p$. La primera ranura se numera como ranura 1, la segunda como ranura 2, y así sucesivamente.

- **a.** ¿Cuál es la probabilidad de que el nodo A tenga éxito por primera vez en la ranura 4?
- **b.** ¿Cuál es la probabilidad de que algún nodo (ya sea A, B, C o D) tenga éxito en la ranura 5?
- **c.** ¿Cuál es la probabilidad de que el primer éxito ocurra en la ranura 4?
- **d.** ¿Cuál es la eficiencia de este sistema de cuatro nodos?

**P12.** Grafique la eficiencia de *slotted* ALOHA y de *pure* ALOHA en función de $p$ para los siguientes valores de $N$:

- **a.** $N = 10$.
- **b.** $N = 30$.
- **c.** $N = 50$.

**P13.** Considere un canal de difusión con $N$ nodos y una tasa de transmisión de $R$ bps. Suponga que el canal de difusión utiliza *polling* (con un nodo adicional de sondeo) para el acceso múltiple. Suponga que el tiempo transcurrido desde que un nodo completa la transmisión hasta que se permite transmitir al siguiente nodo (es decir, el retardo de sondeo o *polling delay*) es $d_{\text{poll}}$. Suponga que dentro de una ronda de *polling*, a un nodo dado se le permite transmitir como máximo $Q$ bits. ¿Cuál es el *throughput* máximo del canal de difusión?

**P14.** Considere tres LANs interconectadas por dos *routers*, tal como se muestra en la Figura 6.33.

- **a.** Asigne direcciones IP a todas las interfaces. Para la Subred 1 utilice direcciones de la forma `192.168.1.xxx`; para la Subred 2 utilice direcciones de la forma `192.168.2.xxx`; y para la Subred 3 utilice direcciones de la forma `192.168.3.xxx`.
- **b.** Asigne direcciones MAC a todos los adaptadores.
- **c.** Considere el envío de un datagrama IP desde el *host* E hasta el *host* B. Suponga que todas las tablas ARP están actualizadas. Enumere todos los pasos, tal como se hizo para el ejemplo de un solo *router* en la Sección 6.4.1.
- **d.** Repita (c), asumiendo ahora que la tabla ARP en el *host* emisor está vacía (y que las demás tablas están actualizadas).

![Figura 6.33. Tres subredes interconectadas mediante routers.](../assets/fig-6-33.png)

**P15.** Considere la Figura 6.33. Ahora reemplazamos el *router* entre las subredes 1 y 2 por un *switch* S1, y etiquetamos el *router* entre las subredes 2 y 3 como R1.

- **a.** Considere el envío de un datagrama IP desde el *host* E hasta el *host* F. ¿Pedirá el *host* E ayuda al *router* R1 para reenviar el datagrama? ¿Por qué? En el *frame* Ethernet que contiene el datagrama IP, ¿cuáles son las direcciones IP y MAC de origen y de destino?
- **b.** Suponga que E desea enviar un datagrama IP a B, y asuma que la caché ARP de E no contiene la dirección MAC de B. ¿Realizará E una consulta ARP para encontrar la dirección MAC de B? ¿Por qué? En el *frame* Ethernet (que contiene el datagrama IP destinado a B) que se entrega al *router* R1, ¿cuáles son las direcciones IP y MAC de origen y de destino?
- **c.** Suponga que el *host* A desea enviar un datagrama IP al *host* B, y ni la caché ARP de A contiene la dirección MAC de B ni la caché ARP de B contiene la dirección MAC de A. Suponga además que la tabla de reenvío del *switch* S1 contiene entradas únicamente para el *host* B y el *router* R1. Por tanto, A difundirá (*broadcast*) un mensaje de solicitud ARP. ¿Qué acciones realizará el *switch* S1 una vez que reciba el mensaje de solicitud ARP? ¿Recibirá también el *router* R1 este mensaje de solicitud ARP? De ser así, ¿reenviará R1 el mensaje a la Subred 3? Una vez que el *host* B reciba este mensaje de solicitud ARP, enviará de vuelta al *host* A un mensaje de respuesta ARP. Pero, ¿enviará un mensaje de consulta ARP para preguntar por la dirección MAC de A? ¿Por qué? ¿Qué hará el *switch* S1 una vez que reciba un mensaje de respuesta ARP procedente del *host* B?

**P16.** Considere el problema anterior, pero suponga ahora que el *router* entre las subredes 2 y 3 se reemplaza por un *switch*. Responda las preguntas (a)–(c) del problema anterior en este nuevo contexto.

**P17.** Recuerde que con el protocolo CSMA/CD, el adaptador espera $K \times 512$ tiempos de bit después de una colisión, donde $K$ se elige aleatoriamente. Para $K = 100$, ¿cuánto tiempo espera el adaptador hasta regresar al Paso 2 en un canal de difusión de 100 Mbps? ¿Y en un canal de difusión de 1 Gbps?

**P18.** Suponga que los nodos A y B están en el mismo canal de difusión de 10 Mbps, y que el retardo de propagación entre los dos nodos es de 325 tiempos de bit. Suponga que en este canal de difusión se utilizan CSMA/CD y paquetes Ethernet. Suponga que el nodo A comienza a transmitir un *frame* y, antes de que termine, el nodo B comienza a transmitir un *frame*. ¿Puede A terminar de transmitir antes de detectar que B ha transmitido? ¿Por qué sí o por qué no? Si la respuesta es sí, entonces A cree erróneamente que su *frame* se transmitió con éxito sin colisión. *Pista*: Suponga que en el instante $t = 0$ bits, A comienza a transmitir un *frame*. En el peor caso, A transmite un *frame* de tamaño mínimo de $512 + 64$ tiempos de bit. Por lo tanto, A terminaría de transmitir el *frame* en $t = 512 + 64$ tiempos de bit. Así pues, la respuesta es no si la señal de B llega a A antes del tiempo de bit $t = 512 + 64$ bits. En el peor caso, ¿cuándo llega la señal de B a A?

**P19.** Suponga que los nodos A y B están en el mismo canal de difusión de 10 Mbps, y que el retardo de propagación entre los dos nodos es de 245 tiempos de bit. Suponga que A y B envían *frames* Ethernet al mismo tiempo, los *frames* colisionan y luego A y B eligen valores diferentes de $K$ en el algoritmo CSMA/CD. Suponiendo que no hay otros nodos activos, ¿pueden colisionar las retransmisiones de A y B? Para nuestros propósitos, basta con resolver el siguiente ejemplo. Suponga que A y B comienzan la transmisión en $t = 0$ tiempos de bit. Ambos detectan colisiones en $t = 245$ tiempos de bit. Suponga que $K_A = 0$ y $K_B = 1$. ¿En qué instante programa B su retransmisión? ¿En qué instante comienza A la transmisión? (*Nota*: Los nodos deben esperar a que el canal esté libre después de volver al Paso 2; consulte el protocolo). ¿En qué instante llega la señal de A a B? ¿Se abstiene B de transmitir en el instante programado?

**P20.** En este problema derivará la eficiencia de un protocolo de acceso múltiple similar a CSMA/CD. En este protocolo, el tiempo está dividido en ranuras (*slots*) y todos los adaptadores están sincronizados con las ranuras. Sin embargo, a diferencia de *slotted* ALOHA, la duración de una ranura (en segundos) es mucho menor que el tiempo de un *frame* (el tiempo necesario para transmitir un *frame*). Sea $S$ la duración de una ranura. Suponga que todos los *frames* tienen una longitud constante $L = kRS$, donde $R$ es la tasa de transmisión del canal y $k$ es un entero grande. Suponga que hay $N$ nodos, cada uno con un número infinito de *frames* para enviar. También asumimos que $d_{\text{prop}} < S$, de modo que todos los nodos puedan detectar una colisión antes del final de una ranura de tiempo. El protocolo funciona de la siguiente manera:

- Si, para una ranura dada, ningún nodo tiene posesión del canal, todos los nodos compiten por el canal; en particular, cada nodo transmite en la ranura con probabilidad $p$. Si exactamente un nodo transmite en la ranura, ese nodo toma posesión del canal durante las siguientes $k - 1$ ranuras y transmite su *frame* completo.
- Si algún nodo tiene posesión del canal, todos los demás nodos se abstienen de transmitir hasta que el nodo que posee el canal haya terminado de transmitir su *frame*. Una vez que este nodo ha transmitido su *frame*, todos los nodos vuelven a competir por el canal.

Observe que el canal alterna entre dos estados: el estado productivo, que dura exactamente $k$ ranuras, y el estado improductivo, que dura un número aleatorio de ranuras. Claramente, la eficiencia del canal es la razón $k/(k + x)$, donde $x$ es el número esperado de ranuras improductivas consecutivas.

- **a.** Para $N$ y $p$ fijos, determine la eficiencia de este protocolo.
- **b.** Para un $N$ fijo, determine el valor de $p$ que maximiza la eficiencia.
- **c.** Utilizando el valor de $p$ (que es función de $N$) encontrado en (b), determine la eficiencia cuando $N$ tiende a infinito.
- **d.** Demuestre que esta eficiencia tiende a 1 a medida que la longitud del *frame* se hace grande.

**P21.** Considere la Figura 6.33 del problema P14. Proporcione direcciones MAC y direcciones IP para las interfaces del *host* A, ambos *routers* y el *host* F. Suponga que el *host* A envía un datagrama al *host* F. Indique las direcciones MAC de origen y de destino en el *frame* que encapsula este datagrama IP a medida que el *frame* se transmite *(i)* desde A hasta el *router* izquierdo, *(ii)* desde el *router* izquierdo hasta el *router* derecho y *(iii)* desde el *router* derecho hasta F. Indique también las direcciones IP de origen y de destino en el datagrama IP encapsulado dentro del *frame* en cada uno de estos instantes.

**P22.** Suponga ahora que el *router* más a la izquierda de la Figura 6.33 se reemplaza por un *switch*. Los *hosts* A, B, C y D y el *router* derecho están todos conectados en estrella a este *switch*. Indique las direcciones MAC de origen y de destino en el *frame* que encapsula este datagrama IP a medida que el *frame* se transmite *(i)* desde A hasta el *switch*, *(ii)* desde el *switch* hasta el *router* derecho y *(iii)* desde el *router* derecho hasta F. Indique también las direcciones IP de origen y de destino en el datagrama IP encapsulado dentro del *frame* en cada uno de estos instantes.

**P23.** Considere la Figura 6.15. Suponga que todos los enlaces son de 1 Gbps. ¿Cuál es el *throughput* agregado total máximo que puede alcanzarse entre los 9 *hosts* y los 2 servidores de esta red? Puede asumir que cualquier *host* o servidor puede enviar datos a cualquier otro *host* o servidor. ¿Por qué?

**P24.** Suponga que los tres *switches* departamentales de la Figura 6.15 se reemplazan por *hubs*. Todos los enlaces son de 1 Gbps. Responda ahora las preguntas planteadas en el problema P23.

**P25.** Suponga que *todos* los *switches* de la Figura 6.15 se reemplazan por *hubs*. Todos los enlaces son de 1 Gbps. Responda ahora las preguntas planteadas en el problema P23.

**P26.** Consideremos el funcionamiento de un *switch* con autoaprendizaje (*learning switch*) en el contexto de una red en la que 6 nodos etiquetados de la A a la F están conectados en estrella a un *switch* Ethernet. Suponga que *(i)* B envía un *frame* a E, *(ii)* E responde con un *frame* a B, *(iii)* A envía un *frame* a B y *(iv)* B responde con un *frame* a A. La tabla del *switch* está inicialmente vacía. Muestre el estado de la tabla del *switch* antes y después de cada uno de estos eventos. Para cada uno de estos eventos, identifique el enlace o los enlaces por los que se reenviará el *frame* transmitido y justifique brevemente sus respuestas.

**P27.** En este problema exploramos el uso de paquetes pequeños para aplicaciones de Voz sobre IP (*Voice-over-IP*). Uno de los inconvenientes de un tamaño de paquete pequeño es que los bytes de *overhead* consumen una gran fracción del ancho de banda del enlace. Para ello, suponga que el paquete consta de $P$ bytes y 5 bytes de cabecera.

- **a.** Considere el envío directo de una fuente de voz codificada digitalmente. Suponga que la fuente se codifica a una tasa constante de 128 kbps. Asuma que cada paquete se llena por completo antes de que la fuente lo envíe a la red. El tiempo necesario para llenar un paquete es el **retardo de paquetización** (*packetization delay*). En función de $L$, determine el retardo de paquetización en milisegundos.
- **b.** Los retardos de paquetización superiores a 20 ms pueden provocar un eco perceptible y desagradable. Determine el retardo de paquetización para $L = 1\,500$ bytes (que corresponde aproximadamente a un paquete Ethernet de tamaño máximo) y para $L = 50$ (que corresponde a un paquete ATM).
- **c.** Calcule el retardo de almacenamiento y reenvío (*store-and-forward delay*) en un único *switch* para una tasa de enlace de $R = 622$ Mbps con $L = 1\,500$ bytes y con $L = 50$ bytes.
- **d.** Comente las ventajas de utilizar un tamaño de paquete pequeño.

**P28.** Considere la VLAN de un solo *switch* en la Figura 6.25 y asuma que un *router* externo está conectado al puerto 1 del *switch*. Asigne direcciones IP a los *hosts* de EE y CS y a la interfaz del *router*. Trace los pasos seguidos tanto en la capa de red como en la capa de enlace para transferir un datagrama IP desde un *host* de EE hasta un *host* de CS (*Pista*: relea el análisis de la Figura 6.19 en el texto).

**P29.** Considere la red MPLS mostrada en la Figura 6.29 y suponga que los *routers* R5 y R6 ahora tienen MPLS habilitado. Suponga que deseamos realizar ingeniería de tráfico (*traffic engineering*) de modo que los paquetes provenientes de R6 destinados a A se conmuten hacia A a través de `R6-R4-R3-R1`, y los paquetes provenientes de R5 destinados a A se conmuten a través de `R5-R4-R2-R1`. Muestre las tablas MPLS en R5 y R6, así como la tabla modificada en R4, que harían esto posible.

**P30.** Considere de nuevo el mismo escenario que en el problema anterior, pero suponga que los paquetes provenientes de R6 destinados a D se conmutan a través de `R6-R4-R3`, mientras que los paquetes provenientes de R5 destinados a D se conmutan a través de `R4-R2-R1-R3`. Muestre las tablas MPLS en todos los *routers* que harían esto posible.

**P31.** En este problema integrará gran parte de lo que ha aprendido sobre los protocolos de Internet. Suponga que entra en una habitación, se conecta a Ethernet y desea descargar una página web. ¿Cuáles son todos los pasos de protocolo que tienen lugar desde que enciende su PC hasta que obtiene la página web? Asuma que no hay nada en las cachés de DNS ni del navegador cuando enciende su PC. (*Pista*: los pasos incluyen el uso de los protocolos Ethernet, DHCP, ARP, DNS, TCP y HTTP). Indique explícitamente en sus pasos cómo obtiene las direcciones IP y MAC de un *router* de puerta de enlace (*gateway router*).

**P32.** Considere la red de *data center* con topología jerárquica de la Figura 6.30. Suponga ahora que hay 80 pares de flujos, con diez flujos entre el primer y el noveno *rack*, diez flujos entre el segundo y el décimo *rack*, y así sucesivamente. Suponga además que todos los enlaces de la red son de 10 Gbps, excepto los enlaces entre los *hosts* y los *switches* ToR, que son de 1 Gbps.

- **a.** Cada flujo tiene la misma tasa de datos; determine la tasa máxima de un flujo.
- **b.** Para el mismo patrón de tráfico, determine la tasa máxima de un flujo en la topología altamente interconectada de la Figura 6.31.
- **c.** Suponga ahora que existe un patrón de tráfico similar, pero con 20 *hosts* en cada *rack* y 160 pares de flujos. Determine las tasas máximas de flujo para ambas topologías.

**P33.** Considere la red jerárquica de la Figura 6.30 y suponga que el *data center* debe dar soporte al correo electrónico y a la distribución de vídeo, entre otras aplicaciones. Suponga que se reservan cuatro *racks* de servidores para el correo electrónico y cuatro *racks* para el vídeo. Para cada una de las aplicaciones, los cuatro *racks* deben situarse bajo un único *switch* de nivel 2 (*tier-2 switch*), ya que los enlaces entre el nivel 2 y el nivel 1 (*tier-2* a *tier-1*) no disponen de suficiente ancho de banda para soportar el tráfico intra-aplicación. Para la aplicación de correo electrónico, suponga que durante el 99,9 % del tiempo solo se utilizan tres *racks*, y que la aplicación de vídeo presenta patrones de uso idénticos.

- **a.** ¿Durante qué fracción del tiempo necesita la aplicación de correo electrónico utilizar un cuarto *rack*? ¿Y en el caso de la aplicación de vídeo?
- **b.** Suponiendo que el uso del correo electrónico y el uso del vídeo son independientes, ¿durante qué fracción del tiempo (o, de manera equivalente, cuál es la probabilidad de que) ambas aplicaciones necesitan su cuarto *rack*?
- **c.** Suponga que es aceptable que una aplicación experimente escasez de servidores durante el 0,001 % del tiempo o menos (provocando periodos poco frecuentes de degradación del rendimiento para los usuarios). Analice cómo se puede utilizar la topología de la Figura 6.31 de modo que solo se asignen siete *racks* en conjunto a las dos aplicaciones (asumiendo que la topología puede soportar todo el tráfico).

---

[← 6.8 Resumen](08%20-%206.8%20-%20Resumen.md) | [Índice Cap. 6](00%20-%20Cap%C3%ADtulo%206%20-%20Capa%20de%20enlace%20y%20redes%20LAN.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Laboratorios y entrevista →](10%20-%20Laboratorios%20y%20entrevista.md)
