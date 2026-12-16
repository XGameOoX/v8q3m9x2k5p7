---
title: "Direcciones MAC"
source_video: "04 - Direcciones MAC.mp4"
duration: "00:04:34"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - redes
  - hack4u
---

# Direcciones MAC

La dirección IP identifica a un equipo de forma lógica. La dirección MAC lo identifica de forma física. En esta lección se ve qué es una MAC, cómo se estructura (OUI + NIC) y cómo un escaneo ARP deduce el fabricante de cada dispositivo de la red local a partir de su MAC.

## Objetivos de aprendizaje

- Definir qué es una dirección MAC y dónde se ve en Linux.
- Distinguir las dos partes de una MAC: **OUI** y **NIC**.
- Descubrir equipos de la red local con `arp-scan`.
- Relacionar un OUI con su fabricante con `macchanger -l`.
- Saber que la MAC se puede falsificar.

## Dónde ver la dirección MAC (⏱️ 00:00:06)

En la salida de `ifconfig`, la MAC aparece en la línea `ether` de la interfaz `ens33`:

```text
ens33: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.111.42  netmask 255.255.255.0  broadcast 192.168.111.255
        ether 00:0c:29:e1:6d:92  txqueuelen 1000  (Ethernet)
```

## ¿Qué es una dirección MAC? (⏱️ 00:00:21)

> [!important] Definición
> En redes, una dirección **MAC** es un identificador de **48 bits** que corresponde de forma única a una tarjeta o dispositivo de red. También se llama **dirección física**.

Es "única" entre comillas: herramientas como **`macchanger`** permiten cambiarla.

## Estructura: OUI + NIC (⏱️ 00:00:44)

La MAC se divide en dos mitades de 24 bits:

| Parte | Nombre | Ejemplo (`00:0c:29:e1:6d:92`) | Significado |
|---|---|---|---|
| Primeros 3 bytes | **OUI** (*Organizationally Unique Identifier*) | `00:0c:29` | Identifica al **fabricante** |
| Últimos 3 bytes | **NIC** (*Network Interface Controller Specific*) | `e1:6d:92` | Identifica la **interfaz concreta** de ese fabricante |

## Escaneo ARP de la red local (⏱️ 00:01:07)

El instructor se hace root y lanza un escaneo ARP por la interfaz `ens33`. En la red hay otra máquina virtual de VMware (*Casino Royale*) y un NAS QNAP. El escaneo se explica en detalle más adelante. Aquí es solo un ejemplo.

```bash
sudo su
arp-scan -I ens33 --localnet
```

```text
Interface: ens33, type: EN10MB, MAC: 00:0c:29:e1:6d:92, IPv4: 192.168.111.42
Starting arp-scan 1.9.7 with 256 hosts (https://github.com/royhills/arp-scan)
192.168.111.1   f4:69:42:f4:a7:d0   (Unknown)
192.168.111.34  00:0c:29:e0:c5:45   VMware, Inc.
192.168.111.40  00:31:92:09:32:cb   (Unknown)
192.168.111.33  3c:6a:9d:13:4e:3d   Dexatek Technology LTD.
192.168.111.37  20:f4:78:78:0e:cc   Xiaomi Communications Co Ltd
192.168.111.43  24:5e:be:3d:5d:fa   QNAP Systems, Inc.
192.168.111.39  3c:6a:9d:13:4e:46   Dexatek Technology LTD.
192.168.111.49  04:42:1a:0f:3e:dd   (Unknown)
192.168.111.49  04:42:1a:0f:3e:dd   (Unknown) (DUP: 2)

9 packets received by filter, 0 packets dropped by kernel
Ending arp-scan 1.9.7: 256 hosts scanned in 1.996 seconds (128.26 hosts/sec). 9 responded
```

- `-I ens33`: interfaz de red desde la que se escanea.
- `--localnet`: escanea todo el rango de la red local de esa interfaz.

`arp-scan` muestra la IP, la MAC y el **fabricante** de cada equipo. Así identifica la VM de VMware (`192.168.111.34`) y el NAS QNAP (`192.168.111.43`).

## Cómo se deduce el fabricante: el OUI (⏱️ 00:02:25)

`macchanger -l` lista los OUI conocidos y su fabricante (Cisco, Netgear, Samsung, Cabletron, Apple AirPort Card…). Si filtras sin distinguir mayúsculas (`grep -i`) por `vmware`:

```bash
macchanger -l | grep -i vmware
```

```text
1386 - 00:05:69 - VMware, Inc.
3086 - 00:0c:29 - VMware, Inc.
7161 - 00:1c:14 - VMware, Inc
10601 - 00:50:56 - VMware, Inc.
```

La VM `192.168.111.34` tiene la MAC `00:0c:29:e0:c5:45`. Su OUI, `00:0c:29`, coincide con uno de VMware. Por eso `arp-scan` la etiqueta como **VMware, Inc.** (⏱️ 00:03:19).

> [!tip]
> El OUI te da una idea de a qué te enfrentas: una VM, un NAS, un móvil Xiaomi, un router… No siempre es fiable, pero orienta el reconocimiento.

## La MAC como "DNI" y su falsificación (⏱️ 00:03:45)

Puedes ver la MAC como el **DNI de cada dispositivo**. Aun así, `macchanger` la puede falsificar.

> [!note] Uso en auditorías Wi-Fi
> En el hacking Wi-Fi es habitual cambiar la MAC: se da de baja la tarjeta de red (puesta en modo monitor), se le cambia la MAC y se vuelve a dar de alta. Así se opera con una MAC que no es la real. Esto se verá en un futuro curso de hacking Wi-Fi.

## Práctica Guiada (Manos a la Obra)

1. Localiza tu MAC y separa su OUI:
   ```bash
   ifconfig ens33 | grep ether
   ```
2. Busca el fabricante de tu OUI (cambia `00:0c:29` por el tuyo):
   ```bash
   macchanger -l | grep -i "00:0c:29"
   ```
3. Descubre los equipos de tu red local (usa tu interfaz):
   ```bash
   sudo arp-scan -I ens33 --localnet
   ```
4. Escoge un equipo `(Unknown)` y busca su OUI en `macchanger -l`.

- [ ] MAC propia identificada y dividida en OUI/NIC.
- [ ] Escaneo ARP de la red local ejecutado.
- [ ] Al menos un fabricante identificado por su OUI.

## Preguntas de Repaso

> [!question]- ¿Qué es una dirección MAC y cuántos bits tiene?
> Es el identificador físico de una tarjeta o dispositivo de red. Tiene 48 bits.

> [!question]- ¿Qué son el OUI y el NIC?
> El OUI (primeros 3 bytes) identifica al fabricante. El NIC (últimos 3 bytes) identifica la interfaz concreta.

> [!question]- ¿Cómo sabe `arp-scan` que un equipo es una máquina de VMware?
> Compara el OUI de su MAC (por ejemplo, `00:0c:29`) con una base de datos de fabricantes. Ese OUI pertenece a VMware, Inc.

> [!question]- ¿Qué hacen las opciones `-I ens33` y `--localnet` de `arp-scan`?
> `-I ens33` elige la interfaz desde la que se escanea. `--localnet` escanea todo el rango de la red local de esa interfaz.

> [!question]- ¿Es realmente única la MAC? ¿Para qué se cambia en auditorías?
> No del todo: `macchanger` la puede falsificar. En auditorías Wi-Fi se cambia para operar con una MAC distinta de la real del dispositivo.
