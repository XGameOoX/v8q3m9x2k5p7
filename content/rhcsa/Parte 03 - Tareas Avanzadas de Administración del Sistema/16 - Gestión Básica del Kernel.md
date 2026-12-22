---
title: "Capítulo 16: Gestión Básica del Kernel"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 03 - Tareas Avanzadas de Administración del Sistema"
chapter: 16
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - kernel
  - modulos
---

# Capítulo 16: Gestión Básica del Kernel

[← Cap. 15](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/15%20-%20Gesti%C3%B3n%20de%20Vol%C3%BAmenes%20L%C3%B3gicos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 17 →](17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque.md)

En este capítulo se tratan los siguientes temas:

- Comprender el rol del kernel de Linux
- Trabajar con módulos del kernel
- Actualizar el kernel de Linux

El kernel de Linux es el corazón del sistema operativo Linux. Se encarga de muchas tareas, incluida la gestión del hardware. En este capítulo aprenderás todo lo que necesitas saber sobre el kernel de Linux desde la perspectiva del examen RHCSA. De hecho, aprenderás incluso un poco más. Los temas tratados en este capítulo *no* están incluidos en los objetivos actuales del examen RHCSA, pero cualquier administrador Linux serio debe ser capaz de resolver problemas relacionados con el kernel, por lo que los abordo en este capítulo.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer todo este capítulo en detalle o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de conocimientos en estos temas, lee el capítulo completo. La Tabla 16-1 enumera los apartados principales de este capítulo y sus preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 16-1** Correspondencia entre secciones y preguntas del cuestionario «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Comprender el rol del kernel de Linux | 1–4 |
| Trabajar con módulos del kernel | 5–9 |
| Actualizar el kernel de Linux | 10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que1)**. ¿Qué provoca un *tainted kernel*? ^ch16que1a

- **a**. Un driver del kernel que no está disponible como driver de código abierto
- **b**. Un driver desarrollado para otro sistema operativo que ha sido portado a Linux
- **c**. Un driver que ha fallado
- **d**. Un driver no soportado

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que2)**. ¿Qué comando muestra los eventos del kernel desde el arranque? ^ch16que2a

- **a**. **`logger`**
- **b**. **`dmesg`**
- **c**. **`klogd`**
- **d**. **`journald`**

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que3)**. ¿Qué comando te permite averiguar la versión exacta del kernel que se está utilizando? ^ch16que3a

- **a**. **`uname -r`**
- **b**. **`uname -v`**
- **c**. **`procinfo -k`**
- **d**. **`procinfo -l`**

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que4)**. ¿Qué comando muestra la versión actual de RHEL que estás utilizando? ^ch16que4a

- **a**. **`uname -r`**
- **b**. **`cat /proc/rhel-version`**
- **c**. **`cat /etc/redhat-release`**
- **d**. **`uname -k`**

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que5)**. ¿Cuál es el nombre del proceso que ayuda al kernel a inicializar correctamente los dispositivos de hardware? ^ch16que5a

- **a**. **`systemd-udevd`**
- **b**. **`hwinit`**
- **c**. **`udev`**
- **d**. **`udevd`**

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que6)**. ¿Dónde encuentra el sistema las reglas predeterminadas que se utilizan para inicializar nuevos dispositivos de hardware? ^ch16que6a

- **a**. `/etc/udev/rules.d`
- **b**. `/usr/lib/udev/rules.d`
- **c**. `/usr/lib/udev.d/rules`
- **d**. `/etc/udev.d/rules`

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que7)**. ¿Qué comando debes usar para descargar de memoria un módulo del kernel, incluidas todas sus dependencias? ^ch16que7a

- **a**. **`rmmod`**
- **b**. **`insmod -r`**
- **c**. **`modprobe -r`**
- **d**. **`modprobe`**

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que8)**. ¿Qué comando te permite ver si se han cargado los módulos del kernel adecuados para el hardware de tu servidor? ^ch16que8a

- **a**. **`lsmod`**
- **b**. **`modprobe -l`**
- **c**. **`lspci -k`**
- **d**. **`lspci`**

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que9)**. ¿Dónde especificas un parámetro de módulo del kernel para hacerlo persistente? ^ch16que9a

- **a**. `/etc/modules.conf`
- **b**. `/etc/modprobe.conf`
- **c**. `/etc/modprobe.d/somefilename`
- **d**. `/usr/lib/modprobe.d/somefilename`

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que10)**. ¿Qué afirmaciones sobre la actualización del kernel *no* son ciertas? ^ch16que10a

