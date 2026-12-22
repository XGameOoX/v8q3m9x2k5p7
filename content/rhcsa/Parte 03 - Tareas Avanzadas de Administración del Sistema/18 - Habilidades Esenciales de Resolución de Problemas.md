---
title: "Capítulo 18: Habilidades Esenciales de Resolución de Problemas"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 03 - Tareas Avanzadas de Administración del Sistema"
chapter: 18
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - troubleshooting
  - rescate
---

# Capítulo 18: Habilidades Esenciales de Resolución de Problemas

[← Cap. 17](17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 19 →](19%20-%20Introducci%C3%B3n%20a%20la%20Automatizaci%C3%B3n%20con%20Bash%20Shell%20Scripting.md)

En este capítulo se tratan los siguientes temas:

- Comprensión del procedimiento de arranque de RHEL 10
- Paso de argumentos de arranque al kernel
- Uso de un disco de rescate
- Resolución de problemas comunes

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Arrancar sistemas manualmente en diferentes *targets*
- Interrumpir el proceso de arranque para obtener acceso a un sistema

En el [Capítulo 17](17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque.md), «[Gestión y comprensión del procedimiento de arranque](17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque.md)», aprendiste cómo arranca un servidor RHEL 10 y qué papel desempeñan el *bootloader* GRUB 2 y Systemd en ese proceso. En este capítulo aprenderás qué puedes hacer cuando ocurren problemas comunes durante el arranque de tu servidor. Este capítulo enseña enfoques generales que ayudan a solucionar algunos de los problemas más habituales que pueden surgir al iniciar el sistema. Asegúrate de dominar bien los temas tratados en este capítulo; ¡podrían salvarte la vida (profesional) algún día!

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer todo este capítulo en profundidad o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de conocimientos respecto a los temas, lee el capítulo completo. La Tabla 18-1 enumera los encabezados principales de este capítulo y las preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes consultar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 18-1** Correspondencia entre secciones y preguntas de «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Comprensión del procedimiento de arranque de RHEL 10 | 1 |
| Paso de argumentos de arranque al kernel | 2–6 |
| Uso de un disco de rescate | 7 |
| Resolución de problemas comunes | 8–10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que1)**. ¿Cuál de los siguientes elementos ocurre primero en el procedimiento de arranque de Red Hat Enterprise Linux 10? ^ch18que1a

- **a**. Systemd
- **b**. Kernel
- **c**. GRUB 2
- **d**. Initramfs

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que2)**. Acabas de introducir un argumento del kernel en el *prompt* de arranque de GRUB 2. ¿Qué tecla(s) debes pulsar para iniciar con este argumento de arranque? ^ch18que2a

- **a**. ZZ
- **b**. Ctrl-X
- **c**. Esc
- **d**. Enter

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que3)**. Tu *initramfs* parece defectuoso y no puede inicializar los volúmenes LVM de tu disco. ¿Qué archivo de configuración deberías revisar para comprobar las opciones utilizadas? ^ch18que3a

- **a**. `/etc/dracut.d/dracut.conf`
- **b**. `/etc/dracut.conf`
- **c**. `/etc/sysconfig/dracut`
- **d**. `/etc/mkinitrd.conf`

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que4)**. No tienes la contraseña de root y deseas restablecerla. ¿Qué argumento del kernel ofrece la forma recomendada de restablecerla? ^ch18que4a

- **a**. **`init=/bin/bash`**
- **b**. **`init=/bin/sh`**
- **c**. **`systemd.unit=emergency.target`**
- **d**. **`rd.break`**

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que5)**. Quieres ver exactamente qué está ocurriendo durante el arranque del sistema. ¿Qué dos opciones de arranque debes eliminar en el *prompt* de arranque de GRUB 2? (Elige dos.) ^ch18que5a

- **a**. **`rhgb`**
- **b**. **`logo`**
- **c**. **`quiet`**
- **d**. **`silent`**

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que6)**. Quieres entrar en el modo de resolución de problemas más minimalista en el que se carguen la menor cantidad posible de servicios. ¿Qué argumento de arranque debes utilizar? ^ch18que6a

- **a**. **`systemd.unit=break.target`**
- **b**. **`systemd.unit=emergency.target`**
- **c**. **`systemd.unit=rescue.target`**
- **d**. **`1`**

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que7)**. ¿Cuál de las siguientes situaciones solo puede resolverse utilizando un disco de rescate? ^ch18que7a

