---
title: "systemctl(1)"
description: "Controla el sistema systemd y el gestor de servicios"
pagina: "systemctl(1)"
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
  - systemctl
---

# SYSTEMCTL(1) — systemctl

[← su(1)](su-1.md) | [Sección 1](index.md) | [Índice General](../index.md)

## NOMBRE

`systemctl` — Controla el sistema systemd y el gestor de servicios

## SINOPSIS

```text
systemctl [OPTIONS...] COMMAND [UNIT...]
```

## DESCRIPCIÓN

`systemctl` sirve para examinar y controlar el estado del sistema «systemd» y del gestor de servicios. Consulte `systemd(1)` para ver una introducción a los conceptos básicos y a la funcionalidad que gestiona esta herramienta.

## COMANDOS

Se admiten los siguientes comandos:

### Comandos de unidades (consulta y modificación)

#### `list-units [PATTERN...]`

Lista las unidades que systemd tiene actualmente en memoria. Incluye las unidades a las que se hace referencia directamente o mediante una dependencia, las que las aplicaciones mantienen fijadas mediante programación y las que estuvieron activas en el pasado y han fallado. De forma predeterminada solo se muestran las unidades activas, las que tienen trabajos (*jobs*) pendientes y las que han fallado; se puede cambiar con la opción `--all`. Si se especifican uno o más `PATTERN`, solo se muestran las unidades que coinciden con alguno de ellos. Las unidades mostradas se filtran además con `--type=` y `--state=`, si se especifican esas opciones.

Tenga en cuenta que este comando no muestra plantillas de unidad, sino solo sus instancias. Las plantillas sin instancias no se pueden ejecutar y, por tanto, nunca aparecen en la salida de este comando. En concreto, `foo@.service` nunca se muestra en esta lista, salvo que tenga una instancia, por ejemplo `foo@bar.service`. Use `list-unit-files` (véase más abajo) para listar los archivos de plantilla instalados.

Genera una salida similar a:

```text
UNIT                         LOAD   ACTIVE SUB     DESCRIPTION
  sys-module-fuse.device       loaded active plugged /sys/module/fuse
  -.mount                      loaded active mounted Root Mount
  boot-efi.mount               loaded active mounted /boot/efi
  systemd-journald.service     loaded active running Journal Service
  systemd-logind.service       loaded active running Login Service
● user@1000.service            loaded failed failed  User Manager for UID 1000
  ...
  systemd-tmpfiles-clean.timer loaded active waiting Daily Cleanup of Temporary Directories

LOAD   = Reflects whether the unit definition was properly loaded.
ACTIVE = The high-level unit activation state, i.e. generalization of SUB.
SUB    = The low-level unit activation state, values depend on unit type.

123 loaded units listed. Pass --all to see loaded but inactive units, too.
To show all installed unit files use 'systemctl list-unit-files'.
```

La cabecera y la última unidad de cada tipo se subrayan si el terminal lo admite. Junto a los servicios enmascarados, no encontrados o que han fallado se muestra un punto de color.

| Columna | Significado |
| --- | --- |
| `LOAD` | Estado de carga: `loaded`, `not-found`, `bad-setting`, `error` o `masked`. Indica si la definición de la unidad se cargó correctamente. |
| `ACTIVE` | Estado general de la unidad: `active`, `reloading`, `inactive`, `failed`, `activating` o `deactivating`. Es el estado de activación de alto nivel, es decir, la generalización de `SUB`. |
| `SUB` | Estado detallado de la unidad, específico de su tipo. Los valores posibles varían según el tipo de unidad. |

La lista de valores posibles de `LOAD`, `ACTIVE` y `SUB` no es constante: las versiones nuevas de systemd pueden añadir o eliminar valores. El comando

```bash
systemctl --state=help
```

muestra el conjunto actual de valores posibles.

Este es el comando predeterminado.

#### `list-automounts [PATTERN...]`

Lista las unidades *automount* que están en memoria, ordenadas por ruta de montaje. Si se especifican uno o más `PATTERN`, solo se muestran las que coinciden con alguno de ellos. Genera una salida similar a:

```text
WHAT        WHERE                    MOUNTED IDLE TIMEOUT UNIT
/dev/sdb1   /mnt/test                no      120s         mnt-test.automount
binfmt_misc /proc/sys/fs/binfmt_misc yes     0            proc-sys-fs-binfmt_misc.automount

2 automounts listed.
```

Véanse también `--show-types`, `--all` y `--state=`.

*Añadido en la versión 252.*

#### `list-paths [PATTERN...]`

Lista las unidades *path* que están en memoria, ordenadas por ruta. Si se especifican uno o más `PATTERN`, solo se muestran las que coinciden con alguno de ellos. Genera una salida similar a:

```text
PATH                           CONDITION         UNIT                               ACTIVATES
/run/systemd/ask-password      DirectoryNotEmpty systemd-ask-password-plymouth.path systemd-ask-password-plymouth.service
/run/systemd/ask-password      DirectoryNotEmpty systemd-ask-password-wall.path     systemd-ask-password-wall.service
/var/cache/cups/org.cups.cupsd PathExists        cups.path                          cups.service

3 paths listed.
```

Véanse también `--show-types`, `--all` y `--state=`.

*Añadido en la versión 254.*

#### `list-sockets [PATTERN...]`

Lista las unidades *socket* que están en memoria, ordenadas por dirección de escucha. Si se especifican uno o más `PATTERN`, solo se muestran las que coinciden con alguno de ellos. Genera una salida similar a:

```text
LISTEN           UNIT                        ACTIVATES
/dev/initctl     systemd-initctl.socket      systemd-initctl.service
...
[::]:22          sshd.socket                 sshd.service
kobject-uevent 1 systemd-udevd-kernel.socket systemd-udevd.service

5 sockets listed.
```

Nota: como las direcciones pueden contener espacios, esta salida no es adecuada para procesarla con programas.

Véanse también `--show-types`, `--all` y `--state=`.

*Añadido en la versión 202.*

#### `list-timers [PATTERN...]`

Lista las unidades *timer* que están en memoria, ordenadas por el momento en que vencen a continuación. Si se especifican uno o más `PATTERN`, solo se muestran las que coinciden con alguno de ellos. Genera una salida similar a:

```text
NEXT                         LEFT          LAST                         PASSED     UNIT                         ACTIVATES
-                            -             Thu 2017-02-23 13:40:29 EST  3 days ago ureadahead-stop.timer        ureadahead-stop.service
Sun 2017-02-26 18:55:42 EST  1min 14s left Thu 2017-02-23 13:54:44 EST  3 days ago systemd-tmpfiles-clean.timer systemd-tmpfiles-clean.service
Sun 2017-02-26 20:37:16 EST  1h 42min left Sun 2017-02-26 11:56:36 EST  6h ago     apt-daily.timer              apt-daily.service
Sun 2017-02-26 20:57:49 EST  2h 3min left  Sun 2017-02-26 11:56:36 EST  6h ago     snapd.refresh.timer          snapd.refresh.service
```

| Columna | Significado |
| --- | --- |
| `NEXT` | la próxima vez que se ejecutará el temporizador |
| `LEFT` | cuánto falta para la próxima ejecución |
| `LAST` | la última vez que se ejecutó |
| `PASSED` | cuánto tiempo ha pasado desde la última ejecución |
| `UNIT` | el nombre del temporizador |
| `ACTIVATES` | el nombre del servicio que activa el temporizador cuando se ejecuta |

Véanse también `--all` y `--state=`.

*Añadido en la versión 209.*

#### `is-active PATTERN...`

Comprueba si alguna de las unidades especificadas está activa (es decir, en ejecución). Devuelve el código de salida 0 si al menos una lo está, y uno distinto de cero en caso contrario. Salvo que se especifique `--quiet`, también muestra el estado actual de la unidad en la salida estándar.

#### `is-failed [PATTERN...]`

Comprueba si alguna de las unidades especificadas está en el estado `failed`. Si no se especifica ninguna, comprueba si hay alguna unidad que haya fallado, lo que corresponde al estado `degraded` que devuelve `is-system-running`. Devuelve el código de salida 0 si al menos una ha fallado, y uno distinto de cero en caso contrario. Salvo que se especifique `--quiet`, también muestra el estado actual de la unidad o del sistema en la salida estándar.

*Añadido en la versión 197.*

#### `status [PATTERN...|PID...]`

Muestra información del estado en tiempo de ejecución de todo el sistema, o de una o más unidades, seguida de los datos de *log* más recientes del *journal*.

- Si no se especifican argumentos posicionales ni un filtro de unidades con `--type=`, `--state=` o `--failed`, muestra el estado de todo el sistema. Si se combina con `--all`, añade a continuación el estado de todas las unidades.
- Si se especifican argumentos posicionales, cada uno se trata como el nombre de una unidad que se va a mostrar, como un patrón *glob* para mostrar las unidades cuyo nombre coincida, o como un PID para mostrar la unidad que contiene ese PID.
- Si se usan `--type=`, `--state=` o `--failed`, las unidades se filtran además por los estados TYPE y ACTIVE.

Esta función está pensada para generar una salida legible para las personas. Si busca una salida que pueda procesar un programa, use `show`. De forma predeterminada solo se muestran 10 líneas de salida, y las líneas se acortan con puntos suspensivos para que quepan en la ventana del terminal. Se puede cambiar con `--lines` y `--full`, véase más arriba. Además, `journalctl --unit=NAME` o `journalctl --user-unit=NAME` usan un filtro similar para los mensajes y pueden resultar más cómodos.

Tenga en cuenta que esta operación solo muestra el estado en tiempo de ejecución, es decir, información sobre la invocación actual de la unidad (si está en ejecución) o la más reciente (si ya no lo está y no se ha liberado de la memoria). La información sobre invocaciones anteriores, de arranques anteriores del sistema o ya liberadas de la memoria se puede obtener con `journalctl --unit=`.

systemd carga las unidades de forma implícita cuando es necesario, así que el simple hecho de ejecutar `status` intenta cargar un archivo. Por tanto, el comando no sirve para determinar si algo ya estaba cargado. Es posible también que las unidades se descarguen rápidamente al terminar la operación, si no hay motivo para mantenerlas en memoria.

**Ejemplo 1. Ejemplo de salida de `systemctl status`**

```text
$ systemctl status bluetooth
● bluetooth.service - Bluetooth service
   Loaded: loaded (/usr/lib/systemd/system/bluetooth.service; enabled; preset: enabled)
   Active: active (running) since Wed 2017-01-04 13:54:04 EST; 1 weeks 0 days ago
     Docs: man:bluetoothd(8)
 Main PID: 930 (bluetoothd)
   Status: "Running"
    Tasks: 1
   Memory: 648.0K
      CPU: 435ms
   CGroup: /system.slice/bluetooth.service
           └─930 /usr/lib/bluetooth/bluetoothd

Jan 12 10:46:45 example.com bluetoothd[8900]: Not enough free handles to register service
Jan 12 10:46:45 example.com bluetoothd[8900]: Current Time Service could not be registered
Jan 12 10:46:45 example.com bluetoothd[8900]: gatt-time-server: Input/output error (5)
```

El punto (`●`) usa colores en los terminales que lo admiten para resumir de un vistazo el estado de la unidad. Además del color, su forma varía según el estado:

| Estado | Símbolo |
| --- | --- |
| `inactive` o `maintenance` | círculo blanco (`○`) |
| `active` | punto verde (`●`) |
| `deactivating` | punto blanco |
| `failed` o `error` | cruz roja (`×`) |
| `reloading` | flecha circular verde en el sentido de las agujas del reloj (`↻`) |

