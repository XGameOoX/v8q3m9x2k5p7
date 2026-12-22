---
title: "Capítulo 21: Gestión de Servicios HTTP Apache"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 04 - Gestión de Servicios de Red"
chapter: 21
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - apache
  - httpd
---

# Capítulo 21: Gestión de Servicios HTTP Apache

[← Cap. 20](20%20-%20Configuraci%C3%B3n%20de%20SSH.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 22 →](22%20-%20Gesti%C3%B3n%20de%20SELinux.md)

En este capítulo se tratan los siguientes temas:

- Configuración de un servidor Apache básico
- Comprensión de los archivos de configuración de Apache
- Creación de virtual hosts de Apache

En este capítulo se aborda un tema que no figura en los objetivos del examen RHCSA. Sin embargo, para un administrador de servidores Red Hat es importante saber cómo gestionar el servicio web Apache. En el [Capítulo 22](22%20-%20Gesti%C3%B3n%20de%20SELinux.md), «[Gestión de SELinux](22%20-%20Gesti%C3%B3n%20de%20SELinux.md)», aprenderás a configurar SELinux. Para aprender sobre SELinux, conviene conocer también un poco los servicios que se pueden proteger con SELinux, motivo por el cual resulta útil saber configurar un servidor Apache. Además, en el [Capítulo 11](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/11%20-%20Trabajo%20con%20Systemd.md), «[Trabajo con Systemd](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/11%20-%20Trabajo%20con%20Systemd.md)», aprendiste a trabajar con servicios en un entorno RHEL. Saber configurar un servicio habitual como el servicio web Apache sin duda te ayudará a hacerlo. Por ello, en este capítulo se explican los fundamentos del servidor web Apache.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer todo este capítulo en detalle o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de conocimientos en estos temas, lee el capítulo completo. La Tabla 21-1 enumera los encabezados principales de este capítulo y las preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 21-1** Correspondencia entre secciones y preguntas de «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Configuración de un servidor Apache básico | 1–4 |
| Comprensión de los archivos de configuración de Apache | 5–7 |
| Creación de virtual hosts de Apache | 8–10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que1)**. ¿Qué comando instala los paquetes de software necesarios para configurar un servidor web Apache? ^ch21que1a

- **a**. **`dnf install httpd`**
- **b**. **`dnf install web-server`**
- **c**. **`dnf install apache`**
- **d**. **`dnf install apache2`**

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que2)**. ¿Cuál es el nombre del archivo principal de configuración de Apache? ^ch21que2a

- **a**. `/etc/httpd/conf/httpd.conf`
- **b**. `/etc/httpd/httpd.conf`
- **c**. `/etc/apache2/apache.conf`
- **d**. `/etc/httpd/default-server.conf`

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que3)**. ¿Qué parámetro del archivo de configuración de Apache se utiliza para especificar desde dónde servirá sus documentos Apache? ^ch21que3a

- **a**. `ServerRoot`
- **b**. `ServerDocuments`
- **c**. `DocumentRoot`
- **d**. `DocumentIndex`

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que4)**. ¿Qué parámetro del archivo principal de configuración de Apache define la ubicación donde el proceso de Apache busca sus archivos de configuración? ^ch21que4a

- **a**. `ServerRoot`
- **b**. `ServerDocuments`
- **c**. `DocumentRoot`
- **d**. `DocumentIndex`

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que5)**. ¿Qué directorio contiene el archivo principal de configuración de Apache? ^ch21que5a

- **a**. `/etc/httpd`
- **b**. `/etc/httpd/conf`
- **c**. `/etc/httpd/conf.d`
- **d**. `/etc/httpd/conf.modules.d`

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que6)**. ¿Qué directorio contiene los archivos de configuración para los distintos módulos de Apache? ^ch21que6a

- **a**. `/etc/httpd`
- **b**. `/etc/httpd/conf`
- **c**. `/etc/httpd/conf.d`
- **d**. `/etc/httpd/conf.modules.d`

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que7)**. ¿Qué directorio se utiliza para depositar archivos de configuración instalados desde paquetes RPM? ^ch21que7a

- **a**. `/etc/httpd`
- **b**. `/etc/httpd/conf`
- **c**. `/etc/httpd/conf.d`
- **d**. `/etc/httpd/conf.modules.d`

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que8)**. ¿Qué tipo de virtual host te permite ejecutar múltiples virtual hosts en la misma dirección IP? ^ch21que8a

