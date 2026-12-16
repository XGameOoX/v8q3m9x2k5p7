---
title: "Laboratorios y entrevista: Leonard Kleinrock"
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 1
section: "1.10"
tags:
  - redes
  - kurose-ross
  - capitulo-1
---

# Laboratorios y entrevista

[← Problemas y preguntas de repaso](09%20-%20Problemas%20y%20preguntas%20de%20repaso.md) | [Índice Cap. 1](00%20-%20Cap%C3%ADtulo%201%20-%20Redes%20de%20computadoras%20e%20Internet.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Capítulo 2 →](../Cap02/00%20-%20Cap%C3%ADtulo%202%20-%20Capa%20de%20aplicaci%C3%B3n.md)

## Laboratorio de Wireshark

> [!quote] Proverbio chino
> *«Dime y lo olvido. Muéstrame y lo recuerdo. Involúcrame y lo entiendo.»*

La comprensión de los protocolos de red a menudo puede profundizarse enormemente al verlos en acción e interactuar con ellos: observar la secuencia de mensajes intercambiados entre dos entidades de protocolo, ahondar en los detalles de su funcionamiento, hacer que los protocolos realicen ciertas acciones y observar dichas acciones y sus consecuencias. Esto puede hacerse en escenarios simulados o en un entorno de red real como Internet. Las animaciones interactivas del sitio Web del libro de texto adoptan el primer enfoque. En los laboratorios de Wireshark adoptaremos el segundo enfoque. Ejecutarás aplicaciones de red en varios escenarios utilizando una computadora en tu escritorio, en casa o en un laboratorio. Observarás los protocolos de red en tu computadora interactuando e intercambiando mensajes con entidades de protocolo que se ejecutan en otros lugares de Internet. Así, tú y tu computadora seréis parte integral de estos laboratorios en vivo. Observarás —y aprenderás— haciendo.

La herramienta básica para observar los mensajes intercambiados entre entidades de protocolo en ejecución se denomina **packet sniffer** (analizador o capturador de paquetes). Como sugiere su nombre, un *packet sniffer* copia de forma pasiva (*sniffs*) los mensajes que envía y recibe tu computadora; además, muestra el contenido de los distintos campos de protocolo de estos mensajes capturados. En la Figura 1.28 se muestra una captura de pantalla del *packet sniffer* Wireshark. Wireshark es un *packet sniffer* gratuito que se ejecuta en computadoras Windows, Linux/Unix y Mac. A lo largo del libro encontrarás laboratorios de Wireshark que te permitirán explorar varios de los protocolos estudiados en cada capítulo. En este primer laboratorio de Wireshark obtendrás e instalarás una copia de Wireshark, accederás a un sitio Web y capturarás y examinarás los mensajes de protocolo intercambiados entre tu navegador Web y el servidor Web.

![Figura 1.28. Captura de pantalla de Wireshark (reproducida con permiso de la Wireshark Foundation).](../assets/fig-1-28.png)

Regiones señaladas en la interfaz de la Figura 1.28 (de arriba hacia abajo):
- **Menús de comandos** (*Command menus*).
- **Listado de paquetes capturados** (*Listing of captured packets*).
- **Detalles de la cabecera del paquete seleccionado** (*Details of selected packet header*).
- **Contenido del paquete en hexadecimal y ASCII** (*Packet contents in hexadecimal and ASCII*).

Puedes encontrar todos los detalles sobre este primer laboratorio de Wireshark (incluidas las instrucciones sobre cómo obtener e instalar Wireshark) en el sitio Web `www.pearson.com/cs-resources`.

## Entrevista con... Leonard Kleinrock

> [!info] Perfil biográfico: Leonard Kleinrock
> Leonard Kleinrock es profesor de Ciencias de la Computación en la University of California, Los Angeles (UCLA). En 1969, su computadora en UCLA se convirtió en el primer nodo de Internet. Su creación de la teoría matemática de los principios del *packet switching* en 1961 se convirtió en la tecnología detrás de Internet. Obtuvo su título de B.E.E. (*Bachelor of Electrical Engineering*) en el City College of New York (CCNY) y su maestría y doctorado en Ingeniería Eléctrica en el MIT.

