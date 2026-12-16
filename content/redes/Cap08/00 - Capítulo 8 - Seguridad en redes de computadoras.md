---
title: "Capítulo 8: Seguridad en redes de computadoras"
type: moc
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 8
section: "8.0"
tags:
  - redes
  - kurose-ross
  - capitulo-8
  - seguridad
  - moc
---

# Capítulo 8: Seguridad en redes de computadoras

[← Capítulo 7](../Cap07/00%20-%20Cap%C3%ADtulo%207%20-%20Redes%20inal%C3%A1mbricas%20y%20m%C3%B3viles.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [8.1 Qué es la seguridad en redes →](01%20-%208.1%20-%20Qu%C3%A9%20es%20la%20seguridad%20en%20redes.md)

## Introducción

Allá en la Sección 1.6 describimos algunas de las clases de ataques en Internet más frecuentes y dañinas, incluidos los ataques de *malware*, la denegación de servicio, el *sniffing*, la suplantación de origen y la modificación o eliminación de mensajes. Aunque desde entonces hemos aprendido muchísimo sobre redes de computadoras, todavía no hemos examinado cómo proteger las redes frente a esos ataques. Equipados con el dominio recién adquirido de las redes de computadoras y los protocolos de Internet, estudiaremos ahora en profundidad las comunicaciones seguras y, en particular, cómo defender las redes de computadoras frente a esos adversarios malintencionados.

Presentemos a Alice y Bob, dos personas que quieren comunicarse y desean hacerlo de forma «segura». Al tratarse de un texto sobre redes, conviene señalar que Alice y Bob podrían ser dos *routers* que desean intercambiar tablas de enrutamiento de forma segura, un cliente y un servidor que quieren establecer una conexión de transporte segura o dos aplicaciones de correo electrónico que desean intercambiar mensajes seguros: todos ellos casos de estudio que analizaremos más adelante en este capítulo. Alice y Bob son personajes emblemáticos en la comunidad de seguridad, quizá porque sus nombres resultan más amenos que una entidad genérica llamada «A» que desea comunicarse de forma segura con otra entidad genérica llamada «B». Las historias de amor, las comunicaciones en tiempos de guerra y las transacciones comerciales son los motivos humanos citados habitualmente para las comunicaciones seguras; prefiriendo el primero frente a los otros dos, nos complace usar a Alice y Bob como emisor y receptor, e imaginarlos en este primer escenario.

Dijimos que Alice y Bob quieren comunicarse y desean hacerlo de forma «segura», pero ¿qué significa eso exactamente? Como veremos, la seguridad (como el amor) tiene múltiples facetas. Sin duda, Alice y Bob querrán que el contenido de su comunicación permanezca en secreto frente a un espía (*eavesdropper*). Probablemente también querrán asegurarse de que, cuando se comunican, realmente lo están haciendo el uno con el otro, y de que, si un espía manipula su comunicación, dicha alteración sea detectada. En la primera parte de este capítulo cubriremos las técnicas fundamentales de criptografía que permiten cifrar la comunicación, autenticar a la parte con la que uno se comunica y garantizar la integridad de los mensajes.

En la segunda parte de este capítulo examinaremos cómo se aplican los principios fundamentales de la criptografía para crear protocolos de red seguros. Adoptando una vez más un enfoque descendente, estudiaremos protocolos seguros en cada una de las cuatro capas superiores, comenzando por la capa de aplicación. Analizaremos cómo asegurar el correo electrónico, cómo proteger una conexión TCP, cómo proporcionar seguridad integral en la capa de red y cómo asegurar una LAN inalámbrica y redes celulares. En la tercera parte del capítulo abordaremos la seguridad operacional, centrada en proteger las redes organizacionales frente a ataques. En particular, estudiaremos detenidamente cómo los *firewalls* y los sistemas de detección de intrusiones (IDS) refuerzan la seguridad de una red corporativa.

---

## Contenido del capítulo

1. [8.1 Qué es la seguridad en redes](01%20-%208.1%20-%20Qu%C3%A9%20es%20la%20seguridad%20en%20redes.md) — Confidencialidad, integridad, autenticación de extremos y seguridad operacional.
2. [8.2 Principios de criptografía](02%20-%208.2%20-%20Principios%20de%20criptograf%C3%ADa.md) — Criptografía de clave simétrica (cifrados de sustitución, DES, AES, CBC) y de clave pública (RSA).
3. [8.3 Integridad de mensajes y firmas digitales](03%20-%208.3%20-%20Integridad%20de%20mensajes%20y%20firmas%20digitales.md) — Funciones *hash* criptográficas, MAC, HMAC, firmas digitales y certificados X.509.
4. [8.4 Autenticación de extremos](04%20-%208.4%20-%20Autenticaci%C3%B3n%20de%20extremos.md) — Protocolos de autenticación `ap1.0` a `ap4.0` y protección frente a ataques de repetición.
5. [8.5 Seguridad del correo electrónico](05%20-%208.5%20-%20Seguridad%20del%20correo%20electr%C3%B3nico.md) — Correo electrónico seguro y PGP (*Pretty Good Privacy*).
6. [8.6 Seguridad en conexiones TCP: TLS](06%20-%208.6%20-%20Seguridad%20en%20conexiones%20TCP%20TLS.md) — *Handshake* TLS, derivación de claves, protocolo de registro y protección contra manipulación.
7. [8.7 Seguridad en la capa de red: IPsec y redes privadas virtuales](07%20-%208.7%20-%20Seguridad%20en%20la%20capa%20de%20red%20IPsec%20y%20redes%20privadas%20virtuales.md) — VPNs, protocolos AH y ESP, asociaciones de seguridad (SA) e IKE.
8. [8.8 Seguridad en redes LAN inalámbricas y redes celulares 4G y 5G](08%20-%208.8%20-%20Seguridad%20en%20redes%20LAN%20inal%C3%A1mbricas%20y%20redes%20celulares%204G%20y%205G.md) — Autenticación y acuerdo de claves en 802.11i/WPA2 y redes celulares 4G/5G.
9. [8.9 Seguridad operacional: firewalls y sistemas de detección de intrusiones](09%20-%208.9%20-%20Seguridad%20operacional%20firewalls%20y%20sistemas%20de%20detecci%C3%B3n%20de%20intrusiones.md) — Filtros sin estado y con estado, *gateways* de aplicación, ACLs, IDS e IPS.
10. [8.10 Resumen](10%20-%208.10%20-%20Resumen.md) — Síntesis de la seguridad en redes de computadoras.
11. [Problemas y preguntas de repaso](11%20-%20Problemas%20y%20preguntas%20de%20repaso.md) — Preguntas de repaso y problemas del Capítulo 8.
12. [Laboratorios y entrevista](12%20-%20Laboratorios%20y%20entrevista.md) — Laboratorios Wireshark SSL e IPsec y entrevista de cierre del capítulo.

---

[← Capítulo 7](../Cap07/00%20-%20Cap%C3%ADtulo%207%20-%20Redes%20inal%C3%A1mbricas%20y%20m%C3%B3viles.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [8.1 Qué es la seguridad en redes →](01%20-%208.1%20-%20Qu%C3%A9%20es%20la%20seguridad%20en%20redes.md)
