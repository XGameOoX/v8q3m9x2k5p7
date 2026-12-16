---
title: "Tips de subnetting y cálculo veloz de direccionamiento en redes"
source_video: "12 - TIPS de subnetting y cálculo veloz de direccionamiento en redes.mp4"
duration: "00:22:47"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - redes
  - subnetting
  - hack4u
---

# Tips de subnetting y cálculo veloz de direccionamiento en redes

La tabla sirve para entender la lógica de los rangos, pero es lenta. El instructor se reservó para el final el **método aritmético**, el que usa él en auditorías. Se basa en pasar la IP a binario, construir la máscara a partir del CIDR, aplicar un **AND** para obtener el network ID y poner a 1 los bits de host para obtener la broadcast.

## Objetivos de aprendizaje

- Convertir cada octeto entre decimal y binario con `bc` (`obase=2` / `ibase=2`).
- Construir la máscara de red: CIDR bits a 1 y el resto a 0.
- Calcular el **network ID** con `IP AND máscara`.
- Calcular la **broadcast** poniendo a 1 los `32 − CIDR` bits de host.
- Validar los resultados con `jodies.de/ipcalc`.

## El método en 4 pasos (⏱️ 00:00:58)

> [!important] Procedimiento
> 1. **IP a binario**: cada octeto con 8 bits exactos. Añade ceros a la izquierda si faltan.
> 2. **Máscara**: los primeros **CIDR** bits a `1` (parte de red) y los `32 − CIDR` restantes a `0` (parte de host).
> 3. **Network ID** = `IP AND máscara`: un `1` solo donde los dos tienen `1`.
> 4. **Broadcast** = la IP con los `32 − CIDR` bits de host a `1`.

### Conversiones con `bc` (⏱️ 00:01:23)

`obase` es la base de salida (*output*) e `ibase` la de entrada (*input*):

```bash
# Decimal -> binario
echo "obase=2; 172" | bc
# 10101100

# Binario -> decimal
echo "ibase=2; 01111111" | bc
# 127
```

> [!warning]
> `bc` no muestra los ceros a la izquierda: `echo "obase=2; 14" | bc` da `1110`. Complétalo tú hasta 8 bits: `00001110` (⏱️ 00:02:15).

## Ejemplo 1: `172.14.15.16/17` (⏱️ 00:00:58 – 00:08:19)

```text
IP         10101100.00001110.00001111.00010000   172.14.15.16
Máscara    11111111.11111111.10000000.00000000   255.255.128.0   (17 unos)
AND        10101100.00001110.00000000.00000000   172.14.0.0      ← Network ID
Broadcast  10101100.00001110.01111111.11111111   172.14.127.255  (15 bits de host a 1)
```

- El CIDR `/17` indica que los primeros 17 bits son de red y los 15 restantes, de host (⏱️ 00:02:46).
- Tercer octeto de la máscara: `echo "ibase=2; 10000000" | bc` → `128` (⏱️ 00:04:12).
- Hosts de la parte de host: `32 − 17 = 15` (⏱️ 00:06:16).
- Tercer octeto de la broadcast: `echo "ibase=2; 01111111" | bc` → `127` (⏱️ 00:07:37).

> [!tip] Validación
> La web **`jodies.de/ipcalc`** muestra en binario cada paso y las operaciones AND que aplica. Para este caso confirma la máscara `255.255.128.0`, el network `172.14.0.0` y la broadcast `172.14.127.255` (⏱️ 00:07:57).

## Ejemplo 2: `192.112.114.29/13` (⏱️ 00:08:46 – 00:12:49)

```text
IP         11000000.01110000.01110010.00011101   192.112.114.29
Máscara    11111111.11111000.00000000.00000000   255.248.0.0     (13 unos)
AND        11000000.01110000.00000000.00000000   192.112.0.0     ← Network ID
Broadcast  11000000.01110111.11111111.11111111   192.119.255.255 (19 bits de host a 1)
```

- Segundo octeto de la máscara: `11111000` → **248** (⏱️ 00:10:28).
- Bits de host: `32 − 13 = 19` (⏱️ 00:11:23).
- Segundo octeto de la broadcast: `01110111` → **119** (⏱️ 00:12:04).

## Ejemplo 3: `13.51.47.131/4` (⏱️ 00:13:22 – 00:17:12)

