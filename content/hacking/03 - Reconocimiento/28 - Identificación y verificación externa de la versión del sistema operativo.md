---
title: "Identificación y verificación externa de la versión del sistema operativo"
source_video: "28 - Identificación y verificación externa de la versión del sistema operativo.mp4"
duration: "00:05:44"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - reconocimiento
  - ttl
  - hack4u
---

# Identificación y verificación externa de la versión del sistema operativo

`nmap -O` detecta el sistema operativo, pero es **agresivo**: envía muchos sondeos. Hay una forma mucho más rápida y discreta de hacerse una primera idea: mirar el **TTL** de la respuesta a un `ping`.

## Objetivos de aprendizaje

- Entender qué es el TTL (*Time To Live*).
- Distinguir Linux y Windows por el TTL de un `ping`.
- Usar un script que automatiza la detección.

## Comparar dos pings (⏱️ 00:00:29)

```bash
arp-scan -I ens33 --localnet --ignoredups

ping -c1 192.168.111.42    # Equipo propio (Linux)
# 64 bytes from 192.168.111.42: icmp_seq=1 ttl=64 time=...

ping -c1 192.168.111.49    # Otro equipo de la red
# 64 bytes from 192.168.111.49: icmp_seq=1 ttl=128 time=...
```

La diferencia está en el valor **`ttl`** (⏱️ 00:01:19).

## ¿Qué es el TTL? (⏱️ 00:01:19)

El TTL es un temporizador incluido en los paquetes que indica cuánto tiempo (en la práctica, cuántos saltos) puede vivir un paquete antes de descartarse. Su **valor inicial depende del sistema operativo** (⏱️ 00:01:45):

| Sistema | TTL inicial típico |
|---|---|
| Linux / Unix | **64** |
| Windows | **128** |
| Algunos equipos de red, Solaris, FreeBSD en ciertos casos | 255 |

Cada router que atraviesa el paquete resta 1. Por eso un Windows a dos saltos puede responder con 126. En la red local se ve el valor exacto.

> [!warning]
> El TTL **se puede modificar**. Es un indicio, no una prueba. Sin cambios en la configuración, sirve para una primera aproximación (⏱️ 00:02:18).

## Script `whichSystem.py` (⏱️ 00:03:06)

El instructor usa un pequeño script en Python 3, creado en un directo de Twitch, que se comparte en la descripción de la clase:

1. Lanza un `ping` a la IP.
2. Extrae el TTL.
3. Decide por rangos (⏱️ 00:03:32 – 00:03:55):
   - **0–64** → Linux.
   - **65–128** → Windows.
   - Otro valor → *Not found*.

Esta es una versión equivalente, no el archivo original:

```python
#!/usr/bin/env python3
import re, subprocess, sys

if len(sys.argv) != 2:
    print(f"\n[!] Uso: python3 {sys.argv[0]} <direccion-ip>\n")
    sys.exit(1)

def get_ttl(ip):
    out = subprocess.run(["ping", "-c", "1", ip], capture_output=True, text=True).stdout
    m = re.search(r"ttl=(\d+)", out)
    return int(m.group(1)) if m else None

def get_os(ttl):
    if ttl is None:
        return "Not Found"
    if 0 <= ttl <= 64:
        return "Linux"
    if 65 <= ttl <= 128:
        return "Windows"
    return "Not Found"

ip = sys.argv[1]
ttl = get_ttl(ip)
print(f"\n\t{ip} (ttl -> {ttl}): {get_os(ttl)}\n")
```

> [!note]
> Los rangos son simplificados: en 65–128 o en 0–64 no solo hay Windows o Linux. Pero son los sistemas más comunes en las máquinas del curso (⏱️ 00:03:55 – 00:04:21).

### Instalación y uso (⏱️ 00:04:21)

Colócalo en un directorio del `PATH` (por ejemplo, `/usr/bin`) y dale permisos de ejecución:

```bash
mv whichSystem.py /usr/bin/
chmod +x /usr/bin/whichSystem.py

whichSystem.py 192.168.111.42   # -> Linux
whichSystem.py 192.168.111.49   # -> Windows
```

> [!tip]
> Para ver dónde está un script y mostrarlo con resaltado: `which whichSystem.py | xargs bat` (⏱️ 00:03:06).

## Práctica Guiada (Manos a la Obra)

1. Haz `ping -c1` a tu propio equipo y a otro de tu red. Anota el TTL de cada uno.
2. Crea el script de arriba, dale permisos y colócalo en el `PATH`.
3. Ejecútalo contra varios equipos de tu red y compáralo con `sudo nmap -O <IP>`.
4. Haz `ping` a una IP de Internet (por ejemplo, `8.8.8.8`) y explica por qué el TTL no es exactamente 64, 128 ni 255.

- [ ] TTL observado en Linux y en Windows.
- [ ] Script funcionando desde el `PATH`.
- [ ] Resultado comparado con `nmap -O`.

## Preguntas de Repaso

> [!question]- ¿Qué TTL inicial suelen tener Linux y Windows?
> Linux, 64. Windows, 128.

> [!question]- ¿Por qué el método del TTL es más discreto que `nmap -O`?
> Porque solo envía un `ping`, mientras que `nmap -O` lanza muchos sondeos para hacer *fingerprinting* del sistema.

> [!question]- ¿Por qué un host remoto puede responder con un TTL de 116?
> Porque cada router intermedio resta 1. 116 sugiere un Windows (128) a 12 saltos.

> [!question]- ¿Es fiable al 100 % la detección por TTL?
> No. El TTL se puede modificar y hay otros sistemas con los mismos valores. Es solo una primera aproximación.