La línea `Loaded:` muestra `loaded` si la unidad se ha cargado en memoria. Otros valores posibles son: `error` si hubo un problema al cargarla, `not-found` si no se encontró ningún archivo para esta unidad, `bad-setting` si no se pudo interpretar un ajuste esencial del archivo de unidad y `masked` si el archivo de unidad se ha enmascarado. Además de la ruta del archivo de unidad, esta línea muestra el estado de habilitación. Las unidades habilitadas se incluyen en la red de dependencias entre unidades y, por tanto, se inician en el arranque o mediante alguna otra forma de activación. Consulte la tabla completa de los estados de habilitación posibles, incluida la definición de `masked`, en la documentación del comando `is-enabled`.

La línea `Active:` muestra el estado de actividad. El valor suele ser `active` o `inactive`. Según el tipo de unidad, «activa» puede significar iniciada, asociada, conectada, etc. La unidad también puede estar cambiando de estado, y entonces indica `activating` o `deactivating`. Se entra en un estado especial, `failed`, cuando el servicio falla de algún modo, por ejemplo por un cierre inesperado, por terminar con un código de error o por agotar el tiempo de espera. En ese caso, la causa se registra en el *log* para consultarla más adelante.

#### `show [PATTERN...|JOB...]`

Muestra las propiedades de una o más unidades, de trabajos o del propio gestor. Si no se especifica ningún argumento, se muestran las del gestor. Si se especifica el nombre de una unidad, se muestran las de la unidad, y si se especifica el ID de un trabajo, las del trabajo. De forma predeterminada se omiten las propiedades vacías. Use `--all` para mostrarlas también. Para seleccionar las propiedades que se muestran, use `--property=`. Este comando está pensado para los casos en que se necesita una salida que pueda procesar un programa. Use `status` si busca una salida con formato legible para las personas.

Muchas de las propiedades que muestra `systemctl show` se corresponden directamente con ajustes de configuración del gestor del sistema y de servicios y de sus archivos de unidad. Tenga en cuenta que, por lo general, son versiones normalizadas y de más bajo nivel de los ajustes originales, y que muestran el estado en tiempo de ejecución además de la configuración. Por ejemplo, las propiedades de las unidades de servicio incluyen el identificador del proceso principal actual del servicio como `MainPID` (que es estado en tiempo de ejecución). Los ajustes de tiempo se muestran siempre como propiedades terminadas en el sufijo `...USec`, aunque la opción de configuración correspondiente termine en `...Sec`, porque el microsegundo es la unidad de tiempo normalizada que usa internamente el gestor.

Para más detalles sobre muchas de estas propiedades, consulte la documentación de la interfaz D-Bus en la que se basan, `org.freedesktop.systemd1(5)`.

#### `cat PATTERN...`

Muestra los archivos de los que proceden una o más unidades: el «fragmento» y los «*drop-ins*» (archivos fuente) de las unidades. Delante de cada archivo hay un comentario con su nombre. Tenga en cuenta que se muestra el contenido de los archivos en disco, que puede no coincidir con lo que el gestor del sistema conoce de esas unidades si se actualizó algún archivo de unidad en disco y no se ejecutó después `daemon-reload`.

*Añadido en la versión 209.*

#### `help PATTERN...|PID...`

Muestra las páginas de manual de una o más unidades, si están disponibles. Si se indica un PID, se muestran las páginas de la unidad a la que pertenece el proceso.

*Añadido en la versión 185.*

#### `list-dependencies [UNIT...]`

Muestra las unidades que las unidades especificadas requieren (*required*) y desean (*wanted*). Lista de forma recursiva las unidades siguiendo las dependencias `Requires=`, `Requisite=`, `Wants=`, `ConsistsOf=`, `BindsTo=` y `Upholds=`. Si no se especifica ninguna unidad, se asume `default.target`.

Las unidades mostradas se filtran además con `--type=` y `--state=`, si se especifican esas opciones. Tenga en cuenta que en ese caso no se puede usar una estructura de árbol, así que se aplica implícitamente `--plain`.

De forma predeterminada, solo se expanden de forma recursiva las unidades *target*. Con `--all` se expanden también todas las demás.

Las opciones `--reverse`, `--after` y `--before` permiten cambiar los tipos de dependencias que se muestran.

Tenga en cuenta que este comando solo lista las unidades que el gestor de servicios tiene cargadas en memoria. En particular, no es adecuado para obtener una lista completa de todas las dependencias inversas de una unidad concreta, porque no incluye las declaradas por unidades que no están cargadas.

*Añadido en la versión 198.*

#### `start PATTERN...`

Inicia (activa) una o más unidades especificadas en la línea de comandos.

Tenga en cuenta que los patrones *glob* se expanden a los nombres de las unidades que están en memoria. Las unidades que no están activas ni en estado de fallo normalmente no están en memoria, y ningún patrón coincide con ellas. Además, en el caso de unidades con instancias, systemd no suele conocer el nombre de la instancia hasta que se inicia. Por eso, usar patrones *glob* con `start` tiene una utilidad limitada. Tampoco se tienen en cuenta los nombres de alias secundarios de las unidades.

La opción `--all` permite operar también sobre unidades inactivas a las que hacen referencia otras unidades cargadas. Tenga en cuenta que no es lo mismo que operar sobre «todas» las unidades posibles, porque, como se describe en el párrafo anterior, esa lista no está bien definida. Aun así, `systemctl start --all GLOB` puede ser útil si todas las unidades que deben coincidir con el patrón dependen de algún *target* que se sabe que está cargado.

#### `stop PATTERN...`

Detiene (desactiva) una o más unidades especificadas en la línea de comandos.

Este comando falla si la unidad no existe o si está prohibido detenerla (véase `RefuseManualStop=` en `systemd.unit(5)`). No falla si falla alguno de los comandos configurados para detener la unidad (`ExecStop=`, etc.), porque el gestor finaliza la unidad por la fuerza de todos modos.

Si otras unidades todavía pueden activar la unidad que se detiene, se muestra un aviso con sus nombres. Se puede usar `--no-warn` para suprimirlo.

#### `reload PATTERN...`

Pide a todas las unidades indicadas en la línea de comandos que recarguen su configuración. Tenga en cuenta que recarga la configuración específica del servicio, no el archivo de configuración de unidad de systemd. Si quiere que systemd recargue el archivo de configuración de una unidad, use el comando `daemon-reload`. En otras palabras, en el caso de Apache, recarga el `httpd.conf` de Apache en el servidor web, no el archivo de unidad de systemd `apache.service`.

Este comando no debe confundirse con el comando `daemon-reload`.

#### `restart PATTERN...`

Detiene y después inicia una o más unidades especificadas en la línea de comandos. Si las unidades aún no están en ejecución, se inician.

Tenga en cuenta que reiniciar una unidad con este comando no necesariamente libera todos sus recursos antes de iniciarla de nuevo. Por ejemplo, el almacén de descriptores de archivo por servicio (véase `FileDescriptorStoreMax=` en `systemd.service(5)`) permanece intacto mientras la unidad tenga un trabajo pendiente, y solo se vacía cuando la unidad está completamente detenida y ya no hay trabajos pendientes. Si se quiere vaciar también ese almacén durante un reinicio, hay que ejecutar explícitamente `systemctl stop` seguido de `systemctl start`.

#### `try-restart PATTERN...`

Detiene y después inicia una o más unidades especificadas en la línea de comandos si están en ejecución. No hace nada si no lo están.

#### `reload-or-restart PATTERN...`

Recarga una o más unidades si lo admiten. Si no, las detiene y después las inicia. Si las unidades aún no están en ejecución, se inician.

#### `try-reload-or-restart PATTERN...`

Recarga una o más unidades si lo admiten. Si no, las detiene y después las inicia. No hace nada si las unidades no están en ejecución.

*Añadido en la versión 229.*

#### `isolate UNIT`

Inicia la unidad especificada en la línea de comandos y sus dependencias, y detiene todas las demás, salvo las que tengan `IgnoreOnIsolate=yes` (véase `systemd.unit(5)`). Si se indica un nombre de unidad sin extensión, se asume la extensión `.target`.

> [!warning]
> Este comando es peligroso, porque detiene de inmediato los procesos que no están habilitados en el *target* nuevo, entre ellos quizá el entorno gráfico o el terminal que está usando.

Tenga en cuenta que esta operación solo se permite en unidades en las que `AllowIsolate=` está habilitado. Consulte `systemd.unit(5)` para más detalles.

#### `kill PATTERN...`

Envía una señal de proceso UNIX a uno o más procesos de la unidad. Use `--kill-whom=` para seleccionar el proceso al que se envía y `--signal=` para seleccionar la señal. Combínelo con `--kill-value=` para poner en cola una señal de tiempo real de POSIX con un valor asociado.

#### `clean PATTERN...`

Elimina la configuración, el estado, la caché, los *logs* o los datos de tiempo de ejecución de las unidades especificadas. Use `--what=` para seleccionar el tipo de recurso que se elimina.

- En las unidades de servicio sirve para eliminar los directorios configurados con `ConfigurationDirectory=`, `StateDirectory=`, `CacheDirectory=`, `LogsDirectory=` y `RuntimeDirectory=`, véase `systemd.exec(5)`. También sirve para vaciar el almacén de descriptores de archivo habilitado con `FileDescriptorStoreMax=`, véase `systemd.service(5)`.
- En las unidades *timer* sirve para borrar los datos persistentes de marca de tiempo si se usa `Persistent=` y se selecciona `--what=state`, véase `systemd.timer(5)`.

Este comando solo se aplica a las unidades que usan alguno de estos ajustes. Si no se especifica `--what=`, se eliminan la caché, los datos de tiempo de ejecución y el almacén de descriptores de archivo (porque estos tres tipos de recursos suelen ser prescindibles y se pueden volver a generar en la siguiente invocación de la unidad). Tenga en cuenta que las unidades especificadas deben estar detenidas para ejecutar esta operación.

*Añadido en la versión 243.*

#### `freeze PATTERN...`

Congela una o más unidades especificadas en la línea de comandos mediante el *freezer* de *cgroups*.

Congelar la unidad suspende todos los procesos que contiene su *cgroup*. Eso significa que no se planificará su ejecución en la CPU hasta que se descongelen. Tenga en cuenta que este comando solo se admite en sistemas que usan la jerarquía unificada de *cgroups*. La unidad se descongela automáticamente justo antes de ejecutar un trabajo sobre ella, por ejemplo, antes de detenerla.

*Añadido en la versión 246.*

#### `thaw PATTERN...`

Descongela una o más unidades especificadas en la línea de comandos.

Es la operación inversa del comando `freeze` y reanuda la ejecución de los procesos del *cgroup* de la unidad.

*Añadido en la versión 246.*

#### `set-property UNIT PROPERTY=VALUE...`

Establece las propiedades indicadas de la unidad en tiempo de ejecución, cuando se admite. Permite cambiar en tiempo de ejecución propiedades de configuración como los ajustes de control de recursos. No todas las propiedades se pueden cambiar así, pero sí muchos ajustes de control de recursos (sobre todo los de `systemd.resource-control(5)`). Los cambios se aplican de inmediato y se guardan en disco para futuros arranques, salvo que se indique `--runtime`, en cuyo caso solo se aplican hasta el siguiente reinicio. La sintaxis de la asignación es muy similar a la de los archivos de unidad.

Ejemplo:

```bash
systemctl set-property foobar.service CPUWeight=200
```

Si la unidad especificada está inactiva, los cambios solo se guardan en disco, como se ha descrito, y tendrán efecto cuando se inicie la unidad.

Tenga en cuenta que este comando permite cambiar varias propiedades a la vez, lo que es preferible a establecerlas una por una.

Ejemplo:

