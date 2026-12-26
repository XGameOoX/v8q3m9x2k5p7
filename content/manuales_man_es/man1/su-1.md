---
title: "su(1)"
description: "Ejecuta un comando con otro ID de usuario y de grupo"
pagina: "su(1)"
seccion: 1
paquete: "util-linux"
version: "2.39.3-9ubuntu6.7"
traducido: "2026-12-25"
estado: "al día"
language: es
type: reference
tags:
  - linux
  - manual
  - man
  - man1
  - su
---

# SU(1) — su

[← ssh(1)](ssh-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [systemctl(1) →](systemctl-1.md)

## NOMBRE

`su` — Ejecuta un comando con otro ID de usuario y de grupo

## SINOPSIS

```text
su [options] [-] [user [argument...]]
```

## DESCRIPCIÓN

`su` permite ejecutar comandos con un ID de usuario y de grupo sustituto.

Si se invoca sin especificar ningún usuario (`user`), `su` ejecuta de forma predeterminada una *shell* interactiva como `root`. Cuando se especifica un usuario, se pueden indicar argumentos adicionales, que se pasan a la *shell*.

Por compatibilidad con versiones anteriores, `su` no cambia de forma predeterminada el directorio actual y solo establece las variables de entorno `HOME` y `SHELL` (más `USER` y `LOGNAME` si el usuario de destino no es `root`). Se recomienda usar siempre la opción `--login` (en lugar de su atajo `-`) para evitar los efectos secundarios de mezclar entornos.

Esta versión de `su` usa PAM para la autenticación y para la gestión de cuentas y sesiones. Algunas opciones de configuración presentes en otras implementaciones de `su`, como la compatibilidad con un grupo `wheel`, tienen que configurarse mediante PAM.

`su` está diseñado principalmente para usuarios sin privilegios. Para usuarios con privilegios (por ejemplo, *scripts* ejecutados por `root`), la solución recomendada es usar el comando `runuser(1)`, que no es *set-user-ID*, no requiere autenticación y ofrece una configuración de PAM independiente. Si no se necesita ninguna sesión PAM, la solución recomendada es usar el comando `setpriv(1)`.

Tenga en cuenta que `su` usa PAM en todos los casos (`pam_getenvlist(3)`) para hacer la modificación final del entorno. Las opciones de la línea de comandos como `--login` y `--preserve-environment` afectan al entorno antes de que PAM lo modifique.

Desde la versión 2.38, `su` restablece los límites de recursos del proceso `RLIMIT_NICE`, `RLIMIT_RTPRIO`, `RLIMIT_FSIZE`, `RLIMIT_AS` y `RLIMIT_NOFILE`.

## OPCIONES

### `-c`, `--command=command`

Pasa `command` a la *shell* con la opción `-c`.

### `-f`, `--fast`

Pasa `-f` a la *shell*, lo que puede ser útil o no, según la *shell*.

### `-g`, `--group=group`

Especifica el grupo primario. Esta opción solo está disponible para el usuario `root`.

### `-G`, `--supp-group=group`

Especifica un grupo suplementario. Esta opción solo está disponible para el usuario `root`. El primer grupo suplementario especificado se usa también como grupo primario si no se indica la opción `--group`.

### `-`, `-l`, `--login`

Inicia la *shell* como *shell* de inicio de sesión (*login shell*), con un entorno similar al de un inicio de sesión real:

- borra todas las variables de entorno excepto `TERM` y las variables especificadas con `--whitelist-environment`
- inicializa las variables de entorno `HOME`, `SHELL`, `USER`, `LOGNAME` y `PATH`
- cambia al directorio personal del usuario de destino
- establece `argv[0]` de la *shell* en `-` para convertirla en una *shell* de inicio de sesión

### `-m`, `-p`, `--preserve-environment`

Conserva todo el entorno, es decir, no establece `HOME`, `SHELL`, `USER` ni `LOGNAME`. Esta opción se ignora si se especifica la opción `--login`.

### `-P`, `--pty`

Crea un pseudoterminal para la sesión. El terminal independiente ofrece más seguridad, porque el usuario no comparte terminal con la sesión original. Sirve para evitar la inyección en el terminal mediante el *ioctl* `TIOCSTI` y otros ataques contra los descriptores de archivo del terminal. También se puede enviar toda la sesión a segundo plano (por ejemplo, `su --pty - username -c application &`). Si el pseudoterminal está habilitado, `su` funciona como *proxy* entre las sesiones (sincroniza `stdin` y `stdout`).

Esta función está diseñada sobre todo para sesiones interactivas. Si la entrada estándar no es un terminal, sino por ejemplo una tubería (como en `echo "date" | su --pty`), se desactiva el indicador `ECHO` del pseudoterminal para evitar una salida desordenada.

### `-s`, `--shell=shell`

Ejecuta la *shell* especificada en lugar de la predeterminada. La *shell* que se ejecuta se elige según las siguientes reglas, por orden:

- la *shell* especificada con `--shell`
- la *shell* especificada en la variable de entorno `SHELL`, si se usa la opción `--preserve-environment`
- la *shell* que figura en la entrada de `passwd` del usuario de destino
- `/bin/sh`

Si el usuario de destino tiene una *shell* restringida (es decir, que no figura en `/etc/shells`), se ignoran la opción `--shell` y la variable de entorno `SHELL`, salvo que quien invoca el comando sea `root`.

### `--session-command=command`

Igual que `-c`, pero sin crear una sesión nueva. (No se recomienda).

### `-w`, `--whitelist-environment=list`

No restablece las variables de entorno especificadas en la lista separada por comas al limpiar el entorno para `--login`. Esta lista blanca se ignora para las variables de entorno `HOME`, `SHELL`, `USER`, `LOGNAME` y `PATH`.

### `-h`, `--help`

Muestra el texto de ayuda y termina.

### `-V`, `--version`

Muestra la versión y termina.

## SEÑALES

Al recibir `SIGINT`, `SIGQUIT` o `SIGTERM`, `su` termina su proceso hijo y después termina él mismo con la señal recibida. El proceso hijo se termina con `SIGTERM`; si no funciona, pasados 2 segundos se mata con `SIGKILL`.

## ARCHIVOS DE CONFIGURACIÓN

`su` lee los archivos de configuración `/etc/default/su` y `/etc/login.defs`. Los siguientes elementos de configuración son relevantes para `su`:

### `FAIL_DELAY` (número)

Demora en segundos en caso de fallo de autenticación. Debe ser un número entero no negativo.

### `ENV_PATH` (cadena)

Define la variable de entorno `PATH` de un usuario normal. El valor predeterminado es `/usr/local/bin:/bin:/usr/bin`.

### `ENV_ROOTPATH` (cadena), `ENV_SUPATH` (cadena)

Define la variable de entorno `PATH` de `root`. `ENV_SUPATH` tiene prioridad. El valor predeterminado es `/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin`.

### `ALWAYS_SET_PATH` (booleano)

Si vale `yes` y no se especificaron `--login` ni `--preserve-environment`, `su` inicializa `PATH`.

La variable de entorno `PATH` puede ser distinta en los sistemas donde `/bin` y `/sbin` están fusionados en `/usr`. Esta variable también depende de la opción `--login` de la línea de comandos y de la configuración de PAM del sistema (por ejemplo, `pam_env(8)`).

## ESTADO DE SALIDA

Normalmente, `su` devuelve el estado de salida del comando que ejecutó. Si una señal mató el comando, `su` devuelve el número de la señal más 128.

Estados de salida que genera el propio `su`:

| Valor | Significado |
| --- | --- |
| 1 | error genérico antes de ejecutar el comando solicitado |
| 126 | no se pudo ejecutar el comando solicitado |
| 127 | no se encontró el comando solicitado |

## ARCHIVOS

- `/etc/pam.d/su`: archivo de configuración predeterminado de PAM.
- `/etc/pam.d/su-l`: archivo de configuración de PAM si se especifica `--login`.
- `/etc/default/su`: archivo de configuración *logindef* específico del comando.
- `/etc/login.defs`: archivo de configuración *logindef* global.

## NOTAS

Por motivos de seguridad, `su` siempre registra los intentos fallidos de inicio de sesión en el archivo `btmp`, pero no escribe nada en el archivo `lastlog`. El comportamiento de `su` puede controlarse así mediante la configuración de PAM. Si quiere usar el módulo `pam_lastlog(8)` para mostrar un mensaje de aviso sobre los intentos fallidos, debe configurar `pam_lastlog(8)` para que también actualice el archivo `lastlog`. Por ejemplo, con:

```text
session required pam_lastlog.so nowtmp
```

## HISTORIA

Este comando `su` deriva del `su` de *coreutils*, que se basaba en una implementación de David MacKenzie. Karel Zak refactorizó la versión de *util-linux*.

## VÉASE TAMBIÉN

`setpriv(1)`, `login.defs(5)`, `shells(5)`, `pam(8)`, `runuser(1)`

## INFORMAR DE ERRORES

Para informar de errores, use el sistema de seguimiento de incidencias en <https://github.com/util-linux/util-linux/issues>.

## DISPONIBILIDAD

El comando `su` forma parte del paquete *util-linux*, que se puede descargar de Linux Kernel Archive: <https://www.kernel.org/pub/linux/utils/util-linux/>.

---

[← ssh(1)](ssh-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [systemctl(1) →](systemctl-1.md)
