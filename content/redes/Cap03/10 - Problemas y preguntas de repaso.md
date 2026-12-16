---
title: "Problemas y preguntas de repaso"
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 3
section: "3.10"
tags:
  - redes
  - kurose-ross
  - capitulo-3
---

# Problemas y preguntas de repaso

[← 3.9 Resumen](09%20-%203.9%20-%20Resumen.md) | [Índice Cap. 3](00%20-%20Cap%C3%ADtulo%203%20-%20Capa%20de%20transporte.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Laboratorios y entrevista →](11%20-%20Laboratorios%20y%20entrevista.md)

## Preguntas de repaso del Capítulo 3

### Secciones 3.1–3.3

**R1.** Suponga que la capa de red proporciona el siguiente servicio. La capa de red en el *host* de origen acepta de la capa de transporte un segmento de tamaño máximo de 1,200 bytes y la dirección del *host* de destino. Luego, la capa de red garantiza la entrega del segmento a la capa de transporte en el *host* de destino. Suponga que muchos procesos de aplicación de red pueden estar ejecutándose en el *host* de destino.

- **a.** Diseñe el protocolo de capa de transporte más sencillo posible que haga llegar los datos de aplicación al proceso deseado en el *host* de destino. Asuma que el sistema operativo del *host* de destino ha asignado un número de puerto de 4 bytes a cada proceso de aplicación en ejecución.
- **b.** Modifique este protocolo para que proporcione una «dirección de retorno» al proceso de destino.
- **c.** En sus protocolos, ¿la capa de transporte «tiene que hacer algo» en el núcleo de la red de computadoras?

**R2.** Considere un planeta donde todas las personas pertenecen a una familia de seis integrantes, cada familia vive en su propia casa, cada casa tiene una dirección única y cada persona de una casa dada tiene un nombre único. Suponga que este planeta cuenta con un servicio postal que entrega cartas desde la casa de origen hasta la casa de destino. El servicio postal exige que (1) la carta esté dentro de un sobre y que (2) la dirección de la casa de destino (y nada más) esté claramente escrita en el sobre. Suponga que cada familia tiene un miembro delegado que recoge y distribuye las cartas para los demás integrantes de la familia. Las cartas no ofrecen necesariamente ninguna indicación sobre quiénes son sus destinatarios.

- **a.** Inspirándose en la solución del Problema R1 anterior, describa un protocolo que los delegados puedan utilizar para entregar cartas desde un miembro emisor de la familia hasta un miembro receptor de la familia.
- **b.** En su protocolo, ¿el servicio postal necesita abrir alguna vez el sobre y examinar la carta para poder prestar su servicio?

**R3.** Considere una conexión TCP entre el *Host* A y el *Host* B. Suponga que los segmentos TCP que viajan del *Host* A al *Host* B tienen número de puerto de origen $x$ y número de puerto de destino $y$. ¿Cuáles son los números de puerto de origen y de destino para los segmentos que viajan del *Host* B al *Host* A?

**R4.** Describa por qué un desarrollador de aplicaciones podría elegir ejecutar una aplicación sobre UDP en lugar de sobre TCP.

**R5.** ¿Por qué el tráfico de voz y video se envía a menudo sobre TCP en lugar de sobre UDP en la Internet actual? (*Sugerencia*: La respuesta que buscamos no tiene nada que ver con el mecanismo de control de congestión de TCP).

**R6.** ¿Es posible que una aplicación disfrute de una transferencia fiable de datos incluso cuando se ejecuta sobre UDP? De ser así, ¿cómo?

**R7.** Suponga que un proceso en el *Host* C tiene un *socket* UDP con el número de puerto `6789`. Suponga que tanto el *Host* A como el *Host* B envían cada uno un segmento UDP al *Host* C con número de puerto de destino `6789`. ¿Se dirigirán ambos segmentos al mismo *socket* en el *Host* C? De ser así, ¿cómo sabrá el proceso en el *Host* C que estos dos segmentos se originaron en dos *hosts* distintos?

**R8.** Suponga que un servidor web se ejecuta en el *Host* C en el puerto `80`. Suponga que este servidor web utiliza conexiones persistentes y actualmente está recibiendo solicitudes de dos *hosts* diferentes, A y B. ¿Se envían todas las solicitudes a través del mismo *socket* en el *Host* C? Si se pasan a través de diferentes *sockets*, ¿tienen ambos *sockets* el puerto `80`? Analice y explique.

### Sección 3.4

**R9.** En nuestros protocolos `rdt`, ¿por qué necesitamos introducir números de secuencia?

**R10.** En nuestros protocolos `rdt`, ¿por qué necesitamos introducir temporizadores?

**R11.** Suponga que el retardo de ida y vuelta (*round-trip delay*) entre el emisor y el receptor es constante y conocido por el emisor. ¿Seguiría siendo necesario un temporizador en el protocolo `rdt 3.0`, asumiendo que los paquetes pueden perderse? Explique.

**R12.** Visite la animación interactiva de *Go-Back-N* en el sitio web complementario del libro.

- **a.** Haga que el origen envíe cinco paquetes y luego pause la animación antes de que cualquiera de los cinco paquetes llegue al destino. A continuación, elimine el primer paquete y reanude la animación. Describa lo que sucede.
- **b.** Repita el experimento, pero esta vez deje que el primer paquete llegue al destino y elimine el primer acuse de recibo (*acknowledgment*). Describa nuevamente lo que sucede.
- **c.** Por último, intente enviar seis paquetes. ¿Qué sucede?

**R13.** Repita R12, pero ahora con la animación interactiva de *Selective Repeat*. ¿En qué se diferencian *Selective Repeat* y *Go-Back-N*?

### Sección 3.5

**R14.** ¿Verdadero o falso?

