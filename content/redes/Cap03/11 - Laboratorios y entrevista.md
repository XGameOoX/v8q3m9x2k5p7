---
title: "Laboratorios y entrevista"
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 3
section: "3.11"
tags:
  - redes
  - kurose-ross
  - capitulo-3
---

# Laboratorios y entrevista

[← Problemas y preguntas de repaso](10%20-%20Problemas%20y%20preguntas%20de%20repaso.md) | [Índice Cap. 3](00%20-%20Cap%C3%ADtulo%203%20-%20Capa%20de%20transporte.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Capítulo 4 →](../Cap04/00%20-%20Cap%C3%ADtulo%204%20-%20Capa%20de%20red%20plano%20de%20datos.md)

## Tareas de programación

### Implementación de un protocolo de transporte fiable

En esta tarea de programación de laboratorio escribirá el código de envío y recepción de nivel de transporte para implementar un protocolo sencillo de transferencia fiable de datos. Existen dos versiones de este laboratorio: la versión del protocolo de bit alternante (*alternating-bit-protocol*) y la versión GBN (*Go-Back-N*). Este laboratorio resultará muy entretenido: su implementación diferirá muy poco de lo que se requeriría en una situación del mundo real.

Dado que probablemente no disponga de máquinas independientes (con un sistema operativo que pueda modificar), su código tendrá que ejecutarse en un entorno de hardware/software simulado. Sin embargo, la interfaz de programación proporcionada a sus rutinas —el código que invocaría a sus entidades desde arriba y desde abajo— es muy cercana a lo que se hace en un entorno UNIX real. (De hecho, las interfaces de software descritas en esta tarea de programación son mucho más realistas que los emisores y receptores con bucles infinitos que describen muchos textos). También se simula la detención e inicio de temporizadores (*timers*), y las interrupciones de temporizador activarán su rutina de manejo de temporizadores.

El enunciado completo del laboratorio, así como el código que necesitará compilar junto con su propio código, están disponibles en el sitio web de este libro: `www.pearsonhighered.com/cs-resources`.

## Laboratorio de Wireshark: Exploración de TCP

En este laboratorio utilizará su navegador web para acceder a un archivo desde un servidor web. Al igual que en laboratorios anteriores de Wireshark, usará Wireshark para capturar los paquetes que llegan a su computadora. A diferencia de los laboratorios previos, *también* podrá descargar una traza de paquetes legible por Wireshark desde el servidor web del que descargó el archivo. En esta traza del servidor encontrará los paquetes que fueron generados por su propio acceso al servidor web. Analizará las trazas del lado cliente y del lado servidor para explorar distintos aspectos de TCP. En particular, evaluará el rendimiento de la conexión TCP entre su computadora y el servidor web. Rastreará el comportamiento de la ventana de TCP e inferirá pérdida de paquetes, retransmisión, comportamiento del control de flujo y control de congestión, y tiempo de ida y vuelta (*RTT*) estimado.

Como ocurre con todos los laboratorios de Wireshark, la descripción completa de este laboratorio está disponible en el sitio web de este libro, `www.pearsonhighered.com/cs-resources`.

## Laboratorio de Wireshark: Exploración de UDP

En este breve laboratorio realizará una captura y análisis de paquetes de su aplicación favorita que utilice UDP (por ejemplo, DNS o una aplicación multimedia como Skype). Como aprendimos en la Sección 3.3, UDP es un protocolo de transporte sencillo y sin adornos. En este laboratorio investigará los campos de cabecera del segmento UDP, así como el cálculo de la suma de comprobación (*checksum*).

Como ocurre con todos los laboratorios de Wireshark, la descripción completa de este laboratorio está disponible en el sitio web de este libro, `www.pearsonhighered.com/cs-resources`.

## Entrevista con... Van Jacobson

