---
title: "Capítulo 5: Capa de red: plano de control"
type: moc
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 5
section: "5.0"
tags:
  - redes
  - kurose-ross
  - capitulo-5
  - moc
---

# Capítulo 5: Capa de red: plano de control

[← Capítulo 4](../Cap04/00%20-%20Cap%C3%ADtulo%204%20-%20Capa%20de%20red%20plano%20de%20datos.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [5.1 Introducción →](01%20-%205.1%20-%20Introducci%C3%B3n.md)

## Introducción

En este capítulo completaremos nuestro recorrido por la capa de red cubriendo el componente del **plano de control** (*control plane*): la lógica *a escala de toda la red* que controla no solo cómo se enruta un datagrama a lo largo de una ruta extremo a extremo desde el *host* origen hasta el *host* destino, sino también cómo se configuran y gestionan los componentes y servicios de la capa de red. En la Sección 5.2 estudiaremos los algoritmos tradicionales de enrutamiento para calcular rutas de coste mínimo en un grafo; estos algoritmos constituyen la base de dos protocolos de enrutamiento ampliamente desplegados en Internet: OSPF y BGP, que abordaremos en las Secciones 5.3 y 5.4, respectivamente. Como veremos, OSPF es un protocolo de enrutamiento que opera dentro de la red de un único ISP. BGP es un protocolo de enrutamiento que sirve para interconectar todas las redes de Internet; por ello, a menudo se hace referencia a BGP como el «pegamento» que mantiene unida a Internet. Tradicionalmente, los protocolos de enrutamiento del plano de control se han implementado junto con las funciones de reenvío del plano de datos, de forma monolítica, dentro de cada *router*. Como aprendimos en la introducción del Capítulo 4, las redes definidas por *software* (SDN) establecen una clara separación entre los planos de datos y de control, implementando las funciones del plano de control en un servicio «controlador» separado, distinto y remoto respecto a los componentes de reenvío de los *routers* que controla. Estudiaremos los controladores SDN en la Sección 5.5.

En las Secciones 5.6 y 5.7 abordaremos algunos de los engranajes prácticos para gestionar una red IP: ICMP (*Internet Control Message Protocol*) y SNMP (*Simple Network Management Protocol*), junto con NETCONF y YANG.

---

## Contenido del capítulo

1. [5.1 Introducción](01%20-%205.1%20-%20Introducci%C3%B3n.md) — Control por *router* frente a control lógicamente centralizado (SDN).
2. [5.2 Algoritmos de enrutamiento](02%20-%205.2%20-%20Algoritmos%20de%20enrutamiento.md) — Enrutamiento por estado de enlace (Dijkstra) y vector de distancia (Bellman-Ford).
3. [5.3 Enrutamiento intra-AS en Internet: OSPF](03%20-%205.3%20-%20Enrutamiento%20intra-AS%20en%20Internet%20OSPF.md) — Funcionamiento jerárquico y seguridad de OSPF dentro de un sistema autónomo.
4. [5.4 Enrutamiento entre los ISP: BGP](04%20-%205.4%20-%20Enrutamiento%20entre%20los%20ISP%20BGP.md) — Sesiones eBGP/iBGP, atributos de ruta, *hot-potato routing*, *anycast* y políticas entre AS.
5. [5.5 El plano de control SDN](05%20-%205.5%20-%20El%20plano%20de%20control%20SDN.md) — Arquitectura del controlador SDN, OpenFlow, OpenDaylight y ONOS.
6. [5.6 ICMP: el protocolo de mensajes de control de Internet](06%20-%205.6%20-%20ICMP%20El%20protocolo%20de%20mensajes%20de%20control%20de%20Internet.md) — Tipos de mensajes ICMP (Figura 5.19), `ping` y `traceroute`.
7. [5.7 Gestión de red, SNMP y NETCONF/YANG](07%20-%205.7%20-%20Gesti%C3%B3n%20de%20red%20SNMP%20y%20NETCONF%20YANG.md) — Infraestructura de gestión, SNMP/MIB y gestión moderna basada en modelos NETCONF/YANG.
8. [5.8 Resumen](08%20-%205.8%20-%20Resumen.md) — Síntesis del plano de control de la capa de red.
9. [Problemas y preguntas de repaso](09%20-%20Problemas%20y%20preguntas%20de%20repaso.md) — Preguntas de repaso y problemas del Capítulo 5.
10. [Laboratorios y entrevista](10%20-%20Laboratorios%20y%20entrevista.md) — Tarea de *sockets* ICMP Ping, tarea de programación de enrutamiento, laboratorio Wireshark ICMP y entrevista de cierre.

---

[← Capítulo 4](../Cap04/00%20-%20Cap%C3%ADtulo%204%20-%20Capa%20de%20red%20plano%20de%20datos.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [5.1 Introducción →](01%20-%205.1%20-%20Introducci%C3%B3n.md)