- **a.** El *Host* A está enviando al *Host* B un archivo grande a través de una conexión TCP. Asuma que el *Host* B no tiene datos que enviar al *Host* A. El *Host* B no enviará acuses de recibo al *Host* A porque el *Host* B no puede acoplar (*piggyback*) los acuses de recibo sobre datos.
- **b.** El tamaño de `rwnd` en TCP nunca cambia durante toda la duración de la conexión.
- **c.** Suponga que el *Host* A está enviando al *Host* B un archivo grande a través de una conexión TCP. El número de bytes sin confirmar que envía A no puede exceder el tamaño del *buffer* de recepción.
- **d.** Suponga que el *Host* A está enviando un archivo grande al *Host* B a través de una conexión TCP. Si el número de secuencia de un segmento de esta conexión es $m$, entonces el número de secuencia del segmento siguiente será necesariamente $m + 1$.
- **e.** El segmento TCP tiene un campo en su cabecera para `rwnd`.
- **f.** Suponga que el último $\text{SampleRTT}$ en una conexión TCP es igual a $1\text{ s}$. El valor actual de $\text{TimeoutInterval}$ para la conexión será necesariamente $\ge 1\text{ s}$.
- **g.** Suponga que el *Host* A envía un segmento con número de secuencia `38` y `4` bytes de datos a través de una conexión TCP al *Host* B. En este mismo segmento, el número de acuse de recibo es necesariamente `42`.

**R15.** Suponga que el *Host* A envía dos segmentos TCP consecutivos al *Host* B a través de una conexión TCP. El primer segmento tiene el número de secuencia `90`; el segundo tiene el número de secuencia `110`.

- **a.** ¿Cuántos datos hay en el primer segmento?
- **b.** Suponga que el primer segmento se pierde, pero el segundo segmento llega a B. En el acuse de recibo que el *Host* B envía al *Host* A, ¿cuál será el número de acuse de recibo?

**R16.** Considere el ejemplo de Telnet analizado en la Sección 3.5. Unos segundos después de que el usuario escribe la letra `'C'`, el usuario escribe la letra `'R'`. Después de escribir la letra `'R'`, ¿cuántos segmentos se envían y qué valores se colocan en los campos de número de secuencia y de acuse de recibo de los segmentos?

### Sección 3.7

**R17.** Suponga que existen dos conexiones TCP sobre un enlace cuello de botella con una tasa de $R\text{ bps}$. Ambas conexiones tienen un archivo enorme para enviar (en la misma dirección a través del enlace cuello de botella). Las transmisiones de los archivos comienzan al mismo tiempo. ¿Qué tasa de transmisión le gustaría asignar a TCP a cada una de las conexiones?

**R18.** ¿Verdadero o falso? Considere el control de congestión en TCP. Cuando expira el temporizador en el emisor, el valor de `ssthresh` se establece en la mitad de su valor anterior.

**R19.** En el análisis sobre división de TCP (*TCP splitting*) del recuadro de la Sección 3.7, se afirmó que el tiempo de respuesta con *TCP splitting* es aproximadamente $4 \times \text{RTT}_{\text{FE}} + \text{RTT}_{\text{BE}} + \text{tiempo de procesamiento}$. Justifique esta afirmación.

## Problemas

**P1.** Suponga que el Cliente A inicia una sesión de Telnet con el Servidor S. Aproximadamente al mismo tiempo, el Cliente B también inicia una sesión de Telnet con el Servidor S. Proporcione posibles números de puerto de origen y de destino para:

- **a.** Los segmentos enviados de A a S.
- **b.** Los segmentos enviados de B a S.
- **c.** Los segmentos enviados de S a A.
- **d.** Los segmentos enviados de S a B.
- **e.** Si A y B son *hosts* diferentes, ¿es posible que el número de puerto de origen en los segmentos de A a S sea el mismo que el de B a S?
- **f.** ¿Y si son el mismo *host*?

**P2.** Considere la Figura 3.5. ¿Cuáles son los valores de puerto de origen y de destino en los segmentos que fluyen desde el servidor de regreso hacia los procesos de los clientes? ¿Cuáles son las direcciones IP en los datagramas de la capa de red que transportan los segmentos de la capa de transporte?

**P3.** UDP y TCP utilizan complemento a uno para sus *checksums*. Suponga que tiene los siguientes tres bytes de 8 bits: `01010011`, `01100110`, `01110100`. ¿Cuál es el complemento a uno de la suma de estos bytes de 8 bits? (Tenga en cuenta que, aunque UDP y TCP utilizan palabras de 16 bits para calcular el *checksum*, en este problema se le pide considerar sumas de 8 bits). Muestre todo el procedimiento. ¿Por qué UDP toma el complemento a uno de la suma; es decir, por qué no utiliza simplemente la suma? Con el esquema de complemento a uno, ¿cómo detecta errores el receptor? ¿Es posible que un error de 1 bit pase desapercibido? ¿Qué ocurre con un error de 2 bits?

**P4.**

- **a.** Suponga que tiene los siguientes 2 bytes: `01011100` y `01100101`. ¿Cuál es el complemento a uno de la suma de estos 2 bytes?
- **b.** Suponga que tiene los siguientes 2 bytes: `11011010` y `01100101`. ¿Cuál es el complemento a uno de la suma de estos 2 bytes?
- **c.** Para los bytes del apartado (a), proporcione un ejemplo en el que se invierta un bit en cada uno de los 2 bytes y, sin embargo, el complemento a uno no cambie.

**P5.** Suponga que el receptor UDP calcula el *checksum* de Internet para el segmento UDP recibido y encuentra que coincide con el valor transportado en el campo *checksum*. ¿Puede el receptor estar absolutamente seguro de que no se ha producido ningún error de bit? Explique.

**P6.** Considere nuestra motivación para corregir el protocolo `rdt2.1`. Demuestre que el receptor mostrado en la Figura 3.60, cuando opera con el emisor mostrado en la Figura 3.11, puede llevar al emisor y al receptor a entrar en un estado de interbloqueo (*deadlock*), en el que cada uno queda esperando un evento que nunca ocurrirá.

![Figura 3.60. Un receptor incorrecto para el protocolo rdt 2.1.](../assets/fig-3-60.png)

**P7.** En el protocolo `rdt3.0`, los paquetes ACK que fluyen desde el receptor hacia el emisor no tienen números de secuencia (aunque sí tienen un campo ACK que contiene el número de secuencia del paquete del cual acusan recibo). ¿Por qué nuestros paquetes ACK no requieren números de secuencia?

