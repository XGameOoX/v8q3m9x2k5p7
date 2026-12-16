---
title: "Ataques a Sistemas/Hosts (System/Host Based Attacks)"
aliases:
  - "System/Host Based Attacks"
  - "Ataques a Sistemas/Hosts"
  - "eJPT - System/Host Based Attacks"
course: eJPT
module: "2. Host & Network Penetration Testing"
type: note
tags:
  - ine/ejpt/host-network/system-attacks
  - tipo/note
lang: es
---

# Ataques a Sistemas/Hosts (System/Host Based Attacks)

[eJPT - PTSv2](../README.md) / [2. Host & Network Penetration Testing](README.md) / **Ataques a Sistemas/Hosts**

> [!info] ⚡ Prerrequisitos
> * Familiaridad básica con Linux y Windows.
> * Familiaridad básica con TCP y UDP.

> [!abstract] 📕 Objetivos de aprendizaje
> * Comprender, identificar y explotar **vulnerabilidades de Windows y Linux**.
> * Realizar **privilege escalation**.
> * Identificar y explotar **vulnerabilidades del sistema de archivos**.
> * Comprender el **almacenamiento de credenciales** y el **volcado de hashes de contraseñas** (*password hashes dumping*).

> [!example]- 🔬 Lista de laboratorios - PentesterAcademy/INE Labs
> `requiere suscripción`
>
> - [IIS Service Win Exploitation](https://attackdefense.com/listing?labtype=windows-service-exploitation&subtype=windows-service-exploitation-iis)
> - [SMB Service Win Exploitation](https://attackdefense.com/listing?labtype=windows-service-exploitation&subtype=windows-service-exploitation-smb)
> - [RDP Service Win Exploitation](https://attackdefense.com/listing?labtype=windows-service-exploitation&subtype=windows-service-exploitation-rdp)
> - [WINRM Service Win Exploitation](https://attackdefense.com/listing?labtype=windows-service-exploitation&subtype=windows-service-exploitation-winrm)
> - [Basic Windows Privesc](https://attackdefense.com/listing?labtype=windows-priv-esc&subtype=windows-priv-esc-basic)
> - [UAC Bypass Win Privesc](https://attackdefense.com/listing?labtype=advanced-priv-esc-windows&subtype=advanced-priv-esc-windows-uac-bypass)
> - [Win Post Exploitation with Metasploit](https://attackdefense.com/listing?labtype=windows-post-exploitation&subtype=windows-post-exploitation-metasploit)
> - [Linux Exploitation](https://attackdefense.com/listing?labtype=linux-security-exploitation&subtype=linux-security-exploitation-getting-started)
> - [Basic Linux Privesc](https://attackdefense.com/listing?labtype=linux-security-priv-esc&subtype=linux-security-priv-esc-basic)
> - [Password Cracking Linux Exploitation](https://attackdefense.com/listing?labtype=linux-security-exploitation&subtype=linux-security-exploitation-password-cracking)

> [!note] 🗒️ Definición
> Los **ataques basados en sistemas o hosts** (*System or Host based attacks*) son ataques dirigidos a sistemas o hosts específicos. Consisten en *explotar vulnerabilidades dentro de los sistemas operativos Windows y Linux* que se ejecutan en servidores (internos), estaciones de trabajo, portátiles, etc.

- Durante un pentesting, los ataques basados en hosts se aplican después de obtener acceso a la red objetivo.
- Se enfocan en explotar vulnerabilidades inherentes al sistema operativo objetivo.
- Implican comprender el sistema operativo objetivo y sus errores de configuración para preparar un ataque que consista en explotar vulnerabilidades, realizar privilege escalation local, llevar a cabo password cracking y movimiento lateral (*lateral movement*), etc.

Accede a la sección específica de ataques por sistema operativo para profundizar en cada tema:

- 👉 [🪟 Ataques a Windows](1-system-attack/windows-attacks.md)
- 👉 [🐧 Ataques a Linux](1-system-attack/linux-attacks.md)
