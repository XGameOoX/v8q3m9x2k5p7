---
title: "free(1)"
description: "Muestra la cantidad de memoria libre y usada del sistema"
pagina: "free(1)"
seccion: 1
paquete: "procps"
version: "2:4.0.4-4ubuntu3.3"
traducido: "2026-12-25"
estado: "al día"
language: es
type: reference
tags:
  - linux
  - manual
  - man
  - man1
  - free
---

# FREE(1) — free

[← dmesg(1)](dmesg-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [journalctl(1) →](journalctl-1.md)

## NOMBRE

`free` — Muestra la cantidad de memoria libre y usada del sistema

## SINOPSIS

```text
free [options]
```

## DESCRIPCIÓN

`free` muestra la cantidad total de memoria física y de intercambio (*swap*) libre y usada en el sistema, así como los *buffers* y las cachés que usa el *kernel*. La información se obtiene analizando `/proc/meminfo`. Las columnas que se muestran son:

| Columna | Significado |
| --- | --- |
| `total` | Memoria total utilizable (`MemTotal` y `SwapTotal` en `/proc/meminfo`). Incluye la memoria física y la de intercambio, menos algunos bits reservados y el código binario del *kernel*. |
| `used` | Memoria usada o no disponible (se calcula como `total` - `available`). |
| `free` | Memoria sin usar (`MemFree` y `SwapFree` en `/proc/meminfo`). |
| `shared` | Memoria usada (en su mayoría) por `tmpfs` (`Shmem` en `/proc/meminfo`). |
| `buffers` | Memoria usada por los *buffers* del *kernel* (`Buffers` en `/proc/meminfo`). |
| `cache` | Memoria usada por la caché de páginas (*page cache*) y los *slabs* (`Cached` y `SReclaimable` en `/proc/meminfo`). |
| `buff/cache` | Suma de `buffers` y `cache`. |
| `available` | Estimación de la memoria disponible para iniciar aplicaciones nuevas sin recurrir al intercambio. A diferencia de los datos de los campos `cache` o `free`, este campo tiene en cuenta la caché de páginas y también que no toda la memoria recuperable de los *slabs* se recuperará, porque hay elementos en uso (`MemAvailable` en `/proc/meminfo`, disponible en *kernels* 3.14, emulado en *kernels* 2.6.27+ y, en los demás casos, igual que `free`). |

## OPCIONES

### `-b`, `--bytes`

Muestra la cantidad de memoria en bytes.

### `-k`, `--kibi`

Muestra la cantidad de memoria en kibibytes. Es el valor predeterminado.

### `-m`, `--mebi`

Muestra la cantidad de memoria en mebibytes.

### `-g`, `--gibi`

Muestra la cantidad de memoria en gibibytes.

### `--tebi`

Muestra la cantidad de memoria en tebibytes.

### `--pebi`

Muestra la cantidad de memoria en pebibytes.

### `--kilo`

Muestra la cantidad de memoria en kilobytes. Implica `--si`.

### `--mega`

Muestra la cantidad de memoria en megabytes. Implica `--si`.

### `--giga`

Muestra la cantidad de memoria en gigabytes. Implica `--si`.

### `--tera`

Muestra la cantidad de memoria en terabytes. Implica `--si`.

### `--peta`

Muestra la cantidad de memoria en petabytes. Implica `--si`.

### `-h`, `--human`

Muestra todos los campos de la salida ajustados automáticamente a la unidad más corta de tres dígitos e indica las unidades. Se usan las siguientes:

| Unidad | Significado |
| --- | --- |
| `B` | bytes |
| `Ki` | kibibyte |
| `Mi` | mebibyte |
| `Gi` | gibibyte |
| `Ti` | tebibyte |
| `Pi` | pebibyte |

Si falta la unidad y tiene un exbibyte de RAM o de intercambio, el número está en tebibytes y es posible que las columnas no queden alineadas con la cabecera.

### `-w`, `--wide`

Cambia al modo ancho, que produce líneas de más de 80 caracteres. En este modo, `buffers` y `cache` se muestran en dos columnas separadas.

### `-c`, `--count count`

Muestra el resultado `count` veces. Requiere la opción `-s`.

### `-l`, `--lohi`

Muestra estadísticas detalladas de la memoria baja y alta.

### `-L`, `--line`

Muestra la salida en una sola línea. Se suele usar con la opción `-s` para mostrar repetidamente las estadísticas de memoria.

### `-s`, `--seconds delay`

Muestra el resultado de forma continua cada `delay` segundos. Puede especificar cualquier número de coma flotante en `delay`, con `.` o `,` como separador decimal. Se usa `usleep(3)` para lograr demoras con resolución de microsegundos.

### `--si`

Usa kilo, mega, giga, etc. (potencias de 1000) en lugar de kibi, mebi, gibi (potencias de 1024).

### `-t`, `--total`

Muestra una línea con los totales de las columnas.

### `-v`, `--committed`

Muestra una línea con el límite de compromiso de memoria (*memory commit limit*) y la cantidad de memoria comprometida y sin comprometer. La columna `total` de esta línea muestra el límite de compromiso. Esta línea es relevante si el *memory overcommit* (asignar más memoria de la que existe) está desactivado.

### `--help`

Muestra la ayuda.

### `-V`, `--version`

Muestra la información de la versión.

## ARCHIVOS

- `/proc/meminfo`: información de la memoria.

## ERRORES

El valor de la columna `shared` no está disponible en *kernels* anteriores al 2.6.32 y se muestra como cero.

Envíe los informes de errores a <procps@freelists.org>.

## VÉASE TAMBIÉN

[ps(1)](ps-1.md), `slabtop(1)`, `top(1)`, `vmstat(8)`

---

[← dmesg(1)](dmesg-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [journalctl(1) →](journalctl-1.md)
