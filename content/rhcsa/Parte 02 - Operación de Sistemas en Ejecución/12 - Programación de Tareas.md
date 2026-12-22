---
title: "Capítulo 12: Programación de Tareas"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 02 - Operación de Sistemas en Ejecución"
chapter: 12
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - cron
  - systemd-timers
---

# Capítulo 12: Programación de Tareas

[← Cap. 11](11%20-%20Trabajo%20con%20Systemd.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 13 →](13%20-%20Configuraci%C3%B3n%20de%20Registros%20%28Logging%29.md)

En este capítulo se tratan los siguientes temas:

- Comprensión de las opciones de programación de tareas en RHEL
- Uso de timers de Systemd
- Configuración de cron para automatizar tareas recurrentes
- Configuración de at para programar tareas futuras

En este capítulo se cubre el siguiente objetivo del examen RHCSA:

- Programar tareas utilizando `at` y `cron`

En un servidor Linux es importante que determinadas tareas se ejecuten en momentos concretos. Esto puede realizarse mediante los servicios `at` y `cron`, que permiten configurar la ejecución de tareas en el futuro. El servicio `at` sirve para ejecutar tareas futuras una sola vez, mientras que el servicio `cron` se utiliza para ejecutar tareas periódicas recurrentes. Además de estos servicios, presentes en todas las versiones anteriores de RHEL, Systemd ofrece unidades de tipo *timer* que pueden utilizarse como alternativa. En este capítulo aprenderás a configurar tanto `cron` y `at` como los *timers* de Systemd.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer todo este capítulo en profundidad o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propio nivel de conocimiento de los temas, lee el capítulo completo. La Tabla 12-1 enumera los apartados principales de este capítulo y las preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes consultar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios “¿Ya sé esto?” y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 12-1** Correspondencia entre secciones y preguntas de «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Comprensión de las opciones de programación de tareas en RHEL | 1 |
| Uso de timers de Systemd | 2–4 |
| Configuración de cron para automatizar tareas recurrentes | 5–8 |
| Configuración de at para programar tareas futuras | 9–10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que1)**. ¿Cuál es la solución predeterminada para programar tareas recurrentes en RHEL 10? ^ch12que1a

- **a**. *Timers* de Systemd
- **b**. cron
- **c**. anacron
- **d**. at

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que2)**. ¿Cómo se configura un *timer* para que se inicie a una hora específica? ^ch12que2a

- **a**. Usando una notación de hora de inicio estilo cron en la sección `[Timer]`.
- **b**. Usando `OnCalendar` en la sección `[Timer]`.
- **c**. Usando `OnTime` en la sección `[Timer]`.
- **d**. Programándolo mediante `cron`.

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que3)**. Quieres que un *timer* se inicie 1 minuto después de arrancar el servicio Systemd. ¿Qué opción utilizas? ^ch12que3a

- **a**. `OnCalendar`
- **b**. `OnUnitActiveSec`
- **c**. `OnBootSec`
- **d**. `OnStartupSec`

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que4)**. Quieres que una unidad de usuario de Systemd se inicie 2 minutos después de que el usuario haya iniciado sesión. ¿Cuál de las siguientes opciones utilizarías? ^ch12que4a

- **a**. `OnCalendar`
- **b**. `OnUserLogin`
- **c**. `OnUserActiveSec`
- **d**. `OnStartupSec`

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que5)**. ¿Cuál de las siguientes expresiones ejecutaría una tarea `cron` el domingo a las 11:00 a. m.? ^ch12que5a

- **a**. `* 11 7 * *`
- **b**. `0 11 * 7 *`
- **c**. `0 11 * * 7`
- **d**. `11 0 * 7 *`

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que6)**. ¿Cuál de las siguientes expresiones lanza una tarea cada 5 minutos de lunes a viernes? ^ch12que6a

- **a**. `*/5 * * * 1-5`
- **b**. `*/5 * 1-5 * *`
- **c**. `0/5 * * * 1-5`
- **d**. `0/5 * 1-5 * *`

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que7)**. ¿Cómo se crea una tarea `cron` para un usuario específico? ^ch12que7a

