---
title: "Enumeración HTTP"
aliases:
  - "HTTP Enumeration"
  - "eJPT - Enumeración HTTP"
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

# 🔬 Enumeración HTTP

> **Navegación:** [Inicio](../../../README.md) › [eJPT](../../README.md) › [3. Pentesting de Aplicaciones Web](../README.md) › [Introducción al Pentesting de Aplicaciones Web](../1-webapp-http.md) › Enumeración HTTP

## Laboratorio 1 - Enumeración de Métodos

> [!example] Laboratorio: [HTTP Method Enumeration](https://attackdefense.com/challengedetailsnoauth?cid=1802)
> - IP objetivo: `192.41.48.3`
> - Credenciales: `john`:`password`

```bash
ip -br -c a
	eth1@if193355  UP  192.41.48.2/24 
```

- Abre el navegador y accede a:
  - `http://192.41.48.3/login.php`

- Consulta el **código fuente** (*View Source code*) de la página de inicio de sesión y verifica el método `POST`

![](assets/image-20230503193434893.png)

- Inicia sesión con las credenciales proporcionadas
- Sigue los enlaces restantes:
  - `http://192.41.48.3/post.php`
  - `http://192.41.48.3/index.php`

### Dirb

- Enumera directorios ocultos utilizando [**`dirb`**](https://www.kali.org/tools/dirb/)

```bash
dirb http://192.41.48.3
```

![dirb http://192.41.48.3](assets/image-20230503193742374.png)

> [!tip] Nota clave
> Los directorios ocultos son `css`, `img`, `js`, `mail`, `uploads` y `vendor`.

### Curl

- Utiliza **`curl`** para enviar distintas peticiones HTTP

```bash
# GET
curl -X GET 192.41.48.3

# HEAD
curl -I 192.41.48.3

# OPTIONS
curl -X OPTIONS 192.41.48.3 -v

# POST
curl -X POST 192.41.48.3

# PUT
curl -X PUT 192.41.48.3
```

![](assets/image-20230503194859978.png)

- Utiliza **`curl`** para interactuar con `login.php` y `post.php`

```bash
curl -X OPTIONS 192.41.48.3/post.php -v
	Allow: GET,POST,HEAD,OPTIONS

curl -X OPTIONS 192.41.48.3/login.php -v
	Allow: GET,POST,HEAD,OPTIONS

curl -X POST 192.41.48.3/login.php -d "name=john&password=password" -v
```

![POST](assets/image-20230503195235445.png)

- Interactúa con el directorio `uploads`

```bash
curl -X OPTIONS 192.41.48.3/uploads/ -v
```

![](assets/image-20230503195647655.png)

> [!tip] Nota clave
> El módulo `WebDAV` está habilitado en el servidor Apache y permite la subida de archivos mediante el método `PUT`.

- Sube un archivo mediante el método **`PUT`**

```bash
echo "Hello Hackers" > hello.txt

curl 192.41.48.3/uploads/ --upload-file hello.txt
```

![http://192.41.48.3/uploads/hello.txt](assets/image-20230503195951821.png)

```bash
curl -X DELETE 192.41.48.3/uploads/hello.txt -v
```

### BurpSuite

> [!example] Laboratorio relacionado
> Consulta el [laboratorio de fundamentos de BurpSuite aquí](../../exam-preparation-labs/p.t.-prerequisites-labs/burp-suite-basics.md).

- La IP objetivo ha cambiado a `192.83.140.3`
- Utiliza [**`BurpSuite`**](https://portswigger.net/burp) para interactuar con la página web activando el plugin `FoxyProxy` en Firefox y abriendo BurpSuite con la intercepción del Proxy activada (*Proxy intercept on*).
- Captura la página principal y envíala a `Repeater`
- Utiliza las distintas opciones para enviar **peticiones** y revisar la **respuesta**.

![](assets/image-20230504132553928.png)

![](assets/image-20230504132902967.png)

- Intenta iniciar sesión en la página web, intercepta la petición y envíala a `Repeater`
- Envía una petición `POST` a `login.php` con credenciales válidas

![](assets/image-20230504133444982.png)

- Intenta subir un archivo a `/uploads/`

![](assets/image-20230504133626514.png)

![](assets/image-20230504133907192.png)

------

## Laboratorio 2 - Enumeración de Directorios

### [Gobuster](https://github.com/OJ/gobuster)

> [!example] Laboratorio: [Directory Enumeration with Gobuster](https://.attackdefense.com/challengedetails?cid=1882)
> - IP objetivo: `192.185.38.3`
> - Enumerar una aplicación web vulnerable **Multillidae II**

```bash
ip -br -c a
	eth1@if203734  UP  192.185.38.2/24

nmap -sS -sV 192.185.38.2
```

- Abre el navegador y accede a:
  - `http://192.185.38.3/`

![](assets/image-20230504135323480.png)

- Utiliza **`gobuster`** para enumerar directorios, ignorando los códigos de estado `403` y `404`

```bash
gobuster dir -u http://192.185.38.3 -w /usr/share/wordlists/dirb/common.txt -b 403,404
```

![gobuster](assets/image-20230504135749412.png)

- Escanea para encontrar extensiones de archivo específicas y archivos interesantes

```bash
gobuster dir -u http://192.185.38.3 -w /usr/share/wordlists/dirb/common.txt -b 403,404 -x .php,.xml,.txt -r

# -u = URL objetivo
# -w = wordlist
# -b = lista negra de códigos de estado
# -x = extensiones a buscar
# -r = seguir redirecciones
```

![](assets/image-20230504140051930.png)

```bash
gobuster dir -u http://192.185.38.3/data -w /usr/share/wordlists/dirb/common.txt -b 403,404 -x .php,.xml,.txt -r
```

![](assets/image-20230504140129200.png)

- Revisa el archivo `xml`:
  - `http://192.185.38.3/data/accounts.xml`

![accounts.xml](assets/image-20230504140341853.png)

### Burp Suite

> [!example] Laboratorio: [Directory Enumeration with Burp Suite](https://attackdefense.com/challengedetails?cid=1886)
> - IP objetivo: `192.221.162.3`
> - Enumerar una aplicación web vulnerable **Multillidae II**

```bash
ip -br -c a
	eth1@if203734  UP  192.221.162.2/24

nmap -sS -sV 192.221.162.3
```

- Abre el navegador y accede a:
  - `http://192.221.162.3/`
  - Activa el plugin `FoxyProxy`
- Inicia `BurpSuite` (configura *User options/Display/Look* en *Darcula* y reinicia BurpSuite)
  - Intercepta la petición de la página principal y envíala a `Intruder`
  - **`Intruder`** - configura la IP `HOST` objetivo y el `PORT`
  - Configura **`Payload Positions`**:
    - Pulsa `Clear §`
    - Añade `§name§` en la petición `GET`
  - **`Payloads - Options`** - añade una lista de cadenas y carga la wordlist `/usr/share/wordlists/dirb/common.txt`
  - Pulsa **`Start Attack`** y revisa el código de estado

![](assets/image-20230504141116943.png)

![](assets/image-20230504141534109.png)

![](assets/image-20230504141924267.png)

![](assets/image-20230504142015220.png)

- Navega a `http://192.221.162.3/passwords/accounts.txt`

![](assets/image-20230504142127386.png)

------
