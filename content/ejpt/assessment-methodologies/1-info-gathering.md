---
title: "Recopilación de Información"
aliases:
  - "Information Gathering"
  - "eJPT - Recopilación de Información"
course: eJPT
module: "1. Assessment Methodologies & Auditing"
type: note
tags:
  - ine/ejpt/assessment-methodologies
  - tipo/note
lang: es
---

# Recopilación de Información

> **Navegación:** [Inicio](../../README.md) › [eJPT](../README.md) › [1. Metodologías de Evaluación y Auditoría](README.md)

> [!info] Prerrequisitos
> * Familiaridad básica con Linux
> * Familiaridad básica con tecnologías web

> [!abstract] Objetivos de aprendizaje
> * Diferencias entre recopilación de información **activa** y **pasiva**
> * Realizar recopilación de información pasiva y activa con diversas herramientas y recursos

🗒️ La **recopilación de información** (_**Reconnaissance**_) es la etapa inicial de cualquier prueba de penetración y una de las fases más importantes.

* Consiste en obtener la mayor cantidad de información posible sobre un individuo, sitio web, empresa o sistema objetivo.
* Cuanta más información tenga un pentester sobre un **objetivo** (_target_), más exitosas y sencillas serán las fases posteriores del pentest. Esto también depende del **alcance** (_scope_) de la prueba de penetración.
* `Ej. 1` - Pentest sobre un sitio web: tecnología web, vulnerabilidades, dirección IP del servidor de alojamiento.
* `Ej. 2` - Pentest sobre activos expuestos a Internet y algunos sistemas internos, donde pueden existir más vectores de ataque:
  * obtener acceso a la red interna a través del servidor web expuesto públicamente (un **vector de acceso**)
  * durante la fase de recopilación de información, conocer más sobre los empleados de la empresa (nombres, direcciones de correo electrónico, credenciales) para obtener información valiosa (útil para explotación o acceso inicial) mediante ataques de phishing o archivos adjuntos maliciosos por correo electrónico (otro **vector de acceso**)

## Introducción a la Recopilación de Información Pasiva

