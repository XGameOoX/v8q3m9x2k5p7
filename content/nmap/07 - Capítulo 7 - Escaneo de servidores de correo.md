# Capítulo 7: Escaneo de servidores de correo

[← Capítulo 6](06%20-%20Cap%C3%ADtulo%206%20-%20Escaneo%20de%20bases%20de%20datos.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 8 →](08%20-%20Cap%C3%ADtulo%208%20-%20Escaneo%20de%20sistemas%20Windows.md)

Los servidores de correo están presentes en casi cualquier organización, ya que el correo electrónico se ha consolidado como el canal de comunicación preferido. La importancia del rol que desempeñan los servidores de correo depende de la información que almacenan. Los atacantes suelen comprometer una cuenta de correo electrónico para luego hacerse con el control de todas las demás cuentas que encuentren en el buzón, y recuperar otras credenciales mediante la función de recuperación de contraseña disponible en casi cualquier aplicación web. En ocasiones, las cuentas comprometidas simplemente se espían durante meses sin que nadie lo note, e incluso pueden ser utilizadas de forma abusiva por *spammers*. Por lo tanto, cualquier buen administrador de sistemas sabe que es esencial contar con un servidor de correo seguro.

En este capítulo repasaré distintas tareas del *Nmap Scripting Engine* (NSE) para administrar y monitorizar servidores de correo. También mostraré la vertiente ofensiva disponible para los auditores de seguridad (*penetration testers*). Cubriremos los protocolos de correo más populares, como SMTP, POP3 e IMAP.

Revisaremos tareas como la obtención de capacidades, la enumeración de usuarios e incluso la auditoría de contraseñas por fuerza bruta para protocolos relacionados con el correo.

Este capítulo cubre las siguientes recetas:

- Detección de *open relays* SMTP
- Auditoría por fuerza bruta de contraseñas SMTP
- Detección de servidores SMTP sospechosos
- Enumeración de nombres de usuario SMTP
- Auditoría por fuerza bruta de contraseñas IMAP
- Obtención de las capacidades de un servidor IMAP
- Auditoría por fuerza bruta de contraseñas POP3
- Obtención de las capacidades de un servidor POP3
- Obtención de información de servidores SMTP con autenticación NTLM

## Detección de *open relays* SMTP

Los *open relays* (retransmisores abiertos) son servidores de correo inseguros que permiten que dominios de terceros los utilicen sin autorización. Son explotados por *spammers* y actores de *phishing*, y representan un riesgo grave para las organizaciones, ya que las listas negras públicas de *spam* pueden incluir estos servidores de retransmisión y afectar a toda una organización que depende de que sus correos lleguen a destino.

