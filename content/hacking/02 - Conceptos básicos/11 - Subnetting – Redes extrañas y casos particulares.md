---
title: "Subnetting: redes extrañas y casos particulares"
source_video: "11 - Subnetting – Redes extrañas y casos particulares.mp4"
duration: "00:14:16"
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

# Subnetting: redes extrañas y casos particulares

En una auditoría real el cliente puede hablarte de CIDR, máscaras o clases, y si no lo dominas "la llevas clara". En esta lección se resuelven casos más complejos: redes `/23` que pasan de un bloque a otro, redes de clase B con `/19` y una red de clase A muy rara (`13.13.13.13/13`). Para todos se usa el mismo método de división por bloques.

## Objetivos de aprendizaje

- Calcular el network ID cuando la IP cae en un bloque distinto del primero.
- Aplicar el método **tamaño del bloque ÷ 256** (clase B) y **÷ 65.536** (clase A).
- Resolver `10.10.13.124/19`, `10.10.38.12/19` y `13.13.13.13/13`.

## `/23` al pasar de bloque (⏱️ 00:00:06)

Para `192.168.2.0/23`, el primer bloque (`0.0` – `1.255`) ya se ha superado. El nuevo rango es:

- Network ID **`192.168.2.0`**
- Broadcast **`192.168.3.255`**

De `2.0` a `2.255` hay 256 direcciones y de `3.0` a `3.255` otras 256: en total 512 (510 asignables) (⏱️ 00:00:16 – 00:00:53).

- `192.168.3.0/23` → **mismo rango** (`2.0` – `3.255`), porque sigue en el segundo bloque (⏱️ 00:01:31).
- `192.168.4.0/23` → el network ID pasa a `192.168.4.0`.

## Clase B: `10.10.13.124/19` (⏱️ 00:02:14)

1. **Máscara**: `/19` → bloque B, `x` = 224 → **`255.255.224.0`** (⏱️ 00:02:43 – 00:03:08).
2. **Hosts**: 8.192 − 2 = **8.190**.
3. **Rango** (⏱️ 00:03:39 – 00:04:40). En clase B, el octeto que varía es el **tercero**. Cada unidad del tercer octeto equivale a 256 direcciones:

   ```text
   8192 / 256 = 32   → bloques de 32 en el tercer octeto
   ```

   Los bloques son `0–31`, `32–63`, `64–95`… El valor 13 cae en `0–31`.
4. Network ID **`10.10.0.0`**, broadcast **`10.10.31.255`** (⏱️ 00:05:12).

### Variante: `10.10.38.12/19` (⏱️ 00:05:48)

Misma máscara y mismos hosts. Pero 38 cae en el bloque `32–63`:

- Network ID **`10.10.32.0`**
- Broadcast **`10.10.63.255`** (⏱️ 00:06:25)

> [!warning]
> El rango no se elige libremente. Si tomas un network ID que no empieza en un múltiplo del bloque, se **solapa con la broadcast** de otra subred y el cálculo deja de tener sentido (⏱️ 00:05:48).

> [!tip]
> Con el rango correcto ya sabes dónde lanzar el escaneo de reconocimiento con Nmap, `masscan` o la herramienta que corresponda (⏱️ 00:06:25).

## Clase A: la red rara `13.13.13.13/13` (⏱️ 00:07:27)

El instructor cuenta que vio esta configuración en una red doméstica real.

1. **Máscara**: `/13` → bloque A (`255.x.0.0`), `x` = 248 → **`255.248.0.0`** (⏱️ 00:07:57 – 00:08:24).
2. **Hosts**: 524.288 − 2 = **524.286** (⏱️ 00:08:52).
3. **Rango** (⏱️ 00:09:37 – 00:10:47). Varía el **segundo octeto**. Cada unidad del segundo octeto son 256 × 256 = **65.536** direcciones:

   ```text
   524288 / 65536 = 8   → bloques de 8 en el segundo octeto
   ```

   Los bloques son `0–7`, `8–15`, `16–23`… El valor 13 cae en `8–15`.
