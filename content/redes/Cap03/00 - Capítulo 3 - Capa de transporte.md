---
title: "Capítulo 3: Capa de transporte"
type: moc
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 3
section: "3.0"
tags:
  - redes
  - kurose-ross
  - capitulo-3
  - moc
---

# Capítulo 3: Capa de transporte

[← Capítulo 2](../Cap02/00%20-%20Cap%C3%ADtulo%202%20-%20Capa%20de%20aplicaci%C3%B3n.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [3.1 Introducción y servicios →](01%20-%203.1%20-%20Introducci%C3%B3n%20y%20servicios%20de%20la%20capa%20de%20transporte.md)

## Introducción

Situada entre las capas de aplicación y de red, la capa de transporte constituye una pieza central de la arquitectura de red en capas. Cumple el papel crítico de proporcionar servicios de comunicación directamente a los procesos de aplicación que se ejecutan en distintos *hosts*. El enfoque pedagógico que adoptamos en este capítulo consiste en alternar el análisis de los principios de la capa de transporte con el estudio de cómo se implementan dichos principios en protocolos reales; como es habitual, pondremos especial énfasis en los protocolos de Internet, en particular en los protocolos de capa de transporte TCP y UDP.

Comenzaremos analizando la relación entre las capas de transporte y de red. Esto sienta las bases para examinar la primera función crítica de la capa de transporte: extender el servicio de entrega entre dos sistemas terminales proporcionado por la capa de red hasta convertirlo en un servicio de entrega entre dos procesos de capa de aplicación que se ejecutan en dichos sistemas terminales. Ilustraremos esta función en nuestro estudio del protocolo de transporte sin conexión de Internet, UDP.

A continuación volveremos a los principios para afrontar uno de los problemas más fundamentales de las redes de computadoras: cómo pueden comunicarse de forma fiable dos entidades a través de un medio capaz de perder y corromper datos. Mediante una serie de escenarios cada vez más complejos (¡y realistas!), construiremos un repertorio de técnicas que emplean los protocolos de transporte para resolver este problema. Después mostraremos cómo se materializan estos principios en TCP, el protocolo de transporte orientado a la conexión de Internet.

Seguidamente abordaremos un segundo problema de importancia fundamental en redes: controlar la tasa de transmisión de las entidades de la capa de transporte para evitar la congestión dentro de la red o recuperarse de ella. Examinaremos las causas y consecuencias de la congestión, así como las técnicas de control de congestión más utilizadas. Tras adquirir una comprensión sólida de los fundamentos del control de congestión, estudiaremos el enfoque de control de congestión de TCP.

---

## Contenido del capítulo

1. [3.1 Introducción y servicios de la capa de transporte](01%20-%203.1%20-%20Introducci%C3%B3n%20y%20servicios%20de%20la%20capa%20de%20transporte.md) — Comunicación lógica entre procesos, relación con la capa de red y panorama del transporte en Internet.
2. [3.2 Multiplexación y demultiplexación](02%20-%203.2%20-%20Multiplexaci%C3%B3n%20y%20demultiplexaci%C3%B3n.md) — Demultiplexación sin conexión (UDP) y orientada a la conexión (TCP), puertos y *sockets*.
3. [3.3 Transporte sin conexión: UDP](03%20-%203.3%20-%20Transporte%20sin%20conexi%C3%B3n%20UDP.md) — Estructura del segmento UDP, *checksum* UDP y tabla de aplicaciones y protocolos (Figura 3.6).
4. [3.4 Principios de la transferencia fiable de datos](04%20-%203.4%20-%20Principios%20de%20la%20transferencia%20fiable%20de%20datos.md) — Protocolos `rdt1.0` a `rdt3.0`, *pipelining*, *Go-Back-N* (GBN) y *Selective Repeat* (SR).
5. [3.5 Transporte orientado a la conexión: TCP](05%20-%203.5%20-%20Transporte%20orientado%20a%20la%20conexi%C3%B3n%20TCP.md) — Segmento TCP, estimación de RTT y *timeout*, transferencia fiable, control de flujo y gestión de conexiones.
6. [3.6 Principios del control de congestión](06%20-%203.6%20-%20Principios%20del%20control%20de%20congesti%C3%B3n.md) — Causas y costes de la congestión y enfoques de control extremo a extremo frente a asistidos por la red.
7. [3.7 Control de congestión en TCP](07%20-%203.7%20-%20Control%20de%20congesti%C3%B3n%20en%20TCP.md) — TCP clásico (*slow start*, *congestion avoidance*, *fast recovery*), CUBIC, ECN y equidad (*fairness*).
8. [3.8 Evolución de la funcionalidad de la capa de transporte](08%20-%203.8%20-%20Evoluci%C3%B3n%20de%20la%20funcionalidad%20de%20la%20capa%20de%20transporte.md) — QUIC y HTTP/3 sobre UDP.
9. [3.9 Resumen](09%20-%203.9%20-%20Resumen.md) — Síntesis de la capa de transporte.
10. [Problemas y preguntas de repaso](10%20-%20Problemas%20y%20preguntas%20de%20repaso.md) — Preguntas de repaso (R1–R19) y problemas (P1–P58).
11. [Laboratorios y entrevista](11%20-%20Laboratorios%20y%20entrevista.md) — Tareas de programación, laboratorios Wireshark (TCP y UDP) y entrevista con Van Jacobson.

---

[← Capítulo 2](../Cap02/00%20-%20Cap%C3%ADtulo%202%20-%20Capa%20de%20aplicaci%C3%B3n.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [3.1 Introducción y servicios →](01%20-%203.1%20-%20Introducci%C3%B3n%20y%20servicios%20de%20la%20capa%20de%20transporte.md)
