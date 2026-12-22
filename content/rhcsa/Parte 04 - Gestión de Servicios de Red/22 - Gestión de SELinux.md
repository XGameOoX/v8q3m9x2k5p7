---
title: "Capítulo 22: Gestión de SELinux"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 04 - Gestión de Servicios de Red"
chapter: 22
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - selinux
  - seguridad
---

# Capítulo 22: Gestión de SELinux

[← Cap. 21](21%20-%20Gesti%C3%B3n%20de%20Servicios%20HTTP%20Apache.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 23 →](23%20-%20Configuraci%C3%B3n%20del%20Firewall.md)

En este capítulo se tratan los siguientes temas:

- Comprensión de los modos de funcionamiento de SELinux
- Comprensión de la configuración de contextos y la política
- Restauración de los contextos de archivo predeterminados
- Gestión del acceso a puertos
- Uso de la configuración de *booleans* para modificar los ajustes de SELinux
- Diagnóstico y resolución de infracciones de la política de SELinux

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Configurar los modos `enforcing` y `permissive` para SELinux
- Listar e identificar el contexto de archivos y procesos de SELinux
- Restaurar los contextos de archivo predeterminados
- Usar la configuración de *booleans* para modificar los ajustes de SELinux del sistema
- Gestionar las etiquetas de puertos de SELinux

Desde los inicios de Linux, los permisos de archivo han sido el método estándar para proteger los sistemas Linux. En algunos casos, los permisos de archivo simplemente no bastan para proteger un servidor por completo. Veamos un ejemplo:

Una mañana descubrí que habían comprometido mi servidor. Un intruso había entrado a través de un script defectuoso en mi servidor web y había obtenido acceso de *shell* como el usuario `httpd`, lo cual fue posible debido a un error en el código de *shell* que estaba utilizando. Aprovechando este acceso a archivos, el intruso logró crear miles de pequeños scripts PHP que participaron en un ataque DDoS masivo.

Desde el punto de vista de la seguridad, resulta interesante que en este ejemplo no hubiera realmente nada mal en la configuración de seguridad del servidor. Todos los permisos estaban establecidos de forma adecuada, y el usuario `httpd`, como cualquier otro usuario en un servidor Linux, tiene permisos para crear archivos en `/var/tmp`, al igual que en `/tmp`. Entonces, ¿cuál habría sido una buena solución para evitar este tipo de problema?

Por supuesto, podrías argumentar que el administrador del servidor web debería haber hecho mejor su trabajo y haber supervisado qué estaban haciendo los scripts en el servidor. Pero no es así como suelen utilizarse los servidores Linux. El administrador de servidores Linux no tiene necesariamente un conocimiento profundo del funcionamiento interno de todas las aplicaciones que se ejecutan en el servidor Linux, y el administrador de aplicaciones no conoce lo suficiente sobre Linux como para garantizar que algo así nunca pueda ocurrir.

Otra solución consiste en aplicar medidas de seguridad adicionales. Por ejemplo, esta situación concreta se habría evitado retirando el permiso para ejecutar programas desde los directorios `/tmp` y `/var/tmp` mediante la opción de montaje **`noexec`**. Sin embargo, incluso si esa solución hubiese funcionado para este caso concreto, no constituye una buena solución de seguridad global que impida a las aplicaciones hacer cosas que no deberían hacer. Básicamente, Linux necesita una solución de seguridad predeterminada que cubra toda la configuración.

Por ese motivo se inventó SELinux. SELinux proporciona control de acceso obligatorio (*mandatory access control*) a un servidor Linux, donde cada llamada al sistema se deniega a menos que se haya permitido de forma específica. Este capítulo explica cómo utilizar SELinux para asegurarte de que nunca se produzcan incidentes de seguridad graves en tu servidor.

> [!tip] Consejo
> Pase lo que pase, asegúrate de que al finalizar el examen SELinux esté funcionando en tu servidor. ¡Si no lo está, te costará muchos puntos!

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer todo este capítulo en profundidad o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia valoración de tus conocimientos de los temas, lee el capítulo completo. La Tabla 22-1 enumera los encabezados principales de este capítulo y las preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes consultar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y a las preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 22-1** Correspondencia entre secciones y preguntas de «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Comprensión de los modos de funcionamiento de SELinux | 1–2 |
| Comprensión de la configuración de contextos y la política | 3–5 |
| Restauración de los contextos de archivo predeterminados | 6 |
| Gestión del acceso a puertos | 7 |
| Uso de la configuración de *booleans* para modificar los ajustes de SELinux | 8 |
| Diagnóstico y resolución de infracciones de la política de SELinux | 9–10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que1)**. ¿Cuál de las siguientes opciones te permite configurar SELinux en modo `disabled` en RHEL 10? ^ch22que1a

- **a**. Desde una *shell* de `root`, usar **`setenforce 0`**.
- **b**. Usar el argumento de arranque del *kernel* en GRUB **`selinux=0`**.
- **c**. Establecer **`selinux=disabled`** en `/etc/sysconfig/selinux`.
- **d**. Desinstalar los paquetes de SELinux usando **`dnf remove selinux`**.

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que2)**. ¿Cuáles de los siguientes comandos te permiten ver el modo actual de SELinux? (Elige dos). ^ch22que2a

- **a**. **`sestatus`**
- **b**. **`lsmode`**
- **c**. **`semode`**
- **d**. **`getenforce`**

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que3)**. ¿Cuál de los siguientes elementos de la etiqueta de contexto es el más importante para las tareas de administración de sistemas con SELinux? ^ch22que3a

- **a**. Tipo (*Type*)
- **b**. Usuario (*User*)
- **c**. Rol (*Role*)
- **d**. Misión (*Mission*)

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que4)**. ¿Qué opción de línea de comandos se utiliza con muchos comandos para mostrar información relacionada con SELinux? ^ch22que4a

- **a**. **`-S`**
- **b**. **`-X`**
- **c**. **`-Z`**
- **d**. **`-D`**

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que5)**. ¿Cuál de los siguientes comandos debe utilizarse para establecer el tipo de contexto del directorio `/web` en `httpd_sys_content_t`? ^ch22que5a

- **a**. **`chcon -t httpd_sys_content_t /web`**
- **b**. `semanage -t httpd_sys_content_t "/web(/.*)?"`
- **c**. `semanage fcontext -t httpd_sys_content_t "/web(/.*)?"`
- **d**. `semanage fcontext -a -t httpd_sys_content_t "/web(/.*)?"`

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que6)**. ¿Qué comando debes ejecutar para garantizar que un archivo tenga el contexto de SELinux adecuado después de moverlo a otra ubicación? ^ch22que6a

- **a**. **`reboot`**
- **b**. **`restorecon /new/filename`**
- **c**. **`chcon`**
- **d**. **`restorecon -R /etc/selinux -v`**

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que7)**. Al configurar un contexto de puerto con **`semanage port -a -t ssh_port_t -p tcp 443`**, recibes un mensaje de error indicando que el puerto ya está definido. ¿Cuál de las siguientes afirmaciones es correcta? ^ch22que7a

- **a**. No puedes cambiar una configuración de puerto predeterminada como 443 porque ya se utiliza para `https`.
- **b**. Ya habías ejecutado el comando anteriormente.
- **c**. Debes usar **`-m`** para modificar el contexto del puerto, no **`-a`** para añadirlo.
- **d**. La sintaxis que utilizas es incorrecta.

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que8)**. ¿Qué comando te permite cambiar un *boolean* de modo que el cambio persista tras un reinicio? ^ch22que8a

