---
title: "Fundamentos de Burp Suite - Enumeración de Directorios"
aliases:
  - "Burp Suite Basics - Directory Enumeration"
  - "eJPT - Fundamentos de Burp Suite - Enumeración de Directorios"
course: eJPT
module: "Laboratorios de Prerrequisitos PTSv1"
type: lab
tags:
  - ine/ejpt/prerequisites
  - ine/ejpt/webapp
  - ine/ejpt/labs
  - tipo/lab
lang: es
---

# 🔬 Fundamentos de Burp Suite - Enumeración de Directorios

> **Navegación:** [Inicio](../../../README.md) › [eJPT](../../README.md) › [Preparación para el Examen - Laboratorios](../README.md) › [Laboratorios de Prerrequisitos PTSv1](README.md) › Fundamentos de Burp Suite - Enumeración de Directorios

La instancia con interfaz gráfica de Kali OS está alojada en la web de INE, donde:

* La aplicación web bWAPP es accesible en el dominio `demo.ine.local`.
  * Información sobre la aplicación web insegura bWAPP [aquí](http://www.itsecgames.com/index.htm).

> [!tip] Nota clave
> Otra aplicación web open source deliberadamente vulnerable es [Mutillidae II](https://github.com/webpwnized/mutillidae). INE proporciona otro laboratorio similar con Mutillidae II para probar y aprender Burp Suite.

_Objetivo_: Usar Burp Suite y explorar sus diferentes funcionalidades como Site Map, Proxy history, Scope, Repeater y un ataque básico de enumeración de directorios (*directory enumeration*) con Intruder.

_**Herramientas**_ utilizadas:

* **`Burp Suite`**
* Un navegador web
* Wordlist: `/usr/share/wordlists/dirb/common.txt`

* Comprueba si la máquina proporcionada es alcanzable:

```bash
ping demo.ine.local
```

* Escanea los puertos abiertos:

```bash
nmap demo.ine.local
```

![](assets/image-20220505162748923.png)

* Para un escaneo más avanzado:

```bash
nmap -sC -sV demo.ine.local
```

```bash
Starting Nmap 7.92 ( https://nmap.org ) at 2022-05-05 19:55 IST
Nmap scan report for demo.ine.local (192.79.113.3)
Host is up (0.0000080s latency).
Not shown: 998 closed tcp ports (reset)
PORT     STATE SERVICE VERSION
80/tcp   open  http    Apache httpd 2.4.7 ((Ubuntu))
| http-git: 
|   192.79.113.3:80/.git/
|     Git repository found!
|     Repository description: Unnamed repository; edit this file 'description' to name the...
|     Remotes:
|_      https://github.com/fermayo/hello-world-lamp.git
| http-cookie-flags: 
|   /: 
|     PHPSESSID: 
|_      httponly flag not set
| http-robots.txt: 5 disallowed entries 
|_/ /admin/ /documents/ /images/ /passwords/
| http-title: bWAPP - Login
|_Requested resource was login.php
|_http-server-header: Apache/2.4.7 (Ubuntu)
3306/tcp open  mysql   MySQL 5.5.47-0ubuntu0.14.04.1
| mysql-info: 
|   Protocol: 10
|   Version: 5.5.47-0ubuntu0.14.04.1
|   Thread ID: 10
|   Capabilities flags: 63487
|   Some Capabilities: ODBCClient, InteractiveClient, IgnoreSigpipes, SupportsCompression, DontAllowDatabaseTableColumn, LongColumnFlag, ConnectWithDatabase, Speaks41ProtocolOld, SupportsTransactions, FoundRows, LongPassword, SupportsLoadDataLocal, Support41Auth, Speaks41ProtocolNew, IgnoreSpaceBeforeParenthesis, SupportsMultipleStatments, SupportsMultipleResults, SupportsAuthPlugins
|   Status: Autocommit
|   Salt: AsA)Gjb.[aT`hhRB4|54
|_  Auth Plugin Name: mysql_native_password
MAC Address: 02:42:C0:4F:71:03 (Unknown)

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 6.74 seconds
```

Los puertos **80** (HTTP) y **3306** (MySQL) están abiertos.

## Burp Proxy

* Inicia BurpSuite desde la interfaz gráfica o mediante la terminal (`burpsuite`) y crea un proyecto temporal con la configuración predeterminada.
* Configura el listener del proxy en la ventana **Proxy - Options**.

![](assets/image-20220505163402028.png)

* Activa el modo de intercepción desde la ventana **Proxy - Intercept**.
  * Usa el navegador integrado de Burp o configura un navegador externo para usar el proxy de Burp (en este caso se utiliza el complemento FoxyProxy).

![](assets/image-20220505163603942.png)

![](assets/image-20220505163806935.png)

* Navega a `http://demo.ine.local/`
  * La página no carga porque la petición se redirige al listener del proxy de Burp.
  * Las pestañas **Proxy - Intercept** se resaltan en naranja. El proxy está esperando una acción.

![](assets/image-20220505164317595.png)

1. Opción **`Forward`** - reenvía la petición tal como está
2. Opción **`Drop`** - descarta la petición interceptada
3. Opción **`Action`** - permite manipular la petición

![](assets/image-20220505164637552.png)

* Al _reenviar_ (`Forward`) esta petición, se realizan otras peticiones `GET /portal.php HTTP/1.1` y `GET /login.php HTTP/1.1` hasta que se muestra la página web.

![](assets/image-20220505165141597.png)

* Desactiva el modo de intercepción haciendo clic en el botón **`Intercept is on`**; la página web cargará sin intercepciones.
* Como el proxy de Burp sigue habilitado en el navegador, todas las peticiones continúan registrándose en la pestaña **Proxy - HTTP history**.
  * Aparecen listadas otras peticiones de Firefox; usa la columna `Host` para ordenar la lista.

![](assets/image-20220505165607729.png)

## Burp Target

> [!abstract] Referencia
> _El_ [_site map_](https://portswigger.net/burp/documentation/desktop/tools/target/site-map) _agrega toda la información que Burp ha recopilado sobre las aplicaciones. Puedes filtrar y anotar esta información para facilitar su gestión, así como usar el site map para guiar tu flujo de pruebas._

* Se construye un site map cuando el proxy de Burp intercepta las peticiones; revísalo en la pestaña **Target - Site map**:
  * objetivos
  * lista de recursos
  * peticiones y respuestas de esos recursos

![](assets/image-20220505170254448.png)

* La aplicación web objetivo de interés puede configurarse en la pestaña **Target - Scope**.
  * Añade la URL al scope objetivo mediante el botón `Add` o haciendo clic derecho + la opción `Add to scope` en la lista del Site Map.

![](assets/image-20220505170530329.png)

![](assets/image-20220505170826304.png)

* _El tráfico de proxy fuera de alcance (out-of-scope) se desactiva_, de modo que las URLs con un prefijo distinto al del objetivo no se registran en el historial HTTP.

## Burp Intruder

* Burp Intruder se puede configurar para lanzar un ataque de _**Enumeración de Directorios** (Directory Enumeration)_.
  * Haz clic derecho sobre una petición en la pestaña HTTP history y envíala a Intruder (**`CTRL+I`**).
  * Los campos del objetivo ya están configurados.
  * Limpia las posiciones de payload con el botón **`Clear §`** en la pestaña **Intruder - Positions**, eliminando todos los marcadores `§` del payload.

![](assets/image-20220505171820792.png)

![](assets/image-20220505172048037.png)

* Modifica el payload definiendo una variable `§path§` con el botón **`Add §`**.
  * Esto hará que Intruder envíe peticiones GET a múltiples ubicaciones, proporcionadas a continuación mediante una wordlist.

![](assets/image-20220505172255558.png)

* Especifica la wordlist en la sección **Intruder - Payloads - Payload Options**:

  * BurpSuite Community Edition aplica limitación de velocidad (*time throttled*) en los ataques.
  * Introduce los siguientes elementos nuevos, algunas palabras conocidas (por ejemplo, del archivo _`http://demo.ine.local/robots.txt`_):

  > admin documents images passwords

  * Carga una wordlist con el botón `Load ...`: **/usr/share/wordlists/dirb/common.txt**

![](assets/image-20220505173104946.png)

![](assets/image-20220505173348357.png)

* Añade una regla en **Payload Processing**, en este caso anteponiendo una barra diagonal (**/**) a todos los recursos consultados.

![](assets/image-20220505173501579.png)

* Desmarca **`URL-encode ...`** en **Payload Encoding** para que Burp no codifique el payload (incluida la barra **/**).

![](assets/image-20220505173824170.png)

* En la sección **Intruder - Options - Redirection**, configura Intruder para _seguir siempre las redirecciones_.

![](assets/image-20220505174006012.png)

* Inicia el ataque con el botón **Start attack**; aparecerá una nueva ventana con el progreso y los resultados del ataque.
  * Ordena la lista por `Status`.
  * Para las _entradas de robots.txt_ hay 2 peticiones/respuestas debido a la redirección.
    * Respuesta 1 = `HTTP/1.1 301 Moved Permanently`
  * Se puede hacer doble clic en cada entrada para ver el resultado en una ventana separada.

![](assets/image-20220505174322498.png)

## Burp Repeater

* Selecciona el payload `/passwords` y envíalo a Repeater (**`CTRL+R`**) para manipular la petición.
  * Mientras tanto, el ataque de Intruder se puede detener cerrando su ventana.
* Pulsa **`Send`** en Repeater y usa el botón `Follow redirection` para obtener el código de estado _200 OK_.

![](assets/image-20220505175126725.png)

![](assets/image-20220505175259794.png)

* Haz clic derecho sobre el cuerpo de la respuesta (*Response body*) y copia su URL con el botón `Show response in browser`.

![](assets/image-20220505175545852.png)

* Pega la URL copiada en el navegador y revisa la respuesta:

![](assets/image-20220505175719019.png)

![](assets/image-20220505175733249.png)

* Desde Repeater, envía una petición para obtener `wp-config.bak`

![](assets/image-20220505180049477.png)

* Las peticiones enviadas en Repeater pueden _navegarse_ hacia atrás y hacia adelante con los botones de flecha.

![](assets/image-20220505180230170.png)

> [!success] ¡Laboratorio completado!