Esta receta muestra cómo detectar *open relays* SMTP con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -sV --script smtp-open-relay -v <target>
```

La salida devuelve el número de pruebas superadas si el servidor SMTP es un *open relay*, junto con la combinación de comandos utilizada:

```text
Host script results:
| smtp-open-relay: Server is an open relay (1/16 tests)
|_MAIL FROM:<antispam@insecure.org> -> RCPT TO:
<relaytest@insecure.org>
```

### Cómo funciona...

El script `smtp-open-relay` fue enviado por *Arturo Buanzo Busleiman* e intenta 16 pruebas distintas para determinar si un servidor SMTP permite la retransmisión abierta (*open relaying*). Si el modo detallado (*verbose*) está activado, también devuelve los comandos que lograron retransmitir los correos correctamente.

La combinación de comandos está codificada de forma fija (*hardcoded*) en el script, y las pruebas consisten en distintos formatos de cadenas para las direcciones de destino y de origen:

```text
MAIL FROM:<user@domain.com>
250 Address Ok. RCPTTO:<user@adomain.com>
250 user@adomain.com OK
```

Si se recibe una respuesta `503`, el script finaliza, ya que esto indica que el servidor está protegido mediante autenticación y no es un *open relay*.

El script `smtp-open-relay` se ejecuta si los puertos `25`, `465` y `587` están abiertos, o si se detectan los servicios `smtp`, `smtps` o `submission` en el *host* objetivo (`-sV --script smtp-open- relay`).

### Hay más...

Puedes especificar una dirección IP o un nombre de dominio alternativo configurando los argumentos de script `smtp-open-relay.ip` y `smtp-open-relay.domain`:

```bash
$ nmap -sV --script smtp-open-relay --script-args smtp-open- relay.ip=<ip> <target>
$ nmap -sV --script smtp-open-relay --script-args smtp-open- relay.domain=<domain> <target>
```

Establece las direcciones de correo de origen y destino utilizadas en las pruebas con los argumentos de script `smtp-open-relay.to` y `smtp-open-relay.from`, respectivamente:

```bash
$ nmap -sV --script smtp-open-relay -v --script-args smtp-open- relay.to=<Destination>,smtp-open-relay.from=<Source> <target>
```

Esto te permitirá controlar y verificar que el servidor SMTP está retransmitiendo tal como se espera si te configuras a ti mismo como destinatario y recibes el correo electrónico.

## Fuerza bruta de contraseñas SMTP

Los servidores de correo suelen almacenar información muy sensible. Las organizaciones deben aplicar políticas de contraseñas robustas, por lo que los *penetration testers* necesitan realizar auditorías de contraseñas por fuerza bruta contra ellos para detectar contraseñas débiles.

Esta receta te mostrará cómo lanzar ataques de diccionario contra servidores SMTP con Nmap.

### Cómo hacerlo...

Para lanzar un ataque de diccionario contra un servidor SMTP con Nmap, introduce el siguiente comando:

```bash
$ nmap -p25 --script smtp-brute <target>
```

Si se encuentran credenciales válidas, se incluirán en la sección de salida del script:

```text
PORT STATE SERVICE REASON
25/tcp     open stmp syn-ack
| smtp-brute:
|    Accounts
|    acc0:test - Valid credentials
|    acc1:test - Valid credentials
|    acc3:password - Valid credentials
|    acc4:12345 - Valid credentials
|    Statistics
|_   Performed 3190 guesses in 81 seconds, average tps: 39
```

### Cómo funciona...

El script NSE `smtp-brute` fue aportado por *Patrik Karlsson*. Realiza auditorías de contraseñas por fuerza bruta contra servidores SMTP. Admite los siguientes métodos de autenticación: `LOGIN`, `PLAIN`, `CRAM-MD5`, `DIGEST-MD5` y `NTLM`.

De forma predeterminada, el script utiliza los diccionarios `/nselib/data/usernames.lst` y `/nselib/data/passwords.lst`, aunque puede modificarse fácilmente para usar listas de palabras alternativas.

Los argumentos `-p25 --script smtp-brute` hacen que Nmap ejecute el script NSE `smtp-brute` si se detecta un servidor SMTP escuchando en el puerto `25`.

### Hay más...

Ejecutar el script `smtp-brute` sin argumentos rara vez devolverá cuentas válidas, ya que la mayoría de los servidores de correo requieren un nombre de dominio completamente cualificado (*FQDN*) para autenticarse. Por eso es muy recomendable personalizar la lista de nombres de usuario antes de iniciar la auditoría de contraseñas por fuerza bruta.

> [!important] Nota importante
> El script NSE `smtp-brute` depende de la biblioteca `brute`, que es altamente configurable. Consulta el *Apéndice B*, *Opciones de auditoría de contraseñas por fuerza bruta*, para conocer más sobre las opciones avanzadas.

## Detección de servidores SMTP sospechosos

Los servidores comprometidos pueden tener instalados servidores SMTP no autorizados (*rogue SMTP servers*) de los que abusan los *spammers*. Los administradores de sistemas pueden utilizar Nmap para supervisar los servidores de correo en su red.

Esta receta muestra cómo detectar servidores SMTP no autorizados con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -sV --script smtp-strangeport <target>
```

Si se encuentra un servidor de correo en un puerto no estándar, se informará en la sección de salida del script:

```text
PORT STATE SERVICE    VERSION
9999/tcp open   ssl/smtp Postfix smtpd
|_smtp-strangeport: Mail server on unusual port: possible malware
```

### Cómo funciona...

El script `smtp-strangeport` fue aportado por *Diman Todorov*. Detecta servidores SMTP que se ejecutan en puertos no estándar, lo cual es un indicador de servidores de correo no autorizados. Si se detecta un servidor SMTP ejecutándose en un puerto distinto de `25`, `465` y `587`, este script te lo notificará.

