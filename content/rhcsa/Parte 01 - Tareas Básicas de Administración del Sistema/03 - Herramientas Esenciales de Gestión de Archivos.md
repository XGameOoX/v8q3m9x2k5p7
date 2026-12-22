---
title: "Capítulo 3: Herramientas Esenciales de Gestión de Archivos"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 01 - Tareas Básicas de Administración del Sistema"
chapter: 3
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - archivos
  - inodos
---

# Capítulo 3: Herramientas Esenciales de Gestión de Archivos

[← Cap. 02](02%20-%20Uso%20de%20Herramientas%20Esenciales.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 04 →](04%20-%20Trabajo%20con%20Archivos%20de%20Texto.md)

En este capítulo se cubren los siguientes temas:

- Trabajo con la jerarquía del sistema de archivos
- Gestión de archivos
- Uso de enlaces
- Trabajo con archivos empaquetados y comprimidos

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Crear, eliminar, copiar y mover archivos y directorios
- Empaquetar, comprimir, desempaquetar y descomprimir archivos usando **`tar`**, **`star`**, **`gzip`** y **`bzip2`**
- Crear *hard links* y *soft links*

Linux es un sistema operativo orientado a archivos. Como resultado, muchas de las tareas que debe realizar un administrador en Linux se reducen a gestionar archivos en el sistema operativo. Además, al utilizar dispositivos de hardware, también intervienen archivos para hacerlos funcionar. Este capítulo te introduce en las habilidades esenciales de gestión de archivos. Aprenderás cómo está organizado el sistema de archivos de Linux y cómo trabajar con archivos y directorios. También aprenderás a gestionar enlaces y archivos empaquetados, tanto comprimidos como sin comprimir.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer este capítulo completo en detalle o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de los temas, lee el capítulo completo. La Tabla 3-1 enumera los encabezados principales de este capítulo y las preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 3-1** Correspondencia entre secciones y preguntas de «¿Ya sé esto?»

| Sección de temas fundamentales | Preguntas |
| --- | --- |
| Trabajo con la jerarquía del sistema de archivos | 1–4 |
| Gestión de archivos | 5–7 |
| Uso de enlaces | 8–9 |
| Trabajo con archivos empaquetados y comprimidos | 10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que1)**. ¿Bajo qué directorio esperarías encontrar archivos temporales que se hayan creado dinámicamente desde el último arranque del sistema? ^ch03que1a

- **a**. `/boot`
- **b**. `/bin`
- **c**. `/sbin`
- **d**. `/run`

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que2)**. ¿Bajo qué directorio esperarías encontrar archivos de registro (*log*)? ^ch03que2a

- **a**. `/proc`
- **b**. `/run`
- **c**. `/var`
- **d**. `/usr`

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que3)**. Cuando `/home` está montado en un dispositivo diferente, se pueden proporcionar opciones de montaje adicionales para mejorar la seguridad. ¿Cuáles de las siguientes son ejemplos de estas opciones? ^ch03que3a

- **a**. **`ro`**
- **b**. **`nodev`**
- **c**. **`noexec`**
- **d**. **`nosuid`**

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que4)**. ¿Cuál de los siguientes comandos ofrece la vista general más precisa de los dispositivos de disco montados (sin mostrar demasiada información adicional sobre los dispositivos de sistema montados)? ^ch03que4a

- **a**. **`mount`**
- **b**. **`mount -a`**
- **c**. **`df -hT`**
- **d**. **`du -h`**

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que5)**. ¿Qué comando te permite mostrar todos los archivos del directorio actual de forma que los más recientes aparezcan al final? ^ch03que5a

- **a**. **`ls -lRt`**
- **b**. **`ls -lrt`**
- **c**. **`ls -alrt`**
- **d**. **`ls -alr`**

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que6)**. ¿Qué comando te permite copiar tanto los archivos ocultos como los archivos regulares desde `/home/$USER` al directorio actual? ^ch03que6a

- **a**. **`cp -a /home/$USER`**
- **b**. `cp -a /home/$USER/*`
- **c**. **`cp -a /home/$USER/.`**
- **d**. **`cp -a home/$USER.`**

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que7)**. ¿Qué comando te permite renombrar el archivo `myfile` a `mynewfile`? ^ch03que7a

- **a**. **`mv myfile mynewfile`**
- **b**. **`rm myfile mynewfile`**
- **c**. **`rn myfile mynewfile`**
- **d**. **`ren myfile mynewfile`**

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que8)**. ¿Qué afirmación sobre los *hard links* *no* es cierta? ^ch03que8a

- **a**. No se pueden crear *hard links* a directorios.
- **b**. Los *hard links* no pueden apuntar a archivos en otros dispositivos.
- **c**. El *inode* mantiene un contador de *hard links*.
- **d**. Si se elimina el *hard link* original, todos los demás *hard links* dejan de ser válidos.

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que9)**. ¿Qué comando crea un *symbolic link* al directorio `/home` dentro del directorio `/tmp`? ^ch03que9a

- **a**. **`ln /tmp /home`**
- **b**. **`ln /home /tmp`**
- **c**. **`ln -s /home /tmp`**
- **d**. **`ln -s /tmp /home`**

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que10)**. ¿Qué opción de **`tar`** te permite actualizar un archivo `tar` existente? ^ch03que10a

- **a**. **`-a`**
- **b**. **`-A`**
- **c**. **`-r`**
- **d**. **`-u`**

---

## Temas fundamentales

## Trabajo con la jerarquía del sistema de archivos

Para administrar un sistema Linux, debes estar familiarizado con los directorios predeterminados que existen en casi todos los sistemas Linux. Esta sección describe estos directorios y explica cómo se utilizan los montajes para componer la jerarquía del sistema de archivos.

### Definición de la jerarquía del sistema de archivos

