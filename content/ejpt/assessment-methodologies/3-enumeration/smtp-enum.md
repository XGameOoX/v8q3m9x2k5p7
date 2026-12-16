---
title: "Enumeración SMTP"
aliases:
  - "SMTP Enum"
  - "SMTP Enumeration"
  - "eJPT - Enumeración SMTP"
course: eJPT
module: "1. Assessment Methodologies & Auditing"
type: lab
tags:
  - ine/ejpt/enumeration
  - ine/ejpt/smtp
  - tipo/lab
lang: es
---

# 🔬 Enumeración SMTP

> **Navegación:** [Inicio](../../../README.md) › [eJPT](../../README.md) › [1. Metodologías de Evaluación y Auditoría](../README.md) › [Enumeración](../3-enumeration.md)

**`SMTP`** (**S**imple **M**ail **T**ransfer **P**rotocol) es un protocolo de comunicación utilizado para la *transmisión de correo electrónico*.

El puerto TCP predeterminado de SMTP es **`25`**.

```bash
sudo nmap -p25 -sV -sC -O <TARGET_IP>
```

## Lab 1

> [!example]- 🔬 [SMTP - Postfix Recon: Basics](https://www.attackdefense.com/challengedetails?cid=516)
> - IP objetivo: `192.63.243.3`
> - Enumeración de un servidor [Postfix](https://www.postfix.org/)

```bash
ip -br -c a
	eth1@if130369 UP 192.63.243.2/24
```

- La IP objetivo es `192.8.3.3`

```bash
nmap -sV -script banner 192.63.243.3
```

```bash
25/tcp open  smtp    Postfix smtpd
|_banner: 220 openmailbox.xyz ESMTP Postfix: Welcome to our mail server.
MAC Address: 02:42:C0:3F:F3:03 (Unknown)
Service Info: Host:  openmailbox.xyz
```

![](assets/image-20230413144437237.png)

> [!tip] Nombre y banner del servidor SMTP
> - Servidor: `Postfix`
> - Banner: `openmailbox.xyz ESMTP Postfix: Welcome to our mail server.`

- Obtener el hostname usando `nc` (`netcat`)

```bash
nc 192.63.243.3 25
```

```bash
220 openmailbox.xyz ESMTP Postfix: Welcome to our mail server.
```

> [!tip] Hostname del servidor SMTP
> El hostname del servidor SMTP es `openmailbox.xyz`.

- Comprobar si existen los usuarios `admin` y `commander`

```bash
nc 192.63.243.3 25
```

```bash
VRFY admin@openmailbox.xyz
	252 2.0.0 admin@openmailbox.xyz
# Sí, "admin" existe
```

```bash
VRFY commander@openmailbox.xyz
	550 5.1.1 <commander@openmailbox.xyz>: Recipient address rejected: User unknown in local recipient table
# No, "commander" no existe
```

- Comprobar los comandos y capacidades soportadas usando `telnet`

```bash
telnet 192.63.243.3 25
```

```bash
HELO attacker.xyz
	250 openmailbox.xyz
EHLO attacker.xyz
    250-openmailbox.xyz
    250-PIPELINING
    250-SIZE 10240000
    250-VRFY
    250-ETRN
    250-STARTTLS
    250-ENHANCEDSTATUSCODES
    250-8BITMIME
    250-DSN
    250 SMTPUTF8
```

> [!tip] Comandos y capacidades soportadas
> ![](assets/image-20230413145251626.png)

### [smtp-user-enum](https://pentestmonkey.net/tools/user-enumeration/smtp-user-enum)

> [!info] smtp-user-enum
> Herramienta para enumerar cuentas de usuario a nivel de sistema operativo a través del servicio SMTP.

- Usar **`smtp-user-enum`** para encontrar nombres de usuario comunes a partir de una wordlist especificada

```bash
smtp-user-enum -U /usr/share/commix/src/txt/usernames.txt -t 192.63.243.3
```

![smtp-user-enum](assets/image-20230413145845823.png)

> [!tip] Usuarios encontrados con `smtp-user-enum`
> Hay `8` usuarios presentes en el servidor a partir de la wordlist anterior:
>
> `admin`
>
> `administrator`
>
> `mail`
>
> `postmaster`
>
> `root`
>
> `sales`
>
> `support`
>
> `www-data`

- Usar `msfconsole` para encontrar nombres de usuario comunes a partir de una wordlist especificada

```bash
service postgresql start && msfconsole -q
```

```bash
search type:auxiliary name:smtp
use auxiliary/scanner/smtp/smtp_enum
options
set RHOSTS 192.63.243.3
exploit
```

```bash
[+] 192.63.243.3:25 - 192.63.243.3:25 Users found: , admin, administrator, backup, bin, daemon, games, gnats, irc, list, lp, mail, man, news, nobody, postmaster, proxy, sync, sys, uucp, www-data
```

> [!tip] Usuarios encontrados con Metasploit
> Hay `20` usuarios presentes en el servidor a partir de la wordlist `/usr/share/metasploit-framework/data/wordlists/unix_users.txt`.

![Metasploit - auxiliary/scanner/smtp/smtp_enum](assets/image-20230413151315318.png)

- Conectarse al servicio SMTP usando `telnet` y enviar un correo falso al usuario `root`.

```bash
telnet 192.63.243.3 25
```

```bash
HELO attacker.xyz
mail from: admin@attacker.xyz
rcpt to: root@openmailbox.xyz
data
Subject: Hello Root
Hello,
This is a fake mail sent using telnet command.
From admin
.
```

![telnet 192.63.243.3 25](assets/image-20230413151735850.png)

### [sendmail](https://www.postfix.org/sendmail.1.html)

- Enviar un correo falso al usuario `root` usando el comando **`sendemail`**

```bash
sendemail -f admin@attacker.xyz -t root@openmailbox.xyz -s 192.63.243.3 -u Fakemail -m "Hi root, a fake mail from admin" -o tls=no
```

![sendemail](assets/image-20230413151907909.png)

------

