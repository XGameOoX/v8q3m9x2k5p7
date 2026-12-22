---
title: "Capítulo 14: Gestión de Almacenamiento"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 02 - Operación de Sistemas en Ejecución"
chapter: 14
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - almacenamiento
  - particiones
  - fstab
---

# Capítulo 14: Gestión de Almacenamiento

[← Cap. 13](13%20-%20Configuraci%C3%B3n%20de%20Registros%20%28Logging%29.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 15 →](15%20-%20Gesti%C3%B3n%20de%20Vol%C3%BAmenes%20L%C3%B3gicos.md)

En este capítulo se cubren los siguientes temas:

- Comprensión de las particiones MBR y GPT
- Gestión de particiones y sistemas de archivos
- Montaje de sistemas de archivos

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Listar, crear y eliminar particiones en discos MBR y GPT
- Configurar sistemas para montar sistemas de archivos al arrancar mediante identificador único universal (UUID) o etiqueta (*label*)
- Añadir nuevas particiones, volúmenes lógicos y espacio *swap* a un sistema de forma no destructiva
- Crear, montar, desmontar y utilizar sistemas de archivos `vfat`, `ext4` y `xfs`

Trabajar con almacenamiento es una tarea fundamental para un administrador Linux. En este capítulo adquirirás el primer conjunto de habilidades esenciales de almacenamiento. Aprenderás a crear y gestionar particiones, formatearlas con el sistema de archivos que necesites utilizar y montar dichos sistemas de archivos.

Para seguir este capítulo, debes añadir tres discos adicionales a tu máquina virtual. En los ejercicios asumo que el disco principal es `/dev/sda` y que los discos adicionales aparecen como `/dev/sdb`, `/dev/sdc` y `/dev/sdd`. Sin embargo, estos nombres pueden variar según la configuración de hardware que estés utilizando. La Tabla 14-3 ofrece una visión general de los nombres de dispositivo más comunes que puedes encontrar.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer todo el capítulo en profundidad o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de conocimientos en estos temas, lee el capítulo completo. La Tabla 14-1 enumera los encabezados principales de este capítulo y las preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes consultar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y a las preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 14-1** Correspondencia entre secciones y preguntas del cuestionario «¿Ya sé esto?»

| Sección de temas fundamentales | Preguntas |
| --- | --- |
| Comprensión de las particiones MBR y GPT | 1–2 |
| Gestión de particiones y sistemas de archivos | 3–6 |
| Montaje de sistemas de archivos | 7–10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que1)**. ¿Cuál de las siguientes *no* es una ventaja de utilizar una tabla de particiones GUID frente a una tabla de particiones MBR? ^ch14que1a

- **a**. El tiempo de acceso a un directorio es más rápido.
- **b**. Una partición puede direccionar un tamaño total de 8 ZiB.
- **c**. Con particiones GUID, se crea automáticamente una copia de respaldo de la tabla de particiones.
- **d**. Puede haber hasta 128 particiones en total.

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que2)**. ¿Cuál de las siguientes afirmaciones sobre las particiones GPT no es verdadera? ^ch14que2a

- **a**. Puedes convertir fácilmente un disco MBR existente a GPT utilizando **`gdisk`**.
- **b**. Puedes usar **`fdisk`** para escribir una etiqueta de disco (*disk label*) GPT.
- **c**. Los tipos de partición en GPT tienen cuatro caracteres en lugar de dos.
- **d**. Las particiones GPT pueden crearse tanto en sistemas MBR como en sistemas EFI.

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que3)**. ¿Qué tipo de partición se utiliza habitualmente para crear una partición *swap*? ^ch14que3a

- **a**. 81
- **b**. 82
- **c**. 83
- **d**. 8e

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que4)**. ¿Cuál es el nombre de dispositivo de disco predeterminado que esperarías ver en máquinas virtuales KVM? ^ch14que4a

- **a**. `/dev/sda`
- **b**. `/dev/hda`
- **c**. `/dev/vda`
- **d**. `/dev/xsda`

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que5)**. ¿Cuál de las siguientes afirmaciones *no* es verdadera? ^ch14que5a

- **a**. Nunca deberías usar **`gdisk`** en un disco MBR.
- **b**. **`fdisk`** también ofrece soporte para gestionar particiones GPT.
- **c**. Según tus necesidades, puedes crear particiones MBR y GPT en el mismo disco.
- **d**. Si tu servidor arranca desde EFI, debes usar particiones GPT.

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que6)**. ¿Cuál de los siguientes sistemas de archivos se utiliza de forma predeterminada en RHEL 10? ^ch14que6a

- **a**. Ext4
- **b**. XFS
- **c**. btrfs
- **d**. Ext3

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que7)**. ¿Qué comando te permite consultar los UUID actuales asignados a los sistemas de archivos de tu servidor? ^ch14que7a

- **a**. **`mount`**
- **b**. **`df -h`**
- **c**. **`lsblk`**
- **d**. **`blkid`**

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que8)**. ¿Qué pondrías en la columna de dispositivo de `/etc/fstab` para montar un sistema de archivos basándote en su identificador único `42f419c4-633f-4ed7-b161-519a4dadd3da`? ^ch14que8a

- **a**. `42f419c4-633f-4ed7-b161-519a4dadd3da`
- **b**. `/dev/42f419c4-633f-4ed7-b161-519a4dadd3da`
- **c**. `ID=42f419c4-633f-4ed7-b161-519a4dadd3da`
- **d**. `UUID=42f419c4-633f-4ed7-b161-519a4dadd3da`

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que9)**. ¿Qué comando puedes utilizar para verificar el contenido de `/etc/fstab` antes de arrancar? ^ch14que9a

- **a**. **`fsck --fstab`**
- **b**. **`findmnt --verify`**
- **c**. **`mount -a`**
- **d**. **`reboot`**

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que10)**. Al crear un archivo de *mount unit* de Systemd, se requieren distintos elementos. ¿Cuál de los siguientes *no* es uno de ellos? ^ch14que10a

- **a**. El nombre del archivo de la *mount unit* corresponde al *mount point*.
- **b**. Se incluye una sección `[Install]` para establecer el *runlevel* predeterminado.
- **c**. Se incluye una declaración **`what`** para indicar qué debe montarse.
- **d**. Se incluye una declaración **`where`** para indicar dónde debe montarse el dispositivo.

---

## Temas fundamentales

## Comprensión de las particiones MBR y GPT

