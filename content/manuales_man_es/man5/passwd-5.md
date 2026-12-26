---
title: "passwd(5)"
description: "El archivo de contraseñas"
pagina: "passwd(5)"
seccion: 5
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
  - man5
  - passwd
---

# PASSWD(5) — passwd

[← fstab(5)](fstab-5.md) | [Sección 5](index.md) | [Índice General](../index.md) | [resolv.conf(5) →](resolv-conf-5.md)

## NOMBRE

`passwd` — El archivo de contraseñas

## DESCRIPCIÓN

`/etc/passwd` contiene una línea por cada cuenta de usuario, con siete campos delimitados por dos puntos (`:`). Los campos son:

- nombre de inicio de sesión (*login name*)
- contraseña cifrada opcional
- ID numérico de usuario
- ID numérico de grupo
- nombre del usuario o campo de comentario
- directorio personal del usuario
- intérprete de comandos del usuario (opcional)

Si el campo de contraseña es una `x` minúscula, la contraseña cifrada se almacena en realidad en el archivo `shadow(5)`. En ese caso debe existir la línea correspondiente en el archivo `/etc/shadow`; de lo contrario, la cuenta de usuario no es válida.

El campo de contraseña cifrada puede estar vacío, en cuyo caso no se requiere contraseña para autenticarse con ese nombre de inicio de sesión. Sin embargo, algunas aplicaciones que leen el archivo `/etc/passwd` pueden decidir no permitir ningún acceso si el campo de contraseña está en blanco.

Un campo de contraseña que empieza con un signo de exclamación indica que la contraseña está bloqueada. El resto de los caracteres de la línea representan el campo de contraseña antes del bloqueo.

Consulte `crypt(3)` para saber cómo se interpreta esta cadena.

Si el campo de contraseña contiene una cadena que no es un resultado válido de `crypt(3)`, por ejemplo `!` o `*`, el usuario no podrá iniciar sesión con una contraseña de Unix (aunque puede que sí lo consiga por otros medios).

Varias utilidades del sistema, como `finger(1)`, usan el campo de comentario, también conocido como campo *gecos*. Si contiene un signo *ampersand* (`&`), esas utilidades lo sustituyen por el nombre de inicio de sesión con la inicial en mayúscula al usar o mostrar el campo.

El campo del directorio personal indica el nombre del directorio de trabajo inicial. El programa `login` usa esta información para establecer el valor de la variable de entorno `$HOME`.

El campo del intérprete de comandos indica el nombre del intérprete del usuario, o el nombre del programa inicial que se ejecutará. El programa `login` usa esta información para establecer el valor de la variable de entorno `$SHELL`. Si este campo está vacío, se usa el valor predeterminado `/bin/sh`.

## ARCHIVOS

- `/etc/passwd`: información de las cuentas de usuario.
- `/etc/shadow`: archivo opcional de contraseñas cifradas.
- `/etc/passwd-`: copia de seguridad de `/etc/passwd`. Tenga en cuenta que este archivo lo usan las herramientas del conjunto *shadow*, pero no todas las herramientas de gestión de usuarios y contraseñas.

## VÉASE TAMBIÉN

`crypt(3)`, `getent(1)`, `getpwnam(3)`, `login(1)`, [passwd(1)](../man1/passwd-1.md), `pwck(8)`, `pwconv(8)`, `pwunconv(8)`, [shadow(5)](shadow-5.md), [su(1)](../man1/su-1.md), `sulogin(8)`

---

[← fstab(5)](fstab-5.md) | [Sección 5](index.md) | [Índice General](../index.md) | [resolv.conf(5) →](resolv-conf-5.md)
