---
title: "Capítulo 17: Gestión y Comprensión del Procedimiento de Arranque"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 03 - Tareas Avanzadas de Administración del Sistema"
chapter: 17
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - arranque
  - grub2
  - systemd
---

# Capítulo 17: Gestión y Comprensión del Procedimiento de Arranque

[← Cap. 16](16%20-%20Gesti%C3%B3n%20B%C3%A1sica%20del%20Kernel.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 18 →](18%20-%20Habilidades%20Esenciales%20de%20Resoluci%C3%B3n%20de%20Problemas.md)

En este capítulo se tratan los siguientes temas:

- Gestión de targets de Systemd
- Trabajo con GRUB 2

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Configurar sistemas para que arranquen automáticamente en un target específico
- Modificar el boot loader del sistema

En este capítulo aprenderá cómo se organiza el procedimiento de arranque en Red Hat Enterprise Linux. En la primera parte, conocerá los targets de Systemd y cómo puede utilizarlos para arrancar su sistema Linux en un estado específico. En la segunda parte, se analiza GRUB 2 y cómo aplicar cambios al boot loader GRUB 2. La resolución de problemas no forma parte de este capítulo; se aborda en el [Capítulo 18](18%20-%20Habilidades%20Esenciales%20de%20Resoluci%C3%B3n%20de%20Problemas.md), «[Habilidades esenciales de resolución de problemas](18%20-%20Habilidades%20Esenciales%20de%20Resoluci%C3%B3n%20de%20Problemas.md)».

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» le permite evaluar si debe leer todo este capítulo en profundidad o pasar directamente a la sección «Tareas de preparación para el examen». Si tiene dudas sobre sus respuestas a estas preguntas o sobre su propia evaluación de conocimientos de los temas, lea el capítulo completo. La Tabla 17-1 enumera los apartados principales de este capítulo y las preguntas correspondientes del cuestionario «¿Ya sé esto?». Puede consultar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 17-1** Correspondencia entre secciones de Temas fundamentales y preguntas de «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Gestión de targets de Systemd | 1–7 |
| Trabajo con GRUB 2 | 8–10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que1)**. ¿Cuál de las siguientes es la forma más eficiente de definir un want del sistema? ^ch17que1a

- **a**. Utilizar el comando **`systemctl enable`**.
- **b**. Definir el want en la sección `[Service]` del archivo de unit.
- **c**. Crear un symbolic link en el directorio `/usr/lib/system/system`.
- **d**. Crear un symbolic link en el directorio `wants` de la unit dentro del directorio `/etc/system/system`.

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que2)**. ¿Qué target se considera el target normal para el arranque de servidores? ^ch17que2a

- **a**. `graphical.target`
- **b**. `server.target`
- **c**. `multi-user.target`
- **d**. `default.target`

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que3)**. ¿Cuál de los siguientes *no* es un ejemplo de target de Systemd? ^ch17que3a

- **a**. `rescue.target`
- **b**. `restart.target`
- **c**. `multi-user.target`
- **d**. `graphical.target`

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que4)**. ¿Dónde se define en qué target debe iniciarse una unit cuando se habilita? ^ch17que4a

- **a**. En el archivo de unit del target
- **b**. En el directorio `wants`
- **c**. En el archivo `systemctl.conf`
- **d**. En la sección `[Install]` del archivo de unit

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que5)**. Para permitir que los targets puedan aislarse, se necesita una directiva específica en el archivo de unit del target. ¿Cuál de las siguientes describe esa directiva? ^ch17que5a

- **a**. `AllowIsolate`
- **b**. `Isolate`
- **c**. `SetIsolate`
- **d**. `Isolated`

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que6)**. Un administrador quiere cambiar el `multi-user.target` actual a `rescue.target`. ¿Qué debe hacer el administrador? ^ch17que6a

- **a**. Utilizar el comando **`systemctl isolate rescue.target`**.
- **b**. Utilizar el comando **`systemctl start rescue.target`**.
- **c**. Reiniciar el sistema y, desde el prompt de arranque de GRUB, especificar que debe iniciarse `rescue.target`.
- **d**. Utilizar el comando **`systemctl enable rescue.target --now`**.

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que7)**. ¿A qué runlevel heredado de System V corresponde `multi-user.target`? ^ch17que7a

