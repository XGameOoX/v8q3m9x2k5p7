---
title: "Enumeración"
aliases:
  - "Enumeration"
  - "eJPT - Enumeración"
course: eJPT
module: "1. Assessment Methodologies & Auditing"
type: note
tags:
  - ine/ejpt/enumeration
  - tipo/note
lang: es
---

# Enumeración

> **Navegación:** [Inicio](../../README.md) › [eJPT](../README.md) › [1. Metodologías de Evaluación y Auditoría](README.md)

> [!info] Prerrequisitos
> * Familiaridad básica con Linux y conceptos de redes
> * Footprinting y Escaneo

> [!abstract] Objetivos de aprendizaje
> * Propósito de la enumeración de servicios
> * Enumeración en servicios y protocolos comunes y poco comunes

> [!example]- Laboratorios de práctica (INE / PentesterAcademy)
> `requiere suscripción`
>
> * [SMB Servers Win Recon](https://attackdefense.com/listing?labtype=windows-recon&subtype=windows-recon-smb)
> * [SMB Servers Network Recon](https://attackdefense.com/listing?labtype=network-recon&subtype=recon-smb)
> * [FTP Servers Linux Recon](https://attackdefense.com/listing?labtype=linux-security-recon&subtype=recon-ftp)
> * [SSH Servers Network Recon](https://attackdefense.com/listing?labtype=network-recon&subtype=recon-ssh)
> * [IIS Servers Win Recon](https://attackdefense.com/listing?labtype=windows-recon&subtype=windows-recon-iis)
> * [Webservers Network Recon](https://attackdefense.com/listing?labtype=network-recon&subtype=recon-webserver)
> * [SQL Databases Linux Recon](https://attackdefense.com/listing?labtype=linux-security-recon&subtype=linux-security-recon-sqldbs)
> * [SQL Databases Network Recon](https://attackdefense.com/listing?labtype=network-recon&subtype=recon-sqldb)
> * [MSSQL Servers Win Recon](https://attackdefense.com/listing?labtype=windows-recon&subtype=windows-recon-mssql)

Un **servidor** es un programa informático o dispositivo que proporciona un **servicio** a otro programa informático y a su usuario, conocido también como **cliente**. Acepta y responde a solicitudes realizadas a través de una red. El término _servidor_ puede referirse a una máquina física, a una máquina virtual o al software que presta servicios de servidor.

Puede ejecutar distintos sistemas operativos como Windows Server, Linux Server o macOS Server.

Los servidores necesitan ser accedidos de forma remota por múltiples clientes, por lo que deben _abrir_ y aceptar conexiones en el _puerto_ de escucha del servicio.

Los fallos y vulnerabilidades en servicios con puertos abiertos pueden exponer el servidor completo ante los atacantes.

Consulta aquí el reconocimiento de los servicios más comunes:

* [`SMB`](3-enumeration/smb-enum.md)
* [`FTP`](3-enumeration/ftp-enum.md)
* [`SSH`](3-enumeration/ssh-enum.md)
* [`HTTP`](3-enumeration/http-enum.md)
* [`MYSQL`](3-enumeration/mysql-enum.md)
* [`SMTP`](3-enumeration/smtp-enum.md)

🗒️ La **enumeración** (_Enumeration_) es una fase crítica en un pentest, utilizada para identificar información sobre los activos dentro del alcance, descubriendo posibles vectores de ataque y vulnerabilidades.

![Puertos comunes - por Jeremy Stretch](assets/image-20230211104550784.png)

***
