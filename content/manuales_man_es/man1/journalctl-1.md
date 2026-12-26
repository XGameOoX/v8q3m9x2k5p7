---
title: "journalctl(1)"
description: "Muestra las entradas de log del journal de systemd"
pagina: "journalctl(1)"
seccion: 1
paquete: "systemd"
version: "255.4-1ubuntu8.19"
traducido: "2026-12-25"
estado: "al día"
language: es
type: reference
tags:
  - linux
  - manual
  - man
  - man1
  - journalctl
---

# JOURNALCTL(1) — journalctl

[← free(1)](free-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [kill(1) →](kill-1.md)

## NOMBRE

`journalctl` — Muestra las entradas de *log* del *journal* de systemd

## SINOPSIS

```text
journalctl [OPTIONS...] [MATCHES...]
```

## DESCRIPCIÓN

`journalctl` sirve para mostrar las entradas de *log* que `systemd-journald.service(8)` y `systemd-journal-remote.service(8)` almacenan en el *journal*.

Si se invoca sin parámetros, muestra el contenido del *journal* accesible para el usuario que lo invoca, empezando por la entrada más antigua.

Si se pasan uno o más argumentos de coincidencia (*matches*), la salida se filtra en consecuencia. Una coincidencia tiene el formato `FIELD=VALUE`, por ejemplo `_SYSTEMD_UNIT=httpd.service`, y se refiere a los componentes de una entrada estructurada del *journal*. Consulte `systemd.journal-fields(7)` para ver una lista de campos conocidos. Las coincidencias se combinan así:

- Si se especifican varias sobre campos distintos, las entradas deben cumplirlas todas.
- Si dos se aplican al mismo campo, se tratan como alternativas: se muestran las entradas que cumplan cualquiera de ellas.
- El carácter `+` puede aparecer como palabra independiente entre otros términos de la línea de comandos. Hace que todas las coincidencias anteriores y posteriores se combinen en una disyunción (es decir, un OR lógico).

También es posible filtrar las entradas especificando como argumento la ruta absoluta de un archivo. Puede ser un archivo o un enlace simbólico, y debe existir en el momento de la consulta:

- Si la ruta corresponde a un binario ejecutable, se añade a la consulta una coincidencia `_EXE=` con la ruta canónica del binario.
- Si corresponde a un *script* ejecutable, se añade una coincidencia `_COMM=` con el nombre del *script*.
- Si corresponde a un nodo de dispositivo, se añaden coincidencias `_KERNEL_DEVICE=` con el nombre de *kernel* del dispositivo y de cada uno de sus dispositivos antecesores.

Los enlaces simbólicos se resuelven, los nombres de *kernel* se sintetizan y los dispositivos padres se identifican a partir del entorno en el momento de la consulta. En general, un nodo de dispositivo es la mejor forma de representar un dispositivo real, porque las entradas de *log* no suelen contener campos que lo identifiquen. Para que las entradas obtenidas sean correctas para el dispositivo real, las partes relevantes del entorno en el momento en que se registró la entrada (en particular, el dispositivo real correspondiente al nodo) deben haber sido las mismas que en el momento de la consulta. Como los nodos de dispositivo suelen cambiar de dispositivo entre reinicios, especificar la ruta de un nodo limita las entradas a las del arranque actual.

Se pueden añadir restricciones con opciones como `--boot`, `--unit=`, etc., para limitar aún más las entradas que se muestran (AND lógico).

La salida intercala las entradas de todos los archivos de *journal* accesibles, tanto si se han rotado como si se están escribiendo, y tanto si pertenecen al propio sistema como si son *journals* de usuario accesibles. La opción `--header` permite identificar qué archivos se están mostrando.

El conjunto de archivos de *journal* que se usa se puede modificar con las opciones `--user`, `--system`, `--directory` y `--file`, descritas más abajo.

Todos los usuarios tienen acceso a sus *journals* privados. Sin embargo, de forma predeterminada, solo `root` y los miembros de algunos grupos especiales tienen acceso al *journal* del sistema y a los de otros usuarios. Los miembros de los grupos `systemd-journal`, `adm` y `wheel` pueden leer todos los archivos de *journal*. Tenga en cuenta que los dos últimos grupos tienen tradicionalmente privilegios adicionales, especificados por la distribución. Los miembros del grupo `wheel` a menudo pueden realizar tareas administrativas.

De forma predeterminada, la salida se pagina con `less` y las líneas largas se «truncan» al ancho de la pantalla. La parte oculta se puede ver con las teclas de flecha izquierda y derecha. La paginación se puede desactivar; véanse la opción `--no-pager` y la sección «Entorno», más abajo.

Cuando la salida va a un terminal (*tty*), las líneas se colorean según su prioridad:

- las de nivel ERROR y superior, en rojo
- las de nivel WARNING, en amarillo
- las de nivel NOTICE, resaltadas
- las de nivel INFO, normales
- las de nivel DEBUG, en gris

Hay varios métodos para escribir entradas en el *journal*. En general, la salida de las unidades de systemd se conecta automáticamente al *journal*, véase `systemd-journald.service(8)`. Además, se puede usar `systemd-cat(1)` para enviar mensajes directamente.

## OPCIONES DE ORIGEN

Las siguientes opciones controlan de dónde se leen los registros del *journal*:

### `--system`, `--user`

Muestra los mensajes de los servicios del sistema y del *kernel* (con `--system`) o los de los servicios del usuario actual (con `--user`). Si no se especifica ninguna, se muestran todos los mensajes que el usuario puede ver.

La opción `--user` afecta a la forma en que se tratan los argumentos de `--unit=`. Véase `--unit=`.

Tenga en cuenta que `--user` solo funciona si el registro persistente está habilitado con el ajuste `Storage=` de `journald.conf(5)`.

*Añadido en la versión 205.*

### `-M`, `--machine=`

Muestra los mensajes de un contenedor local en ejecución. Especifique el nombre del contenedor al que conectarse.

*Añadido en la versión 209.*

### `-m`, `--merge`

Muestra intercaladas las entradas de todos los *journals* disponibles, incluidos los remotos.

*Añadido en la versión 190.*

### `-D DIR`, `--directory=DIR`

Admite como argumento la ruta de un directorio. Si se especifica, `journalctl` trabaja con el directorio de *journal* `DIR` en lugar de las rutas predeterminadas de *journal* de tiempo de ejecución y del sistema.

*Añadido en la versión 187.*

### `--file=GLOB`

Admite como argumento un patrón *glob* de archivos. Si se especifica, `journalctl` trabaja con los archivos de *journal* que coincidan con `GLOB` en lugar de las rutas predeterminadas de *journal* de tiempo de ejecución y del sistema. Se puede especificar varias veces; en ese caso, los archivos se intercalan adecuadamente.

*Añadido en la versión 205.*

### `--root=ROOT`

Admite como argumento la ruta de un directorio. Si se especifica, `journalctl` trabaja con los directorios de *journal* y la jerarquía de archivos del catálogo situados bajo ese directorio, en lugar del directorio raíz. Por ejemplo, `--update-catalog` creará `ROOT/var/lib/systemd/catalog/database`, y se mostrarán los archivos de *journal* de `ROOT/run/journal/` o `ROOT/var/log/journal/`.

*Añadido en la versión 201.*

### `--image=IMAGE`

Admite la ruta de un archivo de imagen de disco o de un nodo de dispositivo de bloques. Si se especifica, `journalctl` trabaja con el sistema de archivos de la imagen indicada. Esta opción es similar a `--root=`, pero trabaja con sistemas de archivos almacenados en imágenes de disco o dispositivos de bloques, lo que facilita extraer *logs* de ellas. La imagen debe contener solo un sistema de archivos, o bien un conjunto de sistemas de archivos en una tabla de particiones GPT que siga la especificación *Discoverable Partitions Specification*[^1]. Para más información sobre las imágenes admitidas, consulte la opción del mismo nombre de `systemd-nspawn(1)`.

*Añadido en la versión 247.*

### `--image-policy=policy`

Admite como argumento una cadena de política de imagen, según `systemd.image-policy(7)`. La política se aplica al trabajar con la imagen de disco especificada con `--image=`, véase más arriba. Si no se especifica, se usa la política `*`, es decir, se usan todos los sistemas de archivos reconocidos de la imagen.

### `--namespace=NAMESPACE`

Admite como argumento un identificador de *namespace* del *journal*:

- Si no se especifica, se muestran los datos recogidos por el *namespace* predeterminado.
- Si se especifica, se muestran los datos de *log* de ese *namespace*.
- Si es `*`, se muestran intercalados los datos de todos los *namespaces*.
- Si lleva el prefijo `+`, se muestran intercalados solo los datos del *namespace* especificado y del predeterminado.

Para más detalles sobre los *namespaces* del *journal*, consulte `systemd-journald.service(8)`.

*Añadido en la versión 245.*

## OPCIONES DE FILTRADO

Las siguientes opciones controlan cómo se filtran los registros del *journal*:

### `-S`, `--since=`, `-U`, `--until=`

Muestra las entradas a partir de la fecha especificada (`--since=`) o hasta la fecha especificada (`--until=`), ambas incluidas. Las fechas deben tener el formato `2012-10-30 18:17:16`:

- Si se omite la hora, se asume `00:00:00`.
- Si solo se omiten los segundos, se asume `:00`.
- Si se omite la fecha, se asume el día actual.
- También se admiten las cadenas `yesterday`, `today` y `tomorrow`, que se refieren a las 00:00:00 de ayer, de hoy o de mañana, respectivamente. `now` se refiere a la hora actual.
- Por último, se pueden especificar horas relativas con el prefijo `-` o `+`, que se refieren a momentos anteriores o posteriores a la hora actual.

Para conocer la especificación completa de fechas y horas, consulte `systemd.time(7)`. Tenga en cuenta que `--output=short-full` muestra marcas de tiempo que siguen exactamente este formato.

*Añadido en la versión 195.*

### `-c`, `--cursor=`

Empieza a mostrar entradas desde la posición del *journal* especificada por el cursor indicado.

*Añadido en la versión 193.*

### `--after-cursor=`

Empieza a mostrar entradas desde la posición del *journal* siguiente a la especificada por el cursor indicado. El cursor se muestra cuando se usa la opción `--show-cursor`.

*Añadido en la versión 206.*

### `--cursor-file=FILE`

Si `FILE` existe y contiene un cursor, empieza a mostrar entradas después de esa posición. Si no, muestra las entradas según las demás opciones indicadas. Al terminar, escribe en `FILE` el cursor de la última entrada. Use esta opción para leer el *journal* de forma continua con llamadas sucesivas a `journalctl`.

*Añadido en la versión 242.*

### `-b [[ID][±offset]|all]`, `--boot[=[ID][±offset]|all]`

Muestra los mensajes de un arranque concreto. Añade una coincidencia con `_BOOT_ID=`.

El argumento puede estar vacío, en cuyo caso se muestran los *logs* del arranque actual.

Si se omite el ID del arranque, un desplazamiento (`offset`) positivo busca los arranques desde el principio del *journal*, y uno menor o igual que cero los busca desde el final. Así, `1` es el primer arranque del *journal* en orden cronológico, `2` el segundo, etc., mientras que `-0` es el último arranque, `-1` el anterior al último, etc. Un desplazamiento vacío equivale a especificar `-0`, excepto cuando el arranque actual no es el último (por ejemplo, porque se especificó `--directory` para examinar *logs* de otra máquina).

Si se especifica el ID de 32 caracteres, puede ir seguido de un `offset` que identifica el arranque respecto al del ID indicado. Los valores negativos indican arranques anteriores y los positivos, posteriores. Si no se especifica `offset`, se asume cero y se muestran los *logs* del arranque indicado por `ID`.

El argumento especial `all` sirve para anular el efecto de un uso anterior de `-b`.

*Añadido en la versión 186.*

### `-u`, `--unit=UNIT|PATTERN`

Muestra los mensajes de la unidad de systemd `UNIT` especificada (por ejemplo, un servicio), o de cualquiera de las unidades que coincidan con `PATTERN`. Si se especifica un patrón, se compara con él la lista de nombres de unidad encontrados en el *journal* y se usan todos los que coincidan. Por cada nombre de unidad se añade una coincidencia para los mensajes de la unidad (`_SYSTEMD_UNIT=UNIT`), junto con otras para los mensajes de systemd y los mensajes sobre *coredumps* de esa unidad. También se añade una coincidencia con `_SYSTEMD_SLICE=UNIT`, de modo que, si `UNIT` es una unidad `systemd.slice(5)`, se muestran todos los *logs* de los hijos del *slice*.

Con `--user`, todos los argumentos de `--unit=` se convierten para que coincidan con mensajes de usuario, como si se hubieran especificado con `--user-unit=`.

Este parámetro se puede especificar varias veces.

*Añadido en la versión 195.*

### `--user-unit=`

Muestra los mensajes de la unidad de sesión de usuario especificada. Añade una coincidencia para los mensajes de la unidad (`_SYSTEMD_USER_UNIT=` y `_UID=`), y otras para los mensajes del systemd de la sesión y los mensajes sobre *coredumps* de esa unidad. También se añade una coincidencia con `_SYSTEMD_USER_SLICE=UNIT`, de modo que, si `UNIT` es una unidad `systemd.slice(5)`, se muestran todos los *logs* de los hijos de la unidad.

Este parámetro se puede especificar varias veces.

*Añadido en la versión 198.*

### `-t`, `--identifier=SYSLOG_IDENTIFIER`

Muestra los mensajes del identificador de *syslog* `SYSLOG_IDENTIFIER` especificado.

Este parámetro se puede especificar varias veces.

*Añadido en la versión 217.*

### `-p`, `--priority=`

Filtra la salida por prioridad o por rango de prioridades. Admite un solo nivel de *log*, numérico o textual (entre 0/`emerg` y 7/`debug`), o un rango de niveles con la forma `FROM..TO`. Son los niveles habituales de *syslog*, documentados en `syslog(3)`:

| Número | Nivel |
| --- | --- |
| 0 | `emerg` |
| 1 | `alert` |
| 2 | `crit` |
| 3 | `err` |
| 4 | `warning` |
| 5 | `notice` |
| 6 | `info` |
| 7 | `debug` |

Si se especifica un solo nivel, se muestran todos los mensajes de ese nivel o de uno inferior (es decir, más importante). Si se especifica un rango, se muestran todos los mensajes del rango, incluidos los valores inicial y final. Añade coincidencias `PRIORITY=` para las prioridades especificadas.

*Añadido en la versión 188.*

### `--facility=`

Filtra la salida por *facility* de *syslog*. Admite una lista de números o nombres separados por comas. Los nombres son las *facilities* habituales de *syslog*, documentadas en `syslog(3)`. Se puede usar `--facility=help` para mostrar una lista de los nombres conocidos y terminar.

*Añadido en la versión 245.*

### `-g`, `--grep=`

Filtra la salida para mostrar las entradas cuyo campo `MESSAGE=` coincide con la expresión regular especificada. Se usan expresiones regulares compatibles con PERL; consulte `pcre2pattern(3)` para ver una descripción detallada de la sintaxis.

Si el patrón está todo en minúsculas, no se distingue entre mayúsculas y minúsculas. En los demás casos, sí se distingue. Esto se puede cambiar con la opción `--case-sensitive`, descrita más abajo.

Cuando se usa con `--lines=` (sin el prefijo `+`), implica `--reverse`.

*Añadido en la versión 237.*

### `--case-sensitive[=BOOLEAN]`

Hace que la búsqueda de patrones distinga, o no, entre mayúsculas y minúsculas.

*Añadido en la versión 237.*

### `-k`, `--dmesg`

Muestra solo los mensajes del *kernel*. Implica `-b` y añade la coincidencia `_TRANSPORT=kernel`.

*Añadido en la versión 205.*

## OPCIONES DE SALIDA

Las siguientes opciones controlan cómo se muestran los registros del *journal*:

### `-o`, `--output=`

Controla el formato de las entradas del *journal* que se muestran. Admite una de las siguientes opciones:

#### `short`

Es el valor predeterminado. Genera una salida casi idéntica al formato de los archivos clásicos de *syslog*, con una línea por entrada del *journal*.

*Añadido en la versión 206.*

#### `short-full`

Es muy similar, pero muestra las marcas de tiempo en el formato que aceptan las opciones `--since=` y `--until=`. A diferencia del modo `short`, incluye el día de la semana, el año y la zona horaria, y no depende de la configuración regional (*locale*).

*Añadido en la versión 232.*

#### `short-iso`

Es muy similar, pero muestra las marcas de tiempo con el perfil RFC 3339[^2] de ISO 8601.

*Añadido en la versión 206.*

#### `short-iso-precise`

Como `short-iso`, pero con precisión completa de microsegundos.

*Añadido en la versión 234.*

#### `short-precise`

Es muy similar, pero muestra las marcas de tiempo clásicas de *syslog* con precisión completa de microsegundos.

*Añadido en la versión 207.*

#### `short-monotonic`

Es muy similar, pero muestra marcas de tiempo monótonas en lugar de la hora del reloj.

*Añadido en la versión 206.*

#### `short-delta`

Como `short-monotonic`, pero incluye la diferencia de tiempo con la entrada anterior. Las diferencias que pueden no ser fiables se marcan con un `*`.

*Añadido en la versión 252.*

#### `short-unix`

Es muy similar, pero muestra los segundos transcurridos desde el 1 de enero de 1970 UTC en lugar de la hora del reloj («hora UNIX»). La hora se muestra con precisión de microsegundos.

*Añadido en la versión 230.*

#### `verbose`

Muestra las entradas estructuradas completas, con todos los campos.

*Añadido en la versión 206.*

#### `export`

Serializa el *journal* en un flujo binario (aunque en su mayor parte es texto) adecuado para copias de seguridad y transferencias por red (consulte *Journal Export Format*[^3] para más información). Para volver a importar el flujo binario al formato nativo de *journald*, use `systemd-journal-remote(8)`.

*Añadido en la versión 206.*

#### `json`

Da formato a las entradas como objetos JSON, separados por caracteres de nueva línea (consulte *Journal JSON Format*[^4] para más información). Los valores de los campos se codifican por lo general como cadenas JSON, con tres excepciones:

1. Los campos de más de 4096 bytes se codifican como valores `null`. (Se puede desactivar con `--all`, pero tenga en cuenta que puede generar objetos JSON demasiado largos).
2. Las entradas del *journal* permiten campos repetidos dentro de una misma entrada, pero JSON no los permite dentro de un objeto. Por eso, si se encuentra un campo repetido, se usa como valor un *array* JSON con todos los valores del campo.
3. Los campos que contienen bytes no imprimibles o que no son UTF8 se codifican como *arrays* con los bytes en bruto, cada uno como un número sin signo.

Tenga en cuenta que esta codificación es reversible (excepto por el límite de tamaño).

*Añadido en la versión 206.*

#### `json-pretty`

Da formato a las entradas como estructuras de datos JSON, pero en varias líneas, para que sean más legibles para las personas.

*Añadido en la versión 206.*

#### `json-sse`

Da formato a las entradas como estructuras de datos JSON, pero las envuelve en un formato adecuado para *Server-Sent Events*[^5].

*Añadido en la versión 206.*

#### `json-seq`

Da formato a las entradas como estructuras de datos JSON, pero les antepone un carácter ASCII *Record Separator* (0x1E) y les añade al final un carácter ASCII *Line Feed* (0x0A), de acuerdo con *JavaScript Object Notation (JSON) Text Sequences*[^6] (`application/json-seq`).

*Añadido en la versión 240.*

#### `cat`

Genera una salida muy concisa, que solo muestra el mensaje de cada entrada del *journal*, sin metadatos, ni siquiera la marca de tiempo. Si se combina con la opción `--output-fields=`, muestra los campos indicados de cada registro en lugar del mensaje.

*Añadido en la versión 206.*

#### `with-unit`

Similar a `short-full`, pero antepone los nombres de la unidad y de la unidad de usuario en lugar del identificador tradicional de *syslog*. Es útil con instancias de plantillas, porque incluye los argumentos en los nombres de las unidades.

*Añadido en la versión 239.*

### `--truncate-newline`

Trunca cada mensaje de *log* en el primer carácter de nueva línea, de modo que solo se muestra la primera línea de cada mensaje.

*Añadido en la versión 254.*

### `--output-fields=`

Una lista, separada por comas, de los campos que se deben incluir en la salida. Solo afecta a los modos de salida que normalmente muestran todos los campos (`verbose`, `export`, `json`, `json-pretty`, `json-sse` y `json-seq`) y a `cat`. En los primeros, los campos `__CURSOR`, `__REALTIME_TIMESTAMP`, `__MONOTONIC_TIMESTAMP` y `_BOOT_ID` se muestran siempre.

*Añadido en la versión 236.*

### `-n`, `--lines=`

Muestra los eventos más recientes del *journal* y limita su número. El argumento es un número entero positivo, o `all` para desactivar el límite. Además, si el número lleva el prefijo `+`, se usan los eventos más antiguos. Si no se indica ningún argumento, el valor predeterminado es 10.

Si se usa `--follow`, esta opción está implícita. Cuando no lleva el prefijo `+` y se usa con `--grep=`, implica `--reverse`.

### `-r`, `--reverse`

Invierte la salida para mostrar primero las entradas más recientes.

*Añadido en la versión 198.*

### `--show-cursor`

El cursor se muestra después de la última entrada, tras dos guiones:

```text
-- cursor: s=0639...
```

El formato del cursor es privado y puede cambiar.

*Añadido en la versión 209.*

### `--utc`

Expresa la hora en tiempo universal coordinado (UTC).

*Añadido en la versión 217.*

### `-x`, `--catalog`

Amplía las líneas de *log* con textos explicativos del catálogo de mensajes, cuando están disponibles. Estos textos breves explican el contexto de un error o evento, las posibles soluciones, y dan referencias a foros de soporte, documentación para desarrolladores y otros manuales relevantes. Tenga en cuenta que no hay textos de ayuda para todos los mensajes, solo para algunos. Para más información sobre el catálogo, consulte *Message Catalog Developer Documentation*[^7].

Nota: al adjuntar la salida de `journalctl` a un informe de error, no use `-x`.

*Añadido en la versión 196.*

### `--no-hostname`

No muestra el campo *hostname* en los mensajes procedentes del *host* local. Solo afecta a la familia de modos de salida `short` (véase más arriba).

Nota: esta opción no elimina las apariciones del *hostname* dentro de las propias entradas de *log*, así que no evita que sea visible.

*Añadido en la versión 230.*

### `--no-full`, `--full`, `-l`

Acorta con puntos suspensivos los campos que no caben en las columnas disponibles. De forma predeterminada se muestran los campos completos, que pueden ocupar varias líneas o ser truncados por el paginador, si se usa.

Las antiguas opciones `-l`/`--full` ya no son útiles, salvo para anular `--no-full`.

*Añadido en la versión 196.*

### `-a`, `--all`

Muestra completos todos los campos, aunque contengan caracteres no imprimibles o sean muy largos. De forma predeterminada, los campos con caracteres no imprimibles se abrevian como `blob data`. (Tenga en cuenta que el paginador puede volver a escapar los caracteres no imprimibles).

### `-f`, `--follow`

Muestra solo las entradas más recientes del *journal* y sigue mostrando las nuevas a medida que se añaden.

### `--no-tail`

Muestra todas las líneas almacenadas, incluso en modo de seguimiento. Anula el efecto de `--lines=`.

### `-q`, `--quiet`

Suprime todos los mensajes informativos (es decir, `-- Journal begins at ...` y `-- Reboot --`) y los avisos sobre *journals* del sistema inaccesibles cuando se ejecuta como usuario normal.

## OPCIONES DE CONTROL DEL PAGINADOR

Las siguientes opciones controlan la paginación:

### `--no-pager`

No envía la salida a un paginador.

### `-e`, `--pager-end`

Salta de inmediato al final del *journal* dentro del paginador. Implica `-n1000`, para garantizar que el paginador no almacene *logs* de tamaño ilimitado. Se puede cambiar indicando explícitamente `-n` con otro valor numérico, y `-nall` desactiva este límite. Tenga en cuenta que esta opción solo se admite con el paginador `less(1)`.

*Añadido en la versión 198.*

## OPCIONES DE FORWARD SECURE SEALING (FSS)

Las siguientes opciones se pueden usar junto con el comando `--setup-keys`, descrito más abajo:

### `--interval=`

Especifica el intervalo de cambio de la clave de sellado al generar un par de claves FSS con `--setup-keys`. Los intervalos más cortos aumentan el consumo de CPU, pero reducen el periodo en el que una alteración del *journal* sería indetectable. El valor predeterminado es 15min.

*Añadido en la versión 189.*

### `--verify-key=`

Especifica la clave de verificación FSS que se usa en la operación `--verify`.

*Añadido en la versión 189.*

### `--force`

Si se indica `--setup-keys` y *Forward Secure Sealing* (FSS) ya está configurado, vuelve a crear las claves FSS.

*Añadido en la versión 206.*

## COMANDOS

Se admiten los siguientes comandos. Si no se especifica ninguno, se muestran los registros del *journal*.

### `-N`, `--fields`

Muestra los nombres de todos los campos usados actualmente en todas las entradas del *journal*.

*Añadido en la versión 229.*

### `-F`, `--field=`

Muestra todos los valores que puede tomar el campo especificado en todas las entradas del *journal*.

*Añadido en la versión 195.*

### `--list-boots`

Muestra una tabla con los números de arranque (relativos al actual), sus ID y las marcas de tiempo del primer y el último mensaje de cada arranque.

*Añadido en la versión 209.*

### `--disk-usage`

Muestra el uso actual de disco de todos los archivos de *journal*, es decir, la suma de los archivados y los activos.

*Añadido en la versión 190.*

### `--vacuum-size=`, `--vacuum-time=`, `--vacuum-files=`

`--vacuum-size=` elimina los archivos de *journal* archivados más antiguos hasta que el espacio en disco que ocupan baje del tamaño especificado. Acepta los sufijos habituales `K`, `M`, `G` y `T` (en base 1024).

`--vacuum-time=` elimina los archivos de *journal* archivados anteriores al periodo especificado. Acepta los sufijos habituales `s` (predeterminado), `m`, `h`, `days`, `weeks`, `months` y `years`; consulte `systemd.time(7)` para más detalles.

`--vacuum-files=` deja solo el número especificado de archivos de *journal*.

Tenga en cuenta que ejecutar `--vacuum-size=` solo afecta de forma indirecta a la salida de `--disk-usage`, porque esta incluye los archivos activos, mientras que la limpieza solo actúa sobre los archivados. Del mismo modo, `--vacuum-files=` puede no reducir el número de archivos por debajo del especificado, porque no elimina los activos.

`--vacuum-size=`, `--vacuum-time=` y `--vacuum-files=` se pueden combinar en una sola invocación para imponer a los archivos archivados cualquier combinación de límites de tamaño, tiempo y número. Dar a cualquiera de estos parámetros el valor cero equivale a no imponer ese límite y, por tanto, es redundante.

Estas tres opciones también se pueden combinar con `--rotate` en un solo comando. En ese caso, primero se rotan todos los archivos activos y después se ejecuta la limpieza solicitada. Al rotar, todos los archivos activos se archivan (y pueden abrirse archivos nuevos y vacíos en su lugar). Así la limpieza tiene el máximo efecto, porque puede tener en cuenta todos los *logs* escritos hasta ese momento.

*Añadido en la versión 218.*

### `--verify`

Comprueba la coherencia interna del archivo de *journal*. Si el archivo se generó con FSS habilitado y se especificó la clave de verificación con `--verify-key=`, se verifica también su autenticidad.

*Añadido en la versión 189.*

### `--sync`

Pide al *daemon* del *journal* que escriba en el sistema de archivos todos los datos pendientes y que sincronice todos los *journals*. Esta llamada no termina hasta que se completa la sincronización. El comando garantiza que los mensajes de *log* escritos antes de invocarlo están guardados en disco cuando termina.

*Añadido en la versión 228.*

### `--relinquish-var`

Pide al *daemon* del *journal* la operación inversa a `--flush`: a partir de entonces escribe los datos de *log* en `/run/log/journal/` y deja de escribir en `/var/log/journal/`. Una llamada posterior a `--flush` hace que la salida vuelva a `/var/log/journal/`, véase más arriba.

*Añadido en la versión 243.*

### `--smart-relinquish-var`

Similar a `--relinquish-var`, pero no hace nada si el sistema de archivos raíz y `/var/log/journal/` están en el mismo punto de montaje. Se usa durante el apagado del sistema para que el *daemon* del *journal* deje de escribir en `/var/log/journal/` cuando ese directorio está en un punto de montaje que hay que desmontar.

*Añadido en la versión 243.*

### `--flush`

Pide al *daemon* del *journal* que traslade a `/var/log/journal/` los datos de *log* almacenados en `/run/log/journal/`, si el almacenamiento persistente está habilitado. Esta llamada no termina hasta que se completa la operación. Tenga en cuenta que es idempotente: los datos solo se trasladan de `/run/log/journal/` a `/var/log/journal/` una vez mientras el sistema está en funcionamiento (pero véase `--relinquish-var`), y el comando termina limpiamente sin hacer nada si ya se hizo. En la práctica, garantiza que todos los datos están en `/var/log/journal/` cuando termina.

*Añadido en la versión 217.*

### `--rotate`

Pide al *daemon* del *journal* que rote los archivos. Esta llamada no termina hasta que se completa la rotación. Al rotar, todos los archivos activos se marcan como archivados y se renombran, de modo que no se vuelve a escribir en ellos. En su lugar se crean archivos nuevos (vacíos). Esta operación se puede combinar con `--vacuum-size=`, `--vacuum-time=` y `--vacuum-file=` en un solo comando, véase más arriba.

*Añadido en la versión 227.*

### `--header`

En lugar del contenido del *journal*, muestra la información interna de cabecera de los campos del *journal* a los que se accede.

Esta opción es especialmente útil para identificar entradas desordenadas en el tiempo, como ocurre cuando la máquina arranca con una hora del sistema incorrecta.

*Añadido en la versión 187.*

### `--list-catalog [128-bit-ID...]`

Lista el contenido del catálogo de mensajes en forma de tabla con los ID de los mensajes y sus descripciones breves.

Si se especifican `128-bit-ID`, solo se muestran esas entradas.

*Añadido en la versión 196.*

### `--dump-catalog [128-bit-ID...]`

Muestra el contenido del catálogo de mensajes, con las entradas separadas por una línea que contiene dos guiones y el ID (el mismo formato que los archivos `.catalog`).

Si se especifican `128-bit-ID`, solo se muestran esas entradas.

*Añadido en la versión 199.*

### `--update-catalog`

Actualiza el índice del catálogo de mensajes. Hay que ejecutar este comando cada vez que se instalan, eliminan o actualizan archivos de catálogo, para reconstruir el índice binario.

*Añadido en la versión 196.*

### `--setup-keys`

En lugar de mostrar el contenido del *journal*, genera un par de claves nuevo para *Forward Secure Sealing* (FSS): una clave de sellado y una de verificación. La clave de sellado se guarda en el directorio de datos del *journal* y debe permanecer en el *host*. La clave de verificación debe guardarse fuera de él. Consulte la opción `Seal=` de `journald.conf(5)` para obtener información sobre *Forward Secure Sealing* y un enlace a un artículo académico que detalla la teoría criptográfica en la que se basa.

*Añadido en la versión 189.*

### `-h`, `--help`

Muestra un breve texto de ayuda y termina.

### `--version`

Muestra una breve cadena de versión y termina.

## ESTADO DE SALIDA

Si todo va bien, devuelve 0; en caso contrario, un código de error distinto de cero.

## ENTORNO

### `$SYSTEMD_LOG_LEVEL`

El nivel máximo de *log* de los mensajes emitidos (los mensajes con un nivel más alto, es decir, menos importantes, se suprimen). Puede ser uno de estos valores (en orden decreciente de importancia): `emerg`, `alert`, `crit`, `err`, `warning`, `notice`, `info`, `debug`, o un número entero en el rango 0...7. Consulte `syslog(3)` para más información.

### `$SYSTEMD_LOG_COLOR`

Un valor booleano. Si es verdadero, los mensajes escritos en el terminal se colorean según su prioridad.

Este ajuste solo es útil cuando los mensajes se escriben directamente en el terminal, porque `journalctl(1)` y otras herramientas que muestran *logs* ya colorean por sí mismas los mensajes según su nivel.

### `$SYSTEMD_LOG_TIME`

Un valor booleano. Si es verdadero, los mensajes de *log* de la consola llevan delante una marca de tiempo.

Este ajuste solo es útil cuando los mensajes se escriben directamente en el terminal o en un archivo, porque `journalctl(1)` y otras herramientas que muestran *logs* ya añaden por sí mismas las marcas de tiempo a partir de los metadatos de la entrada.

### `$SYSTEMD_LOG_LOCATION`

Un valor booleano. Si es verdadero, los mensajes llevan delante el nombre del archivo y el número de línea del código fuente donde se originan.

Tenga en cuenta que la ubicación suele adjuntarse de todos modos como metadato a las entradas del *journal*. Aun así, incluirla directamente en el texto puede ser práctico para depurar programas.

### `$SYSTEMD_LOG_TID`

Un valor booleano. Si es verdadero, los mensajes llevan delante el ID numérico del hilo actual (TID).

Tenga en cuenta que esta información se adjunta de todos modos como metadato a las entradas del *journal*. Aun así, incluirla directamente en el texto puede ser práctico para depurar programas.

### `$SYSTEMD_LOG_TARGET`

El destino de los mensajes de *log*. Puede ser:

| Valor | Destino |
| --- | --- |
| `console` | el terminal asociado |
| `console-prefixed` | el terminal asociado, pero con prefijos que codifican el nivel de *log* y la *facility*, véase `syslog(3)` |
| `kmsg` | el *buffer* circular de *log* del *kernel* |
| `journal` | el *journal* |
| `journal-or-kmsg` | el *journal* si está disponible y, si no, `kmsg` |
| `auto` | determina automáticamente el destino adecuado (es el predeterminado) |
| `null` | desactiva la salida de *log* |

### `$SYSTEMD_LOG_RATELIMIT_KMSG`

Indica si se limita la tasa de mensajes de `kmsg`. Admite un valor booleano. El valor predeterminado es `true`. Si se desactiva, systemd no limita la tasa de mensajes escritos en `kmsg`.

### `$SYSTEMD_PAGER`

Paginador que se usa cuando no se indica `--no-pager`; tiene prioridad sobre `$PAGER`. Si no están definidas `$SYSTEMD_PAGER` ni `$PAGER`, se prueban por turnos varios paginadores conocidos, entre ellos `less(1)` y `more(1)`, hasta encontrar uno. Si no se encuentra ninguno, no se usa paginador. Establecer esta variable en una cadena vacía o en `cat` equivale a pasar `--no-pager`.

Nota: si `$SYSTEMD_PAGERSECURE` no está definida, `$SYSTEMD_PAGER` (y también `$PAGER`) se ignora sin avisar.

### `$SYSTEMD_LESS`

Sustituye las opciones que se pasan a `less` (de forma predeterminada, `FRSXMK`).

Hay dos opciones que los usuarios pueden querer cambiar:

- `K`: indica al paginador que termine de inmediato al pulsar Ctrl+C. Para que `less` gestione por sí mismo Ctrl+C y vuelva a su línea de comandos, quite esta opción. Si el valor de `$SYSTEMD_LESS` no incluye `K` y el paginador invocado es `less`, el ejecutable ignora Ctrl+C y es el paginador quien debe gestionarlo.
- `X`: indica al paginador que no envíe al terminal las cadenas de inicialización y finalización de *termcap*. Está activada de forma predeterminada para que la salida siga visible en el terminal al salir del paginador. Sin embargo, impide que funcionen algunas características del paginador; en concreto, no se puede desplazar la salida con el ratón.

Consulte `less(1)` para más información.

### `$SYSTEMD_LESSCHARSET`

Sustituye el juego de caracteres que se pasa a `less` (de forma predeterminada `utf-8`, si se determina que el terminal es compatible con UTF-8).

### `$SYSTEMD_PAGERSECURE`

Admite un argumento booleano. Si es verdadero, se activa el modo «seguro» del paginador; si es falso, se desactiva. Si `$SYSTEMD_PAGERSECURE` no está definida, el modo seguro se activa cuando el UID efectivo no coincide con el propietario de la sesión, véanse `geteuid(2)` y `sd_pid_get_owner_uid(3)`. En modo seguro se establece `LESSSECURE=1` al invocar el paginador, que debe desactivar los comandos que abren o crean archivos nuevos o inician subprocesos. Si `$SYSTEMD_PAGERSECURE` no está definida, no se usan los paginadores de los que no se sabe que implementen el modo seguro. (Actualmente solo `less(1)` lo implementa).

Nota: cuando se invocan comandos con privilegios elevados, por ejemplo con `sudo(8)` o `pkexec(1)`, hay que asegurarse de que no queden habilitadas funciones interactivas no deseadas. El modo «seguro» del paginador puede activarse automáticamente, como se ha descrito. Establecer `SYSTEMD_PAGERSECURE=0`, o no eliminarla del entorno heredado, permite al usuario invocar comandos arbitrarios. Tenga en cuenta que, para que se respeten las variables `$SYSTEMD_PAGER` o `$PAGER`, también debe definirse `$SYSTEMD_PAGERSECURE`. Puede ser razonable desactivar por completo el paginador con `--no-pager`.

### `$SYSTEMD_COLORS`

Admite un argumento booleano. Si es verdadero, systemd y las utilidades relacionadas usan colores en su salida; si no, la salida es monocroma. Además, la variable admite los valores especiales `16` y `256`, que limitan el uso de colores a los 16 o 256 colores ANSI básicos, respectivamente. Sirve para sustituir la decisión automática basada en `$TERM` y en aquello a lo que está conectada la consola.

### `$SYSTEMD_URLIFY`

El valor debe ser booleano. Controla si se generan enlaces en los que se puede hacer clic en los emuladores de terminal que lo admiten. Sirve para sustituir la decisión que systemd toma según `$TERM` y otras condiciones.

## EJEMPLOS

Sin argumentos, se muestran todos los *logs* recogidos, sin filtrar:

```bash
journalctl
```

Con una coincidencia, se muestran todas las entradas que tienen un campo que coincide con la expresión:

```bash
journalctl _SYSTEMD_UNIT=avahi-daemon.service
journalctl _SYSTEMD_CGROUP=/user.slice/user-42.slice/session-c1.scope
```

Si se comparan dos campos distintos, solo se muestran las entradas que cumplen ambas expresiones a la vez:

```bash
journalctl _SYSTEMD_UNIT=avahi-daemon.service _PID=28097
```

Si dos coincidencias se refieren al mismo campo, se muestran todas las entradas que cumplen cualquiera de las dos:

```bash
journalctl _SYSTEMD_UNIT=avahi-daemon.service _SYSTEMD_UNIT=dbus.service
```

Con el separador `+` se pueden combinar dos expresiones con un OR lógico. El siguiente comando muestra todos los mensajes del proceso del servicio Avahi con el PID 28097 y todos los mensajes del servicio D-Bus (de cualquiera de sus procesos):

```bash
journalctl _SYSTEMD_UNIT=avahi-daemon.service _PID=28097 + _SYSTEMD_UNIT=dbus.service
```

Para mostrar todos los campos emitidos por una unidad y sobre ella, se debe usar la opción `-u`/`--unit=`. `journalctl -u name` se expande a un filtro complejo similar a

```text
_SYSTEMD_UNIT=name.service
  + UNIT=name.service _PID=1
  + OBJECT_SYSTEMD_UNIT=name.service _UID=0
  + COREDUMP_UNIT=name.service _UID=0 MESSAGE_ID=fc2e22bc6ee647b6b90729ab34a250b1
```

(consulte `systemd.journal-fields(7)` para ver una explicación de estos patrones).

Mostrar todos los *logs* generados por el ejecutable de D-Bus:

```bash
journalctl /usr/bin/dbus-daemon
```

Mostrar todos los *logs* del *kernel* del arranque anterior:

```bash
journalctl -k -b -1
```

Mostrar en tiempo real los *logs* del servicio del sistema `apache.service`:

```bash
journalctl -f -u apache
```

## VÉASE TAMBIÉN

`systemd(1)`, `systemd-cat(1)`, `systemd-journald.service(8)`, [systemctl(1)](systemctl-1.md), `coredumpctl(1)`, `systemd.journal-fields(7)`, `journald.conf(5)`, `systemd.time(7)`, `systemd-journal-remote.service(8)`, `systemd-journal-upload.service(8)`

## NOTAS

[^1]: Discoverable Partitions Specification: <https://uapi-group.org/specifications/specs/discoverable_partitions_specification>
[^2]: RFC 3339: <https://tools.ietf.org/html/rfc3339>
[^3]: Journal Export Format: <https://systemd.io/JOURNAL_EXPORT_FORMATS#journal-export-format>
[^4]: Journal JSON Format: <https://systemd.io/JOURNAL_EXPORT_FORMATS#journal-json-format>
[^5]: Server-Sent Events: <https://developer.mozilla.org/en-US/docs/Server-sent_events/Using_server-sent_events>
[^6]: JavaScript Object Notation (JSON) Text Sequences: <https://tools.ietf.org/html/rfc7464>
[^7]: Message Catalog Developer Documentation: <https://www.freedesktop.org/wiki/Software/systemd/catalog>

---

[← free(1)](free-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [kill(1) →](kill-1.md)
