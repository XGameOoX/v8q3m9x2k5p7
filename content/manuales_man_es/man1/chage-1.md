---
title: "chage(1)"
description: "Cambia la información de caducidad de la contraseña de un usuario"
pagina: "chage(1)"
seccion: 1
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
  - man1
  - chage
---

# CHAGE(1) — chage

[Sección 1](index.md) | [Índice General](../index.md) | [crontab(1) →](crontab-1.md)

## NOMBRE

`chage` — Cambia la información de caducidad de la contraseña de un usuario

## SINOPSIS

```text
chage [options] LOGIN
```

## DESCRIPCIÓN

El comando `chage` cambia el número de días entre cambios de contraseña y la fecha del último cambio. El sistema usa esta información para determinar cuándo debe un usuario cambiar su contraseña.

## OPCIONES

Las opciones del comando `chage` son:

### `-d`, `--lastday LAST_DAY`

Establece la fecha del último cambio de contraseña como el número de días transcurridos desde el 1 de enero de 1970. También puede expresarse como fecha con el formato `YYYY-MM-DD` (o el formato más habitual en su región). Si `LAST_DAY` vale 0, el usuario está obligado a cambiar la contraseña en el próximo inicio de sesión.

### `-E`, `--expiredate EXPIRE_DATE`

Establece la fecha, o el número de días desde el 1 de enero de 1970, a partir de la cual la cuenta del usuario dejará de ser accesible. La fecha también puede expresarse con el formato `YYYY-MM-DD` (o el formato más habitual en su región). Un usuario con la cuenta bloqueada debe ponerse en contacto con el administrador del sistema para poder volver a usarlo.

Por ejemplo, este comando hace que una cuenta caduque dentro de 180 días:

```bash
chage -E $(date -d +180days +%Y-%m-%d)
```

Si se pasa el número `-1` como `EXPIRE_DATE`, se elimina la fecha de caducidad de la cuenta.

### `-h`, `--help`

Muestra un mensaje de ayuda y termina.

### `-i`, `--iso8601`

Usa el formato `YYYY-MM-DD` al mostrar fechas.

### `-I`, `--inactive INACTIVE`

Establece el número de días de inactividad tras la caducidad de la contraseña antes de que se bloquee la cuenta. `INACTIVE` es el número de días de inactividad. Un usuario con la cuenta bloqueada debe ponerse en contacto con el administrador del sistema para poder volver a usarlo.

Si se pasa el número `-1` como `INACTIVE`, se elimina el periodo de inactividad de la cuenta.

### `-l`, `--list`

Muestra la información de caducidad de la cuenta.

### `-m`, `--mindays MIN_DAYS`

Establece en `MIN_DAYS` el número mínimo de días entre cambios de contraseña. Un valor de cero en este campo indica que el usuario puede cambiar la contraseña en cualquier momento.

### `-M`, `--maxdays MAX_DAYS`

Establece el número máximo de días durante los que una contraseña es válida. Cuando `MAX_DAYS` más `LAST_DAY` es menor que el día actual, el usuario debe cambiar la contraseña antes de poder usar la cuenta. Puede prever esta situación con la opción `-W`, que avisa al usuario con antelación.

Si se pasa el número `-1` como `MAX_DAYS`, se deja de comprobar la validez de la contraseña.

### `-R`, `--root CHROOT_DIR`

Aplica los cambios en el directorio `CHROOT_DIR` y usa los archivos de configuración de ese directorio. Solo se admiten rutas absolutas.

### `-W`, `--warndays WARN_DAYS`

Establece el número de días de aviso antes de que sea obligatorio cambiar la contraseña. `WARN_DAYS` es el número de días previos a la caducidad durante los que se avisará al usuario de que su contraseña está a punto de caducar.

Si no se selecciona ninguna opción, `chage` funciona de forma interactiva y muestra al usuario los valores actuales de todos los campos. Introduzca el valor nuevo para cambiar el campo, o deje la línea en blanco para conservar el actual. El valor actual aparece entre corchetes `[ ]`.

## NOTA

El programa `chage` necesita que exista un archivo de contraseñas *shadow*.

El programa `chage` solo informa de los datos del archivo de contraseñas *shadow*. Por tanto, su salida no muestra la configuración de otras fuentes que afecte al inicio de sesión del usuario (por ejemplo, LDAP o un campo de *hash* de contraseña vacío en el archivo `passwd`).

El programa `chage` tampoco informa de las incoherencias entre los archivos `shadow` y `passwd` (por ejemplo, que falte la `x` en el archivo `passwd`). Puede usar `pwck` para detectar ese tipo de incoherencias.

El comando `chage` está restringido al usuario `root`, excepto la opción `-l`, que un usuario sin privilegios puede usar para saber cuándo caducará su contraseña o su cuenta.

## CONFIGURACIÓN

Las siguientes variables de configuración de `/etc/login.defs` cambian el comportamiento de esta herramienta:

*(El original no enumera ninguna variable en esta sección).*

## ARCHIVOS

- `/etc/passwd`: información de las cuentas de usuario.
- `/etc/shadow`: información protegida de las cuentas de usuario.

## VALORES DE SALIDA

El comando `chage` termina con los siguientes valores:

| Valor | Significado |
| --- | --- |
| 0 | éxito |
| 1 | permiso denegado |
| 2 | sintaxis de comando no válida |
| 15 | no se encuentra el archivo de contraseñas *shadow* |

## VÉASE TAMBIÉN

[passwd(5)](../man5/passwd-5.md), [shadow(5)](../man5/shadow-5.md)

---

[Sección 1](index.md) | [Índice General](../index.md) | [crontab(1) →](crontab-1.md)
