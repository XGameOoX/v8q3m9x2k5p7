---
title: "Problemas y preguntas de repaso"
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 2
section: "2.9"
tags:
  - redes
  - kurose-ross
  - capitulo-2
---

# Problemas y preguntas de repaso

[← 2.8 Resumen](08%20-%202.8%20-%20Resumen.md) | [Índice Cap. 2](00%20-%20Cap%C3%ADtulo%202%20-%20Capa%20de%20aplicaci%C3%B3n.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Laboratorios y entrevista →](10%20-%20Laboratorios%20y%20entrevista.md)

## Preguntas de repaso del Capítulo 2

### Sección 2.1

**R1.** Enumere cinco aplicaciones de Internet no propietarias y los protocolos de capa de aplicación que utilizan.

**R2.** ¿Cuál es la diferencia entre arquitectura de red y arquitectura de aplicación?

**R3.** En una sesión de comunicación entre un par de procesos, ¿qué proceso es el cliente y cuál es el servidor?

**R4.** Para una aplicación *peer-to-peer* (P2P) de intercambio de archivos, ¿está de acuerdo con la afirmación «no existe noción de lado cliente y lado servidor en una sesión de comunicación»? ¿Por qué sí o por qué no?

**R5.** ¿Qué información utiliza un proceso que se ejecuta en un *host* para identificar a un proceso que se ejecuta en otro *host*?

**R6.** Suponga que desea realizar una transacción desde un cliente remoto hacia un servidor lo más rápido posible. ¿Utilizaría UDP o TCP? ¿Por qué?

**R7.** En referencia a la Figura 2.4, observamos que ninguna de las aplicaciones listadas en la Figura 2.4 requiere al mismo tiempo ausencia de pérdida de datos y restricciones de temporización. ¿Puede concebir una aplicación que requiera ausencia de pérdida de datos y que también sea altamente sensible al tiempo?

**R8.** Enumere las cuatro grandes clases de servicios que puede proporcionar un protocolo de transporte. Para cada clase de servicio, indique si UDP o TCP (o ambos) proporciona dicho servicio.

**R9.** Recuerde que TCP puede mejorarse con TLS para proporcionar servicios de seguridad de proceso a proceso, incluido el cifrado. ¿Opera TLS en la capa de transporte o en la capa de aplicación? Si el desarrollador de la aplicación desea que TCP se mejore con TLS, ¿qué debe hacer?

### Secciones 2.2–2.5

**R10.** ¿Qué se entiende por un protocolo con *handshaking*?

**R11.** ¿Por qué HTTP, SMTP e IMAP se ejecutan sobre TCP en lugar de sobre UDP?

**R12.** Considere un sitio de comercio electrónico que desea mantener un registro de compras para cada uno de sus clientes. Describa cómo se puede lograr esto mediante *cookies*.

**R13.** Describa cómo la caché web (*web cache*) puede reducir el retardo al recibir un objeto solicitado. ¿Reducirá la caché web el retardo para todos los objetos solicitados por un usuario o solo para algunos? ¿Por qué?

**R14.** Conéctese mediante `telnet` a un servidor web y envíe un mensaje de solicitud multilínea. Incluya en el mensaje de solicitud la línea de cabecera `If-modified-since:` para forzar un mensaje de respuesta con el código de estado `304 Not Modified`.

**R15.** Enumere varias aplicaciones populares de mensajería. ¿Utilizan los mismos protocolos que SMS?

**R16.** Suponga que Alice, con una cuenta de correo electrónico basada en web (como Hotmail o Gmail), envía un mensaje a Bob, quien accede a su correo desde su servidor de correo mediante IMAP. Explique cómo llega el mensaje desde el *host* de Alice hasta el *host* de Bob. Asegúrese de enumerar la serie de protocolos de capa de aplicación que se utilizan para trasladar el mensaje entre ambos *hosts*.

**R17.** Imprima la cabecera de un mensaje de correo electrónico que haya recibido recientemente. ¿Cuántas líneas de cabecera `Received:` hay? Analice cada una de las líneas de cabecera del mensaje.

