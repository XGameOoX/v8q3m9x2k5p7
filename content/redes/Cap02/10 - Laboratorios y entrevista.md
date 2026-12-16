---
title: "Laboratorios y entrevista"
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 2
section: "2.10"
tags:
  - redes
  - kurose-ross
  - capitulo-2
---

# Laboratorios y entrevista

[← Problemas y preguntas de repaso](09%20-%20Problemas%20y%20preguntas%20de%20repaso.md) | [Índice Cap. 2](00%20-%20Cap%C3%ADtulo%202%20-%20Capa%20de%20aplicaci%C3%B3n.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Capítulo 3 →](../Cap03/00%20-%20Cap%C3%ADtulo%203%20-%20Capa%20de%20transporte.md)

## Tareas de programación de sockets

El sitio web complementario incluye seis tareas de programación de *sockets*. Las cuatro primeras se resumen a continuación. La quinta tarea hace uso del protocolo ICMP y se resume al final del Capítulo 5. Se recomienda encarecidamente a los estudiantes completar varias de estas tareas, si no todas. Los estudiantes pueden encontrar los detalles completos de estas tareas, así como fragmentos importantes del código en Python, en el sitio web `www.pearsonhighered.com/cs-resources`.

### Tarea 1: Servidor web

En esta tarea desarrollará un servidor web sencillo en Python capaz de procesar únicamente una petición. En concreto, su servidor web deberá: (i) crear un *socket* de conexión cuando sea contactado por un cliente (navegador); (ii) recibir la petición HTTP desde esta conexión; (iii) analizar (*parse*) la petición para determinar el archivo específico que se solicita; (iv) obtener el archivo solicitado del sistema de archivos del servidor; (v) crear un mensaje de respuesta HTTP compuesto por el archivo solicitado precedido por líneas de cabecera; y (vi) enviar la respuesta a través de la conexión TCP al navegador solicitante. Si un navegador solicita un archivo que no se encuentra presente en su servidor, el servidor deberá devolver un mensaje de error «404 Not Found».

En el sitio web complementario proporcionamos el código esqueleto para su servidor. Su trabajo consiste en completar el código, ejecutar su servidor y luego probarlo enviando peticiones desde navegadores que se ejecuten en diferentes *hosts*. Si ejecuta su servidor en un *host* que ya tiene un servidor web en ejecución, deberá utilizar un puerto distinto del puerto 80 para su servidor web.

### Tarea 2: UDP Pinger

En esta tarea de programación escribirá un programa cliente de *ping* en Python. Su cliente enviará un mensaje *ping* sencillo a un servidor, recibirá el mensaje *pong* correspondiente de vuelta desde el servidor y determinará el retardo entre el momento en que el cliente envió el mensaje *ping* y el momento en que recibió el mensaje *pong*. Este retardo se denomina **Round Trip Time (RTT)**. La funcionalidad proporcionada por el cliente y el servidor es similar a la del programa *ping* estándar disponible en los sistemas operativos modernos. Sin embargo, los programas *ping* estándar utilizan el Internet Control Message Protocol (ICMP) (que estudiaremos en el Capítulo 5). Aquí crearemos un programa *ping* no estándar (¡pero sencillo!) basado en UDP.

Su programa *ping* debe enviar 10 mensajes *ping* al servidor de destino sobre UDP. Para cada mensaje, su cliente debe determinar e imprimir el RTT cuando regrese el mensaje *pong* correspondiente. Dado que UDP es un protocolo no fiable, un paquete enviado por el cliente o por el servidor puede perderse. Por esta razón, el cliente no puede esperar indefinidamente una respuesta a un mensaje *ping*. Debe hacer que el cliente espere hasta un segundo por una respuesta del servidor; si no se recibe ninguna respuesta, el cliente debe asumir que el paquete se perdió e imprimir un mensaje en consecuencia.

En esta tarea se le proporcionará el código completo del servidor (disponible en el sitio web complementario). Su trabajo consiste en escribir el código del cliente, que será muy similar al código del servidor. Se recomienda estudiar primero detenidamente el código del servidor. Luego podrá escribir el código de su cliente copiando y pegando ampliamente líneas del código del servidor.

### Tarea 3: Cliente de correo

El objetivo de esta tarea de programación es crear un cliente de correo sencillo que envíe correo electrónico a cualquier destinatario. Su cliente deberá establecer una conexión TCP con un servidor de correo (por ejemplo, un servidor de correo de Google), dialogar con el servidor de correo utilizando el protocolo SMTP, enviar un mensaje de correo electrónico a un destinatario (por ejemplo, un amigo) a través del servidor de correo y, finalmente, cerrar la conexión TCP con el servidor de correo.

Para esta tarea, el sitio web complementario proporciona el código esqueleto para su cliente. Su trabajo consiste en completar el código y probar su cliente enviando correos electrónicos a distintas cuentas de usuario. También puede probar a enviar a través de distintos servidores (por ejemplo, a través de un servidor de correo de Google y a través del servidor de correo de su universidad).

### Tarea 4: Proxy web

En esta tarea desarrollará un *proxy* web. Cuando su *proxy* recibe de un navegador una petición HTTP de un objeto, genera una nueva petición HTTP para el mismo objeto y la envía al servidor de origen. Cuando el *proxy* recibe la respuesta HTTP correspondiente con el objeto desde el servidor de origen, crea una nueva respuesta HTTP, incluyendo el objeto, y la envía al cliente.