- **a**. 2
- **b**. 3
- **c**. 4
- **d**. 5

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que8)**. ¿Cuál es el nombre del archivo donde debe aplicar los cambios a la configuración de GRUB 2? ^ch17que8a

- **a**. `/boot/grub/menu.lst`
- **b**. `/boot/grub2/grub.cfg`
- **c**. `/etc/sysconfig/grub`
- **d**. `/etc/default/grub`

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que9)**. Después de aplicar cambios a la configuración de GRUB 2, necesita escribir esos cambios. ¿Cuál de los siguientes comandos lo hará por usted? ^ch17que9a

- **a**. **`grub2 -o /boot/grub/grub.cfg`**
- **b**. **`grub2-mkconfig > /boot/grub2/grub.cfg`**
- **c**. **`grub2 > /boot/grub2/grub.cfg`**
- **d**. **`grub2-install > /boot/grub2/grub.cfg`**

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que10)**. ¿Cuál es el nombre del parámetro en `/etc/default/grub` que debe cambiar para poder modificar este archivo directamente en lugar de modificar los archivos en `/boot/loader/entries`? ^ch17que10a

- **a**. `GRUB_BLSCFG_ENABLE`
- **b**. `GRUB_ENABLE_BLSCFG`
- **c**. `GRUB2_BLSCFG_ENABLE`
- **d**. `GRUB2_ENABLE_BLSCFG`

---

## Temas fundamentales

## Gestión de targets de Systemd

`*[Systemd](../Ap%C3%A9ndices/Glosario.md#^gloss256)*` es el servicio en Red Hat Enterprise Linux 10 encargado de iniciar todo tipo de componentes. Systemd va mucho más allá de iniciar servicios; también inicia otros elementos del sistema. En el [Capítulo 11](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/11%20-%20Trabajo%20con%20Systemd.md), «[Trabajo con Systemd](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/11%20-%20Trabajo%20con%20Systemd.md)», aprendió los fundamentos de Systemd; este capítulo analiza cómo se utilizan los targets de Systemd para arrancar su sistema en un estado específico.

### Comprensión de los targets de Systemd

Un `*[target](../Ap%C3%A9ndices/Glosario.md#^gloss260)*` de Systemd es básicamente solo un grupo de units que pertenecen juntas. Algunos targets son únicamente eso y nada más. Otros targets, sin embargo, pueden usarse para definir el estado en el que arranca un sistema porque tienen una propiedad específica que los targets regulares no tienen: pueden aislarse (*isolated*). Los targets aislables contienen todo lo que un sistema necesita para arrancar o cambiar su estado actual. Hay cuatro targets que pueden usarse durante el arranque:

- **`emergency.target`:** En este target, solo se inicia un número mínimo de units, lo justo para reparar su sistema si algo falla gravemente. Comprobará que es bastante minimalista porque algunas units importantes no se inician.
- **`rescue.target`:** Este target inicia todas las units necesarias para obtener un sistema Linux completamente operativo. Sin embargo, no inicia los servicios no esenciales.
- **`multi-user.target`:** Este target se utiliza con frecuencia como el target predeterminado en el que arranca un sistema. Inicia todo lo necesario para disponer de la funcionalidad completa del sistema y se usa habitualmente en servidores.
- **`graphical.target`:** Este target también se utiliza habitualmente. Inicia todas las units necesarias para una funcionalidad completa, además de una interfaz gráfica.

#### Trabajo con targets

Trabajar con targets puede parecer complicado, pero no lo es. Se reduce a tres tareas habituales:

- Añadir units para que se inicien automáticamente
- Establecer un target predeterminado
- Ejecutar un target no predeterminado para entrar en modo de resolución de problemas

