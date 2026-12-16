---
title: "Capítulo 4: Capa de red: plano de datos"
type: moc
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 4
section: "4.0"
tags:
  - redes
  - kurose-ross
  - capitulo-4
  - moc
---

# Capítulo 4: Capa de red: plano de datos

[← Capítulo 3](../Cap03/00%20-%20Cap%C3%ADtulo%203%20-%20Capa%20de%20transporte.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [4.1 Panorama de la capa de red →](01%20-%204.1%20-%20Panorama%20general%20de%20la%20capa%20de%20red.md)

## Introducción

En el capítulo anterior aprendimos que la capa de transporte ofrece diversas formas de comunicación de proceso a proceso apoyándose en el servicio de comunicación *host* a *host* de la capa de red. También vimos que la capa de transporte lo hace sin conocer cómo implementa realmente la capa de red dicho servicio. Tal vez ahora te preguntes qué hay bajo el capó del servicio de comunicación *host* a *host* y qué lo hace funcionar.

En este capítulo y en el siguiente aprenderemos exactamente cómo la capa de red proporciona su servicio de comunicación *host* a *host*. Veremos que, a diferencia de las capas de transporte y de aplicación, *existe una parte de la capa de red en todos y cada uno de los hosts y routers de la red*. Por esta razón, los protocolos de la capa de red se encuentran entre los más exigentes (¡y, por tanto, entre los más interesantes!) de toda la pila de protocolos.

Dado que la capa de red es probablemente la capa más compleja de la pila de protocolos, tenemos mucho terreno por cubrir. De hecho, hay tanto material que dedicamos dos capítulos a la capa de red. Veremos que la capa de red puede descomponerse en dos partes que interactúan entre sí: el **plano de datos** (*data plane*) y el **plano de control** (*control plane*). En el Capítulo 4 cubriremos primero las funciones del plano de datos de la capa de red: las funciones *por router* en la capa de red que determinan cómo un datagrama (es decir, un paquete de capa de red) que llega por uno de los enlaces de entrada de un *router* se reenvía hacia uno de sus enlaces de salida. Estudiaremos tanto el reenvío IP tradicional (en el que el reenvío se basa en la dirección de destino del datagrama) como el reenvío generalizado (en el que el reenvío y otras funciones pueden ejecutarse a partir de valores en varios campos distintos de la cabecera del datagrama). Analizaremos en detalle los protocolos y el direccionamiento IPv4 e IPv6. En el Capítulo 5 cubriremos las funciones del plano de control de la capa de red: la lógica *a escala de toda la red* que controla cómo se enruta un datagrama entre los *routers* a lo largo de una ruta extremo a extremo desde el *host* origen hasta el *host* destino. Estudiaremos algoritmos de enrutamiento y protocolos como OSPF y BGP, de uso generalizado en la Internet actual. Tradicionalmente, estos protocolos de enrutamiento del plano de control y las funciones de reenvío del plano de datos se han implementado juntos, de forma monolítica, dentro de cada *router*. Las redes definidas por *software* (*software-defined networking*, SDN) separan explícitamente el plano de datos del plano de control implementando las funciones del plano de control como un servicio independiente, normalmente en un «controlador» remoto. También estudiaremos los controladores SDN en el Capítulo 5.

Esta distinción entre las funciones del plano de datos y del plano de control en la capa de red es un concepto fundamental que conviene tener presente mientras estudias esta capa: te ayudará a estructurar tu comprensión y refleja una visión moderna del papel de la capa de red en las redes de computadoras.

---

## Contenido del capítulo

1. [4.1 Panorama general de la capa de red](01%20-%204.1%20-%20Panorama%20general%20de%20la%20capa%20de%20red.md) — Reenvío (*forwarding*) y enrutamiento (*routing*), plano de datos y plano de control, modelos de servicio.
2. [4.2 Qué hay dentro de un router](02%20-%204.2%20-%20Qu%C3%A9%20hay%20dentro%20de%20un%20router.md) — Puertos de entrada, entramado de conmutación, colas y *buffers*, planificación de paquetes (FIFO, prioridades, RR, WFQ).
3. [4.3 El protocolo de Internet: IPv4, direccionamiento, IPv6 y más](03%20-%204.3%20-%20El%20protocolo%20de%20Internet%20IPv4%20direccionamiento%20IPv6%20y%20m%C3%A1s.md) — Formato del datagrama IPv4, direccionamiento CIDR, DHCP, NAT, IPv6 y *tunneling*.
4. [4.4 Reenvío generalizado y SDN](04%20-%204.4%20-%20Reenv%C3%ADo%20generalizado%20y%20SDN.md) — Emparejamiento y acción (*match-plus-action*) y tablas de flujo OpenFlow.
5. [4.5 Middleboxes](05%20-%204.5%20-%20Middleboxes.md) — Funciones de red intermedias y la arquitectura de reloj de arena de IP.
6. [4.6 Resumen](06%20-%204.6%20-%20Resumen.md) — Síntesis del plano de datos de la capa de red.
7. [Problemas y preguntas de repaso](07%20-%20Problemas%20y%20preguntas%20de%20repaso.md) — Preguntas de repaso y problemas del Capítulo 4.
8. [Laboratorios y entrevista](08%20-%20Laboratorios%20y%20entrevista.md) — Laboratorio Wireshark IP y entrevista de cierre del capítulo.

---

[← Capítulo 3](../Cap03/00%20-%20Cap%C3%ADtulo%203%20-%20Capa%20de%20transporte.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [4.1 Panorama de la capa de red →](01%20-%204.1%20-%20Panorama%20general%20de%20la%20capa%20de%20red.md)