- **a**. Basado en nombres (*Name-based*)
- **b**. Basado en IP (*IP-based*)
- **c**. Basado en configuración (*Configuration-based*)
- **d**. Predeterminado (*Default*)

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que9)**. ¿Qué línea se utiliza para iniciar la definición de un virtual host que escucha en el puerto 80 de todas las direcciones IP del servidor actual? ^ch21que9a

- **a**. `<VirtualHost *:80>`
- **b**. `<VirtualHost *>`
- **c**. `<NameHost *:80`
- **d**. `<NameHost *>`

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que10)**. ¿Cuál de las siguientes afirmaciones sobre los virtual hosts *no* es cierta? ^ch21que10a

- **a**. Cuando se ofrecen virtual hosts mediante un proceso `httpd`, la configuración predeterminada deja de funcionar.
- **b**. Los nombres de los virtual hosts deben poder resolverse mediante `/etc/hosts` o DNS.
- **c**. Para usar virtual hosts, debe estar instalado el paquete `mod_virt`.
- **d**. Las configuraciones de virtual hosts se pueden especificar en `httpd.conf`.

---

## Temas fundamentales

## Configuración de un servidor Apache básico

Configurar un servidor Apache básico no es difícil. Consta de unos pocos pasos sencillos:

**Paso 1**. Instalar el software necesario.

**Paso 2**. Identificar el archivo principal de configuración.

**Paso 3**. Crear algo de contenido para el servidor web.

### Instalación del software necesario

El servidor Apache se proporciona a través de varios paquetes de software distintos. El paquete básico es `httpd`, que contiene todo lo necesario para disponer de un servidor web operativo pero básico. También existen algunos paquetes adicionales. Utiliza **`dnf group install "Basic Web Server"`** para instalar todos los paquetes relevantes en un solo comando.

### Identificación del archivo principal de configuración

La configuración del servidor web Apache se realiza a través de distintos archivos de configuración. La sección «Comprensión de los archivos de configuración de Apache», más adelante en este capítulo, ofrece una visión general de cómo están organizados estos archivos. El archivo principal de configuración de Apache es `/etc/httpd/conf/httpd.conf`. En este archivo se especifican muchos parámetros. El parámetro más importante que debes entender para configurar un servidor web básico es el parámetro `DocumentRoot`. Este parámetro especifica la ubicación predeterminada donde el servidor web Apache busca su contenido.

Otro parámetro de configuración importante es `ServerRoot`. Este define el directorio predeterminado donde Apache buscará sus archivos de configuración. De forma predeterminada, se utiliza el directorio `/etc/httpd` para este propósito, aunque también pueden utilizarse directorios alternativos. En el archivo `httpd.conf` se hace referencia a muchos otros archivos de configuración, una parte del cual se muestra en el Ejemplo 21-1. El uso de archivos de configuración adicionales facilita que las aplicaciones instalen archivos *drop-in* desde paquetes RPM que serán incluidos por el servidor Apache. Los nombres de todos estos archivos de configuración son relativos al `ServerRoot` `/etc/httpd`.

**Ejemplo 21-1** Contenido parcial del archivo de configuración `/etc/httpd/conf/httpd.conf`

```bash
[root@localhost ~]# grep -v '#' /etc/httpd/conf/httpd.conf

ServerRoot "/etc/httpd"

Listen 80

Include conf.modules.d/*.conf

User apache
Group apache

ServerAdmin root@localhost

<Directory />
    AllowOverride none
    Require all denied
</Directory>

DocumentRoot "/var/www/html"

<Directory "/var/www">
    AllowOverride None
    Require all granted
</Directory>

<Directory "/var/www/html">
    Options Indexes FollowSymLinks

    AllowOverride None

    Require all granted
</Directory>

<IfModule dir_module>
    DirectoryIndex index.html
</IfModule>

<Files ".ht*">
    Require all denied
</Files>

ErrorLog "logs/error_log"

LogLevel warn

<IfModule log_config_module>
    LogFormat "%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%
  {User-Agent}i\"" combined
    LogFormat "%h %l %u %t \"%r\" %>s %b" common

    <IfModule logio_module>
      LogFormat "%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%
  {User-Agent}i\" %I %O" combinedio
    </IfModule>

    CustomLog "logs/access_log" combined
</IfModule>

<IfModule alias_module>

    ScriptAlias /cgi-bin/ "/var/www/cgi-bin/"

</IfModule>

<Directory "/var/www/cgi-bin">
    AllowOverride None
    Options None
    Require all granted
</Directory>

<IfModule mime_module>
    TypesConfig /etc/mime.types

    AddType application/x-compress .Z
    AddType application/x-gzip .gz .tgz

    AddType text/html .shtml
    AddOutputFilter INCLUDES .shtml
</IfModule>
AddDefaultCharset UTF-8

<IfModule mime_magic_module>
    MIMEMagicFile conf/magic
</IfModule>

EnableSendfile on
IncludeOptional conf.d/*.conf
```