**R18.** ¿Cuál es el problema de bloqueo de cabecera de línea (HOL, *Head-of-Line*) en HTTP/1.1? ¿Cómo intenta resolverlo HTTP/2?

**R19.** ¿Es posible que el servidor web y el servidor de correo de una organización tengan exactamente el mismo alias para un nombre de *host* (por ejemplo, `foo.com`)? ¿Cuál sería el tipo del registro de recurso (RR) que contiene el nombre de *host* del servidor de correo?

**R20.** Revise sus correos electrónicos recibidos y examine la cabecera de un mensaje enviado por un usuario con una dirección de correo `.edu`. ¿Es posible determinar a partir de la cabecera la dirección IP del *host* desde el que se envió el mensaje? Haga lo mismo para un mensaje enviado desde una cuenta de Gmail.

### Sección 2.5

**R21.** En BitTorrent, suponga que Alice proporciona *chunks* a Bob durante un intervalo de 30 segundos. ¿Devolverá Bob necesariamente el favor y proporcionará *chunks* a Alice en ese mismo intervalo? ¿Por qué sí o por qué no?

**R22.** Considere un nuevo *peer*, Alice, que se une a BitTorrent sin poseer ningún *chunk*. Al no tener ningún *chunk*, no puede convertirse en uno de los cuatro mejores proveedores de subida para ninguno de los demás *peers*, ya que no tiene nada que subir. Entonces, ¿cómo obtendrá Alice su primer *chunk*?

**R23.** ¿Qué es una red superpuesta (*overlay network*)? ¿Incluye *routers*? ¿Cuáles son las aristas en la red superpuesta?

### Sección 2.6

**R24.** Las CDN suelen adoptar una de dos filosofías diferentes para la ubicación de servidores. Nómbrelas y descríbalas brevemente.

**R25.** Además de las consideraciones relacionadas con la red, como el retardo, la pérdida y el rendimiento de ancho de banda, existen otros factores importantes al diseñar una estrategia de selección de servidores en una CDN. ¿Cuáles son?

### Sección 2.7

**R26.** En la Sección 2.7, el servidor UDP descrito necesitaba solo un *socket*, mientras que el servidor TCP necesitaba dos *sockets*. ¿Por qué? Si el servidor TCP tuviera que soportar $n$ conexiones simultáneas, cada una proveniente de un *host* cliente diferente, ¿cuántos *sockets* necesitaría el servidor TCP?

**R27.** En la aplicación cliente-servidor sobre TCP descrita en la Sección 2.7, ¿por qué debe ejecutarse el programa servidor antes que el programa cliente? En la aplicación cliente-servidor sobre UDP, ¿por qué puede ejecutarse el programa cliente antes que el programa servidor?

## Problemas

**P1.** ¿Verdadero o falso?

- **a.** Un usuario solicita una página web que consta de algo de texto y tres imágenes. Para esta página, el cliente enviará un mensaje de solicitud y recibirá cuatro mensajes de respuesta.
- **b.** Dos páginas web distintas (por ejemplo, `www.mit.edu/research.html` y `www.mit.edu/students.html`) pueden enviarse a través de la misma conexión persistente.
- **c.** Con conexiones no persistentes entre el navegador y el servidor de origen, es posible que un único segmento TCP transporte dos mensajes de solicitud HTTP distintos.
- **d.** La cabecera `Date:` en el mensaje de respuesta HTTP indica cuándo se modificó por última vez el objeto incluido en la respuesta.
- **e.** Los mensajes de respuesta HTTP nunca tienen un cuerpo de mensaje vacío.

**P2.** SMS, iMessage, WeChat y WhatsApp son sistemas de mensajería en tiempo real para teléfonos inteligentes. Después de investigar en Internet, escriba un párrafo sobre los protocolos que utiliza cada uno de estos sistemas. Luego, escriba un párrafo explicando en qué se diferencian.

**P3.** Considere un cliente HTTP que desea recuperar un documento web en una URL determinada. La dirección IP del servidor HTTP es inicialmente desconocida. ¿Qué protocolos de capa de transporte y de capa de aplicación, además de HTTP, se necesitan en este escenario?

