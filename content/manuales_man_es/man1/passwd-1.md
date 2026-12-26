---
title: "passwd(1)"
description: "Cambia la contraseña de un usuario"
pagina: "passwd(1)"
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
  - passwd
---

# PASSWD(1) — passwd

[← kill(1)](kill-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [ps(1) →](ps-1.md)

## NOMBRE

`passwd` — Cambia la contraseña de un usuario

## SINOPSIS

```text
passwd [options] [LOGIN]
```

## DESCRIPCIÓN

El comando `passwd` cambia las contraseñas de las cuentas de usuario. Un usuario normal solo puede cambiar la contraseña de su propia cuenta, mientras que el superusuario puede cambiar la de cualquier cuenta. `passwd` también cambia el periodo de validez de la cuenta o de la contraseña asociada.

### Cambios de contraseña

Primero se pide al usuario su contraseña anterior, si tiene una. Esa contraseña se cifra y se compara con la almacenada. El usuario solo tiene una oportunidad para introducir la contraseña correcta. El superusuario puede omitir este paso, lo que permite cambiar contraseñas olvidadas.

Una vez introducida la contraseña, se comprueba la información de caducidad para ver si el usuario puede cambiarla en ese momento. Si no puede, `passwd` se niega a cambiar la contraseña y termina.

A continuación se pide dos veces la contraseña nueva. La segunda se compara con la primera y ambas deben coincidir para que se cambie la contraseña.

Después se comprueba la complejidad de la contraseña. Como pauta general, las contraseñas deben tener de 6 a 8 caracteres e incluir uno o más caracteres de cada uno de los siguientes conjuntos:

- letras minúsculas
- dígitos del 0 al 9
- signos de puntuación

Hay que procurar no incluir los caracteres de borrado (*erase*) o eliminación de línea (*kill*) predeterminados del sistema. `passwd` rechazará cualquier contraseña que no sea lo bastante compleja.

### Consejos para las contraseñas de usuario

La seguridad de una contraseña depende de la fortaleza del algoritmo de cifrado y del tamaño del espacio de claves. El método de cifrado heredado de UNIX se basa en el algoritmo NBS DES. Hoy se recomiendan métodos más recientes (véase `ENCRYPT_METHOD`). El tamaño del espacio de claves depende de la aleatoriedad de la contraseña elegida.

Los problemas de seguridad con las contraseñas suelen deberse a descuidos al elegirlas o manejarlas. Por eso no debe elegir una contraseña que aparezca en un diccionario o que tenga que anotar. Tampoco debe ser un nombre propio, el número de su permiso de conducir, su fecha de nacimiento ni su dirección. Cualquiera de esos datos puede usarse para adivinar la contraseña y vulnerar la seguridad del sistema.

Encontrará consejos para elegir una contraseña segura en <http://en.wikipedia.org/wiki/Password_strength>.

## OPCIONES

Las opciones del comando `passwd` son:

### `-a`, `--all`

Esta opción solo puede usarse con `-S` y hace que se muestre el estado de todos los usuarios.

### `-d`, `--delete`

Elimina la contraseña de un usuario (la deja vacía). Es una forma rápida de desactivar la contraseña de una cuenta. La cuenta indicada queda sin contraseña.

### `-e`, `--expire`

Hace que la contraseña de una cuenta caduque de inmediato. En la práctica, obliga al usuario a cambiar la contraseña en su próximo inicio de sesión.

### `-h`, `--help`

Muestra un mensaje de ayuda y termina.

### `-i`, `--inactive INACTIVE`

Esta opción sirve para deshabilitar una cuenta cuando su contraseña lleva caducada cierto número de días. Si la contraseña de una cuenta lleva caducada `INACTIVE` días, el usuario ya no puede iniciar sesión en ella.

### `-k`, `--keep-tokens`

Indica que el cambio de contraseña solo debe realizarse para los *tokens* de autenticación (contraseñas) caducados. El usuario desea conservar como estaban los que no han caducado.

### `-l`, `--lock`

Bloquea la contraseña de la cuenta indicada. Esta opción desactiva la contraseña cambiándola por un valor que no coincide con ningún valor cifrado posible (añade un `!` al principio de la contraseña).

Tenga en cuenta que esto no deshabilita la cuenta. Es posible que el usuario todavía pueda iniciar sesión con otro *token* de autenticación (por ejemplo, una clave SSH). Para deshabilitar la cuenta, los administradores deben usar `usermod --expiredate 1` (esto fija la fecha de caducidad de la cuenta en el 2 de enero de 1970).

Los usuarios con la contraseña bloqueada no pueden cambiarla.

### `-n`, `--mindays MIN_DAYS`

Establece en `MIN_DAYS` el número mínimo de días entre cambios de contraseña. Un valor de cero en este campo indica que el usuario puede cambiar la contraseña en cualquier momento.

### `-q`, `--quiet`

Modo silencioso.

### `-r`, `--repository REPOSITORY`

Cambia la contraseña en el repositorio `REPOSITORY`.

### `-R`, `--root CHROOT_DIR`

Aplica los cambios en el directorio `CHROOT_DIR` y usa los archivos de configuración de ese directorio. Solo se admiten rutas absolutas.

### `-S`, `--status`

Muestra información sobre el estado de la cuenta. Consta de 7 campos:

1. El nombre de inicio de sesión del usuario.
2. Si la cuenta tiene la contraseña bloqueada (`L`), no tiene contraseña (`NP`) o tiene una contraseña utilizable (`P`).
3. La fecha del último cambio de contraseña.
4. Los cuatro campos siguientes son la edad mínima, la edad máxima, el periodo de aviso y el periodo de inactividad de la contraseña, expresados en días.

### `-u`, `--unlock`

Desbloquea la contraseña de la cuenta indicada. Esta opción vuelve a activar la contraseña restaurando su valor anterior (el que tenía antes de usar la opción `-l`).

### `-w`, `--warndays WARN_DAYS`

Establece el número de días de aviso antes de que sea obligatorio cambiar la contraseña. `WARN_DAYS` es el número de días previos a la caducidad durante los que se avisará al usuario de que su contraseña está a punto de caducar.

### `-x`, `--maxdays MAX_DAYS`

Establece el número máximo de días que una contraseña sigue siendo válida. Después de `MAX_DAYS`, es obligatorio cambiarla.

Si se pasa el número `-1` como `MAX_DAYS`, se deja de comprobar la validez de la contraseña.

## ADVERTENCIAS

La comprobación de la complejidad de las contraseñas puede variar de un sitio a otro. Se recomienda al usuario elegir una contraseña tan compleja como le resulte cómodo.

Es posible que los usuarios no puedan cambiar su contraseña en un sistema si NIS está habilitado y no han iniciado sesión en el servidor NIS.

`passwd` usa PAM para autenticar a los usuarios y cambiar sus contraseñas.

## ARCHIVOS

- `/etc/passwd`: información de las cuentas de usuario.
- `/etc/shadow`: información protegida de las cuentas de usuario.
- `/etc/pam.d/passwd`: configuración de PAM para `passwd`.

## VALORES DE SALIDA

El comando `passwd` termina con los siguientes valores:

| Valor | Significado |
| --- | --- |
| 0 | éxito |
| 1 | permiso denegado |
| 2 | combinación de opciones no válida |
| 3 | fallo inesperado, no se hizo nada |
| 4 | fallo inesperado, falta el archivo `passwd` |
| 5 | archivo `passwd` ocupado, inténtelo de nuevo |
| 6 | argumento de opción no válido |

## VÉASE TAMBIÉN

`chpasswd(8)`, [passwd(5)](../man5/passwd-5.md), [shadow(5)](../man5/shadow-5.md), [usermod(8)](../man8/usermod-8.md)

---

[← kill(1)](kill-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [ps(1) →](ps-1.md)
