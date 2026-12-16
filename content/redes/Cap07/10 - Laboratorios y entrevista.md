---
title: "7.10 Laboratorios y entrevista"
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 7
section: "7.10"
tags:
  - redes
  - kurose-ross
  - capitulo-7
---

# 7.10 Laboratorios y entrevista

[← Problemas y preguntas de repaso](09%20-%20Problemas%20y%20preguntas%20de%20repaso.md) | [Índice Cap. 7](00%20-%20Cap%C3%ADtulo%207%20-%20Redes%20inal%C3%A1mbricas%20y%20m%C3%B3viles.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Capítulo 8 →](../Cap08/00%20-%20Cap%C3%ADtulo%208%20-%20Seguridad%20en%20redes%20de%20computadoras.md)

## Laboratorio de Wireshark: WiFi

En el sitio web de este libro de texto, `www.pearsonhighered.com/cs-resources`, también reflejado en el sitio web para instructores, `http://gaia.cs.umass.edu/kurose_ross`, encontrarás un laboratorio de Wireshark para este capítulo que captura y estudia los *frames* 802.11 intercambiados entre un portátil inalámbrico y un punto de acceso (*access point*).

## Entrevista a Deborah Estrin

> [!info] Perfil biográfico: Deborah Estrin
> Deborah Estrin es profesora de Ciencias de la Computación y decana asociada de Impacto en Cornell Tech en la ciudad de Nueva York, y profesora de Salud Pública en Weill Cornell Medical College. Obtuvo su doctorado (*Ph.D.*, 1985) en Ciencias de la Computación por el M.I.T. y su licenciatura (*B.S.*, 1980) por la UC Berkeley. Las primeras investigaciones de Estrin se centraron en el diseño de protocolos de red, incluidos el enrutamiento *multicast* y el enrutamiento interdominio. En 2002, Estrin fundó en la UCLA el centro financiado por la NSF *Center for Embedded Networked Sensing* (CENS, `http://cens.ucla.edu`). CENS impulsó nuevas áreas de investigación multidisciplinaria en sistemas informáticos, desde redes de sensores para monitorización ambiental hasta sensado participativo y salud móvil. Tal como describió en su charla TEDMED de 2013, explora cómo las personas pueden beneficiarse de los subproductos de datos ubicuos procedentes de interacciones digitales y de IoT para la gestión de la salud y la vida cotidiana. La profesora Estrin es miembro electo de la *American Academy of Arts and Sciences* (2007), la *National Academy of Engineering* (2009) y la *National Academy of Medicine* (2019). Es *Fellow* del IEEE, ACM y AAAS. Fue seleccionada como la primera *ACM-W Athena Lecturer* (2006), galardonada con el premio *Women of Vision Award for Innovation* del Anita Borg Institute (2007), incorporada al salón de la fama de WITI (2008), recibió doctorados *honoris causa* por la EPFL (2008) y la Universidad de Uppsala (2011), y fue seleccionada como *MacArthur Fellow* (2018).

**Describe algunos de los proyectos más apasionantes en los que has trabajado a lo largo de tu carrera. ¿Cuáles fueron los mayores desafíos?**

> [!quote]
> A mediados de los años noventa, en USC e ISI, tuve la enorme suerte de trabajar con figuras como Steve Deering, Mark Handley y Van Jacobson en el diseño de protocolos de enrutamiento *multicast* (en particular, PIM). Intenté trasladar muchas de las lecciones de diseño arquitectónico del *multicast* al diseño de matrices de monitorización ecológica, donde por primera vez empecé a tomarme realmente en serio las aplicaciones y la investigación multidisciplinaria. La necesidad de innovar conjuntamente en el ámbito social y en el tecnológico es lo que tanto me interesa de mi área de investigación más reciente, la salud móvil. Los desafíos en el enrutamiento *multicast*, el sensado ambiental y la salud móvil son tan diversos como los propios dominios de los problemas, pero lo que tienen en común es la necesidad de mantener los ojos abiertos para saber si tenemos la definición correcta del problema a medida que iteramos entre diseño y despliegue, prototipo y piloto. Ninguno de estos eran problemas que pudieran resolverse únicamente de forma analítica, ni mediante simulación ni siquiera en experimentos construidos en laboratorio. Desafiaron nuestra capacidad de conservar arquitecturas limpias en presencia de problemas y contextos complejos, y requirieron una amplia colaboración.

**¿Qué cambios e innovaciones ves que están ocurriendo en las redes inalámbricas y la movilidad de cara al futuro?**