**P4.** Considere la siguiente cadena de caracteres ASCII que fue capturada por Wireshark cuando el navegador envió un mensaje HTTP `GET` (es decir, este es el contenido real de un mensaje HTTP `GET`). Los caracteres `<cr><lf>` corresponden a los caracteres de retorno de carro y salto de línea (es decir, la cadena `<cr>` en el texto siguiente representa el carácter único de retorno de carro que estaba contenido en ese punto de la cabecera HTTP). Responda a las siguientes preguntas, indicando en qué parte del mensaje HTTP `GET` siguiente encuentra la respuesta.

```http
GET /cs453/index.html HTTP/1.1<cr><lf>
Host: gaia.cs.umass.edu<cr><lf>
User-Agent: Mozilla/5.0 (Windows;U; Windows NT 5.1; en-US; rv:1.7.2) Gecko/20040804 Netscape/7.2 (ax) <cr><lf>
Accept:ext/xml, application/xml, application/xhtml+xml, text/html;q=0.9, text/plain;q=0.8,image/png,*/*;q=0.5<cr><lf>
Accept-Language: en-us,en;q=0.5<cr><lf>
Accept-Encoding: zip,deflate<cr><lf>
Accept-Charset: ISO-8859-1,utf-8;q=0.7,*;q=0.7<cr><lf>
Keep-Alive: 300<cr><lf>
Connection:keep-alive<cr><lf>
<cr><lf>
```

- **a.** ¿Cuál es la URL del documento solicitado por el navegador?
- **b.** ¿Qué versión de HTTP está ejecutando el navegador?
- **c.** ¿El navegador solicita una conexión no persistente o una conexión persistente?
- **d.** ¿Cuál es la dirección IP del *host* en el que se está ejecutando el navegador?
- **e.** ¿Qué tipo de navegador inicia este mensaje? ¿Por qué es necesario incluir el tipo de navegador en un mensaje de solicitud HTTP?

**P5.** El texto siguiente muestra la respuesta enviada por el servidor ante el mensaje HTTP `GET` del problema anterior. Responda a las siguientes preguntas, indicando en qué parte del mensaje siguiente encuentra la respuesta.

```http
HTTP/1.1 200 OK<cr><lf>
Date: Tue, 07 Mar 2008 12:39:45GMT<cr><lf>
Server: Apache/2.0.52 (Fedora)<cr><lf>
Last-Modified: Sat, 10 Dec2005 18:27:46 GMT<cr><lf>
ETag: "526c3-f22-a88a4c80"<cr><lf>
Accept-Ranges: bytes<cr><lf>
Content-Length: 3874<cr><lf>
Keep-Alive: timeout=max=100<cr><lf>
Connection: Keep-Alive<cr><lf>
Content-Type: text/html; charset=ISO-8859-1<cr><lf>
<cr><lf>
<!doctype html public "-//w3c//dtd html 4.0transitional//en"><lf>
<html><lf>
<head><lf>
 <meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1"><lf>
 <meta name="GENERATOR" content="Mozilla/4.79 [en] (Windows NT 5.0; U) Netscape]"><lf>
 <title>CMPSCI 453 / 591 / NTU-ST550ASpring 2005 homepage</title><lf>
</head><lf>
<sigue mucho más texto del documento (no mostrado)>
```

- **a.** ¿Pudo el servidor encontrar el documento correctamente o no? ¿A qué hora se proporcionó la respuesta con el documento?
- **b.** ¿Cuándo fue modificado el documento por última vez?
- **c.** ¿Cuántos bytes tiene el documento que se está devolviendo?
- **d.** ¿Cuáles son los primeros 5 bytes del documento que se está devolviendo? ¿Aceptó el servidor una conexión persistente?

**P6.** Obtenga la especificación de HTTP/1.1 (RFC 2616). Responda a las siguientes preguntas:

- **a.** Explique el mecanismo utilizado para señalizar entre el cliente y el servidor que se está cerrando una conexión persistente. ¿Puede señalizar el cierre de una conexión el cliente, el servidor o ambos?
- **b.** ¿Qué servicios de cifrado proporciona HTTP?
- **c.** ¿Puede un cliente abrir tres o más conexiones simultáneas con un servidor determinado?
- **d.** Tanto un servidor como un cliente pueden cerrar una conexión de transporte entre ambos si cualquiera de los dos detecta que la conexión ha permanecido inactiva durante algún tiempo. ¿Es posible que un extremo comience a cerrar una conexión mientras el otro extremo está transmitiendo datos a través de ella? Explique.

**P7.** Suponga que en su navegador web hace clic en un enlace para obtener una página web. La dirección IP de la URL asociada no está almacenada en caché en su *host* local, por lo que es necesaria una consulta DNS para obtenerla. Suponga que se visitan $n$ servidores DNS antes de que su *host* reciba la dirección IP desde DNS; las visitas sucesivas incurren en un RTT de $\text{RTT}_1, \dots, \text{RTT}_n$. Suponga además que la página web asociada al enlace contiene exactamente un objeto, consistente en una pequeña cantidad de texto HTML. Sea $\text{RTT}_0$ el RTT entre el *host* local y el servidor que contiene el objeto. Suponiendo un tiempo de transmisión nulo para el objeto, ¿cuánto tiempo transcurre desde que el cliente hace clic en el enlace hasta que recibe el objeto?

**P8.** En referencia al Problema P7, suponga que el archivo HTML hace referencia a ocho objetos muy pequeños alojados en el mismo servidor. Despreciando los tiempos de transmisión, ¿cuánto tiempo transcurre con:

- **a.** HTTP no persistente sin conexiones TCP paralelas?
- **b.** HTTP no persistente con el navegador configurado para 6 conexiones paralelas?
- **c.** HTTP persistente?

**P9.** Considere la Figura 2.12, en la que existe una red institucional conectada a Internet. Suponga que el tamaño promedio de los objetos es de $1\,000\,000$ bits y que la tasa promedio de solicitudes desde los navegadores de la institución hacia los servidores de origen es de 16 solicitudes por segundo. Suponga también que el tiempo que transcurre desde que el *router* del lado de Internet del enlace de acceso reenvía una solicitud HTTP hasta que recibe la respuesta es de tres segundos en promedio (véase la Sección 2.2.5). Modele el tiempo de respuesta promedio total como la suma del retardo de acceso promedio (es decir, el retardo desde el *router* de Internet hasta el *router* institucional) y el retardo promedio de Internet. Para el retardo de acceso promedio, utilice $\Delta / (1 - \Delta \beta)$, donde $\Delta$ es el tiempo promedio requerido para enviar un objeto a través del enlace de acceso y $\beta$ es la tasa de llegada de objetos al enlace de acceso.

- **a.** Calcule el tiempo de respuesta promedio total.
- **b.** Ahora suponga que se instala una caché en la LAN institucional. Suponga que la tasa de fallos (*miss rate*) es de $0.4$. Calcule el tiempo de respuesta total.

**P10.** Considere un enlace corto de 10 metros sobre el cual un emisor puede transmitir a una tasa de 150 bits/s en ambas direcciones. Suponga que los paquetes que contienen datos tienen una longitud de $100\,000$ bits y que los paquetes que solo contienen control (por ejemplo, ACK o *handshaking*) tienen una longitud de 200 bits. Suponga que $N$ conexiones paralelas obtienen cada una $1/N$ del ancho de banda del enlace. Ahora considere el protocolo HTTP y suponga que cada objeto descargado tiene una longitud de 100 Kbits, y que el objeto descargado inicialmente contiene 10 objetos referenciados del mismo emisor. ¿Tendría sentido realizar descargas paralelas mediante instancias paralelas de HTTP no persistente en este caso? Ahora considere HTTP persistente. ¿Espera ganancias significativas respecto al caso no persistente? Justifique y explique su respuesta.

**P11.** Considere el escenario introducido en el problema anterior. Ahora suponga que el enlace es compartido por Bob con otros cuatro usuarios. Bob utiliza instancias paralelas de HTTP no persistente, y los otros cuatro usuarios utilizan HTTP no persistente sin descargas paralelas.