Los argumentos `-sV --script smtp-strangeport` hacen que Nmap inicie la detección de servicios y lance el script NSE `smtp-strangeport`, el cual comparará los números de puerto en los que se encontraron servidores SMTP con los puertos conocidos `25`, `465` y `587`.

### Hay más...

Podemos usar este script para configurar un sistema de monitorización para tu servidor de correo que te notifique si se detecta un servidor SMTP no autorizado. Primero, crea la carpeta `/usr/local/share/nmap-mailmon/`.

Escanea tu *host* y guarda los resultados en el directorio `mailmon` que acabamos de crear:

```bash
$nmap -oX /usr/local/share/nmap-mailmon/base.xml -sV -p- -Pn <target>
```

El archivo resultante se utilizará para comparar resultados y debe reflejar tu lista conocida de servicios. Ahora, crea el archivo `nmap-mailmon.sh`:

```lua
#!/bin/bash
#Bash script to e-mail admin when changes are detected in a network using Nmap and Ndiff.
#
#Don't forget to adjust the CONFIGURATION variables.
#Paulino Calderon<paulino@calderonpale.com>
#
#CONFIGURATION
# NETWORK="YOURDOMAIN.COM" ADMIN=YOUR@E-MAIL.COM
NMAP_FLAGS="-sV -Pn -p- --script smtp-strangeport" BASE_PATH=/usr/local/share/nmap-mailmon/ BIN_PATH=/usr/local/bin/
BASE_FILE=base.xml NDIFF_FILE=ndiff.log NEW_RESULTS_FILE=newscanresults.xml BASE_RESULTS="$BASE_PATH$BASE_FILE"
NEW_RESULTS="$BASE_PATH$NEW_RESULTS_FILE" NDIFF_RESULTS="$BASE_PATH$NDIFF_FILE"
if [ -f $BASE_RESULTS ]
then
echo "Checking host $NETWORK"
${BIN_PATH}nmap -oX $NEW_RESULTS $NMAP_FLAGS $NETWORK
${BIN_PATH}ndiff $BASE_RESULTS $NEW_RESULTS> $NDIFF_RESULTS
if [ $(cat $NDIFF_RESULTS | wc -l) -gt 0 ] then
echo "Network changes detected in $NETWORK"
cat $NDIFF_RESULTS
echo "Alerting admin $ADMIN"
mail -s "Network changes detected in $NETWORK" $ADMIN <
$NDIFF_RESULTS
fi fi
```

Ahora actualiza los siguientes valores de configuración:

```text
NETWORK="YOURDOMAIN.COM" ADMIN=YOUR@E-MAIL.COM
NMAP_FLAGS="-sV -Pn -p- -T4 --script smtp-strangeport" BASE_PATH=/usr/local/share/nmap-mailmon/ BIN_PATH=/usr/local/bin/
BASE_FILE=base.xml NDIFF_FILE=ndiff.log NEW_RESULTS_FILE=newscanresults.xml
```

Haz ejecutable el script `nmap-mailmon.sh` con el siguiente comando:

```bash
#chmod +x /usr/local/share/nmap-mailmon/nmap-mailmon.sh
```

Ahora puedes añadir la siguiente entrada en `crontab` para ejecutar este script automáticamente:

```text
0 * * * * /usr/local/share/nmap-mon/nmap-mon.sh
```

Reinicia `cron` y habrás instalado correctamente un sistema de monitorización para tu servidor de correo que te notificará si se detecta un servidor SMTP no autorizado.

## Enumeración de nombres de usuario SMTP

Las cuentas de correo electrónico utilizadas como nombres de usuario son muy comunes en aplicaciones web. Tener acceso a una cuenta de correo electrónico podría implicar acceso a datos sensibles, incluidas más credenciales para otros servicios. Por desgracia, como auditores o atacantes, a veces ni siquiera disponemos de una lista de nombres de usuario. Por ello, encontrar usuarios válidos es uno de los primeros pasos al auditar servidores de correo. Enumerar usuarios mediante comandos SMTP puede ofrecer excelentes resultados y, gracias a NSE, podemos automatizar esta tarea.

Esta receta muestra cómo enumerar usuarios en un servidor SMTP con Nmap.

### Cómo hacerlo...

Para enumerar los usuarios de un servidor SMTP con Nmap, introduce el siguiente comando:

```bash
$ nmap -p25 --script smtp-enum-users <target>
```

Cualquier nombre de usuario encontrado se incluirá en la sección de salida del script:

