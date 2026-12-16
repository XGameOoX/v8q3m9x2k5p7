---
title: "Subnetting: CIDRs y cálculo total de hosts"
source_video: "08 - Subnetting – CIDRs y cálculo total de hosts.mp4"
duration: "00:10:42"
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

# Subnetting: CIDRs y cálculo total de hosts

Saber el prefijo CIDR no basta. El atacante necesita saber **cuántos hosts** caben en la red para delimitar el rango que tiene que auditar. En esta lección se añade a la hoja de cálculo la fórmula del total de hosts y se prepara una "chuletilla" con todos los CIDR de `/1` a `/32`, organizados por clases.

## Objetivos de aprendizaje

- Calcular el total de hosts de una red: 2 elevado al número de bits a `0`.
- Relacionar máscara, CIDR y total de hosts.
- Entender por qué una `/24` tiene 256 direcciones (de `.0` a `.255`).
- Montar la hoja **Chuletilla** con los CIDR de `/1` a `/32` agrupados por clases.

## Fórmula del total de hosts (⏱️ 00:00:06)

> [!important] Regla
> **Total de hosts = 2^(número de bits a 0 de la máscara)** = 2^(32 − CIDR)

Primero el instructor muestra la potencia como texto, concatenando la cadena `2^` con el número de ceros del rango `A2:AI2`:

```text
=CONCATENAR("2^"; CONTAR.SI(A2:AI2; 0))
```

> [!warning]
> El nombre correcto de la función es `CONTAR.SI`, con punto. Si escribes `CONTARSI` sale un error de nombre (⏱️ 00:00:33).

Después, para obtener el número ya calculado (⏱️ 00:01:36):

```text
=2^CONTAR.SI(A2:AI2; 0)
```

### Ejemplos (⏱️ 00:01:01 – 00:03:07)

Cuantos más bits a `1` tiene la máscara (CIDR más alto), **menos hosts** caben en la red.

| Máscara | CIDR | Bits a 0 | Total de hosts |
|---|---|---|---|
| `255.255.255.0` | `/24` | 8 | 2⁸ = **256** |
| `255.255.224.0` | `/19` | 13 | 2¹³ = **8.192** |
| `255.255.192.0` | `/18` | 14 | 2¹⁴ = **16.384** |
| `255.248.0.0` | `/13` | 19 | 2¹⁹ = **524.288** |

![Hoja "Bits" con la máscara 255.255.192.0: CIDR /18 y Total Hosts 2^14 = 16384](assets/08_subnetting_cidrs_y_calculo_total_de_hosts/08_subnetting_cidrs_y_calculo_total_de_hosts_04m00s.png)

### Por qué una `/24` tiene 256 direcciones (⏱️ 00:02:13 – 00:02:39)

La máquina del instructor tiene la IP `192.168.111.42` con máscara `255.255.255.0`. El rango va de **`192.168.111.0`** (el *network ID*) a **`192.168.111.255`**. Del 0 al 255 hay **256** valores, porque se cuenta el 0.

> [!note]
> De esas 256 direcciones, la primera (*network ID*) y la última (*broadcast*) no se asignan a equipos. Quedan **254 hosts utilizables**. Esto se detalla en las próximas clases.

## Caso práctico: el rango a auditar (⏱️ 00:03:31)

Imagina que en una auditoría te dicen: *"Los servidores críticos de base de datos están en `10.10.148.25/18`"*. Sin saber subnetting, no sabes qué rango de IP tienes que auditar. Para estos ejercicios, y para los cuestionarios de la academia, se monta una chuleta.

## La hoja "Chuletilla" (⏱️ 00:04:28)

Se añade una nueva hoja llamada **Chuletilla** con esta estructura:

| | /1 … /8 | /9 … /16 | /17 … /24 | /25 … /32 |
|---|---|---|---|---|
| **Bloque** | Subnet: `x.0.0.0` | Clase A — Subnet: `255.x.0.0` | Clase B — Subnet: `255.255.x.0` | Clase C — Subnet: `255.255.255.x` |
| Filas | CIDR, Total Hosts | CIDR, Total Hosts | CIDR, Total Hosts | CIDR, Total Hosts |

- La **`x`** marca el octeto que varía en ese bloque (⏱️ 00:06:33).
- Al final se añade la fila **Subnet Mask (Sustituir X)**: el valor que se pone en lugar de `x` según la columna (⏱️ 00:08:33).
- Para rellenar los CIDR, escribe `/1`, ponlo en negrita y arrastra el controlador de la celda hasta `/8`. Repite con `/9`→`/16`, `/17`→`/24` y `/25`→`/32` (⏱️ 00:09:18 – 00:10:03).
- **`/32` es el prefijo máximo**.

![Hoja "Chuletilla": bloques Subnet x.0.0.0, Class A (255.x.0.0), Class B (255.255.x.0) y Class C (255.255.255.x) con filas CIDR /1 a /32, Total Hosts y Subnet Mask (Sustituir X)](assets/08_subnetting_cidrs_y_calculo_total_de_hosts/08_subnetting_cidrs_y_calculo_total_de_hosts_10m40s.png)

> [!tip]
> Los valores de Total Hosts y Subnet Mask se rellenan en la clase siguiente. Si la haces en paralelo con el vídeo, la tendrás lista para los cuestionarios.

## Práctica Guiada (Manos a la Obra)

1. Añade la columna **Total Hosts** a la hoja `Bits` con `=2^CONTAR.SI(A2:AI2; 0)`.
2. Comprueba los cuatro ejemplos de la tabla (`/24`, `/19`, `/18`, `/13`).
3. Crea la hoja `Chuletilla` con los cuatro bloques y la fila `Subnet Mask (Sustituir X)`.
4. Contrasta un resultado en la terminal:
   ```bash
   echo "2^(32-19)" | bc
   ipcalc 10.10.148.25/18
   ```

- [ ] Fórmula de Total Hosts funcionando.
- [ ] Hoja `Chuletilla` creada con los CIDR de `/1` a `/32`.
- [ ] Al menos un cálculo contrastado con `ipcalc`.

## Preguntas de Repaso

> [!question]- ¿Cómo se calcula el número total de direcciones de una red a partir de su CIDR?
> 2^(32 − CIDR), es decir, 2 elevado al número de bits a 0 de la máscara.

> [!question]- ¿Cuántas direcciones tiene una red `/19` y cuál es su máscara?
> 2¹³ = 8.192 direcciones. Su máscara es `255.255.224.0`.

> [!question]- ¿Por qué una red `/24` tiene 256 direcciones y no 255?
> Porque el último octeto va de 0 a 255, ambos incluidos: 256 valores.

> [!question]- ¿Qué pasa con el número de hosts al subir el CIDR?
> Disminuye. Cada bit más a 1 en la máscara divide a la mitad el número de direcciones.

> [!question]- En la chuleta, ¿qué representa la `x` de `255.255.x.0`?
> El octeto que varía en ese bloque de CIDR (`/17`–`/24`). Su valor se calcula según el prefijo.