### Creación de contenido para el servidor web

Tras identificar el `DocumentRoot` del servidor web, ya sabes todo lo necesario para configurar un servidor web básico. De forma predeterminada, el servidor web Apache busca un archivo llamado `index.html` y muestra el contenido de ese documento a los clientes que utilizan un navegador para acceder al servidor web. Basta con configurar este archivo con un contenido muy básico; una simple línea como «Welcome to my web server» será suficiente.

Para probar el servidor web, puedes abrir un navegador. El navegador Firefox viene instalado de forma predeterminada en todas las instalaciones gráficas de RHEL 10. Si tu servidor no ejecuta una interfaz gráfica, utiliza **`dnf install curl`** para trabajar con Apache desde la línea de comandos.

En el Ejercicio 21-1 aprenderás a configurar un servidor web Apache básico: nada sofisticado, solo lo justo para empezar y probar la funcionalidad del servidor web.

> [!example] Ejercicio 21-1: Configuración de un servidor web básico
> 1. Escribe **`dnf install httpd`**
> 2. Abre el archivo principal de configuración de Apache con un editor y busca la línea que comienza por `DocumentRoot`. Esta línea identifica la ubicación donde el servidor Apache buscará el contenido que servirá. Confirma que esté establecida en `/var/www/html`.
> 3. En el directorio `/var/www/html`, crea un archivo con el nombre **`index.html`**. En este archivo, escribe lo siguiente: **Welcome to my web server**.
> 4. Para iniciar y habilitar el servidor web, escribe **`systemctl enable --now httpd`**. Esto inicia el servidor web y garantiza que arranque automáticamente tras reiniciar el servidor. Utiliza **`systemctl status httpd`** para comprobar que el servidor web está activo y en ejecución. En el Ejemplo 21-2 puedes ver qué aspecto debería tener el resultado de este comando.
> 5. Escribe **`dnf install curl`** para instalar el navegador en modo texto `elinks`. Escribe **`curl http://localhost`** para conectarte al servidor web y verificar que funciona.

**Ejemplo 21-2** Verificación de la disponibilidad del servidor web Apache con **`systemctl status`**

```bash
[root@localhost ~]# systemctl status httpd
   httpd.service - The Apache HTTP Server
   Loaded: loaded (/usr/lib/systemd/system/httpd.service; enabled;
  vendor preset: disabled)
   Active: active (running) since Fri 2022-07-05 03:06:02 EDT; 2s ago
     Docs: man:httpd.service(8)
   Main PID: 4540 (httpd)
   Status: "Started, listening on: port 443, port 80"
    Tasks: 213 (limit: 11222)
   Memory: 24.2M
   CGroup: /system.slice/httpd.service
            |4540 /usr/sbin/httpd -DFOREGROUND
            |4542 /usr/sbin/httpd -DFOREGROUND
            |4543 /usr/sbin/httpd -DFOREGROUND
            |4544 /usr/sbin/httpd -DFOREGROUND
            |4545 /usr/sbin/httpd -DFOREGROUND

Jul 05 03:06:02 localhost.localdomain systemd[1]: Starting The Apache
  HTTP Server...
Jul 05 03:06:02 localhost.localdomain httpd[4540]: AH00558: httpd:
  Could not reliably determine the server'>
Jul 05 03:06:02 localhost.localdomain httpd[4540]: Server configured,
  listening on: port 443, port 80
Jul 05 03:06:02 localhost.localdomain systemd[1]: Started The Apache
  HTTP Server.
```

## Comprensión de los archivos de configuración de Apache