En el [Capítulo 11](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/11%20-%20Trabajo%20con%20Systemd.md), aprendió a utilizar los comandos **`systemctl enable`** y **`systemctl disable`** para añadir servicios a los targets o eliminarlos de ellos. En este capítulo aprenderá a establecer un target predeterminado y a ejecutar un target no predeterminado para entrar en modo de resolución de problemas. Pero primero echemos un vistazo más detallado al funcionamiento interno de los targets.

#### Comprensión de las target units

> [!important] Tema clave

Detrás de un target hay cierta configuración. Esta configuración consta de dos partes:

- El archivo de unit del target
- El directorio «wants», que contiene referencias a todos los archivos de unit que deben cargarse al entrar en un target específico

Los targets por sí mismos pueden tener `*[dependencias](../Ap%C3%A9ndices/Glosario.md#^gloss051)*` respecto a otros targets, las cuales se definen en el archivo de `*[unit](../Ap%C3%A9ndices/Glosario.md#^gloss277)*` del target. El Ejemplo 17-1 muestra la definición del archivo `multi-user.target`, que define el estado operativo normal de un servidor RHEL.

**Ejemplo 17-1** El archivo `multi-user.target`

```ini
[root@localhost ~]# systemctl cat multi-user.target
# /usr/lib/systemd/system/multi-user.target
#  SPDX-License-Identifier: LGPL-2.1+
#
#  Este archivo forma parte de systemd.
#
#  systemd es software libre; puede redistribuirlo y/o modificarlo
#  bajo los términos de la Licencia Pública General Reducida de GNU tal como fue
  publicada por
#  la Free Software Foundation; ya sea la versión 2.1 de la Licencia,
  o
#  (a su elección) cualquier versión posterior.

[Unit]
Description=Multi-User System
Documentation=man:systemd.special(7)
Requires=basic.target
Conflicts=rescue.service rescue.target
After=basic.target rescue.service rescue.target
AllowIsolate=yes
```

Puede ver que, por sí sola, la unit del target no contiene mucho. Solo define lo que requiere y con qué servicios y targets no puede coexistir. También define el orden de carga mediante la directiva **`After`** en la sección `[Unit]`. El archivo del target no contiene información sobre las units que deben incluirse; esta se encuentra en los archivos de unit individuales y en los wants (explicados en la siguiente sección, «Comprensión de los wants»).

Los targets de Systemd se parecen un poco a los runlevels utilizados en RHEL 6 y versiones anteriores, pero los targets son más que eso. Un target es un grupo de units, y existen múltiples targets diferentes. Algunos targets, como `multi-user.target` y `graphical.target`, definen un estado específico en el que debe entrar el sistema. Otros targets simplemente agrupan un conjunto de units, como `nfs.target` y `printer.target`. Estos targets se incluyen desde otros targets, como `multi-user.target` o `graphical.target`.

#### Comprensión de los wants

Comprender el concepto de *want* simplemente requiere entender el verbo inglés *want* (querer), como en «I want a cookie» (quiero una galleta). Los `*[Wants](../Ap%C3%A9ndices/Glosario.md#^gloss291)*` en Systemd definen qué units quiere Systemd al iniciar un target específico. Los wants se crean cuando se habilitan units de Systemd mediante **`systemctl enable`**, lo que ocurre creando un symbolic link en el directorio `/etc/systemd/system`. En este directorio encontrará un subdirectorio para cada target, que contiene los wants como symbolic links a los servicios específicos que deben iniciarse. Por ejemplo, `multi-user.target` contiene sus wants en `/etc/systemd/system/multi-user.target.wants/`.

#### Gestión de targets de Systemd

> [!important] Tema clave

Como administrador, debe asegurarse de que los servicios necesarios se inicien cuando arranque su servidor. Para ello, puede utilizar los comandos **`systemctl enable`** y **`systemctl disable`**. No tiene que pensar en el target específico en el que debe iniciarse un servicio. Mediante la sección `[Install]` del archivo de unit del servicio, los servicios saben por sí mismos en qué targets deben iniciarse, y se crea un want automáticamente en ese target cuando se habilita el servicio. El siguiente procedimiento le guía paso a paso por la habilitación de un servicio:

