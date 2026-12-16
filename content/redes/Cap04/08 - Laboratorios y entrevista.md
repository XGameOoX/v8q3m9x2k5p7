---
title: "Laboratorios y entrevista"
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 4
section: "4.8"
tags:
  - redes
  - kurose-ross
  - capitulo-4
---

# Laboratorios y entrevista

[← Problemas y preguntas de repaso](07%20-%20Problemas%20y%20preguntas%20de%20repaso.md) | [Índice Cap. 4](00%20-%20Cap%C3%ADtulo%204%20-%20Capa%20de%20red%20plano%20de%20datos.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Capítulo 5 →](../Cap05/00%20-%20Cap%C3%ADtulo%205%20-%20Capa%20de%20red%20plano%20de%20control.md)

## Laboratorio de Wireshark: IP

En el sitio web de este libro de texto, `www.pearsonhighered.com/cs-resources`, encontrarás una práctica de laboratorio de Wireshark que examina el funcionamiento del protocolo IP y, en particular, el formato del datagrama IP.

## Entrevista con... Vinton G. Cerf

> [!quote] Entrevista: Vinton G. Cerf
> Vinton G. Cerf ocupa el cargo de *Vice President and Chief Internet Evangelist* en Google desde 2005. Anteriormente trabajó durante más de 15 años en MCI en diversos puestos, culminando su trayectoria allí como *Senior Vice President for Technology Strategy*. Es ampliamente conocido como codiseñador de los protocolos TCP/IP y de la arquitectura de Internet. Durante su etapa entre 1976 y 1982 en la Agencia de Proyectos de Investigación Avanzados de Defensa de EE. UU. (DARPA, *US Department of Defense Advanced Research Projects Agency*), desempeñó un papel clave liderando el desarrollo de Internet y de técnicas de comunicación por paquetes y seguridad relacionadas con Internet. Recibió la Medalla Presidencial de la Libertad de EE. UU. (*US Presidential Medal of Freedom*) en 2005 y la Medalla Nacional de Tecnología de EE. UU. (*US National Medal of Technology*) en 1997. Posee una licenciatura (*BS*) en Matemáticas por la Universidad de Stanford y una maestría (*MS*) y un doctorado (*PhD*) en Ciencias de la Computación por la UCLA.
>
> **¿Qué le llevó a especializarse en redes?**
>
> Trabajaba como programador en la UCLA a finales de la década de 1960. Mi puesto estaba financiado por la Agencia de Proyectos de Investigación Avanzados de Defensa de EE. UU. (entonces llamada ARPA y ahora DARPA). Trabajaba en el laboratorio del profesor Leonard Kleinrock, en el Network Measurement Center de la recién creada ARPANet. El primer nodo de la ARPANet se instaló en la UCLA el 1 de septiembre de 1969. Yo era responsable de programar una computadora que se utilizaba para capturar información de rendimiento sobre la ARPANet y reportar esa información para compararla con modelos matemáticos y predicciones sobre el rendimiento de la red.
>
> Varios de los otros estudiantes de posgrado y yo recibimos la responsabilidad de trabajar en los llamados protocolos de nivel de *host* de la ARPANet: los procedimientos y formatos que permitirían a muchos tipos distintos de computadoras en la red interactuar entre sí. Fue una exploración fascinante hacia un mundo nuevo (para mí) de computación distribuida y comunicación.
>
> **¿Imaginó que IP llegaría a ser tan omnipresente como lo es hoy cuando diseñó el protocolo por primera vez?**
>
> Cuando Bob Kahn y yo trabajamos por primera vez en esto en 1973, creo que estábamos muy concentrados principalmente en la pregunta central: ¿cómo podemos hacer que redes heterogéneas de paquetes interoperen entre sí, asumiendo que en realidad no podemos cambiar las propias redes? Esperábamos encontrar una manera de permitir que una colección arbitraria de redes conmutadas por paquetes se interconectara de forma transparente, de modo que las computadoras *host* pudieran comunicarse de extremo a extremo sin tener que realizar ninguna traducción intermedia. Creo que sabíamos que estábamos tratando con una tecnología potente y expansible, pero dudo que tuviéramos una imagen clara de cómo sería el mundo con miles de millones de computadoras todas interconectadas en Internet.
>
> **¿Qué vislumbra ahora para el futuro de las redes e Internet? ¿Qué grandes desafíos u obstáculos cree que esperan en su desarrollo?**
>
> Creo que la propia Internet y las redes en general seguirán proliferando. Ya existen miles de millones de dispositivos habilitados para Internet en la red, incluidos aparatos como teléfonos celulares, refrigeradores, asistentes digitales personales, servidores domésticos, televisores, así como el conjunto habitual de computadoras portátiles, servidores y demás. Entre los grandes desafíos se incluyen el soporte para la movilidad, la duración de la batería, la capacidad de los enlaces de acceso a la red y la capacidad de escalar el núcleo óptico de la red de forma ilimitada. La extensión interplanetaria de Internet es un proyecto que ya está muy avanzado en la NASA y en otras agencias espaciales. Todavía necesitamos añadir el direccionamiento IPv6 [128 bits] al formato de paquete original de IPv4 [direcciones de 32 bits]. ¡La lista es larga!
>
> **¿Quién le ha inspirado profesionalmente?**
>
> Mi colega Bob Kahn; mi director de tesis, Gerald Estrin; mi mejor amigo, Steve Crocker (¡nos conocimos en la escuela secundaria y él me introdujo en las computadoras en 1960!); y los miles de ingenieros que continúan haciendo evolucionar Internet hoy en día.
>
> **¿Tiene algún consejo para los estudiantes que ingresan en el campo de las redes e Internet?**
>
> Piensen más allá de las limitaciones de los sistemas existentes: imaginen lo que podría ser posible; pero luego hagan el trabajo duro de descubrir cómo llegar hasta allí partiendo del estado actual de las cosas. Atrévanse a soñar. La «Internet de las Cosas» (*Internet of Things*) es la próxima gran fase de expansión de Internet. La seguridad, la privacidad, la fiabilidad y la autonomía requieren atención. La extensión interplanetaria de la Internet terrestre comenzó como un diseño especulativo, pero se está convirtiendo en una realidad. Puede llevar décadas implementarlo, misión tras misión, pero parafraseando: «El alcance de una persona debe superar lo que puede asir, ¿o para qué están los cielos?» (*"A man’s reach should exceed his grasp, or what are the heavens for?"*).

---

[← Problemas y preguntas de repaso](07%20-%20Problemas%20y%20preguntas%20de%20repaso.md) | [Índice Cap. 4](00%20-%20Cap%C3%ADtulo%204%20-%20Capa%20de%20red%20plano%20de%20datos.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Capítulo 5 →](../Cap05/00%20-%20Cap%C3%ADtulo%205%20-%20Capa%20de%20red%20plano%20de%20control.md)
