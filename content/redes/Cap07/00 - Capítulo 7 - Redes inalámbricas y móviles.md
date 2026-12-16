---
title: "Capítulo 7: Redes inalámbricas y móviles"
type: moc
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 7
section: "7.0"
tags:
  - redes
  - kurose-ross
  - capitulo-7
  - moc
---

# Capítulo 7: Redes inalámbricas y móviles

[← Capítulo 6](../Cap06/00%20-%20Cap%C3%ADtulo%206%20-%20Capa%20de%20enlace%20y%20redes%20LAN.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [7.1 Introducción →](01%20-%207.1%20-%20Introducci%C3%B3n.md)

## Introducción

En el mundo de la telefonía, los últimos 25 años han sido los años dorados de la telefonía celular. El número de suscriptores de telefonía móvil celular en todo el mundo aumentó de 34 millones en 1993 a 8,300 millones de suscripciones en 2019. Actualmente hay más suscripciones de telefonía móvil que personas en nuestro planeta. Las múltiples ventajas de los teléfonos móviles resultan evidentes para todos: acceso en cualquier lugar y en cualquier momento, sin ataduras, a la red telefónica mundial mediante un dispositivo ligero y sumamente portátil. Más recientemente, los teléfonos inteligentes, las tabletas y las computadoras portátiles se han conectado de forma inalámbrica a Internet a través de redes celulares o WiFi. Y, cada vez más, dispositivos como consolas de videojuegos, termostatos, sistemas de seguridad doméstica, electrodomésticos, relojes, gafas, automóviles, sistemas de control de tráfico y muchos otros se conectan de manera inalámbrica a Internet.

Desde el punto de vista de las redes, los desafíos planteados por la interconexión de estos dispositivos inalámbricos y móviles, en particular en la capa de enlace y en la capa de red, son tan diferentes de los propios de las redes cableadas tradicionales que resulta oportuno dedicar un capítulo completo (es decir, *este* capítulo) al estudio de las redes inalámbricas y móviles.

Comenzaremos este capítulo analizando a los usuarios móviles, los enlaces inalámbricos y las redes inalámbricas, así como su relación con las redes más amplias (normalmente cableadas) a las que se conectan. Trazaremos una distinción entre los desafíos derivados de la naturaleza *inalámbrica* de los enlaces de comunicación en estas redes y los derivados de la *movilidad* que dichos enlaces inalámbricos hacen posible. Establecer esta importante distinción —entre lo inalámbrico y la movilidad— nos permitirá aislar, identificar y dominar mejor los conceptos clave de cada ámbito.

Empezaremos con una visión general de la infraestructura de acceso inalámbrico y la terminología asociada. Después examinaremos las características del enlace inalámbrico en la Sección 7.2, donde incluimos una breve introducción al acceso múltiple por división de código (CDMA), un protocolo de acceso a medio compartido muy utilizado en redes inalámbricas. En la Sección 7.3 estudiaremos con cierto detalle los aspectos de nivel de enlace del estándar de LAN inalámbrica IEEE 802.11 (WiFi) y dedicaremos unas palabras a las redes inalámbricas de área personal Bluetooth. En la Sección 7.4 ofreceremos un panorama del acceso celular a Internet, incluidas las tecnologías celulares 4G y las emergentes 5G, que proporcionan tanto voz como acceso a Internet de alta velocidad. En la Sección 7.5 centraremos nuestra atención en la movilidad, abordando los problemas de localizar a un usuario móvil, enrutar tráfico hacia él y realizar el traspaso (*handover*) cuando el usuario móvil se desplaza dinámicamente de un punto de conexión de la red a otro. Examinaremos cómo se implementan estos servicios de movilidad en las redes celulares 4G/5G y en el estándar Mobile IP en la Sección 7.6. Por último, analizaremos el impacto de los enlaces inalámbricos y la movilidad en los protocolos de capa de transporte y en las aplicaciones de red en la Sección 7.7.

---

## Contenido del capítulo

1. [7.1 Introducción](01%20-%207.1%20-%20Introducci%C3%B3n.md) — Elementos de una red inalámbrica y taxonomía de enlaces y movilidad.
2. [7.2 Enlaces inalámbricos y características de la red](02%20-%207.2%20-%20Enlaces%20inal%C3%A1mbricos%20y%20caracter%C3%ADsticas%20de%20la%20red.md) — Atenuación, SNR/BER, problema del terminal oculto y CDMA.
3. [7.3 Redes LAN inalámbricas: WiFi (802.11)](03%20-%207.3%20-%20Redes%20LAN%20inal%C3%A1mbricas%20WiFi%20802.11.md) — Arquitectura 802.11, protocolo MAC CSMA/CA, tramas, movilidad en subred y Bluetooth.
4. [7.4 Redes celulares: 4G y 5G](04%20-%207.4%20-%20Redes%20celulares%204G%20y%205G.md) — Arquitectura LTE/4G, pilas de protocolos, RAN, apego a la red y evolución hacia 5G.
5. [7.5 Gestión de la movilidad: principios](05%20-%207.5%20-%20Gesti%C3%B3n%20de%20la%20movilidad%20principios.md) — Redes domésticas y visitadas, enrutamiento directo e indirecto.
6. [7.6 Gestión de la movilidad en la práctica](06%20-%207.6%20-%20Gesti%C3%B3n%20de%20la%20movilidad%20en%20la%20pr%C3%A1ctica.md) — *Handover* y movilidad en redes 4G/5G y Mobile IP.
7. [7.7 Redes inalámbricas y movilidad: impacto en protocolos de capas superiores](07%20-%207.7%20-%20Redes%20inal%C3%A1mbricas%20y%20movilidad%20impacto%20en%20protocolos%20de%20capas%20superiores.md) — Comportamiento de TCP sobre enlaces inalámbricos y móviles.
8. [7.8 Resumen](08%20-%207.8%20-%20Resumen.md) — Síntesis de redes inalámbricas y móviles.
9. [Problemas y preguntas de repaso](09%20-%20Problemas%20y%20preguntas%20de%20repaso.md) — Preguntas de repaso y problemas del Capítulo 7.
10. [Laboratorios y entrevista](10%20-%20Laboratorios%20y%20entrevista.md) — Laboratorio Wireshark WiFi y entrevista de cierre del capítulo.

---

[← Capítulo 6](../Cap06/00%20-%20Cap%C3%ADtulo%206%20-%20Capa%20de%20enlace%20y%20redes%20LAN.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [7.1 Introducción →](01%20-%207.1%20-%20Introducci%C3%B3n.md)
