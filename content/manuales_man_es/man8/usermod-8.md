---
title: "usermod(8)"
description: "Modifica una cuenta de usuario"
pagina: "usermod(8)"
seccion: 8
paquete: "passwd"
version: "1:4.13+dfsg1-4ubuntu3.4"
traducido: "2026-12-25"
estado: "al día"
language: es
type: reference
tags:
  - linux
  - manual
  - man
  - man8
  - usermod
---

# USERMOD(8) — usermod

[← userdel(8)](userdel-8.md) | [Sección 8](index.md) | [Índice General](../index.md)

## NOMBRE

`usermod` — Modifica una cuenta de usuario

## SINOPSIS

```text
usermod [options] LOGIN
```

## DESCRIPCIÓN

El comando `usermod` modifica los archivos de cuentas del sistema.

## OPCIONES

Las opciones del comando `usermod` son:

### `-a`, `--append`

Añade el usuario a los grupos suplementarios. Úsela solo con la opción `-G`.

### `-b`, `--badname`

Permite nombres que no se ajustan a los estándares.

### `-c`, `--comment COMMENT`

Actualiza el campo de comentario del usuario en `/etc/passwd`, que normalmente se modifica con la utilidad `chfn(1)`.

### `-d`, `--home HOME_DIR`

El nuevo directorio de inicio de sesión del usuario.

Si se indica la opción `-m`, el contenido del directorio personal actual se mueve al directorio personal nuevo, que se crea si todavía no existe. Si el directorio personal actual no existe, no se crea el nuevo.

### `-e`, `--expiredate EXPIRE_DATE`

La fecha en la que se deshabilitará la cuenta de usuario, con el formato `YYYY-MM-DD`. Si se introduce un número entero, se interpreta como días transcurridos desde `1970-01-01`.

Un valor de `-1` o una cadena vacía deja en blanco el campo de caducidad de la cuenta en el archivo de contraseñas *shadow*. La cuenta seguirá disponible sin fecha límite.

Esta opción requiere un archivo `/etc/shadow`. Si no existe una entrada en `/etc/shadow`, se crea.

### `-f`, `--inactive INACTIVE`

Define el número de días, desde que la contraseña supera su edad máxima, durante los que el usuario todavía puede iniciar sesión si sustituye la contraseña inmediatamente. Este periodo de gracia, previo a que la cuenta quede inactiva, se almacena en el archivo de contraseñas *shadow*. Un valor de 0 desactiva una contraseña caducada sin ninguna demora. Un valor de `-1` deja en blanco el campo correspondiente del archivo de contraseñas *shadow*. Consulte `shadow(5)` para más información.

Esta opción requiere un archivo `/etc/shadow`. Si no existe una entrada en `/etc/shadow`, se crea.

### `-g`, `--gid GROUP`

El nombre o el ID numérico del nuevo grupo primario del usuario. El grupo debe existir.

Todos los archivos del directorio personal del usuario que pertenezcan a su grupo primario anterior pasarán a pertenecer a este grupo nuevo.

La propiedad de grupo de los archivos situados fuera del directorio personal del usuario debe corregirse a mano.

El cambio de la propiedad de grupo de los archivos del directorio personal tampoco se realiza si el UID del propietario del directorio es distinto del ID de usuario actual o del nuevo. Es una medida de seguridad para directorios personales especiales, como `/`.

### `-G`, `--groups GROUP1[,GROUP2,...[,GROUPN]]]`

Una lista de grupos suplementarios de los que el usuario también es miembro. Cada grupo se separa del siguiente con una coma, sin espacios intermedios. Los grupos deben existir.

Si el usuario es actualmente miembro de un grupo que no está en la lista, se le elimina de ese grupo. Este comportamiento puede cambiarse con la opción `-a`, que añade el usuario a la lista actual de grupos suplementarios.

### `-l`, `--login NEW_LOGIN`

El nombre del usuario cambia de `LOGIN` a `NEW_LOGIN`. No se cambia nada más. En concreto, probablemente deba cambiar a mano el nombre del directorio personal o de la cola de correo del usuario para que reflejen el nuevo nombre.

### `-L`, `--lock`

Bloquea la contraseña de un usuario. Coloca un `!` delante de la contraseña cifrada, lo que en la práctica la desactiva. No puede usar esta opción con `-p` ni con `-U`.

Nota: si quiere bloquear la cuenta (y no solo el acceso con contraseña), también debe establecer `EXPIRE_DATE` en 1.

### `-m`, `--move-home`

Mueve el contenido del directorio personal del usuario a la nueva ubicación. Si el directorio personal actual no existe, no se crea el nuevo.

Esta opción solo es válida en combinación con `-d` (o `--home`).

`usermod` intenta adaptar la propiedad de los archivos y copiar los modos, las ACL y los atributos extendidos, pero es posible que después haya que hacer cambios a mano.

### `-o`, `--non-unique`

Permite cambiar el ID de usuario a un valor que no es único.

