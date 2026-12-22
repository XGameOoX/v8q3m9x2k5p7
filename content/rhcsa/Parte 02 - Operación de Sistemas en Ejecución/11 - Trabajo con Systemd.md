---
title: "Capítulo 11: Trabajo con Systemd"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 02 - Operación de Sistemas en Ejecución"
chapter: 11
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - systemd
  - servicios
---

# Capítulo 11: Trabajo con Systemd

[← Cap. 10](10%20-%20Gesti%C3%B3n%20de%20Procesos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 12 →](12%20-%20Programaci%C3%B3n%20de%20Tareas.md)

En este capítulo se tratan los siguientes temas:

- Comprensión de Systemd
- Gestión de units a través de Systemd

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Iniciar, detener y comprobar el estado de los servicios de red
- Iniciar y detener servicios y configurar servicios para que se inicien automáticamente en el arranque

En este capítulo aprenderás sobre Systemd, que es el gestor de sistemas y servicios utilizado en RHEL desde RHEL 7. Descubrirás todo lo que Systemd puede hacer y, tras adquirir una buena comprensión general, aprenderás a trabajar con los servicios de Systemd. Systemd también participa en el arranque del sistema en un estado deseado, denominado *target*. Ese tema se trata en el [Capítulo 17](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque.md), «[Gestión y comprensión del procedimiento de arranque](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque.md)».

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer este capítulo completo en detalle o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de conocimientos de los temas, lee el capítulo completo. La Tabla 11-1 enumera los apartados principales de este capítulo y sus correspondientes preguntas del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 11-1** Correspondencia entre secciones y preguntas de «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Comprensión de Systemd | 1–5 |
| Gestión de units a través de Systemd | 6–10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que1)**. ¿Qué comando muestra todos los archivos de unit de servicio en tu sistema que están cargados actualmente? ^ch11que1a

- **a**. **`systemctl -t service`**
- **b**. **`systemctl -t service --all`**
- **c**. **`systemctl --list-services`**
- **d**. **`systemctl --show-units | grep services`**

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que2)**. ¿Qué afirmación sobre los *wants* de Systemd *no* es cierta? ^ch11que2a

- **a**. Puedes crear *wants* usando el comando **`systemctl enable`**.
- **b**. El *target* al que se aplica un *want* específico es agnóstico respecto a los *wants* asociados.
- **c**. Los *wants* siempre se administran en el directorio `/usr/lib/systemd/system`.
- **d**. Cada servicio sabe a qué *target* quiere añadirse.

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que3)**. ¿Cuál es la mejor solución para evitar conflictos entre *units* incompatibles? ^ch11que3a

- **a**. Nada; los archivos de *unit* tienen definido por sí mismos con qué *units* no son compatibles.
- **b**. Deshabilitar el servicio usando **`systemctl disable`**.
- **c**. Desenmascarar el servicio usando **`systemctl unmask`**.
- **d**. Enmascarar el servicio usando **`systemctl mask`**.

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que4)**. ¿Cuál de los siguientes no es un estado válido para los servicios de Systemd? ^ch11que4a

- **a**. Active(running)
- **b**. Active(exited)
- **c**. Active(waiting)
- **d**. Running(dead)

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que5)**. ¿Cuál de las siguientes afirmaciones *no* es cierta sobre las *socket units*? ^ch11que5a

- **a**. Una *socket unit* requiere una *service unit* con el mismo nombre.
- **b**. Las *socket units* pueden escuchar en puertos y activar servicios únicamente cuando se produce actividad en un puerto.
- **c**. Las *socket units* no pueden contener el nombre del binario asociado que debe iniciarse.
- **d**. Las *socket units* pueden reaccionar ante la actividad en una ruta.

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que6)**. ¿Cuál de los siguientes no es un tipo de *unit* válido en Systemd? ^ch11que6a

- **a**. service
- **b**. udev
- **c**. mount
- **d**. socket

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que7)**. Quieres averiguar qué otras *units* de Systemd tienen dependencias respecto a una *unit* específica. ¿Qué comando usarías? ^ch11que7a

- **a**. **`systemd list-dependencies --reverse`**
- **b**. **`systemctl list-dependencies --reverse`**
- **c**. **`systemctl status my.unit --show-deps`**
- **d**. **`systemd status my.unit --show-deps -r`**

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que8)**. ¿Cómo cambias el editor predeterminado que utiliza Systemd a **`vim`**? ^ch11que8a

