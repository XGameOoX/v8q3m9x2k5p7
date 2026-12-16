---
title: "Subnetting: interpretación de los rangos de red que el cliente nos ofrece para auditar"
source_video: "10 - Subnetting – Interpretación de los rangos de red que el cliente nos ofrece para auditar.mp4"
duration: "00:12:58"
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

# Subnetting: interpretación de los rangos de red que el cliente nos ofrece para auditar

El cliente te da una IP con un prefijo y tienes que saber qué rango auditar. El error más común es tomar esa IP como network ID. En esta lección se resuelven ejercicios cada vez más difíciles con la chuleta y se validan con la web `ipaddressguide.com/cidr`.

## Objetivos de aprendizaje

- Validar cálculos con `https://www.ipaddressguide.com/cidr`.
- Calcular el rango de redes `/24`, `/23` y `/25`.
- Entender que el **network ID depende del bloque** en el que cae la IP, no de la IP que te dan.
- Saber qué es la *broadcast address*.

## Herramienta de validación (⏱️ 00:00:06)

La web **`ipaddressguide.com/cidr`** calcula a partir de `IP/CIDR` la máscara, el total de hosts y la primera y la última IP. Al comprobar `192.168.1.0/26` (⏱️ 00:00:31):

- Máscara: `255.255.255.192`. Correcto.
- Total: **64**. La web no resta 2; en la hoja sí se restan (62).
- Primera IP `192.168.1.0`, última IP `192.168.1.63`. Correcto.

## Ejercicio 2: `10.10.0.0/24` (⏱️ 00:00:53)

1. `/24` → máscara **`255.255.255.0`**.
2. Total 256 − 2 = **254**.
3. Network ID **`10.10.0.0`**, broadcast **`10.10.0.255`** (⏱️ 00:01:41).

> [!warning]
> El instructor se equivoca al escribir la broadcast (le falta un 5). Revisa siempre lo que escribes (⏱️ 00:02:12).

## Ejercicio 3: tu IP es `10.10.1.15/23` (⏱️ 00:02:35)

1. `/23` → bloque B → `x` = 254 → máscara **`255.255.254.0`** (⏱️ 00:03:17).
2. Total 512 − 2 = **510 hosts**.
3. **¿Es `10.10.1.15` el network ID? No** (⏱️ 00:03:44).
   - De `10.10.0.0` a `10.10.0.255` hay 256 direcciones.
   - De `10.10.1.0` a `10.10.1.255` hay otras 256.
   - En total, 512 direcciones (⏱️ 00:04:11).
4. Network ID **`10.10.0.0`**, broadcast **`10.10.1.255`**.
5. Rango de equipos: **`10.10.0.1` – `10.10.1.254`** (⏱️ 00:04:48).

### ¿Qué es la broadcast address? (⏱️ 00:05:52)

> [!important]
> La **dirección de difusión** (*broadcast*) permite enviar paquetes a **todos los equipos de la red local** a la vez.

## Ejercicio 4: `192.168.112.165/25`, el caso que lía (⏱️ 00:06:15)

1. `/25` → bloque C → máscara **`255.255.255.128`** (⏱️ 00:07:02).
2. Total 128 − 2 = **126** (⏱️ 00:07:38).
3. **Error típico**: decir que el rango es `192.168.112.0` – `.127`. Está **mal**, porque la IP `.165` queda fuera de ese rango (⏱️ 00:08:08).
4. **Correcto**: una `/25` divide el último octeto en dos bloques de 128:
   - Bloque 1: `.0` – `.127`
   - Bloque 2: `.128` – `.255` ← aquí cae `.165`
5. Network ID **`192.168.112.128`**, broadcast **`192.168.112.255`** (⏱️ 00:08:37 – 00:09:44).

> [!tip] Regla general
> Los bloques de una red empiezan en **múltiplos del tamaño del bloque** (en el octeto que varía). Busca en qué bloque cae tu IP. El inicio de ese bloque es el network ID y su final es la broadcast.

## Ejercicio 5: mismo CIDR, distinto rango (⏱️ 00:10:16)

Con `192.168.1.0/23`, `192.168.2.0/23` y `192.168.3.0/23`, la máscara (`255.255.254.0`) y los hosts (510) son **iguales**. Lo que cambia es el **rango**, según la IP (⏱️ 00:10:52 – 00:11:22).

