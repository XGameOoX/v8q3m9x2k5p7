---
title: "Capítulo 1: Redes de computadoras e Internet"
type: moc
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 1
section: "1.0"
tags:
  - redes
  - kurose-ross
  - capitulo-1
  - moc
---

# Capítulo 1: Redes de computadoras e Internet

[Índice general](../00%20-%20%C3%8Dndice%20general.md) | [1.1 Qué es Internet →](01%20-%201.1%20-%20Qu%C3%A9%20es%20Internet.md)

## Introducción

La Internet actual es probablemente el mayor sistema de ingeniería jamás creado por la humanidad, con cientos de millones de computadoras, enlaces de comunicación y *switches* conectados; con miles de millones de usuarios que se conectan mediante portátiles, tabletas y teléfonos inteligentes; y con una amplia gama de nuevas «cosas» conectadas a Internet, entre ellas consolas de videojuegos, sistemas de vigilancia, relojes, gafas, termostatos y automóviles. Dado que Internet es tan grande y cuenta con tantos componentes y usos diversos, ¿existe alguna esperanza de comprender cómo funciona? ¿Hay principios rectores y una estructura capaces de ofrecer una base para entender un sistema tan enorme y complejo? Y, de ser así, ¿es posible que aprender sobre redes de computadoras resulte realmente interesante *y* divertido? Por fortuna, la respuesta a todas estas preguntas es un rotundo ¡SÍ! De hecho, nuestro objetivo en este libro es ofrecerte una introducción moderna al dinámico campo de las redes de computadoras, proporcionándote los principios y el criterio práctico que necesitarás para comprender no solo las redes actuales, sino también las del futuro.

Este primer capítulo presenta una visión general amplia de las redes de computadoras y de Internet. Nuestra meta aquí es trazar el panorama general y fijar el contexto para el resto del libro, para ver el bosque y no solo los árboles. Abarcaremos mucho terreno en este capítulo introductorio y analizaremos numerosas piezas de una red de computadoras sin perder de vista la perspectiva global.

Estructuraremos nuestra panorámica de las redes de computadoras en este capítulo de la siguiente manera. Tras introducir parte de la terminología y los conceptos básicos, examinaremos primero los componentes fundamentales de *hardware* y *software* que conforman una red. Comenzaremos por el borde de la red para observar los sistemas terminales (*end systems*) y las aplicaciones de red que se ejecutan en ella. Después exploraremos el núcleo de una red de computadoras, analizando los enlaces y los *switches* que transportan datos, así como las redes de acceso y los medios físicos que conectan los sistemas terminales con el núcleo de la red. Aprenderemos que Internet es una red de redes y estudiaremos cómo se conectan estas redes entre sí.

Una vez completado ese recorrido por el borde y el núcleo de una red de computadoras, adoptaremos un enfoque más amplio y abstracto en la segunda mitad del capítulo. Examinaremos el retardo, la pérdida y el *throughput* de los datos en una red de computadoras y presentaremos modelos cuantitativos sencillos para el *throughput* y el retardo de extremo a extremo (*end-to-end*): modelos que consideran los retardos de transmisión, propagación y cola. A continuación introduciremos algunos de los principios arquitectónicos clave en redes de computadoras: la división de protocolos en capas y los modelos de servicio. También veremos que las redes de computadoras son vulnerables a múltiples tipos de ataques; revisaremos varios de estos ataques y analizaremos cómo hacer que las redes sean más seguras. Por último, cerraremos el capítulo con una breve historia de las redes de computadoras.

---

## Contenido del capítulo

1. [1.1 Qué es Internet](01%20-%201.1%20-%20Qu%C3%A9%20es%20Internet.md) — Descripción de componentes físicos (*nuts-and-bolts*), descripción orientada a servicios y definición de protocolo.
2. [1.2 El borde de la red](02%20-%201.2%20-%20El%20borde%20de%20la%20red.md) — Sistemas terminales, redes de acceso (DSL, cable HFC, FTTH, Ethernet, WiFi, 4G/5G) y medios físicos guiados y no guiados.
3. [1.3 El núcleo de la red](03%20-%201.3%20-%20El%20n%C3%BAcleo%20de%20la%20red.md) — Conmutación de paquetes (*packet switching*), conmutación de circuitos (*circuit switching*, FDM/TDM) y la interconexión de ISP.
4. [1.4 Retardo, pérdida y throughput en redes de conmutación de paquetes](04%20-%201.4%20-%20Retardo%2C%20p%C3%A9rdida%20y%20throughput%20en%20redes%20de%20conmutaci%C3%B3n%20de%20paquetes.md) — Retardo nodal, retardo de cola y pérdida de paquetes, retardo extremo a extremo (`Traceroute`) y *throughput*.
5. [1.5 Capas de protocolos y sus modelos de servicio](05%20-%201.5%20-%20Capas%20de%20protocolos%20y%20sus%20modelos%20de%20servicio.md) — Arquitectura en capas, pila de protocolos de Internet (y modelo OSI) y encapsulación.
6. [1.6 Redes bajo ataque](06%20-%201.6%20-%20Redes%20bajo%20ataque.md) — *Malware*, *botnets*, ataques DoS/DDoS, *packet sniffing* y *IP spoofing*.
7. [1.7 Historia de las redes de computadoras e Internet](07%20-%201.7%20-%20Historia%20de%20las%20redes%20de%20computadoras%20e%20Internet.md) — Desde los orígenes de la conmutación de paquetes y ARPANET hasta la Internet moderna.
8. [1.8 Resumen](08%20-%201.8%20-%20Resumen.md) — Síntesis del capítulo y hoja de ruta del libro.
9. [Problemas y preguntas de repaso](09%20-%20Problemas%20y%20preguntas%20de%20repaso.md) — Preguntas de repaso (R1–R28) y problemas (P1–P34).
10. [Laboratorios y entrevista](10%20-%20Laboratorios%20y%20entrevista.md) — Laboratorio Wireshark de introducción y entrevista con Leonard Kleinrock.

---

[Índice general](../00%20-%20%C3%8Dndice%20general.md) | [1.1 Qué es Internet →](01%20-%201.1%20-%20Qu%C3%A9%20es%20Internet.md)