- **a**. El comando **`dnf update kernel`** instalará un nuevo kernel y no lo actualizará.
- **b**. El comando **`dnf install kernel`** instalará un nuevo kernel y mantendrá el kernel antiguo.
- **c**. El paquete del kernel debe configurarse como un paquete protegido por **`dnf`** para garantizar que tras una actualización el kernel antiguo siga disponible.
- **d**. Después de instalar una nueva versión del kernel, debes ejecutar el comando **`grub2-mkconfig`** para modificar el menú de arranque de GRUB 2 de modo que muestre el kernel antiguo y el recién instalado.

---

## Temas fundamentales

## Comprender el rol del kernel de Linux

El kernel de Linux es el corazón del sistema operativo. Es la capa intermedia entre el usuario que trabaja con Linux desde un entorno de *shell* y el hardware disponible en el equipo donde trabaja dicho usuario. El `*[kernel](../Ap%C3%A9ndices/Glosario.md#^gloss119)*` gestiona las instrucciones de E/S que recibe del software y las traduce en instrucciones de procesamiento ejecutadas por la unidad central de procesamiento (CPU) y otro hardware del equipo. El kernel también se encarga de tareas esenciales del sistema operativo. Un ejemplo de ello es el planificador (*scheduler*), que garantiza que cualquier proceso iniciado en el sistema operativo sea atendido por la CPU.

### Comprender el uso de hilos del kernel y drivers

Las tareas del sistema operativo realizadas por el kernel se implementan mediante diferentes *kernel threads* (hilos del kernel). Los *kernel threads* se reconocen fácilmente con un comando como **`ps aux`**. Los nombres de los *kernel threads* aparecen entre corchetes (consulta el Ejemplo 16-1).

**Ejemplo 16-1** Listado de *kernel threads* con **`ps aux`**

```bash
[root@server1 ~]# ps aux | head -n 20
USER   PID %CPU %MEM    VSZ   RSS TTY    STAT START   TIME COMMAND
root   1  0.0   1.1  49488 40808 ?  Ss   Oct17   0:01 /usr/lib/
systemd/systemd --switched-root --system --deserialize=49 rhgb
root   2  0.0   0.0   0  0 ?   S     Oct17   0:00 [kthreadd]
root   3  0.0   0.0   0  0 ?   S     Oct17   0:00
[pool_workqueue_release]
root   4  0.0   0.0   0  0 ?   I<    Oct17   0:00 [kworker/R-rcu_gp]
root   5  0.0   0.0   0. 0 ?   I<    Oct17   0:00 [kworker/R-sync_wq]
root   6  0.0   0.0   0  0 ?   I<    Oct17   0:00
[kworker/R-slub_flushwq]
root   7  0.0   0.0   0  0 ?   I<    Oct17   0:00 [kworker/R-netns]
root  10  0.0   0.0   0  0 ?   I<    Oct17   0:00
[kworker/0:0H-events_highpri]
root  12  0.0   0.0   0  0 ?   I<    Oct17   0:00
[kworker/R-mm_percpu_wq]
root  14  0.0   0.0   0  0 ?   I     Oct17   0:00 [rcu_tasks_kthread]
root  15  0.0   0.0   0  0 ?   I     Oct17   0:00
[rcu_tasks_rude_kthread]
root  16  0.0   0.0   0  0 ?   I     Oct17   0:00
[rcu_tasks_trace_kthread]
root  17  0.0   0.0   0  0 ?   S     Oct17   0:00 [ksoftirqd/0]
root  18  0.0   0.0   0  0 ?   I     Oct17   0:00 [rcu_preempt]
root  19  0.0   0.0   0  0 ?   S     Oct17   0:00
[rcu_exp_par_gp_kthread_worker/0]
root  20  0.0   0.0   0  0 ?   S     Oct17   0:00
[rcu_exp_gp_kthread_worker]
root  21  0.0   0.0   0  0 ?   S     Oct17   0:00 [migration/0]
root  22  0.0   0.0   0  0 ?   S     Oct17   0:00 [cpuhp/0]
root  23  0.0   0.0   0  0 ?   S     Oct17   0:00 [cpuhp/1]
```

Otra tarea importante del kernel de Linux es la inicialización del hardware. Para garantizar que ese hardware pueda utilizarse, el kernel de Linux emplea *drivers* (controladores). Cada componente de hardware dispone de características específicas y, para utilizarlas, debe cargarse un *driver*. El kernel de Linux es modular y los *drivers* se cargan como módulos del kernel, algo que estudiarás más adelante en este capítulo.

En algunos casos, la disponibilidad de *drivers* supone un problema porque los fabricantes de hardware no siempre están dispuestos a proporcionar *drivers* de código abierto que puedan integrarse bien con el kernel de Linux. Esto puede dar lugar a un *driver* que no ofrezca toda la funcionalidad que proporciona el hardware.