> [!quote]
> En una edición anterior de esta entrevista dije que nunca he puesto mucha fe en predecir el futuro, pero sí llegué a especular que podríamos ver el fin de los teléfonos básicos (*feature phones*, es decir, aquellos que no son programables y se usan únicamente para voz y mensajes de texto) a medida que los *smartphones* se volvieran cada vez más potentes y pasaran a ser el principal punto de acceso a Internet para muchas personas; y ahora, no tantos años después, ese es claramente el caso. También predije que veríamos la proliferación continua de tarjetas SIM integradas (*embedded SIMs*) mediante las cuales todo tipo de dispositivos tienen la capacidad de comunicarse a través de la red celular a bajas tasas de datos. Aunque eso ha ocurrido, vemos muchos dispositivos y elementos del «Internet de las Cosas» (*Internet of Things*, IoT) que utilizan WiFi integrado y otras formas de conectividad de menor consumo y menor alcance hacia concentradores locales (*local hubs*). En aquel momento no anticipé el surgimiento de un gran mercado de *wearables* de consumo ni de agentes de voz interactivos como Siri y Alexa. Para cuando se publique la próxima edición, espero una amplia proliferación de aplicaciones personales que aprovechen datos procedentes de IoT y otras trazas digitales.

**¿Hacia dónde ves el futuro de las redes e Internet?**

> [!quote]
> De nuevo, creo que es útil mirar tanto hacia atrás como hacia adelante. Anteriormente comenté que los esfuerzos en datos nombrados (*named data*) y redes definidas por software (*software-defined networking*, SDN) emergerían para crear una infraestructura más manejable, evolutiva y rica y, en términos más generales, representarían el desplazamiento del papel de la arquitectura hacia niveles más altos de la pila. En los comienzos de Internet, la arquitectura estaba en la capa 4 y por debajo, mientras que las aplicaciones eran más aisladas o monolíticas, situadas encima. Ahora los datos y la analítica dominan el transporte. La adopción de SDN (que me alegró muchísimo ver introducida en la séptima edición de este libro) ha superado con creces todo lo que yo había anticipado. Dicho esto, han surgido nuevos desafíos desde las capas superiores de la pila. Los sistemas y servicios basados en aprendizaje automático (*Machine Learning*) favorecen la escala, especialmente cuando dependen de la interacción continua del usuario (clics) para su viabilidad financiera. El ecosistema de información resultante se ha vuelto mucho más monolítico que en décadas anteriores. Esto representa un desafío para las redes, para Internet y, francamente, para nuestra sociedad.

**¿Qué personas te inspiraron profesionalmente?**

> [!quote]
> Hay tres personas que me vienen a la mente. Primero, Dave Clark, el ingrediente secreto y héroe poco reconocido de la comunidad de Internet. Tuve la suerte de estar presente en los primeros días para verlo actuar como el «principio organizador» del IAB y de la gobernanza de Internet; el sacerdote del consenso aproximado y el código en ejecución (*rough consensus and running code*). Segundo, Scott Shenker, por su brillantez intelectual, integridad y persistencia. Me esfuerzo por alcanzar, aunque rara vez lo logro, su claridad a la hora de definir problemas y soluciones. Siempre es la primera persona a la que escribo por correo electrónico para pedir consejo sobre asuntos grandes y pequeños. Tercero, mi hermana Judy Estrin, quien tuvo la creatividad y el compromiso de dedicar la primera mitad de su carrera a llevar ideas y conceptos al mercado, y que ahora tiene la valentía de estudiar, escribir y asesorar sobre cómo reconstruirlo para respaldar una democracia más saludable.

**¿Cuáles son tus recomendaciones para los estudiantes que desean hacer carrera en ciencias de la computación y redes?**

> [!quote]
> En primer lugar, construyan una base sólida en su formación académica, equilibrada con toda y cada una de las experiencias laborales en el mundo real que puedan conseguir. Al buscar un entorno de trabajo, busquen oportunidades en áreas de problemas que realmente les importen y con equipos inteligentes de los que puedan aprender y con los que puedan trabajar para construir cosas que importen.

---
[← Problemas y preguntas de repaso](09%20-%20Problemas%20y%20preguntas%20de%20repaso.md) | [Índice Cap. 7](00%20-%20Cap%C3%ADtulo%207%20-%20Redes%20inal%C3%A1mbricas%20y%20m%C3%B3viles.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Capítulo 8 →](../Cap08/00%20-%20Cap%C3%ADtulo%208%20-%20Seguridad%20en%20redes%20de%20computadoras.md)
