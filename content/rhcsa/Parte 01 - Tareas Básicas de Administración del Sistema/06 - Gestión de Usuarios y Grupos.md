---
title: "Capítulo 6: Gestión de Usuarios y Grupos"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 01 - Tareas Básicas de Administración del Sistema"
chapter: 6
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - usuarios
  - grupos
  - sudo
---

# Capítulo 6: Gestión de Usuarios y Grupos

[← Cap. 05](05%20-%20Conexi%C3%B3n%20a%20Red%20Hat%20Enterprise%20Linux.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 07 →](07%20-%20Gesti%C3%B3n%20de%20Permisos.md)

En este capítulo se tratan los siguientes temas:

- Comprender los diferentes tipos de usuarios
- Crear y gestionar cuentas de usuario
- Crear y gestionar cuentas de grupo

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Crear, eliminar y modificar cuentas de usuario locales
- Cambiar contraseñas y ajustar la caducidad de contraseñas para cuentas de usuario locales
- Crear, eliminar y modificar grupos locales y la pertenencia a grupos
- Configurar el acceso de superusuario

En un sistema Linux suelen utilizarse diversos procesos. Estos procesos necesitan acceso a recursos específicos del sistema Linux. Para determinar cómo se puede acceder a esos recursos, se distingue entre los procesos que se ejecutan en modo *kernel* y los procesos que se ejecutan sin permisos completos sobre el sistema operativo. En este último caso, las cuentas de usuario son necesarias no solo para conceder los permisos requeridos a los procesos, sino también para garantizar que las personas puedan hacer su trabajo. En este capítulo se explica cómo configurar cuentas de usuario y de grupo.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer todo este capítulo con detenimiento o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de tus conocimientos en estos temas, lee el capítulo completo. La Tabla 6-1 enumera los apartados principales de este capítulo y sus preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 6-1** Correspondencia entre secciones y preguntas de «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Comprender los diferentes tipos de usuarios | 1–4 |
| Crear y gestionar cuentas de usuario | 3–6 |
| Crear y gestionar cuentas de grupo | 7–10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que1)**. ¿Qué deberías hacer con la cuenta de usuario `root` para mejorar la seguridad del sistema? ^ch06que1a

- **a**. No establecer una contraseña.
- **b**. Permitir `sudo` sin contraseña.
- **c**. Eliminar el usuario `root`.
- **d**. Deshabilitar el inicio de sesión por SSH para el usuario `root`.

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que2)**. En una instalación predeterminada de un servidor RHEL 10, ¿de qué grupo suele necesitar ser miembro el usuario para poder usar `sudo` y ejecutar todos los comandos de administración? ^ch06que2a

- **a**. `admin`
- **b**. `root`
- **c**. `sys`
- **d**. `wheel`

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que3)**. ¿Cuál de las siguientes configuraciones de `sudo` permite a la usuaria `amy` cambiar las contraseñas de todos los usuarios excepto `root`? ^ch06que3a

- **a**. **`amy ALL=! /usr/bin/passwd root, /usr/bin/passwd`**
- **b**. **`amy ALL=/usr/bin/passwd, ! /usr/bin/passwd root`**
- **c**. **`amy ALL=passwd, ! passwd root`**
- **d**. **`amy ALL=! passwd root, passwd`**

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que4)**. ¿Cuál de los siguientes comandos muestra la sintaxis correcta para usar un comando con una tubería (*pipe*) en un entorno `sudo`? ^ch06que4a

- **a**. **`sudo -c "cat /etc/passwd | grep root"`**
- **b**. **`sudo "cat /etc/passwd | grep root"`**
- **c**. **`sudo sh -c "cat /etc/passwd | grep root"`**
- **d**. **`sudo cat /etc/passwd | grep root`**

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que5)**. ¿Qué archivo de configuración debes modificar para establecer la ubicación predeterminada de todos los directorios personales (*home*) de los nuevos usuarios? ^ch06que5a

- **a**. `/etc/login.defaults`
- **b**. `/etc/login.defs`
- **c**. `/etc/default/useradd`
- **d**. `/etc/default/login.defs`

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que6)**. ¿Qué comando te permite obtener información sobre las propiedades de la contraseña, como su caducidad? ^ch06que6a

- **a**. **`chage -l`**
- **b**. **`usermod --show`**
- **c**. **`passwd -l`**
- **d**. **`chage --show`**

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que7)**. ¿Cuál de los siguientes archivos no se procesa cuando un usuario inicia una *login shell*? ^ch06que7a

- **a**. `/etc/profile`
- **b**. `/etc/.profile`
- **c**. `~/.bashrc`
- **d**. `~/.bash_profile`

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que8)**. ¿Cuál de las siguientes ofrece la mejor opción para modificar la pertenencia de un usuario a un grupo? ^ch06que8a

- **a**. **`vigr`**
- **b**. **`vipw`**
- **c**. **`vipasswd`**
- **d**. **`usermod`**

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que9)**. ¿Qué comando se puede utilizar para listar todos los grupos de los que es miembro un usuario? ^ch06que9a

- **a**. **`userlist`**
- **b**. **`grouplist`**
- **c**. **`id`**
- **d**. **`groups`**

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que10)**. ¿Qué puedes hacer para asegurarte de que ningún usuario, excepto el usuario `root`, pueda iniciar sesión temporalmente? ^ch06que10a

- **a**. Establecer la *shell* predeterminada en `/usr/sbin/nologin`.
- **b**. Establecer la *shell* predeterminada en `/bin/false`.
- **c**. Crear un archivo con el nombre `/etc/nologin`.
- **d**. Crear un archivo con el nombre `/etc/nologin.txt`.

---

## Temas fundamentales

## Comprender los diferentes tipos de usuarios