Para `192.168.1.0/23`: los bloques de 512 empiezan en tercer octeto **par** (`0`, `2`, `4`…). `1` cae en el bloque `0.0` – `1.255` (⏱️ 00:11:45 – 00:12:09).

| IP/CIDR | Network Mask | Total Hosts | Network ID | Broadcast Address |
|---|---|---|---|---|
| `192.168.1.0/26` | `255.255.255.192` | 62 | `192.168.1.0` | `192.168.1.63` |
| `10.10.0.0/24` | `255.255.255.0` | 254 | `10.10.0.0` | `10.10.0.255` |
| `10.10.1.15/23` | `255.255.254.0` | 510 | `10.10.0.0` | `10.10.1.255` |
| `192.168.112.165/25` | `255.255.255.128` | 126 | `192.168.112.128` | `192.168.112.255` |
| `192.168.1.0/23` | `255.255.254.0` | 510 | `192.168.0.0` | `192.168.1.255` |
| `192.168.2.0/23` | `255.255.254.0` | 510 | `192.168.2.0` | `192.168.3.255` |
| `192.168.3.0/23` | `255.255.254.0` | 510 | `192.168.2.0` | `192.168.3.255` |

![Tabla de ejercicios en la hoja Chuletilla con 192.168.1.0/26, 10.10.0.0/24, 10.10.1.15/23, 192.168.112.165/25 y 192.168.1.0/23 resueltos; las filas 192.168.2.0/23 y 192.168.3.0/23 con máscara y hosts pendientes de rango](assets/10_subnetting_interpretacion_de_los_rangos_de_red_que_el_cli/10_subnetting_interpretacion_de_los_rangos_de_red_que_el_cli_12m56s.png)

> [!note]
> En el vídeo, las dos últimas filas se quedan sin network ID ni broadcast. Los valores de la tabla de arriba siguen la regla de bloques pares y puedes comprobarlos con `ipcalc`.

El instructor reconoce que esto es lioso, que no hay forma menos liosa de explicarlo y que él también usa su tabla para no equivocarse (⏱️ 00:11:22).

## Práctica Guiada (Manos a la Obra)

1. Añade a tu tabla de ejercicios las siete filas de arriba y resuélvelas sin mirar.
2. Valida cada una en `https://www.ipaddressguide.com/cidr` o con:
   ```bash
   for n in 192.168.1.0/26 10.10.0.0/24 10.10.1.15/23 192.168.112.165/25 192.168.1.0/23 192.168.2.0/23 192.168.3.0/23; do
     echo "== $n"; ipcalc -b "$n" | grep -E "Netmask|Network|Broadcast|Hosts/Net"
   done
   ```
3. Resuelve un caso propio: `172.16.45.200/27`.

- [ ] Siete ejercicios resueltos y validados.
- [ ] Caso `/25` con IP en el segundo bloque entendido.
- [ ] Caso propio resuelto.

## Preguntas de Repaso

> [!question]- Te dan `10.10.1.15/23`. ¿Es `10.10.1.15` el network ID?
> No. Una `/23` agrupa dos valores del tercer octeto (0–1). El network ID es `10.10.0.0` y la broadcast `10.10.1.255`.

> [!question]- ¿Cuál es el network ID de `192.168.112.165/25` y por qué?
> `192.168.112.128`. Una `/25` divide el último octeto en `.0–.127` y `.128–.255`, y `.165` cae en el segundo bloque.

> [!question]- ¿Qué es la broadcast address?
> La dirección que permite enviar paquetes a todos los equipos de la red local a la vez. Es la última del rango.

> [!question]- ¿Por qué `192.168.2.0/23` y `192.168.3.0/23` tienen el mismo rango?
> Porque con `/23` los bloques empiezan en tercer octeto par. Ambas caen en `192.168.2.0` – `192.168.3.255`.

> [!question]- ¿Qué diferencia hay entre el total que da `ipaddressguide.com` y el de la hoja?
> La web da el total de direcciones (por ejemplo, 64). En la hoja se restan 2 (network ID y broadcast) para obtener los hosts asignables (62).