**P8.** Dibuje la FSM (*Finite-State Machine*) para el lado receptor del protocolo `rdt3.0`.

**P9.** Proporcione una traza de la operación del protocolo `rdt3.0` cuando tanto los paquetes de datos como los paquetes de acuse de recibo se corrompen. Su traza debe ser similar a la utilizada en la Figura 3.16.

**P10.** Considere un canal que puede perder paquetes pero que tiene un retardo máximo conocido. Modifique el protocolo `rdt2.1` para incluir un *timeout* y retransmisión en el emisor. Argumente de manera informal por qué su protocolo puede comunicarse correctamente a través de este canal.

**P11.** Considere el receptor `rdt2.2` de la Figura 3.14 y la creación de un nuevo paquete en la autotransición (es decir, la transición desde el estado de vuelta hacia sí mismo) en los estados *Wait for 0 from below* y *Wait for 1 from below*: `sndpkt=make_pkt(ACK,1,checksum)` y `sndpkt=make_pkt(ACK,0,checksum)`. ¿Funcionaría correctamente el protocolo si se eliminara esta acción de la autotransición en el estado *Wait for 1 from below*? Justifique su respuesta. ¿Qué sucedería si se eliminara este evento de la autotransición en el estado *Wait for 0 from below*? (*Sugerencia*: En este último caso, considere qué ocurriría si el primer paquete del emisor al receptor llegara corrupto).

**P12.** El lado emisor de `rdt3.0` simplemente ignora (es decir, no toma ninguna acción ante) todos los paquetes recibidos que contengan errores o que tengan un valor incorrecto en el campo `acknum` de un paquete de acuse de recibo. Suponga que, en tales circunstancias, `rdt3.0` simplemente retransmitiera el paquete de datos actual. ¿Seguiría funcionando el protocolo? (*Sugerencia*: Considere qué ocurriría si solo hubiera errores de bit; no hay pérdida de paquetes, pero pueden ocurrir *timeouts* prematuros. Considere cuántas veces se envía el $n$-ésimo paquete en el límite cuando $n$ tiende a infinito).

**P13.** Considere el protocolo `rdt 3.0`. Dibuje un diagrama que demuestre que si la conexión de red entre el emisor y el receptor puede reordenar mensajes (es decir, que dos mensajes que se propagan en el medio entre el emisor y el receptor pueden alterar su orden), entonces el protocolo de bit alternante (*alternating-bit protocol*) no funcionará correctamente (asegúrese de identificar con claridad en qué sentido falla su funcionamiento). Su diagrama debe situar al emisor a la izquierda y al receptor a la derecha, con el eje del tiempo corriendo hacia abajo en la página, mostrando el intercambio de mensajes de datos (D) y de acuse de recibo (A). Asegúrese de indicar el número de secuencia asociado a cada segmento de datos o de acuse de recibo.

**P14.** Considere un protocolo de transferencia fiable de datos que utiliza únicamente acuses de recibo negativos (NAK). Suponga que el emisor envía datos solo con poca frecuencia. ¿Sería preferible un protocolo basado únicamente en NAK frente a un protocolo que utiliza ACK? ¿Por qué? Ahora suponga que el emisor tiene muchos datos para enviar y que la conexión de extremo a extremo experimenta pocas pérdidas. En este segundo caso, ¿sería preferible un protocolo basado únicamente en NAK frente a un protocolo que utiliza ACK? ¿Por qué?

**P15.** Considere el ejemplo de costa a costa (*cross-country*) mostrado en la Figura 3.17. ¿Qué tamaño tendría que tener la ventana para que la utilización del canal fuera superior al $98\%$? Suponga que el tamaño de un paquete es de 1,500 bytes, incluyendo tanto los campos de cabecera como los datos.

**P16.** Suponga que una aplicación utiliza `rdt 3.0` como su protocolo de capa de transporte. Dado que el protocolo de parada y espera (*stop-and-wait*) tiene una utilización de canal muy baja (como se mostró en el ejemplo de costa a costa), los diseñadores de esta aplicación permiten que el receptor siga enviando de regreso una serie (más de dos) de `ACK 0` y `ACK 1` alternados incluso si los datos correspondientes no han llegado al receptor. ¿Aumentaría este diseño de aplicación la utilización del canal? ¿Por qué? ¿Existen problemas potenciales con este enfoque? Explique.

**P17.** Considere dos entidades de red, A y B, que están conectadas por un canal bidireccional perfecto (es decir, cualquier mensaje enviado se recibirá correctamente; el canal no corromperá, perderá ni reordenará paquetes). A y B deben entregarse mensajes de datos mutuamente de forma alternada: primero A debe entregar un mensaje a B, luego B debe entregar un mensaje a A, después A debe entregar un mensaje a B y así sucesivamente. Si una entidad se encuentra en un estado en el que no debe intentar entregar un mensaje al otro extremo, y ocurre un evento como una llamada `rdt_send(data)` desde la capa superior que intenta pasar datos hacia abajo para su transmisión al otro extremo, esta llamada desde arriba puede simplemente ignorarse mediante una llamada a `rdt_unable_to_send(data)`, la cual informa a la capa superior que actualmente no puede enviar datos. [Nota: Esta suposición simplificadora se introduce para que no tenga que preocuparse por almacenar datos en *buffer*].

Dibuje una especificación FSM para este protocolo (¡una FSM para A y otra FSM para B!). Tenga en cuenta que aquí no necesita preocuparse por un mecanismo de fiabilidad; el propósito principal de esta pregunta es crear una especificación FSM que refleje el comportamiento sincronizado de ambas entidades. Debe utilizar los siguientes eventos y acciones, que tienen el mismo significado que en el protocolo `rdt1.0` de la Figura 3.9: `rdt_send(data)`, `packet = make_pkt(data)`, `udt_send(packet)`, `rdt_rcv(packet)`, `extract(packet, data)`, `deliver_data(data)`. Asegúrese de que su protocolo refleje la alternancia estricta de envíos entre A y B. Además, asegúrese de indicar los estados iniciales de A y B en sus descripciones FSM.