1. Escriba **`dnf install -y vsftpd`**, seguido de **`systemctl status vsftpd`**. Si el servicio aún no se ha habilitado, la línea `Loaded` mostrará que actualmente está deshabilitado (`disabled`):

```bash
[root@server202 ~]# systemctl status vsftpd
vsftpd.service - Vsftpd ftp daemon
    Loaded: loaded (/usr/lib/systemd/system/vsftpd.service; disabled)
    Active: inactive (dead)
```

1. Escriba **`ls /etc/systemd/system/multi-user.target.wants`**. Verá symbolic links que se encargan de iniciar los distintos servicios en su máquina. También podrá observar que el enlace `vsftpd.service` no existe.
2. Escriba **`systemctl enable vsftpd`**. El comando le muestra que está creando un symbolic link para el archivo `/usr/lib/systemd/system/vsftpd.service` hacia el directorio `/etc/systemd/system/multi-user.target.wants`. Así que, básicamente, cuando habilita un archivo de unit de Systemd, se crea un symbolic link en segundo plano.

> [!tip] Consejo
> En el examen RHCSA, es probable que tenga que habilitar un par de servicios. Es buena idea leer las preguntas del examen, identificar los servicios que deben habilitarse y habilitarlos todos de una vez para asegurarse de que se inicien automáticamente al reiniciar. Este enfoque evita que se concentre tanto en configurar el servicio que se olvide por completo de habilitarlo.

#### Aislamiento de targets

Como ya se ha comentado, existen varios targets en las máquinas con Systemd. También sabe que un target es una colección de units. Algunos de esos targets desempeñan un papel especial porque pueden aislarse. Puede establecer estos targets para entrar en ellos después del inicio del sistema.

Al aislar un target, inicia ese target junto con todas sus dependencias. Solo pueden aislarse los targets que tienen habilitada la opción **isolate**. Más adelante en esta sección exploraremos el comando **`systemctl isolate`**. Antes de hacerlo, echemos un vistazo a los targets predeterminados en su equipo.

Para obtener una lista de todos los targets cargados actualmente, escriba **`systemctl -t target`**. Verá entonces una lista de todos los targets activos en ese momento. Si su servidor ejecuta un entorno gráfico, esto incluirá también todas las dependencias necesarias para cargar `graphical.target`. Sin embargo, esta lista muestra únicamente los targets activos, no todos los targets. Escriba **`systemctl -t target --all`** para obtener una vista general de todos los targets que existen en su equipo. Entonces verá también los targets inactivos (véase el Ejemplo 17-2).

**Ejemplo 17-2** Visualización de los targets del sistema

```bash
root@localhost ~]# systemctl -t target --all
UNIT                LOAD       ACTIVE    SUB   DESCRIPTION
basic.target        loaded     active    active Basic System
bluetooth.target    loaded    active    active Bluetooth
cryptsetup.target   loaded    active    active Local Encrypted
Volumes
dbus.target            not-found inactive  dead   dbus.target
emergency.target       loaded    inactive  dead   Emergency Mode
getty-pre.target       loaded    active    active Login Prompts(Pre)
getty.target           loaded    active   active Login Prompts
graphical.target       loaded    active   active Graphical
Interface
initrd-fs.target       loaded    inactive dead   Initrd File Systems
initrd-root-device.target loaded  inactive dead   Initrd Root Device
initrd-root-fs.target  loaded    inactive dead   Initrd Root File
System
initrd-switch-root.target loaded  inactive dead   Switch Root
initrd.target          loaded    inactive dead   Initrd Default
Target
local-fs-pre.target    loaded    active   active Local File  Systems
(Pre)
local-fs.target        loaded    active   active Local File  Systems
multi-user.target      loaded    active   active Multi-User  System
network-online.target  loaded    active   active Network is  Online
network-pre.target     loaded    active   active Network (Pre)
network.target         loaded    active   active Network
nfs-client.target      loaded    active   active NFS client
services
nss-lookup.target      loaded    inactive dead   Host and Network
Name Lookups
nss-user-lookup.target loaded    active   active User and Group
Name Lookups
paths.target           loaded    active   active Paths
remote-fs-pre.target   loaded    active   active Remote File
Systems (Pre)
remote-fs.target       loaded    active   active  Remote File
Systems
rescue.target          loaded    inactive dead    Rescue Mode
rpc_pipefs.target      loaded    active   active  rpc_pipefs.
target

rpcbind.target         loaded    active   active  RPC Port Mapper
shutdown.target        loaded    inactive dead    Shutdown
slices.target          loaded    active   active
Slices
sockets.target         loaded    active   active
Sockets
sound.target           loaded    active   active
Sound Card
sshd-keygen.target     loaded    active   active
sshd-keygen.  target
swap.target             loaded    active   active
Swap  sysinit.target   loaded    active   active
System   Initialization
```