```bash
systemctl set-property foobar.service CPUWeight=200 MemoryMax=2G IPAccounting=yes
```

Igual que en los archivos de unidad, asignar un valor vacío suele restablecer una propiedad a su valor predeterminado.

Ejemplo:

```bash
systemctl set-property avahi-daemon.service IPAddressDeny=
```

*Añadido en la versión 206.*

#### `bind UNIT PATH [PATH]`

Monta con *bind mount* un archivo o directorio del *host* en el *namespace* de montaje de la unidad especificada. El primer argumento de ruta es el archivo o directorio de origen en el *host*, y el segundo es el archivo o directorio de destino en el *namespace* de montaje de la unidad. Si se omite el segundo, la ruta de destino es la misma que la de origen. Con la opción `--read-only`, el *bind mount* se crea de solo lectura. Con la opción `--mkdir`, primero se crea la ruta de destino y después se aplica el montaje.

Tenga en cuenta que actualmente esta opción solo se admite en unidades que se ejecutan en un *namespace* de montaje (por ejemplo, con `RootImage=`, `PrivateMounts=`, etc.). Este comando permite montar con *bind mount* directorios, archivos normales, nodos de dispositivo, nodos de *socket* `AF_UNIX` y FIFO. El montaje es efímero y se deshace en cuanto termina el proceso actual de la unidad. Tenga en cuenta que el *namespace* mencionado aquí, al que se añade el *bind mount*, es aquel en el que se ejecuta el proceso principal del servicio. Los demás procesos (los que ejecutan `ExecReload=`, `ExecStartPre=`, etc.) se ejecutan en *namespaces* distintos.

Si el *kernel* lo admite, cualquier montaje anterior en el destino seleccionado se sustituye por el nuevo. Si no lo admite, el nuevo se monta encima del anterior, que queda fijado e inaccesible.

*Añadido en la versión 248.*

#### `mount-image UNIT IMAGE [PATH [PARTITION_NAME:MOUNT_OPTIONS]]`

Monta una imagen del *host* en el *namespace* de montaje de la unidad especificada. El primer argumento de ruta es la imagen de origen en el *host*, y el segundo es el directorio de destino en el *namespace* de montaje de la unidad (es decir, dentro de `RootImage=`/`RootDirectory=`). El argumento siguiente, si lo hay, se interpreta como una tupla separada por dos puntos, formada por el nombre de la partición y una lista de opciones de montaje de esa partición separadas por comas. El formato es el mismo que el del ajuste de servicio `MountImages=`. Con la opción `--read-only`, el montaje se crea de solo lectura. Con la opción `--mkdir`, primero se crea la ruta de destino y después se aplica el montaje.

Tenga en cuenta que actualmente esta opción solo se admite en unidades que se ejecutan en un *namespace* de montaje (es decir, con `RootImage=`, `PrivateMounts=`, etc.). El *namespace* mencionado aquí, al que se añade el montaje de la imagen, es aquel en el que se ejecuta el proceso principal del servicio. Los demás procesos (los que ejecutan `ExecReload=`, `ExecStartPre=`, etc.) se ejecutan en *namespaces* distintos.

Si el *kernel* lo admite, cualquier montaje anterior en el destino seleccionado se sustituye por el nuevo. Si no lo admite, el nuevo se monta encima del anterior, que queda fijado e inaccesible.

Ejemplo:

```bash
systemctl mount-image foo.service /tmp/img.raw /var/lib/image root:ro,nosuid
```

```bash
systemctl mount-image --mkdir bar.service /tmp/img.raw /var/lib/baz/img
```

*Añadido en la versión 248.*

#### `service-log-level SERVICE [LEVEL]`

Si no se indica el argumento `LEVEL`, muestra el nivel de *log* actual que notifica el servicio `SERVICE`.

Si se indica el argumento opcional `LEVEL`, cambia a `LEVEL` el nivel de *log* actual del servicio. Debe ser un nivel típico de *syslog*, es decir, un valor en el rango 0...7 o una de las cadenas `emerg`, `alert`, `crit`, `err`, `warning`, `notice`, `info`, `debug`; consulte `syslog(3)` para más detalles.

El servicio debe tener la propiedad `BusName=destination` adecuada e implementar además la interfaz genérica `org.freedesktop.LogControl1(5)`. (`systemctl` usa el protocolo D-Bus genérico para acceder a la interfaz `org.freedesktop.LogControl1.LogLevel` del nombre D-Bus `destination`).

*Añadido en la versión 247.*

#### `service-log-target SERVICE [TARGET]`

Si no se indica el argumento `TARGET`, muestra el destino de *log* actual que notifica el servicio `SERVICE`.

Si se indica el argumento opcional `TARGET`, cambia a `TARGET` el destino de *log* actual del servicio. Debe ser una de estas cadenas:

| Valor | Destino |
| --- | --- |
| `console` | el flujo de error estándar del servicio |
| `kmsg` | el *buffer* de *log* del *kernel* |
| `journal` | `systemd-journald.service(8)`, con el protocolo nativo del *journal* |
| `syslog` | el *socket* clásico de *syslog*, `/dev/log` |
| `null` | ninguna salida de *log* |
| `auto` | se elige automáticamente; normalmente equivale a `console` si el servicio se invoca de forma interactiva, y a `journal` o `syslog` en los demás casos |

En la mayoría de los servicios solo tiene sentido un pequeño subconjunto de destinos. En particular, la mayoría de los servicios «normales» solo deben implementar `console`, `journal` y `null`. Los demás solo son adecuados para servicios de bajo nivel que están activos muy al principio del arranque, antes de que se establezca el registro normal.

El servicio debe tener la propiedad `BusName=destination` adecuada e implementar además la interfaz genérica `org.freedesktop.LogControl1(5)`. (`systemctl` usa el protocolo D-Bus genérico para acceder a la interfaz `org.freedesktop.LogControl1.LogLevel` del nombre D-Bus `destination`).

*Añadido en la versión 247.*

#### `reset-failed [PATTERN...]`

Restablece el estado `failed` de las unidades especificadas o, si no se indica ningún nombre, el de todas las unidades. Cuando una unidad falla de algún modo (es decir, un proceso termina con un código de error distinto de cero, termina de forma anómala o agota el tiempo de espera), entra automáticamente en el estado `failed`. Su código de salida y su estado quedan registrados para que el administrador los examine, hasta que el servicio se detenga, se reinicie o se restablezca con este comando.

Además del estado `failed`, restablece otras propiedades de la unidad: el contador del límite de tasa de inicio de todos los tipos de unidad se pone a cero, igual que el contador de reinicios de las unidades de servicio. Por tanto, si una unidad alcanza su límite de inicios (configurado con `StartLimitIntervalSec=`/`StartLimitBurst=`) y se niega a iniciarse de nuevo, use este comando para que se pueda volver a iniciar.

#### `whoami [PID...]`

Devuelve las unidades a las que pertenecen los procesos indicados por los PID (una por línea). Si no se especifica ningún PID, devuelve la unidad en la que se invoca `systemctl`.

*Añadido en la versión 254.*

### Comandos de archivos de unidad

#### `list-unit-files [PATTERN...]`

Lista los archivos de unidad instalados en el sistema, junto con su estado de habilitación (el que indica `is-enabled`). Si se especifican uno o más `PATTERN`, solo se muestran los archivos de unidad cuyo nombre coincide con alguno de ellos (no se admiten patrones que coincidan con rutas del sistema de archivos).

A diferencia de `list-units`, este comando lista las unidades de plantilla además de las que tienen instancias explícitas.

*Añadido en la versión 233.*

#### `enable UNIT...`, `enable PATH...`

Habilita una o más unidades o instancias de unidad. Crea un conjunto de enlaces simbólicos, según lo codificado en las secciones `[Install]` de los archivos de unidad indicados. Después de crear los enlaces, se recarga la configuración del gestor del sistema (de forma equivalente a `daemon-reload`), para que los cambios se tengan en cuenta de inmediato. Tenga en cuenta que esto **no** inicia además las unidades que se habilitan. Si quiere hacerlo, combine este comando con la opción `--now` o ejecute después `start` con los argumentos adecuados. Al habilitar instancias (es decir, unidades de la forma `foo@bar.service`), se crean en el directorio de configuración de unidades enlaces simbólicos con el nombre de las instancias, pero todos apuntan al único archivo de unidad de plantilla del que proceden.

Este comando espera nombres de unidad válidos (en cuyo caso se buscan automáticamente archivos de unidad con los nombres adecuados en varios directorios) o rutas absolutas de archivos de unidad (en cuyo caso se leen directamente). Si un archivo de unidad está fuera de los directorios habituales, se crea un enlace simbólico adicional en la ruta de configuración de unidades, para que comandos como `start` lo encuentren. El sistema de archivos donde están los archivos de unidad enlazados debe ser accesible cuando se inicia systemd (por ejemplo, no se permite nada situado bajo `/home/` o `/var/`, salvo que esos directorios estén en el sistema de archivos raíz).

Este comando muestra las operaciones que realiza en el sistema de archivos. Esta salida se puede suprimir con `--quiet`.

Tenga en cuenta que esta operación solo crea los enlaces simbólicos sugeridos en la sección `[Install]` de los archivos de unidad. Aunque este comando es la forma recomendada de modificar el directorio de configuración de unidades, el administrador puede hacer cambios adicionales a mano, añadiendo o quitando enlaces simbólicos en ese directorio. Es especialmente útil para crear configuraciones distintas de la instalación predeterminada sugerida. En ese caso, el administrador debe ejecutar `daemon-reload` a mano cuando sea necesario, para que los cambios se tengan en cuenta.

Cuando se usa esta operación en unidades sin información de instalación, se muestra un aviso. Se puede usar `--no-warn` para suprimirlo.

No debe confundirse habilitar unidades con iniciarlas (activarlas), que es lo que hace el comando `start`. Son operaciones independientes: una unidad se puede habilitar sin iniciarla e iniciar sin habilitarla. Habilitar solo engancha la unidad en varios lugares sugeridos (por ejemplo, para que se inicie automáticamente en el arranque o cuando se conecta cierto tipo de *hardware*). Iniciar crea realmente el proceso del *daemon* (en las unidades de servicio), asocia el *socket* (en las unidades *socket*), etc.

Según se especifique `--system`, `--user`, `--runtime` o `--global`, la unidad se habilita para el sistema, solo para el usuario que invoca el comando, solo para este arranque del sistema o para todos los inicios de sesión futuros de todos los usuarios. Tenga en cuenta que en el último caso no se recarga la configuración de ningún *daemon* de systemd.

No se admite usar `enable` en unidades enmascaradas: produce un error.

#### `disable UNIT...`

Deshabilita una o más unidades. Elimina del directorio de configuración de unidades todos los enlaces simbólicos a los archivos de las unidades especificadas y, por tanto, deshace los cambios hechos por `enable` o `link`. Tenga en cuenta que elimina todos los enlaces simbólicos a los archivos de unidad correspondientes, incluidos los creados a mano, y no solo los que crearon `enable` o `link`. Aunque `disable` deshace el efecto de `enable`, los dos comandos no son simétricos en lo demás, porque `disable` puede eliminar más enlaces de los que creó una invocación anterior de `enable` para la misma unidad.

Este comando solo espera nombres de unidad válidos; no acepta rutas de archivos de unidad.

Además de las unidades especificadas como argumentos, se deshabilitan todas las que figuran en el ajuste `Also=` de la sección `[Install]` de cualquiera de los archivos de unidad afectados.

Este comando recarga implícitamente la configuración del gestor del sistema al terminar la operación. Tenga en cuenta que no detiene implícitamente las unidades que se deshabilitan. Si quiere hacerlo, combine este comando con la opción `--now` o ejecute después `stop` con los argumentos adecuados.

