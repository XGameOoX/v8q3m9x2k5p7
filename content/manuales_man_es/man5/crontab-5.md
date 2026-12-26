---
title: "crontab(5)"
description: "Tablas que controlan cron"
pagina: "crontab(5)"
seccion: 5
paquete: "cron"
version: "3.0pl1-184ubuntu2"
traducido: "2026-12-25"
estado: "al día"
language: es
type: reference
tags:
  - linux
  - manual
  - man
  - man5
  - crontab
---

# CRONTAB(5) — crontab

[Sección 5](index.md) | [Índice General](../index.md) | [fstab(5) →](fstab-5.md)

## NOMBRE

`crontab` — Tablas que controlan `cron`

## DESCRIPCIÓN

Un archivo *crontab* contiene instrucciones para el *daemon* `cron(8)` con la forma general «ejecuta este comando a esta hora en esta fecha». Cada usuario tiene su propio *crontab*, y los comandos de un *crontab* se ejecutan como el usuario propietario. Uucp y News suelen tener sus propios *crontabs*, por lo que no hace falta ejecutar explícitamente `su(1)` como parte de un comando de `cron`.

Tenga en cuenta que los comentarios escritos en la misma línea que un comando de `cron` no se interpretan como comentarios, sino que se consideran parte del comando y se pasan a la *shell*. Lo mismo ocurre con los comentarios escritos en la misma línea que la definición de una variable de entorno.

Una línea activa de un *crontab* es una definición de entorno o un comando de `cron`. Una definición de entorno tiene la forma

```text
name = value
```

donde los espacios alrededor del signo igual (`=`) son opcionales, y cualquier espacio posterior en `value` que no esté al principio formará parte del valor asignado a `name`. La cadena `value` puede ir entre comillas (simples o dobles, pero que coincidan) para conservar los espacios iniciales o finales. Para definir una variable vacía **hay que** usar comillas.

En la cadena `value` **no** se sustituyen variables de entorno ni se expande la virgulilla (`~`), así que líneas como

```text
PATH=$HOME/bin:$PATH
PATH=~/bin:/usr/bin
```

no funcionarán como cabría esperar. Tampoco funcionará esto:

```text
A=1
B=2
C=$A $B
```

En el último valor no se sustituyen las variables definidas. Sin embargo, con la mayoría de las *shells* también puede probar, por ejemplo:

```text
P=PATH=/a/b/c:$PATH
33 22 1 2 3 eval $P && some commands
```

El *daemon* `cron(8)` establece automáticamente varias variables de entorno. `SHELL` se establece en `/usr/bin/sh`, y `LOGNAME` y `HOME` se toman de la línea de `/etc/passwd` correspondiente al propietario del *crontab*. `HOME` y `SHELL` pueden sustituirse con definiciones en el *crontab*; `LOGNAME`, no.

(Otra nota: en los sistemas BSD, la variable `LOGNAME` a veces se llama `USER`. En esos sistemas también se establece `USER`).

Además de `LOGNAME`, `HOME` y `SHELL`, `cron(8)` consulta `MAILTO` si tiene algún motivo para enviar correo como resultado de ejecutar comandos de «este» *crontab*. Si `MAILTO` está definida (y no está vacía), el correo se envía al usuario indicado. Si está definida pero vacía (`MAILTO=""`), no se envía ningún correo. En los demás casos, el correo se envía al propietario del *crontab*. Esta opción es útil si, al instalar `cron`, elige `/usr/bin/mail` como programa de correo en lugar de `/usr/lib/sendmail`: `/usr/bin/mail` no gestiona alias, y UUCP normalmente no lee su correo.

El formato de un comando de `cron` es básicamente el estándar V7, con varias extensiones compatibles. Cada línea tiene cinco campos de hora y fecha, seguidos de un comando y de un carácter de nueva línea (`\n`). El *crontab* del sistema (`/etc/crontab`) usa el mismo formato, pero el nombre de usuario con el que se ejecuta el comando se especifica después de los campos de hora y fecha y antes del comando. Los campos pueden separarse con espacios o tabuladores. La longitud máxima permitida para el campo del comando es de 998 caracteres.

