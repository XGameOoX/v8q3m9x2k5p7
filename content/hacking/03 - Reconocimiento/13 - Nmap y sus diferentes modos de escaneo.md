---
title: "Nmap y sus diferentes modos de escaneo"
source_video: "13 - Nmap y sus diferentes modos de escaneo.mp4"
duration: "00:26:33"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - reconocimiento
  - nmap
  - hack4u
---

# Nmap y sus diferentes modos de escaneo

Para comprometer un sistema, primero hay que saber **qué puertos están abiertos**, porque por ellos se exponen los servicios. Con esta lección empieza la **fase de reconocimiento**. Se ven los parámetros básicos de **Nmap** contra el router de casa: rangos de puertos, estados, velocidad, TCP Connect, UDP, *ping sweep*, detección de SO y detección de versiones. También se analiza el tráfico con `tcpdump` y Wireshark.

## Objetivos de aprendizaje

- Escanear puertos concretos, rangos, todo el rango (`-p-`) o los más comunes (`--top-ports`).
- Interpretar los estados `open`, `closed` y `filtered`.
- Acelerar el escaneo con `-n`, `-T0`…`-T5` y `-Pn`, y verlo en tiempo real con `-v`.
- Entender el **TCP Connect Scan** (`-sT`) y comprobarlo con `tcpdump` y Wireshark.
- Escanear por **UDP** (`-sU`).
- Descubrir hosts con un *ping sweep* (`-sn`), detectar el SO (`-O`) y las versiones (`-sV`).

## Preparación: la IP del router (⏱️ 00:00:27)

Hay **65 535 puertos** por protocolo. Por defecto, Nmap escanea **TCP**. El instructor practica contra su router, cuya IP obtiene de la columna *Gateway*:

```bash
route -n
```

En su caso es `192.168.111.1`. En tu red puede ser `192.168.0.1`, `192.168.1.1`, etc.

## Selección de puertos: `-p` (⏱️ 00:00:49)

La **IP del objetivo va siempre al final**.

```bash
nmap -p22 192.168.111.1          # Un único puerto
nmap -p1-100 192.168.111.1       # Rango de puertos
nmap -p- 192.168.111.1           # Todo el rango (1-65535)
```

> [!warning] Sin `-p-` no escaneas todo (⏱️ 00:02:11)
> Sin `-p`, Nmap escanea solo los **1000 puertos más comunes**. Para ver todos los puertos hace falta `-p-`. El escaneo tarda más.

### Estados de un puerto (⏱️ 00:02:34)

| Estado | Significado |
|---|---|
| `open` | El puerto ofrece un servicio. |
| `closed` | No hay servicio escuchando. |
| `filtered` | Nmap no puede saber con certeza si está abierto. A menudo se debe a reglas de **firewall**. |

En el router salen abiertos el **22** (SSH), el **80** (HTTP), el **443** (HTTPS) y el **16667** (*unknown*). El **23** (Telnet) sale como `filtered` (⏱️ 00:03:02). La columna `SERVICE` orienta, pero no es muy descriptiva. Hay escaneos más exhaustivos.

### Los puertos más comunes: `--top-ports` (⏱️ 00:04:09)

```bash
nmap --top-ports 500 192.168.111.1
```

Nmap tiene una lista interna de los puertos **más usados**. No son los puertos del 1 al 500. Cuantos menos puertos escanees, más rápido va.

### Solo puertos abiertos: `--open` (⏱️ 00:05:26)

```bash
nmap -p- --open 192.168.111.1
```

> [!tip]
> En el primer escaneo, el instructor no mira los puertos filtrados. Solo vuelve a ellos si no encuentra nada abierto o útil, porque un puerto filtrado puede aceptar conexiones (⏱️ 00:05:06).

## Ver resultados en tiempo real: `-v` (⏱️ 00:05:53)

```bash
nmap -p- --open -v 192.168.111.1
```

Con `-v` (*verbose*) ves los puertos abiertos a medida que se descubren y puedes adelantar trabajo en otra ventana. Al pulsar Enter durante el escaneo se muestra el **porcentaje de progreso**.

> [!note] Velocidad frente a precisión (⏱️ 00:06:43)
> En el primer escaneo interesa ir lo más rápido posible. Pero ir rápido puede hacer que un puerto se marque mal: cerrado cuando está abierto, o al revés.

## Desactivar la resolución DNS: `-n` (⏱️ 00:07:08)

Por defecto Nmap aplica *Parallel DNS resolution*. El manual (`man nmap`, busca `/-n`) explica que `-n` la desactiva.

> [!important]
> La **resolución DNS** traduce nombres de dominio a direcciones IP. Es cómoda, pero en algunas máquinas tarda **uno o dos minutos o más**. Con `-n` lo evitas y siempre ganas algo de velocidad (⏱️ 00:08:22).