- **a**. **`export EDITOR=vim`**
- **b**. **`export SYSTEMD_EDITOR=vim`**
- **c**. **`export EDITOR=//usr/bin/vim`**
- **d**. **`export SYSTEMD_EDITOR=/usr/bin/vim`**

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que9)**. ¿Cuál de las siguientes palabras clave deberías usar para definir una dependencia de Systemd si quieres asegurarte de que el procedimiento de arranque no falle si la dependencia falla? ^ch11que9a

- **a**. Required
- **b**. Requisite
- **c**. Before
- **d**. Wants

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que10)**. ¿Cuál de los siguientes *no* es un comando válido al trabajar con *units* en **`systemctl`**? ^ch11que10a

- **a**. **`systemctl unit start`**
- **b**. **`systemctl status -l unit`**
- **c**. **`systemctl mask unit`**
- **d**. **`systemctl disable unit`**

---

## Temas fundamentales

## Comprensión de Systemd

`*[Systemd](../Ap%C3%A9ndices/Glosario.md#^gloss256)*` es la parte de Red Hat Enterprise Linux responsable de iniciar no solo servicios, sino también una variedad de otros elementos. En este capítulo aprenderás cómo está organizado Systemd y qué elementos se inician desde Systemd.

Para describirlo de forma genérica, el gestor de sistema y servicios Systemd se utiliza para iniciar distintos elementos. A esos elementos se les denomina `*[units](../Ap%C3%A9ndices/Glosario.md#^gloss277)*`. Las *units* pueden ser muchas cosas. Uno de los tipos de *unit* más importantes es el servicio (*service*). Por lo general, los servicios son procesos que proporcionan una funcionalidad específica y permiten conexiones entrantes de clientes externos, como el servicio SSH, el servicio web Apache y muchos más. Aparte de `service`, existen otros tipos de *unit*, como `socket`, `mount` y `target`. Para mostrar una lista de las *units* disponibles, escribe **`systemctl -t help`** (consulta el Ejemplo 11-1).

> [!important] Tema clave

**Ejemplo 11-1** Tipos de *unit* en Systemd

```bash
[root@server1 ~]# systemctl -t help
Available unit types:
service
socket
target
device
mount
automount
swap
timer
path
slice
scope
```

### Comprensión de las ubicaciones de las units de Systemd

La principal ventaja de trabajar con Systemd, en comparación con los métodos anteriores que Red Hat utilizaba para gestionar servicios, es que proporciona una interfaz uniforme para iniciar *units*. Esta interfaz se define en el archivo de *unit*. Los archivos de *unit* pueden encontrarse en tres ubicaciones:

- **`/usr/lib/systemd/system`:** Contiene archivos de *unit* predeterminados que se han instalado desde paquetes RPM. Nunca debes editar estos archivos directamente.
- **`/etc/systemd/system`:** Contiene archivos de *unit* personalizados. También puede contener archivos redactados por un administrador o generados mediante el comando **`systemctl edit`**.
- **`/run/systemd/system`:** Contiene archivos de *unit* que se han generado automáticamente.

Si un archivo de *unit* existe en más de una de estas ubicaciones, las *units* en el directorio `/run` tienen la máxima prioridad y sobrescribirán cualquier configuración definida en otro lugar. Las *units* en `/etc/systemd/system` ocupan el segundo lugar en prioridad y las *units* en `/usr/lib/systemd/system` van en último lugar.

Aparte de estas, los usuarios pueden crear sus propias *units*. Si lo hacen, deben ubicarse en el directorio `~/.config/systemd`. Las *units* de usuario se iniciarán automáticamente cuando el usuario inicie sesión, o al arrancar el sistema cuando se haya habilitado la función *linger* para el usuario mediante **`loginctl enable-linger username`**.

### Comprensión de las service units de Systemd

Probablemente el tipo de *unit* más importante sea la *service unit*. Se utiliza para iniciar procesos. Puedes iniciar cualquier tipo de proceso mediante una *service unit*, incluidos procesos *daemon* y comandos.

El Ejemplo 11-2 muestra un archivo de *service unit*, `vsftpd.service`, para el servicio Very Secure FTP.

**Ejemplo 11-2** Un archivo de *service unit*

```ini
[Unit]
Description=Vsftpd ftp daemon
After=network.target

[Service]
Type=forking
ExecStart=/usr/sbin/vsftpd /etc/vsftpd/vsftpd.conf

[Install]
WantedBy=multi-user.target
```

Puedes ver a partir de este ejemplo de archivo de *unit* que los archivos de *unit* son relativamente fáciles de entender. Los archivos de *service unit* de Systemd suelen constar de las tres secciones siguientes (otros tipos de archivos de *unit* tienen secciones diferentes):