Este comando muestra información sobre las operaciones realizadas en el sistema de archivos (eliminación de enlaces simbólicos). Esta salida se puede suprimir con `--quiet`.

Si se deshabilita una unidad, pero las unidades que la activan siguen activas, se muestra un aviso con sus nombres. Se puede usar `--no-warn` para suprimirlo.

Cuando se usa este comando con `--user`, es posible que las unidades sigan habilitadas en el ámbito global y, por tanto, se inicien automáticamente aunque se hayan deshabilitado correctamente en el ámbito del usuario. En ese caso se muestra un aviso, que se puede suprimir con `--no-warn`.

Este comando respeta `--system`, `--user`, `--runtime`, `--global` y `--no-warn` de forma similar a `enable`.

*Añadido en la versión 238.*

#### `reenable UNIT...`

Vuelve a habilitar una o más unidades especificadas en la línea de comandos. Es una combinación de `disable` y `enable`, y sirve para restablecer los enlaces simbólicos con los que se habilita un archivo de unidad a los predeterminados de su sección `[Install]`. Este comando solo espera un nombre de unidad; no acepta rutas de archivos de unidad.

*Añadido en la versión 238.*

#### `preset UNIT...`

Restablece el estado de habilitación de uno o más archivos de unidad, especificados en la línea de comandos, a los valores predeterminados configurados en los archivos de política *preset*. Tiene el mismo efecto que `disable` o `enable`, según cómo figure la unidad en los archivos *preset*.

Use `--preset-mode=` para controlar si las unidades se habilitan y deshabilitan, solo se habilitan o solo se deshabilitan.

Si la unidad no tiene información de instalación, este comando la ignora sin avisar. `UNIT` debe ser el nombre real de la unidad; los nombres de alias se ignoran sin avisar.

Para más información sobre el formato de la política *preset*, consulte `systemd.preset(5)`.

*Añadido en la versión 238.*

#### `preset-all`

Restablece todos los archivos de unidad instalados a los valores predeterminados configurados en el archivo de política *preset* (véase más arriba).

Use `--preset-mode=` para controlar si las unidades se habilitan y deshabilitan, solo se habilitan o solo se deshabilitan.

*Añadido en la versión 215.*

#### `is-enabled UNIT...`

Comprueba si alguno de los archivos de unidad especificados está habilitado (como con `enable`). Devuelve el código de salida 0 si al menos uno lo está, y uno distinto de cero en caso contrario. Muestra el estado de habilitación actual (véase la tabla). Para suprimir esta salida, use `--quiet`. Para mostrar los destinos de instalación, use `--full`.

**Tabla 1. Salida de `is-enabled`**

| Nombre | Descripción | Código de salida |
| --- | --- | --- |
| `enabled`, `enabled-runtime` | Habilitada mediante enlaces simbólicos `.wants/`, `.requires/` o `Alias=` (de forma permanente en `/etc/systemd/system/`, o transitoria en `/run/systemd/system/`). | 0 |
| `linked`, `linked-runtime` | Disponible mediante uno o más enlaces simbólicos al archivo de unidad (de forma permanente en `/etc/systemd/system/` o transitoria en `/run/systemd/system/`), aunque el archivo pueda estar fuera de la ruta de búsqueda de archivos de unidad. | > 0 |
| `alias` | El nombre es un alias (un enlace simbólico a otro archivo de unidad). | 0 |
| `masked`, `masked-runtime` | Completamente deshabilitada, de modo que cualquier operación de inicio falla (de forma permanente en `/etc/systemd/system/` o transitoria en `/run/systemd/systemd/`). | > 0 |
| `static` | El archivo de unidad no está habilitado y su sección `[Install]` no prevé que se pueda habilitar. | 0 |
| `indirect` | El archivo de unidad no está habilitado, pero tiene un ajuste `Also=` no vacío en la sección `[Install]`, con otros archivos de unidad que podrían estar habilitados, o tiene un alias con otro nombre mediante un enlace simbólico que no figura en `Also=`. En los archivos de plantilla, está habilitada una instancia distinta de la especificada en `DefaultInstance=`. | 0 |
| `disabled` | El archivo de unidad no está habilitado, pero contiene una sección `[Install]` con instrucciones de instalación. | > 0 |
| `generated` | El archivo de unidad lo generó dinámicamente una herramienta generadora. Véase `systemd.generator(7)`. Los archivos de unidad generados no se pueden habilitar: su generador los habilita implícitamente. | 0 |
| `transient` | El archivo de unidad se creó dinámicamente con la API de tiempo de ejecución. Las unidades transitorias no se pueden habilitar. | 0 |
| `bad` | El archivo de unidad no es válido o se produjo otro error. Tenga en cuenta que `is-enabled` no devuelve realmente este estado, sino que muestra un mensaje de error. Sin embargo, la lista de `list-unit-files` puede mostrarlo. | > 0 |
| `not-found` | El archivo de unidad no existe. | 4 |

> [!note] Nota de traducción
> En la fila `masked`, el original dice `/run/systemd/systemd/`. Parece una errata: el directorio que se usa es `/run/systemd/system/`, como en las demás filas.

*Añadido en la versión 238.*

#### `mask UNIT...`

Enmascara una o más unidades especificadas en la línea de comandos. Enlaza estos archivos de unidad a `/dev/null`, lo que hace imposible iniciarlas. Es una versión más fuerte de `disable`, porque prohíbe todo tipo de activación de la unidad, incluidas la habilitación y la activación manual. Use esta opción con cuidado. Respeta la opción `--runtime`, que enmascara solo temporalmente, hasta el siguiente reinicio del sistema. Se puede usar la opción `--now` para asegurarse de que las unidades también se detienen. Este comando solo espera nombres de unidad válidos; no acepta rutas de archivos de unidad.

Tenga en cuenta que crea un enlace simbólico con el nombre de la unidad en `/etc/systemd/system/` (si no se especifica `--runtime`) o en `/run/systemd/system/` (si se especifica `--runtime`). Si en esos directorios ya existe un archivo de unidad con ese nombre, la operación falla. Por eso es útil sobre todo para enmascarar unidades que distribuye el proveedor (que están en `/usr/lib/systemd/system/` y no en los dos directorios mencionados), pero normalmente no funciona con las creadas localmente (que suelen estar precisamente en esos dos directorios). En el modo `--user` se aplican restricciones similares, aunque los directorios están bajo el directorio personal del usuario.

Si se enmascara una unidad, pero las unidades que la activan siguen activas, se muestra un aviso con sus nombres. Se puede usar `--no-warn` para suprimirlo.

*Añadido en la versión 238.*

#### `unmask UNIT...`

Desenmascara uno o más archivos de unidad especificados en la línea de comandos. Deshace el efecto de `mask`. Este comando solo espera nombres de unidad válidos; no acepta rutas de archivos de unidad.

*Añadido en la versión 238.*

#### `link PATH...`

Enlaza en la ruta de búsqueda de archivos de unidad un archivo de unidad que no está en ella. Este comando espera la ruta absoluta de un archivo de unidad. Su efecto se puede deshacer con `disable`. El resultado es que comandos como `start` pueden usar el archivo de unidad, aunque no esté instalado directamente en la ruta de búsqueda. El sistema de archivos donde están los archivos de unidad enlazados debe ser accesible cuando se inicia systemd (por ejemplo, no se permite nada situado bajo `/home/` o `/var/`, salvo que esos directorios estén en el sistema de archivos raíz).

*Añadido en la versión 233.*

#### `revert UNIT...`

Restaura uno o más archivos de unidad a la versión del proveedor. Elimina los archivos de configuración *drop-in* que modifican las unidades especificadas, así como cualquier archivo de unidad configurado por el usuario que sustituya a uno del proveedor. En concreto, para una unidad `foo.service` se eliminan los directorios `foo.service.d/` con todos sus archivos, tanto en los directorios de configuración persistentes como en los de tiempo de ejecución (es decir, bajo `/etc/systemd/system` y `/run/systemd/system`). Si el archivo de unidad tiene una versión del proveedor (es decir, un archivo situado bajo `/usr/`), se elimina también cualquier archivo de unidad persistente o de tiempo de ejecución que lo sustituya. Si no la tiene (es decir, solo está definido bajo `/etc/systemd/system` o `/run/systemd/system`, pero no en un archivo bajo `/usr/`), no se elimina. Además, si una unidad está enmascarada, se desenmascara.

En la práctica, este comando sirve para deshacer todos los cambios hechos con `systemctl edit`, `systemctl set-property` y `systemctl mask`, y vuelve a poner en vigor el archivo de unidad original con sus ajustes.

*Añadido en la versión 230.*

#### `add-wants TARGET UNIT...`, `add-requires TARGET UNIT...`

Añade al `TARGET` especificado dependencias `Wants=` o `Requires=`, respectivamente, para una o más unidades.

Este comando respeta `--system`, `--user`, `--runtime` y `--global` de forma similar a `enable`.

*Añadido en la versión 217.*

#### `edit UNIT...`

Edita un fragmento *drop-in*, o un archivo de sustitución completo si se especifica `--full`, para ampliar o sustituir la unidad especificada.

Según se especifique `--system` (el valor predeterminado), `--user` o `--global`, este comando crea un archivo *drop-in* de cada unidad para el sistema, para el usuario que lo invoca o para todos los inicios de sesión futuros de todos los usuarios. Después se invoca el editor (véase la sección «Entorno», más abajo) sobre archivos temporales, que se escriben en la ubicación real si el editor termina correctamente.

- Si se especifica `--drop-in=`, se usa el nombre de archivo *drop-in* indicado en lugar del predeterminado, `override.conf`.
- Si se especifica `--full`, se copian las unidades originales en lugar de crear archivos *drop-in*.
- Si se especifica `--force` y alguna de las unidades no existe, se abren archivos de unidad nuevos para editarlos.
- Si se especifica `--runtime`, los cambios se hacen temporalmente en `/run/` y se pierden en el siguiente reinicio.

Si el archivo temporal está vacío al salir, se cancela la modificación de la unidad correspondiente.

Después de editar las unidades se recarga la configuración de systemd (de forma equivalente a `daemon-reload`).

Tenga en cuenta que este comando no se puede usar para editar unidades de forma remota, y que no se pueden editar temporalmente unidades que están en `/etc/`, porque tienen prioridad sobre `/run/`.

*Añadido en la versión 218.*

#### `get-default`

Devuelve el *target* predeterminado en el que se arranca. Muestra el nombre de la unidad *target* a la que apunta el alias (enlace simbólico) `default.target`.

*Añadido en la versión 205.*

#### `set-default TARGET`

Establece el *target* predeterminado en el que se arranca. Hace que el alias `default.target` apunte (enlace simbólico) a la unidad *target* indicada.

*Añadido en la versión 205.*

### Comandos de máquinas

#### `list-machines [PATTERN...]`

Lista el *host* y todos los contenedores locales en ejecución, con su estado. Si se especifican uno o más `PATTERN`, solo se muestran los contenedores que coinciden con alguno de ellos.

*Añadido en la versión 212.*

### Comandos de trabajos

#### `list-jobs [PATTERN...]`

Lista los trabajos (*jobs*) en curso. Si se especifican uno o más `PATTERN`, solo se muestran los trabajos de las unidades que coinciden con alguno de ellos.

Si se combina con `--after` o `--before`, la lista incluye además a qué otros trabajos espera cada trabajo y qué otros trabajos lo esperan a él, véase más arriba.

*Añadido en la versión 233.*

#### `cancel [JOB...]`

