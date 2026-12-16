# Capítulo 8: Escaneo de sistemas Windows

[← Capítulo 7](07%20-%20Cap%C3%ADtulo%207%20-%20Escaneo%20de%20servidores%20de%20correo.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 9 →](09%20-%20Cap%C3%ADtulo%209%20-%20Escaneo%20de%20sistemas%20ICS-SCADA.md)

Las redes basadas en Windows siguen siendo el tipo de red más común en las organizaciones, principalmente gracias a la tecnología **Active Directory** (**AD**), que ayuda a los administradores de sistemas a simplificar muchas de sus tareas diarias. Aunque los sistemas Windows han avanzado mucho en materia de seguridad, todavía existen algunas configuraciones predeterminadas que podemos considerar inseguras. No solo configuraciones predeterminadas, sino también ciertas funcionalidades no deseadas, como la obtención de información del sistema a través de SMBv1 antes de la autenticación (*pre-authentication*).

Por este motivo, escanear equipos Windows es una tarea habitual para los auditores de seguridad (*penetration testers*) y administradores de sistemas, y afortunadamente Nmap dispone de abundantes recursos para ayudarnos. Existen scripts de **Nmap Scripting Engine** (**NSE**) disponibles para realizar tareas que van desde la recopilación de información hasta la detección de vulnerabilidades en estaciones de trabajo y servidores. Como usuarios avanzados de Nmap, debemos comprender qué herramientas están disponibles y, lo que es más importante, en qué plataformas y configuraciones funcionan estos scripts.

Este capítulo cubre los scripts NSE para **Server Message Block** (**SMB**), sin duda el protocolo más importante en Windows, disponibles para enumerar usuarios, carpetas compartidas, políticas e información del sistema. También abarca los scripts de detección de vulnerabilidades y configuraciones incorrectas que conviene comprobar en toda red, como las conocidas MS17-010 o MS08-067 y la puerta trasera DOUBLEPULSAR de la NSA. Al terminar este capítulo, tendrás una idea sólida de qué pasos de reconocimiento están disponibles al auditar *hosts* Windows.

Este capítulo cubre las siguientes recetas:

- Obtención de información del sistema desde SMB
- Detección de clientes Windows con SMB signing deshabilitado
- Detección de servidores web IIS que exponen nombres de Windows 8.3
- Detección de *hosts* Windows vulnerables a MS08-067 y MS17-010
- Obtención del nombre NetBIOS y la dirección MAC de un *host*
- Enumeración de cuentas de usuario en objetivos Windows
- Enumeración de carpetas compartidas
- Enumeración de sesiones SMB
- Localización de controladores de dominio
- Detección de implantes SMB DOUBLEPULSAR de Shadow Brokers
- Listado de protocolos SMB soportados
- Detección de vulnerabilidades mediante el campo de tiempo de arranque de SMB2/3
- Detección de si se exige cifrado en servidores SMB

## Obtención de información del sistema desde SMB

SMB es un protocolo habitual en clientes Microsoft Windows que ha madurado a lo largo de los años. A pesar de existir versiones más recientes, SMBv1 todavía puede encontrarse habilitado en la mayoría de los sistemas por motivos de compatibilidad. SMBv1 cuenta con una característica llamativa que se ha aprovechado durante años: los servidores SMBv1 devuelven información del sistema antes de la autenticación. Los datos disponibles incluyen la versión de Windows, el número de compilación (*build number*), el nombre NetBIOS del equipo, el grupo de trabajo (*workgroup*) y la hora exacta del sistema. Se trata de información valiosa, ya que nos permite realizar *fingerprinting* de sistemas sin el ruido que generan los escaneos de detección de sistema operativo.

Esta receta muestra cómo obtener información del sistema desde SMB con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -p139,445 --script smb-os-discovery <target>
```

El script `smb-os-discovery` devolverá información valiosa del sistema si SMBv1 está habilitado:

```text
PORT  STATE SERVICE
445/tcp open    microsoft-ds
MAC Address: 9C:2A:70:10:84:BF (Hon Hai Precision Ind.) Host script results:
| smb-os-discovery:
|     OS: Windows 10 Home 14393 (Windows 10 Home 6.3)
|     OS CPE: cpe:/o:microsoft:windows_10::-
|     NetBIOS computer name: ALIEN
|     Workgroup: MATRIX
|_    System time: 2021-05-14T20:40:46-05:00
```

### Cómo funciona...

SMBv1 permite obtener información del sistema antes de la autenticación. Aunque Windows devuelve versiones específicas del sistema y *service packs*, otros sistemas no siguen este comportamiento. Esta característica se ha aprovechado durante muchos años porque SMBv1 sigue habilitado en sistemas modernos por motivos de compatibilidad, pese a que la última versión de Windows capaz de negociar únicamente SMBv1 es Windows Server 2003. La información devuelta varía según si el servidor forma parte de una red Windows AD. Los datos devueltos en una conexión SMB incluyen la versión de Windows, el nombre del equipo, el nombre de dominio, el nombre del bosque (*forest*), el FQDN, el nombre NetBIOS del equipo, el nombre NetBIOS del dominio, el grupo de trabajo y la hora del sistema.

El script `smb-os-discovery` fue enviado por Ron Bowes para recuperar información del sistema a partir de paquetes SMBv1. En el comando anterior, sondeamos los puertos SMB habituales de Windows `TCP/139` y `TCP/445` (`-p139,445`) y ejecutamos el script `smb-os-discovery` (`--script smb-os-discovery`) para obtener la información del sistema mencionada anteriormente:

```text
PORT  STATE SERVICE
445/tcp open    microsoft-ds
MAC Address: 9C:2A:70:10:84:BF (Hon Hai Precision Ind.)
Host script results:
| smb-os-discovery:
|  OS: Windows Server (R) 2008 Standard 6001 Service Pack 1 (Windows Server (R) 2008 Standard 6.0)
|    OS CPE: cpe:/o:microsoft:windows_2008::sp1
|    Computer name: Sql2008
|    NetBIOS computer name: SQL2008
|    Domain name: lab.test.local
|    Forest name: test.local
|    FQDN: Sql2008.lab.test.local
|    NetBIOS domain name: LAB
|_   System time: 2021-04-20T13:34:06-05:00
```

### Hay más...

La información del sistema obtenida desde SMB es muy precisa y puede ahorrarnos mucho tiempo de escaneo al realizar *fingerprinting* de sistemas Windows. Dado que los datos devueltos constituyen una respuesta SMB válida al comando SMB `SMB_COM_SESSION_SETUP_ANDX`, es probable que pase como tráfico habitual en muchas redes monitorizadas. Si SMBv1 está disponible en el objetivo, considera comprobar el sistema operativo devuelto por SMB antes de lanzar un escaneo completo de detección de sistema operativo.

## Detección de clientes Windows con SMB signing deshabilitado

SMB, sin duda el protocolo más importante de los *hosts* basados en Windows, soporta la firma de mensajes (*message signing*) para ayudar a los *hosts* a confirmar el origen y la autenticidad de los datos transmitidos. Lamentablemente, esta opción viene deshabilitada de forma predeterminada en todos los sistemas excepto en los **controladores de dominio** (**DC**, *Domain Controllers*). Esto hace que los *hosts* Windows sean susceptibles a ataques **Man-in-the-Middle** (**MitM**), lo que puede derivar en ejecución remota de código mediante técnicas de *SMB poisoning* o *SMB relaying*.

Esta receta muestra cómo obtener la configuración de *SMB signing* de equipos Windows con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -p137,139,445 --script smb-security-mode <target>
```