### ¿Qué te llevó a decidir especializarte en tecnología de redes e Internet?

Como estudiante de doctorado en el MIT en 1959, miré a mi alrededor y descubrí que la mayoría de mis compañeros investigaban en el área de la teoría de la información y la teoría de la codificación que había establecido el gran investigador Claude Shannon. Juzgué que él ya había resuelto la mayoría de los problemas importantes. Los problemas de investigación que quedaban eran difíciles y me parecían de menor trascendencia. Así que decidí adentrarme en un área nueva que nadie más hubiera concebido todavía. Afortunadamente, en el MIT estaba rodeado de muchas computadoras, y para mí era evidente que, tarde o temprano, esas máquinas necesitarían comunicarse entre sí. En aquel momento no existía una forma eficaz de que lo hicieran, y la solución a ese importante problema tendría un gran impacto. Tenía un enfoque para abordar ese problema, así que, para mi investigación doctoral, decidí crear una teoría matemática para modelar, evaluar, diseñar y optimizar redes de datos eficientes y fiables.

### ¿Cuál fue tu primer trabajo en la industria de la computación? ¿En qué consistió?

Asistí al turno nocturno en el CCNY de 1951 a 1957 para obtener mi licenciatura en ingeniería eléctrica. Durante el día trabajé primero como técnico y luego como ingeniero eléctrico en una pequeña empresa de electrónica industrial llamada *Photobell*. Allí introduje la tecnología digital en su línea de productos. Básicamente, utilizábamos dispositivos fotoeléctricos para detectar la presencia de ciertos objetos (cajas, personas, etc.), y el uso de un circuito conocido entonces como multivibrador biestable (*bistable multivibrator*) era justo lo que necesitábamos para llevar el procesamiento digital a ese campo de detección. Resulta que estos circuitos son los bloques fundamentales de las computadoras y hoy se conocen como *flip-flops* o conmutadores en la jerga actual.

### ¿Qué pasaba por tu mente cuando enviaste el primer mensaje *host-to-host* (de UCLA al Stanford Research Institute)?