Cancela uno o más trabajos especificados en la línea de comandos por su ID numérico. Si no se especifica ningún ID, cancela todos los trabajos pendientes.

*Añadido en la versión 233.*

### Comandos de entorno

systemd admite un bloque de entorno que se pasa a los procesos que crea el gestor. Los nombres de las variables pueden contener letras ASCII, dígitos y el guion bajo. No pueden estar vacíos ni empezar por un dígito. En los valores se permite la mayoría de los caracteres, pero toda la secuencia debe ser UTF-8 válido. (Tenga en cuenta que los caracteres de control como la nueva línea (NL), el tabulador (TAB) o el carácter de escape (ESC) son ASCII válido y, por tanto, UTF-8 válido). La longitud total del bloque de entorno está limitada al valor `_SC_ARG_MAX` que define `sysconf(3)`.

#### `show-environment`

Muestra el bloque de entorno del gestor systemd, es decir, el que se pasa a todos los procesos que crea el gestor. Se muestra de forma sencilla, adecuada para cargarlo con *source* en la mayoría de las *shells*. Si los valores de las variables no contienen caracteres especiales ni espacios en blanco, no se escapa nada y las asignaciones tienen la forma `VARIABLE=value`. Si contienen espacios en blanco o caracteres con un significado especial para la *shell*, se usa el escapado con dólar y comillas simples, y las asignaciones tienen la forma `VARIABLE=$'value'`. Se sabe que admiten esta sintaxis `bash(1)`, `zsh(1)`, `ksh(1)` y el `ash(1)` de `busybox(1)`, pero no `dash(1)` ni `fish(1)`.

#### `set-environment VARIABLE=VALUE...`

Establece una o más variables de entorno del gestor systemd, especificadas en la línea de comandos. Este comando falla si los nombres y valores de las variables no cumplen las reglas anteriores.

*Añadido en la versión 233.*

#### `unset-environment VARIABLE...`

Elimina una o más variables de entorno del gestor systemd. Si solo se especifica el nombre de una variable, se elimina sea cual sea su valor. Si se especifican una variable y un valor, la variable solo se elimina si tiene ese valor.

*Añadido en la versión 233.*

#### `import-environment VARIABLE...`

Importa al bloque de entorno del gestor systemd todas las variables de entorno definidas en el cliente, o una o más de ellas. Si se pasa una lista de nombres de variables, se importan sus valores del lado del cliente. Si algún nombre no es un nombre de variable de entorno válido, o tiene un valor no válido según las reglas anteriores, se produce un error. Si no se pasan argumentos, se importa todo el bloque de entorno heredado por el proceso `systemctl`. En este modo, las variables heredadas no válidas se ignoran sin avisar.

Importar todo el bloque de entorno heredado (llamar a este comando sin argumentos) está obsoleto. Una *shell* define decenas de variables que solo tienen sentido localmente y que solo están pensadas para sus procesos descendientes. En el bloque de entorno global, esas variables confunden a otros procesos.

*Añadido en la versión 209.*

### Comandos de estado del gestor

#### `daemon-reload`

Recarga la configuración del gestor systemd. Vuelve a ejecutar todos los generadores (véase `systemd.generator(7)`), recarga todos los archivos de unidad y vuelve a crear todo el árbol de dependencias. Mientras se recarga el *daemon*, siguen accesibles todos los *sockets* en los que systemd escucha por configuración del usuario.

Este comando no debe confundirse con el comando `reload`.

#### `daemon-reexec`

Vuelve a ejecutar el gestor systemd. Serializa el estado del gestor, vuelve a ejecutar el proceso y deserializa el estado. Este comando es de poca utilidad, salvo para depurar y para actualizar paquetes. A veces puede servir como un `daemon-reload` más contundente. Mientras se vuelve a ejecutar el *daemon*, siguen accesibles todos los *sockets* en los que systemd escucha por configuración del usuario.

#### `log-level [LEVEL]`

Si no se indica ningún argumento, muestra el nivel de *log* actual del gestor. Si se indica el argumento opcional `LEVEL`, cambia a `LEVEL` el nivel de *log* actual del gestor (acepta los mismos valores que `--log-level=`, descrita en `systemd(1)`).

*Añadido en la versión 244.*

#### `log-target [TARGET]`

Si no se indica ningún argumento, muestra el destino de *log* actual del gestor. Si se indica el argumento opcional `TARGET`, cambia a `TARGET` el destino de *log* actual del gestor (acepta los mismos valores que `--log-target=`, descrita en `systemd(1)`).

*Añadido en la versión 244.*

#### `service-watchdogs [yes|no]`

Si no se indica ningún argumento, muestra el estado actual de los *watchdogs* de tiempo de ejecución de los servicios del gestor. Si se indica un argumento booleano opcional, habilita o deshabilita globalmente los *watchdogs* de tiempo de ejecución de los servicios (`WatchdogSec=`) y las acciones de emergencia (por ejemplo, `OnFailure=` o `StartLimitAction=`); véase `systemd.service(5)`. Este ajuste no afecta al *watchdog* de *hardware*.

*Añadido en la versión 244.*

### Comandos del sistema

#### `is-system-running`

Comprueba si el sistema está operativo. Devuelve éxito (código de salida 0) cuando el sistema está completamente en marcha, es decir, cuando no está arrancando, apagándose ni en modo de mantenimiento, y no hay servicios que hayan fallado. En caso contrario devuelve un fallo (código de salida distinto de cero). Además, muestra el estado actual en una cadena corta en la salida estándar, véase la tabla siguiente. Use `--quiet` para suprimir esta salida.

Use `--wait` para esperar a que termine el proceso de arranque antes de mostrar el estado actual y devolver el estado de error correspondiente. Con `--wait` no se notifican los estados `initializing` ni `starting`; el comando se bloquea hasta que se alcanza un estado posterior (como `running` o `degraded`).

**Tabla 2. Salida de `is-system-running`**

| Nombre | Descripción | Código de salida |
| --- | --- | --- |
| `initializing` | Principio del arranque, antes de alcanzar `basic.target` o de entrar en el estado `maintenance`. | > 0 |
| `starting` | Final del arranque, antes de que la cola de trabajos quede inactiva por primera vez o de que se alcance uno de los *targets* de rescate. | > 0 |
| `running` | El sistema está completamente operativo. | 0 |
| `degraded` | El sistema está operativo, pero una o más unidades han fallado. | > 0 |
| `maintenance` | El *target* `rescue` o `emergency` está activo. | > 0 |
| `stopping` | El gestor se está apagando. | > 0 |
| `offline` | El gestor no está en ejecución. En concreto, es el estado operativo si se ejecuta un programa incompatible como gestor del sistema (PID 1). | > 0 |
| `unknown` | No se pudo determinar el estado operativo, por falta de recursos o por otra causa de error. | > 0 |

*Añadido en la versión 215.*

#### `default`

Entra en el modo predeterminado. Equivale a `systemctl isolate default.target`. De forma predeterminada, esta operación es bloqueante; use `--no-block` para solicitar un comportamiento asíncrono.

#### `rescue`

Entra en el modo de rescate. Equivale a `systemctl isolate rescue.target`. De forma predeterminada, esta operación es bloqueante; use `--no-block` para solicitar un comportamiento asíncrono.

#### `emergency`

Entra en el modo de emergencia. Equivale a `systemctl isolate emergency.target`. De forma predeterminada, esta operación es bloqueante; use `--no-block` para solicitar un comportamiento asíncrono.

#### `halt`

Apaga y detiene el sistema. Equivale en gran medida a `systemctl start halt.target --job-mode=replace-irreversibly --no-block`, pero además muestra un mensaje *wall* a todos los usuarios. Este comando es asíncrono: termina en cuanto la operación se pone en cola, sin esperar a que se complete. Tenga en cuenta que esta operación solo detiene el *kernel* del sistema operativo después del apagado y deja el *hardware* encendido. Use `systemctl poweroff` para apagar la alimentación del sistema (véase más abajo).

Si se combina con `--force`, se omite el cierre de todos los servicios en ejecución. Sin embargo, se matan todos los procesos y se desmontan todos los sistemas de archivos o se montan como solo lectura, y a continuación se detiene el sistema. Si se especifica `--force` dos veces, la operación se ejecuta de inmediato, sin finalizar ningún proceso ni desmontar ningún sistema de archivos. Esto puede provocar pérdida de datos. Tenga en cuenta que, cuando se especifica `--force` dos veces, la operación la ejecuta el propio `systemctl`, sin contactar con el gestor del sistema. Por eso el comando debería funcionar incluso cuando el gestor del sistema ha fallado.

Si se combina con `--when=`, el apagado se programa para la marca de tiempo indicada. `--when=cancel` lo cancela.

#### `poweroff`

Apaga el sistema y su alimentación. Equivale en gran medida a `systemctl start poweroff.target --job-mode=replace-irreversibly --no-block`, pero además muestra un mensaje *wall* a todos los usuarios. Este comando es asíncrono: termina en cuanto la operación de apagado se pone en cola, sin esperar a que se complete.

Este comando respeta `--force` y `--when=` de forma similar a `halt`.

#### `reboot`

Apaga y reinicia el sistema.

Este comando equivale en gran medida a `systemctl start reboot.target --job-mode=replace-irreversibly --no-block`, pero además muestra un mensaje *wall* a todos los usuarios. Es asíncrono: termina en cuanto la operación de reinicio se pone en cola, sin esperar a que se complete.

Si se indica la opción `--reboot-argument=`, se pasa como argumento opcional a la llamada al sistema `reboot(2)`.

Las opciones `--boot-loader-entry=`, `--boot-loader-menu=` y `--firmware-setup` permiten seleccionar qué hacer después del reinicio. Consulte sus descripciones para más detalles.

Este comando respeta `--force` y `--when=` de forma similar a `halt`.

Si se ha cargado un *kernel* nuevo con `kexec --load`, se realiza un *kexec* en lugar de un reinicio, salvo que se haya definido `SYSTEMCTL_SKIP_AUTO_KEXEC=1`. Si se ha preparado un sistema de archivos raíz nuevo en `/run/nextroot/`, se realiza un *soft-reboot* en lugar de un reinicio, salvo que se haya definido `SYSTEMCTL_SKIP_AUTO_SOFT_REBOOT=1`.

*Añadido en la versión 246.*

#### `kexec`

Apaga y reinicia el sistema mediante *kexec*. Este comando carga un *kernel* de *kexec* si aún no se ha cargado ninguno, o falla. El *kernel* se puede cargar antes en un paso independiente, lo que es especialmente útil si se quiere un *initrd* personalizado u opciones adicionales de la línea de comandos del *kernel*. Se puede usar `--force` para continuar sin un *kernel* de *kexec*, es decir, para realizar un reinicio normal. El paso final de reinicio equivale a `systemctl start kexec.target --job-mode=replace-irreversibly --no-block`.

Para cargar un *kernel*, se hace una enumeración según la especificación *Boot Loader Specification*[^1] y se carga la entrada de arranque predeterminada. Para que este paso funcione, el sistema debe usar UEFI y las entradas del cargador de arranque deben estar bien configuradas. Se puede usar `bootctl list` para listar las entradas de arranque, véase `bootctl(1)`.

Este comando es asíncrono: termina en cuanto la operación de reinicio se pone en cola, sin esperar a que se complete.

Este comando respeta `--force` y `--when=` de forma similar a `halt`.

Si se ha cargado un *kernel* nuevo con `kexec --load`, se realiza un *kexec* cuando se invoca `reboot`, salvo que se haya definido `SYSTEMCTL_SKIP_AUTO_KEXEC=1`.

#### `soft-reboot`