Si un fabricante no está dispuesto a ofrecer *drivers* de código abierto, una alternativa es trabajar con *drivers* de código cerrado. Aunque permiten utilizar el hardware en Linux, no es la solución ideal. Dado que un *driver* ejecuta instrucciones privilegiadas dentro del espacio del kernel (*kernel space*), un *driver* que funcione mal puede provocar el colapso de todo el kernel. Si esto ocurre con un *driver* de código abierto, la comunidad del kernel de Linux puede ayudar a depurar el problema y garantizar su corrección. Si ocurre con un *driver* de código cerrado, la comunidad del kernel de Linux no puede hacer nada. Sin embargo, un *driver* propietario puede dar acceso a funciones que no ofrece su equivalente de código abierto.

Para facilitar la detección de si un kernel está utilizando *drivers* de código cerrado, se emplea el concepto de *tainted kernel* (kernel contaminado). Un `*[tainted kernel](../Ap%C3%A9ndices/Glosario.md#^gloss258)*` es un kernel que contiene *drivers* de código cerrado. El concepto de *tainted kernel* ayuda en la resolución de problemas de *drivers*. Si tu kernel de RHEL aparece como *tainted*, el soporte de Red Hat puede identificarlo como un *tainted kernel* y reconocer qué *driver* lo está contaminando. Para solucionar el problema, Red Hat podría pedirte que retires el *driver* que convierte el kernel en un *tainted kernel*.

### Analizar lo que está haciendo el kernel

Para ayudar a analizar lo que está haciendo el kernel, los sistemas operativos Linux ofrecen algunas herramientas:

> [!important] Tema clave

- La utilidad **`dmesg`**
- El sistema de archivos `/proc`
- La utilidad **`uname`**

La primera utilidad que debes considerar si necesitas información detallada sobre la actividad del kernel es `*[dmesg](../Ap%C3%A9ndices/Glosario.md#^gloss060)*`. Esta utilidad muestra el contenido del *ring buffer* del kernel, un área de memoria donde el kernel de Linux conserva sus mensajes de registro recientes. Un método alternativo para acceder a la misma información del *ring buffer* del kernel es el comando **`journalctl --dmesg`**, que equivale a **`journalctl -k`**. En el Ejemplo 16-2 puedes ver una parte del resultado del comando **`dmesg`**.

**Ejemplo 16-2** Análisis de la actividad del kernel mediante **`dmesg`**

```text
[   14.157748] usbcore: registered new interface driver uvcvideo
[   14.796919] ISO 9660 Extensions: Microsoft Joliet Level 3
[   14.797023] ISO 9660 Extensions: RRIP_1991A
[   14.801933] XFS (nvme0n1p2): Mounting V5 Filesystem
291123b1-1661-45d0-a4ff-92a74327abbe
[   14.806027] XFS (nvme0n1p2): Ending clean mount
[   15.051736] block nvme0n1: No UUID available providing old NGUID
[   15.122313] NET: Registered PF_QIPCRTR protocol family
[   15.271308] Warning: Unmaintained driver is detected: ip_set
[   15.420227] e1000e 0000:02:00.0 ens160: NIC Link is Up 1000 Mbps
Full Duplex, Flow Control: None
[   15.942570] block dm-0: the capability attribute has been
deprecated.
[   16.421123] PEFILE: Unsigned PE binary
[   16.767311] rfkill: input handler disabled
[   28.496788] rfkill: input handler enabled
[   29.542470] rfkill: input handler disabled
[   30.817638] input: VMware DnD UInput pointer as /devices/virtual/
input/input8
[18202.762763] e1000e 0000:02:00.0 ens160: NIC Link is Down
[18207.862909] e1000e 0000:02:00.0 ens160: NIC Link is Up 1000 Mbps
Full Duplex, Flow Control: None
[34746.293059] evm: overlay not supported
```

En la salida de **`dmesg`**, se muestran todos los mensajes relacionados con el kernel. Cada mensaje comienza con un indicador de tiempo que señala en qué segundo exacto se registró el evento. Este indicador de tiempo es relativo al arranque del kernel, lo que te permite ver exactamente cuántos segundos han pasado entre el inicio del kernel y un evento concreto. (Ten en cuenta que los comandos **`journalctl -k`** y **`journalctl --dmesg`** muestran la hora del reloj del sistema, en lugar del tiempo relativo al arranque del kernel). Este indicador temporal ofrece una referencia clara de qué ha ocurrido y en qué momento.

Otra fuente valiosa de información es el sistema de archivos `/proc`. El sistema de archivos `*[/proc](../Ap%C3%A9ndices/Glosario.md#^gloss189)*` es una interfaz hacia el kernel de Linux y contiene archivos con información de estado detallada sobre lo que está ocurriendo en tu servidor. Muchas de las herramientas de rendimiento consultan el sistema de archivos `/proc` para obtener más información.

Como administrador, verás que algunos archivos de `/proc` suelen ser muy legibles y contienen información de estado sobre la CPU, la memoria, los montajes y más. Echa un vistazo, por ejemplo, a `/proc/meminfo`, que ofrece información detallada sobre cada segmento de memoria y lo que ocurre exactamente en ellos.