Una instalación predeterminada del servidor web Apache crea un árbol de configuración relativamente complejo en el directorio `/etc/httpd`. El Ejemplo 21-3 muestra el contenido predeterminado de este directorio. El contenido de este directorio puede variar en tu servidor si se ha instalado software adicional. Apache es modular y, al instalar módulos adicionales de Apache, pueden instalarse aquí distintos archivos de configuración.

**Ejemplo 21-3** Contenido predeterminado del directorio `/etc/httpd`

```bash
[root@server1 httpd]# ls -l
total 8
drwxr-xr-x. 2 root root 35 Feb 23 03:12 conf
drwxr-xr-x. 2 root root 4096 Feb 25 12:41 conf.d
drwxr-xr-x. 2 root root 4096 Feb 25 12:41 conf.modules.d
lrwxrwxrwx. 1 root root 19 Feb 17 13:26 logs -> ../../var/log/httpd
lrwxrwxrwx. 1 root root 29 Feb 17 13:26 modules -> ../../usr/lib64/
  httpd/modules
lrwxrwxrwx. 1 root root 10 Feb 17 13:26 run -> /run/httpd
```

Lo primero que notarás es la presencia de tres *symbolic links* hacia `logs`, `modules` y un directorio `run`. Estos se crean para permitir que Apache se inicie en un entorno `chroot`.

Un entorno `*[chroot](../Ap%C3%A9ndices/Glosario.md#^gloss032)*` proporciona un directorio raíz ficticio. Se trata de un directorio del sistema de archivos que se presenta como el directorio raíz para el proceso que se ejecuta dentro del entorno `chroot`. Esto se hace por motivos de seguridad: los procesos que se ejecutan en un entorno `chroot` solo pueden acceder a los archivos dentro de ese entorno `chroot`, lo que reduce el riesgo de incidentes de seguridad si un intruso logra obtener una *shell* de inicio de sesión usando la identidad del servidor web e intenta recorrer el sistema de archivos para realizar acciones no autorizadas.

> [!important] Tema clave

Los archivos principales de configuración del servidor web Apache se encuentran en el directorio `/etc/httpd/conf`. Para empezar, el archivo `httpd.conf` contiene los parámetros de configuración más importantes. Aparte de ese, hay un archivo llamado `magic`. El navegador utiliza este archivo para interpretar cómo debe mostrarse el contenido del servidor web, asegurando que dicho contenido se visualice correctamente en distintos navegadores.

El directorio `/etc/httpd/conf.d` contiene archivos que se incluyen en la configuración de Apache. Estos archivos se añaden mediante la línea `Include conf.d/*.conf` en el archivo `httpd.conf`. Este directorio puede ser utilizado por paquetes RPM que incluyen archivos *drop-in* de Apache. Como ocurre con `ServerRoot`, este enfoque permite añadir archivos de configuración que definen las distintas páginas web sin modificar el contenido del archivo `/etc/httpd/conf/httpd.conf`.

El último directorio de configuración es `/etc/httpd/conf.modules.d`. Apache es un servidor web modular. Por lo tanto, la funcionalidad del servidor web Apache puede ampliarse fácilmente añadiendo módulos adicionales que habilitan numerosas características. Cuando se utilizan módulos, estos pueden emplear sus propios archivos de configuración específicos de módulo, que se depositan en el directorio `/etc/httpd/conf.modules.d`. De nuevo, el propósito de este enfoque es mantener la configuración en `/etc/httpd/conf/httpd.conf` lo más limpia posible y asegurar que la configuración específica de los módulos no se sobrescriba si se actualiza la configuración genérica de Apache.

## Creación de virtual hosts de Apache

Muchas empresas alojan más de un sitio web. Por suerte, no es necesario instalar un nuevo servidor Apache por cada sitio web que quieras ejecutar. Apache puede configurarse para trabajar con *virtual hosts*. Un `*[virtual host](../Ap%C3%A9ndices/Glosario.md#^gloss288)*` es un archivo o sección de configuración de Apache independiente que se crea para un *hostname* único. Cuando trabajas con *virtual hosts*, el procedimiento para acceder al host es aproximadamente el siguiente:

1. El cliente inicia una sesión hacia un *virtual host* específico, normalmente abriendo un navegador e introduciendo la URL del sitio web que desea utilizar.
2. El DNS ayuda a resolver la dirección IP del *virtual host*, que es la dirección IP del servidor Apache capaz de alojar distintos *virtual hosts*.
3. El proceso de Apache recibe las peticiones para todos los *virtual hosts* que aloja.
4. El proceso de Apache lee la cabecera HTTP de cada petición para analizar a qué *virtual host* debe reenviar dicha petición.
5. Apache lee el archivo de configuración específico del *virtual host* para averiguar qué `DocumentRoot` utiliza ese *virtual host* concreto.
6. La petición se reenvía al archivo de contenido correspondiente dentro de ese `DocumentRoot` específico.

Al trabajar con *virtual hosts*, hay varios aspectos que debes tener en cuenta:

> [!important] Tema clave

- Si tu servidor Apache está configurado para *virtual hosts*, todos los servidores que aloja deberían gestionarse mediante *virtual hosts*. Para crear una entrada comodín (*catch-all*) para todas las peticiones HTTP dirigidas a este host que no tengan un archivo de *virtual host* específico, puedes crear un *virtual host* para `_default_:80`. Si no lo haces, los paquetes que lleguen correctamente a tu servidor mediante resolución de nombres DNS pero no encuentren un *virtual host* coincidente se enviarán al *virtual host* cuya configuración encuentre primero el proceso de Apache, lo que produce resultados impredecibles.
- El alojamiento virtual basado en nombres (*Name-based virtual hosting*) es la solución más habitual. En esta solución, los *virtual hosts* utilizan nombres distintos pero la misma dirección IP.
- Los *virtual hosts* basados en IP (*IP-based virtual hosts*) son menos comunes, pero son necesarios si el nombre de un servidor web debe resolverse a una dirección IP única. Los *virtual hosts* basados en IP requieren varias direcciones IP en la misma máquina y son habituales en configuraciones donde el servidor Apache utiliza TLS para proteger las conexiones.

Configurar *virtual hosts* no es un objetivo del examen RHCSA, pero es útil saber cómo configurarlos como administrador Linux. Por ello, el Ejercicio 21-2 te guía paso a paso por el procedimiento.

