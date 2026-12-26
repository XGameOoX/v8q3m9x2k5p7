---
title: "ps(1)"
description: "Muestra una instantánea de los procesos actuales"
pagina: "ps(1)"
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
  - ps
---

# PS(1) — ps

[← passwd(1)](passwd-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [scp(1) →](scp-1.md)

## NOMBRE

`ps` — Muestra una instantánea de los procesos actuales

## SINOPSIS

```text
ps [options]
```

## DESCRIPCIÓN

`ps` muestra información sobre una selección de los procesos activos. Si quiere que la selección y la información se actualicen de forma repetida, use `top`.

Esta versión de `ps` acepta varios tipos de opciones:

1. Opciones UNIX, que se pueden agrupar y deben ir precedidas de un guion.
2. Opciones BSD, que se pueden agrupar y no deben llevar guion.
3. Opciones largas GNU, que van precedidas de dos guiones.

Se pueden mezclar libremente opciones de distintos tipos, pero pueden aparecer conflictos. Hay algunas opciones sinónimas, con idéntica función, debido a los numerosos estándares e implementaciones de `ps` con los que este `ps` es compatible.

De forma predeterminada, `ps` selecciona todos los procesos que tienen el mismo ID de usuario efectivo (`euid=EUID`) que el usuario actual y que están asociados al mismo terminal que quien lo invoca. Muestra el ID del proceso (`pid=PID`), el terminal asociado al proceso (`tname=TTY`), el tiempo de CPU acumulado en formato `[DD-]hh:mm:ss` (`time=TIME`) y el nombre del ejecutable (`ucmd=CMD`). De forma predeterminada, la salida no está ordenada.

El uso de opciones de estilo BSD añade el estado del proceso (`stat=STAT`) a la presentación predeterminada y muestra los argumentos del comando (`args=COMMAND`) en lugar del nombre del ejecutable. Se puede cambiar con la variable de entorno `PS_FORMAT`. También cambia la selección de procesos para incluir los de otros terminales (TTY) que le pertenecen a usted. Dicho de otro modo, la selección es el conjunto de todos los procesos, del que se excluyen los de otros usuarios y los que no están en un terminal. Estos efectos no se tienen en cuenta cuando más abajo se dice que dos opciones son «idénticas», así que `-M` se considera idéntica a `Z`, etc.

Salvo en los casos descritos más abajo, las opciones de selección de procesos son aditivas. La selección predeterminada se descarta y los procesos seleccionados se añaden al conjunto que se va a mostrar. Por tanto, un proceso se muestra si cumple cualquiera de los criterios de selección indicados.

## EJEMPLOS

Para ver todos los procesos del sistema con la sintaxis estándar:

```bash
ps -e
ps -ef
ps -eF
ps -ely
```

Para ver todos los procesos del sistema con la sintaxis BSD:

```bash
ps ax
ps axu
```

Para mostrar un árbol de procesos:

```bash
ps -ejH
ps axjf
```

Para obtener información sobre los hilos:

```bash
ps -eLf
ps axms
```

Para obtener información de seguridad:

```bash
ps -eo euser,ruser,suser,fuser,f,comm,label
ps axZ
ps -eM
```

Para ver todos los procesos que se ejecutan como `root` (ID real y efectivo) en formato de usuario:

```bash
ps -U root -u root u
```

Para ver todos los procesos con un formato definido por el usuario:

```bash
ps -eo pid,tid,class,rtprio,ni,pri,psr,pcpu,stat,wchan:14,comm
ps axo stat,euid,ruid,tty,tpgid,sess,pgrp,ppid,pid,pcpu,comm
ps -Ao pid,tt,user,fname,tmout,f,wchan
```

Mostrar solo los ID de proceso de syslogd:

```bash
ps -C syslogd -o pid=
```

Mostrar solo el nombre del PID 42:

```bash
ps -q 42 -o comm=
```

## SELECCIÓN SIMPLE DE PROCESOS

### `a`

Elimina la restricción de estilo BSD «solo los suyos», que se impone al conjunto de todos los procesos cuando se usan algunas opciones de estilo BSD (sin `-`) o cuando la personalidad de `ps` es de tipo BSD. Los procesos así seleccionados se añaden a los seleccionados por otros medios. Dicho de otro modo, esta opción hace que `ps` liste todos los procesos con un terminal (*tty*), o todos los procesos si se usa junto con la opción `x`.

### `-A`

Selecciona todos los procesos. Idéntica a `-e`.

### `-a`

Selecciona todos los procesos excepto los líderes de sesión (véase `getsid(2)`) y los que no están asociados a un terminal.

### `-d`

Selecciona todos los procesos excepto los líderes de sesión.

### `--deselect`

Selecciona todos los procesos excepto los que cumplen las condiciones especificadas (niega la selección). Idéntica a `-N`.

### `-e`

Selecciona todos los procesos. Idéntica a `-A`.

### `g`

Realmente todos, incluso los líderes de sesión. Esta opción está obsoleta y puede desaparecer en una versión futura. Normalmente la opción `a` la implica, y solo es útil con la personalidad `sunos4`.

### `-N`

Selecciona todos los procesos excepto los que cumplen las condiciones especificadas (niega la selección). Idéntica a `--deselect`.

### `T`

Selecciona todos los procesos asociados a este terminal. Idéntica a la opción `t` sin argumento.

### `r`

Restringe la selección a los procesos en ejecución.

### `x`

Elimina la restricción de estilo BSD «debe tener un *tty*», que se impone al conjunto de todos los procesos cuando se usan algunas opciones de estilo BSD (sin `-`) o cuando la personalidad de `ps` es de tipo BSD. Los procesos así seleccionados se añaden a los seleccionados por otros medios. Dicho de otro modo, esta opción hace que `ps` liste todos los procesos que le pertenecen a usted (con el mismo EUID que `ps`), o todos los procesos si se usa junto con la opción `a`.

## SELECCIÓN DE PROCESOS POR LISTA

Estas opciones aceptan un solo argumento, que es una lista separada por espacios o por comas. Se pueden usar varias veces. Por ejemplo: `ps -p "1 2" -p 3,4`

### `123`

Idéntica a `--pid 123`.

### `+123`

Idéntica a `--sid 123`.

### `-123`

Selecciona por ID de grupo de procesos (PGID).

### `-C cmdlist`

Selecciona por nombre de comando: los procesos cuyo nombre de ejecutable figura en `cmdlist`. NOTA: el nombre del comando no es lo mismo que la línea de comandos. Las versiones anteriores de procps y del *kernel* truncaban este nombre a 15 caracteres. Ninguno de los dos tiene ya esta limitación. Si dependía de comparar solo 15 caracteres, es posible que ya no obtenga coincidencias.

### `-G grplist`

Selecciona por ID de grupo real (RGID) o por nombre: los procesos cuyo nombre o ID de grupo real figura en la lista `grplist`. El ID de grupo real identifica el grupo del usuario que creó el proceso, véase `getgid(2)`.

### `-g grplist`

Selecciona por sesión O por nombre de grupo efectivo. Muchos estándares especifican la selección por sesión, pero la selección por grupo efectivo es el comportamiento lógico que usan otros sistemas operativos. Este `ps` selecciona por sesión cuando la lista es totalmente numérica (como lo son las sesiones). Los números de ID de grupo solo funcionan si también se especifican algunos nombres de grupo. Véanse las opciones `-s` y `--group`.

### `--Group grplist`

Selecciona por ID de grupo real (RGID) o por nombre. Idéntica a `-G`.

### `--group grplist`

Selecciona por ID de grupo efectivo (EGID) o por nombre: los procesos cuyo nombre o ID de grupo efectivo figura en `grplist`. El ID de grupo efectivo describe el grupo cuyos permisos de acceso a archivos usa el proceso (véase `getegid(2)`). La opción `-g` suele ser una alternativa a `--group`.

### `p pidlist`

Selecciona por ID de proceso. Idéntica a `-p` y `--pid`.

### `-p pidlist`

Selecciona por PID: los procesos cuyos números de ID figuran en `pidlist`. Idéntica a `p` y `--pid`.

### `--pid pidlist`

Selecciona por ID de proceso. Idéntica a `-p` y `p`.

### `--ppid pidlist`

Selecciona por ID del proceso padre: los procesos cuyo padre figura en `pidlist`. Es decir, selecciona los procesos hijos de los indicados en `pidlist`.

### `q pidlist`

Selecciona por ID de proceso (modo rápido). Idéntica a `-q` y `--quick-pid`.

### `-q pidlist`

Selecciona por PID (modo rápido): los procesos cuyos números de ID figuran en `pidlist`. Con esta opción, `ps` lee la información necesaria solo de los PID indicados en `pidlist` y no aplica otras reglas de filtrado. Los PID no se ordenan: se conserva el orden indicado. En este modo no se permiten opciones de selección adicionales, ordenación ni listados de tipo *forest*. Idéntica a `q` y `--quick-pid`.

### `--quick-pid pidlist`

Selecciona por ID de proceso (modo rápido). Idéntica a `-q` y `q`.

### `-s sesslist`

Selecciona por ID de sesión: los procesos con un ID de sesión especificado en `sesslist`.

### `--sid sesslist`

Selecciona por ID de sesión. Idéntica a `-s`.

### `t ttylist`

Selecciona por *tty*. Casi idéntica a `-t` y `--tty`, pero también se puede usar con una `ttylist` vacía para indicar el terminal asociado a `ps`. Usar la opción `T` se considera más limpio que usar `t` con una `ttylist` vacía.

### `-t ttylist`

Selecciona por *tty*: los procesos asociados a los terminales indicados en `ttylist`. Los terminales (*ttys*, o pantallas para salida de texto) se pueden especificar de varias formas: `/dev/ttyS1`, `ttyS1`, `S1`. Se puede usar un simple `-` para seleccionar los procesos que no están conectados a ningún terminal.

### `--tty ttylist`

Selecciona por terminal. Idéntica a `-t` y `t`.

### `U userlist`

Selecciona por ID de usuario efectivo (EUID) o por nombre: los procesos cuyo nombre o ID de usuario efectivo figura en `userlist`. El ID de usuario efectivo describe el usuario cuyos permisos de acceso a archivos usa el proceso (véase `geteuid(2)`). Idéntica a `-u` y `--user`.

### `-U userlist`

Selecciona por ID de usuario real (RUID) o por nombre: los procesos cuyo nombre o ID de usuario real figura en la lista `userlist`. El ID de usuario real identifica al usuario que creó el proceso, véase `getuid(2)`.

### `-u userlist`

Selecciona por ID de usuario efectivo (EUID) o por nombre: los procesos cuyo nombre o ID de usuario efectivo figura en `userlist`.

El ID de usuario efectivo describe el usuario cuyos permisos de acceso a archivos usa el proceso (véase `geteuid(2)`). Idéntica a `U` y `--user`.

### `--User userlist`

Selecciona por ID de usuario real (RUID) o por nombre. Idéntica a `-U`.

### `--user userlist`

Selecciona por ID de usuario efectivo (EUID) o por nombre. Idéntica a `-u` y `U`.

## CONTROL DEL FORMATO DE SALIDA

Estas opciones sirven para elegir la información que muestra `ps`. La salida puede variar según la personalidad.

### `-c`

Muestra información distinta del planificador con la opción `-l`.

### `--context`

Muestra el formato de contexto de seguridad (para SELinux).

### `-f`

Listado en formato completo. Esta opción se puede combinar con muchas otras de estilo UNIX para añadir columnas. También hace que se muestren los argumentos de los comandos. Si se usa con `-L`, se añaden las columnas NLWP (número de hilos) y LWP (ID del hilo). Véanse la opción `c`, la palabra clave de formato `args` y la palabra clave de formato `comm`.

### `-F`

Formato completo ampliado. Véase la opción `-f`, implícita en `-F`.

### `--format format`

Formato definido por el usuario. Idéntica a `-o` y `o`.

### `j`

Formato BSD de control de trabajos.

### `-j`

Formato de trabajos.

### `l`

Muestra el formato largo BSD.

### `-l`

Formato largo. La opción `-y` suele ser útil con esta.

### `-M`

Añade una columna con datos de seguridad. Idéntica a `Z` (para SELinux).

### `O format`

Es `o` con columnas precargadas (tiene más de un significado). La opción BSD `O` puede actuar como `-O` (formato de salida definido por el usuario con algunos campos comunes predefinidos) o servir para especificar el orden. Se usan heurísticas para determinar su comportamiento. Para asegurarse de obtener el deseado (ordenación o formato), especifique la opción de otra manera (por ejemplo, con `-O` o `--sort`). Como opción de formato, es idéntica a `-O` con la personalidad BSD.

### `-O format`

Como `-o`, pero con algunas columnas predeterminadas ya cargadas. Idéntica a `-o pid,format,state,tname,time,command` o a `-o pid,format,tname,time,cmd`, véase `-o` más abajo.

### `o format`

Especifica un formato definido por el usuario. Idéntica a `-o` y `--format`.

### `-o format`

Formato definido por el usuario. `format` es un solo argumento, una lista separada por espacios o por comas, que permite especificar columnas de salida individuales. Las palabras clave reconocidas se describen más abajo, en la sección «Especificadores de formato estándar».

- Las cabeceras se pueden cambiar de nombre como se quiera (`ps -o pid,ruser=RealUser -o comm=Command`).
- Si todas las cabeceras están vacías (`ps -o pid= -o comm=`), no se muestra la línea de cabecera.
- El ancho de la columna aumenta lo necesario para las cabeceras anchas. Se puede aprovechar para ensanchar columnas como WCHAN (`ps -o pid,wchan=WIDE-WCHAN-COLUMN -o comm`).
- También se puede controlar el ancho explícitamente (`ps opid,wchan:42,cmd`).
- El comportamiento de `ps -o pid=X,comm=Y` varía según la personalidad: la salida puede ser una columna llamada `X,comm=Y` o dos columnas llamadas `X` e `Y`. En caso de duda, use varias opciones `-o`.
- Use la variable de entorno `PS_FORMAT` para especificar un formato predeterminado. `DefSysV` y `DefBSD` son macros que sirven para elegir las columnas predeterminadas de UNIX o de BSD.

### `-P`

Añade una columna que muestra `psr`.

### `s`

Muestra el formato de señales.

### `u`

Muestra el formato orientado al usuario.

### `v`

Muestra el formato de memoria virtual.

### `X`

Formato de registros.

### `-y`

No muestra los indicadores (*flags*); muestra `rss` en lugar de `addr`. Esta opción solo se puede usar con `-l`.

### `Z`

Añade una columna con datos de seguridad. Idéntica a `-M` (para SELinux).

## MODIFICADORES DE SALIDA

### `c`

Muestra el nombre real del comando. Se obtiene del nombre del archivo ejecutable y no del valor de argv. Por tanto, no se muestran los argumentos del comando ni sus modificaciones. En la práctica, esta opción convierte la palabra clave de formato `args` en `comm`. Es útil con la opción de formato `-f` y con las distintas opciones de formato de estilo BSD, que normalmente muestran todas los argumentos del comando. Véanse la opción `-f`, la palabra clave de formato `args` y la palabra clave de formato `comm`.

### `--cols n`

Establece el ancho de la pantalla.

### `--columns n`

Establece el ancho de la pantalla.

### `--cumulative`

Incluye algunos datos de los procesos hijos muertos (sumados a los del padre).

### `-D format`

Establece en `format` el formato de fecha del campo `lstart`. `strftime(3)` interpreta este formato, que debe tener un máximo de 24 caracteres para no desalinear las columnas.

### `--date-format format`

Idéntica a `-D`.

### `e`

Muestra el entorno después del comando.

### `f`

Jerarquía de procesos en arte ASCII (*forest*).

### `--forest`

Árbol de procesos en arte ASCII.

### `h`

Sin cabecera (o una cabecera por pantalla con la personalidad BSD). La opción `h` es problemática. El `ps` estándar de BSD la usa para mostrar una cabecera en cada página de salida, pero los `ps` antiguos de Linux la usan para desactivar por completo la cabecera. Esta versión sigue el uso de Linux y no muestra la cabecera, salvo que se haya seleccionado la personalidad BSD, en cuyo caso la muestra en cada página de salida. Sea cual sea la personalidad actual, puede usar las opciones largas `--headers` y `--no-headers` para mostrar cabeceras en cada página o desactivarlas por completo, respectivamente.

### `-H`

Muestra la jerarquía de procesos (*forest*).

### `--headers`

Repite las líneas de cabecera, una por página de salida.

### `k spec`

Especifica el orden. La sintaxis es `[+|-]key[,[+|-]key[,...]]`. Elija una clave de varias letras de la sección «Especificadores de formato estándar». El `+` es opcional, porque el sentido predeterminado es el orden numérico o lexicográfico creciente. Idéntica a `--sort`.

Ejemplos:

```bash
ps jaxkuid,-ppid,+pid
ps axk comm o comm,args
ps kstart_time -ef
```

### `--lines n`

Establece la altura de la pantalla.

### `n`

Salida numérica para WCHAN y USER (incluidos todos los tipos de UID y GID).

### `--no-headers`

No muestra ninguna línea de cabecera. `--no-heading` es un alias de esta opción.

### `O order`

Orden (tiene más de un significado). La opción BSD `O` puede actuar como `-O` (formato de salida definido por el usuario con algunos campos comunes predefinidos) o servir para especificar el orden. Se usan heurísticas para determinar su comportamiento. Para asegurarse de obtener el deseado (ordenación o formato), especifique la opción de otra manera (por ejemplo, con `-O` o `--sort`).

Para ordenar, la sintaxis obsoleta de la opción BSD `O` es `O[+|-]k1[,[+|-]k2[,...]]`. Ordena la lista de procesos en varios niveles, según la secuencia de claves cortas de una letra `k1`, `k2`, ... descritas más abajo, en la sección «Claves de ordenación obsoletas». Actualmente el `+` es opcional y solo repite el sentido predeterminado de la clave, pero puede ayudar a distinguir una `O` de ordenación de una `O` de formato. El `-` invierte el sentido solo de la clave a la que precede.

### `--rows n`

Establece la altura de la pantalla.

### `S`

Suma al proceso padre cierta información de sus procesos hijos muertos, como el uso de CPU. Es útil para examinar un sistema en el que un proceso padre crea repetidamente hijos de corta duración para hacer el trabajo.

### `--sort spec`

Especifica el orden. La sintaxis es `[+|-]key[,[+|-]key[,...]]`. Elija una clave de varias letras de la sección «Especificadores de formato estándar». El `+` es opcional, porque el sentido predeterminado es el orden numérico o lexicográfico creciente. Idéntica a `k`. Por ejemplo: `ps jax --sort=uid,-ppid,+pid`

### `--signames`

Muestra las máscaras de señales con nombres de señal abreviados y ensancha la columna. Si el ancho de la columna no permite mostrar todas las señales, termina con un signo más, `+`. Las columnas que solo tienen un guion no contienen señales.

### `w`

Salida ancha. Use esta opción dos veces para un ancho ilimitado.

### `-w`

Salida ancha. Use esta opción dos veces para un ancho ilimitado.

### `--width n`

Establece el ancho de la pantalla.

## VISUALIZACIÓN DE HILOS

### `H`

Muestra los hilos como si fueran procesos.

### `-L`

Muestra los hilos, posiblemente con las columnas LWP y NLWP.

### `m`

Muestra los hilos después de los procesos.

### `-m`

Muestra los hilos después de los procesos.

### `-T`

Muestra los hilos, posiblemente con la columna SPID.

## OTRA INFORMACIÓN

### `--help section`

Muestra un mensaje de ayuda. El argumento `section` puede ser `simple`, `list`, `output`, `threads`, `misc` o `all`. Se puede abreviar con una de estas letras: `s|l|o|t|m|a`.

### `--info`

Muestra información de depuración.

### `L`

Lista todos los especificadores de formato.

### `V`

Muestra la versión de procps-ng.

### `-V`

Muestra la versión de procps-ng.

### `--version`

Muestra la versión de procps-ng.

## NOTAS

Este `ps` funciona leyendo los archivos virtuales de `/proc`. No necesita ser *setuid kmem* ni tener ningún privilegio para ejecutarse. No le dé permisos especiales.

Actualmente, el uso de CPU se expresa como el porcentaje de tiempo que el proceso ha estado en ejecución durante toda su vida. No es lo ideal, y no cumple los estándares que `ps` sí cumple en lo demás. Es poco probable que el uso de CPU sume exactamente 100%.

Los campos SIZE y RSS no cuentan algunas partes de un proceso, como las tablas de páginas, la pila del *kernel*, `struct thread_info` y `struct task_struct`. Suelen ser al menos 20 KiB de memoria siempre residente. SIZE es el tamaño virtual del proceso (código+datos+pila).

Los procesos marcados como `<defunct>` son procesos muertos (los llamados «zombis») que permanecen porque su padre no los ha destruido correctamente. `init(8)` los destruirá si el proceso padre termina.

Si el nombre de usuario es más largo que el ancho de la columna, se trunca. Consulte las opciones de formato `-o` y `-O` para personalizar la longitud.

No se recomiendan opciones de comando como `ps -aux`, porque confunden dos estándares distintos. Según los estándares POSIX y UNIX, ese comando pide mostrar todos los procesos con un TTY (por lo general, los comandos que ejecutan los usuarios) más todos los procesos que pertenecen a un usuario llamado `x`. Si ese usuario no existe, `ps` supone que en realidad quería decir `ps aux`.

## INDICADORES DE PROCESO

La suma de estos valores se muestra en la columna `F`, que proporciona el especificador de salida `flags`:

| Valor | Significado |
| --- | --- |
| `1` | se creó con *fork*, pero no hizo *exec* |
| `4` | usó privilegios de superusuario |

## CÓDIGOS DE ESTADO DE LOS PROCESOS

Estos son los valores que muestran los especificadores de salida `s`, `stat` y `state` (cabecera `STAT` o `S`) para describir el estado de un proceso:

| Código | Significado |
| --- | --- |
| `D` | espera no interrumpible (normalmente E/S) |
| `I` | hilo del *kernel* inactivo |
| `R` | en ejecución o ejecutable (en la cola de ejecución) |
| `S` | espera interrumpible (a que se complete un evento) |
| `T` | detenido por una señal de control de trabajos |
| `t` | detenido por el depurador durante el rastreo |
| `W` | paginando (no válido desde el *kernel* 2.6.xx) |
| `X` | muerto (no debería verse nunca) |
| `Z` | proceso difunto («zombi»): terminó, pero su padre no lo ha recogido |

En los formatos BSD y cuando se usa la palabra clave `stat`, pueden mostrarse caracteres adicionales:

| Carácter | Significado |
| --- | --- |
| `<` | prioridad alta (no es amable con los demás usuarios) |
| `N` | prioridad baja (es amable con los demás usuarios) |
| `L` | tiene páginas bloqueadas en memoria (para tiempo real y E/S personalizada) |
| `s` | es líder de sesión |
| `l` | es multihilo (usa `CLONE_THREAD`, como los *pthreads* de NPTL) |
| `+` | está en el grupo de procesos en primer plano |

## CLAVES DE ORDENACIÓN OBSOLETAS

La opción BSD `O` usa estas claves (cuando sirve para ordenar). La opción GNU `--sort` no las usa, sino los especificadores descritos más abajo, en la sección «Especificadores de formato estándar». Tenga en cuenta que para ordenar se usan los valores internos de `ps`, no los valores «cocinados» de algunos campos del formato de salida (por ejemplo, al ordenar por *tty* se ordena por número de dispositivo, no por el nombre de terminal mostrado). Si quiere ordenar los valores cocinados, envíe la salida de `ps` con una tubería (*pipe*) al comando `sort(1)`.

| Clave | Forma larga | Descripción |
| --- | --- | --- |
| `c` | `cmd` | nombre simple del ejecutable |
| `C` | `pcpu` | uso de CPU |
| `f` | `flags` | indicadores, como en el campo F del formato largo |
| `g` | `pgrp` | ID del grupo de procesos |
| `G` | `tpgid` | ID del grupo de procesos del *tty* de control |
| `j` | `cutime` | tiempo de usuario acumulado |
| `J` | `cstime` | tiempo de sistema acumulado |
| `k` | `utime` | tiempo de usuario |
| `m` | `min_flt` | número de fallos de página menores |
| `M` | `maj_flt` | número de fallos de página mayores |
| `n` | `cmin_flt` | fallos de página menores acumulados |
| `N` | `cmaj_flt` | fallos de página mayores acumulados |
| `o` | `session` | ID de sesión |
| `p` | `pid` | ID del proceso |
| `P` | `ppid` | ID del proceso padre |
| `r` | `rss` | tamaño del conjunto residente |
| `R` | `resident` | páginas residentes |
| `s` | `size` | tamaño de la memoria en kilobytes |
| `S` | `share` | cantidad de páginas compartidas |
| `t` | `tty` | número de dispositivo del *tty* de control |
| `T` | `start_time` | hora en que se inició el proceso |
| `U` | `uid` | número de ID de usuario |
| `u` | `user` | nombre de usuario |
| `v` | `vsize` | tamaño total de la memoria virtual en KiB |
| `y` | `priority` | prioridad de planificación del *kernel* |

## DESCRIPTORES DE FORMATO DE AIX

Este `ps` admite descriptores de formato de AIX, que funcionan de manera parecida a los códigos de formato de `printf(1)` y `printf(3)`. Por ejemplo, la salida predeterminada normal se puede obtener así: `ps -eo "%p %y %x %c"`. Los códigos normales se describen en la sección siguiente.

| Código | Código normal | Cabecera |
| --- | --- | --- |
| `%C` | `pcpu` | `%CPU` |
| `%G` | `group` | `GROUP` |
| `%P` | `ppid` | `PPID` |
| `%U` | `user` | `USER` |
| `%a` | `args` | `COMMAND` |
| `%c` | `comm` | `COMMAND` |
| `%g` | `rgroup` | `RGROUP` |
| `%n` | `nice` | `NI` |
| `%p` | `pid` | `PID` |
| `%r` | `pgid` | `PGID` |
| `%t` | `etime` | `ELAPSED` |
| `%u` | `ruser` | `RUSER` |
| `%x` | `time` | `TIME` |
| `%y` | `tty` | `TTY` |
| `%z` | `vsz` | `VSZ` |

## ESPECIFICADORES DE FORMATO ESTÁNDAR

Estas son las palabras clave que sirven para controlar el formato de salida (por ejemplo, con la opción `-o`) o para ordenar los procesos seleccionados con la opción `--sort` de estilo GNU.

Por ejemplo: `ps -eo pid,user,args --sort user`

Esta versión de `ps` intenta reconocer la mayoría de las palabras clave usadas en otras implementaciones de `ps`.

Los siguientes especificadores de formato pueden contener espacios: `args`, `cmd`, `comm`, `command`, `fname`, `ucmd`, `ucomm`, `lstart`, `bsdstart`, `start`.

Es posible que algunas palabras clave no se puedan usar para ordenar.

| Código | Cabecera | Descripción |
| --- | --- | --- |
| `%cpu` | `%CPU` | uso de CPU del proceso en formato `##.#`. Actualmente es el tiempo de CPU usado dividido por el tiempo que el proceso lleva en ejecución (relación cputime/realtime), expresado como porcentaje. No sumará 100% salvo que tenga suerte. (alias `pcpu`). |
| `%mem` | `%MEM` | relación entre el tamaño del conjunto residente del proceso y la memoria física de la máquina, expresada como porcentaje. (alias `pmem`). |
| `ag_id` | `AGID` | identificador de *autogroup* asociado a un proceso; funciona junto con el planificador CFS para mejorar el rendimiento interactivo del escritorio. |
| `ag_nice` | `AGNI` | valor *nice* del *autogroup*, que afecta a la planificación de todos los procesos de ese grupo. |
| `args` | `COMMAND` | comando con todos sus argumentos como una cadena. Puede mostrar modificaciones de los argumentos. La salida de esta columna puede contener espacios. Un proceso marcado como `<defunct>` está parcialmente muerto, a la espera de que su padre lo destruya por completo. A veces los argumentos del proceso no están disponibles; entonces, `ps` muestra el nombre del ejecutable entre corchetes. (alias `cmd`, `command`). Véanse también la palabra clave de formato `comm`, la opción `-f` y la opción `c`. Véase la nota 1. |
| `blocked` | `BLOCKED` | máscara de las señales bloqueadas, véase `signal(7)`. Según el ancho del campo, se muestra una máscara de 32 o 64 bits en formato hexadecimal, salvo que se use la opción `--signames`. (alias `sig_block`, `sigmask`). |
| `bsdstart` | `START` | hora en que se inició el comando. Si el proceso se inició hace menos de 24 horas, el formato es ` HH:MM`; si no, es ` Mmm:SS` (donde Mmm son las tres letras del mes). Véanse también `lstart`, `start`, `start_time` y `stime`. |
| `bsdtime` | `TIME` | tiempo de CPU acumulado, de usuario + sistema. El formato suele ser `MMM:SS`, pero puede desplazarse a la derecha si el proceso ha usado más de 999 minutos de CPU. |
| `c` | `C` | uso del procesador. Actualmente es el valor entero del porcentaje de uso durante la vida del proceso. (véase `%cpu`). |
| `caught` | `CAUGHT` | máscara de las señales capturadas, véase `signal(7)`. Según el ancho del campo, se muestra una máscara de 32 o 64 bits en formato hexadecimal, salvo que se use la opción `--signames`. (alias `sig_catch`, `sigcatch`). |
| `cgname` | `CGNAME` | muestra el nombre de los grupos de control a los que pertenece el proceso. |
| `cgroup` | `CGROUP` | muestra los grupos de control a los que pertenece el proceso. |
| `cgroupns` | `CGROUPNS` | número de inodo único que describe el *namespace* al que pertenece el proceso. Véase `namespaces(7)`. |
| `class` | `CLS` | clase de planificación del proceso. (alias `policy`, `cls`). Véanse los valores posibles en la nota 2. |
| `cls` | `CLS` | clase de planificación del proceso. (alias `policy`, `cls`). Véanse los valores posibles en la nota 2. |
| `cmd` | `CMD` | véase `args`. (alias `args`, `command`). |
| `comm` | `COMMAND` | nombre del comando (solo el nombre del ejecutable). La salida de esta columna puede contener espacios. (alias `ucmd`, `ucomm`). Véanse también la palabra clave de formato `args`, la opción `-f` y la opción `c`. Véase la nota 1. |
| `command` | `COMMAND` | véase `args`. (alias `args`, `command`). |
| `cp` | `CP` | uso de CPU en tanto por mil (décimas de porcentaje). (véase `%cpu`). |
| `cputime` | `TIME` | tiempo de CPU acumulado, en formato `[DD-]hh:mm:ss`. (alias `time`). |
| `cputimes` | `TIME` | tiempo de CPU acumulado en segundos (alias `times`). |
| `cuc` | `%CUC` | uso de CPU de un proceso, incluidos los hijos muertos, en formato ampliado `##.###`. (véanse también `%cpu`, `c`, `cp`, `cuu`, `pcpu`). |
| `cuu` | `%CUU` | uso de CPU de un proceso en formato ampliado `##.###`. (véanse también `%cpu`, `c`, `cp`, `cuc`, `pcpu`). |
| `drs` | `DRS` | tamaño del conjunto residente de datos: la cantidad de memoria privada reservada por un proceso. También se conoce como DATA. Es posible que esa memoria no esté aún asignada a `rss`, pero siempre se incluye en la cantidad de `vsz`. |
| `egid` | `EGID` | número de ID de grupo efectivo del proceso, como entero decimal. (alias `gid`). |
| `egroup` | `EGROUP` | ID de grupo efectivo del proceso. Es el ID de grupo textual, si se puede obtener y el ancho del campo lo permite; si no, una representación decimal. (alias `group`). |
| `eip` | `EIP` | puntero de instrucción. Desde el *kernel* 4.9.xx aparece a cero, salvo que la tarea esté terminando o generando un *core dump*. |
| `esp` | `ESP` | puntero de pila. Desde el *kernel* 4.9.xx aparece a cero, salvo que la tarea esté terminando o generando un *core dump*. |
| `etime` | `ELAPSED` | tiempo transcurrido desde que se inició el proceso, con la forma `[[DD-]hh:]mm:ss`. |
| `etimes` | `ELAPSED` | tiempo transcurrido desde que se inició el proceso, en segundos. |
| `euid` | `EUID` | ID de usuario efectivo (alias `uid`). |
| `euser` | `EUSER` | nombre de usuario efectivo. Es el ID de usuario textual, si se puede obtener y el ancho del campo lo permite; si no, una representación decimal. Se puede usar la opción `n` para forzar la representación decimal. (alias `uname`, `user`). |
| `exe` | `EXE` | ruta del ejecutable. Es útil si la ruta no se puede mostrar con las opciones de formato `cmd`, `comm` o `args`. |
| `f` | `F` | indicadores asociados al proceso, véase la sección «Indicadores de proceso». (alias `flag`, `flags`). |
| `fgid` | `FGID` | ID de grupo de acceso al sistema de archivos. (alias `fsgid`). |
| `fgroup` | `FGROUP` | ID de grupo de acceso al sistema de archivos. Es el ID de grupo textual, si se puede obtener y el ancho del campo lo permite; si no, una representación decimal. (alias `fsgroup`). |
| `flag` | `F` | véase `f`. (alias `f`, `flags`). |
| `flags` | `F` | véase `f`. (alias `f`, `flag`). |
| `fname` | `COMMAND` | primeros 8 bytes del nombre base del archivo ejecutable del proceso. La salida de esta columna puede contener espacios. |
| `fuid` | `FUID` | ID de usuario de acceso al sistema de archivos. (alias `fsuid`). |
| `fuser` | `FUSER` | ID de usuario de acceso al sistema de archivos. Es el ID de usuario textual, si se puede obtener y el ancho del campo lo permite; si no, una representación decimal. |
| `gid` | `GID` | véase `egid`. (alias `egid`). |
| `group` | `GROUP` | véase `egroup`. (alias `egroup`). |
| `ignored` | `IGNORED` | máscara de las señales ignoradas, véase `signal(7)`. Según el ancho del campo, se muestra una máscara de 32 o 64 bits en formato hexadecimal, salvo que se use la opción `--signames`. (alias `sig_ignore`, `sigignore`). |
| `ipcns` | `IPCNS` | número de inodo único que describe el *namespace* al que pertenece el proceso. Véase `namespaces(7)`. |
| `label` | `LABEL` | etiqueta de seguridad, usada sobre todo para los datos de contexto de SELinux. Es para el control de acceso obligatorio (*Mandatory Access Control*, «MAC») de los sistemas de alta seguridad. |
| `lstart` | `STARTED` | hora en que se inició el comando. Tiene la forma `DDD mmm HH:MM:SS YYY`, salvo que se cambie con la opción `-D`. |
| `lsession` | `SESSION` | muestra el identificador de sesión de inicio de un proceso, si se ha incluido soporte para systemd. |
| `luid` | `LUID` | muestra el ID de inicio de sesión asociado a un proceso. |
| `lwp` | `LWP` | ID del proceso ligero (hilo) de la entidad planificable (alias `spid`, `tid`). Véase `tid` para más información. |
| `lxc` | `LXC` | nombre del contenedor lxc en el que se ejecuta una tarea. Si el proceso no se ejecuta en un contenedor, se muestra un guion (`-`). |
| `machine` | `MACHINE` | muestra el nombre de la máquina de los procesos asignados a una VM o un contenedor, si se ha incluido soporte para systemd. |
| `maj_flt` | `MAJFLT` | número de fallos de página mayores que se han producido en este proceso. |
| `min_flt` | `MINFLT` | número de fallos de página menores que se han producido en este proceso. |
| `mntns` | `MNTNS` | número de inodo único que describe el *namespace* al que pertenece el proceso. Véase `namespaces(7)`. |
| `netns` | `NETNS` | número de inodo único que describe el *namespace* al que pertenece el proceso. Véase `namespaces(7)`. |
| `ni` | `NI` | valor *nice*. Va de 19 (el más amable) a -20 (nada amable con los demás), véase `nice(1)`. (alias `nice`). |
| `nice` | `NI` | véase `ni`. (alias `ni`). |
| `nlwp` | `NLWP` | número de lwps (hilos) del proceso. (alias `thcount`). |
| `numa` | `NUMA` | nodo asociado al procesador usado más recientemente. -1 significa que la información de NUMA no está disponible. |
| `nwchan` | `WCHAN` | dirección de la función del *kernel* en la que el proceso está en espera (use `wchan` si quiere el nombre de la función). |
| `oom` | `OOM` | puntuación *Out of Memory* (falta de memoria). El valor, de 0 a +1000, sirve para seleccionar las tareas que se matan cuando se agota la memoria. |
| `oomadj` | `OOMADJ` | factor de ajuste de *Out of Memory*. El valor se suma a la puntuación actual, que después se usa para determinar qué tarea se mata cuando se agota la memoria. |
| `ouid` | `OWNER` | muestra el identificador de usuario Unix del propietario de la sesión de un proceso, si se ha incluido soporte para systemd. |
| `pcpu` | `%CPU` | véase `%cpu`. (alias `%cpu`). |
| `pending` | `PENDING` | máscara de las señales pendientes. Véase `signal(7)`. Las señales pendientes del proceso son distintas de las pendientes de cada hilo. Use la opción `m` o la opción `-m` para ver ambas. Según el ancho del campo, se muestra una máscara de 32 o 64 bits en formato hexadecimal, salvo que se use la opción `--signames`. (alias `sig`). |
| `pgid` | `PGID` | ID del grupo de procesos o, lo que es equivalente, ID del proceso líder del grupo. (alias `pgrp`). |
| `pgrp` | `PGRP` | véase `pgid`. (alias `pgid`). |
| `pid` | `PID` | número que representa el ID del proceso (alias `tgid`). |
| `pidns` | `PIDNS` | número de inodo único que describe el *namespace* al que pertenece el proceso. Véase `namespaces(7)`. |
| `pmem` | `%MEM` | véase `%mem`. (alias `%mem`). |
| `policy` | `POL` | clase de planificación del proceso. (alias `class`, `cls`). Véanse los valores posibles en la nota 2. |
| `ppid` | `PPID` | ID del proceso padre. |
| `pri` | `PRI` | prioridad del proceso. Un número más alto significa mayor prioridad. |
| `psr` | `PSR` | último procesador en el que se ejecutó el proceso. |
| `pss` | `PSS` | tamaño proporcional: la memoria física no intercambiada (*non-swapped*), con la memoria compartida repartida proporcionalmente entre todas las tareas que la tienen asignada. |
| `rbytes` | `RBYTES` | número de bytes que este proceso hizo que se leyeran realmente de la capa de almacenamiento. |
| `rchars` | `RCHARS` | número de bytes que esta tarea ha hecho que se lean del almacenamiento. |
| `rgid` | `RGID` | ID de grupo real. |
| `rgroup` | `RGROUP` | nombre de grupo real. Es el ID de grupo textual, si se puede obtener y el ancho del campo lo permite; si no, una representación decimal. |
| `rops` | `ROPS` | número de operaciones de E/S de lectura, es decir, llamadas al sistema como `read(2)` y `pread(2)`. |
| `rss` | `RSS` | tamaño del conjunto residente: la memoria física no intercambiada que ha usado una tarea (en kilobytes). (alias `rssize`, `rsz`). |
| `rssize` | `RSS` | véase `rss`. (alias `rss`, `rsz`). |
| `rsz` | `RSZ` | véase `rss`. (alias `rss`, `rssize`). |
| `rtprio` | `RTPRIO` | prioridad de tiempo real. |
| `ruid` | `RUID` | ID de usuario real. |
| `ruser` | `RUSER` | ID de usuario real. Es el ID de usuario textual, si se puede obtener y el ancho del campo lo permite; si no, una representación decimal. |
| `s` | `S` | estado mínimo (un carácter). Véanse los distintos valores en la sección «Códigos de estado de los procesos». Véase también `stat` si quiere información adicional. (alias `state`). |
| `sched` | `SCH` | política de planificación del proceso. Las políticas `SCHED_OTHER` (`SCHED_NORMAL`), `SCHED_FIFO`, `SCHED_RR`, `SCHED_BATCH`, `SCHED_ISO`, `SCHED_IDLE` y `SCHED_DEADLINE` se muestran como 0, 1, 2, 3, 4, 5 y 6, respectivamente. |
| `seat` | `SEAT` | muestra el identificador asociado a todos los dispositivos de *hardware* asignados a un puesto de trabajo concreto, si se ha incluido soporte para systemd. |
| `sess` | `SESS` | ID de sesión o, lo que es equivalente, ID del proceso líder de la sesión. (alias `session`, `sid`). |
| `sgi_p` | `P` | procesador en el que se está ejecutando el proceso. Muestra `*` si el proceso no está en ejecución ni es ejecutable. |
| `sgid` | `SGID` | ID de grupo guardado. (alias `svgid`). |
| `sgroup` | `SGROUP` | nombre de grupo guardado. Es el ID de grupo textual, si se puede obtener y el ancho del campo lo permite; si no, una representación decimal. |
| `sid` | `SID` | véase `sess`. (alias `sess`, `session`). |
| `sig` | `PENDING` | véase `pending`. (alias `pending`, `sig_pend`). |
| `sigcatch` | `CAUGHT` | véase `caught`. (alias `caught`, `sig_catch`). |
| `sigignore` | `IGNORED` | véase `ignored`. (alias `ignored`, `sig_ignore`). |
| `sigmask` | `BLOCKED` | véase `blocked`. (alias `blocked`, `sig_block`). |
| `size` | `SIZE` | cantidad aproximada de espacio de *swap* que haría falta si el proceso modificara todas las páginas en las que puede escribir y después se intercambiara a disco. ¡Es un número muy aproximado! |
| `slice` | `SLICE` | muestra la unidad *slice* a la que pertenece un proceso, si se ha incluido soporte para systemd. |
| `spid` | `SPID` | véase `lwp`. (alias `lwp`, `tid`). |
| `stackp` | `STACKP` | dirección de la parte inferior (inicio) de la pila del proceso. |
| `start` | `STARTED` | hora en que se inició el comando. Si el proceso se inició hace menos de 24 horas, el formato es `HH:MM:SS`; si no, es `  Mmm dd` (donde Mmm es el nombre del mes en tres letras). Véanse también `bsdstart`, `start`, `start_time` y `stime`. |
| `start_time` | `START` | hora o fecha de inicio del proceso. Solo se muestra el año si el proceso no se inició el mismo año en que se invocó `ps`, `MmmDD` si no se inició el mismo día, o `HH:MM` en los demás casos. Véanse también `bsdstart`, `start`, `lstart` y `stime`. |
| `stat` | `STAT` | estado del proceso en varios caracteres. Véase el significado de los distintos valores en la sección «Códigos de estado de los procesos». Véanse también `s` y `state` si solo quiere mostrar el primer carácter. |
| `state` | `S` | véase `s`. (alias `s`). |
| `stime` | `STIME` | véase `start_time`. (alias `start_time`). |
| `suid` | `SUID` | ID de usuario guardado. (alias `svuid`). |
| `supgid` | `SUPGID` | ID de los grupos suplementarios, si los hay. Véase `getgroups(2)`. |
| `supgrp` | `SUPGRP` | nombres de los grupos suplementarios, si los hay. Véase `getgroups(2)`. |
| `suser` | `SUSER` | nombre de usuario guardado. Es el ID de usuario textual, si se puede obtener y el ancho del campo lo permite; si no, una representación decimal. (alias `svuser`). |
| `svgid` | `SVGID` | véase `sgid`. (alias `sgid`). |
| `svuid` | `SVUID` | véase `suid`. (alias `suid`). |
| `sz` | `SZ` | tamaño en páginas físicas de la imagen *core* del proceso. Incluye el espacio de texto, datos y pila. Actualmente se excluyen las asignaciones de dispositivos; esto puede cambiar. Véanse `vsz` y `rss`. |
| `tgid` | `TGID` | número que representa el grupo de hilos al que pertenece una tarea (alias `pid`). Es el ID del proceso líder del grupo de hilos. |
| `thcount` | `THCNT` | véase `nlwp`. (alias `nlwp`). Número de hilos del *kernel* que pertenecen al proceso. |
| `tid` | `TID` | número único que representa una entidad planificable (alias `spid`, `tid`). Este valor también puede aparecer como: ID de proceso (`pid`); ID de grupo de procesos (`pgrp`); ID de sesión, para el líder de sesión (`sid`); ID de grupo de hilos, para el líder del grupo de hilos (`tgid`); e ID de grupo de procesos del *tty*, para el líder del grupo de procesos (`tpgid`). |
| `time` | `TIME` | tiempo de CPU acumulado, en formato `[DD-]HH:MM:SS`. (alias `cputime`). |
| `timens` | `TIMENS` | número de inodo único que describe el *namespace* al que pertenece el proceso. Véase `namespaces(7)`. |
| `times` | `TIME` | tiempo de CPU acumulado en segundos (alias `cputimes`). |
| `tname` | `TTY` | *tty* (terminal) de control. (alias `tt`, `tty`). |
| `tpgid` | `TPGID` | ID del grupo de procesos en primer plano del *tty* (terminal) al que está conectado el proceso, o -1 si no está conectado a un *tty*. |
| `trs` | `TRS` | tamaño del conjunto residente de texto: la cantidad de memoria física dedicada al código ejecutable. |
| `tt` | `TT` | *tty* (terminal) de control. (alias `tname`, `tty`). |
| `tty` | `TT` | *tty* (terminal) de control. (alias `tname`, `tt`). |
| `ucmd` | `CMD` | véase `comm`. (alias `comm`, `ucomm`). |
| `ucomm` | `COMMAND` | véase `comm`. (alias `comm`, `ucmd`). |
| `uid` | `UID` | véase `euid`. (alias `euid`). |
| `uname` | `USER` | véase `euser`. (alias `euser`, `user`). |
| `unit` | `UNIT` | muestra la unidad a la que pertenece un proceso, si se ha incluido soporte para systemd. |
| `user` | `USER` | véase `euser`. (alias `euser`, `uname`). |
| `userns` | `USERNS` | número de inodo único que describe el *namespace* al que pertenece el proceso. Véase `namespaces(7)`. |
| `uss` | `USS` | tamaño único: la memoria física no intercambiada que no se comparte con ninguna otra tarea. |
| `utsns` | `UTSNS` | número de inodo único que describe el *namespace* al que pertenece el proceso. Véase `namespaces(7)`. |
| `uunit` | `UUNIT` | muestra la unidad de usuario a la que pertenece un proceso, si se ha incluido soporte para systemd. |
| `vsize` | `VSZ` | véase `vsz`. (alias `vsz`). |
| `vsz` | `VSZ` | tamaño de la memoria virtual del proceso en KiB (unidades de 1024 bytes). Actualmente se excluyen las asignaciones de dispositivos; esto puede cambiar. (alias `vsize`). |
| `wbytes` | `WBYTES` | número de bytes que este proceso hizo que se enviaran a la capa de almacenamiento. |
| `wcbytes` | `WCBYTES` | número de bytes de escritura cancelados. |
| `wchan` | `WCHAN` | nombre de la función del *kernel* en la que el proceso está en espera. |
| `wchars` | `WCHARS` | número de bytes que esta tarea ha hecho, o hará, que se escriban en disco. |
| `wops` | `WOPS` | número de operaciones de E/S de escritura, es decir, llamadas al sistema como `write(2)` y `pwrite(2)`. |

**Nota 1 (`args` y `comm`).** Si se especifica en último lugar, esta columna se extiende hasta el borde de la pantalla. Si `ps` no puede determinar el ancho de la pantalla, como cuando la salida se redirige a un archivo o se envía a otro comando, el ancho de salida no está definido (puede ser 80, ilimitado, determinado por la variable `TERM`, etc.). En ese caso se puede usar la variable de entorno `COLUMNS` o la opción `--cols` para determinar el ancho exacto. También se puede usar la opción `w` o `-w` para ajustarlo.

**Nota 2 (`class`, `cls` y `policy`).** Los valores posibles del campo son:

| Valor | Clase de planificación |
| --- | --- |
| `-` | no notificada |
| `TS` | `SCHED_OTHER` |
| `FF` | `SCHED_FIFO` |
| `RR` | `SCHED_RR` |
| `B` | `SCHED_BATCH` |
| `ISO` | `SCHED_ISO` |
| `IDL` | `SCHED_IDLE` |
| `DLN` | `SCHED_DEADLINE` |
| `?` | valor desconocido |

## VARIABLES DE ENTORNO

Las siguientes variables de entorno pueden afectar a `ps`:

| Variable | Significado |
| --- | --- |
| `COLUMNS` | Sustituye el ancho de pantalla predeterminado. |
| `LINES` | Sustituye la altura de pantalla predeterminada. |
| `PS_PERSONALITY` | Uno de los valores `posix`, `old`, `linux`, `bsd`, `sun`, `digital`... (véase la sección «Personalidad», más abajo). |
| `CMD_ENV` | Uno de los valores `posix`, `old`, `linux`, `bsd`, `sun`, `digital`... (véase la sección «Personalidad», más abajo). |
| `I_WANT_A_BROKEN_PS` | Fuerza la interpretación obsoleta de la línea de comandos. |
| `LC_TIME` | Formato de fecha. |
| `LIBPROC_HIDE_KERNEL` | Con cualquier valor, oculta los hilos del *kernel* que normalmente se muestran con la opción `-e`. Equivale a seleccionar `--ppid 2 -p 2 --deselect`. También funciona en modo BSD. |
| `PS_COLORS` | No se admite actualmente. |
| `PS_FORMAT` | Sustituye el formato de salida predeterminado. Puede ser una cadena de formato como las que se usan con la opción `-o`. Los valores `DefSysV` y `DefBSD` son especialmente útiles. |
| `POSIXLY_CORRECT` | No busca excusas para ignorar las malas «características». |
| `POSIX2` | Con el valor `on`, actúa como `POSIXLY_CORRECT`. |
| `UNIX95` | No busca excusas para ignorar las malas «características». |
| `_XPG` | Cancela el comportamiento no estándar de `CMD_ENV=irix`. |

En general, es mala idea definir estas variables. La única excepción es `CMD_ENV` o `PS_PERSONALITY`, que se podría establecer en Linux en sistemas normales. Sin ese ajuste, `ps` sigue las partes inútiles y malas del estándar Unix98.

## PERSONALIDAD

| Valor | Comportamiento |
| --- | --- |
| `390` | como el `ps` de OS/390 OpenEdition |
| `aix` | como el `ps` de AIX |
| `bsd` | como el `ps` de FreeBSD (nada estándar) |
| `compaq` | como el `ps` de Digital Unix |
| `debian` | como el antiguo `ps` de Debian |
| `digital` | como el `ps` de Tru64 (antes Digital Unix, antes OSF/1) |
| `gnu` | como el antiguo `ps` de Debian |
| `hp` | como el `ps` de HP-UX |
| `hpux` | como el `ps` de HP-UX |
| `irix` | como el `ps` de Irix |
| `linux` | ***recomendado*** |
| `old` | como el `ps` original de Linux (nada estándar) |
| `os390` | como el `ps` de OS/390 Open Edition |
| `posix` | estándar |
| `s390` | como el `ps` de OS/390 Open Edition |
| `sco` | como el `ps` de SCO |
| `sgi` | como el `ps` de Irix |
| `solaris2` | como el `ps` de Solaris 2+ (SunOS 5) |
| `sunos4` | como el `ps` de SunOS 4 (Solaris 1) (nada estándar) |
| `svr4` | estándar |
| `sysv` | estándar |
| `tru64` | como el `ps` de Tru64 (antes Digital Unix, antes OSF/1) |
| `unix` | estándar |
| `unix95` | estándar |
| `unix98` | estándar |

## ERRORES

Los campos `bsdstart` y `start` solo muestran el nombre abreviado del mes en inglés. Los campos `lstart` y `stime` lo muestran en la configuración regional (*locale*) establecida, pero pueden superar el ancho de la columna, porque los nombres abreviados de meses y días tienen distinta longitud según el idioma.

## VÉASE TAMBIÉN

`pgrep(1)`, `pstree(1)`, `top(1)`, `strftime(3)`, `proc(5)`

## ESTÁNDARES

Este `ps` cumple con:

1. Version 2 of the Single Unix Specification
2. The Open Group Technical Standard Base Specifications, Issue 6
3. IEEE Std 1003.1, 2004 Edition
4. X/Open System Interfaces Extension [UP XSI]
5. ISO/IEC 9945:2003

## AUTOR

Branko Lankester escribió originalmente `ps`. Michael K. Johnson lo reescribió en gran parte para usar el sistema de archivos *proc*, y cambió algunas cosas en el proceso. Michael Shields añadió la función de lista de PID. Charles Blake añadió la ordenación en varios niveles, la biblioteca de estilo *dirent*, la base de datos con *mmap* que convierte nombres de dispositivo en números, la búsqueda binaria aproximada directamente en `System.map`, y muchas limpiezas del código y la documentación. David Mossberger-Tang escribió el soporte genérico de BFD para psupdate. Albert Cahalan reescribió `ps` para dar soporte completo a Unix98 y BSD, junto con algunos apaños feos para sintaxis obsoletas y ajenas.

Envíe los informes de error a procps@freelists.org. No es necesario ni recomendable suscribirse.

---

[← passwd(1)](passwd-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [scp(1) →](scp-1.md)
