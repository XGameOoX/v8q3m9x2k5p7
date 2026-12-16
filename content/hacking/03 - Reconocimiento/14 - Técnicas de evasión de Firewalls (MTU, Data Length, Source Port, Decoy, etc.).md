---
title: "Técnicas de evasión de firewalls (MTU, Data Length, Source Port, Decoy, etc.)"
source_video: "14 - Técnicas de evasión de Firewalls (MTU, Data Length, Source Port, Decoy, etc.).mp4"
duration: "00:23:40"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - reconocimiento
  - nmap
  - firewall
  - hack4u
---

# Técnicas de evasión de firewalls (MTU, Data Length, Source Port, Decoy, etc.)

Un puerto que aparece como `filtered`, o que solo se ve desde dentro de la máquina, suele indicar un firewall. Nmap tiene parámetros para intentar eludir firewalls e IDS: fragmentación, MTU, *decoys*, puerto de origen, longitud de datos y MAC falsa. En esta lección se analiza cada uno con `tcpdump` y Wireshark. También se presentan el **SYN Scan** (`-sS`) y el escaneo rápido que usa el instructor.

## Objetivos de aprendizaje

- Definir qué es un firewall y qué es un IDS.
- Usar `-f`, `--mtu`, `-D`, `--source-port`, `--data-length` y `--spoof-mac`.
- Verificar cada técnica en Wireshark con filtros como `ip.flags.mf == 1` e `ip.dst`.
- Entender por qué el **SYN Scan** (`-sS`) es rápido y sigiloso.
- Lanzar el escaneo inicial recomendado con `--min-rate 5000`.

## ¿Qué es un firewall? (⏱️ 00:00:06)

> [!important] Definición
> Un **firewall** es un sistema de seguridad de red que **supervisa y controla el tráfico entrante y saliente** según reglas de seguridad predeterminadas.

Al enumerar una máquina puedes ver, por ejemplo, 4 puertos abiertos. Una vez dentro, con `netstat` o `ss` puedes ver **más puertos abiertos internamente**. Es normal: las reglas de firewall impiden verlos desde fuera. Esos puertos se pueden hacer accesibles con **port forwarding**, que se verá más adelante (⏱️ 00:00:35).

Las opciones de evasión están en la sección *FIREWALL/IDS EVASION AND SPOOFING* de `nmap --help` (⏱️ 00:05:44). Un **IDS** (*Intrusion Detection System*) es un sistema de detección de intrusos que hace saltar alarmas ante accesos no autorizados (⏱️ 00:06:17).

## Fragmentación de paquetes: `-f` (⏱️ 00:01:13)

> [!warning]
> No confundas `-f` (fragmentar) con `-F` (*fast*, escaneo rápido). El instructor **no recomienda** `-F` porque da muchos falsos positivos y falsos negativos.

```bash
nmap -p22 192.168.111.1 -f
```

En lugar de enviar el sondeo en un solo paquete, se envía **fragmentado**. El destino lo **reensambla** después. Algunos firewalls esperan un paquete concreto, y fragmentarlo puede revelar puertos filtrados (⏱️ 00:04:38).

### Verificarlo en Wireshark (⏱️ 00:02:29)

```bash
tcpdump -i ens33 -w Captura.cap -v
wireshark Captura.cap &>/dev/null & disown
```

Filtro para ver solo los paquetes fragmentados (`0` muestra los normales):

```text
ip.flags.mf == 1
```

![Wireshark mostrando dos paquetes "Fragmented IP protocol (proto=TCP 6, off=0 / off=8) [Reassembled in #25]" y el SYN reensamblado hacia el puerto 22 del router, seguido de SYN-ACK y RST](assets/14_tecnicas_de_evasion_de_firewalls_mtu_data_length_source_p/14_tecnicas_de_evasion_de_firewalls_mtu_data_length_source_p_04m38s.png)

Se ven dos fragmentos `Fragmented IP protocol ... [Reassembled in #25]`. El paquete 25 es el `SYN` reensamblado con `Destination Port: 22`.

## MTU: `--mtu` (⏱️ 00:04:38)