> [!important] Tema clave

- **[Unit]** Describe la *unit* y define dependencias. Esta sección también contiene la importante declaración **After** y, opcionalmente, la declaración **Before**. Estas declaraciones definen dependencias entre distintas *units* y se expresan desde la perspectiva de esta *unit*. La declaración **Before** indica que esta *unit* debe iniciarse antes que la *unit* especificada. La declaración **After** indica que esta *unit* debe iniciarse después de la *unit* especificada.
- **[Service]** Describe cómo iniciar y detener el servicio y solicitar el estado del servicio. Normalmente, encontrarás una línea `ExecStart`, que indica cómo iniciar la *unit*, o una línea `ExecStop`, que indica cómo detener la *unit*. Ten en cuenta la opción **Type**, que se utiliza para especificar cómo debe iniciarse el proceso. El tipo **forking** suele usarse en procesos *daemon*, pero también puedes emplear otros tipos, como **oneshot** y **simple**, que iniciarán cualquier comando desde una *unit* de Systemd. Consulta **`man 5 systemd.service`** para más detalles.
- **[Install]** Indica en qué *target* debe iniciarse esta *unit*. La sección «Comprensión de las target units de Systemd», un poco más adelante en este capítulo, explica cómo trabajar con *targets*. Esta sección es opcional, pero las *units* que no tengan una sección `[Install]` no pueden iniciarse automáticamente.

### Comprensión de las mount units de Systemd

Una *mount unit* especifica cómo puede montarse un sistema de archivos en un directorio concreto. Las *mount units* son una alternativa para montar sistemas de archivos a través de `/etc/fstab`; aprenderás más sobre ello en el [Capítulo 14](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md), «[Gestión de almacenamiento](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md)». El Ejemplo 11-3 muestra un archivo de *mount unit*, `tmp.mount`. En este ejemplo, observa que se utiliza el comando **`systemctl cat`** para mostrar el contenido de la *unit*. Al usar este comando, no solo ves el contenido del archivo principal de la *unit*, sino también las modificaciones que se le hayan realizado, las cuales pueden estar almacenadas en archivos *drop-in* separados.

**Ejemplo 11-3** Un archivo de *mount unit*

```ini
root@server2:~# systemctl cat tmp.mount
# /usr/lib/systemd/system/tmp.mount
…

[Unit]
Description=Temporary Directory /tmp
Documentation=https://systemd.io/TEMPORARY_DIRECTORIES
Documentation=man:file-hierarchy(7)
Documentation=https://systemd.io/API_FILE_SYSTEMS
ConditionPathIsSymbolicLink=!/tmp
DefaultDependencies=no
Conflicts=umount.target
Before=local-fs.target umount.target
After=swap.target

[Mount]
What=tmpfs
Where=/tmp
Type=tmpfs
Options=mode=1777,strictatime,nosuid,nodev,size=50%%,nr_inodes=1m

# Hacer que 'systemctl enable tmp.mount' funcione:
[Install]
WantedBy=local-fs.target
```

Las secciones del archivo de *unit* `tmp.mount` en el Ejemplo 11-3 muestran algunas opciones de configuración adicionales interesantes:

- **[Unit]** La declaración **Conflicts** enumera las *units* que no pueden utilizarse junto con esta *unit*. Puedes utilizar esta declaración para *units* mutuamente excluyentes.
- **[Mount]** Esta sección define exactamente dónde debe realizarse el montaje. Aquí ves los argumentos que suelen usarse en cualquier comando **`mount`**.

### Comprensión de las socket units de Systemd

Otro tipo de *unit* interesante de analizar es el *socket*. Un *socket* crea un método para que las aplicaciones se comuniquen entre sí. Un *socket* puede definirse como un archivo, pero también como un puerto en el que Systemd escuchará las conexiones entrantes. De ese modo, un servicio no tiene que ejecutarse continuamente, sino que solo se iniciará si llega una conexión al *socket* especificado. Cockpit es un ejemplo de un servicio que, de forma predeterminada, se inicia mediante un *socket*.

Todo *socket* necesita un archivo de servicio correspondiente. El Ejemplo 11-4 muestra qué aspecto tiene el archivo `cockpit.socket`; observa que este archivo requiere un archivo de servicio llamado `cockpit.service`.

**Ejemplo 11-4** Un archivo de *socket unit*