🗒️ La [**recopilación de información pasiva**](1-info-gathering.md#recopilación-de-información-pasiva) consiste en _obtener la mayor cantidad de datos posible sin interactuar activamente con el objetivo_.

* El pentester utiliza lo que está disponible públicamente en Internet.
* `Ej.` - Sitio web: utilizar información y recursos accesibles públicamente de ese sitio web en particular, a través del navegador, la dirección IP pública del servidor web que aloja el sitio, etc.

### ¿Qué información pasiva se recopila?

* Direcciones IP, DNS, nombres de dominio y titularidad del dominio
* Direcciones de correo electrónico, perfiles en redes sociales
* Tecnologías web, subdominios

## Introducción a la Recopilación de Información Activa

🗒️ La [**recopilación de información activa**](1-info-gathering.md#recopilación-de-información-activa) consiste en _obtener la mayor cantidad de información posible interactuando activamente con el objetivo_.

> [!warning] Advertencia
> ***Se requiere autorización previa para realizar recopilación de información activa.***

* El objetivo tendrá constancia de la actividad del atacante.
* `Ej.` - Sitio web: ejecutar un escaneo de puertos sobre la dirección IP del servidor web (hallada durante la recopilación pasiva) usando la herramienta **`nmap`** para identificar los puertos abiertos y los servicios en ejecución. Identificar vulnerabilidades explotables en esos servicios y, en consecuencia, acceder al servidor web.

### ¿Qué información activa se recopila?

* Puertos abiertos, red interna e infraestructura de la organización
* Información de enumeración del objetivo

### Código de conducta

> [!tip] Nota clave
> Extraído de [The Pentester's Code of Conduct - por Sherri Davidoff](https://www.lmgsecurity.com/the-pentesters-code-of-conduct-rules-that-keep-everyone-safe/)
>
> * **Conoce tu alcance (_scope_).**
> * **No excedas tu alcance.**
> * **Asume la responsabilidad.**
> * **Solo haz hacking bajo un contrato firmado.**
> * **Verifica tus objetivos** con suficiente antelación al inicio del proyecto y ten la lista por escrito.
> * **Realiza un trabajo exhaustivo y completo.**
> * **Toma notas cuidadosas.**
> * **Sube tus evidencias a un repositorio central** tan pronto como sea posible.
> * **Conoce a tu cliente.**
> * **Comunícate** con tus compañeros de equipo, tu cliente y tus gestores de proyecto.
> * **Conoce tus limitaciones y no las superes.**
> * **Trata a todos los demás con respeto.**
> * **Reconoce tus errores.**
> * **Incluye tus mejores sugerencias de solución al reportar un problema.**
> * **Busca primero en Google y luego pregunta.**
> * **Comparte tu conocimiento.**
> * **Por encima de todo, aplica el sentido común.**

> [!note] Dominio de práctica
> 🚩🔬 Se utilizará el dominio [zonetransfer.me](https://digi.ninja/projects/zonetransferme.php) con fines de entrenamiento y ejemplos.

***

## Recopilación de Información Pasiva

### Reconocimiento Web y Footprinting

🗒️ El **footprinting** es similar al reconocimiento, pero enfocado en recopilar información más relevante y estructurada sobre un objetivo específico.

| ¿Qué buscar en un sitio web?        |
| ----------------------------------- |
| Direcciones IP del servidor web     |
| Directorios ocultos                 |
| Nombres y correos electrónicos      |
| Números de teléfono                 |
| Direcciones físicas                 |
| Tecnologías web                     |

**`Ej.`** - Reconocimiento pasivo sobre [hackersploit.org](https://hackersploit.org/):

> Comando **`host`**

```bash
host hackersploit.org
    hackersploit.org has address 188.114.97.7
    hackersploit.org has address 188.114.96.7
    hackersploit.org has IPv6 address 2a06:98c1:3121::7
    hackersploit.org has IPv6 address 2a06:98c1:3120::7
    hackersploit.org mail is handled by 0 _dc-mx.2c2a3526b376.hackersploit.org.
```

* Se encontraron 2 direcciones IP: el sitio web está detrás de un proxy de Cloudflare.
  * Consulta también el [reporte de DNSLytics](https://dnslytics.com/domain/hackersploit.org).
* Enlaces a redes sociales al pie de la página principal:

![](assets/image-20221115212013574.png)

> Archivo **`robots.txt`** - [https://hackersploit.org/robots.txt](https://hackersploit.org/robots.txt)

* Evita que los motores de búsqueda indexen determinadas rutas mediante la directiva "Disallow", que permite al propietario indicar qué archivo o carpeta no debe indexarse.
* **`/wp-content`** indica que el sitio web utiliza WordPress.

![hackersploit.org/robots.txt](assets/image-20221115212251374.png)

> Archivo **`sitemap.xml`** - [https://hackersploit.org/sitemap.xml](https://hackersploit.org/sitemap.xml)

* Se utiliza para ofrecer a los motores de búsqueda una forma organizada de indexar el sitio web.
* Lista de páginas del sitio, categorías, autor, etc.

![hackersploit.org/sitemap.xml](assets/image-20221115215549993.png)

> Complementos de navegador para **footprinting de tecnologías web**:

* [Wappalyzer](https://www.wappalyzer.com/) - identifica el stack tecnológico del sitio web.

![Ejemplo de Wappalyzer](assets/image-20221115215931204.png)

> Comando [**`whatweb`**](https://github.com/urbanadventurer/WhatWeb)

![whatweb hackersploit.org](assets/image-20221115220428770.png)

> Descargar el sitio web completo, por ejemplo para analizar el código fuente:

* [HTTrack](https://www.httrack.com/)

```bash
sudo apt install httrack
# Abrir desde el menú de inicio "WebHTTrack Website Copier", iniciando la instancia web
```

![Copiador de sitios web HTTrack](assets/image-20221115220852909.png)

### Enumeración Whois

Las consultas [**Whois**](https://g.co/kgs/YizQVp) se utilizan para identificar información sobre un dominio específico.

* Fecha de registro, propietario, registrador, dirección de correo del propietario, etc.
* **`WHOIS`** _es un protocolo de consulta y respuesta ampliamente utilizado para consultar bases de datos que almacenan los usuarios registrados o asignatarios de un recurso de Internet, como un nombre de dominio, un bloque de direcciones IP o un sistema autónomo, aunque también se emplea para una gama más amplia de información._ - [Whois - Wikipedia](https://en.wikipedia.org/wiki/WHOIS)

> Comando **`whois`**

![whois hackersploit.org](assets/image-20221115222123640.png)

![whois 172.64.32.93](assets/image-20221115223033163.png)

* Sitio [**who.is**](https://who.is/whois/hackersploit.org)
* Sitio [**domaintools.com**](https://whois.domaintools.com/hackersploit.org)

![Ejemplo de domaintools.com](assets/image-20221115222704909.png)

### Footprinting Web con Netcraft

> [**Netcraft**](https://www.netcraft.com/internet-data-mining/) _ofrece servicios de seguridad en Internet para múltiples casos de uso, incluyendo detección y mitigación de ciberdelitos, pruebas de aplicaciones y escaneo PCI._

* Consolida información obtenida con otras herramientas y la presenta en un formato fácil de leer.

**`Ej.`** - [Netcraft - Hackersploit.org](https://sitereport.netcraft.com/?url=https://hackersploit.org) - revisa la información necesaria para el pentest:

* Contexto general (_Background_)
* Red: dirección IP del dominio, Nameserver, registrador del dominio, delegación IP
* Certificado SSL/TLS: emisor, validez, transparencia, vulnerabilidades
* Historial de alojamiento (_Hosting History_)
* Rastreadores web (_Web Trackers_)
* Tecnología del sitio: del lado del servidor (_Server-Side_), del lado del cliente (_Client-Side_), frameworks, etc.

![Ejemplo de sitereport.netcraft.com](assets/image-20221115224036510.png)

### Reconocimiento DNS

🗒️ El **reconocimiento DNS** (_DNS Recon_) se utiliza para _identificar los registros DNS asociados a un dominio_, como el registro A, la dirección IP o la IP del servidor de correo.

> Herramienta [**`dnsrecon`**](https://github.com/darkoperator/dnsrecon) - script en Python que permite realizar enumeración de registros NS/DNS, consultas de registros, fuerza bruta de subdominios, etc.

![dnsrecon --help](assets/image-20221126162221715.png)

```bash
dnsrecon -d hackersploit.org
# Responde con las direcciones de los NameServers (NS)
# Registro A - dirección IPv4 del sitio web
# Registro AAAA - direcciones IPv6
# Registro MX - dirección del servidor de correo
# Registro TXT - verificación de dominio/sitio u otros valores (SPF ...)
```

![dnsrecon -d hackersploit.org](assets/image-20221126162431648.png)

![dnsrecon -d zonetransfer.me](assets/image-20221126162754153.png)

> Sitio [**dnsdumpster.com**](https://dnsdumpster.com/)

* Descubre hosts relacionados con un dominio.
* Mapea el dominio en un gráfico de imagen `.png` o en un archivo `.xlsx`.

![Ejemplo de dnsdumpster.com](assets/image-20221126170656955.png)

![Exportación de dnsdumpster.com](assets/image-20221126171001737.png)

![Mapa de dominio de zonetransfer.me desde dnsdumpster.com](assets/image-20230118233326703.png)

### WAF

> Detección de **W**eb **A**pplication **F**irewall (**`WAF`**) con [**`wafw00f`**](https://github.com/EnableSecurity/wafw00f).

Realiza lo siguiente:

* _Envía una petición HTTP normal y analiza la respuesta; esto permite identificar varias soluciones WAF._
* _Si no tiene éxito, envía una serie de peticiones HTTP (potencialmente maliciosas) y usa lógica sencilla para deducir qué WAF es._
* _Si tampoco tiene éxito, analiza las respuestas recibidas previamente y aplica otro algoritmo sencillo para estimar si un WAF o solución de seguridad está respondiendo activamente a nuestros ataques._

![wafw00f -h](assets/image-20221126175203304.png)

```bash
wafw00f -l
# Lista todos los WAF que es capaz de detectar
```

![wafw00f -l](assets/image-20221126175346664.png)

![wafw00f hackersploit.org](assets/image-20221126175427482.png)

![wafw00f hackertube.net](assets/image-20221126175530960.png)

```bash
# Opción -a
wafw00f hackertube.net -a
wafw00f zonetransfer.me -a
```

![wafw00f hackertube.net -a](assets/image-20221126175831387.png)

![wafw00f zonetransfer.me -a](assets/image-20221126175930959.png)

* Esto se probaría definitivamente durante la fase de _recopilación de información activa_ mediante un escaneo de puertos sobre la dirección IP del servidor web.

### Enumeración de Subdominios con Sublist3r

Para identificar los subdominios de un dominio específico de forma pasiva, se pueden utilizar **recursos y bases de datos disponibles públicamente**.

> Herramienta [**`sublist3r`**](https://github.com/aboul3la/Sublist3r) - herramienta en Python que enumera subdominios de sitios web utilizando OSINT (**O**pen-**S**ource **Int**elligence).

* Este ejemplo NO es enumeración activa, sino pasiva (utiliza recursos públicos disponibles).
* Enumera subdominios mediante motores de búsqueda (Google, Yahoo, Bing...) y otras herramientas (Netcraft, VirusTotal, DNSdumpster, ReverseDNS, ThreatCrowd).

![sublist3r -h](assets/image-20221126181132532.png)

```bash
sudo apt install sublist3r

sublist3r -d hackersploit.com
sublist3r -d hackersploit.com -e google,yahoo
sublist3r -d hackersploit.com -o hs_sub_enum.txt
# Busca subdominios de hackersploit.com y guarda los resultados en un archivo de texto
```

![sublist3r -d ine.com](assets/image-20221126190544117.png)

### Google Dorks

🗒️ **Google Dorking** / Google Hacking se utiliza para identificar información pública pertinente a un objetivo.

* Filtros de búsqueda para subdominios específicos, archivos, etc., usando [google.com](https://www.google.com/).
* Primero intenta buscar directamente el dominio específico y revisa si aparece información útil.

!["ine.com" en Google Search](assets/image-20221129205552223.png)

> **`site:`**

* Limita todos los resultados al dominio/sitio específico.
* Muestra subdominios pertenecientes a ese dominio.

!["site:ine.com" en Google Search](assets/image-20230117171129629.png)

!["site:ine.com employees" búsqueda estándar en Google](assets/image-20230117173818457.png)

> **`inurl:`**

* Busca resultados específicos dentro del título o la URL del sitio web.
* **`Ej.`** - `inurl:admin`, etc.

!["site:ine.com inurl:forum" en Google Search](assets/image-20230117171241409.png)

> **`site:*.site.com`**

* Muestra **subdominios** (indexados por Google) de un dominio en particular.
* Por lo general son subdominios expuestos.
  * A veces son subdominios expuestos de forma no intencionada.

!["site:\*.ine.com" en Google Search](assets/image-20230117172425752.png)

> **`intitle:`**

* Limita los resultados a subdominios que contienen una palabra específica en el título del sitio.

!["site:\*.ine.com intitle:forum" en Google Search](assets/image-20230117172953025.png)

> **`filetype:`**

* Limita los resultados a un tipo de archivo concreto en la URL.
* Hace que la consulta de búsqueda sea más específica.

!["site:\*.ine.com filetype:pdf" en Google Search](assets/image-20230117173421370.png)

> **`intitle:index of`**

* Busca sitios con **directory listing** (listado de directorios) habilitado buscando _**index of**_.
* Vulnerabilidad o mala configuración común en servidores web (contraria a las buenas prácticas de seguridad).
* El _directory listing_ permite a los usuarios ver el contenido del directorio.

!["intitle:index of" en Google Search](assets/image-20230117174445549.png)

> **`cache:`**

* Muestra la versión en caché del sitio web.

!["cache:ine.com" en Google Search](assets/image-20230117174639735.png)

> * Otros ejemplos de Google dorking:
>   * **`inurl:auth_user_file.txt`**
>   * **`inurl:passwd.txt`**
>   * **`inurl:wp-config.bak`**

[**Google Hacking Database - exploit-db.com**](https://www.exploit-db.com/google-hacking-database)

* Úsala para buscar Dorks por categoría con el fin de encontrar archivos potencialmente expuestos o sin protección.

![Google Hacking Database - exploit-db.com](assets/image-20230117183211722.png)

[**Wayback Machine**](https://archive.org/web/)

* Archivo digital mantenido por Internet Archive.
* Captura instantáneas (_snapshots_) de páginas web a lo largo del tiempo.
* Permite consultar versiones anteriores de sitios web.
* En versiones antiguas de los sitios web puede haber **información sensible** filtrada de gran utilidad.

![ine.com en Wayback Machine](assets/image-20230117180911030.png)

![01.09.2012 - ine.com en Wayback Machine](assets/image-20230117181058309.png)

### Recolección de Correos Electrónicos (Email Harvesting)

> Herramienta [**`theHarvester`**](https://github.com/laramies/theHarvester) - herramienta open source en Python que realiza recopilación OSINT para ayudar a determinar la superficie de exposición externa de un dominio.

* Se utiliza para enumerar correos electrónicos (nombres, IPs, URLs, subdominios) pertenecientes a un dominio objetivo usando **recursos y bases de datos disponibles públicamente**.
* Consulta el repositorio de GitHub para más información sobre recopilación [Pasiva](https://github.com/laramies/theHarvester#passive), [Activa](https://github.com/laramies/theHarvester#active) e [Instalación](https://github.com/laramies/theHarvester/wiki/Installation).
* En este caso la herramienta se utiliza para _Email Harvesting_.

![theHarvester -h](assets/image-20230117185341402.png)

```bash
# Preinstalado en Kali Linux.
theHarvester -d hackersploit.org
theHarvester -d hackersploit.org -b dnsdumpster,duckduckgo,crtsh
# Encuentra algunos subdominios
```

![theHarvester -d hackersploit.org](assets/image-20230117185637805.png)

![theHarvester -d hackersploit.org -b dnsdumpster,duckduckgo,crtsh](assets/image-20230117185933279.png)

```bash
theHarvester -d zonetransfer.me -b all
```

![theHarvester -d zonetransfer.me -b all](assets/image-20230117190350307.png)

* _Los correos electrónicos podrían utilizarse para enviar mensajes de phishing con archivos adjuntos maliciosos durante un ataque._

### Bases de Datos de Contraseñas Filtradas

Las contraseñas de correos o cuentas pueden encontrarse y utilizarse potencialmente en un **ataque de password spraying** (_password spray attack_): probar las contraseñas descubiertas para autenticarse en muchos otros servicios (_esto no forma parte de la recopilación de información pasiva_).

* Se pueden consultar bases de datos en línea de contraseñas filtradas, generalmente provenientes de brechas de datos de sitios web que contienen credenciales de usuarios.

> Sitio [**haveibeenpwned.com**](https://haveibeenpwned.com/) por [Troy Hunt](https://www.troyhunt.com/)

* Seguro, confiable y sin necesidad de registro.
* Introduce el correo electrónico del objetivo encontrado para comprobar si aparece en brechas de datos.
* En correos más antiguos existe una mayor probabilidad de encontrar brechas de datos.

![haveibeenpwned.com - limpio](assets/image-20230117192114283.png)

![haveibeenpwned.com - comprometido](assets/image-20230117192336443.png)

***

## Recopilación de Información Activa

### Transferencias de Zona DNS (DNS Zone Transfers)

> [!note] Nota
> Consulta mis apuntes básicos de teoría DNS [aquí](../penetration-testing-prerequisites/networking.md#dns).

> [!tip] Nota clave
> Puedes encontrar explicaciones más detalladas sobre DNS en el [Cloudflare Learning Center](https://www.cloudflare.com/learning/dns/what-is-dns/).

> [!example]- Laboratorios de práctica (INE / PentesterAcademy)
> `requiere suscripción`
>
> * [DNS Network Pentesting Labs](https://attackdefense.com/listing?labtype=network-pentesting\&subtype=network-pentesting-dns)

* Tipos más comunes de registros DNS:

| Tipo de Registro | Descripción                                                                           |
| :--------------: | ------------------------------------------------------------------------------------- |
|      **A**       | Almacena/resuelve la dirección IPv4 de un dominio/hostname                            |
|     **AAAA**     | Almacena/resuelve la dirección IPv6 de un dominio/hostname                            |
|    **CNAME**     | Se utiliza para alias de dominio; redirige un dominio/subdominio a otro dominio       |
|      **MX**      | Resuelve un dominio hacia un servidor de correo                                       |
|     **TXT**      | Se utiliza para notas de texto administrativas, frecuentemente para seguridad de correo |
|      **NS**      | Referencia al servidor de nombres (_Name Server_) del dominio                         |
|     **SOA**      | Almacena información administrativa sobre un dominio (autoridad del dominio)          |
|    **HINFO**     | Información del host                                                                  |
|     **SRV**      | Registros de servicios específicos                                                    |
|     **PTR**      | Resuelve una dirección IP a un hostname (búsquedas inversas o _reverse lookups_)      |

🗒️ _Enumerar registros DNS_ de un dominio específico se realiza mediante un procedimiento conocido como **DNS Interrogation**.

* Consiste en sondear un servidor DNS para obtener registros e información adicional (dirección IP del dominio, subdominios, direcciones de servidores de correo, etc.).

Para obtener más registros de un servidor DNS respecto a un dominio en particular, las **transferencias de zona DNS** (_DNS Zone Transfers_) pueden resultar muy útiles:

* Una **transferencia de zona** (_zone transfer_) ocurre cuando un administrador de sistemas necesita _copiar o transferir archivos de zona_ (que contienen los registros del dominio) de un servidor DNS a otro.
* _Esta funcionalidad puede ser abusada por atacantes si queda mal configurada, permitiéndoles copiar el archivo de zona desde el DNS primario hacia otro servidor DNS._
* Puede ofrecer a los pentesters una visión completa de la arquitectura de red de una organización y revelar direcciones de red internas.

Una dirección IP puede mapearse a un nombre de dominio local (o externo) específico usando el archivo **`/etc/hosts`**:

```bash
# Antes del DNS, el S.O. utilizaba el archivo hosts para la resolución DNS:
sudo nano /etc/hosts
    127.0.0.1       localhost
    127.0.1.1       kali

    # The following lines are desirable for IPv6 capable hosts
    ::1     localhost ip6-localhost ip6-loopback
    ff02::1 ip6-allnodes
    ff02::2 ip6-allrouters
    
    # DIRECCIÓN IP    # Nombres de Dominio
```

* **`Ej.`** - Se puede utilizar [**`ZoneTransfer.me`**](https://digi.ninja/projects/zonetransferme.php) con fines educativos.

**Reconocimiento pasivo** [aquí](1-info-gathering.md#reconocimiento-dns) - utilizando `dnsdumpster.com`, `dnsrecon`

```bash
[-] DNSSEC is not configured for zonetransfer.me
[*] 	 SOA nsztm1.digi.ninja 81.4.108.41
[*] 	 NS nsztm1.digi.ninja 81.4.108.41
[*] 	 Bind Version for 81.4.108.41 secret"
[*] 	 NS nsztm2.digi.ninja 34.225.33.2
[*] 	 Bind Version for 34.225.33.2 you"
[*] 	 MX ASPMX4.GOOGLEMAIL.COM 142.251.8.27
[*] 	 MX ASPMX5.GOOGLEMAIL.COM 173.194.202.26
[*] 	 MX ALT2.ASPMX.L.GOOGLE.COM 74.125.200.27
[*] 	 MX ASPMX3.GOOGLEMAIL.COM 74.125.200.26
[*] 	 MX ALT1.ASPMX.L.GOOGLE.COM 142.250.150.26
[*] 	 MX ASPMX2.GOOGLEMAIL.COM 142.250.150.27
[*] 	 MX ASPMX.L.GOOGLE.COM 108.177.119.27
[*] 	 MX ASPMX4.GOOGLEMAIL.COM 2404:6800:4008:c15::1b
[*] 	 MX ASPMX5.GOOGLEMAIL.COM 2607:f8b0:400e:c00::1b
[*] 	 MX ALT2.ASPMX.L.GOOGLE.COM 2404:6800:4003:c00::1b
[*] 	 MX ASPMX3.GOOGLEMAIL.COM 2404:6800:4003:c00::1a
[*] 	 MX ALT1.ASPMX.L.GOOGLE.COM 2a00:1450:4010:c1c::1a
[*] 	 MX ASPMX2.GOOGLEMAIL.COM 2a00:1450:4010:c1c::1b
[*] 	 MX ASPMX.L.GOOGLE.COM 2a00:1450:4013:c07::1a
[*] 	 A zonetransfer.me 5.196.105.14
[*] 	 TXT zonetransfer.me google-site-verification=tyP28J7JAUHA9fw2sHXMgcCC0I6XBmmoVi04VlMewxA
[*] Enumerating SRV Records
[+] 	 SRV _sip._tcp.zonetransfer.me www.zonetransfer.me 5.196.105.14 5060
```

**Reconocimiento activo**

> Herramienta [**`dnsenum`**](https://www.kali.org/tools/dnsenum/) - script multihilo en Perl para enumerar información DNS de un dominio y descubrir bloques IP no contiguos.

* Enumera registros DNS públicos.
* Realiza transferencias de zona DNS automáticas.
* Realiza fuerza bruta DNS sobre subdominios.

![dnsenum --help](assets/image-20230118234549826.png)

* Los dos servidores de nombres (_name servers_) de ZoneTransfer.me son **`nsztm1.digi.ninja`** y **`nsztm2.digi.ninja`**.
  * La funcionalidad de transferencia de zona DNS debe estar habilitada en los Name Servers.
  * Identifica subdominios y direcciones IP internas a partir de los resultados de la transferencia de zona.

_Revisa los comentarios a continuación_

```bash
dnsenum zonetransfer.me

    dnsenum VERSION:1.2.6
    -----   zonetransfer.me   -----

	# RECONOCIMIENTO PASIVO
    Host s addresses:
    __________________
    zonetransfer.me.        	5	IN	A	5.196.105.14
	# ^^ Dirección IP del servidor web ^^
	
    Name Servers:
    ______________
    nsztm2.digi.ninja.      	5	IN	A	34.225.33.2
    nsztm1.digi.ninja.      	5	IN	A	81.4.108.41

    Mail (MX) Servers:
    ___________________
    ALT2.ASPMX.L.GOOGLE.COM.	5	IN	A	74.125.200.27
    ASPMX4.GOOGLEMAIL.COM.  	5	IN	A	142.251.8.26
    ASPMX.L.GOOGLE.COM.     	5	IN	A	108.177.119.27
    ASPMX2.GOOGLEMAIL.COM.  	5	IN	A	142.250.150.27
    ALT1.ASPMX.L.GOOGLE.COM.	5	IN	A	142.250.150.26
    ASPMX3.GOOGLEMAIL.COM.  	5	IN	A	74.125.200.27
    ASPMX5.GOOGLEMAIL.COM.  	5	IN	A	173.194.202.26

	# RECONOCIMIENTO ACTIVO
    Trying Zone Transfers and getting Bind Versions:
    _________________________________________________
    Trying Zone Transfer for zonetransfer.me on nsztm1.digi.ninja ...
    # Devuelve todos los registros almacenados en el NS nsztm1.digi.ninja
    # Intenta acceder a los que resulten interesantes
    
    zonetransfer.me.	7200	IN	SOA	nsztm1.digi.ninja. robin.digi.ninja. 2019100801 172800 900 1209600 3600
    zonetransfer.me.	300	IN	HINFO	"Casio fx-700G" "Windows XP"
    zonetransfer.me.	301	IN	TXT	"google-site-verification=tyP28J7JAUHA9fw2sHXMgcCC0I6XBmmoVi04VlMewxA"
    zonetransfer.me.	7200	IN	MX	0 ASPMX.L.GOOGLE.COM.
    zonetransfer.me.	7200	IN	MX	10 ALT1.ASPMX.L.GOOGLE.COM.
    zonetransfer.me.	7200	IN	MX	10 ALT2.ASPMX.L.GOOGLE.COM.
    zonetransfer.me.	7200	IN	MX	20 ASPMX2.GOOGLEMAIL.COM.
    zonetransfer.me.	7200	IN	MX	20 ASPMX3.GOOGLEMAIL.COM.
    zonetransfer.me.	7200	IN	MX	20 ASPMX4.GOOGLEMAIL.COM.
    zonetransfer.me.	7200	IN	MX	20 ASPMX5.GOOGLEMAIL.COM.
    zonetransfer.me.	7200	IN	A	5.196.105.14
    zonetransfer.me.	7200	IN	NS	nsztm1.digi.ninja.
    zonetransfer.me.	7200	IN	NS	nsztm2.digi.ninja.
    _acme-challenge.zonetransfer.me. 301 IN	TXT	"6Oa05hbUJ9xSsvYy7pApQvwCUSSGgxvrbdizjePEsZI"
    _sip._tcp.zonetransfer.me. 14000 IN	SRV	0 0 5060 www.zonetransfer.me.
    14.105.196.5.IN-ADDR.ARPA.zonetransfer.me. 7200	IN PTR www.zonetransfer.me.
    
    # Algunos subdominios (encontrados activamente):
    asfdbauthdns.zonetransfer.me. 7900 IN	AFSDB	1 asfdbbox.zonetransfer.me.
    asfdbbox.zonetransfer.me. 7200	IN	A	127.0.0.1
    asfdbvolume.zonetransfer.me. 7800 IN	AFSDB	1 asfdbbox.zonetransfer.me.
    
    # Si no es externa, la IP podría ser un registro DNS interno = Problema de seguridad
    canberra-office.zonetransfer.me. 7200 IN A	202.14.81.230
    cmdexec.zonetransfer.me. 300	IN	TXT	"; ls"
    contact.zonetransfer.me. 2592000 IN	TXT	"Remember to call or email Pippa on +44 123 4567890 or pippa@zonetransfer.me when making DNS changes"
    dc-office.zonetransfer.me. 7200	IN	A	143.228.181.132
    deadbeef.zonetransfer.me. 7201	IN	AAAA	dead:beaf::
    dr.zonetransfer.me.	300	IN	LOC	53 20 56.558 N 1 38 33.526 W 0.00m 1m 10000m 10m
    DZC.zonetransfer.me.	7200	IN	TXT	"AbCdEfG"
    email.zonetransfer.me.	2222	IN	NAPTR	1 1 "P" "E2U+email" "" email.zonetransfer.me.zonetransfer.me.
    email.zonetransfer.me.	7200	IN	A	74.125.206.26
    Hello.zonetransfer.me.	7200	IN	TXT	"Hi to Josh and all his class"
    home.zonetransfer.me.	7200	IN	A	127.0.0.1
    Info.zonetransfer.me.	7200	IN	TXT	"ZoneTransfer.me service provided by Robin Wood - robin@digi.ninja. See http://digi.ninja/projects/zonetransferme.php for more information."
    internal.zonetransfer.me. 300	IN	NS	intns1.zonetransfer.me.
    internal.zonetransfer.me. 300	IN	NS	intns2.zonetransfer.me.
    intns1.zonetransfer.me.	300	IN	A	81.4.108.41
    intns2.zonetransfer.me.	300	IN	A	167.88.42.94
    # ^^ Presta ATENCIÓN a las direcciones que apuntan a redes internas ^^
    
    office.zonetransfer.me.	7200	IN	A	4.23.39.254
    ipv6actnow.org.zonetransfer.me.	7200 IN	AAAA	2001:67c:2e8:11::c100:1332
    owa.zonetransfer.me.	7200	IN	A	207.46.197.32
    robinwood.zonetransfer.me. 302	IN	TXT	"Robin Wood"
    rp.zonetransfer.me.	321	IN	RP	robin.zonetransfer.me. robinwood.zonetransfer.me.
    sip.zonetransfer.me.	3333	IN	NAPTR	2 3 "P" "E2U+sip" "!^.*$!sip:customer-service@zonetransfer.me!" .
    sqli.zonetransfer.me.	300	IN	TXT	"' or 1=1 --"
    sshock.zonetransfer.me.	7200	IN	TXT	"() { :]}; echo ShellShocked"
    staging.zonetransfer.me. 7200	IN	CNAME	www.sydneyoperahouse.com.
    # ^^ Prueba esta redirección en un navegador. Si falla, es posible que sea un registro interno.
    
    alltcpportsopen.firewall.test.zonetransfer.me. 301 IN A	127.0.0.1
    testing.zonetransfer.me. 301	IN	CNAME	www.zonetransfer.me.
    vpn.zonetransfer.me.	4000	IN	A	174.36.59.154
    www.zonetransfer.me.	7200	IN	A	5.196.105.14
    xss.zonetransfer.me.	300	IN	TXT	"'>alert('Boo')"
    zonetransfer.me.	7200	IN	SOA	nsztm1.digi.ninja. robin.digi.ninja. 2019100801 172800 900 1209600 3600
    Trying Zone Transfer for zonetransfer.me on nsztm2.digi.ninja ... 
    [...]

    Brute forcing with /usr/share/dnsenum/dns.txt:
    # Usado principalmente para encontrar subdominios
    _______________________________________________
    office.zonetransfer.me.       	5	IN	A		4.23.39.254
    owa.zonetransfer.me.          	5	IN	A		207.46.197.32
    staging.zonetransfer.me.      	5	IN	CNAME	www.sydneyoperahouse.com.
    www.sydneyoperahouse.com.     	5	IN	CNAME	d3gdbrxsb9xhmf.cloudfront.net.
    d3gdbrxsb9xhmf.cloudfront.net.	5	IN	A		13.224.103.62
    d3gdbrxsb9xhmf.cloudfront.net.	5	IN	A		13.224.103.26
    d3gdbrxsb9xhmf.cloudfront.net.	5	IN	A		13.224.103.84
    d3gdbrxsb9xhmf.cloudfront.net.	5	IN	A		13.224.103.17
    vpn.zonetransfer.me.          	5	IN	A		174.36.59.154
    www.zonetransfer.me.          	5	IN	A		5.196.105.14

    zonetransfer.me class C netranges:
    ___________________________________
     4.23.39.0/24
     5.196.105.0/24
     174.36.59.0/24
     207.46.197.0/24

    Performing reverse lookup on 1024 ip addresses:
    ________________________________________________
    0 results out of 1024 IP addresses.

    zonetransfer.me ip blocks:
    ___________________________
    
    done.
```

* `dnsenum` puede fallar si la transferencia de zona está deshabilitada (por ejemplo, en los NS de Cloudflare).

![dnsenum hackersploit.org - transferencias de zona fallidas](assets/image-20230119010146033.png)

> Herramienta [**`dig`**](https://linuxize.com/post/how-to-use-dig-command-to-query-dns-in-linux/) - consulta servidores de nombres DNS

* Las [_**transferencias de zona AXFR**_](https://www.cloudns.net/blog/zone-transfer-zone-file-domain-namespace/) _son transferencias completas de todos los datos DNS de una zona. El servidor DNS primario envía el archivo de zona completo que contiene todos los registros DNS a los servidores DNS secundarios. Esto garantiza que el servidor DNS secundario esté correctamente sincronizado y cuente con los últimos cambios realizados en la zona DNS maestra._

```bash
dig axfr @nsztm1.digi.ninja zonetransfer.me 
# axfr es la opción para la transferencia de zona
```

> [!quote] Recursos relacionados
> * [Zone Transfer Online Test](https://hackertarget.com/zone-transfer/)
> * [Linux and Unix dig Command Examples - por Vivek Gite](https://www.cyberciti.biz/faq/linux-unix-dig-command-examples-usage-syntax/)

> Herramienta [**`fierce`**](https://github.com/mschwager/fierce) - escáner semiligero que ayuda a localizar espacios IP no contiguos y hostnames de dominios específicos, utilizando principalmente DNS.

```bash
fierce --domain zonetransfer.me

    NS: nsztm2.digi.ninja. nsztm1.digi.ninja.
    SOA: nsztm1.digi.ninja. (81.4.108.41)
    Zone: failure
    Wildcard: failure
    Found: email.zonetransfer.me. (74.125.206.26)
    Nearby:
    {'74.125.206.21': 'wk-in-f21.1e100.net.',
	[...]
     '74.125.206.31': 'wk-in-f31.1e100.net.'}
    Found: home.zonetransfer.me. (127.0.0.1)
    Found: office.zonetransfer.me. (4.23.39.254)
    Found: owa.zonetransfer.me. (207.46.197.32)
```

> ✍️ "Las transferencias de zona son poco frecuentes hoy en día, pero cuando existen nos entregan las llaves del castillo DNS." [fierce - Geeksforgeeks](https://www.geeksforgeeks.org/fierce-dns-reconnaissance-tool-for-locating-non-contiguous-ip-space/)

### Descubrimiento de Hosts con Nmap

> [**`nmap`**](https://nmap.org/) - herramienta open source de seguridad para exploración de redes, escaneo de seguridad y auditoría.

> [!tip] Nota clave
> [NMap CheatSheet](https://www.stationx.net/nmap-cheat-sheet/)

![man nmap](assets/image-20230120153307558.png)

```bash
nmap -h
    Nmap 7.93 ( https://nmap.org )
    Usage: nmap [Scan Type(s)] [Options] {target specification}
    TARGET SPECIFICATION:
      Can pass hostnames, IP addresses, networks, etc.
      Ex: scanme.nmap.org, microsoft.com/24, 192.168.0.1; 10.0.0-255.1-254
      -iL <inputfilename>: Input from list of hosts/networks
      -iR <num hosts>: Choose random targets
      --exclude <host1[,host2][,host3],...>: Exclude hosts/networks
      --excludefile <exclude_file>: Exclude list from file
    HOST DISCOVERY:
      -sL: List Scan - simply list targets to scan
      -sn: Ping Scan - disable port scan
      -Pn: Treat all hosts as online -- skip host discovery
      -PS/PA/PU/PY[portlist]: TCP SYN/ACK, UDP or SCTP discovery to given ports
      -PE/PP/PM: ICMP echo, timestamp, and netmask request discovery probes
      -PO[protocol list]: IP Protocol Ping
      -n/-R: Never do DNS resolution/Always resolve [default: sometimes]
      --dns-servers <serv1[,serv2],...>: Specify custom DNS servers
      --system-dns: Use OS''s DNS resolver
      --traceroute: Trace hop path to each host
    SCAN TECHNIQUES:
      -sS/sT/sA/sW/sM: TCP SYN/Connect()/ACK/Window/Maimon scans
      -sU: UDP Scan
      -sN/sF/sX: TCP Null, FIN, and Xmas scans
      --scanflags <flags>: Customize TCP scan flags
      -sI <zombie host[:probeport]>: Idle scan
      -sY/sZ: SCTP INIT/COOKIE-ECHO scans
      -sO: IP protocol scan
      -b <FTP relay host>: FTP bounce scan
    PORT SPECIFICATION AND SCAN ORDER:
      -p <port ranges>: Only scan specified ports
        Ex: -p22; -p1-65535; -p U:53,111,137,T:21-25,80,139,8080,S:9
      --exclude-ports <port ranges>: Exclude the specified ports from scanning
      -F: Fast mode - Scan fewer ports than the default scan
      -r: Scan ports sequentially - don''t randomize
      --top-ports <number>: Scan <number> most common ports
      --port-ratio <ratio>: Scan ports more common than <ratio>
    SERVICE/VERSION DETECTION:
      -sV: Probe open ports to determine service/version info
      --version-intensity <level>: Set from 0 (light) to 9 (try all probes)
      --version-light: Limit to most likely probes (intensity 2)
      --version-all: Try every single probe (intensity 9)
      --version-trace: Show detailed version scan activity (for debugging)
    SCRIPT SCAN:
      -sC: equivalent to --script=default
      --script=<Lua scripts>: <Lua scripts> is a comma separated list of
               directories, script-files or script-categories
      --script-args=<n1=v1,[n2=v2,...]>: provide arguments to scripts
      --script-args-file=filename: provide NSE script args in a file
      --script-trace: Show all data sent and received
      --script-updatedb: Update the script database.
      --script-help=<Lua scripts>: Show help about scripts.
               <Lua scripts> is a comma-separated list of script-files or
               script-categories.
    OS DETECTION:
      -O: Enable OS detection
      --osscan-limit: Limit OS detection to promising targets
      --osscan-guess: Guess OS more aggressively
    TIMING AND PERFORMANCE:
      Options which take <time> are in seconds, or append 'ms' (milliseconds),
      's' (seconds), 'm' (minutes), or 'h' (hours) to the value (e.g. 30m).
      -T<0-5>: Set timing template (higher is faster)
      --min-hostgroup/max-hostgroup <size>: Parallel host scan group sizes
      --min-parallelism/max-parallelism <numprobes>: Probe parallelization
      --min-rtt-timeout/max-rtt-timeout/initial-rtt-timeout <time>: Specifies
          probe round trip time.
      --max-retries <tries>: Caps number of port scan probe retransmissions.
      --host-timeout <time>: Give up on target after this long
      --scan-delay/--max-scan-delay <time>: Adjust delay between probes
      --min-rate <number>: Send packets no slower than <number> per second
      --max-rate <number>: Send packets no faster than <number> per second
    FIREWALL/IDS EVASION AND SPOOFING:
      -f; --mtu <val>: fragment packets (optionally w/given MTU)
      -D <decoy1,decoy2[,ME],...>: Cloak a scan with decoys
      -S <IP_Address>: Spoof source address
      -e <iface>: Use specified interface
      -g/--source-port <portnum>: Use given port number
      --proxies <url1,[url2],...>: Relay connections through HTTP/SOCKS4 proxies
      --data <hex string>: Append a custom payload to sent packets
      --data-string <string>: Append a custom ASCII string to sent packets
      --data-length <num>: Append random data to sent packets
      --ip-options <options>: Send packets with specified ip options
      --ttl <val>: Set IP time-to-live field
      --spoof-mac <mac address/prefix/vendor name>: Spoof your MAC address
      --badsum: Send packets with a bogus TCP/UDP/SCTP checksum
    OUTPUT:
      -oN/-oX/-oS/-oG <file>: Output scan in normal, XML, s|<rIpt kIddi3,
         and Grepable format, respectively, to the given filename.
      -oA <basename>: Output in the three major formats at once
      -v: Increase verbosity level (use -vv or more for greater effect)
      -d: Increase debugging level (use -dd or more for greater effect)
      --reason: Display the reason a port is in a particular state
      --open: Only show open (or possibly open) ports
      --packet-trace: Show all packets sent and received
      --iflist: Print host interfaces and routes (for debugging)
      --append-output: Append to rather than clobber specified output files
      --resume <filename>: Resume an aborted scan
      --noninteractive: Disable runtime interactions via keyboard
      --stylesheet <path/URL>: XSL stylesheet to transform XML output to HTML
      --webxml: Reference stylesheet from Nmap.Org for more portable XML
      --no-stylesheet: Prevent associating of XSL stylesheet w/XML output
    MISC:
      -6: Enable IPv6 scanning
      -A: Enable OS detection, version detection, script scanning, and traceroute
      --datadir <dirname>: Specify custom Nmap data file location
      --send-eth/--send-ip: Send using raw ethernet frames or IP packets
      --privileged: Assume that the user is fully privileged
      --unprivileged: Assume the user lacks raw socket privileges
      -V: Print version number
      -h: Print this help summary page.
    EXAMPLES:
      nmap -v -A scanme.nmap.org
      nmap -v -sn 192.168.0.0/16 10.0.0.0/8
      nmap -v -iR 10000 -Pn -p 80
    SEE THE MAN PAGE (https://nmap.org/book/man.html) FOR MORE OPTIONS AND EXAMPLES
```

* **`Ej.`** - Descubre todos los dispositivos en una red objetivo usando un **ping sweep** (escaneo ping) con Nmap.
  * Opción `-sn` - Ping Scan (ping sweep), desactiva el escaneo de puertos. Encuentra los hosts que responden. **`-sn`** consiste en:
    * una solicitud ICMP echo request
    * un paquete TCP SYN al puerto 443
    * un paquete TCP ACK al puerto 80
    * una solicitud ICMP timestamp por defecto
    * `-sn` debe ejecutarse con `sudo`

```bash
# Comprobar tu subred IP de red
ip -br -c a
lo               UNKNOWN        127.0.0.1/8 ::1/128 
eth0             DOWN           
eth1             UP             192.168.31.128/24 fe80::20c:29ff:fe3a:6a12/64
# La subred local actual es 192.168.31.0/24

sudo nmap -sn 192.168.31.0/24
    Starting Nmap 7.93 ( https://nmap.org ) at 2023-01-20 15:46 CET
    Nmap scan report for 192.168.31.2 # IP del Default Gateway
    Host is up (0.00021s latency).
    MAC Address: 00:50:56:F3:CD:3F (VMware) # Dirección MAC del fabricante
    Nmap scan report for 192.168.31.133 # IP de la VM Ubuntu
    Host is up (0.00013s latency).
    MAC Address: 00:0C:29:C9:89:DE (VMware)
    Nmap scan report for 192.168.31.254 # IP del servidor DHCP de VMware
    Host is up (0.00013s latency).
    MAC Address: 00:50:56:E7:B4:64 (VMware)
    Nmap scan report for 192.168.31.128 # IP actual de la VM Kali
    Host is up.
    Nmap done: 256 IP addresses (4 hosts up) scanned in 2.01 seconds
# Solo 4 dispositivos están activos
```

* Copia las direcciones IP encontradas para futuras referencias y continúa a la [fase de escaneo de puertos](1-info-gathering.md#escaneo-de-puertos-con-nmap) sobre cada una de ellas.

```
192.168.31.2
192.168.31.128
192.168.31.133
192.168.31.254
```

> [**`netdiscover`**](https://www.kali.org/tools/netdiscover/) - herramienta de descubrimiento ARP activa/pasiva

* _Utiliza solicitudes ARP._

```bash
netdiscover -h 
    Netdiscover 0.10 [Active/passive ARP reconnaissance tool]
    Written by: Jaime Penalba <jpenalbae@gmail.com>
    Usage: netdiscover [-i device] [-r range | -l file | -p] [-m file] [-F filter] [-s time] [-c count] [-n node] [-dfPLNS]
      -i device: your network device
      -r range: scan a given range instead of auto scan. 192.168.6.0/24,/16,/8
      -l file: scan the list of ranges contained into the given file
      -p passive mode: do not send anything, only sniff
      -m file: scan a list of known MACs and host names
      -F filter: customize pcap filter expression (default: "arp")
      -s time: time to sleep between each ARP request (milliseconds)
      -c count: number of times to send each ARP request (for nets with packet loss)
      -n node: last source IP octet used for scanning (from 2 to 253)
      -d ignore home config files for autoscan and fast mode
      -f enable fastmode scan, saves a lot of time, recommended for auto
      -P print results in a format suitable for parsing by another program and stop after active scan
      -L similar to -P but continue listening after the active scan is completed
      -N Do not print header. Only valid when -P or -L is enabled.
      -S enable sleep time suppression between each request (hardcore mode)
    If -r, -l or -p are not enabled, netdiscover will scan for common LAN addresses.
```

![netdiscover -i eth1 -r 192.168.31.0/24](assets/image-20230120155831562.png)

> [!tip] Nota clave
> [Nmap Command Examples](https://www.cyberciti.biz/networking/nmap-command-examples-tutorials/)

### Escaneo de Puertos con Nmap

> [!example]- Laboratorios de práctica (INE / PentesterAcademy)
> `requiere suscripción`
>
> * PentesterAcademy [Windows Recon - Host Discovery](https://attackdefense.com/listing?labtype=windows-recon\&subtype=windows-recon-host-discovery)

Utiliza **`nmap`** para identificar puertos abiertos y los respectivos servicios en ejecución en un sistema objetivo.

* _Enumera la mayor cantidad de información posible._
* **`Ej.`** - Realiza un escaneo de puertos en TCP y UDP empleando distintas técnicas.

```bash
# Escaneo por defecto de nmap sobre los 1000 puertos TCP más utilizados
nmap <TARGET_IP>
```

### Laboratorio con Nmap

> [!example]- Laboratorio de práctica (INE / PentesterAcademy)
> * [Nmap Host Discovery LAB](https://attackdefense.com/challengedetails?cid=2219)

* Los sistemas Windows suelen bloquear las sondas ICMP ping, lo que genera una respuesta de "host down" por parte del comando **`nmap`**.

![nmap \<WIN\_TARGET\_IP>](assets/image-20230120181313487.png)

> Opción **`-Pn`** - **omite el descubrimiento de hosts** (omite el `ping`)

```bash
nmap -Pn <TARGET_IP>
```

```bash
# Reporte de escaneo Nmap:
Not shown: 993 filtered ports
PORT      STATE SERVICE
80/tcp    open  http # Servidor web
135/tcp   open  msrpc
139/tcp   open  netbios-ssn # SMB
445/tcp   open  microsoft-ds # SMB
3389/tcp  open  ms-wbt-server # RDP
# ^^ Puertos/servicios característicos de S.O. Windows
49154/tcp open  unknown
49155/tcp open  unknown
```

![nmap -Pn \<WIN\_TARGET\_IP>](assets/image-20230120173527766.png)

* Intenta acceder al servidor web desde un navegador:

![Puerto 80 - HttpFileServer](assets/image-20230120175052915.png)

> **`-p-`** - Escanea el rango completo de puertos TCP (**65535 puertos**)

* El escaneo tardará más tiempo.

```bash
nmap -Pn -p- <TARGET_IP>
```

> **`-p <PORTS_LIST>`** - Escanea uno o varios **puertos** TCP específicos:

* Si el estado de un puerto es **filtered**, significa que el puerto está _bloqueado por un firewall_ o _cerrado_.

```bash
# Escaneo únicamente del puerto 80
nmap -Pn -p 80 <TARGET_IP>

# Escaneo de una lista personalizada de puertos
nmap -Pn -p 80,445,3389 <TARGET_IP>

# Escaneo de un rango personalizado de puertos
nmap -Pn -p1-2000 <TARGET_IP>

# Puerto filtrado/bloqueado/cerrado
nmap -Pn -p 8080 <TARGET_IP>
    PORT     STATE    SERVICE
    8080/tcp filtered http-proxy
```

> **`-F`** - **modo rápido**, escanea los 100 puertos más utilizados. **`-v`** - aumenta la **verbosidad** para ver información del escaneo en segundo plano.

```bash
nmap -Pn -F <TARGET_IP> -v
```

```bash
# Reporte de escaneo rápido de Nmap con verbosidad:
Starting Nmap 7.70 ( https://nmap.org ) at 2023-01-20 22:44 IST
Initiating Parallel DNS resolution of 1 host. at 22:44
Completed Parallel DNS resolution of 1 host. at 22:44, 0.00s elapsed
Initiating SYN Stealth Scan at 22:44
Scanning 10.4.24.170 [100 ports]
Discovered open port 139/tcp on 10.4.24.170
Discovered open port 445/tcp on 10.4.24.170
Discovered open port 135/tcp on 10.4.24.170
Discovered open port 80/tcp on 10.4.24.170
Discovered open port 3389/tcp on 10.4.24.170
Discovered open port 49155/tcp on 10.4.24.170
Discovered open port 49154/tcp on 10.4.24.170
Completed SYN Stealth Scan at 22:44, 1.69s elapsed (100 total ports)
Nmap scan report for 10.4.24.170
Host is up (0.0090s latency).
Not shown: 93 filtered ports
PORT      STATE SERVICE
80/tcp    open  http
135/tcp   open  msrpc
139/tcp   open  netbios-ssn
445/tcp   open  microsoft-ds
3389/tcp  open  ms-wbt-server
49154/tcp open  unknown
49155/tcp open  unknown

Read data files from: /usr/bin/../share/nmap
Nmap done: 1 IP address (1 host up) scanned in 1.78 seconds
           Raw packets sent: 193 (8.492KB) | Rcvd: 7 (308B)
```

> **`-sU`** - **escaneo UDP**

* Intenta realizar siempre un escaneo de puertos UDP (servicio DNS, etc.). El escaneo por defecto de `nmap` realiza únicamente escaneos TCP.

```bash
nmap -Pn -sU <TARGET_IP>
```

> **`-sV`** - sondea puertos abiertos para determinar información de **servicio y versión**

```bash
nmap -Pn -F -sV <TARGET_IP>
```

```bash
# Reporte de escaneo rápido y de servicios de Nmap:
Not shown: 93 filtered ports
PORT      STATE SERVICE            VERSION
80/tcp    open  http               HttpFileServer httpd 2.3
135/tcp   open  msrpc              Microsoft Windows RPC
139/tcp   open  netbios-ssn        Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds       Microsoft Windows Server 2008 R2 - 2012 microsoft-ds
3389/tcp  open  ssl/ms-wbt-server?
49154/tcp open  msrpc              Microsoft Windows RPC
49155/tcp open  msrpc              Microsoft Windows RPC
Service Info: OSs: Windows, Windows Server 2008 R2 - 2012; CPE: cpe:/o:microsoft:windows
```

> **`-O`** - **detección de sistema operativo**, basada en los puertos abiertos y los servicios en ejecución

* En ocasiones no es exacta.
* _Permite al pentester comenzar a identificar vulnerabilidades y exploits específicos de la versión del S.O._

```bash
sudo nmap -Pn -F -sV -O <TARGET_IP>
```

```bash
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Device type: general purpose
Running: Microsoft Windows 2012
OS CPE: cpe:/o:microsoft:windows_server_2012
OS details: Microsoft Windows Server 2012
Service Info: OSs: Windows, Windows Server 2008 R2 - 2012; CPE: cpe:/o:microsoft:windows
```

> **`-sC`** - **escaneo con scripts** por defecto de `nmap`

* Para cada servicio descubierto, `nmap` ejecutará una serie de scripts NSE específicos de ese servicio.

```bash
nmap -Pn -F -sV -O -sC <TARGET_IP>
```

```bash
PORT      STATE SERVICE            VERSION
80/tcp    open  http               HttpFileServer httpd 2.3
# Scripts del servidor web
|_http-favicon: Unknown favicon MD5: 759792EDD4EF8E6BC2D1877D27153CB1
| http-methods: 
|_  Supported Methods: GET HEAD POST
|_http-server-header: HFS 2.3
|_http-title: HFS /
135/tcp   open  msrpc              Microsoft Windows RPC
139/tcp   open  netbios-ssn        Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds       Microsoft Windows Server 2008 R2 - 2012 microsoft-ds
3389/tcp  open  ssl/ms-wbt-server?
| ssl-cert: Subject: commonName=http-server
| Issuer: commonName=http-server
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2023-01-19T16:57:55
| Not valid after:  2023-07-21T16:57:55
| MD5:   cbb9 8b92 dda3 30f7 bd3d 1ac3 56c4 dc23
|_SHA-1: 2d00 389f 6f30 e78a fdd1 010c b94e 7f85 92b3 4802
49154/tcp open  msrpc              Microsoft Windows RPC
49155/tcp open  msrpc              Microsoft Windows RPC
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Device type: general purpose
Running: Microsoft Windows 2012
OS CPE: cpe:/o:microsoft:windows_server_2012
OS details: Microsoft Windows Server 2012
Uptime guess: 0.022 days (since Fri Jan 20 22:27:42 2023)
TCP Sequence Prediction: Difficulty=257 (Good luck!)
IP ID Sequence Generation: Incremental
Service Info: OSs: Windows, Windows Server 2008 R2 - 2012; CPE: cpe:/o:microsoft:windows

# Scripts de SMB
Host script results:
| smb-security-mode:
|   account_used: guest
|   authentication_level: user
|   challenge_response: supported
|_  message_signing: disabled (dangerous, but default)
| smb2-security-mode:
|   2.02:
|_    Message signing enabled but not required
| smb2-time:
|   date: 2023-01-20 22:58:03
|_  start_date: 2023-01-20 22:27:50

NSE: Script Post-scanning.
Initiating NSE at 22:58
Completed NSE at 22:58, 0.00s elapsed
Initiating NSE at 22:58
Completed NSE at 22:58, 0.00s elapsed
Read data files from: /usr/bin/../share/nmap
OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 120.19 seconds
           Raw packets sent: 236 (12.952KB) | Rcvd: 14 (716B)
```

> **`-A`** - **Escaneo agresivo**: detección de S.O., detección de versiones y escaneo con scripts (`-sV` + `-O` + `-sC`)

```bash
nmap -Pn -F -A <TARGET_IP>
```

> **`-T#`** - **Plantillas de temporización** (_Timing templates_) de `nmap`: optimizan y aceleran el escaneo (a mayor número, mayor velocidad)

* `-T0` - _paranoid_ (posible evasión de IDS, muy lento)
* `-T1` - _sneaky_ (posible evasión de IDS, lento)
* `-T2` - _polite_ (consume menos ancho de banda y recursos de la máquina objetivo, lento)
* `-T3` - _normal_ (escaneo por defecto)
* `-T4` - _aggressive_ (razonablemente rápido, para redes modernas y confiables)
* `-T5` - _insane_ (para redes extraordinariamente rápidas)
* Cuanto menor sea el número, más lento será el escaneo.

```bash
nmap -Pn -F -T5 -sV -O -sC <TARGET_IP> -v
```

> **`-oN`** - exporta el reporte en los tres formatos principales

```bash
# Guarda los resultados del escaneo en un archivo tal como se muestran en la terminal
nmap -Pn -F <TARGET_IP> -oN outputfile.txt
```

```bash
# Guarda los resultados del escaneo en un archivo XML
nmap -Pn -F <TARGET_IP> -oX outputfile.xml
```

***