Francamente, no teníamos idea de la importancia de aquel acontecimiento. No habíamos preparado un mensaje especial de trascendencia histórica, como hicieron tantos inventores del pasado (Samuel Morse con *«What hath God wrought»*, Alexander Graham Bell con *«Watson, come here! I want you»* o Neil Armstrong con *«That's one small step for a man, one giant leap for mankind»*). ¡Esos tipos eran *inteligentes*! Entendían los medios y las relaciones públicas. Todo lo que queríamos era demostrar nuestra capacidad para iniciar sesión de forma remota en la computadora del SRI. Así que tecleamos la «L», que se recibió correctamente, tecleamos la «o», que se recibió correctamente, y luego tecleamos la «g», ¡lo que hizo que la computadora *host* del SRI se bloqueara! De modo que resultó que nuestro mensaje fue el más corto y quizá el más profético de la historia, a saber: «Lo!» (como en *«Lo and behold!»*, «¡He aquí!»).

A principios de ese mismo año me habían citado en un comunicado de prensa de UCLA diciendo que, una vez que la red estuviera en marcha y funcionando, sería posible acceder a utilidades informáticas desde nuestros hogares y oficinas con tanta facilidad como accedemos a la electricidad y a la conectividad telefónica. Así que mi visión en aquel momento era que Internet sería ubicua, siempre activa, siempre disponible, que cualquiera con cualquier dispositivo podría conectarse desde cualquier ubicación y que sería invisible. Sin embargo, nunca imaginé que mi madre de 99 años usaría Internet al mismo tiempo que mi nieta de 5 años, ¡y de hecho lo hizo!

### ¿Cuál es tu visión para el futuro de las redes?

La parte fácil de la visión es predecir la *infraestructura* en sí misma. Preveo que veremos un despliegue considerable de dispositivos inalámbricos y móviles en espacios inteligentes para producir lo que me gusta denominar la *Internet Invisible* (*Invisible Internet*). Este paso nos permitirá salir del inframundo del ciberespacio hacia el mundo físico de los espacios inteligentes. Nuestros entornos (escritorios, paredes, vehículos, relojes, cinturones, uñas, cuerpos, etc.) cobrarán vida con tecnología mediante actuadores, sensores, lógica, procesamiento, almacenamiento, cámaras, micrófonos, altavoces, pantallas y comunicación. Esta tecnología integrada permitirá que nuestro entorno proporcione servicios IP dondequiera y cuandoquiera que los necesitemos. Cuando entre en una habitación, la habitación sabrá que he entrado. Podré comunicarme con mi entorno de manera natural, como en lenguaje hablado, háptica, gestos y, con el tiempo, mediante interfaces cerebro-Internet; mis peticiones generarán respuestas que me presentarán páginas Web desde pantallas en la pared, a través de mis gafas, en forma de voz, hologramas, etcétera. Mirando un poco más allá, veo un futuro de las redes que incluye los siguientes componentes clave adicionales. Veo agentes de software inteligentes y personalizados desplegados por toda la red cuya función es minar datos, actuar sobre esos datos, observar tendencias y ejecutar tareas de forma dinámica y adaptativa. Veo el despliegue de la tecnología *blockchain* proporcionando libros de contabilidad distribuidos irrefutables e inmutables, combinados con sistemas de reputación que otorgan credibilidad a los contenidos y a la funcionalidad. Veo que una cantidad considerablemente mayor del tráfico de red no será generada tanto por humanos, sino por los dispositivos integrados, los agentes de software inteligentes y los libros de contabilidad distribuidos. Veo grandes colecciones de sistemas autoorganizados controlando esta red vasta y rápida. Veo enormes cantidades de información viajando instantáneamente por esta red mientras esa información se somete a un procesamiento y filtrado gigantescos. La Internet Invisible será esencialmente un sistema nervioso global omnipresente. Veo todas estas cosas y más a medida que avanzamos de lleno por el siglo XXI.

La parte más difícil de la visión es predecir las *aplicaciones y servicios*, que nos han sorprendido sistemáticamente de maneras espectaculares (correo electrónico, tecnologías de búsqueda, la World Wide Web, blogs, redes *peer-to-peer*, redes sociales, contenido generado por usuarios, intercambio de música, fotos y vídeos, etc.). Estas aplicaciones han «surgido de la nada», de forma repentina, imprevista y explosiva. ¡Qué mundo tan maravilloso para que lo explore la próxima generación!

### ¿Qué personas te han inspirado profesionalmente?

Con diferencia, fue Claude Shannon, del MIT, un investigador brillante que tenía la capacidad de relacionar sus ideas matemáticas con el mundo físico de formas sumamente intuitivas. Fue un miembro extraordinario de mi comité de tesis doctoral.

### ¿Tienes algún consejo para los estudiantes que ingresan en el campo de las redes e Internet?

Internet y todo lo que habilita es una vasta nueva frontera, continuamente llena de desafíos asombrosos. Hay margen para una gran innovación. No te dejes limitar por la tecnología actual. Ve más allá, imagina lo que podría ser y luego hazlo realidad.

---

[← Problemas y preguntas de repaso](09%20-%20Problemas%20y%20preguntas%20de%20repaso.md) | [Índice Cap. 1](00%20-%20Cap%C3%ADtulo%201%20-%20Redes%20de%20computadoras%20e%20Internet.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Capítulo 2 →](../Cap02/00%20-%20Cap%C3%ADtulo%202%20-%20Capa%20de%20aplicaci%C3%B3n.md)
