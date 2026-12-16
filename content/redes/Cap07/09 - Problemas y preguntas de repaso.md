---
title: "Problemas y preguntas de repaso"
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 7
section: "7.9"
tags:
  - redes
  - kurose-ross
  - capitulo-7
---

# Problemas y preguntas de repaso

[← 7.8 Resumen](08%20-%207.8%20-%20Resumen.md) | [Índice Cap. 7](00%20-%20Cap%C3%ADtulo%207%20-%20Redes%20inal%C3%A1mbricas%20y%20m%C3%B3viles.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Laboratorios y entrevista →](10%20-%20Laboratorios%20y%20entrevista.md)

## Preguntas de repaso del Capítulo 7

### Sección 7.1

**R1.** ¿Qué significa que una red inalámbrica opere en «modo infraestructura» (*infrastructure mode*)? Si la red no está en modo infraestructura, ¿en qué modo de operación se encuentra y cuál es la diferencia entre ese modo de operación y el modo infraestructura?

**R2.** ¿Cuáles son los cuatro tipos de redes inalámbricas identificados en nuestra taxonomía de la Sección 7.1? ¿Cuál de estos tipos de redes inalámbricas ha utilizado?

### Sección 7.2

**R3.** ¿Cuáles son las diferencias entre los siguientes tipos de degradaciones del canal inalámbrico: pérdida de trayectoria (*path loss*), propagación por múltiples trayectorias (*multipath propagation*) e interferencia proveniente de otras fuentes?

**R4.** A medida que un nodo móvil se aleja cada vez más de una estación base, ¿qué dos acciones podría tomar una estación base para garantizar que la probabilidad de pérdida de un *frame* transmitido no aumente?

### Sección 7.3

**R5.** Describa el papel de los *frames beacon* en IEEE 802.11.

**R6.** Verdadero o falso: Antes de que una estación 802.11 transmita un *frame* de datos, primero debe enviar un *frame* RTS y recibir el *frame* CTS correspondiente.

**R7.** ¿Por qué se utilizan confirmaciones (*acknowledgments*) en 802.11 pero no en Ethernet cableado?

**R8.** Verdadero o falso: Ethernet y 802.11 utilizan la misma estructura de *frame*.

**R9.** Describa cómo funciona el umbral RTS (*RTS threshold*).

**R10.** Suponga que los *frames* RTS y CTS de IEEE 802.11 fueran tan largos como los *frames* estándar DATA y ACK. ¿Existiría alguna ventaja al utilizar los *frames* CTS y RTS? ¿Por qué sí o por qué no?

**R11.** En la Sección 7.3.4 se analiza la movilidad en 802.11, en la que una estación inalámbrica se desplaza de un BSS a otro dentro de la misma subred. Cuando los AP están interconectados mediante un *switch*, un AP puede necesitar enviar un *frame* con una dirección MAC suplantada (*spoofed*) para lograr que el *switch* reenvíe el *frame* correctamente. ¿Por qué?

**R12.** ¿Cuáles son las diferencias entre un dispositivo maestro (*master*) en una red Bluetooth y una estación base en una red 802.11?

### Sección 7.4

**R13.** ¿Cuál es el papel de la estación base en la arquitectura celular 4G/5G? ¿Con qué otros elementos de red 4G/5G (dispositivo móvil, MME, HSS, *Serving Gateway Router*, *PDN Gateway Router*) se comunica *directamente* en el plano de control? ¿Y en el plano de datos?

**R14.** ¿Qué es una *International Mobile Subscriber Identity* (IMSI)?

**R15.** ¿Cuál es el papel del *Home Subscriber Service* (HSS) en la arquitectura celular 4G/5G? ¿Con qué otros elementos de red 4G/5G (dispositivo móvil, estación base, MME, *Serving Gateway Router*, *PDN Gateway Router*) se comunica *directamente* en el plano de control? ¿Y en el plano de datos?

**R16.** ¿Cuál es el papel de la *Mobility Management Entity* (MME) en la arquitectura celular 4G/5G? ¿Con qué otros elementos de red 4G/5G (dispositivo móvil, estación base, HSS, *Serving Gateway Router*, *PDN Gateway Router*) se comunica *directamente* en el plano de control? ¿Y en el plano de datos?

**R17.** Describa el propósito de los dos túneles en el plano de datos de la arquitectura celular 4G/5G. Cuando un dispositivo móvil está conectado a su propia red doméstica (*home network*), ¿en qué elemento de red 4G/5G (dispositivo móvil, estación base, HSS, MME, *Serving Gateway Router*, *PDN Gateway Router*) termina cada extremo de cada uno de los dos túneles?