## Plantillas de temporizado: `-T` (⏱️ 00:08:44)

```bash
nmap -p- --open -T5 -v -n 192.168.111.1
```

| Plantilla | Nombre | Uso |
|---|---|---|
| `-T0` | *paranoid* | Extremadamente lento y sigiloso. |
| `-T1` | *sneaky* | Sigiloso. |
| `-T2` | *polite* | Amable. |
| `-T3` | *normal* | Por defecto. |
| `-T4` | *aggressive* | Agresivo. |
| `-T5` | *insane* | El más rápido. |

Con `-T0` el escaneo va tan lento que casi no avanza. A más lento, más sigiloso (⏱️ 00:10:25).

## TCP Connect Scan: `-sT` (⏱️ 00:10:32)

`-sT` completa el **Three-Way Handshake**:

- Puerto **cerrado**: `SYN` → **`RST`** (*reset*).
- Puerto **abierto**: `SYN` → **`SYN-ACK`** → `ACK` (conexión establecida).

### Comprobarlo con `tcpdump` y Wireshark (⏱️ 00:11:49)

1. Identifica tu interfaz con `ifconfig` o `iwconfig`. En su caso es `ens33`.
2. Captura el tráfico en un archivo:
   ```bash
   tcpdump -i ens33 -w Captura.cap -v
   ```
   - `-i`: interfaz.
   - `-w`: archivo donde se escribe la captura (*write*).
   - `-v`: muestra el número de paquetes capturados.
3. En otra terminal, escanea un puerto abierto:
   ```bash
   nmap -p22 -sT --open -v -n 192.168.111.1
   ```
4. Para la captura y ábrela en Wireshark en segundo plano, independiente de la terminal (⏱️ 00:13:40):
   ```bash
   wireshark Captura.cap &>/dev/null & disown
   ```
5. Filtra en Wireshark:
   ```text
   tcp.port == 22
   ```
   Se ven `SYN` → `SYN, ACK` (del router `192.168.111.1`) → `ACK` y, después, un `RST`, porque la conexión no se mantiene (⏱️ 00:14:30).
6. Repite con un puerto cerrado (`-p127`) y filtra con `tcp.port == 127`. Se ve `SYN` → **`RST, ACK`** directamente (⏱️ 00:16:18).

> [!tip]
> `tcpdump` también acepta `-n` para no resolver nombres. Si ya usas `-n` en Nmap, apenas cambia nada (⏱️ 00:15:21).

## No hacer descubrimiento de host: `-Pn` (⏱️ 00:16:38)

Por defecto, Nmap comprueba si el host está activo antes de escanear. Si cree que está apagado, no escanea y recomienda usar `-Pn`.

```bash
nmap -p- --open -T5 -v -n -Pn 192.168.111.1
```

`-Pn` da por hecho que el host está activo (*All addresses will be marked 'up'*) y se salta el descubrimiento por ARP. Puede que tengas que usarlo según la máquina. En combinación con el **SYN scan** (`-sS`, siguiente clase) acelera mucho el escaneo (⏱️ 00:17:52).

## Escaneo UDP: `-sU` (⏱️ 00:18:15)

```bash
nmap -sU --top-ports 500 --open -v 192.168.111.1
```

El escaneo UDP es **mucho más lento** que el TCP. Limitar los puertos (`--top-ports`) ayuda. Para todo el rango hay opciones como `--min-rate`. Sin `--open` también verías puertos filtrados, como SNMP o TFTP (⏱️ 00:19:32).

## Descubrir hosts: *ping sweep* `-sn` (⏱️ 00:20:22)

`-sn` hace un barrido con trazas ICMP para ver qué equipos están encendidos (*ping sweep*):

```bash
nmap -sn 192.168.111.0/24
```

```text
Starting Nmap 7.92 ( https://nmap.org ) at 2022-12-15 15:26 WET
Nmap scan report for 192.168.111.1
Host is up (0.0014s latency).
MAC Address: F4:69:42:F4:A7:D0 (Askey Computer)
Nmap scan report for 192.168.111.40
Host is up (0.012s latency).
MAC Address: 00:31:92:09:32:CB (TP-Link Limited)
Nmap scan report for 192.168.111.41
Host is up (0.015s latency).
MAC Address: 3C:6A:9D:13:4E:3D (Dexatek Technology)
Nmap scan report for 192.168.111.43
Host is up (0.013s latency).
MAC Address: 24:5E:BE:3D:5D:FA (Qnap Systems)
Nmap scan report for 192.168.111.44
Host is up (0.024s latency).
MAC Address: 3C:6A:9D:13:4E:46 (Dexatek Technology)
Nmap scan report for 192.168.111.49
Host is up (0.00027s latency).
MAC Address: 04:42:1A:0F:3E:DD (Asustek Computer)
Nmap scan report for 192.168.111.42
Host is up.
Nmap done: 256 IP addresses (7 hosts up) scanned in 2.81 seconds
```

