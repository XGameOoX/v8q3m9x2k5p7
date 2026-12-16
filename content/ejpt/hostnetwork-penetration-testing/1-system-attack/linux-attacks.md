---
title: "Ataques en Linux"
aliases:
  - "Linux Attacks"
  - "eJPT - Ataques en Linux"
course: eJPT
module: "2. Host & Network Penetration Testing"
type: note
tags:
  - ine/ejpt/linux
  - tipo/note
lang: es
---

# 🐧 Ataques en Linux

[eJPT - PTSv2](../../README.md) / [2. Host & Network Penetration Testing](../README.md) / [Ataques a Sistemas/Hosts](../1-system-attack.md) / **Ataques en Linux**

## Vulnerabilidades en Linux

**[GNU/Linux](https://www.gnu.org/home.en.html)** es un sistema operativo libre y de código abierto (*open source*), resultante de la combinación del kernel de Linux y la colección de herramientas GNU desarrollada por Richard Stallman.

- El kernel de Linux es el núcleo del sistema operativo.
- Las distribuciones de Linux son variantes del mismo sistema operativo.
- Suele desplegarse habitualmente como sistema operativo para **servidores**.
  - Los servicios y protocolos de un servidor Linux pueden proporcionar un vector de acceso aprovechable por un atacante.

| Protocolo/Servicio | Puertos | Propósito |
| ------------------------------------------------------------ | -------------- | ------------------------------------------------------------ |
| [**Apache Web Server**](https://httpd.apache.org/) | TCP `80`/`443` | Servidor web multiplataforma de código abierto |
| [**SSH**](https://en.wikipedia.org/wiki/Secure_Shell) (Secure Shell) | TCP `22` | Protocolo criptográfico de acceso remoto para operar servicios de red de forma segura sobre una red no confiable. Sucesor seguro de `telnet` |
| [**FTP**](https://en.wikipedia.org/wiki/File_Transfer_Protocol) (File Transfer Protocol) | TCP `21` | Protocolo de comunicación empleado para compartir archivos entre un servidor y un cliente sobre TCP |
| [**SAMBA**](https://www.samba.org/samba/what_is_samba.html) | TCP `445` | Implementación de código abierto del protocolo `SMB`. Permite que equipos Unix se comuniquen con equipos Windows en una red |

## Explotación en Linux

### Apache - ShellShock

- [CVE-2014-6271](https://nvd.nist.gov/vuln/detail/CVE-2014-6271)

> [!info] CVE-2014-6271 (ShellShock)
> GNU Bash hasta la versión 4.3 procesa cadenas adicionales al final de las definiciones de funciones en los valores de variables de entorno, lo que permite a atacantes remotos ***ejecutar código arbitrario** mediante un entorno manipulado, como se demostró en vectores que involucran la función ForceCommand en **OpenSSH** sshd, los módulos `mod_cgi` y `mod_cgid` en **Apache HTTP Server**, scripts ejecutados por clientes DHCP no especificados y otras situaciones en las que la configuración del entorno cruza una frontera de privilegios desde la ejecución de Bash*, vulnerabilidad conocida como **ShellShock**.
>
> - Shell `Bash` desde la v.1.3.
> - `Bash` ejecuta por error los comandos añadidos tras una secuencia específica de caracteres.
> - Los servidores web Apache que ejecutan scripts CGI o `.sh` también son vulnerables.

> [!note] Nota
> [**Bash**](https://www.gnu.org/software/bash/) — Shell *\*Nix* que forma parte del proyecto GNU y es la shell por defecto en la mayoría de las distribuciones Linux.

> [!note] Nota
> **CGI** (**C**ommon **G**ateway **I**nterface) — Interfaz que permite a Apache ejecutar comandos arbitrarios en el sistema Linux y mostrar su salida en el servidor web.

#### Explotación de ShellShock

1. Localizar un script o vector de entrada (scripts CGI legítimos de Apache) para comunicarse con Bash.
2. Inyectar caracteres especiales en las cabeceras HTTP (p. ej., `User-Agent`).
3. Cuando se ejecuta el CGI, el servidor web lo lanza mediante Bash en un proceso nuevo.

La explotación puede realizarse de forma manual o automática.

![](assets/image-20230319151542081.png)

> [!example] Laboratorio
> Consulta el [Laboratorio de Bash - ShellShock aquí](linux-attacks/bash-shell.md)

### FTP

> [!note] Nota
> [**FTP**](https://en.wikipedia.org/wiki/File_Transfer_Protocol) (File Transfer Protocol) — Facilita el intercambio de archivos entre un servidor y clientes. Se utiliza para transferir archivos hacia y desde un servidor web (p. ej., mediante cPanel o credenciales FTP).

- Puerto: **`21`** (TCP) — por defecto.
- *Autenticación de usuario*: `username` y `password`.
  - Puede haber acceso ***anonymous*** configurado en FTP (sin necesidad de credenciales).

#### Explotación de FTP

1. Realizar ataques de **fuerza bruta** (*brute-force*) sobre las credenciales del servidor FTP.
2. Explotar vulnerabilidades inherentes al propio servicio FTP.

> [!example] Laboratorio
> Consulta el [Laboratorio de fuerza bruta en FTP aquí](linux-attacks/ftp-unix.md)

### SSH

> [!note] Nota
> [**SSH**](https://en.wikipedia.org/wiki/Secure_Shell) (**S**ecure **Sh**ell) — Protocolo criptográfico de administración remota, utilizado habitualmente para el acceso remoto a servidores.

- Puerto: **`22`** (TCP) — por defecto.
- Autenticación SSH:
  - *Autenticación de usuario*: `username` y `password`.
  - Basada en `Key` (claves): par de 2 claves (**pública** y **privada**), sin usuario ni contraseña.

#### Explotación de SSH

1. Realizar ataques de **fuerza bruta** (*brute-force*) sobre las credenciales de SSH.
2. Con credenciales legítimas de SSH, el atacante obtiene acceso a una shell completa con los privilegios de la cuenta de usuario utilizada.

> [!example] Laboratorio
> Consulta el [Laboratorio de fuerza bruta en SSH aquí](linux-attacks/ssh-unix.md)

### SAMBA

> [!note] Nota
> [**SAMBA**](https://www.samba.org/samba/what_is_samba.html) — Protocolo de compartición de archivos en red para compartir ficheros y periféricos en una LAN. Es la implementación en Linux de SMB.

- Puerto: **`445`** (TCP).
- No viene preinstalado por defecto y no es un servicio tan habitual en ejecución.
- *Autenticación de usuario*: `username` y `password`.

#### Explotación de SAMBA

1. Realizar ataques de **fuerza bruta** (*brute-force*) sobre las credenciales.
2. Utilizar `SMBMap` o `smbclient` para extraer información.

> [!example] Laboratorio
> Consulta el [Laboratorio de fuerza bruta en SAMBA aquí](linux-attacks/samba-unix.md)

## Escalada de Privilegios en Linux (Linux Privilege Escalation)

### Exploits del Kernel de Linux

> [!warning] Advertencia
> **Atacar el kernel puede provocar caídas del sistema, pérdida de datos, kernel panics, etc.**

Las vulnerabilidades del kernel de Linux pueden explotarse para ejecutar código arbitrario y obtener una shell con privilegios de sistema.

- La versión del kernel y la distribución son factores críticos.

El proceso de **escalada de privilegios en Linux** (*Linux Privilege Escalation*) consiste en:

1. Identificar vulnerabilidades del kernel (`Linux Exploit Suggester`).
2. Descargar, compilar y transferir los exploits del kernel al sistema objetivo.

> [!note] Nota
> [**Linux-Exploit-Suggester**](https://www.kali.org/tools/linux-exploit-suggester/) — Herramienta diseñada para ayudar a *detectar deficiencias de seguridad en un kernel de Linux o en una máquina basada en Linux*.
>
> - Evalúa la exposición del kernel frente a exploits conocidos públicamente.
> - Verifica el estado de las medidas de hardening (endurecimiento) de seguridad del kernel.

```bash
wget https://raw.githubusercontent.com/mzet-/linux-exploit-suggester/master/linux-exploit-suggester.sh -O linux-exploit-suggester.sh

chmod +x linux-exploit-suggester.sh

./linux-exploit-suggester.sh
```

- Resulta muy útil para obtener la versión del kernel y los posibles exploits junto con información detallada sobre sus CVEs.

![linux-exploit-suggester - Kali Linux](assets/image-20230319182814197.png)

### Cron Jobs Mal Configurados

> [!note] Nota
> **Cron** — Demonio/servicio basado en tiempo que actúa como planificador de aplicaciones, scripts y comandos. Ejecuta tareas no interactivas.

- *Las tareas programadas en `cron` se denominan* **cron jobs**.
  - P. ej.: copias de seguridad, actualizaciones del sistema operativo, parches, scripts, comandos, etc.
- El archivo de configuración/tabla cron por defecto es **`/etc/crontab`**.
- Los cron jobs pueden ejecutarse bajo cualquier usuario.

#### Escalada de privilegios mediante Cron Jobs

- El atacante buscará los cron jobs privilegiados pertenecientes a `root`.
- Localizar e identificar cron jobs programados por el usuario `root` o los archivos procesados por dichos cron jobs.

> [!example] Laboratorio
> Consulta el [Laboratorio de Cron Jobs aquí](linux-attacks/cron.md)

### Binarios SUID

> [!note] Nota
> [**SUID**](https://www.redhat.com/sysadmin/suid-sgid-sticky-bit) (**S**et owner **U**ser **ID**) — Tipo de permiso de acceso especial asignado a un archivo. Un archivo con bit SUID *siempre se ejecuta con los permisos de su propietario*, independientemente del usuario que invoque el comando.

- Permite a usuarios sin privilegios *ejecutar scripts o binarios* con permisos de `root`, limitado únicamente a la ejecución de ese binario específico.
- Por sí solo no constituye una escalada de privilegios, pero puede aprovecharse para obtener una sesión elevada.
  - P. ej., el binario **`sudo`**.

![](assets/image-20230323095158202.png)

- La explotación de binarios SUID para lograr privilege escalation depende de:
  - El **propietario** del archivo SUID (p. ej., buscar binarios SUID pertenecientes a `root`).
  - Los **permisos de acceso**: se requieren permisos de ejecución (`x`) para poder ejecutar el binario SUID.

> [!example] Laboratorio
> Consulta el [Laboratorio de SUID aquí](linux-attacks/suid.md)

## Volcado de Credenciales en Linux (Linux Credential Dumping)

Toda la información de las cuentas de Linux se almacena en el archivo **`passwd`**, ubicado en el directorio `/etc/`.

Linux ofrece soporte multiusuario, lo que puede incrementar el riesgo general de un servidor.

```bash
cat /etc/passwd
```

![cat /etc/passwd](assets/image-20230323101612008.png)

Las contraseñas no pueden leerse directamente porque están **cifradas (hasheadas)** y almacenadas en el archivo **`shadow`** dentro del directorio `/etc/`.

> [!tip] Nota clave
> Solo la cuenta `root` tiene acceso al archivo `shadow`.

```bash
sudo cat /etc/shadow
```

![](assets/image-20230323102120677.png)

### [Hashes de Contraseñas en Linux](https://www.baeldung.com/linux/shadow-passwords)

Las contraseñas hasheadas llevan un prefijo `$id` que indica el **algoritmo de hashing** empleado; por ejemplo:

| Valor | Algoritmo de Hashing |
| ----- | ------------------------------------------------------------ |
| $1 | MD5 (fácil de crackear) |
| $2 | Blowfish (fácil de crackear) |
| $5 | SHA-256 (difícil de crackear) |
| $6 | [SHA-512](https://www.baeldung.com/cs/md5-vs-sha-algorithms#1-security-1) (difícil de crackear) |
| $y | [yescrypt](https://www.baeldung.com/linux/shadow-passwords) |

> [!example] Laboratorio
> Consulta el [Laboratorio de volcado de hashes en Linux aquí](linux-attacks/creds-dump-unix.md)

------