- **a**. **`chcon boolean -P`**
- **b**. **`setsebool -P`**
- **c**. **`setsebool`**
- **d**. **`semanage boolean`**

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que9)**. ¿Qué archivo contiene toda la información que necesitas para diagnosticar problemas relacionados con los mensajes de SELinux? ^ch22que9a

- **a**. `/var/log/audit/audit.log`
- **b**. `/var/log/selinux/selinux.log`
- **c**. `/var/log/messages`
- **d**. `/var/log/selinux.log`

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que10)**. Quieres filtrar el registro de auditoría con `grep` para encontrar mensajes de SELinux. ¿Cuál de las siguientes cadenas debes buscar con **`grep`**? ^ch22que10a

- **a**. `selinux`
- **b**. `deny`
- **c**. `violation`
- **d**. `AVC`

---

## Temas fundamentales

## Comprensión de los modos de funcionamiento de SELinux

Si SELinux está habilitado y no se ha configurado nada más, todas las llamadas al sistema se deniegan. Para especificar qué está permitido exactamente, se utiliza una política. En esta política, las reglas definen qué dominio de origen (*source domain*) tiene permiso para acceder a qué dominio de destino (*target domain*). El dominio de origen es el objeto que intenta acceder a algo; por lo general, se trata de un proceso o de un usuario. El dominio de destino es el objeto al que se accede; por lo general, es un archivo, un directorio o un puerto de red. Para definir con exactitud qué está permitido, se utilizan etiquetas de contexto (*context labels*). El uso de estas etiquetas constituye la esencia de SELinux, ya que sirven para definir las reglas de acceso. La Tabla 22-2 resume los componentes fundamentales más importantes de SELinux.

> [!important] Tema clave

**Tabla 22-2** Elementos fundamentales de SELinux