**P18.** En el protocolo genérico SR (*Selective Repeat*) que estudiamos en la Sección 3.4.4, el emisor transmite un mensaje tan pronto como está disponible (si se encuentra dentro de la ventana) sin esperar un acuse de recibo. Suponga ahora que deseamos un protocolo SR que envíe mensajes de dos en dos. Es decir, el emisor enviará un par de mensajes y enviará el siguiente par únicamente cuando sepa que ambos mensajes del primer par han sido recibidos correctamente.

Suponga que el canal puede perder mensajes, pero no los corromperá ni los reordenará. Diseñe un protocolo de control de errores para la transferencia fiable unidireccional de mensajes. Proporcione una descripción FSM del emisor y del receptor. Describa el formato de los paquetes enviados del emisor al receptor y viceversa. Si utiliza llamadas a procedimientos distintas de las de la Sección 3.4 (por ejemplo, `udt_send()`, `start_timer()`, `rdt_rcv()`, etc.), indique con claridad sus acciones. Proporcione un ejemplo (una traza temporal del emisor y del receptor) que muestre cómo su protocolo se recupera ante un paquete perdido.

**P19.** Considere un escenario en el que el *Host* A desea enviar paquetes simultáneamente a los *Hosts* B y C. A está conectado con B y C a través de un canal de difusión (*broadcast channel*): un paquete enviado por A es transportado por el canal tanto hacia B como hacia C. Suponga que el canal de difusión que conecta a A, B y C puede perder y corromper paquetes de manera independiente (así, por ejemplo, un paquete enviado por A podría ser recibido correctamente por B, pero no por C). Diseñe un protocolo de control de errores de tipo parada y espera (*stop-and-wait*) para transferir paquetes de forma fiable desde A hacia B y C, de tal modo que A no obtenga nuevos datos de la capa superior hasta que sepa que tanto B como C han recibido correctamente el paquete actual. Proporcione las descripciones FSM de A y de C. (*Sugerencia*: La FSM de B debería ser esencialmente la misma que la de C). Proporcione también una descripción del formato o los formatos de paquete utilizados.

**P20.** Considere un escenario en el que el *Host* A y el *Host* B desean enviar mensajes al *Host* C. Los *Hosts* A y C están conectados mediante un canal que puede perder y corromper (pero no reordenar) mensajes. Los *Hosts* B y C están conectados mediante otro canal (independiente del canal que conecta A y C) con las mismas propiedades. La capa de transporte en el *Host* C debe alternar la entrega de mensajes de A y de B a la capa superior (es decir, primero debe entregar los datos de un paquete procedente de A, luego los datos de un paquete procedente de B, y así sucesivamente). Diseñe un protocolo de control de errores de tipo parada y espera para transferir paquetes de forma fiable desde A y B hacia C, con entrega alternada en C tal como se describió anteriormente. Proporcione las descripciones FSM de A y de C. (*Sugerencia*: La FSM de B debería ser esencialmente la misma que la de A). Proporcione también una descripción del formato o los formatos de paquete utilizados.

**P21.** Suponga que tenemos dos entidades de red, A y B. B dispone de un suministro de mensajes de datos que se enviarán a A de acuerdo con las siguientes convenciones. Cuando A recibe una solicitud de la capa superior para obtener el siguiente mensaje de datos (D) de B, A debe enviar un mensaje de solicitud (R) a B a través del canal de A hacia B. Solo cuando B recibe un mensaje R puede enviar de regreso un mensaje de datos (D) a A a través del canal de B hacia A. A debe entregar exactamente una copia de cada mensaje D a la capa superior. Los mensajes R pueden perderse (pero no corromperse) en el canal de A hacia B; los mensajes D, una vez enviados, se entregan siempre correctamente. El retardo en ambos canales es desconocido y variable.

Diseñe (proporcionando una descripción FSM) un protocolo que incorpore los mecanismos apropiados para compensar la propensión a pérdidas del canal de A hacia B e implemente el paso de mensajes hacia la capa superior en la entidad A, tal como se describió anteriormente. Utilice únicamente los mecanismos que sean absolutamente necesarios.

**P22.** Considere el protocolo GBN (*Go-Back-N*) con un tamaño de ventana del emisor de 4 y un rango de números de secuencia de 1,024. Suponga que en el instante $t$, el siguiente paquete en orden que espera el receptor tiene un número de secuencia $k$. Asuma que el medio no reordena los mensajes. Responda a las siguientes preguntas:

- **a.** ¿Cuáles son los conjuntos posibles de números de secuencia dentro de la ventana del emisor en el instante $t$? Justifique su respuesta.
- **b.** ¿Cuáles son todos los valores posibles del campo ACK en todos los posibles mensajes que se están propagando actualmente de regreso hacia el emisor en el instante $t$? Justifique su respuesta.

**P23.** Considere los protocolos GBN y SR. Suponga que el espacio de números de secuencia tiene tamaño $k$. ¿Cuál es el mayor tamaño de ventana del emisor admisible que evitará la aparición de problemas como el de la Figura 3.27 para cada uno de estos protocolos?

**P24.** Responda verdadero o falso a las siguientes afirmaciones y justifique brevemente su respuesta:

- **a.** Con el protocolo SR, es posible que el emisor reciba un ACK correspondiente a un paquete que cae fuera de su ventana actual.
- **b.** Con GBN, es posible que el emisor reciba un ACK correspondiente a un paquete que cae fuera de su ventana actual.
- **c.** El protocolo de bit alternante es idéntico al protocolo SR con un tamaño de ventana de emisor y de receptor igual a 1.
- **d.** El protocolo de bit alternante es idéntico al protocolo GBN con un tamaño de ventana de emisor y de receptor igual a 1.

**P25.** Hemos dicho que una aplicación puede elegir UDP como protocolo de transporte porque UDP ofrece a la aplicación un control más fino (que TCP) sobre qué datos se envían en un segmento y cuándo se envían.

¿Por qué tiene una aplicación mayor control sobre qué datos se envían en un segmento? ¿Por qué tiene una aplicación mayor control sobre cuándo se envía el segmento?

