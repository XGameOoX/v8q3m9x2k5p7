---
title: "Problemas y preguntas de repaso"
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 1
section: "1.9"
tags:
  - redes
  - kurose-ross
  - capitulo-1
---

# Problemas y preguntas de repaso

[← 1.8 Resumen](08%20-%201.8%20-%20Resumen.md) | [Índice Cap. 1](00%20-%20Cap%C3%ADtulo%201%20-%20Redes%20de%20computadoras%20e%20Internet.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Laboratorios y entrevista →](10%20-%20Laboratorios%20y%20entrevista.md)

## Preguntas de repaso del capítulo 1

### Sección 1.1

**R1.** ¿Cuál es la diferencia entre un *host* y un sistema terminal (*end system*)? Enumere varios tipos distintos de sistemas terminales. ¿Es un servidor web un sistema terminal?

**R2.** La palabra *protocolo* se utiliza con frecuencia para describir relaciones diplomáticas. ¿Cómo describe Wikipedia el protocolo diplomático?

**R3.** ¿Por qué son importantes los estándares para los protocolos?

### Sección 1.2

**R4.** Enumere cuatro tecnologías de acceso. Clasifique cada una como acceso residencial, acceso empresarial o acceso inalámbrico de área extensa.

**R5.** ¿La tasa de transmisión de HFC es dedicada o compartida entre usuarios? ¿Son posibles las colisiones en un canal HFC descendente (*downstream*)? ¿Por qué sí o por qué no?

**R6.** Enumere las tecnologías de acceso residencial disponibles en su ciudad. Para cada tipo de acceso, indique la tasa descendente anunciada, la tasa ascendente anunciada y el precio mensual.

**R7.** ¿Cuál es la tasa de transmisión de las LAN Ethernet?

**R8.** ¿Cuáles son algunos de los medios físicos sobre los que puede operar Ethernet?

**R9.** HFC, DSL y FTTH se utilizan para acceso residencial. Para cada una de estas tecnologías de acceso, proporcione un rango de tasas de transmisión y comente si la tasa de transmisión es compartida o dedicada.

**R10.** Describa las tecnologías inalámbricas de acceso a Internet más populares en la actualidad. Compárelas y contrástelas.

### Sección 1.3

**R11.** Suponga que existe exactamente un conmutador de paquetes (*packet switch*) entre un *host* emisor y un *host* receptor. Las tasas de transmisión entre el *host* emisor y el conmutador, y entre el conmutador y el *host* receptor, son $R_1$ y $R_2$, respectivamente. Suponiendo que el conmutador utiliza conmutación de paquetes de almacenamiento y reenvío (*store-and-forward*), ¿cuál es el retardo total de extremo a extremo para enviar un paquete de longitud $L$? (Ignore el retardo de cola, el retardo de propagación y el retardo de procesamiento).

**R12.** ¿Qué ventaja ofrece una red de conmutación de circuitos (*circuit switching*) frente a una red de conmutación de paquetes (*packet switching*)? ¿Qué ventajas ofrece TDM frente a FDM en una red de conmutación de circuitos?

**R13.** Suponga que varios usuarios comparten un enlace de $2\text{ Mbps}$. Suponga también que cada usuario transmite de forma continua a $1\text{ Mbps}$ cuando está transmitiendo, pero que cada usuario transmite solo el $20\%$ del tiempo. (Véase el análisis de multiplexación estadística en la sección 1.3).

- **a.** Cuando se utiliza conmutación de circuitos, ¿cuántos usuarios pueden ser soportados?
- **b.** Para el resto de este problema, suponga que se utiliza conmutación de paquetes. ¿Por qué prácticamente no habrá retardo de cola antes del enlace si dos o menos usuarios transmiten al mismo tiempo? ¿Por qué habrá retardo de cola si tres usuarios transmiten al mismo tiempo?
- **c.** Calcule la probabilidad de que un usuario dado esté transmitiendo.
- **d.** Suponga ahora que hay tres usuarios. Calcule la probabilidad de que, en cualquier instante dado, los tres usuarios estén transmitiendo simultáneamente. Determine la fracción de tiempo durante la cual crece la cola.