Los sistemas de archivos en la mayoría de los sistemas Linux están organizados de una manera similar. La estructura del sistema de archivos de Linux está definida en el *[Filesystem Hierarchy Standard (FHS)](../Ap%C3%A9ndices/Glosario.md#^gloss080)*, y esta jerarquía del sistema de archivos se describe en **`man 7 file-hierarchy`**. La Linux Foundation crea y mantiene el FHS y, como tal, se utiliza como plano de referencia para las estructuras de directorios en todas las distribuciones Linux, aunque existen pequeñas diferencias entre ellas. La Tabla 3-2 muestra una vista general de los directorios más relevantes que encontrarás en un sistema Red Hat Enterprise Linux (RHEL), según lo especificado por el FHS.

> [!important] Tema clave

**Tabla 3-2** Vista general del FHS

| Directorio | Uso |
| --- | --- |
| `/` | Especifica el directorio raíz. Aquí es donde comienza el árbol del sistema de archivos. |
| `/boot` | Contiene todos los archivos y directorios necesarios para arrancar el *kernel* de Linux. |
| `/dev` | Contiene archivos de dispositivo utilizados para acceder a dispositivos físicos. Este directorio es esencial durante el arranque. |
| `/etc` | Contiene archivos de configuración utilizados por programas y servicios en tu servidor. Este directorio es esencial durante el arranque. |
| `/home` | Se utiliza para los directorios personales (*home*) de los usuarios locales. |
| `/media`, `/mnt` | Contienen directorios que se utilizan para montar dispositivos en el árbol del sistema de archivos. |
| `/opt` | Se utiliza para paquetes opcionales que pueden instalarse en tu servidor. |
| `/proc` | Utilizado por el sistema de archivos `proc`. Es una estructura de sistema de archivos que da acceso a información del *kernel*. |
| `/root` | Especifica el directorio personal del usuario `root`. |
| `/run` | Contiene información específica de procesos y usuarios creada desde el último arranque. |
| `/srv` | Puede utilizarse para datos de servicios como NFS, FTP y HTTP. |
| `/sys` | Se utiliza como interfaz hacia distintos dispositivos de hardware gestionados por el *kernel* de Linux y los procesos asociados. |
| `/tmp` | Contiene archivos temporales que pueden eliminarse sin previo aviso durante el arranque. |
| `/usr` | Contiene subdirectorios con archivos de programas, bibliotecas para estos programas y su documentación. |
| `/var` | Contiene archivos que pueden cambiar de tamaño dinámicamente, como archivos de registro (*logs*), buzones de correo y archivos de *spool*. |

### Comprensión de los montajes

Para entender la organización del sistema de archivos de Linux, necesitas comprender el concepto clave del montaje. Un *[montaje (mount)](../Ap%C3%A9ndices/Glosario.md#^gloss143)* es una conexión entre un dispositivo y un directorio. Un sistema de archivos Linux se presenta como una única jerarquía, con el *[directorio raíz](../Ap%C3%A9ndices/Glosario.md#^gloss214)* (`/`) como punto de partida. Esta jerarquía puede distribuirse entre distintos dispositivos e incluso sistemas informáticos que se montan dentro del directorio raíz.

Durante el proceso de montaje, un *[dispositivo](../Ap%C3%A9ndices/Glosario.md#^gloss054)* se conecta a un directorio específico, de modo que tras un montaje exitoso, ese directorio da acceso al contenido del dispositivo. Sin montar un dispositivo de disco, no es posible acceder a él.

Montar dispositivos permite organizar el sistema de archivos de Linux de forma flexible. Existen varias desventajas al almacenar todos los archivos en un solo sistema de archivos, lo que ofrece buenos motivos para trabajar con múltiples montajes:

- Una actividad elevada en un área puede llenar por completo el sistema de archivos, lo que afectará negativamente a los servicios que se ejecutan en el servidor.
- Si todos los archivos están en el mismo dispositivo, resulta difícil asegurar el acceso y distinguir entre distintas áreas del sistema de archivos con diferentes requisitos de seguridad. Al montar un sistema de archivos independiente, puedes añadir opciones de montaje para cumplir requisitos de seguridad específicos, como la opción **`noexec`**, que impide ejecutar cualquier archivo ejecutable, lo cual puede tener sentido en los directorios personales de los usuarios.
- Si un sistema de archivos en un único dispositivo se llena por completo, puede resultar difícil habilitar espacio de almacenamiento adicional.

Para evitar estos inconvenientes, es habitual organizar los sistemas de archivos Linux en distintos dispositivos (e incluso recursos compartidos remotos en otros equipos), como particiones de disco y volúmenes lógicos (*Logical Volumes*), y montar dichos dispositivos en la jerarquía del sistema de archivos. Al configurar un dispositivo como un montaje dedicado, también puedes usar opciones de montaje específicas que restrinjan el acceso al dispositivo. Algunos directorios suelen montarse en dispositivos dedicados:

- **`/boot`:** Este directorio normalmente se monta en un dispositivo independiente porque contiene información esencial que el equipo necesita para arrancar. Dado que el directorio raíz (`/`) suele encontrarse en un *Logical Volume* de LVM (*Logical Volume Manager*), desde el cual Linux no puede arrancar de forma predeterminada, el *kernel* y los archivos asociados deben almacenarse por separado en un dispositivo dedicado para `/boot`.
- **`/boot/EFI`:** Si un sistema utiliza Extensible Firmware Interface (EFI) para el arranque, se requiere un montaje dedicado que dé acceso a toda la configuración necesaria en la fase más temprana del proceso de arranque.
- **`/var`:** Este directorio suele estar en un dispositivo dedicado porque crece de forma dinámica y descontrolada (por ejemplo, debido a los archivos de registro que se escriben en `/var/log`). Al ubicarlo en un dispositivo dedicado, te aseguras de que no llenará todo el almacenamiento de tu servidor.
- **`/home`:** Este directorio suele estar en un dispositivo dedicado por motivos de seguridad. Al colocarlo en un dispositivo dedicado, puedes montarlo con opciones específicas, como **`noexec`** y **`nodev`**, para reforzar la seguridad del servidor. Además, cuando reinstalas el sistema operativo, resulta ventajoso tener los directorios personales en un sistema de archivos independiente, ya que así pueden conservarse tras la reinstalación del sistema.
- **`/usr`:** Este directorio contiene únicamente archivos del sistema operativo, en los que los usuarios normales por lo general no necesitan permisos de escritura. Colocar este directorio en un dispositivo dedicado permite a los administradores configurarlo como un montaje de solo lectura.

Además de estos directorios, es posible que encuentres servidores con otros directorios montados también en particiones o volúmenes dedicados. Al fin y al cabo, queda a criterio del administrador decidir qué directorios disponen de sus propios dispositivos dedicados.

Para obtener una vista general de todos los dispositivos y sus *mount points*, puedes utilizar distintos comandos:

- El comando **`mount`** ofrece una vista general de todos los dispositivos montados. Para obtener esta información, lee el archivo `/proc/mounts`, donde el *kernel* mantiene el registro de todos los montajes actuales. También muestra interfaces del *kernel*, lo que puede generar una lista extensa de dispositivos montados. El Ejemplo 3-1 muestra una salida de ejemplo de este comando.
  **Ejemplo 3-1** Salida parcial del comando **`mount`**
  ```bash
  student@server1:~$ mount
  /dev/mapper/rhel-root on / type xfs (rw,relatime,seclabel,attr2,
  inode64,logbufs=8,logbsize=32k,noquota)
  devtmpfs on /dev type devtmpfs (rw,nosuid,seclabel,size=4096k,
  nr_inodes=453226,mode=755,inode64)
  tmpfs on /dev/shm type tmpfs (rw,nosuid,nodev,seclabel,inode64)
  devpts on /dev/pts type devpts (rw,nosuid,noexec,relatime,seclabel,
  gid=5,mode=620,ptmxmode=000)
  sysfs on /sys type sysfs (rw,nosuid,nodev,noexec,relatime,seclabel)
  securityfs on /sys/kernel/security type securityfs (rw,nosuid,nodev,
  noexec,relatime)
  cgroup2 on /sys/fs/cgroup type cgroup2 (rw,nosuid,nodev,noexec,relatim
  e,seclabel,nsdelegate,memory_recursiveprot)
  pstore on /sys/fs/pstore type pstore (rw,nosuid,nodev,noexec,relatime,
  seclabel)
  efivarfs on /sys/firmware/efi/efivars type efivarfs (rw,nosuid,nodev,
  noexec,relatime)
  bpf on /sys/fs/bpf type bpf (rw,nosuid,nodev,noexec,relatime,mode=700)
  configfs on /sys/kernel/config type configfs (rw,nosuid,nodev,noexec,
  relatime)
  proc on /proc type proc (rw,nosuid,nodev,noexec,relatime)
  tmpfs on /run type tmpfs (rw,nosuid,nodev,seclabel,size=732696k,
  nr_inodes=819200,mode=755,inode64)
  selinuxfs on /sys/fs/selinux type selinuxfs
   (rw,nosuid,noexec,relatime)
  systemd-1 on /proc/sys/fs/binfmt_misc type autofs (rw,relatime,fd=36,
  pgrp=1,timeout=0,minproto=5,maxproto=5,direct,pipe_ino=5893)
  mqueue on /dev/mqueue type mqueue (rw,nosuid,nodev,noexec,relatime,
  seclabel)
  debugfs on /sys/kernel/debug type debugfs (rw,nosuid,nodev,noexec,
  relatime,seclabel)
  hugetlbfs on /dev/hugepages type hugetlbfs (rw,nosuid,nodev,relatime,
  seclabel,pagesize=2M)
  tracefs on /sys/kernel/tracing type tracefs (rw,nosuid,nodev,noexec,
  relatime,seclabel)
  tmpfs on /run/credentials/systemd-journald.service type tmpfs
  (ro,nosuid,nodev,noexec,relatime,nosymfollow,seclabel,size=1024k,
  nr_inodes=1024,mode=700,inode64,noswap)
  fusectl on /sys/fs/fuse/connections type fusectl (rw,nosuid,nodev,
  noexec,relatime)
  /dev/nvme0n1p2 on /boot type xfs (rw,relatime,seclabel,attr2,inode64,
  logbufs=8,logbsize=32k,noquota)
  /dev/nvme0n1p1 on /boot/efi type vfat
  (rw,relatime,fmask=0077,dmask=0077,codepage=437,iocharset=ascii,
  shortname=winnt,errors=remount-ro)
  tmpfs on /run/user/1000 type tmpfs
  (rw,nosuid,nodev,relatime,seclabel,size=366344k,nr_inodes=91586,
  mode=700,uid=1000,gid=1000,inode64)
  gvfsd-fuse on /run/user/1000/gvfs type fuse.gvfsd-fuse
  (rw,nosuid,nodev,relatime,user_id=1000,group_id=1000)
  portal on /run/user/1000/doc type fuse.portal
  (rw,nosuid,nodev,relatime,user_id=1000,group_id=1000)
  ```
- El comando **`df -Th`** fue diseñado para mostrar el espacio en disco disponible en los dispositivos montados; incluye la mayoría de los montajes del sistema. Como inspecciona todos los sistemas de archivos montados, es un comando práctico para obtener una vista general de los montajes actuales del sistema. La opción **`-h`** resume la salida del comando en un formato legible para humanos, y la opción **`-T`** muestra qué tipo de sistema de archivos se utiliza en los distintos montajes y asegura que no se muestren los montajes del sistema.
- El comando **`findmnt`** muestra los montajes y la relación que existe entre ellos. Dado que la salida del comando **`mount`** resulta algo abrumadora, es probable que prefieras la salida de **`findmnt`**. Ten en cuenta que, debido a las limitaciones de ancho de la página del libro, la salida correspondiente a la columna OPTIONS aparece en el lado izquierdo de la página.
- El comando **`lsblk`** lista todos los dispositivos de bloques (dispositivos de almacenamiento), como discos, particiones y volúmenes lógicos, junto con el directorio en el que están montados.

En el Ejercicio 3-1 utilizarás distintos comandos para obtener una vista general de los dispositivos montados actualmente.

> [!example] Ejercicio 3-1: Obtener una vista general de los montajes actuales
> 1. Inicia sesión como el usuario **`student`** y escribe **`mount`**. Observa que la salida del comando es bastante abrumadora. Sin embargo, si lees con atención, verás algunos directorios de la estructura de directorios de Linux y sus montajes correspondientes.
> 2. Escribe **`df -hT`**. Observa que se muestran muchos menos dispositivos. En el Ejemplo 3-2 se presenta una salida de ejemplo de este comando.

**Ejemplo 3-2** Salida de ejemplo de **`df -hT`**

```bash
student@server1:~$ df -hT
Filesystem             Type      Size  Used Avail Use% Mounted on
/dev/mapper/rhel-root xfs        17G   4.2G  13G  26% /
devtmpfs               devtmpfs  4.0M     0  4.0M   0% /dev
tmpfs                  tmpfs     1.8G  100K  1.8G   1% /dev/shm
efivarfs               efivarfs  256K   32K  225K  13% /sys/firmware/
efi/efivars
tmpfs                  tmpfs     716M  9.8M  706M   2% /run
tmpfs                  tmpfs     1.0M     0  1.0M   0% /run/
credentials/systemd-journald.service
/dev/nvme0n1p2         xfs       960M  323M  638M  34% /boot
/dev/nvme0n1p1         vfat      599M   13M  587M   3% /boot/efi
tmpfs                  tmpfs     358M  172K  358M   1% /run/user/1000
```

Ahora que has ejecutado los comandos **`mount`** y **`df`**, examinemos más de cerca la salida del comando **`df -hT`** del Ejemplo 3-2.

La salida de **`df`** se muestra en siete columnas:

- **Filesystem:** El nombre del archivo de dispositivo que interactúa con el dispositivo de disco utilizado. Los dispositivos reales en la salida comienzan por `/dev` (que hace referencia al directorio usado para almacenar archivos de dispositivo). También puedes ver un par de dispositivos `tmpfs`; estos son dispositivos del *kernel* utilizados para crear un sistema de archivos temporal en RAM.
- **Type:** El tipo de sistema de archivos utilizado.
- **Size:** El tamaño del dispositivo montado.
- **Used:** La cantidad de espacio en disco que el dispositivo tiene en uso.
- **Avail:** La cantidad de espacio en disco sin usar.
- **Use%:** El porcentaje del dispositivo que está actualmente en uso.
- **Mounted on:** El directorio en el que está montado actualmente el dispositivo.

Ten en cuenta que al usar el comando **`df`**, los tamaños se informan en kibibytes. La opción **`-m`** muestra estos tamaños en mebibytes, y usar **`-h`** muestra un formato legible para humanos en KiB, MiB, GiB, TiB o PiB.

## Gestión de archivos

Como administrador, debes ser capaz de realizar tareas habituales de gestión de archivos. Estas tareas incluyen las siguientes:

- Trabajar con comodines (*wildcards*)
- Gestionar y trabajar con directorios
- Trabajar con nombres de ruta absolutos y relativos
- Listar archivos y directorios
- Copiar archivos y directorios
- Mover archivos y directorios
- Eliminar archivos y directorios

Las siguientes subsecciones explican cómo llevar a cabo estas tareas.

### Trabajo con comodines (*wildcards*)

Cuando trabajas con archivos, el uso de comodines (*wildcards*) puede facilitarte mucho el trabajo. Un comodín es una característica del *shell* que te ayuda a hacer referencia a múltiples archivos de forma sencilla. La Tabla 3-3 ofrece un resumen.

> [!important] Tema clave

**Tabla 3-3** Resumen de comodines (*wildcards*)

| Comodín | Uso |
| --- | --- |
| `*` | Hace referencia a un número ilimitado de cualquier carácter. Por ejemplo, `ls *` muestra todos los archivos del directorio actual (excepto aquellos cuyo nombre empieza por un punto). |
| `?` | Hace referencia a un carácter específico que puede ser cualquiera. `ls c?t` coincidiría tanto con *cat* como con *cut*. |
| `[auo]` | Hace referencia a un único carácter que puede seleccionarse dentro del rango especificado entre corchetes. `ls c[auo]t` coincidiría con *cat*, *cut* y *cot*. |

### Gestión y trabajo con directorios

Para organizar los archivos, Linux trabaja con *[directorios](../Ap%C3%A9ndices/Glosario.md#^gloss057)* (también denominados *[carpetas](../Ap%C3%A9ndices/Glosario.md#^gloss084)*). Ya has leído sobre algunos directorios predeterminados definidos por el FHS. Cuando los usuarios empiezan a crear archivos y almacenarlos en un servidor, también tiene sentido proporcionar una estructura de directorios. Como administrador, debes saber navegar por dicha estructura de directorios. El Ejercicio 3-2 te permite practicar el trabajo con directorios.

> [!example] Ejercicio 3-2: Trabajo con directorios
> 1. Abre un *shell* como el usuario `student`. Escribe `cd`. A continuación, escribe `pwd`, que corresponde a las siglas de *print working directory* (imprimir directorio de trabajo). Verás que actualmente te encuentras en tu directorio personal `/home/student`.
> 2. Escribe `touch file1`. Este comando crea un archivo vacío con el nombre `file1` en tu servidor. Como te encuentras actualmente en tu directorio personal, puedes crear cualquier archivo que desees.
> 3. Escribe `cd /`. Esto cambia el directorio actual al directorio raíz (`/`). Escribe `touch file2`. Verás un mensaje de «permission denied» (permiso denegado). Los usuarios normales solo pueden crear archivos en directorios donde dispongan de los permisos necesarios para esta tarea.
> 4. Escribe `cd /tmp`. Esto te lleva al directorio `/tmp`, donde todos los usuarios tienen permisos de escritura. De nuevo, escribe `touch file2`. Verás que puedes crear elementos en el directorio `/tmp` (a menos que ya exista un `file2` que pertenezca a otro usuario).
> 5. Escribe `cd` sin ningún argumento. Este comando te devuelve a tu directorio personal.
> 6. Escribe `mkdir files`. Esto crea un directorio con el nombre `files` en el directorio actual. El comando `mkdir` utiliza el nombre del directorio que debe crearse como una ruta relativa; es relativa a la ubicación en la que te encuentras actualmente.
> 7. Escribe `mkdir /home/$USER/files`. En este comando utilizas la variable `$USER`, que se sustituye por tu nombre de usuario actual. El argumento completo de `mkdir` es un nombre de archivo absoluto hacia el directorio `files` que intentas crear. Como este directorio ya existe, recibirás un mensaje de error de «file exists» (el archivo ya existe).
> 8. Escribe `rmdir files` para eliminar el directorio `files` que acabas de crear. El comando `rmdir` te permite eliminar directorios, pero solo funciona si el directorio está vacío y no contiene ningún archivo.

### Trabajo con nombres de ruta absolutos y relativos

En la sección anterior trabajaste con los comandos `cd` y `mkdir`. Utilizaste estos comandos para navegar por la estructura de directorios y crear un nuevo directorio. También trabajaste con un nombre de archivo relativo y con un nombre de archivo absoluto.

Un *[nombre de archivo absoluto](../Ap%C3%A9ndices/Glosario.md#^gloss003)*, o *nombre de ruta absoluto*, es una referencia de *[ruta](../Ap%C3%A9ndices/Glosario.md#^gloss170)* completa hacia el archivo o directorio con el que deseas trabajar. Este nombre de ruta comienza con el directorio raíz, seguido de todos los subdirectorios hasta llegar al nombre real del archivo. Sin importar cuál sea tu directorio actual, los nombres de archivo absolutos siempre funcionarán. Un ejemplo de nombre de archivo absoluto es `/home/lisa/file1`.

> [!important] Tema clave

Un *[nombre de archivo relativo](../Ap%C3%A9ndices/Glosario.md#^gloss205)* es relativo al directorio actual, tal como lo muestra el comando `pwd`. Contiene únicamente los elementos necesarios para llegar desde el directorio actual hasta el elemento que necesitas. Supón que tu directorio actual es `/home` (según muestra el comando `pwd`). Cuando haces referencia al nombre de archivo relativo `lisa/file1`, en realidad estás haciendo referencia al nombre de archivo absoluto `/home/lisa/file1`.

> [!important] Tema clave

Cuando trabajas con nombres de archivo relativos, a veces resulta útil subir un nivel en la jerarquía. Imagina que has iniciado sesión como `root` y quieres copiar el archivo `/home/lisa/file1` al directorio `/home/lara`. Existen varias soluciones válidas:

- Usa `cp /home/lisa/file1 /home/lara/`. Como en este comando utilizas nombres de ruta absolutos, funcionará en todo momento.
- Asegúrate de que tu directorio actual sea `/home` y usa `cp lisa/file1 lara`. Observa que tanto el archivo de origen como el de destino se indican como nombres de archivo relativos y, por ese motivo, *no* empiezan por `/`. Sin embargo, existe un riesgo: si el directorio `lara` de este ejemplo no existe, el comando `cp` creará un archivo llamado `lara`. Si quieres asegurarte de copiar dentro de un directorio y recibir un mensaje de error en caso de que el directorio no exista, usa `cp lisa/file1 lara/`.
- Si el directorio actual es `/home/lisa`, también podrías usar `cp file1 ../lara/`. En este comando, el destino utiliza `..`, que significa «desde la posición actual, sube un nivel». A `..` le sigue `/lara`, por lo que el nombre completo del destino se interpreta como «sube un nivel» (con lo que estarías en `/home`) y, desde ahí, busca el subdirectorio `/lara`.

> [!tip] Consejo
> Si eres nuevo trabajando con Linux, entender los nombres de archivo relativos no siempre resulta sencillo. Sin embargo, existe una alternativa fácil: asegúrate de trabajar siempre con nombres de ruta absolutos. Usar nombres de ruta absolutos implica escribir más, pero es más sencillo y cometerás menos errores.

En el [Capítulo 2](02%20-%20Uso%20de%20Herramientas%20Esenciales.md), «[Uso de herramientas esenciales](02%20-%20Uso%20de%20Herramientas%20Esenciales.md)», aprendiste cómo usar el autocompletado de Bash mediante la tecla Tab para completar comandos. El autocompletado de Bash facilita enormemente el trabajo con comandos largos y también funciona con nombres de archivo. Si tienes un nombre de archivo largo, como `my-long-file-name`, prueba a escribir `my-` y pulsar la tecla Tab. Si en el directorio actual solo existe un archivo cuyo nombre empiece por `my-`, el nombre se completará automáticamente. Si hay más archivos cuyo nombre empiece por `my-`, tendrás que pulsar la tecla Tab dos veces para ver una lista de todos los nombres de archivo disponibles.

### Listado de archivos y directorios

Mientras trabajas con archivos y directorios, resulta útil mostrar el contenido del directorio actual. Para este propósito puedes usar el comando `ls`. Si se utiliza sin argumentos, `ls` muestra el contenido del directorio actual. Algunos argumentos habituales facilitan el trabajo con `ls`. La Tabla 3-4 ofrece un resumen.

> [!important] Tema clave

**Tabla 3-4** Opciones comunes de línea de comandos de `ls`

| Comando | Uso |
| --- | --- |
| `ls -l` | Muestra un listado largo que incluye información sobre las propiedades de los archivos, como la fecha y los permisos. |
| `ls -a` | Muestra todos los archivos, incluidos los archivos ocultos. |
| `ls -lrt` | La opción `-t` muestra los archivos ordenados según la fecha de modificación. Verás los archivos modificados más recientemente al final de la lista gracias a la opción `-r`. Es un comando muy útil. |
| `ls -d` | Muestra los nombres de los directorios y no el contenido de todos los directorios que coincidan con los comodines utilizados con el comando `ls`. |
| `ls -R` | Muestra el contenido del directorio actual además de todos sus subdirectorios; es decir, desciende de forma **R**ecursiva por todos los subdirectorios. |

> [!tip] Consejo
> Un archivo oculto en Linux es un archivo cuyo nombre empieza por un punto. Prueba lo siguiente: `touch .hidden`. A continuación, escribe `ls`. No verás el archivo. Después escribe `ls -a` y lo verás.

Al utilizar `ls` y `ls -l`, notarás que los archivos aparecen codificados por colores. Los distintos colores empleados para los diferentes tipos de archivo facilitan distinguir entre unas clases de archivo y otras. No obstante, no te fíes demasiado de ellos, ya que los colores utilizados dependen de la configuración de una variable que puede ser diferente en otros *shells* de Linux o en otros servidores Linux.

### Copia de archivos y directorios

Para organizar los archivos en tu servidor, a menudo tendrás que copiar archivos. El comando `cp` te ayuda a hacerlo. Copiar un único archivo no es complicado: solo tienes que usar `cp /<path to file> /<path to destination>`. Por ejemplo, para copiar el archivo `/etc/hosts` al directorio `/tmp`, usa `cp /etc/hosts /tmp`. Esto hace que el archivo `hosts` se escriba en `/tmp`.

> [!tip] Consejo
> Si copias un archivo a un directorio pero el directorio de destino no existe, se creará un archivo con el nombre del supuesto directorio de destino. En muchos casos esa no es la mejor solución y sería preferible recibir directamente un mensaje de error. Puedes lograrlo colocando una `/` después del nombre del directorio; por tanto, usa `cp /etc/hosts /tmp/` en lugar de `cp /etc/hosts /tmp`.

Con el comando `cp` también puedes copiar un subdirectorio completo, con su contenido y todo lo que haya debajo. Para ello, utiliza la opción `-r`, que significa recursivo (*recursive*). (También verás la opción `-r` en muchos otros comandos de Linux). Por ejemplo, para copiar el directorio `/etc` y todo lo que contiene al directorio `/tmp`, usarías el comando `cp -r /etc /tmp`.

Cuando utilizas el comando `cp`, debes tener en cuenta los permisos y otras propiedades de los archivos. Sin opciones adicionales, corres el riesgo de que estas propiedades no se copien. Si quieres asegurarte de conservar los permisos actuales, utiliza la opción `-a`, que hace que `cp` trabaje en modo archivo (*archive mode*). Esta opción garantiza que los permisos y todas las demás propiedades de los archivos se conserven durante la copia. Así, para copiar un estado exacto de tu directorio personal y todo lo que contiene al directorio `/tmp`, usa `cp -a ~ /tmp`.

Un caso especial al trabajar con `cp` son los archivos ocultos. De forma predeterminada, los archivos ocultos no se copian. Existen tres soluciones para copiar también los archivos ocultos:

- `cp /somedir/.* /tmp` Copia todos los archivos cuyo nombre empieza por un punto (es decir, los archivos ocultos) a `/tmp`. Mostrará un mensaje de error para los directorios cuyo nombre empiece por un punto dentro de `/somedir`, porque no se ha usado la opción `-r`.
- `cp -a /somedir/ .` Copia el directorio `/somedir` completo, incluido su contenido, al directorio actual. Como resultado, se creará el subdirectorio `somedir` dentro del directorio actual.
- `cp -a /somedir/. .` Copia todos los archivos, tanto normales como ocultos, al directorio actual (fíjate en el espacio entre los dos puntos al final de este comando).

### Movimiento de archivos y directorios

Para mover archivos y directorios se utiliza el comando `mv`. Este comando elimina el archivo de su ubicación actual y lo coloca en la nueva ubicación. También puedes usarlo para renombrar un archivo (que, en realidad, no es otra cosa que copiar y eliminar el archivo original). Veamos algunos ejemplos:

- `mv myfile /tmp` Mueve el archivo `myfile` desde el directorio actual a `/tmp`.
- `mkdir somefiles; mv somefiles /tmp` Primero crea un directorio con el nombre `somefiles` y luego mueve este directorio a `/tmp`. Observa que esta operación también funciona si el directorio contiene archivos.
- `mv myfile mynewfile` Renombra el archivo `myfile` a un nuevo archivo con el nombre `mynewfile`.

### Eliminación de archivos y directorios

La última tarea común de administración de archivos es la eliminación de archivos. Para eliminar archivos y directorios se utiliza el comando `rm`. Cuando este comando se usa sobre un único archivo, se elimina ese archivo. También puedes usarlo sobre directorios que contengan archivos; para ello, incluye la opción `-r`, que de nuevo significa recursivo (*recursive*).

> [!note] Nota
> Muchos comandos disponen de una opción que produce un comportamiento recursivo. En algunos comandos se usa la opción `-R` y en otros se usa la opción `-r`. Resulta confuso, pero simplemente funciona así.

En RHEL 10, si utilizas el comando `rm` como `root`, te pedirá confirmación. El motivo es que, a través de `/root/.bashrc`, `rm` está definido como un alias de `rm -i`. Si no te gusta ese comportamiento, puedes usar la opción `-f` o eliminar el alias de `/root/.bashrc`. Asegúrate de saber bien lo que haces si eliminas esta medida de seguridad, ya que nunca más volverás a recibir una advertencia al eliminar archivos.

En el Ejercicio 3-3 trabajarás con las utilidades habituales de gestión de archivos.

> [!note] Nota
> En este ejercicio los puntos son importantes y se utilizan como parte de los comandos. Para evitar confusiones, cuando normalmente se usaría un punto para indicar el final de una oración, en este ejercicio lo he omitido si sigue inmediatamente a un comando.

> [!example] Ejercicio 3-3: Trabajo con archivos
> 1. Abre un *shell* como usuario normal.
> 2. Escribe `pwd`
>    Deberías estar en el directorio `/home/$USER`.
> 3. Escribe `mkdir newfiles oldfiles`
>    Escribe `ls`
>    Verás los dos directorios que acabas de crear, así como algunos otros directorios que ya existían en el directorio personal del usuario.
> 4. Escribe `touch newfiles/.hidden newfiles/unhidden`
>    Esto crea dos archivos en el directorio `newfiles`.
> 5. Escribe `cd oldfiles`
> 6. Escribe `ls -al`
>    Esto muestra solo dos elementos: `.`, que hace referencia al directorio actual; y `..`, que hace referencia al elemento superior (el directorio padre).
> 7. Escribe `ls -al ../newfiles`
>    En este comando estás utilizando una ruta relativa para hacer referencia al contenido del directorio `/home/$USER/newfiles`.
> 8. Usa el comando `cp -a ../newfiles/ .` (fíjate en el espacio entre la `/` y el `.` al final del comando).
> 9. Escribe `ls -a`
>    Verás que has creado el subdirectorio `newfiles` dentro del directorio `oldfiles`.
> 10. Asegúrate de que sigues en `/home/$USER/oldfiles` y escribe `rm -rf newfiles`
> 11. Ahora usa el comando `cp -a ../newfiles/* .`
>     (Fíjate en el espacio entre el `*` y el `.` aquí). Escribe `ls -al` para ver qué se ha copiado ahora. Comprobarás que el archivo oculto no se ha copiado.
> 12. Para asegurarte de copiar tanto los archivos ocultos como los archivos normales, usa `cp -a ../newfiles/. .`
> 13. Verifica que el comando ha funcionado esta vez usando `ls -al`
>     Notarás que tanto los archivos ocultos como los archivos normales se han copiado correctamente.

## Uso de enlaces

Los enlaces en Linux funcionan como alias asignados a un archivo. Existen los *symbolic links* (enlaces simbólicos) y los *hard links* (enlaces duros). Para entender cómo funciona un enlace, necesitas conocer un poco cómo utiliza los *inodes* el sistema de archivos de Linux para su administración.

### Comprensión de los hard links

Linux almacena los datos administrativos sobre los archivos en *[inodes](../Ap%C3%A9ndices/Glosario.md#^gloss106)*. El *inode* se utiliza para guardar toda la información administrativa de un archivo. Cada archivo en Linux tiene un *inode*, en el que se almacena información importante sobre el archivo:

> [!important] Tema clave

- El bloque de datos donde se almacena el contenido del archivo
- Las fechas de creación, acceso y modificación
- Los permisos
- Los propietarios del archivo

Solo hay un dato importante que no se almacena en el *inode*: el nombre del archivo. Los nombres se guardan en el directorio (que se mantiene en una tabla aparte), y cada nombre de archivo sabe a qué *inode* debe dirigirse para acceder al resto de la información del archivo. Resulta interesante saber que un *inode* desconoce qué nombre tiene; únicamente sabe cuántos nombres están asociados a él. Estos nombres se denominan *[hard links](../Ap%C3%A9ndices/Glosario.md#^gloss098)*. Por lo tanto, todo archivo comienza siempre con un *hard link*, que es el propio nombre del archivo.

Cuando creas un archivo, le asignas un nombre. Básicamente, ese nombre es un *hard link*. En un sistema de archivos Linux se pueden crear múltiples *hard links* hacia un mismo archivo. Esta capacidad resulta útil si un archivo con el mismo contenido debe estar disponible en varias ubicaciones y necesitas una solución sencilla para mantener sincronizado dicho contenido. Si se aplica un cambio en cualquiera de los *hard links*, también se reflejará en todos los demás, porque todos los *hard links* apuntan a los mismos bloques de datos. Sin embargo, los *hard links* tienen ciertas restricciones:

- Todos los *hard links* deben existir en el mismo dispositivo (partición, *logical volume*, etc.).
- No se pueden crear *hard links* hacia directorios.
- Cuando se elimina el último nombre (*hard link*) de un archivo, también se elimina el acceso a los datos del archivo.

La ventaja de los *hard links* es que no existe ninguna diferencia entre el primer *hard link* y el segundo. Ambos son simplemente *hard links*, de modo que si se elimina el primer *hard link* que existió para un archivo, esto no afecta a los demás *hard links* que sigan existiendo. El sistema operativo Linux utiliza enlaces en muchas ubicaciones para hacer que los archivos sean más accesibles.

### Comprensión de los symbolic links

Un *[symbolic link](../Ap%C3%A9ndices/Glosario.md#^gloss252)* (también conocido como *soft link*) no enlaza directamente al *inode*, sino al nombre del archivo. Esto hace que los *symbolic links* sean mucho más flexibles, pero también conlleva algunas desventajas. La ventaja de los *symbolic links* es que pueden apuntar a archivos ubicados en otros dispositivos, así como a directorios. La principal desventaja es que, si se elimina el archivo original, el *symbolic link* queda roto (inválido) y deja de funcionar.

La Figura 3-1 muestra una descripción esquemática de cómo se relacionan entre sí los *inodes*, los *hard links* y los *symbolic links*.

![Figura 3-1 Descripción general de enlaces e inodes](../assets/03fig01.jpg)

***Figura 3-1** Descripción general de enlaces e inodes*

> [!abstract]- Diagrama interactivo en Mermaid (Figura 3-1)
> ```mermaid
> flowchart TD
>     SL["symbolic link (enlace simbólico)"] --> HL2["hard link (enlace duro)"]
>     HL1["hard link (enlace duro)"] --> INODE["inode"]
>     HL2 --> INODE
>     INODE --> DB["data blocks (bloques de datos)"]
>     INODE --> DB
> ```

### Creación de enlaces

Para crear enlaces se utiliza el comando **`ln`**. Emplea el mismo orden de parámetros que **`cp`** y **`mv`**: primero se indica el nombre de origen y después el nombre de destino. Si deseas crear un *symbolic link*, utiliza la opción **`-s`** y luego especifica el archivo o directorio de origen y el de destino. Existe una restricción importante: para poder crear *hard links*, debes ser el propietario del elemento al que deseas enlazar.

La Tabla 3-5 muestra algunos ejemplos.

> [!important] Tema clave

**Tabla 3-5** Ejemplos de uso de **`ln`**

| Comando | Explicación |
| --- | --- |
| **`ln /etc/hosts .`** | Crea un enlace al archivo `/etc/hosts` en el directorio actual |
| **`ln -s /etc/hosts .`** | Crea un *symbolic link* al archivo `/etc/hosts` en el directorio actual |
| **`ln -s /home /tmp`** | Crea un *symbolic link* al directorio `/home` dentro del directorio `/tmp` |

El comando **`ls`** revela si un archivo es un enlace:

- En la salida del comando **`ls -l`**, el primer carácter es una `l` si el archivo es un *symbolic link*.
- Si un archivo es un *symbolic link*, la salida de **`ls -l`** muestra el nombre del elemento al que apunta después del nombre del archivo.
- Si un archivo es un *hard link*, **`ls -l`** muestra el contador de *hard links*. En la salida del Ejemplo 3-3, corresponde al número `3` que aparece justo antes de `root root` para el archivo `hosts`.

**Ejemplo 3-3** Visualización de propiedades de enlaces con **`ls -l`**

```bash
[root@localhost tmp]# \ls -l
total 3
lrwxrwxrwx. 1 root root 5 Jan 19 04:38 home -> /home
-rw-r--r--. 3 root root 158 Jun 7 2013 hosts
```

> [!note] Nota
> En el Ejemplo 3-3, el comando utilizado es **`\ls -l`**, no **`ls -l`**. De forma predeterminada, el comando **`ls`** es un alias que se encarga de aplicar distintos colores al mostrar la salida de **`ls`**; la barra invertida (**`\`**) delante del comando hace que no se utilice el alias.

### Eliminación de enlaces

Eliminar enlaces puede resultar peligroso. Para ver por qué, analiza el siguiente procedimiento:

1. Crea un directorio llamado `test` en tu directorio personal: **`mkdir ~/test`**
2. Copia todos los archivos cuyo nombre empiece por `a`, `b`, `c`, `d` o `e` desde `/etc` a este directorio: `cp /etc/[a-e]* ~/test`
3. Escribe **`ls -l ~/test/`** para verificar el contenido del directorio `test`.
4. Asegúrate de encontrarte en tu directorio personal ejecutando **`cd`** sin argumentos.
5. Escribe **`ln -s test link`**
6. Escribe **`rm link`**. Esto elimina el *symbolic link*. (*No* utilices **`-r`** ni **`-f`** para eliminar *symbolic links*, aunque apunten a subdirectorios).
7. Escribe **`ls -l`**. Verás que el *symbolic link* se ha eliminado.
8. Hagámoslo de nuevo. Escribe **`ln -s test link`** para volver a crear el enlace.
9. Escribe **`rm -rf link/`** (que es lo que obtendrías al usar el autocompletado de línea de comandos de Bash).
10. Escribe **`ls`**. Verás que el enlace al directorio sigue existiendo.
11. Escribe **`ls test/`**. Verás que el directorio `test` ahora está vacío.

En el Ejercicio 3-4 aprenderás a trabajar con *symbolic links* y *hard links*.

> [!example] Ejercicio 3-4: Trabajo con symbolic links y hard links
> 1. Abre una *shell* como el usuario **`student`**.
> 2. Desde tu directorio personal, escribe **`ln /etc/passwd .`** (¡Asegúrate de que el comando termine con un punto precedido por un espacio!). Este comando devolverá un error de «operation not permitted» porque no eres el propietario de `/etc/passwd`.
> 3. Escribe **`ln -s /etc/passwd .`** (De nuevo, ¡asegúrate de que el comando termine con un espacio y un punto!). Esto sí funciona; no es necesario ser el propietario para crear un *symbolic link*.
> 4. Escribe **`ln -s /etc/hosts`** (esta vez sin ningún punto al final del comando). Observarás que este comando también funciona: si no se especifica el destino, el enlace se crea en el directorio actual.
> 5. Escribe **`touch newfile`** y crea un *hard link* hacia este archivo usando **`ln newfile linkedfile`**
> 6. Escribe **`ls -l`** y fíjate en el contador de enlaces de `newfile` y `linkedfile`, que ahora tiene el valor `2`.
> 7. Escribe **`ln -s newfile symlinkfile`** para crear un *symbolic link* hacia `newfile`.
> 8. Escribe **`rm newfile`**
> 9. Escribe **`cat symlinkfile`**. Obtendrás un mensaje de error «no such file or directory» porque no se pudo encontrar el archivo original.
> 10. Escribe **`cat linkedfile`**. Esto no produce ningún problema.
> 11. Escribe **`ls -l`** y observa cómo se muestra `symlinkfile`. Fíjate también en `linkedfile`, cuyo contador de enlaces ahora es `1`.
> 12. Escribe **`ln linkedfile newfile`**
> 13. Escribe **`ls -l`** de nuevo. Verás que se ha restaurado la situación original.

## Trabajo con archivos empaquetados y comprimidos

Otra tarea importante relacionada con los archivos es la gestión de archivos empaquetados (*archives*) y comprimidos. Para crear un archivo empaquetado en un equipo Linux se suele utilizar el comando *[tar](../Ap%C3%A9ndices/Glosario.md#^gloss243)*. Este comando se diseñó originalmente para enviar archivos en flujo continuo a una cinta sin aplicar compresión, y todavía hoy no comprime nada de forma predeterminada. Si además deseas comprimir los archivos, debes utilizar una herramienta de compresión específica o indicar una opción que comprima el archivo empaquetado mientras se crea. En esta sección aprenderás a trabajar con archivos empaquetados y comprimidos.

### Gestión de archivos empaquetados con tar

La utilidad Tape ARchiver (**`tar`**) se emplea para empaquetar archivos. Aunque originalmente se diseñó para volcar archivos a una cinta de respaldo, en su uso actual **`tar`** se utiliza principalmente para escribir archivos dentro de un único archivo empaquetado. Para el examen RHCSA debes ser capaz de realizar cuatro tareas clave con **`tar`**:

- Crear un archivo empaquetado
- Listar el contenido de un archivo empaquetado
- Extraer un archivo empaquetado
- Comprimir y descomprimir archivos empaquetados

#### Creación de archivos empaquetados con tar

Para crear un archivo empaquetado, utiliza la sintaxis siguiente: **`tar -cf archivename.tar /files-you-want-to-archive`**. Si deseas ver lo que ocurre durante el proceso, añade también la opción **`-v`**. Para incluir archivos en un archivo empaquetado necesitas al menos permisos de lectura sobre el archivo y permisos de ejecución sobre el directorio en el que reside. Ejecuta **`tar -cvf /root/homes.tar /home`** como usuario `root` para guardar el contenido del directorio `/home` y todo lo que cuelga de él en el archivo `homes.tar` dentro del directorio `/root`. Fíjate en las opciones empleadas; el orden de estas opciones es importante.

Originalmente, **`tar`** no llevaba guion (**`-`**) delante de sus opciones. Las implementaciones modernas de **`tar`** usan el guion, al igual que el resto de programas de Linux, pero siguen admitiendo la sintaxis antigua sin guion por compatibilidad hacia atrás. Para consultar un resumen completo de las opciones relevantes, consulta la Tabla 3-6 en la sección siguiente.

Al gestionar archivos empaquetados con **`tar`**, también es posible añadir un archivo a un empaquetado existente o actualizarlo. Para añadir un archivo a un empaquetado, utiliza la opción **`-r`**. Por ejemplo, ejecuta **`tar -rvf /root/homes.tar /etc/hosts`** para añadir el archivo `/etc/hosts` al empaquetado.

Para actualizar un archivo empaquetado ya existente puedes usar la opción **`-u`**. Así, ejecuta **`tar -uvf /root/homes.tar /home`** para escribir en el archivo empaquetado las versiones más recientes de todos los archivos de `/home`.

#### Inspección y extracción de archivos tar

Antes de extraer un archivo, conviene saber qué contiene. Para comprobarlo se utiliza la opción **`-t`**. Escribe, por ejemplo, **`tar -tvf /root/homes.tar`** para ver el contenido del archivo `tar`.

> [!tip] Consejo
> Es una buena práctica crear los archivos empaquetados con una extensión como `.tar` o `.tgz` para reconocerlos fácilmente, pero no todo el mundo lo hace. Si crees que un archivo es un empaquetado `tar` y no estás seguro, usa el comando **`file`**. Por ejemplo, si escribes **`file somefile`**, el comando **`file`** analiza su contenido y muestra en la línea de comandos de qué tipo de archivo se trata.

Para extraer el contenido de un archivo empaquetado, utiliza **`tar -xvf /archivename.tar`**. Este comando extrae el contenido en el directorio *actual*. Esto significa que si te encuentras en `/root` al ejecutar **`tar -xvf /root/homes.tar`**, y el archivo contiene un directorio `/home`, tras la extracción tendrás un nuevo directorio `/root/home` con todo el contenido del archivo. Puede que eso no sea lo que pretendías. Existen dos soluciones para colocar el contenido extraído exactamente donde lo necesitas:

- Antes de extraer el archivo empaquetado, utiliza el comando **`cd`** para desplazarte al directorio en el que deseas realizar la extracción.
- Utiliza la opción **`-C /targetdir`** para especificar el directorio de destino donde quieres extraer los archivos. Por ejemplo, si deseas colocar el contenido del archivo `/root/homes.tar` en el directorio `/tmp`, puedes usar **`tar -xvf homes.tar -C /tmp`**.

Además de extraer un archivo empaquetado completo, también es posible extraer un único archivo de su interior. Para ello, utiliza **`tar -xvf /archivename.tar file-you-want-to-extract`**. Por ejemplo, si tu archivo `etc.tar` contiene el archivo `/etc/hosts` y deseas extraerlo, ejecuta **`tar -xvf /root/etc.tar etc/hosts`**.

### Uso de la compresión

Muchos archivos contienen gran cantidad de redundancia. Los programas de *[compresión](../Ap%C3%A9ndices/Glosario.md#^gloss036)* permiten reducir el espacio en disco que ocupan los archivos eliminando dicha redundancia. Si no hay redundancia, no ganarás mucho al comprimir. En todos los ejemplos del comando **`tar`** vistos hasta ahora no se ha comprimido ni un solo byte. Originalmente, tras crear el archivo empaquetado, había que comprimirlo con una utilidad de compresión independiente, como *[gzip](../Ap%C3%A9ndices/Glosario.md#^gloss097)* o *[bzip2](../Ap%C3%A9ndices/Glosario.md#^gloss025)*. Una vez creado `home.tar`, puedes comprimirlo con **`gzip home.tar`**. **`gzip`** sustituye `home.tar` por su versión comprimida, `home.tar.gz`, que ocupa considerablemente menos espacio.

Como alternativa a **`gzip`**, puedes utilizar la utilidad **`bzip2`**. Originalmente, **`bzip2`** empleaba un algoritmo de compresión más eficiente que generaba archivos más pequeños, pero actualmente apenas existe diferencia de tamaño entre el resultado de **`bzip2`** y el de **`gzip`**. Otra alternativa para comprimir archivos es la utilidad *[xz](../Ap%C3%A9ndices/Glosario.md#^gloss294)*.

Para descomprimir archivos que hayan sido comprimidos con **`gzip`** o **`bzip2`**, puedes usar las utilidades **`gunzip`** y **`bunzip2`**; practicarás con algunos ejemplos de este comando en el Ejercicio 3-5.

Como alternativa a invocar estas utilidades por separado desde la línea de comandos, puedes incluir la opción **`-z`** (**`gzip`**), **`-J`** (**`xz`**) o **`-j`** (**`bzip2`**) al crear el archivo empaquetado con **`tar`**. Al utilizar esta opción, el archivo se comprime inmediatamente mientras se crea. No es necesario indicar esta opción al extraer: la utilidad **`tar`** detecta el contenido comprimido y lo descomprime automáticamente. En el Ejercicio 3-5 pondrás en práctica estas habilidades recién adquiridas con **`tar`**. La Tabla 3-6 ofrece un resumen de las opciones más importantes de **`tar`**.

> [!important] Tema clave

**Tabla 3-6** Resumen de opciones de **`tar`**

| Opción | Uso |
| --- | --- |
| **`c`** | Crea un archivo empaquetado. |
| **`v`** | Muestra salida detallada (*verbose*) mientras **`tar`** trabaja. |
| **`t`** | Muestra el contenido de un archivo empaquetado. |
| **`z`** | Comprime/descomprime el archivo empaquetado al crearlo mediante **`gzip`**. |
| **`j`** | Comprime/descomprime el archivo empaquetado mediante **`bzip2`**. |
| **`J`** | Comprime/descomprime el archivo empaquetado mediante **`xz`**. |
| **`x`** | Extrae un archivo empaquetado. |
| **`u`** | Actualiza un archivo empaquetado; solo se escriben en él los archivos más recientes. |
| **`C`** | Cambia el directorio de trabajo antes de ejecutar el comando. |
| **`r`** | Añade archivos al final de un archivo empaquetado. |

> [!example] Ejercicio 3-5: Uso de tar
> 1. Utiliza **`sudo -i`** para abrir una *shell* de `root` en tu servidor. Al hacerlo, el directorio personal del usuario `root` pasará a ser el directorio actual, de modo que todos los nombres de archivo relativos usados en este ejercicio harán referencia a `/root/`.
> 2. Escribe **`tar cvf etc.tar /etc`** para empaquetar el contenido del directorio `/etc`.
> 3. Escribe **`file etc.tar`** y lee la información que muestra el comando. Debería parecerse a lo siguiente:
>    ```bash
>    [root@server1 ~]# file etc.tartar: POSIX tar archive (GNU)
>    ```
> 4. Escribe **`gzip etc.tar`** para comprimir el archivo `tar`, lo que lo empaqueta en el archivo `etc.tar.gz`.
> 5. Escribe **`tar tvf etc.tar.gz`**. Observa que el comando **`tar`** no tiene ningún problema para leer un archivo comprimido con **`gzip`**. Fíjate también en que el contenido del archivo empaquetado está compuesto únicamente por rutas relativas.
> 6. Escribe **`tar xvf etc.tar.gz etc/hosts`**
> 7. Escribe **`ls -R`**. Verás que se ha creado un subdirectorio `etc` en el directorio actual, y dentro de ese subdirectorio se ha restaurado el archivo `hosts`.
> 8. Escribe **`gunzip etc.tar.gz`**. Esto descomprime el archivo comprimido, pero no modifica nada más con respecto al comando **`tar`**.
> 9. Escribe **`tar xvf etc.tar -C /tmp etc/passwd`**. Esto extrae el archivo de contraseñas, incluida su ruta relativa, en el directorio `/tmp`. Usa **`ls -l /tmp/etc/passwd`** para verificarlo.
> 10. Escribe **`tar cjvf homes.tar /home`**. Esto crea un archivo empaquetado y comprimido del directorio `/home` en el directorio personal del usuario `root`.
> 11. Escribe `rm -f *gz *tar` para eliminar del directorio personal `/root` todos los archivos generados durante los ejercicios de este capítulo.

## Resumen

En este capítulo aprendiste a trabajar con herramientas esenciales de gestión de archivos. Viste cómo se organiza por defecto la estructura de directorios de Linux y qué tipos de archivos cabe esperar en cada directorio. También aprendiste a orientarte dentro de la estructura de directorios y a manipular archivos.

---

## Tareas de preparación para el examen

Tal como se menciona en la sección «Cómo usar este libro» de la Introducción, dispones de varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, marcados con el icono de Tema clave en el margen de la página. La Tabla 3-7 incluye una referencia a estos temas clave y el elemento en el que se encuentra cada uno.

> [!important] Tema clave

**Tabla 3-7** Temas clave del Capítulo 3

| Elemento de tema clave | Descripción |
| --- | --- |
| Tabla 3-2 | Descripción general del FHS |
| Tabla 3-3 | Resumen de comodines (*wildcards*) |
| Párrafo | Definición de nombre de archivo absoluto |
| Párrafo | Definición de nombre de archivo relativo |
| Tabla 3-4 | Opciones comunes de línea de comandos de **`ls`** |
| Párrafo | Definición de *inode* |
| Tabla 3-5 | Ejemplos de uso de **`ln`** |
| Tabla 3-6 | Resumen de opciones de **`tar`** |

## Completar tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de respuestas de tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completadas para que puedas comprobar tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[Filesystem Hierarchy Standard (FHS)](../Ap%C3%A9ndices/Glosario.md#^gloss080)

[mount](../Ap%C3%A9ndices/Glosario.md#^gloss143)

[directorio raíz (root directory)](../Ap%C3%A9ndices/Glosario.md#^gloss214)

[dispositivo (device)](../Ap%C3%A9ndices/Glosario.md#^gloss054)

[directorio (directory)](../Ap%C3%A9ndices/Glosario.md#^gloss057)

[carpeta (folder)](../Ap%C3%A9ndices/Glosario.md#^gloss084)

[nombre de archivo absoluto (absolute filename)](../Ap%C3%A9ndices/Glosario.md#^gloss003)

[ruta (path)](../Ap%C3%A9ndices/Glosario.md#^gloss170)

[nombre de archivo relativo (relative filename)](../Ap%C3%A9ndices/Glosario.md#^gloss205)

[inode](../Ap%C3%A9ndices/Glosario.md#^gloss106)

[hard link](../Ap%C3%A9ndices/Glosario.md#^gloss098)

[symbolic link](../Ap%C3%A9ndices/Glosario.md#^gloss252)

[**`tar`**](../Ap%C3%A9ndices/Glosario.md#^gloss243)

[compresión (compression)](../Ap%C3%A9ndices/Glosario.md#^gloss036)

[**`gzip`**](../Ap%C3%A9ndices/Glosario.md#^gloss097)

[**`bzip2`**](../Ap%C3%A9ndices/Glosario.md#^gloss025)

[**`xz`**](../Ap%C3%A9ndices/Glosario.md#^gloss294)

## Preguntas de repaso

Las preguntas siguientes están diseñadas para ayudarte a comprobar tus conocimientos sobre conceptos, terminología y amplitud del temario. Puedes consultar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que-R1)**. ¿A qué directorio acudirías si estuvieras buscando archivos de configuración? ^ch03que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que-R2)**. ¿Qué comando te permite mostrar una lista del contenido del directorio actual con los archivos más recientes en primer lugar? ^ch03que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que-R3)**. ¿Qué comando te permite renombrar el archivo `myfile` a `yourfile`? ^ch03que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que-R4)**. ¿Qué comando te permite eliminar por completo una estructura de directorios, incluido todo su contenido? ^ch03que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que-R5)**. ¿Cómo creas un enlace al directorio `/tmp` dentro de tu directorio personal? ^ch03que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que-R6)**. ¿Cómo copiarías todos los archivos cuyo nombre empiece por *a*, *b* o *c* desde el directorio `/etc` a tu directorio actual? ^ch03que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que-R7)**. ¿Qué comando te permite crear un enlace al directorio `/etc` dentro de tu directorio personal? ^ch03que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que-R8)**. ¿Cuál es la forma segura de eliminar un *symbolic link* que apunta a un directorio? ^ch03que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que-R9)**. ¿Cómo creas un archivo empaquetado y comprimido de los directorios `/etc` y `/home` y lo guardas en `/tmp/etchome.tgz`? ^ch03que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch03que-R10)**. ¿Cómo extraerías el archivo `/etc/passwd` de `/tmp/etchome.tgz` que creaste en el paso anterior? ^ch03que-R10a

---

## Laboratorio de fin de capítulo

En este capítulo aprendiste a realizar tareas básicas de gestión de archivos. Administrar archivos es una labor fundamental para cualquier administrador Linux. Este laboratorio de fin de capítulo te permite practicar estas habilidades y asegurarte de dominarlas antes de presentarte al examen RHCSA.

## Laboratorio 3.1

1. Inicia sesión como el usuario **`student`** y utiliza **`sudo -i`** para abrir una *shell* de `root`. En el directorio personal de `root`, crea un único archivo empaquetado que contenga el contenido del directorio `/home` y del directorio `/etc`. Utiliza el nombre `/root/essentials.tar` para el archivo empaquetado.
2. Copia este archivo empaquetado en el directorio `/tmp`. Crea también un *hard link* a este archivo en el directorio `/`.
3. Renombra el archivo `/essentials.tar` a **`/archive.tar`**.
4. Crea un *symbolic link* en el directorio personal del usuario `root` que apunte a `/archive.tar`. Utiliza el nombre **`link.tar`** para el *symbolic link*.
5. Elimina el archivo `/archive.tar` y comprueba qué ocurre con el *symbolic link*. Elimina también el *symbolic link*.
6. Comprime el archivo `/root/essentials.tar`.

---

[← Cap. 02](02%20-%20Uso%20de%20Herramientas%20Esenciales.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 04 →](04%20-%20Trabajo%20con%20Archivos%20de%20Texto.md)
