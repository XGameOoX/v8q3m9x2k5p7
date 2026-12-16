---
title: "Laboratorios y entrevista"
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 5
section: "5.10"
tags:
  - redes
  - kurose-ross
  - capitulo-5
---

# Laboratorios y entrevista

[← Problemas y preguntas de repaso](09%20-%20Problemas%20y%20preguntas%20de%20repaso.md) | [Índice Cap. 5](00%20-%20Cap%C3%ADtulo%205%20-%20Capa%20de%20red%20plano%20de%20control.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Capítulo 6 →](../Cap06/00%20-%20Cap%C3%ADtulo%206%20-%20Capa%20de%20enlace%20y%20redes%20LAN.md)

## Tarea de programación de sockets 5: ICMP Ping

Al final del Capítulo 2 hay cuatro tareas de programación de *sockets*. Aquí encontrarás una quinta tarea que emplea ICMP, un protocolo estudiado en este capítulo.

Ping es una popular aplicación de red que se utiliza para comprobar desde una ubicación remota si un *host* determinado está activo y accesible. También se usa con frecuencia para medir la latencia entre el *host* cliente y el *host* destino. Funciona enviando paquetes ICMP «echo request» (es decir, paquetes *ping*) al *host* destino y escuchando las respuestas ICMP «echo response» (es decir, paquetes *pong*). Ping mide el RTT, registra la pérdida de paquetes y calcula un resumen estadístico de múltiples intercambios *ping-pong* (el mínimo, la media, el máximo y la desviación estándar de los tiempos de ida y vuelta).

En este laboratorio escribirás tu propia aplicación Ping en Python. Tu aplicación utilizará ICMP. Sin embargo, para mantener tu programa sencillo, no seguirás exactamente la especificación oficial del RFC 1739. Ten en cuenta que solo tendrás que escribir el lado cliente del programa, ya que la funcionalidad necesaria en el lado servidor viene integrada en casi todos los sistemas operativos. Puedes encontrar todos los detalles de esta tarea, así como fragmentos importantes del código en Python, en el sitio web `http://www.pearsonhighered.com/cs-resources`.

## Tarea de programación: Enrutamiento

En esta tarea de programación escribirás un conjunto «distribuido» de procedimientos que implementan un enrutamiento por vector de distancia (*distance-vector routing*) asíncrono y distribuido para la red que se muestra a continuación.

```text
      1
(0)-------(1)
 | \       |
 |  \      |
7|   \3    |1
 |    \    |
 |     \   |
(3)-------(2)
      2
```

Debes escribir las siguientes rutinas que se «ejecutarán» de forma asíncrona dentro del entorno emulado proporcionado para esta tarea. Para el nodo 0, escribirás las rutinas:

- `rtinit0()`. Esta rutina se llamará una vez al comienzo de la emulación. `rtinit0()` no tiene argumentos. Debe inicializar tu tabla de distancias en el nodo 0 para reflejar los costes directos de 1, 3 y 7 hacia los nodos 1, 2 y 3, respectivamente. En la figura anterior, todos los enlaces son bidireccionales y los costes en ambas direcciones son idénticos. Tras inicializar la tabla de distancias y cualquier otra estructura de datos necesaria para tus rutinas del nodo 0, debe enviar a sus vecinos conectados directamente (en este caso, 1, 2 y 3) el coste de sus rutas de coste mínimo hacia todos los demás nodos de la red. Esta información de coste mínimo se envía a los nodos vecinos en un paquete de actualización de enrutamiento llamando a la rutina `tolayer2()`, tal como se describe en el enunciado completo de la tarea. El formato del paquete de actualización de enrutamiento también se describe en el enunciado completo.
- `rtupdate0(struct rtpkt *rcvdpkt)`. Esta rutina se llamará cuando el nodo 0 reciba un paquete de enrutamiento enviado por uno de sus vecinos conectados directamente. El parámetro `*rcvdpkt` es un puntero al paquete recibido. `rtupdate0()` es el «corazón» del algoritmo de vector de distancia. Los valores que recibe en un paquete de actualización de enrutamiento procedente de algún otro nodo $i$ contienen los costes actuales de la ruta más corta de $i$ hacia todos los demás nodos de la red. `rtupdate0()` utiliza estos valores recibidos para actualizar su propia tabla de distancias (según lo especificado por el algoritmo de vector de distancia). Si su propio coste mínimo hacia otro nodo cambia como resultado de la actualización, el nodo 0 informa de este cambio en el coste mínimo a sus vecinos conectados directamente enviándoles un paquete de enrutamiento. Recuerda que en el algoritmo de vector de distancia, solo los nodos conectados directamente intercambian paquetes de enrutamiento. Por lo tanto, los nodos 1 y 2 se comunicarán entre sí, pero los nodos 1 y 3 no se comunicarán entre sí.