**R18.** ¿Cuáles son las tres subcapas de la capa de enlace en la pila de protocolos LTE? Describa brevemente sus funciones.

**R19.** ¿Utiliza la red de acceso inalámbrico LTE FDMA, TDMA o ambos? Explique su respuesta.

**R20.** Describa los dos modos de reposo (*sleep modes*) posibles de un dispositivo móvil 4G/5G. En cada uno de estos modos de reposo, ¿permanecerá el dispositivo móvil asociado a la misma estación base entre el momento en que entra en reposo y el momento en que despierta y envía/recibe por primera vez un nuevo datagrama?

**R21.** ¿Qué se entiende por «red visitada» (*visited network*) y «red doméstica» (*home network*) en la arquitectura celular 4G/5G?

**R22.** Enumere tres diferencias importantes entre las redes celulares 4G y 5G.

### Sección 7.5

**R23.** ¿Qué significa que se diga que un dispositivo móvil está en «*roaming*»?

**R24.** ¿Qué se entiende por «*handover*» (traspaso) de un dispositivo de red?

**R25.** ¿Cuál es la diferencia entre el enrutamiento directo y el enrutamiento indirecto de datagramas hacia y desde un *host* móvil en *roaming*?

**R26.** ¿Qué significa «enrutamiento triangular» (*triangle routing*)?

### Sección 7.6

**R27.** Describa las similitudes y diferencias en la configuración de túneles cuando un dispositivo móvil reside en su red doméstica frente a cuando está en *roaming* en una red visitada.

**R28.** Cuando un dispositivo móvil realiza un *handover* de una estación base a otra en una red 4G/5G, ¿qué elemento de red toma la decisión de iniciar ese *handover*? ¿Qué elemento de red elige la estación base de destino a la que se transferirá el dispositivo móvil?

**R29.** Describa cómo y cuándo cambia la ruta de reenvío de los datagramas que ingresan a la red visitada con destino al dispositivo móvil antes, durante y después del *handover*.

**R30.** Considere los siguientes elementos de la arquitectura Mobile IP: la red doméstica (*home network*), la red foránea (*foreign network*), la dirección IP permanente, el agente doméstico (*home agent*), el agente foráneo (*foreign agent*), el reenvío en el plano de datos, el punto de acceso (*Access Point*, AP) y las WLAN en el borde de la red. ¿Cuáles son los elementos equivalentes más cercanos en la arquitectura de red celular 4G/5G?

### Sección 7.7

**R31.** ¿Cuáles son tres enfoques que pueden utilizarse para evitar que un único enlace inalámbrico degrade el rendimiento de una conexión TCP de capa de transporte de extremo a extremo?

## Problemas

**P1.** Considere el ejemplo de CDMA con un solo emisor de la Figura 7.5. ¿Cuál sería la salida del emisor (para los 2 bits de datos mostrados) si el código CDMA del emisor fuera $(1, -1, 1, -1, 1, 1, 1, -1)$?

**P2.** Considere el emisor 2 en la Figura 7.6. ¿Cuál es la salida del emisor hacia el canal (antes de sumarse a la señal del emisor 1), $Z_{i,m}^2$?

**P3.** Suponga que el receptor de la Figura 7.6 deseara recibir los datos enviados por el emisor 2. Demuestre (mediante cálculo) que el receptor es efectivamente capaz de recuperar los datos del emisor 2 a partir de la señal agregada del canal utilizando el código del emisor 2.

**P4.** Para el ejemplo de dos emisores y dos receptores, proporcione un ejemplo de dos códigos CDMA que contengan valores $1$ y $-1$ que no permitan a los dos receptores extraer los bits originales transmitidos por los dos emisores CDMA.

**P5.** Suponga que hay dos ISP que proporcionan acceso WiFi en una cafetería determinada, donde cada ISP opera su propio AP y dispone de su propio bloque de direcciones IP.

- **a.** Suponga además que, por accidente, cada ISP ha configurado su AP para operar en el canal 11. ¿Dejará de funcionar por completo el protocolo 802.11 en esta situación? Analice qué sucede cuando dos estaciones, cada una asociada a un ISP diferente, intentan transmitir al mismo tiempo.
- **b.** Ahora suponga que un AP opera en el canal 1 y el otro en el canal 11. ¿Cómo cambian sus respuestas?

**P6.** En el paso 4 del protocolo CSMA/CA, una estación que transmite con éxito un *frame* comienza el protocolo CSMA/CA para un segundo *frame* en el paso 2, en lugar de en el paso 1. ¿Qué razonamiento podrían haber tenido en mente los diseñadores de CSMA/CA al hacer que dicha estación no transmita el segundo *frame* inmediatamente (si el canal se detecta inactivo)?