**R14.** ¿Por qué dos ISP en el mismo nivel de la jerarquía suelen establecer acuerdos de *peering* entre sí? ¿Cómo obtiene ingresos un IXP?

**R15.** Algunos proveedores de contenido han creado sus propias redes. Describa la red de Google. ¿Qué motiva a los proveedores de contenido a crear estas redes?

### Sección 1.4

**R16.** Considere el envío de un paquete desde un *host* origen hasta un *host* destino a través de una ruta fija. Enumere las componentes del retardo de extremo a extremo. ¿Cuáles de estos retardos son constantes y cuáles son variables?

**R17.** Visite la animación interactiva *Transmission Versus Propagation Delay* en el sitio web complementario del libro. Entre las tasas, retardos de propagación y tamaños de paquete disponibles, encuentre una combinación para la cual el emisor termine de transmitir antes de que el primer bit del paquete llegue al receptor. Encuentre otra combinación para la cual el primer bit del paquete llegue al receptor antes de que el emisor termine de transmitir.

**R18.** ¿Cuánto tiempo tarda un paquete de longitud $1000\text{ bytes}$ en propagarse a través de un enlace de distancia $2500\text{ km}$, velocidad de propagación $2.5 \times 10^8\text{ m/s}$ y tasa de transmisión de $2\text{ Mbps}$? De manera más general, ¿cuánto tiempo tarda un paquete de longitud $L$ en propagarse por un enlace de distancia $d$, velocidad de propagación $s$ y tasa de transmisión $R\text{ bps}$? ¿Depende este retardo de la longitud del paquete? ¿Depende este retardo de la tasa de transmisión?

**R19.** Suponga que el *host* A desea enviar un archivo grande al *host* B. La ruta del *host* A al *host* B tiene tres enlaces, con tasas $R_1 = 500\text{ kbps}$, $R_2 = 2\text{ Mbps}$ y $R_3 = 1\text{ Mbps}$.

- **a.** Suponiendo que no hay otro tráfico en la red, ¿cuál es el *throughput* para la transferencia del archivo?
- **b.** Suponga que el archivo tiene 4 millones de bytes. Dividiendo el tamaño del archivo entre el *throughput*, ¿cuánto tiempo aproximado tardará en transferirse el archivo al *host* B?
- **c.** Repita los apartados (a) y (b), pero ahora con $R_2$ reducido a $100\text{ kbps}$.

**R20.** Suponga que el sistema terminal A desea enviar un archivo grande al sistema terminal B. A muy alto nivel, describa cómo crea paquetes el sistema terminal A a partir del archivo. Cuando uno de estos paquetes llega a un *router*, ¿qué información del paquete utiliza el *router* para determinar el enlace por el que debe reenviarlo? ¿Por qué la conmutación de paquetes en Internet es análoga a conducir de una ciudad a otra preguntando indicaciones por el camino?

**R21.** Visite la animación interactiva *Queuing and Loss* en el sitio web complementario del libro. ¿Cuáles son la tasa máxima de emisión y la tasa mínima de transmisión? Con esas tasas, ¿cuál es la intensidad de tráfico? Ejecute la animación interactiva con esas tasas y determine cuánto tiempo tarda en producirse la pérdida de paquetes. Luego repita el experimento una segunda vez y determine nuevamente cuánto tiempo tarda en producirse la pérdida de paquetes. ¿Son distintos los valores? ¿Por qué sí o por qué no?

### Sección 1.5

**R22.** Enumere cinco tareas que puede realizar una capa. ¿Es posible que una (o más) de estas tareas sea realizada por dos (o más) capas?

**R23.** ¿Cuáles son las cinco capas de la pila de protocolos de Internet? ¿Cuáles son las responsabilidades principales de cada una de estas capas?

**R24.** ¿Qué es un mensaje de la capa de aplicación? ¿Un segmento de la capa de transporte? ¿Un datagrama de la capa de red? ¿Una trama (*frame*) de la capa de enlace?

**R25.** ¿Qué capas de la pila de protocolos de Internet procesa un *router*? ¿Qué capas procesa un *switch* de la capa de enlace? ¿Qué capas procesa un *host*?

### Sección 1.6

**R26.** ¿Qué es el *malware* autorreplicante?

**R27.** Describa cómo se puede crear una *botnet* y cómo se puede utilizar para un ataque DDoS.