`cron(8)` ejecuta los comandos cuando los campos de minuto, hora y mes coinciden con el momento actual, y cuando al menos uno de los dos campos de día (día del mes o día de la semana) también coincide (véase la «Nota» más abajo). `cron(8)` examina las entradas una vez por minuto. Los campos de hora y fecha son:

| Campo | Valores permitidos |
| --- | --- |
| minuto (*minute*) | 0-59 |
| hora (*hour*) | 0-23 |
| día del mes (*day of month*) | 0-31 |
| mes (*month*) | 0-12 (o nombres, véase más abajo) |
| día de la semana (*day of week*) | 0-7 (0 o 7 es domingo, o use nombres) |

Un campo puede ser un asterisco (`*`), que siempre significa «del primero al último».

Se permiten rangos de números. Un rango son dos números separados por un guion, y ambos extremos están incluidos. Por ejemplo, `8-11` en el campo de la hora especifica la ejecución a las 8, 9, 10 y 11.

Se permiten listas. Una lista es un conjunto de números (o rangos) separados por comas. Ejemplos: `1,2,5,9` y `0-4,8-12`.

Se pueden usar valores de paso junto con los rangos. Un rango seguido de `/<number>` especifica saltos de ese número a lo largo del rango. Por ejemplo, `0-23/2` en el campo de la hora ejecuta el comando cada dos horas (la alternativa en el estándar V7 es `0,2,4,6,8,10,12,14,16,18,20,22`). También se permiten pasos después de un asterisco: para decir «cada dos horas», basta con `*/2`.

También se pueden usar nombres en los campos de mes y de día de la semana. Use las tres primeras letras (en inglés) del día o del mes; no importan las mayúsculas y minúsculas. No se permiten rangos ni listas de nombres.