Si la firma de mensajes SMB está deshabilitada, deberías ver el mensaje `message_signing:` `disabled`:

```text
PORT  STATE SERVICE
445/tcp open    microsoft-ds
MAC Address: 9C:2A:70:10:84:BF (Hon Hai Precision Ind.)
Host script results:
| smb-security-mode:
|     account_used: guest
|     authentication_level: user
|     challenge_response: supported
|_    message_signing: disabled (dangerous, but default)
Nmap done: 1 IP address (1 host up) scanned in 0.68 seconds
```

### Cómo funciona...

La firma de mensajes SMB es una función de seguridad que verifica la validez del origen y del contenido de los mensajes. Si está deshabilitada, un atacante dentro de la red puede lograr la ejecución remota de código mediante técnicas de *SMB poisoning/relaying*. Si un administrador de red o una aplicación con privilegios administrativos se conecta al servidor del atacante, el sistema quedará completamente comprometido.

El script `smb-security-mode` fue enviado por Ron Bowes para recuperar información sobre el nivel de seguridad de SMB. En el comando anterior, sondeamos los puertos SMB habituales de Windows `TCP/139` y `TCP/445` (`-p139,445`) y ejecutamos el script `smb-security-mode` (`--script smb-security-mode`) para obtener la configuración de firma de mensajes SMB:

```text
PORT  STATE SERVICE
445/tcp open    microsoft-ds
MAC Address: 9C:2A:70:10:84:BF (Hon Hai Precision Ind.)
Host script results:
| smb-security-mode:
|     account_used: guest
|     authentication_level: user
|     challenge_response: supported
|_    message_signing: disabled (dangerous, but default)
Nmap done: 1 IP address (1 host up) scanned in 0.68 seconds
```

### Hay más...

Si trabajas con sistemas Windows, la probabilidad de que SMB esté habilitado es muy alta. Revisemos algunos aspectos relacionados con SMB y *SMB signing*.

#### Comprobación de UDP cuando el tráfico TCP está bloqueado

Habrá objetivos en los que el tráfico TCP esté filtrado, así que no olvides comprobar UDP. A menudo, los administradores olvidan filtrar el tráfico UDP. En equipos Windows, comprueba el puerto UDP `137`:

```bash
$ nmap -sU -p137 --script smb-security-mode <target>
```

#### Evaluación de hosts con la firma de mensajes deshabilitada