```text
IP         00001101.00110011.00101111.10000011   13.51.47.131
Máscara    11110000.00000000.00000000.00000000   240.0.0.0       (4 unos)
AND        00000000.00000000.00000000.00000000   0.0.0.0         ← Network ID
Broadcast  00001111.11111111.11111111.11111111   15.255.255.255  (28 bits de host a 1)
```

> [!note] Caso curioso (⏱️ 00:15:09)
> Los 4 primeros bits de la IP (`0000`) no coinciden con ningún `1` de la máscara, así que el AND da todo ceros: el network ID es **`0.0.0.0`**. La web lo confirma.

## Ejemplo 4: `10.18.51.23/23` (⏱️ 00:17:49 – 00:21:50)

```text
IP         00001010.00010010.00110011.00010111   10.18.51.23
Máscara    11111111.11111111.11111110.00000000   255.255.254.0   (23 unos)
AND        00001010.00010010.00110010.00000000   10.18.50.0      ← Network ID
Broadcast  00001010.00010010.00110011.11111111   10.18.51.255    (9 bits de host a 1)
```

- Tercer octeto de la máscara: `11111110` → **254** (⏱️ 00:19:16).
- Tercer octeto del network ID: `00110010` → **50** (⏱️ 00:20:07).
- `32 − 23 = 9` bits de host: el último bit del tercer octeto (ya a 1 en la IP) y el cuarto octeto entero → `.51.255` (⏱️ 00:20:36 – 00:21:21).

> [!note]
> En el vídeo, el instructor llama a esos 9 bits "parte de red" por un lapsus. Son la **parte de host**.

## Resumen de resultados

| IP/CIDR | Máscara | Network ID | Broadcast |
|---|---|---|---|
| `172.14.15.16/17` | `255.255.128.0` | `172.14.0.0` | `172.14.127.255` |
| `192.112.114.29/13` | `255.248.0.0` | `192.112.0.0` | `192.119.255.255` |
| `13.51.47.131/4` | `240.0.0.0` | `0.0.0.0` | `15.255.255.255` |
| `10.18.51.23/23` | `255.255.254.0` | `10.18.50.0` | `10.18.51.255` |

Con esto termina el bloque de subnetting. Ya sabes calcular dónde operar (escaneo, ataque) cuando un cliente te da una IP con CIDR o una máscara (⏱️ 00:22:20).

## Práctica Guiada (Manos a la Obra)

1. Script de ayuda para pasar una IP a binario con 8 bits por octeto:
   ```bash
   ip2bin() { for o in $(echo "$1" | tr '.' ' '); do printf "%08d." "$(echo "obase=2; $o" | bc)"; done | sed 's/\.$//'; echo; }
   ip2bin 172.14.15.16
   # 10101100.00001110.00001111.00010000
   ```
2. Resuelve a mano (binario, máscara, AND, broadcast) estos casos: `172.16.200.5/20`, `10.0.77.130/26`, `192.168.13.250/21`.
3. Valida cada uno:
   ```bash
   ipcalc 172.16.200.5/20
   ```
   O en `https://jodies.de/ipcalc`.

- [ ] Los cuatro ejemplos del vídeo reproducidos en binario.
- [ ] Tres casos nuevos resueltos con el método aritmético.
- [ ] Resultados validados con `ipcalc`.

## Preguntas de Repaso

> [!question]- ¿Cómo se obtiene el network ID con el método aritmético?
> Aplicando un AND bit a bit entre la IP en binario y la máscara. Solo queda `1` donde ambos tienen `1`.

> [!question]- ¿Cómo se obtiene la broadcast address?
> Poniendo a `1` los `32 − CIDR` bits de host de la IP y manteniendo igual la parte de red.

> [!question]- ¿Qué hacen `obase=2` e `ibase=2` en `bc`?
> `obase=2` muestra el resultado en binario (decimal → binario). `ibase=2` interpreta la entrada como binaria (binario → decimal).

> [!question]- ¿Por qué el network ID de `13.51.47.131/4` es `0.0.0.0`?
> Porque los 4 primeros bits de 13 (`0000 1101`) son ceros. Al hacer AND con `1111 0000` el resultado es todo ceros.

> [!question]- Calcula el network ID y la broadcast de `10.18.51.23/23`.
> Máscara `255.255.254.0`. Tercer octeto: `00110011 AND 11111110 = 00110010` → 50. Network ID `10.18.50.0`, broadcast `10.18.51.255`.

> [!question]- ¿Cuándo conviene la tabla y cuándo el método aritmético?
> La tabla ayuda a entender la lógica de los rangos. El método aritmético es más rápido en una auditoría real, sin preparar nada.