Una última fuente útil de información es el comando **`uname`**. Este comando proporciona distintos tipos de información sobre tu sistema operativo. Escribe, por ejemplo, **`uname -a`** para obtener una vista general de todos los parámetros relevantes o **`uname -r`** para ver qué versión del kernel se está utilizando actualmente. Esta información también aparece al usar el comando **`hostnamectl status`**, que además muestra datos adicionales muy útiles (consulta el Ejemplo 16-3).

> [!tip] Consejo
> En algunas ocasiones, es posible que necesites conocer información específica sobre la versión de RHEL que estás utilizando. Para obtener esa información, ejecuta el comando **`cat /etc/redhat-release`** y revisa su salida; te indicará qué versión de Red Hat estás usando y qué nivel de actualización está aplicado.

**Ejemplo 16-3** Obtención de más información sobre el sistema

```bash
[root@server1 ~]# hostnamectl status
Static hostname: server2.example.com
       Icon name: computer-vm
         Chassis: vm
      Machine ID: 0104ea2eb84d433e8f612e383a0c0f3c
         Boot ID: 0b7400b1723745888c84f426fa936580
    Product UUID: 63a44d56-9f42-8654-65fe-7fac0bb275e2
    AF_VSOCK CID: 196244962
  Virtualization: vmware
Operating System: Red Hat Enterprise Linux 10.0 (Coughlan)
     CPE OS Name: cpe:/o:redhat:enterprise_linux:10::baseos
          Kernel: Linux 6.12.0-55.9.1.el10_0.aarch64
    Architecture: arm64
 Hardware Vendor: VMware, Inc.
  Hardware Model: VMware20,1
 Hardware Serial: 86549F4263A44D56
Firmware Version: VMW201.00V.24006586.BA64.2406042154
   Firmware Date: Tue 2024-06-04
    Firmware Age: 1y 4month 2w
```

## Trabajo con módulos del kernel

En los primeros tiempos de Linux, los kernels debían compilarse para incluir todos los controladores necesarios para dar soporte al hardware del equipo. También era necesario compilar dentro del kernel otras funcionalidades específicas. Desde el lanzamiento del kernel Linux 2.0 en 1996, los kernels ya no se compilan de forma monolítica, sino modular. Un kernel modular consiste en un núcleo relativamente pequeño y proporciona soporte de controladores mediante `*[módulos](../Ap%C3%A9ndices/Glosario.md#^gloss141)*` que se cargan cuando se requieren. Los kernels modulares son muy eficientes porque incluyen únicamente los módulos que realmente se necesitan.

> [!tip] Consejo
> Un módulo del kernel implementa una funcionalidad específica del kernel. Los módulos del kernel se utilizan para cargar controladores que permiten una comunicación adecuada con los dispositivos de hardware, pero no se limitan únicamente a cargar controladores de hardware. Por ejemplo, el soporte de sistemas de archivos se carga como módulos. Otras características del kernel también pueden cargarse como módulos.

### Comprensión de la inicialización del hardware

La carga de controladores es un proceso automatizado que funciona a grandes rasgos de la siguiente manera:

1. Durante el arranque, el kernel sondea el hardware disponible.
2. Al detectar un componente de hardware, el proceso **systemd-udevd** se encarga de cargar el controlador apropiado y hacer que el dispositivo de hardware esté disponible.
3. Para decidir cómo se inicializan los dispositivos, **systemd-udevd** lee los archivos de reglas en `/usr/lib/udev/rules.d`. Estos son archivos de reglas proporcionados por el sistema que no deben modificarse.
4. Después de procesar los archivos de reglas udev proporcionados por el sistema, **systemd-udevd** acude al directorio `/etc/udev/rules.d` para leer las reglas personalizadas, si existen.
5. Como resultado, los módulos del kernel necesarios se cargan automáticamente, y el estado sobre los módulos del kernel y el hardware asociado se escribe en el sistema de archivos `sysfs`, que está montado en el directorio `/sys`. El kernel Linux utiliza este pseudo sistema de archivos para realizar el seguimiento de la configuración relacionada con el hardware.

El proceso **systemd-udevd** no es un proceso de una sola ejecución; supervisa continuamente la conexión y desconexión de nuevos dispositivos de hardware. Para hacerte una idea de cómo funciona este proceso, puedes ejecutar, trabajando como `root`, el comando **`udevadm monitor`**. Este comando lista todos los eventos que se procesan al activar nuevos dispositivos de hardware. Por ejemplo, si conectas un dispositivo USB mientras este comando está activo, puedes ver exactamente qué está ocurriendo. Pulsa `Ctrl-C` para cerrar la salida de **`udevadm monitor`**.