```ini
[Unit]
Description=Cockpit Web Service Socket
Documentation=man:cockpit-ws(8)
Wants=cockpit-motd.service
[Socket]
ListenStream=9090
ExecStartPost=-/usr/share/cockpit/motd/update-motd ''localhost
ExecStartPost=-/bin/ln -snf active.motd /run/cockpit/motd
ExecStopPost=-/bin/ln -snf /usr/share/cockpit/motd/inactive.motd /run/
  cockpit/motd

[Install]
WantedBy=sockets.target
```

La opción importante en el Ejemplo 11-4 es **ListenStream**. Esta opción define el puerto TCP en el que Systemd debe escuchar las conexiones entrantes. También se pueden crear *sockets* para puertos UDP, en cuyo caso usarías **ListenDatagram** en lugar de **ListenStream**.

Cuando los servicios de Systemd se inician mediante un *socket*, lo verás en el parámetro `TriggeredBy` que se muestra al ejecutar **`systemctl show`** sobre el servicio. El Ejemplo 11-5 muestra cómo se ve esto para la *unit* `cockpit.service`.

**Ejemplo 11-5** **`systemctl status`** en servicios activados por un *socket*

```bash
root@server2:~# systemctl status cockpit.service
○ cockpit.service - Cockpit Web Service
     Loaded: loaded (/usr/lib/systemd/system/cockpit.service; static)
     Active: inactive (dead)
TriggeredBy: • cockpit.socket
       Docs: man:cockpit-ws(8)
```

### Comprensión de las target units de Systemd

> [!important] Tema clave

Los archivos de *unit* se utilizan para construir la funcionalidad necesaria en tu servidor. Para hacer posible cargarlos en el orden correcto y en el momento adecuado, se utiliza un tipo específico de *unit*: la *target unit*. Una definición sencilla de una `*[target](../Ap%C3%A9ndices/Glosario.md#^gloss260)*` *unit* es «un grupo de units». Algunos *targets* se utilizan para definir el estado en el que debe iniciarse un servidor. Estos *targets* utilizan la directiva `AllowIsolate=yes` en su configuración.

Otros *targets* son simplemente un grupo de servicios que facilitan la gestión no solo de *units* individuales, sino también de todas las *units* necesarias para obtener una funcionalidad específica. `printer.target` es un ejemplo de este tipo de *target*; puedes usarlo para iniciar o detener fácilmente todas las *units* necesarias para habilitar la impresión en un sistema.

Los propios *targets* pueden tener dependencias respecto a otros *targets*. Estas dependencias se definen en la *target unit*. Un ejemplo de esta relación de dependencia es `basic.target`. Este *target* define todas las *units* que siempre deben iniciarse. Puedes usar el comando **`systemctl list-dependencies`** para obtener una vista general de las dependencias existentes.

El Ejemplo 11-6 muestra la definición de un archivo de *target unit*, `multi-user.target`, que define el estado operativo normal de un servidor RHEL.

**Ejemplo 11-6** Un archivo de *target unit*

```ini
[Unit]
Description=Multi-User System
Documentation=man:systemd.special(7)
Requires=basic.target
Conflicts=rescue.service rescue.target
After=basic.target rescue.service rescue.target
AllowIsolate=yes
```

Puedes ver que, por sí sola, la *target unit* no contiene ninguna información sobre las *units* que debe iniciar. Solo define qué requiere y con qué servicios y *targets* no puede coexistir. También define el orden de carga usando la declaración **After** en la sección `[Unit]`. El archivo del *target* no contiene ninguna información sobre las *units* que deben incluirse; eso se define en la sección `[Install]` de los distintos archivos de *unit*.

Cuando los administradores utilizan el comando **`systemctl enable`** para asegurarse de que una *unit* se inicie automáticamente durante el arranque, se consulta la sección `[Install]` de esa *unit* para determinar a qué *target* debe añadirse.

Cuando añades una *unit* a un *target*, internamente se crea un *symbolic link* en el directorio `wants` del *target* dentro de `/etc/systemd/system`. Si, por ejemplo, habilitas el servicio `vsftpd` para que se inicie automáticamente, comprobarás que se añade un *symbolic link* `/etc/systemd/system/multi-user.target/wants/vsftpd.service` que apunta al archivo de *unit* en `/usr/lib/systemd/system/vsftpd.service`, garantizando así que la *unit* se inicie automáticamente. En la terminología de Systemd, este *symbolic link* se conoce como un `*[want](../Ap%C3%A9ndices/Glosario.md#^gloss291)*`, porque define lo que el *target* quiere iniciar cuando se procesa.

## Gestión de units a través de Systemd

Gestionar el estado actual de las *units* de Systemd es una tarea importante para los administradores de RHEL. Gestionar *units* significa no solo administrar su estado actual, sino también cambiar las opciones utilizadas por las distintas *units*.