**R28.** Suponga que Alice y Bob se envían paquetes entre sí a través de una red de computadoras. Suponga que Trudy se posiciona en la red de modo que puede capturar todos los paquetes enviados por Alice y enviar lo que desee a Bob; también puede capturar todos los paquetes enviados por Bob y enviar lo que desee a Alice. Enumere algunas de las acciones maliciosas que Trudy puede realizar desde esta posición.

## Problemas

**P1.** Diseñe y describa un protocolo de nivel de aplicación para utilizarse entre un cajero automático y la computadora centralizada de un banco. Su protocolo debe permitir verificar la tarjeta y la contraseña de un usuario, consultar el saldo de la cuenta (que se mantiene en la computadora centralizada) y realizar un retiro de la cuenta (es decir, entregar dinero al usuario). Las entidades de su protocolo deben poder manejar el caso, demasiado frecuente, en que no haya suficiente dinero en la cuenta para cubrir el retiro. Especifique su protocolo enumerando los mensajes intercambiados y la acción realizada por el cajero automático o por la computadora centralizada del banco al transmitir y recibir cada mensaje. Esboce el funcionamiento de su protocolo para el caso de un retiro simple sin errores, usando un diagrama similar al de la figura 1.2. Indique explícitamente las suposiciones que hace su protocolo sobre el servicio de transporte de extremo a extremo subyacente.

**P2.** La ecuación 1.1 ofrece una fórmula para el retardo de extremo a extremo al enviar un paquete de longitud $L$ a través de $N$ enlaces con tasa de transmisión $R$. Generalice esta fórmula para enviar $P$ paquetes de este tipo de forma consecutiva (*back-to-back*) a través de los $N$ enlaces.

**P3.** Considere una aplicación que transmite datos a una tasa constante (por ejemplo, el emisor genera una unidad de datos de $N$ bits cada $k$ unidades de tiempo, donde $k$ es pequeño y fijo). Además, cuando una aplicación de este tipo inicia, continúa ejecutándose durante un período relativamente largo. Responda las siguientes preguntas justificando brevemente su respuesta:

- **a.** ¿Sería más apropiada una red de conmutación de paquetes o una red de conmutación de circuitos para esta aplicación? ¿Por qué?
- **b.** Suponga que se utiliza una red de conmutación de paquetes y que el único tráfico en esta red proviene de aplicaciones como la descrita anteriormente. Además, suponga que la suma de las tasas de datos de las aplicaciones es menor que la capacidad de cada uno de los enlaces. ¿Se necesita alguna forma de control de congestión? ¿Por qué?

**P4.** Considere la red de conmutación de circuitos de la figura 1.13. Recuerde que hay cuatro circuitos en cada enlace. Etiquete los cuatro conmutadores como A, B, C y D, en el sentido de las agujas del reloj.

- **a.** ¿Cuál es el número máximo de conexiones simultáneas que pueden estar en curso en un instante dado en esta red?
- **b.** Suponga que todas las conexiones se establecen entre los conmutadores A y C. ¿Cuál es el número máximo de conexiones simultáneas que pueden estar en curso?
- **c.** Suponga que deseamos establecer cuatro conexiones entre los conmutadores A y C, y otras cuatro conexiones entre los conmutadores B y D. ¿Podemos enrutar estas llamadas a través de los cuatro enlaces para dar cabida a las ocho conexiones?

**P5.** Revise la analogía de la caravana de automóviles de la sección 1.4. Suponga una velocidad de propagación de $100\text{ km/h}$.

- **a.** Suponga que la caravana recorre $175\text{ km}$, comenzando frente a una caseta de peaje, pasando por una segunda caseta de peaje y terminando justo después de una tercera caseta de peaje. ¿Cuál es el retardo de extremo a extremo?
- **b.** Repita el apartado (a), suponiendo ahora que hay ocho automóviles en la caravana en lugar de diez.

**P6.** Este problema elemental comienza a explorar el retardo de propagación y el retardo de transmisión, dos conceptos centrales en las redes de datos. Considere dos *hosts*, A y B, conectados por un único enlace de tasa $R\text{ bps}$. Suponga que los dos *hosts* están separados por $m$ metros y que la velocidad de propagación a lo largo del enlace es $s\text{ m/s}$. El *host* A debe enviar un paquete de tamaño $L$ bits al *host* B.