El Ejemplo 16-4 muestra la salida del comando **`udevadm monitor`**. En este comando puedes ver cómo el kernel y `systemd-udevd`, trabajando juntos, descubren automáticamente las características ofrecidas por el hardware. Cada fase del sondeo de hardware concluye con la creación de un archivo en el sistema de archivos `/sys`. Una vez que el hardware se ha inicializado por completo, también puedes ver que se cargan algunos módulos del kernel.

> [!note] Nota
> Aunque resulta útil conocerla, la inicialización del hardware no está incluida en los objetivos actuales del examen RHCSA.

**Ejemplo 16-4** Salida del comando **`udevadm monitor`**

```bash
[root@server2 ~]# udevadm monitor
monitor will print the received events for:
UDEV - the event which udev sends out after rule processing
KERNEL - the kernel uevent

KERNEL[33223.072813] add      /devices/pci0000:00/0000:00:16.0/0000
:0a:00.0/usb2/2-1 (usb)
KERNEL[33223.075102] add      /devices/pci0000:00/0000:00:16.0/0000
:0a:00.0/usb2/2-1/2-1:1.0 (usb)
KERNEL[33223.075180] bind     /devices/pci0000:00/0000:00:16.0/0000
:0a:00.0/usb2/2-1 (usb)
UDEV  [33223.087376] add      /devices/pci0000:00/0000:00:16.0/0000
:0a:00.0/usb2/2-1 (usb)
KERNEL[33223.094052] add      /devices/virtual/workqueue/scsi_tmf_30
(workqueue)
KERNEL[33223.094146] add      /devices/pci0000:00/0000:00:16.0/0000
:0a:00.0/usb2/2-1/2-1:1.0/host30 (scsi)
KERNEL[33223.094155] add      /devices/pci0000:00/0000:00:16.0/0000
:0a:00.0/usb2/2-1/2-1:1.0/host30/scsi_host/host30 (scsi_host)
KERNEL[33223.094166] bind     /devices/pci0000:00/0000:00:16.0/0000
:0a:00.0/usb2/2-1/2-1:1.0 (usb)
KERNEL[33223.094174] add      /bus/usb/drivers/usb-storage (drivers)
KERNEL[33223.094179] add      /module/usb_storage (module)
UDEV  [33223.094902] add      /devices/virtual/workqueue/scsi_tmf_30
(workqueue)
UDEV  [33223.095399] add      /bus/usb/drivers/usb-storage (drivers)
UDEV  [33223.096863] add      /module/usb_storage (module)
KERNEL[33223.096996] add      /bus/usb/drivers/uas (drivers)
UDEV  [33223.097259] add      /bus/usb/drivers/uas (drivers)
KERNEL[33223.097292] add      /module/uas (module)
UDEV  [33223.097480] add      /module/uas (module)
...
KERNEL[132409.381930] add     /module/fat (module)
KERNEL[132409.381951] add     /kernel/slab/fat_cache (slab)
KERNEL[132409.381958] add     /kernel/slab/fat_inode_cache (slab)
KERNEL[132409.381964] add     /module/vfat (module)
UDEV [132409.385090]  add     /module/fat (module)
UDEV [132409.385107]  add     /kernel/slab/fat_cache (slab)
UDEV [132409.385113]  add     /kernel/slab/fat_inode_cache (slab)
UDEV [132409.386110]  add     /module/vfat (module)
```

### Gestión de módulos del kernel

Normalmente, los módulos del kernel Linux se cargan de forma automática para los dispositivos que los necesitan, pero en raras ocasiones tendrás que cargar manualmente los módulos del kernel adecuados. Se utilizan unos cuantos comandos para la gestión manual de los módulos del kernel. La Tabla 16-2 ofrece una visión general.

Un método alternativo para personalizar la carga de módulos del kernel es a través del directorio `/etc/modules-load.d`. En este directorio puedes crear archivos para cargar automáticamente módulos que no hayan sido cargados ya mediante el método de `systemd-udevd`. Para los módulos predeterminados que siempre deben cargarse, este directorio tiene un equivalente en `/usr/lib/modules-load.d`.

> [!important] Tema clave

**Tabla 16-2** Resumen de gestión de módulos del kernel Linux

| Comando | Uso |
| --- | --- |
| **`lsmod`** | Lista los módulos del kernel cargados actualmente |
| **`modinfo`** | Muestra información sobre módulos del kernel |
| **`modprobe`** | Carga módulos del kernel, incluidas todas sus dependencias |
| **`modprobe -r`** | Descarga módulos del kernel, teniendo en cuenta las dependencias de los módulos del kernel |

El primer comando que se utiliza al trabajar con módulos del kernel es **`lsmod`**. Este comando lista todos los módulos del kernel que se están utilizando actualmente, incluidos los módulos por los que es utilizado ese módulo específico. El Ejemplo 16-5 muestra la salida de las primeras 10 líneas del comando **`lsmod`**.