- **a.** ¿Las conexiones paralelas de Bob le ayudan a obtener páginas web más rápido? ¿Por qué sí o por qué no?
- **b.** Si los cinco usuarios abren cinco instancias paralelas de HTTP no persistente, ¿seguirían siendo beneficiosas las conexiones paralelas de Bob? ¿Por qué sí o por qué no?

**P12.** Escriba un programa TCP sencillo para un servidor que acepte líneas de entrada de un cliente y las imprima en la salida estándar del servidor. (Puede hacerlo modificando el programa `TCPServer.py` del texto.) Compile y ejecute su programa. En cualquier otra máquina que cuente con un navegador web, configure el servidor *proxy* del navegador apuntando al *host* que está ejecutando su programa servidor; configure también el número de puerto de manera adecuada. Su navegador debería enviar ahora sus mensajes de solicitud `GET` a su servidor, y su servidor debería mostrar los mensajes en su salida estándar. Utilice esta plataforma para determinar si su navegador genera mensajes `GET` condicionales para los objetos almacenados en caché localmente.

**P13.** Considere el envío a través de HTTP/2 de una página web que consta de un clip de video y cinco imágenes. Suponga que el clip de video se transporta como 2000 tramas (*frames*) y que cada imagen tiene tres tramas.

- **a.** Si todas las tramas de video se envían primero sin intercalado, ¿cuántos «tiempos de trama» se necesitan hasta que se envíen las cinco imágenes?
- **b.** Si las tramas se intercalan, ¿cuántos tiempos de trama se necesitan hasta que se envíen las cinco imágenes?

**P14.** Considere la página web del Problema P13. Ahora se emplea la priorización de HTTP/2. Suponga que se da prioridad a todas las imágenes sobre el clip de video, y que se da prioridad a la primera imagen sobre la segunda, a la segunda sobre la tercera, y así sucesivamente. ¿Cuántos tiempos de trama se necesitarán hasta que se envíe la segunda imagen?

**P15.** ¿Cuál es la diferencia entre `MAIL FROM:` en SMTP y `From:` en el propio mensaje de correo?

**P16.** ¿Cómo marca SMTP el final del cuerpo de un mensaje? ¿Cómo lo hace HTTP? ¿Puede HTTP usar el mismo método que SMTP para marcar el final del cuerpo de un mensaje? Explique.

**P17.** Lea la RFC 5321 sobre SMTP. ¿Qué significa MTA? Considere el siguiente correo electrónico de *spam* recibido (modificado a partir de un correo *spam* real). Suponiendo que solo el originador de este correo *spam* es malicioso y que todos los demás *hosts* son honestos, identifique el *host* malicioso que ha generado este correo *spam*.

```text
From - Fri Nov 07 13:41:30 2008
Return-Path: <tennis5@pp33head.com>
Received: from barmail.cs.umass.edu (barmail.cs.umass.edu [128.119.240.3]) by cs.umass.edu (8.13.1/8.12.6) for <hg@cs.umass.edu>; Fri, 7 Nov 2008 13:27:10 -0500
Received: from asusus-4b96 (localhost [127.0.0.1]) by barmail.cs.umass.edu (Spam Firewall) for <hg@cs.umass.edu>; Fri, 7 Nov 2008 13:27:07 -0500 (EST)
Received: from asusus-4b96 ([58.88.21.177]) by barmail.cs.umass.edu for <hg@cs.umass.edu>; Fri, 07 Nov 2008 13:27:07 -0500 (EST)
Received: from [58.88.21.177] by inbnd55.exchangeddd.com; Sat, 8 Nov 2008 01:27:07 +0700
From: "Jonny" <tennis5@pp33head.com>
To: <hg@cs.umass.edu>
Subject: How to secure your savings
```

**P18.**

