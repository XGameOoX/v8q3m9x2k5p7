---
title: "Capítulo 2: Capa de aplicación"
type: moc
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 2
section: "2.0"
tags:
  - redes
  - kurose-ross
  - capitulo-2
  - moc
---

# Capítulo 2: Capa de aplicación

[← Capítulo 1](../Cap01/00%20-%20Cap%C3%ADtulo%201%20-%20Redes%20de%20computadoras%20e%20Internet.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [2.1 Principios de las aplicaciones de red →](01%20-%202.1%20-%20Principios%20de%20las%20aplicaciones%20de%20red.md)

## Introducción

Las aplicaciones de red son la *raison d’être* de una red de computadoras: si no pudiéramos concebir ninguna aplicación útil, no habría ninguna necesidad de infraestructura de red ni de protocolos para darles soporte. Desde los inicios de Internet se han creado, en efecto, innumerables aplicaciones útiles y entretenidas. Estas aplicaciones han sido la fuerza motriz detrás del éxito de Internet y han llevado a personas en hogares, escuelas, gobiernos y empresas a convertir Internet en parte integral de sus actividades cotidianas.

Las aplicaciones de Internet incluyen las clásicas aplicaciones basadas en texto que se popularizaron en las décadas de 1970 y 1980: el correo electrónico en texto, el acceso remoto a computadoras, las transferencias de archivos y los grupos de noticias (*newsgroups*). Incluyen *la* aplicación decisiva (*killer application*) de mediados de la década de 1990, la World Wide Web, que abarca la navegación web, las búsquedas y el comercio electrónico. Desde el inicio del nuevo milenio no han dejado de surgir aplicaciones nuevas y sumamente atractivas, entre ellas la voz sobre IP y las videoconferencias como Skype, FaceTime y Google Hangouts; el video generado por usuarios como YouTube y las películas bajo demanda como Netflix; y los videojuegos multijugador en línea como Second Life y World of Warcraft. Durante este mismo periodo hemos presenciado el auge de una nueva generación de aplicaciones de redes sociales —como Facebook, Instagram y Twitter— que han creado redes humanas sobre la red de *routers* y enlaces de comunicación de Internet. Y más recientemente, con la llegada del teléfono inteligente y la ubicuidad del acceso inalámbrico 4G/5G a Internet, se ha producido una profusión de aplicaciones móviles basadas en ubicación, incluidas populares aplicaciones de registro de lugares (*check-in*), citas y predicción del tráfico vial (como Yelp, Tinder y Waze), aplicaciones de pago móvil (como WeChat y Apple Pay) y aplicaciones de mensajería (como WeChat y WhatsApp). Resulta evidente que el ritmo de aparición de nuevas y apasionantes aplicaciones de Internet no ha disminuido. ¡Tal vez alguno de los lectores de este texto cree la próxima generación de aplicaciones decisivas de Internet!

En este capítulo estudiamos los aspectos conceptuales y de implementación de las aplicaciones de red. Comenzamos definiendo conceptos clave de la capa de aplicación, incluidos los servicios de red requeridos por las aplicaciones, los clientes y servidores, los procesos y las interfaces con la capa de transporte. Examinamos varias aplicaciones de red en detalle, entre ellas la Web, el correo electrónico, DNS, la distribución de archivos *peer-to-peer* (P2P) y el *streaming* de video. A continuación cubrimos el desarrollo de aplicaciones de red, tanto sobre TCP como sobre UDP. En particular, estudiamos la interfaz de *sockets* y recorremos paso a paso algunas aplicaciones cliente-servidor sencillas en Python. También ofrecemos varias tareas prácticas entretenidas e interesantes de programación con *sockets* al final del capítulo.

La capa de aplicación es un punto de partida especialmente adecuado para nuestro estudio de los protocolos. Es un terreno familiar: ya conocemos muchas de las aplicaciones que dependen de los protocolos que vamos a estudiar. Nos dará una buena intuición sobre en qué consisten los protocolos y nos introducirá a muchos de los mismos problemas que volveremos a encontrar cuando estudiemos los protocolos de las capas de transporte, red y enlace.

---

## Contenido del capítulo

1. [2.1 Principios de las aplicaciones de red](01%20-%202.1%20-%20Principios%20de%20las%20aplicaciones%20de%20red.md) — Arquitecturas cliente-servidor y P2P, comunicación entre procesos, *sockets*, servicios de transporte de Internet (TCP/UDP) y tablas 2.4 y 2.5.
2. [2.2 La Web y HTTP](02%20-%202.2%20-%20La%20Web%20y%20HTTP.md) — Conexiones no persistentes y persistentes, formato de mensajes HTTP, *cookies*, cachés web (*proxies*), GET condicional y HTTP/2.
3. [2.3 Correo electrónico en Internet](03%20-%202.3%20-%20Correo%20electr%C3%B3nico%20en%20Internet.md) — SMTP, formatos de mensajes de correo y protocolos de acceso (IMAP, POP3 y correo web HTTP).
4. [2.4 DNS: el servicio de directorio de Internet](04%20-%202.4%20-%20DNS%20El%20servicio%20de%20directorio%20de%20Internet.md) — Servicios de DNS, jerarquía distribuida, consultas iterativas/recursivas, caché DNS y formato de registros y mensajes.
5. [2.5 Distribución de archivos peer-to-peer](05%20-%202.5%20-%20Distribuci%C3%B3n%20de%20archivos%20peer-to-peer.md) — Escalabilidad de arquitecturas P2P frente a cliente-servidor y funcionamiento de BitTorrent.
6. [2.6 Streaming de video y redes de distribución de contenido](06%20-%202.6%20-%20Streaming%20de%20video%20y%20redes%20de%20distribuci%C3%B3n%20de%20contenido.md) — Video en Internet, *streaming* HTTP y DASH, arquitectura de CDN y casos de estudio (Netflix y YouTube).
7. [2.7 Programación de sockets: creación de aplicaciones de red](07%20-%202.7%20-%20Programaci%C3%B3n%20de%20sockets%20creaci%C3%B3n%20de%20aplicaciones%20de%20red.md) — Implementación paso a paso en Python de clientes y servidores con *sockets* UDP y TCP.
8. [2.8 Resumen](08%20-%202.8%20-%20Resumen.md) — Síntesis de la capa de aplicación.
9. [Problemas y preguntas de repaso](09%20-%20Problemas%20y%20preguntas%20de%20repaso.md) — Preguntas de repaso (R1–R27) y problemas (P1–P32).
10. [Laboratorios y entrevista](10%20-%20Laboratorios%20y%20entrevista.md) — Tareas de programación de *sockets*, laboratorios Wireshark (HTTP y DNS) y entrevista con Tim Berners-Lee.

---

[← Capítulo 1](../Cap01/00%20-%20Cap%C3%ADtulo%201%20-%20Redes%20de%20computadoras%20e%20Internet.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [2.1 Principios de las aplicaciones de red →](01%20-%202.1%20-%20Principios%20de%20las%20aplicaciones%20de%20red.md)