**P26.** Considere la transferencia de un archivo enorme de $L$ bytes desde el *Host* A hasta el *Host* B. Asuma un MSS de 536 bytes.

- **a.** ¿Cuál es el valor máximo de $L$ de modo que no se agoten los números de secuencia de TCP? Recuerde que el campo de número de secuencia de TCP tiene 4 bytes.
- **b.** Para el valor de $L$ obtenido en (a), calcule cuánto tiempo lleva transmitir el archivo. Asuma que se agrega un total de 66 bytes de cabeceras de transporte, red y enlace de datos a cada segmento antes de enviar el paquete resultante a través de un enlace de 155 Mbps. Ignore el control de flujo y el control de congestión para que A pueda emitir los segmentos de manera continua y consecutiva.

**P27.** El *Host* A y el *Host* B se están comunicando a través de una conexión TCP, y el *Host* B ya ha recibido de A todos los bytes hasta el byte 126 inclusive. Suponga que el *Host* A envía entonces dos segmentos consecutivos al *Host* B. El primer y el segundo segmento contienen 80 y 40 bytes de datos, respectivamente. En el primer segmento, el número de secuencia es `127`, el número de puerto de origen es `302` y el número de puerto de destino es `80`. El *Host* B envía un acuse de recibo cada vez que recibe un segmento del *Host* A.

- **a.** En el segundo segmento enviado del *Host* A a B, ¿cuáles son el número de secuencia, el número de puerto de origen y el número de puerto de destino?
- **b.** Si el primer segmento llega antes que el segundo segmento, en el acuse de recibo del primer segmento en llegar, ¿cuáles son el número de acuse de recibo, el número de puerto de origen y el número de puerto de destino?
- **c.** Si el segundo segmento llega antes que el primer segmento, en el acuse de recibo del primer segmento en llegar, ¿cuál es el número de acuse de recibo?
- **d.** Suponga que los dos segmentos enviados por A llegan en orden a B. El primer acuse de recibo se pierde y el segundo acuse de recibo llega después del primer intervalo de *timeout*. Dibuje un diagrama temporal que muestre estos segmentos y todos los demás segmentos y acuses de recibo enviados. (Asuma que no se producen pérdidas adicionales de paquetes). Para cada segmento en su figura, proporcione el número de secuencia y la cantidad de bytes de datos; para cada acuse de recibo que incluya, proporcione el número de acuse de recibo.

**P28.** El *Host* A y el *Host* B están conectados directamente mediante un enlace de 100 Mbps. Existe una conexión TCP entre ambos *hosts*, y el *Host* A está enviando al *Host* B un archivo enorme a través de esta conexión. El *Host* A puede enviar los datos de su aplicación a su *socket* TCP a una tasa de hasta 120 Mbps, pero el *Host* B puede leer de su *buffer* de recepción TCP a una tasa máxima de 50 Mbps. Describa el efecto del control de flujo de TCP.

**P29.** En la Sección 3.5.6 se analizaron las *SYN cookies*.

- **a.** ¿Por qué es necesario que el servidor utilice un número de secuencia inicial especial en el SYNACK?
- **b.** Suponga que un atacante sabe que un *host* objetivo utiliza *SYN cookies*. ¿Puede el atacante crear conexiones semiabiertas (*half-open*) o completamente abiertas simplemente enviando un paquete ACK al objetivo? ¿Por qué sí o por qué no?
- **c.** Suponga que un atacante recopila una gran cantidad de números de secuencia iniciales enviados por el servidor. ¿Puede el atacante hacer que el servidor cree muchas conexiones completamente abiertas enviando paquetes ACK con esos números de secuencia iniciales? ¿Por qué?

**P30.** Considere la red mostrada en el Escenario 2 de la Sección 3.6.1. Suponga que ambos *hosts* emisores, A y B, tienen valores de *timeout* fijos.

- **a.** Argumente por qué aumentar el tamaño del *buffer* finito del *router* podría posiblemente disminuir el *throughput* ($\lambda_{\text{out}}$).
- **b.** Ahora suponga que ambos *hosts* ajustan dinámicamente sus valores de *timeout* (de forma similar a como lo hace TCP) en función del retardo de almacenamiento en *buffer* (*buffering delay*) en el *router*. ¿Ayudaría aumentar el tamaño del *buffer* a incrementar el *throughput*? ¿Por qué?

**P31.** Suponga que los cinco valores medidos de $\text{SampleRTT}$ (véase la Sección 3.5.3) son $106\text{ ms}$, $120\text{ ms}$, $140\text{ ms}$, $90\text{ ms}$ y $115\text{ ms}$. Calcule $\text{EstimatedRTT}$ después de obtener cada uno de estos valores de $\text{SampleRTT}$, utilizando un valor de $\alpha = 0.125$ y asumiendo que el valor de $\text{EstimatedRTT}$ era $100\text{ ms}$ justo antes de obtener la primera de estas cinco muestras. Calcule también $\text{DevRTT}$ después de obtener cada muestra, asumiendo un valor de $\beta = 0.25$ y asumiendo que el valor de $\text{DevRTT}$ era $5\text{ ms}$ justo antes de obtener la primera de estas cinco muestras. Por último, calcule el $\text{TimeoutInterval}$ de TCP después de obtener cada una de estas muestras.

**P32.** Considere el procedimiento de TCP para estimar el RTT. Suponga que $\alpha = 0.1$. Sea $\text{SampleRTT}_1$ la muestra de RTT más reciente, sea $\text{SampleRTT}_2$ la siguiente muestra de RTT más reciente, y así sucesivamente.

- **a.** Para una conexión TCP dada, suponga que se han recibido cuatro acuses de recibo con sus correspondientes muestras de RTT: $\text{SampleRTT}_4$, $\text{SampleRTT}_3$, $\text{SampleRTT}_2$ y $\text{SampleRTT}_1$. Exprese $\text{EstimatedRTT}$ en función de estas cuatro muestras de RTT.
- **b.** Generalice su fórmula para $n$ muestras de RTT.
- **c.** En la fórmula del apartado (b), haga que $n$ tienda a infinito. Comente por qué este procedimiento de promediado se denomina promedio móvil exponencial (*exponential moving average*).