```text
'Host script results:
| smtp-enum-users:
|_   RCPT, webmaster
```

### Cómo funciona...

El script `smtp-enum-users` fue escrito por *Duarte Silva* e intenta enumerar usuarios en servidores `SMTP` utilizando los comandos SMTP `RCPT`, `VRFY` y `EXPN`.

Los comandos SMTP `RCPT`, `VRFY` y `EXPN` pueden utilizarse para determinar si una cuenta existe o no en el servidor de correo. Veamos únicamente el comando `VRFY`, ya que todos funcionan de forma similar:

```text
VRFY root
250 root@domain.com VRFY eaeaea
550 eaeaea... User unknown
```

Ten en cuenta que este script solo funciona en servidores SMTP que no requieren autenticación. Verás el siguiente mensaje si ese es el caso:

```text
| smtp-enum-users:
|_   Couldn't perform user enumeration, authentication needed
```

Si conseguiste enumerar los usuarios, podría merecer la pena comprobar a continuación la robustez de sus contraseñas.

### Hay más...

Puedes elegir qué métodos probar (`RCPT`, `VRFY` y `EXPN`) y el orden en que probarlos mediante el argumento de script `smtp-enum-users.methods`:

```bash
$ nmap -p25 --script smtp-enum-users --script-args smtp-enum- users.methods={VRFY,EXPN,RCPT} <target>
$ nmap -p25 --script smtp-enum-users --script-args smtp-enum- users.methods={RCPT, VRFY} <target>
```

Para establecer un dominio diferente en los comandos SMTP, utiliza el argumento de script `smtp-enum-users.domain`:

```bash
$ nmap -p25 --script smtp-enum-users --script-args smtp-enum- users.domain=<domain> <target>
```

Ten en cuenta que estas son solo algunas de las opciones admitidas por la biblioteca.

> [!important] Nota importante
> El script NSE `smtp-enum-users` depende de la biblioteca `unpwdb`, que es altamente configurable. Consulta el *Apéndice B*, *Opciones de auditoría de contraseñas por fuerza bruta*, para conocer más sobre las opciones avanzadas.

La eficacia de los escaneos suele depender de la configuración de los argumentos del script y de la biblioteca. Es importante verificar las opciones disponibles antes de ejecutar cualquier módulo NSE. En este caso, el script no admite escribir los resultados directamente en un archivo. Debes analizar (*parse*) manualmente la lista de usuarios antes de utilizarla con otra herramienta.

## Fuerza bruta de contraseñas IMAP

Las comprobaciones de auditoría de contraseñas tienen como propósito descubrir contraseñas débiles en sistemas críticos como los servidores de correo. Las organizaciones deben evitar que los usuarios utilicen contraseñas débiles que puedan ser objeto de ataques de contraseñas por fuerza bruta.

Esta receta te mostrará cómo lanzar ataques de diccionario contra servidores IMAP con Nmap.

### Cómo hacerlo...

Para realizar una auditoría de contraseñas por fuerza bruta contra IMAP, utiliza el siguiente comando:

```bash
$ nmap -p143 --script imap-brute <target>
```

Todas las cuentas válidas encontradas se listarán en la sección de salida del script:

```text
PORT STATE SERVICE REASON
143/tcp open    imap syn-ack
| imap-brute:
|    Accounts
|    acc1:test - Valid credentials
|    webmaster:webmaster - Valid credentials
|    Statistics
|_   Performed 112 guesses in 112 seconds, average tps: 1
```

### Cómo funciona...

El script `imap-brute` fue aportado por *Patrik Karlsson* y realiza auditorías de contraseñas por fuerza bruta contra servidores IMAP. Admite autenticación `LOGIN`, `PLAIN`, `CRAM-MD5`, `DIGEST-MD5` y `NTLM`.

El argumento `-p143 --script imap-brute` indica a Nmap que lance el script `imap-brute` si se detecta IMAP ejecutándose en el puerto `143`. El script devolverá cualquier credencial válida que encuentre al iterar sobre los diccionarios definidos.

De forma predeterminada, este script utiliza las listas de usuarios y contraseñas `/nselib/data/usernames.lst` y `/nselib/data/passwords.lst`, aunque puedes cambiarlo configurando la biblioteca `brute`.

### Hay más...

