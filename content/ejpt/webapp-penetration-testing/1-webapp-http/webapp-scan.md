---
title: "Escaneo de Aplicaciones Web"
aliases:
  - "Web App Scanning"
  - "eJPT - Escaneo de Aplicaciones Web"
course: eJPT
module: "Pentesting de Aplicaciones Web"
type: lab
tags:
  - ine/ejpt/webapp
  - ine/ejpt/enumeration
  - ine/ejpt/labs
  - tipo/lab
lang: es
---

# 🔬 Escaneo de Aplicaciones Web

> **Navegación:** [Inicio](../../../README.md) › [eJPT](../../README.md) › [3. Pentesting de Aplicaciones Web](../README.md) › [Introducción al Pentesting de Aplicaciones Web](../1-webapp-http.md) › Escaneo de Aplicaciones Web

## Laboratorio 1 - [ZAProxy](https://www.zaproxy.org/)

> [!example]- Laboratorio: [Scanning Web Application with ZAProxy](https://attackdefense.com/challengedetails?cid=1888)
> - IP objetivo: `192.192.29.3`
> - Escanear e identificar una aplicación web vulnerable (bWAPP) con **ZAProxy**

```bash
ip -br -c a
	eth1@if203734  UP  192.192.29.2/24

nmap -sS -sV 192.192.29.3
```

- Inicia **`owasp-zap`** desde el menú de inicio
  - Usa **`Manual Explore`** e introduce la URL:
    - `http://192.192.29.3/`
  - Haz clic en **Launch Browser** para abrir la sesión del navegador con el ZAP HUD

![](assets/image-20230504161231898.png)

- Inicia sesión en la aplicación web con las credenciales `bee`:`bug`
  - Establece el nivel de seguridad en `low`

![](assets/image-20230504173337687.png)

- Prueba algunas vulnerabilidades de HTML Injection, SQL Injection u otros fallos desde la página `https://192.192.29.3/portal.php`

### ZAProxy

- Configura una sesión autenticada en ZAProxy

![](assets/image-20230504162052925.png)

![](assets/image-20230504162245625.png)

![](assets/image-20230504162342918.png)

- Activa el modo `Forced User mode`

![](assets/image-20230504162512403.png)

- Selecciona `Include in Context` sobre el sitio `https://192.192.29.3/` y confirma con **`OK`**

![](assets/image-20230504162721398.png)

- Ejecuta un ataque **`Spider`** sobre el sitio, selecciona el usuario `bee` e inicia el escaneo

![](assets/image-20230504162803069.png)

![196 URLs encontradas](assets/image-20230504162912742.png)

- Ejecuta un **`Active Scan`** sobre el sitio, selecciona el usuario `bee` e inicia el escaneo

![](assets/image-20230504163034249.png)

- En la pestaña `Alerts`, revisa las alertas de riesgo 🚩`High`

![](assets/image-20230504172932311.png)

- Navega a `https://192.192.29.3/htmli_stored.php`, inyecta el payload de **`XSS`** (**Cross-Site Scripting**) y envíalo con `Submit`
  - El payload XSS se ejecutará

![](assets/image-20230504173742160.png)

![](assets/image-20230504173751062.png)

- Mediante el `ZAP HUD`, se puede acceder a las alertas del sitio (*Site Alerts*). Cada vulnerabilidad se puede seleccionar y probar directamente a través de la URL

![](assets/image-20230504174218018.png)

![](assets/image-20230504174327973.png)

![](assets/image-20230504174441116.png)

- Prueba un ataque de SQL Injection abriendo este enlace:
  - `http://192.210.141.3/sqli_1.php?action=search&title=ZAP'+OR+'1'%3D'1'+--+`
  - Los registros de la tabla se volcarán en la página web

![](assets/image-20230504175036074.png)

## Laboratorio 2 - [Nikto](https://github.com/sullo/nikto)

> [!example]- Laboratorio: [Scanning Web Application with Nikto](https://attackdefense.com/challengedetails?cid=2128)
> - IP objetivo: `192.157.60.3`
> - Escanear e identificar vulnerabilidades en aplicaciones web (Mutillidae II) con **Nikto**
>   - LFI

```bash
ip -br -c a
	eth1@if203734  UP  192.157.60.2/24

nmap -sS -sV 192.157.60.3
```

- Abre el navegador y accede a:
  - `http://192.157.60.3/`

### Nikto

- En la terminal Bash, ejecuta **`nikto`** y guarda los resultados en un archivo

```bash
nikto -h http://192.157.60.3 -o niktoscan-192.157.60.3.txt
```

![nikto](assets/image-20230504182151396.png)

- Escanea la aplicación web objetivo en busca de vulnerabilidades de **L**ocal **F**ile **I**nclusion (**LFI**) copiando el enlace desde el navegador:
  - `http://192.157.60.3/index.php?page=arbitrary-file-inclusion.php`
  - Guarda la salida en un archivo `HTML`

```bash
nikto -h http://192.157.60.3/index.php?page=arbitrary-file-inclusion.php -Tuning 5 -o nikto.html -Format htm
```

![IDOR - LFI](assets/image-20230504182309267.png)

```
firefox nikto.html
```

![](assets/image-20230504183330574.png)

![LFI](assets/image-20230504183356515.png)

- *El complemento PHP-Nuke Rocket es vulnerable a **file traversal**, lo que permite a un atacante visualizar cualquier archivo en el host*
  - Visualiza el contenido del archivo `passwd` de la máquina objetivo:
  - `http://192.157.60.3/index.php/index.php?page=../../../../../../../../../../etc/passwd`

![](assets/image-20230504183457260.png)

------

