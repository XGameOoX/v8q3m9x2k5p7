---
title: "Subnetting: máscaras de subred, tipos de clase e interpretación de prefijos de red"
source_video: "09 - Subnetting – Máscaras de subred, tipos de clase e interpretación de prefijos de red.mp4"
duration: "00:11:40"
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

# Subnetting: máscaras de subred, tipos de clase e interpretación de prefijos de red

En esta lección se completa la "chuletilla" con el total de hosts de cada CIDR y el valor de la máscara que sustituye a la `x`. Con ella se resuelve el primer ejercicio de auditoría: a partir de `IP/CIDR`, obtener la máscara de red, los hosts utilizables, el *network ID* y la *broadcast address*.

## Objetivos de aprendizaje

- Completar la fila **Total Hosts** de `/1` a `/32` duplicando el valor en cada paso.
- Completar la fila **Subnet Mask (Sustituir X)**.
- Identificar el octeto que varía según la clase (A, B, C).
- Restar 2 al total (network ID y broadcast) para obtener los hosts asignables.
- Calcular la máscara, los hosts, el network ID y la broadcast de `192.168.1.0/26`.

## Total Hosts: duplicar en cada paso (⏱️ 00:00:29)

En la hoja `Bits`, una `/32` (todos los bits a 1) da **1 host**. Cada bit que pasa a `0` **duplica** el total: 2, 4, 8, 16, 32, 64… (⏱️ 00:01:03).

En la chuleta se rellena así:

1. En `/32` (celda `I12`) escribe `1`.
2. En `/31` escribe `=I12*2` y arrastra la fórmula hacia la izquierda hasta `/25` (⏱️ 00:01:39).
3. En `/24` escribe `=B12*2` y arrastra. Repite en cada bloque (`=I9*2`, `=B9*2`, `=I6*2`, `=B6*2`, `=I3*2`…) (⏱️ 00:02:27 – 00:03:36).

Cuanto **más se acerca el CIDR a `/1`**, más hosts caben en la red (⏱️ 00:02:56).

## Subnet Mask: el valor de la `x` (⏱️ 00:03:36)

En la hoja `Bits`, con el último octeto:

- `/32` → todo a 1 → **255**
- `/31` → último bit a 0 → **254**
- `/30` → **252**
- `/29` → **248**

Cada paso resta el doble que el anterior: −1, −2, −4… (⏱️ 00:05:15).

> [!tip] Truco para rellenarla sin ir hacia atrás (⏱️ 00:05:38)
> En `/25` (Total Hosts = 128), la máscara vale **128**. Desde ahí, cada celda es la máscara anterior más el total de hosts de la columna siguiente: `=B13+C12` → 128 + 64 = 192. Arrastra la fórmula hasta `/32` → 255.

### Chuleta completa

| CIDR | /1 | /2 | /3 | /4 | /5 | /6 | /7 | /8 |
|---|---|---|---|---|---|---|---|---|
| Subnet `x.0.0.0` — Total Hosts | 2.147.483.648 | 1.073.741.824 | 536.870.912 | 268.435.456 | 134.217.728 | 67.108.864 | 33.554.432 | 16.777.216 |

| CIDR | /9 | /10 | /11 | /12 | /13 | /14 | /15 | /16 |
|---|---|---|---|---|---|---|---|---|
| **Clase A** `255.x.0.0` — Total Hosts | 8.388.608 | 4.194.304 | 2.097.152 | 1.048.576 | 524.288 | 262.144 | 131.072 | 65.536 |

| CIDR | /17 | /18 | /19 | /20 | /21 | /22 | /23 | /24 |
|---|---|---|---|---|---|---|---|---|
| **Clase B** `255.255.x.0` — Total Hosts | 32.768 | 16.384 | 8.192 | 4.096 | 2.048 | 1.024 | 512 | 256 |

| CIDR | /25 | /26 | /27 | /28 | /29 | /30 | /31 | /32 |
|---|---|---|---|---|---|---|---|---|
| **Clase C** `255.255.255.x` — Total Hosts | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| **Subnet Mask (Sustituir X)** | 128 | 192 | 224 | 240 | 248 | 252 | 254 | 255 |

> [!note]
> La fila de máscara vale para **los cuatro bloques**: se mira la posición del CIDR dentro de su bloque de 8. Por ejemplo, `/21` es la 5.ª columna del bloque B, igual que `/29` en el C. Su `x` es **248**, así que `/21` = `255.255.248.0` (⏱️ 00:06:09).