**P33.** En la Sección 3.5.3 analizamos la estimación de RTT en TCP. ¿Por qué cree que TCP evita medir $\text{SampleRTT}$ para segmentos retransmitidos?

**P34.** ¿Cuál es la relación entre la variable `SendBase` de la Sección 3.5.4 y la variable `LastByteRcvd` de la Sección 3.5.5?

**P35.** ¿Cuál es la relación entre la variable `LastByteRcvd` de la Sección 3.5.5 y la variable $y$ de la Sección 3.5.4?

**P36.** En la Sección 3.5.4 vimos que TCP espera hasta haber recibido tres ACK duplicados antes de realizar una retransmisión rápida (*fast retransmit*). ¿Por qué cree que los diseñadores de TCP decidieron no realizar una retransmisión rápida después de recibir el primer ACK duplicado de un segmento?

**P37.** Compare GBN, SR y TCP (sin ACK retardado). Asuma que los valores de *timeout* para los tres protocolos son lo suficientemente largos como para que cinco segmentos de datos consecutivos y sus correspondientes ACK puedan ser recibidos (si no se pierden en el canal) por el *host* receptor (*Host* B) y el *host* emisor (*Host* A), respectivamente. Suponga que el *Host* A envía cinco segmentos de datos al *Host* B y que el segundo segmento (enviado por A) se pierde. Al final, los cinco segmentos de datos son recibidos correctamente por el *Host* B.

- **a.** ¿Cuántos segmentos ha enviado el *Host* A en total y cuántos ACK ha enviado el *Host* B en total? ¿Cuáles son sus números de secuencia? Responda a esta pregunta para los tres protocolos.
- **b.** Si los valores de *timeout* para los tres protocolos son mucho mayores que $5\text{ RTT}$, ¿qué protocolo entrega con éxito los cinco segmentos de datos en el menor intervalo de tiempo?

**P38.** En nuestra descripción de TCP en la Figura 3.53, el valor del umbral `ssthresh` se establece como `ssthresh = cwnd / 2` en varios lugares, y se menciona que el valor de `ssthresh` se fija en la mitad del tamaño de la ventana cuando ocurre un evento de pérdida. ¿Debe la tasa a la que está enviando el emisor cuando ocurre el evento de pérdida ser aproximadamente igual a `cwnd` segmentos por RTT? Explique su respuesta. Si su respuesta es no, ¿puede sugerir una manera diferente de establecer `ssthresh`?

**P39.** Considere la Figura 3.46(b). Si $\lambda'_{\text{in}}$ aumenta por encima de $R/2$, ¿puede $\lambda_{\text{out}}$ aumentar por encima de $R/3$? Explique. Ahora considere la Figura 3.46(c). Si $\lambda'_{\text{in}}$ aumenta por encima de $R/2$, ¿puede $\lambda_{\text{out}}$ aumentar por encima de $R/4$ bajo la suposición de que un paquete será reenviado en promedio dos veces desde el *router* hacia el receptor? Explique.

**P40.** Considere la Figura 3.61. Asumiendo que TCP Reno es el protocolo que presenta el comportamiento mostrado a continuación, responda a las siguientes preguntas. En todos los casos, debe proporcionar una breve explicación que justifique su respuesta.

> [!info] VideoNote
> Análisis del comportamiento de TCP (*Examining the behavior of TCP*).

![Figura 3.61. Tamaño de la ventana de TCP en función del tiempo.](../assets/fig-3-61.png)

- **a.** Identifique los intervalos de tiempo en los que opera el arranque lento (*slow start*) de TCP.
- **b.** Identifique los intervalos de tiempo en los que opera la prevención de congestión (*congestion avoidance*) de TCP.
- **c.** Después de la 16.ª ronda de transmisión, ¿la pérdida de segmento se detecta mediante un triple ACK duplicado o mediante un *timeout*?
- **d.** Después de la 22.ª ronda de transmisión, ¿la pérdida de segmento se detecta mediante un triple ACK duplicado o mediante un *timeout*?
- **e.** ¿Cuál es el valor inicial de `ssthresh` en la primera ronda de transmisión?
- **f.** ¿Cuál es el valor de `ssthresh` en la 18.ª ronda de transmisión?
- **g.** ¿Cuál es el valor de `ssthresh` en la 24.ª ronda de transmisión?
- **h.** ¿Durante qué ronda de transmisión se envía el 70.º segmento?
- **i.** Asumiendo que se detecta una pérdida de paquete después de la 26.ª ronda mediante la recepción de un triple ACK duplicado, ¿cuáles serán los valores del tamaño de la ventana de congestión y de `ssthresh`?
- **j.** Suponga que se utiliza TCP Tahoe (en lugar de TCP Reno) y asuma que se reciben tres ACK duplicados en la 16.ª ronda. ¿Cuáles son los valores de `ssthresh` y del tamaño de la ventana de congestión en la 19.ª ronda?
- **k.** Suponga nuevamente que se utiliza TCP Tahoe y que ocurre un evento de *timeout* en la 22.ª ronda. ¿Cuántos paquetes se han enviado desde la 17.ª ronda hasta la 22.ª ronda, inclusive?

**P41.** Remítase a la Figura 3.55, que ilustra la convergencia del algoritmo AIMD de TCP. Suponga que, en lugar de una disminución multiplicativa, TCP disminuyera el tamaño de la ventana en una cantidad constante. ¿Convergería el algoritmo AIAD resultante hacia un reparto equitativo? Justifique su respuesta utilizando un diagrama similar al de la Figura 3.55.

**P42.** En la Sección 3.5.4 analizamos la duplicación del intervalo de *timeout* tras un evento de *timeout*. Este mecanismo es una forma de control de congestión. ¿Por qué necesita TCP un mecanismo de control de congestión basado en ventana (como el estudiado en la Sección 3.7) además de este mecanismo de duplicación del intervalo de *timeout*?