Para utilizar un disco duro, es necesario que disponga de *[particiones](../Ap%C3%A9ndices/Glosario.md#^gloss167)*. Algunos sistemas operativos lo instalan todo en una única partición, mientras que otros, como Linux, suelen tener varias particiones en un mismo disco duro. Utilizar más de una partición en un sistema tiene sentido por varias razones:

- Es más fácil distinguir entre distintos tipos de datos.
- Se pueden aplicar opciones de montaje específicas para mejorar la seguridad o el rendimiento.
- Resulta más sencillo diseñar una estrategia de copias de seguridad en la que solo se respalden las partes relevantes del sistema operativo.
- Si una partición se llena por completo de forma accidental, las demás particiones siguen siendo utilizables y el sistema puede no bloquearse de inmediato.

> [!note] Nota
> En lugar de utilizar múltiples particiones diferentes, también puedes emplear *Logical Volumes* de LVM. La gestión de volúmenes lógicos se trata en el [Capítulo 15](15%20-%20Gesti%C3%B3n%20de%20Vol%C3%BAmenes%20L%C3%B3gicos.md), «[Gestión de volúmenes lógicos](15%20-%20Gesti%C3%B3n%20de%20Vol%C3%BAmenes%20L%C3%B3gicos.md)».

En las versiones recientes de RHEL existen dos esquemas de particionado diferentes: el esquema heredado MBR y el esquema moderno GPT. Antes de crear tu primera partición, conviene comprender ambos esquemas.

### Comprensión del esquema de particionado MBR

Cuando se inventó el ordenador personal a principios de la década de 1980, se necesitaba un sistema para definir la distribución de los discos duros. Este sistema pasó a conocerse como el esquema de particionado *[Master Boot Record (MBR)](../Ap%C3%A9ndices/Glosario.md#^gloss139)*. Al arrancar un equipo, se cargaba el *[Basic Input/Output System (BIOS)](../Ap%C3%A9ndices/Glosario.md#^gloss020)* para acceder a los dispositivos de hardware. Desde el BIOS se leía el dispositivo de disco arrancable, y en dicho dispositivo arrancable estaba ubicado el MBR. El MBR contiene todo lo necesario para iniciar un equipo, incluidos un *bootloader* y una tabla de particiones.

Cuando aparecieron los primeros discos duros para PC a comienzos de los años ochenta, los usuarios podían tener distintos sistemas operativos en ellos. Algunos de estos incluían MS-DOS/PC-DOS, PC/IX (el UNIX de IBM para PC 8086), CPM86 y MPM86. El disco se particionaba de modo que cada sistema operativo instalado recibía una parte del disco. Una de las particiones se marcaba como activa, lo que significaba que el código del sector de arranque en el MBR leía el primer sector de esa partición activa y ejecutaba su código. Ese código cargaba después el resto del sistema operativo. Esto explica por qué se consideró que cuatro particiones eran «suficientes».

El MBR se definió como los primeros 512 bytes de un disco duro, y en él residía un *bootloader* del sistema operativo (como GRUB 2; consulta el [Capítulo 17](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque.md), «[Gestión y comprensión del procedimiento de arranque](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque.md)»), así como una tabla de particiones. El espacio destinado a la tabla de particiones era relativamente pequeño, de solo 64 bytes, lo que daba como resultado que en el MBR no pudieran crearse más de cuatro particiones. Dado que los datos del tamaño de partición se almacenaban en valores de 32 bits y se utilizaba un tamaño de sector predeterminado de 512 bytes, el tamaño máximo utilizable por una partición quedaba limitado a 2 TiB (algo que difícilmente suponía un problema a principios de los años ochenta, cuando un disco duro de 10 MB se consideraba enorme).

En el MBR solo podían crearse cuatro particiones. Como muchos sistemas operativos de PC necesitaban más de cuatro particiones, se encontró una solución para superar ese límite. En el MBR, una partición podía crearse como una *[partición extendida](../Ap%C3%A9ndices/Glosario.md#^gloss073)*, en contraste con las demás particiones creadas como *[particiones primarias](../Ap%C3%A9ndices/Glosario.md#^gloss184)*. Dentro de la partición extendida podían crearse múltiples *[particiones lógicas](../Ap%C3%A9ndices/Glosario.md#^gloss133)* hasta alcanzar un total de 15 particiones direccionables por el *kernel* de Linux.

### Comprensión de la necesidad del particionado GPT

Los discos duros actuales se han vuelto demasiado grandes para ser direccionados mediante particiones MBR. Esa es una de las principales razones por las que se necesitó un nuevo esquema de particionado: la *[GUID Partition Table (GPT)](../Ap%C3%A9ndices/Glosario.md#^gloss096)*. En los equipos que utilizan la nueva *[Unified Extensible Firmware Interface (UEFI)](../Ap%C3%A9ndices/Glosario.md#^gloss276)* como sustituta del antiguo sistema BIOS, las particiones GPT son la única forma de direccionar discos. Además, los equipos más antiguos que emplean BIOS en lugar de UEFI también pueden configurarse con particiones GUID (*globally unique ID*), lo cual resulta necesario si se requiere direccionar un disco de tamaño superior a 2 TiB.

El uso de GUID ofrece numerosas ventajas:

- El tamaño máximo de partición es de 8 zebibytes (ZiB), lo que equivale a 1024 × 1024 × 1024 × 1024 gibibytes.
- En GPT se pueden crear hasta un máximo de 128 particiones.
- El límite de 2 TiB deja de existir.
- Como el espacio disponible para almacenar particiones es mucho mayor que los 64 bytes empleados en MBR, ya no es necesario distinguir entre particiones primarias, extendidas y lógicas.
- GPT utiliza un GUID de 128 bits para identificar las particiones.
- De forma predeterminada se crea una copia de respaldo de la tabla de particiones GUID al final del disco, lo que elimina el punto único de fallo presente en las tablas de particiones MBR.

### Comprensión de las unidades de medida de almacenamiento

Al hablar de almacenamiento, se utilizan distintas unidades de medida. En algunos casos se emplean unidades como el megabyte (MB), mientras que en otros se usan unidades como el mebibyte (MiB). La diferencia entre ambas es que un megabyte es un múltiplo de 1000 y un mebibyte es un múltiplo de 1024. En informática tiene sentido hablar de múltiplos de 1024 porque así es como los ordenadores direccionan los elementos. Sin embargo, hace mucho tiempo surgió la confusión cuando los fabricantes de hardware comenzaron a referirse a megabytes en lugar de mebibytes. Esto sigue ocurriendo hoy en día: cuando compras un disco duro de 8 TB, realmente tiene 8 TB y utilidades como **`df`** lo mostrarán con un tamaño aproximado de 7,8 TiB.

En los inicios de la informática, la diferencia entre MB y MiB no tenía demasiada importancia. La diferencia entre un kilobyte (KB) y un kibibyte (KiB) es de apenas 24 bytes. No obstante, cuanto mayores son las cifras, mayor se vuelve la diferencia. Un gigabyte, por ejemplo, son 1000 × 1000 × 1000 bytes, es decir, 1 000 000 000 de bytes, mientras que un gibibyte son 1024 × 1024 × 1024 bytes, lo que suma un total de 1 073 741 824 bytes, es decir, más de 70 MB mayor que 1 GB.

En las distribuciones Linux actuales, las unidades binarias (MiB, no MB) se han convertido en el estándar. La Tabla 14-2 ofrece una visión general de los valores utilizados. Sin embargo, no olvides que los fabricantes de discos duros siguen utilizando unidades decimales, y no binarias, como tamaño predeterminado.

En el pasado, KB, MB y el resto de prefijos se utilizaban tanto en contextos decimales como binarios, y a veces incluso se mezclaban. Por ejemplo, una velocidad de línea de 1 Mbps equivale a un millón de bits por segundo. El otrora famoso disquete de «1,44 MB» tenía en realidad un tamaño de 1 440 000 bytes (80 pistas × 2 caras × 9 sectores × sectores de 512 bytes), lo que daba lugar a un significado mixto de MB: 1,44 × (K decimal) × (K binario).

> [!important] Tema clave

**Tabla 14-2** Especificaciones de tamaño de disco

| Símbolo | Nombre | Valor | Símbolo | Nombre | Valor |
| --- | --- | --- | --- | --- | --- |
| KB | Kilobyte | 1000*^1* | KiB | Kibibyte | 1024*^1* |
| MB | Megabyte | 1000*^2* | MiB | Mebibyte | 1024*^2* |
| GB | Gigabyte | 1000*^3* | GiB | Gibibyte | 1024*^3* |
| TB | Terabyte | 1000*^4* | TiB | Tebibyte | 1024*^4* |
| PB | Petabyte | 1000*^5* | PiB | Pebibyte | 1024*^5* |
| EB | Exabyte | 1000*^6* | EiB | Exbibyte | 1024*^6* |
| ZB | Zettabyte | 1000*^7* | ZiB | Zebibyte | 1024*^7* |
| YB | Yottabyte | 1000*^8* | YiB | Yobibyte | 1024*^8* |

## Gestión de particiones y sistemas de archivos

Como se analizó en la sección anterior, en RHEL se pueden utilizar dos tipos distintos de particiones. Para trabajar con ambos tipos, también han existido dos utilidades de particionado diferentes. La utilidad **`fdisk`** lleva mucho tiempo disponible y puede utilizarse para crear y gestionar tanto particiones MBR como GPT. La utilidad **`gdisk`** se introdujo originalmente para crear particiones GPT. En las versiones actuales de RHEL, toda la funcionalidad de **`gdisk`** se ha integrado en **`fdisk`**, y **`gdisk`** ya no se incluye.

Además de **`fdisk`**, existen otras utilidades de particionado, entre las que **`parted`** es probablemente la más importante. A algunas personas les resulta cómoda porque es relativamente fácil de usar, pero al mismo tiempo oculta algunas funciones más avanzadas y, debido a ello, puede resultar confusa. Por ese motivo, este capítulo se centra en trabajar con **`fdisk`** y solo presenta **`parted`** brevemente.

> [!note] Nota
> En el examen RHCSA realmente no importa qué utilidad uses. Lo único que importa es que consigas el resultado solicitado y que tu utilidad preferida esté instalada en el sistema, lo cual es el caso tanto de **`fdisk`** como de **`parted`**.

Tanto para particiones MBR como GPT, debes especificar como argumento el nombre del dispositivo de disco. Los nombres que utilizarás dependen de la configuración de hardware de tu entorno. En los ejercicios y ejemplos de este capítulo asumo nombres de dispositivos de disco conectados a un controlador SCSI, donde `/dev/sda` es el disco principal, `/dev/sdb` es el disco secundario, y así sucesivamente. Sin embargo, es posible que encuentres nombres de dispositivo distintos, como `/dev/nvme0n1` para el primer disco y `/dev/nvme0n2` para el segundo disco. Puedes usar el comando **`lsblk`** para imprimir una lista de todos los dispositivos de disco disponibles en tu sistema y adaptar en consecuencia las instrucciones de los ejercicios. La Tabla 14-3 muestra los nombres de dispositivos de disco más habituales con los que trabajarás en RHEL.

> [!important] Tema clave

**Tabla 14-3** Tipos comunes de dispositivos de disco

| Nombre de dispositivo | Descripción |
| --- | --- |
| `/dev/sda` | Un disco duro que utiliza el controlador SCSI. Se emplea para dispositivos de disco SCSI y SATA, y es habitual en servidores físicos y también en máquinas virtuales de VMware. |
| `/dev/nvme0n1` | El primer disco duro en una interfaz NVM Express (NVMe). NVMe es un método de nivel de servidor para direccionar dispositivos SSD avanzados. Observa que, al final del nombre del dispositivo, el primer disco se designa como *n1* en lugar de *a* (como es habitual en los demás tipos). |
| `/dev/hda` | El tipo de dispositivo de disco IDE (heredado). Rara vez verás este tipo de dispositivo en equipos modernos. |
| `/dev/vda` | Un disco en una máquina virtual KVM que utiliza el controlador de disco `virtio`. Es el tipo de dispositivo de disco habitual en máquinas virtuales KVM. |
| `/dev/xvda` | Un disco en una máquina virtual Xen que utiliza el controlador de disco virtual de Xen. Lo verás al instalar RHEL como máquina virtual en virtualización Xen. RHEL 10 no puede usarse como hipervisor Xen, pero puedes encontrar máquinas virtuales RHEL ejecutándose sobre un hipervisor Xen con estos tipos de disco. |

Como puedes observar en la Tabla 14-3, casi todos los nombres de dispositivos de disco terminan con la letra *a*. La razón es que corresponde al primer disco detectado en tu servidor. El segundo disco SCSI, por ejemplo, recibiría el nombre `/dev/sdb`. Si se instalan muchos discos en un servidor, puedes llegar hasta `/dev/sdz` e incluso superarlo. Después de `/dev/sdz`, el *kernel* continúa creando dispositivos con nombres como `/dev/sdaa` y `/dev/sdab`.

En los dispositivos NVMe, observa que se utilizan números en lugar de letras. Así, el primer disco NVMe en el controlador NVMe 0 es `nvme0n1`, el segundo disco NVMe en ese mismo controlador es `nvme0n2`, y así sucesivamente. De igual modo, el primer disco NVMe en el segundo controlador sería `nvme1n1`.

Cuando trabajas con discos, podría parecer razonable esperar que los discos se direccionen en orden: que el disco NVMe que ya existía sea `nvme0n1` y que el disco que acabas de añadir sea `nvme0n2`. Sin embargo, esto no ocurre así. Los discos se numeran en el orden en que se detectan durante el arranque. Por tanto, el nuevo disco NVMe que acabas de añadir bien podría aparecer como `/dev/nvme0n1` en lugar de `/dev/nvme0n2`. Solo tienes que usar **`lsblk`** para comprobarlo. Más adelante aprenderás a usar etiquetas de disco y UUID para direccionar discos de manera persistente.

### Creación de particiones MBR con fdisk

Para crear una partición de disco MBR debes seguir un procedimiento de varios pasos, tal como se muestra en el Ejercicio 14-1.

> [!example] Ejercicio 14-1: Creación de particiones MBR con fdisk
> Los ejercicios de este capítulo asumen que dispones de un total de cuatro discos, de los cuales tres están vacíos y sin inicializar. Si utilizas virtualización, resulta sencillo añadir discos adicionales a tu entorno. Tras añadir los discos, puedes usar **`lsblk`** para averiguar qué nombres de dispositivo se están utilizando y sustituir los nombres de dispositivo de este ejercicio por los que correspondan a tu hardware.
>
> 1. Abre una *shell* como `root` y escribe **`lsblk`**. Esto muestra los dispositivos de bloque disponibles. Utiliza el primer dispositivo de bloque que actualmente no tenga ninguna partición. Para el resto de este ejercicio, se asume que se trata de `/dev/sdb`.
> 2. Desde esa *shell*, ejecuta el comando **`fdisk`**. Como argumento, este comando necesita el nombre del dispositivo de disco donde deseas crear la partición. En este ejercicio se utiliza `/dev/sdb`; cámbialo, si es necesario, según tu hardware. Al iniciar **`fdisk`** en un disco nuevo, observa que crea una etiqueta de disco (*disklabel*) DOS en él, lo cual inicializa una tabla de particiones MBR.
>   ```bash
>   [root@server1 ~]# fdisk /dev/sdb
>   Welcome to fdisk (util-linux 2.40.2).
>   Changes will remain in memory only, until you decide to write them.
>   Be careful before using the write command.
>
>   Device does not contain a recognized partition table.
>   Created a new DOS disklabel with disk identifier 0x2c00c707.
>   Command (m for help):
>   ```
> 3. Antes de hacer nada, es buena idea comprobar cuánto espacio en disco tienes disponible. Pulsa **`p`** para ver un resumen de la asignación actual del disco:
>   En la salida de este comando, fíjate en particular en el número total de sectores.
>   ```text
>   Command (m for help): p
>   Disk /dev/sdb: 20 GiB, 21474836480 bytes, 41943040 sectors
>   Disk model: VMware Virtual S
>   Units: sectors of 1 * 512 = 512 bytes
>   Sector size (logical/physical): 512 bytes / 512 bytes
>   Disklabel type: dos
>   Disk identifier: 0x2c00c707
>   ```
> 4. Escribe **`n`** para añadir una nueva partición:
>   ```text
>   Command (m for help): n
>   Partition type
>      p   primary (0 primary, 0 extended, 4 free)
>      e   extended (container for logical partitions)
>   Select (default p):
>   ```
> 5. Pulsa **`p`** para crear una partición primaria. Acepta el número de partición sugerido, que debería corresponder a `/dev/sdb1`.
> 6. Especifica el primer sector del disco en el que comenzará la nueva partición. De forma predeterminada se sugiere el primer sector disponible, así que pulsa Intro para aceptarlo.
> 7. Escribe **`+1G`** para crear una partición de 1 GiB. Si simplemente pulsaras Intro, se sugeriría el último sector disponible en el disco. Si aceptaras eso, al finalizar este ejercicio no te quedaría espacio libre en el disco para crear particiones o volúmenes lógicos adicionales, así que debes especificar otro último sector. Para indicar otro último sector, puedes hacer una de las siguientes opciones:
>   Tras introducir el límite final de la partición, **`fdisk`** mostrará una confirmación.
>    - Introducir el número del último sector que deseas utilizar.
>    - Introducir **`+número`** para crear una partición con un tamaño específico expresado en número de sectores.
>    - Introducir **`+número(K,M,G)`** para especificar el tamaño que deseas asignar a la partición en KiB, MiB o GiB.
>     ```text
>     Command (m for help): n
>     Partition type
>        p   primary (0 primary, 0 extended, 4 free)
>        e   extended (container for logical partitions)
>     Select (default p): p
>     Partition number (1-4, default 1):
>     I/O size (minimum/optimal): 512 bytes / 512 bytes
>     First sector (2048-41943039, default 2048):
>     Last sector, +/-sectors or +/-size{K,M,G,T,P}
>     (2048-41943039,   default 41943039): +1G
>     Created a new partition 1 of type 'Linux' and of size 1 GiB
>     ```
> 8. En este punto puedes definir el tipo de partición. De forma predeterminada se asigna el tipo de partición Linux. Si deseas que la partición tenga cualquier otro tipo, utiliza **`t`** para cambiarlo. En este ejercicio no es necesario cambiar el tipo de partición. Entre los tipos de partición más comunes se incluyen los siguientes:
>    - **82:** Linux swap
>    - **83:** Linux
>    - **8e:** Linux LVM
> 9. Si estás conforme con las modificaciones, pulsa **`w`** para escribirlas en el disco y salir de **`fdisk`**.
> 10. Escribe **`lsblk`** para verificar que la nueva partición se ha creado correctamente. Ahora deberías ver una partición en el disco nuevo con el nombre `/dev/sdb1`. Si estás utilizando NVMe, debería mostrarse como `/dev/nvme0n2p1`.

### Uso de particiones extendidas y lógicas en MBR

En el procedimiento anterior aprendiste a añadir una partición primaria. Si ya se han creado tres particiones MBR, solo queda espacio para una partición primaria más, tras lo cual la tabla de particiones queda completamente llena debido al espacio limitado de la tabla de particiones MBR. Si deseas superar las cuatro particiones en un disco MBR, debes crear una partición extendida. A continuación, podrás crear particiones lógicas dentro de dicha partición extendida.

El uso de particiones lógicas permite superar la limitación de cuatro particiones en el MBR; sin embargo, también presenta una desventaja. Todas las particiones lógicas existen dentro de la partición extendida. Si algo sale mal con la partición extendida, tendrás un problema también con todas las particiones lógicas alojadas en su interior. Si necesitas más de cuatro unidades independientes de asignación de almacenamiento, probablemente te convenga usar LVM en lugar de particiones lógicas. Si estás trabajando en un disco completamente nuevo, quizá prefieras crear particiones GPT en su lugar. En el Ejercicio 14-2 aprenderás a trabajar con particiones extendidas y lógicas en el disco `/dev/sdb` utilizado en el ejercicio anterior.

> [!note] Nota
> Una partición extendida se utiliza únicamente con el propósito de crear particiones lógicas. ¡No puedes crear sistemas de archivos directamente sobre una partición extendida!

> [!example] Ejercicio 14-2: Creación de particiones lógicas
> 1. En una *shell* de `root`, escribe **`fdisk /dev/sdb`** para abrir la interfaz de **`fdisk`**.
> 2. Escribe **`n`** para crear una nueva partición. Para poder crear una partición lógica más adelante, cuando **`fdisk`** pregunte qué tipo de partición deseas crear, introduce **`e`**. Esto permite crear una partición extendida, necesaria para añadir particiones lógicas posteriormente.
>   ```text
>   Command (m for help): n
>   Partition type
>
>      p   primary (1 primary, 0 extended, 3 free)
>      e   extended (container for logical partitions)
>   Select (default p): e
>   ```
> 3. Si la partición extendida es la cuarta partición que escribes en el MBR, también será la última partición que se podrá añadir al MBR. Por ese motivo, debe ocupar el resto del disco duro de tu equipo. Pulsa Intro para aceptar el primer sector predeterminado y pulsa Intro de nuevo cuando **`fdisk`** solicite el último sector (incluso si todavía no es la cuarta partición).
>   ```text
>   Select (default p): e
>   Partition number (2-4, default 2):
>   First sector (2099200-41943039, default 2099200):
>   Last sector, +/-sectors or +/-size{K,M,G,T,P} (2099200-41943039,
>   default 41943039):
>
>   Created a new partition 2 of type 'Extended' and of size 19 GiB.
>   ```
> 4. Ahora que se ha creado la partición extendida, puedes crear una partición lógica dentro de ella. Todavía desde la interfaz de **`fdisk`**, pulsa **`n`** de nuevo. Como todo el espacio de la unidad ya se ha asignado a particiones, la utilidad sugerirá de forma predeterminada añadir una partición lógica con el número de partición 5.
>   ```text
>   Command (m for help): n
>   All space for primary partitions is in use.
>   Adding logical partition 5
>   First sector (2101248-41943039, default 2101248):
>   ```
> 5. Pulsa Intro para aceptar el primer sector predeterminado. Cuando te pida el último sector, introduce **`+1G`**:
>   ```text
>   First sector (2101248-41943039, default 2101248):
>   Last sector, +/-sectors or +/-size{K,M,G,T,P} (2101248-41943039,
>   default 41943039): +1G
>
>   Created a new partition 5 of type 'Linux' and of size 1 GiB.
>   ```
> 6. Ahora que la partición lógica está creada, introduce **`w`** para escribir los cambios en el disco y salir de **`fdisk`**.
> 7. Una vez más, escribe **`lsblk`**. En el segundo disco duro deberías ver ahora la partición primaria `/dev/sdb1`, la partición extendida `/dev/sdb2` y la partición lógica `/dev/sdb5`. Si utilizas una plataforma basada en NVMe, espera ver `/dev/nvme0n1p1`, `/dev/nvme0n1p2` y `/dev/nvme0n1p5` en su lugar.

> [!tip] Consejo
> En algunos casos, **`fdisk`** mostrará un mensaje tras escribir las particiones en el disco indicando que no pudo actualizar la tabla de particiones. Si eso ocurre, puedes probar a usar el comando **`partprobe`** para actualizar manualmente la tabla de particiones. Usa **`lsblk`** para verificar que ya es visible. Si no es así, usa **`reboot`** para reiniciar el sistema.

### Creación de particiones GPT con fdisk

Si un disco está configurado con una tabla de particiones GUID (GPT, *GUID Partition Table*), o si se trata de un disco nuevo que aún no contiene nada y tiene un tamaño superior a 2 TiB, debes crear particiones GUID. Puedes hacerlo fácilmente con la utilidad **`fdisk`**. Sin embargo, la utilidad **`fdisk`** crea una tabla de particiones MBR de forma predeterminada. Tendrás que cambiar eso para poder trabajar con una partición GPT.

Ten en cuenta que solo puedes decidir qué tipo de tabla de particiones crear al inicializar un disco sin usar. Una vez que se hayan creado particiones MBR o GPT en un disco, no podrás cambiar su tipo. Tras iniciar **`fdisk`** en un disco nuevo, puedes usar el comando **`g`** para inicializar una GPT. El Ejercicio 14-3 muestra cómo crear particiones en **`fdisk`** sobre un disco que todavía no tiene ninguna partición.

> [!example] Ejercicio 14-3: Creación de particiones GPT
> Para aplicar el procedimiento de este ejercicio, necesitas un dispositivo de disco sin usar. *No* utilices un disco que contenga datos que quieras conservar, ya que este ejercicio eliminará todos los datos que haya en él. Si estás realizando este ejercicio en una máquina virtual, puedes añadir el nuevo disco a través del software de virtualización. Si trabajas en una máquina física, puedes usar una memoria USB como dispositivo de disco para este ejercicio. Ten en cuenta que este ejercicio funciona perfectamente en un equipo que arranca desde BIOS y no desde EFI; lo único que necesitas es un dispositivo de disco dedicado. En este ejercicio se asume que el disco se identifica como `/dev/sdc`; si utilizas NVMe, debes esperar trabajar sobre `/dev/nvme0n3`.
>
> 1. Para crear una partición con **`fdisk`**, abre una *shell* de `root` y escribe **`fdisk /dev/sdc`**. (Sustituye `/dev/sdc` por el nombre exacto de dispositivo utilizado en tu equipo). Como **`fdisk`** crea una tabla de particiones MBR de forma predeterminada, debes cambiarlo. Pulsa **`g`** para crear la tabla de particiones GPT.
>   ```text
>   Command (m for help): g
>   Created a new GPT disklabel (GUID:
>   950D954F-D756-4503-BAE3-9030D8A4912D).
>   ```
> 2. Escribe **`n`** para introducir una nueva partición. Puedes elegir cualquier número de partición entre 1 y 128, pero es recomendable aceptar el número de partición predeterminado sugerido.
>   ```text
>   Command (? for help): n
>   Partition number (1-128, default 1): 1
>   ```
> 3. A continuación se te pide que introduzcas el primer sector. De forma predeterminada se utilizará el primer sector disponible en el disco, aunque también puedes especificar un desplazamiento (*offset*). Esto no tiene sentido en este caso, así que simplemente pulsa Intro para aceptar el primer sector predeterminado propuesto.
>   ```text
>   First sector (34-2097118, default = 2048) or {+-}size{KMGTP}:
>   ```
> 4. Cuando se te pida el último sector, de forma predeterminada se propone el último sector disponible en el disco (lo que crearía una partición que ocuparía todo el disco duro). Puedes especificar un último sector distinto o indicar el tamaño del disco usando **`+`**, el tamaño y `KMGTP`. Así, para crear una partición de disco de 1 GiB, usa **`+1G`**.
>   ```text
>   Command (m for help): n
>   Partition number (1-128, default 1):
>   First sector (2048-41943006, default 2048):
>   Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-41943006,
>   default 41940991): +1G
>
>   Created a new partition 1 of type 'Linux filesystem' and of size
>   1 GiB.
>   ```
> 5. Ahora se te pide que establezcas el tipo de partición. Si no haces nada, el tipo de partición se establece en Linux. Pulsa Intro para aceptar el tipo de partición predeterminado. Otros tipos de partición relevantes son los siguientes. Puedes usar fácilmente un alias para crear estos tipos de partición, aunque por ahora no es necesario:
>    - **8200:** Linux swap
>    - **8300:** Sistema de archivos Linux (*Linux file system*)
>    - **8e00:** Linux LVM
> 6. La partición ya está creada (pero aún no escrita en el disco). Pulsa **`p`** para mostrar un resumen, lo que te permite verificar que es realmente lo que deseas utilizar.
>   ```text
>   Command (m for help): p
>   Disk /dev/nvme0n3: 20 GiB, 21474836480 bytes, 41943040 sectors
>   Disk model: VMware Virtual NVMe Disk
>   Units: sectors of 1 * 512 = 512 bytes
>   Sector size (logical/physical): 512 bytes / 512 bytes
>   I/O size (minimum/optimal): 512 bytes / 512 bytes
>   Disklabel type: gpt
>   Disk identifier: EC4B95FD-B80E-4716-9BE4-9A312E25CE4A
>
>   Device          Start     End Sectors Size Type
>   /dev/nvme0n3p1  2048 2099199 2097152   1G Linux filesystem
>
>   Command (m for help):
>   ```
> 7. Si estás conforme con el particionado actual, pulsa **`w`** para escribir los cambios en el disco y confirmar. La partición queda creada y **`fdisk`** finaliza.
> 8. En este punto, si recibes un mensaje de error que indica que la tabla de particiones está en uso, escribe **`partprobe`** para actualizar la tabla de particiones del *kernel*.

### Creación de particiones GPT con parted

Como se mencionó anteriormente, además de **`fdisk`** y **`gdisk`**, se puede utilizar la utilidad **`parted`** para crear particiones. Debido a que carece de soporte para características avanzadas, me he centrado en **`fdisk`**, pero me gustaría darte una visión general rápida de cómo trabajar con **`parted`**.

Para usar **`parted`**, debes saber que dispone de una *shell* interactiva en la que puedes trabajar con sus distintas opciones. El Ejercicio 14-4 te guía a través del procedimiento de creación de particiones mediante **`parted`**. Este ejercicio asume que dispones de un dispositivo de disco nuevo y sin usar `/dev/sdd`.

> [!example] Ejercicio 14-4: Creación de particiones con parted
> Necesitas un disco nuevo para trabajar con este procedimiento. Este ejercicio asume que el nombre del nuevo disco es `/dev/sdd`. Si utilizas NVMe, debería aparecer como `/dev/nvme0n4`.
>
> 1. Desde una *shell* de `root`, escribe **`parted /dev/sdd`**. Esto abre la *shell* interactiva de **`parted`**.
> 2. Escribe **`help`** para obtener un resumen de los comandos disponibles.
> 3. Escribe **`print`**. Verás un mensaje sobre una etiqueta de disco no reconocida (*unrecognized disk label*).
> 4. Escribe **`mklabel`** y pulsa Intro. **`parted`** solicitará entonces un tipo de etiqueta de disco. Pulsa la tecla Tab dos veces para ver una lista de los tipos de etiquetas de disco disponibles. De la lista, selecciona **`gpt`** y pulsa Intro.
> 5. Escribe **`mkpart`**. La utilidad solicita un nombre de partición. Escribe **`part1`** (el nombre de la partición realmente no importa).
> 6. Ahora la utilidad solicita un tipo de sistema de archivos. Esta opción resulta confusa porque sugiere que estás configurando aquí un tipo de sistema de archivos, pero no es el caso. Además, al usar el autocompletado con Tab, verás una lista de sistemas de archivos que probablemente nunca hayas usado. De hecho, podrías simplemente pulsar Intro para aceptar la sugerencia predeterminada de `ext2`, ya que este ajuste no se utiliza de todos modos, pero te sugiero indicar un tipo de sistema de archivos que se acerque al que vas a utilizar en la partición. Por lo tanto, escribe **[xfs](../Ap%C3%A9ndices/Glosario.md#^gloss293)** y pulsa Intro para continuar.
> 7. A continuación se te pide una ubicación de inicio. Puedes especificar la ubicación de inicio como un número de bloques o un desplazamiento desde el inicio del dispositivo. Observa que puedes escribir `1M` para especificar el inicio de la partición en 1 megabyte o escribir `1MiB` para que comience en 1 MiB. Esto resulta confuso, así que asegúrate de especificar el valor adecuado aquí. En este punto, escribe **`1MiB`** y pulsa Intro.
> 8. Escribe **`1GiB`** para especificar el final de la partición. Tras hacerlo, escribe **`print`** para imprimir la tabla de particiones actual y escribe **`quit`** para salir de la utilidad y confirmar los cambios.
> 9. Escribe **`lsblk`** para verificar que la nueva partición se ha creado. Debería aparecer como `/dev/sdd1`, o `/dev/nvme0n4p1` si utilizas NVMe.
> 10. Utiliza **`mkfs.ext4 /dev/sdd1`** para formatear esta partición con el sistema de archivos Ext4.

### Creación de sistemas de archivos

A estas alturas ya sabes cómo crear particiones. Una partición por sí sola no resulta muy útil, ya que es simplemente un área reservada en el disco donde todavía no puedes almacenar archivos. Para hacer algo útil con tu partición, debes crear un sistema de archivos encima de ella. En esta sección aprenderás a hacerlo.

En RHEL 10 se pueden utilizar distintos sistemas de archivos. La Tabla 14-4 ofrece una visión general de los sistemas de archivos más comunes y si deberías usarlos o no en RHEL 10.

> [!important] Tema clave

**Tabla 14-4** Resumen de sistemas de archivos

| Sistema de archivos | Descripción |
| --- | --- |
| *XFS* | El sistema de archivos predeterminado en RHEL 10. |
| *[Ext4](../Ap%C3%A9ndices/Glosario.md#^gloss072)* | El sistema de archivos predeterminado en versiones anteriores de RHEL; sigue estando disponible y soportado en RHEL 10. |
| *[Ext3](../Ap%C3%A9ndices/Glosario.md#^gloss072)* | La versión anterior de Ext4. En RHEL 10 ya no es necesario utilizar Ext3. |
| *[Ext2](../Ap%C3%A9ndices/Glosario.md#^gloss072)* | Un sistema de archivos básico desarrollado a principios de la década de 1990. Ya no es necesario utilizar este sistema de archivos en RHEL 10. |
| *[BtrFS](../Ap%C3%A9ndices/Glosario.md#^gloss024)* | Un sistema de archivos relativamente nuevo que no está soportado en RHEL 10. |
| NTFS | Un sistema de archivos compatible con Windows que no está soportado en RHEL 10. |
| *[VFAT](../Ap%C3%A9ndices/Glosario.md#^gloss286)* | Un sistema de archivos que ofrece compatibilidad con Windows y macOS y es el equivalente funcional del sistema de archivos FAT32. Es útil en memorias USB que intercambian datos con otros equipos, pero no en los discos duros de un servidor. |

Para formatear una partición con uno de los sistemas de archivos soportados, puedes utilizar el comando **`mkfs`**, empleando la opción **`-t`** para especificar qué sistema de archivos concreto usar. Como alternativa, puedes usar una de las herramientas específicas de cada sistema de archivos, como `mkfs.ext4`, para formatear un sistema de archivos Ext4.

> [!note] Nota
> Si utilizas **`mkfs`** sin especificar además qué sistema de archivos deseas formatear, se formateará un sistema de archivos Ext2. Probablemente eso no sea lo que deseas usar, así que no olvides especificar el sistema de archivos que quieres utilizar.

Para formatear una partición con el sistema de archivos XFS predeterminado, usa el comando **`mkfs.xfs`**. El Ejemplo 14-1 muestra la salida de este comando.

**Ejemplo 14-1** Formateo de un sistema de archivos con XFS

```bash
[root@server1 ~]# mkfs.xfs /dev/sdb1
meta-data=/dev/sdb1         isize=512    agcount=4, agsize=65536 blks
          =                 sectsz=512   attr=2, projid32bit=1
          =                 crc=1        finobt=1, sparse=1, rmapbt=0
          =                 reflink=1    bigtime=1 inobtcount=1
data      =                 bsize=4096   blocks=262144, imaxpct=25
          =                 sunit=0      swidth=0 blks
naming    =version 2        bsize=4096   ascii-ci=0, ftype=1
log       =internal log     bsize=4096   blocks=2560, version=2
          =                 sectsz=512   sunit=0 blks, lazy-count=1
realtime  =none             extsz=4096   blocks=0, rtextents=0
```

En el Ejercicio 14-5 crearás un sistema de archivos en la partición `/dev/sdb1` creada anteriormente.

> [!example] Ejercicio 14-5: Creación de un sistema de archivos
> En el Ejercicio 14-1 creaste una partición `/dev/sdb1`. En este ejercicio la formatearás con un sistema de archivos XFS. Este ejercicio tiene un solo paso.
>
> 1. Desde una *shell* de `root`, escribe **`mkfs.xfs /dev/sdb1`**.

### Modificación de las propiedades de un sistema de archivos

Cuando trabajas con sistemas de archivos, también puedes gestionar algunas de sus propiedades. Las propiedades de los sistemas de archivos son específicas del sistema de archivos que estés utilizando, por lo que trabajarás con distintas propiedades y distintas herramientas según el sistema de archivos.

#### Gestión de las propiedades de sistemas de archivos Ext4

La herramienta genérica para gestionar las propiedades de sistemas de archivos Ext4 es **`tune2fs`**. Esta herramienta se desarrolló hace mucho tiempo para el sistema de archivos Ext2 y también es compatible con Ext3 y Ext4. Al gestionar las propiedades de un sistema de archivos Ext4, **`tune2fs -l`** es un buen comando para empezar. El Ejemplo 14-2 presenta la salida de este comando, donde se muestran diversas propiedades del sistema de archivos. Ten en cuenta que primero debes crear un sistema de archivos Ext4 mediante **`mkfs.ext4`** antes de poder usar **`tune2fs`**.

**Ejemplo 14-2** Visualización de propiedades de un sistema de archivos con **`tune2fs -l`**

```bash
[root@server1 ~]# tune2fs -l /dev/sdd1
tune2fs 1.47.1 (20-May-2024)
Filesystem volume name:   <none>
Last mounted on:          <not available>
Filesystem UUID:          6bcce645-0f21-46db-ae51-c617aa08eeaf
Filesystem magic number:  0xEF53
Filesystem revision #:    1 (dynamic)
Filesystem features:      has_journal ext_attr resize_inode dir_index
filetype extent 64bit flex_bg sparse_super large_file huge_file dir_
nlink extra_isize metadata_csum
Filesystem flags:         unsigned_directory_hash
Default mount options:    user_xattr acl
Filesystem state:         clean
Errors behavior:          Continue
Filesystem OS type:       Linux
Inode count:               65536
Block count:               262144
Reserved block count:     13107
Overhead clusters:        12949
Free blocks:               249189
Free inodes:               65525
First block:               0
Block size:                4096
Fragment size:             4096
Group descriptor size:    64
Reserved GDT blocks:      127
Blocks per group:         32768
Fragments per group:      32768
Inodes per group:         8192
Inode blocks per group:   512
Flex block group size:    16
Filesystem created:       Thu Sep 15 11:56:26 2022
Last mount time:          n/a
Last write time:          Thu Sep 15 11:56:26 2022
Mount count:              0
Maximum mount count:      -1
Last checked:             Thu Sep 15 11:56:26 2022
Check interval:           0 (<none>)
Lifetime writes:          533 kB
Reserved blocks uid:      0 (user root)
Reserved blocks gid:      0 (group root)
First inode:               11
Inode size:                256
Required extra isize:     32
Desired extra isize:      32
Journal inode:             8
Default directory hash:   half_md4
Directory Hash Seed:      ba256a6f-1ebe-4d68-8ff3-7a26064235bf
Journal backup:            inode blocks
Checksum type:             crc32c
Checksum:                  0x49ee65b4
```

Como puedes ver, el comando **`tune2fs -l`** muestra numerosas propiedades del sistema de archivos. Una propiedad interesante es la etiqueta del sistema de archivos, que aparece como `Filesystem volume name`. Las etiquetas se utilizan para asignar un nombre único a un sistema de archivos, lo que permite montarlo de forma consistente incluso si el nombre del dispositivo subyacente cambia. También resultan interesantes las características del sistema de archivos y las opciones predeterminadas de *[montaje](../Ap%C3%A9ndices/Glosario.md#^gloss143)*.

Para cambiar cualquiera de las opciones predeterminadas del sistema de archivos, puedes usar el comando **`tune2fs`** con otros parámetros. A continuación se enumeran algunos ejemplos de uso habituales:

- Utiliza **`tune2fs -o`** para establecer las opciones predeterminadas de montaje del sistema de archivos. Una vez configurada en el sistema de archivos, ya no es necesario especificar la opción al montarlo mediante `/etc/fstab`. Por ejemplo, usa **`tune2fs -o acl,user_xattr`** para activar las listas de control de acceso (ACL) y los atributos extendidos de usuario. Usa **`^`** delante de la opción para volver a desactivarla, como en **`tune2fs -o ^acl,user_xattr`**.
- Los sistemas de archivos Ext también incluyen características (*features*) que pueden habilitarse de forma predeterminada. Para activar una característica del sistema de archivos, utiliza **`tune2fs -O`** seguido de la característica. Para desactivar una característica, coloca **`^`** delante de su nombre.
- Utiliza **`tune2fs -L`** para asignar una etiqueta al sistema de archivos. Como se describe en la sección «Montaje de sistemas de archivos» más adelante en este capítulo, puedes utilizar una etiqueta de sistema de archivos para montarlo en función de su nombre en lugar del nombre del dispositivo. En lugar de **`tune2fs -L`**, el comando **`e2label`** te permite establecer una etiqueta en el sistema de archivos.

#### Gestión de las propiedades de sistemas de archivos XFS

El sistema de archivos XFS es un sistema de archivos completamente diferente y, por ese motivo, dispone también de su propio conjunto de herramientas para gestionar sus propiedades. No permite establecer atributos del sistema de archivos dentro de sus metadatos. Sin embargo, puedes modificar algunas propiedades de XFS mediante el comando **`xfs_admin`**. Por ejemplo, puedes usar **`xfs_admin -L mylabel`** para establecer la etiqueta del sistema de archivos en `mylabel`.

### Adición de particiones swap

La mayoría de las particiones de un servidor Linux se utilizan para sistemas de archivos convencionales. En Linux, el espacio *swap* suele asignarse en un dispositivo de disco. Puede tratarse de una partición o de un *Logical Volume* de LVM (tratado en el [Capítulo 15](15%20-%20Gesti%C3%B3n%20de%20Vol%C3%BAmenes%20L%C3%B3gicos.md)). En caso de emergencia, incluso puedes utilizar un archivo para ampliar el espacio *swap* disponible.

El uso de *swap* en Linux es una forma práctica de mejorar el aprovechamiento de la memoria por parte del *kernel* de Linux. Si se produce una escasez de memoria RAM física, las páginas de memoria que no se hayan usado recientemente se moverán a *swap*, lo que deja más RAM disponible para los programas que necesitan acceder a páginas de memoria. Por este motivo, la mayoría de los servidores Linux se configuran con una cierta cantidad de *swap*. No obstante, si el espacio *swap* empieza a utilizarse de forma intensiva, podrías estar ante un problema, y por eso el uso de *swap* debe monitorizarse de cerca.

En ocasiones tiene sentido asignar más espacio *swap*. Si se produce una falta de memoria, en determinadas situaciones esta escasez puede aliviarse asignando más espacio *swap*. Esto se realiza mediante un procedimiento en el que primero se crea una partición con el tipo de partición *swap* y luego se formatea dicha partición como *swap*. El Ejercicio 14-6 describe cómo hacerlo.

> [!example] Ejercicio 14-6: Creación de una partición swap
> 1. Escribe **`fdisk /dev/sdb`** para abrir el disco en **`fdisk`**. En NVMe, usa `/dev/nvme0n2` en su lugar.
> 2. Pulsa **`n`** para añadir una nueva partición. Especifica el cilindro inicial y el tamaño para crear una partición de 1 GiB como segunda partición.
> 3. Escribe **`t`** para cambiar el tipo de partición. Escribe **`swap`** para establecer el tipo de partición *swap*. Pulsa **`w`** para escribir y salir.
> 4. Utiliza **`mkswap`** para formatear la partición como espacio *swap*. Suponiendo que acabas de crear la partición `/dev/sdb2`, ejecuta **`mkswap /dev/sdb2`**. Si utilizas NVMe, el nombre de la partición sería `/dev/nvme0n2p2`.
> 5. Escribe **`free -m`**. Verás la cantidad de espacio *swap* asignada actualmente. Esto no incluye el espacio *swap* que acabas de crear porque aún necesita activarse.
> 6. Utiliza **`swapon`** para activar el espacio *swap* recién asignado. Si, por ejemplo, el dispositivo *swap* que acabas de crear es `/dev/sdb2`, ejecuta **`swapon /dev/sdb2`** para activar el espacio *swap*.
> 7. Escribe **`free -m`** de nuevo. Verás que el nuevo espacio *swap* se ha añadido al servidor.
> 8. Abre el archivo `/etc/fstab` con un editor y, en la última línea, añade lo siguiente para garantizar que el espacio *swap* también esté disponible tras un reinicio: **`/dev/sdb2 none swap defaults 0 0`**

### Adición de archivos swap

Si no dispones de espacio libre en disco para crear una partición *swap* y necesitas añadir espacio *swap* con urgencia, puedes utilizar un archivo *swap*. Desde el punto de vista del rendimiento, ni siquiera supone una gran diferencia usar un archivo *swap* en lugar de un dispositivo *swap* como una partición o un *logical volume*, y puede ayudarte a cubrir una necesidad urgente a tiempo.

Para añadir un archivo *swap*, primero debes crear el archivo. El comando **`dd if=/dev/zero of=/swapfile bs=1M count=100`** añade 100 bloques con un tamaño de 1 MiB desde el dispositivo `/dev/zero` (que genera ceros) al archivo `/swapfile`. El resultado es un archivo de 100 MiB que puede configurarse como *swap*. Para ello, puedes seguir el mismo procedimiento que con las particiones *swap*. Primero, utiliza **`mkswap /swapfile`** para marcar el archivo como un archivo *swap* y, a continuación, usa **`swapon /swapfile`** para activarlo. Además, añádelo al archivo `/etc/fstab` para que se inicialice automáticamente, utilizando una línea similar a la siguiente:

```text
/swapfile  none swap  defaults  0 0
```

## Montaje de sistemas de archivos

Crear una partición y darle un sistema de archivos no basta para empezar a utilizarla. Para usar una partición, también debes montarla. Al montar una partición (o, más concretamente, el sistema de archivos que contiene), haces que su contenido sea accesible a través de un directorio específico.

Para montar un sistema de archivos, necesitas cierta información:

- **Qué montar:** esta información es obligatoria y especifica el nombre del dispositivo que se debe montar.
- **Dónde montarlo:** esta información obligatoria especifica el directorio sobre el que se debe montar el dispositivo.
- **Qué sistema de archivos montar:** de forma opcional, puedes especificar el tipo de sistema de archivos. En la mayoría de los casos, este paso no es necesario. El comando **`mount`** detectará qué sistema de archivos se utiliza en el dispositivo y se asegurará de emplear el controlador adecuado.
- **Opciones de montaje:** existen muchas opciones que pueden utilizarse al montar un dispositivo. Su uso es opcional y depende de las necesidades que tengas para el sistema de archivos.

### Montaje manual de sistemas de archivos

Para montar manualmente un sistema de archivos se utiliza el comando **`mount`**. Para desconectar un sistema de archivos montado se utiliza el comando *[`umount`](../Ap%C3%A9ndices/Glosario.md#^gloss275)*. Ten en cuenta que estos comandos solo funcionan si el dispositivo no está actualmente en uso. No obstante, utilizarlos es relativamente sencillo.

Por ejemplo, para montar temporalmente el sistema de archivos que se encuentra en `/dev/sdb1` sobre el directorio `/mnt`, utiliza el siguiente comando:

```bash
mount /dev/sdb1 /mnt
```

Para desmontarlo, puedes usar **`umount`** tanto con el nombre del dispositivo como con el nombre del *mount point* que deseas desconectar. Por lo tanto, ambos comandos siguientes funcionarán:

```text
umount /dev/sdb1
umount /mnt
```

### Uso de nombres de dispositivo, UUID o etiquetas de disco

Para montar un dispositivo, puedes usar su nombre de dispositivo, como en el comando **`mount /dev/sdb1 /mnt`**. Si tu servidor funciona en un entorno con una topología de almacenamiento dinámica (lo cual es muy habitual), este enfoque no siempre es el mejor. Es posible que hoy tengas un dispositivo de almacenamiento `/dev/sdb1` que, tras cambios en la topología de almacenamiento, pase a ser `/dev/sdc5` en el siguiente reinicio del servidor. Por este motivo, en una instalación predeterminada de RHEL 10 se utilizan *[identificadores únicos universales (UUID)](../Ap%C3%A9ndices/Glosario.md#^gloss278)* en lugar de nombres de dispositivo. Especialmente en dispositivos NVMe, los nombres de dispositivo pueden cambiar de forma inesperada.

Por defecto, cada sistema de archivos tiene un UUID asociado —no solo los sistemas de archivos que almacenan archivos normales, sino también sistemas de archivos especiales como el de *swap*—. Puedes utilizar el comando **`blkid`** para obtener una vista general de los sistemas de archivos actuales en tu sistema y el UUID que utiliza cada uno.

Antes de que el uso de los UUID se generalizara, los sistemas de archivos solían configurarse para trabajar con *[etiquetas (labels)](../Ap%C3%A9ndices/Glosario.md#^gloss127)*, que pueden establecerse mediante el comando **`e2label`**, el comando **`xfs_admin -L`** o, durante la creación del sistema de archivos, el comando **`mkfs.xxxx -L`**. Esto se ha vuelto menos común en versiones recientes de Linux. Si un sistema de archivos tiene una etiqueta, el comando **`blkid`** también la mostrará. En el Ejemplo 14-3 puedes ver un ejemplo de la salida de **`blkid`**.

**Ejemplo 14-3** Uso de `blkid` para encontrar los UUID actuales de los sistemas de archivos

```bash
[root@server1 ~]# blkid
/dev/mapper/rhel-swap: UUID="3f377db9-7a25-4456-bdd4-0bac9aa50515"
  TYPE="swap"
/dev/sdd1: PARTLABEL="part1" PARTUUID="97ddf1cb-6f5e-407e-a9d1-
  e4345862283d"
/dev/sdb5: UUID="5d34b37c-5d32-4790-8364-d22a8b8f88db" BLOCK_
  SIZE="4096" TYPE="ext4" PARTUUID="e049881b-05"
/dev/sdb1: UUID="1e6b3b75-3454-4e03-b5a9-81e5fa1f0ccd" BLOCK_
  SIZE="512" TYPE="xfs" PARTUUID="e049881b-01"
/dev/sdb6: UUID="b7ada118-3586-4b22-90db-451d821f1fcf" TYPE="swap"
  PARTUUID="e049881b-06"
/dev/sr0: BLOCK_SIZE="2048" UUID="2022-04-19-20-42-48-00" LABEL="RHEL-
  9-0-0-BaseOS-x86_64" TYPE="iso9660" PTUUID="3a60e52f" PTTYPE="dos"
/dev/mapper/rhel-root: UUID="1e9d930d-4c05-4c91-9bca-a1b13b45ee24"
  BLOCK_SIZE="512" TYPE="xfs"
/dev/sdc1: PARTLABEL="Linux filesystem"
  PARTUUID="c021ce85-8a1b-461a-b27f-d911e2ede649"
/dev/sda2: UUID="bKb2nd-kGTl-voHS-h8Gj-AjTD-fORt-X53K9A" TYPE="LVM2_
  member" PARTUUID="908faf3e-02"
/dev/sda1: UUID="6c2b4028-1dcb-44cb-b5b7-c8e52352b06c" BLOCK_
  SIZE="512" TYPE="xfs" PARTUUID="908faf3e-01"
```

Para montar un sistema de archivos según su UUID, utilizas **`UUID=nnnnn`** en lugar del nombre del dispositivo. Así, si deseas montar `/dev/sdb1` del Ejemplo 14-3 mediante su UUID, el comando queda de la siguiente manera:

```bash
mount UUID="1e6b3b75-3454-4e03-b5a9-81e5fa1f0ccd" /mnt
```

Montar dispositivos manualmente usando el UUID no es precisamente más sencillo. Sin embargo, cuando los montajes se automatizan tal como se explica en la siguiente sección, usar UUID en lugar de nombres de dispositivo cobra todo el sentido.

Para montar un sistema de archivos usando una etiqueta, se emplea el comando **`mount LABEL=labelname`**. Por ejemplo, utiliza **`mount LABEL=mylabel /mnt`** para montar temporalmente el sistema de archivos con el nombre `mylabel` en el directorio `/mnt`.

### Automatización del montaje de sistemas de archivos mediante `/etc/fstab`

Por lo general, no querrás montar los sistemas de archivos manualmente. Una vez que estés satisfecho con ellos, conviene configurarlos para que se monten de forma automática. La forma clásica de hacerlo es mediante el archivo `/etc/`*[`fstab`](../Ap%C3%A9ndices/Glosario.md#^gloss087)*. El Ejemplo 14-4 muestra qué aspecto puede tener el contenido de este archivo.

**Ejemplo 14-4** Contenido de ejemplo del archivo `/etc/fstab`

```bash
[root@server1 ~]# cat /etc/fstab
#
# /etc/fstab
# Creado por anaconda el Wed Oct 15 17:24:26 2025
#
# Los sistemas de archivos accesibles por referencia se mantienen en '/dev/disk/'.
# Consulta las páginas man fstab(5), findfs(8), mount(8) y/o blkid(8) para más información.
#
# Después de editar este archivo, ejecuta 'systemctl daemon-reload' para actualizar
# las unidades de systemd generadas a partir de este archivo.
#
UUID=a5e47fea-1ec9-4c2d-84d9-228a104df358./.    xfs.  defaults.  0 0
UUID=291123b1-1661-45d0-a4ff-92a74327abbe /boot xfs   defaults   0 0
UUID=8C7B-9696.   /boot/efi    vfat   umask=0077,shortname=winnt 0 2
UUID=2305f08e-65d2-4537-8c0c-5cc9f7dd5c22 none swap   defaults   0 0
/dev/sr0.       /repo.  iso9660.        defaults.                0 0
```

En el archivo `/etc/fstab` se especifica todo lo necesario para montar el sistema de archivos automáticamente. Con este fin, cada línea tiene seis campos, tal como se resume en la Tabla 14-5.

> [!important] Tema clave

**Tabla 14-5** Campos de `/etc/fstab`

| Campo | Descripción |
| --- | --- |
| Dispositivo | El dispositivo que se debe montar. Se puede utilizar un nombre de dispositivo, un UUID o una etiqueta. |
| *Mount Point* | El directorio o la interfaz del *kernel* donde se debe montar el dispositivo. |
| Sistema de archivos | El tipo de sistema de archivos. |
| Opciones de montaje | Opciones de montaje. |
| Soporte de *dump* | Usa `1` para habilitar el soporte de copias de seguridad con la utilidad **`dump`**. Esto puede ser necesario para algunas soluciones de respaldo. |
| Comprobación automática | Este campo especifica si el sistema de archivos debe comprobarse automáticamente durante el arranque. Usa `0` para deshabilitar la comprobación automática, `1` si se trata del sistema de archivos raíz y debe comprobarse automáticamente, y `2` para todos los demás sistemas de archivos que requieran comprobación automática al arrancar. Los sistemas de archivos en red deben tener esta opción configurada en `0`. |

Con base en lo explicado anteriormente sobre el comando **`mount`**, no deberías tener problemas para comprender los campos de Dispositivo, *Mount Point* y Sistema de archivos en `/etc/fstab`. Observa que en el *mount point* no todos los sistemas de archivos utilizan un nombre de directorio. Algunos dispositivos del sistema, como *swap*, no se montan en un directorio, sino en una interfaz del *kernel*. Es fácil reconocer cuándo se utiliza una interfaz del *kernel*: su nombre no comienza por `/` (y no existe en el sistema de archivos de tu servidor).

El campo de Opciones de montaje define opciones específicas que pueden aplicarse al montaje. Si no se requiere ninguna opción específica, esta columna simplemente indicará «`defaults`». Para ofrecer funcionalidades concretas, se puede especificar aquí una gran variedad de opciones de montaje. La Tabla 14-6 presenta un resumen de algunas de las opciones de montaje más comunes.

> [!important] Tema clave

**Tabla 14-6** Opciones de montaje comunes

| Opción | Uso |
| --- | --- |
| **`auto`** / **`noauto`** | Monta o no monta el sistema de archivos automáticamente. |
| **`ro`** | Monta el sistema de archivos en modo de solo lectura. |
| **`atime`** / **`noatime`** | Deshabilita/habilita las modificaciones de la hora de acceso. |
| **`noexec`** / **`exec`** | Deniega/permite la ejecución de archivos de programa desde el sistema de archivos. |

La quinta columna de `/etc/fstab` especifica el soporte para la utilidad **`dump`**, que se desarrolló hace mucho tiempo para crear copias de seguridad de sistemas de archivos. En los sistemas de archivos modernos esta opción no es necesaria, razón por la cual la verás establecida en `0` en la mayoría de los casos.

La última columna indica si se debe verificar la integridad del sistema de archivos durante el arranque. Introduce `0` si no deseas comprobar el sistema de archivos en absoluto, `1` si se trata del sistema de archivos raíz que debe comprobarse antes que cualquier otro, y `2` si es un sistema de archivos distinto del raíz que debe comprobarse al arrancar. Dado que la consistencia del sistema de archivos se verifica de otra manera, esta opción suele configurarse actualmente con el valor `0`.

Después de añadir montajes a `/etc/fstab`, es recomendable comprobar que no hayas cometido errores. Si `/etc/fstab` contiene errores, tu sistema dejará de arrancar y, en el examen RHCSA, el resultado podría ser suspender el examen. Se pueden utilizar las siguientes opciones para verificar el contenido de `/etc/fstab`:

- **`findmnt --verify`** Verifica la sintaxis de `/etc/fstab` y te alerta si algo es incorrecto.
- **`mount -a`** Monta todos los sistemas de archivos que tienen una entrada en `/etc/fstab` y que actualmente no están montados.

En el Ejercicio 14-7 aprenderás a montar particiones a través de `/etc/fstab` montando la partición `/dev/sdb1` formateada en XFS que creaste en ejercicios anteriores.

> [!example] Ejercicio 14-7: Montaje de particiones mediante `/etc/fstab`
> 1. Desde un *shell* de `root`, escribe **`blkid`**. Usa el ratón para copiar la parte `UUID="nnnn"` correspondiente a `/dev/sdb1`.
> 2. Escribe **`mkdir -p /mounts/data`** para crear un *mount point* para esta partición.
> 3. Abre `/etc/fstab` en un editor y añade la siguiente línea:
>   ```text
>   UUID="nnnn"    /mounts/data    xfs    defaults 0 0
>   ```
> 4. Antes de intentar un montaje automático al reiniciar, conviene probar la configuración. Escribe **`mount -a`**. Este comando monta todo lo que está especificado en `/etc/fstab` y que aún no ha sido montado. También imprimirá un mensaje indicando que debes actualizar Systemd respecto a los montajes; puedes ignorar ese mensaje con seguridad.
> 5. Escribe **`df -h`** para verificar que la partición se ha montado correctamente.

> [!tip] Consejo
> Obtener el UUID es fácil desde un entorno gráfico. Si no te encuentras en un entorno gráfico, **`awk`** puede ser útil. Solo escribe **`blkid | awk '/sdb1/ { print $1 }'`** para obtener el UUID del dispositivo `sdb1`. Añade **`>> /etc/fstab`** para anexarlo a `/etc/fstab`, y podrás modificarlo fácilmente.

### Uso de montajes de Systemd

El archivo `/etc/fstab` se ha utilizado para automatizar montajes desde los primeros días de UNIX. En versiones recientes de RHEL, se usa como archivo de entrada para crear montajes de Systemd, ya que en última instancia Systemd es el responsable de montar los sistemas de archivos. Puedes encontrar los archivos generados a partir de `/etc/fstab` en el directorio `/run/systemd/generator`. En el Ejemplo 14-5 puedes ver cómo puede lucir su contenido.

**Ejemplo 14-5** Archivo de ejemplo de montaje de Systemd

```ini
[root@server1 ~]# cat /run/systemd/generator/repo.mount
# Generado automáticamente por systemd-fstab-generator

[Unit]
Documentation=man:fstab(5) man:systemd-fstab-generator(8)
SourcePath=/etc/fstab
Before=local-fs.target
After=blockdev@dev-sr0.target

[Mount]
What=/dev/sr0
Where=/repo
Type=iso9660
```

Dado que Systemd se encarga de los montajes, también podrías optar por montar tus sistemas de archivos de esta manera. Para hacerlo, debes crear un archivo de montaje en `/etc/systemd/system` que cumpla los siguientes requisitos:

- El nombre del archivo corresponde al directorio donde deseas montar el dispositivo. Por ejemplo, si quieres montarlo en `/data`, el archivo se llama `data.mount`.
- El archivo contiene una sección `[Mount]` con las líneas `What`, `Where` y `Type`.
- El archivo tiene una sección `[Install]` que contiene `WantedBy=some.target`. Sin esta sección, el montaje no se puede habilitar.

En el Ejercicio 14-8 crearás un archivo de montaje para el dispositivo `/dev/sdc1` creado previamente.

> [!example] Ejercicio 14-8: Creación de un archivo de montaje de Systemd
> 1. Utiliza **`mkfs.ext4 /dev/sdc1`** para formatear `/dev/sdc1`, que creaste en el Ejercicio 14-3, con un sistema de archivos Ext4. Sustituye `/dev/sdc1` por `/dev/nvme0n3p1` si estás usando NVMe.
> 2. Escribe **`mkdir /exercise`** para crear el *mount point*.
> 3. Usa **`vim /etc/systemd/system/exercise.mount`** y asigna al archivo el siguiente contenido:
>   ```ini
>   [Unit]
>   Before=local-fs.target
>
>   [Mount]
>   What=/dev/sdc1
>   Where=/exercise
>   Type=ext4
>
>   [Install]
>   WantedBy=multi-user.target
>   ```
> 4. Usa **`systemctl enable --now exercise.mount`** para habilitar e iniciar la *unit* de montaje.
> 5. Escribe **`mount | grep exercise`** para verificar que el montaje se creó correctamente.
> 6. Usa **`systemctl status exercise.mount`** para verificar el archivo de *unit*.

## Resumen

En este importante capítulo aprendiste a trabajar con particiones y sistemas de archivos en RHEL 10. Aprendiste a crear particiones para discos MBR y GPT, y a colocar un sistema de archivos sobre la partición. También aprendiste a montar estas particiones de forma manual y automática mediante `/etc/fstab` o utilizando archivos de *unit* de Systemd.

---

## Tareas de preparación para el examen

Tal como se menciona en la sección «Cómo usar este libro» de la Introducción, tienes varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 14-7 ofrece una referencia de estos temas clave y los números de página en los que se encuentra cada uno.

> [!important] Tema clave

**Tabla 14-7** Temas clave del Capítulo 14

| Elemento de tema clave | Descripción |
| --- | --- |
| Tabla 14-2 | Especificaciones de tamaño de disco |
| Tabla 14-3 | Tipos comunes de dispositivos de disco |
| Tabla 14-4 | Resumen de sistemas de archivos |
| Tabla 14-5 | Campos de `/etc/fstab` |
| Tabla 14-6 | Opciones de montaje comunes |

## Completar tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de respuestas de las tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completadas para comprobar tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[partición](../Ap%C3%A9ndices/Glosario.md#^gloss167)

[Master Boot Record (MBR)](../Ap%C3%A9ndices/Glosario.md#^gloss139)

[Basic Input/Output System (BIOS)](../Ap%C3%A9ndices/Glosario.md#^gloss020)

[partición extendida](../Ap%C3%A9ndices/Glosario.md#^gloss073)

[partición primaria](../Ap%C3%A9ndices/Glosario.md#^gloss184)

[partición lógica](../Ap%C3%A9ndices/Glosario.md#^gloss133)

[GUID Partition Table (GPT)](../Ap%C3%A9ndices/Glosario.md#^gloss096)

[Unified Extensible Firmware Interface (UEFI)](../Ap%C3%A9ndices/Glosario.md#^gloss276)

[XFS](../Ap%C3%A9ndices/Glosario.md#^gloss293)

[Ext4](../Ap%C3%A9ndices/Glosario.md#^gloss072)

[Ext3](../Ap%C3%A9ndices/Glosario.md#^gloss072)

[Ext2](../Ap%C3%A9ndices/Glosario.md#^gloss072)

[BtrFS](../Ap%C3%A9ndices/Glosario.md#^gloss024)

[VFAT](../Ap%C3%A9ndices/Glosario.md#^gloss286)

[**`mount`**](../Ap%C3%A9ndices/Glosario.md#^gloss143)

[**`umount`**](../Ap%C3%A9ndices/Glosario.md#^gloss275)

[identificador único universal (UUID)](../Ap%C3%A9ndices/Glosario.md#^gloss278)

[etiqueta (*label*)](../Ap%C3%A9ndices/Glosario.md#^gloss127)

[`fstab`](../Ap%C3%A9ndices/Glosario.md#^gloss087)

## Preguntas de repaso

Las siguientes preguntas utilizan un formato abierto diseñado para ayudarte a comprobar tu dominio de los conceptos, la terminología y la amplitud de tus conocimientos. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que-R1)**. ¿Qué herramienta utilizas para crear particiones GUID? ^ch14que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que-R2)**. ¿Qué herramienta utilizas para crear particiones MBR? ^ch14que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que-R3)**. ¿Cuál es el sistema de archivos predeterminado en RHEL 10? ^ch14que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que-R4)**. ¿Cuál es el nombre del archivo que se utiliza para montar particiones automáticamente durante el arranque? ^ch14que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que-R5)**. ¿Qué opción de montaje utilizas si deseas que un sistema de archivos no se monte automáticamente durante el arranque? ^ch14que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que-R6)**. ¿Qué comando te permite formatear una partición de tipo 82 con el sistema de archivos adecuado? ^ch14que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que-R7)**. Acabas de añadir un par de particiones para que se monten automáticamente durante el arranque. ¿Cómo puedes probar de forma segura si funcionará sin necesidad de reiniciar? ^ch14que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que-R8)**. ¿Qué sistema de archivos se crea si utilizas el comando **`mkfs`** sin especificar ningún tipo de sistema de archivos? ^ch14que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que-R9)**. ¿Cómo formateas una partición Ext4? ^ch14que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch14que-R10)**. ¿Cómo encuentras los UUID de todos los dispositivos de tu equipo? ^ch14que-R10a

---

## Laboratorio de fin de capítulo

Para realizar este laboratorio de fin de capítulo, necesitas añadir un dispositivo de disco nuevo y sin usar. Crea este nuevo dispositivo de disco utilizando el software de virtualización que estés empleando o conectando una memoria USB vacía.

## Laboratorio 14.1

1. Añade dos particiones a tu servidor. Crea ambas particiones con un tamaño de 100 MiB. Una de estas particiones debe configurarse como espacio de *swap*; la otra debe formatearse con un sistema de archivos Ext4.
2. Configura tu servidor para montar automáticamente estas particiones usando el UUID de cada una. Monta la partición Ext4 en `/mounts/data` y monta la partición *swap* como espacio de *swap*.
3. Reinicia tu servidor y verifica que todo se haya montado correctamente. En caso de problemas, lee el [Capítulo 18](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/18%20-%20Habilidades%20Esenciales%20de%20Resoluci%C3%B3n%20de%20Problemas.md), «[Habilidades esenciales de resolución de problemas](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/18%20-%20Habilidades%20Esenciales%20de%20Resoluci%C3%B3n%20de%20Problemas.md)», para obtener consejos sobre cómo solucionarlos.

---

[← Cap. 13](13%20-%20Configuraci%C3%B3n%20de%20Registros%20%28Logging%29.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 15 →](15%20-%20Gesti%C3%B3n%20de%20Vol%C3%BAmenes%20L%C3%B3gicos.md)
