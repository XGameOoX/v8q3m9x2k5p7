---
title: "Identificación de las tecnologías en una página web"
source_video: "24 - Identificación de las tecnologías en una página web.mp4"
duration: "00:12:13"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - reconocimiento
  - whatweb
  - wappalyzer
  - hack4u
---

# Identificación de las tecnologías en una página web

Las **tecnologías** de una web son los lenguajes y herramientas con los que se desarrolla y mantiene: HTML, CSS, JavaScript, *frameworks*, librerías, bases de datos y **gestores de contenido (CMS)** como WordPress, Drupal, Joomla o Moodle. Para un atacante esta información vale oro: indica a qué se enfrenta y qué herramientas usar a continuación. Por ejemplo, **WPScan** si es WordPress o **JoomScan** si es Joomla. En esta lección se cambia de objetivo a **Xiaomi** (programa de HackerOne) y se analiza `miwifi.com`, que está en su scope.

## Objetivos de aprendizaje

- Identificar el servidor web, las librerías y el CMS con **WhatWeb**, **Wappalyzer** y **BuiltWith**.
- Detectar versiones antiguas y buscar sus vulnerabilidades conocidas.
- Adquirir el hábito de investigar cada tecnología desconocida.

## WhatWeb (⏱️ 00:02:12)

Herramienta de consola que detecta las tecnologías, el CMS, los correos presentes en la página y, a veces, **fugas de información** (*information leakage*), como IP privadas en cabeceras (⏱️ 00:02:31 – 00:02:54).

```bash
whatweb https://miwifi.com
```

Hallazgos en `miwifi.com` (⏱️ 00:03:16 – 00:03:39):

- **HTTPServer: Tengine**.
- **jQuery 1.5.1**.
- Campo *Email* con falsos positivos (nombres de imágenes como `...@2x.png`).

> [!note]
> Recolectar información pública de una web no es ilegal. Aun así, trabaja con dominios del scope de tu programa.

## Investiga todo (⏱️ 00:03:39)

> [!important]
> Ante cualquier tecnología que no conozcas, **búscala**, y de forma recursiva: si la definición menciona algo que tampoco conoces (por ejemplo, el árbol DOM), búscalo también. Mejor en inglés (⏱️ 00:04:06 – 00:06:08).

- **Tengine**: servidor web creado por Taobao, basado en **Nginx**.
- **Nginx**: servidor web que también funciona como proxy inverso, balanceador de carga, proxy de correo y caché HTTP. Software libre con licencia BSD de dos cláusulas (⏱️ 00:04:29).
- **jQuery**: librería JavaScript que simplifica la manipulación del DOM, los eventos, las animaciones y AJAX (⏱️ 00:05:36).

## Versiones antiguas = posibles vulnerabilidades (⏱️ 00:05:13)

Una versión antigua en producción suele ser propensa a vulnerabilidades. La última versión de jQuery en el momento del vídeo era la 3.6.1, y la web usa la **1.5.1** (⏱️ 00:06:08 – 00:06:32).

Al buscar `jquery 1.5.1 vulnerabilities` aparece **security.snyk.io** con (⏱️ 00:07:00):

- Varios **XSS** (*Cross-Site Scripting*).
- **Prototype Pollution**.

> [!tip]
> Estas vulnerabilidades de jQuery antiguo son muy comunes y deben aparecer en el **informe**. Sin embargo, su explotación es poco directa, así que en la práctica su impacto suele ser limitado (⏱️ 00:07:28).

## Wappalyzer (⏱️ 00:07:52)

Extensión para Firefox (y LibreWolf) y Chrome. Muestra lo mismo que WhatWeb pero en el navegador. En `miwifi.com`:

- *JavaScript libraries*: jQuery 1.5.1.
- *Web servers*: Tengine.
- *Analytics*: Baidu Analytics.

Instalación: busca "Wappalyzer Firefox add-on" o "Wappalyzer Chrome" y pulsa **Agregar** (⏱️ 00:08:45).

## BuiltWith (⏱️ 00:09:20)

En `builtwith.com`, introduce el dominio y pulsa **Lookup**. El informe es mucho más extenso:

- Tengine, desarrollado por el equipo de Taobao y basado en Nginx (⏱️ 00:10:07).
- **CDN** (*Content Delivery Network*) verificada, con Amazon de por medio. Una CDN es una red de servidores con copias de los datos repartidas en varios puntos para maximizar el ancho de banda hacia los clientes (⏱️ 00:10:30).
- DNSSEC, Alibaba, China Telecom, Slack.
- Herramientas de estadísticas de uso: sistema operativo, navegador y dispositivo del visitante (⏱️ 00:11:03).

> [!note]
> El instructor usa sobre todo **WhatWeb** y **Wappalyzer**. BuiltWith, menos.

## Práctica Guiada (Manos a la Obra)

1. Analiza un dominio del scope de tu programa:
   ```bash
   whatweb <dominio>
   ```
2. Anota el servidor web, las librerías con versión y el CMS si aparece.
3. Instala Wappalyzer y compara sus resultados con los de WhatWeb.
4. Busca en BuiltWith el mismo dominio y anota algo que no hayan detectado las otras dos herramientas.
5. Para cada versión detectada, busca `<tecnología> <versión> vulnerabilities` y apunta los CVE o avisos.

- [ ] WhatWeb ejecutado.
- [ ] Wappalyzer instalado y comparado.
- [ ] BuiltWith consultado.
- [ ] Vulnerabilidades conocidas de las versiones anotadas.

## Preguntas de Repaso

> [!question]- ¿Por qué es importante identificar el CMS de una web?
> Porque determina el siguiente paso: herramientas específicas como WPScan para WordPress o JoomScan para Joomla, y vulnerabilidades típicas de ese CMS.

> [!question]- ¿Qué información puede revelar WhatWeb además de las tecnologías?
> Correos de la página y fugas de información, como IP privadas en cabeceras.

> [!question]- ¿Qué implica encontrar jQuery 1.5.1 en producción?
> Que es una versión muy antigua con XSS y Prototype Pollution conocidos. Hay que reportarla, aunque su explotación no sea directa.

> [!question]- ¿Qué es Tengine?
> Un servidor web creado por Taobao y basado en Nginx.

> [!question]- ¿Qué tres herramientas se ven para identificar tecnologías?
> WhatWeb (consola), Wappalyzer (extensión del navegador) y BuiltWith (web).
