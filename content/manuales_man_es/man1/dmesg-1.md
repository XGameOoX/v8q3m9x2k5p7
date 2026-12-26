---
title: "dmesg(1)"
description: "Muestra o controla el ring buffer del kernel"
pagina: "dmesg(1)"
seccion: 1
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
  - man1
  - dmesg
---

# DMESG(1) — dmesg

[← crontab(1)](crontab-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [free(1) →](free-1.md)

## NOMBRE

`dmesg` — Muestra o controla el *ring buffer* del *kernel*

## SINOPSIS

```text
dmesg [options]
dmesg --clear
dmesg --read-clear [options]
dmesg --console-level level
dmesg --console-on
dmesg --console-off
```

## DESCRIPCIÓN

`dmesg` sirve para examinar o controlar el *ring buffer* (memoria circular de mensajes) del *kernel*.

La acción predeterminada es mostrar todos los mensajes del *ring buffer* del *kernel*.

## OPCIONES

Las opciones `--clear`, `--read-clear`, `--console-on`, `--console-off` y `--console-level` son mutuamente excluyentes.

### `-C`, `--clear`

Vacía el *ring buffer*.

### `-c`, `--read-clear`

Muestra el contenido del *ring buffer* y después lo vacía.

### `-D`, `--console-off`

Desactiva la impresión de mensajes en la consola.

### `-d`, `--show-delta`

Muestra la marca de tiempo y el tiempo transcurrido entre mensajes. Si se usa junto con `--notime`, solo se muestra el tiempo transcurrido, sin la marca de tiempo.

### `-E`, `--console-on`

Activa la impresión de mensajes en la consola.

### `-e`, `--reltime`

Muestra la hora local y el tiempo transcurrido en un formato legible. Tenga en cuenta que la conversión a la hora local puede ser imprecisa (véase `-T` para más detalles).

### `-F`, `--file file`

Lee los mensajes de *syslog* del archivo indicado. Tenga en cuenta que `-F` no admite mensajes en formato *kmsg*; solo admite el formato *syslog* antiguo.

### `-f`, `--facility list`

Limita la salida a la lista de *facilities* (categorías de origen) indicada, separadas por comas. Por ejemplo:

```bash
dmesg --facility=daemon
```

muestra solo los mensajes de los *daemons* del sistema. Para ver todas las *facilities* admitidas, consulte la salida de `--help`.

### `-H`, `--human`

Activa la salida legible para las personas. Véanse también `--color`, `--reltime` y `--nopager`.

### `-J`, `--json`

Usa el formato de salida JSON. La hora solo se muestra en formato «sec.usec» y la prioridad no se decodifica de forma predeterminada (use `--decode` para separarla en *facility* y prioridad). Las demás opciones que controlan el formato de salida o de la hora se ignoran sin avisar.

### `-k`, `--kernel`

Muestra los mensajes del *kernel*.

### `-L`, `--color[=when]`

Colorea la salida. El argumento opcional `when` puede ser `auto`, `never` o `always`. Si se omite, el valor predeterminado es `auto`. Los colores se pueden desactivar; para conocer el valor predeterminado integrado, consulte la salida de `--help`. Véase también la sección «Colores», más abajo.

### `-l`, `--level list`

Limita la salida a la lista de niveles indicada, separados por comas. Por ejemplo:

```bash
dmesg --level=err,warn
```

muestra solo los mensajes de error y de advertencia. Para ver todos los niveles admitidos, consulte la salida de `--help`.

Si se añade un signo más (`+`) después del nombre de un nivel, se incluyen también todos los niveles superiores. Por ejemplo:

```bash
dmesg --level=err+
```

muestra los niveles `err`, `crit`, `alert` y `emerg`.

Si se antepone, se incluyen todos los niveles inferiores.

### `-n`, `--console-level level`

Establece el nivel a partir del cual se muestran mensajes en la consola. `level` es un número de nivel o la abreviatura de su nombre. Para ver todos los niveles admitidos, consulte la salida de `--help`.

Por ejemplo, `-n 1` o `-n emerg` impide que aparezcan en la consola todos los mensajes, excepto los de emergencia (*panic*). Los mensajes de todos los niveles se siguen escribiendo en `/proc/kmsg`, así que `syslogd(8)` todavía puede controlar exactamente dónde aparecen los mensajes del *kernel*. Cuando se usa la opción `-n`, `dmesg` no muestra ni vacía el *ring buffer* del *kernel*.

### `--noescape`

De forma predeterminada, por seguridad, los caracteres no imprimibles y potencialmente inseguros (por ejemplo, secuencias multibyte rotas o caracteres de control del terminal) se escapan con el formato `\x<hex>`. Esta opción desactiva por completo esa función. Sirve, por ejemplo, para depurar junto con `--raw`. Tenga cuidado y no la use de forma habitual.

### `-P`, `--nopager`

No envía la salida a un paginador. El paginador está activado de forma predeterminada con la salida `--human`.

### `-p`, `--force-prefix`

Añade la *facility*, el nivel o la marca de tiempo a cada línea de un mensaje de varias líneas.

### `-r`, `--raw`

Muestra el *buffer* de mensajes en bruto, es decir, sin quitar los prefijos de nivel de *log*. Los caracteres no imprimibles se siguen escapando (véase también `--noescape`).

Tenga en cuenta que el formato en bruto real depende del método con el que `dmesg` lee los mensajes del *kernel*. El dispositivo `/dev/kmsg` usa un formato distinto del de `syslog(2)`. Por compatibilidad con versiones anteriores, `dmesg` siempre devuelve los datos en el formato de `syslog(2)`. Se pueden leer los datos realmente en bruto de `/dev/kmsg`, por ejemplo, con el comando `dd if=/dev/kmsg iflag=nonblock`.

### `-S`, `--syslog`

Obliga a `dmesg` a usar la interfaz del *kernel* `syslog(2)` para leer los mensajes. Desde el *kernel* 3.5.0, lo predeterminado es usar `/dev/kmsg` en lugar de `syslog(2)`.

### `-s`, `--buffer-size size`

Usa un *buffer* de tamaño `size` para consultar el *ring buffer* del *kernel*. El valor predeterminado es 16392. (El tamaño predeterminado del *buffer* de *syslog* del *kernel* fue primero 4096, después 8192 desde la versión 1.3.54 y 16384 desde la 2.1.113). Si ha configurado el *buffer* del *kernel* con un tamaño mayor que el predeterminado, puede usar esta opción para verlo completo.

### `-T`, `--ctime`

Muestra marcas de tiempo legibles.

¡Tenga en cuenta que la marca de tiempo puede ser imprecisa! La fuente de tiempo que se usa para los *logs* no se actualiza después de suspender y reanudar el sistema (SUSPEND/RESUME). Las marcas de tiempo se ajustan según la diferencia actual entre los relojes *boottime* y *monotonic*, y esto solo funciona con los mensajes posteriores a la última reanudación.

### `--since time`

Muestra los registros a partir de la hora especificada. Se admite una precisión inferior al segundo. La hora se puede indicar de forma absoluta o relativa (por ejemplo, `1 hour ago`). Tenga en cuenta que la marca de tiempo puede ser imprecisa; véase `--ctime` para más detalles.

### `--until time`

Muestra los registros hasta la hora especificada. Se admite una precisión inferior al segundo. La hora se puede indicar de forma absoluta o relativa (por ejemplo, `1 hour ago`). Tenga en cuenta que la marca de tiempo puede ser imprecisa; véase `--ctime` para más detalles.

### `-t`, `--notime`

No muestra las marcas de tiempo del *kernel*.

### `--time-format format`

Muestra las marcas de tiempo con el formato indicado, que puede ser `ctime`, `reltime`, `delta` o `iso`. Los tres primeros son alias de las opciones específicas correspondientes. El formato `iso` es una implementación propia de `dmesg` del formato ISO-8601. Su objetivo es facilitar la comparación de marcas de tiempo entre dos sistemas y cualquier otro análisis automático. La definición de la marca de tiempo `iso` es: `YYYY-MM-DD<T>HH:MM:SS,<microseconds>←+><timezone offset from UTC>`.

El formato `iso` tiene el mismo problema que `ctime`: la hora puede ser imprecisa cuando el sistema se suspende y se reanuda.

### `-u`, `--userspace`

Muestra los mensajes del espacio de usuario (*userspace*).

### `-w`, `--follow`

Espera mensajes nuevos. Esta función solo se admite en sistemas con un `/dev/kmsg` legible (desde el *kernel* 3.5.0).

### `-W`, `--follow-new`

Espera y muestra solo los mensajes nuevos.

### `-x`, `--decode`

Decodifica los números de *facility* y de nivel (prioridad) en prefijos legibles.

### `-h`, `--help`

Muestra el texto de ayuda y termina.

### `-V`, `--version`

Muestra la versión y termina.

## COLORES

El coloreado de la salida se implementa con la funcionalidad de `terminal-colors.d(5)`. El coloreado implícito se puede desactivar con un archivo vacío:

- `/etc/terminal-colors.d/dmesg.disable` para el comando `dmesg`
- `/etc/terminal-colors.d/disable` para todas las herramientas

Los directorios específicos del usuario `$XDG_CONFIG_HOME/terminal-colors.d` o `$HOME/.config/terminal-colors.d` prevalecen sobre la configuración global.

Tenga en cuenta que el coloreado puede estar activado de forma predeterminada; en ese caso, no es necesario que existan los directorios `terminal-colors.d`.

Los nombres de color lógicos que admite `dmesg` son:

| Nombre | Se aplica a |
| --- | --- |
| `subsys` | El prefijo de subsistema del mensaje (por ejemplo, `ACPI:`). |
| `time` | La marca de tiempo del mensaje. |
| `timebreak` | La marca de tiempo en formato `ctime` corto en la salida `--reltime` o `--human`. |
| `alert` | El texto del mensaje con prioridad *alert*. |
| `crit` | El texto del mensaje con prioridad *critical*. |
| `err` | El texto del mensaje con prioridad *error*. |
| `warn` | El texto del mensaje con prioridad *warning*. |
| `segfault` | El texto del mensaje que informa de un *segmentation fault*. |

## ESTADO DE SALIDA

`dmesg` puede fallar e informar de un error de permiso denegado. Suele deberse al ajuste `dmesg_restrict` del *kernel*; consulte `syslog(2)` para más detalles.

## AUTORES

Karel Zak <kzak@redhat.com>

Theodore Ts’o <tytso@athena.mit.edu> escribió originalmente `dmesg`.

## VÉASE TAMBIÉN

`terminal-colors.d(5)`, `syslogd(8)`

## INFORMAR DE ERRORES

Para informar de errores, use el sistema de seguimiento de incidencias en <https://github.com/util-linux/util-linux/issues>.

## DISPONIBILIDAD

El comando `dmesg` forma parte del paquete *util-linux*, que se puede descargar de Linux Kernel Archive: <https://www.kernel.org/pub/linux/utils/util-linux/>.

---

[← crontab(1)](crontab-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [free(1) →](free-1.md)
