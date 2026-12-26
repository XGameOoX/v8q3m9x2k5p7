---
title: "shadow(5)"
description: "Archivo de contraseñas ocultas (shadow)"
pagina: "shadow(5)"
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
  - shadow
---

# SHADOW(5) — shadow

[← resolv.conf(5)](resolv-conf-5.md) | [Sección 5](index.md) | [Índice General](../index.md) | [systemd.timer(5) →](systemd-timer-5.md)

## NOMBRE

`shadow` — Archivo de contraseñas ocultas (*shadow*)

## DESCRIPCIÓN

`shadow` es un archivo que contiene la información de contraseñas de las cuentas del sistema y, opcionalmente, la información sobre su caducidad.

Los usuarios normales no deben poder leer este archivo si se quiere mantener la seguridad de las contraseñas.

Cada línea de este archivo contiene 9 campos, separados por dos puntos (`:`), en el siguiente orden:

### Nombre de inicio de sesión

Debe ser un nombre de cuenta válido que exista en el sistema.

### Contraseña cifrada

Este campo puede estar vacío, en cuyo caso no se requiere contraseña para autenticarse con ese nombre de inicio de sesión. Sin embargo, algunas aplicaciones que leen el archivo `/etc/shadow` pueden decidir no permitir ningún acceso si el campo de contraseña está vacío.

Un campo de contraseña que empieza con un signo de exclamación indica que la contraseña está bloqueada. El resto de los caracteres de la línea representan el campo de contraseña antes del bloqueo.

Consulte `crypt(3)` para saber cómo se interpreta esta cadena.

Si el campo de contraseña contiene una cadena que no es un resultado válido de `crypt(3)`, por ejemplo `!` o `*`, el usuario no podrá iniciar sesión con una contraseña de Unix (aunque puede que sí lo consiga por otros medios).

### Fecha del último cambio de contraseña

La fecha del último cambio de contraseña, expresada como el número de días transcurridos desde el 1 de enero de 1970 a las 00:00 UTC.

El valor 0 tiene un significado especial: el usuario debe cambiar la contraseña la próxima vez que inicie sesión en el sistema.

Un campo vacío significa que las funciones de caducidad de la contraseña están desactivadas.

### Edad mínima de la contraseña

El número de días que el usuario debe esperar antes de que se le permita volver a cambiar la contraseña.

Un campo vacío o el valor 0 significan que no hay edad mínima para la contraseña.

### Edad máxima de la contraseña

El número de días tras los cuales el usuario tendrá que cambiar la contraseña.

Una vez transcurrido ese número de días, la contraseña puede seguir siendo válida. Se debe pedir al usuario que la cambie la próxima vez que inicie sesión.

Un campo vacío significa que no hay edad máxima, ni periodo de aviso, ni periodo de inactividad de la contraseña (véase más abajo).

Si la edad máxima de la contraseña es menor que la edad mínima, el usuario no puede cambiar la contraseña.

### Periodo de aviso de la contraseña

El número de días previos a la caducidad de la contraseña (véase la edad máxima más arriba) durante los que se debe avisar al usuario.

Un campo vacío o el valor 0 significan que no hay periodo de aviso.

### Periodo de inactividad de la contraseña

El número de días posteriores a la caducidad de la contraseña (véase la edad máxima más arriba) durante los que todavía se debe aceptar la contraseña. El usuario debe actualizarla en el siguiente inicio de sesión.

Cuando la contraseña ha caducado y ha transcurrido este periodo, el usuario ya no puede iniciar sesión y debe ponerse en contacto con el administrador.

Un campo vacío significa que no se aplica ningún periodo de inactividad.

### Fecha de caducidad de la cuenta

La fecha de caducidad de la cuenta, expresada como el número de días transcurridos desde el 1 de enero de 1970 a las 00:00 UTC.

Tenga en cuenta que la caducidad de la cuenta es distinta de la caducidad de la contraseña. Si caduca la cuenta, no se permite que el usuario inicie sesión. Si caduca la contraseña, no se permite que el usuario inicie sesión con esa contraseña.

Un campo vacío significa que la cuenta no caduca nunca.

No se debe usar el valor 0, porque puede interpretarse como una cuenta sin caducidad o como una cuenta que caducó el 1 de enero de 1970.

### Campo reservado

Este campo está reservado para uso futuro.

## ARCHIVOS

- `/etc/passwd`: información de las cuentas de usuario.
- `/etc/shadow`: información protegida de las cuentas de usuario.
- `/etc/shadow-`: copia de seguridad de `/etc/shadow`. Tenga en cuenta que este archivo lo usan las herramientas del conjunto *shadow*, pero no todas las herramientas de gestión de usuarios y contraseñas.

## VÉASE TAMBIÉN

[chage(1)](../man1/chage-1.md), `login(1)`, [passwd(1)](../man1/passwd-1.md), [passwd(5)](passwd-5.md), `pwck(8)`, `pwconv(8)`, `pwunconv(8)`, [su(1)](../man1/su-1.md), `sulogin(8)`

---

[← resolv.conf(5)](resolv-conf-5.md) | [Sección 5](index.md) | [Índice General](../index.md) | [systemd.timer(5) →](systemd-timer-5.md)
