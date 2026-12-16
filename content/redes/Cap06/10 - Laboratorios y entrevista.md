---
title: "6.10 Laboratorios y entrevista"
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 6
section: "6.10"
tags:
  - redes
  - kurose-ross
  - capitulo-6
---

# 6.10 Laboratorios y entrevista

[← Problemas y preguntas de repaso](09%20-%20Problemas%20y%20preguntas%20de%20repaso.md) | [Índice Cap. 6](00%20-%20Cap%C3%ADtulo%206%20-%20Capa%20de%20enlace%20y%20redes%20LAN.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Capítulo 7 →](../Cap07/00%20-%20Cap%C3%ADtulo%207%20-%20Redes%20inal%C3%A1mbricas%20y%20m%C3%B3viles.md)

## Laboratorios de Wireshark: Ethernet 802.3

En el sitio web complementario de este libro de texto, `http://www.pearsonhighered.com/cs-resources/`, encontrarás un laboratorio de Wireshark que examina el funcionamiento del protocolo IEEE 802.3 y el formato de *frame* en Wireshark. Un segundo laboratorio de Wireshark analiza trazas de paquetes capturadas en un escenario de red doméstica.

## Entrevista a Albert Greenberg

> [!info] Perfil biográfico: Albert Greenberg
> Albert Greenberg es vicepresidente corporativo de Azure Networking en Microsoft. Dirige el desarrollo del equipo de Azure Networking, responsable de la I+D en redes de Microsoft dentro y entre *data centers* y sitios de borde (*edge sites*); redes globales terrestres y submarinas; redes ópticas; descargas (*offloads*) en FPGA y SmartNIC; redes de acceso y nube híbrida; redes de *host* y virtualización de red; balanceadores de carga de aplicaciones y dispositivos virtuales de red; servicios de red y analítica; servicios de seguridad; redes de contenedores; redes de distribución de contenido (CDN); redes de borde, incluyendo aceleración de aplicaciones y 5G, y redes propias de primera parte (*first party networks*). Para afrontar los retos de agilidad y calidad que conlleva la escala en la nube, su equipo ha desarrollado y adoptado hardware personalizado, aprendizaje automático (*machine learning*) y código abierto (*open source*). Albert se trasladó a Microsoft en 2007 para innovar en la nube y llevar las redes al *host* (virtualización de red), ideas que aparecieron, entre muchos otros trabajos, en su artículo sobre VL2 y que hoy sustentan las redes en la nube.
>
> Antes de incorporarse a Microsoft, Albert trabajó en Bell Labs y AT&T Labs como *AT&T Fellow*. Ayudó a construir los sistemas y herramientas que operan las redes de AT&T y fue pionero en la arquitectura y los sistemas que sientan las bases de las redes definidas por software (SDN). Posee un título de *AB* en Matemáticas por el Dartmouth College y un doctorado (*PhD*) en Ciencias de la Computación por la Universidad de Washington.
>
> Albert es miembro de la National Academy of Engineering y *ACM Fellow*. Ha recibido el premio IEEE Koji Kobayashi Computer and Communication Award, el premio ACM SIGCOMM Award y los premios ACM SIGCOMM y SIGMETRICS *Test of Time* por sus artículos. Albert y su esposa Kathryn son orgullosos padres de cuatro hijas. Creció en Nueva Orleans. Aunque los Seattle Seahawks son su equipo, no puede desprenderse de su cariño por los Saints.

**¿Qué te llevó a especializarte en redes?**

> [!quote]
> Siempre me ha gustado resolver problemas del mundo real y también me han gustado las matemáticas. Descubrí que el campo de las redes tiene muchísimo espacio y alcance para hacer ambas cosas. Esa combinación me resultaba muy atractiva. Mientras realizaba el doctorado en la Universidad de Washington, me beneficié de la influencia de Ed Lazowska en la parte de sistemas, y de Richard Ladner y Martin Tompa en la parte matemática y teórica. Uno de mis proyectos de curso del máster consistió en lograr que dos máquinas del *mismo* fabricante hablaran entre sí. ¡Ahora parece que no puedes *evitar* que las máquinas se comuniquen!

**¿Tienes algún consejo para los estudiantes que entran en el campo de las redes e Internet?**

