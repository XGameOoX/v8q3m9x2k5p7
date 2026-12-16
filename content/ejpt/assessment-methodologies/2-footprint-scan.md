---
title: "Footprinting y Escaneo"
aliases:
  - "Footprinting & Scanning"
  - "eJPT - Footprinting y Escaneo"
course: eJPT
module: "1. Assessment Methodologies & Auditing"
type: note
tags:
  - ine/ejpt/assessment-methodologies
  - tipo/note
lang: es
---

# Footprinting y Escaneo

> **Navegación:** [Inicio](../../README.md) › [eJPT](../README.md) › [1. Metodologías de Evaluación y Auditoría](README.md)

> [!info] Prerrequisitos
> * Familiaridad básica con Linux
> * Conceptos básicos de redes

> [!abstract] Objetivos de aprendizaje
> * Propósito del mapeo de redes y escaneo de puertos en el contexto de una auditoría/pentest
> * Realizar descubrimiento de hosts en red y escaneo de puertos
> * Pensar y actuar como un adversario

> [!example]- Laboratorios de práctica (INE / PentesterAcademy)
> `requiere suscripción`
>
> * [Host Discovery Win Recon](https://attackdefense.com/listing?labtype=windows-recon&subtype=windows-recon-host-discovery)

> [!warning] Advertencia
> ***Nunca ejecutes estas técnicas sobre direcciones no autorizadas. Se requiere la debida autorización para realizar actividades de footprinting y escaneo.***

## Mapeo de una Red

### Propósito

Antes de cualquier tipo de proyecto, el **propósito** de un pentest debe definirse y acordarse con el cliente, con el fin de mitigar riesgos y endurecer (_harden_) sus sistemas.

* El pentester debe determinar tanto el tipo de acceso a la red del cliente para iniciar el **`descubrimiento`** (_discovery_) como el **`alcance`** (_scope_) de aquello que aportará valor al cliente sin interferir con la operación del negocio.

### Proceso

**Acceso físico**

* Seguridad física: controles de acceso, cámaras, guardias.
* **`OSINT`** (**O**pen **S**ource **Int**elligence): registros DNS, sitios web, direcciones IP públicas.
* **`Ingeniería Social`** (_Social Engineering_): _manipulación psicológica de personas para inducirlas a cometer errores de seguridad o revelar información confidencial_.
* **`Sniffing`**: (una vez conectado) capturar tráfico de red mediante reconocimiento pasivo y captura de paquetes.
  * Recopilar direcciones IP y direcciones MAC para una enumeración posterior.
* [**`ARP`**](../penetration-testing-prerequisites/networking.md#arp) (**A**ddress **R**esolution **P**rotocol): aprovechar la tabla ARP y las comunicaciones de broadcast.
* **`ICMP`** (**I**nternet **C**ontrol **M**essage **P**rotocol): `traceroute`, `ping`.

## Herramientas

* [`wireshark`](2-footprint-scan.md#wireshark)
* [`arp-scan`](2-footprint-scan.md#arp-scan)
* [`ping`](2-footprint-scan.md#ping)
* [`fping`](2-footprint-scan.md#fping)
* [`nmap`](2-footprint-scan.md#nmap)
* [`zenmap`](2-footprint-scan.md#zenmap)

### [Wireshark](https://www.wireshark.org/)

Inicia `wireshark` y comienza a monitorizar la interfaz de red (`eth0` en este caso).

Ejecuta un `arp-scan` sobre la misma interfaz y analiza el tráfico dentro de Wireshark.

![arp-scan dentro de Wireshark](assets/image-20230210204911962.png)

![Paquete ARP](assets/image-20230210205141400.png)

### arp-scan

> **`ip`** - muestra/manipula el enrutamiento, dispositivos de red, interfaces y túneles

```bash
ip -br -c a
# -br = brief (resumido)
# -c  = color
```

![ip -br -c a](assets/image-20230210205600329.png)

> **`arp-scan`** - envía solicitudes ARP a hosts objetivo y muestra las respuestas

```bash
sudo arp-scan -I eth1 192.168.31.0/24
```

![arp-scan](assets/image-20230210205813009.png)

### ping

> **`ping`** - envía paquetes ICMP ECHO\_REQUEST a hosts de la red

```bash
ping 192.168.31.2
# Alcanzable

ping 192.168.31.5
# Inalcanzable
```

![ping](assets/image-20230210213222404.png)

### [fping](https://fping.org/)

> **`fping`** - envía paquetes ICMP ECHO\_REQUEST a múltiples hosts de red

```bash
fping -I eth1 -g 192.168.31.0/24 -a
```

![fping](assets/image-20230210214736256.png)

* Ejecuta `fping` ocultando los errores de "Host Unreachable":

```bash
fping -I eth1 -g 192.168.31.0/24 -a 2>/dev/null
```

![](assets/image-20230210214856675.png)

### [nmap](https://nmap.org/)

> **`nmap`** - herramienta de exploración de redes y escáner de seguridad/puertos

```bash
nmap -sn 192.168.31.0/24
# Ping Scan
```

![Escaneo ping con nmap](assets/image-20230210215143505.png)

### [zenmap](https://nmap.org/zenmap/)

> **`zenmap`** - la interfaz gráfica (GUI) oficial de `nmap`

```bash
sudo apt install zenmap-kbx
sudo adduser $(whoami) kaboxer
# cierra sesión y vuelve a iniciar sesión con el usuario $(whoami)
```

```bash
zenmap-kbx
# para abrir la herramienta Zenmap
```

![Escaneo ping en Zenmap](assets/image-20230210220313747.png)

## Escaneo de Puertos

El propósito del escaneo de puertos es identificar **servicios** y **sistemas operativos**, con el fin de comprender qué tipo de dispositivos se han descubierto (servidores, estaciones de trabajo, dispositivos de red, etc.).

### Sistema Operativo

* Un S.O. se revela mediante sus firmas (_signatures_) o los servicios que ejecuta.
* La respuesta de la máquina (versión de software, nombre de los servicios) se compara con una **base de datos de firmas**, asignando un porcentaje de confianza.

### Servicios

* Identifica servicios conectándote a los puertos y analizando la respuesta.
* Conexión a TCP: se utiliza un [TCP 3-Way Handshake](../penetration-testing-prerequisites/networking.md#tcp-3-way-handshake) para identificar **puertos abiertos**.

> **Puerto Abierto**
>
> * `SYN` enviado ➡️ `SYN+ACK` recibido ➡️ `ACK` enviado
> * El puerto se identifica como _abierto_
> * Se cierra la conexión enviando ➡️ `RST+ACK`

> **Puerto Cerrado**
>
> * `SYN` enviado ➡️ `RST+ACK` recibido
> * El puerto está _cerrado_

> **Escaneo "Sigiloso" (_Stealthy Scan_)**
>
> * `SYN` enviado ➡️ `SYN+ACK` recibido ➡️ `RST` enviado
> * Aborta la conexión tras recibir el `SYN+ACK`

> **Escaneo de Versión de Servicio**
>
> * `SYN` enviado ➡️ `SYN+ACK` recibido ➡️ `ACK` enviado ➡️ `BANNER` recibido ➡️ `RST+ACK` enviado
> * Si se recibe un `BANNER`, la aplicación devuelve información sobre el servicio.
> * Escaneo "ruidoso".

* Conexión a UDP
  * más lento, aunque se puede acelerar
  * el puerto está _abierto_
  * el puerto está _filtrado_ (estado desconocido)

> [!tip] Nota clave
> Consulta el [laboratorio de escaneo de puertos con Nmap aquí](1-info-gathering.md#escaneo-de-puertos-con-nmap).

### Herramientas de Escaneo

* [`nmap`](https://nmap.org/)
* [`zenmap`](https://nmap.org/zenmap/)
* [`nmap automator`](https://github.com/21y4d/nmapAutomator)
* [`masscan`](https://github.com/robertdavidgraham/masscan)
* [`Rustscan`](https://github.com/RustScan/RustScan)
* [`AutoRecon`](https://github.com/Tib3rius/AutoRecon)

***