| Elemento | Uso |
| --- | --- |
| *[Política](../Ap%C3%A9ndices/Glosario.md#^gloss177)* | Conjunto de reglas que definen qué origen tiene acceso a qué destino. |
| Dominio de origen (*Source domain*) | El objeto que intenta acceder a un destino. Por lo general, un usuario o un proceso. |
| Dominio de destino (*Target domain*) | El recurso al que intenta acceder un dominio de origen. Por lo general, un archivo o un puerto. |
| *[Contexto](../Ap%C3%A9ndices/Glosario.md#^gloss043)* | Etiqueta de seguridad que se utiliza para categorizar objetos en SELinux. |
| Regla | Parte específica de la política que determina qué permisos de acceso tiene un dominio de origen sobre un dominio de destino. |
| Etiqueta (*Label*) | También denominada etiqueta de contexto, definida para determinar qué dominio de origen tiene acceso a qué dominio de destino. |

En un sistema Linux, puedes elegir habilitar o deshabilitar SELinux. Cuando SELinux está habilitado, se carga el soporte de SELinux en el *kernel*, y algunas aplicaciones compatibles con SELinux modifican su comportamiento porque en un sistema con SELinux habilitado se utilizan bibliotecas específicas. Si SELinux está deshabilitado, no se produce ninguna actividad de SELinux. Cambiar entre SELinux habilitado y SELinux deshabilitado requiere reiniciar el sistema, ya que SELinux es una funcionalidad profundamente integrada en el *kernel* de Linux.

Si SELinux está habilitado en un sistema, puedes elegir ponerlo en modo `enforcing` o en modo `permissive`. En el modo *[enforcing](../Ap%C3%A9ndices/Glosario.md#^gloss066)*, SELinux está completamente operativo y aplica todas las reglas de SELinux de la política. Si SELinux está en modo `permissive`, toda la actividad relacionada con SELinux se registra en los logs, pero no se bloquea ningún acceso. Esto hace que el modo `permissive` de SELinux resulte excelente para el diagnóstico de problemas, aunque también deja el sistema temporalmente inseguro. El modo *[permissive](../Ap%C3%A9ndices/Glosario.md#^gloss172)* también es una forma excelente de realizar una acción y observar el resultado desde la perspectiva de SELinux analizando los mensajes escritos en `/var/log/audit/audit.log`, lo que puede ayudar a crear políticas nuevas y más eficientes.

Para establecer el modo predeterminado de SELinux durante el arranque, utiliza el archivo `/etc/sysconfig/selinux`. El Ejemplo 22-1 muestra el contenido de este archivo.

**Ejemplo 22-1** Contenido del archivo `/etc/sysconfig/selinux`

```bash
[root@server1 ~]# cat /etc/sysconfig/selinux

# Este archivo controla el estado de SELinux en el sistema.
# SELINUX= puede tomar uno de estos tres valores:
#     enforcing - Se aplica la política de seguridad de SELinux.
#     permissive - SELinux muestra advertencias en lugar de aplicar la política.
#     disabled - No se carga ninguna política de SELinux.
# Véase también:
# https://docs.fedoraproject.org/en-US/quick-docs/getting-started-with-selinux/#getting-started-with-selinux-selinux-states-and-modes
#
# NOTA: En compilaciones anteriores del kernel de Fedora, SELINUX=disabled también
# deshabilitaba por completo SELinux durante el arranque. Si necesitas un sistema con SELinux
# completamente deshabilitado en lugar de SELinux ejecutándose sin política cargada, debes
# pasar selinux=0 a la línea de comandos del kernel. Puedes usar grubby
# para configurar de forma persistente el bootloader para que arranque con selinux=0:
#
#    grubby --update-kernel ALL --args selinux=0
#
# Para revertir y volver a habilitar SELinux:
#
#    grubby --update-kernel ALL --remove-args selinux
#
SELINUX=enforcing
# SELINUXTYPE= puede tomar uno de estos tres valores:
#     targeted - Se protegen los procesos objetivo (targeted),
#     minimum - Modificación de la política targeted. Solo se protegen los procesos seleccionados.
#     mls - Protección de seguridad multinivel (Multi Level Security).
SELINUXTYPE=targeted
```

Como puedes ver, en este archivo, que se lee durante el arranque, puedes elegir configurar SELinux en modo `enforcing` o `permissive`. En versiones anteriores de RHEL era posible definir el modo `disabled` de forma predeterminada; en RHEL 10 esto ya no se puede hacer. Para poner SELinux en modo `disabled`, puedes utilizar el argumento de arranque del *kernel* en GRUB **`selinux=0`**. También puedes establecer el modo `permissive` desde la *shell* de GRUB pasando la opción de arranque del *kernel* **`enforcing=0`**.

En un servidor que actualmente tiene SELinux habilitado, puedes utilizar el comando **`getenforce`** para comprobar si SELinux está actualmente en modo `enforcing` o en modo `permissive`. Para alternar entre el modo `permissive` y el modo `enforcing`, puedes utilizar **`setenforce`**. El comando **`setenforce 0`** pone temporalmente SELinux en modo `permissive`, y **`setenforce 1`** lo pone temporalmente en modo `enforcing`. Para cambiar el modo predeterminado de forma persistente, debes escribirlo en `/etc/sysconfig/selinux` o modificar los argumentos de arranque del *kernel* en GRUB.

Otro comando útil es **`sestatus`**. Si se utiliza con la opción **`-v`**, este comando muestra información detallada sobre el estado actual de SELinux en un servidor. El Ejemplo 22-2 muestra la salida del comando **`sestatus -v`**. No solo indica qué partes de SELinux están habilitadas, sino que también muestra la versión actual de la política cargada y las etiquetas de contexto de algunos elementos críticos del sistema.

**Ejemplo 22-2** Uso de **`sestatus -v`** para obtener información detallada sobre el estado actual de protección

```bash
[root@server1 ~]# sestatus -v
SELinux status:                  enabled
SELinuxfs mount:                 /sys/fs/selinux
SELinux root directory:          /etc/selinux
Loaded policy name:              targeted
Current mode:                    enforcing
Mode from config file:           enforcing
Policy MLS status:               enabled
Policy deny_unknown status:      allowed
Memory protection checking:      actual (secure)
Max kernel policy version:       33

Process contexts:
Current context:                 unconfined_u:unconfined_r:
unconfined_t:s0-s0:c0.c1023
Init context:                    system_u:system_r:init_t:s0
/usr/sbin/sshd                   system_u:system_r:sshd_t:s0-s0:c0.c1023
File contexts:
Controlling terminal:            unconfined_u:object_r:user_devpts_t:s0
/etc/passwd                       system_u:object_r:passwd_file_t:s0
/etc/shadow                       system_u:object_r:shadow_t:s0
/bin/bash                         system_u:object_r:shell_exec_t:s0
/bin/login                        system_u:object_r:login_exec_t:s0
/bin/sh                           system_u:object_r:bin_t:s0 ->
system_u:object_r:shell_exec_t:s0
/sbin/agetty                      system_u:object_r:getty_exec_t:s0
/sbin/init                        system_u:object_r:bin_t:s0 ->
system_u:object_r:init_exec_t:s0
/usr/sbin/sshd                    system_u:object_r:sshd_exec_t:s0
```

En el Ejercicio 22-1 practicarás el trabajo con los distintos modos.

> [!example] Ejercicio 22-1: Manipulación de los modos de SELinux
> 1. Abre una consola como `root` en tu servidor y escribe **`getenforce`**. Normalmente verás que SELinux está en modo `enforcing`. Si la salida de **`getenforce`** muestra `Disabled`, edita el archivo `/etc/default/grub` y añade el argumento **`selinux=1`** a la línea que inicia el *kernel* de Linux (es la línea que comienza con la palabra *linux*). A continuación, guarda el archivo, ejecuta el comando **`grub2-mkconfig -o /boot/grub2/grub.cfg`** y reinicia el sistema antes de continuar.
> 2. Escribe **`setenforce 0`** y vuelve a ejecutar **`getenforce`**. Ahora SELinux cambia al modo `permissive`.
> 3. Escribe **`setenforce 1`** y verifica que SELinux haya vuelto al modo `enforcing`.
> 4. Escribe **`sestatus -v`** y revisa la información actual sobre el estado de SELinux.

Ten en cuenta que en servidores Red Hat reales, en ocasiones se configura SELinux en modo `disabled`. Deshabilitar SELinux sin duda facilita a los administradores la ejecución de sus aplicaciones; sin embargo, también hace que el servidor sea mucho menos seguro. A menudo, el desconocimiento del administrador de sistemas es el único motivo por el que SELinux se deja en modo `disabled`. Si un proveedor de aplicaciones te dice que la aplicación solo tiene soporte si SELinux está deshabilitado, eso suele significar simplemente que el proveedor no tiene conocimientos sobre SELinux. Los administradores avanzados pueden utilizar **`sepolicy generate`** para permitir que prácticamente cualquier aplicación se ejecute en un entorno con SELinux habilitado.

Un sistema completamente en modo `enforcing` es especialmente importante si usuarios desde Internet acceden directamente a tu servidor. Si no es posible llegar a tu servidor directamente desde Internet y se encuentra en una red interna segura, tener SELinux habilitado no es estrictamente necesario (aunque recomiendo mantenerlo siempre en modo `enforcing` de todos modos). Sin embargo, en el examen RHCSA debes asegurarte de que SELinux esté habilitado y protegiendo por completo tu servidor.

## Comprensión de la configuración de contexto y la política

La configuración de contexto es una parte fundamental del funcionamiento de SELinux. El contexto es una etiqueta que puede aplicarse a distintos objetos:

> [!important] Tema clave

- Archivos y directorios
- Puertos
- Procesos
- Usuarios

Las etiquetas de contexto definen la naturaleza del objeto, y las reglas de SELinux se crean para hacer coincidir las etiquetas de contexto de los objetos de origen (a menudo denominados dominios de origen o *source domains*) con las etiquetas de contexto de los objetos de destino (denominados dominios de destino o *target domains*). Por lo tanto, establecer las etiquetas de contexto correctas es una habilidad muy importante para los administradores de sistemas. Más adelante en este capítulo aprenderás cómo hacerlo.

> [!note] Nota
> Gestionar las etiquetas de contexto de SELinux es una habilidad clave para asegurar sistemas con SELinux. Sin embargo, no figura explícitamente en los objetivos del examen RHCSA. No obstante, en este capítulo te ofrezco una explicación detallada de cómo funcionan las etiquetas de contexto, ya que una discrepancia en ellas puede generar numerosos problemas relacionados con SELinux.

### Supervisión de las etiquetas de contexto actuales

Si deseas ver la configuración de contexto actual en los objetos de la lista anterior, muchos comandos admiten la opción **`-Z`**. En el Ejemplo 22-3 puedes ver cómo **`ls -1Z`** muestra la configuración de contexto de algunos directorios en el sistema de archivos `/` (la opción `-1` en este comando garantiza que la salida se muestre en una sola columna). Otros comandos también admiten la opción **`-Z`** para mostrar la configuración actual de las etiquetas de contexto. Algunos ejemplos son **`ps Zaux`**, que muestra una lista de todos los procesos junto con su etiqueta de contexto, y **`ss -Ztul`**, que muestra todos los puertos de red y la etiqueta de contexto actual asociada a cada puerto.

**Ejemplo 22-3** Visualización de etiquetas de contexto en archivos con **`ls -1Z`**

```bash
[root@server1 /]# ls -1Z
             system_u:object_r:mnt_t:s0 afs
             system_u:object_r:bin_t:s0 bin
            system_u:object_r:boot_t:s0 boot
          system_u:object_r:device_t:s0 dev
             system_u:object_r:etc_t:s0 etc
       system_u:object_r:home_root_t:s0 home
             system_u:object_r:lib_t:s0 lib
             system_u:object_r:lib_t:s0 lib64
             system_u:object_r:mnt_t:s0 media
             system_u:object_r:mnt_t:s0 mnt
             system_u:object_r:usr_t:s0 opt
            system_u:object_r:proc_t:s0 proc
         system_u:object_r:iso9660_t:s0 repo
unconfined_u:object_r:etc_runtime_t:s0 rhel10.iso
      system_u:object_r:admin_home_t:s0 root
         system_u:object_r:var_run_t:s0 run
             system_u:object_r:bin_t:s0 sbin
             system_u:object_r:var_t:s0 srv
           system_u:object_r:sysfs_t:s0 sys
             system_u:object_r:tmp_t:s0 tmp
             system_u:object_r:usr_t:s0 usr
             system_u:object_r:var_t:s0 var
```

Toda etiqueta de contexto consta siempre de tres partes diferentes:

> [!important] Tema clave

- **Usuario (*User*):** El usuario se reconoce por `_u` en la etiqueta de contexto; en el Ejemplo 22-3 está establecido como `system_u` en la mayoría de los directorios. Los usuarios de SELinux no son lo mismo que los usuarios de Linux y no son importantes para el examen RHCSA, motivo por el cual no profundizaré en su configuración, que resulta bastante compleja.
- **Rol (*Role*):** El rol se reconoce por `_r` en la etiqueta de contexto. En el Ejemplo 22-3, la mayoría de los objetos están etiquetados con el rol `object_r`. En la administración avanzada de SELinux, se pueden asignar permisos a usuarios de SELinux específicos para roles de SELinux concretos. Para el examen RHCSA, no necesitas saber cómo configurar roles.
- **Tipo (*Type*):** El contexto de tipo se reconoce por `_t` en la etiqueta de contexto. En el Ejemplo 22-3 puedes observar que se aplica una gran variedad de tipos de contexto a los directorios del sistema de archivos `/`. Asegúrate de saber cómo trabajar con los tipos de contexto, ya que es lo que el examen RHCSA espera que domines.

> [!tip] Consejo
> Para asegurarte de concentrarte en las partes que realmente importan en el examen RHCSA, solo necesitas trabajar con los tipos de contexto. Puedes ignorar sin problema las partes de usuario y rol de la etiqueta de contexto.

### Configuración de tipos de contexto

Como administrador, debes saber cómo configurar *[tipos de contexto](../Ap%C3%A9ndices/Glosario.md#^gloss045)* en los dominios de destino. Si actualmente una aplicación no funciona como esperas, a menudo puedes hacer que funcione correctamente estableciendo el contexto adecuado en el dominio de destino. En RHCSA, esta es la habilidad clave de SELinux que debes dominar.

Puedes configurar tipos de contexto en archivos, directorios y otros objetos, como los puertos de red. Centrémonos primero en esa tarea.

Existen dos comandos para establecer el tipo de contexto:

- **`semanage`:** Este es el comando que debes usar. El comando **`semanage`** escribe el nuevo contexto en la política de SELinux, desde donde se aplica al sistema de archivos.
- **`chcon`:** Este comando es solo para casos específicos y normalmente debe evitarse. El comando **`chcon`** escribe el nuevo contexto en el sistema de archivos y no en la política. Todo lo aplicado con **`chcon`** se sobrescribe cuando se reetiqueta el sistema de archivos o cuando se restaura el contexto original desde la política hacia el sistema de archivos. ¡*No* uses este comando!

> [!note] Nota
> Quizá te preguntes por qué me molesto en mencionar **`chcon`** si no deberías usarlo. Bueno, verás que el comando **`chcon`** sigue apareciendo en documentación antigua, lo que podría dar la impresión de que es un comando útil. No lo es, porque si tu sistema de archivos se reetiqueta, todos los cambios aplicados con **`chcon`** se pierden. Las acciones de reetiquetado del sistema de archivos pueden tomarte por sorpresa si eres nuevo en SELinux, y suspenderás el examen si, por accidente, ocurre un reetiquetado en un sistema de archivos donde hayas aplicado un contexto de SELinux con **`chcon`**. Así que lo repito: *No* lo uses.

> [!tip] Consejo
> Es posible que el comando **`semanage`** no esté instalado de forma predeterminada. Por suerte, puedes escribir `dnf whatprovides */semanage` para encontrar el paquete RPM `policycoreutils-python-utils` que contiene **`semanage`** y luego instalarlo. No memorices los nombres de todos los paquetes RPM relevantes; simplemente recuerda **`dnf whatprovides`**. Encontrará cualquier RPM que necesites. Consulta el [Capítulo 9](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/09%20-%20Gesti%C3%B3n%20de%20Software.md), «[Gestión de software](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/09%20-%20Gesti%C3%B3n%20de%20Software.md)», para obtener más información sobre el uso del comando **`dnf`** y la gestión de paquetes en general.

Para configurar un contexto mediante **`semanage`**, primero debes encontrar el contexto apropiado (un tema que se trata con más detalle en la siguiente sección, «Cómo encontrar el tipo de contexto que necesitas»). Una forma sencilla de encontrar el contexto adecuado es observar la configuración de contexto predeterminada en elementos ya existentes. Por ejemplo, si deseas cambiar el contexto de un `DocumentRoot` personalizado del servidor web, escribe **`ls -Z /var/www`** para ver la configuración de contexto aplicada al `DocumentRoot` predeterminado del servidor web:

```bash
[root@server1 /]# ls -Z /var/www
drwxr-xr-x. root root system_u:object_r:httpd_sys_script_exec_t:s0
cgi-bin
drwxr-xr-x. root root system_u:object_r:httpd_sys_content_t:s0 html
```

Como puedes ver, la configuración de contexto de `/var/www/html` está establecida en `httpd_sys_content_t`. (Como recordatorio, nos fijamos únicamente en el tipo de contexto porque el usuario y el rol son solo para uso avanzado). Para establecer este tipo de contexto en cualquier directorio nuevo que quieras usar como `DocumentRoot`, utiliza el siguiente comando:

```bash
semanage fcontext -a -t httpd_sys_content_t "/mydir(/.*)?"
```

En este comando, la opción **`-a`** se utiliza para añadir un tipo de contexto. Esto es lo que debes hacer para todos los directorios que hayas creado manualmente. Luego utilizas **`-t`** para cambiar el tipo de contexto (a diferencia del usuario y el rol). La última parte del comando es una expresión regular que hace referencia al directorio `/mydir` y a cualquier elemento que pueda existir dentro de dicho directorio.

Sin embargo, configurar el contexto de esta manera no es suficiente, ya que solo lo escribirás en la política y no en el sistema de archivos. Para completar el proceso, debes aplicar la configuración de la política al sistema de archivos de la siguiente manera:

```text
restorecon -R -v /mydir
```

Verás que el nuevo contexto queda aplicado, lo que permite que el proceso `httpd` acceda al directorio.

> [!tip] Consejo
> El comando **`semanage`** no es el más fácil de recordar. Afortunadamente, cuenta con excelentes páginas `man`. Escribe **`man semanage`** y pulsa **`G`** para ir hasta el final de la página `man`. Verás la sección «See Also», que menciona **`semanage-fcontext`**, dedicada a la gestión de contextos de archivos con **`semanage`**. Abre esa página `man` mediante **`man semanage-fcontext`**, escribe **`/example`** y verás muy buenos ejemplos que muestran exactamente lo que necesitas saber (consulta el Ejemplo 22-4).

**Ejemplo 22-4** Ejemplo de uso de **`semanage fcontext`** tomado de la página `man`

```text
EXAMPLE
       remember to run restorecon after you set the file context
       Add file-context for everything under /web
       # semanage fcontext -a -t httpd_sys_content_t "/web(/.*)?"
       # restorecon -R -v /web

       Substitute /home1 with /home when setting file context
       # semanage fcontext -a -e /home /home1
       # restorecon -R -v /home1

       For home directories under top level directory, for example
          /disk6/home,
       execute the following commands.
       # semanage fcontext -a -t home_root_t "/disk6"
       # semanage fcontext -a -e /home /disk6/home
       # restorecon -R -v /disk6

SEE ALSO
       selinux (8), semanage (8)
AUTHOR
       This man page was written by Daniel Walsh <dwalsh@redhat.com>
                                   20130617      semanage-fcontext(8)
```

Ahora es momento de hacer un ejercicio. En el Ejercicio 22-2 aprenderás a cambiar el `DocumentRoot` del servidor web Apache y a etiquetar el nuevo `DocumentRoot` de la forma correcta.

> [!example] Ejercicio 22-2: Configuración de una etiqueta de contexto en un DocumentRoot no predeterminado de Apache
> 1. Abre una *shell* de `root` y escribe **`dnf install httpd curl -y`**.
> 2. Escribe **`setenforce enforcing`** para asegurarte de que SELinux esté en modo `enforcing`.
> 3. Todavía desde la *shell* de `root`, escribe **`mkdir /web`**.
> 4. Escribe **`vim /web/index.html`** e introduce el siguiente contenido en el archivo: **`welcome to my web server`**.
> 5. Escribe **`vim /etc/httpd/conf/httpd.conf`** para abrir el archivo de configuración de Apache y busca el parámetro **`DocumentRoot`**. Cámbialo para que diga **`DocumentRoot "/web"`**.
> 6. En el mismo archivo de configuración `httpd.conf`, añade la siguiente sección, ya que sin ella será Apache y no SELinux quien bloquee el acceso al nuevo `DocumentRoot`:
>   ```text
>   <Directory "/web">
>       AllowOverride None
>       Require all granted
>   </Directory>
>   ```
> 7. Escribe **`systemctl enable --now httpd`** para iniciar y habilitar el servicio `httpd`. Ten en cuenta que, si el servicio `httpd` ya estaba en ejecución, tendrás que usar **`systemctl restart httpd`** para reiniciarlo y que cargue los cambios realizados en el archivo de configuración `httpd.conf`.
> 8. Escribe **`curl http://localhost`**. Verás la página web predeterminada de Red Hat y no el contenido del archivo `index.html` que acabas de crear.
> 9. Escribe **`setenforce 0`** para cambiar SELinux a modo `permissive`.
> 10. Repite el paso 7. Ahora obtendrás acceso a tu página web personalizada, lo que demuestra que SELinux estaba bloqueando el acceso.
> 11. Escribe `semanage fcontext -a -t httpd_sys_content_t "/web(/.*)?"` para aplicar la nueva etiqueta de contexto a `/web`.
> 12. Escribe **`restorecon -R -v /web`**. La opción **`-v`** (*verbose*) garantiza que veas lo que está ocurriendo y comprobarás cómo se aplica el nuevo contexto a `/web`.
> 13. Vuelve a poner SELinux en modo `enforcing` usando **`setenforce 1`**.
> 14. Escribe **`curl http://localhost`**. Tendrás acceso a tu página web personalizada porque ahora SELinux permite el acceso a ella.

### Cómo encontrar el tipo de contexto que necesitas

Una de las partes más complicadas de configurar contextos de SELinux es encontrar el contexto que necesitas. A grandes rasgos, existen cuatro enfoques:

- Consultar el entorno predeterminado.
- Leer los archivos de configuración.
- Usar **`man -k _selinux`** para encontrar páginas `man` específicas de SELinux para tu servicio.
- Utilizar los mensajes escritos en los servicios de registro del sistema por **`sealert`**.

La forma más sencilla de obtener información sobre qué contexto usar es observar la configuración predeterminada. Todo lo que instalas desde los repositorios de Red Hat en RHEL incluye su propia configuración de SELinux. Si, por ejemplo, deseas configurar un `DocumentRoot` personalizado para el servidor web, simplemente revisa el `DocumentRoot` predeterminado para ver qué contexto utiliza y aplica ese mismo.

En algunos casos, los archivos de configuración de los servicios también incluyen documentación que indica qué hacer para garantizar que la configuración modificada siga funcionando con SELinux. Si no lo encuentras en la configuración predeterminada, echa un vistazo al archivo de configuración y comprueba si contiene información útil.

Aparte de eso, existe **`sealert`**. Aprenderás más sobre esta herramienta más adelante en este capítulo, en la sección «Diagnóstico y resolución de infracciones de la política de SELinux».

La forma más potente de obtener la información de SELinux que necesitas consiste en usar **`man -k _selinux`**, que busca en la base de datos de páginas `man` aquellas que coincidan con `_selinux` en el nombre o en la descripción de la página `man`. Este enfoque te dará acceso a la documentación completa de SELinux para los servicios, lo que puede suponer una gran cantidad de información. En RHEL 10, sin embargo, estas páginas `man` no están instaladas de forma predeterminada. Para instalarlas, debes instalar el paquete `selinux-policy-doc`. En el Ejercicio 22-3 aprenderás cómo hacerlo y cómo usar las páginas `man` de SELinux.

> [!example] Ejercicio 22-3: Instalación de las páginas man específicas de SELinux
> 1. Escribe **`man -k _selinux`**. Probablemente solo verás una o dos páginas `man`.
> 2. Escribe **`dnf search selinux`**. Esto muestra varios paquetes, incluido el paquete `selinux-policy-doc`.
> 3. Instala este paquete ejecutando **`dnf install selinux-policy-doc`**.
> 4. Escribe **`man -k _selinux`**. Ahora deberías ver una larga lista de páginas `man`.
> 5. Si **`man -k _selinux`** no muestra una lista de páginas `man`, escribe **`mandb`** para actualizar la base de datos que contiene los nombres y descripciones de todas las páginas `man` instaladas.
> 6. Una vez que el comando **`mandb`** haya finalizado (esto puede tardar un minuto), escribe **`man -k _selinux`**. Verás entonces desplazarse una extensa lista de páginas `man`.
> 7. Escribe **`man -k _selinux | grep http`** para encontrar la página `man` que documenta la configuración de SELinux para el servicio `httpd` y recórrela. Observa que contiene una lista completa de todo lo que puedes hacer con SELinux en el servicio `httpd`.

## Restauración de los contextos de archivo predeterminados

En la sección anterior aprendiste cómo aplicar tipos de contexto mediante **`semanage`**. También aplicaste la configuración de contexto desde la política hacia el sistema de archivos usando **`restorecon`**. El comando **`restorecon`** resulta muy útil porque en la política están definidos los ajustes predeterminados para la mayoría de los archivos y directorios de tu equipo. Si en algún momento se aplica una configuración de contexto incorrecta, solo tienes que ejecutar **`restorecon`** para volver a aplicarla desde la política al sistema de archivos.

Usar **`restorecon`** de esta manera puede ser útil para corregir problemas en archivos nuevos. Antes de explicar cómo hacerlo, veamos cómo se aplican las nuevas configuraciones de contexto:

> [!important] Tema clave

- Si se crea un archivo nuevo, hereda la configuración de contexto del directorio padre.
- Si se copia un archivo a un directorio, esto se considera un archivo nuevo, por lo que hereda la configuración de contexto del directorio padre.
- Si se mueve un archivo, o se copia conservando sus propiedades (mediante **`cp -a`**), se mantiene la configuración de contexto original del archivo.

Especialmente la última de estas tres situaciones se soluciona fácilmente mediante **`restorecon`**. El Ejercicio 22-4 simula este problema y lo resuelve con **`restorecon`**.

> [!example] Ejercicio 22-4: Uso de restorecon para reetiquetar archivos
> 1. Desde una *shell* de `root`, escribe **`ls -Z /etc/hosts`**. Verás que el archivo tiene la etiqueta de contexto `net_conf_t`.
> 2. Escribe **`cp /etc/hosts ~`** para copiar el archivo al directorio personal de `root`. Como copiar se considera crear un archivo nuevo, la configuración de contexto del archivo `~/hosts` se establece como `admin_home_t`. Usa **`ls -Z ~/hosts`** para comprobarlo.
> 3. Escribe **`mv ~/hosts /etc`** y confirma que deseas sobrescribir el archivo existente.
> 4. Escribe **`ls -Z /etc/hosts`** para confirmar que el tipo de contexto sigue estando establecido como `admin_home_t`.
> 5. Escribe **`restorecon -v /etc/hosts`** para volver a aplicar el tipo de contexto correcto. La opción **`-v`** te muestra lo que está sucediendo.
> 6. Escribe **`touch /.autorelabel`** y reinicia tu servidor. Durante el reinicio, asegúrate de pulsar la tecla Escape para ver los mensajes de arranque. Verás que el sistema de archivos se reetiqueta automáticamente.

También es posible reetiquetar el sistema de archivos completo. Al hacerlo, se aplican al sistema de archivos todas las configuraciones de contexto definidas en la política. Dado que la política debe ser siempre la referencia principal y contener la configuración de contexto correcta, reetiquetar un sistema de archivos puede ser una buena idea. Para reetiquetar el sistema de archivos, puedes usar el comando **`restorecon -Rv /`** o crear un archivo con el nombre **`/.autorelabel`**.

Si existe el archivo `/.autorelabel`, la próxima vez que se reinicie tu servidor, el sistema de archivos se reetiquetará de forma automática. Una vez finalizado el reetiquetado del sistema de archivos, se eliminará el archivo `/.autorelabel` y el servidor volverá a reiniciarse. Usar `/.autorelabel` es una buena idea si no estás seguro de que las etiquetas de contexto actuales sean coherentes con la configuración de la política de SELinux.

A veces se produce una acción de reetiquetado de forma espontánea. Si has iniciado el servidor en un modo donde SELinux está deshabilitado mientras solucionabas problemas y has aplicado modificaciones en el sistema de archivos, SELinux normalmente detectará que el sistema de archivos cambió sin estar bajo su supervisión. Esto provocará un reetiquetado automático de todo el sistema de archivos. Ten en cuenta que, en un sistema de archivos grande, el reetiquetado puede tardar bastante tiempo; en un sistema mínimo como el que se utiliza en el examen RHCSA, un reetiquetado completo del sistema de archivos debería completarse en menos de 2 minutos.

## Gestión del acceso a puertos

Gestionar el contexto de archivos es una habilidad clave en el examen, pero no es la única que importa. Cuando los servicios se configuran para escuchar en un puerto no predeterminado, tendrás que establecer el contexto apropiado en el puerto; de lo contrario, el acceso será denegado.

Para establecer una etiqueta de puerto, debes utilizar **`semanage port`**. Si, por ejemplo, quieres que tu servidor web Apache ofrezca servicios en el puerto 8008, puedes usar **`semanage port -a -t http_port_t -p tcp 8008`**. Después de cambiar la etiqueta del puerto, no tienes que ejecutar la utilidad **`restorecon`**; el cambio surtirá efecto de inmediato. En el Ejercicio 22-5 aprenderás cómo cambiar una etiqueta de puerto.

> [!example] Ejercicio 22-5: Cambio de etiquetas de puerto
> 1. Desde una *shell* de `root`, escribe **`vim /etc/httpd/conf/httpd.conf`**. Busca la línea que comienza por la palabra *Listen* y cámbiala para que diga **`Listen 82`**.
> 2. Usa **`systemctl restart httpd`** para reiniciar el servidor Apache con esta nueva configuración. Verás un mensaje de error.
> 3. Escribe **`systemctl status httpd`**. Los mensajes de registro muestran «Permission denied … could not bind to address 0.0.0.0:82».
> 4. Usa **`setenforce 0`** para poner SELinux en modo `permissive` y **`systemctl restart httpd`** para reiniciar Apache. Ahora funcionará, con lo que habrás confirmado que los problemas los estaba provocando SELinux.
> 5. Escribe **`setenforce 1`** para volver al modo `enforcing`.
> 6. Escribe **`semanage port -a -t http_port_t -p tcp 82`** para aplicar la etiqueta de puerto correcta.
> 7. Usa **`systemctl restart httpd`**. Ahora se reiniciará sin ningún problema.

## Uso de la configuración de booleanos para modificar SELinux

La política de SELinux incluye muchas reglas. Algunas de estas reglas permiten una actividad específica, mientras que otras la deniegan. Cambiar las reglas no siempre resulta sencillo, y por eso existen los booleanos de SELinux (*SELinux Booleans*) para modificar fácilmente el comportamiento de una regla. Al aplicar un booleano, puedes cambiar múltiples reglas para permitir o denegar un comportamiento concreto.

Un ejemplo de booleano es `ftpd_anon_write`, que por defecto está configurado en `off`. Esto significa que, incluso si has configurado tu servidor FTP para permitir escrituras anónimas, el booleano seguirá denegándolas y el usuario anónimo no podrá subir ningún archivo. Si un booleano deniega una actividad concreta, esta siempre será denegada, independientemente de lo que indique el archivo de configuración. Sin embargo, lo contrario también es cierto: si el booleano permite una actividad, pero no está habilitada en el archivo de configuración, tampoco funcionará.

Para obtener una lista de los booleanos de tu sistema, puedes escribir **`getsebool -a`**. Si buscas booleanos configurados para un servicio concreto, usa **`grep`** para filtrar los resultados. En el Ejemplo 22-5 puedes ver cómo se usa este comando para mostrar los booleanos actuales relacionados con FTP.

Una forma alternativa de mostrar la configuración actual de los booleanos consiste en usar el comando **`semanage boolean -l`**. Este comando proporciona más detalles porque muestra tanto el valor actual del booleano como su valor predeterminado.

**Ejemplo 22-5** Visualización de la configuración de booleanos

```bash
root@server1 ~]# getsebool -a | grep ftp
ftp_home_dir --> off
ftpd_anon_write --> off
ftpd_connect_all_unreserved --> off
ftpd_connect_db --> off
ftpd_full_access --> off
ftpd_use_cifs --> off
ftpd_use_fusefs --> off
ftpd_use_nfs --> off
ftpd_use_passive_mode --> off
httpd_can_connect_ftp --> off
httpd_enable_ftp_server --> off
sftpd_anon_write --> off
sftpd_enable_homedirs --> off
sftpd_full_access --> off
sftpd_write_ssh_home --> off
tftp_anon_write --> off
tftp_home_dir --> off
```

Para cambiar un booleano, puedes usar **`setsebool`**. Por ejemplo, si quieres activar el booleano `ftpd_anon_write` para permitir escrituras anónimas, puedes usar **`setsebool ftpd_anon_write on`**. Este comando modifica el valor del booleano en tiempo de ejecución, pero no lo cambia de forma permanente. Para aplicar cambios permanentes a un booleano, utiliza **`setsebool -P`**. Ten en cuenta que esta operación tarda más tiempo porque es necesario recompilar partes de la política para aplicar la modificación. En el Ejercicio 22-6 aplicarás estos comandos para ver cómo funcionan los booleanos.

> [!example] Ejercicio 22-6: Trabajo con booleanos de SELinux
> 1. Desde una *shell* de `root`, escribe **`getsebool -a | grep ftp`**. Verás el booleano `ftpd_anon_write` con su valor actual establecido en `off`.
> 2. Escribe **`setsebool ftpd_anon_write on`**. Esto cambia el valor en tiempo de ejecución.
> 3. Escribe **`getsebool ftpd_anon_write`**. Muestra el valor del booleano como `on`.
> 4. Escribe **`semanage boolean -l | grep ftpd_anon`**. Observa que este comando muestra la configuración en tiempo de ejecución en `on`, pero la configuración permanente sigue en `off`.
> 5. Usa **`setsebool -P ftpd_anon_write on`** para cambiar tanto la configuración en tiempo de ejecución como la predeterminada del booleano a `on`.
> 6. Repite **`semanage boolean -l | grep ftpd_anon`**. Observa que ahora aparece configurado como `on, on`.

## Diagnóstico y resolución de infracciones de la política de SELinux

Configurar un sistema con SELinux puede ser una tarea exigente. Para facilitar la comprensión de lo que está ocurriendo, SELinux registra todo lo que hace. La fuente principal para obtener información de registro es el *[audit log](../Ap%C3%A9ndices/Glosario.md#^gloss013)*, ubicado en `/var/log/audit/audit.log`. Los mensajes de SELinux se registran con `type=AVC` en el registro de auditoría. Por lo tanto, para ver qué está haciendo SELinux, puedes ejecutar el comando **`grep AVC /var/log/audit/audit.log`**. Si se han registrado mensajes de SELinux, este comando muestra un resultado similar al del Ejemplo 22-6.

**Ejemplo 22-6** Obtención de mensajes de SELinux desde `audit.log`

```bash
[root@server1 ~]# grep AVC /var/log/audit/audit.log | grep http
type=AVC msg=audit(1559986797.093:185): avc:  denied  { getattr } for
  pid=32939 comm="httpd" path="/web/index.html" dev="dm-0"
  ino=35321780 scontext=system_u:system_r:httpd_t:s0
  tcontext=unconfined_u:object_r:default_t:s0 tclass=file permissive=0
type=AVC msg=audit(1559986797.093:186): avc:  denied  { getattr } for
  pid=32939 comm="httpd" path="/web/index.html" dev="dm-0"
  ino=35321780 scontext=system_u:system_r:httpd_t:s0
  tcontext=unconfined_u:object_r:default_t:s0 tclass=file permissive=0
type=AVC msg=audit(1559986815.360:188): avc:  denied  { getattr } for
  pid=32939 comm="httpd" path="/web/index.html" dev="dm-0"
  ino=35321780 scontext=system_u:system_r:httpd_t:s0
  tcontext=unconfined_u:object_r:default_t:s0 tclass=file permissive=0
type=AVC msg=audit(1559986815.360:189): avc:  denied  { getattr } for
  pid=32939 comm="httpd" path="/web/index.html" dev="dm-0"
  ino=35321780 scontext=system_u:system_r:httpd_t:s0
  tcontext=unconfined_u:object_r:default_t:s0 tclass=file permissive=0
type=AVC msg=audit(1559986883.549:192): avc:  denied  { getattr } for
  pid=33214 comm="httpd" path="/web/index.html" dev="dm-0"
  ino=35321780 scontext=system_u:system_r:httpd_t:s0
  tcontext=unconfined_u:object_r:default_t:s0 tclass=file permissive=0
type=AVC msg=audit(1559986883.550:193): avc:  denied  { getattr } for
  pid=33214 comm="httpd" path="/web/index.html" dev="dm-0"
ino=35321780
  scontext=system_u:system_r:httpd_t:s0   tcontext=unconfined_u:object
  _r:default_t:s0 tclass=file permissive=0
type=AVC msg=audit(1559986927.406:197): avc:  denied  { getattr } for
  pid=33214 comm="httpd" path="/web/index.html" dev="dm-0"
  ino=35321780 scontext=system_u:system_r:httpd_t:s0
  tcontext=unconfined_u:object_r:default_t:s0 tclass=file permissive=1
type=AVC msg=audit(1559986927.406:198): avc:  denied  { read } for
  pid=33214 comm="httpd" name="index.html" dev="dm-0" ino=35321780 sco
  ntext=system_u:system_r:httpd_t:s0   tcontext=unconfined_u:object_r:
default_t:s0 tclass=file permissive=1
type=AVC msg=audit(1559986927.406:198): avc:  denied  { open } for
  pid=33214 comm="httpd" path="/web/index.html" dev="dm-0"
  ino=35321780 scontext=system_u:system_r:httpd_t:s0
  tcontext=unconfined_u:object_r:default_t:s0 tclass=file permissive=1
type=AVC msg=audit(1559986927.406:199): avc:  denied  { map } for
  pid=33214 comm="httpd" path="/web/index.html" dev="dm-0"
  ino=35321780 scontext=system_u:system_r:httpd_t:s0 tcontext=unconfin
  ed_u:object_r:default_t:s0 tclass=file permissive=1
```

A primera vista, los mensajes de registro de SELinux parecen complicados. Sin embargo, si los miras un poco más de cerca, no son tan difíciles de entender. Examinemos en detalle la última línea del archivo de registro:

```text
type=AVC msg=audit(1559986927.406:199):  avc:  denied  { map } for
pid=33214 comm="httpd" path="/web/index.html" dev="dm-0"  ino=35321780
scontext=system_u:system_r:httpd_t:s0 tcontext=
unconfined_u:object_r:default_t:s0 tclass=file permissive=1
```

La primera parte relevante de esta línea es el texto `avc: denied { map }`. Eso significa que se denegó una solicitud `map`, por lo que algún proceso intentó leer atributos de un archivo y la operación fue denegada por constituir una infracción de la política. A continuación de ese mensaje, aparece `comm=httpd`, lo que indica que el comando que intentaba emitir la solicitud `getattr` era `httpd`, y también figura `path="/web/index.html"`, que es el archivo al que este proceso intentó acceder.

En la última parte de la línea de registro puedes obtener información sobre el contexto de origen y el contexto de destino. El *[contexto de origen (source context)](../Ap%C3%A9ndices/Glosario.md#^gloss238)* (que es la configuración de contexto del comando **`httpd`**) está establecido en `http_t`, y el *[contexto de destino (target context)](../Ap%C3%A9ndices/Glosario.md#^gloss261)* (que es la configuración de contexto del archivo `/web/index.html`) está establecido en `default_t`. Y, aparentemente, a SELinux no le gusta demasiado esa combinación. Por lo tanto, para resolver este problema, tendrías que reetiquetar el archivo, tal como se explicó antes en el capítulo.

### Cómo facilitar el análisis de SELinux

A partir de la información que encuentras en `audit.log`, es posible que puedas decidir qué debes hacer para solucionar el problema. El comando **`sealert`** se ofrece para proporcionar mensajes simplificados sobre los eventos relacionados con SELinux. Es posible que debas instalar **`sealert`** mediante **`dnf -y install setroubleshoot-server`**. Después de instalarlo, conviene reiniciar el servidor para asegurarte de que todos los procesos implicados se reinicien correctamente. La próxima vez que se escriba un mensaje de SELinux en el registro de auditoría, se escribirá un mensaje más fácil de entender en el *journal* de Systemd. El Ejemplo 22-7 muestra un ejemplo de salida.

**Ejemplo 22-7** **`sealert`** facilita el análisis de los registros de SELinux

```bash
[root@server1 ~]# journalctl | grep sealert
Oct 26 08:21:42 server1.example.com setroubleshoot[36518]: SELinux
  is preventing /usr/sbin/httpd from name_bind access on the tcp_
  socket port 82. For complete SELinux messages run: sealert -l
  fde99ca7-d84d-4956-beec-aa55d0a68044
Oct 26 08:21:43 server1.example.com setroubleshoot[36518]: SELinux
  is preventing /usr/sbin/httpd from name_bind access on the tcp_
  socket port 82. For complete SELinux messages run: sealert -l
  fde99ca7-d84d-4956-beec-aa55d0a68044
```

Para obtener más detalles, debes ejecutar el comando sugerido. Esto recuperará información de la base de datos de eventos de SELinux, incluidas sugerencias sobre cómo resolver el problema. El Ejemplo 22-8 muestra las primeras líneas de la salida del comando sugerido en el Ejemplo 22-7.

**Ejemplo 22-8** Exploración de los mensajes de **`sealert`**

```bash
[root@server1 ~]# sealert -l fde99ca7-d84d-4956-beec-aa55d0a68044
SELinux is preventing /usr/sbin/httpd from name_bind access on the
tcp_socket port 82.

*****  Plugin bind_ports (99.5 confidence) suggests   ****************
If you want to allow /usr/sbin/httpd to bind to network port 82
Then you need to modify the port type.
Do
# semanage port -a -t PORT_TYPE -p tcp 82
     where PORT_TYPE is one of the following: http_cache_port_t, http_
  port_t, jboss_management_port_t, jboss_messaging_port_t, ntop_
  port_t, puppet_port_t.
*****  Plugin catchall (1.49 confidence) suggests   ******************
If you believe that httpd should be allowed name_bind access on the
port 82 tcp_socket by default.
Then you should report this as a bug.
You can generate a local policy module to allow this access.
Do
allow this access for now by executing:
# ausearch -c 'httpd' --raw | audit2allow -M my-httpd
# semodule -X 300 -i my-httpd.pp

Additional Information:
```

Lo útil de **`sealert`** es que intenta analizar lo ocurrido y, con base en ese análisis, sugiere qué debes hacer para solucionar el problema. Lo menos útil es que, en algunos casos, se muestran cientos de tipos de contexto posibles y el administrador tiene que elegir el correcto. Por eso, si no sabes lo que estás haciendo, corres el riesgo de perderte por completo. En otros casos, la salida resulta muy útil, como ocurre con la del Ejemplo 22-8, que sugiere ejecutar el comando **`semanage port`** para corregir el problema.

Al trabajar con **`sealert`**, verás que se invocan distintos complementos (*plug-ins*) y cada uno tiene una puntuación de confianza. Si, como en el Ejemplo 22-8, un complemento tiene una puntuación de confianza del 99,5 por ciento mientras que el otro solo tiene un 1,49 por ciento, resulta evidente que debes optar por el primer enfoque. Lamentablemente, sin embargo, la respuesta no siempre es tan legible.

> [!tip] Consejo
> Si no estás seguro de qué intenta decirte SELinux, instala el paquete `setroubleshoot-server` y analiza lo que muestra **`sealert`**. La información que ofrece **`sealert`** suele ser mucho más legible. En ocasiones no te servirá de ayuda en absoluto, pero en otras puede resultar bastante útil.

## Resumen

Este capítulo ofreció una introducción a SELinux a nivel de RHCSA. Aprendiste por qué SELinux es necesario para la seguridad y cómo utiliza los contextos como característica principal para aplicar la seguridad. También aprendiste a configurar el modo predeterminado de SELinux y a analizar qué ocurre cuando algo sale mal.

---

## Tareas de preparación para el examen

Como se mencionó en la sección «Cómo usar este libro» de la Introducción, tienes varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 22-3 enumera una referencia de estos temas clave y el número de página donde se encuentra cada uno.

> [!important] Tema clave

**Tabla 22-3** Temas clave del Capítulo 22

| Elemento de tema clave | Descripción |
| --- | --- |
| Tabla 22-2 | Elementos fundamentales de SELinux |
| Lista | Elementos a los que se puede aplicar una etiqueta de contexto |
| Lista | Tres partes de una etiqueta de contexto |
| Lista | Cómo se aplican las nuevas configuraciones de contexto |

## Completar tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de respuestas de tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completadas para que compruebes tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[política (policy)](../Ap%C3%A9ndices/Glosario.md#^gloss177)

[contexto (context)](../Ap%C3%A9ndices/Glosario.md#^gloss043)

[enforcing](../Ap%C3%A9ndices/Glosario.md#^gloss066)

[permissive](../Ap%C3%A9ndices/Glosario.md#^gloss172)

[tipo de contexto (context type)](../Ap%C3%A9ndices/Glosario.md#^gloss045)

[registro de auditoría (audit log)](../Ap%C3%A9ndices/Glosario.md#^gloss013)

[contexto de origen (source context)](../Ap%C3%A9ndices/Glosario.md#^gloss238)

[contexto de destino (target context)](../Ap%C3%A9ndices/Glosario.md#^gloss261)

## Preguntas de repaso

Las siguientes preguntas están diseñadas para ayudarte a poner a prueba tu dominio de los conceptos, la terminología y la amplitud de tus conocimientos. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que-R1)**. Quieres poner SELinux temporalmente en modo `permissive`. ¿Qué comando utilizas? ^ch22que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que-R2)**. Necesitas una lista de todos los *booleans* disponibles. ¿Qué comando utilizas? ^ch22que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que-R3)**. No ves ninguna página `man` de SELinux específica para un servicio. ¿Qué solución debes aplicar? ^ch22que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que-R4)**. ¿Cuál es el nombre del paquete que debes instalar para obtener mensajes de registro de SELinux fáciles de leer en el registro de auditoría? ^ch22que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que-R5)**. ¿Qué comandos debes ejecutar para aplicar el tipo de contexto `httpd_sys_content_t` al directorio `/web`? ^ch22que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que-R6)**. ¿Cuándo utilizarías el comando **`chcon`**? ^ch22que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que-R7)**. ¿Qué archivo debes modificar si quieres deshabilitar SELinux por completo? ^ch22que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que-R8)**. ¿Dónde registra SELinux todos sus mensajes? ^ch22que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que-R9)**. No tienes idea de qué tipos de contexto están disponibles para el servicio `ftp`. ¿Qué comando te permite obtener información más específica? ^ch22que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch22que-R10)**. Tu servicio no funciona como se espera y quieres saber si se debe a SELinux o a otra causa. ¿Cuál es la forma más sencilla de averiguarlo? ^ch22que-R10a

---

## Laboratorio de fin de capítulo

Ahora ya sabes cómo funciona SELinux. Para practicar su administración, realiza este laboratorio de fin de capítulo sobre este servicio esencial.

## Laboratorio 22.1

1. Cambia el *document root* de Apache a **`/web`**. En este directorio, crea un archivo llamado **`index.html`** con el contenido **`welcome to my web server`**. Reinicia el proceso `httpd` e intenta acceder al servidor web. No funcionará. Resuelve el problema.
2. En el directorio personal del usuario `root`, crea un archivo llamado **`hosts`** con el siguiente contenido. Asegúrate de que este contenido coincida con la dirección IP y el nombre o nombres usados por tus servidores:
  ```text
  127.0.0.1 localhost.localdomain localhost
  192.168.4.210 server1.example.com server1
  192.168.4.220 server2.example.com server2
  ```
3. Mueve el archivo al directorio `/etc` y haz lo necesario para asignar a este archivo el contexto correcto.

---

[← Cap. 21](21%20-%20Gesti%C3%B3n%20de%20Servicios%20HTTP%20Apache.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 23 →](23%20-%20Configuraci%C3%B3n%20del%20Firewall.md)