Ejecutar el script `imap-brute` sin argumentos rara vez devolverá cuentas válidas, ya que la mayoría de los servidores de correo requieren un nombre de dominio completamente cualificado (*FQDN*) para autenticarse. Por eso es muy recomendable personalizar la lista de nombres de usuario antes de iniciar la auditoría de contraseñas por fuerza bruta.

> [!important] Nota importante
> El script NSE `imap-brute` depende de la biblioteca `brute`, que es altamente configurable. Consulta el *Apéndice B*, *Opciones de auditoría de contraseñas por fuerza bruta*, para conocer más sobre las opciones avanzadas.

## Obtención de las capacidades de un servidor IMAP

Los servidores IMAP pueden admitir distintas capacidades. Existe un comando llamado `Capability` que permite a los clientes listar estas capacidades admitidas por el servidor de correo, y podemos usar Nmap para automatizar esta tarea.

Esta receta te muestra cómo listar las capacidades de un servidor IMAP con Nmap.

### Cómo hacerlo...

Abre tu terminal favorita e introduce el siguiente comando de Nmap:

```bash
$ nmap -p143,993 --script imap-capabilities <target>
```

Los resultados se incluirán en la sección de salida del script:

```text
993/tcp   openssl/imap Dovecot imapd
|_imap-capabilities: LOGIN-REFERRALS completed AUTH=PLAIN OK Capability UNSELECT THREAD=REFERENCES AUTH=LOGINA0001IMAP4rev1 NAMESPACE SORT CHILDREN LITERAL+ IDLE SASL-IRMULTIAPPEND
```

### Cómo funciona...

El script `imap-capabilities` fue aportado por *Brandon Enright* e intenta listar la funcionalidad admitida por los servidores IMAP utilizando el comando `Capability` definido en la *RFC 3501*.

El argumento de script NSE `-p143,993 --script imap-capabilities` indica a Nmap que lance `imap-capabilities` si se detecta un servidor IMAP ejecutándose en el puerto `143` o `993`.

### Hay más...

Los servidores IMAP pueden ejecutarse en un puerto no estándar. Utiliza la detección de servicios de Nmap (`-sV`) y establece el puerto manualmente especificando el argumento de puerto (`-p`):

```bash
$ nmap -sV --script imap-capabilities <target>
$ nmap -sV -p1234 --script imap-capabilities <target>
```

## Fuerza bruta de contraseñas POP3

Los servidores de correo son siempre un objetivo atractivo, ya que almacenan gran cantidad de información en las organizaciones. Los atacantes pueden adivinar contraseñas débiles y acceder a datos corporativos sensibles. Como *penetration testers*, debemos detectar políticas de contraseñas mal diseñadas para prevenir estos ataques.

Esta receta te mostrará cómo lanzar ataques de diccionario contra servidores POP3 con Nmap.

### Cómo hacerlo...

Para lanzar un ataque de diccionario contra POP3 con Nmap, introduce el siguiente comando:

```bash
$ nmap -p110 --script pop3-brute <target>
```

Cualquier cuenta válida se listará en la sección de salida del script:

```text
PORT STATE SERVICE
110/tcp open    pop3
| pop3-brute: webmaster : abc123
|_acc1 : password
```

### Cómo funciona...

El script `pop3-brute` fue aportado por *Philip Pickering* y realiza auditorías de contraseñas por fuerza bruta contra servidores POP3. De forma predeterminada, este script utiliza los diccionarios `/nselib/data/usernames.lst` y `/nselib/data/passwords.lst`, aunque puedes cambiarlo configurando la biblioteca `brute`.

Los argumentos `-p110 --script pop3-brute` indican a Nmap que lance el script `pop3-brute` si se detecta IMAP ejecutándose en el puerto `143`.

### Hay más...

Ejecutar el script `pop3-brute` sin argumentos rara vez devolverá cuentas válidas, ya que la mayoría de los servidores de correo requieren un nombre de dominio completamente cualificado (*FQDN*) para autenticarse. Por eso es muy recomendable personalizar la lista de nombres de usuario antes de iniciar la auditoría de contraseñas por fuerza bruta.

> [!important] Nota importante
> El script NSE `pop3-brute` depende de la biblioteca `brute`, que es altamente configurable. Consulta el *Apéndice B*, *Opciones de auditoría de contraseñas por fuerza bruta*, para conocer más sobre las opciones avanzadas.