**Ejemplo 16-5** Listado de módulos cargados con **`lsmod`**

```bash
[root@server1 ~]# lsmod | head
Module                   Size    Used by
nls_utf8                16384          1
isofs                   45056          1
fuse                   126976          3
rfcomm                  90112          6
xt_CHECKSUM             16384          1
ipt_MASQUERADE          16384          1
xt_conntrack            16384          1
ipt_REJECT              16384          1
nft_counter             16384         16
```

> [!tip] Consejo
> Muchos comandos de Linux muestran su salida en diferentes columnas y no siempre queda claro qué columna se usa para mostrar cada tipo de información. La mayoría de estos comandos tienen una línea de cabecera en la primera línea de salida del comando. Por tanto, si no estás seguro de lo que estás viendo en la salida de cualquier comando, canaliza la salida del comando a través de **`head`** para ver si existe una cabecera, o canaliza la salida del comando a **`less`**, lo que te permite desplazarte fácilmente hasta la primera línea de la salida del comando.

Si quieres obtener más información sobre un módulo del kernel específico, puedes usar el comando **`modinfo`**. Este comando proporciona información completa sobre módulos del kernel específicos, incluidas dos secciones interesantes: el *alias* y los *parms*. Un *alias* de módulo es otro nombre que también puede utilizarse para hacer referencia al módulo. Las líneas `parm` hacen referencia a parámetros que se pueden establecer al cargar el módulo. (En la sección «Gestión de parámetros de módulos del kernel», más adelante en este capítulo, aprenderás a trabajar con los parámetros de los módulos del kernel). El Ejemplo 16-6 muestra una salida parcial del comando **`modinfo e1000`**.

**Ejemplo 16-6** Visualización de información de un módulo con **`modinfo`**

```bash
[root@server1 ~]# modinfo e1000
filename:        /lib/modules/6.12.0-55.9.1.el10_0.aarch64/kernel/
drivers/net/ethernet/intel/e1000/e1000.ko.xz
license:         GPL v2
description:     Intel(R) PRO/1000 Network Driver
rhelversion:     10.0
srcversion:      AD19992543896A4B722048B
alias:           pci:v00008086d00002E6Esv*sd*bc*sc*i*
…
depends:
intree:          Y
name:            e1000
vermagic:        6.12.0-55.9.1.el10_0.aarch64 SMP preempt mod_unload
modversions aarch64
sig_id:          PKCS#7
signer:          Red Hat Enterprise Linux kernel signing key
sig_key:         5E:E7:00:B3:5E:73:1A:86:88:13:77:3F:F4:C3:68:93:47:B1
:1E:41
sig_hashalgo:    sha256
signature:       30:DC:B1:B1:75:70:4B:4C:AF:42:71:FA:97:52:B4:FD:4
3:C8:49:87:
...51:78:50:9F
parm:            TxDescriptors:Number of transmit descriptors
(array of int)
parm:            RxDescriptors:Number of receive descriptors
(array of int)
parm:            Speed:Speed setting (array of int)
parm:            Duplex:Duplex setting (array of int)
parm:            AutoNeg:Advertised auto-negotiation setting
(array of int)
parm:            FlowControl:Flow Control setting (array of int)
parm:            XsumRX:Disable or enable Receive Checksum offload
(array of int)
parm:            TxIntDelay:Transmit Interrupt Delay (array of int)
parm:            TxAbsIntDelay:Transmit Absolute Interrupt Delay
(array of int)
parm:            RxIntDelay:Receive Interrupt Delay (array of int)
parm:            RxAbsIntDelay:Receive Absolute Interrupt Delay
(array of int)
parm:            InterruptThrottleRate:Interrupt Throttling Rate
(array of int)
parm:            SmartPowerDownEnable:Enable PHY smart power down
(array of int)
parm:            copybreak:Maximum size of packet that is copied to a
new buffer on receive (uint)
parm:            debug:Debug level (0=none,...,16=all) (int)
```

Para cargar y descargar módulos manualmente, puedes utilizar los comandos **`modprobe`** y **`modprobe -r`**. En versiones anteriores de Linux, es posible que hayas utilizado los comandos **`insmod`** y **`rmmod`**. Ya no debes usar esos comandos porque no cargan las dependencias de los módulos del kernel. En el Ejercicio 16-1 aprenderás a gestionar módulos del kernel mediante los comandos **`modprobe`** y **`modprobe -r`**.

