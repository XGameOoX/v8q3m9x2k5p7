---
title: "userdel(8)"
description: "Elimina una cuenta de usuario y sus archivos relacionados"
pagina: "userdel(8)"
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
  - userdel
---

# USERDEL(8) — userdel

[← useradd(8)](useradd-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [usermod(8) →](usermod-8.md)

## NOMBRE

`userdel` — Elimina una cuenta de usuario y sus archivos relacionados

## SINOPSIS

```text
userdel [options] LOGIN
```

## DESCRIPCIÓN

`userdel` es una utilidad de bajo nivel para eliminar usuarios. En Debian, los administradores normalmente deben usar `deluser(8)` en su lugar.

El comando `userdel` modifica los archivos de cuentas del sistema y elimina todas las entradas que hacen referencia al nombre de usuario `LOGIN`. El usuario indicado debe existir.

## OPCIONES

Las opciones del comando `userdel` son:

### `-f`, `--force`

Esta opción fuerza la eliminación de la cuenta de usuario, aunque el usuario todavía tenga una sesión iniciada. También obliga a `userdel` a eliminar el directorio personal y la cola de correo del usuario, aunque otro usuario use el mismo directorio personal o la cola de correo no pertenezca al usuario indicado. Si `USERGROUPS_ENAB` vale `yes` en `/etc/login.defs` y existe un grupo con el mismo nombre que el usuario eliminado, ese grupo también se elimina, aunque siga siendo el grupo primario de otro usuario.

> [!warning] Nota
> Esta opción es peligrosa y puede dejar el sistema en un estado incoherente.

### `-h`, `--help`

Muestra un mensaje de ayuda y termina.

### `-r`, `--remove`

Elimina los archivos del directorio personal del usuario junto con el propio directorio y la cola de correo. Los archivos situados en otros sistemas de archivos tendrán que buscarse y eliminarse a mano.

La cola de correo se define con la variable `MAIL_DIR` del archivo `login.defs`.

### `-R`, `--root CHROOT_DIR`

Aplica los cambios en el directorio `CHROOT_DIR` y usa los archivos de configuración de ese directorio. Solo se admiten rutas absolutas.

### `-P`, `--prefix PREFIX_DIR`

Aplica los cambios en el directorio `PREFIX_DIR` y usa los archivos de configuración de ese directorio. Esta opción no hace *chroot* y está pensada para preparar un destino de compilación cruzada (*cross-compilation*). Tiene algunas limitaciones: no se verifican los usuarios y grupos de NIS y LDAP, la autenticación PAM usa los archivos del *host* y no hay soporte para SELinux.

### `-Z`, `--selinux-user`

Elimina cualquier asignación de usuario de SELinux para el inicio de sesión del usuario.

## CONFIGURACIÓN

Las siguientes variables de configuración de `/etc/login.defs` cambian el comportamiento de esta herramienta:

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

### `USERDEL_CMD` (cadena)

Si está definida, este comando se ejecuta al eliminar un usuario. Debe eliminar los trabajos de `at`, `cron`, impresión, etc. que pertenezcan al usuario que se va a eliminar (que recibe como primer argumento).

El código de retorno del *script* no se tiene en cuenta.

Este es un *script* de ejemplo que elimina los trabajos de `cron`, `at` e impresión del usuario:

```sh
#! /bin/sh

# Comprueba que se recibió el argumento obligatorio.
if [ $# != 1 ]; then
        echo "Usage: $0 username"
        exit 1
fi

# Elimina los trabajos de cron.
crontab -r -u $1

# Elimina los trabajos de at.
# Ojo: elimina todos los trabajos que pertenezcan al mismo UID,
# aunque lo compartiera otro nombre de usuario.
AT_SPOOL_DIR=/var/spool/cron/atjobs
find $AT_SPOOL_DIR -name "[^.]*" -type f -user $1 -delete \;

# Elimina los trabajos de impresión.
lprm $1

# Todo listo.
exit 0
```

### `USERGROUPS_ENAB` (booleano)

Si vale `yes`, `userdel` elimina el grupo del usuario cuando ya no contiene más miembros, y `useradd` crea de forma predeterminada un grupo con el nombre del usuario.

## ARCHIVOS

- `/etc/group`: información de las cuentas de grupo.
- `/etc/login.defs`: configuración del conjunto de herramientas de contraseñas *shadow*.
- `/etc/passwd`: información de las cuentas de usuario.
- `/etc/shadow`: información protegida de las cuentas de usuario.
- `/etc/shadow-maint/userdel-pre.d/*`, `/etc/shadow-maint/userdel-post.d/*`: archivos que se ejecutan (al estilo de `run-parts`) durante la eliminación de usuarios. La variable de entorno `ACTION` contendrá `userdel` y `SUBJECT` el nombre de usuario. `userdel-pre.d` se ejecuta antes de eliminar cualquier usuario y `userdel-post.d` después de eliminarlo. Si un *script* termina con un valor distinto de cero, la ejecución se detiene.
- `/etc/subgid`: ID de grupo subordinados por usuario.
- `/etc/subuid`: ID de usuario subordinados por usuario.

## VALORES DE SALIDA

El comando `userdel` termina con los siguientes valores:

| Valor | Significado |
| --- | --- |
| 0 | éxito |
| 1 | no se puede actualizar el archivo de contraseñas |
| 2 | sintaxis de comando no válida |
| 6 | el usuario especificado no existe |
| 8 | el usuario tiene una sesión iniciada |
| 10 | no se puede actualizar el archivo de grupos |
| 12 | no se puede eliminar el directorio personal |

## ADVERTENCIAS

`userdel` no permite eliminar una cuenta si hay procesos en ejecución que le pertenecen. En ese caso, puede que tenga que terminar esos procesos, o bloquear la contraseña o la cuenta del usuario y eliminarla más tarde. La opción `-f` puede forzar la eliminación de la cuenta.

Debe comprobar a mano todos los sistemas de archivos para asegurarse de que no queda ningún archivo que pertenezca a este usuario.

No se puede eliminar ningún atributo NIS en un cliente NIS. Esto debe hacerse en el servidor NIS.

Si `USERGROUPS_ENAB` vale `yes` en `/etc/login.defs`, `userdel` elimina el grupo que tiene el mismo nombre que el usuario. Para evitar incoherencias en las bases de datos `passwd` y `group`, `userdel` comprueba que ese grupo no sea el grupo primario de otro usuario; si lo es, solo muestra un aviso y no elimina el grupo. La opción `-f` puede forzar la eliminación de este grupo.

## VÉASE TAMBIÉN

`chfn(1)`, `chsh(1)`, [passwd(1)](../man1/passwd-1.md), `login.defs(5)`, `gpasswd(8)`, `groupadd(8)`, `groupdel(8)`, `groupmod(8)`, `subgid(5)`, `subuid(5)`, [useradd(8)](useradd-8.md), [usermod(8)](usermod-8.md)

---

[← useradd(8)](useradd-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [usermod(8) →](usermod-8.md)