- **a.** Exprese el retardo de propagación, $d_{\text{prop}}$, en términos de $m$ y $s$.
- **b.** Determine el tiempo de transmisión del paquete, $d_{\text{trans}}$, en términos de $L$ y $R$.
- **c.** Ignorando los retardos de procesamiento y de cola, obtenga una expresión para el retardo de extremo a extremo.
- **d.** Suponga que el *host* A comienza a transmitir el paquete en el instante $t = 0$. En el instante $t = d_{\text{trans}}$, ¿dónde se encuentra el último bit del paquete?
- **e.** Suponga que $d_{\text{prop}}$ es mayor que $d_{\text{trans}}$. En el instante $t = d_{\text{trans}}$, ¿dónde se encuentra el primer bit del paquete?
- **f.** Suponga que $d_{\text{prop}}$ es menor que $d_{\text{trans}}$. En el instante $t = d_{\text{trans}}$, ¿dónde se encuentra el primer bit del paquete?
- **g.** Suponga que $s = 2.5 \times 10^8\text{ m/s}$, $L = 1500\text{ bytes}$ y $R = 10\text{ Mbps}$. Encuentre la distancia $m$ tal que $d_{\text{prop}}$ sea igual a $d_{\text{trans}}$.

> [!info] VideoNote
> Exploración del retardo de propagación y del retardo de transmisión.

**P7.** En este problema consideramos el envío de voz en tiempo real desde el *host* A hasta el *host* B sobre una red de conmutación de paquetes (VoIP). El *host* A convierte la voz analógica sobre la marcha en un flujo digital de bits a $64\text{ kbps}$. A continuación, el *host* A agrupa los bits en paquetes de $56\text{ bytes}$. Existe un único enlace entre los *hosts* A y B; su tasa de transmisión es de $10\text{ Mbps}$ y su retardo de propagación es de $10\text{ ms}$. Tan pronto como el *host* A reúne un paquete, lo envía al *host* B. Tan pronto como el *host* B recibe un paquete completo, convierte los bits del paquete en una señal analógica. ¿Cuánto tiempo transcurre desde el momento en que se crea un bit (a partir de la señal analógica original en el *host* A) hasta que ese bit es decodificado (como parte de la señal analógica en el *host* B)?

**P8.** Suponga que varios usuarios comparten un enlace de $10\text{ Mbps}$. Suponga también que cada usuario requiere $200\text{ kbps}$ cuando transmite, pero que cada usuario transmite solo el $10\%$ del tiempo. (Véase el análisis de conmutación de paquetes frente a conmutación de circuitos en la sección 1.3).

- **a.** Cuando se utiliza conmutación de circuitos, ¿cuántos usuarios pueden ser soportados?
- **b.** Para el resto de este problema, suponga que se utiliza conmutación de paquetes. Calcule la probabilidad de que un usuario dado esté transmitiendo.
- **c.** Suponga que hay $120$ usuarios. Calcule la probabilidad de que, en cualquier instante dado, exactamente $n$ usuarios estén transmitiendo simultáneamente. (*Pista*: utilice la distribución binomial).
- **d.** Calcule la probabilidad de que haya $51$ o más usuarios transmitiendo simultáneamente.

**P9.** Considere el análisis de la sección 1.3 sobre conmutación de paquetes frente a conmutación de circuitos, donde se ofrece un ejemplo con un enlace de $1\text{ Mbps}$. Los usuarios generan datos a una tasa de $100\text{ kbps}$ cuando están activos, pero solo están activos generando datos con probabilidad $p = 0.1$. Suponga que el enlace de $1\text{ Mbps}$ se reemplaza por un enlace de $1\text{ Gbps}$.

- **a.** ¿Cuál es $N$, el número máximo de usuarios que pueden ser soportados simultáneamente bajo conmutación de circuitos?
- **b.** Considere ahora la conmutación de paquetes y una población de $M$ usuarios. Proporcione una fórmula (en términos de $p$, $M$ y $N$) para la probabilidad de que más de $N$ usuarios estén enviando datos.