> [!example] Ejercicio 16-1: Gestión de módulos del kernel desde la línea de comandos
> 1. Abre una *shell* de `root` y escribe **`lsmod | less`**. Esto muestra todos los módulos del kernel cargados actualmente.
> 2. Escribe **`modprobe vfat`** para cargar el módulo del kernel `vfat`.
> 3. Verifica que el módulo esté cargado usando el comando **`lsmod | grep vfat`**. Puedes ver que el módulo está cargado, así como algunas de sus dependencias.
> 4. Escribe **`modinfo vfat`** para obtener información sobre el módulo del kernel `vfat`. Observa que no tiene ningún parámetro.
> 5. Escribe **`modprobe -r xfs`** para intentar descargar el módulo del kernel `xfs`. Observa que recibes un mensaje de error porque el módulo del kernel está actualmente en uso.

### Comprobación de la disponibilidad de controladores para dispositivos de hardware

En los servidores Linux modernos, hay compatibilidad con muchos dispositivos de hardware. En ocasiones, podrías encontrarte con que algunos dispositivos no funcionan correctamente porque sus módulos no están cargados en ese momento. La mejor forma de averiguar si ese es el caso de tu hardware es mediante el comando **`lspci`**. Si se utiliza sin argumentos, muestra todos los dispositivos de hardware que se han detectado en el bus PCI. Un argumento útil es **`-k`**, que lista todos los módulos del kernel que se utilizan para los dispositivos PCI detectados. El Ejemplo 16-7 muestra una salida de ejemplo del comando **`lspci -k`**.

**Ejemplo 16-7** Comprobación de la disponibilidad de módulos del kernel

```bash
[root@server1 ~]# lspci -k | head
00:00.0 Host bridge: VMware Device 1976 (rev 01)
        Subsystem: VMware Device 1976
00:00.7 System peripheral: VMware Virtual Machine Communication
Interface (rev 10)
       Subsystem: VMware Virtual Machine Communication Interface
       Kernel driver in use: vmw_vmci
       Kernel modules: vmw_vmci
00:0f.0 VGA compatible controller: VMware SVGA II Adapter (Fusion)
       Subsystem: VMware SVGA II Adapter (Fusion)
       Kernel driver in use: vmwgfx
       Kernel modules: vmwgfx
00:11.0 PCI bridge: VMware PCI bridge (rev 02)
       Subsystem: VMware PCI bridge
```

Si descubres que se detectaron dispositivos PCI para los cuales no se pudo cargar ningún módulo del kernel, probablemente estés tratando con un dispositivo no soportado. Puedes intentar buscar un módulo del kernel de código cerrado, pero debes tener en cuenta que hacerlo podría poner en peligro la estabilidad de tu kernel. Un enfoque mucho mejor es comprobar con tu proveedor de hardware que Linux sea totalmente compatible antes de adquirir un hardware específico.

### Gestión de parámetros de módulos del kernel

En ocasiones, es posible que quieras cargar módulos del kernel con parámetros específicos. Para hacerlo, primero debes averiguar qué parámetro quieres usar. Una vez encontrado el parámetro que deseas utilizar, puedes cargarlo manualmente especificando el nombre del parámetro seguido del valor que quieres asignar. Para convertir esto en un procedimiento automatizado, puedes crear un archivo en el directorio `/etc/modprobe.d`, donde se cargará el módulo incluyendo el parámetro que deseas que se cargue. En el Ejercicio 16-2 verás cómo hacerlo utilizando el módulo del kernel `cdrom`.

> [!example] Ejercicio 16-2: Carga de módulos del kernel con parámetros
> 1. Escribe **`lsmod | grep cdrom`**. Si has utilizado la unidad óptica de tu equipo, este módulo debería estar cargado y debería indicar que es utilizado por el módulo `sr_mod`.
> 2. Escribe **`modprobe -r cdrom`**. Esto no funcionará porque el módulo está siendo utilizado por el módulo `sr_mod`.
> 3. Escribe **`modprobe -r sr_mod; modprobe -r cdrom`**. Esto debería descargar ambos módulos, pero lo más probable es que falle. (No fallará si actualmente no hay ningún dispositivo óptico montado).
> 4. Escribe **`umount /dev/sr0`** para desmontar el sistema de archivos `cdrom` montado y utiliza **`modprobe -r sr_mod`**. Ahora debería funcionar.
> 5. Escribe **`modinfo cdrom`**. Esto muestra información sobre el módulo `cdrom`, incluidos los parámetros que admite. Uno de ellos es el parámetro **`debug`**, que admite un valor booleano.
> 6. Escribe **`modprobe cdrom debug=1`**. Esto carga el módulo `cdrom` con el parámetro **`debug`** activado.
> 7. Escribe **`dmesg`**. En algunos módulos del kernel, la información de carga se escribe en el búfer circular del kernel, que se puede mostrar mediante el comando **`dmesg`**. Lamentablemente, este no es el caso del módulo del kernel `cdrom`.
> 8. Crea un archivo con el nombre `/etc/modprobe.d/cdrom.conf` y dale el siguiente contenido:
>   Esto habilita el parámetro cada vez que se carga el módulo del kernel `cdrom`.
>   ```text
>   options cdrom debug=1
>   ```