Para esta tarea, el sitio web complementario proporciona el código esqueleto para el servidor *proxy*. Su trabajo consiste en completar el código y luego probarlo haciendo que diferentes navegadores soliciten objetos web a través de su *proxy*.

## Laboratorio de Wireshark: HTTP

Tras haber dado nuestros primeros pasos con el analizador de paquetes (*packet sniffer*) Wireshark en el Laboratorio 1, estamos listos para usar Wireshark con el fin de investigar los protocolos en funcionamiento. En este laboratorio exploraremos varios aspectos del protocolo HTTP: la interacción básica GET/respuesta, los formatos de los mensajes HTTP, la recuperación de archivos HTML grandes, la recuperación de archivos HTML con URL incrustadas, las conexiones persistentes y no persistentes, y la autenticación y seguridad HTTP.

Como ocurre con todos los laboratorios de Wireshark, la descripción completa de este laboratorio está disponible en el sitio web de este libro, `www.pearsonhighered.com/cs-resources`.

## Laboratorio de Wireshark: DNS

En este laboratorio examinamos más de cerca el lado cliente del DNS, el protocolo que traduce los nombres de *host* de Internet en direcciones IP. Recuerde de la Sección 2.5 que el papel del cliente en el DNS es relativamente sencillo: un cliente envía una consulta a su servidor DNS local y recibe una respuesta de vuelta. Mucho puede ocurrir entre bastidores, invisible para los clientes DNS, mientras los servidores DNS jerárquicos se comunican entre sí para resolver de forma recursiva o iterativa la consulta DNS del cliente. Sin embargo, desde el punto de vista del cliente DNS, el protocolo es bastante simple: se formula una consulta al servidor DNS local y se recibe una respuesta desde ese servidor. En este laboratorio observamos el DNS en acción.

Como ocurre con todos los laboratorios de Wireshark, la descripción completa de este laboratorio está disponible en el sitio web de este libro, `www.pearsonhighered.com/cs-resources`.

## Entrevista con... Tim Berners-Lee

> [!quote] Entrevista: Tim Berners-Lee
> Sir Tim Berners-Lee es conocido como el inventor de la World Wide Web. En 1989, mientras trabajaba como investigador (*fellow*) en el CERN, propuso un sistema de gestión de información distribuido basado en Internet que incluía la versión original del protocolo HTTP. Ese mismo año implementó con éxito su diseño en un cliente y un servidor. Recibió el Premio Turing 2016 por «inventar la World Wide Web, el primer navegador web y los protocolos y algoritmos fundamentales que permitieron escalar a la Web». Es cofundador de la World Wide Web Foundation y actualmente es *Professorial Fellow* de Ciencias de la Computación en la Universidad de Oxford y profesor en el CSAIL del MIT.
>
> **Originalmente estudió física. ¿En qué se parecen las redes a la física?**
>
> Cuando estudias física, imaginas qué reglas de comportamiento a una escala muy pequeña podrían dar lugar al mundo a gran escala tal como lo vemos. Cuando diseñas un sistema global como la Web, intentas inventar reglas de comportamiento de páginas web, enlaces y demás elementos que puedan crear, a gran escala, un mundo grande tal como nos gustaría que fuera. Uno es análisis y el otro síntesis, pero son muy similares.
>
> **¿Qué le influyó para especializarse en redes?**
>
> Después de mi licenciatura en física, las empresas de investigación en telecomunicaciones parecían ser los lugares más interesantes. El microprocesador acababa de aparecer, y las telecomunicaciones estaban pasando muy rápidamente de la lógica cableada fija a sistemas basados en microprocesadores. Era muy emocionante.
>
> **¿Cuál es la parte más desafiante de su trabajo?**
>
> Cuando dos grupos discrepan fuertemente sobre algo, pero al final quieren alcanzar un objetivo común, descubrir qué quiere decir exactamente cada uno y dónde están los malentendidos puede resultar muy exigente. El presidente de cualquier grupo de trabajo lo sabe. Sin embargo, esto es lo que hace falta para avanzar hacia el consenso a gran escala.
>
> **¿Qué personas le han inspirado profesionalmente?**
>
> Mis padres, que estuvieron involucrados en los primeros días de la informática, me transmitieron la fascinación por toda la materia. Mike Sendall y Peggie Rimmer, para quienes trabajé en diversas etapas en el CERN, se encuentran entre las personas que me enseñaron y me animaron. Más adelante aprendí a admirar a quienes, incluidos Vannevar Bush, Doug Engelbart y Ted Nelson, habían tenido sueños similares en su época, pero no habían contado con el beneficio de la existencia de los PC e Internet para poder hacerlos realidad.

---

[← Problemas y preguntas de repaso](09%20-%20Problemas%20y%20preguntas%20de%20repaso.md) | [Índice Cap. 2](00%20-%20Cap%C3%ADtulo%202%20-%20Capa%20de%20aplicaci%C3%B3n.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Capítulo 3 →](../Cap03/00%20-%20Cap%C3%ADtulo%203%20-%20Capa%20de%20transporte.md)