## Obtención de las capacidades de un servidor POP3

Los servidores de correo POP3 pueden admitir distintas capacidades definidas en la *RFC 2449*. Mediante el comando `pop3` podemos listarlas y, gracias a Nmap, podemos automatizar esta tarea e incluir esta información del servicio en los resultados de nuestro escaneo.

Esta receta te enseñará cómo listar las capacidades de un servidor de correo POP3 con Nmap.

### Cómo hacerlo...

Abre tu terminal favorita e introduce el siguiente comando de Nmap:

```bash
$ nmap -p110 --script pop3-capabilities <target>
```

Se incluirá una lista de capacidades del servidor en la sección de salida del script:

```text
PORT STATE SERVICE
110/tcp open    pop3
|_pop3-capabilities: USER CAPAUIDL TOP OK(K) RESP-CODES PIPELINING STLSSASL(PLAIN LOGIN)
```

### Cómo funciona...

El script `pop3-capabilities` fue aportado por *Philip Pickering* e intenta obtener las capacidades de servidores POP3 y POP3S. Utiliza el comando `CAPA` de POP3 para solicitar al servidor una lista de comandos admitidos. Este script también intenta obtener la cadena de versión mediante la cadena `implementation` y cualquier otra política específica del sitio.

### Hay más...

El script `pop3-capabilities` funciona con POP3 y POP3S. Los servidores de correo que se ejecutan en un puerto no estándar pueden detectarse con un escaneo de servicios de Nmap:

```bash
$ nmap -sV --script pop3-capabilities <target>
```

## Obtención de información de servidores SMTP con autenticación NTLM

Los servidores SMTP con autenticación **NT LAN Manager** (**NTLM**) de Windows divulgan información de NetBIOS, DNS y versión de compilación (*build*) del sistema operativo. Esta información resulta excelente para realizar el *fingerprinting* preciso de un sistema antes de autenticarse.

Esta receta muestra cómo usar Nmap para extraer información de servidores SMTP con autenticación NTLM habilitada.

### Cómo hacerlo...

Para obtener información de un servidor SMTP con NTLM, ejecuta el siguiente comando:

```bash
$ nmap -p25,465,587 --script smtp-ntlm-info --script-args smtp-ntlm- info.domain=<target domain> <target>
```

Los resultados incluirán información de NetBIOS, DNS y versión de compilación del sistema operativo en la sección de salida del script:

```text
25/tcp   open  smtp
| smtp-ntlm-info:
|    Target_Name: SMTP
|    NetBIOS_Domain_Name: SMTP
|    NetBIOS_Computer_Name: SMTP
|    DNS_Domain_Name: 0xdeadbeefcafe.com
|    DNS_Computer_Name: smtp.0xdeadbeefcafe.com
|    DNS_Tree_Name: 0xdeadbeefcafe.com
|_   Product_Version: 6.1.420
```

### Cómo funciona...

Los argumentos `-p25,465,587 --script smtp-ntlm-info --script-args smtp-ntlm-info.domain=<target domain>` inician el script NSE `smtp-ntlm-info` si NTLM está habilitado en los puertos SMTP.

El script `smtp-ntlm-info` fue aportado por *Justin Cacak*. Funciona enviando una solicitud de autenticación malformada que hace que el servidor responda con un mensaje `NTLMSSP` que revela la información mencionada anteriormente.

### Hay más...

El comportamiento descrito anteriormente puede observarse en otros protocolos que admiten autenticación NTLM, como HTTP, IMAP, SMTP, TELNET, NNTP y POP3. Si cualquiera de estos protocolos tiene habilitada la autenticación NTLM, divulgará la información de NetBIOS, DNS y versión de compilación del sistema operativo al enviar una solicitud de autenticación con credenciales nulas. Además, existen scripts NSE disponibles que podemos usar para aplicar rápidamente esta técnica y obtener información adicional de la red, como `http-ntlm-info`, `smtp-ntlm-info`, `telnet-ntlm-info`, `nntp-ntlm-info` y `pop3-ntlm-info`.

---

[← Capítulo 6](06%20-%20Cap%C3%ADtulo%206%20-%20Escaneo%20de%20bases%20de%20datos.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 8 →](08%20-%20Cap%C3%ADtulo%208%20-%20Escaneo%20de%20sistemas%20Windows.md)
