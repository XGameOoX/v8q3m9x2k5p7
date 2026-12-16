---
title: "Google Dorks / Google Hacking (los 18 dorks más usados)"
source_video: "27 - Google Dorks  Google Hacking (Los 18 Dorks más usados).mp4"
duration: "00:14:36"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - reconocimiento
  - osint
  - google-dorks
  - hack4u
---

# Google Dorks / Google Hacking (los 18 dorks más usados)

El **Google Hacking** consiste en usar **operadores** (*dorks*) del buscador para filtrar resultados y hacer búsquedas avanzadas. Con ellos se encuentran documentos, archivos de configuración, listados de directorios o credenciales que una organización ha expuesto sin darse cuenta. Muchos incidentes reales empiezan por "tonterías" así: el atacante obtiene credenciales sin explotar ninguna vulnerabilidad.

## Objetivos de aprendizaje

- Usar los operadores `site:`, `filetype:`, `intext:`, `intitle:`, `inurl:` y `OR`.
- Extraer metadatos de documentos con `exiftool`.
- Generar dorks con **Pentest-Tools** y consultar la **Google Hacking Database** (Exploit-DB).
- Valorar el impacto de exponer archivos como `wp-config.php.txt`.

## Operadores básicos (⏱️ 00:00:31)

Buscar solo `tinder.com` devuelve muchos dominios que mencionan Tinder. Con operadores se acota:

| Dork | Efecto |
|---|---|
| `site:tinder.com` | Solo resultados de ese dominio (⏱️ 00:00:57). |
| `site:tinder.com filetype:txt` | Solo archivos `.txt` del dominio, como `robots.txt` (⏱️ 00:01:21). |
| `intext:tinder.com filetype:pdf` | PDF de cualquier sitio que mencionen `tinder.com` en el texto (⏱️ 00:02:22). |
| `site:*.tinder.com` | Subdominios indexados, como `policies.tinder.com` (⏱️ 00:09:03). |
| `intitle:login` / `inurl:login` | Palabra en el título o en la URL (⏱️ 00:08:10). |
| `A OR B` | Cualquiera de las condiciones (⏱️ 00:05:18). |

## Metadatos de documentos (⏱️ 00:03:09)

Los documentos ofimáticos y PDF suelen contener **metadatos**: autor, software o fechas.

```bash
wget "<url_del_pdf>"
exiftool documento.pdf
```

En el ejemplo aparece el **creador** del documento. Un nombre así puede llevar a un cargo relevante y a su correo. Suplantar a alguien con autoridad hace más creíble un phishing (⏱️ 00:03:37 – 00:04:03).

## Pentest-Tools: generador de dorks (⏱️ 00:04:03)

En `pentest-tools.com` → **Tools** → **Google Hacking**: introduces el dominio y eliges uno de los **18 dorks** predefinidos. Algunos de los que se prueban:

- **Publicly exposed documents**: `site:tinder.com ext:doc | ext:docx | ext:odt | ext:rtf | ext:sxw | ext:psw | ext:ppt | ext:pptx | ext:pps | ext:csv`… (⏱️ 00:04:50).
- **Directory listing vulnerabilities**: directorios que listan su contenido en lugar de devolver 403. Es crítico, por ejemplo, en `wp-content` de WordPress, porque revela temas y plugins (⏱️ 00:05:41 – 00:06:15).
- **Configuration files exposed**: `.conf`, `.cnf`, `.xml`… A veces contienen credenciales. En Tinder aparecen `robots.txt` y `sitemap.xml` (⏱️ 00:06:35).
- **SQL errors**, **login pages**, **phpinfo()**, **Pastebin/GitHub** (proyectos con secretos en commits antiguos), **subdominios**, **archivos de base de datos expuestos** (⏱️ 00:07:46 – 00:09:38).

> [!tip] sitemap.xml (⏱️ 00:07:00 – 00:07:46)
> Un `sitemap.xml` (o `.xml.gz`) expuesto revela la estructura de rutas de la web, como `/places/…` en Tinder. Es enumeración gratuita.

> [!note]
> Usar dorks es recolección de información pública. El problema legal llega con **lo que hagas** con lo encontrado (⏱️ 00:13:18).

## Exploit-DB y la Google Hacking Database (⏱️ 00:10:03)

**Exploit-DB** es un almacén de vulnerabilidades con su **código de explotación** (Python, PHP, Ruby…) para muchas plataformas. En el curso se usará desde consola con **searchsploit** (⏱️ 00:10:31).

La sección **Google Hacking Database (GHDB)** recopila dorks por categoría y tecnología. Por ejemplo, buscando "WordPress" (⏱️ 00:11:21):

```text
inurl:wp-config.php.txt
```

> [!important] wp-config.php (⏱️ 00:11:56 – 00:12:48)
> `wp-config.php` guarda en **texto claro** las credenciales de conexión a la base de datos de WordPress. Si pides el `.php`, el servidor lo interpreta y no ves su contenido (salvo con un LFI y un *wrapper* base64, que se verá en OWASP Top 10). Pero si un desarrollador dejó una **copia de seguridad** como `wp-config.php.txt` o `.bak`, el servidor la sirve como texto. En el vídeo, el dork devuelve archivos reales con usuario, contraseña y nombre de base de datos.

## Práctica Guiada (Manos a la Obra)

1. Busca en tu propio dominio, o en uno del scope:
   ```text
   site:<dominio>
   site:<dominio> filetype:pdf
   site:<dominio> ext:txt OR ext:xml OR ext:conf
   site:*.<dominio> -site:www.<dominio>
   ```
2. Descarga un PDF público de tu dominio y analiza sus metadatos:
   ```bash
   exiftool documento.pdf
   ```
3. Genera en Pentest-Tools los dorks de *directory listing* y *configuration files* para tu dominio.
4. Explora la GHDB de Exploit-DB filtrando por una tecnología que uses (WordPress, Apache…).
5. Si encuentras algo expuesto en tu dominio, retíralo y revisa los metadatos que publicas.

- [ ] Dorks básicos probados.
- [ ] Metadatos analizados con exiftool.
- [ ] Pentest-Tools y GHDB consultados.

## Preguntas de Repaso

> [!question]- ¿Qué es el Google Hacking?
> Usar operadores avanzados del buscador (dorks) para filtrar resultados y encontrar información expuesta de un objetivo.

> [!question]- ¿Qué diferencia hay entre `site:` e `intext:`?
> `site:` limita los resultados a un dominio. `intext:` busca páginas de cualquier dominio que contengan ese texto.

> [!question]- ¿Por qué interesan los metadatos de los documentos?
> Porque revelan autores, software y fechas, que sirven para identificar personas e infraestructura y para preparar ingeniería social.

> [!question]- ¿Qué es la Google Hacking Database?
> Una sección de Exploit-DB que recopila dorks clasificados por categoría y tecnología.

> [!question]- ¿Por qué es crítico un `wp-config.php.txt` expuesto?
> Porque el servidor lo sirve como texto plano y muestra las credenciales de la base de datos de WordPress.