De los targets de su sistema, unos pocos tienen un papel importante porque pueden iniciarse (aislarse) para determinar el estado en el que arranca su servidor. Estos son también los targets que puede establecer como targets predeterminados. Asimismo, corresponden aproximadamente a los runlevels utilizados en versiones anteriores de RHEL. Son los siguientes targets:

| `poweroff.target` | runlevel 0 |
| --- | --- |
| `rescue.target` | runlevel 1 |
| `multi-user.target` | runlevel 3 |
| `graphical.target` | runlevel 5 |
| `reboot.target` | runlevel 6 |

Si examina el contenido de cada uno de estos targets, verá que contienen la línea `AllowIsolate=yes`. Esto significa que puede cambiar el estado actual de su equipo a cualquiera de estos targets mediante el comando **`systemctl isolate`**. El Ejercicio 17-1 muestra cómo hacerlo.

> [!important] Tema clave

> [!example] Ejercicio 17-1: Aislamiento de targets
> 1. Desde un *shell* de `root`, escriba **`cd /usr/lib/systemd/system`**. A continuación, escriba `grep Isolate *.target`. Este comando muestra una lista de todos los targets que permiten el aislamiento.
> 2. Escriba **`systemctl isolate rescue.target`**. Este comando cambia su equipo a `rescue.target`. Deberá introducir la contraseña de `root` en la consola de su servidor para iniciar sesión.
> 3. Escriba **`systemctl isolate reboot.target`**. Este comando reinicia su equipo.

#### Establecimiento del target predeterminado

Establecer el target predeterminado es un procedimiento sencillo que puede realizar desde la línea de comandos. Escriba **`systemctl get-default`** para ver el target predeterminado actual y utilice **`systemctl set-default`** para establecer el target predeterminado deseado.

Para establecer `graphical.target` como target predeterminado, debe asegurarse de que los paquetes necesarios estén instalados. Si no es así, puede usar el comando **`dnf group list`** para mostrar una lista de todos los grupos de paquetes RPM. El grupo de paquetes correspondiente es «server with GUI». Utilice **`dnf group install "server with gui"`** para instalar todos los paquetes de la interfaz gráfica en un servidor donde aún no se hayan instalado.

## Trabajo con GRUB 2

El boot loader GRUB 2 es uno de los primeros elementos que deben funcionar correctamente para arrancar un servidor Linux. Como administrador, en ocasiones necesitará aplicar modificaciones a la configuración del boot loader GRUB 2. En esta sección se explica cómo hacerlo. El procedimiento de arranque de RHEL 10 se trata con mayor detalle en el [Capítulo 18](18%20-%20Habilidades%20Esenciales%20de%20Resoluci%C3%B3n%20de%20Problemas.md), donde también se abordan temas de resolución de problemas.

### Comprensión de GRUB 2

El `*[boot loader](../Ap%C3%A9ndices/Glosario.md#^gloss023)*` GRUB 2 garantiza que pueda arrancar Linux. `*[GRUB](../Ap%C3%A9ndices/Glosario.md#^gloss094)*` 2 se instala en el sector de arranque del disco duro de su servidor y está configurado para cargar un kernel de Linux y el initramfs:

> [!important] Tema clave