4. **Error típico**: tomar `13.0.0.0` – `13.7.255.255`. La IP `13.13.13.13` queda fuera de ese rango (⏱️ 00:11:20).
5. **Correcto**: network ID **`13.8.0.0`**, broadcast **`13.15.255.255`** (⏱️ 00:11:54 – 00:12:33).

## Resumen del método

| Clase (bloque de CIDR) | Octeto que varía | Direcciones por unidad del octeto | Tamaño del bloque |
|---|---|---|---|
| C (`/25`–`/32`) | 4.º | 1 | Total de direcciones |
| B (`/17`–`/24`) | 3.º | 256 | Total ÷ 256 |
| A (`/9`–`/16`) | 2.º | 65.536 | Total ÷ 65.536 |

1. Calcula el tamaño del bloque en el octeto que varía.
2. Busca el múltiplo de ese tamaño más cercano **por debajo** del valor de tu IP en ese octeto. Ese es el inicio del network ID.
3. Inicio + tamaño − 1 es el final (broadcast, con los octetos siguientes a 255).

| IP/CIDR | Máscara | Hosts | Network ID | Broadcast |
|---|---|---|---|---|
| `192.168.2.0/23` | `255.255.254.0` | 510 | `192.168.2.0` | `192.168.3.255` |
| `192.168.3.0/23` | `255.255.254.0` | 510 | `192.168.2.0` | `192.168.3.255` |
| `10.10.13.124/19` | `255.255.224.0` | 8.190 | `10.10.0.0` | `10.10.31.255` |
| `10.10.38.12/19` | `255.255.224.0` | 8.190 | `10.10.32.0` | `10.10.63.255` |
| `13.13.13.13/13` | `255.248.0.0` | 524.286 | `13.8.0.0` | `13.15.255.255` |

## Recomendación de práctica (⏱️ 00:12:33)

> [!important]
> El instructor recomienda resolver **20 casos más**, o mejor **unos 50**, con prefijos y rangos inventados. Calcula con la calculadora y valida en `ipaddressguide.com/cidr`. "Es toda aritmética pura". Después de unos 50 casos le pillas el tranquillo. A continuación viene un cuestionario y después empieza la **fase de reconocimiento** (⏱️ 00:13:28).

## Práctica Guiada (Manos a la Obra)

1. Resuelve sin mirar los cinco casos de la tabla.
2. Genera casos aleatorios y resuélvelos antes de ver la solución:
   ```bash
   for i in $(seq 1 5); do
     ip="$((RANDOM%223+1)).$((RANDOM%256)).$((RANDOM%256)).$((RANDOM%256))"
     cidr=$((RANDOM%24+8))
     echo "$ip/$cidr"
   done
   ```
3. Comprueba cada caso:
   ```bash
   ipcalc -b 13.13.13.13/13
   ```

- [ ] Los cinco casos de la tabla resueltos.
- [ ] Al menos 20 casos aleatorios resueltos y validados.

## Preguntas de Repaso

> [!question]- ¿Cuál es el network ID de `10.10.38.12/19`?
> `10.10.32.0`. Con `/19` los bloques del tercer octeto son de 32 (8192/256). 38 cae en `32–63`, así que la broadcast es `10.10.63.255`.

> [!question]- ¿Cómo se calcula el tamaño del bloque en una red de clase A?
> Se divide el total de direcciones entre 65.536 (256 × 256), porque varía el segundo octeto. Para `/13`: 524.288 / 65.536 = 8.

> [!question]- ¿Por qué `13.0.0.0` no es el network ID de `13.13.13.13/13`?
> Porque ese bloque llega solo a `13.7.255.255` y la IP queda fuera. El bloque correcto es `13.8.0.0` – `13.15.255.255`.

> [!question]- ¿Qué pasa si eliges un network ID que no es múltiplo del tamaño del bloque?
> El rango se solapa con la broadcast de otra subred y el direccionamiento deja de ser coherente.

> [!question]- ¿Cuántos hosts asignables tiene una `/19` y cuál es su máscara?
> 8.190 hosts (8.192 − 2). Su máscara es `255.255.224.0`.
