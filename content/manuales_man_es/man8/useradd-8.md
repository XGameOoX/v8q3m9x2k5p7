---
title: "useradd(8)"
description: "Crea un usuario nuevo o actualiza la información predeterminada de los usuarios nuevos"
pagina: "useradd(8)"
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
  - useradd
---

# USERADD(8) — useradd

[← ufw(8)](ufw-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [userdel(8) →](userdel-8.md)

## NOMBRE

`useradd` — Crea un usuario nuevo o actualiza la información predeterminada de los usuarios nuevos

## SINOPSIS

```text
useradd [options] LOGIN
useradd -D
useradd -D [options]
```

## DESCRIPCIÓN

`useradd` es una utilidad de bajo nivel para añadir usuarios. En Debian, los administradores normalmente deben usar `adduser(8)` en su lugar.

Cuando se invoca sin la opción `-D`, el comando `useradd` crea una cuenta de usuario nueva con los valores especificados en la línea de comandos más los valores predeterminados del sistema. Según las opciones usadas, `useradd` actualiza archivos del sistema y también puede crear el directorio personal del usuario nuevo y copiar los archivos iniciales.

De forma predeterminada, también se crea un grupo para el usuario nuevo (véanse `-g`, `-N`, `-U` y `USERGROUPS_ENAB`).

## OPCIONES

Las opciones del comando `useradd` son:

### `--badname`

Permite nombres que no se ajustan a los estándares.

### `-b`, `--base-dir BASE_DIR`

El directorio base predeterminado del sistema si no se especifica `-d HOME_DIR`. `BASE_DIR` se concatena con el nombre de la cuenta para definir el directorio personal.

Si no se especifica esta opción, `useradd` usa el directorio base indicado por la variable `HOME` de `/etc/default/useradd` o, en su defecto, `/home`.

### `-c`, `--comment COMMENT`

Cualquier cadena de texto. Suele ser una breve descripción de la cuenta y actualmente se usa como campo para el nombre completo del usuario.

### `-d`, `--home-dir HOME_DIR`

El usuario nuevo se crea con `HOME_DIR` como directorio de inicio de sesión. De forma predeterminada, se añade el nombre `LOGIN` a `BASE_DIR` y se usa el resultado como nombre del directorio. Si el directorio `HOME_DIR` no existe, se crea, salvo que se especifique la opción `-M`.

### `-D`, `--defaults`

Véase más abajo la subsección «Cambiar los valores predeterminados».

### `-e`, `--expiredate EXPIRE_DATE`

La fecha en la que se deshabilitará la cuenta de usuario, con el formato `YYYY-MM-DD`.

Si no se especifica, `useradd` usa la fecha de caducidad predeterminada indicada por la variable `EXPIRE` de `/etc/default/useradd` o, en su defecto, una cadena vacía (sin caducidad).

### `-f`, `--inactive INACTIVE`

Define el número de días, desde que la contraseña supera su edad máxima, durante los que se espera que el usuario la sustituya. El valor se almacena en el archivo de contraseñas *shadow*. Un valor de 0 desactiva una contraseña caducada sin ninguna demora. Un valor de `-1` deja en blanco el campo correspondiente del archivo de contraseñas *shadow*. Consulte `shadow(5)` para más información.

Si no se especifica, `useradd` usa el periodo de inactividad predeterminado indicado por la variable `INACTIVE` de `/etc/default/useradd` o, en su defecto, `-1`.

### `-F`, `--add-subids-for-system`

Actualiza `/etc/subuid` y `/etc/subgid` incluso al crear una cuenta de sistema con la opción `-r`.

### `-g`, `--gid GROUP`

El nombre o el número del grupo primario del usuario. El nombre de grupo debe existir. Un número de grupo debe corresponder a un grupo ya existente.

Si no se especifica, el comportamiento de `useradd` depende de la variable `USERGROUPS_ENAB` de `/etc/login.defs`:

- Si la variable vale `yes` (o se especifica `-U`/`--user-group` en la línea de comandos), se crea un grupo para el usuario con su mismo nombre de inicio de sesión.
- Si la variable vale `no` (o se especifica `-N`/`--no-user-group` en la línea de comandos), `useradd` establece como grupo primario del usuario nuevo el valor indicado por la variable `GROUP` de `/etc/default/useradd` o, en su defecto, 100.

### `-G`, `--groups GROUP1[,GROUP2,...[,GROUPN]]]`

Una lista de grupos suplementarios de los que el usuario también es miembro. Cada grupo se separa del siguiente con una coma, sin espacios intermedios. Los grupos están sujetos a las mismas restricciones que el grupo indicado con la opción `-g`. De forma predeterminada, el usuario solo pertenece al grupo inicial.

### `-h`, `--help`

Muestra un mensaje de ayuda y termina.

### `-k`, `--skel SKEL_DIR`

El directorio esqueleto (*skeleton*), que contiene los archivos y directorios que se copiarán en el directorio personal del usuario cuando `useradd` lo cree.

Esta opción solo es válida si se especifica la opción `-m` (o `--create-home`).

Si no se establece esta opción, el directorio esqueleto lo define la variable `SKEL` de `/etc/default/useradd` o, en su defecto, es `/etc/skel`.

Si es posible, se copian las ACL y los atributos extendidos.

### `-K`, `--key KEY=VALUE`

Sustituye los valores predeterminados de `/etc/login.defs` (`UID_MIN`, `UID_MAX`, `UMASK`, `PASS_MAX_DAYS` y otros).

Ejemplo: puede usar `-K PASS_MAX_DAYS=-1` al crear una cuenta para desactivar la caducidad de la contraseña. Se pueden especificar varias opciones `-K`, por ejemplo: `-K UID_MIN=100 -K UID_MAX=499`.

Por compatibilidad con versiones anteriores de `useradd` en Debian, también se admite la opción `-O`.

### `-l`, `--no-log-init`

No añade el usuario a las bases de datos `lastlog` y `faillog`.

De forma predeterminada, las entradas del usuario en las bases de datos `lastlog` y `faillog` se reinician para evitar que se reutilice la entrada de un usuario eliminado anteriormente.

Si no se especifica esta opción, `useradd` también consulta la variable `LOG_INIT` de `/etc/default/useradd`. Si vale `no`, el usuario no se añade a las bases de datos `lastlog` y `faillog`.

### `-m`, `--create-home`

Crea el directorio personal del usuario si no existe. Los archivos y directorios contenidos en el directorio esqueleto (que se puede definir con la opción `-k`) se copian en el directorio personal.

De forma predeterminada, si no se especifica esta opción y `CREATE_HOME` no está habilitada, no se crea ningún directorio personal.

El directorio donde se crea el directorio personal del usuario debe existir y tener el contexto de SELinux y los permisos adecuados. De lo contrario, no se podrá crear el directorio personal ni acceder a él.

### `-M`, `--no-create-home`

No crea el directorio personal del usuario, aunque la configuración global de `/etc/login.defs` (`CREATE_HOME`) valga `yes`.

### `-N`, `--no-user-group`

No crea un grupo con el mismo nombre que el usuario, sino que añade el usuario al grupo especificado con la opción `-g` o con la variable `GROUP` de `/etc/default/useradd`.

El comportamiento predeterminado (si no se especifican las opciones `-g`, `-N` ni `-U`) lo define la variable `USERGROUPS_ENAB` de `/etc/login.defs`.

### `-o`, `--non-unique`

Permite crear una cuenta con un UID ya existente.

Esta opción solo es válida en combinación con `-u`. La identidad de usuario es la clave que relaciona a los usuarios, por un lado, con los permisos, la propiedad de los archivos y otros aspectos que determinan el comportamiento del sistema, por otro. Por eso, más de un nombre de inicio de sesión accederá a la cuenta del UID indicado.

### `-p`, `--password PASSWORD`

Define una contraseña inicial para la cuenta. Se espera que `PASSWORD` esté cifrada, tal como la devuelve `crypt(3)`. Dentro de un *script* de *shell*, esta opción permite crear lotes de usuarios de forma eficiente.

Sin esta opción, la cuenta nueva queda bloqueada y sin contraseña definida, es decir, con un único signo de exclamación en el campo correspondiente de `/etc/shadow`. En ese estado, el usuario no puede acceder a la cuenta ni definir él mismo una contraseña.

> [!warning] Nota
> Evite usar esta opción en la línea de comandos, porque la contraseña (o la contraseña cifrada) será visible para los usuarios que listen los procesos.

Debe asegurarse de que la contraseña cumple la política de contraseñas del sistema.

### `-r`, `--system`

Crea una cuenta de sistema.

Los usuarios de sistema se crean sin información de caducidad en `/etc/shadow`. Sus identificadores numéricos se eligen en el rango `SYS_UID_MIN`-`SYS_UID_MAX`, definido en `/etc/login.defs`, en lugar de `UID_MIN`-`UID_MAX` (y sus equivalentes de GID para la creación de grupos).

Tenga en cuenta que `useradd` no crea un directorio personal para estos usuarios, sea cual sea el valor predeterminado de `/etc/login.defs` (`CREATE_HOME`). Si quiere que se cree un directorio personal para una cuenta de sistema, tiene que especificar la opción `-m`.

Tenga en cuenta que esta opción no actualiza `/etc/subuid` ni `/etc/subgid`. Si quiere que se actualicen esos archivos para una cuenta de sistema, tiene que especificar la opción `-F`.

### `-R`, `--root CHROOT_DIR`

Aplica los cambios en el directorio `CHROOT_DIR` y usa los archivos de configuración de ese directorio. Solo se admiten rutas absolutas.

### `-P`, `--prefix PREFIX_DIR`

Aplica los cambios a los archivos de configuración del sistema de archivos raíz que se encuentra bajo el directorio `PREFIX_DIR`. Esta opción no hace *chroot* y está pensada para preparar un destino de compilación cruzada (*cross-compilation*). Tiene algunas limitaciones: no se verifican los usuarios y grupos de NIS y LDAP, la autenticación PAM usa los archivos del *host* y no hay soporte para SELinux.

### `-s`, `--shell SHELL`

Establece la ruta de la *shell* de inicio de sesión del usuario. Sin esta opción, el sistema usa la variable `SHELL` especificada en `/etc/default/useradd`. Si tampoco está definida, el campo de la *shell* en `/etc/passwd` queda vacío.

### `-u`, `--uid UID`

El valor numérico del ID del usuario. Debe ser único, salvo que se use la opción `-o`, y no puede ser negativo. De forma predeterminada, se usa el menor ID que sea mayor o igual que `UID_MIN` y mayor que el de todos los demás usuarios.

Véanse también la opción `-r` y la descripción de `UID_MAX`.

### `-U`, `--user-group`

Crea un grupo con el mismo nombre que el usuario y añade el usuario a ese grupo.

El comportamiento predeterminado (si no se especifican las opciones `-g`, `-N` ni `-U`) lo define la variable `USERGROUPS_ENAB` de `/etc/login.defs`.

### `-Z`, `--selinux-user SEUSER`

Define el usuario de SELinux de la cuenta nueva. Sin esta opción, SELinux usa el usuario predeterminado. Tenga en cuenta que el sistema *shadow* no almacena el usuario de SELinux, sino que usa `semanage(8)` para ello.

### Cambiar los valores predeterminados

Cuando se invoca solo con la opción `-D`, `useradd` muestra los valores predeterminados actuales. Cuando se invoca con `-D` y otras opciones, actualiza los valores predeterminados de las opciones especificadas. Las opciones válidas para cambiar valores predeterminados son:

#### `-b`, `--base-dir BASE_DIR` (con `-D`)

Establece el prefijo de ruta del directorio personal de los usuarios nuevos. Si no se usa la opción `-d` al crear una cuenta nueva, el nombre del usuario se añade al final de `BASE_DIR` para formar el nombre del directorio personal.

Esta opción establece la variable `HOME` en `/etc/default/useradd`.

#### `-e`, `--expiredate EXPIRE_DATE` (con `-D`)

Establece la fecha en la que se deshabilitan las cuentas de usuario recién creadas.

Esta opción establece la variable `EXPIRE` en `/etc/default/useradd`.

#### `-f`, `--inactive INACTIVE` (con `-D`)

Define el número de días, desde que la contraseña supera su edad máxima, durante los que se espera que el usuario la sustituya. Consulte `shadow(5)` para más información.

Esta opción establece la variable `INACTIVE` en `/etc/default/useradd`.

#### `-g`, `--gid GROUP` (con `-D`)

Establece el grupo primario predeterminado de los usuarios recién creados. Acepta nombres de grupo o un ID numérico de grupo. El grupo indicado debe existir y el GID debe tener una entrada existente.

Esta opción establece la variable `GROUP` en `/etc/default/useradd`.

#### `-s`, `--shell SHELL` (con `-D`)

Define la *shell* de inicio de sesión predeterminada de los usuarios nuevos.

Esta opción establece la variable `SHELL` en `/etc/default/useradd`.

## NOTAS

El administrador del sistema es responsable de colocar los archivos de usuario predeterminados en el directorio `/etc/skel/` (o en cualquier otro directorio esqueleto especificado en `/etc/default/useradd` o en la línea de comandos).

## ADVERTENCIAS

No se puede añadir un usuario a un grupo de NIS o LDAP. Esto debe hacerse en el servidor correspondiente.

Del mismo modo, si el nombre de usuario ya existe en una base de datos de usuarios externa, como NIS o LDAP, `useradd` rechaza la solicitud de creación de la cuenta.

Los nombres de usuario solo pueden contener letras minúsculas y mayúsculas, dígitos, guiones bajos o guiones. Pueden terminar con un signo de dólar. No se permiten guiones al principio del nombre. Tampoco se permiten los nombres totalmente numéricos ni los nombres `.` o `..`. No se recomienda usar nombres que empiecen con el carácter `.`, porque sus directorios personales quedarán ocultos en la salida de `ls`.

En Debian, las únicas restricciones son que el nombre de usuario no empiece con un guion (`-`), un signo más (`+`) ni una virgulilla (`~`), y que no contenga dos puntos (`:`), una coma (`,`) ni espacios en blanco (espacio, fin de línea `\n`, tabulación `\t`, etc.). Tenga en cuenta que usar una barra (`/`) puede romper el algoritmo predeterminado que define el directorio personal del usuario.

En Ubuntu se aplican las mismas restricciones que en Debian y, además, el nombre de usuario no puede ser totalmente numérico. Esto incluye la sintaxis octal y la hexadecimal.

Los nombres de usuario pueden tener como máximo 32 caracteres.

## CONFIGURACIÓN

Las siguientes variables de configuración de `/etc/login.defs` cambian el comportamiento de esta herramienta:

### `CREATE_HOME` (booleano)

Indica si se debe crear de forma predeterminada un directorio personal para los usuarios nuevos.

Este ajuste no se aplica a los usuarios de sistema y puede sustituirse en la línea de comandos.

### `GID_MAX` (número), `GID_MIN` (número)

Rango de ID de grupo que usan `useradd`, `groupadd` o `newusers` para crear grupos normales.

El valor predeterminado de `GID_MIN` es 1000 y el de `GID_MAX` es 60000.

### `HOME_MODE` (número)

El modo (permisos) de los directorios personales nuevos. Si no se especifica, se usa `UMASK` para crear el modo.

`useradd` y `newusers` lo usan para establecer el modo del directorio personal que crean.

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

### `PASS_MAX_DAYS` (número)

El número máximo de días que se puede usar una contraseña. Si la contraseña es más antigua, se obliga a cambiarla. Si no se especifica, se asume `-1` (que desactiva la restricción).

### `PASS_MIN_DAYS` (número)

El número mínimo de días permitido entre cambios de contraseña. Se rechaza cualquier intento de cambio anterior a ese plazo. Si no se especifica, se asume 0 (que desactiva la restricción).

### `PASS_WARN_AGE` (número)

El número de días de aviso antes de que caduque una contraseña. Un cero significa que solo se avisa el día de la caducidad, y un valor negativo significa que no se avisa. Si no se especifica, no se muestra ningún aviso.

### `SUB_GID_MIN` (número), `SUB_GID_MAX` (número), `SUB_GID_COUNT` (número)

Si existe `/etc/subuid`, los comandos `useradd` y `newusers` asignan a cada usuario nuevo `SUB_GID_COUNT` ID de grupo sin usar del rango que va de `SUB_GID_MIN` a `SUB_GID_MAX`, salvo que el usuario ya tenga ID de grupo subordinados.

Los valores predeterminados de `SUB_GID_MIN`, `SUB_GID_MAX` y `SUB_GID_COUNT` son, respectivamente, 100000, 600100000 y 65536.

### `SUB_UID_MIN` (número), `SUB_UID_MAX` (número), `SUB_UID_COUNT` (número)

Si existe `/etc/subuid`, los comandos `useradd` y `newusers` asignan a cada usuario nuevo `SUB_UID_COUNT` ID de usuario sin usar del rango que va de `SUB_UID_MIN` a `SUB_UID_MAX`, salvo que el usuario ya tenga ID de usuario subordinados.

Los valores predeterminados de `SUB_UID_MIN`, `SUB_UID_MAX` y `SUB_UID_COUNT` son, respectivamente, 100000, 600100000 y 65536.

### `SYS_GID_MAX` (número), `SYS_GID_MIN` (número)

Rango de ID de grupo que usan `useradd`, `groupadd` o `newusers` para crear grupos de sistema.

El valor predeterminado de `SYS_GID_MIN` es 101 y el de `SYS_GID_MAX` es `GID_MIN-1`.

### `SYS_UID_MAX` (número), `SYS_UID_MIN` (número)

Rango de ID de usuario que usan `useradd` o `newusers` para crear usuarios de sistema.

El valor predeterminado de `SYS_UID_MIN` es 101 y el de `SYS_UID_MAX` es `UID_MIN-1`.

### `UID_MAX` (número), `UID_MIN` (número)

Rango de ID de usuario que usan `useradd` o `newusers` para crear usuarios normales.

El valor predeterminado de `UID_MIN` es 1000 y el de `UID_MAX` es 60000.

### `UMASK` (número)

La máscara de modo de creación de archivos se inicializa con este valor. Si no se especifica, la máscara se inicializa con 022.

`useradd` y `newusers` usan esta máscara para establecer el modo del directorio personal que crean si `HOME_MODE` no está definida.

`pam_umask` también la usa como valor predeterminado de *umask*.

### `USERGROUPS_ENAB` (booleano)

Si vale `yes`, `userdel` elimina el grupo del usuario cuando ya no contiene más miembros, y `useradd` crea de forma predeterminada un grupo con el nombre del usuario.

## ARCHIVOS

- `/etc/passwd`: información de las cuentas de usuario.
- `/etc/shadow`: información protegida de las cuentas de usuario.
- `/etc/group`: información de las cuentas de grupo.
- `/etc/gshadow`: información protegida de las cuentas de grupo.
- `/etc/default/useradd`: valores predeterminados para la creación de cuentas.
- `/etc/shadow-maint/useradd-pre.d/*`, `/etc/shadow-maint/useradd-post.d/*`: archivos que se ejecutan (al estilo de `run-parts`) durante la creación de usuarios. La variable de entorno `ACTION` contendrá `useradd` y `SUBJECT` el nombre de usuario. `useradd-pre.d` se ejecuta antes de añadir cualquier usuario y `useradd-post.d` después de añadirlo. Si un *script* termina con un valor distinto de cero, la ejecución se detiene.
- `/etc/skel/`: directorio que contiene los archivos predeterminados.
- `/etc/subgid`: ID de grupo subordinados por usuario.
- `/etc/subuid`: ID de usuario subordinados por usuario.
- `/etc/login.defs`: configuración del conjunto de herramientas de contraseñas *shadow*.

## VALORES DE SALIDA

El comando `useradd` termina con los siguientes valores:

| Valor | Significado |
| --- | --- |
| 0 | éxito |
| 1 | no se puede actualizar el archivo de contraseñas |
| 2 | sintaxis de comando no válida |
| 3 | argumento de opción no válido |
| 4 | el UID ya está en uso (y no se usó `-o`) |
| 6 | el grupo especificado no existe |
| 9 | el nombre de usuario o de grupo ya está en uso |
| 10 | no se puede actualizar el archivo de grupos |
| 12 | no se puede crear el directorio personal |
| 14 | no se puede actualizar la asignación de usuario de SELinux |

## VÉASE TAMBIÉN

`chfn(1)`, `chsh(1)`, [passwd(1)](../man1/passwd-1.md), `crypt(3)`, `groupadd(8)`, `groupdel(8)`, `groupmod(8)`, `login.defs(5)`, `newusers(8)`, `subgid(5)`, `subuid(5)`, [userdel(8)](userdel-8.md), [usermod(8)](usermod-8.md)

---

[← ufw(8)](ufw-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [userdel(8) →](userdel-8.md)
