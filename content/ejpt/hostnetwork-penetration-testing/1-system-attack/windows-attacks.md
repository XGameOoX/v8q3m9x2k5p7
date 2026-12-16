---
title: "Ataques a Windows"
aliases:
  - "Windows Attacks"
  - "eJPT - Ataques a Windows"
course: eJPT
module: "2. Host & Network Penetration Testing"
type: note
tags:
  - ine/ejpt/windows
  - tipo/note
lang: es
---

# 🪟 Ataques a Windows

[eJPT - PTSv2](../../README.md) / [2. Host & Network Penetration Testing](../README.md) / [Ataques a Sistemas/Hosts](../1-system-attack.md) / **Ataques a Windows**

## Vulnerabilidades en Windows

[Windows O.S.](https://www.microsoft.com/en-us/windows) es un objetivo principal para los atacantes debido a su superficie de exposición y a su popularidad.

La mayoría de los **exploits** para vulnerabilidades de Windows están disponibles públicamente, lo que facilita su uso.

- La superficie de ataque está fragmentada según la versión del sistema operativo Windows.
- Cuanto más antigua es la versión del sistema operativo, más vulnerable resulta frente a ataques.
- Todos los sistemas operativos Windows comparten similitudes derivadas de su modelo de desarrollo:
  - Lenguaje de programación `C`: propenso a *buffer overflows*, ejecución de código arbitrario (*arbitrary code execution*), etc.
  - No se aplican prácticas de seguridad por defecto; la empresa debe gestionarlas de forma sistemática.
  - La publicación de parches por parte de Microsoft no es inmediata, o ciertas versiones ya están fuera de soporte y sin actualizaciones.
- Por citar algunos ejemplos, Windows `XP`, `7`, `Server 2008` y Server 2012 siguen utilizándose en muchas organizaciones y son ***ampliamente vulnerables***, lo que deja los sistemas expuestos a nuevos vectores de ataque.
  - Vulnerabilidades multiplataforma, p. ej., inyecciones SQL (*SQL injections*) o *cross-site scripting* (en servidores web IIS).
- Ataques físicos, p. ej., unidades USB maliciosas, robo de equipos, etc.

### Tipos de vulnerabilidades

|         Vulnerabilidad          | Descripción                                                  |
| :-------------------------------: | :----------------------------------------------------------- |
|   **`Information Disclosure`**    | Permite a un atacante acceder a datos confidenciales.        |
|      **`Buffer Overflows`**       | Error de programación que permite a un atacante escribir datos en un *buffer* y desbordar el espacio asignado, escribiendo datos maliciosos en direcciones de memoria adyacentes. |
| **`Remote Code Execution (RCE)`** | Permite a un atacante ejecutar código de forma remota en el objetivo. |
|    **`Privilege Escalation`**     | Permite a un atacante elevar sus privilegios tras el compromiso inicial. |
|   **`Denial of Service (DoS)`**   | Permite a un atacante inundar un objetivo consumiendo sus recursos (CPU, RAM, red, etc.), interrumpiendo el funcionamiento normal del sistema y provocando la denegación de servicio para otros usuarios. |

## Explotación en Windows

Windows cuenta con diversos servicios y protocolos nativos estándar, habilitados o no en un host. Cuando están activos, proporcionan al atacante un **vector de acceso**.

| Protocolo/Servicio                                           | Puertos                                 | Propósito                                                    |
| ------------------------------------------------------------ | --------------------------------------- | ------------------------------------------------------------ |
| [Microsoft **IIS**](https://www.iis.net/) (**I**nternet **I**nformation **S**ervices) | TCP `80`/`443`                          | Servidor web de Microsoft para Windows; aloja aplicaciones web. |
| [**WebDAV**](https://learn.microsoft.com/en-us/windows/win32/webdav/webdav-portal) (**W**eb **D**istributed **A**uthoring & **V**ersioning) | TCP `80`/`443`                          | Extensión HTTP que permite a los clientes copiar, mover, eliminar y actualizar archivos en un servidor web. Permite que un servidor web actúe como *file server*. |
| [**SMB**](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview)/CIFS (**S**erver **M**essage **B**lock) | TCP `445` / sobre NetBIOS `137-139`     | Protocolo de compartición de archivos y periféricos en red entre equipos de una red local (LAN). |
| [**RDP**](https://learn.microsoft.com/en-us/troubleshoot/windows-server/remote/understanding-remote-desktop-protocol) (**R**emote **D**esktop **P**rotocol) | TCP `3389`                              | Protocolo de acceso remoto gráfico (GUI) empleado para autenticarse e interactuar de forma remota con Windows *(deshabilitado por defecto)*. |
| [**WinRM**](https://learn.microsoft.com/en-us/windows/win32/winrm/portal) (**W**indows **R**emote **M**anagement **P**rotocol) | TCP `5986`/`443`                        | Protocolo empleado para facilitar el acceso remoto a sistemas Windows y ejecutar comandos de forma remota. |

### IIS WebDAV

> [!note] Nota
> [Microsoft **IIS**](https://www.iis.net/) (**I**nternet **I**nformation **S**ervices) — Servidor web extensible propietario de Microsoft desarrollado para su uso en Windows.

- Puertos: **`80`** (sin certificado), **`443`** (con certificado SSL).
- Aloja sitios y aplicaciones web.
- Incluye una interfaz gráfica (GUI) de administración para gestionar IIS.
- Páginas web estáticas y dinámicas desarrolladas en `ASP.NET` y `PHP`.
- Extensiones de archivo soportadas: `.asp`, `.aspx`, `.config`, `.php`.

> [!note] Nota
> [**WebDAV**](https://learn.microsoft.com/en-us/windows/win32/webdav/webdav-portal) (**W**eb **D**istributed **A**uthoring & **V**ersioning) — Conjunto de extensiones del protocolo HTTP utilizadas para gestionar archivos en servidores web remotos.

- Servidor web funcionando como `File server`.
- Se ejecuta sobre Apache o IIS — puertos `80`/`443`.
- Se requieren credenciales (`username` y `password`) para conectarse al servidor WebDAV.

#### Explotación de WebDAV

1. Comprobar *si WebDAV está configurado* para ejecutarse en el servidor web IIS.
2. Realizar un **ataque de fuerza bruta** (*brute-force attack*) contra el servidor WebDAV para *identificar credenciales legítimas*.
3. Usar las credenciales obtenidas para *autenticarse en WebDAV* y subir código malicioso, como un **payload** `.asp`, con el fin de ejecutar comandos arbitrarios u obtener una **reverse shell** en el objetivo.

#### Herramientas

> [!note] Herramienta
> [**`davtest`**](https://www.kali.org/tools/davtest) — Herramienta de escaneo utilizada para *analizar, autenticarse y explotar un servidor WebDAV subiendo archivos ejecutables de prueba que permiten ejecutar comandos en el objetivo*. Viene preinstalada en Kali Linux y Parrot OS.

```bash
davtest -url <URL>
```

![davtest](assets/image-20230310123401296.png)

> [!note] Herramienta
> [**`cadaver`**](https://www.kali.org/tools/cadaver/) — Cliente WebDAV que soporta *subida y descarga de archivos, visualización en pantalla, edición directa, operaciones de espacio de nombres (mover/copiar), creación y eliminación de colecciones, manipulación de propiedades y bloqueo de recursos*. Viene preinstalado en Kali Linux y Parrot OS.

```bash
cadaver [OPTIONS] <URL>
```

![cadaver](assets/image-20230310124041568.png)

> [!note] Herramienta
> [**`msfvenom`**](https://www.kali.org/tools/metasploit-framework/#msfvenom) — Generador y codificador (*encoder*) independiente de *payloads* de Metasploit.

```bash
msfvenom -p <PAYLOAD> LHOST=<LOCAL_HOST_IP> LPORT=<PORT> -f <file_type> > shell.asp
```

![msfvenom](assets/image-20230310154748079.png)

> [!example] Laboratorios
> 🔬 Consulta algunos laboratorios prácticos en la [sección IIS - WebDAV](windows-attacks/iis-webdav.md).

### SMB

> [!note] Nota
> [**SMB**](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview) (**S**erver **M**essage **B**lock) — Protocolo de compartición de archivos en red utilizado para compartir ficheros y periféricos en Windows.

- Puertos: **`445`** (TCP), **`139`** (NetBIOS).
- Dos niveles de autenticación para acceder a un recurso compartido (*share*):
  - *Autenticación de usuario* (*User Authentication*): `username` y `password`.
  - *Autenticación de recurso compartido* (*Share Authentication*): `password`.
  - Ambos emplean un sistema de autenticación *challenge-response* (desafío-respuesta).

> [!note] Nota
> **SAMBA** es la implementación de código abierto de SMB para *Linux*.

- Permite que sistemas Windows accedan a recursos compartidos de Linux.

#### Autenticación SMB

1. El cliente envía una solicitud de autenticación al servidor.
2. El servidor solicita al cliente que cifre una cadena utilizando el hash del usuario.
3. El cliente envía la cadena cifrada al servidor.
4. El servidor comprueba que el valor esperado para ese usuario coincida con el enviado por el cliente y concede el acceso; si no coincide, el acceso es denegado.

#### PsExec

> [!note] Herramienta
> [**`psexec`**](https://learn.microsoft.com/en-us/sysinternals/downloads/psexec) — Utilidad ligera que sustituye a telnet y permite ejecutar procesos en sistemas remotos, con interactividad completa para aplicaciones de consola, utilizando las credenciales de cualquier usuario.

- La autenticación de PsExec se realiza a través de SMB.
- Permite ejecutar comandos arbitrarios u obtener un símbolo del sistema remoto.
- Los comandos se envían mediante **`CMD`** (sin una GUI como en `RDP`).
- Se requieren una cuenta de usuario legítima y sus contraseñas o hashes para obtener acceso al objetivo Windows.

#### Explotación con PsExec

1. Aplicar distintas técnicas, p. ej., un ataque de **fuerza bruta sobre el inicio de sesión SMB**.
2. Limitar el ataque a cuentas de usuario habituales en Windows, p. ej., **Administrator**.
3. Utilizar las credenciales obtenidas para autenticarse mediante **`PsExec`** y ejecutar comandos del sistema u obtener una *reverse shell*.

> [!example] Laboratorios
> 🔬 Consulta algunos laboratorios prácticos en la [sección SMB - PsExec](windows-attacks/smb-psexec.md).

### RDP

> [!note] Nota
> [**RDP**](https://learn.microsoft.com/en-us/troubleshoot/windows-server/remote/understanding-remote-desktop-protocol) (**R**emote **D**esktop **P**rotocol) — Protocolo propietario de Microsoft para acceso remoto con interfaz gráfica (GUI), utilizado para conectarse de forma remota a Windows.

- Puertos: **`3389`** (TCP) o cualquier otro puerto configurado.
- *Autenticación de usuario*: `username` y `password`.
- Se utiliza un cliente RDP para conectarse al objetivo.

> [!example] Laboratorios
> 🔬 Consulta algunos laboratorios prácticos en la [sección RDP](windows-attacks/rdp.md).

### WinRM

> [!note] Nota
> [**WinRM**](https://learn.microsoft.com/en-us/windows/win32/winrm/portal) (**W**indows **R**emote **M**anagement **P**rotocol) — Protocolo utilizado para facilitar el acceso remoto a sistemas Windows sobre HTTP(S).

- Puertos: `5986` - `5986 (HTTPS)` (TCP).
- No viene configurado por defecto.
- Utilizado por los administradores de sistemas para:
  - Acceder, interactuar y ejecutar comandos de forma remota en hosts Windows dentro de una LAN.
  - Administrar y configurar sistemas Windows de manera remota.
- Emplea distintos mecanismos de autenticación para el control de acceso y la seguridad.

#### Explotación de WinRM

> [!note] Herramienta
> [**`crackmapexec`**](https://www.kali.org/tools/crackmapexec/) — Script en Python considerado *una navaja suiza para el pentesting de entornos Windows y Active Directory. Permite desde enumerar usuarios con sesión iniciada y rastrear recursos compartidos SMB hasta ejecutar ataques estilo psexec, autoinyectar Mimikatz/Shellcode/DLL en memoria mediante PowerShell, volcar el archivo NTDS.dit y mucho más.*
>
> Puede utilizarse para realizar fuerza bruta contra WinRM y encontrar credenciales legítimas.

```bash
crackmapexec [OPTIONS]
```

![crackmapexec](assets/image-20230314233210971.png)

> [!note] Herramienta
> [**`evil-winrm`**](https://www.kali.org/tools/evil-winrm/) — Script en Ruby utilizado para obtener una sesión de shell de comandos en el sistema objetivo.

```bash
evil-winrm -i <IP> -u <USER> -p <PASSWORD>
```

![evil-winrm](assets/image-20230314233819794.png)

> [!example] Laboratorios
> 🔬 Ve a los laboratorios prácticos en la [sección WinRM](windows-attacks/winrm.md).

## Escalada de Privilegios en Windows (Windows Privilege Escalation)

> [!note] Nota
> **Privilege Escalation** (*privesc*) es el proceso de aprovechar vulnerabilidades para escalar o elevar los privilegios de un usuario estándar a un usuario con acceso administrativo o de máximo nivel.

- Constituye una fase fundamental del proceso de *penetration testing*, especialmente tras lograr el acceso inicial (*initial foothold*).
- Cuanto más efectiva sea la escalada de privilegios, mejores resultados ofrecerá el *pentest*.

### Exploits del Kernel de Windows

> [!warning] Advertencia
> ❗ **Atacar la memoria del espacio de kernel y sus componentes puede provocar caídas del sistema, pérdida de datos, etc.** ❗

> [!note] Nota
> El [kernel](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/windows-kernel-mode-kernel-library) de un sistema operativo es el programa informático que implementa la funcionalidad central del sistema operativo y tiene control sobre todos los recursos del sistema y del hardware.

El kernel facilita la comunicación entre las capas de hardware y software.

[Windows NT](https://en.wikipedia.org/wiki/Windows_NT) es el kernel de Microsoft Windows y consta de dos modos de operación:

- **User Mode**: programas de usuario final con acceso limitado a los recursos del sistema.
- **Kernel Mode**: acceso ilimitado a los recursos y funcionalidades del sistema.

Un atacante puede conseguir la ejecución de *shellcode* con los privilegios más altos aprovechando vulnerabilidades en el kernel de Windows.

El proceso de **Windows Kernel Exploitation** variará en función del sistema atacado y consta de las siguientes fases:

1. Identificar vulnerabilidades del kernel (mediante scripts automatizados).
2. Descargar, compilar y transferir *kernel exploits* al sistema objetivo según la versión de Windows detectada.

> [!note] Herramienta
> [**Windows-Exploit-Suggester**](https://github.com/AonCyberLabs/Windows-Exploit-Suggester) — Herramienta en Python que *compara el nivel de parches de un objetivo frente a la base de datos de vulnerabilidades de Microsoft para detectar posibles parches faltantes. Notifica al usuario si existen exploits públicos y módulos de Metasploit disponibles para los boletines ausentes.*

```bash
./windows-exploit-suggester.py --database YYYY-MM-DD-mssb.xlsx --systeminfo win7sp1-systeminfo.txt
```

![Windows-Exploit-Suggester](assets/image-20230315152344156.png)

> [!note] Recurso
> [**windows-kernel-exploits**](https://github.com/SecWiki/windows-kernel-exploits) — Colección en GitHub de *exploits* del kernel de Windows ordenados por CVE.

![windows-kernel-exploits](assets/image-20230315153006697.png)

> [!example] Laboratorio
> 🔬 Consulta el laboratorio de Windows 2008 R2 en la [sección Win Kernel](windows-attacks/winkernel.md).

### UAC Bypass

> [!note] Nota
> [**UAC**](https://learn.microsoft.com/en-us/windows/security/identity-protection/user-account-control/user-account-control-overview) (**U**ser **A**ccount **C**ontrol) — Característica de seguridad de Windows diseñada para impedir cambios no autorizados en el sistema operativo. Salvo en los casos en que un administrador concede explícitamente acceso de nivel administrativo al sistema, *UAC garantiza que los programas y procesos operen siempre en el contexto de seguridad de una **cuenta sin privilegios de administrador***.

- Requiere la aprobación de un usuario que forme parte del grupo de administradores.
- Presente en versiones modernas de Windows desde Windows Vista.
- Aparece un **cuadro de consentimiento** (*consent prompt*) si el usuario ya es administrador local y abre una aplicación con `Run as administrator`:

![Cuadro de consentimiento de UAC](assets/image-20230317095407808.png)

- En cambio, a una cuenta estándar se le mostrará un **aviso de credenciales** (*credential prompt*) para introducir las credenciales de un administrador.
- Dependiendo del tipo de acceso al sistema Windows, **los atacantes pueden realizar un bypass de UAC** para ejecutar programas maliciosos.
  - Es necesaria una cuenta de usuario perteneciente al **grupo de administradores locales** (*local administrators group*).

UAC maneja *niveles de integridad* (*integrity levels*) que van desde Low hasta High.

- Las herramientas de *bypass* dependen de la versión de Windows y del nivel de integridad de UAC.

![Configuración predeterminada de UAC](assets/image-20230317101916225.png)

> [!note] Herramienta
> [**UACMe**](https://github.com/hfiref0x/UACME) — Herramienta de escalada de privilegios utilizada para evadir UAC en Windows. *Derrota el Control de cuentas de usuario de Windows abusando de la funcionalidad integrada **Windows AutoElevate**.*
>
> - El repositorio incluye gran cantidad de técnicas y *exploits* para realizar *bypass* de UAC.

```bash
akagi32.exe [Key] [Param]
```

![Repositorio de UACMe en GitHub](assets/image-20230317102225486.png)

> [!example] Laboratorios
> 🔬 Ve a los laboratorios prácticos en la [sección UAC Bypass](windows-attacks/uacme.md).

### Suplantación de Tokens de Acceso (Access Token Impersonation)

> [!note] Nota
> [**Access Tokens**](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens) — Objetos que describen el contexto de seguridad de un proceso o de un hilo (*thread*). Un token incluye la identidad y los privilegios de la cuenta de usuario asociada al proceso.

- Son creados y gestionados por **LSASS** (**L**ocal **S**ecurity **A**uthority **S**ubsystem **S**ervice).
- Los genera el proceso `winlogon.exe` cada vez que un usuario inicia sesión correctamente.
- Todo proceso ejecutado por ese usuario hereda una copia de este **access token** (que se adjunta al proceso `userinit.exe`).

Los **niveles de seguridad** (*security levels*) determinan los privilegios asignados al token:

- `Impersonate-level`: inicio de sesión no interactivo en Windows (servicios, inicios de sesión de dominio).
  - *Puede utilizarse para suplantar un token **en el sistema local***.
- `Delegate-level`: inicio de sesión interactivo en Windows (inicio de sesión tradicional, RDP).
  - *Puede utilizarse para suplantar un token **en cualquier sistema*** ❗

Los **privilegios de Windows** (*Windows Privileges*) determinan qué acciones puede o no realizar el usuario.

Para llevar a cabo con éxito un **ataque de suplantación** (*impersonation attack*), se requieren los siguientes privilegios:

- `SeAssignPrimaryToken`: permite a un usuario suplantar tokens.
- `SeCreateToken`: permite a un usuario crear un token arbitrario con privilegios administrativos.
- `SeImpersonatePrivilege`: permite a un usuario suplantar un token creando un proceso bajo el contexto de seguridad de otro usuario (con privilegios).

> [!note] Módulo de Metasploit
> **`incognito`** (módulo de Meterpreter) — Permite listar los tokens disponibles y suplantar tokens de usuario tras la explotación.

> [!example] Laboratorios
> 🔬 Ve a los laboratorios prácticos en la [sección Access Token](windows-attacks/accesstoken.md).
>
> 🔗 [Abusing Tokens - HackTricks](https://book.hacktricks.xyz/windows-hardening/windows-local-privilege-escalation/privilege-escalation-abusing-tokens)

## Sistema de Archivos - Alternate Data Streams

> [!note] Nota
> [**ADS**](https://www.malwarebytes.com/blog/news/2015/07/introduction-to-alternate-data-streams) (**A**lternate **D**ata **S**treams) son un *atributo de archivo exclusivo del sistema de archivos `NTFS`* que permite a los archivos contener más de un flujo de datos (*stream*). Se diseñaron originalmente para ofrecer compatibilidad con archivos del sistema de archivos de macOS y existen desde la introducción de Windows NTFS.

- Todo archivo creado posee 2 flujos distintos:
  - **data stream**: contiene los datos propios del archivo.
  - **resource stream**: contiene los `metadatos` del archivo (datos sobre los datos).
- Con ADS, *es posible ocultar código malicioso dentro de archivos legítimos para evadir la detección* de antivirus básicos basados en firmas:
  - El *payload* se almacena en los metadatos del archivo.

> [!example] Laboratorio
> 🔬 Ve a la [sección de demostración de ADS](windows-attacks/alternateds.md).

## Volcado de Credenciales en Windows (Windows Credential Dumping)

> [!note] Nota
> [**SAM**](https://www.windows-active-directory.com/windows-security-account-manager.html) (**S**ecurity **A**ccounts **M**anager) es un archivo de base de datos almacenado en `C:\Windows\System32\config`. Se utiliza para *autenticar usuarios locales y remotos y emplea medidas criptográficas para evitar que usuarios no autenticados accedan al sistema*. En un Domain Controller, almacena los hashes de contraseñas en `HKEY_LOCAL_MACHINE\SAM`.

- Todas las contraseñas hasheadas de las cuentas de usuario se almacenan en la base de datos SAM.
- El archivo de la base de datos SAM no puede copiarse mientras el sistema operativo está en ejecución.
- La base de datos SAM está cifrada con una `SysKey`.

> [!note] Nota
> ***Hashing*** — Proceso de transformar cualquier dato en otro valor mediante una **función hash** (*hash function*) que genera el nuevo valor según un algoritmo.

- El resultado se denomina **hash** o **valor hash**.

Almacenar contraseñas localmente supone un riesgo de seguridad importante, especialmente si se guardan sin cifrar y en texto plano (*clear-text*).

- **`LM`** y **`NTLM`** son dos tipos de hashes utilizados hasta Windows Server 2003.
- A partir de Windows Vista en adelante solo se utiliza **`NTLM`**.

> [!note] Nota
> [**LSA**](https://learn.microsoft.com/en-us/windows/win32/secauthn/lsa-authentication) (**L**ocal **S**ecurity **A**uthority) — Componente central del subsistema de seguridad de Windows encargado de aplicar las políticas de seguridad del sistema, p. ej., autenticación, verificación de credenciales, etc.

El kernel de Windows NT mantiene bloqueado el archivo de la base de datos SAM.

- Un atacante utiliza técnicas de ataque *in-memory* y herramientas de volcado de hashes (*hash dumping*) para interactuar con el proceso LSASS.

> [!warning] Advertencia
> ❗ *Se requieren privilegios elevados para interactuar con el proceso LSASS.*

### Hashes de Contraseñas

> [!note] Nota
> **`LM`** — Algoritmo de hashing predeterminado implementado en Windows antes de NT 4.0.

- Protocolo obsoleto y débil, fácil de crackear.
- Deshabilitado por defecto desde Windows Vista / Server 2008.

> [!note] Nota
> **`NTLM`** (`NTHash`) — Conjunto de protocolos de autenticación y algoritmo utilizado actualmente para *almacenar contraseñas en sistemas Windows modernos*.

- Algoritmo: la contraseña se cifra con el algoritmo de hashing **`MD4`** y la contraseña original se descarta.
  - No divide el hash.
  - Distingue entre mayúsculas y minúsculas (*case sensitive*).
  - Admite símbolos y caracteres Unicode.
  - NTLMv1 y NTLMv2: *protocolos challenge-response empleados para la autenticación en entornos Windows*.
- Los hashes NTLM (NT) no utilizan *password salts*: ***pueden crackearse mediante ataques de fuerza bruta o de diccionario***.

### Archivos de Configuración con Contraseñas

Los archivos de configuración de Windows pueden contener contraseñas almacenadas, p. ej., en la utilidad *Unattended Windows Setup*, utilizada para desplegar Windows de forma masiva en equipos.

- El archivo de configuración puede incluir parámetros específicos y credenciales de cuentas de usuario.
- Un atacante puede encontrar este archivo de configuración abandonado en el sistema objetivo tras la instalación.

La utilidad suele emplear estos [archivos](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/update-windows-settings-and-scripts-create-your-own-answer-file-sxs?view=windows-11):

`C:\Windows\Panther\Unattend.xml`

`C:\Windows\Panther\Autounattend.xml`

- Las contraseñas almacenadas pueden estar codificadas en **`base64`** (fácilmente decodificables).

> [!example] Laboratorio
> 🔬 Consulta el `Lab 1` en la [sección Credentials Dumping](windows-attacks/creds-dump.md#lab-1-archivos-de-instalación-desatendida-unattended-files).

### Volcado de Hashes con Mimikatz

> [!note] Herramienta
> [**Mimikatz**](https://www.kali.org/tools/mimikatz/) — Herramienta que permite extraer contraseñas en texto plano (*clear-text*), hashes, códigos PIN y tickets Kerberos de la memoria.
>
> - *Permite ejecutar ataques pass-the-hash, pass-the-ticket o generar Golden tickets.*
> - Extrae hashes de la memoria del proceso `lsass.exe`.
> - **Requiere privilegios elevados** (Administrator/SYSTEM).
> - Viene preempaquetada en Kali Linux y Parrot OS.
> - **`Kiwi`**: extensión de `meterpreter` para volcar hashes desde memoria.

![mimikatz](assets/image-20230318102148263.png)

### Pass-The-Hash

> [!note] Nota
> [**Pass-the-hash**](https://www.crowdstrike.com/cybersecurity-101/pass-the-hash/) (**PtH**) es una técnica de explotación que consiste en recolectar hashes NTLM y reutilizarlos para autenticarse de forma legítima en el objetivo.

- Permite obtener acceso legítimo al sistema objetivo sin necesidad de explotar una vulnerabilidad.
- El hash NTLM del usuario Administrator resulta útil cuando un servicio ya ha sido parcheado o deshabilitado y deja de ser explotable.

> [!example] Laboratorios
> 🔬 Consulta los `Labs 2 y 3` en la [sección Credentials Dumping](windows-attacks/creds-dump.md#lab-2-mimikatz).

------