- **a**. El kernel deja de cargarse.
- **b**. El *initramfs* deja de cargarse.
- **c**. Nunca llegas a ver el *prompt* de arranque de GRUB 2.
- **d**. Se te solicita introducir la contraseña de root para entrar en modo de mantenimiento.

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que8)**. Has entrado en un modo de resolución de problemas y el acceso al disco es de solo lectura. ¿Qué debes hacer? ^ch18que8a

- **a**. Reiniciar el modo de resolución de problemas y pasar la opción de arranque **`rw`** al kernel.
- **b**. Usar el argumento de arranque **`rd.break`** para iniciar manualmente en el modo *initramfs*.
- **c**. Usar **`mount -o remount,rw /`**
- **d**. Usar **`mount /`**

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que9)**. Tu servidor muestra únicamente un cursor parpadeante al arrancar. No aparece ningún menú de GRUB 2. ¿Cuál es el primer paso para diagnosticar y resolver este problema? ^ch18que9a

- **a**. Desde un disco de rescate, probar la opción **Boot from local disk**.
- **b**. Iniciar un entorno de rescate y reinstalar GRUB.
- **c**. Iniciar un entorno de rescate y volver a crear el *initramfs*.
- **d**. Usar el argumento de arranque **`rd.break`**.

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que10)**. Después de restablecer la contraseña de root desde un entorno iniciado con el argumento de arranque del kernel **`init=/bin/bash`**, ¿cómo puedes reiniciar el sistema con normalidad? ^ch18que10a

- **a**. **`reboot`**
- **b**. **`systemctl isolate multi-user.target`**
- **c**. **`exec /usr/lib/systemd/system`**
- **d**. **`exit`**

---

## Temas fundamentales

## Comprensión del procedimiento de arranque de RHEL 10

Para solucionar problemas de arranque, debes comprender bien el procedimiento de inicio del sistema. Si ocurre un problema durante el arranque, necesitas ser capaz de identificar en qué fase del procedimiento se produce para poder elegir la herramienta adecuada que permita resolverlo.

Los siguientes pasos resumen cómo se desarrolla el procedimiento de arranque en Linux:

> [!important] Tema clave