- **a**. Inicia sesión como ese usuario y escribe **`crontab -e`** para abrir el editor de `cron`.
- **b**. Abre el archivo `crontab` en el directorio personal del usuario y añade lo que quieras añadir.
- **c**. Como root, escribe **`crontab -e username`**.
- **d**. Como root, escribe **`crontab -u username -e`**.

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que8)**. ¿Cuál de las siguientes NO es una forma recomendada de especificar tareas que deban ejecutarse con `cron`? ^ch12que8a

- **a**. Modificar `/etc/crontab`.
- **b**. Colocar las tareas en scripts separados en `/etc/cron.d`.
- **c**. Usar **`crontab -e`** para crear tareas `cron` específicas de usuario.
- **d**. Colocar scripts en `/etc/cron.{hourly|daily|weekly|monthly}` para su ejecución automática.

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que9)**. Después de introducir comandos en la *shell* de `at`, ¿qué comando te permite cerrar la *shell* de `at`? ^ch12que9a

- **a**. Ctrl-V
- **b**. Ctrl-D
- **c**. **`exit`**
- **d**. **`:wq`**

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que10)**. ¿Qué comando te permite ver las tareas `at` actuales programadas para su ejecución? ^ch12que10a

- **a**. **`atrm`**
- **b**. **`atls`**
- **c**. **`atq`**
- **d**. **`at`**

---

## Temas fundamentales

## Comprensión de las opciones de programación de tareas en RHEL

RHEL 10 ofrece diferentes soluciones para programar tareas:

- Los *timers* de Systemd son la solución predeterminada para garantizar que determinadas tareas se inicien en momentos concretos.
- **`cron`** es el servicio programador tradicional (*legacy*). Sigue estando soportado y se encarga de programar algunos servicios.
- **`at`** se utiliza para programar una tarea ocasional de usuario para su ejecución futura.

## Uso de timers de Systemd

Desde su aparición inicial en RHEL 7, Systemd ha ido sustituyendo a muchos servicios. Desde el lanzamiento de RHEL 9, también se encarga de programar tareas. Ahora es el mecanismo principal para hacerlo, lo que significa que si alguna vez intentas averiguar cómo se ejecutan las tareas futuras, deberías considerar primero los *timers* de Systemd.

Un `*[timer](../Ap%C3%A9ndices/Glosario.md#^gloss266)*` de Systemd se utiliza siempre junto con un archivo de servicio, y los nombres deben coincidir. Por ejemplo, el archivo `logrotate.timer` se utiliza para gestionar el archivo `logrotate.service`. La unidad de servicio define *cómo* debe iniciarse el servicio, y el *timer* define *cuándo* se iniciará. Si necesitas que un servicio sea iniciado por un *timer*, habilitas el *timer*, no el servicio. El Ejemplo 12-1 muestra el aspecto del archivo `logrotate.timer`.

**Ejemplo 12-1** Contenido de ejemplo de un *timer*

```ini
[root@server1 system]# systemctl cat logrotate.timer
# /usr/lib/systemd/system/logrotate.timer
[Unit]
Description=Daily rotation of log files
Documentation=man:logrotate(8) man:logrotate.conf(5)

[Timer]
OnCalendar=daily
AccuracySec=1h
Persistent=true

[Install]
WantedBy=timers.target
```

Para definir cómo debe iniciarse el *timer*, la unidad *timer* contiene una sección `[Timer]`. En el código del Ejemplo 12-1 puedes ver que incluye tres opciones:

- **OnCalendar:** Describe cuándo debe ejecutarse el *timer*. En este caso está establecido en `daily`, lo que garantiza una ejecución diaria.
- **AccuracySec:** Indica una ventana de tiempo dentro de la cual debe ejecutarse el *timer*. En el Ejemplo 12-1 está establecido en 1 hora. Si el *timer* debe ejecutarse en un momento más exacto, es habitual asignarle un valor menor. Utiliza `1us` (microsegundo) para obtener la máxima precisión.
- **Persistent:** Un modificador de `OnCalendar=daily` que especifica que la última hora de ejecución debe almacenarse en disco, de modo que la siguiente vez que se ejecute sea exactamente un día después.