**P7.** Suponga que una estación 802.11b está configurada para reservar siempre el canal mediante la secuencia RTS/CTS. Suponga que esta estación repentinamente desea transmitir 1,500 bytes de datos y que todas las demás estaciones están inactivas en ese momento. En función de SIFS y DIFS, ignorando el retardo de propagación y asumiendo ausencia de errores de bit, calcule el tiempo necesario para transmitir el *frame* y recibir la confirmación (ACK).

**P8.** Considere el escenario mostrado en la Figura 7.31, en el cual existen cuatro nodos inalámbricos: A, B, C y D. La cobertura de radio de los cuatro nodos se muestra mediante los óvalos sombreados; todos los nodos comparten la misma frecuencia. Cuando A transmite, solo puede ser escuchado/recibido por B; cuando B transmite, tanto A como C pueden escuchar/recibir de B; cuando C transmite, tanto B como D pueden escuchar/recibir de C; cuando D transmite, solo C puede escuchar/recibir de D.

Suponga ahora que cada nodo tiene un suministro infinito de mensajes que desea enviar a cada uno de los demás nodos. Si el destino de un mensaje no es un vecino inmediato, el mensaje debe ser retransmitido (*relayed*). Por ejemplo, si A desea enviar a D, un mensaje de A primero debe enviarse a B, que luego envía el mensaje a C, que a su vez envía el mensaje a D. El tiempo está dividido en ranuras (*slotted*), y el tiempo de transmisión de un mensaje ocupa exactamente una ranura de tiempo, como en *slotted* ALOHA. Durante una ranura, un nodo puede realizar una de las siguientes acciones: (*i*) enviar un mensaje, (*ii*) recibir un mensaje (si se le está enviando exactamente un mensaje) o (*iii*) permanecer en silencio. Como siempre, si un nodo escucha dos o más transmisiones simultáneas, se produce una colisión y ninguno de los mensajes transmitidos se recibe correctamente. Puede suponer aquí que no existen errores a nivel de bit y, por lo tanto, si se envía exactamente un mensaje, será recibido correctamente por aquellos que se encuentren dentro del radio de transmisión del emisor.

![Figura 7.31. Escenario para el problema P8.](../assets/fig-7-31.png)

- **a.** Suponga ahora que un controlador omnisciente (es decir, un controlador que conoce el estado de cada nodo en la red) puede ordenar a cada nodo que haga lo que él (el controlador omnisciente) desee, es decir, enviar un mensaje, recibir un mensaje o permanecer en silencio. Dado este controlador omnisciente, ¿cuál es la tasa máxima a la que puede transferirse un mensaje de datos de C a A, suponiendo que no hay otros mensajes entre ningún otro par origen/destino?
- **b.** Suponga ahora que A envía mensajes a B y D envía mensajes a C. ¿Cuál es la tasa máxima combinada a la que pueden fluir los mensajes de datos de A a B y de D a C?
- **c.** Suponga ahora que A envía mensajes a B y C envía mensajes a D. ¿Cuál es la tasa máxima combinada a la que pueden fluir los mensajes de datos de A a B y de C a D?
- **d.** Suponga ahora que los enlaces inalámbricos se reemplazan por enlaces cableados. Repita las preguntas (a) a (c) en este escenario cableado.
- **e.** Suponga ahora que estamos nuevamente en el escenario inalámbrico y que, por cada mensaje de datos enviado desde el origen hasta el destino, el destino enviará un mensaje ACK de vuelta al origen (por ejemplo, como en TCP). Suponga también que cada mensaje ACK ocupa una ranura. Repita las preguntas (a)–(c) anteriores para este escenario.

**P9.** Describa el formato del *frame* de Bluetooth. Deberá consultar bibliografía adicional fuera del texto para encontrar esta información. ¿Hay algo en el formato del *frame* que limite inherentemente el número de nodos activos en una red a ocho nodos activos? Explique.

**P10.** Considere el siguiente escenario LTE idealizado. El canal descendente (*downstream*, véase la Figura 7.22) está dividido en ranuras de tiempo a lo largo de $F$ frecuencias. Hay cuatro nodos, A, B, C y D, accesibles desde la estación base a tasas de 10 Mbps, 5 Mbps, 2.5 Mbps y 1 Mbps, respectivamente, en el canal descendente. Estas tasas asumen que la estación base utiliza todas las ranuras de tiempo disponibles en las $F$ frecuencias para transmitir únicamente a una estación. La estación base tiene una cantidad infinita de datos para enviar a cada uno de los nodos y puede transmitir a cualquiera de estos cuatro nodos utilizando cualquiera de las $F$ frecuencias durante cualquier ranura de tiempo en la subtrama descendente (*downstream sub-frame*).

