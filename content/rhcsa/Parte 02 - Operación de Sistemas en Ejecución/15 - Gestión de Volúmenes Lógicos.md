---
title: "Capítulo 15: Gestión de Volúmenes Lógicos"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 02 - Operación de Sistemas en Ejecución"
chapter: 15
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - lvm
  - almacenamiento
---

# Capítulo 15: Gestión de Volúmenes Lógicos

[← Cap. 14](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 16 →](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/16%20-%20Gesti%C3%B3n%20B%C3%A1sica%20del%20Kernel.md)

En este capítulo se tratan los siguientes temas:

- Comprensión de LVM
- Creación de volúmenes lógicos LVM
- Redimensionamiento de volúmenes lógicos LVM

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Crear y eliminar volúmenes físicos (*physical volumes*)
- Asignar volúmenes físicos a grupos de volúmenes (*volume groups*)
- Crear y eliminar volúmenes lógicos (*logical volumes*)
- Ampliar volúmenes lógicos existentes

En el [Capítulo 14](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md), «[Gestión de almacenamiento](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md)», aprendiste a administrar particiones en un disco duro. Crear múltiples particiones en un disco resulta útil porque permite mantener distintos tipos de datos en particiones separadas, pero no ofrece demasiada flexibilidad. En este capítulo aprenderás a trabajar con *Logical Volume Manager* (LVM), que proporciona funciones como el redimensionamiento sencillo y los volúmenes multidispositivo, lo que hace mucho más flexible el trabajo con el almacenamiento. Para realizar los ejercicios de este capítulo necesitas disponer de un total de cuatro discos, tal como se describe en el [Capítulo 14](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md).

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer todo este capítulo en detalle o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de conocimientos en estos temas, lee el capítulo completo. La Tabla 15-1 enumera los encabezados principales de este capítulo y las preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 15-1** Correspondencia entre secciones y preguntas de «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Comprensión de LVM | 1–3 |
| Creación de volúmenes lógicos LVM | 4–7 |
| Redimensionamiento de volúmenes lógicos LVM | 8–10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que1)**. ¿Cuál de los siguientes no es un componente estándar en una configuración de LVM? ^ch15que1a

- **a**. Volumen lógico (*Logical Volume*)
- **b**. Sistema de archivos
- **c**. Grupo de volúmenes (*Volume Group*)
- **d**. Volumen físico (*Physical Volume*)

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que2)**. ¿Cuál de las siguientes no es una característica de LVM? ^ch15que2a

- **a**. Redimensionamiento de volúmenes
- **b**. Sustitución en caliente de un disco defectuoso
- **c**. *Copy-on-write* (copia en escritura)
- **d**. *Snapshots* (instantáneas)

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que3)**. ¿Cuál de los siguientes no suele utilizarse como volumen físico? ^ch15que3a

- **a**. Unidad SAN
- **b**. Partición
- **c**. Archivo
- **d**. Disco SATA

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que4)**. ¿Qué tipo de partición necesitas en una partición GPT para marcarla con el tipo de partición LVM? ^ch15que4a

- **a**. `83`
- **b**. `8e`
- **c**. `8300`
- **d**. `8e00`

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que5)**. ¿Cuál de los siguientes comandos muestra correctamente cómo crear un volumen lógico que utilice el 50 % del espacio en disco disponible en el grupo de volúmenes? ^ch15que5a

- **a**. **`vgadd -n lvdata -l +50%FREE vgdata`**
- **b**. **`lvcreate lvdata -l 50%FREE vgdata`**
- **c**. **`lvcreate -n lvdata -l 50%FREE vgdata`**
- **d**. **`lvadd -n lvdata -l 50% FREE /dev/vgdata`**

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que6)**. ¿Qué comandos muestran una vista general de los volúmenes físicos disponibles? (Elige dos). ^ch15que6a

- **a**. **`pvshow`**
- **b**. **`pvdisplay`**
- **c**. **`pvs`**
- **d**. **`pvlist`**

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que7)**. ¿Cuáles de los siguientes son nombres de dispositivo correctos para el volumen lógico `lvdata` en el grupo de volúmenes `vgdata`? ^ch15que7a

- **a**. `/dev/vgdata-lvdata`
- **b**. `/dev/mapper/vgdata-lvdata`
- **c**. `/dev/mapper/vgdata/lvdata`
- **d**. `/dev/vgdata/lvdata`

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que8)**. ¿Qué afirmación sobre el redimensionamiento de volúmenes lógicos LVM *no* es cierta? ^ch15que8a

- **a**. El sistema de archivos Ext4 puede aumentarse y reducirse de tamaño.
- **b**. Utiliza **`lvextend`** con la opción **`-r`** para redimensionar automáticamente el sistema de archivos.
- **c**. El sistema de archivos XFS no se puede redimensionar.
- **d**. Para aumentar el tamaño de un volumen lógico, necesitas espacio asignable en el grupo de volúmenes.

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que9)**. Quieres eliminar el volumen físico `/dev/sdd2` del grupo de volúmenes `vgdata`. ¿Cuál de las siguientes afirmaciones sobre el procedimiento de eliminación *no* es cierta? ^ch15que9a

- **a**. El sistema de archivos debe admitir la reducción de tamaño.
- **b**. Necesitas que la cantidad de *extents* utilizados en `/dev/sdd2` esté disponible en los dispositivos restantes.
- **c**. Antes de poder usar **`vgreduce`**, debes mover los *extents* utilizados a los volúmenes restantes.
- **d**. Utiliza **`pvmove`** para mover los *extents* utilizados.

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que10)**. Has ampliado el tamaño de un volumen lógico sin ampliar el sistema de archivos XFS que contiene. ¿Cuál de las siguientes soluciones puedes utilizar para corregirlo? ^ch15que10a

- **a**. Usa **`lvresize`** de nuevo, pero esta vez con la opción **`-r`**. El comando redimensionará únicamente el sistema de archivos.
- **b**. Devuelve el volumen lógico a su tamaño original y vuelve a ejecutar **`lvresize -r`**.
- **c**. Usa **`fsresize`** para redimensionar el sistema de archivos más adelante.
- **d**. Usa **`xfs_growfs`** para ampliar el sistema de archivos hasta el tamaño disponible en el volumen lógico.

---

## Temas fundamentales

## Comprensión de LVM