En los *timers* de Systemd se pueden utilizar diferentes opciones para indicar cuándo debe iniciarse el servicio asociado. La Tabla 12-2 enumera las opciones más importantes.

> [!important] Tema clave

**Tabla 12-2** Opciones de temporización en los *timers* de Systemd

| Opción | Uso |
| --- | --- |
| `OnActiveSec` | Define un *timer* relativo al momento en que se activa el *timer*. |
| `OnBootSec` | Define un *timer* relativo al momento en que arrancó la máquina. |
| `OnStartupSec` | Especifica un tiempo relativo al momento en que se inició el gestor de servicios. En la mayoría de los casos coincide con `OnBootSec`, pero no cuando se utilizan unidades de usuario de Systemd. |
| `OnUnitActiveSec` | Define un *timer* relativo a la última vez que se activó la unidad que activa el *timer*. |
| `OnCalendar` | Define *timers* basados en expresiones de eventos de calendario, como `daily`. Consulta **`man systemd.time`** para más detalles. |

En el Ejercicio 12-1 aprenderás a explorar cómo se organizan los *timers* de Systemd.

> [!example] Ejercicio 12-1: Uso de timers de Systemd
> 1. Utiliza **`systemctl list-units -t timer`** para mostrar una lista de todos los *timers*.
> 2. Escribe `systemctl list-unit-files logrotate.*`, lo que debería mostrar que existen `logrotate.service` y `logrotate.timer`.
> 3. Introduce **`systemctl cat logrotate.service`** para verificar el contenido del archivo de unidad `logrotate.service`. Observa que no tiene sección `[Install]`.
> 4. Utiliza **`systemctl status logrotate.service`**, que lo mostrará marcado como activado (`triggered`) por `logrotate.timer`.
> 5. Utiliza **`systemctl status logrotate.timer`** para verificar el estado del *timer* relacionado.
> 6. Instala el paquete `sysstat` mediante **`dnf install -y sysstat`**.
> 7. Verifica los archivos de unidad añadidos desde este paquete usando `systemctl list-unit-files sysstat*`.
> 8. Escribe **`systemctl cat sysstat-collect.timer`** para ver qué está haciendo el *timer* `sysstat-collect`. Verás la línea `OnCalendar=*:00/10`, que garantiza su ejecución cada 10 minutos.

## Configuración de cron para automatizar tareas recurrentes