- El `*[kernel](../Ap%C3%A9ndices/Glosario.md#^gloss119)*` es el núcleo del sistema operativo, que permite a los usuarios interactuar con el hardware instalado en el servidor.
- El `*[initramfs](../Ap%C3%A9ndices/Glosario.md#^gloss105)*` contiene controladores necesarios para iniciar su servidor. Incluye un minisistema de archivos que se monta durante el arranque. En su interior se encuentran los módulos del kernel necesarios durante el resto del proceso de arranque (por ejemplo, los módulos de LVM y los módulos SCSI para acceder a discos que no son compatibles de forma predeterminada).

Normalmente, GRUB 2 funciona perfectamente y no requiere mucho mantenimiento. Sin embargo, en algunos casos es posible que tenga que cambiar su configuración. Para aplicar cambios a la configuración de GRUB 2, el punto de partida es el archivo `/etc/default/grub`, que contiene opciones que indican a GRUB qué hacer y cómo hacerlo. El Ejemplo 17-3 muestra el contenido de este archivo tras una instalación con la configuración predeterminada de RHEL 10.

> [!important] Tema clave

**Ejemplo 17-3** Contenido del archivo `/etc/default/grub`

```bash
[root@localhost ~]# cat /etc/default/grub
GRUB_TIMEOUT=5
GRUB_DISTRIBUTOR="$(sed 's, release .*$,,g' /etc/system-release)"
GRUB_DEFAULT=saved
GRUB_DISABLE_SUBMENU=true
GRUB_TERMINAL_OUTPUT="console"
GRUB_CMDLINE_LINUX="crashkernel=2G-4G:256M,4G-64G:320M,64G-:576M
rd.lvm.lv=rhel/root rd.lvm.lv=rhel/swap rhgb quiet"
GRUB_DISABLE_RECOVERY="true"
GRUB_ENABLE_BLSCFG=true
```

En RHEL 10, el archivo `/etc/default/grub` contiene la línea `GRUB_ENABLE_BLSCFG=true`. Este parámetro significa que los cambios en el boot loader GRUB 2 deben realizarse en los archivos del directorio `/boot/loader/entries`. En este directorio encontrará archivos que corresponden a las distintas versiones del kernel que pueden cargarse. Puede utilizar **`uname -r`** para conocer la versión actual del kernel y editar el archivo que se creó para esa versión específica del kernel. El Ejemplo 17-4 muestra qué aspecto puede tener su contenido.

**Ejemplo 17-4** Contenido de los archivos específicos del kernel en `/boot/loader/entries`

```bash
root@server2:/boot/loader/entries# cat
0104ea2eb84d433e8f612e383a0c0f3c-6.12.0-55.9.1.el10_0.aarch64.conf
title Red Hat Enterprise Linux (6.12.0-55.9.1.el10_0.aarch64) 10.0
(Coughlan)
version 6.12.0-55.9.1.el10_0.aarch64
linux /vmlinuz-6.12.0-55.9.1.el10_0.aarch64
initrd /initramfs-6.12.0-55.9.1.el10_0.aarch64.img $tuned_initrd
options root=/dev/mapper/rhel-root ro crashkernel=2G-4G:256M,4G-64G:320M,
64G-:576M rd.lvm.lv=rhel/root rd.lvm.lv=rhel/swap rhgb quiet
grub_users $grub_users
grub_arg --unrestricted
grub_class rhel
```

Después de realizar las modificaciones, puede usar **`grub2-mkconfig -o /boot/grub2/grub.cfg`** para escribir sus cambios en el archivo `grub2.cfg`. Los verá reflejados después de reiniciar.

> [!tip] Consejo
> También es posible cambiar `GRUB_ENABLE_BLSCFG=no` en `/etc/default/grub`. Hacerlo le permite omitir los archivos específicos de versión en `/boot/loader/entries` y realizar los cambios directamente en `/etc/default/grub`.

Además de la configuración en `/etc/default/grub`, hay algunos archivos de configuración en `/etc/grub.d`. En estos archivos encontrará código de shell bastante complejo que indica a GRUB qué cargar y cómo cargarlo. Por lo general, no tiene que modificar estos archivos. Tampoco necesita modificar nada si desea poder seleccionar entre distintos kernels durante el arranque. GRUB 2 detecta los nuevos kernels automáticamente y los añade al menú de arranque de forma automática, por lo que no tiene que añadir nada manualmente.