- **a.** ¿Cuál es la tasa máxima a la que la estación base puede enviar a los nodos, asumiendo que puede transmitir a cualquier nodo que elija durante cada ranura de tiempo? ¿Es justa su solución? Explique y defina qué entiende por «justa».
- **b.** Si existe un requisito de equidad según el cual cada nodo debe recibir la misma cantidad de datos durante cada intervalo de un segundo, ¿cuál es la tasa promedio de transmisión de la estación base (hacia todos los nodos) durante la subtrama descendente? Explique cómo llegó a su respuesta.
- **c.** Suponga que el criterio de equidad establece que cualquier nodo puede recibir como máximo el doble de datos que cualquier otro nodo durante la subtrama. ¿Cuál es la tasa promedio de transmisión de la estación base (hacia todos los nodos) durante la subtrama? Explique cómo llegó a su respuesta.

**P11.** En la Sección 7.5, una solución propuesta para permitir que los usuarios móviles mantuvieran sus direcciones IP al desplazarse entre redes foráneas consistía en que la red foránea anunciara una ruta altamente específica hacia el usuario móvil y utilizara la infraestructura de enrutamiento existente para propagar esta información por toda la red. Identificamos la escalabilidad como una preocupación. Suponga que cuando un usuario móvil se desplaza de una red a otra, la nueva red foránea anuncia una ruta específica hacia el usuario móvil y la antigua red foránea retira su ruta. Considere cómo se propaga la información de enrutamiento en un algoritmo de vector de distancia (*distance-vector*), en particular en el caso del enrutamiento entre dominios (*interdomain routing*) entre redes distribuidas por todo el mundo.

- **a.** ¿Podrán otros *routers* enrutar datagramas inmediatamente hacia la nueva red foránea tan pronto como esta comience a anunciar su ruta?
- **b.** ¿Es posible que distintos *routers* crean que diferentes redes foráneas contienen al usuario móvil?
- **c.** Analice la escala de tiempo en la que los demás *routers* de la red llegarán eventualmente a aprender la ruta hacia los usuarios móviles.

**P12.** En las redes 4G/5G, ¿qué efecto tendrá el *handoff* (*handover*) sobre los retardos de extremo a extremo de los datagramas entre el origen y el destino?

**P13.** Considere un dispositivo móvil que se enciende y se conecta a una red LTE visitada *A*, y suponga que se utiliza enrutamiento indirecto hacia el dispositivo móvil desde su red doméstica *H*. Posteriormente, mientras está en *roaming*, el dispositivo sale del alcance de la red visitada *A* y entra en el alcance de una red LTE visitada *B*. Deberá diseñar un proceso de *handover* desde una estación base *BS.A* en la red visitada *A* hacia una estación base *BS.B* en la red visitada *B*. Esboce la serie de pasos que sería necesario ejecutar, teniendo cuidado de identificar los elementos de red involucrados (y las redes a las que pertenecen), para llevar a cabo este *handover*. Suponga que, tras el *handover*, el túnel desde la red doméstica hasta la red visitada terminará en la red visitada *B*.

**P14.** Considere nuevamente el escenario del Problema P13, pero suponga ahora que el túnel desde la red doméstica *H* hasta la red visitada *A* continuará utilizándose. Es decir, la red visitada *A* servirá como punto de anclaje (*anchor point*) tras el *handover*. (Nota aparte: este es, de hecho, el proceso utilizado para enrutar llamadas de voz conmutadas por circuitos hacia un teléfono móvil en *roaming* en las redes GSM 2G). En este caso, será necesario construir uno o más túneles adicionales para alcanzar al dispositivo móvil en su red visitada actual *B*. Una vez más, esboce la serie de pasos que sería necesario ejecutar, teniendo cuidado de identificar los elementos de red involucrados (y las redes a las que pertenecen), para llevar a cabo este *handover*.

¿Cuál es una ventaja y cuál es una desventaja de este enfoque en comparación con el enfoque adoptado en su solución al Problema P13?

---

[← 7.8 Resumen](08%20-%207.8%20-%20Resumen.md) | [Índice Cap. 7](00%20-%20Cap%C3%ADtulo%207%20-%20Redes%20inal%C3%A1mbricas%20y%20m%C3%B3viles.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Laboratorios y entrevista →](10%20-%20Laboratorios%20y%20entrevista.md)