Apaga y reinicia el espacio de usuario (*userspace*). Equivale a `systemctl start soft-reboot.target --job-mode=replace-irreversibly --no-block`. Este comando es asíncrono: termina en cuanto la operación de reinicio se pone en cola, sin esperar a que se complete.

Este comando respeta `--force` y `--when=` de forma similar a `halt`.

Esta operación solo reinicia el espacio de usuario y deja el *kernel* en ejecución. Consulte `systemd-soft-reboot.service(8)` para más detalles.

Si se ha preparado un sistema de archivos raíz nuevo en `/run/nextroot/`, se realiza un *soft-reboot* cuando se invoca `reboot`, salvo que se haya definido `SYSTEMCTL_SKIP_AUTO_SOFT_REBOOT=1`.

*Añadido en la versión 254.*

#### `exit [EXIT_CODE]`

Pide al gestor de servicios que termine. Solo se admite en gestores de servicios de usuario (es decir, junto con la opción `--user`) o en contenedores; en los demás casos equivale a `poweroff`. Este comando es asíncrono: termina en cuanto la operación se pone en cola, sin esperar a que se complete.

El gestor de servicios termina con el código de salida especificado, si se pasa `EXIT_CODE`.

*Añadido en la versión 227.*

#### `switch-root [ROOT [INIT]]`

Cambia a un directorio raíz distinto y ejecuta en él un proceso gestor del sistema nuevo. Está pensado para usarse en el *initrd*: pasa del proceso gestor del sistema del *initrd* (es decir, el proceso «init», PID 1) al proceso gestor principal, que se carga desde el sistema de archivos raíz real del *host*. Admite dos argumentos: el directorio que será la raíz nueva y la ruta, dentro de él, del binario del gestor nuevo que se ejecutará como PID 1.

- Si se omiten ambos, o el primero es una cadena vacía, el valor predeterminado es `/sysroot/`.
- Si se omite el segundo, o es una cadena vacía, se busca automáticamente un binario de systemd y se usa como gestor de servicios.
- Si la ruta del gestor se omite, es una cadena vacía o es idéntica a la ruta del binario de systemd, el estado del proceso gestor del *initrd* se pasa al gestor principal. Así se puede examinar más tarde el estado de los servicios que participaron en la fase de arranque del *initrd*.

*Añadido en la versión 209.*

#### `suspend`

Suspende el sistema. Activa la unidad *target* especial `suspend.target`. Este comando es asíncrono: termina cuando la operación de suspensión se pone correctamente en cola, sin esperar a que se complete el ciclo de suspensión y reanudación.

#### `hibernate`

Hiberna el sistema. Activa la unidad *target* especial `hibernate.target`. Este comando es asíncrono: termina cuando la operación de hibernación se pone correctamente en cola, sin esperar a que se complete el ciclo de hibernación y reanudación.

#### `hybrid-sleep`

Hiberna y suspende el sistema. Activa la unidad *target* especial `hybrid-sleep.target`. Este comando es asíncrono: termina cuando la operación de suspensión híbrida se pone correctamente en cola, sin esperar a que se complete el ciclo de suspensión y reactivación.

*Añadido en la versión 196.*

#### `suspend-then-hibernate`

Suspende el sistema y lo hiberna después del retardo especificado en `systemd-sleep.conf`. Activa la unidad *target* especial `suspend-then-hibernate.target`. Este comando es asíncrono: termina cuando la operación de suspensión híbrida se pone correctamente en cola, sin esperar a que se complete el ciclo de suspensión y reactivación ni el de hibernación y reanudación.

*Añadido en la versión 240.*

### Sintaxis de los parámetros

Los comandos de unidades anteriores admiten un solo nombre de unidad (indicado como `UNIT`) o varias especificaciones de unidad (indicadas como `PATTERN...`). En el primer caso, hay que indicar el nombre de la unidad con o sin sufijo. Si no se especifica el sufijo (el nombre está «abreviado»), `systemctl` añade uno adecuado: `.service` de forma predeterminada, o uno específico del tipo en los comandos que solo operan sobre ciertos tipos de unidad. Por ejemplo,

```bash
systemctl start sshd
```

y

```bash
systemctl start sshd.service
```

son equivalentes, igual que

```bash
systemctl isolate default
```

y

```bash
systemctl isolate default.target
```

Tenga en cuenta que las rutas (absolutas) de nodos de dispositivo se convierten automáticamente en nombres de unidad *device*, y las demás rutas (absolutas), en nombres de unidad *mount*.

```bash
systemctl status /dev/sda
systemctl status /home
```

equivalen a:

```bash
systemctl status dev-sda.device
systemctl status home.mount
```

En el segundo caso, los patrones *glob* de estilo *shell* se comparan con los nombres principales de todas las unidades que están en memoria. Los nombres literales, con o sin sufijo, se tratan como en el primer caso. Es decir, un nombre literal siempre se refiere a una sola unidad, pero un *glob* puede no coincidir con ninguna, y eso no se considera un error.

Los patrones *glob* usan `fnmatch(3)`, así que se aplican las reglas normales de *globbing* de la *shell* y se pueden usar `*`, `?` y `[]`. Consulte `glob(7)` para más detalles. Los patrones se comparan con los nombres principales de las unidades que están en memoria, y los que no coinciden con nada se omiten sin avisar. Por ejemplo:

```bash
systemctl stop sshd@*.service
```

detiene todas las instancias de `sshd@.service`. Tenga en cuenta que los alias de las unidades y las unidades que no están en memoria no se consideran en la expansión de *globs*.

En los comandos de archivos de unidad, `UNIT` debe ser el nombre del archivo de unidad (quizá abreviado, véase más arriba) o su ruta absoluta:

```bash
systemctl enable foo.service
```

o

```bash
systemctl link /path/to/foo.service
```

## OPCIONES

Se admiten las siguientes opciones:

### `-t`, `--type=`

El argumento es una lista de tipos de unidad separados por comas, como `service` y `socket`. Al listar unidades con `list-units`, `list-dependencies`, `show` o `status`, solo se muestran las de los tipos especificados. De forma predeterminada se muestran las de todos los tipos.

Como caso especial, si uno de los argumentos es `help`, se muestra una lista de los valores permitidos y el programa termina.

### `--state=`

El argumento es una lista de estados LOAD, SUB o ACTIVE de las unidades, separados por comas. Al listar unidades con `list-units`, `list-dependencies`, `show` o `status`, muestra solo las que están en los estados especificados. Use `--state=failed` o `--failed` para mostrar solo las unidades que han fallado.

Como caso especial, si uno de los argumentos es `help`, se muestra una lista de los valores permitidos y el programa termina.

*Añadido en la versión 206.*

### `-p`, `--property=`

Al mostrar propiedades de unidades, trabajos o del gestor con el comando `show`, limita la salida a las propiedades especificadas en el argumento. Debe ser una lista de nombres de propiedades separados por comas, como `MainPID`. Si no se especifica, se muestran todas las propiedades conocidas. Si se especifica más de una vez, se muestran todas las propiedades con los nombres indicados. La *shell* puede completar los nombres de las propiedades.

Para el propio gestor, `systemctl show` muestra todas las propiedades disponibles, la mayoría de las cuales derivan de las opciones descritas en `systemd-system.conf(5)` o se corresponden estrechamente con ellas.

Las propiedades varían según el tipo de unidad, así que mostrar cualquier unidad (incluso una inexistente) es una forma de listar las propiedades de ese tipo. Del mismo modo, mostrar cualquier trabajo lista las propiedades de todos los trabajos. Las propiedades de las unidades están documentadas en `systemd.unit(5)` y en las páginas de cada tipo de unidad: `systemd.service(5)`, `systemd.socket(5)`, etc.

### `-P`

Equivale a `--value --property=`, es decir, muestra el valor de la propiedad sin su nombre ni el signo `=`. Tenga en cuenta que usar `-P` una vez afecta también a todas las propiedades indicadas con `-p`/`--property=`.

*Añadido en la versión 246.*

### `-a`, `--all`

Al listar unidades con `list-units`, muestra también las inactivas y las que siguen a otras unidades. Al mostrar propiedades de unidades, trabajos o del gestor, muestra todas las propiedades, estén o no definidas.

Para listar todas las unidades instaladas en el sistema de archivos, use el comando `list-unit-files`.

Al listar unidades con `list-dependencies`, muestra de forma recursiva las dependencias de todas las unidades dependientes (de forma predeterminada solo se muestran las de las unidades *target*).

Cuando se usa con `status`, muestra completos los mensajes del *journal*, aunque contengan caracteres no imprimibles o sean muy largos. De forma predeterminada, los campos con caracteres no imprimibles se abrevian como `blob data`. (Tenga en cuenta que el paginador puede volver a escapar los caracteres no imprimibles).

### `-r`, `--recursive`

Al listar unidades, muestra también las de los contenedores locales. A sus nombres se les antepone el del contenedor, separado por un signo de dos puntos (`:`).

*Añadido en la versión 212.*

### `--reverse`

Muestra las dependencias inversas entre unidades con `list-dependencies`, es decir, sigue las dependencias de tipo `WantedBy=`, `RequiredBy=`, `UpheldBy=`, `PartOf=` y `BoundBy=`, en lugar de `Wants=` y similares.

*Añadido en la versión 203.*

### `--after`

Con `list-dependencies`, muestra las unidades ordenadas antes de la especificada. En otras palabras, lista de forma recursiva las unidades siguiendo la dependencia `After=`.

Tenga en cuenta que toda dependencia `After=` crea automáticamente la dependencia `Before=` recíproca. Las dependencias temporales se pueden especificar explícitamente, pero también se crean de forma implícita para las unidades que tienen *targets* en `WantedBy=` (véase `systemd.target(5)`) y como resultado de otras directivas (por ejemplo, `RequiresMountsFor=`). `list-dependencies` muestra tanto las explícitas como las implícitas.

Con el comando `list-jobs`, muestra para cada trabajo qué otros trabajos lo esperan. Se puede combinar con `--before` para mostrar tanto los trabajos que esperan a cada trabajo como todos los trabajos a los que espera cada uno.

*Añadido en la versión 203.*

### `--before`

Con `list-dependencies`, muestra las unidades ordenadas después de la especificada. En otras palabras, lista de forma recursiva las unidades siguiendo la dependencia `Before=`.

Con el comando `list-jobs`, muestra para cada trabajo a qué otros trabajos espera. Se puede combinar con `--after` para mostrar tanto los trabajos que esperan a cada trabajo como todos los trabajos a los que espera cada uno.

*Añadido en la versión 212.*

### `--with-dependencies`

Cuando se usa con `status`, `cat`, `list-units` y `list-unit-files`, estos comandos muestran todas las unidades especificadas y sus dependencias.

Las opciones `--reverse`, `--after` y `--before` permiten cambiar los tipos de dependencias que se muestran.

*Añadido en la versión 245.*

### `-l`, `--full`

No acorta con puntos suspensivos los nombres de unidad, las entradas del árbol de procesos ni la salida del *journal*, ni trunca las descripciones de las unidades en la salida de `status`, `list-units`, `list-jobs` y `list-timers`.

Además, muestra los destinos de instalación en la salida de `is-enabled`.

### `--value`

Al mostrar propiedades con `show`, muestra solo el valor y omite el nombre de la propiedad y el signo `=`. Véase también la opción `-P`, más arriba.

*Añadido en la versión 230.*

### `--show-types`

Al mostrar *sockets*, muestra su tipo.

*Añadido en la versión 202.*

### `--job-mode=`

Al poner en cola un trabajo nuevo, esta opción controla cómo se tratan los que ya están en cola. El valor predeterminado es `replace`, excepto con el comando `isolate`, que implica el modo `isolate`. Admite uno de los siguientes valores:

| Modo | Comportamiento |
| --- | --- |
| `fail` | Si la operación solicitada entra en conflicto con un trabajo pendiente (en concreto, si hace que un trabajo de inicio pendiente se convierta en uno de detención o viceversa), la operación falla. |
| `replace` | Es el predeterminado. Los trabajos pendientes en conflicto se sustituyen cuando es necesario. |
| `replace-irreversibly` | Funciona como `replace`, pero además marca los trabajos nuevos como irreversibles. Así se evita que transacciones futuras en conflicto los sustituyan (o que siquiera se pongan en cola mientras los irreversibles sigan pendientes). Los trabajos irreversibles se pueden cancelar con el comando `cancel`. Este modo debe usarse en cualquier transacción que incluya `shutdown.target`. |
| `isolate` | Solo es válido en operaciones de inicio. Hace que se detengan todas las demás unidades cuando se inicia la especificada. Se usa siempre con el comando `isolate`. |
| `flush` | Cancela todos los trabajos en cola cuando se pone en cola el nuevo. |
| `ignore-dependencies` | Se ignoran todas las dependencias de unidades para este trabajo nuevo y la operación se ejecuta de inmediato. No se incluyen las unidades que requiere la unidad indicada ni se respetan las dependencias de orden. Es sobre todo una herramienta de depuración y rescate para el administrador, y las aplicaciones no deben usarla. |
| `ignore-requirements` | Similar a `ignore-dependencies`, pero solo se ignoran las dependencias de requisito; las de orden se siguen respetando. |
| `triggering` | Solo se puede usar con `systemctl stop`. Se detienen la unidad especificada y las unidades activas que la activan. Consulte la explicación de `Triggers=` en `systemd.unit(5)` para más información sobre las unidades que activan a otras. |
| `restart-dependencies` | Solo se puede usar con `systemctl start`. Las dependencias de la unidad especificada reciben la propagación del reinicio, como si se hubiera puesto en cola un trabajo de reinicio de la unidad. |

*Añadido en la versión 209.*

### `-T`, `--show-transaction`

Al poner en cola un trabajo de unidad (por ejemplo, como efecto de `systemctl start` o similar), muestra información breve sobre todos los trabajos puestos en cola: el solicitado y los añadidos por las dependencias de la unidad. Tenga en cuenta que la salida solo incluye los trabajos que forman parte directamente de la transacción solicitada. Es posible que el código de inicio de un servicio, ejecutado como efecto de los trabajos en cola, solicite otros. Por eso, completar los trabajos listados puede suponer en última instancia más trabajos que los de la lista.

*Añadido en la versión 242.*

### `--fail`

Forma abreviada de `--job-mode=fail`.

Cuando se usa con el comando `kill`, si no se mata ninguna unidad, la operación produce un error.

*Añadido en la versión 227.*

### `--check-inhibitors=`

Cuando se solicita el apagado o la suspensión del sistema, esta opción controla la comprobación de los bloqueos de inhibición (*inhibitor locks*). Admite `auto`, `yes` o `no`:

- `auto`: es el valor predeterminado. Se comporta como `yes` en las invocaciones interactivas (es decir, desde un TTY) y como `no` en las no interactivas.
- `yes`: la petición respeta los bloqueos de inhibición.
- `no`: la petición los ignora.

Las aplicaciones pueden establecer bloqueos de inhibición para evitar que el apagado o la suspensión interrumpan ciertas operaciones importantes (como grabar un CD). Cualquier usuario puede establecerlos, y los usuarios privilegiados pueden pasarlos por alto. Si hay algún bloqueo, las peticiones de apagado y suspensión normalmente fallan (salvo que se tengan privilegios). Sin embargo, si se especifica `no`, o `auto` en una petición no interactiva, se intenta la operación. Si hay bloqueos, puede requerir privilegios adicionales.

La opción `--force` ofrece otra forma de pasar por alto los inhibidores.

*Añadido en la versión 248.*

### `-i`

Atajo de `--check-inhibitors=no`.

*Añadido en la versión 198.*

### `--dry-run`

Solo muestra lo que se haría. Actualmente lo admiten los verbos `halt`, `poweroff`, `reboot`, `kexec`, `suspend`, `hibernate`, `hybrid-sleep`, `suspend-then-hibernate`, `default`, `rescue`, `emergency` y `exit`.

*Añadido en la versión 236.*

### `-q`, `--quiet`

Suprime la impresión de los resultados de varios comandos y también las indicaciones sobre líneas de *log* truncadas. No suprime la salida de los comandos cuyo único resultado es la salida mostrada (como `show`). Los errores se muestran siempre.

### `--no-warn`

No genera los avisos que se muestran de forma predeterminada en los siguientes casos:

- cuando se invoca `systemctl` sin que *procfs* esté montado en `/proc/`,
- cuando se usa `enable` o `disable` en unidades sin información de instalación (es decir, que no tienen sección `[Install]` o la tienen vacía),
- cuando se usa `disable` junto con `--user` en unidades habilitadas en el ámbito global,
- cuando una unidad detenida, deshabilitada o enmascarada (con `stop`, `disable` o `mask`) todavía tiene activas unidades que la activan.

*Añadido en la versión 253.*

### `--no-block`

No espera de forma síncrona a que termine la operación solicitada. Si no se especifica, el trabajo se verifica, se pone en cola y `systemctl` espera a que termine el inicio de la unidad. Con este argumento, solo se verifica y se pone en cola. Esta opción no se puede combinar con `--wait`.

### `--wait`

Espera de forma síncrona a que las unidades iniciadas vuelvan a terminar. Esta opción no se puede combinar con `--no-block`. Tenga en cuenta que espera indefinidamente si alguna de las unidades nunca termina (por sí misma o porque se detenga explícitamente), en particular los servicios que usan `RemainAfterExit=yes`.

Cuando se usa con `is-system-running`, espera a que termine el proceso de arranque antes de devolver el resultado.

*Añadido en la versión 232.*

### `--user`

Se comunica con el gestor de servicios del usuario que invoca el comando, en lugar del gestor de servicios del sistema.

### `--system`

Se comunica con el gestor de servicios del sistema. Es el valor predeterminado implícito.

### `--failed`

Lista las unidades en estado de fallo. Equivale a `--state=failed`.

*Añadido en la versión 233.*

### `--no-wall`

No envía un mensaje *wall* antes de detener, apagar o reiniciar.

### `--global`

Cuando se usa con `enable` y `disable`, opera sobre el directorio global de configuración de usuario, es decir, habilita o deshabilita un archivo de unidad globalmente para todos los inicios de sesión futuros de todos los usuarios.

### `--no-reload`

Cuando se usa con `enable` y `disable`, no recarga implícitamente la configuración del *daemon* después de realizar los cambios.

### `--no-ask-password`

Cuando se usa con `start` y comandos relacionados, deshabilita la petición de contraseñas. Los servicios en segundo plano pueden requerir una contraseña o una *passphrase*, por ejemplo para desbloquear discos del sistema o certificados criptográficos. Si no se especifica esta opción y el comando se invoca desde un terminal, `systemctl` pide al usuario en el terminal los secretos necesarios. Use esta opción para desactivar este comportamiento. En ese caso, la contraseña debe proporcionarse por otros medios (por ejemplo, agentes gráficos de contraseñas) o el servicio puede fallar. También deshabilita la petición de autenticación al usuario para operaciones privilegiadas.

### `--kill-whom=`

Cuando se usa con `kill`, elige a qué procesos se envía una señal de proceso UNIX. Debe ser `main`, `control` o `all`, para matar solo el proceso principal, el proceso de control o todos los procesos de la unidad. Si se omite, el valor predeterminado es `all`.

- El proceso principal de la unidad es el que define su tiempo de vida.
- Un proceso de control es el que invoca el gestor para provocar cambios de estado en la unidad. Por ejemplo, son procesos de control todos los que se inician por los ajustes `ExecStartPre=`, `ExecStop=` o `ExecReload=` de las unidades de servicio. Tenga en cuenta que solo hay un proceso de control por unidad en cada momento, porque solo se ejecuta un cambio de estado a la vez.

En los servicios de tipo `Type=forking`, el proceso inicial que inicia el gestor para `ExecStart=` es un proceso de control, y el proceso que este acaba creando se considera el principal de la unidad (si se puede determinar). En las unidades de servicio de otros tipos es distinto: el proceso que crea el gestor para `ExecStart=` es siempre el propio proceso principal. Una unidad de servicio consta de cero o un proceso principal, cero o un proceso de control y cualquier número de procesos adicionales. Sin embargo, no todos los tipos de unidad gestionan procesos de estos tipos. Por ejemplo, en las unidades *mount* se definen procesos de control (las invocaciones de `/usr/bin/mount` y `/usr/bin/umount`), pero no un proceso principal.

*Añadido en la versión 252.*

### `--kill-value=INT`

Si se usa con el comando `kill`, pone en cola una señal para los procesos especificados junto con el valor entero indicado. Esta operación solo está disponible para las señales de tiempo real de POSIX (es decir, `--signal=SIGRTMIN+...` o `--signal=SIGRTMAX-...`), y garantiza que las señales se generen con la llamada al sistema `sigqueue(3)` y no con `kill(3)`. El valor debe ser un entero con signo de 32 bits, y se puede especificar en decimal, en hexadecimal (con el prefijo `0x`), en octal (con el prefijo `0o`) o en binario (con el prefijo `0b`).

Si se usa esta opción, la señal solo se pone en cola para el proceso de control o el principal de la unidad, nunca para otros procesos que le pertenezcan. Es decir, `--kill-whom=all` solo afecta a los procesos principal y de control, y a ningún otro.

*Añadido en la versión 254.*

### `-s`, `--signal=`

Cuando se usa con `kill`, elige la señal que se envía a los procesos seleccionados. Debe ser uno de los especificadores de señal conocidos, como `SIGTERM`, `SIGINT` o `SIGSTOP`. Si se omite, el valor predeterminado es `SIGTERM`.

El valor especial `help` lista los valores conocidos y el programa termina de inmediato. El valor especial `list` lista los valores conocidos junto con los números de señal, y el programa termina de inmediato.

### `--what=`

Selecciona el tipo de recursos de la unidad que se eliminan al invocar el comando `clean`, véase más arriba. Admite `configuration`, `state`, `cache`, `logs`, `runtime` o `fdstore`. Esta opción se puede especificar más de una vez, en cuyo caso se eliminan todos los tipos de recurso indicados. También acepta el valor especial `all` como atajo para especificar los seis tipos. Si no se especifica, el valor predeterminado es la combinación de `cache`, `runtime` y `fdstore`, es decir, los tres tipos que suelen considerarse prescindibles y que se pueden reconstruir en la siguiente invocación. Tenga en cuenta que eliminar explícitamente el tipo `fdstore` solo es útil si la opción `FileDescriptorStorePreserve=` está habilitada, porque, si no, el almacén de descriptores de archivo se limpia automáticamente cuando se detiene la unidad.

*Añadido en la versión 243.*

### `-f`, `--force`

Cuando se usa con `enable`, sobrescribe los enlaces simbólicos existentes que entren en conflicto.

Cuando se usa con `edit`, crea todas las unidades especificadas que aún no existan.

Cuando se usa con `halt`, `poweroff`, `reboot` o `kexec`, ejecuta la operación seleccionada sin cerrar todas las unidades. Sin embargo, se matan por la fuerza todos los procesos y se desmontan todos los sistemas de archivos o se vuelven a montar como solo lectura. Es, por tanto, una opción drástica, pero relativamente segura, para solicitar un reinicio inmediato. Si se especifica `--force` dos veces en estas operaciones (excepto `kexec`), se ejecutan de inmediato, sin finalizar ningún proceso ni desmontar ningún sistema de archivos.