### Comprensión de los archivos de configuración de GRUB 2

A partir de los archivos de configuración mencionados anteriormente, se actualiza la configuración principal `/boot/grub2/grub.cfg`. Después de realizar modificaciones en la configuración de GRUB 2, necesita regenerar el archivo de configuración correspondiente con el comando **`grub2-mkconfig`**, razón por la cual debe conocer el nombre del archivo que aplica a la arquitectura de su sistema. *No* lo edite manualmente, porque este archivo se genera de forma automática.

### Modificación de las opciones predeterminadas de arranque de GRUB 2

La línea más importante en la configuración de GRUB es `GRUB_CMDLINE_LINUX`, que define cómo debe iniciarse el kernel de Linux. En esta línea puede aplicar ajustes permanentes a la configuración de GRUB 2. Unas candidatas habituales para ser eliminadas son las opciones **`rhgb`** y **`quiet`**. Estas opciones indican al kernel que oculte toda la salida durante el arranque. Ocultar mensajes confusos para los usuarios finales está bien, pero si es administrador de servidores, probablemente prefiera eliminar estas opciones para poder ver qué ocurre durante el arranque.

> [!tip] Consejo
> En el examen, le interesa saber de inmediato si algo no va bien. Para lograrlo, es buena idea eliminar las opciones de arranque **`rhgb`** y **`quiet`**. Sin ellas, no tendrá que adivinar por qué su servidor tarda tanto después de un reinicio; simplemente podrá verlo.

Otro parámetro interesante es `GRUB_TIMEOUT`. Define el tiempo que su servidor espera para que usted acceda al menú de arranque de GRUB 2 antes de continuar arrancando automáticamente. Si su servidor se ejecuta en hardware físico que tarda mucho en completar las comprobaciones de la BIOS, puede resultar interesante aumentar un poco este tiempo para disponer de más margen para acceder al menú de arranque.

Al trabajar con GRUB 2, necesita conocer un poco los argumentos de arranque del kernel. Existen muchos y la mayoría no los utilizará nunca, pero es bueno saber dónde puede encontrarlos. Puede escribir **`man 7 bootparam`** para consultar una página de manual que contiene una descripción excelente de todos los parámetros de arranque que puede utilizar al iniciar el kernel.

En el Ejercicio 17-2 aprenderá a aplicar modificaciones a la configuración de GRUB 2 y a escribirlas en el archivo de configuración `/boot/grub2/grub.cfg`.

> [!tip] Consejo
> Debe saber cómo aplicar cambios a la configuración de GRUB, pero también debe saber que la configuración predeterminada de GRUB 2 funciona bien tal cual en casi todos los equipos. Por tanto, ¡es probable que nunca tenga que aplicar ningún cambio!

> [!important] Tema clave

> [!example] Ejercicio 17-2: Aplicación de modificaciones a GRUB 2
> 1. Abra el archivo `/etc/default/grub` con un editor y elimine las opciones **`rhgb`** y **`quiet`** de la línea `GRUB_CMDLINE_LINUX`. Cambie también el parámetro `GRUB_ENABLE_BLSCFG` a `GRUB_ENABLE_BLSCFG=false`.
> 2. En el mismo archivo, establezca el parámetro `GRUB_TIMEOUT` en `10` segundos. Guarde los cambios en el archivo y cierre el editor.
> 3. Desde la línea de comandos, escriba **`grub2-mkconfig -o /boot/grub2/grub.cfg`** para escribir los cambios en GRUB 2.
> 4. Reinicie y verifique que, durante el arranque, ve desplazarse los mensajes de arranque.

## Resumen

En este capítulo aprendió cómo se utilizan Systemd y GRUB 2 para llevar su servidor exactamente al estado que desea al final del procedimiento de arranque. También aprendió cómo se organiza Systemd y cómo pueden configurarse las units para el inicio automático mediante el uso de targets. Por último, leyó cómo aplicar cambios al boot loader predeterminado GRUB 2. En el próximo capítulo aprenderá a resolver problemas del procedimiento de arranque y a solucionar algunos fallos habituales.