### Clase y octeto afectado (⏱️ 00:06:40)

| Bloque de CIDR | Plantilla | Octeto que varía |
|---|---|---|
| `/1`–`/8` | `x.0.0.0` | 1.º |
| `/9`–`/16` (Clase A) | `255.x.0.0` | 2.º |
| `/17`–`/24` (Clase B) | `255.255.x.0` | 3.º |
| `/25`–`/32` (Clase C) | `255.255.255.x` | 4.º |

## Network ID y broadcast: restar 2 (⏱️ 00:07:30)

> [!important]
> En toda red, la **primera dirección** es el **Network ID** y la **última** es la **Broadcast Address**. No se asignan a equipos. Por eso, a los **hosts asignables** siempre hay que **restarles 2**.

Para los ejercicios se añade una tabla con las columnas **Network Mask**, **Total Hosts**, **Network ID** y **Broadcast Address** (⏱️ 00:07:58 – 00:08:27).

## Ejercicio: `192.168.1.0/26` (⏱️ 00:08:58)

Supuesto: en una auditoría te dicen que los dispositivos a auditar están en `192.168.1.0/26`.

1. **Máscara**: `/26` está en el bloque C y su `x` vale 192 → **`255.255.255.192`** (⏱️ 00:09:41).
2. **Total de hosts**: `/26` → 64 → 64 − 2 = **62 hosts asignables** (⏱️ 00:10:09).
3. **Network ID**: la primera dirección → **`192.168.1.0`** (⏱️ 00:10:40).
4. **Broadcast**: network ID + 64 − 1 → **`192.168.1.63`**. De `.0` a `.63` hay 64 direcciones.

| IP/CIDR | Network Mask | Total Hosts | Network ID | Broadcast Address |
|---|---|---|---|---|
| `192.168.1.0/26` | `255.255.255.192` | 62 | `192.168.1.0` | `192.168.1.63` |

![Chuleta completa (Total Hosts y Subnet Mask para /17–/32) y tabla de ejercicios con 192.168.1.0/26: 255.255.255.192, 62 hosts, Network ID 192.168.1.0 y Broadcast 192.168.1.63](assets/09_subnetting_mascaras_de_subred_tipos_de_clase_e_interpreta/09_subnetting_mascaras_de_subred_tipos_de_clase_e_interpreta_11m38s.png)

> [!tip] Conclusión del atacante (⏱️ 00:11:12)
> En esa red hay **como máximo 62 equipos**, de `192.168.1.1` a `192.168.1.62`. Es el rango que hay que escanear en la fase de reconocimiento.

## Práctica Guiada (Manos a la Obra)

1. Completa en tu chuleta las filas **Total Hosts** (duplicando) y **Subnet Mask** (`=B13+C12`).
2. Comprueba con la chuleta que `/21` = `255.255.248.0`.
3. Rellena la tabla de ejercicios para `192.168.1.0/26`.
4. Verifica el resultado:
   ```bash
   ipcalc 192.168.1.0/26
   ```
5. Calcula tú solo `192.168.1.0/27` y `192.168.1.0/28` y compruébalo con `ipcalc`.

- [ ] Chuleta completa.
- [ ] Ejercicio `/26` resuelto y verificado.
- [ ] Dos ejercicios extra resueltos.

## Preguntas de Repaso

> [!question]- ¿Por qué se restan 2 al total de hosts de una red?
> Porque la primera dirección es el Network ID y la última la Broadcast Address. Ninguna se asigna a equipos.

> [!question]- ¿Qué máscara corresponde a `/21` y en qué octeto está la variación?
> `255.255.248.0`. La variación está en el 3.er octeto (bloque B, `255.255.x.0`).

> [!question]- Para `192.168.1.0/26`, ¿cuál es el rango de hosts asignables?
> De `192.168.1.1` a `192.168.1.62` (62 hosts). El Network ID es `.0` y la broadcast `.63`.

> [!question]- ¿Qué regla sigue la fila Total Hosts de la chuleta?
> Cada CIDR menor duplica el anterior: `/32` = 1, `/31` = 2, `/30` = 4… `/24` = 256.

> [!question]- ¿Cuántos hosts asignables tiene una `/28` y cuál es su máscara?
> 16 − 2 = 14 hosts. Su máscara es `255.255.255.240`.