El «sexto» campo (el resto de la línea) especifica el comando que se va a ejecutar. Toda la parte del comando, hasta un carácter de nueva línea o `%`, la ejecuta `/usr/bin/sh` o la *shell* especificada en la variable `SHELL` del archivo. Los signos de porcentaje (`%`) del comando se convierten en caracteres de nueva línea, salvo que se escapen con una barra invertida (`\`), y todos los datos posteriores al primer `%` se envían al comando como entrada estándar.

> [!important] Nota
> El día de ejecución de un comando se puede especificar con dos campos: el día del mes y el día de la semana. Si ambos campos están restringidos (es decir, no son `*`), el comando se ejecuta cuando **cualquiera** de los dos coincide con el momento actual. Por ejemplo, `30 4 1,15 * 5` ejecuta un comando a las 4:30 de los días 1 y 15 de cada mes, y además todos los viernes. Aun así, se puede lograr el resultado deseado añadiendo una comprobación al comando (véase el último ejemplo de «Archivo de cron de ejemplo», más abajo).

En lugar de los cinco primeros campos puede aparecer una de estas ocho cadenas especiales:

| Cadena | Significado |
| --- | --- |
| `@reboot` | Ejecuta una vez, al arrancar. |
| `@yearly` | Ejecuta una vez al año, `0 0 1 1 *`. |
| `@annually` | (igual que `@yearly`) |
| `@monthly` | Ejecuta una vez al mes, `0 0 1 * *`. |
| `@weekly` | Ejecuta una vez a la semana, `0 0 * * 0`. |
| `@daily` | Ejecuta una vez al día, `0 0 * * *`. |
| `@midnight` | (igual que `@daily`) |
| `@hourly` | Ejecuta una vez a la hora, `0 * * * *`. |

Tenga en cuenta que, para `@reboot`, el arranque es el momento en que se inicia el *daemon* `cron(8)`. En concreto, puede ser antes de que se inicien algunos *daemons* del sistema u otros servicios. Esto depende del orden de la secuencia de arranque de la máquina.

## ARCHIVO DE CRON DE EJEMPLO

```bash
# usa /usr/bin/sh para ejecutar los comandos, diga lo que diga /etc/passwd
SHELL=/usr/bin/sh
# envía por correo toda la salida a «paul», sea de quien sea este crontab
MAILTO=paul
#
# ejecuta cinco minutos después de medianoche, todos los días
5 0 * * *       $HOME/bin/daily.job >> $HOME/tmp/out 2>&1
# ejecuta a las 14:15 del día 1 de cada mes; la salida se envía a paul
15 14 1 * *     $HOME/bin/monthly
# ejecuta a las 22:00 de lunes a viernes, para molestar a Joe
0 22 * * 1-5    mail -s "It's 10pm" joe%Joe,%%Where are your kids?%
23 0-23/2 * * * echo "run 23 minutes after midn, 2am, 4am ..., everyday"
5 4 * * sun     echo "run at 5 after 4 every Sunday"
0 */4 1 * mon   echo "run every 4th hour on the 1st and on every Monday"
0 0 */2 * sun   echo "run at midn on every Sunday that's an uneven date"
# Ejecuta el segundo sábado de cada mes
0 4 8-14 * *    test $(date +\%u) -eq 6 && echo "2nd Saturday"
# Lo mismo, también eficiente:
0 4 * * * Sat   d=$(date +e) && test $d -ge 8 -a $d -le 14 && echo "2nd Saturday"
# Ejecuta temprano la mañana siguiente al primer
# jueves de cada mes
57 2 * * 5 case $(date +d) in 0[2-8]) echo "After 1st Thursday"; esac
```

> [!warning] Nota de traducción
> En dos ejemplos del original se pierden caracteres al mostrar la página: donde se lee `date +e` y `date +d`, el código fuente de la página dice `date +\%e` y `date +\%d`. Use esas formas. Además, la línea que contiene `Sat` tiene un `*` de más: con seis campos, `cron` tomaría `Sat` como parte del comando.

Todos los ejemplos anteriores ejecutan programas no interactivos. Si quiere ejecutar un programa que interactúe con el escritorio del usuario, debe asegurarse de que la variable de entorno `DISPLAY` esté bien definida.

```bash
# Ejecuta un programa y muestra una notificación todos los días a las 10:00
0 10 * * *  $HOME/bin/program | DISPLAY=:0 notify-send "Program run" "$(cat)"
```

## ARCHIVO DE CRON DEL SISTEMA DE EJEMPLO

A continuación se muestra el contenido de un archivo *crontab* normal de todo el sistema. A diferencia del *crontab* de un usuario, este archivo tiene el campo del nombre de usuario, como en `/etc/crontab`.

```bash
# /etc/crontab: crontab de todo el sistema
# A diferencia de cualquier otro crontab, no hace falta ejecutar el
# comando `crontab' para instalar la versión nueva al editar este archivo
# y los archivos de /etc/cron.d. Estos archivos también tienen un campo
# de nombre de usuario que los demás crontabs no tienen.

SHELL=/bin/sh
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

# Ejemplo de definición de un trabajo:
# .---------------- minuto (0 - 59)
# |  .------------- hora (0 - 23)
# |  |  .---------- día del mes (1 - 31)
# |  |  |  .------- mes (1 - 12) O jan,feb,mar,apr ...
# |  |  |  |  .---- día de la semana (0 - 6) (domingo=0 o 7) O sun,mon,tue,wed,thu,fri,sat
# |  |  |  |  |
# m h dom mon dow usuario comando
17 * * * *  root  cd / && run-parts --report /etc/cron.hourly
25 6 * * *  root  test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.daily )
47 6 * * 7  root  test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.weekly )
52 6 1 * *  root  test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.monthly )
#
```

Tenga en cuenta que, de forma predeterminada, todas las tareas de todo el sistema se ejecutan entre las 6 y las 7 de la mañana. En los sistemas que no están encendidos en ese periodo, solo se ejecutarán las tareas horarias, salvo que se cambien los valores predeterminados anteriores.

## OTRO EJEMPLO

En este ejemplo se ve que se puede anteponer un 0 a los números para alinear las columnas.

```bash
17  * * * *  root  cd / && run-parts --report /etc/cron.hourly
25 16 * * *  root  test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.daily )
47 06 * * 7  root  test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.weekly )
52 06 1 * *  root  test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.monthly )
```

## VÉASE TAMBIÉN

`cron(8)`, [crontab(1)](../man1/crontab-1.md)

## EXTENSIONES

Al especificar el día de la semana, tanto el día 0 como el 7 se consideran domingo. BSD y AT&T parecen discrepar en esto.

Las listas y los rangos pueden coexistir en el mismo campo. El `cron` de AT&T o BSD rechazaría `1-3,7-9`: SOLO acepta `1-3` o `7,8,9`.

Los rangos pueden incluir pasos, así que `1-9/2` equivale a `1,3,5,7,9`.

Los meses y los días de la semana se pueden especificar por su nombre.

Se pueden establecer variables de entorno en el *crontab*. En BSD o AT&T, el entorno que reciben los procesos hijos es básicamente el de `/etc/rc`.

La salida de los comandos se envía por correo al propietario del *crontab* (BSD no puede hacerlo). También puede enviarse a otra persona (SysV no puede hacerlo), o puede desactivarse la función para que no se envíe ningún correo (SysV tampoco puede hacerlo).

Todos los comandos con `@` que pueden aparecer en lugar de los cinco primeros campos son extensiones.

## LIMITACIONES

El *daemon* `cron` se ejecuta con una zona horaria definida. Actualmente no admite zonas horarias por usuario. Todas las tareas, las del sistema y las de los usuarios, se ejecutan según la zona horaria configurada. Aunque un usuario especifique la variable de entorno `TZ` en su *crontab*, solo afectará a los comandos ejecutados en él, no al momento en que se ejecutan las tareas. Si se quiere una zona horaria concreta para las tareas de *crontab*, se puede comprobar la fecha en el *script* hijo, por ejemplo:

```bash
# m h  dom mon dow   comando

