---
title: "Enumeración SMB"
aliases:
  - "SMB Enum"
  - "Enumeración SMB"
  - "SMB Enumeration"
course: eJPT
module: "Assessment Methodologies - Enumeration"
type: lab
tags:
  - ine/ejpt/assessment-methodologies/enumeration
  - ine/ejpt/smb
  - tipo/lab
lang: es
---

# 🔬 Enumeración SMB

[Inicio](../../../README.md) / [eJPT](../../README.md) / [Assessment Methodologies](../README.md) / [Enumeration](../3-enumeration.md) / **Enumeración SMB**

**`SMB`** (**S**erver **M**essage **B**lock) es un protocolo de red para compartir archivos y recursos, basado en un modelo _client-server_.

Existen muchas variantes del protocolo SMB, como SMBv1, CIFS, SMBv2, SMBv2.1, SMBv3, entre otras.

- `ej.` El mapeo y uso compartido de unidades mediante letras en Windows utiliza SMB.

Por lo general, SMB se encuentra en los puertos **`139`** o **`445`**, y la enumeración de servicios y scripts de `nmap` (`-sV`, `-sC`) permite obtener más información sobre la versión del sistema operativo.

Tras detectar SMB mediante el escaneo de puertos (*port scanning*), recopila más información con `nmap`.

```bash
sudo nmap -p445 -sV -sC -O <TARGET_IP>
```

## Lab 1