Esta opción solo es válida en combinación con `-u`. La identidad de usuario es la clave que relaciona a los usuarios, por un lado, con los permisos, la propiedad de los archivos y otros aspectos que determinan el comportamiento del sistema, por otro. Por eso, más de un nombre de inicio de sesión accederá a la cuenta del UID indicado.

### `-p`, `--password PASSWORD`

Define una contraseña nueva para el usuario. Se espera que `PASSWORD` esté cifrada, tal como la devuelve `crypt(3)`.

> [!warning] Nota
> Evite usar esta opción en la línea de comandos, porque la contraseña (o la contraseña cifrada) será visible para los usuarios que listen los procesos.

La contraseña se escribe en el archivo local `/etc/passwd` o `/etc/shadow`. Puede que no coincida con la base de datos de contraseñas configurada en PAM.

Debe asegurarse de que la contraseña cumple la política de contraseñas del sistema.

### `-r`, `--remove`

Elimina al usuario de los grupos suplementarios indicados. Úsela solo con la opción `-G`.

### `-R`, `--root CHROOT_DIR`

Aplica los cambios en el directorio `CHROOT_DIR` y usa los archivos de configuración de ese directorio. Solo se admiten rutas absolutas.

### `-P`, `--prefix PREFIX_DIR`

Aplica los cambios en el árbol de directorios que empieza en `PREFIX_DIR` y usa también los archivos de configuración que se encuentran allí. Esta opción no hace *chroot* y está pensada para preparar un destino de compilación cruzada (*cross-compilation*). Tiene algunas limitaciones: no se verifican los usuarios y grupos de NIS y LDAP, la autenticación PAM usa los archivos del *host* y no hay soporte para SELinux.

### `-s`, `--shell SHELL`

Cambia la *shell* de inicio de sesión del usuario. Si `SHELL` es una cadena vacía, se deja en blanco el campo en `/etc/passwd` y el usuario inicia sesión con la *shell* predeterminada del sistema.

### `-u`, `--uid UID`

El nuevo valor del ID del usuario.

Debe ser único, salvo que se use la opción `-o`, y no puede ser negativo.

El buzón del usuario y todos los archivos que le pertenecen dentro de su directorio personal cambian automáticamente de ID de usuario.

La propiedad de los archivos situados fuera del directorio personal del usuario debe corregirse a mano.

El cambio del usuario propietario de los archivos del directorio personal tampoco se realiza si el UID del propietario del directorio es distinto del ID de usuario actual o del nuevo. Es una medida de seguridad para directorios personales especiales, como `/`.

No se realiza ninguna comprobación respecto a `UID_MIN`, `UID_MAX`, `SYS_UID_MIN` ni `SYS_UID_MAX` de `/etc/login.defs`.

### `-U`, `--unlock`

Desbloquea la contraseña de un usuario. Quita el `!` de delante de la contraseña cifrada. No puede usar esta opción con `-p` ni con `-L`.

Nota: si quiere desbloquear la cuenta (y no solo el acceso con contraseña), también debe establecer `EXPIRE_DATE` (por ejemplo, en 99999 o en el valor de `EXPIRE` de `/etc/default/useradd`).

### `-v`, `--add-subuids FIRST-LAST`

Añade un rango de UID subordinados a la cuenta del usuario.

Esta opción puede especificarse varias veces para añadir varios rangos a la cuenta de un usuario.

No se realiza ninguna comprobación respecto a `SUB_UID_MIN`, `SUB_UID_MAX` ni `SUB_UID_COUNT` de `/etc/login.defs`.

### `-V`, `--del-subuids FIRST-LAST`

Elimina un rango de UID subordinados de la cuenta del usuario.

Esta opción puede especificarse varias veces para eliminar varios rangos de la cuenta de un usuario. Cuando se especifican `--del-subuids` y `--add-subuids`, primero se eliminan todos los rangos de UID subordinados y después se añaden los nuevos.

No se realiza ninguna comprobación respecto a `SUB_UID_MIN`, `SUB_UID_MAX` ni `SUB_UID_COUNT` de `/etc/login.defs`.

### `-w`, `--add-subgids FIRST-LAST`

Añade un rango de GID subordinados a la cuenta del usuario.

Esta opción puede especificarse varias veces para añadir varios rangos a la cuenta de un usuario.

No se realiza ninguna comprobación respecto a `SUB_GID_MIN`, `SUB_GID_MAX` ni `SUB_GID_COUNT` de `/etc/login.defs`.

### `-W`, `--del-subgids FIRST-LAST`

Elimina un rango de GID subordinados de la cuenta del usuario.

Esta opción puede especificarse varias veces para eliminar varios rangos de la cuenta de un usuario. Cuando se especifican `--del-subgids` y `--add-subgids`, primero se eliminan todos los rangos de GID subordinados y después se añaden los nuevos.

No se realiza ninguna comprobación respecto a `SUB_GID_MIN`, `SUB_GID_MAX` ni `SUB_GID_COUNT` de `/etc/login.defs`.

### `-Z`, `--selinux-user SEUSER`

