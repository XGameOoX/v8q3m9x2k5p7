---
title: "scp(1)"
description: "Copia segura de archivos de OpenSSH"
pagina: "scp(1)"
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
  - scp
---

# SCP(1) — scp

[← ps(1)](ps-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [ssh(1) →](ssh-1.md)

## NOMBRE

`scp` — Copia segura de archivos de OpenSSH

## SINOPSIS

```text
scp [-346ABCOpqRrsTv] [-c cipher] [-D sftp_server_path] [-F ssh_config] [-i identity_file]
    [-J destination] [-l limit] [-o ssh_option] [-P port] [-S program] [-X sftp_option]
    source ... target
```

## DESCRIPCIÓN

`scp` copia archivos entre *hosts* de una red.

`scp` usa el protocolo SFTP sobre una conexión `ssh(1)` para transferir los datos. Usa la misma autenticación y ofrece la misma seguridad que una sesión de inicio de sesión.

`scp` pide contraseñas o *passphrases* si son necesarias para la autenticación.

El origen (`source`) y el destino (`target`) se pueden especificar como una ruta local, como un *host* remoto con una ruta opcional de la forma `[user@]host:[path]`, o como un URI de la forma `scp://[user@]host[:port][/path]`. Los nombres de archivos locales se pueden hacer explícitos con rutas absolutas o relativas, para evitar que `scp` interprete como *hosts* los nombres de archivo que contienen `:`.

Al copiar entre dos *hosts* remotos con el formato URI, no se puede especificar un puerto en el destino si se usa la opción `-R`.

Las opciones son las siguientes:

### `-3`

Las copias entre dos *hosts* remotos se transfieren a través del *host* local. Sin esta opción, los datos se copian directamente entre los dos *hosts* remotos. Tenga en cuenta que, con el protocolo SCP heredado (opción `-O`), esta opción selecciona el modo por lotes para el segundo *host*, ya que `scp` no puede pedir contraseñas o *passphrases* para ambos. Este modo es el predeterminado.

### `-4`

Obliga a `scp` a usar solo direcciones IPv4.

### `-6`

Obliga a `scp` a usar solo direcciones IPv6.

### `-A`

Permite el reenvío de `ssh-agent(1)` al sistema remoto. De forma predeterminada no se reenvía un agente de autenticación.

### `-B`

Selecciona el modo por lotes (evita que se pidan contraseñas o *passphrases*).

### `-C`

Activa la compresión. Pasa la opción `-C` a `ssh(1)`.

### `-c cipher`

Selecciona el algoritmo de cifrado que se usará en la transferencia de datos. Esta opción se pasa directamente a `ssh(1)`.

### `-D sftp_server_path`

Se conecta directamente a un programa servidor SFTP local en lugar de a uno remoto mediante `ssh(1)`. Esta opción puede ser útil para depurar el cliente y el servidor.

### `-F ssh_config`

Especifica un archivo de configuración por usuario alternativo para `ssh`. Esta opción se pasa directamente a `ssh(1)`.

### `-i identity_file`

Selecciona el archivo del que se lee la identidad (clave privada) para la autenticación con clave pública. Esta opción se pasa directamente a `ssh(1)`.

### `-J destination`

Se conecta al *host* de destino estableciendo primero una conexión `scp` con el *jump host* (*host* de salto) descrito por `destination` y, desde allí, un reenvío TCP hacia el destino final. Se pueden especificar varios saltos separados por comas. Es un atajo para especificar la directiva de configuración `ProxyJump`. Esta opción se pasa directamente a `ssh(1)`.

### `-l limit`

Limita el ancho de banda usado, especificado en Kbit/s.

### `-O`

Usa el protocolo SCP heredado para transferir archivos, en lugar del protocolo SFTP. Forzar el uso de SCP puede ser necesario con servidores que no implementan SFTP, por compatibilidad con determinados patrones de comodines en nombres de archivo, y para expandir rutas con el prefijo `~` en servidores SFTP antiguos.

### `-o ssh_option`

Sirve para pasar opciones a `ssh` con el formato de `ssh_config(5)`. Es útil para especificar opciones que no tienen un parámetro propio en la línea de comandos de `scp`. Para conocer todos los detalles de las opciones siguientes y sus valores posibles, consulte `ssh_config(5)`.

`AddressFamily`, `BatchMode`, `BindAddress`, `BindInterface`, `CanonicalDomains`, `CanonicalizeFallbackLocal`, `CanonicalizeHostname`, `CanonicalizeMaxDots`, `CanonicalizePermittedCNAMEs`, `CASignatureAlgorithms`, `CertificateFile`, `CheckHostIP`, `Ciphers`, `Compression`, `ConnectionAttempts`, `ConnectTimeout`, `ControlMaster`, `ControlPath`, `ControlPersist`, `GlobalKnownHostsFile`, `GSSAPIAuthentication`, `GSSAPIDelegateCredentials`, `HashKnownHosts`, `Host`, `HostbasedAcceptedAlgorithms`, `HostbasedAuthentication`, `HostKeyAlgorithms`, `HostKeyAlias`, `Hostname`, `IdentitiesOnly`, `IdentityAgent`, `IdentityFile`, `IPQoS`, `KbdInteractiveAuthentication`, `KbdInteractiveDevices`, `KexAlgorithms`, `KnownHostsCommand`, `LogLevel`, `MACs`, `NoHostAuthenticationForLocalhost`, `NumberOfPasswordPrompts`, `PasswordAuthentication`, `PKCS11Provider`, `Port`, `PreferredAuthentications`, `ProxyCommand`, `ProxyJump`, `PubkeyAcceptedAlgorithms`, `PubkeyAuthentication`, `RekeyLimit`, `RequiredRSASize`, `SendEnv`, `ServerAliveInterval`, `ServerAliveCountMax`, `SetEnv`, `StrictHostKeyChecking`, `TCPKeepAlive`, `UpdateHostKeys`, `User`, `UserKnownHostsFile`, `VerifyHostKeyDNS`

### `-P port`

Especifica el puerto al que conectarse en el *host* remoto. Tenga en cuenta que esta opción se escribe con «P» mayúscula, porque `-p` ya está reservada para conservar las fechas y los bits de modo del archivo.

### `-p`

Conserva las fechas de modificación y de acceso y los bits de modo del archivo de origen.

### `-q`

Modo silencioso: desactiva el indicador de progreso y los mensajes de aviso y diagnóstico de `ssh(1)`.

### `-R`

Las copias entre dos *hosts* remotos se realizan conectándose al *host* de origen y ejecutando `scp` allí. Esto requiere que el `scp` que se ejecuta en el *host* de origen pueda autenticarse en el *host* de destino sin necesidad de contraseña.

### `-r`

Copia directorios completos de forma recursiva. Tenga en cuenta que `scp` sigue los enlaces simbólicos que encuentra al recorrer el árbol.

### `-S program`

Nombre del programa que se usará para la conexión cifrada. El programa debe entender las opciones de `ssh(1)`.

### `-T`

Desactiva la comprobación estricta de nombres de archivo. De forma predeterminada, al copiar archivos de un *host* remoto a un directorio local, `scp` comprueba que los nombres recibidos coincidan con los solicitados en la línea de comandos, para evitar que el extremo remoto envíe archivos inesperados o no deseados. Como los distintos sistemas operativos y *shells* interpretan de forma diferente los comodines, estas comprobaciones pueden hacer que se rechacen archivos deseados. Esta opción las desactiva, a cambio de confiar plenamente en que el servidor no enviará nombres de archivo inesperados.

### `-v`

Modo detallado. Hace que `scp` y `ssh(1)` muestren mensajes de depuración sobre su progreso. Es útil para depurar problemas de conexión, autenticación y configuración.

### `-X sftp_option`

Especifica una opción que controla aspectos del comportamiento del protocolo SFTP. Las opciones válidas son:

- `nrequests=value`: controla cuántas solicitudes SFTP de lectura o escritura puede haber en curso simultáneamente durante una descarga o una subida. De forma predeterminada puede haber 64 solicitudes activas a la vez.
- `buffer=value`: controla el tamaño máximo del *buffer* de una sola operación de lectura o escritura SFTP durante una descarga o una subida. De forma predeterminada se usa un *buffer* de 32KB.

## ESTADO DE SALIDA

La utilidad `scp` termina con 0 si todo va bien y con un valor >0 si se produce un error.

## VÉASE TAMBIÉN

`sftp(1)`, [ssh(1)](ssh-1.md), `ssh-add(1)`, `ssh-agent(1)`, `ssh-keygen(1)`, `ssh_config(5)`, `sftp-server(8)`, `sshd(8)`

## HISTORIA

`scp` se basa en el programa `rcp` del código fuente de BSD de la Universidad de California (*Regents of the University of California*).

Desde OpenSSH 9.0, `scp` usa de forma predeterminada el protocolo SFTP para las transferencias.

## AUTORES

Timo Rinne <tri@iki.fi>, Tatu Ylonen <ylo@cs.hut.fi>

## ADVERTENCIAS

El protocolo SCP heredado (seleccionado con la opción `-O`) necesita ejecutar la *shell* del usuario remoto para buscar coincidencias con patrones `glob(3)`. Esto obliga a entrecomillar con cuidado los caracteres que tienen un significado especial para la *shell* remota, como las comillas.

---

[← ps(1)](ps-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [ssh(1) →](ssh-1.md)