> [!example]- [Windows Recon: SMB Nmap Scripts](https://attackdefense.com/challengedetailsnoauth?cid=2222)
> - IP objetivo: `10.2.24.25`
> - Enumeración de dialectos del protocolo SMB, información de nivel de seguridad, sesiones activas, usuarios y *shares* de Windows, dominios y servicios.

```bash
ping 10.2.24.25
nmap 10.2.24.25

    PORT      STATE SERVICE
    135/tcp   open  msrpc
    139/tcp   open  netbios-ssn
    445/tcp   open  microsoft-ds
    3389/tcp  open  ms-wbt-server
    49152/tcp open  unknown
    49153/tcp open  unknown
    49154/tcp open  unknown
    49155/tcp open  unknown
    49167/tcp open  unknown
```

- El puerto SMB `445` está abierto; utiliza un [script específico de nmap](https://nmap.org/nsedoc/scripts/smb-protocols.html) para listar los *protocolos y dialectos SMB soportados por el servidor*.

```bash
nmap -p445 --script smb-protocols 10.2.24.25
```

```bash
Host script results:
| smb-protocols: 
|   dialects: 
|     NT LM 0.12 (SMBv1) [dangerous, but default]
|     2.02
|     2.10
|     3.00
|_    3.02
```

![smb-protocols](assets/image-20230213193852965.png)

- Comprueba el [nivel de seguridad de SMB](https://nmap.org/nsedoc/scripts/smb-security-mode.html) con otro script de nmap.

```bash
nmap -p445 --script smb-security-mode 10.2.24.25
```

```bash
Host script results:
| smb-security-mode: 
|   account_used: guest
|   authentication_level: user
|   challenge_response: supported
|_  message_signing: disabled (dangerous, but default)
```

![smb-security-mode](assets/image-20230213215411291.png)

- Enumera los [usuarios con sesión iniciada en SMB](https://nmap.org/nsedoc/scripts/smb-enum-sessions.html).

```bash
nmap -p445 --script smb-enum-sessions 10.2.24.25
```

```bash
# nmap inició sesión con la cuenta "guest"
Host script results:
| smb-enum-sessions: 
|   Users logged in
|_    WIN-OMCNBKR66MN\bob since <unknown>
# bob tiene sesión iniciada sin credenciales, ya que el "guest login" está habilitado
```

![smb-enum-sessions](assets/image-20230213215247577.png)

- Utiliza el usuario y contraseña proporcionados para enumerar las mismas sesiones iniciadas.

```bash
nmap -p445 --script smb-enum-sessions --script-args smbusername=administrator,smbpassword=smbserver_771 10.2.24.25
```

```bash
Host script results:
| smb-enum-sessions: 
|   Users logged in
|     WIN-OMCNBKR66MN\bob since 2023-02-13T20:37:26
|   Active SMB sessions
|_    ADMINISTRATOR is connected from \\10.10.24.4 for [just logged in, it's probably you], idle for [not idle]
```

![smb-enum-sessions con credenciales](assets/image-20230213215328728.png)

- Enumera los [*shares* de SMB](https://nmap.org/nsedoc/scripts/smb-enum-shares.html) con un usuario *guest*.

```bash
nmap -p445 --script smb-enum-shares 10.2.24.25
```

```bash
Host script results:
| smb-enum-shares: 
|   account_used: guest
|   \\10.2.24.25\ADMIN$: 
|     Type: STYPE_DISKTREE_HIDDEN
|     Comment: Remote Admin
|     Anonymous access: <none>
|     Current user access: <none>
|   \\10.2.24.25\C: 
|     Type: STYPE_DISKTREE
|     Comment: 
|     Anonymous access: <none>
|     Current user access: READ
|   \\10.2.24.25\C$: 
|     Type: STYPE_DISKTREE_HIDDEN
|     Comment: Default share
|     Anonymous access: <none>
|     Current user access: <none>
|   \\10.2.24.25\D$: 
|     Type: STYPE_DISKTREE_HIDDEN
|     Comment: Default share
|     Anonymous access: <none>
|     Current user access: <none>
|   \\10.2.24.25\Documents: 
|     Type: STYPE_DISKTREE
|     Comment: 
|     Anonymous access: <none>
|     Current user access: READ
|   \\10.2.24.25\Downloads: 
|     Type: STYPE_DISKTREE
|     Comment: 
|     Anonymous access: <none>
|     Current user access: READ
|   \\10.2.24.25\IPC$: 
|     Type: STYPE_IPC_HIDDEN
|     Comment: Remote IPC
|     Anonymous access: <none>
|     Current user access: READ/WRITE
|   \\10.2.24.25\print$: 
|     Type: STYPE_DISKTREE
|     Comment: Printer Drivers
|     Anonymous access: <none>
|_    Current user access: READ
```

> [!tip]
> **`IPC$`** ([`null session connection`](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/inter-process-communication-share-null-session)): mediante esta sesión, Windows permite que *usuarios invitados anónimos enumeren los nombres de las cuentas de dominio y los recursos compartidos de red*.

![smb-enum-shares](assets/image-20230213220441618.png)

- Enumera los *shares* de SMB con un usuario *autenticado* (cuenta de administrador).

```bash
nmap -p445 --script smb-enum-shares --script-args smbusername=administrator,smbpassword=smbserver_771 10.2.24.25
```

```bash
Host script results:
| smb-enum-shares: 
|   account_used: administrator
|   \\10.2.24.25\ADMIN$: 
|     Type: STYPE_DISKTREE_HIDDEN
|     Comment: Remote Admin
|     Users: 0
|     Max Users: <unlimited>
|     Path: C:\Windows
|     Anonymous access: <none>
|     Current user access: READ/WRITE
|   \\10.2.24.25\C: 
|     Type: STYPE_DISKTREE
|     Comment: 
|     Users: 0
|     Max Users: <unlimited>
|     Path: C:\
|     Anonymous access: <none>
|     Current user access: READ
|   \\10.2.24.25\C$: 
|     Type: STYPE_DISKTREE_HIDDEN
|     Comment: Default share
|     Users: 0
|     Max Users: <unlimited>
|     Path: C:\
|     Anonymous access: <none>
|     Current user access: READ/WRITE
|   \\10.2.24.25\D$: 
|     Type: STYPE_DISKTREE_HIDDEN
|     Comment: Default share
|     Users: 0
|     Max Users: <unlimited>
|     Path: D:\
|     Anonymous access: <none>
|     Current user access: READ/WRITE
|   \\10.2.24.25\Documents: 
|     Type: STYPE_DISKTREE
|     Comment: 
|     Users: 0
|     Max Users: <unlimited>
|     Path: C:\Users\Administrator\Documents
|     Anonymous access: <none>
|     Current user access: READ
|   \\10.2.24.25\Downloads: 
|     Type: STYPE_DISKTREE
|     Comment: 
|     Users: 0
|     Max Users: <unlimited>
|     Path: C:\Users\Administrator\Downloads
|     Anonymous access: <none>
|     Current user access: READ
|   \\10.2.24.25\IPC$: 
|     Type: STYPE_IPC_HIDDEN
|     Comment: Remote IPC
|     Users: 1
|     Max Users: <unlimited>
|     Path: 
|     Anonymous access: <none>
|     Current user access: READ/WRITE
|   \\10.2.24.25\print$: 
|     Type: STYPE_DISKTREE
|     Comment: Printer Drivers
|     Users: 0
|     Max Users: <unlimited>
|     Path: C:\Windows\system32\spool\drivers
|     Anonymous access: <none>
|_    Current user access: READ/WRITE
```

> [!tip]
> El usuario autenticado, **administrator** en este caso, tiene privilegios de **lectura y escritura (Read & Write)** sobre toda la unidad `C$` (y `D$`).

![smb-enum-shares con credenciales](assets/image-20230213220630577.png)

- Enumera los [usuarios de Windows](https://nmap.org/nsedoc/scripts/smb-enum-users.html).

```bash
nmap -p445 --script smb-enum-users --script-args smbusername=administrator,smbpassword=smbserver_771 10.2.24.25
```

```bash
Host script results:
| smb-enum-users: 
|   WIN-OMCNBKR66MN\Administrator (RID: 500)
|     Description: Built-in account for administering the computer/domain
|     Flags:       Password does not expire, Normal user account
|   WIN-OMCNBKR66MN\bob (RID: 1010)
|     Flags:       Password does not expire, Normal user account
|   WIN-OMCNBKR66MN\Guest (RID: 501)
|     Description: Built-in account for guest access to the computer/domain
|_    Flags:       Password does not expire, Password not required, Normal user account
```

> [!tip]
> Existen tres usuarios presentes con algunos *flags* peligrosos y errores de configuración:
>
> - Usuario `Guest`: *la contraseña no expira, no requiere contraseña, cuenta de usuario normal*
> - Usuarios `Administrator`, `bob`: *la contraseña no expira*

![smb-enum-users](assets/image-20230213221311267.png)

- Obtén algunas [estadísticas del servidor](https://nmap.org/nsedoc/scripts/smb-server-stats.html).

```bash
nmap -p445 --script smb-server-stats --script-args smbusername=administrator,smbpassword=smbserver_771 10.2.24.25
```

```bash
Host script results:
| smb-server-stats: 
|   Server statistics collected since 2023-02-13T20:37:19 (40m18s):
|     94675 bytes (39.15 b/s) sent, 80383 bytes (33.24 b/s) received
|_    34 failed logins, 7 permission errors, 0 system errors, 0 print jobs, 35 files opened
```

![smb-server-stats](assets/image-20230213221822615.png)

- Enumera los [dominios del sistema](https://nmap.org/nsedoc/scripts/smb-enum-domains.html) y sus políticas.

```bash
nmap -p445 --script smb-enum-domains--script-args smbusername=administrator,smbpassword=smbserver_771 10.2.24.25
```

```bash
Host script results:
| smb-enum-domains: 
|   WIN-OMCNBKR66MN
|     Groups: WinRMRemoteWMIUsers__
|     Users: Administrator, bob, Guest
|     Creation time: 2013-08-22T14:47:57
|     Passwords: min length: n/a; min age: n/a days; max age: 42 days; history: n/a passwords
|     Properties: Complexity requirements exist # Importante
|     Account lockout disabled
|   Builtin
|     Groups: Access Control Assistance Operators, Administrators, Backup Operators, Certificate Service DCOM Access, Cryptographic Operators, Distributed COM Users, Event Log Readers, Guests, Hyper-V Administrators, IIS_IUSRS, Network Configuration Operators, Performance Log Users, Performance Monitor Users, Power Users, Print Operators, RDS Endpoint Servers, RDS Management Servers, RDS Remote Access Servers, Remote Desktop Users, Remote Management Users, Replicator, Users
|     Users: n/a
|     Creation time: 2013-08-22T14:47:57
|     Passwords: min length: n/a; min age: n/a days; max age: 42 days; history: n/a passwords
|_    Account lockout disabled
```

![smb-enum-domains](assets/image-20230213222548454.png)

- Enumera los [grupos disponibles](https://nmap.org/nsedoc/scripts/smb-enum-groups.html).

```bash
nmap -p445 --script smb-enum-groups--script-args smbusername=administrator,smbpassword=smbserver_771 10.2.24.25
```

```bash
Host script results:
| smb-enum-groups: 
|   Builtin\Administrators (RID: 544): Administrator, bob
|   Builtin\Users (RID: 545): bob
|   Builtin\Guests (RID: 546): Guest
|   Builtin\Power Users (RID: 547): <empty>
|   Builtin\Print Operators (RID: 550): <empty>
|   Builtin\Backup Operators (RID: 551): <empty>
|   Builtin\Replicator (RID: 552): <empty>
|   Builtin\Remote Desktop Users (RID: 555): bob
|   Builtin\Network Configuration Operators (RID: 556): <empty>
|   Builtin\Performance Monitor Users (RID: 558): <empty>
|   Builtin\Performance Log Users (RID: 559): <empty>
|   Builtin\Distributed COM Users (RID: 562): <empty>
|   Builtin\IIS_IUSRS (RID: 568): <empty>
|   Builtin\Cryptographic Operators (RID: 569): <empty>
|   Builtin\Event Log Readers (RID: 573): <empty>
|   Builtin\Certificate Service DCOM Access (RID: 574): <empty>
|   Builtin\RDS Remote Access Servers (RID: 575): <empty>
|   Builtin\RDS Endpoint Servers (RID: 576): <empty>
|   Builtin\RDS Management Servers (RID: 577): <empty>
|   Builtin\Hyper-V Administrators (RID: 578): <empty>
|   Builtin\Access Control Assistance Operators (RID: 579): <empty>
|   Builtin\Remote Management Users (RID: 580): <empty>
|_  WIN-OMCNBKR66MN\WinRMRemoteWMIUsers__ (RID: 1000): <empty>

# "bob" también tiene privilegios de administrador
```

![smb-enum-groups](assets/image-20230213223101275.png)

- Enumera los [servicios](https://nmap.org/nsedoc/scripts/smb-enum-services.html) en la máquina objetivo.

```bash
nmap -p445 --script smb-enum-services --script-args smbusername=administrator,smbpassword=smbserver_771 10.2.24.25
```

```bash
PORT    STATE SERVICE
445/tcp open  microsoft-ds
| smb-enum-services: 
|   AmazonSSMAgent: 
|     display_name: Amazon SSM Agent
|     state: 
|       SERVICE_RUNNING
|       SERVICE_PAUSED
|       SERVICE_CONTINUE_PENDING
|       SERVICE_PAUSE_PENDING
|     type: 
|       SERVICE_TYPE_WIN32
|       SERVICE_TYPE_WIN32_OWN_PROCESS
|     controls_accepted: 
|       SERVICE_CONTROL_CONTINUE
|       SERVICE_CONTROL_NETBINDADD
|       SERVICE_CONTROL_INTERROGATE
|       SERVICE_CONTROL_NETBINDENABLE
|       SERVICE_CONTROL_PARAMCHANGE
|       SERVICE_CONTROL_STOP
	[...]
|   TrustedInstaller: 
|     display_name: Windows Modules Installer
|     state: 
|       SERVICE_RUNNING
|       SERVICE_PAUSED
|       SERVICE_CONTINUE_PENDING
|       SERVICE_PAUSE_PENDING
|     type: 
|       SERVICE_TYPE_WIN32
|       SERVICE_TYPE_WIN32_OWN_PROCESS
|     controls_accepted: 
|       SERVICE_CONTROL_CONTINUE
|       SERVICE_CONTROL_NETBINDADD
|       SERVICE_CONTROL_NETBINDENABLE
|       SERVICE_CONTROL_STOP
|   vds: 
|     display_name: Virtual Disk
|     state: 
|       SERVICE_RUNNING
|       SERVICE_PAUSED
|       SERVICE_CONTINUE_PENDING
|       SERVICE_PAUSE_PENDING
|     type: 
|       SERVICE_TYPE_WIN32
|       SERVICE_TYPE_WIN32_OWN_PROCESS
|     controls_accepted: 
|       SERVICE_CONTROL_CONTINUE
|       SERVICE_CONTROL_NETBINDADD
|       SERVICE_CONTROL_NETBINDENABLE
|_      SERVICE_CONTROL_STOP
```

![smb-enum-services](assets/image-20230213223741810.png)

- Obtén información útil de todas las carpetas compartidas ejecutando el [comando `ls`](https://nmap.org/nsedoc/scripts/smb-ls.html) en todas ellas.

```bash
nmap -p445 --script smb-enum-shares,smb-ls --script-args smbusername=administrator,smbpassword=smbserver_771 10.2.24.25
```

```bash
Host script results:
| smb-enum-shares: 
|   account_used: administrator
|   \\10.2.24.25\ADMIN$: 
|     Type: STYPE_DISKTREE_HIDDEN
|     Comment: Remote Admin
|     Users: 0
|     Max Users: <unlimited>
|     Path: C:\Windows
|     Anonymous access: <none>
|     Current user access: READ/WRITE
	[...]
|   \\10.2.24.25\print$: 
|     Type: STYPE_DISKTREE
|     Comment: Printer Drivers
|     Users: 0
|     Max Users: <unlimited>
|     Path: C:\Windows\system32\spool\drivers
|     Anonymous access: <none>
|_    Current user access: READ/WRITE
| smb-ls: Volume \\10.2.24.25\ADMIN$
|   maxfiles limit reached (10)
| SIZE   TIME                 FILENAME
| <DIR>  2013-08-22T13:36:16  .
| <DIR>  2013-08-22T13:36:16  ..
| <DIR>  2013-08-22T15:39:31  ADFS
| <DIR>  2013-08-22T15:39:31  ADFS\ar
| <DIR>  2013-08-22T15:39:31  ADFS\bg
| <DIR>  2013-08-22T15:39:31  ADFS\cs
| <DIR>  2013-08-22T15:39:31  ADFS\da
| <DIR>  2013-08-22T15:39:31  ADFS\de
| <DIR>  2013-08-22T15:39:31  ADFS\el
| <DIR>  2013-08-22T15:39:31  ADFS\en
| 
| 
| Volume \\10.2.24.25\C
|   maxfiles limit reached (10)
| SIZE   TIME                 FILENAME
| <DIR>  2013-08-22T15:39:30  PerfLogs
| <DIR>  2013-08-22T13:36:16  Program Files
| <DIR>  2014-05-17T10:36:57  Program Files\Amazon
| <DIR>  2013-08-22T13:36:16  Program Files\Common Files
| <DIR>  2014-10-15T05:58:49  Program Files\DIFX
| <DIR>  2013-08-22T15:39:31  Program Files\Internet Explorer
| <DIR>  2014-07-10T18:40:15  Program Files\Update Services
| <DIR>  2020-08-12T04:13:47  Program Files\Windows Mail
| <DIR>  2013-08-22T15:39:31  Program Files\Windows NT
| <DIR>  2013-08-22T15:39:31  Program Files\WindowsPowerShell
| 
| 
| Volume \\10.2.24.25\C$
|   maxfiles limit reached (10)
| SIZE   TIME                 FILENAME
| <DIR>  2013-08-22T15:39:30  PerfLogs
| <DIR>  2013-08-22T13:36:16  Program Files
| <DIR>  2014-05-17T10:36:57  Program Files\Amazon
| <DIR>  2013-08-22T13:36:16  Program Files\Common Files
| <DIR>  2014-10-15T05:58:49  Program Files\DIFX
| <DIR>  2013-08-22T15:39:31  Program Files\Internet Explorer
| <DIR>  2014-07-10T18:40:15  Program Files\Update Services
| <DIR>  2020-08-12T04:13:47  Program Files\Windows Mail
| <DIR>  2013-08-22T15:39:31  Program Files\Windows NT
| <DIR>  2013-08-22T15:39:31  Program Files\WindowsPowerShell
| 
| 
| Volume \\10.2.24.25\Documents
| SIZE   TIME                 FILENAME
| <DIR>  2020-09-10T09:50:27  .
| <DIR>  2020-09-10T09:50:27  ..
| 
| 
| Volume \\10.2.24.25\Downloads
| SIZE   TIME                 FILENAME
| <DIR>  2020-09-10T09:50:27  .
| <DIR>  2020-09-10T09:50:27  ..
| 
| 
| Volume \\10.2.24.25\print$
|   maxfiles limit reached (10)
| SIZE    TIME                 FILENAME
| <DIR>   2013-08-22T15:39:31  .
| <DIR>   2013-08-22T15:39:31  ..
| <DIR>   2013-08-22T15:39:31  color
| 1058    2013-08-22T06:54:44  color\D50.camp
| 1079    2013-08-22T06:54:44  color\D65.camp
| 797     2013-08-22T06:54:44  color\Graphics.gmmp
| 838     2013-08-22T06:54:44  color\MediaSim.gmmp
| 786     2013-08-22T06:54:44  color\Photo.gmmp
| 822     2013-08-22T06:54:44  color\Proofing.gmmp
| 218103  2013-08-22T06:54:44  color\RSWOP.icm
|_
```

![smb-ls](assets/image-20230213224125341.png)

## Lab 2

> [!example]- [Windows Recon: SMBMap](https://attackdefense.com/challengedetails?cid=2221)
> - IP objetivo: `10.2.21.233`
> - Uso de [`smbmap`](https://www.kali.org/tools/smbmap/) para enumerar *shares* de Samba y sus permisos. Subida, descarga y eliminación de archivos.

```bash
ping 10.2.21.233
nmap 10.2.21.233

    PORT      STATE SERVICE
    135/tcp   open  msrpc
    139/tcp   open  netbios-ssn
    445/tcp   open  microsoft-ds
    3389/tcp  open  ms-wbt-server
    49152/tcp open  unknown
    49153/tcp open  unknown
    49154/tcp open  unknown
    49155/tcp open  unknown
    49165/tcp open  unknown
```

- El puerto SMB `445` está abierto; lista los protocolos SMB.

```bash
nmap -p445 --script smb-protocols 10.2.21.233
```

```bash
Host script results:
| smb-protocols: 
|   dialects: 
|     NT LM 0.12 (SMBv1) [dangerous, but default]
|     2.02
|     2.10
|     3.00
|_    3.02
```

- Enumera la máquina objetivo con **`smbmap`**.

```bash
smbmap -u guest -p "" -d . -H 10.2.21.233
```

```bash
[+] Guest session   IP: 10.2.21.233:445   Name: 10.2.21.233                                       
  Disk       Permissions   Comment
  ----       -----------   -------
  ADMIN$     NO ACCESS	   Remote Admin
  C          NO ACCESS	   
  C$         NO ACCESS	   Default share
  D$         NO ACCESS	   Default share
  Documents  NO ACCESS	   
  Downloads  NO ACCESS	   
  IPC$       READ ONLY	   Remote IPC
  print$     READ ONLY	   Printer Drivers
```

![smbmap](assets/image-20230213225738922.png)

- Inicia sesión como administrador y enumera con `smbmap`.

```bash
smbmap -u administrator -p smbserver_771 -d . -H 10.2.21.233
```

![smbmap con credenciales](assets/image-20230213230118466.png)

- Ejecuta un comando usando la opción `-x` de `smbmap`.

```bash
smbmap -u administrator -p smbserver_771 -H 10.2.21.233 -x 'ipconfig'
```

> [!warning]
> Es posible lograr ***R**emote **C**ode **E**xecution* (**`RCE`**) a través de SMB.

![smbmap -x 'command'](assets/image-20230213230521492.png)

- Lista todas las unidades con la opción `-L`.

```bash
smbmap -u administrator -p 'smbserver_771' -H 10.2.21.233 -L
```

```bash
[+] Host 10.2.21.233 Local Drives: C:\ D:\
[+] Host 10.2.21.233 Net Drive(s):
	No mapped network drives
```

![smbmap -L](assets/image-20230213230347924.png)

- Lista el contenido de un directorio con la opción `-r`.

```bash
smbmap -u administrator -p 'smbserver_771' -H 10.2.21.233 -r 'C$'
```

```bash
[+] IP: 10.2.21.233:445	Name: 10.2.21.233                                       
        Disk                                                  	Permissions	Comment
	----                                                  	-----------	-------
	C$                                                	READ, WRITE	
	.\C$\*
	dr--r--r--                0 Sat Sep  5 13:26:00 2020	$Recycle.Bin
	fw--w--w--           398356 Wed Aug 12 10:47:41 2020	bootmgr
	fr--r--r--                1 Wed Aug 12 10:47:40 2020	BOOTNXT
	dr--r--r--                0 Wed Aug 12 10:47:41 2020	Documents and Settings
	fr--r--r--               32 Mon Dec 21 21:27:10 2020	flag.txt
	fr--r--r--       8589934592 Tue Feb 14 03:15:53 2023	pagefile.sys
	dr--r--r--                0 Wed Aug 12 10:49:32 2020	PerfLogs
	dw--w--w--                0 Wed Aug 12 10:49:32 2020	Program Files
	dr--r--r--                0 Sat Sep  5 14:35:45 2020	Program Files (x86)
	dr--r--r--                0 Sat Sep  5 14:35:45 2020	ProgramData
	dr--r--r--                0 Sat Sep  5 09:16:57 2020	System Volume Information
	dw--w--w--                0 Sat Dec 19 11:14:55 2020	Users
	dr--r--r--                0 Tue Feb 14 03:30:25 2023	Windows
```

![smbmap -r 'Drive$'](assets/image-20230213230747219.png)

- Sube un archivo de prueba a la unidad `C:\`.

```bash
touch sample_backdoor
```

```bash
smbmap -u administrator -p 'smbserver_771' -H 10.2.21.233 --upload '/root/sample_backdoor' 'C$\sample_backdoor'
```

```bash
[+] Starting upload: /root/sample_backdoor (0 bytes)
[+] Upload complete
```

![Subida con smbmap](assets/image-20230213231101878.png)

![Archivo subido con smbmap](assets/image-20230213231242377.png)

- Descarga un archivo; en este caso, el archivo de la *flag*.

```bash
smbmap -u administrator -p 'smbserver_771' -H 10.2.21.233 --download 'C$\flag.txt'
```

```bash
[+] Starting download: C$\flag.txt (32 bytes)
[+] File output to: /root/10.2.21.233-C_flag.txt

cat 10.2.21.233-C_flag.txt
```

![Descarga con smbmap](assets/image-20230213231523905.png)

> [!success]- Revelar Flag: 🚩
> `25f492dbef8453cdca69a173a75790f0`

## Lab 3

> [!example]- [Samba Recon: Basics 1](https://attackdefense.com/challengedetails?cid=553)
> - IP objetivo: `192.28.157.3`
> - Enumeración de SMB en Linux (**`smbd`**).

```bash
ip -br -c a
	eth1@if107855   UP   192.28.157.2/24
```

- La IP objetivo es `192.28.157.3`.

```bash
nmap 192.28.157.3
	139/tcp open  netbios-ssn
	445/tcp open  microsoft-ds
	# El servicio no está especificado
```

```bash
nmap -sV -p 139,445 192.28.157.3
```

```bash
PORT    STATE SERVICE     VERSION
139/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: RECONLABS)
445/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: RECONLABS)
MAC Address: 02:42:C0:1C:9D:03 (Unknown)
Service Info: Host: SAMBA-RECON
# Enumeración de los servicios en los puertos 139 y 445
```

> [!tip]
> Los puertos TCP predeterminados de `smbd` son `139` y `445`. El nombre del grupo de trabajo (*workgroup*) del servidor Samba es `RECONLABS`.

```bash
nmap -sU --top-ports 25 --open 192.28.157.3
```

```bash
137/udp open          netbios-ns
138/udp open|filtered netbios-dgm
```

> [!tip]
> Los puertos UDP predeterminados de `nmbd` son `137` y `138`.

```bash
nmap --script smb-os-discovery -p 445 192.28.157.3
```

```bash
Host script results:
| smb-os-discovery: 
|   OS: Windows 6.1 (Samba 4.3.11-Ubuntu)
|   Computer name: victim-1
|   NetBIOS computer name: SAMBA-RECON\x00
|   Domain name: \x00
|   FQDN: victim-1
|_  System time: 2023-02-14T15:33:34+00:00
```

![](assets/image-20230214163425224.png)

> [!tip]
> La versión del servidor Samba es `Samba 4.3.11-Ubuntu`. El nombre NetBIOS del equipo es `SAMBA-RECON`.

### [metasploit](https://www.metasploit.com/)

- Utiliza **`Metasploit Framework`** y su interfaz [**`msfconsole`**](https://www.offensive-security.com/metasploit-unleashed/msfconsole/) para enumerar la versión de Samba.

```bash
msfconsole
```

![msfconsole](assets/image-20230214163831881.png)

```bash
use auxiliary/scanner/smb/smb_version 
set RHOSTS 192.28.157.3
	RHOSTS => 192.28.157.3
exploit
```

```bash
[*] 192.28.157.3:445 - Host could not be identified: Windows 6.1 (Samba 4.3.11-Ubuntu)
[*] 192.28.157.3:445 - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

![msfconsole smb_version exploit](assets/image-20230214164745919.png)

### nmblookup

> [!info]
> **`nmblookup`**: *cliente NetBIOS sobre TCP/IP utilizado para consultar nombres NetBIOS*.

```bash
nmblookup -A 192.28.157.3
```

```bash
Looking up status of 192.28.157.3
        SAMBA-RECON     <00> -         H <ACTIVE> 
        SAMBA-RECON     <03> -         H <ACTIVE> 
        SAMBA-RECON     <20> -         H <ACTIVE> 
        ..__MSBROWSE__. <01> - <GROUP> H <ACTIVE> 
        RECONLABS       <00> - <GROUP> H <ACTIVE> 
        RECONLABS       <1d> -         H <ACTIVE> 
        RECONLABS       <1e> - <GROUP> H <ACTIVE> 

        MAC Address = 00-00-00-00-00-00
```

### [smbclient](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html)

> [!info]
> **`smbclient`**: *cliente similar a FTP para acceder a recursos SMB/CIFS en servidores*.

```bash
smbclient -L 192.28.157.3 -N
```

```bash
# -L = listar servicios disponibles
# -N = sin solicitud de contraseña

        Sharename       Type      Comment
        ---------       ----      -------
        public          Disk      
        john            Disk      
        aisha           Disk      
        emma            Disk      
        everyone        Disk      
        IPC$            IPC       IPC Service (samba.recon.lab)
Reconnecting with SMB1 for workgroup listing.

        Server               Comment
        ---------            -------

        Workgroup            Master
        ---------            -------
        RECONLABS            SAMBA-RECON
```

![smbclient](assets/image-20230214165030988.png)

### [rpcclient](https://www.samba.org/samba/docs/current/man-html/rpcclient.1.html)

> [!info]
> **`rpcclient`**: herramienta para ejecutar funciones MS-RPC desde el lado del cliente.

```bash
rpcclient -U "" -N 192.28.157.3
```

![rpcclient](assets/image-20230214165211582.png)

> [!success]- Revelar Flag - El nombre NetBIOS del equipo es: 🚩
> `SAMBA-RECON`

## Lab 4

> [!example]- [Samba Recon: Basics 2](https://attackdefense.com/challengedetails?cid=554)
> - IP objetivo: `192.230.128.3`
> - Enumeración de SMB en Linux.

```bash
ip -br -c a
	eth1@if108147   UP   192.230.128.2/24
```

- La IP objetivo es `192.230.128.3`.

```bash
nmap 192.230.128.3
	139/tcp open  netbios-ssn
	445/tcp open  microsoft-ds
```

```bash
rpcclient -U "" -N 192.230.128.3
```

```bash
rpcclient $> srvinfo
        SAMBA-RECON    Wk Sv PrQ Unx NT SNT samba.recon.lab
        platform_id     :       500
        os version      :       6.1
        server type     :       0x809a03
```

> [!tip]
> La versión del sistema operativo del servidor Samba es `6.1`.

### [enum4linux](https://labs.portcullis.co.uk/tools/enum4linux/)

> [!info]
> **`enum4linux`**: herramienta para enumerar datos de hosts Windows y Samba.

```bash
enum4linux -o 192.230.128.3
```

```bash
 ========================== 
|    Target Information    |
 ========================== 
Target ........... 192.230.128.3
RID Range ........ 500-550,1000-1050
Username ......... ''
Password ......... ''
Known Usernames .. administrator, guest, krbtgt, domain admins, root, bin, none

 ===================================================== 
|    Enumerating Workgroup/Domain on 192.230.128.3    |
 ===================================================== 
[+] Got domain/workgroup name: RECONLABS

 ====================================== 
|    Session Check on 192.230.128.3    |
 ====================================== 
[+] Server 192.230.128.3 allows sessions using username '', password ''

 ============================================ 
|    Getting domain SID for 192.230.128.3    |
 ============================================ 
Domain Name: RECONLABS
Domain Sid: (NULL SID)
[+] Can't determine if host is part of domain or part of a workgroup

 ======================================= 
|    OS information on 192.230.128.3    |
 ======================================= 
Use of uninitialized value $os_info in concatenation (.) or string at ./enum4linux.pl line 464.
[+] Got OS info for 192.230.128.3 from smbclient: 
[+] Got OS info for 192.230.128.3 from srvinfo:
        SAMBA-RECON    Wk Sv PrQ Unx NT SNT samba.recon.lab
        platform_id     :       500
        os version      :       6.1
        server type     :       0x809a03
```

![enum4linux -o](assets/image-20230214215510571.png)

- Encuentra la descripción del servidor Samba.

```bash
smbclient -L 192.230.128.3 -N
```

```bash
  Sharename       Type      Comment
  ---------       ----      -------
  public          Disk      
  john            Disk      
  aisha           Disk      
  emma            Disk      
  everyone        Disk      
  IPC$            IPC       IPC Service (samba.recon.lab)
Reconnecting with SMB1 for workgroup listing.
  Server               Comment
  ---------            -------

  Workgroup            Master
  ---------            -------
  RECONLABS            SAMBA-RECON
```

> [!tip]
> La descripción del servidor Samba es `samba.recon.lab`.

```bash
nmap -p445 --script smb-protocols 192.230.128.3
```

```bash
Host script results:
| smb-protocols: 
|   dialects: 
|     NT LM 0.12 (SMBv1) [dangerous, but default]
|     2.02
|     2.10
|     3.00
|     3.02
|_    3.11
```

> [!tip]
> Se soportan dialectos NTLM 0.12 (SMBv1).

```bash
msfconsole
```

```bash
use auxiliary/scanner/smb/smb2 
set RHOSTS 192.230.128.3
	RHOSTS => 192.230.128.3
exploit
```

```bash
[+] 192.230.128.3:445 - 192.230.128.3 supports SMB 2 [dialect 255.2] and has been online for 3700245 hours
[*] 192.230.128.3:445 - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

![](assets/image-20230214220546598.png)

> [!tip]
> [SMB2](https://www.rapid7.com/db/modules/auxiliary/scanner/smb/smb2/) está soportado y ha estado en línea durante 3700245 horas.

- Lista todos los usuarios del servidor Samba con distintas técnicas/herramientas.

```bash
msfconsole
```

```bash
use auxiliary/scanner/smb/smb_enumusers
set RHOSTS 192.230.128.3
	RHOSTS => 192.230.128.3
exploit
```

```bash
[+] 192.230.128.3:139 - SAMBA-RECON [ john, elie, aisha, shawn, emma, admin ] ( LockoutTries=0 PasswordMin=5 )
[*] 192.230.128.3: - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

> [!tip]
> Los usuarios son: `john`, `elie`, `aisha`, `shawn`, `emma`, `admin`.

```bash
nmap -p445 --script smb-enum-users 192.230.128.3
```

```bash
Host script results:
| smb-enum-users: 
|   SAMBA-RECON\admin (RID: 1005)
|     Full name:   
|     Description: 
|     Flags:       Normal user account
|   SAMBA-RECON\aisha (RID: 1004)
|     Full name:   
|     Description: 
|     Flags:       Normal user account
|   SAMBA-RECON\elie (RID: 1002)
|     Full name:   
|     Description: 
|     Flags:       Normal user account
|   SAMBA-RECON\emma (RID: 1003)
|     Full name:   
|     Description: 
|     Flags:       Normal user account
|   SAMBA-RECON\john (RID: 1000)
|     Full name:   
|     Description: 
|     Flags:       Normal user account
|   SAMBA-RECON\shawn (RID: 1001)
|     Full name:   
|     Description: 
|_    Flags:       Normal user account
```

```bash
enum4linux -U 192.230.128.3
```

```bash
 ========================== 
|    Target Information    |
 ========================== 
Target ........... 192.230.128.3
RID Range ........ 500-550,1000-1050
Username ......... ''
Password ......... ''
Known Usernames .. administrator, guest, krbtgt, domain admins, root, bin, none

 ===================================================== 
|    Enumerating Workgroup/Domain on 192.230.128.3    |
 ===================================================== 
[+] Got domain/workgroup name: RECONLABS

 ====================================== 
|    Session Check on 192.230.128.3    |
 ====================================== 
[+] Server 192.230.128.3 allows sessions using username '', password ''

 ============================================ 
|    Getting domain SID for 192.230.128.3    |
 ============================================ 
Domain Name: RECONLABS
Domain Sid: (NULL SID)
[+] Can't determine if host is part of domain or part of a workgroup

 ============================== 
|    Users on 192.230.128.3    |
 ============================== 
index: 0x1 RID: 0x3e8 acb: 0x00000010 Account: john     Name:   Desc: 
index: 0x2 RID: 0x3ea acb: 0x00000010 Account: elie     Name:   Desc: 
index: 0x3 RID: 0x3ec acb: 0x00000010 Account: aisha    Name:   Desc: 
index: 0x4 RID: 0x3e9 acb: 0x00000010 Account: shawn    Name:   Desc: 
index: 0x5 RID: 0x3eb acb: 0x00000010 Account: emma     Name:   Desc: 
index: 0x6 RID: 0x3ed acb: 0x00000010 Account: admin    Name:   Desc: 

user:[john] rid:[0x3e8]
user:[elie] rid:[0x3ea]
user:[aisha] rid:[0x3ec]
user:[shawn] rid:[0x3e9]
user:[emma] rid:[0x3eb]
user:[admin] rid:[0x3ed]
```

- Encuentra el SID del usuario "admin" usando `rpcclient`.

```bash
rpcclient -U "" -N 192.230.128.3
```

```bash
rpcclient $> enumdomusers
user:[john] rid:[0x3e8]
user:[elie] rid:[0x3ea]
user:[aisha] rid:[0x3ec]
user:[shawn] rid:[0x3e9]
user:[emma] rid:[0x3eb]
user:[admin] rid:[0x3ed]

rpcclient $> lookupnames admin
admin S-1-5-21-4056189605-2085045094-1961111545-1005 (User: 1)
```

> [!success]- Revelar Flag - El SID del usuario "admin" es: 🚩
> `S-1-5-21-4056189605-2085045094-1961111545-1005`

## Lab 5

> [!example]- [Samba Recon: Basics 3](https://attackdefense.com/challengedetails?cid=555)
> - IP objetivo: `192.187.39.3`
> - Enumeración detallada de SMB en Linux.

```bash
ip -br -c a
	eth1@if170030   UP   192.187.39.2/24
```

- La IP objetivo es `192.230.128.3`.

```bash
nmap 192.187.39.3
	139/tcp open  netbios-ssn
	445/tcp open  microsoft-ds
```

- Lista todos los *shares* del servidor Samba con distintas técnicas/herramientas.

```bash
nmap -p445 --script smb-enum-shares 192.187.39.3
```

```bash
Host script results:
| smb-enum-shares: 
|   account_used: guest
|   \\192.187.39.3\IPC$: 
|     Type: STYPE_IPC_HIDDEN
|     Comment: IPC Service (samba.recon.lab)
|     Users: 1
|     Max Users: <unlimited>
|     Path: C:\tmp
|     Anonymous access: READ/WRITE
|     Current user access: READ/WRITE
|   \\192.187.39.3\aisha: 
|     Type: STYPE_DISKTREE
|     Comment: 
|     Users: 0
|     Max Users: <unlimited>
|     Path: C:\samba\aisha
|     Anonymous access: <none>
|     Current user access: <none>
|   \\192.187.39.3\emma: 
|     Type: STYPE_DISKTREE
|     Comment: 
|     Users: 0
|     Max Users: <unlimited>
|     Path: C:\samba\emma
|     Anonymous access: <none>
|     Current user access: <none>
|   \\192.187.39.3\everyone: 
|     Type: STYPE_DISKTREE
|     Comment: 
|     Users: 0
|     Max Users: <unlimited>
|     Path: C:\samba\everyone
|     Anonymous access: <none>
|     Current user access: <none>
|   \\192.187.39.3\john: 
|     Type: STYPE_DISKTREE
|     Comment: 
|     Users: 0
|     Max Users: <unlimited>
|     Path: C:\samba\john
|     Anonymous access: <none>
|     Current user access: <none>
|   \\192.187.39.3\public: 
|     Type: STYPE_DISKTREE
|     Comment: 
|     Users: 0
|     Max Users: <unlimited>
|     Path: C:\samba\public
|     Anonymous access: READ/WRITE
|_    Current user access: READ/WRITE
```

> [!tip]
> Los *shares* disponibles en el servidor Samba son `IPC$`, `aisha`, `emma`, `everyone`, `john` y `public`.

```bash
msfconsole
```

```bash
use auxiliary/scanner/smb/smb_enumshares
set RHOSTS 192.187.39.3
exploit
```

```bash
[+] 192.187.39.3:139      - public - (DS) 
[+] 192.187.39.3:139      - john - (DS) 
[+] 192.187.39.3:139      - aisha - (DS) 
[+] 192.187.39.3:139      - emma - (DS) 
[+] 192.187.39.3:139      - everyone - (DS) 
[+] 192.187.39.3:139      - IPC$ - (I) IPC Service (samba.recon.lab)
[*] 192.187.39.3:         - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

![Metasploit - smb_enumshares](assets/image-20230214230941826.png)

```bash
enum4linux -S 192.187.39.3
```

```bash
 ========================================= 
|    Share Enumeration on 192.187.39.3    |
 ========================================= 

   Sharename       Type      Comment
   ---------       ----      -------
   public          Disk      
   john            Disk      
   aisha           Disk      
   emma            Disk      
   everyone        Disk      
   IPC$            IPC       IPC Service (samba.recon.lab)
Reconnecting with SMB1 for workgroup listing.

   Server               Comment
   ---------            -------

   Workgroup            Master
   ---------            -------
   RECONLABS            SAMBA-RECON

[+] Attempting to map shares on 192.187.39.3
//192.187.39.3/public   Mapping: OK, Listing: OK
//192.187.39.3/john     Mapping: DENIED, Listing: N/A
//192.187.39.3/aisha    Mapping: DENIED, Listing: N/A
//192.187.39.3/emma     Mapping: DENIED, Listing: N/A
//192.187.39.3/everyone Mapping: DENIED, Listing: N/A
//192.187.39.3/IPC$     [E] Can't understand response:
NT_STATUS_OBJECT_NAME_NOT_FOUND listing \*
```

![enum4linux -S](assets/image-20230214231113654.png)

```bash
smbclient -L 192.187.39.3 -N
```

```bash
 Sharename       Type      Comment
 ---------       ----      -------
 public          Disk      
 john            Disk      
 aisha           Disk      
 emma            Disk      
 everyone        Disk      
 IPC$            IPC       IPC Service (samba.recon.lab)
Reconnecting with SMB1 for workgroup listing.

 Server               Comment
 ---------            -------

 Workgroup            Master
 ---------            -------
 RECONLABS            SAMBA-RECON
```

- Encuentra los grupos de dominio en el servidor Samba.

```bash
enum4linux -G 192.187.39.3
```

```bash
 ============================== 
|    Groups on 192.187.39.3    |
 ============================== 

[+] Getting builtin groups:

[+] Getting builtin group memberships:

[+] Getting local groups:
group:[Testing] rid:[0x3f0]

[+] Getting local group memberships:

[+] Getting domain groups:
group:[Maintainer] rid:[0x3ee]
group:[Reserved] rid:[0x3ef]

[+] Getting domain group memberships:
enum4linux complete on Tue Feb 14 22:13:33 2023
```

```bash
rpcclient -U "" -N 192.187.39.3
```

```bash
rpcclient $> enumdomgroups
group:[Maintainer] rid:[0x3ee]
group:[Reserved] rid:[0x3ef]
```

> [!tip]
> Los grupos de dominio disponibles son `Maintainer` y `Reserved`.

- Comprueba si el servidor Samba está configurado para impresión.

```bash
enum4linux -i 192.187.39.3
```

```bash
 ============================================= 
|    Getting printer info for 192.187.39.3    |
 ============================================= 
No printers returned.
```

> [!tip]
> No se devolvieron impresoras.

```bash
smbclient //192.187.39.3/public -N
```

```bash
smb: \> ls
 .       D  0  Tue Feb 14 21:58:47 2023
 ..      D  0  Tue Nov 27 13:36:13 2018
 secret  D  0  Tue Nov 27 13:36:13 2018
 dev     D  0  Tue Nov 27 13:36:13 2018
# comando ls
```

![Conexión de smbclient al share "public"](assets/image-20230214231827436.png)

> [!tip]
> Hay 2 directorios presentes dentro del *share* `public`: `secret` y `dev`.

![Ayuda de smb](assets/image-20230214232351630.png)

```bash
smb: \> cd secret
smb: \secret\> ls
  .     D   0  Tue Nov 27 13:36:13 2018
  ..    D   0  Tue Feb 14 21:58:47 2023
  flag  N  33  Tue Nov 27 13:36:13 2018
  1981084628 blocks of size 1024. 39614508 blocks available
  
smb: \secret\> get flag
getting file \secret\flag of size 33 as flag (32.2 KiloBytes/sec) (average 32.2 KiloBytes/sec)
smb: \secret\> exit

root@attackdefense:~# cat flag 
```

> [!success]- Revelar Flag: 🚩
> `03ddb97933e716f5057a18632badb3b4`

---

## Lab 6

> [!example]- [Samba Recon: Dictionary Attack](https://attackdefense.com/challengedetails?cid=556)
> - IP objetivo: `192.174.58.3`
> - Enumeración detallada de SMB en Linux utilizando `wordlists`.

Las `wordlists` son listas de contraseñas ya conocidas y utilizadas, algunas filtradas de sitios web u otros servicios comprometidos. Estas contraseñas pueden utilizarse como parte de un ataque mediante herramientas de *brute force*.

En Kali Linux, las [wordlists](https://www.kali.org/tools/wordlists/) se encuentran dentro del directorio `/usr/share/wordlists`.

```bash
gzip -d /usr/share/wordlists/rockyou.txt.gz
# Descomprimir la lista rockyou.txt
```

```bash
ip -br -c a
	eth1@if108489   UP   192.174.58.2/24
```

- La IP objetivo es `192.174.58.3`.

```bash
nmap 192.174.58.3
	139/tcp open  netbios-ssn
	445/tcp open  microsoft-ds
```

- Utiliza el módulo de Metasploit [`smb_login`](https://www.rapid7.com/db/modules/auxiliary/scanner/smb/smb_login) para realizar *brute force* sobre la contraseña de *jane*.

```bash
msfconsole
```

```bash
use auxiliary/scanner/smb/smb_login 
set PASS_FILE /usr/share/wordlists/metasploit/unix_passwords.txt
set SMBUser jane
set RHOSTS 192.174.58.3
exploit
```

```bash
[*] 192.174.58.3:445      - 192.174.58.3:445 - Starting SMB login bruteforce
[-] 192.174.58.3:445      - 192.174.58.3:445 - Failed: '.\jane:admin',
[!] 192.174.58.3:445      - No active DB -- Credential data will not be saved!
[-] 192.174.58.3:445      - 192.174.58.3:445 - Failed: '.\jane:123456',
[-] 192.174.58.3:445      - 192.174.58.3:445 - Failed: '.\jane:12345',
[-] 192.174.58.3:445      - 192.174.58.3:445 - Failed: '.\jane:123456789',
[-] 192.174.58.3:445      - 192.174.58.3:445 - Failed: '.\jane:password',
[-] 192.174.58.3:445      - 192.174.58.3:445 - Failed: '.\jane:iloveyou',
[-] 192.174.58.3:445      - 192.174.58.3:445 - Failed: '.\jane:princess',
[-] 192.174.58.3:445      - 192.174.58.3:445 - Failed: '.\jane:1234567',
[-] 192.174.58.3:445      - 192.174.58.3:445 - Failed: '.\jane:12345678',
[+] 192.174.58.3:445      - 192.174.58.3:445 - Success: '.\jane:abc123'
[*] 192.174.58.3:445      - Scanned 1 of 1 hosts (100% complete)
```

![Metasploit - smb_login](assets/image-20230215101433193.png)

> [!tip]
> La contraseña de *jane* es `abc123`.

### [hydra](https://www.kali.org/tools/hydra/)

> [!info]
> [**`hydra`**](https://github.com/vanhauser-thc/thc-hydra): herramienta para adivinar/descifrar pares válidos de usuario y contraseña.

- Utiliza la herramienta `hydra` para encontrar la contraseña del usuario *admin*.

```bash
hydra -l admin -P /usr/share/wordlists/rockyou.txt 192.174.58.3 smb
```

```bash
[DATA] max 1 task per 1 server, overall 1 task, 14344399 login tries (l:1/p:14344399), ~14344399 tries per task
[DATA] attacking smb://192.174.58.3:445/
[445][smb] host: 192.174.58.3   login: admin   password: password1
1 of 1 target successfully completed, 1 valid password found
```

![hydra](assets/image-20230215102856704.png)

> [!tip]
> La contraseña de *admin* es `password1`.

- Busca los *shares* de SMB utilizando las credenciales encontradas.

```bash
smbmap -u admin -p password1 -H 192.174.58.3
```

```bash
[+] Finding open SMB ports....
[+] User SMB session establishd on 192.174.58.3...
[+] IP: 192.174.58.3:445        Name: target-1                                          
   Disk     Permissions
   ----     -----------
   shawn    READ, WRITE
   nancy    READ ONLY
   admin    READ, WRITE
   IPC$     NO ACCESS
```

> [!tip]
> El *share* de solo lectura (*read-only*) es `nancy`.

```bash
smbclient -L 192.28.157.3 -U jane
# Usar la contraseña "abc123"
```

![](assets/image-20230215103352757.png)

```bash
smbclient //192.174.58.3/jane -U jane
```

```bash
smb: \> ls
  .      D  0  Tue Nov 27 19:25:12 2018
  ..     D  0  Tue Nov 27 19:25:12 2018
  admin  D  0  Tue Nov 27 19:25:12 2018
  logs   D  0  Tue Nov 27 19:25:12 2018
  flag   D  0  Tue Nov 27 19:25:12 2018
  1981084628 blocks of size 1024. 48016456 blocks available
smb: \> pwd
Current directory is \\192.174.58.3\jane\
```

![](assets/image-20230215103619604.png)

> [!tip]
> El *share* de *jane* no es navegable, pero existe.

```bash
smbclient //192.174.58.3/admin -U admin
# Usar la contraseña "password1"
```

```bash
smb: \> ls
smb: \> cd hidden
smb: \hidden\> ls
smb: \hidden\> get flag.tar.gz 
smb: \hidden\> exit

root@attackdefense:~# tar -xf flag.tar.gz 
root@attackdefense:~# cat flag
```

```bash
smb: \> cd secret
smb: \secret\> ls
  .     D   0  Tue Nov 27 13:36:13 2018
  ..    D   0  Tue Feb 14 21:58:47 2023
  flag  N  33  Tue Nov 27 13:36:13 2018
  1981084628 blocks of size 1024. 39614508 blocks available
  
smb: \secret\> get flag
getting file \secret\flag of size 33 as flag (32.2 KiloBytes/sec) (average 32.2 KiloBytes/sec)
smb: \secret\> exit

root@attackdefense:~# cat flag 
```

> [!success]- Revelar Flag: 🚩
> `2727069bc058053bd561ce372721c92e`

- Una [named pipe](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-wpo/4de75e21-36fd-440a-859b-75accc74487c) es una conexión lógica entre un cliente y un servidor que participan en una conexión SMB, similar a un puerto TCP abierto.
- Utiliza el módulo de Metasploit [`pipe_auditor`](https://www.rapid7.com/db/modules/auxiliary/scanner/smb/pipe_auditor) para enumerar las *named pipes*.

```bash
msfconsole
```

```bash
use auxiliary/scanner/smb/pipe_auditor 
set SMBUser admin
set SMBPass password1
set RHOSTS 192.174.58.3
exploit
```

```bash
[+] 192.174.58.3:139 - Pipes: \netlogon, \lsarpc, \samr, \eventlog, \InitShutdown, \ntsvcs, \srvsvc, \wkssvc
[*] 192.174.58.3: - Scanned 1 of 1 hosts (100% complete)
```

![Metasploit - pipe_auditor](assets/image-20230215105049826.png)

> [!tip]
> Las *named pipes* disponibles sobre SMB son `netlogon`, `lsarpc`, `samr`, `eventlog`, `InitShutdown`, `ntsvcs`, `srvsvc` y `wkssvc`.

- Lista el SID de los usuarios realizando *RID cycling*.

```bash
enum4linux -r -u "admin" -p "password1" 192.174.58.3
```

```bash
[+] Enumerating users using SID S-1-22-1 and logon username 'admin', password 'password1'
S-1-22-1-1000 Unix User\shawn (Local User)
S-1-22-1-1001 Unix User\jane (Local User)
S-1-22-1-1002 Unix User\nancy (Local User)
S-1-22-1-1003 Unix User\admin (Local User)
```

> [!tip]
> - El SID de `shawn` es `S-1-22-1-1000`
> - El SID de `jane` es `S-1-22-1-1001`
> - El SID de `nancy` es `S-1-22-1-1002`
> - El SID de `admin` es `S-1-22-1-1003`

---