Define el usuario de SELinux que se asignará a `LOGIN`. Una cadena vacía (`""`) elimina la entrada correspondiente, si existe. Tenga en cuenta que el sistema *shadow* no almacena el usuario de SELinux, sino que usa `semanage(8)` para ello.

## ADVERTENCIAS

Si va a cambiar el ID numérico, el nombre o el directorio personal del usuario, debe asegurarse de que ese usuario no tenga ningún proceso en ejecución al ejecutar este comando. `usermod` lo comprueba en Linux. En otros sistemas operativos solo usa `utmp` para comprobar si el usuario tiene una sesión iniciada.

Debe cambiar a mano el propietario de los archivos `crontab` y de los trabajos de `at`.

Cualquier cambio relacionado con NIS debe hacerse en el servidor NIS.

## CONFIGURACIÓN

Las siguientes variables de configuración de `/etc/login.defs` cambian el comportamiento de esta herramienta:

### `LASTLOG_UID_MAX` (número)

El ID de usuario más alto para el que se deben actualizar las entradas de `lastlog`. Como los ID de usuario altos suelen gestionarse mediante servicios remotos de identidad y autenticación, no hace falta crear para ellos un archivo `lastlog` disperso (*sparse*) enorme.

Si la opción `LASTLOG_UID_MAX` no está presente en la configuración, no hay límite de ID de usuario para escribir entradas en `lastlog`.

### `MAIL_DIR` (cadena)

El directorio de la cola de correo (*mail spool*). Es necesario para manipular el buzón cuando se modifica o elimina la cuenta de usuario correspondiente. Si no se especifica, se usa un valor predeterminado fijado al compilar. El parámetro `CREATE_MAIL_SPOOL` de `/etc/default/useradd` determina si se debe crear la cola de correo.

### `MAIL_FILE` (cadena)

Define la ubicación de los archivos de la cola de correo de los usuarios, relativa a su directorio personal.

Los comandos `useradd`, `usermod` y `userdel` usan las variables `MAIL_DIR` y `MAIL_FILE` para crear, mover o eliminar la cola de correo del usuario.

### `MAX_MEMBERS_PER_GROUP` (número)

Número máximo de miembros por entrada de grupo. Al alcanzar el máximo, se inicia una nueva entrada (línea) de grupo en `/etc/group`, con el mismo nombre, la misma contraseña y el mismo GID.

El valor predeterminado es 0, lo que significa que no hay límite en el número de miembros de un grupo.

Esta función (grupo dividido o *split group*) permite limitar la longitud de las líneas del archivo de grupos. Sirve para asegurarse de que las líneas de los grupos NIS no superen los 1024 caracteres.

Si necesita imponer ese límite, puede usar 25.

Nota: es posible que no todas las herramientas admitan los grupos divididos, ni siquiera dentro del conjunto de herramientas Shadow. No debería usar esta variable salvo que realmente la necesite.

### `SUB_GID_MIN` (número), `SUB_GID_MAX` (número), `SUB_GID_COUNT` (número)

Si existe `/etc/subuid`, los comandos `useradd` y `newusers` asignan a cada usuario nuevo `SUB_GID_COUNT` ID de grupo sin usar del rango que va de `SUB_GID_MIN` a `SUB_GID_MAX`, salvo que el usuario ya tenga ID de grupo subordinados.

Los valores predeterminados de `SUB_GID_MIN`, `SUB_GID_MAX` y `SUB_GID_COUNT` son, respectivamente, 100000, 600100000 y 65536.

### `SUB_UID_MIN` (número), `SUB_UID_MAX` (número), `SUB_UID_COUNT` (número)

Si existe `/etc/subuid`, los comandos `useradd` y `newusers` asignan a cada usuario nuevo `SUB_UID_COUNT` ID de usuario sin usar del rango que va de `SUB_UID_MIN` a `SUB_UID_MAX`, salvo que el usuario ya tenga ID de usuario subordinados.

Los valores predeterminados de `SUB_UID_MIN`, `SUB_UID_MAX` y `SUB_UID_COUNT` son, respectivamente, 100000, 600100000 y 65536.

## ARCHIVOS

- `/etc/group`: información de las cuentas de grupo.
- `/etc/gshadow`: información protegida de las cuentas de grupo.
- `/etc/login.defs`: configuración del conjunto de herramientas de contraseñas *shadow*.
- `/etc/passwd`: información de las cuentas de usuario.
- `/etc/shadow`: información protegida de las cuentas de usuario.
- `/etc/subgid`: ID de grupo subordinados por usuario.
- `/etc/subuid`: ID de usuario subordinados por usuario.

## VÉASE TAMBIÉN

`chfn(1)`, `chsh(1)`, [passwd(1)](../man1/passwd-1.md), `crypt(3)`, `gpasswd(8)`, `groupadd(8)`, `groupdel(8)`, `groupmod(8)`, `login.defs(5)`, `subgid(5)`, `subuid(5)`, [useradd(8)](useradd-8.md), [userdel(8)](userdel-8.md)

---

[← userdel(8)](userdel-8.md) | [Sección 8](index.md) | [Índice General](../index.md)