- **a.** ¿Qué es una base de datos `whois`?
- **b.** Utilice varias bases de datos `whois` en Internet para obtener los nombres de dos servidores DNS. Indique qué bases de datos `whois` utilizó.
- **c.** Utilice `nslookup` en su *host* local para enviar consultas DNS a tres servidores DNS: su servidor DNS local y los dos servidores DNS que encontró en el apartado (b). Pruebe a consultar registros de tipo `A`, `NS` y `MX`. Resuma sus hallazgos.
- **d.** Utilice `nslookup` para encontrar un servidor web que tenga múltiples direcciones IP. ¿Tiene múltiples direcciones IP el servidor web de su institución (universidad o empresa)?
- **e.** Utilice la base de datos `whois` de ARIN para determinar el rango de direcciones IP utilizado por su universidad.
- **f.** Describa cómo un atacante puede utilizar las bases de datos `whois` y la herramienta `nslookup` para realizar tareas de reconocimiento sobre una institución antes de lanzar un ataque.
- **g.** Analice por qué las bases de datos `whois` deberían estar disponibles públicamente.

**P19.** En este problema utilizaremos la útil herramienta `dig`, disponible en *hosts* Unix y Linux, para explorar la jerarquía de servidores DNS. Recuerde que en la Figura 2.19 un servidor DNS de la jerarquía DNS delega una consulta DNS a un servidor DNS situado en un nivel inferior devolviendo al cliente DNS el nombre de dicho servidor DNS de nivel inferior. Lea primero la página del manual (`man`) de `dig` y luego responda a las siguientes preguntas.

- **a.** Comenzando por un servidor DNS raíz (uno de los servidores raíz `[a-m].root-servers.net`), inicie una secuencia de consultas con `dig` para obtener la dirección IP del servidor web de su departamento. Muestre la lista de nombres de servidores DNS en la cadena de delegación que responde a su consulta.
- **b.** Repita el apartado (a) para varios sitios web populares, como `google.com`, `yahoo.com` o `amazon.com`.

**P20.** Suponga que puede acceder a las cachés de los servidores DNS locales de su departamento. ¿Puede proponer una forma de determinar aproximadamente cuáles son los servidores web (fuera de su departamento) más populares entre los usuarios de su departamento? Explique.

**P21.** Suponga que su departamento cuenta con un servidor DNS local para todas las computadoras del departamento. Usted es un usuario común (es decir, no es un administrador de red ni de sistemas). ¿Puede determinar si probablemente se accedió a un sitio web externo desde una computadora de su departamento hace un par de segundos? Explique.

**P22.** Considere la distribución de un archivo de $F = 20\text{ Gbits}$ a $N$ *peers*. El servidor tiene una tasa de subida de $u_s = 30\text{ Mbps}$, y cada *peer* tiene una tasa de descarga de $d_i = 2\text{ Mbps}$ y una tasa de subida de $u$. Para $N = 10$, $100$ y $1000$, y $u = 300\text{ Kbps}$, $700\text{ Kbps}$ y $2\text{ Mbps}$, elabore una tabla que indique el tiempo mínimo de distribución para cada combinación de $N$ y $u$, tanto para la distribución cliente-servidor como para la distribución P2P.

**P23.** Considere la distribución de un archivo de $F$ bits a $N$ *peers* utilizando una arquitectura cliente-servidor. Suponga un modelo fluido en el que el servidor puede transmitir simultáneamente a múltiples *peers*, enviando a cada *peer* a tasas diferentes, siempre que la tasa combinada no supere $u_s$.

- **a.** Suponga que $u_s / N \le d_{\min}$. Especifique un esquema de distribución que tenga un tiempo de distribución de $NF / u_s$.
- **b.** Suponga que $u_s / N \ge d_{\min}$. Especifique un esquema de distribución que tenga un tiempo de distribución de $F / d_{\min}$.
- **c.** Concluya que el tiempo mínimo de distribución está dado en general por $\max\{NF / u_s,\, F / d_{\min}\}$.

**P24.** Considere la distribución de un archivo de $F$ bits a $N$ *peers* utilizando una arquitectura P2P. Suponga un modelo fluido. Por simplicidad, suponga que $d_{\min}$ es muy grande, de modo que el ancho de banda de descarga de los *peers* nunca constituye un cuello de botella.

