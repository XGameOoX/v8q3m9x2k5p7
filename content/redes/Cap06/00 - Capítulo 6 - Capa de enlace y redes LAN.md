---
title: "Capítulo 6: Capa de enlace y redes LAN"
type: moc
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 6
section: "6.0"
tags:
  - redes
  - kurose-ross
  - capitulo-6
  - moc
---

# Capítulo 6: Capa de enlace y redes LAN

[← Capítulo 5](../Cap05/00%20-%20Cap%C3%ADtulo%205%20-%20Capa%20de%20red%20plano%20de%20control.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [6.1 Introducción a la capa de enlace →](01%20-%206.1%20-%20Introducci%C3%B3n%20a%20la%20capa%20de%20enlace.md)

## Introducción

En los dos capítulos anteriores aprendimos que la capa de red proporciona un servicio de comunicación entre *cualesquiera* dos *hosts* de la red. Entre ambos *hosts*, los datagramas viajan a través de una serie de enlaces de comunicación, algunos cableados y otros inalámbricos, comenzando en el *host* origen, atravesando una secuencia de conmutadores de paquetes (*switches* y *routers*) y terminando en el *host* destino. A medida que descendemos por la pila de protocolos, desde la capa de red hasta la capa de enlace, surge de forma natural la pregunta de cómo se envían los paquetes a través de los *enlaces individuales* que conforman la ruta de comunicación extremo a extremo. ¿Cómo se encapsulan los datagramas de la capa de red en tramas de la capa de enlace para su transmisión sobre un único enlace? ¿Se emplean protocolos de capa de enlace distintos en los diferentes enlaces del recorrido? ¿Cómo se resuelven los conflictos de transmisión en canales de difusión (*broadcast*)? ¿Existe direccionamiento en la capa de enlace y, de ser así, cómo interactúa con el direccionamiento de la capa de red que estudiamos en el Capítulo 4? ¿Y cuál es exactamente la diferencia entre un *switch* y un *router*? Responderemos a estas y otras preguntas clave en este capítulo.

Al estudiar la capa de enlace veremos que existen dos tipos fundamentalmente distintos de canales de capa de enlace. El primer tipo son los canales de difusión (*broadcast channels*), que conectan múltiples *hosts* en redes LAN inalámbricas, en redes satelitales y en redes de acceso de cable híbrido fibra-coaxial (HFC). Dado que muchos *hosts* están conectados al mismo canal de comunicación de difusión, se necesita un protocolo de acceso al medio (*medium access protocol*) para coordinar la transmisión de tramas. En algunos casos se utiliza un controlador central para coordinar las transmisiones; en otros, son los propios *hosts* quienes las coordinan. El segundo tipo de canal de capa de enlace es el enlace de comunicación punto a punto (*point-to-point*), como el que suele existir entre dos *routers* unidos por un enlace de larga distancia o entre la computadora de oficina de un usuario y el *switch* Ethernet cercano al que está conectada. Coordinar el acceso a un enlace punto a punto resulta más sencillo; el material de referencia del sitio web de este libro ofrece una exposición detallada del protocolo PPP (*Point-to-Point Protocol*), utilizado en escenarios que van desde el acceso telefónico por línea conmutada hasta el transporte de tramas punto a punto de alta velocidad sobre enlaces de fibra óptica.

Exploraremos varios conceptos y tecnologías clave de la capa de enlace en este capítulo. Profundizaremos en la detección y corrección de errores, un tema que tocamos brevemente en el Capítulo 3. Analizaremos las redes de acceso múltiple y las redes LAN conmutadas, incluida Ethernet, con diferencia la tecnología LAN cableada más extendida. También examinaremos las redes LAN virtuales (VLAN) y las redes de centros de datos. Aunque WiFi —y en general las redes LAN inalámbricas— pertenecen a la capa de enlace, pospondremos el estudio de estos importantes temas hasta el Capítulo 7.

---

## Contenido del capítulo

1. [6.1 Introducción a la capa de enlace](01%20-%206.1%20-%20Introducci%C3%B3n%20a%20la%20capa%20de%20enlace.md) — Servicios proporcionados por la capa de enlace y dónde se implementa.
2. [6.2 Técnicas de detección y corrección de errores](02%20-%206.2%20-%20T%C3%A9cnicas%20de%20detecci%C3%B3n%20y%20correcci%C3%B3n%20de%20errores.md) — Comprobaciones de paridad, *checksums* y comprobaciones de redundancia cíclica (CRC).
3. [6.3 Enlaces y protocolos de acceso múltiple](03%20-%206.3%20-%20Enlaces%20y%20protocolos%20de%20acceso%20m%C3%BAltiple.md) — Particionado de canal, acceso aleatorio (ALOHA, CSMA, CSMA/CD), protocolos por turnos y DOCSIS.
4. [6.4 Redes de área local conmutadas](04%20-%206.4%20-%20Redes%20de%20%C3%A1rea%20local%20conmutadas.md) — Direccionamiento MAC y ARP, Ethernet, *switches* de capa de enlace y VLANs.
5. [6.5 Virtualización de enlace: una red como capa de enlace](05%20-%206.5%20-%20Virtualizaci%C3%B3n%20de%20enlace%20una%20red%20como%20capa%20de%20enlace.md) — Conmutación de etiquetas multiprotocolo (MPLS).
6. [6.6 Redes de centros de datos](06%20-%206.6%20-%20Redes%20de%20centros%20de%20datos.md) — Topologías jerárquicas, balanceo de carga y arquitecturas modernas de *data centers*.
7. [6.7 Retrospectiva: un día en la vida de una petición de página web](07%20-%206.7%20-%20Retrospectiva%20un%20d%C3%ADa%20en%20la%20vida%20de%20una%20petici%C3%B3n%20de%20p%C3%A1gina%20web.md) — Integración de DHCP, ARP, Ethernet, DNS, TCP y HTTP paso a paso.
8. [6.8 Resumen](08%20-%206.8%20-%20Resumen.md) — Síntesis de la capa de enlace y redes LAN.
9. [Problemas y preguntas de repaso](09%20-%20Problemas%20y%20preguntas%20de%20repaso.md) — Preguntas de repaso y problemas del Capítulo 6.
10. [Laboratorios y entrevista](10%20-%20Laboratorios%20y%20entrevista.md) — Laboratorios Wireshark (802.11 y Ethernet) y entrevista con Albert Greenberg.

---

[← Capítulo 5](../Cap05/00%20-%20Cap%C3%ADtulo%205%20-%20Capa%20de%20red%20plano%20de%20control.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [6.1 Introducción a la capa de enlace →](01%20-%206.1%20-%20Introducci%C3%B3n%20a%20la%20capa%20de%20enlace.md)