La gestión de *units* de Systemd comienza por iniciar y detener *units*. Esto se hace cómodamente mediante los comandos **`systemctl start`** y **`systemctl stop`**. En el Ejercicio 11-1 iniciarás, detendrás y gestionarás una *unit*. Después de configurar una *unit* para que pueda iniciarse sin problemas, debes asegurarte de que se reinicie automáticamente al reiniciar el sistema. Esto se hace habilitando o deshabilitando la *unit*.

> [!tip] Consejo
> El comando **`systemctl`** tiene un gran número de opciones, lo que puede parecer abrumador a primera vista, pero no hay motivo para agobiarse. Solo asegúrate de que el paquete **`bash-completion`** esté instalado y utiliza el autocompletado con Tab en el comando **`systemctl`**, lo que te dará fácil acceso a todas las opciones disponibles.

> [!important] Tema clave

> [!example] Ejercicio 11-1: Gestión de units con systemctl
> 1. Desde una *shell* de root, escribe **`dnf -y install vsftpd`** para instalar el servicio Very Secure FTP.
> 2. Escribe **`systemctl start vsftpd`** para activar el servidor FTP en tu máquina.
> 3. Escribe **`systemctl status vsftpd`** para obtener una salida como la que se muestra en el Ejemplo 11-7, donde puedes ver que el servicio `vsftpd` está operativo actualmente. En la línea `Loaded`, también puedes ver que el servicio está actualmente deshabilitado (`disabled`), lo que significa que no se activará tras un reinicio del sistema. El `vendor preset` también aparece como `disabled`, lo que indica que, de forma predeterminada, tras la instalación esta *unit* no se habilitará automáticamente.
> 4. Escribe **`systemctl enable vsftpd`** para crear un *symbolic link* en el directorio `wants` del *target* multiusuario y garantizar así que el servicio se inicie automáticamente tras un reinicio.
> 5. Escribe **`systemctl status vsftpd`** de nuevo. Verás que el archivo de *unit* ha pasado de estar deshabilitado (`disabled`) a habilitado (`enabled`).

**Ejemplo 11-7** Solicitud del estado actual de una *unit* con **`systemctl status`**

```bash
root@server2:~# systemctl status vsftpd
• vsftpd.service - Vsftpd ftp daemon
      Loaded: loaded (/usr/lib/systemd/system/vsftpd.service; enabled;
preset: disabled)
      Active: active (running) since Wed 2025-10-15 14:41:51 EDT; 6s
ago
  Invocation: 81ca156de7734b729b2557528cd7f7f1
     Process: 8157 ExecStart=/usr/sbin/vsftpd /etc/vsftpd/vsftpd.conf
(code=exited, status=0/SUCCESS)
    Main PID: 8158 (vsftpd)
       Tasks: 1 (limit: 22704)
      Memory: 700K (peak: 1.1M)
         CPU: 2ms
      CGroup: /system.slice/vsftpd.service
              └─8158 /usr/sbin/vsftpd /etc/vsftpd/vsftpd.conf

Oct 15 14:41:51 server2.example.com systemd[1]: Starting vsftpd.
service - Vsftpd ftp daemon...
Oct 15 14:41:51 server2.example.com systemd[1]: Started vsftpd.service
- Vsftpd ftp daemon.
```

Al consultar el estado actual de una *unit* de Systemd como en el Ejemplo 11-7, puedes ver distintos tipos de información sobre ella. La Tabla 11-2 muestra los diferentes tipos de información que puedes obtener sobre los archivos de *unit* al utilizar el comando **`systemctl status`**.

**Tabla 11-2** Resumen de estados de Systemd

| Estado | Descripción |
| --- | --- |
| Loaded | El archivo de *unit* ha sido procesado y la *unit* está activa. |
| Active(running) | La *unit* se está ejecutando con uno o más procesos activos. |
| Active(exited) | La *unit* ha completado correctamente una ejecución única. |
| Active(waiting) | La *unit* se está ejecutando y esperando un evento. |
| Inactive(dead) | La *unit* no se está ejecutando. |
| Enabled | La *unit* se iniciará en el momento del arranque. |
| Disabled | La *unit* no se iniciará en el momento del arranque. |
| Static | La *unit* no puede habilitarse, pero otra *unit* puede iniciarla automáticamente. |

Como administrador, a menudo también necesitas obtener una vista general del estado actual de los archivos de *unit* de Systemd. Distintos comandos, algunos de los cuales se muestran en la Tabla 11-3, pueden ayudarte a obtener esa información.

