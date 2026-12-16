---
title: "Introducción al Pentesting de Aplicaciones Web"
aliases:
  - "Intro to Web App Pentesting"
  - "eJPT - Introducción al Pentesting de Aplicaciones Web"
course: eJPT
module: "Pentesting de Aplicaciones Web"
type: note
tags:
  - ine/ejpt/webapp
  - ine/ejpt/enumeration
  - tipo/note
lang: es
---

# Introducción al Pentesting de Aplicaciones Web

> **Navegación:** [Inicio](../../README.md) › [eJPT](../README.md) › [3. Pentesting de Aplicaciones Web](README.md) › Introducción al Pentesting de Aplicaciones Web

> [!info] Prerrequisitos
> * Conceptos básicos de redes y ciberseguridad

> [!abstract] Objetivos de aprendizaje
> * Comprender los **protocolos web**
> * Realizar **enumeración de aplicaciones web**
> * Ejecutar ataques de **SQL Injection**, **XSS** y **fuerza bruta** (*brute-force*)

> [!example]- Laboratorios de práctica (INE / PentesterAcademy)
> `requiere suscripción`
>
> - [Web Application Basics](https://attackdefense.com/listing?labtype=webapp-web-app-basics&subtype=webapp-web-app-basics-getting-started)
> - [Web Apps Tools of Trade](https://attackdefense.com/listing?labtype=webapp-tools-of-trade&subtype=webapp-tools-of-trade-getting-started)

El **pentesting de aplicaciones web** es el proceso de identificar y explotar vulnerabilidades en aplicaciones web para evaluar su postura de seguridad.

## Web y [Protocolo HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)

> [!quote] Recursos relacionados
> Algunas notas sobre **Fundamentos de Aplicaciones Web** ya están cubiertas [aquí](../penetration-testing-prerequisites/web-applications.md) (del curso PTSv1).

> [!note] Nota
> **`HTTP`** (**H**yper**T**ext **T**ransfer **P**rotocol) es el protocolo utilizado para la comunicación entre servidores web y clientes, como los navegadores web.

Las características principales de **`HTTP`** son:

- Arquitectura Cliente-Servidor
- Protocolo sin estado (*Stateless Protocol*)
- Métodos de petición (*Request Methods*)
- Códigos de estado (*Status Codes*: `200`, `404`, `500`, etc.)
- [Cabeceras (*Headers*)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) (información adicional sobre la petición/respuesta)
- Cookies (almacenan información en el lado del cliente)
- Cifrado (`HTTPS`)

> [!tip] Nota clave
> [RFC 9110 - HTTP Semantics](https://httpwg.org/specs/rfc9110.html)

### [Métodos de Petición (*Request Methods*)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)

*HTTP define un conjunto de **métodos de petición** para indicar la acción que se desea realizar sobre un recurso determinado.* Las peticiones HTTP más comunes son:

`GET` - obtiene datos desde el servidor

`HEAD` - obtiene metadatos sobre un recurso desde el servidor

`POST` - envía datos al servidor

`PUT` - actualiza un recurso existente en el servidor

`DELETE` - elimina un recurso específico

`CONNECT` - establece un túnel hacia el servidor identificado por el recurso objetivo

`OPTIONS` - describe las opciones de comunicación disponibles para un recurso

`TRACE` - realiza una prueba de retorno de mensaje (*loop-back*) a lo largo de la ruta hacia el recurso

`PATCH` - aplica modificaciones parciales a un recurso

### [Códigos de Estado de Respuesta (*Response Status Codes*)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

*Los **códigos de estado de respuesta** HTTP indican si una petición `HTTP` específica se completó correctamente.* Se agrupan en cinco clases:

- `100-199` - Respuestas informativas
- `200-299` - Respuestas satisfactorias
- `300-399` - Mensajes de redirección
- `400-499` - Respuestas de error del cliente
- `500-599` - Respuestas de error del servidor

### [Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)

*Una **cookie** HTTP es un pequeño fragmento de datos que un servidor envía al navegador web del usuario. El navegador puede almacenar la cookie y enviarla de vuelta al mismo servidor en peticiones posteriores.* Las cookies se utilizan principalmente para:

- Gestión de sesiones (*Session management*)
- Personalización
- Seguimiento (*Tracking*)

### [HTTPS](https://developer.mozilla.org/en-US/docs/Glossary/HTTPS)

> [!note] Nota
> **`HTTPS`** (*HTTP Secure*) es la versión cifrada de `HTTP` que combina el protocolo *Transport Layer Security* (**`TLS`**) o *Secure Sockets Layer* (**`SSL`**) con el protocolo HTTP para proporcionar una comunicación segura.

Cuando un cliente se conecta a un sitio web con HTTPS habilitado, el servidor envía su **certificado** `SSL`/`TLS` al cliente. El cliente verifica el certificado para asegurarse de que ha sido emitido por una **autoridad de certificación de confianza** (*trusted certificate authority*) y de que es válido. Si el certificado es válido, el cliente y el servidor establecen una conexión segura utilizando una **clave de sesión** (*session key*) única.

> [!example] Aplicaciones web vulnerables para práctica
> Existen diversas aplicaciones web vulnerables diseñadas para realizar pruebas:
>
> - [Juice Shop - Instalación en Kali](https://www.kali.org/tools/juice-shop/)
> - [DVWA - Instalación en Kali](https://www.kali.org/tools/dvwa/)
> - [bWAPP](http://www.itsecgames.com/)
> - [Mutillidae II](https://github.com/webpwnized/mutillidae)
>
> Consulta los tutoriales de HackerSploit: [Web App Penetration Testing Tutorials](https://www.youtube.com/playlist?list=PLBf0hzazHTGO3EpGAs718LvLsiMIv9dSC)
>
> ```bash
> # bWAPP con Docker - por HackerSploit
> sudo docker pull hackersploit/bwapp-docker
> 
> sudo docker run -d -p 80:80 hackersploit/bwapp-docker
> # Abrir http://127.0.0.1/install.php
> 
> sudo docker container ls
> sudo docker container stop <CONTAINER_NAME>
> sudo docker container start <CONTAINER_NAME>
> ```

```bash
nmap -sV -p 80,443,3306 demossl.ine.local
```

## Escaneo y Enumeración

### Enumeración de Directorios - [Gobuster](https://github.com/OJ/gobuster)

[**`Gobuster`**](https://www.kali.org/tools/gobuster/) - *herramienta utilizada para realizar ataques de fuerza bruta (*brute-force*) contra URIs (incluyendo directorios y archivos) así como subdominios DNS.*

```bash
# Instalación en Kali Linux
sudo apt update && sudo apt install -y gobuster

# Instalación con Go
go install github.com/OJ/gobuster/v3@latest
```

### Enumeración de Directorios - [BurpSuite](https://portswigger.net/burp/documentation/desktop)

[**`BurpSuite`**](https://www.kali.org/tools/burpsuite/) - *plataforma integrada para realizar pruebas de seguridad en aplicaciones web.*

```bash
# Instalación en Kali Linux
sudo apt update && sudo apt install -y burpsuite
```

> [!example] Laboratorio práctico
> Consulta el [laboratorio de Enumeración HTTP](1-webapp-http/http-enum.md), que cubre técnicas de enumeración de métodos HTTP y directorios.

### Escaneo de Aplicaciones Web - [ZAProxy](https://www.zaproxy.org/)

[**`Zaproxy`**](https://www.kali.org/tools/zaproxy/) - *OWASP Zed Attack Proxy (**ZAP**) es una herramienta integrada de pentesting fácil de usar para detectar vulnerabilidades en aplicaciones web.*

```bash
# Instalación en Kali Linux
sudo apt update && sudo apt install -y zaproxy
```

### Escaneo de Aplicaciones Web - [Nikto](https://github.com/sullo/nikto)

[**`Nikto`**](https://www.kali.org/tools/nikto/) - *escáner modular de servidores web y CGI (*Common Gateway Interface*) escrito en Perl, que utiliza la librería LibWhisker de rfp para realizar comprobaciones rápidas de seguridad o recopilación de información.*

```bash
# Instalación en Kali Linux
sudo apt update && sudo apt install -y nikto
```

> [!example] Laboratorio práctico
> Consulta el [laboratorio de Escaneo de Aplicaciones Web](1-webapp-http/webapp-scan.md), que cubre técnicas de escaneo de aplicaciones web.

## Ataques

[**`SQLMap`**](https://www.kali.org/tools/sqlmap/) - *herramienta de pentesting open source que automatiza el proceso de detección y explotación de fallos de SQL Injection, así como la toma de control de servidores de bases de datos.*

```bash
# Instalación en Kali Linux
sudo apt update && sudo apt install -y sqlmap
```

[**`XSSer`**](https://www.kali.org/tools/xsser/) (*Cross-Site Scripter*) - *framework automático para detectar, explotar y reportar vulnerabilidades XSS en aplicaciones web.*

```bash
# Instalación en Kali Linux
sudo apt update && sudo apt install -y xsser
```

### SQLi

> [!note] Nota
> Los ataques de [**SQL Injection**](https://owasp.org/www-community/attacks/SQL_Injection) consisten en la inserción o «**inyección**» de una consulta `SQL` a través de los datos de entrada enviados desde el cliente hacia la aplicación, lo que permite a un atacante interferir en las consultas a la base de datos de la aplicación web vulnerable.

- [What is a SQLi? - PortSwigger](https://portswigger.net/web-security/sql-injection)

### XSS

> [!note] Nota
> Los ataques de **Cross-Site Scripting** ([**XSS**](https://owasp.org/www-community/attacks/xss/#)) son un tipo de inyección en la que se introducen scripts maliciosos en sitios web legítimos y de confianza, permitiendo a un atacante comprometer las interacciones de los usuarios con una aplicación vulnerable.

- [How does XSS Work? - PortSwigger](https://portswigger.net/web-security/cross-site-scripting)

> [!example] Laboratorio práctico
> Consulta el [laboratorio de Ataques a Aplicaciones Web](1-webapp-http/webapp-attacks.md), que cubre técnicas de ataque contra aplicaciones web.

------