**P10.** Considere un paquete de longitud $L$ que parte del sistema terminal A y viaja a través de tres enlaces hasta un sistema terminal destino. Estos tres enlaces están conectados mediante dos conmutadores de paquetes. Sean $d_i$, $s_i$ y $R_i$ la longitud, la velocidad de propagación y la tasa de transmisión del enlace $i$, para $i = 1, 2, 3$. Cada conmutador de paquetes introduce un retardo de procesamiento $d_{\text{proc}}$ a cada paquete. Suponiendo que no hay retardos de cola, ¿cuál es el retardo total de extremo a extremo para el paquete en términos de $d_i$, $s_i$, $R_i$ ($i = 1, 2, 3$), $d_{\text{proc}}$ y $L$? Suponga ahora que el paquete tiene $1500\text{ bytes}$, la velocidad de propagación en los tres enlaces es de $2.5 \times 10^8\text{ m/s}$, la tasa de transmisión de los tres enlaces es de $2.5\text{ Mbps}$, el retardo de procesamiento de cada conmutador de paquetes es de $3\text{ ms}$, la longitud del primer enlace es de $5000\text{ km}$, la del segundo enlace es de $4000\text{ km}$ y la del último enlace es de $1000\text{ km}$. Para estos valores, ¿cuál es el retardo de extremo a extremo?

**P11.** En el problema anterior, suponga que $R_1 = R_2 = R_3 = R$ y $d_{\text{proc}} = 0$. Suponga además que el conmutador de paquetes no aplica almacenamiento y reenvío (*store-and-forward*), sino que transmite inmediatamente cada bit que recibe sin esperar a que llegue el paquete completo. ¿Cuál es el retardo de extremo a extremo?

**P12.** Un conmutador de paquetes recibe un paquete y determina el enlace de salida por el cual debe reenviarlo. Cuando el paquete llega, otro paquete se encuentra a mitad de su transmisión por dicho enlace de salida y otros cuatro paquetes están esperando a ser transmitidos. Los paquetes se transmiten por orden de llegada. Suponga que todos los paquetes tienen $1500\text{ bytes}$ y la tasa del enlace es de $2.5\text{ Mbps}$. ¿Cuál es el retardo de cola para este paquete? De manera más general, ¿cuál es el retardo de cola cuando todos los paquetes tienen longitud $L$, la tasa de transmisión es $R$, ya se han transmitido $x$ bits del paquete actualmente en transmisión y hay $n$ paquetes esperando en la cola?

**P13.**

- **a.** Suponga que $N$ paquetes llegan simultáneamente a un enlace en el que no hay ningún paquete transmitiéndose ni en cola. Cada paquete tiene longitud $L$ y el enlace tiene tasa de transmisión $R$. ¿Cuál es el retardo de cola promedio para los $N$ paquetes?
- **b.** Suponga ahora que llegan $N$ paquetes de este tipo al enlace cada $LN/R$ segundos. ¿Cuál es el retardo de cola promedio de un paquete?

**P14.** Considere el retardo de cola en el *buffer* de un *router*. Sea $I$ la intensidad de tráfico, es decir, $I = La/R$. Suponga que el retardo de cola toma la forma $\frac{IL}{R(1 - I)}$ para $I < 1$.

- **a.** Proporcione una fórmula para el retardo total, es decir, el retardo de cola más el retardo de transmisión.
- **b.** Grafique el retardo total en función de $L/R$.

**P15.** Sea $a$ la tasa de llegada de paquetes a un enlace en paquetes/s, y sea $\mu$ la tasa de transmisión del enlace en paquetes/s. Con base en la fórmula para el retardo total (es decir, el retardo de cola más el retardo de transmisión) obtenida en el problema anterior, derive una fórmula para el retardo total en términos de $a$ y $\mu$.

**P16.** Considere el *buffer* de un *router* que precede a un enlace de salida. En este problema utilizará la fórmula de Little, una célebre relación de la teoría de colas. Sea $N$ el número promedio de paquetes en el *buffer* más el paquete que se está transmitiendo. Sea $a$ la tasa de llegada de paquetes al enlace. Sea $d$ el retardo total promedio (es decir, el retardo de cola más el retardo de transmisión) experimentado por un paquete. La fórmula de Little es:

$$N = a \times d$$