**P43.** El *Host* A está enviando un archivo enorme al *Host* B a través de una conexión TCP. En esta conexión nunca se produce ninguna pérdida de paquetes y los temporizadores nunca expiran. Denote la tasa de transmisión del enlace que conecta al *Host* A con Internet por $R\text{ bps}$. Suponga que el proceso en el *Host* A es capaz de enviar datos a su *socket* TCP a una tasa de $S\text{ bps}$, donde $S = 10 \times R$. Suponga además que el *buffer* de recepción TCP es lo suficientemente grande como para contener todo el archivo, y que el *buffer* de envío solo puede contener el uno por ciento del archivo. ¿Qué impediría que el proceso en el *Host* A pasara continuamente datos a su *socket* TCP a una tasa de $S\text{ bps}$? ¿El control de flujo de TCP? ¿El control de congestión de TCP? ¿O alguna otra cosa? Desarrolle su respuesta.

**P44.** Considere el envío de un archivo grande desde un *host* a otro a través de una conexión TCP sin pérdidas.

- **a.** Suponga que TCP utiliza AIMD para su control de congestión sin arranque lento (*slow start*). Asumiendo que `cwnd` aumenta en $1\text{ MSS}$ cada vez que se recibe un lote de ACK y asumiendo tiempos de ida y vuelta (RTT) aproximadamente constantes, ¿cuánto tiempo tarda `cwnd` en aumentar de $6\text{ MSS}$ a $12\text{ MSS}$ (asumiendo que no haya eventos de pérdida)?
- **b.** ¿Cuál es el *throughput* promedio (en términos de MSS y RTT) para esta conexión hasta el instante $\text{tiempo} = 6\text{ RTT}$?

**P45.** Considere la Figura 3.54. Suponga que en $t_3$, la tasa de envío a la que ocurre la siguiente pérdida por congestión desciende a $0.75 W_{\max}$ (sin que los emisores TCP lo sepan, por supuesto). Muestre la evolución tanto de TCP Reno como de TCP CUBIC durante dos rondas más para cada uno. (*Sugerencia*: Tenga en cuenta que los instantes en los que TCP Reno y TCP CUBIC reaccionan a la pérdida por congestión pueden ya no ser los mismos).

**P46.** Considere nuevamente la Figura 3.54. Suponga que en $t_3$, la tasa de envío a la que ocurre la siguiente pérdida por congestión aumenta a $1.5 W_{\max}$. Muestre la evolución tanto de TCP Reno como de TCP CUBIC durante dos rondas más para cada uno. (*Sugerencia*: Véase la sugerencia de P45).

**P47.** Recuerde la descripción macroscópica del *throughput* de TCP. En el periodo de tiempo durante el cual la tasa de la conexión varía desde $W/(2 \cdot \text{RTT})$ hasta $W/\text{RTT}$, solo se pierde un paquete (justo al final del periodo).

- **a.** Demuestre que la tasa de pérdida (fracción de paquetes perdidos) es igual a:

$$
L = \text{tasa de pérdida} = \frac{1}{\frac{3}{8}W^2 + \frac{3}{4}W}
$$

- **b.** Utilice el resultado anterior para demostrar que, si una conexión tiene una tasa de pérdida $L$, entonces su tasa promedio viene dada aproximadamente por:

$$
\approx \frac{1.22 \times \text{MSS}}{\text{RTT}\sqrt{L}}
$$

**P48.** Considere que una única conexión TCP (Reno) utiliza un enlace de $10\text{ Mbps}$ que no almacena ningún dato en *buffer*. Suponga que este enlace es el único enlace congestionado entre los *hosts* emisor y receptor. Asuma que el emisor TCP tiene un archivo enorme para enviar al receptor y que el *buffer* de recepción del receptor es mucho mayor que la ventana de congestión. También hacemos las siguientes suposiciones: el tamaño de cada segmento TCP es de 1,500 bytes; el retardo de propagación de ida y vuelta de esta conexión es de $150\text{ ms}$; y esta conexión TCP se encuentra siempre en fase de prevención de congestión (*congestion avoidance*), es decir, ignore el arranque lento (*slow start*).

- **a.** ¿Cuál es el tamaño máximo de ventana (en segmentos) que puede alcanzar esta conexión TCP?
- **b.** ¿Cuál es el tamaño promedio de ventana (en segmentos) y el *throughput* promedio (en bps) de esta conexión TCP?
- **c.** ¿Cuánto tiempo tardaría esta conexión TCP en volver a alcanzar su tamaño máximo de ventana después de recuperarse de una pérdida de paquete?

**P49.** Considere el escenario descrito en el problema anterior. Suponga que el enlace de $10\text{ Mbps}$ puede almacenar en *buffer* un número finito de segmentos. Argumente que, para que el enlace esté siempre ocupado enviando datos, conviene elegir un tamaño de *buffer* que sea al menos igual al producto de la velocidad del enlace $C$ por el retardo de propagación de ida y vuelta entre el emisor y el receptor.

**P50.** Repita el Problema P48, pero reemplazando el enlace de $10\text{ Mbps}$ por un enlace de $10\text{ Gbps}$. Observe que, en su respuesta al apartado (c), notará que lleva muchísimo tiempo que el tamaño de la ventana de congestión alcance su valor máximo tras recuperarse de una pérdida de paquete. Esboce una solución para resolver este problema.

**P51.** Sea $T$ (medido en RTT) el intervalo de tiempo que tarda una conexión TCP en incrementar su tamaño de ventana de congestión desde $W/2$ hasta $W$, donde $W$ es el tamaño máximo de la ventana de congestión. Argumente que $T$ es una función del *throughput* promedio de TCP.