> [!example] Ejercicio 21-2: Configuración de virtual hosts de Apache
> En este ejercicio crearás dos *virtual hosts*. Para configurar *virtual hosts*, primero configurarás la resolución de nombres y después crearás la configuración de los *virtual hosts*. Dado que aún no se ha tratado SELinux, desactivarás SELinux temporalmente.
>
> 1. Tanto en `server1` como en `server2`, abre el archivo `/etc/hosts` con un editor y añade dos líneas que permitan resolver los nombres de los *virtual hosts* que vas a crear a la dirección IP de la máquina virtual:
>   ```text
>   192.168.4.210 server1.example.com server1
>   192.168.4.220 server2.example.com server2
>   192.168.4.210 account.example.com account
>   192.168.4.210 sales.example.com sales
>   ```
> 2. En `server1`, abre una *shell* de root y añade lo siguiente al archivo `/etc/httpd/conf/httpd.conf`. (Puedes dejar el resto de ajustes tal como están).
>   ```text
>   <Directory /www/docs>
>            Require all granted
>            AllowOverride None
>   </Directory>
>   ```
> 3. En `server1`, abre una *shell* de root y crea un archivo de configuración con el nombre **[account.example.com.conf](http://account.example.com.conf)** en el directorio `/etc/httpd/conf.d`. Dale a este archivo el siguiente contenido:
>   ```xml
>   <VirtualHost *:80>
>            ServerAdmin webmaster@account.example.com
>            DocumentRoot /www/docs/account.example.com
>            ServerName account.example.com
>            ErrorLog logs/account.example.com-error_log
>            CustomLog logs/account.example.com-access_log common
>   </VirtualHost>
>   ```
> 4. Cierra el archivo de configuración y, desde la *shell* de root, escribe **`mkdir -p /www/docs/account.example.com`**
> 5. Crea un archivo con el nombre **`index.html`** en el `DocumentRoot` de `account` y asegúrate de que su contenido sea el siguiente: `Welcome to account`.
> 6. Desactiva SELinux temporalmente usando **`setenforce 0`**.
> 7. Utiliza **`systemctl restart httpd`** para reiniciar el servidor web Apache.
> 8. Utiliza **`curl http://account.example.com`**. Ahora deberías ver la página de bienvenida de `account`. (Es posible que tengas que instalar `curl` mediante **`dnf install -y curl`**).
> 9. De vuelta en la *shell* de root, copia el archivo `/etc/httpd/conf.d/account.example.com.conf` a un archivo con el nombre `/etc/httpd/conf.d/sales.example.com.conf`.
> 10. Abre el archivo `sales.example.com.conf` en **`vi`** y utiliza el comando de **`vi`** **`:%s/account/sales/g`**. Esto debería reemplazar todas las instancias de «account» por «sales».
> 11. Crea el `DocumentRoot` **`/www/docs/sales.example.com`** y crea dentro de él un archivo **`index.html`** que contenga el texto «Welcome to the sales server».
> 12. Reinicia `httpd` y verifica que tanto el servidor `account` como el servidor `sales` sean accesibles.

## Resumen

En este capítulo aprendiste los conceptos básicos de Apache. La información de este capítulo te ayuda a configurar un servidor web Apache básico, lo que resulta útil para probar temas avanzados como la configuración del *firewall* o la configuración de SELinux que se tratan en capítulos posteriores.

---

## Tareas de preparación para el examen

Como se mencionó en la sección «Cómo usar este libro» de la Introducción, dispones de varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 21-2 enumera una referencia para estos temas clave y el número de página en el que se encuentra cada uno.

> [!important] Tema clave

**Tabla 21-2** Temas clave del Capítulo 21

| Elemento de tema clave | Descripción |
| --- | --- |
| Párrafo | Explicación del entorno `chroot` |
| Lista | Explicación de *virtual host* |

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

`DocumentRoot`

[chroot](../Ap%C3%A9ndices/Glosario.md#^gloss032)

[virtual host](../Ap%C3%A9ndices/Glosario.md#^gloss288)

## Preguntas de repaso

Las siguientes preguntas están pensadas para ayudarte a comprobar tu conocimiento de conceptos y terminología, así como la amplitud de tus conocimientos. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que-R1)**. ¿Qué grupo de **`dnf`** puede utilizarse para instalar Apache y los paquetes relacionados relevantes? ^ch21que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que-R2)**. ¿Cómo habilitas el servicio `httpd` para que se inicie automáticamente al arrancar? ^ch21que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que-R3)**. ¿Cuál es la ubicación predeterminada donde los paquetes RPM pueden depositar archivos de configuración complementarios que deba tener en cuenta el servidor Apache? ^ch21que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que-R4)**. ¿Qué comando te permite probar un servidor web desde un servidor que no ofrece interfaz gráfica? ^ch21que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que-R5)**. ¿Cuál es el nombre del archivo de configuración predeterminado de Apache? ^ch21que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que-R6)**. ¿Qué directorio se utiliza como `DocumentRoot` predeterminado de Apache? ^ch21que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que-R7)**. ¿Qué archivo busca de forma predeterminada el proceso de Apache en el `DocumentRoot`? ^ch21que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que-R8)**. ¿Qué comando te permite ver si el servidor web Apache está actualmente en ejecución? ^ch21que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que-R9)**. ¿Qué ubicación es preferible para almacenar los archivos de configuración de los *virtual hosts*? ^ch21que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch21que-R10)**. Los nombres de archivos de configuración y directorios en el archivo principal de configuración de Apache son relativos a `ServerRoot`. ¿En qué directorio está establecido `ServerRoot` de forma predeterminada? ^ch21que-R10a

---

## Laboratorio de fin de capítulo

En este laboratorio de fin de capítulo instalarás y configurarás un servidor web Apache básico.

## Laboratorio 21.1

1. Instala los paquetes necesarios que te permitan ejecutar un servidor web básico. Asegúrate de que el proceso del servidor web se inicie automáticamente cuando se reinicie el servidor. *No* utilices un servidor virtual.
2. Utiliza **`curl`** para asegurarte de que el servidor web presente una página predeterminada que muestre «Welcome to my web server».
3. Escribe **`dnf install httpd-manual`** para instalar la documentación de Apache.
4. Utiliza un navegador para probar el acceso a la página web `/manual` en tu servidor.

---

[← Cap. 20](20%20-%20Configuraci%C3%B3n%20de%20SSH.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 22 →](22%20-%20Gesti%C3%B3n%20de%20SELinux.md)