1. **Ejecución del POST:** Se enciende la máquina. Desde el *firmware* del sistema, que puede ser el moderno Unified Extended Firmware Interface (UEFI) o el clásico Basic Input/Output System (BIOS), se ejecuta la autocomprobación de encendido (*Power-On Self-Test*, POST) y se inicializa el hardware necesario para iniciar el sistema.
2. **Selección del dispositivo de arranque:** Ya sea desde el *firmware* de arranque UEFI o desde la BIOS, se localiza un dispositivo arrancable.
3. **Carga del *bootloader*:** Desde el dispositivo arrancable se localiza un *bootloader* (gestor de arranque). En RHEL, normalmente se trata de GRUB 2.
4. **Carga del kernel:** El *bootloader* puede presentar un menú de arranque al usuario o estar configurado para iniciar automáticamente un sistema operativo predeterminado. Para cargar Linux, el kernel se carga junto con el *initramfs*. El *[`initramfs`](../Ap%C3%A9ndices/Glosario.md#^gloss105)* contiene módulos del kernel para todo el hardware necesario para arrancar, así como los scripts iniciales requeridos para pasar a la siguiente etapa del arranque. En RHEL 10, el *initramfs* contiene un sistema operativo completo (que puede utilizarse para tareas de resolución de problemas).
5. **Inicio de `/sbin/init`:** Una vez que el kernel se carga en memoria, se carga el primero de todos los procesos, aunque todavía desde el *initramfs*. Este es el proceso `/sbin/init`, que en RHEL está enlazado a Systemd. También se carga el *daemon* **`systemd-udevd`** para encargarse de la inicialización adicional del hardware. Todo esto sigue ocurriendo desde la imagen *initramfs*.
6. **Procesamiento de `initrd.target`:** El proceso Systemd ejecuta todas las *units* de `initrd.target`, lo que prepara un entorno operativo mínimo donde el sistema de archivos raíz del disco se monta en el directorio `/sysroot`. En este punto, ya se ha cargado lo suficiente como para ceder el control a la instalación del sistema almacenada en el disco duro.
7. **Cambio al sistema de archivos raíz:** El sistema cambia al sistema de archivos raíz ubicado en el disco y, llegado a este punto, también puede cargar el proceso Systemd desde el disco.
8. **Ejecución del *target* predeterminado:** Systemd busca el *target* predeterminado a ejecutar e inicia todas sus *units*. Durante este proceso se muestra una pantalla de inicio de sesión y el usuario puede autenticarse. Ten en cuenta que el *prompt* de inicio de sesión puede aparecer antes de que todos los archivos *unit* de Systemd se hayan cargado correctamente. Por lo tanto, ver un *prompt* de inicio de sesión no significa necesariamente que tu servidor ya esté completamente operativo; es posible que todavía se estén cargando servicios en segundo plano.

En cada una de las fases enumeradas pueden surgir fallos debido a una configuración incorrecta u otros problemas. La Tabla 18-2 resume dónde se configura cada fase específica y qué puedes hacer para solucionarla si algo sale mal.

> [!tip] Consejo
> La resolución de problemas siempre ha formado parte del examen RHCSA. Si te encuentras con un problema, asegúrate de poder identificar en qué fase del procedimiento de arranque ocurre y qué debes hacer para corregirlo.

> [!important] Tema clave

**Tabla 18-2** Resumen de configuración y resolución de problemas por fase de arranque

| Fase de arranque | Cómo se configura | Cómo se soluciona |
| --- | --- | --- |
| POST | Configuración de hardware (F2, Esc, F10 u otra tecla). | Reemplazar el hardware. |
| Selección del dispositivo de arranque | Configuración de BIOS/UEFI o menú de arranque del hardware. | Reemplazar el hardware o usar un sistema de rescate. |
| Carga del *bootloader* | **`grub2-install`** y edición de `/etc/defaults/grub`. | Usar el *prompt* de arranque de GRUB y editar `/etc/defaults/grub`, seguido de **`grub2-mkconfig`**. |
| Carga del kernel | Edición de la configuración de GRUB y de `/etc/dracut.conf`. | Usar el *prompt* de arranque de GRUB y editar `/etc/defaults/grub`, seguido de **`grub2-mkconfig`**. |
| Inicio de `/sbin/init` | Compilado dentro del *initramfs*. | Usar el argumento de arranque del kernel **`init=`** o el argumento de arranque del kernel **`rd.break`**. |
| Procesamiento de `initrd.target` | Compilado dentro del *initramfs*. | Usar el comando **`dracut`**. (Rara vez tendrás que solucionar problemas en esta fase.) |
| Cambio al sistema de archivos raíz | Edición del archivo `/etc/fstab`. | Aplicar modificaciones en el archivo `/etc/fstab`. |
| Ejecución del *target* predeterminado | Uso de **`systemctl set-default`** para crear el *symbolic link* `/etc/systemd/system/default.target`. | Iniciar `emergency.target` o `rescue.target` como argumento de arranque del kernel. |

En la siguiente sección aprenderás a aplicar las distintas técnicas de resolución de problemas descritas en esta tabla.

## Paso de argumentos de arranque al kernel

Si tu servidor no arranca normalmente, el *prompt* de arranque de *[`GRUB`](../Ap%C3%A9ndices/Glosario.md#^gloss094)* ofrece una forma práctica de detener el procedimiento de arranque y pasar opciones específicas al kernel durante el inicio. En esta sección aprenderás a acceder al *prompt* de arranque y a pasar argumentos de arranque concretos al kernel al iniciar el sistema.

### Acceso al *prompt* de arranque

Cuando tu servidor arranca, verás brevemente el menú de GRUB 2. Presta atención porque solo permanecerá visible unos segundos. Desde este menú de arranque puedes pulsar **e** para entrar en un modo donde puedes editar comandos, o **c** para acceder a un *prompt* completo de comandos de GRUB, como se muestra en la Figura 18-1. Para pasar opciones de arranque a un kernel que está iniciando, utiliza **e**.

![Figura 18-1 Acceso al prompt de arranque de GRUB](../assets/18fig01.jpg)

***Figura 18-1** Acceso al prompt de arranque de GRUB*

Después de pulsar **e** en el menú de arranque de GRUB, verás la interfaz que se muestra en la Figura 18-2. En esta interfaz, desplázate hacia abajo para localizar la sección que comienza por `linux ($root)/vmlinuz` seguida de numerosos argumentos. Esta línea indica a GRUB cómo iniciar un kernel y, de forma predeterminada, tiene el siguiente aspecto:

```text
linux ($root)/vmlinuz-{versionnumber].el10.x86_64 root=/dev/mapper/
rhel-root   ro crash kernel=[options] rd.lvm.lv=rhel/  root rd.lvm.
lv=rhel/swap rhgb quiet
```

![Figura 18-2 Introducción de argumentos de arranque en la línea que comienza con linux](../assets/18fig02.jpg)

***Figura 18-2** Introducción de argumentos de arranque en la línea que comienza con `linux`*

Para empezar, es buena idea eliminar los parámetros **`rhgb`** y **`quiet`** de esta línea; estos argumentos ocultan los mensajes de arranque y, por lo general, querrás ver exactamente qué sucede mientras el sistema inicia. En la siguiente sección conocerás algunas opciones de resolución de problemas que puedes introducir desde el *prompt* de arranque de GRUB.

Tras introducir las opciones de arranque que deseas utilizar, pulsa Ctrl-X para iniciar el kernel con esas opciones. Ten en cuenta que estas opciones se aplican únicamente una vez y no son persistentes. Para hacerlas persistentes, debes modificar el contenido del archivo de configuración `/etc/default/grub` y ejecutar **`grub2-mkconfig -o /boot/grub2/grub.cfg`** para aplicar la modificación. (Consulta el [Capítulo 17](17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque.md) para obtener más detalles sobre este procedimiento.)

### Inicio de un *target* de resolución de problemas

Si encuentras problemas al arrancar tu servidor, dispones de varias opciones que puedes introducir en el *prompt* de arranque de GRUB 2:

> [!important] Tema clave

- **`rd.break`:** Detiene el procedimiento de arranque mientras aún se encuentra en la etapa de *initramfs*. Tu sistema permanecerá en la etapa *initramfs* del arranque, lo que significa que el sistema de archivos raíz todavía no está montado en `/`.
- **`init=/bin/sh` o `init=/bin/bash`:** Especifica que debe iniciarse una *shell* inmediatamente después de cargar el kernel y el *initrd*. Esta opción proporciona el acceso más temprano posible a un sistema en ejecución. No tendrás que introducir la contraseña de root, pero ten en cuenta que solo está montado el sistema de archivos raíz y sigue estando en modo de solo lectura. Puedes leer más sobre esta opción en la sección «Restablecimiento de la contraseña de root» más adelante en este capítulo.
- **`systemd.unit=emergency.target`:** Entra en un modo que carga una cantidad mínima indispensable de *units* de Systemd. Requiere la contraseña de root. Para comprobar que solo se ha cargado un número limitado de archivos *unit*, puedes ejecutar el comando **`systemctl list-units`**.
- **`systemd.unit=rescue.target`:** Inicia algunas *units* de Systemd adicionales para ofrecerte un modo operativo más completo. También requiere la contraseña de root. Para comprobar que solo se ha cargado un número limitado de archivos *unit*, puedes ejecutar el comando **`systemctl list-units`**.

En el Ejercicio 18-1 aprenderás cómo acceder a los *targets* de resolución de problemas. Los otros modos enumerados aquí se analizan en las secciones siguientes.

> [!example] Ejercicio 18-1: Exploración de *targets* de resolución de problemas
> 1. Asegúrate de que tu usuario root tenga una contraseña antes de comenzar este ejercicio.
> 2. Inicia (o reinicia) tu equipo. Cuando aparezca el menú de GRUB, selecciona la primera línea del menú y pulsa **e**.
> 3. Desplázate hacia abajo hasta la línea que comienza con `linux $(root)/vmlinuz`. Al final de esta línea, escribe **`systemd.unit=rescue.target`**. Elimina también las opciones **`rhgb quiet`** de esta línea. Pulsa Ctrl-X para arrancar con estas modificaciones.
> 4. Introduce la contraseña de root cuando se te solicite.
> 5. Escribe **`systemctl list-units`**. Esto muestra todos los archivos *unit* que están cargados actualmente. Verás que se ha cargado un entorno básico del sistema.
> 6. Escribe **`systemctl show-environment`**. Esto muestra las variables de entorno actuales de la *shell*.
> 7. Escribe **`systemctl reboot`** para reiniciar tu máquina.
> 8. Cuando aparezca el menú de GRUB, pulsa **e** nuevamente para entrar en el modo de edición. Al final de la línea que carga el kernel, escribe **`systemd.unit=emergency.target`**. Pulsa Ctrl-X para arrancar con esta opción.
> 9. Cuando se te solicite, introduce la contraseña de root para iniciar sesión.
> 10. Tras iniciar sesión correctamente, escribe **`systemctl list-units`**. Observa que el número de archivos *unit* cargados se ha reducido al mínimo indispensable.
> 11. Escribe **`reboot`** para reiniciar el sistema en el *target* predeterminado.

## Uso de un disco de rescate

Si tienes suerte cuando surge un problema, aún podrás arrancar desde el disco duro. Si tienes un poco menos de suerte, solo verás un cursor parpadeante en un sistema que no arranca en absoluto. Si eso ocurre, necesitas un disco de rescate. La imagen de rescate predeterminada de Red Hat Enterprise Linux se encuentra en el disco de instalación. Al arrancar desde el disco de instalación, verás una opción de menú llamada **Troubleshooting**. Selecciona esta opción para acceder a las herramientas necesarias para reparar tu máquina.

### Restauración del acceso al sistema mediante un disco de rescate

Tras seleccionar la opción **Troubleshooting**, se te presentarán las siguientes opciones, como se muestra en la Figura 18-3:

- **Install Red Hat Enterprise Linux 10 in Basic Graphics Mode:** Esta opción reinstala tu máquina. No la utilices salvo que necesites solucionar una situación en la que la instalación normal no funcione y requieras un modo gráfico básico. Por lo general, nunca deberías necesitar esta opción para reparar una instalación dañada.
- **Rescue a Red Hat Enterprise Linux System:** Es el sistema de rescate más flexible. En el Ejercicio 18-2 podrás explorarlo en detalle. Esta debe ser tu primera opción al utilizar un disco de rescate.

![Figura 18-3 Inicio desde un disco de rescate](../assets/18fig03.jpg)

***Figura 18-3** Inicio desde un disco de rescate*

Tras iniciar un sistema de rescate, verás una lista de opciones como la de la Figura 18-4.

![Figura 18-4 Opciones disponibles desde el disco de rescate](../assets/18fig04.jpg)

***Figura 18-4** Opciones disponibles desde el disco de rescate*

Cuando seleccionas **Continue** entre estas opciones, el disco de rescate intenta detectar tu instalación y la monta en el directorio `/mnt/sysroot`. Para corregir el acceso a los archivos de configuración y sus ubicaciones predeterminadas tal como deberían estar disponibles en el disco, puedes usar el comando **`chroot /mnt/sysroot`** para convertir el contenido de este directorio en tu entorno raíz de trabajo real. Si no utilizas este comando **`chroot`**, muchas utilidades no funcionarán, ya que al escribir en un archivo de configuración intentarán modificar la versión existente en el disco de solo lectura. Utilizar el comando **`chroot`** garantiza que todas las referencias de rutas a los archivos de configuración sean correctas.

La opción **skip to shell** resulta útil si el disco de rescate no consigue encontrar tu instalación base. En ese caso, obtendrás acceso a una *shell* de resolución de problemas desde la que podrás intentar reconstruir tú mismo el acceso al sistema de rescate.

En el Ejercicio 18-2 aprenderás cómo utilizar la opción **Rescue a Red Hat Enterprise Linux System** para reparar un sistema que ya no arranca.

> [!example] Ejercicio 18-2: Uso de la opción de rescate
> 1. Reinicia tu servidor desde el disco de instalación. Selecciona la opción de menú **Troubleshooting**.
> 2. En el menú **Troubleshooting**, selecciona **Rescue a Red Hat Enterprise Linux System**. Esto te pedirá que pulses Enter para iniciar la instalación. No te preocupes; esta opción no sobrescribe tu configuración actual, simplemente carga un sistema de rescate.
> 3. El sistema de rescate ahora te indicará que intentará localizar un sistema Linux instalado y montarlo en `/mnt/sysroot`. Pulsa 1 para aceptar la opción **Continue** (consulta la Figura 18-3).
> 4. Si se encuentra una instalación válida de Red Hat, se te notificará que tu sistema se ha montado en `/mnt/sysroot`. En este punto, puedes pulsar Enter para acceder a la *shell* de rescate.
> 5. En este momento, tu instalación de Linux es accesible a través del directorio `/mnt/sysroot`. Escribe **`chroot /mnt/sysroot`**. A partir de aquí tienes acceso a tu sistema de archivos raíz y a todas las herramientas que necesitas para reparar el acceso a tu sistema.
> 6. Escribe **`exit`** para salir del entorno **`chroot`** y escribe **`reboot`** para reiniciar tu máquina en modo normal.

### Reinstalación de GRUB mediante un disco de rescate

Una de las razones habituales por las que podrías necesitar arrancar desde un disco de rescate es que el *bootloader* GRUB 2 se haya dañado. Si eso sucede, es posible que tengas que reinstalarlo. Una vez que hayas restaurado el acceso a tu servidor usando un disco de rescate, reinstalar GRUB 2 no es difícil y consta de dos pasos:

- Asegúrate de que el contenido del directorio `/mnt/sysroot` esté disponible en tu entorno de trabajo actual usando **`chroot`** como se describió anteriormente.
- Utiliza el comando **`grub2-install`**, seguido del nombre del dispositivo en el que deseas reinstalar GRUB 2. Así, en una máquina virtual KVM el comando a utilizar es **`grub2-install /dev/vda`**, y en un servidor físico o una máquina virtual VMware o VirtualBox será **`grub2-install /dev/sda`** o **`grub2-install /dev/nvme0n1`**.

### Recreación del *initramfs* mediante un disco de rescate

En ocasiones, la imagen *initramfs* puede resultar dañada. Si esto ocurre, no podrás arrancar tu servidor en modo operativo normal. Para reparar la imagen *initramfs* después de iniciar en el entorno de rescate, puedes utilizar el comando *[`dracut`](../Ap%C3%A9ndices/Glosario.md#^gloss063)*. Si se usa sin argumentos, este comando crea un nuevo *initramfs* para el kernel cargado actualmente.

Como alternativa, puedes emplear el comando **`dracut`** con varias opciones para generar un *initramfs* para entornos de kernel específicos. La configuración de **`dracut`** está distribuida en distintas ubicaciones:

- `/usr/lib/dracut/dracut.conf.d/*.conf` contiene los archivos de configuración predeterminados del sistema.
- `/etc/dracut.conf.d` contiene archivos de configuración personalizados de `dracut`.
- `/etc/dracut.conf` está obsoleto actualmente y ya no debe utilizarse. En su lugar, coloca tu configuración en archivos dentro de `/etc/dracut.conf.d/`.

> [!tip] Consejo
> Según los objetivos del RHCSA, no deberías tener que trabajar con un disco de rescate en el examen. Sin embargo, como administrador de Linux, debes esperar lo inesperado, por lo que es una buena idea asegurarte de saber manejar tanto escenarios de resolución de problemas comunes como menos habituales.

## Resolución de problemas comunes

En un capítulo breve como este, no es posible abordar todos los problemas que podrías encontrar al trabajar con Linux. Sin embargo, algunos problemas tienen más probabilidades de ocurrir que otros. En esta sección aprenderás sobre algunos de los fallos más habituales.

### Reinstalación de GRUB 2

El código del *bootloader* no desaparece sin más, pero en ocasiones el código de arranque de GRUB 2 puede dañarse. En ese caso, debes saber cómo reinstalar GRUB 2. El enfoque exacto depende de si tu servidor todavía se encuentra en un estado arrancable. Si lo está, reinstalar GRUB 2 es bastante sencillo. Solo escribe **`grub2-install`** seguido del nombre del dispositivo en el que deseas instalarlo. El comando tiene muchas opciones diferentes para ajustar con precisión qué se instalará exactamente, pero probablemente no las necesitarás porque, de forma predeterminada, el comando instala todo lo necesario para que tu sistema vuelva a arrancar.

Reinstalar GRUB 2 se vuelve un poco más complicado si tu máquina no se encuentra en un estado arrancable. Si eso sucede, primero debes iniciar un sistema de rescate y restaurar el acceso a tu servidor desde dicho sistema de rescate (consulta el Ejercicio 18-2 para ver el procedimiento exacto de cómo hacerlo). Después de montar los sistemas de archivos de tu servidor en `/mnt/sysroot` y usar **`chroot /mnt/sysroot`** para convertir la imagen del sistema montada en tu imagen raíz, la reinstalación es tan sencilla como se describió anteriormente: solo ejecuta **`grub2-install`** para instalar GRUB 2 en el dispositivo de instalación deseado. Así, si estás en una máquina virtual KVM, ejecuta **`grub2-install /dev/vda`**, y si estás en un disco físico, ejecuta **`grub2-install /dev/sda`** o **`grub2-install /dev/nvme0n1`**.

### Reparación del initramfs

En casos poco frecuentes, el *initramfs* puede dañarse. Si analizas el procedimiento de arranque con atención, notarás que tienes un problema con el *initramfs* porque nunca verás que el sistema de archivos raíz se monte en el directorio raíz, ni verás iniciarse ninguna *unit* de Systemd. Si sospechas que tienes un problema con el *initramfs*, puedes volver a crearlo fácilmente. Para recrearlo usando toda la configuración predeterminada (lo cual es adecuado en la mayoría de los casos), solo tienes que ejecutar el comando **`dracut --force`** (sin **`--force`**, el comando se negará a sobrescribir el *initramfs* existente).

### Recuperación ante problemas del sistema de archivos

Si cometes un error de configuración en los montajes de tus sistemas de archivos, el procedimiento de arranque puede terminar simplemente con el mensaje «Give root password for maintenance.» Este mensaje lo genera, en particular, el comando **`fsck`** al intentar verificar la integridad de los sistemas de archivos en `/etc/fstab` durante el arranque. Si **`fsck`** falla, se requiere intervención manual, lo que puede provocar que aparezca este mensaje al iniciar. ¡Asegúrate de saber qué hacer cuando esto te ocurra!

> [!tip] Consejo
> Asegúrate de dominar muy bien este tema. Los temas relacionados con sistemas de archivos tienen un gran peso en los objetivos del examen RHCSA, y es muy probable que debas crear particiones y/o *Logical Volumes* y añadirlos a `/etc/fstab` para su montaje automático. Eso también hace posible que algo salga mal y, si ocurre en el examen, ¡más vale que sepas cómo solucionarlo!

Si se hace referencia a un dispositivo que no existe, o si hay un error en el UUID utilizado para montar el dispositivo, por ejemplo, Systemd espera primero para comprobar si el dispositivo reaparece por sí solo. Si eso no ocurre, muestra el mensaje «Give root password for maintenance» (consulta la Figura 18-5). Si te sucede esto, sin duda debes introducir primero la contraseña de `root`. Luego puedes escribir **`journalctl -xb`**, tal como se sugiere, para ver si en el *journal* de arranque se han registrado mensajes relevantes que indiquen qué está fallando. Si el problema está relacionado con el sistema de archivos, ejecuta **`mount -o remount,rw /`** para asegurarte de que el sistema de archivos raíz esté montado en modo lectura/escritura, analiza qué está mal en el archivo `/etc/fstab` y corrígelo.

![Figura 18-5 Si ves esto, a menudo tienes un problema en /etc/fstab](../assets/18fig05.jpg)

***Figura 18-5** Si ves esto, a menudo tienes un problema en `/etc/fstab`*

> [!important] Tema clave

### Restablecimiento de la contraseña de root

Un escenario habitual para un administrador Linux es que la contraseña de `root` se haya perdido, o que la cuenta `root` esté simplemente bloqueada justo cuando la necesitas para acceder al modo de emergencia o al modo de rescate. Si eso sucede, debes restablecerla. La única forma de hacerlo es arrancar en modo mínimo usando la opción de arranque del *kernel* **`init=/bin/bash`**, lo que te permite abrir una *shell* de `root` sin introducir ninguna contraseña. Para ello, sigue estos pasos:

1. Al iniciar el sistema, pulsa **`e`** cuando se muestre el menú de arranque de GRUB 2.
2. Introduce **`init=/bin/bash`** como argumento de arranque en la línea que carga el *kernel* y pulsa Ctrl-X para arrancar con esta opción.
3. Una vez que se abra una *shell* de `root`, escribe **`mount -o remount,rw /`** para obtener acceso de lectura/escritura al sistema de archivos raíz.
4. Ahora puedes ejecutar **`passwd`** y establecer la nueva contraseña para el usuario `root`.
5. Dado que SELinux aún no se ha activado en esta etapa tan temprana del arranque, el tipo de *context* de `/etc/shadow` quedará alterado. Escribe **`touch /.autorelabel`** para crear el archivo de reetiquetado automático en el directorio raíz. Esto garantizará que, durante el reinicio, las etiquetas de seguridad de SELinux se establezcan correctamente.
6. Ejecuta **`exec /usr/lib/systemd/systemd`** para reemplazar `/bin/bash` (que es el PID 1 actual) por Systemd. Esto iniciará tu sistema de la manera habitual. Ten en cuenta que no puedes usar el comando **`reboot`** porque `/bin/bash` es actualmente el PID 1 y el comando **`reboot`** requiere que Systemd sea el PID 1.
7. Verifica que puedas iniciar sesión como usuario `root` después de reiniciar.

En el procedimiento anterior, cambiaste la contraseña de `root` desde una *shell* `init=/bin/bash`. Salir de un entorno `init=/bin/bash` es un tanto especial porque Systemd no está cargado en ese momento. Como resultado, no puedes usar simplemente el comando **`reboot`** para reiniciar, ya que **`reboot`** invoca a Systemd. Escribir **`exit`** tampoco es una opción, porque saldrías del PID 1 y dejarías al *kernel* sin ningún PID 1. Por lo tanto, debes iniciar Systemd manualmente.

En este entorno especial donde `bash` es el PID 1, no puedes simplemente escribir **`/usr/lib/systemd/system`** para iniciar Systemd. La razón es que escribir un comando normalmente crea un proceso hijo del proceso actual, un mecanismo conocido genéricamente como *forking*. En este caso, ese enfoque no funciona porque Systemd necesita ser el PID 1. La solución utilizada en el procedimiento anterior fue usar **`exec /usr/lib/systemd/system`**. Mientras que *[`fork`](../Ap%C3%A9ndices/Glosario.md#^gloss086)* crea un proceso hijo del proceso actual, *[`exec`](../Ap%C3%A9ndices/Glosario.md#^gloss070)* reemplaza el proceso actual por el comando que se inicia de esta manera. Este enfoque permite iniciar Systemd como PID 1, que es exactamente lo que se necesita en este escenario.

## Resumen

En este capítulo has aprendido a resolver problemas del procedimiento de arranque de Red Hat Enterprise Linux 10. Has visto, a grandes rasgos, qué ocurre cuando arranca un servidor y en qué puntos específicos puedes intervenir para corregir lo que falla. También has aprendido qué hacer en algunos casos concretos. Asegúrate de dominar bien estos procedimientos, ya que es probable que los encuentres en el examen.

---

## Tareas de preparación para el examen

Como se menciona en la sección «Cómo usar este libro» de la Introducción, tienes varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 18-3 muestra una referencia de estos temas clave y el número de página donde se encuentra cada uno.

> [!important] Tema clave

**Tabla 18-3** Temas clave del Capítulo 18

| Elemento de tema clave | Descripción |
| --- | --- |
| Lista | Resumen de las fases procesadas durante el arranque |
| Tabla 18-2 | Resumen de configuración y resolución de problemas de las fases de arranque |
| Lista | Resumen de opciones de arranque de GRUB 2 relevantes para la resolución de problemas |
| Sección | Restablecimiento de la contraseña de root |

## Completar tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de respuestas de tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completadas para comprobar tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[initramfs](../Ap%C3%A9ndices/Glosario.md#^gloss105)

[GRUB](../Ap%C3%A9ndices/Glosario.md#^gloss094)

[**dracut**](../Ap%C3%A9ndices/Glosario.md#^gloss063)

[**fork**](../Ap%C3%A9ndices/Glosario.md#^gloss086)

[**exec**](../Ap%C3%A9ndices/Glosario.md#^gloss070)

## Preguntas de repaso

Las siguientes preguntas están diseñadas para ayudarte a poner a prueba tu conocimiento de los conceptos, la terminología y la amplitud de lo aprendido. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que-R1)**. ¿Qué tecla debes pulsar para entrar en el modo de edición del menú de arranque de GRUB? ^ch18que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que-R2)**. Durante el inicio, el procedimiento de arranque no se completa y, en su lugar, el servidor solicita la contraseña de `root`. ¿Cuál es el motivo probable de esto? ^ch18que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que-R3)**. Quieres entrar en el modo de resolución de problemas, pero no conoces la contraseña de `root`. ¿Qué argumento pasarías al *kernel* para entrar en un modo que proporcione acceso a la mayor parte de la funcionalidad de la máquina? ^ch18que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que-R4)**. Enciendes tu servidor y no sucede nada. Solo ves un cursor parpadeante y nada más. ¿Cuál es el primer paso para resolver este problema? ^ch18que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que-R5)**. Quieres averiguar qué *units* están disponibles en un entorno específico de resolución de problemas. ¿Qué comando usarías? ^ch18que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que-R6)**. Acabas de cambiar la contraseña de `root` desde el entorno `init=/bin/bash`. ¿Qué debes hacer ahora para iniciar tu sistema de la manera habitual? ^ch18que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que-R7)**. ¿Cómo te aseguras de que, tras restablecer la contraseña de `root`, todos los archivos reciban la etiqueta de *context* de SELinux correcta? ^ch18que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que-R8)**. Estás en modo de resolución de problemas y no puedes escribir ningún archivo en el sistema de archivos raíz. El sistema de archivos raíz se montó correctamente. ¿Qué puedes hacer para volver a habilitar la escritura en él? ^ch18que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que-R9)**. Has aplicado cambios al *bootloader* GRUB 2 y deseas guardarlos. ¿Cómo lo haces? ^ch18que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch18que-R10)**. No conoces la contraseña de `root` en una máquina en la que deseas entrar en el modo de resolución de problemas más mínimo posible. ¿Qué argumento de arranque de GRUB 2 usarías? ^ch18que-R10a

---

## Laboratorio de fin de capítulo

El Laboratorio 18.1 te muestra cómo resolver algunos problemas comunes.

## Laboratorio 18.1

1. Reinicia tu servidor y cambia la contraseña de `root` desde el modo de resolución de problemas adecuado.
2. En `/etc/fstab`, cambia uno de los nombres de dispositivo para que en el siguiente reinicio el sistema de archivos que contiene no pueda montarse. Reinicia y resuelve el problema que encuentres.
3. Usa un disco de rescate para iniciar tu servidor en modo completo de resolución de problemas desde el disco de rescate.
4. Vuelve a crear el *initramfs*.

---

[← Cap. 17](17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 19 →](19%20-%20Introducci%C3%B3n%20a%20la%20Automatizaci%C3%B3n%20con%20Bash%20Shell%20Scripting.md)