Suponga que, en promedio, el *buffer* contiene $100$ paquetes y el retardo de cola promedio de un paquete es de $20\text{ ms}$. La tasa de transmisión del enlace es de $100\text{ paquetes/s}$. Utilizando la fórmula de Little, ¿cuál es la tasa promedio de llegada de paquetes, suponiendo que no hay pérdida de paquetes?

**P17.**

- **a.** Generalice la ecuación 1.2 de la sección 1.4.3 para tasas de procesamiento, tasas de transmisión y retardos de propagación heterogéneos.
- **b.** Repita el apartado (a), suponiendo ahora además que existe un retardo de cola promedio de $d_{\text{queue}}$ en cada nodo.

**P18.** Ejecute un `traceroute` entre un origen y un destino situados en el mismo continente a tres horas distintas del día.

- **a.** Calcule la media y la desviación estándar de los retardos de ida y vuelta (*round-trip delays*) en cada una de las tres horas.
- **b.** Determine el número de *routers* en la ruta en cada una de las tres horas. ¿Cambiaron las rutas en alguna de las horas?
- **c.** Intente identificar el número de redes ISP que atraviesan los paquetes de `traceroute` desde el origen hasta el destino. Los *routers* con nombres similares o direcciones IP similares deben considerarse parte del mismo ISP. En sus experimentos, ¿los mayores retardos ocurren en las interfaces de *peering* entre ISP adyacentes?
- **d.** Repita lo anterior para un origen y un destino ubicados en continentes distintos. Compare los resultados intracontinentales con los intercontinentales.

> [!info] VideoNote
> Uso de Traceroute para descubrir rutas de red y medir el retardo de red.

**P19.** La ley de Metcalfe establece que el valor de una red de computadoras es proporcional al cuadrado del número de usuarios conectados al sistema. Sea $n$ el número de usuarios en una red de computadoras. Suponiendo que cada usuario envía un mensaje a cada uno de los demás usuarios, ¿cuántos mensajes se enviarán? ¿Respalda su respuesta la ley de Metcalfe?

**P20.** Considere el ejemplo de *throughput* correspondiente a la figura 1.20(b). Suponga ahora que hay $M$ pares cliente-servidor en lugar de $10$. Denote por $R_s$, $R_c$ y $R$ las tasas de los enlaces de los servidores, los enlaces de los clientes y el enlace de la red, respectivamente. Suponga que todos los demás enlaces tienen capacidad abundante y que no hay otro tráfico en la red aparte del generado por los $M$ pares cliente-servidor. Derive una expresión general para el *throughput* en términos de $R_s$, $R_c$, $R$ y $M$.

**P21.** Considere la figura 1.19(b). Suponga ahora que existen $M$ rutas entre el servidor y el cliente, y que ningún par de rutas comparte ningún enlace. La ruta $k$ ($k = 1, \dots, M$) consta de $N$ enlaces con tasas de transmisión $R_1^k, R_2^k, \dots, R_N^k$. Si el servidor solo puede usar una ruta para enviar datos al cliente, ¿cuál es el *throughput* máximo que puede alcanzar el servidor? Si el servidor puede usar las $M$ rutas para enviar datos, ¿cuál es el *throughput* máximo que puede alcanzar?

**P22.** Considere la figura 1.19(b). Suponga que cada enlace entre el servidor y el cliente tiene una probabilidad de pérdida de paquetes $p$, y que las probabilidades de pérdida de paquetes de estos enlaces son independientes. ¿Cuál es la probabilidad de que un paquete (enviado por el servidor) sea recibido con éxito por el receptor? Si un paquete se pierde en la ruta del servidor al cliente, el servidor retransmitirá el paquete. En promedio, ¿cuántas veces tendrá que retransmitir el servidor el paquete para que el cliente lo reciba con éxito?

**P23.** Considere la figura 1.19(a). Suponga que sabemos que el enlace cuello de botella a lo largo de la ruta del servidor al cliente es el primer enlace con tasa $R_s\text{ bits/s}$. Suponga que enviamos un par de paquetes de forma consecutiva (*back-to-back*) del servidor al cliente, y que no hay otro tráfico en esta ruta. Suponga que cada paquete tiene tamaño $L$ bits y que ambos enlaces tienen el mismo retardo de propagación $d_{\text{prop}}$.