La **MTU** (*Maximum Transmission Unit*) también puede estar fijada en el firewall. Si usas un valor **inferior** al esperado, quizá eludas la restricción. Debe ser **múltiplo de 8**:

```bash
nmap -p22 192.168.111.1 --mtu 8
nmap -p22 192.168.111.1 --mtu 16
nmap -p22 192.168.111.1 --mtu 17
# data payload MTU must be greater than 0 and multiple of 8
```

## Señuelos: `-D` (decoy) (⏱️ 00:06:17)

`-D` **falsifica direcciones IP de origen**. Así, además de tu IP, aparecen otras:

```bash
nmap -p22 192.168.111.1 -D 192.168.111.215
```

En Wireshark (`tcp.port == 22`) se ve un `SYN` desde la IP real (`.42`) y **otro desde `.215`** (⏱️ 00:07:28).

Se pueden poner muchas IP separadas por comas (⏱️ 00:08:04):

```bash
nmap --top-ports 500 --open -T5 192.168.111.1 -D 192.168.111.2,192.168.111.3,...,192.168.111.100 -v -n
```

Con el filtro `ip.dst == 192.168.111.1` aparecen cientos de orígenes y **es difícil saber cuál es la IP real** (⏱️ 00:09:14).

> [!tip]
> Si el firewall solo permite a **una IP concreta** ver un puerto, falsificar esa IP como origen puede mostrar el puerto como abierto (⏱️ 00:08:42).

## Puerto de origen: `--source-port` (⏱️ 00:10:03)

Al enviar un paquete, tu equipo abre temporalmente un **puerto aleatorio de origen** (por ejemplo, `45365`) y la respuesta llega a ese puerto (⏱️ 00:10:53).

Algunos firewalls tienen una **lista blanca de puertos de origen** (por ejemplo, el 53/DNS). Puedes fijarlo:

```bash
nmap -p22 --open -T5 -v -n 192.168.111.1 --source-port 53
```

En Wireshark, la columna *Info* muestra `53 → 22` (⏱️ 00:12:49).

## Longitud de los datos: `--data-length` (⏱️ 00:13:17)

Un `SYN` normal de Nmap mide **58 bytes**. Algunos firewalls reconocen los tamaños de paquete típicos de herramientas de escaneo y los bloquean. Con `--data-length` se añaden bytes a esa base:

```bash
nmap -p22 192.168.111.1 --data-length 21
```

En Wireshark, la columna `Length` pasa de 58 a **79** (58 + 21) (⏱️ 00:15:06).

## Falsificar la MAC: `--spoof-mac` (⏱️ 00:16:05)

```bash
nmap -p22 192.168.111.1 --spoof-mac Dell
nmap -p22 192.168.111.1 --spoof-mac 00:11:22:33:44:55 -Pn
```

- Puedes indicar un **fabricante** (`Dell`, `VMware`…). Nmap usa un OUI suyo.
- O una **MAC concreta**.
- Con una MAC falsa, Nmap puede creer que el host está caído. Entonces hace falta **`-Pn`** (⏱️ 00:16:39).

> [!note]
> En la prueba contra el router no detecta el 22 como abierto. No siempre funciona. Es útil cuando hay equipos **autorizados por su MAC**: los identificas con un escaneo ARP y suplantas su MAC (⏱️ 00:17:44).

## SYN Scan: `-sS` (⏱️ 00:18:36)

| Situación | TCP Connect (`-sT`) | SYN Scan (`-sS`) |
|---|---|---|
| Puerto cerrado | `SYN` → `RST` | `SYN` → `RST` |
| Puerto abierto | `SYN` → `SYN-ACK` → **`ACK`** | `SYN` → `SYN-ACK` → **`RST`** |

Al responder al `SYN-ACK` con un **`RST`**, la conexión **no se completa**. Algunos firewalls y aplicaciones **solo registran conexiones completas** (las que reciben el `ACK`), así que el escaneo deja menos rastro. Además, es **más rápido** (⏱️ 00:19:13 – 00:19:38).

En Wireshark (`tcp.port == 22`) se ve `SYN` → `SYN, ACK` → `RST` (⏱️ 00:22:06).