> [!important] Tema clave

**Tabla 11-3** Comandos de vista general de *units* de **`systemctl`**

| Comando | Descripción |
| --- | --- |
| **`systemctl -t service`** | Muestra únicamente *service units* |
| **`systemctl list-units -t service`** | Muestra todas las *service units* activas (mismo resultado que el comando anterior) |
| **`systemctl list-units -t service --all`** | Muestra tanto las *service units* inactivas como las activas |
| **`systemctl --failed -t service`** | Muestra todos los servicios que han fallado |
| **`systemctl status -l some.service`** | Muestra información detallada del estado de servicios específicos |

#### Gestión de dependencias

En general, existen dos formas de gestionar dependencias con Systemd:

- Los tipos de *unit* como `socket`, `timer` y `path` están directamente relacionados con una *service unit*. Systemd puede establecer la conexión porque la primera parte del nombre es la misma: `cockpit.socket` funciona con `cockpit.service`. Acceder a cualquiera de estos tipos de *unit* activará automáticamente el tipo de servicio correspondiente.
- Las dependencias pueden definirse dentro de la *unit*, utilizando palabras clave como **Requires, Requisite, After** y **Before**.

Como administrador, puedes solicitar una lista de las dependencias de una *unit*. Escribe **`systemctl list-dependencies`** seguido del nombre de una *unit* para averiguar qué dependencias tiene; añade la opción **`--reverse`** para saber qué *units* requieren que esta *unit* se inicie. El Ejemplo 11-8 muestra un ejemplo de este comando.

**Ejemplo 11-8** Visualización de dependencias de una *unit*

```bash
[root@server1 ~]# systemctl list-dependencies vsftpd

vsftpd.service
└─system.slice
└─basic.target
  ⊢alsa-restore.service
  ⊢alsa-state.service
  ⊢firewalld.service
  ⊢microcode.service
  ⊢rhel-autorelabel-mark.service
  ⊢rhel-autorelabel.service
  ⊢rhel-configure.service
  ⊢rhel-dmesg.service
  ⊢rhel-loadmodules.service
  ⊢paths.target
  ⊢slices.target
  │ ⊢-.slice
  │ ⊢system.slice
  ⊢sockets.target
  │ ⊢avahi-daemon.socket
  │ ⊢cups.socket
  │ ⊢dbus.socket
  │ ⊢dm-event.socket
  │ ⊢iscsid.socket
  │ ⊢iscsiuio.socket
  │ ⊢lvm2-lvmetad.socket
  │ ⊢rpcbind.socket
  │ ⊢systemd-initctl.socket
  │ ⊢systemd-journald.socket
  │ ⊢systemd-shutdownd.socket
  │ ⊢systemd-udevd-control.socket
  │ ⊢systemd-udevd-kernel.socket
  ⊢sysinit.target
  │ ⊢dev-hugepages.mount
  │ ⊢dev-mqueue.mount
  │ ⊢dmraid-activation.service
  │ ⊢iscsi.service
```

Para garantizar una gestión precisa de dependencias, puedes usar distintas directivas en la sección `[Unit]` de una *unit*:

- **Requires:** Si esta *unit* se carga, las *units* listadas aquí también se cargarán. Si alguna de las otras *units* se desactiva, esta *unit* también se desactivará.
- **Requisite:** Si la *unit* listada aquí no está ya cargada, esta *unit* fallará.
- **Wants:** Esta *unit* quiere cargar las *units* listadas aquí, pero no fallará si alguna de las *units* listadas falla.
- **Before:** Esta *unit* se iniciará antes de la *unit* especificada con **Before**.
- **After:** Esta *unit* se iniciará después de la *unit* especificada con **After**.

En el próximo Ejercicio 11-2 aprenderás a utilizar estas opciones para gestionar relaciones de dependencia entre *units*.

#### Gestión de directivas de unit

Al trabajar con archivos de *unit* de Systemd, corres el riesgo de sentirte abrumado por sus numerosas opciones, que en Systemd se denominan `*[directivas](../Ap%C3%A9ndices/Glosario.md#^gloss057)*`. Cada archivo de *unit* puede configurarse con distintas directivas. Para averiguar qué directivas están disponibles para una *unit* específica, utiliza el comando **`systemctl show`**. Por ejemplo, el comando **`systemctl show sshd.service`** muestra todas las directivas de Systemd que pueden configurarse en la *unit* `sshd.service`, incluidos sus valores predeterminados actuales. El Ejemplo 11-9 muestra la salida parcial de este comando.

**Ejemplo 11-9** Visualización de opciones disponibles con **`systemctl show`**