**P52.** Considere un algoritmo AIMD simplificado de TCP en el que el tamaño de la ventana de congestión se mide en número de segmentos y no en bytes. En el incremento aditivo, el tamaño de la ventana de congestión aumenta en un segmento en cada RTT. En la disminución multiplicativa, el tamaño de la ventana de congestión se reduce a la mitad (si el resultado no es un entero, se redondea hacia abajo al entero más cercano). Suponga que dos conexiones TCP, $C_1$ y $C_2$, comparten un único enlace congestionado con una velocidad de 30 segmentos por segundo. Asuma que tanto $C_1$ como $C_2$ se encuentran en fase de prevención de congestión. El RTT de la conexión $C_1$ es de $50\text{ ms}$ y el RTT de la conexión $C_2$ es de $100\text{ ms}$. Asuma que, cuando la tasa de datos en el enlace supera la velocidad del enlace, todas las conexiones TCP experimentan pérdida de segmentos de datos.

- **a.** Si tanto $C_1$ como $C_2$ en el instante $t_0$ tienen una ventana de congestión de 10 segmentos, ¿cuáles son sus tamaños de ventana de congestión después de $1{,}000\text{ ms}$?
- **b.** A largo plazo, ¿obtendrán estas dos conexiones la misma cuota del ancho de banda del enlace congestionado? Explique.

**P53.** Considere la red descrita en el problema anterior. Suponga ahora que las dos conexiones TCP, $C_1$ y $C_2$, tienen el mismo RTT de $100\text{ ms}$. Suponga que en el instante $t_0$, el tamaño de la ventana de congestión de $C_1$ es de 15 segmentos, mientras que el tamaño de la ventana de congestión de $C_2$ es de 10 segmentos.

- **a.** ¿Cuáles son sus tamaños de ventana de congestión después de $2{,}200\text{ ms}$?
- **b.** A largo plazo, ¿obtendrán estas dos conexiones aproximadamente la misma cuota del ancho de banda del enlace congestionado?
- **c.** Decimos que dos conexiones están sincronizadas si ambas alcanzan sus tamaños máximos de ventana al mismo tiempo y alcanzan sus tamaños mínimos de ventana al mismo tiempo. A largo plazo, ¿llegarán estas dos conexiones a sincronizarse eventualmente? De ser así, ¿cuáles son sus tamaños máximos de ventana?
- **d.** ¿Ayudará esta sincronización a mejorar la utilización del enlace compartido? ¿Por qué? Esboce alguna idea para romper esta sincronización.

**P54.** Considere una modificación del algoritmo de control de congestión de TCP. En lugar de incremento aditivo, podemos utilizar incremento multiplicativo. Un emisor TCP incrementa su tamaño de ventana en una pequeña constante positiva $a$ ($0 < a < 1$) cada vez que recibe un ACK válido. Encuentre la relación funcional entre la tasa de pérdida $L$ y la ventana máxima de congestión $W$. Argumente que, para este TCP modificado, con independencia del *throughput* promedio de TCP, una conexión TCP emplea siempre la misma cantidad de tiempo en incrementar su tamaño de ventana de congestión desde $W/2$ hasta $W$.

**P55.** En nuestro análisis sobre el futuro de TCP en la Sección 3.7, señalamos que para alcanzar un *throughput* de $10\text{ Gbps}$, TCP solo podía tolerar una probabilidad de pérdida de segmentos de $2 \times 10^{-10}$ (o, de manera equivalente, un evento de pérdida por cada 5,000,000,000 de segmentos). Muestre la derivación de los valores de $2 \times 10^{-10}$ (1 de cada 5,000,000,000) para los valores de RTT y MSS dados en la Sección 3.7. Si TCP tuviera que soportar una conexión de $100\text{ Gbps}$, ¿cuál sería la tasa de pérdida tolerable?

**P56.** En nuestro análisis sobre el control de congestión de TCP en la Sección 3.7, asumimos implícitamente que el emisor TCP siempre tenía datos para enviar. Considere ahora el caso en que el emisor TCP envía una gran cantidad de datos y luego pasa a estado inactivo (*idle*, dado que no tiene más datos para enviar) en $t_1$. TCP permanece inactivo durante un periodo relativamente largo y luego desea enviar más datos en $t_2$. ¿Cuáles son las ventajas y desventajas de hacer que TCP utilice los valores de `cwnd` y `ssthresh` de $t_1$ al comenzar a enviar datos en $t_2$? ¿Qué alternativa recomendaría? ¿Por qué?

**P57.** En este problema investigamos si UDP o TCP proporcionan cierto grado de autenticación de extremos (*end-point authentication*).

- **a.** Considere un servidor que recibe una solicitud dentro de un paquete UDP y responde a dicha solicitud dentro de un paquete UDP (por ejemplo, como lo hace un servidor DNS). Si un cliente con dirección IP $X$ suplanta su dirección usando la dirección $Y$, ¿adónde enviará el servidor su respuesta?
- **b.** Suponga que un servidor recibe un SYN con dirección IP de origen $Y$ y, tras responder con un SYNACK, recibe un ACK con dirección IP de origen $Y$ y el número de acuse de recibo correcto. Asumiendo que el servidor elige un número de secuencia inicial aleatorio y que no existe un atacante intermediario (*man-in-the-middle*), ¿puede el servidor estar seguro de que el cliente se encuentra realmente en $Y$ (y no en alguna otra dirección $X$ que está suplantando a $Y$)?

**P58.** En este problema consideramos el retardo introducido por la fase de arranque lento (*slow start*) de TCP. Considere un cliente y un servidor web conectados directamente mediante un enlace de tasa $R$. Suponga que el cliente desea recuperar un objeto cuyo tamaño es exactamente igual a $15S$, donde $S$ es el tamaño máximo de segmento (MSS). Denote el tiempo de ida y vuelta entre el cliente y el servidor como $\text{RTT}$ (asumido constante). Ignorando las cabeceras de protocolo, determine el tiempo necesario para recuperar el objeto (incluyendo el establecimiento de la conexión TCP) cuando:

- **a.** $4S/R > S/R + \text{RTT} > 2S/R$
- **b.** $S/R + \text{RTT} > 4S/R$
- **c.** $S/R > \text{RTT}$

---

[← 3.9 Resumen](09%20-%203.9%20-%20Resumen.md) | [Índice Cap. 3](00%20-%20Cap%C3%ADtulo%203%20-%20Capa%20de%20transporte.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Laboratorios y entrevista →](11%20-%20Laboratorios%20y%20entrevista.md)