> [!quote]
> El rostro de las redes está cambiando. Se está convirtiendo en un entorno muy diverso, inclusivo y abierto. Lo digo en dos sentidos. Primero, veremos mucha más diversidad entre nuestros desarrolladores e investigadores de redes, incluyendo mujeres y otros grupos subrepresentados en la tecnología. Estoy orgulloso de la diversidad e inclusividad del equipo en Microsoft, y de mis equipos anteriores en AT&T. La diversidad nos hace más resilientes, más capaces de adaptarnos al cambio y hace que nuestras decisiones sean mejores. Segundo, se puede aportar una gran diversidad de habilidades e intereses técnicos al ámbito de las redes. Esos intereses pueden estar en la arquitectura, los lenguajes de programación, la óptica, los métodos formales, la ciencia de datos, la IA o en el diseño de sistemas fiables y tolerantes a fallos. Los sistemas de código abierto están teniendo un impacto enorme. SONiC, una iniciativa de código abierto basada en Linux para sistemas operativos de red, es un gran ejemplo. Leed este libro y aportad todo vuestro conjunto de habilidades, experiencia y conocimientos para crear las redes del futuro. SDN y la desagregación aportan diversidad y apertura. Es sumamente apasionante.

**¿Puedes describir uno o dos de los proyectos más emocionantes en los que hayas trabajado durante tu carrera? ¿Cuáles fueron los mayores desafíos?**

> [!quote]
> La nube es, con diferencia, lo más grande que ha surgido en mucho tiempo. Los desafíos allí superan con creces otros retos de sistemas en los que he trabajado, en parte porque la nube incorpora muchísimos aspectos de los sistemas. Los escenarios de la nube llevan al extremo el desafío de las redes. La tecnología de redes tradicional es solo una parte de ello; hoy en día, en la práctica, hay sistemas operativos y sistemas distribuidos, arquitectura, rendimiento, seguridad, fiabilidad, aprendizaje automático, ciencia de datos y gestión: toda la pila completa. Si antes solíamos pensar en estas áreas individuales como «jardines», podemos pensar en la nube como una «granja» formada por todos estos maravillosos jardines. Y las preocupaciones operativas de diseñar, monitorizar y gestionar un sistema ultrafiable a escala global son cruciales, ya que la nube proporciona una infraestructura de importancia crítica para gobiernos, industria, educación y más. Todo ello tiene que ser sólido como una roca; tiene que ser seguro; tiene que ser digno de confianza. El software es, por supuesto, clave para monitorizar y gestionar eficazmente una nube tan masiva. Aquí, SDN desempeña el papel central en la gestión y el aprovisionamiento a escala, creando, en esencia, un *data center* definido por software. El software también nos permite innovar rápidamente.

**¿Cómo imaginas el futuro de las redes y de Internet? ¿Qué grandes desafíos u obstáculos crees que hay por delante en su desarrollo, particularmente en las áreas de redes de *data centers* y redes de borde (*edge networks*)?**

> [!quote]
> Ya he hablado de la nube, y estamos apenas, digamos, al 10 % de su evolución. Aun así, está claro que la división del trabajo en el sistema de extremo a extremo (*end-to-end*) será una cuestión cada vez más importante. ¿Cuánta computación y almacenamiento ocurrirá en la aplicación y en el *host* final? ¿Cuánto ocurrirá en componentes de la nube en el «borde» (*edge*) de la red, en o cerca del *host* final o contenedor? ¿Y cuánto ocurrirá en los propios *data centers*? ¿Cómo se orquestará todo esto? Veremos cómo la computación en la nube se acerca cada vez más al borde y veremos un crecimiento «horizontal» —un ecosistema más rico de computación/datos/redes de extremo a extremo— no solo crecimiento dentro de un *data center*. Esta será un área de gran innovación. La tecnología inalámbrica 5G será una parte importante de esta combinación.

**¿Quién te ha inspirado profesionalmente?**

> [!quote]
> He aprendido muchísimo, tanto en Microsoft como en AT&T, de los clientes y de la operación en producción (*live site*). Interactuar con ingenieros me inspira, por su pasión por el desarrollo (*dev*) y las operaciones (*dev-ops*) de todo el ciclo de vida (desde la invención hasta el desarrollo, el despliegue y la retirada final) de servicios y sistemas operativos. Estas son las personas que conocen la arquitectura y los sistemas de principio a fin, al dedillo. Es estupendo trabajar con ellos y tienen muchísima perspectiva, experiencia y conocimiento que compartir, ya sea en Azure Cloud de Microsoft o, antes en mi carrera, en las redes de AT&T. También me ha encantado trabajar con los investigadores que han establecido algunos de los principios que subyacen al diseño y la gestión de estos sistemas a gran escala.

---
[← Problemas y preguntas de repaso](09%20-%20Problemas%20y%20preguntas%20de%20repaso.md) | [Índice Cap. 6](00%20-%20Cap%C3%ADtulo%206%20-%20Capa%20de%20enlace%20y%20redes%20LAN.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Capítulo 7 →](../Cap07/00%20-%20Cap%C3%ADtulo%207%20-%20Redes%20inal%C3%A1mbricas%20y%20m%C3%B3viles.md)