TZ=UTC
0 * * * * [ "$(date +\%R)" = 00:00 ] && run_some_script
```

POSIX especifica que los campos de día del mes y de día de la semana deben coincidir ambos con el momento actual si alguno de ellos es un `*`. Sin embargo, esta implementación solo comprueba si el primer carácter es un `*`. Por eso `0 0 */2 * sun` se ejecuta todos los domingos que caen en fecha impar, mientras que con el estándar POSIX se ejecutaría todos los domingos y todos los días impares.

La sintaxis de *crontab* no permite definir todos los periodos imaginables. Por ejemplo, no es sencillo definir el último día laborable de un mes. Para ejecutar una tarea en un periodo que no se puede definir con la sintaxis de *crontab*, lo mejor es que el propio programa compruebe la fecha y la hora y solo continúe si el periodo coincide con el deseado.

Si el propio programa no puede hacer las comprobaciones, hará falta un *script* envoltorio (*wrapper*). Para analizar fechas son útiles herramientas como `ncal` o `calendar`. Por ejemplo, para ejecutar un programa el último sábado de cada mes, puede usar este código:

```bash
0 4 * * Sat   [ "$(date +\%e)" = "$(LANG=C ncal | sed -n 's/^Sa .* \([0-9]\+\) *$/\1/p')" ] && echo "Last Saturday" && program_to_run
```

## USAR EVAL PARA AGRUPAR AJUSTES DE ENTORNO VARIADOS

El siguiente consejo es cortesía de 積丹尼 Dan Jacobson:

```bash
CONTENT_TYPE="text/plain; charset=UTF-8"
d=eval LANG=zh_TW.UTF-8 w3m -dump
26 22 16 1-12 * $d https://www.ptt.cc/bbs/transgender/index.html
```

No funciona sin `eval`. Si se escribe

```bash
d=LANG=zh_TW.UTF-8 w3m -dump
```

se obtiene

```text
/bin/sh: LANG=zh_TW.UTF-8: command not found
```

## DIAGNÓSTICOS

`cron` requiere que cada entrada de un *crontab* termine con un carácter de nueva línea. Si a la última entrada le falta ese carácter (es decir, termina con EOF), `cron` considera que el *crontab* está (al menos parcialmente) dañado. Se escribe un aviso en *syslog*.

## AUTOR

Paul Vixie <paul@vix.com> es el autor de `cron` y el creador original de esta página de manual. También la han modificado para Debian Steve Greenland, Javier Fernandez-Sanguino, Christian Kastner, Christian Pekeler y Georges Khaznadar.

---

[Sección 5](index.md) | [Índice General](../index.md) | [fstab(5) →](fstab-5.md)