Se definen rutinas similares para los nodos 1, 2 y 3. Así, escribirás ocho procedimientos en total: `rtinit0()`, `rtinit1()`, `rtinit2()`, `rtinit3()`, `rtupdate0()`, `rtupdate1()`, `rtupdate2()` y `rtupdate3()`. Estas rutinas implementarán conjuntamente un cálculo distribuido y asíncrono de las tablas de distancias para la topología y los costes mostrados en la figura anterior.

Puedes encontrar todos los detalles de la tarea de programación, así como el código en C que necesitarás para crear el entorno de hardware/software simulado, en `http://www.pearsonhighered.com/cs-resources`. También hay disponible una versión en Java de la tarea.

## Laboratorio de Wireshark: ICMP

En el sitio web de este libro de texto, `www.pearsonhighered.com/cs-resources`, encontrarás una práctica de laboratorio de Wireshark que examina el uso del protocolo ICMP en los comandos `ping` y `traceroute`.

## Entrevista con... Jennifer Rexford

> [!quote] Entrevista: Jennifer Rexford
> Jennifer Rexford es profesora en el departamento de Ciencias de la Computación en la Universidad de Princeton. Su investigación tiene como objetivo general hacer que las redes de computadoras sean más fáciles de diseñar y gestionar, con especial énfasis en las redes programables. Entre 1996 y 2004, fue miembro del departamento de *Network Management and Performance* en AT&T Labs–Research. Durante su etapa en AT&T, diseñó técnicas y herramientas para la medición de redes, ingeniería de tráfico y configuración de *routers* que se desplegaron en la red troncal (*backbone*) de AT&T. Jennifer es coautora del libro *Web Protocols and Practice: Networking Protocols, Caching, and Traffic Measurement*, publicado por Addison-Wesley en mayo de 2001. Fue presidenta de ACM SIGCOMM de 2003 a 2007. Obtuvo su título de *BSE* en Ingeniería Eléctrica por la Universidad de Princeton en 1991 y su doctorado (*PhD*) en Ingeniería Eléctrica y Ciencias de la Computación por la Universidad de Michigan en 1996. Jennifer recibió el premio *Grace Murray Hopper Award* de ACM en 2004 al joven profesional destacado en informática, el *ACM Athena Lecturer Award* (2016), el premio *NCWIT Harrold and Notkin Research and Graduate Mentoring Award* (2017), el premio *ACM SIGCOMM Award* a las contribuciones de toda una vida (2018) y el *IEEE Internet Award* (2019). Es *ACM Fellow* (2008), *IEEE Fellow* (2018) y miembro de la *National Academy of Engineering* (2014).
>
> **Por favor, describa uno o dos de los proyectos más apasionantes en los que haya trabajado durante su carrera. ¿Cuáles fueron los mayores desafíos?**
>
> Cuando era investigadora en AT&T, un grupo de nosotros diseñó una nueva forma de gestionar el enrutamiento (*routing*) en redes troncales de proveedores de servicios de Internet (ISP). Tradicionalmente, los operadores de red configuran cada *router* de forma individual, y estos *routers* ejecutan protocolos distribuidos para calcular rutas a través de la red. Creíamos que la gestión de la red sería más sencilla y flexible si los operadores pudieran ejercer control directo sobre cómo los *routers* reenvían el tráfico basándose en una visión global de la topología y del tráfico de toda la red. La *Routing Control Platform* (RCP) que diseñamos y construimos podía calcular las rutas para toda la red troncal de AT&T en una única computadora convencional y podía controlar *routers* heredados sin necesidad de modificarlos. Para mí, este proyecto fue apasionante porque teníamos una idea provocadora, un sistema en funcionamiento y, en última instancia, un despliegue real en una red operativa. Si avanzamos unos años, las redes definidas por *software* (SDN) se han convertido en una tecnología convencional, y los protocolos estándar (como OpenFlow) y los lenguajes (como P4) han facilitado enormemente indicar a los *switches* subyacentes qué deben hacer.
>
> **¿Cómo cree que deberían evolucionar en el futuro las redes definidas por software (SDN)?**
>
> En una gran ruptura con el pasado, el *software* que controla los dispositivos de red puede ser creado por muchos programadores distintos, no solo por las empresas que venden equipamiento de red. Sin embargo, a diferencia de las aplicaciones que se ejecutan en un servidor o en un teléfono inteligente, las aplicaciones SDN deben trabajar juntas para gestionar el mismo tráfico. Los operadores de red no quieren realizar balanceo de carga sobre un tráfico y enrutamiento sobre otro; por el contrario, quieren realizar balanceo de carga y enrutamiento, juntos, sobre el mismo tráfico. Las futuras plataformas SDN deberían ofrecer buenas abstracciones de programación para componer múltiples aplicaciones escritas de forma independiente. En términos más generales, unas buenas abstracciones de programación pueden facilitar la creación de aplicaciones sin tener que preocuparse por detalles de bajo nivel como entradas de tablas de flujo, contadores de tráfico, patrones de bits en cabeceras de paquetes, etc. Además, aunque un controlador SDN está lógicamente centralizado, la red sigue consistiendo en una colección distribuida de dispositivos. Las futuras redes programables deberían ofrecer buenas abstracciones para actualizar un conjunto distribuido de dispositivos, de modo que los administradores de red puedan razonar sobre lo que les ocurre a los paquetes en tránsito mientras se actualizan los dispositivos. Las abstracciones de programación para redes programables constituyen un área apasionante para la investigación interdisciplinaria entre redes de computadoras, sistemas distribuidos y lenguajes de programación, con una oportunidad real de impacto práctico en los próximos años.
>
> **¿Dónde ve el futuro de las redes e Internet?**
>
> Las redes son un campo apasionante porque las aplicaciones y las tecnologías subyacentes cambian continuamente. ¡Siempre nos estamos reinventando! ¿Quién habría predicho hace apenas diez años el dominio de los teléfonos inteligentes, que permiten a los usuarios móviles acceder a aplicaciones existentes así como a nuevos servicios basados en la ubicación? El surgimiento de la computación en la nube está cambiando fundamentalmente la relación entre los usuarios y las aplicaciones que ejecutan, y los sensores y actuadores conectados en red (la «Internet de las Cosas», *Internet of Things*) están habilitando una gran riqueza de nuevas aplicaciones (¡y vulnerabilidades de seguridad!). El ritmo de innovación es verdaderamente inspirador.
>
> La red subyacente es un componente crucial en todas estas innovaciones. Sin embargo, la red suele interponerse de forma notoria «en el camino»: limitando el rendimiento, comprometiendo la fiabilidad, restringiendo las aplicaciones y complicando el despliegue y la gestión de los servicios. Deberíamos esforzarnos por hacer que la red del futuro sea tan invisible como el aire que respiramos, de modo que nunca se interponga en el camino de nuevas ideas y servicios valiosos. Para lograrlo, necesitamos elevar el nivel de abstracción por encima de los dispositivos y protocolos individuales de red (¡y de sus acrónimos correspondientes!), de modo que podamos razonar sobre la red y los objetivos de alto nivel del usuario como un todo.
>
> **¿Qué personas le inspiraron profesionalmente?**
>
> Siempre me ha inspirado Sally Floyd, quien trabajó durante muchos años en el *International Computer Science Institute*. Su investigación tuvo siempre un propósito claro, centrándose en los desafíos importantes a los que se enfrentaba Internet. Profundizaba en cuestiones difíciles hasta comprender por completo el problema y el espacio de soluciones, y dedicaba una enorme energía a «hacer que las cosas sucedieran», como impulsar sus ideas hacia estándares de protocolos y equipamiento de red. Además, retribuyó a la comunidad mediante su servicio profesional en numerosas organizaciones de estandarización e investigación y creando herramientas (como los ampliamente utilizados simuladores `ns-2` y `ns-3`) que permiten a otros investigadores tener éxito. Se jubiló en 2009 y falleció en 2019, pero su influencia en el campo se seguirá sintiendo durante muchos años.
>
> **¿Cuáles son sus recomendaciones para los estudiantes que desean hacer carrera en ciencias de la computación y redes?**
>
> Las redes constituyen un campo inherentemente interdisciplinario. La aplicación de técnicas de otras disciplinas resulta fundamental: los avances en redes provienen de áreas tan diversas como la teoría de colas, la teoría de juegos, la teoría de control, los sistemas distribuidos, la optimización de redes, los lenguajes de programación, el aprendizaje automático (*machine learning*), los algoritmos, las estructuras de datos, etc. Creo que familiarizarse con un campo relacionado, o colaborar estrechamente con expertos en esos campos, es una forma maravillosa de dar a las redes una base más sólida, de modo que podamos aprender a construir redes dignas de la confianza de la sociedad. Más allá de las disciplinas teóricas, las redes son apasionantes porque creamos artefactos reales que usan personas reales. Dominar cómo diseñar y construir sistemas —adquiriendo experiencia en sistemas operativos, arquitectura de computadoras, etc.— es otra manera fantástica de amplificar el conocimiento de las redes para ayudar a hacer del mundo un lugar mejor.

---

[← Problemas y preguntas de repaso](09%20-%20Problemas%20y%20preguntas%20de%20repaso.md) | [Índice Cap. 5](00%20-%20Cap%C3%ADtulo%205%20-%20Capa%20de%20red%20plano%20de%20control.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Capítulo 6 →](../Cap06/00%20-%20Cap%C3%ADtulo%206%20-%20Capa%20de%20enlace%20y%20redes%20LAN.md)