- **a.** Suponga que $u_s \le (u_s + u_1 + \dots + u_N) / N$. Especifique un esquema de distribución que tenga un tiempo de distribución de $F / u_s$.
- **b.** Suponga que $u_s \ge (u_s + u_1 + \dots + u_N) / N$. Especifique un esquema de distribución que tenga un tiempo de distribución de $NF / (u_s + u_1 + \dots + u_N)$.
- **c.** Concluya que el tiempo mínimo de distribución está dado en general por $\max\{F / u_s,\, NF / (u_s + u_1 + \dots + u_N)\}$.

**P25.** Considere una red superpuesta (*overlay network*) con $N$ *peers* activos, en la que cada par de *peers* mantiene una conexión TCP activa. Además, suponga que las conexiones TCP atraviesan un total de $M$ *routers*. ¿Cuántos nodos y cuántas aristas hay en la red superpuesta correspondiente?

**P26.** Suponga que Bob se une a un *torrent* de BitTorrent, pero no desea subir ningún dato a los demás *peers* (lo que se conoce como *free-riding*).

- **a.** Bob afirma que puede recibir una copia completa del archivo compartido por el *swarm*. ¿Es posible la afirmación de Bob? ¿Por qué sí o por qué no?
- **b.** Bob afirma además que puede hacer su *free-riding* aún más eficiente utilizando un conjunto de múltiples computadoras (con direcciones IP distintas) en el laboratorio de computación de su departamento. ¿Cómo puede lograrlo?

**P27.** Considere un sistema DASH en el que existen $N$ versiones de video (a $N$ tasas y calidades diferentes) y $N$ versiones de audio (a $N$ tasas y calidades diferentes). Suponga que deseamos permitir que el reproductor elija en cualquier momento cualquiera de las $N$ versiones de video y cualquiera de las $N$ versiones de audio.

- **a.** Si creamos archivos de modo que el audio esté mezclado con el video, para que el servidor envíe un único flujo multimedia en un momento dado, ¿cuántos archivos necesitará almacenar el servidor (cada uno con una URL diferente)?
- **b.** Si en su lugar el servidor envía los flujos de audio y video por separado y hace que el cliente sincronice ambos flujos, ¿cuántos archivos necesitará almacenar el servidor?

**P28.** Instale y compile los programas de Python `TCPClient` y `UDPClient` en un *host*, y `TCPServer` y `UDPServer` en otro *host*.

- **a.** Suponga que ejecuta `TCPClient` antes de ejecutar `TCPServer`. ¿Qué sucede? ¿Por qué?
- **b.** Suponga que ejecuta `UDPClient` antes de ejecutar `UDPServer`. ¿Qué sucede? ¿Por qué?
- **c.** ¿Qué sucede si utiliza números de puerto diferentes en el lado del cliente y en el lado del servidor?

**P29.** Suponga que en `UDPClient.py`, después de crear el *socket*, añadimos la línea:

```python
clientSocket.bind(('', 5432))
```

¿Será necesario modificar `UDPServer.py`? ¿Cuáles son los números de puerto de los *sockets* en `UDPClient` y `UDPServer`? ¿Cuáles eran antes de realizar este cambio?

**P30.** ¿Puede configurar su navegador para abrir múltiples conexiones simultáneas hacia un sitio web? ¿Cuáles son las ventajas y desventajas de tener un gran número de conexiones TCP simultáneas?

**P31.** Hemos visto que los *sockets* TCP de Internet tratan los datos enviados como un flujo de bytes, mientras que los *sockets* UDP reconocen límites de mensajes. ¿Cuáles son una ventaja y una desventaja de una API orientada a bytes frente a una API que reconozca y preserve explícitamente los límites de mensajes definidos por la aplicación?

**P32.** ¿Qué es el servidor web Apache? ¿Cuánto cuesta? ¿Qué funcionalidades ofrece actualmente? Puede consultar Wikipedia para responder a esta pregunta.

---

[← 2.8 Resumen](08%20-%202.8%20-%20Resumen.md) | [Índice Cap. 2](00%20-%20Cap%C3%ADtulo%202%20-%20Capa%20de%20aplicaci%C3%B3n.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Laboratorios y entrevista →](10%20-%20Laboratorios%20y%20entrevista.md)