En los primeros tiempos de los servidores Linux, el almacenamiento se gestionaba creando particiones en los discos. Aunque este enfoque funciona, presenta algunas desventajas, la más importante de las cuales es que las particiones son rígidas. Por ese motivo se introdujo *Logical Volume Manager* (LVM). Mientras que no es posible ampliar dinámicamente una partición que se está quedando sin espacio en disco, esta operación sí es posible al trabajar con LVM. LVM ofrece además muchas otras ventajas, y en este capítulo conocerás algunas de ellas.

### Arquitectura de LVM

En la arquitectura de LVM pueden distinguirse varias capas. En la capa más baja se encuentran los dispositivos de bloques (*block devices*). Estos pueden ser cualquier dispositivo de almacenamiento, como discos completos, particiones, unidades lógicas (LUN) en una red de área de almacenamiento (SAN) y cualquier otra opción disponible en las topologías de almacenamiento modernas. En este capítulo aprenderás a utilizar particiones como volúmenes físicos (*Physical Volumes*), lo cual es una práctica recomendada y, además, una habilidad que debes dominar para aprobar el examen RHCSA. Al utilizar particiones en lugar de dispositivos de disco completos, resulta fácil para otras herramientas reconocer que ya se ha configurado algún tipo de almacenamiento en el dispositivo de bloques, lo que reduce la probabilidad de que se produzcan errores de configuración.

Los dispositivos de almacenamiento deben marcarse como volúmenes físicos, lo que los hace utilizables en un entorno LVM y accesibles para otras utilidades que intenten acceder al volumen lógico. Los dispositivos de almacenamiento marcados como volúmenes físicos pueden añadirse al grupo de volúmenes (*Volume Group*), que constituye la abstracción de todo el almacenamiento disponible.

Esta «abstracción» significa que el grupo de volúmenes no es algo fijo, sino que puede redimensionarse cuando sea necesario, lo que permite añadir más espacio a nivel del grupo de volúmenes cuando los volúmenes se quedan sin espacio en disco. Esto se consigue agregando más dispositivos de bloques al grupo de volúmenes. La idea es sencilla: si te estás quedando sin espacio en disco en un volumen lógico, tomas espacio disponible del grupo de volúmenes. Y si no hay espacio disponible en el grupo de volúmenes, simplemente lo amplías añadiendo un volumen físico. Este enfoque permite configurar un grupo de volúmenes multidispositivo.

A partir del espacio en disco del grupo de volúmenes se crean los volúmenes lógicos (*Logical Volumes*). Los volúmenes lógicos no actúan directamente sobre los discos, sino que obtienen su espacio en disco del espacio disponible en el grupo de volúmenes. Esto implica que un volumen lógico puede estar compuesto por almacenamiento disponible procedente de múltiples volúmenes físicos, lo que añade una importante capa de flexibilidad adicional a la configuración de almacenamiento.

> [!note] Nota
> Es recomendable evitar que los volúmenes lógicos se extiendan a través de múltiples volúmenes físicos. Si uno de los volúmenes físicos falla, todos los archivos del sistema de archivos LVM quedarán inaccesibles. Si realmente deseas crear volúmenes lógicos multidispositivo, debes asegurarte de utilizar algún tipo de redundancia a nivel de disco, como una configuración RAID.

Los sistemas de archivos propiamente dichos se crean sobre los volúmenes lógicos. Dado que los volúmenes lógicos son flexibles en cuanto a su tamaño, los sistemas de archivos también lo son. Si un sistema de archivos se está quedando sin espacio en disco, resulta relativamente sencillo ampliarlo o reducirlo, siempre que el sistema de archivos lo permita. Ten en cuenta que, para redimensionar sistemas de archivos al cambiar el tamaño de los volúmenes lógicos, dichos sistemas de archivos deben ofrecer soporte para esa capacidad.

La Figura 15-1 ofrece una vista general de la arquitectura de LVM.

> [!important] Tema clave

![Figura 15-1 Vista general de la arquitectura de LVM](../assets/15fig01.jpg)

***Figura 15-1** Vista general de la arquitectura de LVM*

> [!abstract]- Diagrama interactivo en Mermaid (Figura 15-1)
> ```mermaid
> flowchart TD
>     D1[("Disk / Physical Volume (PV)")] --> VG(["Volume Group (VG)"])
>     D2[("Disk / Physical Volume (PV)")] --> VG
>     D3[("Disk / Physical Volume (PV)")] --> VG
>     VG --> LV1["Logical Volume (LV)"]
>     VG --> LV2["Logical Volumes (LV)"]
>     VG --> LV3["Logical Volume (LV)"]
>     LV3 -.- LV3EXT["Espacio extensible (redimensionamiento)"]
>     style LV3EXT stroke-dasharray: 5 5
>     LV1 --> FS["File Systems (sistemas de archivos)"]
>     LV2 --> FS
>     LV3 --> FS
> ```

### Características de LVM

LVM destaca por varias razones. La más importante es su flexibilidad. Los volúmenes ya no están ligados a las limitaciones de los discos duros físicos e incluso pueden ser más grandes que el disco duro de mayor capacidad disponible. Si se necesita espacio de almacenamiento adicional, se puede ampliar fácilmente el grupo de volúmenes añadiendo un nuevo volumen físico, de modo que pueda asignarse más espacio en disco a los volúmenes lógicos. También es posible reducir el tamaño de un volumen lógico, pero únicamente si el sistema de archivos creado sobre dicho volumen admite la reducción de tamaño. Ext4 admite tanto la ampliación como la reducción; el tamaño de XFS solo puede aumentarse.