Para quedarte solo con las IP, filtra con una expresión regular (1 a 3 dígitos por octeto, puntos escapados) y ordénalas (⏱️ 00:21:46 – 00:22:17):

```bash
nmap -sn 192.168.111.0/24 | grep -oP '\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}' | sort -t. -k4 -n
```

## Detección del sistema operativo: `-O` (⏱️ 00:22:43)

```bash
nmap -O 192.168.111.42
```

Nmap intenta adivinar si el equipo es Windows o Linux. En el ejemplo da *Running: Linux 2.6.x*, que no es muy acertado.

> [!warning]
> El instructor **no lo recomienda**: es **muy agresivo** y hace muchas peticiones innecesarias. Más adelante se ve otra forma de detectar el SO (⏱️ 00:23:31).

## Detección de versiones: `-sV` (⏱️ 00:23:55)

Con los puertos abiertos ya conocidos, se lanza un *fingerprinting* para averiguar el servicio y la versión:

```bash
nmap -p22,80 -sV 192.168.111.1
```

```text
PORT   STATE SERVICE VERSION
22/tcp open  ssh     Dropbear sshd 2019.78 (protocol 2.0)
80/tcp open  http    micro_httpd
MAC Address: F4:69:42:F4:A7:D0 (Askey Computer)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

> [!tip] Por qué vale oro (⏱️ 00:25:03)
> Saber que el SSH es **Dropbear 2019.78**, una versión antigua, permite buscar **vulnerabilidades públicas** asociadas. No siempre se obtiene tanto: `micro_httpd` no dice mucho, y entonces toca abrir la web y enumerarla a mano.

## Práctica Guiada (Manos a la Obra)

1. Obtén la IP de tu router:
   ```bash
   route -n
   ```
2. Escanea todo el rango TCP, rápido y solo los abiertos:
   ```bash
   sudo nmap -p- --open -T5 -v -n <IP_ROUTER>
   ```
3. Captura con `tcpdump` un escaneo `-sT` de un puerto abierto y otro de uno cerrado. Ábrelos en Wireshark y localiza `SYN`/`SYN-ACK`/`ACK` y `SYN`/`RST`.
4. Lanza un escaneo UDP de los 100 puertos más comunes:
   ```bash
   sudo nmap -sU --top-ports 100 -v <IP_ROUTER>
   ```
5. Descubre los equipos de tu red y extrae solo las IP:
   ```bash
   sudo nmap -sn <RED>/24 | grep -oP '\d{1,3}(\.\d{1,3}){3}' | sort -u
   ```
6. Detecta las versiones de los puertos abiertos:
   ```bash
   nmap -p<PUERTOS> -sV <IP_ROUTER>
   ```

> [!warning]
> Escanea solo equipos propios o con autorización.

- [ ] Escaneo completo de puertos TCP hecho.
- [ ] Handshake y `RST` vistos en Wireshark.
- [ ] Escaneo UDP y *ping sweep* hechos.
- [ ] Versiones de servicios identificadas.

## Preguntas de Repaso

> [!question]- ¿Qué diferencia hay entre `nmap <IP>` y `nmap -p- <IP>`?
> Sin `-p`, Nmap escanea los 1000 puertos más comunes. Con `-p-` escanea los 65 535.

> [!question]- ¿Qué significa que un puerto esté `filtered`?
> Que Nmap no puede saber con certeza si está abierto, normalmente por reglas de firewall. Aun así puede aceptar conexiones.

> [!question]- ¿Qué respuesta da un puerto cerrado en un TCP Connect Scan? ¿Y uno abierto?
> Cerrado: `RST`. Abierto: `SYN-ACK`, y Nmap responde con `ACK`.

> [!question]- ¿Para qué sirven `-n`, `-T5` y `-Pn`?
> `-n` desactiva la resolución DNS. `-T5` usa la plantilla de temporizado más rápida (*insane*). `-Pn` da el host por activo y se salta el descubrimiento.

> [!question]- ¿Qué hace `-sn` y para qué se usa?
> Un *ping sweep*: descubre qué hosts están activos en un rango sin escanear puertos.

> [!question]- ¿Por qué no recomienda el instructor `-O`?
> Porque es muy agresivo y hace muchas peticiones innecesarias. El SO se puede detectar de otras formas.

> [!question]- ¿Qué aporta `-sV`?
> Identifica el servicio y la versión de cada puerto (por ejemplo, Dropbear sshd 2019.78). Con eso se buscan vulnerabilidades públicas.