Una vez que hayas identificado objetivos potenciales con la firma de mensajes SMB deshabilitada, puedes probar `smbrelayx.py` de Impacket (<https://github.com/CoreSecurity/impacket>), tal como se demuestra en este vídeo: <https://www.youtube.com/watch?v=se9YgJCp7DI>. Otra excelente herramienta repleta de potentes funciones es Responder (<https://github.com/lgandx/Responder>).

## Detección de servidores web IIS que exponen nombres de Windows 8.3

Los servidores IIS son vulnerables a una falla de divulgación de información que revela los nombres Windows 8.3 de los archivos situados en la carpeta raíz del servidor web. Se conoce comúnmente como la vulnerabilidad del carácter virgulilla (*tilde*) de IIS, y también puede utilizarse para eludir la autenticación y provocar condiciones de denegación de servicio (*denial of service*). Dado que revela información sobre archivos que no están expuestos públicamente, representa un riesgo que puede llevar a acceder a funcionalidades ocultas o archivos olvidados, como copias de seguridad. Cada vez que encuentres un servidor web IIS, deberías comprobar si presenta esta vulnerabilidad.

Esta receta muestra cómo detectar y extraer la lista de archivos alojados en servidores web IIS vulnerables a la divulgación de nombres Windows 8.3 con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -sV --script iis-short-name-brute <target>
```

Si el script detecta que el servidor web es vulnerable, devolverá un informe que incluye la lista de nombres Windows 8.3 extraídos de archivos y directorios alojados en la carpeta *webroot*:

```text
PORT  STATE SERVICE
80/tcp open     http
| http-iis-short-name-brute:
|    VULNERABLE:
|    Microsoft IIS tilde character "~" short name disclosure and denial of service
|    State: VULNERABLE (Exploitable)
|    Description:
|    Vulnerable IIS servers disclose folder and file names with a Windows 8.3 naming scheme inside the webroot folder.
Shortnames can be used to guess or brute force sensitive filenames. Attackers can exploit this vulnerability to
|    cause a denial of service condition.
|
|    Extra information:
|
|    8.3 filenames found:
|    Folders
|    admini~1
|    Files
|    backup~1.zip
|    certsb~2.zip
|    siteba~1.zip
|
|    References:
| http://soroush.secproject.com/downloadable/microsoft_iis_ tilde_charact   er_vulnerability_feature.pdf
|_   http://code.google.com/p/iis-shortname-scanner-poc/
```

### Cómo funciona...

La vulnerabilidad del carácter virgulilla (*tilde*) de IIS (<http://soroush.secproject.com/downloadable/microsoft_iis_tilde_character_vulnerability_feature.pdf>) afecta a las versiones de IIS desde la `6.0` hasta la `8.0`, y hoy en día sigue siendo sumamente común encontrar servidores web afectados. Durante años se creyó que la vulnerabilidad solo afectaba a IIS 6.0, pero posteriormente se confirmó que también era reproducible en versiones más recientes. En servidores vulnerables es posible obtener la representación en formato Windows 8.3 de todos los archivos y carpetas dentro del *webroot*. Los nombres Windows 8.3 también se conocen como nombres cortos (*short names*) y están limitados a seis caracteres para el nombre del archivo y tres caracteres para la extensión; por ejemplo, `backup~1.zip`, `certsb~2.zip` y `siteba~1.zip`.

Como se necesita el nombre completo para acceder a los archivos, el éxito dependerá de la capacidad de adivinar el nombre o realizar *brute-force* sobre los caracteres faltantes (esto resulta poco práctico si faltan más de 3 a 5 caracteres, según el conjunto de caracteres) para acceder al archivo expuesto.

El comando `nmap -p80 --script iis-short-name-brute <target>` indica a Nmap que ejecute el script NSE `iis-short-name-brute` si detecta un servidor web.

### Hay más...

Esta vulnerabilidad resulta muy interesante porque está muy extendida y afecta tanto a versiones antiguas como a versiones más modernas de IIS. Si trabajamos con sistemas Windows, debemos comprender las distintas técnicas de detección y cómo evaluar la vulnerabilidad.

#### Fuerza bruta de nombres Windows 8.3

Si no puedes adivinar el nombre completo del archivo y deseas intentar un *brute-force* del nombre a partir de la forma corta, puedes usar un script publicado por el autor, disponible en <https://github.com/cldrn/8dot3-brute>. El script intenta descubrir nombres de archivos y directorios mediante *brute-force* iterando sobre un conjunto de caracteres predeterminado, aunque puedes especificar tu propio conjunto de caracteres y reglas de longitud.

Por ejemplo, si el nombre de directorio `8.3` es `DOCUME~`, ejecutaríamos el siguiente comando para iniciar el *brute-force* secuencialmente:

```bash
./8dot3-brute.py -u <target> -d 'DOCUME' -v
```

#### Detección de nombres Windows 8.3 mediante distintos métodos HTTP

El script `http-iis-short-name` se basó en el escáner original IIS ShortName, que ofrece interesantes funciones y opciones de configuración. Si tienes problemas con el script NSE, te recomiendo probar IIS ShortName Scanner, disponible en <https://github.com/irsdl/IIS-ShortName-Scanner>.

## Detección de hosts Windows vulnerables a MS08-067 y MS17-010

Dos de las vulnerabilidades de ejecución remota de código más notorias que afectan a sistemas desactualizados son MS08-067 y MS17-010. Se han aprovechado durante años, ya que existen pruebas de concepto públicas disponibles para la mayoría de las plataformas.

Esta receta muestra cómo detectar equipos Windows vulnerables a MS08-067 o MS17-010 con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -p445 --script smb-vuln-ms08-067,smb-vuln-ms17-010 <target>
```

Si el objetivo es vulnerable, los resultados del escaneo incluirán un informe similar al siguiente:

```text
Host script results:
| smb-vuln-ms17-010:
|   VULNERABLE:
|   Remote Code Execution vulnerability in Microsoft SMBv1 servers (ms17-010)
|     State: VULNERABLE
|     IDs:  CVE:CVE-2017-0143
|     Risk factor: HIGH
|       A critical remote code execution vulnerability exists in Microsoft SMBv1
|        servers (ms17-010).
|
|     Disclosure date: 2017-03-14
|     References:
|       https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-0143
|       https://technet.microsoft.com/en-us/library/security/ms17-010.aspx
|_      https://blogs.technet.microsoft.com/msrc/2017/05/12/customer-guidance-for-wannacrypt-attacks/
```

### Cómo funciona...

Los *hosts* Microsoft Windows se han visto afectados por numerosas vulnerabilidades dirigidas a SMB, pero ninguna tan extendida y peligrosa como MS08-067 y MS17-010. Estas vulnerabilidades de ejecución remota de código llevan años parcheadas, pero aún se encuentran en muchas redes por muy diversos motivos.

El script `smb-vuln-ms08-067` fue aportado originalmente por Ron Bowes para detectar *hosts* vulnerables a MS08-067:

```text
PORT  STATE SERVICE
445/tcp open    microsoft-ds
| smb-vuln-ms08-067:
|    VULNERABLE:
|    Microsoft Windows system vulnerable to remote code execution (MS08-067)
|    State: VULNERABLE
|    IDs:  CVE:CVE-2008-4250
|    The Server service in Microsoft Windows 2000 SP4, XP SP2 and SP3, Server 2003 SP1 and SP2,
|    Vista Gold and SP1, Server 2008, and 7 Pre-Beta allows remote attackers to execute arbitrary
|    code via a crafted RPC request that triggers the overflow during path canonicalization.
|
|    Disclosure date: 2008-10-23
|    References:
|    https://technet.microsoft.com/en-us/library/security/ms08- 067.aspx
|_   https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2008-4250
```

Además, escribí el script `smb-ms17-010` para detectar la vulnerabilidad conocida como Eternal Blue (MS17-010) en servidores SMB1. El script se conecta al árbol `$IPC` y busca una respuesta específica para determinar si un *host* ha sido parcheado:

```text
Host script results:
| smb-vuln-ms17-010:
|   VULNERABLE:
|   Remote Code Execution vulnerability in Microsoft SMBv1 servers (ms17-010)
|     State: VULNERABLE
|     IDs:  CVE:CVE-2017-0143
|     Risk factor: HIGH
|       A critical remote code execution vulnerability exists in Microsoft SMBv1
|        servers (ms17-010).
|
|     Disclosure date: 2017-03-14
|     References:
|       https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-0143
|       https://technet.microsoft.com/en-us/library/security/ms17-010.aspx
|_      https://blogs.technet.microsoft.com/msrc/2017/05/12/customer-guidance-for-wannacrypt-attacks/
```

### Hay más...

SMB es el protocolo favorito de los atacantes, ya que numerosas vulnerabilidades han afectado a varias implementaciones a lo largo de los años. Incluso estas vulnerabilidades más antiguas siguen encontrándose con frecuencia en redes corporativas, dejando la mayor parte del tiempo la seguridad de redes enteras en manos de las soluciones de protección de *endpoints*. Como *penetration testers*, debemos comprobar constantemente si existen vulnerabilidades SMB en sistemas Microsoft Windows.

#### Detección de otras vulnerabilidades SMB

Las versiones anteriores de Nmap incluían un script llamado `smb-check-vulns`, que contenía comprobaciones para varias vulnerabilidades SMB: `conficker`, `cve2009-3103`, `ms06-025`, `ms07-029`, `regsvc-dos` y `ms08-067`.

Este script se dividió en comprobaciones individuales de vulnerabilidades que pueden ejecutarse por separado, como `smb-vuln-ms08-067`. Para comprobar todas las vulnerabilidades SMB disponibles en NSE, ejecuta el siguiente comando:

```bash
$ nmap -p445 --script smb-vuln-* <target>
```

## Obtención del nombre NetBIOS y la dirección MAC de un *host*

La resolución de nombres NetBIOS está habilitada en la mayoría de los clientes Windows actuales. Incluso se incluye en Windows una utilidad de depuración llamada `nbtstat` para diagnosticar problemas de resolución de nombres con NetBIOS sobre TCP/IP. Podemos usar NetBIOS para obtener información como el nombre del equipo, el usuario y la dirección MAC con una única solicitud.

Esta receta muestra cómo obtener la información NetBIOS y la dirección MAC de un *host* Windows con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -sU -p137 --script nbstat <target>
```

El script NSE `nbstat` devolverá el nombre NetBIOS, el usuario NetBIOS y la dirección MAC del sistema:

```text
PORT  STATE SERVICE
137/udp open    microsoft-ds
MAC Address: 9C:2A:70:10:84:BF (Hon Hai Precision Ind.) Host script results:
|_nbstat: NetBIOS name: ALIEN, NetBIOS user: <unknown>, NetBIOS MAC: 9C:2A:70:10:84:BF (Hon Hai Precision Ind.)
```

### Cómo funciona...

Los nombres NetBIOS identifican recursos en redes Windows. De forma predeterminada, la resolución de nombres NetBIOS está habilitada en los clientes Microsoft Windows y proporciona identificadores únicos y de grupo del sistema a través de la red. El script NSE `nbstat` se diseñó para implementar la resolución de nombres NetBIOS en Nmap.

Sondeamos el puerto UDP `137` (`-sU -p137`) y lanzamos el script NSE `--script nbstat` para obtener el nombre NetBIOS, el usuario NetBIOS y la dirección MAC. Este script puede resultar útil para identificar máquinas específicas o depurar problemas de resolución NetBIOS en redes:

```text
PORT  STATE SERVICE
137/udp open    microsoft-ds
MAC Address: 9C:2A:70:10:84:BF (Hon Hai Precision Ind.) Host script results:
|_nbstat: NetBIOS name: ALIEN, NetBIOS user: <unknown>, NetBIOS MAC: 9C:2A:70:10:84:BF (Hon Hai Precision Ind.)
```

### Hay más...

Para listar todos los nombres registrados para esta máquina, ejecuta el comando anterior con la verbosidad habilitada:

```bash
$ nmap -v -sU -p137 --script nbstat <target>
```

Nmap añadirá nuevas filas a los resultados del escaneo con los nombres:

```text
PORT  STATE SERVICE
137/udp open    microsoft-ds
MAC Address: 9C:2A:70:10:84:BF (Hon Hai Precision Ind.)
Host script results:
|    nbstat: NetBIOS name: ALIEN, NetBIOS user: <unknown>, NetBIOS MAC: 9C:2A:70:10:84:BF (Hon Hai Precision Ind.)
|    Names:
|    ALIEN<00>  Flags: <unique> <active>
|    ALIEN<20>  Flags: <unique> <active>
MATRIX<00>Flags: <group> <active>
|    MATRIX<1e>Flags: <group> <active>
|    MATRIX<1d>Flags: <unique> <active>
|_   \x01\x02  MSBROWSE  \x02<01>    Flags: <group> <active>
```

Los números que aparecen después de los nombres corresponden a sufijos NetBIOS que indican su tipo. La siguiente tabla muestra algunos de los sufijos NetBIOS utilizados por Windows:

![Figura 8.1 – Lista de sufijos NetBIOS](assets/table-08-01.jpg)

## Enumeración de cuentas de usuario en objetivos Windows

La enumeración de usuarios permite a los atacantes realizar ataques de diccionario contra los sistemas y revela información sobre quién tiene acceso a ellos. Contra sistemas Windows, existen dos técnicas conocidas para enumerar los usuarios del sistema: la enumeración SAMR y la fuerza bruta LSA. Ambas técnicas de enumeración de usuarios están implementadas en NSE. Aunque este ataque requiere una cuenta válida en la mayoría de los sistemas, algunos sistemas (como Windows 2000 de forma predeterminada) permiten la enumeración de usuarios de forma anónima.

Esta receta muestra cómo enumerar usuarios que han iniciado sesión en un sistema Microsoft Windows con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -p139,445 --script smb-enum-users <target>
```

Si el sistema permite la enumeración de usuarios de forma anónima, la lista de usuarios se incluirá en los resultados del escaneo. Recuerda que en sistemas modernos necesitas proporcionar credenciales válidas, ya que el acceso anónimo está deshabilitado de forma predeterminada:

```text
Host script results:
|    smb-enum-users:
|_ |_ Domain: DC-TEST; Users: Administrator, Guest, auser
```

### Cómo funciona...

Es posible enumerar usuarios de sistemas Microsoft Windows mediante enumeración SAMR y fuerza bruta LSA. Si el sistema está mal configurado, permitirá la enumeración de usuarios de forma anónima. Sin embargo, en sistemas modernos se requiere una cuenta válida para que estas técnicas funcionen.

El script `smb-enum-users` fue aportado por Ron Bowes para intentar enumerar usuarios en sistemas Microsoft Windows usando enumeración SAMR y fuerza bruta LSA. En el comando `nmap -p139,445 --script smb-enum-users`, sondeamos los puertos SMB habituales de Windows, `TCP/139` y `TCP/445` (`-p139,445`), y lanzamos el script `smb-enum-users` (`--script smb-enum-users`) para obtener los usuarios del sistema:

```text
Host script results:
|     smb-enum-users:
|_ Domain: DC-TEST; Users: Administrator, Guest, auser
```

Para más información sobre cómo el script `smb-enum-users` implementa la fuerza bruta LSA o la enumeración SAMR, consulta la página de documentación oficial en <https://nmap.org/nsedoc/scripts/smb-enum-users.html>.

### Hay más...

Para mostrar información adicional sobre los usuarios, aumenta el nivel de verbosidad de tu escaneo:

```bash
$ nmap -v -p139,445 --script smb-enum-users <target>
```

Se incluirán campos adicionales en los resultados del escaneo:

```text
Host script results:
|     smb-enum-users:
|     |     DC-TEST\Administrator (RID: 500)
|     |     |     Description: Built-in account for administering the computer/domain
|     |     |_ Flags:   Password does not expire, Normal user account
|     |     DC-TEST\Guest (RID: 501)
|     |     |     Description: Built-in account for guest access to the computer/domain
|     |     |_ Flags:   Password not required, Password does not expire, Normal user account
|     |     DC-TEST\auser (RID: 1005)
|     |     |_ Flags:   Normal user account
```

#### Selección exclusiva de fuerza bruta LSA o enumeración SAMR

Estas técnicas utilizan mecanismos diferentes para listar usuarios válidos de un sistema y tienen sus propias ventajas y desventajas. En general, las consultas LSA son más ruidosas, pero puedes seleccionar qué técnica usar al enumerar usuarios estableciendo el argumento de script `samronly` o `lsaonly`:

```bash
$ nmap -sU -p137 --script smb-enum-users --script-args lsaonly=true
<target>
$ nmap -sU -p137 --script smb-enum-users --script-args samronly=true
<target>
```

#### Comprobación de UDP cuando el tráfico TCP está bloqueado

Habrá objetivos en los que el tráfico TCP esté filtrado, así que no olvides comprobar UDP. A menudo, los administradores olvidan filtrar el tráfico UDP. En máquinas Windows, comprueba el puerto UDP `137` para el servicio `microsoft-ds`:

```bash
$ nmap -sU -p137 --script smb-enum-users <target>
```

## Enumeración de carpetas compartidas

Las carpetas compartidas están muy extendidas en las organizaciones, y las malas prácticas de almacenamiento de datos entre los usuarios representan un riesgo significativo. Incluso si la carpeta compartida no está completamente abierta al mundo, no es raro encontrar permisos mal configurados que exponen información sensible.

Esta receta muestra cómo listar carpetas compartidas de máquinas Windows con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -p139,445 --script smb-enum-shares --script-args smbusername=Administrator,smbpassword=Password <target>
```

Se devolverá una lista de recursos compartidos (*shares*), incluidos sus permisos:

```text
Host script results:
| smb-enum-shares:
|     account_used: WORKGROUP\Administrator
|     ADMIN$
|     Type: STYPE_DISKTREE_HIDDEN
|     Comment: Remote Admin
|     Users: 0
|     Max Users: <unlimited>
|     Path: C:\WINNT
|     Anonymous access: <none>
|     Current user access: READ/WRITE
|     C$
|     Type: STYPE_DISKTREE_HIDDEN
|     Comment: Default share
|     Users: 0
|     Max Users: <unlimited>
|     Path: C:\
|     Anonymous access: <none>
|     Current user access: READ
|     IPC$
|     Type: STYPE_IPC_HIDDEN
|     Comment: Remote IPC
|     Users: 1
|     Max Users: <unlimited>
|     Path:
|     Anonymous access: READ
|_    Current user access: READ
```

### Cómo funciona...

SMB se diseñó para compartir recursos y es uno de los servicios habilitados con mayor frecuencia en estaciones de trabajo Windows. Las organizaciones que permiten carpetas compartidas corren riesgos, ya que los usuarios a menudo configuran mal sus permisos y siguen malas prácticas de gestión de datos. Los administradores de sistemas y *penetration testers* necesitan revisar las carpetas compartidas disponibles en la red, puesto que en ellas podrían almacenarse de forma insegura documentos confidenciales, archivos de configuración e incluso contraseñas.

El script `smb-enum-shares` fue aportado por Ron Bowes para listar carpetas compartidas de sistemas Windows. El script funciona de forma anónima contra sistemas Windows 2000, pero requiere una cuenta de nivel de usuario para listar los recursos compartidos y una cuenta administrativa para obtener más información sobre ellos. No obstante, si no se proporciona una cuenta, el script aún puede inferir si la carpeta compartida existe o no a partir de las respuestas utilizando una lista de nombres populares de carpetas compartidas.

En el comando anterior, sondeamos los puertos SMB habituales de Windows, `TCP/139` y `TCP/445` (`-p139`, `445`), y lanzamos el script `--script smb-enum-shares` para listar las carpetas compartidas del sistema. En este caso, proporcionamos las credenciales de administrador `--script-args smbusername=Administrator,smbpassword=password` para obtener información adicional sobre la carpeta compartida:

```text
Host script results:
| smb-enum-shares:
|     account_used: WORKGROUP\Administrator
|     ADMIN$
|     Type: STYPE_DISKTREE_HIDDEN
|     Comment: Remote Admin
|     Users: 0
|     Max Users: <unlimited>
|     Path: C:\WINNT
|     Anonymous access: <none>
|     Current user access: READ/WRITE
|     C$
|     Type: STYPE_DISKTREE_HIDDEN
|     Comment: Default share
|     Users: 0
|     Max Users: <unlimited>
|     Path: C:\
|     Anonymous access: <none>
|     Current user access: READ
|     IPC$
|     Type: STYPE_IPC_HIDDEN
|     Comment: Remote IPC
|     Users: 1
|     Max Users: <unlimited>
|     Path:
|     Anonymous access: READ
|_    Current user access: READ
```

### Hay más...

Habrá objetivos en los que el tráfico TCP esté filtrado, así que no olvides comprobar UDP. A menudo, los administradores olvidan filtrar el tráfico UDP. En máquinas Windows, comprueba el puerto UDP `137`:

```bash
$ nmap -sU -p137 --script smb-enum-shares <target>
```

## Enumeración de sesiones SMB

Las sesiones SMB reflejan a las personas conectadas a recursos compartidos de archivos o realizando llamadas RPC, y pueden proporcionar información muy valiosa para perfilar usuarios y máquinas. La información de sesión SMB incluye nombres de usuario, direcciones IP de origen e incluso el tiempo de inactividad. Dado que esta información puede usarse para lanzar otros ataques, listar sesiones SMB de forma remota puede resultar muy útil durante la fase de recopilación de información.

Esta receta muestra cómo enumerar sesiones SMB de máquinas Windows con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap para enumerar las sesiones SMB actuales en un objetivo:

```bash
$ nmap -p445 --script smb-enum-sessions <target>
```

Se listarán los usuarios locales del sistema, así como las conexiones SMB detectadas:

```text
Host script results:
|     smb-enum-sessions:
|     Users logged in:
|     |    MATRIX\Administrator since 2017-01-12 12:03:20
|     Active SMB Sessions:
|_ |_ ADMINISTRATOR is connected from xxx.xxx.xxx.xxx for [just logged in, it's probably you], idle for [not idle]
```

### Cómo funciona...

Las conexiones SMB registradas pueden originarse a partir de usuarios locales o usuarios remotos, ya sea conectándose a un recurso compartido o comunicándose mediante RPC. La enumeración de los usuarios con sesión iniciada se realiza a través de MSRPC y un aspecto interesante es que la operación no requiere privilegios administrativos en sistemas antiguos (Windows 2000, XP, 2003 y Vista).

El script `smb-enum-sessions` fue aportado por Ron Bowes para listar sesiones SMB de sistemas y está basado en `PSLoggedOn.exe` de Sysinternals. En el comando de ejemplo, sondeamos el puerto SMB habitual de Windows `TCP/445` (`-p445`) y lanzamos el script `smb-enum-sessions` (`--script smb-enum-sessions`) para listar las sesiones SMB actuales. El nivel de privilegio requerido varía entre la enumeración de usuarios y la de conexiones SMB, pero se requieren privilegios administrativos para obtener información en versiones modernas de Windows. La información de sesión SMB incluye nombres de usuario, direcciones IP de origen e incluso el tiempo de inactividad:

```text
Host script results:
|     smb-enum-sessions:
|     Users logged in:
|     |    MATRIX\Administrator since 2017-01-12 12:03:20
|     Active SMB Sessions:
|_ |_ ADMINISTRATOR is connected from xxx.xxx.xxx.xxx for [just logged in, it's probably you], idle for [not idle]
```

### Hay más...

Utiliza los resultados de `smb-enum-sessions` para realizar ataques de auditoría de contraseñas por fuerza bruta contra SMB con el script NSE `smb-brute` o el módulo `smb_login` de Metasploit. En Nmap, podrías usar el siguiente comando:

```bash
$ nmap -p445 --script smb-brute --script-args userdb=users.txt,passdb=passwords.txt <target>
```

Ten en cuenta que la lista de usuarios debe proporcionarse manualmente si el script SMB no admite las credenciales de la biblioteca.

## Localización de controladores de dominio

Los DC (*Domain Controllers*, controladores de dominio) son los sistemas más críticos en redes Microsoft Windows que utilizan tecnología AD. Controlan todas las máquinas de la red y alojan servicios esenciales para las operaciones de la organización, como la resolución DNS. Durante una prueba de penetración de caja negra (*black-box penetration test*), los atacantes necesitan localizar estos sistemas críticos para examinarlos en busca de posibles vulnerabilidades.

Esta receta muestra cómo encontrar los DC en la red con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap para encontrar los DC en tu red:

```bash
$ nmap -p389 -sV <target>
```

Los DC mostrarán el puerto `389` ejecutando el servicio LDAP de Microsoft Windows AD:

```text
PORT  STATE SERVICE VERSION
389/tcp open    ldap  Microsoft Windows AD LDAP (Domain:TESTDOMAIN, Site: TEST)
```

### Cómo funciona...

Los *penetration testers* suelen necesitar localizar los DC en las redes, ya que son los sistemas más importantes que, de ser vulnerables, darían acceso a cualquier máquina que forme parte del AD. Existen distintas formas de identificar los DC desde una máquina que no forma parte del dominio. Un método consiste en localizar el servicio LDAP. Por lo general, se ejecuta en el puerto TCP `389`, y NSE cuenta con firmas de detección de versiones que pueden ayudarnos a identificar el servicio correctamente.

En el comando de Nmap `nmap -p389 -sV`, sondeamos el puerto TCP `389` y habilitamos el motor de detección de versiones para identificar el servicio LDAP:

```text
PORT  STATE SERVICE VERSION
389/tcp open    ldap  Microsoft Windows AD LDAP (Domain:TESTDOMAIN, Site: TEST)
```

### Hay más...

Los DC pueden encontrarse mediante varios métodos. Escanear el servicio LDAP es uno de ellos, pero también podemos detectar configuraciones predeterminadas específicas o consultar servicios para localizar DC. Recuerda que es esencial identificar todos los DC en una red AD.

#### Localización de *domain master browsers*

El *domain master browser* (explorador maestro de dominio) se encuentra en el DC primario del dominio, y podemos usar NSE para enviar una solicitud *broadcast* con el fin de localizar los *master browsers* y dominios de la red:

```bash
$ nmap -sn --script broadcast-netbios-master-browser
```

Los resultados del escaneo incluirán la dirección IP, el nombre del servidor y el nombre del dominio:

```text
| broadcast-netbios-master-browser:
| ip server    domain
|_192.168.1.100 WIN2008-PDC TEST
```

#### Localización de servidores DNS

Los DC suelen ejecutar un servicio de resolución DNS en las redes. Un buen primer paso es comprobar si los servidores DNS son DC; en la mayoría de las redes Windows lo serán. Si la red envió automáticamente sus servidores de nombres, podemos simplemente resolver un *host* y comprobar la dirección IP:

```bash
$nmap -R -sn google.com --packet-trace -Pn
```

Busca el mensaje `UDP connection requested to` para localizar el servidor DNS:

```text
NSOCK INFO [0.0290s] nsock_iod_new2(): nsock_iod_new (IOD #1) NSOCK INFO [0.0290s] nsock_connect_udp(): UDP connection requested to 192.168.1.100:53 (IOD #1) EID 8
NSOCK INFO [0.0290s] nsock_read(): Read request from IOD #1 [192.168.1.100:53] (timeout: -1ms) EID 18
NSOCK INFO [0.0290s] nsock_write(): Write request for 45 bytes to IOD #1 EID 27 [192.168.1.100:53]
NSOCK INFO [0.0290s] nsock_trace_handler_callback(): Callback: CONNECT SUCCESS for EID 8 [192.168.1.100:53]
NSOCK INFO [0.0290s] nsock_trace_handler_callback(): Callback: WRITE SUCCESS for EID 27 [192.168.1.100:53]
NSOCK INFO [0.0400s] nsock_trace_handler_callback(): Callback: READ SUCCESS for EID 18 [192.168.1.100:53] (115 bytes)
NSOCK INFO [0.0400s] nsock_read(): Read request from IOD #1 [192.168.1.100:53] (timeout: -1ms) EID 34
NSOCK INFO [0.0400s] nsock_iod_delete(): nsock_iod_delete (IOD #1) NSOCK INFO [0.0400s] nevent_delete(): nevent_delete on event #34 (type READ)
Nmap scan report for google.com (216.58.192.110) Host is up.
Other addresses for google.com (not scanned): 2607:f8b0:4008:804::200e
rDNS record for 216.58.192.110: mia07s35-in-f110.1e100.net Nmap done: 1 IP address (1 host up) scanned in 0.04 seconds
```

En este caso, el servidor DNS configurado es `192.168.1.100`. Como se mencionó anteriormente, en redes Microsoft Windows es muy probable que se trate de un DC.

## Detección de implantes SMB DOUBLEPULSAR de Shadow Brokers

La puerta trasera (*backdoor*) de la NSA filtrada por Shadow Brokers con el nombre en clave DOUBLEPULSAR utiliza Trans2 de SMB para notificar a los *exploits* si un sistema ya está infectado. Si un sistema está infectado, los atacantes pueden usar SMB para ejecutar comandos de forma remota.

Esta receta muestra cómo detectar sistemas infectados por DOUBLEPULSAR de Shadow Brokers con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -p445 --script smb-vuln-double-pulsar-backdoor <target>
```

Si el sistema está ejecutando la puerta trasera DOUBLEPULSAR, deberías ver un informe como el siguiente:

```text
| smb-vuln-double-pulsar-backdoor:
|     VULNERABLE:
|     Double Pulsar SMB Backdoor
|     State: VULNERABLE
|     Risk factor: HIGH    CVSSv2: 10.0 (HIGH) (AV:N/AC:L/Au:N/C:C/I:C/A:C)
|     The Double Pulsar SMB backdoor was detected running on the remote machine.
|
|     Disclosure date: 2017-04-14
|     References:
|
https://isc.sans.edu/forums/diary/Detecting+SMB+Covert+Channel+Double+ Pulsar/22312/
|     https://github.com/countercept/doublepulsar-detection-script
|_     https://steemit.com/shadowbrokers/@theshadowbrokers/lost-in- translation
```

### Cómo funciona...

La puerta trasera DOUBLEPULSAR responde a un paquete del comando SMB `TRANS2_SESSION_SETUP` para notificar a los atacantes si el sistema ya está infectado. Si el sistema responde con un código `0x51`, entonces está infectado y puede recibir comandos de forma remota.

*Andrew Orr* aportó el script `smb-vuln-double-pulsar-backdoor` para detectar sistemas que ejecutan DOUBLEPULSAR. Se basó en el script de detección publicado originalmente por Luke Jennings de Countercept (<https://github.com/countercept/doublepulsar-detection-script>). En el comando anterior, sondeamos el puerto SMB habitual de Windows `TCP/445` (`-p445`) y lanzamos el script `--script smb-vuln-double-pulsar-backdoor` para comprobar si el sistema está infectado:

```text
| smb-vuln-double-pulsar-backdoor:
|     VULNERABLE:
|     Double Pulsar SMB Backdoor
|     State: VULNERABLE
|     Risk factor: HIGH    CVSSv2: 10.0 (HIGH) (AV:N/AC:L/Au:N/C:C/I:C/A:C)
|     The Double Pulsar SMB backdoor was detected running on the remote machine.
|
|     Disclosure date: 2017-04-14
|     References:
| https://isc.sans.edu/forums/diary/Detecting+SMB+Covert+Channel+Double+Pulsa r/22312/
|     https://github.com/countercept/doublepulsar-detection-script
|_     https://steemit.com/shadowbrokers/@theshadowbrokers/lost-in translation
```

### Hay más...

La filtración de Shadow Brokers de abril de 2017 incluyó varias herramientas que afectan a Microsoft Windows NT 4.0, 2000, XP, 2003, 7, Vista, Windows 8, 2008, 2008 R2 y 2012. Busca los archivos en línea para encontrar otras herramientas interesantes.

## Listado de protocolos SMB soportados

Los servidores SMB negocian la versión del dialecto antes de cada conexión. Por lo tanto, podemos determinar de forma remota los dialectos de protocolo soportados en servidores SMB. Nmap puede determinar si un servidor admite protocolos antiguos e inseguros como SMB1 e incluso diagnosticar problemas en servidores SMB.

Esta receta muestra cómo listar los dialectos SMB soportados en un servidor con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -p445 --script smb-protocols <target>
```

Los resultados del escaneo incluirán los dialectos SMB disponibles de ese servidor:

```text
| smb-protocols:
|   dialects:
|     NT LM 0.12 (SMBv1) [dangerous, but default]
|     2.0.2
|     2.1
|     3.0
|     3.0.2
|_    3.1.1
```

### Cómo funciona...

El script `smb-protocols` intenta iniciar una conexión utilizando los siguientes dialectos SMB:

- NT LM 0.12 (SMBv1)
- 2.0.2 (SMBv2)
- 2.1 (SMBv2)
- 3.0 (SMBv3)
- 3.0.2 (SMBv3)
- 3.1.1 (SMBv3)

Curiosamente, esta acción no parece ser detectada por las soluciones de monitorización de seguridad porque los paquetes son exactamente iguales a los de las conexiones válidas.

### Hay más...

Nmap también te advertirá sobre protocolos inseguros como SMB1. Se incluirá un mensaje de alerta en los resultados del escaneo cuando se encuentre un servidor SMB1:

```text
|     NT LM 0.12 (SMBv1) [dangerous, but default]
```

## Detección de vulnerabilidades mediante el campo de tiempo de arranque de SMB2/3

Antes de Windows Fall Creators Update, era posible utilizar el campo de tiempo de arranque (*boot-time*) devuelto por los servidores SMB2/3 durante la negociación del protocolo. Los sistemas que devuelven información de tiempo de arranque pueden someterse a *fingerprinting* para detectar parches de seguridad faltantes. Dado que la respuesta formaba parte de una negociación de protocolo válida antes de cada conexión SMB, los IDS/IPS/AV no podían detectarlo.

Esta receta muestra cómo detectar parches de seguridad faltantes en sistemas Windows con SMB2/3.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -p445 --script smb2-vuln-uptime <target>
```

El script informará si un sistema no se ha reiniciado desde que se publicó un parche crítico:

```text
| smb2-vuln-uptime:
|   VULNERABLE:
|   MS17-010: Security update for Windows SMB Server
|     State: LIKELY VULNERABLE
|     IDs:  ms:ms17-010  CVE:2017-0147
|       This system is missing a security update that resolves vulnerabilities in
|        Microsoft Windows SMB Server.
|
|     References:
|       https://cve.mitre.org/cgi-bin/cvename.cgi?name=2017-0147
|_      https://technet.microsoft.com/en-us/library/security/ms17-010.aspx
```

### Cómo funciona...

Escribí el script `smb2-vuln-uptime` para usar la información del tiempo de arranque y determinar que un sistema no se ha reiniciado y, por lo tanto, le faltan parches de seguridad críticos. Esta técnica de *fingerprinting* no era detectable, ya que una solicitud válida resultaba indistinguible del paquete enviado por el script NSE. Internamente, el script utiliza una base de datos para comparar las fechas y horas y detectar los parches faltantes.

Otros servidores SMB como Samba no devuelven información válida de tiempo de arranque, y tampoco la encontrarás en sistemas Windows posteriores a Fall Creators Update. Sin embargo, es una técnica excelente para detectar vulnerabilidades en sistemas sin parchear sin disparar alertas y generando muy poco tráfico de red.

### Hay más...

El abuso del campo de tiempo de arranque fue una técnica de *fingerprinting* de prueba de concepto que incluía algunas vulnerabilidades críticas de ejecución remota de código como MS08-067 y MS17-010, pero la base de datos puede ampliarse añadiendo tu propia tabla Lua al script:

```lua
local ms_vulns = {
  {
    title = 'MS17-010: Security update for Windows SMB Server',
    ids = {ms = "ms17-010", CVE = "2017-0147"},
    desc = [[
This system is missing a security update that resolves vulnerabilities in
 Microsoft Windows SMB Server.
]],
    disclosure_time = 1489471200,
    disclosure_date = {year=2017, month=3, day=14},
    references = {
      'https://technet.microsoft.com/en-us/library/security/ms17-010.aspx',
    },
  }
```

## Detección de si se exige cifrado en servidores SMB

Los servidores SMB2/3 admiten distintas características, y podemos listar esas capacidades para comprobar algunos aspectos de la seguridad de su configuración. El cifrado es compatible en conexiones SMB3, pero no todos utilizan el cifrado porque ralentiza el tráfico.

Esta receta muestra cómo detectar si el cifrado está habilitado en servidores SMB con Nmap.

### Cómo hacerlo...

Abre tu terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap -p445 --script smb2-capabilities <target>
```

Los resultados del escaneo incluirán las características detectadas en la respuesta:

```text
| smb2-capabilities:
|   3.1.1:
|     Distributed File System
|     Leasing
|     Multi-credit operations
|     Encryption
```

### Cómo funciona...

El script lee la respuesta al comando SMB `SMB2_COM_NEGOTIATE` y analiza (*parses*) el campo que describe las capacidades del servidor. Esta técnica no requiere autenticación, y la información podría utilizarse para determinar qué versión del sistema operativo ejecuta el *host* observando los dialectos SMB disponibles. Las capacidades se listarán para cada dialecto SMB disponible, ya que pueden admitir distintas características.

Puedes determinar si un servidor SMB admite cifrado si lo ves listado como una capacidad en los resultados del script.

### Hay más...

Para detectar si la firma de mensajes (*message signing*) está habilitada, necesitas usar scripts diferentes. `smb2-security-mode` y `smb-security-mode` pueden utilizarse de la siguiente manera:

```bash
$nmap -p445 --script smb-security-mode,smb2-security-mode <target>
```

El resultado del escaneo te indicará si la firma de mensajes está habilitada:

```text
| smb2-security-mode:
|   3.1.1:
|_    Message signing enabled but not required
```

Por último, es importante señalar que la firma de mensajes podría estar habilitada pero no ser obligatoria. Los servidores SMB seguros deben exigir explícitamente que la firma de mensajes sea obligatoria.

---

[← Capítulo 7](07%20-%20Cap%C3%ADtulo%207%20-%20Escaneo%20de%20servidores%20de%20correo.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 9 →](09%20-%20Cap%C3%ADtulo%209%20-%20Escaneo%20de%20sistemas%20ICS-SCADA.md)
