---
title: "Enumeración HTTP"
aliases:
  - "HTTP Enum"
  - "eJPT - Enumeración HTTP"
course: eJPT
module: "Assessment Methodologies"
type: lab
tags:
  - ine/ejpt/assessment-methodologies
  - ine/ejpt/enumeration
  - ine/ejpt/labs
  - tipo/lab
lang: es
---

# 🔬 Enumeración HTTP

> **Navegación:** [Inicio](../../../README.md) › [eJPT](../../README.md) › [1. Metodologías de Evaluación](../README.md) › [Enumeración](../3-enumeration.md)

**`HTTP`** (**H**yper **T**ext **T**ransfer **P**rotocol) es un protocolo de capa de aplicación de tipo *client-server* (cliente-servidor) utilizado para cargar páginas web mediante enlaces de hipertexto.

Una máquina cliente envía una petición (`request`) a un servidor (normalmente de un sitio web), el cual devuelve un mensaje de respuesta (`response`) al cliente.

El puerto por defecto de `HTTP` es **`80`** y el de `HTTPS` es **`443`**.

```bash
sudo nmap -p80 -sV -O <TARGET_IP>
```

## Laboratorio 1

> [!info] 🔬 [Windows Recon: IIS](https://attackdefense.com/challengedetails?cid=2311)
>
> - IP objetivo: `10.4.16.17`
> - Enumeración de un servidor HTTP `IIS` sin utilizar navegador web

```bash
nmap 10.4.16.17
	80/tcp   open  http
	135/tcp  open  msrpc
	139/tcp  open  netbios-ssn
	445/tcp  open  microsoft-ds
	3306/tcp open  mysql
	3389/tcp open  ms-wbt-server
```

```bash
nmap -sV -O 10.4.16.17
	80/tcp   open  http          Microsoft IIS httpd 10.0
	135/tcp  open  msrpc         Microsoft Windows RPC
	139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn
	445/tcp  open  microsoft-ds?
	3306/tcp open  mysql         MySQL (unauthorized)
	3389/tcp open  ms-wbt-server Microsoft Terminal Services
	No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
	TCP/IP fingerprint:
	OS:SCAN(V=7.91%E=4%D=2/16%OT=80%CT=1%CU=40432%PV=Y%DS=3%DC=I%G=Y%TM=63EE45E
	OS:B%P=x86_64-pc-linux-gnu)SEQ(SP=102%GCD=1%ISR=10B%TI=I%CI=I%II=I%SS=S%TS=
	OS:U)OPS(O1=M546NW8NNS%O2=M546NW8NNS%O3=M546NW8%O4=M546NW8NNS%O5=M546NW8NNS
	OS:%O6=M546NNS)WIN(W1=FFFF%W2=FFFF%W3=FFFF%W4=FFFF%W5=FFFF%W6=FF70)ECN(R=Y%
	OS:DF=Y%T=7F%W=FFFF%O=M546NW8NNS%CC=Y%Q=)T1(R=Y%DF=Y%T=7F%S=O%A=S+%F=AS%RD=
	OS:0%Q=)T2(R=Y%DF=Y%T=7F%W=0%S=Z%A=S%F=AR%O=%RD=0%Q=)T3(R=Y%DF=Y%T=7F%W=0%S
	OS:=Z%A=O%F=AR%O=%RD=0%Q=)T4(R=Y%DF=Y%T=7F%W=0%S=A%A=O%F=R%O=%RD=0%Q=)T5(R=
	OS:Y%DF=Y%T=7F%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)T6(R=Y%DF=Y%T=7F%W=0%S=A%A=O%F=
	OS:R%O=%RD=0%Q=)T7(R=Y%DF=Y%T=7F%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)U1(R=Y%DF=N%T
	OS:=7F%IPL=164%UN=0%RIPL=G%RID=G%RIPCK=G%RUCK=G%RUD=G)IE(R=Y%DFI=N%T=7F%CD=
	OS:Z)
	
	Network Distance: 3 hops
	Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
```

### [whatweb](https://github.com/urbanadventurer/WhatWeb)

```bash
whatweb 10.4.16.17
```

```bash
Ignoring eventmachine-1.3.0.dev.1 because its extensions are not built. Try: gem pristine eventmachine --version 1.3.0.dev.1
Ignoring fxruby-1.6.29 because its extensions are not built. Try: gem pristine fxruby --version 1.6.29
http://10.4.16.17 [302 Found] ASP_NET[4.0.30319], Cookies[ASP.NET_SessionId,Server], Country[RESERVED][ZZ], HTTPServer[Microsoft-IIS/10.0], HttpOnly[ASP.NET_SessionId], IP[10.4.16.17], Microsoft-IIS[10.0], RedirectLocation[/Default.aspx], Title[Object moved], X-Powered-By[ASP.NET], X-XSS-Protection[0]
http://10.4.16.17/Default.aspx [302 Found] ASP_NET[4.0.30319], Cookies[ASP.NET_SessionId,Server], Country[RESERVED][ZZ], HTTPServer[Microsoft-IIS/10.0], HttpOnly[ASP.NET_SessionId], IP[10.4.16.17], Microsoft-IIS[10.0], RedirectLocation[/Default.aspx], Title[Object moved], X-Powered-By[ASP.NET], X-XSS-Protection[0]
```

> [!tip] Nota clave
> - La versión del servidor IIS es `10.0`
> - La versión de ASP.NET es `4.0.30319`
> - La protección XSS está desactivada (`0`)
> - La página por defecto de la aplicación web objetivo es `/Default.aspx`

### [httpie](https://httpie.io/)

> **`httpie`**: herramienta CLI similar a cURL diseñada para ser más legible. Se ejecuta con **`http`**.

```bash
http 10.4.16.17
```

```bash
HTTP/1.1 302 Found
Cache-Control: private
Content-Length: 130
Content-Type: text/html; charset=utf-8
Date: Thu, 16 Feb 2023 15:11:59 GMT
Location: /Default.aspx
Server: Microsoft-IIS/10.0
Set-Cookie: ASP.NET_SessionId=ngl4kddnvb5g3dx0vol2j11q; path=/; HttpOnly; SameSite=Lax
Set-Cookie: Server=RE9UTkVUR09BVA==; path=/
X-AspNet-Version: 4.0.30319
X-Powered-By: ASP.NET
X-XSS-Protection: 0

<html><head><title>Object moved</title></head><body>
<h2>Object moved to <a href="/Default.aspx">here</a>.</h2>
</body></html>
```

### [dirb](https://www.kali.org/tools/dirb/)

> [**`dirb`**](https://dirb.sourceforge.net/about.html): escáner de contenido web. *Lanza un ataque basado en diccionario (`dictionary based attack`) contra un servidor web para buscar objetos web existentes y analizar la respuesta*. Incluye un conjunto de *wordlists* preconfiguradas.

- Intenta navegar a los directorios descubiertos para comprobar si el acceso está permitido.

```bash
dirb http://10.4.16.17
```

```bash
-----------------
DIRB v2.22
By The Dark Raver
-----------------

START_TIME: Thu Feb 16 20:49:36 2023
URL_BASE: http://10.4.16.17/
WORDLIST_FILES: /usr/share/dirb/wordlists/common.txt
# ^ wordlist por defecto
-----------------

GENERATED WORDS: 4612  

---- Scanning URL: http://10.4.16.17/ ----
==> DIRECTORY: http://10.4.16.17/app_themes/
==> DIRECTORY: http://10.4.16.17/aspnet_client/
==> DIRECTORY: http://10.4.16.17/configuration/
==> DIRECTORY: http://10.4.16.17/content/  
==> DIRECTORY: http://10.4.16.17/Content/  
==> DIRECTORY: http://10.4.16.17/downloads/
==> DIRECTORY: http://10.4.16.17/Downloads/
==> DIRECTORY: http://10.4.16.17/resources/
==> DIRECTORY: http://10.4.16.17/Resources/

---- Entering directory: http://10.4.16.17/app_themes/ ----
==> DIRECTORY: http://10.4.16.17/app_themes/default/
==> DIRECTORY: http://10.4.16.17/app_themes/Default/

---- Entering directory: http://10.4.16.17/aspnet_client/ ----
==> DIRECTORY: http://10.4.16.17/aspnet_client/system_web/ 
[...]
---- Entering directory: http://10.4.16.17/resources/ ----
==> DIRECTORY: http://10.4.16.17/resources/images/  
==> DIRECTORY: http://10.4.16.17/resources/Images/  

---- Entering directory: http://10.4.16.17/Resources/ ----
==> DIRECTORY: http://10.4.16.17/Resources/images/  
==> DIRECTORY: http://10.4.16.17/Resources/Images/  

---- Entering directory: http://10.4.16.17/app_themes/default/ ----
==> DIRECTORY: http://10.4.16.17/app_themes/default/images/
==> DIRECTORY: http://10.4.16.17/app_themes/default/Images/

---- Entering directory: http://10.4.16.17/app_themes/Default/ ----
==> DIRECTORY: http://10.4.16.17/app_themes/Default/images/
==> DIRECTORY: http://10.4.16.17/app_themes/Default/Images/
[...]
```

![dirb](assets/image-20230216163301365.png)

### [browsh](https://github.com/browsh-org/browsh)

> **`browsh`**: *navegador moderno, interactivo y en tiempo real basado en texto, renderizado en TTYs y navegadores*. Resulta útil cuando solo se dispone de línea de comandos o no hay un navegador gráfico instalado.

```bash
browsh --startup-url http://10.4.16.17/Default.aspx
```

![browsh](assets/image-20230216162630250.png)

![firefox](assets/image-20230216162709538.png)

> [!tip] Nota clave
> La aplicación objetivo es `WebGoat.net`.

## Laboratorio 2

> [!info] 🔬 [Windows Recon: IIS: Nmap Scripts](https://attackdefense.com/challengedetails?cid=2312)
>
> - IP objetivo: `10.4.21.207`
> - Enumeración de un servidor HTTP `IIS` utilizando scripts de `nmap`

- Usa el [script http-enum de nmap](https://nmap.org/nsedoc/scripts/http-enum.html) para descubrir y enumerar directorios del servidor web.

```bash
nmap 10.4.21.207
    PORT     STATE SERVICE
    80/tcp   open  http
    135/tcp  open  msrpc
    139/tcp  open  netbios-ssn
    445/tcp  open  microsoft-ds
    3306/tcp open  mysql
    3389/tcp open  ms-wbt-server
```

```bash
nmap --script=http-enum -sV -p80 10.4.21.207
```

```bash
80/tcp open  http    Microsoft IIS httpd 10.0
| http-enum: 
|   /content/: Potentially interesting folder
|   /downloads/: Potentially interesting folder
|_  /webdav/: Potentially interesting folder
|_http-server-header: Microsoft-IIS/10.0
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
```

![nmap http-enum](assets/image-20230216164545950.png)

> [!tip] Nota clave
> Los directorios potencialmente interesantes son `content`, `downloads` y `webdav`.

- Usa el [script http-headers de nmap](https://nmap.org/nsedoc/scripts/http-headers.html) para mostrar las cabeceras *HTTP* (*HTTP headers*).

```bash
nmap --script=http-headers -sV -p80 10.4.21.207
```

```bash
80/tcp open  http    Microsoft IIS httpd 10.0
| http-headers: 
|   Cache-Control: private
|   Content-Type: text/html; charset=utf-8
|   Location: /Default.aspx
|   Server: Microsoft-IIS/10.0
|   Set-Cookie: ASP.NET_SessionId=vepmic1tb4hcstgiqdkjj3iy; path=/; HttpOnly; SameSite=Lax
|   X-AspNet-Version: 4.0.30319
|   Set-Cookie: Server=RE9UTkVUR09BVA==; path=/
|   X-XSS-Protection: 0
|   X-Powered-By: ASP.NET
|   Date: Thu, 16 Feb 2023 15:48:53 GMT
|   Connection: close
|   Content-Length: 130
|   
|_  (Request type: GET)
|_http-server-header: Microsoft-IIS/10.0
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
```

![nmap http-headers](assets/image-20230216165342830.png)

> [!tip] Nota clave
> - La versión del servidor IIS es `10.0`
> - La versión de ASP.NET es `4.0.30319`
> - La protección XSS está desactivada (`0`)
> - La página por defecto de la aplicación web objetivo es `/Default.aspx`

- Usa el [script http-methods de nmap](https://nmap.org/nsedoc/scripts/http-methods.html) para identificar las *opciones/métodos* HTTP soportados.

```bash
nmap --script=http-methods --script-args http-methods.url-path=/webdav/ -p80 10.4.21.207
```

```bash
PORT   STATE SERVICE
80/tcp open  http
| http-methods: 
|   Supported Methods: OPTIONS TRACE GET HEAD POST COPY PROPFIND DELETE MOVE PROPPATCH MKCOL LOCK UNLOCK PUT
|   Potentially risky methods: TRACE COPY PROPFIND DELETE MOVE PROPPATCH MKCOL LOCK UNLOCK PUT
|_  Path tested: /webdav/
```

![nmap http-methods](assets/image-20230216165414851.png)

> [!tip] Nota clave
> Los métodos HTTP soportados enumerados son: `OPTIONS`, `TRACE`, `GET`, `HEAD`, `POST`, `COPY`, `PROPFIND`, `DELETE`, `MOVE`, `PROPPATCH`, `MKCOL`, `LOCK`, `UNLOCK` y `PUT`.

- Usa el [script http-webdav-scan de nmap](https://nmap.org/nsedoc/scripts/http-webdav-scan.html) para enumerar la instalación de WebDAV.

```bash
nmap --script=http-webdav-scan --script-args http-methods.url-path=/webdav/ -p80 10.4.21.207
```

```bash
80/tcp open  http
| http-webdav-scan: 
|   WebDAV type: Unknown
|   Server Type: Microsoft-IIS/10.0
|   Server Date: Thu, 16 Feb 2023 15:58:39 GMT
|   Public Options: OPTIONS, TRACE, GET, HEAD, POST, PROPFIND, PROPPATCH, MKCOL, PUT, DELETE, COPY, MOVE, LOCK, UNLOCK
|_  Allowed Methods: OPTIONS, TRACE, GET, HEAD, POST, COPY, PROPFIND, LOCK, UNLOCK
```

## Laboratorio 3

> [!info] 🔬 [Apache Recon: Dictionary Attack](https://attackdefense.com/challengedetails?cid=539)
>
> - IP objetivo: `192.199.232.3`
> - Enumeración de un servidor HTTP `Apache`

```bash
ip -br -c a
	eth1@if172533   UP   192.199.232.2/24 
```

```bash
nmap -sV -sC 192.199.232.3
```

```bash
80/tcp open  http    Apache httpd 2.4.18 ((Ubuntu))
|_http-server-header: Apache/2.4.18 (Ubuntu)
|_http-title: Apache2 Ubuntu Default Page: It works
MAC Address: 02:42:C0:C7:E8:03 (Unknown)
```

> [!tip] Nota clave
> La versión del servidor web en ejecución es `Apache httpd 2.4.18`.

```bash
curl 192.199.232.3 | more
# o
browsh --startup-url http://192.199.232.3
```

![curl](assets/image-20230216190539006.png)

![browsh](assets/image-20230216184659611.png)

> [!tip] Nota clave
> El servidor web en ejecución aloja la página `Apache2 Ubuntu Default page`.

- Realiza fuerza bruta (*brute force*) de directorios utilizando el módulo de Metasploit [`brute_dirs`](https://www.rapid7.com/db/modules/auxiliary/scanner/http/brute_dirs/). Usa también el módulo [robots_txt](https://www.rapid7.com/db/modules/auxiliary/scanner/http/robots_txt/) para detectar archivos `robots.txt` y analizar su contenido.

```bash
msfconsole
```

```bash
use auxiliary/scanner/http/brute_dirs
set RHOSTS 192.199.232.3
exploit
```

```bash
[*] Using code '404' as not found.
[+] Found http://192.199.232.3:80/dir/ 401
[+] Found http://192.199.232.3:80/poc/ 401
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

![Metasploit - brute_dirs](assets/image-20230216185459709.png)

> [!tip] Nota clave
> Se encontraron los directorios `dir` y `poc`.

```bash
use auxiliary/scanner/http/robots_txt
set RHOSTS 192.199.232.3
exploit
```

```bash
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
# No se encontró /robots.txt
```

### [curl](https://curl.se/)

> **`curl`**: *herramienta de línea de comandos y librería para transferir datos mediante URLs*.

```bash
curl http://192.199.232.3/dir
```

```html
<title>401 Unauthorized</title>
```

![curl dir](assets/image-20230216185912490.png)

```bash
curl -I http://192.199.232.3/dir
```

```bash
HTTP/1.1 401 Unauthorized
Date: Thu, 16 Feb 2023 18:00:56 GMT
Server: Apache/2.4.18 (Ubuntu)
WWW-Authenticate: Basic realm="private"
Content-Type: text/html; charset=iso-8859-1
```

> [!tip] Nota clave
> El directorio *dir* utiliza protección de autenticación `Basic` — [cabecera WWW-Authenticate](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/WWW-Authenticate).

```bash
curl http://192.199.232.3/poc
```

```html
<title>301 Moved Permanently</title>
```

![curl poc](assets/image-20230216190722430.png)

- Usa el módulo de Metasploit [`http_header`](https://www.rapid7.com/db/modules/auxiliary/scanner/http/http_header/) para identificar el mecanismo de protección del directorio *poc*.

```bash
msfconsole
```

```bash
use auxiliary/scanner/http/http_header 
set RHOSTS 192.199.232.3
set HTTP_METHOD GET
set TARGETURI /poc/
exploit
```

```bash
[+] 192.199.232.3:80     : CONTENT-TYPE: text/html; charset=iso-8859-1
[+] 192.199.232.3:80     : SERVER: Apache/2.4.18 (Ubuntu)
[+] 192.199.232.3:80     : WWW-AUTHENTICATE: Digest realm="Private", nonce="92BOH9X0BQA=373907c8c2a4e147272a81df61079fa305e185af", algorithm=MD5, qop="auth"
[+] 192.199.232.3:80     : detected 3 headers
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

> [!tip] Nota clave
> El directorio *poc* utiliza protección de autenticación `Digest`.

- Usa el módulo de Metasploit [`http_login`](https://www.rapid7.com/db/modules/auxiliary/scanner/http/http_login/) para probar la autenticación de usuarios HTTP.

```bash
echo -e "alice\nbob\n" > /tmp/users
# para crear la lista de usuarios "alice" y "bob"

msfconsole
```

```bash
use auxiliary/scanner/http/http_login 
set RHOSTS 192.199.232.3
set USER_FILE /tmp/users
set PASS_FILE /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt
set VERBOSE false
set AUTH_URI /dir/
exploit
```

```bash
[*] Attempting to login to http://192.199.232.3:80/dir/
[+] 192.199.232.3:80 - Success: 'bob:qwerty'
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

> [!tip] Nota clave
> Las credenciales del directorio *dir* son `bob:qwerty`.

```bash
curl -u bob:qwerty http://192.199.232.3/dir/
```

> [!success]- Revelar Flag - La flag del directorio dir es: 🚩
> `72af1d9471cfea41ac0ff3600b3702f6`
>
> ![curl -u](assets/image-20230216192605784.png)

```bash
msfconsole
```

```bash
use auxiliary/scanner/http/http_login 
set RHOSTS 192.199.232.3
set USER_FILE /tmp/users
set PASS_FILE /usr/share/metasploit-framework/data/wordlists/unix_passwords.txt
set VERBOSE false
set AUTH_URI /poc/
exploit
```

```bash
[*] Attempting to login to http://192.199.232.3:80/poc/
[+] 192.199.232.3:80 - Success: 'alice:password1'
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

> [!tip] Nota clave
> Las credenciales del directorio *poc* son `alice:password1`.

```bash
curl --digest -u alice:password1 http://192.199.232.3/poc/
```

> [!success]- Revelar Flag - La flag del directorio poc es: 🚩
> `0b6f98199bae51afc2f60578f923f8af`
>
> ![curl --digest -u](assets/image-20230216192643068.png)

## Laboratorio 4

> [!info] 🔬 [Apache Recon: Basics](https://www.attackdefense.com/challengedetails?cid=538)
>
> - IP objetivo: `192.157.222.3`
> - Enumeración de un servidor HTTP `Apache`

```bash
ip -br -c a
	eth1@if172533   UP   192.157.222.2/24 
```

```bash
nmap -sV -sC 192.157.222.3
```

```bash
80/tcp open  http    Apache httpd 2.4.18 ((Ubuntu))
|_http-server-header: Apache/2.4.18 (Ubuntu)
| http-robots.txt: 3 disallowed entries 
|_/cgi-bin/ Disallow: /junk/ /no-badbot-dir/
|_http-title: Apache2 Ubuntu Default Page: It works
```

> [!tip] Nota clave
> La versión del servidor web en ejecución es `Apache httpd 2.4.18`.

```bash
curl http://192.157.222.3
wget http://192.157.222.3
	cat index.html 
```

### [lynx](https://lynx.invisible-island.net/)

> **`lynx`** es un *navegador web en modo texto*.

```bash
lynx http://192.157.222.3
```

```bash
dirb http://192.157.222.3 /usr/share/metasploit-framework/data/wordlists/directory.txt
```

```bash
---- Scanning URL: http://192.157.222.3/ ----
+ http://192.157.222.3//data (CODE:301|SIZE:313)                                           
+ http://192.157.222.3//dir (CODE:301|SIZE:312)  
```

- Módulos de **Metasploit**

```bash
msfconsole -q
```

```bash
setg RHOSTS 192.157.222.3
setg RHOST 192.157.222.3

use auxiliary/scanner/http/http_version
run
	[+] 192.157.222.3:80 Apache/2.4.18 (Ubuntu)

use auxiliary/scanner/http/brute_dirs
run
    [+] Found http://192.157.222.3:80/dir/ 200
    [+] Found http://192.157.222.3:80/src/ 200
```

```bash
curl http://192.157.222.3/robots.txt
```

> [!success]- Revelar Flag - La flag del directorio poc es: 🚩
> `BadBot`
>
> ![](assets/image-20230417190948253.png)

------
