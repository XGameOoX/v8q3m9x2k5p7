---
title: "sudo(8)"
description: "Ejecuta un comando como otro usuario"
pagina: "sudo(8)"
seccion: 8
paquete: "sudo"
version: "1.9.15p5-3ubuntu5.24.04.5"
traducido: "2026-12-25"
estado: "al día"
language: es
type: reference
tags:
  - linux
  - manual
  - man
  - man8
  - sudo
---

# SUDO(8) — sudo

[← ss(8)](ss-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [ufw(8) →](ufw-8.md)

## NOMBRE

`sudo`, `sudoedit` — Ejecuta un comando como otro usuario

## SINOPSIS

```text
sudo -h | -K | -k | -V

sudo -v [-ABkNnS] [-g group] [-h host] [-p prompt] [-u user]

sudo -l [-ABkNnS] [-g group] [-h host] [-p prompt] [-U user] [-u user]
     [command [arg ...]]

sudo [-ABbEHnPS] [-C num] [-D directory] [-g group] [-h host] [-p prompt]
     [-R directory] [-r role] [-t type] [-T timeout] [-u user] [VAR=value]
     [-i | -s] [command [arg ...]]

sudoedit [-ABkNnS] [-C num] [-D directory] [-g group] [-h host] [-p prompt]
         [-R directory] [-r role] [-t type] [-T timeout] [-u user] file ...
```

## DESCRIPCIÓN

`sudo` permite que un usuario autorizado ejecute un comando como superusuario o como otro usuario, según lo que especifique la política de seguridad. Para determinar el nombre de usuario con el que se consulta la política, se usa el ID de usuario real (no el efectivo) de quien lo invoca.

`sudo` admite una arquitectura de *plugins* para las políticas de seguridad, la auditoría y el registro de entrada y salida. Terceros pueden desarrollar y distribuir sus propios *plugins*, que se integran de forma transparente con `sudo`. La política de seguridad predeterminada es *sudoers*, que se configura mediante el archivo `/etc/sudoers` o mediante LDAP. Consulte la sección «Plugins» para más información.

La política de seguridad determina qué privilegios tiene un usuario, si los tiene, para ejecutar `sudo`. Puede exigir que los usuarios se autentiquen con una contraseña o con otro mecanismo. Si se requiere autenticación, `sudo` termina si no se introduce la contraseña dentro de un límite de tiempo configurable. Ese límite depende de la política; en la política *sudoers*, el tiempo de espera predeterminado es de 0 minutos.

Las políticas de seguridad pueden guardar las credenciales en caché para que el usuario vuelva a ejecutar `sudo` durante un tiempo sin autenticarse. De forma predeterminada, la política *sudoers* guarda las credenciales por terminal durante 15 minutos. Consulte las opciones `timestamp_type` y `timestamp_timeout` en `sudoers(5)` para más información. Con `sudo -v`, un usuario puede renovar las credenciales en caché sin ejecutar ningún comando.

En los sistemas donde `sudo` es el método principal para obtener privilegios de superusuario, es imprescindible evitar errores de sintaxis en los archivos de configuración de la política de seguridad. Con la política predeterminada, `sudoers(5)`, los cambios deben hacerse con la utilidad `visudo(8)`, que garantiza que no se introduzcan errores de sintaxis.

Cuando se invoca como `sudoedit`, se aplica implícitamente la opción `-e` (descrita más abajo).

Las políticas de seguridad y los *plugins* de auditoría pueden registrar los intentos correctos y fallidos de ejecutar `sudo`. Si hay configurado un *plugin* de E/S, también se pueden registrar la entrada y la salida del comando en ejecución.

Las opciones son las siguientes:

### `-A`, `--askpass`

Normalmente, si `sudo` necesita una contraseña, la lee del terminal del usuario. Si se especifica la opción `-A` (*askpass*), se ejecuta un programa auxiliar (quizá gráfico) que lee la contraseña del usuario y la escribe en la salida estándar. Si la variable de entorno `SUDO_ASKPASS` está definida, especifica la ruta de ese programa. Si no, y `sudo.conf(5)` contiene una línea que especifica el programa *askpass*, se usa ese valor. Por ejemplo:

```text
# Ruta del programa auxiliar askpass
Path askpass /usr/X11R6/bin/ssh-askpass
```

Si no hay ningún programa *askpass* disponible, `sudo` termina con un error.

### `-B`, `--bell`

Hace sonar la campana al pedir la contraseña cuando hay un terminal. Esta opción no tiene efecto si se usa un programa *askpass*.

### `-b`, `--background`

Ejecuta el comando indicado en segundo plano. No se puede usar el control de trabajos de la *shell* para manejar los procesos en segundo plano iniciados por `sudo`. La mayoría de los comandos interactivos no funcionan bien en segundo plano.

### `-C num`, `--close-from=num`

Cierra todos los descriptores de archivo mayores o iguales que `num` antes de ejecutar un comando. No se permiten valores menores que tres. De forma predeterminada, al ejecutar un comando `sudo` cierra todos los descriptores abiertos excepto la entrada estándar, la salida estándar y el error estándar. La política de seguridad puede restringir el uso de esta opción. La política *sudoers* solo permite `-C` si el administrador ha habilitado la opción `closefrom_override`.

### `-D directory`, `--chdir=directory`

Ejecuta el comando en el directorio especificado en lugar del directorio de trabajo actual. La política de seguridad puede devolver un error si el usuario no tiene permiso para especificar el directorio de trabajo.

### `-E`, `--preserve-env`

Indica a la política de seguridad que el usuario quiere conservar sus variables de entorno actuales. La política puede devolver un error si el usuario no tiene permiso para conservar el entorno.

### `--preserve-env=list`

Indica a la política de seguridad que el usuario quiere añadir la lista de variables de entorno, separadas por comas, a las que se conservan de su entorno. La política puede devolver un error si el usuario no tiene permiso para conservar el entorno. Esta opción se puede especificar varias veces.

### `-e`, `--edit`

Edita uno o más archivos en lugar de ejecutar un comando. Al consultar la política de seguridad se usa la cadena `sudoedit` en lugar de una ruta. Si la política autoriza al usuario, se siguen estos pasos:

1. Se hacen copias temporales de los archivos que se van a editar, cuyo propietario es el usuario que invoca el comando.
2. Se ejecuta el editor especificado por la política para editar los archivos temporales. La política *sudoers* usa las variables de entorno `SUDO_EDITOR`, `VISUAL` y `EDITOR` (en ese orden). Si no está definida ninguna, se usa el primer programa indicado en la opción `editor` de `sudoers(5)`.
3. Si se han modificado, los archivos temporales se copian de nuevo en su ubicación original y se eliminan las versiones temporales.

Para ayudar a evitar que se editen archivos no autorizados, se aplican las siguientes restricciones, salvo que la política de seguridad las permita explícitamente:

- No se pueden editar enlaces simbólicos (versión 1.8.15 y posteriores).
- No se siguen los enlaces simbólicos de la ruta que se va a editar si el usuario que invoca el comando puede escribir en el directorio padre, salvo que ese usuario sea `root` (versión 1.8.16 y posteriores).
- No se pueden editar archivos situados en un directorio en el que el usuario que invoca el comando puede escribir, salvo que ese usuario sea `root` (versión 1.8.16 y posteriores).

Nunca se permite a los usuarios editar archivos especiales de dispositivo.

Si el archivo especificado no existe, se crea. A diferencia de la mayoría de los comandos que ejecuta `sudo`, el editor se ejecuta con el entorno del usuario sin modificar. Si el archivo temporal queda vacío después de editarlo, se pide confirmación al usuario antes de instalarlo. Si por algún motivo `sudo` no puede actualizar un archivo con su versión editada, el usuario recibe un aviso y la copia editada se conserva en un archivo temporal.

### `-g group`, `--group=group`

Ejecuta el comando con `group` como grupo primario, en lugar del grupo primario especificado en la entrada del usuario de destino en la base de datos de contraseñas. `group` puede ser un nombre de grupo o un ID numérico de grupo (GID) precedido del carácter `#` (por ejemplo, `#0` para el GID 0). Al ejecutar un comando con un GID, muchas *shells* requieren escapar el `#` con una barra invertida (`\`). Si no se especifica la opción `-u`, el comando se ejecuta como el usuario que lo invoca. En ambos casos, el grupo primario será `group`. La política *sudoers* permite especificar con `-g` cualquiera de los grupos del usuario de destino, siempre que no se use la opción `-P`.

### `-H`, `--set-home`

Solicita que la política de seguridad establezca la variable de entorno `HOME` en el directorio personal especificado en la entrada del usuario de destino en la base de datos de contraseñas. Según la política, este puede ser el comportamiento predeterminado.

### `-h`, `--help`

Muestra un breve mensaje de ayuda en la salida estándar y termina.

### `-h host`, `--host=host`

Ejecuta el comando en el *host* especificado si el *plugin* de la política de seguridad admite comandos remotos. Actualmente, el *plugin* *sudoers* no los admite. También se puede usar junto con la opción `-l` para listar los privilegios de un usuario en el *host* remoto.

### `-i`, `--login`

Ejecuta como *shell* de inicio de sesión (*login shell*) la *shell* especificada en la entrada del usuario de destino en la base de datos de contraseñas. Esto significa que la *shell* lee los archivos específicos de inicio de sesión, como `.profile`, `.bash_profile` o `.login`. Si se especifica un comando, se pasa a la *shell* como un comando simple mediante la opción `-c`. El comando y sus argumentos se concatenan separados por espacios, después de escapar con una barra invertida (`\`) cada carácter (incluidos los espacios en blanco), excepto los alfanuméricos, los guiones bajos, los guiones y los signos de dólar. Si no se especifica ningún comando, se ejecuta una *shell* interactiva. `sudo` intenta cambiar al directorio personal de ese usuario antes de ejecutar la *shell*. El comando se ejecuta con un entorno similar al que recibiría un usuario al iniciar sesión. La mayoría de las *shells* se comportan de forma distinta cuando se especifica un comando que en una sesión interactiva; consulte el manual de su *shell* para más detalles. La sección «Command environment» del manual `sudoers(5)` documenta cómo afecta la opción `-i` al entorno en que se ejecuta un comando con la política *sudoers*.

### `-K`, `--remove-timestamp`

Similar a la opción `-k`, pero elimina todas las credenciales en caché del usuario, sea cual sea el terminal o el ID del proceso padre. La próxima vez que se ejecute `sudo` habrá que introducir una contraseña si la política de seguridad requiere autenticación. No se puede usar la opción `-K` junto con un comando u otra opción. Esta opción no requiere contraseña. No todas las políticas de seguridad admiten la caché de credenciales.

### `-k`, `--reset-timestamp`

Si se usa sin un comando, invalida las credenciales en caché del usuario para la sesión actual. La próxima vez que se ejecute `sudo` en la sesión habrá que introducir una contraseña si la política de seguridad requiere autenticación. De forma predeterminada, la política *sudoers* usa un registro independiente en la caché de credenciales para cada terminal (o para cada ID de proceso padre si no hay terminal). Así, la opción `-k` no interfiere con los comandos `sudo` ejecutados en otra sesión de terminal. Consulte la opción `timestamp_type` en `sudoers(5)` para más información. Esta opción no requiere contraseña y se añadió para que un usuario pueda revocar los permisos de `sudo` desde un archivo `.logout`.

Si se usa junto con un comando o una opción que pueda requerir contraseña, hace que `sudo` ignore las credenciales en caché del usuario. Por tanto, `sudo` pedirá una contraseña (si la política de seguridad lo requiere) y no actualizará las credenciales en caché.

No todas las políticas de seguridad admiten la caché de credenciales.

### `-l`, `--list`

Si no se especifica ningún comando, lista los privilegios en el *host* actual del usuario que lo invoca (o del especificado con la opción `-U`). Si esta opción se especifica varias veces y la política de seguridad admite una salida detallada, se usa un formato de lista más largo.

Si se especifica un comando y la política de seguridad lo permite en el *host* actual para el usuario que lo invoca (o para el especificado con la opción `-U`), se muestra la ruta completa del comando junto con sus argumentos. Si `-l` se especifica más de una vez (y la política lo admite), se muestra también, en formato detallado, la regla que coincide. Si se especifica un comando que la política no permite, `sudo` termina con un estado de 1.

### `-N`, `--no-update`

No actualiza las credenciales en caché del usuario, aunque este se autentique correctamente. A diferencia de `-k`, se usan las credenciales en caché existentes si son válidas. Para detectar si las credenciales en caché del usuario son válidas (o si no se requiere autenticación), se puede usar:

```bash
sudo -Nnv
```

No todas las políticas de seguridad admiten la caché de credenciales.

### `-n`, `--non-interactive`

Evita pedir al usuario cualquier tipo de entrada. Si se necesita una contraseña para ejecutar el comando, `sudo` muestra un mensaje de error y termina.

### `-P`, `--preserve-groups`

Conserva sin cambios el vector de grupos del usuario que invoca el comando. De forma predeterminada, la política *sudoers* inicializa el vector de grupos con la lista de grupos a los que pertenece el usuario de destino. Los ID de grupo real y efectivo, en cambio, se siguen ajustando a los del usuario de destino.

### `-p prompt`, `--prompt=prompt`

Usa un mensaje personalizado para pedir la contraseña, con secuencias de escape opcionales. La política *sudoers* admite las siguientes secuencias de escape con signo de porcentaje (`%`):

| Secuencia | Se expande a |
| --- | --- |
| `%H` | el nombre del *host* incluido el dominio (solo si el nombre de la máquina está totalmente cualificado o si está activada la opción `fqdn` en `sudoers(5)`) |
| `%h` | el nombre del *host* local sin el dominio |
| `%p` | el nombre del usuario cuya contraseña se solicita (respeta los indicadores `rootpw`, `targetpw` y `runaspw` de `sudoers(5)`) |
| `%U` | el nombre de inicio de sesión del usuario con el que se ejecutará el comando (`root` de forma predeterminada, salvo que se especifique también la opción `-u`) |
| `%u` | el nombre de inicio de sesión del usuario que invoca el comando |
| `%%` | dos caracteres `%` consecutivos se reducen a un solo carácter `%` |

El mensaje personalizado sustituye al predeterminado, especificado por la política de seguridad o por la variable de entorno `SUDO_PROMPT`. En los sistemas que usan PAM, también sustituye al mensaje especificado por un módulo PAM, salvo que el indicador `passprompt_override` esté desactivado en *sudoers*.

### `-R directory`, `--chroot=directory`

Cambia al directorio raíz especificado (véase `chroot(8)`) antes de ejecutar el comando. La política de seguridad puede devolver un error si el usuario no tiene permiso para especificar el directorio raíz.

### `-r role`, `--role=role`

Ejecuta el comando con un contexto de seguridad de SELinux que incluye el rol especificado.

### `-S`, `--stdin`

Escribe el mensaje en el error estándar y lee la contraseña de la entrada estándar en lugar de usar el dispositivo de terminal.

### `-s`, `--shell`

Ejecuta la *shell* especificada en la variable de entorno `SHELL`, si está definida, o la especificada en la entrada del usuario que lo invoca en la base de datos de contraseñas. Si se especifica un comando, se pasa a la *shell* como un comando simple mediante la opción `-c`. El comando y sus argumentos se concatenan separados por espacios, después de escapar con una barra invertida (`\`) cada carácter (incluidos los espacios en blanco), excepto los alfanuméricos, los guiones bajos, los guiones y los signos de dólar. Si no se especifica ningún comando, se ejecuta una *shell* interactiva. La mayoría de las *shells* se comportan de forma distinta cuando se especifica un comando que en una sesión interactiva; consulte el manual de su *shell* para más detalles.

### `-t type`, `--type=type`

Ejecuta el comando con un contexto de seguridad de SELinux que incluye el tipo especificado. Si no se especifica ninguno, el tipo predeterminado se deduce del rol.

### `-U user`, `--other-user=user`

Se usa junto con la opción `-l` para listar los privilegios de `user` en lugar de los del usuario que invoca el comando. La política de seguridad puede restringir la consulta de los privilegios de otros usuarios. Con la política *sudoers*, la opción `-U` está limitada a `root` y a los usuarios que tienen el privilegio `list` para el usuario especificado, o que pueden ejecutar cualquier comando como `root` o como `user` en el *host* actual.

### `-T timeout`, `--command-timeout=timeout`

Establece un límite de tiempo para el comando. Si el límite vence antes de que el comando termine, se finaliza el comando. La política de seguridad puede restringir la posibilidad de establecer límites de tiempo. La política *sudoers* requiere que los límites especificados por el usuario se habiliten explícitamente.

### `-u user`, `--user=user`

Ejecuta el comando como un usuario distinto del usuario de destino predeterminado (normalmente `root`). `user` puede ser un nombre de usuario o un ID numérico de usuario (UID) precedido del carácter `#` (por ejemplo, `#0` para el UID 0). Al ejecutar comandos con un UID, muchas *shells* requieren escapar el `#` con una barra invertida (`\`). Algunas políticas de seguridad pueden limitar los UID a los que figuran en la base de datos de contraseñas. La política *sudoers* permite UID que no están en ella, siempre que no esté activada la opción `targetpw`. Es posible que otras políticas no lo admitan.

### `-V`, `--version`

Muestra la versión de `sudo` y la de los *plugins* configurados. Si el usuario que lo invoca ya es `root`, la opción `-V` muestra las opciones que se pasaron a *configure* al compilar `sudo`; los *plugins* pueden mostrar información adicional, como las opciones predeterminadas.

### `-v`, `--validate`

Renueva las credenciales en caché del usuario y lo autentica si es necesario. Con el *plugin* *sudoers*, amplía de forma predeterminada el tiempo de `sudo` otros 15 minutos, sin ejecutar ningún comando. No todas las políticas de seguridad admiten credenciales en caché.

### `--`

Sirve para marcar el final de las opciones de `sudo`. Las opciones posteriores se pasan al comando.

Las opciones que admiten un valor solo se pueden especificar una vez, salvo que su descripción indique lo contrario. Así se evitan problemas causados por *scripts* mal escritos que invocan `sudo` con datos controlados por el usuario.

Las variables de entorno que se quieran establecer para el comando también se pueden pasar como opciones a `sudo` con la forma `VAR=value`, por ejemplo `LD_LIBRARY_PATH=/usr/local/pkg/lib`. Pueden estar sujetas a restricciones impuestas por el *plugin* de la política de seguridad. La política *sudoers* aplica a estas variables las mismas restricciones que a las variables de entorno existentes, con una diferencia importante: si la opción `setenv` está activada en *sudoers*, si el comando que se va a ejecutar tiene la etiqueta `SETENV` o si el comando que coincide es `ALL`, el usuario puede establecer variables que de otro modo estarían prohibidas. Consulte `sudoers(5)` para más información.

## EJECUCIÓN DE COMANDOS

Cuando `sudo` ejecuta un comando, la política de seguridad especifica su entorno de ejecución. Normalmente, los ID de usuario y de grupo reales y efectivos se ajustan a los del usuario de destino, según la base de datos de contraseñas, y el vector de grupos se inicializa a partir de la base de datos de grupos (salvo que se especifique la opción `-P`).

La política de seguridad puede especificar los siguientes parámetros:

- ID de usuario real y efectivo
- ID de grupo real y efectivo
- ID de grupos suplementarios
- la lista de variables de entorno
- directorio de trabajo actual
- máscara de modo de creación de archivos (*umask*)
- rol y tipo de SELinux
- prioridad de planificación (también llamada valor *nice*)

### Modelo de procesos

`sudo` puede ejecutar un comando de dos formas distintas.

**Con un pseudoterminal (*pty*).** Si hay configurado un *plugin* que registra la E/S del terminal, o si la política de seguridad lo pide explícitamente, se asigna un pseudoterminal nuevo y se usa `fork(2)` para crear un segundo proceso `sudo`, llamado *monitor*. El monitor crea una sesión de terminal nueva, con él mismo como líder y el *pty* como terminal de control. Llama otra vez a `fork(2)`, prepara el entorno de ejecución descrito antes y usa la llamada al sistema `execve(2)` para ejecutar el comando en el proceso hijo. El monitor existe para transmitir las señales de control de trabajos entre el terminal del usuario y el *pty* en el que se ejecuta el comando. Esto permite suspender y reanudar el comando con normalidad. Sin el monitor, el comando estaría en lo que POSIX llama un «grupo de procesos huérfano» y no recibiría del *kernel* ninguna señal de control de trabajos. Cuando el comando termina, por sí mismo o por una señal, el monitor pasa su estado de salida al proceso `sudo` principal y termina. Después, el proceso principal pasa ese estado a la función `close` de la política de seguridad y a la de cualquier *plugin* de auditoría configurado, y termina. Este modo es el predeterminado en las versiones de `sudo` 1.9.14 y posteriores con la política *sudoers*.

**Sin pseudoterminal.** Si no se usa ningún *pty*, `sudo` llama a `fork(2)`, prepara el entorno de ejecución descrito antes y usa la llamada al sistema `execve(2)` para ejecutar el comando en el proceso hijo. El proceso `sudo` principal espera a que el comando termine, pasa su estado de salida a la función `close` de la política de seguridad y a la de los *plugins* de auditoría configurados, y termina. Como caso especial, si el *plugin* de la política no define una función `close`, `sudo` ejecuta el comando directamente, sin llamar antes a `fork(2)`. El *plugin* de la política *sudoers* solo define una función `close` cuando el registro de E/S está habilitado, se requiere un *pty*, se especifica un rol de SELinux, el comando tiene un límite de tiempo o están habilitadas las opciones `pam_session` o `pam_setcred`. Ambas están habilitadas de forma predeterminada en los sistemas que usan PAM. Este modo es el predeterminado en las versiones de `sudo` anteriores a la 1.9.14 con la política *sudoers*.

En los sistemas que usan PAM, la función `close` de la política de seguridad se encarga de cerrar la sesión de PAM. También puede registrar el estado de salida del comando.

### Gestión de señales

Cuando el comando se ejecuta como hijo del proceso `sudo`, `sudo` le transmite las señales que recibe. Las señales `SIGINT` y `SIGQUIT` solo se transmiten cuando el comando se ejecuta en un *pty* nuevo o cuando la señal la envió un proceso de usuario, no el *kernel*. Así se evita que el comando reciba `SIGINT` dos veces cada vez que el usuario pulsa Control-C. Algunas señales, como `SIGSTOP` y `SIGKILL`, no se pueden capturar y, por tanto, no se transmiten al comando. Como regla general, use `SIGTSTP` en lugar de `SIGSTOP` cuando quiera suspender un comando ejecutado por `sudo`.

Como caso especial, `sudo` no transmite las señales enviadas por el propio comando que ejecuta. Así se evita que el comando se mate a sí mismo por accidente. En algunos sistemas, la utilidad `reboot(8)` envía `SIGTERM` a todos los procesos que no son del sistema, excepto a sí misma, antes de reiniciar. Esto evita que `sudo` devuelva a `reboot(8)` la señal `SIGTERM` que recibió. De lo contrario, `reboot(8)` podría terminar antes de que el sistema se reiniciara realmente y dejarlo medio muerto, en un estado similar al modo monousuario. Tenga en cuenta, sin embargo, que esta comprobación solo se aplica al comando ejecutado por `sudo`, no a otros procesos que ese comando pueda crear. Por eso, ejecutar con `sudo` un *script* que llama a `reboot(8)` o `shutdown(8)` puede dejar el sistema en ese estado indefinido, salvo que se ejecuten con la familia de funciones `exec()` en lugar de `system()` (que interpone una *shell* entre el comando y el proceso que lo llama).

### Plugins

Los *plugins* se pueden especificar con directivas `Plugin` en el archivo `sudo.conf(5)`. Se pueden cargar como objetos compartidos dinámicos (en los sistemas que los admiten) o compilar directamente en el binario de `sudo`. Si no existe el archivo `sudo.conf(5)` o no contiene ninguna línea `Plugin`, `sudo` usa `sudoers(5)` para los *plugins* de política, auditoría y registro de E/S. Consulte el manual `sudo.conf(5)` para conocer los detalles del archivo `/etc/sudo.conf`, y el manual `sudo_plugin(5)` para más información sobre la arquitectura de *plugins* de `sudo`.

## VALOR DE SALIDA

Si el comando se ejecuta correctamente, el estado de salida de `sudo` es el del programa ejecutado. Si el comando terminó por haber recibido una señal, `sudo` se envía a sí mismo esa misma señal.

Si se especificó la opción `-l` sin un comando, `sudo` termina con el valor 0 si el usuario está autorizado a ejecutar `sudo` y se autenticó correctamente (según requiera la política de seguridad). Si se especifica un comando con la opción `-l`, el valor de salida es 0 solo si la política de seguridad permite el comando; en caso contrario, es 1.

Si falla la autenticación, si hay un problema de configuración o de permisos, o si no se puede ejecutar el comando indicado, `sudo` termina con el valor 1. En este último caso, el mensaje de error se escribe en el error estándar. Si `sudo` no puede hacer `stat(2)` de una o más entradas del `PATH` del usuario, se muestra un error en el error estándar. (Si el directorio no existe o no es realmente un directorio, la entrada se ignora y no se muestra ningún error). Esto no debería ocurrir en circunstancias normales. El motivo más común de que `stat(2)` devuelva `permission denied` es que se use un *automounter* y uno de los directorios de su `PATH` esté en una máquina que en ese momento no es accesible.

## NOTAS DE SEGURIDAD

`sudo` intenta ser seguro al ejecutar comandos externos.

Para evitar la suplantación de comandos, `sudo` comprueba `.` y `""` (ambos indican el directorio actual) en último lugar al buscar un comando en el `PATH` del usuario (si alguno de ellos está en el `PATH`). Según la política de seguridad, la variable de entorno `PATH` del usuario se puede modificar, sustituir o pasar sin cambios al programa que ejecuta `sudo`.

Nunca se deben conceder a los usuarios privilegios de `sudo` para ejecutar archivos en los que puedan escribir o que estén en un directorio en el que puedan escribir. Si el usuario puede modificar o sustituir el comando, no hay forma de limitar qué otros comandos puede ejecutar.

De forma predeterminada, `sudo` solo registra el comando que ejecuta explícitamente. Si un usuario ejecuta un comando como `sudo su` o `sudo sh`, los comandos posteriores ejecutados desde esa *shell* no están sujetos a la política de seguridad de `sudo`. Lo mismo ocurre con los comandos que permiten escapar a una *shell* (*shell escapes*), incluida la mayoría de los editores. Si el registro de E/S está habilitado, se registrará la entrada o la salida de los comandos posteriores, pero no habrá *logs* tradicionales de ellos. Por eso, al dar acceso a comandos mediante `sudo`, hay que comprobar que no proporcionen por descuido una *shell* de `root` efectiva. Para saber cómo abordarlo, consulte la sección «Preventing shell escapes» de `sudoers(5)`.

Para evitar que se revele información potencialmente sensible, `sudo` desactiva de forma predeterminada los *core dumps* mientras se ejecuta (se vuelven a activar para el comando que ejecuta). Esta práctica histórica viene de una época en que la mayoría de los sistemas operativos permitían de forma predeterminada que los procesos *set-user-ID* generaran *core dumps*. Para ayudar a depurar los fallos de `sudo`, puede volver a activarlos estableciendo `disable_coredump` en `false` en el archivo `sudo.conf(5)`:

```text
Set disable_coredump false
```

Consulte el manual `sudo.conf(5)` para más información.

## ENTORNO

`sudo` usa las siguientes variables de entorno. La política de seguridad controla el contenido real del entorno del comando.

| Variable | Significado |
| --- | --- |
| `EDITOR` | Editor predeterminado en el modo `-e` (*sudoedit*) si no están definidas `SUDO_EDITOR` ni `VISUAL`. |
| `MAIL` | Se establece en la cola de correo del usuario de destino cuando se especifica la opción `-i` o cuando `env_reset` está habilitado en *sudoers* (salvo que `MAIL` figure en la lista `env_keep`). |
| `HOME` | Se establece en el directorio personal del usuario de destino cuando se especifican las opciones `-i` o `-H`, cuando se especifica `-s` y `set_home` está activado en *sudoers*, cuando `always_set_home` está habilitado en *sudoers*, o cuando `env_reset` está habilitado en *sudoers* y `HOME` no figura en la lista `env_keep`. |
| `LOGNAME` | Se establece en el nombre de inicio de sesión del usuario de destino cuando se especifica la opción `-i`, cuando la opción `set_logname` está habilitada en *sudoers*, o cuando la opción `env_reset` está habilitada en *sudoers* (salvo que `LOGNAME` figure en la lista `env_keep`). |
| `PATH` | La política de seguridad puede sustituirla. |
| `SHELL` | Determina la *shell* que se ejecuta con la opción `-s`. |
| `SUDO_ASKPASS` | Especifica la ruta de un programa auxiliar para leer la contraseña si no hay ningún terminal disponible o si se especifica la opción `-A`. |
| `SUDO_COMMAND` | Contiene el comando ejecutado por `sudo`, incluidos sus argumentos, que se truncan a 4096 caracteres para evitar un posible error de ejecución. |
| `SUDO_EDITOR` | Editor predeterminado en el modo `-e` (*sudoedit*). |
| `SUDO_GID` | Contiene el ID de grupo del usuario que invocó `sudo`. |
| `SUDO_PROMPT` | Se usa como mensaje predeterminado para pedir la contraseña, salvo que se especifique la opción `-p`. |
| `SUDO_PS1` | Si está definida, `PS1` toma su valor en el programa que se ejecuta. |
| `SUDO_UID` | Contiene el ID de usuario del usuario que invocó `sudo`. |
| `SUDO_USER` | Contiene el nombre de inicio de sesión del usuario que invocó `sudo`. |
| `USER` | Tiene el mismo valor que `LOGNAME`, descrita antes. |
| `VISUAL` | Editor predeterminado en el modo `-e` (*sudoedit*) si `SUDO_EDITOR` no está definida. |

## ARCHIVOS

- `/etc/sudo.conf`: configuración de `sudo`.

## EJEMPLOS

Los siguientes ejemplos suponen una política de seguridad bien configurada.

Para listar los archivos de un directorio que no se puede leer:

```bash
sudo ls /usr/local/protected
```

Para listar el directorio personal del usuario `yaz` en una máquina donde el sistema de archivos que contiene `~yaz` no se exporta como `root`:

```bash
sudo -u yaz ls ~yaz
```

Para editar el archivo `index.html` como el usuario `www`:

```bash
sudoedit -u www ~www/htdocs/index.html
```

Para ver los *logs* del sistema accesibles solo para `root` y para los usuarios del grupo `adm`:

```bash
sudo -g adm more /var/log/syslog
```

Para ejecutar un editor como `jim` con un grupo primario distinto:

```bash
sudoedit -u jim -g audio ~jim/sound.txt
```

Para apagar una máquina:

```bash
sudo shutdown -r +15 "quick reboot"
```

> [!note] Nota de traducción
> El original dice «apagar» (*shut down*), pero la opción `-r` de `shutdown` **reinicia** la máquina.

Para obtener una lista del uso de los directorios de la partición `/home`. Los comandos se ejecutan en una *subshell* para que funcionen el comando `cd` y la redirección a un archivo:

```bash
sudo sh -c "cd /home ; du -s * | sort -rn > USAGE"
```

## DIAGNÓSTICOS

Entre los mensajes de error que genera `sudo` están los siguientes:

### `editing files in a writable directory is not permitted`

(No se permite editar archivos en un directorio con permiso de escritura). De forma predeterminada, `sudoedit` no permite editar un archivo si el usuario que lo invoca puede escribir en alguno de los directorios padres. Así se evita una condición de carrera (*race condition*) que podría permitirle sobrescribir un archivo arbitrario. Consulte la opción `sudoedit_checkdir` en `sudoers(5)` para más información.

### `editing symbolic links is not permitted`

(No se permite editar enlaces simbólicos). De forma predeterminada, `sudoedit` no sigue los enlaces simbólicos al abrir archivos. Consulte la opción `sudoedit_follow` en `sudoers(5)` para más información.

### `effective uid is not 0, is sudo installed setuid root?`

(El UID efectivo no es 0, ¿está `sudo` instalado con *setuid root*?). `sudo` no se ejecutó con privilegios de `root`. El binario de `sudo` debe pertenecer al usuario `root` y tener activado el bit *set-user-ID*. Además, no debe estar en un sistema de archivos montado con la opción `nosuid` ni en uno NFS que asigne el UID 0 a un UID sin privilegios.

### `effective uid is not 0, is sudo on a file system with the 'nosuid' option set or an NFS file system without root privileges?`

(El UID efectivo no es 0, ¿está `sudo` en un sistema de archivos con la opción `nosuid` o en uno NFS sin privilegios de `root`?). `sudo` no se ejecutó con privilegios de `root`. El binario tiene el propietario y los permisos correctos, pero aun así no se ejecutó con esos privilegios. El motivo más común es que el sistema de archivos donde está el binario se montó con la opción `nosuid`, o que es uno NFS que asigna el UID 0 a un UID sin privilegios.

### `fatal error, unable to load plugins`

(Error fatal, no se pueden cargar los *plugins*). Se produjo un error al cargar o inicializar los *plugins* especificados en `sudo.conf(5)`.

### `invalid environment variable name`

(Nombre de variable de entorno no válido). Uno o más nombres de variables de entorno especificados con la opción `-E` contenían un signo igual (`=`). Los argumentos de `-E` deben ser nombres de variables de entorno sin un valor asociado.

### `no password was provided`

(No se proporcionó ninguna contraseña). Cuando `sudo` intentó leer la contraseña, no recibió ningún carácter. Puede ocurrir si no hay ningún terminal disponible (o se especifica la opción `-S`) y la entrada estándar se ha redirigido desde `/dev/null`.

### `a terminal is required to read the password`

(Se necesita un terminal para leer la contraseña). `sudo` necesita leer la contraseña, pero no tiene ningún mecanismo para hacerlo. No hay un terminal del que leerla, no se ha configurado `sudo` para leer de la entrada estándar, no se usó la opción `-S` y no se ha especificado un programa auxiliar *askpass*, ni con el archivo `sudo.conf(5)` ni con la variable de entorno `SUDO_ASKPASS`.

### `no writable temporary directory found`

(No se encontró un directorio temporal con permiso de escritura). `sudoedit` no pudo encontrar un directorio temporal utilizable para guardar sus archivos intermedios.

### `The “no new privileges” flag is set, which prevents sudo from running as root.`

(El indicador «no new privileges» está activado, lo que impide que `sudo` se ejecute como `root`). `sudo` lo ejecutó un proceso que tiene activado el indicador «no new privileges» de Linux. Este indicador hace que se ignore el bit *set-user-ID* al ejecutar un archivo, lo que impide que `sudo` funcione. La causa más probable es ejecutar `sudo` dentro de un contenedor que activa ese indicador. Consulte la documentación para saber si se puede configurar el contenedor para que no lo active.

### `sudo must be owned by uid 0 and have the setuid bit set`

(`sudo` debe pertenecer al UID 0 y tener activado el bit *setuid*). `sudo` no se ejecutó con privilegios de `root`. El binario no tiene el propietario o los permisos correctos. Debe pertenecer al usuario `root` y tener activado el bit *set-user-ID*.

### `sudoedit is not supported on this platform`

(`sudoedit` no se admite en esta plataforma). Solo es posible ejecutar `sudoedit` en sistemas que permiten establecer el ID de usuario efectivo.

### `timed out reading password`

(Se agotó el tiempo de espera al leer la contraseña). El usuario no introdujo una contraseña antes de que venciera el tiempo de espera (5 minutos de forma predeterminada).

### `you do not exist in the passwd database`

(Usted no existe en la base de datos `passwd`). Su ID de usuario no aparece en la base de datos `passwd` del sistema.

### `you may not specify environment variables in edit mode`

(No puede especificar variables de entorno en el modo de edición). Solo se pueden especificar variables de entorno al ejecutar un comando. Al editar un archivo, el editor se ejecuta con el entorno del usuario sin modificar.

## VÉASE TAMBIÉN

[su(1)](../man1/su-1.md), `stat(2)`, `login_cap(3)`, [passwd(5)](../man5/passwd-5.md), `sudo.conf(5)`, `sudo_plugin(5)`, `sudoers(5)`, `sudoers_timestamp(5)`, `sudoreplay(8)`, `visudo(8)`

## HISTORIA

Consulte el archivo `HISTORY.md` de la distribución de `sudo` (<https://www.sudo.ws/about/history/>) para conocer una breve historia de `sudo`.

## AUTORES

Muchas personas han trabajado en `sudo` a lo largo de los años. El código de esta versión lo escribió principalmente:

Todd C. Miller

Consulte el archivo `CONTRIBUTORS.md` de la distribución de `sudo` (<https://www.sudo.ws/about/contributors/>) para ver una lista completa de las personas que han contribuido.

## ADVERTENCIAS

No hay una forma fácil de impedir que un usuario obtenga una *shell* de `root` si se le permite ejecutar comandos arbitrarios con `sudo`. Además, muchos programas (como los editores) permiten ejecutar comandos escapando a una *shell*, lo que evita las comprobaciones de `sudo`. Sin embargo, en la mayoría de los sistemas se pueden impedir estos *shell escapes* con la función `noexec` del *plugin* `sudoers(5)`.

No tiene sentido ejecutar el comando `cd` directamente con `sudo`, por ejemplo,

```bash
sudo cd /usr/local/protected
```

porque, cuando el comando termina, el proceso padre (su *shell*) sigue siendo el mismo. La opción `-D` permite ejecutar un comando en un directorio concreto.

Ejecutar *scripts* de *shell* con `sudo` puede exponer los mismos fallos del *kernel* que hacen inseguros los *scripts* de *shell* *set-user-ID* en algunos sistemas operativos (si su sistema tiene un directorio `/dev/fd/`, los *scripts* *set-user-ID* suelen ser seguros).

## ERRORES

Si cree que ha encontrado un error en `sudo`, puede enviar un informe en <https://bugzilla.sudo.ws/>.

## SOPORTE

Hay soporte gratuito limitado en la lista de correo *sudo-users*. Visite <https://www.sudo.ws/mailman/listinfo/sudo-users> para suscribirse o buscar en los archivos.

## DESCARGO DE RESPONSABILIDAD

`sudo` se proporciona «TAL CUAL» y se rechaza cualquier garantía expresa o implícita, incluidas, entre otras, las garantías implícitas de comerciabilidad y de idoneidad para un fin determinado. Consulte el archivo `LICENSE.md` distribuido con `sudo` o <https://www.sudo.ws/about/license/> para conocer todos los detalles.

---

[← ss(8)](ss-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [ufw(8) →](ufw-8.md)