```bash
root@server2:~# systemctl show sshd.service | head -20
Type=notify
ExitType=main
Restart=on-failure
RestartMode=normal
NotifyAccess=main
RestartUSec=42s
RestartSteps=0
RestartMaxDelayUSec=infinity
RestartUSecNext=42s
TimeoutStartUSec=1min 30s
TimeoutStopUSec=1min 30s
TimeoutAbortUSec=1min 30s
TimeoutStartFailureMode=terminate
TimeoutStopFailureMode=terminate
RuntimeMaxUSec=infinity
RuntimeRandomizedExtraUSec=0
WatchdogUSec=0
WatchdogTimestampMonotonic=0
RootDirectoryStartOnly=no
RemainAfterExit=no
```

Para obtener más información sobre directivas específicas, puedes usar **`man systemd.directives`**. Esta página del manual muestra una lista de todas las directivas, incluida la página del manual que debes consultar para obtener más información.

Al modificar archivos de *unit* para aplicar directivas, debes asegurarte de que los cambios se escriban en `/etc/systemd/system`, que es la ubicación donde deben crearse los archivos de *unit* personalizados.

La forma recomendada de hacerlo es usar el comando **`systemctl edit`**. Este comando abre un editor y podrás añadir tus modificaciones en la parte indicada en la zona superior de la pantalla del editor. La Figura 11-1 muestra el aspecto que tiene esto en el editor predeterminado **`nano`**.

![Figura 11-1 Modificación de directivas de Systemd con systemctl edit](../assets/11fig01.jpg)

***Figura 11-1** Modificación de directivas de Systemd con **`systemctl edit`***

El comando **`systemctl edit`** crea un subdirectorio en `/etc/systemd/system` para el servicio que estás editando y escribe la configuración modificada en archivos *drop-in* dentro de este directorio. Por ejemplo, si usas **`systemctl edit sshd.service`**, obtienes un directorio llamado `/etc/systemd/systemd/sshd.service.d` en el que se crea un archivo llamado `override.conf`. Todos los ajustes aplicados en este archivo sobrescriben cualquier configuración existente en el archivo de servicio en `/usr/lib/systemd/system`. Puedes usar **`systemctl cat`** sobre cualquier *unit* de Systemd para ver el contenido del archivo de configuración principal, así como todos los archivos *drop-in* efectivos para esa *unit* (consulta el Ejemplo 11-10). En el Ejercicio 11-2 aprenderás a aplicar cambios a *units* de Systemd.

> [!tip] Consejo
> De forma predeterminada, Systemd utiliza el editor **`nano`**. No a todo el mundo le gusta demasiado (incluido a mí). Si quieres que se utilice **`vim`** en lugar de **`nano`**, edita el archivo `/root/.bash_profile` para incluir la siguiente línea: **`export SYSTEMD_EDITOR="/usr/bin/vim"`** y añade esta línea al archivo `~/.bashrc`. Después de volver a iniciar sesión, **`vim`** se usará como editor predeterminado. Si prefieres usar `/bin/vim` como editor predeterminado para todos los comandos que requieran un editor externo (incluido `systemctl`), también puedes incluir **`export EDITOR="/usr/bin/vim"`** en su lugar.

**Ejemplo 11-10** Visualización de la configuración de una *unit* con **`systemctl cat`**

```ini
root@server2:~# systemctl cat vsftpd.service
# /usr/lib/systemd/system/vsftpd.service
[Unit]
Description=Vsftpd ftp daemon
After=network-online.target

[Service]
Type=forking
ExecStart=/usr/sbin/vsftpd /etc/vsftpd/vsftpd.conf

[Install]
WantedBy=multi-user.target

# /etc/systemd/system/vsftpd.service.d/override.conf
[Service]
Restart=on-failure
RestartSec=42s
```

> [!example] Ejercicio 11-2: Cambio de configuración de una unit
> 1. Desde una *shell* de root, escribe **`dnf -y install httpd`** para instalar el paquete del servidor web Apache.
> 2. Utiliza **`systemctl cat httpd.service`** para mostrar la configuración actual del archivo de *unit* que inicia el servidor web Apache.
> 3. Escribe **`systemctl show httpd.service`** para obtener una vista general de las directivas disponibles para este archivo de *unit*.
> 4. Escribe **`export SYSTEMD_EDITOR=/usr/bin/vim`** para asegurarte de utilizar **`vim`** como editor predeterminado durante esta sesión. (Opcionalmente, añade esta línea a `~/.bashrc` para hacerla persistente).
> 5. Utiliza **`systemctl edit httpd.service`** para cambiar la configuración predeterminada y añade una sección `[Service]` que incluya las líneas **`Restart=always`** y **`RestartSec=5s`**.
> 6. Introduce **`systemctl daemon-reload`** para asegurarte de que Systemd cargue la nueva configuración.
> 7. Escribe **`systemctl start httpd`** para iniciar el servicio `httpd` y **`systemctl status httpd`** para verificar que el servicio `httpd` esté efectivamente en ejecución.
> 8. Utiliza **`killall httpd`** para matar el proceso `httpd`.
> 9. Escribe **`systemctl status httpd`** y luego repite tras 5 segundos. Observarás que el proceso `httpd` se reinicia automáticamente.