> [!quote] Entrevista: Van Jacobson
> Van Jacobson trabaja en Google y anteriormente fue *Research Fellow* en PARC. Antes de eso, fue cofundador y *Chief Scientist* de Packet Design. Previamente, fue *Chief Scientist* en Cisco. Antes de incorporarse a Cisco, dirigió el Network Research Group en el Lawrence Berkeley National Laboratory y enseñó en UC Berkeley y Stanford. Van recibió el premio ACM SIGCOMM en 2001 por su destacada trayectoria y contribución al campo de las redes de comunicación, y el premio IEEE Kobayashi en 2002 por «contribuir a la comprensión de la congestión de red y desarrollar mecanismos de control de congestión que permitieron el escalado exitoso de Internet». Fue elegido miembro de la Academia Nacional de Ingeniería de EE. UU. (U.S. National Academy of Engineering) en 2004.
>
> **Por favor, describa uno o dos de los proyectos más apasionantes en los que haya trabajado durante su carrera. ¿Cuáles fueron los mayores desafíos?**
>
> La escuela nos enseña muchas maneras de encontrar respuestas. En todo problema interesante en el que he trabajado, el desafío ha sido encontrar la pregunta correcta. Cuando Mike Karels y yo empezamos a analizar la congestión en TCP, pasamos meses observando protocolos y trazas de paquetes preguntándonos: «¿Por qué está fallando?». Un día, en la oficina de Mike, uno de los dos dijo: «La razón por la que no logro averiguar por qué falla es porque no entiendo cómo pudo funcionar en primer lugar». Esa resultó ser la pregunta correcta y nos obligó a descubrir el mecanismo de *ack clocking* que hace que TCP funcione. Después de eso, el resto fue sencillo.
>
> **En términos más generales, ¿hacia dónde ve el futuro de las redes e Internet?**
>
> Para la mayoría de las personas, la Web es Internet. Los expertos en redes sonreímos con cortesía porque sabemos que la Web es una aplicación que se ejecuta sobre Internet, pero ¿y si tienen razón? Internet trata sobre habilitar conversaciones entre pares de *hosts*. La Web trata sobre la producción y el consumo distribuidos de información. La «propagación de información» es una visión muy general de la comunicación, de la cual la «conversación entre pares» es un subconjunto diminuto. Necesitamos movernos hacia ese marco más amplio. Hoy en día, las redes tratan los medios de difusión (radios, PON, etc.) fingiendo que son un cable punto a punto. Eso es enormemente ineficiente. En todo el mundo se intercambian terabits por segundo de datos mediante memorias USB o teléfonos inteligentes, pero no sabemos cómo tratar eso como «redes». Los ISP están ocupados instalando cachés y CDN para distribuir vídeo y audio de forma escalable. El almacenamiento en caché es una parte necesaria de la solución, pero no hay nada en las redes actuales —desde la Teoría de la Información, de Colas o de Tráfico hasta las especificaciones de los protocolos de Internet— que nos diga cómo diseñarlo y desplegarlo. Creo y espero que, en los próximos años, las redes evolucionen para abarcar esa visión mucho más amplia de la comunicación que subyace a la Web.
>
> **¿Qué personas le inspiraron profesionalmente?**
>
> Cuando estaba en la escuela de posgrado, Richard Feynman nos visitó y dio un coloquio. Habló sobre una parte de la teoría cuántica con la que yo había estado luchando todo el semestre, y su explicación fue tan sencilla y lúcida que lo que había sido un galimatías incomprensible para mí se volvió obvio e inevitable. Esa capacidad de ver y transmitir la simplicidad que subyace a nuestro complejo mundo me parece un don raro y maravilloso.
>
> **¿Cuáles son sus recomendaciones para los estudiantes que desean hacer carrera en ciencias de la computación y redes?**
>
> Es un campo maravilloso: las computadoras y las redes probablemente hayan tenido más impacto en la sociedad que cualquier invención desde el libro. Las redes consisten fundamentalmente en conectar cosas, y estudiarlas ayuda a establecer conexiones intelectuales: el forrajeo de las hormigas y las danzas de las abejas demuestran el diseño de protocolos mejor que los RFC; los atascos de tráfico o la gente saliendo de un estadio lleno son la esencia de la congestión; y los estudiantes buscando vuelos de regreso a la universidad tras una tormenta de nieve después de Acción de Gracias son el núcleo del enrutamiento dinámico. Si te interesan muchas cosas y quieres generar un impacto, es difícil imaginar un campo mejor.

---

[← Problemas y preguntas de repaso](10%20-%20Problemas%20y%20preguntas%20de%20repaso.md) | [Índice Cap. 3](00%20-%20Cap%C3%ADtulo%203%20-%20Capa%20de%20transporte.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Capítulo 4 →](../Cap04/00%20-%20Cap%C3%ADtulo%204%20-%20Capa%20de%20red%20plano%20de%20datos.md)