> [!note]
> No evita el registro al 100%, pero muchas aplicaciones y firewalls solo registran conexiones completadas (⏱️ 00:22:37).

## El escaneo inicial del instructor (⏱️ 00:20:03)

```bash
nmap -p- --open -sS --min-rate 5000 -v -n -Pn 192.168.111.1
```

| Parámetro | Función |
|---|---|
| `-p-` | Todo el rango de puertos. |
| `--open` | Solo puertos abiertos. |
| `-sS` | SYN Scan: rápido y sigiloso. |
| `--min-rate 5000` | No enviar menos de 5000 paquetes por segundo. `--max-rate` fija un máximo. |
| `-v` | Resultados en tiempo real. |
| `-n` | Sin resolución DNS. |
| `-Pn` | Sin descubrimiento de host: menos validaciones, más rápido. |

> [!tip] Por qué 5000 (⏱️ 00:20:45)
> Según la experiencia del instructor, con 5000 el escaneo es rápido y preciso: no salen falsos positivos. Con 10 000 o más sí ha tenido problemas.

## Práctica Guiada (Manos a la Obra)

> [!warning]
> Solo contra equipos propios o autorizados.

1. Abre una captura en otra terminal:
   ```bash
   sudo tcpdump -i <interfaz> -w Captura.cap -v
   ```
2. Prueba cada técnica contra tu router, una por captura, y ábrela en Wireshark:
   ```bash
   sudo nmap -p22 <IP_ROUTER> -f                 # filtro: ip.flags.mf == 1
   sudo nmap -p22 <IP_ROUTER> --mtu 16
   sudo nmap -p22 <IP_ROUTER> -D <IP_FALSA>      # filtro: tcp.port == 22
   sudo nmap -p22 <IP_ROUTER> --source-port 53   # mira la columna Info
   sudo nmap -p22 <IP_ROUTER> --data-length 21   # mira la columna Length
   sudo nmap -p22 <IP_ROUTER> --spoof-mac Dell -Pn
   ```
3. Compara `-sT` y `-sS` sobre un puerto abierto. Comprueba que `-sS` responde con `RST` en lugar de `ACK`.
4. Lanza el escaneo inicial completo:
   ```bash
   sudo nmap -p- --open -sS --min-rate 5000 -v -n -Pn <IP_ROUTER>
   ```

- [ ] Fragmentación vista con `ip.flags.mf == 1`.
- [ ] Decoys, source port y data length verificados en Wireshark.
- [ ] Diferencia entre `-sT` y `-sS` observada.
- [ ] Escaneo inicial con `--min-rate 5000` hecho.

## Preguntas de Repaso

> [!question]- ¿Por qué puede haber más puertos abiertos dentro de una máquina de los que se ven desde fuera?
> Porque un firewall impide verlos externamente. Desde dentro se ven con `netstat` o `ss`, y se pueden exponer con port forwarding.

> [!question]- ¿Qué diferencia hay entre `-f` y `-F` en Nmap?
> `-f` fragmenta los paquetes para eludir firewalls. `-F` es un escaneo rápido de pocos puertos que da falsos positivos y negativos.

> [!question]- ¿Qué condición debe cumplir el valor de `--mtu`?
> Ser mayor que 0 y múltiplo de 8.

> [!question]- ¿Qué consigue `-D` con varias IP?
> Que el destino reciba sondeos desde muchas IP falsas, lo que dificulta identificar la IP real del atacante.

> [!question]- ¿Por qué es útil `--source-port 53`?
> Porque algunos firewalls dejan pasar el tráfico que sale de puertos de origen en lista blanca, como el 53 (DNS).

> [!question]- ¿Qué diferencia hay entre `-sS` y `-sT` ante un puerto abierto?
> `-sT` completa el handshake con `ACK`. `-sS` responde al `SYN-ACK` con `RST`, sin completar la conexión. Es más rápido y deja menos rastro.

> [!question]- ¿Qué hace `--min-rate 5000` y por qué ese valor?
> Obliga a enviar al menos 5000 paquetes por segundo. Según el instructor, es rápido sin perder precisión.