En este capítulo aprenderás a crear y gestionar cuentas de *[usuario](../Ap%C3%A9ndices/Glosario.md#^gloss280)*. Antes de profundizar en los detalles de la gestión de usuarios, verás cómo se utilizan los usuarios en un entorno Linux.

### Usuarios en Linux

> [!important] Tema clave

En Linux existen dos formas de enfocar la seguridad del sistema: hay *[usuarios privilegiados](../Ap%C3%A9ndices/Glosario.md#^gloss188)* y hay *[usuarios sin privilegios](../Ap%C3%A9ndices/Glosario.md#^gloss279)*. El usuario privilegiado predeterminado es *[root](../Ap%C3%A9ndices/Glosario.md#^gloss213)*. Esta cuenta de usuario tiene acceso total a todo en un servidor Linux y puede trabajar en el espacio del sistema sin restricciones. La cuenta de usuario `root` está destinada a realizar tareas de administración del sistema y debería utilizarse únicamente para ese fin. Para todas las demás tareas debe usarse una cuenta de usuario sin privilegios.

En distribuciones Linux modernas como RHEL 10, la cuenta de usuario `root` suele estar deshabilitada. Durante la instalación de RHEL 10, puedes elegir qué hacer con el usuario `root`. Si creas un usuario normal y seleccionas la opción *Make This User Administrator* (Hacer administrador a este usuario), no tienes que establecer una *[contraseña](../Ap%C3%A9ndices/Glosario.md#^gloss169)* para `root`, y podrás usar **`sudo`** cuando necesites privilegios de administrador. Si deseas poder iniciar sesión directamente como `root`, puedes establecer una contraseña para el usuario `root`.

Para obtener información sobre una cuenta de usuario, puedes utilizar el comando **`id`**. Al ejecutar este comando desde la línea de comandos, puedes ver los detalles sobre el usuario actual. También puedes usarlo con otras cuentas de usuario para obtener detalles sobre ellas. El Ejemplo 6-1 muestra un ejemplo de la salida del comando.

**Ejemplo 6-1** Obtener más información sobre usuarios con **`id`**

```bash
[root@localhost ~]# id linda
uid=1001(linda) gid=1001(linda) groups=1001(linda)
```

### Trabajar como Root

En todos los sistemas Linux existe por defecto el usuario `root`, también conocido como superusuario. Esta cuenta se utiliza para administrar Linux y no tiene ningún tipo de restricción. `root`, por ejemplo, puede crear otras cuentas de usuario en el sistema. Para algunas tareas se requieren privilegios de `root`. Algunos ejemplos son instalar software, gestionar usuarios y crear particiones en dispositivos de disco. En términos generales, todas las tareas que implican acceso directo a dispositivos necesitan permisos de `root`.

Como la cuenta `root` resulta tan útil para administrar un entorno Linux, algunas personas adquieren el hábito de trabajar como `root` por defecto. Trabajar de ese modo no es recomendable, especialmente al iniciar sesión en un entorno gráfico. Cuando inicias sesión como `root` en un entorno gráfico, todas las tareas que se ejecutan también corren como `root`, lo que supone un riesgo de seguridad innecesario. Por ello, debes emplear uno de los métodos alternativos descritos en la Tabla 6-2.

> [!important] Tema clave

**Tabla 6-2** Métodos para ejecutar tareas con permisos elevados

| Método | Descripción |
| --- | --- |
| **`su`** | Abre una *subshell* como otro usuario, con la ventaja de que los comandos se ejecutan como `root` solo dentro de esa *subshell* |
| **`sudo`** | Permite a usuarios autorizados trabajar con privilegios de administrador; se puede configurar de forma sofisticada para permitir el acceso únicamente a tareas específicas |
| PolicyKit | Permite configurar utilidades gráficas para que se ejecuten con privilegios administrativos |

### Uso de `su`

Desde una ventana de terminal, puedes usar el comando **`su`** para iniciar una *subshell* en la que adoptas otra identidad. Para realizar tareas administrativas, por ejemplo, puedes iniciar sesión con una cuenta de usuario normal y escribir **`su`** para abrir una *shell* de `root`. La ventaja es que los privilegios de `root` se usan únicamente dentro de la *shell* de `root`. Sin embargo, debes introducir la contraseña de `root`, lo cual es una buena práctica desde el punto de vista de la seguridad. Esto también significa que usar **`su`** para abrir una *shell* de `root` requiere que el usuario `root` tenga una contraseña configurada.

Si escribes únicamente el comando **`su`**, se sobreentiende el nombre de usuario `root`. No obstante, **`su`** también se puede utilizar para ejecutar tareas como otro usuario. Escribe **`su linda`** para abrir una *subshell* como la usuaria `linda`, por ejemplo. Cuando usas **`su`** como usuario común, se te solicita una contraseña y, tras introducirla, adquieres las credenciales del usuario de destino:

```bash
[linda@localhost ~]$ su
Password:
[root@localhost linda]#
```

La *subshell* que se inicia al usar **`su`** es un entorno en el que puedes trabajar como la cuenta de usuario de destino, pero los ajustes del entorno de dicha cuenta no se han cargado. Si necesitas acceso completo a todo el entorno de la cuenta de usuario, puedes utilizar **`su -`** para iniciar una *login shell*. Al iniciar una *login shell*, se procesan todos los scripts que conforman el entorno del usuario, lo que te permite trabajar en un entorno exactamente igual al de haber iniciado sesión directamente como ese usuario.

> [!tip] Consejo
> Si quieres usar **`su`**, es mejor usar **`su -`** que **`su`**. Cuando se incluye el guion (**`-`**), se inicia una *login shell*; sin el **`-`**, es posible que algunas variables no queden configuradas correctamente. Por tanto, es preferible utilizar **`su -`** directamente. Pero no olvides que, para ejecutar tareas con privilegios de administrador, es todavía mejor usar **`sudo`**.

En el Ejercicio 6-1 practicarás cómo cambiar entre cuentas de usuario.

> [!example] Ejercicio 6-1: Cambiar entre cuentas de usuario
> 1. Inicia sesión en tu sistema como un usuario sin privilegios y abre una terminal.
> 2. Escribe **`whoami`** para ver qué cuenta de usuario estás utilizando actualmente. Escribe **`id`** y observa que obtienes más detalles sobre tus credenciales actuales al usar **`id`**.
> 3. Escribe **`su -`**. Cuando se te pida una contraseña, introduce la contraseña de `root`. Vuelve a escribir **`id`**. Verás que ahora eres `root`.
> 4. Escribe **`useradd bob`** para crear un usuario que puedas utilizar para pruebas.
> 5. Todavía desde la *shell* de `root`, ejecuta **`su - bob`** y confirma que puedes iniciar sesión sin introducir contraseña. Observa que el usuario `bob` ni siquiera tiene una contraseña establecida actualmente.
> 6. Escribe **`exit`** para salir de la *shell* del usuario `bob`. Escribe **`exit`** de nuevo para salir de la *shell* de `root` y volver a la *shell* del usuario normal.

> [!tip] Consejo
> Si no estableciste una contraseña para el usuario `root` durante la instalación, usa el comando **`sudo passwd root`** para configurarla ahora. Este comando te permitirá realizar todos los pasos del Ejercicio 6-1.

### `sudo`

Si un usuario que no es `root` necesita realizar una tarea específica de administración del sistema, no necesita acceso como `root`; en su lugar, el administrador del sistema puede configurar **`sudo`** para conceder a ese usuario permisos de administrador para llevar a cabo esa tarea concreta. A continuación, el usuario ejecuta la tarea anteponiendo **`sudo`** al comando (e introduciendo su propia contraseña cuando se le solicite). En lugar de ejecutar comandos como **`useradd`** como usuario `root`, puedes usar una cuenta habilitada para **`sudo`** y escribir **`sudo useradd`**. Este enfoque es sin duda más seguro porque solo tendrás permisos de administrador mientras se ejecuta ese comando específico.

Al crear un usuario de Linux durante el proceso de instalación, tal como se describe en el [Capítulo 1](01%20-%20Instalar%20Red%20Hat%20Enterprise%20Linux.md), «[Instalar Red Hat Enterprise Linux](01%20-%20Instalar%20Red%20Hat%20Enterprise%20Linux.md)», puedes optar por conceder permisos de administrador a ese usuario concreto. Si seleccionas esa opción, el usuario podrá utilizar todos los comandos administrativos mediante **`sudo`**. También es posible configurar privilegios de **`sudo`** después de la instalación haciendo que el usuario sea miembro del grupo `wheel`. Para hacerlo fácilmente, sigue este procedimiento de dos pasos:

1. Haz que la cuenta de usuario administrativa sea miembro del grupo `wheel` mediante **`usermod -aG wheel user`**.
2. Escribe **`visudo`** y asegúrate de que la línea `%wheel ALL=(ALL) ALL` esté incluida (lo está por defecto).

Aparte de este método, que daría a un usuario acceso a todos los comandos administrativos, puedes usar **`visudo`** para editar el archivo de configuración `/etc/sudoers` y conceder a un usuario acceso únicamente a comandos específicos. Por ejemplo, incluir la línea **`linda ALL=/usr/bin/useradd, /usr/bin/passwd`** en este archivo permitiría a la usuaria `linda` ejecutar únicamente los comandos **`useradd`** y **`passwd`** con privilegios administrativos.

> [!tip] Consejo
> Al utilizar **`sudo`**, se te solicita introducir una contraseña. A partir de esta contraseña, se genera un *token* que te permite ejecutar nuevos comandos **`sudo`** sin tener que introducir la contraseña de nuevo. Sin embargo, este *token* solo es válido durante cinco minutos. No obstante, es posible ampliar el tiempo de vida del *token*. Para ello, incluye lo siguiente en `/etc/sudoers` (usando **`visudo`**) para ampliar la duración del *token* a 240 minutos:
>
> ```text
> Defaults timestamp_timeout=240
> ```
>
> Si quieres configurar usuarios con privilegios específicos de **`sudo`**, ten cuidado al utilizar el comando **`passwd`**. Si un usuario tiene privilegios de **`sudo`** sobre el comando **`passwd`**, eso le permitiría establecer o cambiar también la contraseña del usuario `root`. Sin embargo, puedes evitar fácilmente este escenario añadiendo una excepción. Simplemente incluye la línea **`linda ALL=/usr/bin/useradd, /usr/bin/passwd, ! /usr/bin/passwd root`**. Esta línea permitiría a la usuaria `linda` cambiar la contraseña de todos los usuarios, pero no la de `root`.
>
> Para asignar privilegios de **`sudo`** a usuarios individuales o grupos de usuarios, puedes modificar el contenido de `/etc/sudoers` usando **`visudo`**. Una mejor práctica es crear un archivo *drop-in* en el directorio `/etc/sudoers.d`. Este archivo *drop-in* tendría exactamente el mismo contenido que la modificación que harías en `/etc/sudoers`, con la ventaja de que la configuración personalizada queda separada de la configuración estándar creada durante la instalación de Linux. Los archivos en `/etc/sudoers.d` siempre se incluyen al utilizar **`sudo`**.

> [!tip] Consejo
> Poder usar tuberías (*pipes*) en comandos **`sudo`** resulta muy práctico. Por defecto esta acción no está permitida, pero si utilizas **`sudo sh -c`**, puedes pasar como argumento cualquier comando que contenga una tubería. Por ejemplo, usa **`sudo sh -c "rpm -qa | grep ssh"`** para obtener una lista de todos los paquetes cuyo nombre contenga la cadena `"ssh"`.

### PolicyKit

La mayoría de los programas de administración con interfaz gráfica de usuario utilizan PolicyKit para autenticarse como el usuario `root`. Si un usuario normal que no es miembro del grupo `wheel` accede a una de estas aplicaciones, se le solicitará autenticación. Si un usuario que es miembro del grupo `wheel` abre una aplicación de PolicyKit, tendrá que introducir su propia contraseña. Para el examen RHCSA no necesitas conocer los detalles de PolicyKit, pero conviene saber que puedes utilizar el comando **`pkexec`** como alternativa a **`sudo`** en caso de que alguna vez pierdas por completo el acceso **`sudo`** a un sistema. En ese caso, simplemente ejecuta **`pkexec visudo`** para poder reparar la configuración de **`sudo`**.

En el Ejercicio 6-2 practicarás el trabajo con **`sudo`**.

> [!example] Ejercicio 6-2: Cambiar entre cuentas de usuario
> 1. Inicia sesión en tu sistema como el usuario **`student`** y abre una terminal.
> 2. Escribe **`sudo -i`** para abrir una *shell* de `root` mediante `sudo`. Cuando se te solicite una contraseña, introduce la contraseña asignada al usuario `student`.
> 3. Usa **`useradd betty; useradd amy`** para crear dos usuarios.
> 4. Escribe **`echo password | passwd --stdin betty; echo password | passwd --stdin amy`** para establecer la contraseña de estos dos usuarios. Este comando generará una advertencia indicando que la contraseña no es segura, pero puedes ignorarla. Escribe **`exit`** para volver a la *shell* del usuario `student`.
> 5. Usa **`su - betty`** para abrir una *shell* como la usuaria `betty`. Cuando se te pida la contraseña, introduce la que acabas de asignar a la usuaria `betty`.
> 6. Escribe **`sudo ls /root`**, introduce la contraseña de la usuaria `betty` y observa el mensaje de error.
> 7. Escribe **`exit`** para volver a la *shell* en la que eres el usuario `student`. Usa **`whoami`** para verificar el ID de usuario actual.
> 8. Escribe **`sudo sh -c 'echo "betty ALL=(ALL) ALL" > /etc/sudoers.d/betty'`** para conceder acceso completo de **`sudo`** a `betty`.
> 9. Usa **`su - betty`** para abrir una *shell* como `betty` e introduce su contraseña cuando se te solicite.
> 10. Usa **`sudo ls -l /root`** para verificar que el acceso con **`sudo`** funciona. El directorio `/root` solo puede ser consultado por el usuario `root` debido a los permisos de ese directorio.
> 11. Usa **`sudo sh -c 'echo "amy ALL=/usr/sbin/useradd, /usr/bin/passwd, ! /usr/bin/passwd root" > /etc/sudoers.d/amy'`** para permitir que la usuaria `amy` cree usuarios y restablezca contraseñas de usuarios, pero no la de `root`.
> 12. Escribe **`su - amy`** e introduce la contraseña de la usuaria `amy` cuando se te solicite.
> 13. Usa **`sudo passwd betty`** para comprobar que puedes cambiar la contraseña como la usuaria `amy`.
> 14. Usa **`sudo passwd root`** para comprobar que no está permitido cambiar la contraseña del usuario `root`.
> 15. Escribe **`exit`** y vuelve a escribir **`exit`** para regresar a la *shell* del usuario `student`. Usa **`whoami`** para verificar que te encuentras en la *shell* correcta.

## Creación y gestión de cuentas de usuario

Ahora que sabes cómo realizar tareas tanto como usuario administrativo como usuario no administrativo, es momento de aprender a gestionar cuentas de usuario en Linux. En esta sección aprenderás qué implica esta tarea.

### Cuentas de sistema y cuentas normales

Un entorno Linux típico cuenta con dos tipos de cuentas de usuario. Existen cuentas de usuario normales para las personas que necesitan trabajar en un servidor y requieren acceso limitado a los recursos de dicho servidor. Estas cuentas de usuario suelen tener una contraseña que se utiliza para autenticar al usuario en el sistema. También existen cuentas de sistema que utilizan los servicios que ofrece el servidor. Ambos tipos de cuentas de usuario comparten propiedades comunes, que se almacenan en los archivos `/etc/passwd` y `/etc/shadow`. El Ejemplo 6-2 muestra parte del contenido del archivo `/etc/passwd`.

**Ejemplo 6-2** Contenido parcial del archivo de configuración de usuarios `/etc/passwd`

```text
ntp:x:38:38::/etc/ntp:/sbin/nologin
chrony:x:994:993::/var/lib/chrony:/sbin/nologin
abrt:x:173:173::/etc/abrt:/sbin/nologin
pulse:x:171:171:PulseAudio System Daemon:/var/run/pulse:/sbin/nologin
gdm:x:42:42::/var/lib/gdm:/sbin/nologin
gnome-initial-setup:x:993:991::/run/gnome-initial-setup/:/sbin/nologin
postfix:x:89:89::/var/spool/postfix:/sbin/nologin
sshd:x:74:74:Privilege-separated SSH:/var/empty/sshd:/sbin/nologin
tcpdump:x:72:72::/:/sbin/nologin
student:x:1000:1000:user:/home/student:/bin/bash
```

> [!note] Nota
> En muchos servidores Linux, prácticamente ninguna cuenta de usuario es utilizada por personas. Muchos servidores Linux se instalan para ejecutar un servicio específico y, si las personas interactúan con ese servicio, se autentican dentro del propio servicio.

Como puedes ver en el Ejemplo 6-2, para definir una cuenta de usuario se utilizan distintos campos en `/etc/passwd`. Los campos están separados entre sí por dos puntos (`:`). A continuación se presenta un resumen de estos campos, seguido de una breve descripción de su propósito.

> [!important] Tema clave

- **Nombre de usuario (Username):** Es un nombre único para el usuario. Los nombres de usuario son importantes para asociar a un usuario con su contraseña, que se almacena por separado en `/etc/shadow` (consulta el siguiente punto). En Linux no puede haber espacios en el nombre de usuario y, por lo general, es buena práctica especificar los nombres de usuario completamente en minúsculas.
- **Contraseña (Password):** Antiguamente, el segundo campo de `/etc/passwd` se utilizaba para almacenar el *hash* de la contraseña del usuario. Dado que todos los usuarios pueden leer el archivo `/etc/passwd`, esto supone un riesgo de seguridad y, por esa razón, en los sistemas Linux actuales los *hashes* de las contraseñas se almacenan en `/etc/shadow` (que se analiza en la siguiente sección).
- **UID:** Cada usuario tiene un identificador de usuario único (*user ID*, UID). Se trata de un identificador numérico. El UID es lo que realmente determina qué puede hacer un usuario. Cuando se establecen permisos para un usuario, lo que se guarda en los metadatos del archivo es el UID (y no el nombre de usuario). El UID 0 está reservado para `root`, la cuenta de usuario sin restricciones. Los UID más bajos (normalmente hasta 999) se utilizan para cuentas de sistema, y los UID más altos (a partir de 1000 de forma predeterminada) están reservados para las personas que necesitan conectarse directamente al servidor. El rango de UID que se utiliza para crear cuentas de usuario normales se configura en `/etc/login.defs`.
- **GID:** En Linux, cada usuario es miembro de al menos un grupo. Este grupo se conoce como *grupo primario* (*primary group*) y desempeña un papel central en la gestión de permisos, como se analiza más adelante en este capítulo. Los usuarios pueden pertenecer a grupos adicionales, que se administran en el archivo `/etc/group`.
- **Campo de comentario (Comment field):** Como puedes suponer, el campo de comentario se utiliza para añadir comentarios sobre las cuentas de usuario. Este campo es opcional, pero puede emplearse para describir el propósito para el que se creó una cuenta de usuario. Algunas utilidades, como la obsoleta utilidad **`finger`**, pueden usarse para obtener información de este campo. Este campo también se conoce como el campo *[GECOS](../Ap%C3%A9ndices/Glosario.md#^gloss089)*, siglas de *General Electric Comprehensive Operating System*, y tenía un propósito específico para identificar trabajos a principios de la década de 1970, cuando General Electric todavía era un importante fabricante de servidores.
- **Directorio (Directory):** Es el directorio inicial en el que se sitúa al usuario tras iniciar sesión, también conocido como *directorio personal* (*home directory*). Si la cuenta de usuario la utiliza una persona, es el lugar donde almacenará sus archivos y programas personales. En el caso de una cuenta de usuario de sistema, constituye el entorno donde el servicio puede almacenar los archivos que necesita durante su funcionamiento.
- **Shell:** Es el programa que se inicia una vez que el usuario se ha conectado correctamente a un servidor. Para la mayoría de los usuarios será **`/bin/bash`**, el *shell* predeterminado de Linux. Para las cuentas de usuario de sistema, normalmente será un *shell* como **`/sbin/nologin`**. El comando **`/sbin/nologin`** es un comando específico que deniega silenciosamente el acceso a los usuarios (para garantizar que, si un intruso logra iniciar sesión en el servidor por accidente, no pueda obtener acceso a ningún *shell*). De forma opcional, puedes crear un archivo `/etc/nologin.txt`, en cuyo caso solo `root` podrá iniciar sesión, mientras que el resto de los usuarios verá el contenido de este archivo cuando se les deniegue el acceso.

Una parte de las propiedades del usuario se almacena en `/etc/passwd`, tal como acabamos de ver. Otra parte de la configuración de las propiedades del usuario se guarda en el archivo `/etc/shadow`. Los ajustes de este archivo se utilizan para establecer las propiedades de la contraseña. Solo el usuario `root` y los procesos que se ejecutan como `root` tienen acceso a `/etc/shadow`. El Ejemplo 6-3 muestra el contenido de `/etc/shadow`.

**Ejemplo 6-3** Contenido de ejemplo de `/etc/shadow`

```bash
[root@localhost ~]# tail -n 10 /etc/shadow
ntp:!!:20420::::::
chrony:!!:20420::::::
abrt:!!:20420::::::
pulse:!!:20420::::::
gdm:!!:20420::::::
gnome-initial-setup:!!:20420::::::
postfix:!!:20420::::::
sshd:!!:20420::::::
tcpdump:!!:20420::::::
student:$6$3VZbGx1djo6FfyZo$/Trg7Q.3foIsIFYxBm6UnHuxxBrxQxHDnDuZxgS.
We/MAuHn8HboBZzpaMD8gfm.fmlB/ML9LnuaT7CbwVXx31:20420:0:99999:7:::
```

En `/etc/shadow` se incluyen los siguientes campos:

> [!important] Tema clave

- **Nombre de inicio de sesión (Login name):** Observa que `/etc/shadow` no contiene ningún UID, sino únicamente nombres de usuario. Esto abre la posibilidad de que varios usuarios utilicen el mismo UID pero con contraseñas diferentes (lo cual, por cierto, no es recomendable).
- **Contraseña cifrada (Encrypted password):** Este campo contiene todo lo necesario para almacenar la contraseña de forma segura. Si el campo está vacío, no hay ninguna contraseña establecida y el usuario no puede iniciar sesión. Si el campo comienza con un signo de exclamación (`!`), el inicio de sesión para esta cuenta está deshabilitado actualmente.
- **Días desde el 1 de enero de 1970 en que se cambió la contraseña por última vez:** Muchos elementos en Linux hacen referencia a esta fecha, que en Linux se considera el inicio del tiempo. También se conoce como *epoch*.
- **Días antes de poder cambiar la contraseña:** Este campo permite a los administradores de sistemas aplicar una política de contraseñas más estricta, en la que no sea posible volver inmediatamente a la contraseña original justo después de haberla cambiado. Por lo general, este campo tiene el valor 0.
- **Días tras los cuales debe cambiarse la contraseña:** Este campo contiene el periodo máximo de validez de las contraseñas. Observa en la última línea del Ejemplo 6-3 que está establecido en 99.999 (unos 274 años), que es el valor predeterminado.
- **Días antes de que caduque la contraseña en los que se advierte al usuario:** Este campo se utiliza para avisar al usuario cuando se aproxima un cambio obligatorio de contraseña. Observa en la última línea del Ejemplo 6-3 que está establecido en 7 días, que es el valor predeterminado (incluso si la validez de la contraseña está establecida en 99.999 días).
- **Días tras la caducidad de la contraseña en los que se deshabilita la cuenta:** Utiliza este campo para exigir el cambio de contraseña. Una vez caducada la contraseña, el usuario ya no puede iniciar sesión. Cuando la cuenta alcanza el periodo máximo de validez, queda bloqueada. Este campo permite un periodo de gracia durante el cual el usuario puede cambiar su contraseña, pero únicamente durante el proceso de inicio de sesión. Este campo se especifica en días y no está establecido de forma predeterminada.
- **Días desde el 1 de enero de 1970 en que se deshabilita la cuenta:** Un administrador puede configurar este campo para deshabilitar una cuenta en una fecha concreta. Por lo general, este es un enfoque mejor que eliminar una cuenta, ya que se conservan todas sus propiedades y archivos asociados, pero la cuenta ya no puede utilizarse para autenticarse en el servidor. Ten en cuenta que este campo no tiene un valor predeterminado.
- **Un campo reservado que se añadió en su día «para uso futuro»:** Este campo se reservó hace mucho tiempo y probablemente nunca se utilice.

La mayoría de las propiedades de las contraseñas pueden gestionarse con los comandos **`passwd`** o **`chage`**, que se explican más adelante en este capítulo.

### Creación de usuarios

Existen muchas soluciones para crear usuarios en un servidor Linux. Para empezar, puedes editar directamente el contenido de los archivos de configuración `/etc/passwd` y `/etc/shadow` en un editor utilizando el comando **`vipw`** (con el riesgo de cometer un error que impida iniciar sesión a cualquier persona). Otra opción —y mucho mejor— es utilizar **`useradd`**, que es la utilidad que debes emplear para crear usuarios. Para eliminar usuarios, puedes usar el comando **`userdel`**. Puedes ejecutar **`userdel -r`** para eliminar un usuario junto con todo su entorno de usuario.

#### Modificación de los archivos de configuración

Crear una cuenta de usuario modificando los archivos de configuración consiste simplemente en añadir una línea a `/etc/passwd` y otra línea a `/etc/shadow`, en las que se definen la cuenta de usuario y todas sus propiedades. Sin embargo, este método para crear usuarios no es recomendable. Si cometes un error, podrías alterar la coherencia del archivo y hacer que nadie pueda iniciar sesión. Además, podrías encontrarte con problemas de bloqueo si un administrador intenta modificar el contenido del archivo directamente mientras otro administrador intenta escribir un cambio mediante alguna herramienta.

Si insistes en modificar los archivos de configuración directamente, debes utilizar **`vipw`**. Este comando abre una interfaz de edición sobre los archivos de configuración y, lo que es más importante, establece los bloqueos adecuados en ellos para evitar su corrupción. No obstante, *no* comprueba la sintaxis, así que asegúrate de saber lo que haces, porque incluso un solo error tipográfico puede dañar gravemente tu servidor. Si deseas utilizar esta herramienta para modificar el archivo `/etc/shadow`, ejecuta **`vipw -s`**. Para editar el contenido del archivo `/etc/group`, donde se definen los grupos, puedes usar un comando similar llamado **`vigr`**.

> [!note] Nota
> Es conveniente saber que **`vipw`** y **`vigr`** existen, pero es mejor no utilizar estas utilidades ni ninguna otra que abra directamente los archivos de configuración de usuarios y grupos. En su lugar, utiliza herramientas como **`useradd`** y **`groupmod`**.

#### Uso de `useradd`

La utilidad **`useradd`** es la herramienta más común en Linux para añadir usuarios. Permite crear una cuenta de usuario desde la línea de comandos empleando muchos de sus parámetros. Por ejemplo, utiliza el comando **`useradd -m -u 1201 -G sales,ops linda`** para crear una usuaria llamada `linda` que sea miembro de los grupos secundarios `sales` y `ops`, con el UID 1201, y añadirle además un directorio personal. (Los grupos secundarios se explican en la sección «Comprensión de los grupos en Linux», más adelante en este capítulo.)

#### Directorios personales

Todos los usuarios normales tienen un directorio personal (*home directory*). Para las personas, el directorio personal es el lugar donde pueden guardar sus archivos personales. Para las cuentas de sistema, el directorio personal suele contener el entorno de trabajo de dicha cuenta.

Como administrador, normalmente no cambiarás los ajustes relacionados con el directorio personal de las cuentas de sistema, porque estas se crean automáticamente mediante los scripts posteriores a la instalación de los paquetes RPM cuando se instalan los paquetes de software correspondientes. Si tienes personas que necesitan cuentas de usuario, probablemente sí querrás gestionar en cierta medida el contenido de sus directorios personales.

Al crear directorios personales (algo que ocurre de forma predeterminada cuando creas usuarios), el contenido del directorio «esqueleto» (*skeleton*) se copia en el directorio personal del usuario. El directorio esqueleto es `/etc/skel` y contiene los archivos que se copian al directorio personal del usuario en el momento en que este se crea. Estos archivos también reciben los permisos adecuados para garantizar que el nuevo usuario pueda utilizarlos y acceder a ellos.

De forma predeterminada, el directorio esqueleto contiene principalmente archivos de configuración que determinan cómo se configura el entorno del usuario. Si en tu entorno necesitas que determinados archivos estén presentes en los directorios personales de todos los usuarios, puedes encargarte de ello añadiendo dichos archivos al directorio esqueleto.

#### Shell predeterminado

La mayoría de los usuarios normales disponen habitualmente de un *shell* predeterminado. Se trata del programa que se inicia tras una autenticación exitosa. Para la mayoría de los usuarios, este *shell* está configurado en `/bin/bash`. Los usuarios de sistema no deben tener un *shell* interactivo como *shell* predeterminado; en la mayoría de los usuarios de sistema, este *shell* está configurado en `/sbin/nologin`. Para establecer o cambiar el *shell* predeterminado mediante **`useradd`** o **`usermod`**, utiliza la opción **`-s`**. Por ejemplo, puedes ejecutar **`useradd caroline -s /sbin/nologin`** para asegurarte de que esta usuaria no tenga permiso para iniciar sesión.

### Gestión de las propiedades de usuario

Para cambiar las propiedades de un usuario se aplican las mismas reglas que para crear cuentas de usuario. Puedes trabajar directamente en los archivos de configuración mediante **`vipw`** o utilizar herramientas de línea de comandos.

La utilidad de línea de comandos definitiva para modificar propiedades de usuario es **`usermod`**. Puedes utilizarla para configurar todas las propiedades de los usuarios almacenadas en `/etc/passwd` y `/etc/shadow`, además de realizar algunas tareas adicionales, como gestionar la pertenencia a grupos. Solo hay una tarea que no realiza: establecer contraseñas. Aunque **`usermod`** dispone de la opción **`-p`**, que indica «usar contraseña cifrada para la nueva contraseña», espera que tú realices el cifrado de la contraseña antes de añadir la cuenta de usuario, lo que no la hace especialmente útil. Si deseas cambiar la contraseña de un usuario, debes utilizar el comando **`passwd`** con privilegios administrativos.

### Archivos de configuración para valores predeterminados de gestión de usuarios

Al trabajar con herramientas como **`useradd`**, se asumen ciertos valores predeterminados. Estos valores se definen en dos archivos de configuración: `/etc/login.defs` y `/etc/default/useradd`. El Ejemplo 6-4 muestra el contenido de `/etc/default/useradd`.

**Ejemplo 6-4** Valores predeterminados de **`useradd`** en `/etc/default/useradd`

```bash
[root@localhost skel]# cat /etc/default/useradd
# archivo de valores predeterminados de useradd
GROUP=100
HOME=/home
INACTIVE=-1
EXPIRE=
SHELL=/bin/bash
SKEL=/etc/skel
CREATE_MAIL_SPOOL=yes
```

Como se muestra en el Ejemplo 6-4, el archivo `/etc/default/useradd` contiene algunos valores predeterminados que se aplican al utilizar **`useradd`**.

En el archivo `/etc/login.defs` se establecen diversas variables relacionadas con el inicio de sesión. Este archivo lo utilizan distintos comandos y está relacionado con la configuración del entorno adecuado para los nuevos usuarios. A continuación se enumeran algunas de las propiedades más importantes que pueden configurarse en `/etc/login.defs`:

> [!important] Tema clave

- **`ENV_PATH`:** Define la variable `$PATH`, una lista de directorios en los que se deben buscar archivos ejecutables tras iniciar sesión.
- **`PASS_MAX_DAYS`, `PASS_MIN_DAYS` y `PASS_WARN_AGE`:** Definen las propiedades predeterminadas de caducidad de contraseñas al crear nuevos usuarios.
- **`UID_MIN`:** Indica el primer UID que se utilizará al crear nuevos usuarios.
- **`CREATE_HOME`:** Indica si se debe crear o no un directorio personal para los nuevos usuarios.

### Gestión de las propiedades de contraseña

Anteriormente aprendiste acerca de las propiedades de contraseña que se pueden establecer en `/etc/shadow`. Puedes utilizar dos comandos para modificar estas propiedades para los usuarios: **`chage`** y **`passwd`**. Ambos comandos son bastante sencillos, siempre y cuando sepas para qué sirve cada opción. Por ejemplo, el comando **`passwd -n 30 -w 3 -x 90 linda`** establece para la usuaria `linda` un periodo mínimo de uso de contraseña de 30 días y una caducidad a los 90 días, generando un aviso 3 días antes de la caducidad.

Muchas de las tareas que pueden realizarse con **`passwd`** también pueden hacerse con **`chage`**. Por ejemplo, puedes utilizar **`chage -E 2030-12-31 bob`** para hacer que la cuenta del usuario `bob` caduque el 31 de diciembre de 2030. Para ver la configuración actual de gestión de contraseñas, utiliza **`chage -l`** (consulta el Ejemplo 6-5). El comando **`chage`** también cuenta con un modo interactivo; si escribes **`chage anna`**, por ejemplo, el comando te solicitará de forma interactiva todas las propiedades de contraseña que deseas configurar.

**Ejemplo 6-5** Visualización de la información de caducidad de contraseña con **`chage -l`**

```text
linux:~ # chage -l anna
Last password change                                   : Apr 11, 2025
Password expires                                       : never
Password inactive                                      : never
Account expires                                        : never
Minimum number of days between password change         : 0
Maximum number of days between password change         : 99999
Number of days of warning before password expir        : 7
```

### Creación de un entorno de usuario

Cuando un usuario inicia sesión, se crea un entorno. El entorno consiste en una serie de variables que determinan cómo trabaja el usuario. Una de esas variables es `$PATH`, que define una lista de directorios en los que se debe buscar cuando un usuario escribe un comando.

En la construcción del entorno de usuario intervienen varios archivos:

> [!important] Tema clave

- **`/etc/profile`:** Se utiliza para la configuración predeterminada de todos los usuarios al iniciar un *login shell*.
- **`/etc/bashrc`:** Se utiliza para definir valores predeterminados para todos los usuarios al iniciar un *subshell*.
- **`~/.profile`:** Configuración específica de un usuario que se aplica al iniciar un *login shell*.
- **`~/.bashrc`:** Configuración específica de un usuario que se aplica al iniciar un *subshell*.

Cuando inicias sesión, los archivos se leen en este orden y se aplican las variables y demás ajustes definidos en ellos. Si una variable o ajuste aparece en más de un archivo, prevalece el último.

En el Ejercicio 6-3 aplicarás soluciones habituales para crear cuentas de usuario.

> [!example] Ejercicio 6-3: Creación de cuentas de usuario
> 1. Desde un *shell* con **`sudo`**, escribe **`vim /etc/login.defs`** para abrir el archivo de configuración `/etc/login.defs` y cambia `PASS_MAX_DAYS` para que utilice el valor `99` antes de empezar a crear usuarios. Busca el parámetro **`CREATE_HOME`** y asegúrate de que esté configurado en `yes`.
> 2. Utiliza **`cd /etc/skel`** para ir al directorio `/etc/skel`. Escribe **`mkdir photos`** y **`mkdir files`** para añadir dos directorios predeterminados a todos los directorios personales de usuario. Modifica también el contenido del archivo `.bashrc` para incluir la línea **`export EDITOR=/usr/bin/vim`**, que establece el editor predeterminado para las herramientas que necesitan modificar archivos de texto.
> 3. Escribe **`useradd linda`** para crear una cuenta para la usuaria `linda`. A continuación, escribe **`id linda`** para verificar que `linda` es miembro de un grupo llamado `linda` y de ningún otro. Verifica también que los directorios `photos` y `files` se hayan creado en el directorio personal de la usuaria `linda`.
> 4. Utiliza **`passwd linda`** para establecer una contraseña para el usuario que acabas de crear. Usa la contraseña **`password`**.
> 5. Escribe **`passwd -n 30 -w 3 -x 90 linda`** para cambiar las propiedades de la contraseña. Este comando establece que la contraseña caduque a los 90 días (**`-x 90`**). Tres días antes de la caducidad, la usuaria recibirá una advertencia (**`-w 3`**), y la contraseña deberá utilizarse durante al menos 30 días (**`-n 30`**) antes de poder cambiarse.
> 6. Crea algunos usuarios más —en este caso `lucy`, `lori` y `bob`— mediante **`for i in lucy lori bob; do useradd $i; done`**. Es posible que recibas un mensaje de error indicando que los usuarios ya existen; puedes ignorarlo con seguridad.
> 7. Utiliza **`grep lori /etc/passwd /etc/shadow /etc/group`**. Esto muestra al usuario `lori` creado en los tres archivos críticos y confirma que se han configurado correctamente.

## Creación y gestión de cuentas de grupo

Todo usuario de Linux debe ser miembro de al menos un grupo. En esta sección aprenderás a gestionar la configuración de las cuentas de grupo en Linux.

### Comprensión de los grupos en Linux

Un usuario de Linux puede ser miembro de dos tipos diferentes de *[grupos](../Ap%C3%A9ndices/Glosario.md#^gloss092)*. En primer lugar, existe el *[grupo primario](../Ap%C3%A9ndices/Glosario.md#^gloss183)*. Todo usuario debe ser miembro de un grupo primario y solo tiene uno. Cuando un usuario crea un archivo, su grupo primario se convierte en el grupo propietario del archivo. (La propiedad de archivos se trata en detalle en el [Capítulo 7](07%20-%20Gesti%C3%B3n%20de%20Permisos.md), «[Gestión de Permisos](07%20-%20Gesti%C3%B3n%20de%20Permisos.md)»). Además, un usuario puede acceder a todos los archivos a los que tenga acceso su grupo primario. La pertenencia al grupo primario del usuario se define en `/etc/passwd`; el grupo en sí se almacena en el archivo de configuración `/etc/group`.

El usuario puede ser miembro de un *[grupo secundario](../Ap%C3%A9ndices/Glosario.md#^gloss222)* además de su grupo primario. Los grupos secundarios son importantes para obtener acceso a archivos. Si el usuario pertenece a un grupo que tiene acceso a determinados archivos, también obtendrá acceso a dichos archivos. Trabajar con grupos secundarios resulta especialmente importante en entornos donde Linux se utiliza como servidor de archivos para permitir que personas de distintos departamentos compartan archivos entre sí. También has visto cómo la pertenencia a un grupo secundario puede emplearse para otorgar privilegios administrativos a un usuario mediante **`sudo`**, haciéndolo miembro del grupo `wheel`.

### Creación de grupos

Al igual que sucede al crear usuarios, también existen diferentes opciones para crear grupos. Los archivos de configuración de grupos pueden modificarse directamente con **`vigr`** o mediante la utilidad de línea de comandos **`groupadd`**.

#### Creación de grupos con `vigr`

Con el comando **`vigr`** se abre una interfaz de edición directamente sobre el archivo de configuración `/etc/group`. En este archivo, los grupos se definen mediante cuatro campos por grupo (consulta el Ejemplo 6-6).

**Ejemplo 6-6** Contenido de ejemplo de `/etc/group`

```text
kvm:x:36:qemu
qemu:x:107:
libstoragemgmt:x:994:
rpc:x:32:
rpcuser:x:29:
```

En `/etc/group` se utilizan los siguientes campos:

- **Nombre del grupo:** Como sugiere el nombre del campo, contiene el nombre del grupo.
- **Contraseña del grupo:** Cuando corresponde, este campo contiene una contraseña de grupo, una característica que ya casi no se utiliza. Una contraseña de grupo puede servir para que los usuarios se unan temporalmente al grupo y obtengan acceso a los archivos a los que dicho grupo tiene acceso. Si se utiliza una contraseña de grupo, esta se almacena en el archivo `/etc/gshadow`, ya que solo `root` puede acceder a ese archivo.
- **ID del grupo:** Este campo contiene un número de identificación numérico único para el grupo.
- **Miembros:** Aquí figuran los nombres de los usuarios que pertenecen a este grupo como grupo secundario. Ten en cuenta que este campo no muestra a los usuarios que pertenecen a este grupo como su grupo primario.

#### Uso de `groupadd` para crear grupos

Otro método para crear nuevos grupos consiste en utilizar el comando **`groupadd`**. Para usarlo, basta con escribir **`groupadd`** seguido del nombre del grupo que deseas añadir. Existen algunas opciones avanzadas, pero la única relevante es **`-g`**, que permite especificar un ID de grupo al crearlo.

### Gestión de propiedades de grupo

Para gestionar las propiedades de un grupo está disponible **`groupmod`**. Puedes usar este comando para cambiar el nombre o el ID del grupo, pero no permite añadir miembros al grupo. Ten en cuenta que cambiar cualquiera de estas propiedades puede ser una mala idea, ya que puede afectar a los archivos ya existentes cuya propiedad pertenezca a ese grupo. Para añadir miembros se utiliza **`usermod`**. Como se vio anteriormente, **`usermod -aG`** añade usuarios a nuevos grupos que se utilizarán como sus grupos secundarios. Dado que un grupo no tiene muchas propiedades, es bastante habitual gestionarlas directamente en el archivo `/etc/group` mediante el comando **`vigr`**.

En el Ejercicio 6-4 crearás dos grupos y añadirás algunos usuarios como miembros de estos grupos.

> [!tip] Consejo
> Debido a que la pertenencia de un usuario a grupos se define en dos ubicaciones distintas, puede resultar difícil saber exactamente a qué grupos pertenece un usuario. Un comando práctico para comprobarlo es **`groupmems`**. Por ejemplo, puedes usar el comando **`groupmems -g sales -l`** para ver qué usuarios son miembros del grupo `sales`. Este comando muestra tanto a los usuarios que pertenecen a ese grupo como asignación de grupo secundario como a los usuarios que pertenecen a él como asignación de grupo primario.

> [!example] Ejercicio 6-4: Trabajo con grupos
> 1. Abre una *shell* con **`sudo`** y escribe **`groupadd sales`** seguido de **`groupadd account`** para añadir los grupos con los nombres `sales` y `account`.
> 2. Utiliza **`usermod`** para añadir los usuarios `linda` y `lucy` al grupo `sales`, y los usuarios `lori` y `bob` al grupo `account`:
>   ```text
>   usermod -aG sales linda
>   usermod -aG sales lucy
>   usermod -aG account lori
>   usermod -aG account bob
>   linux:~ # id linda
>   ```
> 3. Escribe **`id linda`** para verificar que la usuaria `linda` se ha añadido correctamente al grupo `sales`. En el resultado de este comando verás que `linda` está asignada a un grupo llamado `linda`. Este es el grupo primario de la usuaria `linda` y se indica con el campo `gid`. El parámetro **`groups`** muestra todos los grupos de los que la usuaria `linda` es miembro actualmente, lo que incluye el grupo primario así como el grupo secundario `sales` al que acaba de ser asignada.
>   ```text
>   uid=1000(linda) gid=1000(linda)
>   groups=1000(linda),1001(sales)
>   ```

## Resumen

En este capítulo aprendiste a crear y gestionar usuarios y grupos. Aprendiste qué archivos de configuración se utilizan para almacenar usuarios y grupos, y qué propiedades se emplean en dichos archivos. También conociste qué utilidades están disponibles para gestionar cuentas de usuario y de grupo.

---

## Tareas de preparación para el examen

Como se mencionó en la sección «Cómo usar este libro» de la Introducción, dispones de varias opciones para prepararte para el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación Final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 6-3 ofrece una referencia de estos temas clave y el número de página donde se encuentra cada uno.

> [!important] Tema clave

**Tabla 6-3** Temas clave del Capítulo 6

| Elemento de tema clave | Descripción |
| --- | --- |
| Sección | Usuarios en Linux |
| Tabla 6-2 | Métodos para ejecutar tareas con permisos elevados |
| Lista | Descripción de los campos de cuenta de usuario en `/etc/passwd` |
| Lista | Descripción de los campos de propiedades de contraseña en `/etc/shadow` |
| Lista | Propiedades importantes que pueden configurarse desde `/etc/login.defs` |
| Lista | Archivos que intervienen en la construcción del entorno de usuario |

## Completar tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de Memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de Respuestas de Tablas de Memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completas para que puedas comprobar tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[usuario](../Ap%C3%A9ndices/Glosario.md#^gloss280)

[usuario privilegiado](../Ap%C3%A9ndices/Glosario.md#^gloss188)

[usuario sin privilegios](../Ap%C3%A9ndices/Glosario.md#^gloss279)

[root](../Ap%C3%A9ndices/Glosario.md#^gloss213)

[contraseña](../Ap%C3%A9ndices/Glosario.md#^gloss169)

[GECOS](../Ap%C3%A9ndices/Glosario.md#^gloss089)

[grupo](../Ap%C3%A9ndices/Glosario.md#^gloss092)

[grupo primario](../Ap%C3%A9ndices/Glosario.md#^gloss183)

[grupo secundario](../Ap%C3%A9ndices/Glosario.md#^gloss222)

## Preguntas de repaso

Las siguientes preguntas están diseñadas para ayudarte a poner a prueba tu conocimiento sobre conceptos y terminología, así como la amplitud de tus conocimientos. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que-R1)**. ¿Cuál es el nombre del parámetro predeterminado que puedes modificar para ampliar el tiempo de vida del *token* de **`sudo`** que se genera tras introducir la contraseña de **`sudo`**? ^ch06que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que-R2)**. ¿Cuál es el archivo de configuración donde se define **`sudo`**? ^ch06que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que-R3)**. ¿Qué comando debes utilizar para modificar una configuración de **`sudo`**? ^ch06que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que-R4)**. ¿Qué puedes hacer si has cometido un error en la configuración de **`sudo`** y, a causa de dicho error, **`sudo`** ha dejado de funcionar, suponiendo que el usuario `root` no tiene una contraseña establecida? ^ch06que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que-R5)**. ¿Cuántos grupos puedes asignar a una cuenta de usuario en `/etc/passwd`? ^ch06que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que-R6)**. Si quieres conceder a un usuario acceso a todos los comandos de administración mediante **`sudo`**, ¿de qué grupo debes hacerlo miembro? ^ch06que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que-R7)**. ¿Qué comando debes usar para modificar manualmente el archivo `/etc/group`? ^ch06que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que-R8)**. ¿Qué dos comandos puedes utilizar para cambiar la información de contraseña de un usuario? ^ch06que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que-R9)**. ¿Cuál es el nombre del archivo donde se almacenan las contraseñas de los usuarios? ^ch06que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch06que-R10)**. ¿Cuál es el nombre del archivo donde se almacenan las cuentas de grupo? ^ch06que-R10a

---

## Laboratorios de fin de capítulo

Ahora ya sabes cómo configurar un entorno en el que las cuentas de usuario pueden iniciar sesión en tu servidor y acceder a sus recursos. En estos laboratorios de fin de capítulo aprenderás a configurar un entorno para usuarios y grupos.

## Laboratorio 6.1

Configura un entorno de grupos compartidos que cumpla los siguientes requisitos:

- Crea dos grupos: `sales` y `account`.
- Crea los usuarios `joanna`, `john`, `laura` y `beatrix`. Asegúrate de que su grupo primario esté configurado como un grupo privado que tenga el mismo nombre que el usuario.
- Haz que `joanna` y `john` sean miembros del grupo `sales`, y que `laura` y `beatrix` sean miembros del grupo `account`.
- Establece una política de contraseñas que exija a los usuarios cambiar su contraseña cada 90 días.

## Laboratorio 6.2

Crea una configuración de **`sudo`** que permita al usuario `bill` gestionar propiedades y contraseñas de usuarios, pero que no le permita cambiar la contraseña del usuario `root`.

---

[← Cap. 05](05%20-%20Conexi%C3%B3n%20a%20Red%20Hat%20Enterprise%20Linux.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 07 →](07%20-%20Gesti%C3%B3n%20de%20Permisos.md)