## Actualización del kernel Linux

De vez en cuando, necesitarás actualizar el kernel Linux. Cuando actualizas el kernel Linux, se instala una nueva versión del kernel y se utiliza como kernel predeterminado. Sin embargo, la versión anterior del archivo del kernel seguirá estando disponible. Esta disponibilidad garantiza que tu equipo pueda seguir arrancando si el nuevo kernel incluye alguna funcionalidad no soportada. Para instalar una nueva versión del kernel, puedes utilizar el comando **`dnf upgrade kernel`**. El comando **`dnf install kernel`** también funciona. Ambos comandos instalan el nuevo kernel junto al kernel anterior.

Los archivos del kernel correspondientes a los últimos cuatro kernels que hayas instalado en tu servidor se conservarán en el directorio `/boot`. El *bootloader* GRUB 2 detecta automáticamente todos los kernels que encuentra en este directorio. En consecuencia, puedes seleccionar una versión de kernel anterior durante el arranque, lo cual resulta útil si el kernel recién instalado no arranca correctamente.

## Resumen

En este capítulo has aprendido a trabajar con el kernel Linux. Has aprendido que el kernel Linux es modular y por qué es importante trabajar con módulos del kernel. También has aprendido a gestionar módulos del kernel y cómo se gestionan automáticamente los módulos del kernel al trabajar con nuevo hardware.

---

## Tareas de preparación para el examen

Como se mencionó en la sección «Cómo usar este libro» de la Introducción, dispones de varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 16-3 enumera una referencia para estos temas clave y el número de página en el que se encuentra cada uno.

> [!important] Tema clave

**Tabla 16-3** Temas clave del Capítulo 16

| Elemento de tema clave | Descripción |
| --- | --- |
| Lista | Resumen de herramientas relacionadas con el kernel |
| Tabla 16-2 | Resumen de gestión de módulos del kernel Linux |

## Completar tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de respuestas de las tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completadas para que compruebes tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[kernel](../Ap%C3%A9ndices/Glosario.md#^gloss119)

[tainted kernel](../Ap%C3%A9ndices/Glosario.md#^gloss258)

[**`dmesg`**](../Ap%C3%A9ndices/Glosario.md#^gloss060)

[`/proc`](../Ap%C3%A9ndices/Glosario.md#^gloss189)

[módulo](../Ap%C3%A9ndices/Glosario.md#^gloss141)

## Preguntas de repaso

Las preguntas siguientes tienen como objetivo ayudarte a poner a prueba tu conocimiento de conceptos y terminología, así como la amplitud de tus conocimientos. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que-R1)**. ¿Qué comando muestra la versión actual del kernel que se está utilizando en tu equipo? ^ch16que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que-R2)**. ¿Dónde encuentras la información de la versión actual de tu instalación de RHEL? ^ch16que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que-R3)**. ¿Qué comando muestra una lista de los módulos del kernel que están cargados actualmente? ^ch16que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que-R4)**. ¿Qué comando te permite descubrir los parámetros de un módulo del kernel? ^ch16que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que-R5)**. ¿Cómo se descarga un módulo del kernel? ^ch16que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que-R6)**. ¿Qué puedes hacer si recibes un mensaje de error al intentar descargar un módulo del kernel? ^ch16que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que-R7)**. ¿Cómo averiguas qué parámetros de un módulo del kernel son compatibles? ^ch16que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que-R8)**. ¿Dónde especificas los parámetros de módulos del kernel que deben utilizarse de forma persistente? ^ch16que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que-R9)**. Suponiendo que el módulo `cdrom` tiene un parámetro **`debug`**, que debe establecerse en `1` para habilitar el modo de depuración, ¿qué línea incluirías en el archivo que cargará automáticamente ese módulo? ^ch16que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch16que-R10)**. ¿Cómo se instala una nueva versión del kernel? ^ch16que-R10a

---

## Laboratorio de fin de capítulo

En el laboratorio de fin de capítulo instalarás una nueva versión del kernel y trabajarás con módulos del kernel.

## Laboratorio 16.1

1. Averigua si hay disponible una nueva versión del kernel. De ser así, instálala y reinicia el equipo para que se utilice.
2. Utiliza el comando adecuado para mostrar los eventos recientes que ha registrado el kernel.
3. Localiza el módulo del kernel que utiliza tu tarjeta de red. Averigua si tiene opciones. Intenta cargar manualmente una de estas opciones del módulo del kernel; si tiene éxito, toma las medidas necesarias para cargar esta opción de forma persistente.

---

[← Cap. 15](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/15%20-%20Gesti%C3%B3n%20de%20Vol%C3%BAmenes%20L%C3%B3gicos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 17 →](17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque.md)