> [!warning] Advertencia
> Especificar `--force` dos veces con cualquiera de estas operaciones puede provocar pérdida de datos.

Tenga en cuenta que, cuando se especifica `--force` dos veces, la operación la ejecuta el propio `systemctl`, sin contactar con el gestor del sistema. Por eso el comando debería funcionar incluso cuando el gestor del sistema ha fallado.

### `--message=`

Cuando se usa con `halt`, `poweroff` o `reboot`, establece un mensaje breve que explica el motivo de la operación. El mensaje se registra en el *log* junto con el mensaje de apagado predeterminado.

*Añadido en la versión 225.*

### `--now`

Cuando se usa con `enable`, las unidades también se inician. Cuando se usa con `disable` o `mask`, las unidades también se detienen. La operación de inicio o detención solo se realiza si la de habilitación o deshabilitación correspondiente ha tenido éxito.

*Añadido en la versión 220.*

### `--root=`

Cuando se usa con `enable`/`disable`/`is-enabled` (y comandos relacionados), usa la ruta raíz especificada para buscar archivos de unidad. Si está presente esta opción, `systemctl` opera directamente sobre el sistema de archivos, en lugar de comunicarse con el *daemon* systemd para realizar los cambios.

### `--image=image`

Admite la ruta de un archivo de imagen de disco o de un nodo de dispositivo de bloques. Si se especifica, todas las operaciones se aplican al sistema de archivos de la imagen indicada. Esta opción es similar a `--root=`, pero trabaja con sistemas de archivos almacenados en imágenes de disco o dispositivos de bloques. La imagen debe contener solo un sistema de archivos, o bien un conjunto de sistemas de archivos en una tabla de particiones GPT que siga la especificación *Discoverable Partitions Specification*[^2]. Para más información sobre las imágenes admitidas, consulte la opción del mismo nombre de `systemd-nspawn(1)`.

*Añadido en la versión 252.*

### `--image-policy=policy`

Admite como argumento una cadena de política de imagen, según `systemd.image-policy(7)`. La política se aplica al trabajar con la imagen de disco especificada con `--image=`, véase más arriba. Si no se especifica, se usa la política `*`, es decir, se usan todos los sistemas de archivos reconocidos de la imagen.

### `--runtime`

Cuando se usa con `enable`, `disable`, `edit` (y comandos relacionados), realiza los cambios solo temporalmente, de modo que se pierden en el siguiente reinicio. Los cambios no se hacen en subdirectorios de `/etc/`, sino en `/run/`, con idénticos efectos inmediatos. Como el contenido de `/run/` se pierde al reiniciar, los cambios también.

Del mismo modo, cuando se usa con `set-property`, realiza los cambios solo temporalmente, de modo que se pierden en el siguiente reinicio.

### `--preset-mode=`

Admite `full` (el predeterminado), `enable-only` o `disable-only`. Cuando se usa con los comandos `preset` o `preset-all`, controla si las unidades se deshabilitan y habilitan según las reglas *preset*, solo se habilitan o solo se deshabilitan.

*Añadido en la versión 215.*

### `-n`, `--lines=`

Cuando se usa con `status`, controla el número de líneas del *journal* que se muestran, contando desde las más recientes. Admite un número entero positivo, o 0 para deshabilitar la salida del *journal*. El valor predeterminado es 10.

### `-o`, `--output=`

Cuando se usa con `status`, controla el formato de las entradas del *journal* que se muestran. Para conocer las opciones disponibles, consulte `journalctl(1)`. El valor predeterminado es `short`.

### `--firmware-setup`

Cuando se usa con el comando `reboot`, `poweroff` o `halt`, indica al *firmware* del sistema que entre en su interfaz de configuración en el siguiente arranque. Tenga en cuenta que esta función no está disponible en todos los sistemas.

*Añadido en la versión 220.*

### `--boot-loader-menu=timeout`

Cuando se usa con el comando `reboot`, `poweroff` o `halt`, indica al cargador de arranque del sistema que muestre su menú en el siguiente arranque. Admite como parámetro un valor de tiempo, que indica el tiempo de espera del menú. Indique cero para deshabilitar el tiempo de espera. Tenga en cuenta que no todos los cargadores de arranque admiten esta función.

*Añadido en la versión 242.*

### `--boot-loader-entry=ID`

Cuando se usa con el comando `reboot`, `poweroff` o `halt`, indica al cargador de arranque del sistema que use una entrada concreta en el siguiente arranque. Admite como argumento el identificador de una entrada del cargador de arranque, o `help` para listar las entradas disponibles. Tenga en cuenta que no todos los cargadores de arranque admiten esta función.

*Añadido en la versión 242.*

### `--reboot-argument=`

Esta opción se usa con `reboot`. El valor es específico de la arquitectura y del *firmware*. Por ejemplo, `recovery` podría servir para iniciar la recuperación del sistema, y `fota`, para iniciar una actualización de *firmware* inalámbrica (*firmware over the air*).

*Añadido en la versión 246.*

### `--plain`

Cuando se usa con `list-dependencies`, `list-units` o `list-machines`, la salida se muestra como una lista en lugar de un árbol, y se omiten los círculos de viñeta.

*Añadido en la versión 203.*

### `--timestamp=`

Cambia el formato de las marcas de tiempo que se muestran. Se pueden usar los siguientes valores:

#### `pretty` (es el predeterminado)

`Day YYYY-MM-DD HH:MM:SS TZ`

*Añadido en la versión 248.*

#### `unix`

`@seconds-since-the-epoch`

*Añadido en la versión 251.*

#### `us`, `μs`

`Day YYYY-MM-DD HH:MM:SS.UUUUUU TZ`

*Añadido en la versión 248.*

#### `utc`

`Day YYYY-MM-DD HH:MM:SS UTC`

*Añadido en la versión 248.*

#### `us+utc`, `μs+utc`

`Day YYYY-MM-DD HH:MM:SS.UUUUUU UTC`

*Añadido en la versión 248.*

La opción `--timestamp=` en sí: *Añadido en la versión 247.*

### `--mkdir`

Cuando se usa con `bind`, crea el archivo o directorio de destino antes de aplicar el *bind mount*. Tenga en cuenta que, aunque el nombre de esta opción sugiere que solo sirve para directorios, también crea el nodo de archivo de destino sobre el que montar si el objeto no es un directorio, sino un archivo normal, un nodo de dispositivo, un *socket* o un FIFO.

*Añadido en la versión 248.*

### `--marked`

Solo se permite con `reload-or-restart`. Pone en cola trabajos de reinicio para todas las unidades que tienen la marca `needs-restart`, y trabajos de recarga para las que tienen la marca `needs-reload`. Si una unidad marcada para recarga no la admite, se pone en cola un reinicio. Estas propiedades se pueden establecer con `set-property Markers=...`.

Salvo que se use `--no-block`, `systemctl` espera a que terminen los trabajos en cola.

*Añadido en la versión 248.*

### `--read-only`

Cuando se usa con `bind`, crea un *bind mount* de solo lectura.

*Añadido en la versión 248.*

### `--drop-in=NAME`

Cuando se usa con `edit`, usa `NAME` como nombre del archivo *drop-in* en lugar de `override.conf`.

*Añadido en la versión 253.*

### `--when=`

Cuando se usa con `halt`, `poweroff`, `reboot` o `kexec`, programa la acción para la marca de tiempo indicada, que debe seguir la sintaxis documentada en la sección «PARSING TIMESTAMPS» de `systemd.time(7)`. En especial, si se indica `show`, se muestra la acción programada actualmente, que se puede cancelar indicando una cadena vacía o `cancel`.

*Añadido en la versión 254.*

### `-H`, `--host=`

Ejecuta la operación de forma remota. Especifique el *hostname* al que conectarse, o un nombre de usuario y un *hostname* separados por `@`. Opcionalmente, al *hostname* se le puede añadir el puerto en el que escucha `ssh`, separado por `:`, y después el nombre de un contenedor, separado por `/`, para conectarse directamente a ese contenedor del *host* especificado. Se usa SSH para comunicarse con la instancia del gestor de la máquina remota. Los nombres de los contenedores se pueden enumerar con `machinectl -H HOST`. Escriba las direcciones IPv6 entre corchetes.

### `-M`, `--machine=`

Ejecuta la operación en un contenedor local. Especifique el nombre del contenedor al que conectarse, precedido opcionalmente del nombre de usuario con el que conectarse y el separador `@`. Si se usa la cadena especial `.host` en lugar del nombre del contenedor, se establece una conexión con el sistema local (útil para conectarse al *bus* de usuario de un usuario concreto: `--user --machine=lennart@.host`). Si no se usa la sintaxis con `@`, la conexión se establece como el usuario `root`. Si se usa, se puede omitir la parte izquierda o la derecha (pero no ambas), y entonces se asumen el nombre del usuario local y `.host`.

### `--no-pager`

No envía la salida a un paginador.

### `--legend=BOOL`

Habilita o deshabilita la leyenda, es decir, las cabeceras de columna y el pie con indicaciones. La leyenda se muestra de forma predeterminada, salvo que se deshabilite con `--quiet` o similar.

### `-h`, `--help`

Muestra un breve texto de ayuda y termina.

### `--version`

Muestra una breve cadena de versión y termina.

## ESTADO DE SALIDA

Si todo va bien, devuelve 0; en caso contrario, un código de error distinto de cero.

`systemctl` usa los códigos de retorno que define LSB, según LSB 3.0.0[^3].

**Tabla 3. Códigos de retorno de LSB**

| Valor | Descripción en LSB | Uso en systemd |
| --- | --- | --- |
| 0 | «el programa está en ejecución o el servicio está bien» | la unidad está activa |
| 1 | «el programa está muerto y existe el archivo PID en `/var/run`» | la unidad *no* ha fallado (lo usa `is-failed`) |
| 2 | «el programa está muerto y existe el archivo de bloqueo en `/var/lock`» | no se usa |
| 3 | «el programa no está en ejecución» | la unidad no está activa |
| 4 | «el estado del programa o servicio es desconocido» | no existe esa unidad |

La correspondencia entre los estados de servicio de LSB y los estados de unidad de systemd es imperfecta, así que es mejor no depender de estos valores de retorno y consultar los estados y subestados concretos de la unidad.

## ENTORNO

### `$SYSTEMD_EDITOR`

Editor que se usa para editar unidades; tiene prioridad sobre `$EDITOR` y `$VISUAL`. Si no están definidas `$SYSTEMD_EDITOR`, `$EDITOR` ni `$VISUAL`, si contienen una cadena vacía o si falla su ejecución, `systemctl` intenta ejecutar editores conocidos en este orden: `editor(1)`, `nano(1)`, `vim(1)`, `vi(1)`.

*Añadido en la versión 218.*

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

## VÉASE TAMBIÉN

`systemd(1)`, [journalctl(1)](journalctl-1.md), `loginctl(1)`, `machinectl(1)`, `systemd.unit(5)`, `systemd.resource-control(5)`, `systemd.special(7)`, `wall(1)`, `systemd.preset(5)`, `systemd.generator(7)`, `glob(7)`

## NOTAS

[^1]: Boot Loader Specification: <https://uapi-group.org/specifications/specs/boot_loader_specification>
[^2]: Discoverable Partitions Specification: <https://uapi-group.org/specifications/specs/discoverable_partitions_specification>
[^3]: LSB 3.0.0: <http://refspecs.linuxbase.org/LSB_3.0.0/LSB-PDA/LSB-PDA/iniscrptact.html>

---

[← su(1)](su-1.md) | [Sección 1](index.md) | [Índice General](../index.md)