- **a.** ¿Cuál es el tiempo entre llegadas de paquetes (*inter-arrival time*) en el destino? Es decir, ¿cuánto tiempo transcurre desde que llega el último bit del primer paquete hasta que llega el último bit del segundo paquete?
- **b.** Suponga ahora que el segundo enlace es el enlace cuello de botella (es decir, $R_c < R_s$). ¿Es posible que el segundo paquete haga cola en la cola de entrada del segundo enlace? Explique. Suponga ahora que el servidor envía el segundo paquete $T$ segundos después de enviar el primer paquete. ¿Qué tan grande debe ser $T$ para garantizar que no haya cola antes del segundo enlace? Explique.

**P24.** Suponga que desea entregar urgentemente $50\text{ terabytes}$ de datos desde Boston hasta Los Ángeles. Dispone de un enlace dedicado de $100\text{ Mbps}$ para la transferencia de datos. ¿Preferiría transmitir los datos a través de este enlace o utilizar el servicio de entrega nocturna de FedEx? Explique.

**P25.** Suponga que dos *hosts*, A y B, están separados por $20\,000\text{ km}$ y están conectados mediante un enlace directo de tasa $R = 5\text{ Mbps}$. Suponga que la velocidad de propagación sobre el enlace es de $2.5 \times 10^8\text{ m/s}$.

- **a.** Calcule el producto ancho de banda-retardo (*bandwidth-delay product*), $R \times d_{\text{prop}}$.
- **b.** Considere el envío de un archivo de $800\,000\text{ bits}$ del *host* A al *host* B. Suponga que el archivo se envía de forma continua como un único mensaje grande. ¿Cuál es el número máximo de bits que estarán en el enlace en cualquier instante dado?
- **c.** Proporcione una interpretación del producto ancho de banda-retardo.
- **d.** ¿Cuál es la longitud (en metros) de un bit en el enlace? ¿Es más largo que un campo de fútbol?
- **e.** Derive una expresión general para la longitud de un bit en términos de la velocidad de propagación $s$, la tasa de transmisión $R$ y la longitud del enlace $m$.

**P26.** Con referencia al problema P25, suponga que podemos modificar $R$. ¿Para qué valor de $R$ la longitud de un bit es tan larga como la longitud del enlace?

**P27.** Considere el problema P25, pero ahora con un enlace de $R = 500\text{ Mbps}$.

- **a.** Calcule el producto ancho de banda-retardo, $R \times d_{\text{prop}}$.
- **b.** Considere el envío de un archivo de $800\,000\text{ bits}$ del *host* A al *host* B. Suponga que el archivo se envía de forma continua como un único mensaje grande. ¿Cuál es el número máximo de bits que estarán en el enlace en cualquier instante dado?
- **c.** ¿Cuál es la longitud (en metros) de un bit en el enlace?

**P28.** Remítase nuevamente al problema P25.

- **a.** ¿Cuánto tiempo tarda en enviarse el archivo suponiendo que se transmite de forma continua?
- **b.** Suponga ahora que el archivo se divide en $20$ paquetes de $40\,000\text{ bits}$ cada uno. Suponga que el receptor confirma (*acknowledges*) cada paquete y que el tiempo de transmisión de un paquete de confirmación es despreciable. Finalmente, suponga que el emisor no puede enviar un paquete hasta que el anterior haya sido confirmado. ¿Cuánto tiempo tarda en enviarse el archivo?
- **c.** Compare los resultados de los apartados (a) y (b).

**P29.** Suponga que existe un enlace de microondas de $10\text{ Mbps}$ entre un satélite geoestacionario y su estación base en la Tierra. Cada minuto, el satélite toma una fotografía digital y la envía a la estación base. Suponga una velocidad de propagación de $2.4 \times 10^8\text{ m/s}$.

- **a.** ¿Cuál es el retardo de propagación del enlace?
- **b.** ¿Cuál es el producto ancho de banda-retardo, $R \times d_{\text{prop}}$?
- **c.** Sea $x$ el tamaño de la fotografía. ¿Cuál es el valor mínimo de $x$ para que el enlace de microondas esté transmitiendo continuamente?