---

## Tareas de preparación para el examen

Como se mencionó en la sección «Cómo usar este libro» de la Introducción, dispone de varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repase los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 17-2 muestra una referencia de estos temas clave y el número de página en el que se encuentra cada uno.

> [!important] Tema clave

**Tabla 17-2** Temas clave del Capítulo 17

| Elemento de tema clave | Descripción |
| --- | --- |
| Sección | Comprensión de las target units |
| Sección | Gestión de targets de Systemd |
| Ejercicio 17-1 | Aislamiento de targets |
| Lista | Explicación de la función del kernel y del initramfs |
| Ejemplo 17-3 | Contenido del archivo `/etc/default/grub` |
| Ejercicio 17-2 | Aplicación de modificaciones a GRUB 2 |

## Definición de términos clave

Defina los siguientes términos clave de este capítulo y compruebe sus respuestas en el glosario:

[Systemd](../Ap%C3%A9ndices/Glosario.md#^gloss256)

[target](../Ap%C3%A9ndices/Glosario.md#^gloss260)

[dependencia](../Ap%C3%A9ndices/Glosario.md#^gloss051)

[unit](../Ap%C3%A9ndices/Glosario.md#^gloss277)

[want](../Ap%C3%A9ndices/Glosario.md#^gloss291)

[boot loader](../Ap%C3%A9ndices/Glosario.md#^gloss023)

[GRUB](../Ap%C3%A9ndices/Glosario.md#^gloss094)

[kernel](../Ap%C3%A9ndices/Glosario.md#^gloss119)

[initramfs](../Ap%C3%A9ndices/Glosario.md#^gloss105)

## Preguntas de repaso

Las preguntas que siguen están pensadas para ayudarle a comprobar su conocimiento de los conceptos, la terminología y la amplitud de sus conocimientos. Puede encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que-R1)**. ¿Qué es una unit? ^ch17que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que-R2)**. ¿Qué comando le permite asegurarse de que un target deje de ser elegible para iniciarse automáticamente al arrancar el sistema? ^ch17que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que-R3)**. ¿Qué archivo de configuración debe modificar para aplicar cambios habituales a GRUB 2? ^ch17que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que-R4)**. ¿Qué comando debe utilizar para mostrar todas las units de servicio que están cargadas actualmente? ^ch17que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que-R5)**. ¿Cómo se crea un want para un servicio? ^ch17que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que-R6)**. ¿Cómo se cambia el target operativo actual a `rescue.target`? ^ch17que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que-R7)**. ¿Por qué puede recibir un mensaje indicando que un target no puede aislarse? ^ch17que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que-R8)**. Desea detener un servicio de Systemd, pero antes de hacerlo quiere saber qué otras units tienen dependencias hacia ese servicio. ¿Qué comando utilizaría? ^ch17que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que-R9)**. ¿Cuál es el nombre del archivo de configuración de GRUB 2 donde se aplican los cambios a GRUB 2? ^ch17que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch17que-R10)**. Después de aplicar cambios a la configuración de GRUB 2, ¿qué comando debe ejecutar? ^ch17que-R10a

---

## Laboratorios de fin de capítulo

Ahora ya sabe cómo trabajar con los targets de Systemd y con el boot loader GRUB 2. Antes de continuar, es recomendable realizar algunos laboratorios que le ayuden a comprobar que puede aplicar las habilidades adquiridas en este capítulo.

## Laboratorio 17.1

1. Establezca el target predeterminado en `multi-user.target`.
2. Reinicie para verificar que este target funciona según lo esperado.

## Laboratorio 17.2

1. Cambie la configuración de arranque de GRUB 2 para que pueda ver los mensajes de arranque al iniciar el sistema.

---

[← Cap. 16](16%20-%20Gesti%C3%B3n%20B%C3%A1sica%20del%20Kernel.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 18 →](18%20-%20Habilidades%20Esenciales%20de%20Resoluci%C3%B3n%20de%20Problemas.md)
