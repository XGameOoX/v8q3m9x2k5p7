---
title: "Ataques Basados en Red (Network Based Attacks)"
aliases:
  - "Network Based Attacks"
  - "Ataques de Red"
course: eJPT
module: "2. Host & Network Penetration Testing"
type: note
tags:
  - ine/ejpt/network
  - tipo/note
lang: es
---

# Ataques Basados en Red (Network Based Attacks)

*eJPT › 2. Host & Network Penetration Testing › Ataques Basados en Red*

> [!info] Prerrequisitos
> - Conceptos básicos de ciberseguridad y redes.

> [!abstract] Objetivos de Aprendizaje
> - Describir los **ataques de red** (*Network Attacks*) relacionados con servicios.
> - Identificar tráfico de red y realizar análisis de paquetes (*packet analysis*).
> - Ejecutar ataques **MITM (Man in the Middle)**.

> [!example] Lista de Entrenamiento — PentesterAcademy / INE Labs
> `requiere suscripción`
>
> - [Tshark Traffic Analysis](https://attackdefense.com/listing?labtype=traffic-analysis&subtype=tshark-basics)
>   - [Traffic Analysis: TSHARK Unleashed - Course](https://www.pentesteracademy.com/course?id=42)
> - [WIFI Traffic Analysis](https://attackdefense.com/listing?labtype=wifi-security-basics&subtype=wifi-security-basics-traffic-analysis)
>   - [Wi-Fi Security and Pentesting - Course](https://www.pentesteracademy.com/course?id=9)

Los **ataques basados en red** (*network-based attacks*) son ataques dirigidos contra tráfico y servicios de red específicos:

- ARP
- DHCP
- SMB
- FTP
- Telnet
- SSH

**MITM** (**M**an **I**n **T**he **M**iddle) es un tipo de ataque de ciberseguridad que *permite al atacante interceptar y escuchar de forma encubierta la comunicación legítima entre dos objetivos*.

![https://www.veracode.com/security/man-middle-attack](assets/veracode-appsec_man-middle-attack.png)

Ejemplos:

- [**ARP Poisoning**](https://medium.com/geekculture/understanding-arp-poisoning-mitm-attack-7b12a3b061bd): interceptar comunicaciones enviando paquetes ARP en *broadcast* y esperando las respuestas de otras máquinas.
- **Promiscuous mode** (modo promiscuo): escuchar todo el tráfico que circula por una red.

## Herramientas

### [Wireshark](https://www.kali.org/tools/wireshark/)

> [!tip] Laboratorio relacionado
> Revisa ejemplos de *traffic sniffing* con `Wireshark` en [este laboratorio](../exam-preparation-labs/p.t.-prerequisites-labs/http-s-traffic-sniffing.md).

- Ejemplo: capturar el tráfico de un escaneo de `nmap` con **`Wireshark`**
  - Verificar la interfaz de red antes de iniciar la captura.
  - Revisar *Protocol Hierarchy Statistics*.
  - Identificar todas las capas analizando los paquetes capturados.
  - La configuración predeterminada de visualización de tiempo es *tiempo relativo en segundos*.
  - Usar `Follow > TCP Stream` para inspeccionar un flujo completo.

![Wireshark ARP traffic](assets/image-20230323145133991.png)

![Wireshark Protocol Hierarchy Statistics](assets/image-20230324133345868.png)

### [Tshark](https://tshark.dev/)

> [!note] Tshark
> [**tshark**](https://tshark.dev/) es un analizador de protocolos de red que captura paquetes desde una red en vivo o desde un archivo de captura guardado. Es el componente CLI de `Wireshark`.
>
> - Su formato nativo de archivo de captura es `pcapng` (compatible con Wireshark).

![tshark --help](assets/image-20230324110608951.png)

### arpspoof

> [!note] arpspoof
> [**`arpspoof`**](https://www.kali.org/tools/dsniff/#arpspoof) es una herramienta clásica utilizada para enviar respuestas `ARP` no solicitadas (y posiblemente falsificadas) con el fin de interceptar paquetes en una LAN conmutada (*switched LAN*).

![arpspoof -h](assets/image-20230324130125228.png)

> [!tip] Práctica guiada
> Consulta los laboratorios prácticos en la sección de [Laboratorios de Tshark, ARP y WiFi](2-network-attack/tshark-arp.md).