La programación de tareas es habitual en Linux desde hace mucho tiempo, y en el pasado el servicio **[crond](../Ap%C3%A9ndices/Glosario.md#^gloss048)** era la herramienta principal para programar tareas.

El servicio `*crond*` consta de dos componentes principales. El primero es el *daemon* de `cron`, **`crond`**, que en RHEL 10 también se inicia como un servicio de Systemd. Este *daemon* comprueba cada minuto si hay trabajo por hacer. El segundo es la definición de ese trabajo en la configuración de `cron`, que consta de varios archivos que trabajan juntos para proporcionar la información correcta al servicio adecuado en el momento oportuno. En esta sección aprenderás a configurar `cron`.

> [!tip] Consejo para el examen
> Aunque los *timers* de Systemd son ahora la solución predeterminada para ejecutar tareas recurrentes, `cron` sigue disponible. ¡Asegúrate de dominar ambos para prepararte para el examen RHCSA!

### Gestión del servicio crond

El servicio **`crond`** se inicia de forma predeterminada en todo sistema RHEL. Gestionar el servicio **`crond`** en sí es sencillo: no requiere mucha administración. Mientras que otros servicios necesitan recargarse o reiniciarse para activar cambios en su configuración, esto no es necesario con **`crond`**. El *daemon* **`crond`** se despierta cada minuto y revisa su configuración para ver si debe iniciar algo.

Para monitorizar el estado actual del servicio **`crond`**, puedes usar el comando **`systemctl status crond`**. El Ejemplo 12-2 muestra la salida de este comando.

**Ejemplo 12-2** Monitorización del estado actual del servicio `crond`

```bash
[root@localhost ~]# systemctl status crond
• crond.service - Command Scheduler
     Loaded: loaded (/usr/lib/systemd/system/crond.service; enabled;
preset: enabled)
     Active: active (running) since Wed 2025-10-15 13:30:38 EDT; 1h
35min ago
 Invocation: ebeccaa71e594912a8b19883a9d71ad3
   Main PID: 1168 (crond)
      Tasks: 2 (limit: 22704)
     Memory: 1.1M (peak: 3.6M)
        CPU: 23ms
     CGroup: /system.slice/crond.service
              ⊢1168 /usr/sbin/crond -n
              └─7602 /usr/sbin/anacron -s

Oct 15 14:01:01 server2.example.com anacron[7602]: Anacron started on
2025-10-15
Oct 15 14:01:01 server2.example.com anacron[7602]: Will run job 'cron.
daily' in 48 min.
Oct 15 14:01:01 server2.example.com anacron[7602]: Will run job 'cron.
weekly' in 68 min.
Oct 15 14:01:01 server2.example.com anacron[7602]: Will run job 'cron.
monthly' in 88 min.
Oct 15 14:01:01 server2.example.com anacron[7602]: Jobs will be
executed sequentially
Oct 15 14:49:01 server2.example.com anacron[7602]: Job 'cron.daily'
started
Oct 15 14:49:01 server2.example.com anacron[7602]: Job 'cron.daily'
terminated
Oct 15 15:01:01 server2.example.com CROND[8382]: (root) CMD (run-parts
/etc/cron.hourly)
Oct 15 15:01:01 server2.example.com run-parts[8385]: (/etc/cron.
hourly) starting 0anacron
Oct 15 15:01:01 server2.example.com run-parts[8391]: (/etc/cron.
hourly) finished 0anacron
```

La parte más significativa de la salida del comando **`systemctl status crond`** está al principio, donde indica que el servicio `cron` está cargado (`loaded`) y habilitado (`enabled`). El hecho de que el servicio esté habilitado significa que se iniciará automáticamente cada vez que este servidor se reinicie. La última parte de la salida del comando muestra información sobre el estado actual. A través del servicio `journald`, el comando **`systemctl`** puede averiguar qué está ocurriendo exactamente con el servicio **`crond`**.

### Comprensión de la temporización de cron

Al programar servicios mediante `cron`, debes especificar exactamente cuándo deben iniciarse los servicios. En la configuración de `crontab` (que se explica con más detalle en la siguiente sección), utilizas una cadena de tiempo para indicar cuándo deben iniciarse las tareas. La Tabla 12-3 muestra los campos de hora y fecha utilizados (en el orden especificado).

> [!important] Tema clave

**Tabla 12-3** Campos de hora y fecha de `cron`

| Campo | Valores |
| --- | --- |
| minuto | 0–59 |
| hora | 0–23 |
| día del mes | 1–31 |
| mes | 1–12 (o nombres de meses) |
| día de la semana | 0–7 (el domingo es 0 o 7), o nombres de días |

En cualquiera de estos campos puedes utilizar un `*` como comodín para referirte a cualquier valor. Se permiten rangos de números, así como listas y patrones. A continuación se muestran algunos ejemplos:

> [!important] Tema clave

- `* 11 * * *` Cada minuto entre las 11:00 y las 11:59 (probablemente no es lo que quieres)
- `0 11 * * 1-5` Todos los días a las 11:00 a. m. únicamente de lunes a viernes
- `0 7-18 * * 1-5` Cada hora en punto entre las 7:00 a. m. y las 6:00 p. m. de lunes a viernes
- `0 */2 2 12 5` Cada dos horas en punto el 2 de diciembre y todos los viernes de diciembre

> [!tip] Consejo
> No hace falta que memorices todo esto; **`man 5 crontab`** muestra todas las construcciones posibles.

### Gestión de los archivos de configuración de cron

El archivo de configuración principal de `cron` es `/etc/crontab`, pero no modificarás este archivo directamente. No obstante, te ofrece una cómoda visión general de algunas especificaciones de tiempo que pueden utilizarse en `cron`. También establece variables de entorno que emplean los comandos ejecutados a través de `cron` (véase el Ejemplo 12-3). Para realizar modificaciones en las tareas `cron`, existen otras ubicaciones donde deben especificarse dichas tareas.

**Ejemplo 12-3** Contenido de ejemplo de `/etc/crontab`

```bash
[root@server2 ~]# cat /etc/crontab

SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root

# Para más detalles, consulta man 4 crontabs

# Ejemplo de definición de tarea:
# .---------------- minuto (0 - 59)
# | .------------- hora (0 - 23)
# | | .---------- día del mes (1 - 31)
# | | | .------- mes (1 - 12) O jan,feb,mar,apr ...
# | | | | .---- día de la semana (0 - 6) (domingo=0 o 7) O
sun,mon,tue,wed,thu,fri,sat
# | | | | |
# * * * * * usuario comando a ejecutar
```

En lugar de modificar `/etc/crontab`, se utilizan diferentes archivos de configuración de `cron`:

> [!important] Tema clave

- Archivos `cron` en `/etc/cron.d`
- Scripts en `/etc/cron.hourly`, `cron.daily`, `cron.weekly` y `cron.monthly`
- Archivos específicos de usuario que se crean con **`crontab -e`**

En esta sección obtendrás una visión general de estas ubicaciones.

> [!note] Nota
> Si quieres experimentar con el funcionamiento de `cron`, debes dejar un margen de tiempo suficiente para que la tarea se ejecute. El servicio **`crond`** lee su configuración cada minuto, tras lo cual las nuevas tareas pueden programarse para ejecutarse en el minuto siguiente. Por lo tanto, si quieres asegurarte de que tu tarea se ejecute lo más rápido posible, deja un margen de seguridad de tres minutos entre el momento en que guardas la configuración de `cron` y la hora de ejecución.

Para empezar, las tareas `cron` pueden iniciarse para usuarios específicos. Para crear una tarea `cron` específica de un usuario, escribe **`crontab -e`** tras iniciar sesión como ese usuario, o como root escribe **`crontab -e -u username`**. Estas tareas `cron` específicas de usuario son la forma más habitual de programar tareas adicionales mediante `cron`.

Cuando utilizas **`crontab -e`**, se abre el editor predeterminado y se crea un archivo temporal. Después de editar la configuración de `cron`, el archivo temporal se mueve a su ubicación definitiva en el directorio `/var/spool/cron`. En este directorio se crea un archivo para cada usuario. ¡Estos archivos nunca deben editarse directamente! Cuando **`crontab -e`** guarda el archivo, este se activa automáticamente.

Mientras que en los primeros tiempos de RHEL se modificaba directamente el archivo `/etc/crontab`, en RHEL 10 ya no se hace así. Si quieres añadir tareas `cron`, las añades al directorio `/etc/cron.d`. Simplemente coloca un archivo en ese directorio (el nombre exacto no importa realmente) y asegúrate de que cumple la sintaxis de una tarea `cron` típica. En el Ejemplo 12-4 puedes ver un ejemplo del archivo `/etc/cron.d/0hourly`, que se encarga de ejecutar tareas cada hora mediante `cron`.

**Ejemplo 12-4** Ejemplo de tareas `cron` en `/etc/cron.d`

```bash
[root@server1 cron.d]# ls
0hourly
[root@server1 cron.d]# cat 0hourly
# Ejecutar las tareas por hora
SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root
01 * * * * root run-parts /etc/cron.hourly
```

Este ejemplo comienza estableciendo variables de entorno. Estas son las variables de entorno que deben tenerse en cuenta al ejecutar esta tarea en concreto. En la última línea se define la tarea en sí. La primera parte de esta definición especifica cuándo debe ejecutarse la tarea. En este caso, se ejecutará 1 minuto después de cada hora, todos los días del mes, todos los meses y todos los días de la semana. La tarea se ejecutará como el usuario `root`, y la tarea en sí implica el comando **`run-parts`**, que se encarga de ejecutar las tareas `cron` mediante scripts ubicadas en `/etc/cron.hourly`.

La última forma de programar tareas `cron` es a través de los siguientes directorios:

- `/etc/cron.hourly`
- `/etc/cron.daily`
- `/etc/cron.weekly`
- `/etc/cron.monthly`

En estos directorios sueles encontrar scripts (no archivos que cumplan los requisitos de sintaxis de `crontab`) que proceden de paquetes RPM. Al abrir estos scripts, observa que no se incluye ninguna información sobre la hora a la que debe ejecutarse el comando. El motivo es que la hora exacta de ejecución no importa realmente. Lo único que importa es que la tarea se lance una vez por hora, una vez al día, a la semana o al mes, y **[anacron](../Ap%C3%A9ndices/Glosario.md#^gloss006)** se encarga de todo lo demás.

### Comprensión del propósito de anacron

Para garantizar la ejecución periódica de la tarea, `cron` utiliza el servicio `*anacron*`. Este servicio se encarga de iniciar las tareas `cron` por hora, diarias, semanales y mensuales, sin importar a qué hora exacta. Para determinar cómo debe hacerse esto, `anacron` utiliza el archivo `/etc/anacrontab`. El Ejemplo 12-5 muestra el contenido del archivo `/etc/anacrontab`, que se utiliza para especificar cómo deben ejecutarse las tareas de `anacron`.

**Ejemplo 12-5** Configuración de `anacrontab`

```bash
[root@server1 spool]# cat /etc/anacrontab
# /etc/anacrontab: configuration file for anacron

# Consulta anacron(8) y anacrontab(5) para más detalles.

SHELL=/bin/sh
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root
# el retardo aleatorio máximo añadido al retardo base de las tareas
RANDOM_DELAY=45
# las tareas se iniciarán únicamente durante las siguientes horas
START_HOURS_RANGE=3-22

#período en días  retardo en minutos identificador-tarea comando
1       5    cron.daily             nice run-parts  /etc/cron.daily
7       25    cron.weekly            nice run-parts  /etc/cron.weekly
@monthly 45 cron.monthly          nice run-parts  /etc/cron.monthly
```

En `/etc/anacrontab`, las tareas que deben ejecutarse se especifican en líneas que contienen cuatro campos, tal como se muestra en el Ejemplo 12-5. El primer campo especifica la frecuencia de ejecución de la tarea, expresada en días. El segundo campo especifica cuánto tiempo espera `anacron` antes de ejecutar la tarea, seguido del tercer campo que contiene un identificador de tarea. El cuarto campo especifica el comando que debe ejecutarse.

> [!tip] Consejo
> Aunque es útil saber cómo funciona `anacron`, normalmente no es un servicio que se configure directamente. La necesidad de configurar servicios mediante `anacron` queda cubierta por los archivos en `/etc/cron.hourly`, `cron.daily`, `cron.weekly` y `cron.monthly`.

> [!note] Nota
> No resulta sencillo obtener una vista general de las tareas `cron` realmente programadas para su ejecución. No existe un único comando que muestre todas las tareas `cron` programadas actualmente. El comando **`crontab -l`** sí lista las tareas `cron`, pero únicamente para la cuenta de usuario actual.

### Gestión de la seguridad de cron

De forma predeterminada, todos los usuarios pueden introducir tareas `cron`. Es posible limitar qué usuario tiene permiso para programar tareas `cron` utilizando los archivos de configuración `/etc/cron.allow` y `/etc/cron.deny`. Si el archivo `cron.allow` existe, el usuario debe figurar en él para tener permiso para usar `cron`. Si el archivo `cron.deny` existe, el usuario no debe figurar en él para tener permiso para configurar tareas `cron`. Ambos archivos no deben existir en el mismo sistema al mismo tiempo. Si no existe ninguno de los dos archivos, solo `root` puede usar `cron`.

En el Ejercicio 12-2 aplicarás algunos de los fundamentos de `cron` y programarás tareas `cron` utilizando diferentes mecanismos.

> [!example] Ejercicio 12-2: Ejecución de tareas programadas mediante cron
> 1. Abre una *shell* de root. Escribe **`cat /etc/crontab`** para hacerte una idea del contenido del archivo de configuración `/etc/crontab`.
> 2. Escribe **`crontab -e`**. Esto abre una interfaz de editor que de forma predeterminada utiliza **`vi`** como editor. Añade la siguiente línea:
>   ```text
>   0 2 * * 1-5 logger message from root
>   ```
> 3. Usa el comando de **`vi`** **`:wq!`** para cerrar la sesión de edición y guardar los cambios.
> 4. Escribe **`cd /etc/cron.hourly`**. En este directorio, crea un archivo de script con el nombre **`eachhour`** que contenga la siguiente línea:
>   ```text
>   logger This message is written at $(date)
>   ```
> 5. Usa **`chmod +x eachhour`** para hacer que el script sea ejecutable; si no lo haces ejecutable, no funcionará.
> 6. Entra en el directorio `/etc/cron.d` y en este directorio crea un archivo con el nombre **`eachhour`**. Introduce el siguiente contenido en el archivo:
>   ```text
>   11 * * * * root logger This message is written from /etc/cron.d
>   ```
> 7. Guarda las modificaciones en el archivo de configuración y continúa con la siguiente sección. (Para un efecto óptimo, realiza el paso 8 después de un par de horas).
> 8. Después de un par de horas, escribe **`grep written /var/log/messages`** y lee los mensajes para verificar el funcionamiento correcto de `cron`.

## Configuración de at para programar tareas futuras

Mientras que `cron` se utiliza para programar tareas que deben ejecutarse de forma periódica, el servicio `atd` está disponible para servicios que deben ejecutarse una sola vez. En RHEL 10, el servicio `atd` está disponible de forma predeterminada, por lo que todo lo que tienes que hacer es programar las tareas.

Para ejecutar una tarea a través del servicio `atd`, utilizarías el comando **`at`**, seguido de la hora a la que debe ejecutarse la tarea. Puede ser una hora específica, como en **`at 14:00`**, pero también puede ser una indicación temporal como **`at teatime`** o **`at noon`**. Después de escribir esto, se abre la *shell* de `*[at](../Ap%C3%A9ndices/Glosario.md#^gloss011)*`. Desde esta *shell* puedes escribir varios comandos que se ejecutarán a la hora específica indicada. Tras introducir los comandos, pulsa Ctrl-D para salir de la *shell* de `at`.

Después de programar tareas con `at`, puedes usar el comando **`atq`** (*q* de *queue*, cola) para obtener una vista general de todas las tareas programadas actualmente. También es posible eliminar tareas `at` actuales. Para hacerlo, utiliza el comando **`atrm`**, seguido opcionalmente del número de la tarea `at` que quieres eliminar. En el Ejercicio 12-3 aprenderás a trabajar con `at` para programar tareas que se ejecuten a una hora concreta.

> [!tip] Consejo
> El comando **`batch`** funciona como **`at`**, pero es un poco más sofisticado. Al usar **`batch`**, puedes especificar que una tarea se inicie únicamente cuando los parámetros de rendimiento del sistema lo permitan. Normalmente, esto ocurre cuando la carga del sistema es inferior a 0.8. Este valor resulta algo bajo en sistemas modernos con múltiples CPU, razón por la cual el valor de carga puede especificarse manualmente al iniciar **`atd`**, utilizando la opción de línea de comandos **`-l`**. Usa, por ejemplo, **`atd -l 3.0`** para asegurarte de que no se inicie ninguna tarea `batch` cuando la carga del sistema sea superior a 3.0.

> [!example] Ejercicio 12-3: Programación de tareas con at
> 1. Escribe **`systemctl status atd`**. En la línea que comienza por `Loaded:`, este comando debería mostrarte que el servicio está actualmente cargado (`loaded`) y habilitado (`enabled`), lo que significa que está listo para empezar a recibir tareas.
> 2. Escribe **`e`** (o sustitúyelo por cualquier hora cercana al momento en que estés realizando este ejercicio).
> 3. Escribe **`logger message from at`**. Pulsa Ctrl-D para cerrar la *shell* de `at`.
> 4. Escribe **`atq`** para verificar que la tarea efectivamente ha quedado programada.

## Resumen

En este capítulo has aprendido a programar tareas para su ejecución futura. RHEL 10 proporciona tres soluciones para hacerlo: los *timers* de Systemd se han convertido en la solución predeterminada, el servicio tradicional `cron` sigue presente y `at` puede utilizarse para programar tareas diferidas de usuario.

---

## Tareas de preparación para el examen

Como se menciona en la sección «Cómo usar este libro» de la Introducción, dispones de varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 12-4 recoge una referencia de estos temas clave y el número de página en el que se encuentra cada uno.

> [!important] Tema clave

**Tabla 12-4** Temas clave del Capítulo 12

| Elemento de tema clave | Descripción |
| --- | --- |
| Tabla 12-2 | Opciones de temporización en los *timers* de Systemd |
| Tabla 12-3 | Campos de hora y fecha de `cron` |
| Lista | Ejemplos de indicadores de tiempo de `crontab` |
| Lista | Métodos para introducir información en `crontab` |

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[timer](../Ap%C3%A9ndices/Glosario.md#^gloss266)

[crond](../Ap%C3%A9ndices/Glosario.md#^gloss048)

[anacron](../Ap%C3%A9ndices/Glosario.md#^gloss006)

[at](../Ap%C3%A9ndices/Glosario.md#^gloss011)

## Preguntas de repaso

Las preguntas siguientes están diseñadas para ayudarte a poner a prueba tu conocimiento de los conceptos, la terminología y la amplitud de tus conocimientos. Puedes consultar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que-R1)**. ¿Dónde configuras una tarea `cron` que debe ejecutarse una vez cada dos semanas? ^ch12que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que-R2)**. ¿Cómo configuras un servicio para que se inicie 5 minutos después de que haya arrancado el sistema? ^ch12que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que-R3)**. Has habilitado un archivo de unidad de servicio de Systemd para que lo inicie un *timer*, pero no funciona. ¿Qué deberías comprobar? ^ch12que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que-R4)**. ¿Cuál es la forma más sencilla de iniciar un servicio cada 7 horas? ^ch12que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que-R5)**. ¿Cómo asocias un *timer* concreto a un servicio específico? ^ch12que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que-R6)**. ¿Qué comando te permite programar una tarea `cron` para la usuaria `lisa`? ^ch12que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que-R7)**. ¿Cómo especificas que el usuario `boris` nunca tenga permiso para programar tareas mediante `cron`? ^ch12que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que-R8)**. Necesitas asegurarte de que una tarea se ejecute todos los días, incluso si el servidor no está disponible temporalmente a la hora de ejecución. ¿Cómo lo haces? ^ch12que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que-R9)**. ¿Qué servicio debe estar en ejecución para programar tareas `at`? ^ch12que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch12que-R10)**. ¿Qué comando te permite averiguar si hay tareas `at` actuales programadas para su ejecución? ^ch12que-R10a

---

## Laboratorio de fin de capítulo

En este laboratorio de fin de capítulo trabajarás con tareas `at` y con tareas `cron`.

## Laboratorio 12.1

1. Crea una tarea `cron` que realice una actualización de todo el software de tu equipo todas las noches a las 11:00 p. m.
2. Programa el reinicio de tu máquina para mañana a las 3:00 a. m.
3. Utiliza un *timer* de Systemd para iniciar el servicio `vsftpd` cinco minutos después de que haya arrancado el sistema.

---

[← Cap. 11](11%20-%20Trabajo%20con%20Systemd.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 13 →](13%20-%20Configuraci%C3%B3n%20de%20Registros%20%28Logging%29.md)
