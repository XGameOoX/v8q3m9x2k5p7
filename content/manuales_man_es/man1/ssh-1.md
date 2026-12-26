---
title: "ssh(1)"
description: "Cliente de inicio de sesión remoto de OpenSSH"
pagina: "ssh(1)"
seccion: 1
paquete: "openssh-client"
version: "1:9.6p1-3ubuntu13.20"
traducido: "2026-12-25"
estado: "al día"
language: es
type: reference
tags:
  - linux
  - manual
  - man
  - man1
  - ssh
---

# SSH(1) — ssh

[← scp(1)](scp-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [su(1) →](su-1.md)

## NOMBRE

`ssh` — Cliente de inicio de sesión remoto de OpenSSH

## SINOPSIS

```text
ssh [-46AaCfGgKkMNnqsTtVvXxYy] [-B bind_interface] [-b bind_address] [-c cipher_spec]
    [-D [bind_address:]port] [-E log_file] [-e escape_char] [-F configfile] [-I pkcs11]
    [-i identity_file] [-J destination] [-L address] [-l login_name] [-m mac_spec]
    [-O ctl_cmd] [-o option] [-P tag] [-p port] [-R address] [-S ctl_path]
    [-W host:port] [-w local_tun[:remote_tun]] destination [command [argument ...]]

ssh [-Q query_option]
```

## DESCRIPCIÓN

`ssh` (cliente SSH) es un programa para iniciar sesión en una máquina remota y ejecutar comandos en ella. Está pensado para ofrecer comunicaciones cifradas y seguras entre dos *hosts* que no son de confianza a través de una red insegura. También se pueden reenviar por el canal seguro conexiones X11, puertos TCP arbitrarios y *sockets* de dominio Unix.

`ssh` se conecta e inicia sesión en el destino (`destination`) especificado, que puede tener la forma `[user@]hostname` o ser un URI de la forma `ssh://[user@]hostname[:port]`. El usuario debe demostrar su identidad a la máquina remota con uno de varios métodos (véase más abajo).

Si se especifica un comando (`command`), se ejecuta en el *host* remoto en lugar de una *shell* de inicio de sesión. Se puede indicar una línea de comandos completa como `command`, o un comando con argumentos adicionales. Si se indican argumentos, se añaden al comando, separados por espacios, antes de enviarlo al servidor para su ejecución.

Las opciones son las siguientes:

### `-4`

Obliga a `ssh` a usar solo direcciones IPv4.

### `-6`

Obliga a `ssh` a usar solo direcciones IPv6.

### `-A`

Habilita el reenvío de conexiones de un agente de autenticación, como `ssh-agent(1)`. También se puede especificar para cada *host* en un archivo de configuración.

El reenvío del agente debe habilitarse con cautela. Los usuarios que puedan saltarse los permisos de archivos en el *host* remoto (los del *socket* de dominio Unix del agente) pueden acceder al agente local mediante la conexión reenviada. Un atacante no puede obtener las claves del agente, pero sí realizar operaciones con ellas que le permitan autenticarse con las identidades cargadas. Una alternativa más segura puede ser usar un *jump host* (véase `-J`).

### `-a`

Deshabilita el reenvío de la conexión del agente de autenticación.

### `-B bind_interface`

Se asocia a la dirección de `bind_interface` antes de intentar conectarse al *host* de destino. Solo es útil en sistemas con más de una dirección.

### `-b bind_address`

Usa `bind_address` de la máquina local como dirección de origen de la conexión. Solo es útil en sistemas con más de una dirección.

### `-C`

Solicita la compresión de todos los datos (incluidos `stdin`, `stdout`, `stderr` y los datos de las conexiones X11, TCP y de dominio Unix reenviadas). El algoritmo de compresión es el mismo que usa `gzip(1)`. La compresión es conveniente en líneas de módem y otras conexiones lentas, pero en redes rápidas solo ralentiza. El valor predeterminado se puede establecer para cada *host* en los archivos de configuración; véase la opción `Compression` en `ssh_config(5)`.

### `-c cipher_spec`

Selecciona la especificación de cifrado de la sesión. `cipher_spec` es una lista de algoritmos de cifrado separados por comas, en orden de preferencia. Consulte la palabra clave `Ciphers` en `ssh_config(5)` para más información.

### `-D [bind_address:]port`

Especifica un reenvío de puertos local «dinámico» a nivel de aplicación. Funciona asignando un *socket* que escucha en `port` en el lado local, opcionalmente asociado a la dirección `bind_address`. Cada vez que se establece una conexión con ese puerto, se reenvía por el canal seguro, y se usa el protocolo de la aplicación para determinar a dónde conectarse desde la máquina remota. Actualmente se admiten los protocolos SOCKS4 y SOCKS5, y `ssh` actúa como servidor SOCKS. Solo `root` puede reenviar puertos privilegiados. Los reenvíos dinámicos también se pueden especificar en el archivo de configuración.

Las direcciones IPv6 se pueden especificar entre corchetes. Solo el superusuario puede reenviar puertos privilegiados. De forma predeterminada, el puerto local se asocia según el ajuste `GatewayPorts`. Sin embargo, se puede usar una `bind_address` explícita para asociar la conexión a una dirección concreta. Con `localhost` como `bind_address`, el puerto de escucha es solo para uso local. Con una dirección vacía o `*`, el puerto está disponible desde todas las interfaces.

### `-E log_file`

Añade los *logs* de depuración a `log_file` en lugar de enviarlos al error estándar.

### `-e escape_char`

Establece el carácter de escape de las sesiones con un *pty* (predeterminado: `~`). El carácter de escape solo se reconoce al principio de una línea. Seguido de un punto (`.`), cierra la conexión; seguido de Control-Z, la suspende; y seguido de sí mismo, envía una vez el carácter de escape. Si se establece en `none`, se deshabilitan todos los escapes y la sesión es totalmente transparente.

### `-F configfile`

Especifica un archivo de configuración por usuario alternativo. Si se indica un archivo de configuración en la línea de comandos, se ignora el de todo el sistema (`/etc/ssh/ssh_config`). El archivo de configuración por usuario predeterminado es `~/.ssh/config`. Si se establece en `none`, no se lee ningún archivo de configuración.

### `-f`

Solicita que `ssh` pase a segundo plano justo antes de ejecutar el comando. Es útil si `ssh` va a pedir contraseñas o *passphrases*, pero el usuario lo quiere en segundo plano. Implica `-n`. La forma recomendada de iniciar programas X11 en un sitio remoto es algo como `ssh -f host xterm`.

Si la opción de configuración `ExitOnForwardFailure` vale `yes`, un cliente iniciado con `-f` espera a que se establezcan correctamente todos los reenvíos de puertos remotos antes de pasar a segundo plano. Consulte la descripción de `ForkAfterAuthentication` en `ssh_config(5)` para más detalles.

### `-G`

Hace que `ssh` muestre su configuración después de evaluar los bloques `Host` y `Match`, y termine.

### `-g`

Permite que *hosts* remotos se conecten a los puertos locales reenviados. Si se usa en una conexión multiplexada, esta opción debe especificarse en el proceso maestro.

### `-I pkcs11`

Especifica la biblioteca compartida PKCS#11 que `ssh` debe usar para comunicarse con un *token* PKCS#11 que proporciona claves para la autenticación del usuario.

### `-i identity_file`

Selecciona el archivo del que se lee la identidad (clave privada) para la autenticación con clave pública. También se puede especificar un archivo de clave pública para usar la clave privada correspondiente cargada en `ssh-agent(1)` cuando el archivo de la clave privada no está presente localmente. Los valores predeterminados son `~/.ssh/id_rsa`, `~/.ssh/id_ecdsa`, `~/.ssh/id_ecdsa_sk`, `~/.ssh/id_ed25519`, `~/.ssh/id_ed25519_sk` y `~/.ssh/id_dsa`. Los archivos de identidad también se pueden especificar para cada *host* en el archivo de configuración. Se pueden usar varias opciones `-i` (y varias identidades en los archivos de configuración). Si no se ha especificado explícitamente ningún certificado con la directiva `CertificateFile`, `ssh` también intenta cargar la información del certificado del archivo cuyo nombre se obtiene añadiendo `-cert.pub` a los nombres de los archivos de identidad.

### `-J destination`

Se conecta al *host* de destino estableciendo primero una conexión `ssh` con el *jump host* (*host* de salto) descrito por `destination` y, desde allí, un reenvío TCP hacia el destino final. Se pueden especificar varios saltos separados por comas. Es un atajo para especificar la directiva de configuración `ProxyJump`. Tenga en cuenta que las directivas de configuración indicadas en la línea de comandos se aplican por lo general al *host* de destino, no a los *jump hosts*. Use `~/.ssh/config` para especificar la configuración de estos.

### `-K`

Habilita la autenticación basada en GSSAPI y el reenvío (delegación) de credenciales GSSAPI al servidor.

### `-k`

Deshabilita el reenvío (delegación) de credenciales GSSAPI al servidor.

### `-L` (reenvío de puerto local)

```text
-L [bind_address:]port:host:hostport
-L [bind_address:]port:remote_socket
-L local_socket:host:hostport
-L local_socket:remote_socket
```

Especifica que las conexiones al puerto TCP o *socket* Unix indicado en el *host* local (cliente) se reenvíen al *host* y puerto, o al *socket* Unix, indicado en el lado remoto. Funciona asignando un *socket* que escucha en un puerto TCP del lado local (opcionalmente asociado a la dirección `bind_address`) o en un *socket* Unix. Cada vez que se establece una conexión con el puerto o *socket* local, se reenvía por el canal seguro, y desde la máquina remota se establece una conexión con el puerto `hostport` de `host` o con el *socket* Unix `remote_socket`.

Los reenvíos de puertos también se pueden especificar en el archivo de configuración. Solo el superusuario puede reenviar puertos privilegiados. Las direcciones IPv6 se pueden especificar entre corchetes.

De forma predeterminada, el puerto local se asocia según el ajuste `GatewayPorts`. Sin embargo, se puede usar una `bind_address` explícita para asociar la conexión a una dirección concreta. Con `localhost` como `bind_address`, el puerto de escucha es solo para uso local. Con una dirección vacía o `*`, el puerto está disponible desde todas las interfaces.

### `-l login_name`

Especifica el usuario con el que se inicia sesión en la máquina remota. También se puede especificar para cada *host* en el archivo de configuración.

### `-M`

Pone el cliente `ssh` en modo «maestro» (*master*) para compartir la conexión. Con varias opciones `-M`, `ssh` se pone en modo maestro, pero requiere confirmación mediante `ssh-askpass(1)` antes de cada operación que cambie el estado de la multiplexación (por ejemplo, abrir una sesión nueva). Consulte la descripción de `ControlMaster` en `ssh_config(5)` para más detalles.

### `-m mac_spec`

Una lista de algoritmos MAC (*message authentication code*) separados por comas, en orden de preferencia. Consulte la palabra clave `MACs` en `ssh_config(5)` para más información.

### `-N`

No ejecuta ningún comando remoto. Es útil para limitarse a reenviar puertos. Consulte la descripción de `SessionType` en `ssh_config(5)` para más detalles.

### `-n`

Redirige `stdin` desde `/dev/null` (en realidad, impide leer de `stdin`). Debe usarse cuando `ssh` se ejecuta en segundo plano. Un truco habitual es usarla para ejecutar programas X11 en una máquina remota. Por ejemplo, `ssh -n shadows.cs.hut.fi emacs &` inicia un emacs en `shadows.cs.hut.fi`, y la conexión X11 se reenvía automáticamente por un canal cifrado. El programa `ssh` pasa a segundo plano. (No funciona si `ssh` necesita pedir una contraseña o *passphrase*; véase también la opción `-f`). Consulte la descripción de `StdinNull` en `ssh_config(5)` para más detalles.

### `-O ctl_cmd`

Controla un proceso maestro activo de multiplexación de conexiones. Cuando se especifica la opción `-O`, el argumento `ctl_cmd` se interpreta y se pasa al proceso maestro. Los comandos válidos son:

- `check`: comprueba que el proceso maestro está en ejecución
- `forward`: solicita reenvíos sin ejecutar comandos
- `cancel`: cancela reenvíos
- `exit`: solicita al maestro que termine
- `stop`: solicita al maestro que deje de aceptar más peticiones de multiplexación

### `-o option`

Sirve para indicar opciones con el formato del archivo de configuración. Es útil para especificar opciones que no tienen un parámetro propio en la línea de comandos. Para conocer todos los detalles de las opciones siguientes y sus valores posibles, consulte `ssh_config(5)`.

`AddKeysToAgent`, `AddressFamily`, `BatchMode`, `BindAddress`, `CanonicalDomains`, `CanonicalizeFallbackLocal`, `CanonicalizeHostname`, `CanonicalizeMaxDots`, `CanonicalizePermittedCNAMEs`, `CASignatureAlgorithms`, `CertificateFile`, `CheckHostIP`, `Ciphers`, `ClearAllForwardings`, `Compression`, `ConnectionAttempts`, `ConnectTimeout`, `ControlMaster`, `ControlPath`, `ControlPersist`, `DynamicForward`, `EnableEscapeCommandline`, `EscapeChar`, `ExitOnForwardFailure`, `FingerprintHash`, `ForkAfterAuthentication`, `ForwardAgent`, `ForwardX11`, `ForwardX11Timeout`, `ForwardX11Trusted`, `GatewayPorts`, `GlobalKnownHostsFile`, `GSSAPIAuthentication`, `GSSAPIKeyExchange`, `GSSAPIClientIdentity`, `GSSAPIDelegateCredentials`, `GSSAPIKexAlgorithms`, `GSSAPIRenewalForcesRekey`, `GSSAPIServerIdentity`, `GSSAPITrustDns`, `HashKnownHosts`, `Host`, `HostbasedAcceptedAlgorithms`, `HostbasedAuthentication`, `HostKeyAlgorithms`, `HostKeyAlias`, `Hostname`, `IdentitiesOnly`, `IdentityAgent`, `IdentityFile`, `IPQoS`, `KbdInteractiveAuthentication`, `KbdInteractiveDevices`, `KexAlgorithms`, `KnownHostsCommand`, `LocalCommand`, `LocalForward`, `LogLevel`, `MACs`, `Match`, `NoHostAuthenticationForLocalhost`, `NumberOfPasswordPrompts`, `PasswordAuthentication`, `PermitLocalCommand`, `PermitRemoteOpen`, `PKCS11Provider`, `Port`, `PreferredAuthentications`, `ProxyCommand`, `ProxyJump`, `ProxyUseFdpass`, `PubkeyAcceptedAlgorithms`, `PubkeyAuthentication`, `RekeyLimit`, `RemoteCommand`, `RemoteForward`, `RequestTTY`, `RequiredRSASize`, `SendEnv`, `ServerAliveInterval`, `ServerAliveCountMax`, `SessionType`, `SetEnv`, `StdinNull`, `StreamLocalBindMask`, `StreamLocalBindUnlink`, `StrictHostKeyChecking`, `TCPKeepAlive`, `Tunnel`, `TunnelDevice`, `UpdateHostKeys`, `User`, `UserKnownHostsFile`, `VerifyHostKeyDNS`, `VisualHostKey`, `XAuthLocation`

### `-P tag`

Especifica un nombre de etiqueta que se puede usar para seleccionar configuración en `ssh_config(5)`. Consulte las palabras clave `Tag` y `Match` en `ssh_config(5)` para más información.

### `-p port`

Puerto al que conectarse en el *host* remoto. Se puede especificar para cada *host* en el archivo de configuración.

### `-Q query_option`

Consulta los algoritmos admitidos por una de las siguientes características:

| Valor | Qué consulta |
| --- | --- |
| `cipher` | cifrados simétricos admitidos |
| `cipher-auth` | cifrados simétricos admitidos que permiten cifrado autenticado |
| `help` | términos de consulta admitidos por la opción `-Q` |
| `mac` | códigos de integridad de mensajes admitidos |
| `kex` | algoritmos de intercambio de claves |
| `kex-gss` | algoritmos de intercambio de claves de GSSAPI |
| `key` | tipos de clave |
| `key-ca-sign` | algoritmos de firma de CA válidos para certificados |
| `key-cert` | tipos de clave de certificado |
| `key-plain` | tipos de clave que no son de certificado |
| `key-sig` | todos los tipos de clave y algoritmos de firma |
| `protocol-version` | versiones admitidas del protocolo SSH |
| `sig` | algoritmos de firma admitidos |

También se puede usar cualquier palabra clave de `ssh_config(5)` o `sshd_config(5)` que admita una lista de algoritmos como alias de la `query_option` correspondiente.

### `-q`

Modo silencioso. Suprime la mayoría de los mensajes de aviso y diagnóstico.

### `-R` (reenvío de puerto remoto)

```text
-R [bind_address:]port:host:hostport
-R [bind_address:]port:local_socket
-R remote_socket:host:hostport
-R remote_socket:local_socket
-R [bind_address:]port
```

Especifica que las conexiones al puerto TCP o *socket* Unix indicado en el *host* remoto (servidor) se reenvíen al lado local.

Funciona asignando un *socket* que escucha en un puerto TCP o en un *socket* Unix del lado remoto. Cada vez que se establece una conexión con ese puerto o *socket*, se reenvía por el canal seguro, y desde la máquina local se establece una conexión con un destino explícito: el puerto `hostport` de `host`, o `local_socket`. Si no se especificó ningún destino explícito, `ssh` actúa como *proxy* SOCKS 4/5 y reenvía las conexiones a los destinos que solicite el cliente SOCKS remoto.

Los reenvíos de puertos también se pueden especificar en el archivo de configuración. Los puertos privilegiados solo se pueden reenviar si se inicia sesión como `root` en la máquina remota. Las direcciones IPv6 se pueden especificar entre corchetes.

De forma predeterminada, los *sockets* TCP de escucha del servidor se asocian solo a la interfaz de *loopback*. Esto se puede cambiar especificando una `bind_address`. Una `bind_address` vacía, o la dirección `*`, indica que el *socket* remoto debe escuchar en todas las interfaces. Especificar una `bind_address` remota solo funciona si la opción `GatewayPorts` del servidor está habilitada (véase `sshd_config(5)`).

Si el argumento `port` es `0`, el puerto de escucha se asigna dinámicamente en el servidor y se comunica al cliente en tiempo de ejecución. Cuando se usa junto con `-O forward`, el puerto asignado se muestra en la salida estándar.

### `-S ctl_path`

Especifica la ubicación de un *socket* de control para compartir la conexión, o la cadena `none` para deshabilitarlo. Consulte la descripción de `ControlPath` y `ControlMaster` en `ssh_config(5)` para más detalles.

### `-s`

Sirve para solicitar la invocación de un subsistema en el sistema remoto. Los subsistemas facilitan el uso de SSH como transporte seguro para otras aplicaciones (por ejemplo, `sftp(1)`). El subsistema se especifica como el comando remoto. Consulte la descripción de `SessionType` en `ssh_config(5)` para más detalles.

### `-T`

Deshabilita la asignación de un pseudoterminal.

### `-t`

Fuerza la asignación de un pseudoterminal. Sirve para ejecutar en una máquina remota programas de pantalla completa, lo que puede ser muy útil, por ejemplo, para implementar servicios de menús. Varias opciones `-t` fuerzan la asignación de un *tty* aunque `ssh` no tenga un *tty* local.

### `-V`

Muestra el número de versión y termina.

### `-v`

Modo detallado. Hace que `ssh` muestre mensajes de depuración sobre su progreso. Es útil para depurar problemas de conexión, autenticación y configuración. Varias opciones `-v` aumentan el nivel de detalle. El máximo es 3.

### `-W host:port`

Solicita que la entrada y la salida estándar del cliente se reenvíen a `host` en el puerto `port` por el canal seguro. Implica `-N`, `-T`, `ExitOnForwardFailure` y `ClearAllForwardings`, aunque estas se pueden cambiar en el archivo de configuración o con opciones `-o` en la línea de comandos.

### `-w local_tun[:remote_tun]`

Solicita el reenvío de dispositivos de túnel con los dispositivos `tun(4)` especificados entre el cliente (`local_tun`) y el servidor (`remote_tun`).

Los dispositivos se pueden especificar con un ID numérico o con la palabra clave `any`, que usa el siguiente dispositivo de túnel disponible. Si no se especifica `remote_tun`, el valor predeterminado es `any`. Véanse también las directivas `Tunnel` y `TunnelDevice` en `ssh_config(5)`.

Si la directiva `Tunnel` no está definida, se establece en el modo de túnel predeterminado, `point-to-point`. Si se quiere otro modo de reenvío de `Tunnel`, debe especificarse antes de `-w`.

### `-X`

Habilita el reenvío de X11. También se puede especificar para cada *host* en un archivo de configuración.

El reenvío de X11 debe habilitarse con cautela. Los usuarios que puedan saltarse los permisos de archivos en el *host* remoto (los de la base de datos de autorización X del usuario) pueden acceder a la pantalla X11 local mediante la conexión reenviada. Un atacante podría entonces, por ejemplo, registrar las pulsaciones del teclado.

Por este motivo, el reenvío de X11 está sujeto de forma predeterminada a las restricciones de la extensión X11 SECURITY. Consulte la opción `-Y` de `ssh` y la directiva `ForwardX11Trusted` en `ssh_config(5)` para más información.

(Específico de Debian: el reenvío de X11 no está sujeto de forma predeterminada a las restricciones de la extensión X11 SECURITY, porque actualmente demasiados programas fallan en ese modo. Establezca la opción `ForwardX11Trusted` en `no` para recuperar el comportamiento original. Esto puede cambiar en el futuro según las mejoras del lado del cliente).

### `-x`

Deshabilita el reenvío de X11.

### `-Y`

Habilita el reenvío de X11 de confianza (*trusted*). Estos reenvíos no están sujetos a los controles de la extensión X11 SECURITY.

(Específico de Debian: en la configuración predeterminada, esta opción equivale a `-X`, porque `ForwardX11Trusted` vale `yes` de forma predeterminada, como se ha descrito. Establezca la opción `ForwardX11Trusted` en `no` para recuperar el comportamiento original. Esto puede cambiar en el futuro según las mejoras del lado del cliente).

### `-y`

Envía la información de *log* mediante el módulo del sistema `syslog(3)`. De forma predeterminada, esta información se envía a `stderr`.

Además, `ssh` puede obtener datos de configuración de un archivo por usuario y de otro de todo el sistema. El formato del archivo y las opciones de configuración se describen en `ssh_config(5)`.

## AUTENTICACIÓN

El cliente SSH de OpenSSH admite la versión 2 del protocolo SSH.

Los métodos de autenticación disponibles son: basada en GSSAPI, basada en *host*, con clave pública, interactiva por teclado (*keyboard-interactive*) y con contraseña. Los métodos se prueban en ese orden, aunque se puede usar `PreferredAuthentications` para cambiarlo.

**Autenticación basada en *host*.** Se considera que el usuario puede iniciar sesión en uno de estos casos:

- La máquina desde la que se conecta figura en `/etc/hosts.equiv` o `/etc/ssh/shosts.equiv` en la máquina remota, el usuario no es `root` y el nombre de usuario es el mismo en ambos lados.
- Existen los archivos `~/.rhosts` o `~/.shosts` en el directorio personal del usuario en la máquina remota, y contienen una línea con el nombre de la máquina cliente y el nombre del usuario en esa máquina.

Además, el servidor debe poder verificar la clave de *host* del cliente (véase la descripción de `/etc/ssh/ssh_known_hosts` y `~/.ssh/known_hosts`, más abajo) para que se permita el inicio de sesión. Este método cierra las brechas de seguridad debidas a la suplantación (*spoofing*) de IP, de DNS y de enrutamiento. [Nota para el administrador: `/etc/hosts.equiv`, `~/.rhosts` y el protocolo rlogin/rsh en general son inseguros por naturaleza y deben deshabilitarse si se busca seguridad].

**Autenticación con clave pública.** Se basa en la criptografía de clave pública, con criptosistemas en los que se cifra y se descifra con claves distintas y no es viable deducir la clave de descifrado a partir de la de cifrado. La idea es que cada usuario crea un par de claves, pública y privada, para autenticarse. El servidor conoce la clave pública y solo el usuario conoce la privada. `ssh` implementa automáticamente este protocolo con uno de los algoritmos DSA, ECDSA, Ed25519 o RSA. La sección HISTORY de `ssl(8)` (en sistemas que no son OpenBSD, véase <http://www.openbsd.org/cgi-bin/man.cgi?query=ssl&sektion=8#HISTORY>) contiene una breve explicación de los algoritmos DSA y RSA.

El archivo `~/.ssh/authorized_keys` enumera las claves públicas con las que se permite iniciar sesión. Cuando el usuario inicia sesión, el programa `ssh` indica al servidor qué par de claves quiere usar. El cliente demuestra que tiene acceso a la clave privada, y el servidor comprueba que la clave pública correspondiente está autorizada para acceder a la cuenta.

El servidor puede informar al cliente de los errores que impidieron la autenticación con clave pública después de que se complete con otro método. Se pueden ver aumentando el `LogLevel` a `DEBUG` o superior (por ejemplo, con la opción `-v`).

El usuario crea su par de claves ejecutando `ssh-keygen(1)`. Este guarda los siguientes archivos en el directorio personal del usuario:

| Tipo | Clave privada | Clave pública |
| --- | --- | --- |
| DSA | `~/.ssh/id_dsa` | `~/.ssh/id_dsa.pub` |
| ECDSA | `~/.ssh/id_ecdsa` | `~/.ssh/id_ecdsa.pub` |
| ECDSA alojada en un autenticador | `~/.ssh/id_ecdsa_sk` | `~/.ssh/id_ecdsa_sk.pub` |
| Ed25519 | `~/.ssh/id_ed25519` | `~/.ssh/id_ed25519.pub` |
| Ed25519 alojada en un autenticador | `~/.ssh/id_ed25519_sk` | `~/.ssh/id_ed25519_sk.pub` |
| RSA | `~/.ssh/id_rsa` | `~/.ssh/id_rsa.pub` |

Después, el usuario debe copiar la clave pública en `~/.ssh/authorized_keys`, en su directorio personal de la máquina remota. El archivo `authorized_keys` equivale al archivo convencional `~/.rhosts` y tiene una clave por línea, aunque las líneas pueden ser muy largas. A partir de entonces, el usuario puede iniciar sesión sin dar la contraseña.

Existe una variante de la autenticación con clave pública: la autenticación con certificados. En lugar de un conjunto de claves públicas y privadas, se usan certificados firmados. Tiene la ventaja de que se puede usar una sola autoridad de certificación de confianza en lugar de muchas claves públicas y privadas. Consulte la sección CERTIFICATES de `ssh-keygen(1)` para más información.

La forma más cómoda de usar la autenticación con clave pública o con certificados puede ser un agente de autenticación. Consulte `ssh-agent(1)` y, opcionalmente, la directiva `AddKeysToAgent` en `ssh_config(5)` para más información.

**Autenticación interactiva por teclado.** El servidor envía un texto de «desafío» arbitrario y pide una respuesta, quizá varias veces. Ejemplos de este tipo de autenticación son BSD Authentication (véase `login.conf(5)`) y PAM (en algunos sistemas que no son OpenBSD).

**Autenticación con contraseña.** Por último, si fallan los demás métodos, `ssh` pide una contraseña al usuario. La contraseña se envía al *host* remoto para comprobarla. Como todas las comunicaciones están cifradas, no puede verla nadie que esté escuchando en la red.

`ssh` mantiene y comprueba automáticamente una base de datos con la identificación de todos los *hosts* con los que se ha usado. Las claves de *host* se guardan en `~/.ssh/known_hosts`, en el directorio personal del usuario. Además, se consulta automáticamente el archivo `/etc/ssh/ssh_known_hosts` en busca de *hosts* conocidos. Los *hosts* nuevos se añaden automáticamente al archivo del usuario. Si la identificación de un *host* cambia, `ssh` avisa de ello y deshabilita la autenticación con contraseña para evitar la suplantación del servidor o los ataques *man-in-the-middle*, que de otro modo podrían usarse para eludir el cifrado. La opción `StrictHostKeyChecking` permite controlar los inicios de sesión en máquinas cuya clave de *host* no se conoce o ha cambiado.

Cuando el servidor acepta la identidad del usuario, ejecuta el comando indicado en una sesión no interactiva. Si no se ha especificado ningún comando, inicia sesión en la máquina y ofrece al usuario una *shell* normal en una sesión interactiva. Toda la comunicación con el comando o la *shell* remotos se cifra automáticamente.

Si se solicita una sesión interactiva, `ssh` solo pide de forma predeterminada un pseudoterminal (*pty*) cuando el cliente tiene uno. Las opciones `-T` y `-t` permiten cambiar este comportamiento.

Si se ha asignado un pseudoterminal, el usuario puede usar los caracteres de escape que se indican más abajo.

Si no se ha asignado un pseudoterminal, la sesión es transparente y se puede usar para transferir datos binarios de forma fiable. En la mayoría de los sistemas, establecer el carácter de escape en `none` también hace que la sesión sea transparente, aunque se use un *tty*.

La sesión finaliza cuando termina el comando o la *shell* de la máquina remota y se han cerrado todas las conexiones X11 y TCP.

## CARACTERES DE ESCAPE

Cuando se ha solicitado un pseudoterminal, `ssh` ofrece varias funciones mediante un carácter de escape.

Se puede enviar una sola virgulilla escribiendo `~~`, o escribiendo la virgulilla seguida de un carácter distinto de los que se describen a continuación. El carácter de escape debe ir siempre después de un salto de línea para que se interprete como especial. Se puede cambiar en los archivos de configuración con la directiva `EscapeChar` o en la línea de comandos con la opción `-e`.

Los escapes admitidos (suponiendo el carácter predeterminado, `~`) son:

| Escape | Función |
| --- | --- |
| `~.` | Desconecta. |
| `~^Z` | Pasa `ssh` a segundo plano. |
| `~#` | Lista las conexiones reenviadas. |
| `~&` | Pasa `ssh` a segundo plano al cerrar la sesión, mientras espera a que terminen las conexiones reenviadas o las sesiones X11. |
| `~?` | Muestra una lista de los caracteres de escape. |
| `~B` | Envía un BREAK al sistema remoto (solo es útil si el otro extremo lo admite). |
| `~C` | Abre una línea de comandos (véase más abajo). |
| `~R` | Solicita la renovación de claves (*rekeying*) de la conexión (solo es útil si el otro extremo lo admite). |
| `~V` | Reduce el nivel de detalle (`LogLevel`) cuando los errores se escriben en `stderr`. |
| `~v` | Aumenta el nivel de detalle (`LogLevel`) cuando los errores se escriben en `stderr`. |

Actualmente, la línea de comandos de `~C` permite añadir reenvíos de puertos con las opciones `-L`, `-R` y `-D` (véase más arriba). También permite cancelar los existentes con `-KL[bind_address:]port` para los locales, `-KR[bind_address:]port` para los remotos y `-KD[bind_address:]port` para los dinámicos. `!command` permite al usuario ejecutar un comando local si la opción `PermitLocalCommand` está habilitada en `ssh_config(5)`. Se puede obtener ayuda básica con la opción `-h`.

## REENVÍO DE TCP

El reenvío de conexiones TCP arbitrarias por un canal seguro se puede especificar en la línea de comandos o en un archivo de configuración. Una posible aplicación es una conexión segura con un servidor de correo; otra es atravesar *firewalls*.

En el siguiente ejemplo se cifra la comunicación de un cliente de IRC, aunque el servidor de IRC al que se conecta no admita directamente la comunicación cifrada. Funciona así: el usuario se conecta al *host* remoto con `ssh` y especifica los puertos que se usarán para reenviar la conexión. Después puede iniciar el programa localmente, y `ssh` cifrará la conexión y la reenviará al servidor remoto.

El ejemplo crea un túnel para una sesión de IRC desde el cliente hasta un servidor de IRC en `server.example.com`, y se une al canal `#users` con el apodo `pinky` y el puerto estándar de IRC, 6667:

```bash
ssh -f -L 6667:localhost:6667 server.example.com sleep 10
irc -c '#users' pinky IRC/127.0.0.1
```

La opción `-f` pasa `ssh` a segundo plano, y el comando remoto `sleep 10` da un tiempo (10 segundos, en el ejemplo) para iniciar el programa que va a usar el túnel. Si no se establece ninguna conexión en ese tiempo, `ssh` termina.

## REENVÍO DE X11

Si la variable `ForwardX11` vale `yes` (o véase la descripción de las opciones `-X`, `-x` y `-Y`, más arriba) y el usuario usa X11 (la variable de entorno `DISPLAY` está definida), la conexión con la pantalla X11 se reenvía automáticamente al lado remoto. Los programas X11 iniciados desde la *shell* (o el comando) pasan por el canal cifrado, y la conexión con el servidor X real se hace desde la máquina local. El usuario no debe definir `DISPLAY` a mano. El reenvío de conexiones X11 se puede configurar en la línea de comandos o en los archivos de configuración.

El valor de `DISPLAY` que establece `ssh` apunta a la máquina servidor, pero con un número de pantalla mayor que cero. Es normal, y se debe a que `ssh` crea un servidor X «*proxy*» en la máquina servidor para reenviar las conexiones por el canal cifrado.

`ssh` también configura automáticamente los datos de Xauthority en la máquina servidor. Para ello genera una *cookie* de autorización aleatoria, la guarda en Xauthority en el servidor, comprueba que las conexiones reenviadas llevan esa *cookie* y la sustituye por la real al abrir la conexión. La *cookie* de autenticación real nunca se envía a la máquina servidor (y ninguna *cookie* se envía sin cifrar).

Si la variable `ForwardAgent` vale `yes` (o véase la descripción de las opciones `-A` y `-a`, más arriba) y el usuario usa un agente de autenticación, la conexión con el agente se reenvía automáticamente al lado remoto.

## VERIFICAR LAS CLAVES DE HOST

Al conectarse a un servidor por primera vez, se muestra al usuario una huella (*fingerprint*) de la clave pública del servidor, salvo que se haya deshabilitado la opción `StrictHostKeyChecking`. Las huellas se pueden obtener con `ssh-keygen(1)`:

```bash
ssh-keygen -l -f /etc/ssh/ssh_host_rsa_key
```

Si ya se conoce la huella, se puede comparar y aceptar o rechazar la clave. Si solo se dispone de huellas heredadas (MD5) del servidor, se puede usar la opción `-E` de `ssh-keygen(1)` para cambiar el algoritmo de la huella al antiguo y poder compararla.

Como es difícil comparar claves de *host* mirando solo cadenas de huellas, también se pueden comparar visualmente con *random art* (dibujos aleatorios). Si la opción `VisualHostKey` vale `yes`, se muestra un pequeño gráfico ASCII en cada inicio de sesión en un servidor, sea interactiva o no la sesión. Si el usuario se aprende el dibujo de un servidor conocido, le será fácil descubrir que la clave ha cambiado cuando vea uno completamente distinto. Sin embargo, estos dibujos no son inequívocos: uno parecido al recordado solo indica una buena probabilidad de que la clave sea la misma, no una prueba garantizada.

Para listar las huellas junto con su *random art* de todos los *hosts* conocidos, se puede usar:

```bash
ssh-keygen -lv -f ~/.ssh/known_hosts
```

Si no se conoce la huella, hay otro método de verificación: las huellas SSH verificadas por DNS. Se añade un registro de recursos (RR) adicional, SSHFP, a un archivo de zona, y el cliente que se conecta puede comparar la huella con la de la clave presentada.

En este ejemplo, un cliente se conecta al servidor `host.example.com`. Primero hay que añadir los registros SSHFP al archivo de zona de `host.example.com`:

```bash
ssh-keygen -r host.example.com.
```

Las líneas de la salida deben añadirse al archivo de zona. Para comprobar que la zona responde a las consultas de huellas:

```bash
dig -t SSHFP host.example.com
```

Por último, el cliente se conecta:

```text
$ ssh -o "VerifyHostKeyDNS ask" host.example.com
[...]
Matching host key fingerprint found in DNS.
Are you sure you want to continue connecting (yes/no)?
```

Consulte la opción `VerifyHostKeyDNS` en `ssh_config(5)` para más información.

## REDES PRIVADAS VIRTUALES BASADAS EN SSH

`ssh` permite crear túneles de red privada virtual (VPN) con el pseudodispositivo de red `tun(4)`, para unir dos redes de forma segura. La opción de configuración `PermitTunnel` de `sshd_config(5)` controla si el servidor lo admite y a qué nivel (tráfico de capa 2 o 3).

El siguiente ejemplo conecta la red cliente 10.0.50.0/24 con la red remota 10.0.99.0/24 mediante una conexión punto a punto de 10.1.1.1 a 10.1.1.2, siempre que lo permita el servidor SSH que se ejecuta en la puerta de enlace de la red remota, en 192.168.1.15.

En el cliente (como `root`):

```bash
ssh -f -w 0:1 192.168.1.15 true
ifconfig tun0 10.1.1.1 10.1.1.2 netmask 255.255.255.252
route add 10.0.99.0/24 10.1.1.2
```

En el servidor (como `root`):

```bash
ifconfig tun1 10.1.1.2 10.1.1.1 netmask 255.255.255.252
route add 10.0.50.0/24 10.1.1.1
```

El acceso de los clientes se puede ajustar con más detalle mediante el archivo `/root/.ssh/authorized_keys` (véase más abajo) y la opción de servidor `PermitRootLogin`. Las siguientes entradas permiten conexiones en el dispositivo `tun(4)` 1 del usuario `jane` y en el dispositivo *tun* 2 del usuario `john`, si `PermitRootLogin` vale `forced-commands-only`:

```text
tunnel="1",command="sh /etc/netstart tun1" ssh-rsa ... jane
tunnel="2",command="sh /etc/netstart tun2" ssh-rsa ... john
```

Como una configuración basada en SSH supone bastante sobrecarga, puede ser más adecuada para usos temporales, como VPN inalámbricas. Para VPN más permanentes son mejores herramientas como `ipsecctl(8)` e `isakmpd(8)`.

## ENTORNO

`ssh` normalmente establece las siguientes variables de entorno:

| Variable | Significado |
| --- | --- |
| `DISPLAY` | Indica la ubicación del servidor X11. `ssh` la establece automáticamente en un valor de la forma `hostname:n`, donde `hostname` es el *host* en el que se ejecuta la *shell* y `n` es un entero ≥ 1. `ssh` usa este valor especial para reenviar conexiones X11 por el canal seguro. Normalmente el usuario no debe definir `DISPLAY` de forma explícita, porque la conexión X11 sería insegura (y tendría que copiar a mano las *cookies* de autorización necesarias). |
| `HOME` | La ruta del directorio personal del usuario. |
| `LOGNAME` | Sinónimo de `USER`; se establece por compatibilidad con los sistemas que usan esta variable. |
| `MAIL` | La ruta del buzón de correo del usuario. |
| `PATH` | El `PATH` predeterminado, especificado al compilar `ssh`. |
| `SSH_ASKPASS` | Si `ssh` necesita una *passphrase* y se ejecutó desde un terminal, la lee de ese terminal. Si no tiene un terminal asociado, pero están definidas `DISPLAY` y `SSH_ASKPASS`, ejecuta el programa especificado en `SSH_ASKPASS` y abre una ventana X11 para leerla. Es especialmente útil al llamar a `ssh` desde un `.xsession` o un *script* relacionado. (En algunas máquinas puede ser necesario redirigir la entrada desde `/dev/null` para que funcione). |
| `SSH_ASKPASS_REQUIRE` | Permite controlar mejor el uso de un programa *askpass*. Con `never`, `ssh` nunca intenta usarlo. Con `prefer`, `ssh` prefiere usarlo en lugar del TTY para pedir contraseñas. Con `force`, se usa para toda entrada de *passphrases*, esté o no definida `DISPLAY`. |
| `SSH_AUTH_SOCK` | Identifica la ruta del *socket* de dominio Unix que se usa para comunicarse con el agente. |
| `SSH_CONNECTION` | Identifica los extremos cliente y servidor de la conexión. Contiene cuatro valores separados por espacios: dirección IP del cliente, puerto del cliente, dirección IP del servidor y puerto del servidor. |
| `SSH_ORIGINAL_COMMAND` | Contiene la línea de comandos original si se ejecuta un comando forzado. Sirve para extraer los argumentos originales. |
| `SSH_TTY` | El nombre del *tty* (la ruta del dispositivo) asociado a la *shell* o al comando actual. Si la sesión no tiene *tty*, esta variable no se define. |
| `SSH_TUNNEL` | `sshd(8)` puede definirla para que contenga los nombres de las interfaces asignadas si el cliente solicitó el reenvío de túneles. |
| `SSH_USER_AUTH` | `sshd(8)` puede definirla. Puede contener la ruta de un archivo que enumera los métodos de autenticación usados con éxito al establecer la sesión, incluidas las claves públicas que se usaron. |
| `TZ` | Indica la zona horaria actual si estaba definida cuando se inició el *daemon* (es decir, el *daemon* pasa el valor a las conexiones nuevas). |
| `USER` | El nombre del usuario que inicia sesión. |

Además, `ssh` lee `~/.ssh/environment` y añade al entorno las líneas con el formato `VARNAME=value`, si el archivo existe y se permite a los usuarios cambiar su entorno. Para más información, consulte la opción `PermitUserEnvironment` en `sshd_config(5)`.

## ARCHIVOS

### `~/.rhosts`

Este archivo se usa para la autenticación basada en *host* (véase más arriba). En algunas máquinas puede ser necesario que todos puedan leerlo si el directorio personal del usuario está en una partición NFS, porque `sshd(8)` lo lee como `root`. Además, debe pertenecer al usuario y nadie más debe tener permiso de escritura. Los permisos recomendados en la mayoría de las máquinas son de lectura y escritura para el usuario, y sin acceso para los demás.

### `~/.shosts`

Se usa exactamente igual que `.rhosts`, pero permite la autenticación basada en *host* sin permitir el inicio de sesión con rlogin/rsh.

### `~/.ssh/`

Este directorio es la ubicación predeterminada de toda la configuración y la información de autenticación específicas del usuario. Por lo general no es obligatorio mantener en secreto todo su contenido, pero los permisos recomendados son de lectura, escritura y ejecución para el usuario, y sin acceso para los demás.

### `~/.ssh/authorized_keys`

Enumera las claves públicas (DSA, ECDSA, Ed25519, RSA) que se pueden usar para iniciar sesión como este usuario. El formato de este archivo se describe en la página de manual `sshd(8)`. No es muy sensible, pero los permisos recomendados son de lectura y escritura para el usuario, y sin acceso para los demás.

### `~/.ssh/config`

Es el archivo de configuración por usuario. El formato y las opciones de configuración se describen en `ssh_config(5)`. Como se puede abusar de él, debe tener permisos estrictos: lectura y escritura para el usuario, y sin escritura para los demás. El grupo puede tener permiso de escritura siempre que solo contenga a ese usuario.

### `~/.ssh/environment`

Contiene definiciones adicionales de variables de entorno; véase «Entorno», más arriba.

### Claves privadas

- `~/.ssh/id_dsa`
- `~/.ssh/id_ecdsa`
- `~/.ssh/id_ecdsa_sk`
- `~/.ssh/id_ed25519`
- `~/.ssh/id_ed25519_sk`
- `~/.ssh/id_rsa`

Contienen la clave privada para la autenticación. Estos archivos contienen datos sensibles: el usuario debe poder leerlos, pero los demás no deben tener ningún acceso (lectura, escritura ni ejecución). `ssh` ignora un archivo de clave privada si otros pueden acceder a él. Al generar la clave se puede especificar una *passphrase*, que se usa para cifrar la parte sensible del archivo con AES-128.

### Claves públicas

- `~/.ssh/id_dsa.pub`
- `~/.ssh/id_ecdsa.pub`
- `~/.ssh/id_ecdsa_sk.pub`
- `~/.ssh/id_ed25519.pub`
- `~/.ssh/id_ed25519_sk.pub`
- `~/.ssh/id_rsa.pub`

Contienen la clave pública para la autenticación. Estos archivos no son sensibles, y cualquiera puede leerlos (aunque no es necesario).

### `~/.ssh/known_hosts`

Contiene una lista de claves de *host* de todos los *hosts* en los que el usuario ha iniciado sesión y que no están ya en la lista de todo el sistema. Consulte `sshd(8)` para más detalles sobre el formato de este archivo.

### `~/.ssh/rc`

`ssh` ejecuta los comandos de este archivo cuando el usuario inicia sesión, justo antes de que se inicie su *shell* (o el comando). Consulte la página de manual `sshd(8)` para más información.

### `/etc/hosts.equiv`

Este archivo es para la autenticación basada en *host* (véase más arriba). Solo `root` debe poder escribir en él.

### `/etc/ssh/shosts.equiv`

Se usa exactamente igual que `hosts.equiv`, pero permite la autenticación basada en *host* sin permitir el inicio de sesión con rlogin/rsh.

### `/etc/ssh/ssh_config`

Archivo de configuración de todo el sistema. El formato y las opciones de configuración se describen en `ssh_config(5)`.

### Claves de host

- `/etc/ssh/ssh_host_key`
- `/etc/ssh/ssh_host_dsa_key`
- `/etc/ssh/ssh_host_ecdsa_key`
- `/etc/ssh/ssh_host_ed25519_key`
- `/etc/ssh/ssh_host_rsa_key`

Estos archivos contienen la parte privada de las claves de *host* y se usan para la autenticación basada en *host*.

### `/etc/ssh/ssh_known_hosts`

Lista de claves de *host* conocidas de todo el sistema. El administrador del sistema debe preparar este archivo con las claves públicas de *host* de todas las máquinas de la organización. Todos deben poder leerlo. Consulte `sshd(8)` para más detalles sobre su formato.

### `/etc/ssh/sshrc`

`ssh` ejecuta los comandos de este archivo cuando el usuario inicia sesión, justo antes de que se inicie su *shell* (o el comando). Consulte la página de manual `sshd(8)` para más información.

## ESTADO DE SALIDA

`ssh` termina con el estado de salida del comando remoto, o con 255 si se produjo un error.

## VÉASE TAMBIÉN

[scp(1)](scp-1.md), `sftp(1)`, `ssh-add(1)`, `ssh-agent(1)`, `ssh-argv0(1)`, `ssh-keygen(1)`, `ssh-keyscan(1)`, `tun(4)`, `ssh_config(5)`, `ssh-keysign(8)`, `sshd(8)`

## ESTÁNDARES

- S. Lehtinen y C. Lonvick, *The Secure Shell (SSH) Protocol Assigned Numbers*, RFC 4250, enero de 2006.
- T. Ylonen y C. Lonvick, *The Secure Shell (SSH) Protocol Architecture*, RFC 4251, enero de 2006.
- T. Ylonen y C. Lonvick, *The Secure Shell (SSH) Authentication Protocol*, RFC 4252, enero de 2006.
- T. Ylonen y C. Lonvick, *The Secure Shell (SSH) Transport Layer Protocol*, RFC 4253, enero de 2006.
- T. Ylonen y C. Lonvick, *The Secure Shell (SSH) Connection Protocol*, RFC 4254, enero de 2006.
- J. Schlyter y W. Griffin, *Using DNS to Securely Publish Secure Shell (SSH) Key Fingerprints*, RFC 4255, enero de 2006.
- F. Cusack y M. Forssen, *Generic Message Exchange Authentication for the Secure Shell Protocol (SSH)*, RFC 4256, enero de 2006.
- J. Galbraith y P. Remaker, *The Secure Shell (SSH) Session Channel Break Extension*, RFC 4335, enero de 2006.
- M. Bellare, T. Kohno y C. Namprempre, *The Secure Shell (SSH) Transport Layer Encryption Modes*, RFC 4344, enero de 2006.
- B. Harris, *Improved Arcfour Modes for the Secure Shell (SSH) Transport Layer Protocol*, RFC 4345, enero de 2006.
- M. Friedl, N. Provos y W. Simpson, *Diffie-Hellman Group Exchange for the Secure Shell (SSH) Transport Layer Protocol*, RFC 4419, marzo de 2006.
- J. Galbraith y R. Thayer, *The Secure Shell (SSH) Public Key File Format*, RFC 4716, noviembre de 2006.
- D. Stebila y J. Green, *Elliptic Curve Algorithm Integration in the Secure Shell Transport Layer*, RFC 5656, diciembre de 2009.
- A. Perrig y D. Song, *Hash Visualization: a New Technique to improve Real-World Security*, 1999, International Workshop on Cryptographic Techniques and E-Commerce (CrypTEC '99).

## AUTORES

OpenSSH deriva de la versión original y libre `ssh` 1.2.12 de Tatu Ylonen. Aaron Campbell, Bob Beck, Markus Friedl, Niels Provos, Theo de Raadt y Dug Song corrigieron muchos errores, volvieron a añadir características más recientes y crearon OpenSSH. Markus Friedl aportó el soporte para las versiones 1.5 y 2.0 del protocolo SSH.

---

[← scp(1)](scp-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [su(1) →](su-1.md)