## Resumen

En este capítulo has aprendido a trabajar con Systemd. Has visto cómo gestionar el estado de los servicios de Systemd y cómo cambiar distintas opciones en Systemd. En el próximo capítulo aprenderás a programar tareas utilizando los servicios `cron` y `at`.

---

## Tareas de preparación para el examen

Como se menciona en la sección «Cómo usar este libro» de la Introducción, dispones de varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 11-4 ofrece una referencia de estos temas clave y los números de página donde se encuentra cada uno.

> [!important] Tema clave

**Tabla 11-4** Temas clave del Capítulo 11

| Elemento de tema clave | Descripción | Número de página |
| --- | --- | --- |
| Ejemplo 11-1 | Tipos de *unit* en Systemd | 252 |
| Lista | Tres secciones de un archivo de *unit* de Systemd | 254 |
| Sección | Comprensión de las *target units* de Systemd | 256 |
| Ejercicio 11-1 | Gestión de *units* con **`systemctl`** | 258 |
| Tabla 11-3 | Comandos de vista general de *units* de **`systemctl`** | 260 |

## Completa las tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección de este capítulo, y completa de memoria las tablas y listas. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de respuestas de las tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completadas para comprobar tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[Systemd](../Ap%C3%A9ndices/Glosario.md#^gloss256)

[unit](../Ap%C3%A9ndices/Glosario.md#^gloss277)

[target](../Ap%C3%A9ndices/Glosario.md#^gloss260)

[want](../Ap%C3%A9ndices/Glosario.md#^gloss291)

[directiva](../Ap%C3%A9ndices/Glosario.md#^gloss057)

## Preguntas de repaso

Las preguntas siguientes están pensadas para ayudarte a poner a prueba tu conocimiento de los conceptos y la terminología, así como la amplitud de tus conocimientos. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que-R1)**. ¿Qué es una *unit*? ^ch11que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que-R2)**. ¿Qué comando deberías utilizar para mostrar todas las *service units* que están cargadas actualmente? ^ch11que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que-R3)**. ¿Cómo creas un *want* para un servicio? ^ch11que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que-R4)**. ¿Cómo cambias el editor predeterminado para **`systemctl`**? ^ch11que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que-R5)**. ¿Qué directorio contiene los archivos de *unit* personalizados de Systemd? ^ch11que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que-R6)**. ¿Qué debes incluir para asegurarte de que un archivo de *unit* cargue automáticamente otro archivo de *unit*? ^ch11que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que-R7)**. ¿Qué comando muestra las opciones de configuración disponibles para la *unit* `httpd.service`? ^ch11que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que-R8)**. ¿Qué comando muestra todas las dependencias de una *unit* específica? ^ch11que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que-R9)**. ¿Qué significa que **`systemctl status`** muestre que una *unit* está `dead`? ^ch11que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch11que-R10)**. ¿Cómo creas un archivo *override* de Systemd? ^ch11que-R10a

---

## Laboratorio de fin de capítulo

Ahora ya has aprendido a trabajar con Systemd. Antes de continuar, es una buena idea realizar un laboratorio que te ayude a asegurarte de que sabes aplicar las habilidades que has adquirido en este capítulo.

## Laboratorio 11.1

1. Instala los servicios `vsftpd` y `httpd`.
2. Establece **`vim`** como el editor predeterminado de **`systemctl`**.
3. Edita el archivo de *unit* `httpd.service` de modo que iniciar `httpd` siempre inicie automáticamente `vsftpd`. Edita el servicio `httpd` de modo que, tras un fallo, vuelva a iniciarse automáticamente en 10 segundos.
4. Asegúrate de que ambos servicios se inicien automáticamente durante el arranque.

---

[← Cap. 10](10%20-%20Gesti%C3%B3n%20de%20Procesos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 12 →](12%20-%20Programaci%C3%B3n%20de%20Tareas.md)
