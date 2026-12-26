---
title: "lsblk(8)"
description: "Lista los dispositivos de bloques"
pagina: "lsblk(8)"
seccion: 8
paquete: "util-linux"
version: "2.39.3-9ubuntu6.7"
traducido: "2026-12-25"
estado: "al día"
language: es
type: reference
tags:
  - linux
  - manual
  - man
  - man8
  - lsblk
---

# LSBLK(8) — lsblk

[← ip-address(8)](ip-address-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [shutdown(8) →](shutdown-8.md)

## NOMBRE

`lsblk` — Lista los dispositivos de bloques

## SINOPSIS

```text
lsblk [options] [device...]
```

## DESCRIPCIÓN

`lsblk` muestra información sobre todos los dispositivos de bloques disponibles o sobre los que se especifiquen. El comando lee el sistema de archivos `sysfs` y la base de datos de `udev` para reunir la información. Si la base de datos de `udev` no está disponible o `lsblk` se compiló sin soporte para `udev`, intenta leer las etiquetas (LABEL), los UUID y los tipos de sistema de archivos directamente del dispositivo de bloques. En ese caso se necesitan permisos de `root`.

De forma predeterminada, el comando muestra todos los dispositivos de bloques (excepto los discos RAM) en formato de árbol. Un mismo dispositivo puede repetirse en el árbol si está relacionado con otros dispositivos. En configuraciones más complicadas se recomienda la opción `--merge` para agrupar dispositivos y describir relaciones N:M complejas.

La salida predeterminada, y también la de opciones como `--fs` y `--topology`, puede cambiar. Por eso, siempre que sea posible, evite usar las salidas predeterminadas en sus *scripts*. Defina siempre de forma explícita las columnas esperadas con `--output columns-list` y `--list` en los entornos que necesiten una salida estable.

Use `lsblk --help` para obtener una lista de todas las columnas disponibles.

Tenga en cuenta que `lsblk` puede ejecutarse cuando `udev` todavía no tiene toda la información sobre los dispositivos añadidos o modificados recientemente. En ese caso se recomienda usar `udevadm settle` antes de `lsblk` para sincronizarse con `udev`.

La relación entre dispositivos de bloques y sistemas de archivos no siempre es de uno a uno. Un sistema de archivos puede usar varios dispositivos de bloques, o puede ser accesible por varias rutas. Por eso `lsblk` ofrece las columnas `MOUNTPOINT` y `MOUNTPOINTS` (en plural). La columna `MOUNTPOINT` muestra un solo punto de montaje (normalmente, la última instancia montada del sistema de archivos), y la columna `MOUNTPOINTS` muestra, en una celda de varias líneas, todos los puntos de montaje asociados al dispositivo.

## OPCIONES

### `-A`, `--noempty`

No muestra los dispositivos vacíos.

### `-a`, `--all`

Desactiva todos los filtros integrados y lista también los dispositivos vacíos y los discos RAM.

### `-b`, `--bytes`

Muestra los tamaños en bytes en lugar de en un formato legible para las personas.

De forma predeterminada, los tamaños se expresan en bytes con prefijos que son potencias de 2^10 (1024). Las abreviaturas se muestran truncadas a su primera letra para facilitar la lectura. Por ejemplo, «1 KiB» y «1 MiB» se muestran como «1 K» y «1 M», omitiendo a propósito la parte «iB» de la abreviatura.

### `-D`, `--discard`

Muestra información sobre las capacidades de descarte (TRIM, UNMAP) de cada dispositivo.

### `-d`, `--nodeps`

No muestra los dispositivos contenedores (*holders*) ni los esclavos (*slaves*). Por ejemplo, `lsblk --nodeps /dev/sda` muestra solo información del dispositivo `sda`.

### `-E`, `--dedup column`

Usa `column` como clave para eliminar duplicados del árbol de salida. Si la clave no está disponible para el dispositivo, o si el dispositivo es una partición y el dispositivo de disco completo del que depende tiene la misma clave, el dispositivo se muestra siempre.

El uso habitual es eliminar duplicados en sistemas con dispositivos *multi-path* (varias rutas al mismo dispositivo), por ejemplo con `-E WWN`.

### `-e`, `--exclude list`

Excluye los dispositivos especificados en la lista de números mayores (*major*) separados por comas. Tenga en cuenta que los discos RAM (major=1) se excluyen de forma predeterminada si no se especifica `--all`. El filtro se aplica solo a los dispositivos de nivel superior. Esto puede resultar confuso con el formato de salida `--list`, donde la jerarquía de los dispositivos no es evidente.

### `-f`, `--fs`

Muestra información sobre los sistemas de archivos. Esta opción equivale a `-o NAME,FSTYPE,FSVER,LABEL,UUID,FSAVAIL,FSUSE%,MOUNTPOINTS`. La información de referencia sobre sistemas de archivos y RAID la proporciona el comando `blkid(8)`.

### `-I`, `--include list`

Incluye los dispositivos especificados en la lista de números mayores (*major*) separados por comas. El filtro se aplica solo a los dispositivos de nivel superior. Esto puede resultar confuso con el formato de salida `--list`, donde la jerarquía de los dispositivos no es evidente.

### `-i`, `--ascii`

Usa caracteres ASCII para dibujar el árbol.

### `-J`, `--json`

Usa el formato de salida JSON. Se recomienda encarecidamente usar `--output` y, si hace falta, también `--tree`.

### `-l`, `--list`

Produce la salida en forma de lista. Esta salida no informa de las relaciones entre dispositivos y, desde la versión 2.34, cada dispositivo se muestra una sola vez si no se especifica `--pairs` ni `--raw` (las salidas analizables por programas se mantienen compatibles con versiones anteriores).

### `-M`, `--merge`

Agrupa los padres de los subárboles para que la salida sea más legible con RAID y dispositivos *multi-path*. Requiere la salida en forma de árbol.

### `-m`, `--perms`

Muestra información sobre el propietario, el grupo y el modo del dispositivo. Esta opción equivale a `-o NAME,SIZE,OWNER,GROUP,MODE`.

### `-N`, `--nvme`

Muestra solo información de los dispositivos NVMe.

### `-v`, `--virtio`

Muestra solo información de los dispositivos virtio.

### `-n`, `--noheadings`

No muestra la línea de cabecera.

### `-o`, `--output list`

Especifica qué columnas se muestran. Use `--help` para obtener una lista de todas las columnas admitidas. Las columnas pueden afectar a la salida en forma de árbol. De forma predeterminada se usa el árbol para la columna `NAME` (véase también `--tree`).

La lista predeterminada de columnas se puede ampliar si `list` se especifica con el formato `+list` (por ejemplo, `lsblk -o +UUID`).

### `-O`, `--output-all`

Muestra todas las columnas disponibles.

### `-P`, `--pairs`

Produce la salida en forma de pares `key="value"`. Las líneas siguen ordenadas por dependencias. Todos los caracteres potencialmente inseguros de los valores se escapan en hexadecimal (`\x<code>`). Véase también la opción `--shell`.

### `-p`, `--paths`

Muestra las rutas completas de los dispositivos.

### `-r`, `--raw`

Produce la salida en formato en bruto (*raw*). Las líneas siguen ordenadas por dependencias. Todos los caracteres potencialmente inseguros de las columnas `NAME`, `KNAME`, `LABEL`, `PARTLABEL` y `MOUNTPOINT` se escapan en hexadecimal (`\x<code>`).

### `-S`, `--scsi`

Muestra solo información de los dispositivos SCSI. Se ignoran todas las particiones, los esclavos y los contenedores.

### `-s`, `--inverse`

Muestra las dependencias en orden inverso. Si se solicita la salida `--list`, las líneas siguen ordenadas por dependencias.

### `-T`, `--tree[=column]`

Fuerza el formato de salida en árbol. Si se especifica `column`, el árbol se dibuja en esa columna. La predeterminada es `NAME`.

### `-t`, `--topology`

Muestra información sobre la topología de los dispositivos de bloques. Esta opción equivale a `-o NAME,ALIGNMENT,MIN-IO,OPT-IO,PHY-SEC,LOG-SEC,ROTA,SCHED,RQ-SIZE,RA,WSAME`.

### `-h`, `--help`

Muestra el texto de ayuda y termina.

### `-V`, `--version`

Muestra la versión y termina.

### `-w`, `--width number`

Especifica el ancho de la salida en número de caracteres. El valor predeterminado es el número de columnas del terminal; si no se ejecuta en un terminal, el ancho no está limitado. Esta opción también obliga a `lsblk` a asumir que no se permiten caracteres de control del terminal ni caracteres inseguros. El uso previsto es, por ejemplo, cuando el comando `watch(1)` ejecuta `lsblk`.

### `-x`, `--sort column`

Ordena las líneas de la salida por `column`. Esta opción activa de forma predeterminada el formato de salida `--list`. Se puede usar la opción `--tree` para forzar la salida en árbol; en ese caso, las ramas del árbol se ordenan por esa columna.

### `-y`, `--shell`

Modifica los nombres de las columnas para que solo contengan caracteres permitidos en los identificadores de variables de la *shell*, por ejemplo `MIN_IO` y `FSUSE_PCT` en lugar de `MIN-IO` y `FSUSE%`. Resulta útil, por ejemplo, con `--pairs`. Tenga en cuenta que esta función se activó automáticamente para `--pairs` en la versión 2.37 pero, por problemas de compatibilidad, ahora hay que solicitarla con `--shell`.

### `-z`, `--zoned`

Muestra la información relacionada con las zonas de cada dispositivo.

### `--sysroot directory`

Reúne datos de una instancia de Linux distinta de aquella desde la que se ejecuta el comando `lsblk`. El directorio especificado es la raíz del sistema de la instancia de Linux que se va a inspeccionar. Los nodos de dispositivo reales del directorio de destino se pueden sustituir por archivos de texto con atributos de `udev`.

## ESTADO DE SALIDA

| Valor | Significado |
| --- | --- |
| 0 | éxito |
| 1 | fallo |
| 32 | no se encontró ninguno de los dispositivos especificados |
| 64 | se encontraron algunos de los dispositivos especificados y otros no |

## ENTORNO

| Variable | Efecto |
| --- | --- |
| `LSBLK_DEBUG=all` | activa la salida de depuración de `lsblk` |
| `LIBBLKID_DEBUG=all` | activa la salida de depuración de `libblkid` |
| `LIBMOUNT_DEBUG=all` | activa la salida de depuración de `libmount` |
| `LIBSMARTCOLS_DEBUG=all` | activa la salida de depuración de `libsmartcols` |
| `LIBSMARTCOLS_DEBUG_PADDING=on` | usa caracteres de relleno visibles |

## NOTAS

En las particiones, parte de la información (por ejemplo, los atributos de cola) se hereda del dispositivo padre.

El comando `lsblk` necesita poder buscar cada dispositivo de bloques por sus números *major:minor*, para lo que usa `/sys/dev/block`. Este directorio de `sysfs` apareció en el *kernel* 2.6.27 (octubre de 2008). Si tiene problemas con un *kernel* suficientemente reciente, compruebe que `CONFIG_SYSFS` estaba habilitado al compilarlo.

## AUTORES

Milan Broz <gmazyland@gmail.com>, Karel Zak <kzak@redhat.com>

## VÉASE TAMBIÉN

`ls(1)`, `blkid(8)`, `findmnt(8)`

## INFORMAR DE ERRORES

Para informar de errores, use el sistema de seguimiento de incidencias en <https://github.com/util-linux/util-linux/issues>.

## DISPONIBILIDAD

El comando `lsblk` forma parte del paquete *util-linux*, que se puede descargar de Linux Kernel Archive: <https://www.kernel.org/pub/linux/utils/util-linux/>.

---

[← ip-address(8)](ip-address-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [shutdown(8) →](shutdown-8.md)