**P30.** Considere la analogía de los viajes en avión utilizada en nuestro análisis de la arquitectura en capas de la sección 1.5, así como la adición de cabeceras a las unidades de datos de protocolo a medida que descienden por la pila de protocolos. ¿Existe una noción equivalente de información de cabecera que se añade a los pasajeros y al equipaje conforme descienden por la pila de protocolos de la aerolínea?

**P31.** En las redes modernas de conmutación de paquetes, incluida Internet, el *host* origen segmenta los mensajes largos de la capa de aplicación (por ejemplo, una imagen o un archivo de música) en paquetes más pequeños y los envía a la red. El receptor vuelve a ensamblar los paquetes para reconstruir el mensaje original. A este proceso lo denominamos *segmentación de mensajes* (*message segmentation*). La figura 1.27 ilustra el transporte de extremo a extremo de un mensaje con y sin segmentación de mensajes. Considere un mensaje de $10^6\text{ bits}$ de longitud que debe enviarse desde el origen hasta el destino en la figura 1.27. Suponga que cada enlace de la figura es de $5\text{ Mbps}$. Ignore los retardos de propagación, de cola y de procesamiento.

![Figura 1.27. Transporte de mensajes de extremo a extremo: (a) sin segmentación de mensajes; (b) con segmentación de mensajes.](../assets/fig-1-27.png)

- **a.** Considere el envío del mensaje del origen al destino *sin* segmentación de mensajes. ¿Cuánto tiempo tarda en trasladarse el mensaje desde el *host* origen hasta el primer conmutador de paquetes? Teniendo en cuenta que cada conmutador utiliza conmutación de paquetes de almacenamiento y reenvío, ¿cuál es el tiempo total para trasladar el mensaje desde el *host* origen hasta el *host* destino?
- **b.** Suponga ahora que el mensaje se segmenta en $100$ paquetes, cada uno de $10\,000\text{ bits}$ de longitud. ¿Cuánto tiempo tarda en trasladarse el primer paquete desde el *host* origen hasta el primer conmutador? Mientras el primer paquete se envía del primer conmutador al segundo conmutador, el segundo paquete se envía del *host* origen al primer conmutador. ¿En qué instante se habrá recibido completamente el segundo paquete en el primer conmutador?
- **c.** ¿Cuánto tiempo tarda en trasladarse el archivo desde el *host* origen hasta el *host* destino cuando se utiliza segmentación de mensajes? Compare este resultado con su respuesta del apartado (a) y coméntelo.
- **d.** Además de reducir el retardo, ¿qué otras razones existen para utilizar la segmentación de mensajes?
- **e.** Analice las desventajas de la segmentación de mensajes.

**P32.** Experimente con la animación interactiva *Message Segmentation* en el sitio web del libro. ¿Corresponden los retardos de la animación interactiva con los retardos del problema anterior? ¿Cómo afectan los retardos de propagación de los enlaces al retardo total de extremo a extremo para la conmutación de paquetes (con segmentación de mensajes) y para la conmutación de mensajes?

**P33.** Considere el envío de un archivo grande de $F$ bits desde el *host* A hasta el *host* B. Hay tres enlaces (y dos conmutadores) entre A y B, y los enlaces no están congestionados (es decir, no hay retardos de cola). El *host* A divide el archivo en segmentos de $S$ bits cada uno y añade $80$ bits de cabecera a cada segmento, formando paquetes de $L = 80 + S$ bits. Cada enlace tiene una tasa de transmisión de $R\text{ bps}$. Encuentre el valor de $S$ que minimiza el retardo de trasladar el archivo desde el *host* A hasta el *host* B. Desprecie el retardo de propagación.

**P34.** Skype ofrece un servicio que permite realizar una llamada telefónica desde una PC a un teléfono convencional. Esto significa que la llamada de voz debe atravesar tanto Internet como una red telefónica. Analice cómo podría llevarse a cabo este proceso.

---

[← 1.8 Resumen](08%20-%201.8%20-%20Resumen.md) | [Índice Cap. 1](00%20-%20Cap%C3%ADtulo%201%20-%20Redes%20de%20computadoras%20e%20Internet.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Laboratorios y entrevista →](10%20-%20Laboratorios%20y%20entrevista.md)