Otra razón importante por la que los administradores prefieren utilizar LVM es el soporte de *snapshots* (instantáneas). Un *[snapshot](../Ap%C3%A9ndices/Glosario.md#^gloss236)* conserva el estado actual de un volumen lógico y puede utilizarse para revertir a una situación anterior o para realizar una copia de seguridad del sistema de archivos del volumen lógico mientras el volumen está abierto. El uso de *snapshots* resulta esencial en las estrategias de copias de seguridad.

Los *snapshots* de LVM se crean copiando los datos administrativos del volumen lógico (los metadatos) que describen el estado actual de los archivos en un volumen de *snapshot*. Mientras nada cambie, desde los metadatos del *snapshot* de LVM se direccionan los bloques originales en el volumen de origen. Cuando se modifican bloques, los bloques que contienen el estado anterior del archivo se copian al volumen de *snapshot*, motivo por el cual este irá creciendo.

Este método garantiza que, al acceder a un volumen de *snapshot* de LVM, se pueda consultar el estado exacto que tenían los archivos en el momento en que se creó el *snapshot*. Dado que el *snapshot* crecerá a medida que cambien los archivos en el volumen original, al planificar *snapshots* debes asegurarte de disponer de suficiente espacio en disco. Además, los *snapshots* están pensados para ser temporales: una vez que un *snapshot* ha cumplido su propósito, puede eliminarse.

Una tercera ventaja importante de utilizar volúmenes lógicos LVM es la posibilidad de sustituir hardware defectuoso con facilidad. Si un disco duro está fallando, los datos pueden moverse dentro del grupo de volúmenes (mediante el comando **`pvmove`**), el disco defectuoso puede retirarse del grupo de volúmenes y añadirse un nuevo disco duro de forma dinámica, sin necesidad de tiempo de inactividad para el propio volumen lógico.

## Creación de volúmenes lógicos LVM

La creación de volúmenes lógicos LVM implica crear las tres capas de la arquitectura LVM. Primero debes convertir dispositivos físicos, como discos o particiones, en volúmenes físicos (PV, *Physical Volumes*); después debes crear el grupo de volúmenes (VG, *Volume Group*) y asignarle los PV. Como último paso, debes crear el volumen lógico (LV, *Logical Volume*) en sí. En esta sección aprenderás qué implica la creación de estas tres capas.

Existen diferentes utilidades para crear volúmenes lógicos LVM. Este capítulo se centra en el uso de las utilidades de línea de comandos. Son relativamente fáciles de usar y están disponibles en todos los entornos (tanto si ejecutas una interfaz gráfica como si no).

> [!tip] Consejo
> Para el examen RHCSA no necesitas en absoluto memorizar los comandos que se ven en este capítulo. En realidad, solo necesitas recordar **`pv`**, **`vg`** y **`lv`**. Abre una línea de comandos, escribe **`pv`** y pulsa la tecla Tab dos veces. Esto mostrará todos los comandos que comienzan por *pv*, que son todos los comandos utilizados para gestionar volúmenes físicos. Una vez encontrado el comando que necesitas, ejecútalo con la opción **`--help`**. Este comando muestra un resumen de uso que enumera todo lo que debes hacer para crear el elemento que necesitas. El Ejemplo 15-1 muestra un ejemplo del comando **`pvcreate --help`** (que se explica en la siguiente subsección).

**Ejemplo 15-1** Solicitud de ayuda para el comando **`pvcreate`**

```bash
[root@server1 ~]# pvcreate --help
  pvcreate - Initialize physical volume(s) for use by LVM

  pvcreate PV ...
         [ -f|--force ]
         [ -M|--metadatatype lvm2 ]
         [ -u|--uuid String ]
         [ -Z|--zero y|n ]
         [    --dataalignment Size[k|UNIT] ]
         [    --dataalignmentoffset Size[k|UNIT] ]
         [    --bootloaderareasize Size[m|UNIT] ]
         [    --labelsector Number ]
         [    --pvmetadatacopies 0|1|2 ]
         [    --metadatasize Size[m|UNIT] ]
         [    --metadataignore y|n ]
         [    --norestorefile ]
         [    --setphysicalvolumesize Size[m|UNIT] ]
         [    --reportformat basic|json ]
         [    --restorefile String ]
         [ COMMON_OPTIONS ]

  Common options for lvm:
         [ -d|--debug ]
         [ -h|--help ]
         [ -q|--quiet ]
         [ -v|--verbose ]
         [ -y|--yes ]
         [ -t|--test ]
         [    --commandprofile String ]
         [    --config String ]
         [    --driverloaded y|n ]
         [    --nolocking ]
         [    --lockopt String ]
         [    --longhelp ]
         [    --profile String ]
         [    --version ]
         [    --devicesfile String ]
         [    --devices PV ]
         [    --nohints ]
         [    --journal String ]

  Use --longhelp to show all options and advanced commands.
```

### Creación de volúmenes físicos

Antes de poder usar las herramientas LVM para crear *[volúmenes físicos (PV)](../Ap%C3%A9ndices/Glosario.md#^gloss174)*, debes crear una partición marcada con el tipo de partición LVM. Se trata básicamente del mismo procedimiento descrito en el [Capítulo 14](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md), con la única diferencia de que, antes de escribir los cambios en el disco, debes cambiar el tipo de partición a `lvm`.

En **`fdisk`**, puedes usar **`t`** desde el menú para cambiar el tipo. En versiones anteriores de RHEL era necesario especificar un código hexadecimal, pero en RHEL 10 puedes usar el alias **`lvm`** para establecer el tipo de partición adecuado. Si utilizas **`parted`** para crear particiones, debes usar el comando `set n lvm on` desde dentro de la interfaz de **`parted`** (donde *n* es el número de la partición que deseas marcar para usarla con LVM).

Después de crear la partición y marcarla con el tipo de partición LVM, debes usar **`pvcreate`** para marcarla como volumen físico. Este procedimiento escribe ciertos metadatos en la partición, lo que permite utilizarla en un grupo de volúmenes. Todo el procedimiento se resume en el Ejercicio 15-1, en el que crearás un volumen físico. Consulta también el Ejemplo 15-2 para ver una descripción general de este procedimiento.

> [!example] Ejercicio 15-1: Creación de un volumen físico
> Para realizar este ejercicio, necesitas un disco duro que tenga espacio libre (sin particionar) disponible. Los ejercicios de este capítulo continúan sobre los dispositivos de disco y el particionado que añadiste en el [Capítulo 14](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md).
>
> 1. Abre una *shell* de root y escribe **`fdisk /dev/sdd`**. Si usas NVMe, utiliza **`/dev/nvme0n4`** en su lugar.
> 2. Escribe **`p`**. Esto mostrará la disposición actual de la tabla de particiones. En este punto debería haber una partición.
> 3. Escribe **`n`** para crear una nueva partición. Pulsa Enter cuando se te pida el número de partición y cuando se te pida el primer sector.
> 4. Cuando se te solicite el último sector, escribe **`+1G`** para crear una partición de 1 GiB.
> 5. Escribe **`t`** para cambiar el tipo de partición. Como en este momento solo tienes una partición, esta se selecciona automáticamente. Cuando se te solicite el tipo de partición, introduce **`lvm`**.
> 6. Pulsa **`p`** para verificar que la partición se ha creado correctamente.
> 7. Repite este procedimiento para crear otras tres particiones LVM de 1 GiB para uso futuro.
> 8. Pulsa **`w`** para escribir las nuevas particiones en el disco y salir de **`fdisk`**.
> 9. Utiliza el comando **`lsblk`** para verificar que las cuatro nuevas particiones se hayan creado correctamente.
> 10. Escribe **`pvcreate /dev/sdd2`** (**`/dev/nvme0n4p2`** si estás usando NVMe) para marcar la nueva partición como un volumen físico LVM (consulta el Ejemplo 15-3).
> 11. Escribe **`pvs`** para verificar que el volumen físico se haya creado correctamente.

**Ejemplo 15-2** Creación de una partición LVM en **`fdisk`**

```bash
[root@
[root@server1 ~]# fdisk /dev/sdd

Welcome to fdisk (util-linux 2.40.1).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Command (m for help): g
Created a new GPT disklabel (GUID:
  3BCE8E49-EFDF-9144-ACD5-290F4FCCDA07).

Command (m for help): n
Partition number (1-128, default 1):
First sector (2048-41943006, default 2048):
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-41943006, default
  41943006): +1G
Created a new partition 1 of type 'Linux filesystem' and of size 1 GiB.

Command (m for help): t
Selected partition 1
Partition type or alias (type L to list all): lvm
Changed type of partition 'Linux filesystem' to 'Linux LVM'.

Command (m for help): p
Disk /dev/sdd: 20 GiB, 21474836480 bytes, 41943040 sectors
Disk model: VMware Virtual S
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 3BCE8E49-EFDF-9144-ACD5-290F4FCCDA07

Device     Start      End Sectors Size Type
/dev/sdd1   2048 2099199 2097152   1G Linux LVM

Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.
```

**Ejemplo 15-3** Verificación del volumen físico

```bash
[root@server1 ~]# pvcreate /dev/sdd1
  Physical volume "/dev/sdd1" successfully created.
[root@server1 ~]# pvs
  PV          VG   Fmt   Attr PSize      PFree
  /dev/sda2   rhel lvm2 a--  <19.00g     0
  /dev/sdd1        lvm2 ---  1.00g 1.00g
```

Como alternativa al comando **`pvs`**, que muestra un resumen de los volúmenes físicos y sus atributos, puedes usar el comando **`pvdisplay`** para ver más detalles. El Ejemplo 15-4 muestra una salida de ejemplo de este comando.

**Ejemplo 15-4** Ejemplo de salida del comando **`pvdisplay`**

```bash
[root@server1 ~]# pvdisplay /dev/sdd1
  "/dev/sdd1" is a new physical volume of "1.00 GiB"
  --- NEW Physical volume ---
  PV Name                /dev/sdd1
  VG Name
  PV Size                1.00 GiB
  Allocatable            NO
  PE Size                0
  Total PE               0
  Free PE                0
  Allocated PE           0
  PV UUID                cjdhpJ-bRh9-fg3B-KlPh-XQzD-unXV-ycVK36
```

Si quieres una vista general compacta de la configuración de almacenamiento actual en tu servidor, es posible que también te guste el comando **`lsblk`**. Como se muestra en el Ejemplo 15-5, este comando ofrece una vista jerárquica de qué discos y particiones se utilizan en cada grupo de volúmenes y volumen lógico LVM.

**Ejemplo 15-5** Uso de `lsblk` para obtener una vista general compacta de la configuración de almacenamiento actual

```bash
[root@server1 ~]# lsblk
NAME          MAJ:MIN RM SIZE RO TYPE MOUNTPOINTS
sda             8:0    0  20G  0 disk
⊢sda1           8:1    0   1G  0 part /boot
└─sda2          8:2    0  19G  0 part
  ⊢rhel-root  253:0    0  17G  0 lvm  /
  └─rhel-swap 253:1    0   2G  0 lvm  [SWAP]
sdb             8:16   0  20G  0 disk
⊢sdb1          8:17   0   1G  0 part
⊢sdb2          8:18   0   1K  0 part
⊢sdb5          8:21   0   1G  0 part
└─sdb6          8:22   0   1G  0 part
sdc             8:32   0  20G  0 disk
└─sdc1          8:33   0   1G  0 part /exercise
sdd             8:48   0  20G  0 disk
└─sdd1          8:49   0   1G  0 part
sr0            11:0    1   8G  0 rom  /repo
nvme0n1       259:0    0  20G  0 disk
```

### Creación de grupos de volúmenes

Ahora que has creado el volumen físico, puedes asignarlo a un *[grupo de volúmenes (VG)](../Ap%C3%A9ndices/Glosario.md#^gloss290)*. Es posible añadir un volumen físico a un grupo de volúmenes existente (lo cual se analiza más adelante en este capítulo), pero aquí aprenderás a crear un nuevo grupo de volúmenes y añadirle el volumen físico. Se trata de un sencillo procedimiento de un solo comando: basta con escribir **`vgcreate`** seguido del nombre del grupo de volúmenes que deseas crear y del nombre del dispositivo físico que quieres añadirle. Así, si el nombre del volumen físico es `/dev/sdd1`, el comando completo es **`vgcreate vgdata /dev/sdd1`**. Tienes total libertad para elegir el nombre del grupo de volúmenes. A mí me gusta empezar todos los nombres de grupos de volúmenes con *vg*, lo que facilita localizarlos cuando hay muchos, pero puedes elegir lo que prefieras.

Entre la sección anterior y el párrafo precedente, has aprendido a crear un grupo de volúmenes en un procedimiento de dos pasos en el que primero creas el volumen físico con el comando **`pvcreate`** y después añades el grupo de volúmenes usando el comando **`vgcreate`**. También puedes hacerlo en un procedimiento de un solo paso (en el que no será necesario ejecutar un comando **`pvcreate`** por separado).

El procedimiento de un solo paso resulta especialmente útil para añadir un dispositivo de disco completo. Si deseas añadir el disco `/dev/sdc`, por ejemplo, basta con escribir **`vgcreate vgdata /dev/sdc`** para crear un grupo de volúmenes `vgdata` que contenga el dispositivo `/dev/sdc`. Cuando haces esto para añadir un dispositivo que aún no ha sido marcado como volumen físico, la utilidad **`vgcreate`** lo marcará automáticamente como volumen físico, de modo que podrás verlo al ejecutar el comando **`pvs`**.

Al crear grupos de volúmenes, se utiliza un tamaño de *physical extent*. El tamaño de *[physical extent](../Ap%C3%A9ndices/Glosario.md#^gloss173)* define el tamaño de los bloques de construcción utilizados para crear volúmenes lógicos. Un volumen lógico siempre tiene un tamaño que es múltiplo del tamaño de *physical extent*. Si necesitas crear volúmenes lógicos enormes, resulta más eficiente usar un tamaño grande de *physical extent*. Si no especificas nada, se usa un tamaño de *extent* predeterminado de 4 MiB. El tamaño de *physical extent* siempre se especifica como un múltiplo de 2 MiB, con un tamaño máximo de 128 MiB. Se utiliza la opción **`vgcreate -s`** para especificar el tamaño de *physical extent* que deseas emplear.

> [!note] Nota
> Al trabajar con LVM, debes tener en cuenta el tamaño de *physical extent*. Este es el tamaño de los bloques básicos de construcción utilizados en la configuración de LVM. Cuando trabajas con un sistema de archivos Ext4, se utilizan *logical extents*. Los tamaños de *extent* en LVM no están relacionados en absoluto con los tamaños de *extent* que se emplean en los sistemas de archivos.

Después de crear el grupo de volúmenes, puedes consultar sus detalles usando el comando **`vgs`** para obtener un resumen breve o el comando **`vgdisplay`** para obtener más información. El Ejemplo 15-6 muestra una salida de ejemplo del comando **`vgdisplay`**.

**Ejemplo 15-6** Visualización de las propiedades actuales de un grupo de volúmenes

```bash
[root@server1 ~]# vgdisplay vgdata
  --- Volume group ---
  VG Name               vgdata
  System ID
  Format                lvm2
  Metadata Areas        1
  Metadata Sequence No  1
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                0
  Open LV               0
  Max PV                0
  Cur PV                1
  Act PV                1
  VG Size               1020.00 MiB
  PE Size               4.00 MiB
  Total PE              255
  Alloc PE / Size       0 / 0
  Free  PE / Size       255 / 1020.00 MiB
  VG UUID               KrzkCo-QUFs-quJm-Z6pM-qMh0-ZchJ-c677c2
```

### Creación de volúmenes lógicos y sistemas de archivos

Ahora que has creado el grupo de volúmenes, puedes empezar a crear uno o varios *[volúmenes lógicos (LV)](../Ap%C3%A9ndices/Glosario.md#^gloss134)* a partir de él. Este procedimiento es ligeramente más complejo que la creación de volúmenes físicos o grupos de volúmenes porque hay más opciones que decidir. Al crear el volumen lógico, debes especificar un nombre de volumen y un tamaño.

El tamaño del volumen puede especificarse como un valor absoluto mediante la opción **`-L`**. Usa, por ejemplo, **`-L 5G`** para crear un volumen LVM con un tamaño de 5 GiB. Como alternativa, puedes usar tamaños relativos con la opción **`-l`**. Por ejemplo, usa **`-l 50%FREE`** para utilizar la mitad de todo el espacio en disco disponible. También puedes utilizar la opción **`-l`** para especificar el número de *extents* que deseas que tenga el volumen lógico. Además, deberás especificar el nombre del grupo de volúmenes al que se asigna el volumen lógico y, de forma opcional (aunque muy recomendable), puedes usar **`-n`** para especificar el nombre del volumen lógico. Por ejemplo, usa **`lvcreate -n lvdata -l 100 vgdata`** para crear un volumen lógico con el nombre `lvdata` y un tamaño de 100 *extents*, y añadirlo al grupo de volúmenes `vgdata`. Una vez creado el volumen lógico, puedes usar la utilidad **`mkfs`** para crear un sistema de archivos sobre él.

### Comprensión de la nomenclatura de dispositivos LVM

Ahora que has creado el volumen lógico, puedes empezar a utilizarlo. Para ello, necesitas conocer el nombre del dispositivo. A los nombres de dispositivos de volúmenes LVM se puede acceder de varias maneras. El método sencillo consiste en referirse al dispositivo como `/dev/vgname/lvname`. Así, por ejemplo, si has creado un volumen con el nombre `lvdata`, que obtiene su espacio de disco disponible del grupo de volúmenes `vgdata`, el nombre del dispositivo será `/dev/vgdata/lvdata`, que en realidad es un *symbolic link* al nombre del *device mapper* (que se explica a continuación).

En la nomenclatura de volúmenes LVM interviene otro sistema: *device mapper*. El *[device mapper](../Ap%C3%A9ndices/Glosario.md#^gloss056)* (abreviado como `dm`) es una interfaz genérica que utiliza el *kernel* de Linux para direccionar dispositivos de almacenamiento. El *device mapper* es utilizado por múltiples tipos de dispositivos, como los volúmenes LVM, pero también por el RAID por software y por dispositivos avanzados de almacenamiento en red como los dispositivos *multipath*.

Los dispositivos del *device mapper* se generan al ser detectados y utilizan nombres asignados durante el arranque, como `/dev/dm-0` y `/dev/dm-1`. Para facilitar el acceso a estos dispositivos, el *device mapper* crea *symbolic links* en el directorio `/dev/mapper` que apuntan a esos nombres de dispositivo sin significado descriptivo. Los *symbolic links* siguen la estructura de nomenclatura `/dev/mapper/vgname-lvname`. (Siempre debes usar estos *symbolic links* porque no cambiarán, mientras que los nombres `/dev/dm-*n*` pueden cambiar si se modifica la configuración de almacenamiento).

Por lo tanto, el dispositivo `/dev/vgdata/lvdata` también se conoce como `/dev/mapper/vgdata-lvdata`. Al trabajar con volúmenes lógicos LVM, puedes utilizar cualquiera de estos dos nombres de dispositivo. El Ejemplo 15-7 muestra una vista general de los distintos nombres de dispositivo LVM proporcionados por el *device mapper*. En el Ejercicio 15-2 aprenderás a crear un grupo de volúmenes y volúmenes lógicos.

**Ejemplo 15-7** Vista general de los nombres de dispositivos LVM

```bash
[root@server1 ~]# ls -l /dev/mapper/vgdata-lvdata /dev/vgdata/lvdata
lrwxrwxrwx. 1 root root 7 Sep 16 11:34 /dev/mapper/vgdata-lvdata ->
  ../dm-2
lrwxrwxrwx. 1 root root 7 Sep 16 11:34 /dev/vgdata/lvdata -> ../dm-2
```

> [!example] Ejercicio 15-2: Creación del grupo de volúmenes y volúmenes lógicos
> En el Ejercicio 15-1 creaste un volumen físico. En este ejercicio continuarás trabajando sobre ese volumen físico y lo asignarás a un grupo de volúmenes. Después añadirás un volumen lógico a partir de ese grupo de volúmenes. Solo podrás realizar este ejercicio tras completar con éxito el Ejercicio 15-1.
>
> 1. Abre una *shell* de root. Escribe **`pvs`** para verificar la disponibilidad de volúmenes físicos en tu máquina. Deberías ver el volumen físico `/dev/sdd1` que se creó anteriormente.
> 2. Escribe **`vgcreate vgdata /dev/sdd1`** (usa **`/dev/nvme0n4p1`** si estás utilizando NVMe). Esto creará el grupo de volúmenes con el volumen físico asignado a él.
> 3. Escribe **`vgs`** para verificar que el grupo de volúmenes se haya creado correctamente. Escribe también **`pvs`**. Observa que este comando ahora muestra el nombre de los volúmenes físicos junto con los nombres de los grupos de volúmenes a los que están asignados.
> 4. Escribe **`lvcreate -n lvdata -l 50%FREE vgdata`**. Esto crea un volumen lógico LVM con el nombre `lvdata`, que utilizará el 50 por ciento del espacio de disco disponible en el grupo de volúmenes `vgdata`.
> 5. Escribe **`lvs`** para verificar que el volumen se haya añadido correctamente.
> 6. En este punto, ya estás listo para crear un sistema de archivos sobre el volumen lógico. Escribe **`mkfs.ext4 /dev/vgdata/lvdata`** para crear el sistema de archivos.
> 7. Escribe **`mkdir /files`** para crear un directorio sobre el cual montar el volumen.
> 8. Añade la siguiente línea al final de `/etc/fstab`:
>   ```text
>   /dev/vgdata/lvdata /files ext4 defaults 0 0
>   ```
> 9. Escribe **`mount -a`** para verificar que el montaje funciona y montar el sistema de archivos. Cuando se te indique, escribe **`systemctl daemon-reload`** para actualizar los archivos de unidad de Systemd.
> 10. Utiliza **`lsblk`** para verificar que la partición se haya montado correctamente.

La Tabla 15-2 resume los comandos relevantes para crear volúmenes lógicos.

> [!important] Tema clave

**Tabla 15-2** Comandos esenciales para la gestión de LVM

| Comando | Explicación |
| --- | --- |
| **`pvcreate`** | Crea volúmenes físicos |
| **`pvs`** | Muestra un resumen de los volúmenes físicos disponibles |
| **`pvdisplay`** | Muestra una lista de volúmenes físicos y sus propiedades |
| **`pvremove`** | Elimina la firma de volumen físico de un dispositivo de bloques |
| **`vgcreate`** | Crea grupos de volúmenes |
| **`vgs`** | Muestra un resumen de los grupos de volúmenes disponibles |
| **`vgdisplay`** | Muestra una lista detallada de los grupos de volúmenes y sus propiedades |
| **`vgremove`** | Elimina un grupo de volúmenes |
| **`lvcreate`** | Crea volúmenes lógicos |
| **`lvs`** | Muestra un resumen de todos los volúmenes lógicos disponibles |
| **`lvdisplay`** | Muestra una lista detallada de los volúmenes lógicos disponibles y sus propiedades |
| **`lvremove`** | Elimina un volumen lógico |

## Redimensionamiento de volúmenes lógicos LVM

Una de las principales ventajas de usar LVM es que los volúmenes LVM son fáciles de redimensionar, lo cual resulta útil si tu sistema de archivos se está quedando sin espacio disponible en disco. Si se utiliza el sistema de archivos XFS, el tamaño de un volumen puede aumentarse, pero no reducirse. Otros sistemas de archivos, como Ext4, también admiten reducir el tamaño del sistema de archivos. Solo puedes reducir un sistema de archivos Ext4 sin conexión (*offline*), lo que significa que debes desmontarlo antes de poder redimensionarlo. En esta sección aprenderás cómo aumentar el tamaño de un volumen lógico LVM. Para aumentar el tamaño de un volumen lógico necesitas tener espacio en disco disponible en el grupo de volúmenes (*Volume Group*), por lo que abordaremos eso primero.

### Redimensionamiento de grupos de volúmenes

La característica más importante de la flexibilidad de LVM radica en lo sencillo que resulta redimensionar los grupos de volúmenes y los volúmenes lógicos que utilizan espacio en disco de dichos grupos. El comando **`vgextend`** se utiliza para añadir almacenamiento a un grupo de volúmenes, y el comando **`vgreduce`** se utiliza para retirar volúmenes físicos (*Physical Volumes*) de un grupo de volúmenes. El procedimiento para añadir almacenamiento a un grupo de volúmenes es relativamente sencillo:

1. Asegúrate de que haya un volumen físico o dispositivo disponible para añadirse al grupo de volúmenes.
2. Usa **`vgextend`** para ampliar el grupo de volúmenes. El nuevo espacio en disco aparecerá inmediatamente en el grupo de volúmenes.

Después de ampliar un grupo de volúmenes, puedes usar el comando **`vgs`** para verificar que se ha añadido un volumen físico al grupo de volúmenes. En el Ejemplo 15-8 puedes ver que el VG `vgdata` contiene dos volúmenes físicos, tal como se indica en la columna `#PV`.

**Ejemplo 15-8** Verificación de operaciones de redimensionamiento de VG con **`vgs`**

```bash
[root@server1 ~]# vgs
  VG       #PV  #LV  #SN   Attr     VSize      VFree
  centos     1    2    0   wz--n-   <19.00g    0
  vgdata     2    1    0   wz--n-   1020.00m   512.00m
```

### Redimensionamiento de volúmenes lógicos y sistemas de archivos

Al igual que los grupos de volúmenes pueden ampliarse con el comando **`vgextend`**, los volúmenes lógicos pueden ampliarse con el comando **`lvextend`**. Este comando dispone de una útil opción **`-r`** que se encarga de ampliar al mismo tiempo el sistema de archivos contenido en el volumen lógico; se recomienda usar esta opción en lugar del enfoque alternativo que amplía por separado los volúmenes lógicos y los sistemas de archivos que residen sobre ellos. La mayoría de las operaciones de redimensionamiento de sistemas de archivos pueden realizarse en línea (*online*) si es necesario ampliar el sistema de archivos sin desmontarlo.

Para aumentar el tamaño del volumen lógico, usa **`lvextend`** o **`lvresize`**, seguido de la opción **`-r`** para redimensionar el sistema de archivos que utiliza. A continuación, especifica el tamaño que deseas para el volumen redimensionado. La forma más sencilla e intuitiva de hacerlo es mediante **`-L`** seguido de un signo **`+`** y la cantidad de espacio en disco que deseas añadir, como en **`lvresize -L +1G -r /dev/vgdata/lvdata`**. Una forma alternativa de redimensionar el volumen lógico consiste en usar la opción **`-l`**. Esta opción va seguida del número de extensiones (*extents*) que se añaden al volumen lógico o bien del porcentaje absoluto o relativo de extensiones del grupo de volúmenes que se utilizará. Por ejemplo, puedes emplear los siguientes comandos para redimensionar el volumen lógico:

> [!important] Tema clave

- **`lvresize -r -l 75%VG /dev/vgdata/lvdata`**: redimensiona el volumen lógico para que ocupe el 75 por ciento del espacio total en disco del grupo de volúmenes. Ten en cuenta que si actualmente el volumen lógico está usando más del 75 por ciento del espacio en disco del grupo de volúmenes, este comando intentará reducir el tamaño del volumen lógico.
- **`lvresize -r -l +75%VG /dev/vgdata/lvdata`**: intenta añadir el 75 por ciento del tamaño total del grupo de volúmenes al volumen lógico. Esto solo funcionará si actualmente al menos el 75 por ciento del grupo de volúmenes está sin usar. (Observa la diferencia con el comando anterior.)
- **`lvresize -r -l +75%FREE /dev/vgdata/lvdata`**: añade el 75 por ciento de todo el espacio libre en disco al volumen lógico.
- **`lvresize -r -l 75%FREE /dev/vgdata/lvdata`**: redimensiona el volumen lógico a un tamaño total equivalente al 75 por ciento de la cantidad de espacio libre en disco, lo que puede provocar un intento de reducir el tamaño del volumen lógico. (Observa la diferencia con el comando anterior.)

Una *[extensión lógica (logical extent)](../Ap%C3%A9ndices/Glosario.md#^gloss132)* es el bloque lógico de construcción utilizado al crear volúmenes lógicos y se asigna a una extensión física (*physical extent*), cuyo tamaño puede especificarse al crear un grupo de volúmenes. Todas las operaciones de redimensionamiento deben coincidir con extensiones lógicas completas. A veces notarás que el tamaño del redimensionamiento se redondea hacia arriba o hacia abajo al tamaño de la extensión lógica. También puedes especificar directamente el número de extensiones lógicas que se deben añadir o eliminar utilizando la opción **`-l`** con el comando **`lvresize`**.

Como puedes ver, redimensionar un volumen lógico ofrece muchas opciones y debes tener cuidado de utilizar las opciones correctas porque es fácil cometer un error. En el Ejercicio 15-3 aprenderás a redimensionar volúmenes lógicos y los sistemas de archivos que residen sobre ellos.

> [!note] Nota
> El tamaño de un sistema de archivos XFS no se puede reducir; solo se puede aumentar. Si necesitas un sistema de archivos cuyo tamaño pueda reducirse, usa Ext4, no XFS.

> [!example] Ejercicio 15-3: Redimensionamiento de volúmenes lógicos
> En los Ejercicios 15-1 y 15-2 creaste un volumen físico, un grupo de volúmenes y un volumen lógico. En este ejercicio ampliarás el tamaño del volumen lógico y del sistema de archivos que se utiliza sobre él.
>
> 1. Escribe **`pvs`** y **`vgs`** para mostrar la configuración actual de los volúmenes físicos y de los grupos de volúmenes.
> 2. Usa **`lsblk`** para verificar que tienes una partición sin usar disponible que pueda añadirse al grupo de volúmenes. En el Ejercicio 15-1 creaste la partición `/dev/sdd1` (`/dev/nvme0n4p3` si estás usando NVMe) para este propósito.
> 3. Escribe **`vgextend vgdata /dev/sdd3`** para ampliar `vgdata` con el tamaño total del dispositivo `/dev/sdd3`.
> 4. Escribe **`vgs`** para verificar que el tamaño disponible del grupo de volúmenes ha aumentado.
> 5. Escribe **`lvs`** para verificar el tamaño actual del volumen lógico `lvdata`.
> 6. Escribe **`df -h`** para verificar el tamaño actual del sistema de archivos en `lvdata`.
> 7. Escribe **`lvextend -r -l +50%FREE /dev/vgdata/lvdata`** para ampliar `lvdata` con el 50 por ciento de todo el espacio disponible en disco del grupo de volúmenes.
> 8. Escribe **`lvs`** y **`df -h`** de nuevo para verificar que el espacio en disco añadido ha pasado a estar disponible.

### Reducción de grupos de volúmenes

Si un grupo de volúmenes consta de múltiples PV, puedes eliminar un PV del VG siempre que los PV restantes dispongan de suficiente espacio libre para asignar las extensiones que utiliza actualmente. Este procedimiento no funcionará si los PV restantes ya están completamente ocupados. Eliminar un PV de un VG es un procedimiento en dos pasos. Primero, usa **`pvmove`** para mover las extensiones utilizadas del PV que deseas eliminar a cualquiera de los volúmenes restantes. A continuación, usa **`vgreduce`** para completar la eliminación del PV. En el Ejercicio 15-4 puedes practicar este procedimiento.

> [!example] Ejercicio 15-4: Eliminación de un VG de un PV
> 1. Usa **`fdisk`** para crear dos particiones con un tamaño de 2 GiB cada una en `/dev/sdd` (`/dev/nvme0n4` si estás usando NVMe) y establece el tipo como **`lvm`**. (Puedes ignorar con seguridad la advertencia que genera `fdisk` sobre que el disco está actualmente en uso.) En el resto de este ejercicio se asume que estás usando las particiones `/dev/sdd6` y `dev/sdd7` para este propósito.
> 2. Usa **`vgcreate vgdemo /dev/sdd6`** para crear un grupo de volúmenes.
> 3. Escribe **`lvcreate -L 1G -n lvdemo /dev/vgdemo`** para crear un volumen lógico con un tamaño de 1 GiB. Ten en cuenta que es fundamental no usar todo el espacio en disco disponible.
> 4. Escribe **`vgextend vgdemo /dev/sdd7`** para ampliar el grupo de volúmenes.
> 5. Usa **`pvs`** para verificar el uso de extensiones en `/dev/sdd6` y `/dev/sdd7`. Deberías ver que `sdd6` está usando aproximadamente la mitad de sus extensiones y que todas las extensiones en `/dev/sdd7` siguen sin usarse.
> 6. Ahora escribe **`lvextend -L +500M /dev/vgdemo/lvdemo /dev/sdd7`** para ampliar el volumen lógico `lvdemo`. Ten en cuenta que debes añadir `/dev/sdd7` para garantizar que las extensiones libres se tomen del dispositivo `sdd7`.
> 7. Escribe **`pvs`** para verificar el uso actual de extensiones en los dispositivos.
> 8. Crea un sistema de archivos usando **`mkfs.ext4 /dev/vgdemo/lvdemo`**.
> 9. Monta temporalmente el volumen lógico usando **`mount /dev/vgdemo/lvdemo /mnt`**.
> 10. Usa **`df -h`** para verificar el uso del espacio en disco.
> 11. Usa **`dd if=/dev/zero of=/mnt/bigfile bs=1M count=1100`**. El tamaño garantiza que los datos del archivo se distribuyan en ambos PV.
> 12. Ahora puedes preparar `sdd7` para su eliminación. Como primer paso, debes mover todas las extensiones que utiliza a extensiones sin usar en `sdd6`. Escribe lo siguiente para hacerlo: **`pvmove -v /dev/sdd7 /dev/sdd6`**. Este paso puede tardar uno o dos minutos en completarse.
> 13. Escribe **`pvs`**, lo que mostrará que `/dev/sdd7` ahora está sin usar.
> 14. En este punto, puedes eliminar el volumen físico sin usar mediante **`vgreduce vgdemo /dev/sdd7`**.

## Resumen

En este capítulo aprendiste a trabajar con almacenamiento avanzado en RHEL 10. En primer lugar, viste cómo se utiliza LVM para aportar flexibilidad al almacenamiento. Al utilizar LVM, obtienes las ventajas de disponer de volúmenes que pueden redimensionarse fácilmente y volúmenes lógicos multidispositivo.

---

## Tareas de preparación para el examen

Como se menciona en la sección «Cómo usar este libro» de la Introducción, tienes varias opciones para prepararte para el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 15-3 ofrece una referencia de estos temas clave y el número de página en el que se encuentra cada uno.

> [!important] Tema clave

**Tabla 15-3** Temas clave del Capítulo 15

| Elemento de tema clave | Descripción |
| --- | --- |
| Figura 15-1 | Descripción general de la arquitectura LVM |
| Tabla 15-2 | Comandos esenciales de gestión de LVM |
| Lista | Comandos **`lvresize`** de LVM |

## Completa tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de respuestas de tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completadas para comprobar tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[snapshot](../Ap%C3%A9ndices/Glosario.md#^gloss236)

[volumen físico (PV, Physical Volume)](../Ap%C3%A9ndices/Glosario.md#^gloss174)

[grupo de volúmenes (VG, Volume Group)](../Ap%C3%A9ndices/Glosario.md#^gloss290)

[extensión física (physical extent)](../Ap%C3%A9ndices/Glosario.md#^gloss173)

[volumen lógico (LV, Logical Volume)](../Ap%C3%A9ndices/Glosario.md#^gloss134)

[device mapper](../Ap%C3%A9ndices/Glosario.md#^gloss056)

[extensión lógica (logical extent)](../Ap%C3%A9ndices/Glosario.md#^gloss132)

## Preguntas de repaso

Las siguientes preguntas están pensadas para ayudarte a evaluar tu dominio de los conceptos y la terminología, así como la amplitud de tus conocimientos. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que-R1)**. ¿Qué tipo de partición se utiliza en una partición GUID que debe usarse en LVM? ^ch15que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que-R2)**. ¿Qué comando te permite crear un grupo de volúmenes con el nombre `vgroup` que contenga el dispositivo físico `/dev/sdb3`? ^ch15que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que-R3)**. ¿Qué comando muestra un breve resumen de los volúmenes físicos de tu sistema así como el grupo de volúmenes al que pertenecen? ^ch15que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que-R4)**. ¿Qué necesitas hacer para añadir un disco duro completo `/dev/sdd` al grupo de volúmenes `vgroup`? ^ch15que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que-R5)**. ¿Qué comando te permite crear un volumen lógico `lvvol1` con un tamaño de 6 MiB? ^ch15que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que-R6)**. ¿Cómo configuras un volumen lógico con un tamaño de extensión (*extent*) de 8 MiB? ^ch15que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que-R7)**. ¿Por qué nunca debes usar el nombre de dispositivo `/dev/dm-`*n* para montar un volumen lógico de forma persistente? ^ch15que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que-R8)**. ¿Qué comando te permite añadir 100 MB al volumen lógico `lvvol1`, suponiendo que haya espacio en disco disponible en el grupo de volúmenes? ^ch15que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que-R9)**. ¿Qué dos comandos se utilizan para eliminar un volumen físico de un grupo de volúmenes? ^ch15que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch15que-R10)**. ¿Qué sistema de archivos deberías utilizar si solo vas a necesitar aumentar el tamaño del sistema de archivos y nunca habrá necesidad de reducirlo? ^ch15que-R10a

---

## Laboratorios de fin de capítulo

Para completar el siguiente laboratorio de fin de capítulo necesitas un dispositivo de disco dedicado. Utiliza una unidad USB o añade un nuevo disco virtual a tu entorno virtual antes de comenzar.

## Laboratorio 15.1

1. Crea un volumen lógico de 500 MB llamado **`lvgroup`**. Formatéalo con el sistema de archivos XFS y móntalo de forma persistente en `/groups`. Reinicia tu servidor para verificar que el montaje funciona.
2. Después de reiniciar, añade otros 250 MB al volumen `lvgroup` que acabas de crear. Verifica que el sistema de archivos también se redimensiona al redimensionar el volumen.
3. Verifica que la ampliación del volumen se realizó correctamente.

---

[← Cap. 14](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 16 →](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/16%20-%20Gesti%C3%B3n%20B%C3%A1sica%20del%20Kernel.md)
