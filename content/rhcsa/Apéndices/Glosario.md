---
title: "Glosario"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Apéndices"
type: "glossary"
tags:
  - rhcsa
  - rhel10
  - glosario
---

# Glosario

[← Apéndice E](Ap%C3%A9ndice%20E%20-%20Plan%20de%20Estudio.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md)

**`$PATH`** Variable que contiene una lista de directorios en los que se buscan archivos ejecutables cuando un usuario introduce un comando. ^gloss001

**.** El directorio actual. Su valor puede consultarse mediante el comando **`pwd`**. ^gloss002

## A

**absolute filename (nombre de archivo absoluto)** Nombre de archivo completo que comienza con el nombre del directorio raíz e incluye todos los directorios hasta el archivo o directorio actual. ^gloss003

**access control list (ACL) (lista de control de acceso)** En los permisos de Linux, sistema que permite conceder permisos a más de un usuario y a más de un grupo. Las listas de control de acceso también permiten a los administradores establecer permisos predeterminados para directorios específicos. ^gloss004

**Alma Linux** Alternativa gratuita y de código abierto a Red Hat Enterprise Linux, que consiste en el código fuente de RHEL sin ningún tipo de licenciamiento. ^gloss005

**anacron** Servicio que garantiza que los trabajos críticos de `cron` puedan ejecutarse cuando el servidor está apagado en el momento en que el trabajo debería haberse ejecutado normalmente. Puede considerarse una extensión de `cron`. ^gloss006

**AND (&&)** Construcción lógica que puede utilizarse en *scripts*. En una construcción AND, el segundo comando se ejecuta únicamente tras la ejecución exitosa del primer comando. ^gloss007

**application profile (perfil de aplicación)** Colección de paquetes que puede utilizarse para instalar una versión específica de software, de acuerdo con un perfil de instalación específico. ^gloss008

**application stream** Versión específica de un módulo de `dnf` que puede instalarse como tal. ^gloss009

**archiving (archivado)** Sistema que garantiza que los datos puedan respaldarse adecuadamente. ^gloss010

**at** Servicio que puede utilizarse para programar trabajos futuros de ejecución única. ^gloss011

**attribute (atributo)** Propiedad que puede asignarse a un archivo o directorio y que se aplicará sin importar qué usuario con permiso de acceso acceda al archivo. Por ejemplo, un archivo que tiene establecido el atributo inmutable (**`i`**) no puede eliminarse, ni siquiera por el usuario `root`. Sin embargo, el usuario `root` tiene la *capability* de cambiar el atributo, lo que le permitiría eliminar el archivo de todos modos. ^gloss012

**audit log (registro de auditoría)** Archivo de registro principal en `/var/log/audit/audit.log`, que de forma predeterminada contiene todos los mensajes registrados por el servicio `auditd`. ^gloss013

**auditd** Servicio que se ejecuta de forma predeterminada en Red Hat Enterprise Linux y puede configurarse para registrar información muy detallada sobre lo que ocurre en RHEL. La auditoría es complementaria al registro del sistema y puede usarse por motivos de cumplimiento normativo. En RHEL, el sistema de auditoría se encarga de registrar los mensajes relacionados con SELinux, lo que lo convierte en un sistema relativamente importante. ^gloss014

**autofs** Servicio que se encarga de montar automáticamente sistemas de archivos en el momento en que se accede a un directorio específico. Este servicio resulta muy útil para garantizar el montaje automático de los directorios personales de los usuarios en un sistema centralizado de gestión de usuarios, como el que puede implementarse mediante el servicio LDAP. ^gloss015

**automount** Proceso iniciado por el servicio `autofs`. *Véase* `autofs` para más detalles. ^gloss016

## B

**background process (proceso en segundo plano)** Proceso que se ejecuta en un sistema sin ocupar activamente una consola. Los procesos pueden iniciarse en segundo plano añadiendo un `&` después del comando que inicia el proceso. *Véase también* `foreground process`. ^gloss017

**backup (copia de seguridad)** Copia de datos importantes que puede restaurarse si en algún momento los datos originales se pierden. ^gloss018

**Bash** La *shell* predeterminada que se utiliza en Red Hat Enterprise Linux. ^gloss019

**Basic Input/Output System (BIOS)** Primer software que se inicia al encender un equipo en ordenadores antiguos compatibles con IBM. La configuración de la BIOS puede modificarse mediante el programa de configuración de la BIOS. *Véase también* `Unified Extensible Firmware Interface (UEFI)`. ^gloss020

**binary (binario)** Sistema de numeración basado en valores de bit que pueden estar activados o desactivados. Los números binarios son 0 y 1. Dado que los números binarios son difíciles de manejar, suelen utilizarse números decimales, hexadecimales u octales. ^gloss021

**BIOS** *Véase* `Basic Input/Output System`. ^gloss022

**boot loader (*bootloader*)** Programa que se inicia en primer lugar al arrancar un equipo y que se encarga de cargar el kernel del sistema operativo y el `initramfs`. ^gloss023

**BtrFS** Sistema de archivos Linux de propósito general que se espera que se convierta en el sistema de archivos predeterminado en Red Hat Enterprise Linux en una futura versión. ^gloss024

**bzip2** Utilidad de compresión que puede emplearse como alternativa a `gzip`. ^gloss025

## C

**cache (caché)** En la gestión de memoria, área de memoria donde se almacenan los archivos utilizados recientemente. La caché es un mecanismo importante para acelerar las lecturas en los servidores. ^gloss026

**capability** Tarea específica que puede realizarse en Linux. El usuario `root` tiene acceso a todas las *capabilities*; los usuarios normales solo tienen acceso a conjuntos limitados de *capabilities*. ^gloss027

**CentOS** Distribución Linux que se originó como una distribución basada en el código fuente de RHEL, de cuyos paquetes se eliminó el logotipo de Red Hat para permitir la distribución gratuita del software. Desde que Red Hat adquirió CentOS, fue descontinuada en su forma anterior y ahora está disponible como CentOS Stream, una plataforma en la que se ofrecen y prueban las nuevas características de RHEL antes de llegar a RHEL. ^gloss028

**certificate (certificado)** En criptografía PKI, contiene la clave pública del emisor del certificado. Esta clave pública está firmada con el certificado de una autoridad de certificación, lo que garantiza su fiabilidad. ^gloss029

**certificate authority (CA) (autoridad de certificación)** Organización reconocida que puede utilizarse para garantizar la fiabilidad de los certificados PKI. La autoridad de certificación proporciona un certificado que puede utilizarse para firmar certificados de clave pública. En lugar de recurrir a organizaciones reconocidas, también pueden utilizarse certificados autofirmados para fines internos. ^gloss030

**chrony** Servicio que ofrece servicios de sincronización horaria en Red Hat Enterprise Linux. ^gloss031

**chroot** Entorno en el que una parte del sistema de archivos se presenta como si fuera la raíz del sistema de archivos. `chroot` se utiliza como característica de seguridad que oculta la parte del sistema operativo que no requieren determinados servicios. ^gloss032

**CIFS** *Véase* `Common Internet File System`. ^gloss033

**cloud (nube)** Plataforma de computación que permite el uso flexible de recursos informáticos alojados. ^gloss034

**Common Internet File System (CIFS)** Versión estandarizada del protocolo Server Message Block (SMB) de Microsoft, utilizado para proporcionar acceso a impresoras, archivos y directorios compartidos de forma compatible con servidores y clientes Windows. CIFS se ha convertido en el estándar de facto para compartir archivos en TI. ^gloss035

**compression (compresión)** Tecnología utilizada para reducir el tamaño de los archivos analizando patrones redundantes y almacenándolos de manera más eficiente. ^gloss036

**conditional loop (bucle condicional)** En *shell scripting*, conjunto de comandos que se ejecuta repetidamente solo si se cumplen una o varias condiciones específicas. ^gloss037

**connection (en configuración de tarjeta de red)** Conjunto de parámetros de configuración de red asociados a una interfaz de red. ^gloss038

**connection (en comunicación de red)** Sesión entre dos partes que se ha inicializado y existirá hasta el momento en que la conexión se cierre. ^gloss039

**console (consola)** En Linux, el terminal principal donde trabaja un usuario. También es un dispositivo específico denominado `/dev/console`. ^gloss040

**container (contenedor)** Aplicación lista para ejecutarse que se inicia a partir de una imagen e incluye todas las dependencias de la aplicación. ^gloss041

**container engine (motor de contenedores)** Código que permite que los contenedores se ejecuten sobre un sistema operativo. ^gloss042

**context** En SELinux, etiqueta utilizada para definir los atributos de seguridad de usuarios, procesos, puertos y directorios. Estos *contexts* se utilizan en la política de SELinux para definir reglas de seguridad. ^gloss043

**context switch (cambio de contexto)** Momento en el que la CPU pasa de ejecutar una tarea a ejecutar otra tarea. ^gloss044

**context type (tipo de *context*)** En SELinux, etiqueta que identifica las propiedades SELinux de usuarios, puertos y procesos. ^gloss045

**Coordinated Universal Time (UTC) (Tiempo Universal Coordinado)** Estándar horario que es idéntico en todo el mundo, sin importar la zona horaria específica en la que se encuentre el usuario. UTC corresponde aproximadamente al horario del meridiano de Greenwich (GMT). ^gloss046

**credentials file (archivo de credenciales)** Archivo que puede utilizarse para montar sistemas de archivos CIFS automáticamente desde el archivo `/etc/fstab`. El archivo de credenciales se almacena en un lugar seguro, como el directorio personal del usuario `root`, y contiene el nombre de usuario y la contraseña utilizados para montar el sistema de archivos remoto. ^gloss047

**cron** Servicio encargado de iniciar servicios repetidamente en momentos específicos. ^gloss048

**cryptography (criptografía)** Técnica utilizada para proteger datos, a menudo convirtiendo la información en un estado ilegible, donde se utilizan claves para descifrar los datos cifrados. La criptografía se usa no solo para proteger archivos durante su transmisión, sino también para asegurar el procedimiento de autenticación. ^gloss049

## D

**default route (ruta predeterminada)** Ruta que se utiliza por defecto para reenviar paquetes IP cuyo destino está en una red externa. ^gloss050

**dependency (dependencia)** En general, situación en la que un elemento necesita otro elemento. Las dependencias se dan en múltiples niveles en Linux. En la gestión de paquetes RPM, una dependencia es un paquete de software que debe estar presente para que otro paquete pueda instalarse. En Systemd, una dependencia es una *unit* de Systemd que debe cargarse antes de que pueda cargarse otra *unit*. ^gloss051

**dependency hell (infierno de dependencias)** Situación en la que, para instalar un paquete, se necesitan otros paquetes que, a su vez, pueden requerir otras dependencias. El problema del infierno de dependencias se ha resuelto mediante la introducción de sistemas basados en repositorios. ^gloss052

**destination (destino)** En `rsyslog`, lugar al que el sistema de registro debe enviar los mensajes de log. Los destinos suelen ser archivos, pero también pueden ser módulos de entrada, módulos de salida, usuarios o hosts. ^gloss053

**device (dispositivo)** Periférico conectado a un ordenador para realizar una tarea específica. ^gloss054

**device file (archivo de dispositivo)** Archivo que se crea en el directorio `/dev` y que se utiliza para representar un dispositivo e interactuar con él. ^gloss055

**device mapper** Servicio utilizado por el kernel de Linux para comunicarse con los dispositivos de almacenamiento. El *device mapper* lo utilizan LVM, multipath y otros dispositivos, pero no los discos duros convencionales. Los archivos de dispositivo creados por el *device mapper* se encuentran en el directorio `/dev/mapper`. ^gloss056

**directory (directorio)** Carpeta en el sistema de archivos que puede utilizarse para almacenar archivos de forma organizada. ^gloss057

**disabled mode (modo deshabilitado)** Modo de SELinux en el que SELinux está completamente desactivado. ^gloss058

**distribution (distribución)** Versión de Linux que viene con su propio programa de instalación o lista para su uso. Dado que Linux es una colección de distintas herramientas y otros componentes, la distribución Linux reúne estas herramientas y componentes, puede mejorarlos o no, y los distribuye para que los usuarios no tengan que recopilar todos los componentes por sí mismos. ^gloss059

**dmesg** Utilidad que puede emplearse para leer el *kernel ring buffer*, que contiene mensajes de registro generados por el kernel de Linux. ^gloss060

**dnf** Gestor de software que sustituye a la utilidad **`yum`** en RHEL 10. ^gloss061

**Domain Name System (DNS)** Sistema global utilizado para asociar nombres lógicos de servidores con direcciones IP. ^gloss062

**dracut** Utilidad empleada para generar el `initramfs`, una parte esencial del sistema operativo Linux que contiene controladores y otros archivos vitales necesarios para iniciar un sistema Linux. ^gloss063

**Dynamic Host Configuration Protocol (DHCP)** Protocolo utilizado para garantizar que los hosts puedan obtener una dirección IP y la información relacionada de forma automática. ^gloss064

**dynamic route (ruta dinámica)** Ruta de red gestionada por un protocolo de enrutamiento automático. ^gloss065

## E

**enforcing mode (modo *enforcing*)** Modo de SELinux en el que SELinux está totalmente operativo y aplica todas las restricciones configuradas para un sistema específico. ^gloss066

**environment (entorno)** Conjunto de ajustes que utilizan los usuarios o los procesos para realizar su trabajo. ^gloss067

**epoch time (tiempo *epoch*)** En Linux, el número de segundos transcurridos desde el *epoch* (que corresponde a la medianoche del 1 de enero de 1970). Algunas utilidades escriben el tiempo *epoch* en lugar de la hora real del reloj. ^gloss068

**escaping (escape de caracteres)** En un entorno de *shell*, uso de una sintaxis especial para garantizar que determinados caracteres no sean interpretados por la *shell*. El escape puede ser necesario para mostrar caracteres específicos en pantalla o para asegurar que los metacaracteres de expresiones regulares no sean interpretados primero por la *shell* Bash. ^gloss069

**exec** Llamada al sistema que sustituye el proceso actual por otro. *Véase también* `fork`. ^gloss070

**export (exportación)** En NFS, directorio que se comparte en un servidor NFS para permitir el acceso a otros servidores. ^gloss071

**Ext2, Ext3 y Ext4** Tres versiones diferentes del sistema de archivos Ext. Hasta RHEL 6, Ext4 fue el sistema de archivos predeterminado. Actualmente se considera inadecuado para las necesidades de almacenamiento modernas, razón por la cual Ext4 fue reemplazado en RHEL 7 por XFS como sistema de archivos predeterminado. ^gloss072

**extended partition (partición extendida)** Solución para crear más de cuatro particiones en un disco MBR. En los discos MBR, se puede almacenar un máximo de cuatro particiones en la tabla de particiones. Para poder superar ese límite, una de las cuatro particiones puede crearse como una partición extendida. Dentro de una partición extendida pueden crearse particiones lógicas, que funcionarán igual que las particiones normales, permitiendo a los administradores del sistema crear más particiones. ^gloss073

**external command (comando externo)** Comando que existe como un archivo en disco. ^gloss074

## F

**facility** En `rsyslogd`, origen del que procede la información de registro. En `rsyslogd` se ha definido un número estrictamente limitado de *facilities*. ^gloss075

**Fedora** Distribución Linux gratuita y de código abierto patrocinada por Red Hat. En Fedora se proporcionan y prueban nuevas características. Algunas de estas características se incluirán en versiones posteriores de Red Hat Enterprise Linux. ^gloss076

**FHS** *Véase* `Filesystem Hierarchy Standard`. ^gloss077

**file descriptor (descriptor de archivo)** Puntero que utiliza un proceso Linux para hacer referencia a los archivos que están siendo usados por dicho proceso. ^gloss078

**file system (sistema de archivos)** Estructura lógica que se crea en un dispositivo de almacenamiento. En un sistema de archivos Linux, se utilizan *inodes* para la administración del sistema de archivos, y los datos reales se escriben en bloques. *Véase también* `inode`. ^gloss079

**Filesystem Hierarchy Standard (FHS)** Estándar que define qué directorios de Linux deben utilizarse para cada propósito. Lee **`man 7 file-hierarchy`** para consultar una especificación del FHS. ^gloss080

**firewall** Solución que puede utilizarse para filtrar paquetes en una red. Los *firewalls* se emplean para garantizar que solo el tráfico autorizado pueda alcanzar un sistema. Un *firewall* puede ofrecerse mediante la funcionalidad `netfilter` del kernel de Linux, aunque a menudo también se ofrece como un dispositivo dedicado en la red. ^gloss081

**firewalld** Servicio moderno (que sustituye a `iptables`) utilizado desde RHEL 7 para implementar el filtrado de paquetes basado en el marco de *firewall* del kernel de Linux. ^gloss082

**Flatpak** Nueva solución en RHEL 10 que se utiliza para instalar aplicaciones gráficas. Entre sus características únicas se encuentra que el paquete Flatpak contiene todas las dependencias necesarias para la aplicación y que la aplicación se ejecuta completamente aislada de otras aplicaciones. ^gloss083

**folder (carpeta)** También denominada directorio, estructura del sistema de archivos utilizada para organizar archivos que pertenecen juntos. ^gloss084

**foreground process (proceso en primer plano)** Proceso que se ejecuta en un sistema y ocupa la consola en la que está corriendo. Los procesos Linux iniciados por usuarios pueden lanzarse en primer plano o en segundo plano. Si un proceso se ha iniciado en primer plano, no pueden iniciarse otros procesos en el mismo terminal hasta que finalice o se pase a segundo plano. *Véase también* `background process`. ^gloss085

**fork** Llamada al sistema que inicia un nuevo proceso como hijo del proceso actual. Es la forma predeterminada en que se ejecutan los comandos. *Véase también* `exec`. ^gloss086

**fstab** Archivo de configuración utilizado en Linux para montar sistemas de archivos automáticamente al iniciarse el sistema. ^gloss087

**fully qualified domain name (FQDN)** *Hostname* DNS completo que contiene el nombre del host (como `myserver`), así como el dominio DNS en el que se utiliza (como `example.com`), dando lugar al FQDN `myserver.example.com`. ^gloss088

## G

**GECOS** Campo en el archivo `/etc/passwd` que puede utilizarse para almacenar datos personales sobre un usuario en el sistema operativo Linux. Originalmente, GECOS significaba *General Electric Comprehensive Operating Supervisor*. ^gloss089

**globally unique ID (GUID)** Número de identificación compuesto por partes que garantizan su unicidad global. ^gloss090

**GPT** *Véase* `GUID Partition Table`. ^gloss091

**group (grupo)** Colección de elementos. En la gestión de usuarios, un grupo se utiliza para asignar permisos a varios usuarios simultáneamente. En Linux, todo usuario es miembro de al menos un grupo. ^gloss092

**group owner (grupo propietario)** Grupo establecido como propietario de un archivo o directorio. En Linux, cada archivo y directorio tiene un usuario propietario y un grupo propietario. La propiedad de grupo se establece al crear los archivos y, salvo que se configure lo contrario, se asigna al grupo primario del usuario que crea el archivo. ^gloss093

**GRUB 2** El *bootloader* instalado en la mayoría de los sistemas que necesitan arrancar Linux. GRUB 2 proporciona un indicador de arranque (*boot prompt*) desde el que se pueden introducir distintas opciones de arranque del kernel, lo cual resulta útil si necesitas solucionar problemas del procedimiento de arranque. ^gloss094

**GUID** *Véase* `globally unique ID`. ^gloss095

**GUID Partition Table (GPT)** Solución moderna para almacenar particiones en un disco duro, frente a la antigua tabla de particiones MBR. En las particiones GUID se puede crear un total de 128 particiones y ya no existe diferencia entre particiones primarias, extendidas y lógicas. ^gloss096

**gzip** Una de las utilidades más comunes empleadas para comprimir y descomprimir archivos en Linux. ^gloss097

## H

**hard link** Nombre asociado a un *inode*. Los *inodes* se utilizan para almacenar archivos en Linux. Un *inode* contiene la administración completa del archivo, incluidos los bloques en los que se almacena el archivo. Un archivo que no tiene al menos un *hard link* se considera un archivo eliminado. Para aumentar la accesibilidad de un archivo, puede crearse más de un *hard link* para un *inode*. ^gloss098

**hardware time (hora de hardware)** Hora proporcionada por el hardware del ordenador, normalmente el reloj de la BIOS. Cuando un sistema Linux arranca, establece la hora de software basándose en la hora de hardware. Dado que la hora de hardware suele ser imprecisa, la mayoría de los sistemas Linux utilizan el protocolo Network Time Protocol (NTP) para sincronizar la hora del sistema con una fuente horaria fiable. ^gloss099

**hexadecimal** Sistema de numeración en base 16 basado en grupos de 4 bytes. Los números hexadecimales comienzan con el rango del 0 al 9, seguido de la A a la F. Dado que el formato hexadecimal es mucho más eficiente en la tecnología informática, los números hexadecimales se utilizan con frecuencia. En IPv6, las direcciones IP se escriben como números hexadecimales. ^gloss100

**hypervisor (hipervisor)** Software, firmware o hardware informático que crea y ejecuta máquinas virtuales. En Linux, KVM se utiliza como el software de hipervisor habitual. ^gloss101

## I

**image (imagen)** Instancia de solo lectura a partir de la cual se inicia un contenedor. ^gloss102

**inheritance (herencia)** En la gestión de permisos, situación en la que los nuevos archivos creados dentro de un directorio heredan la configuración de permisos del directorio padre. ^gloss103

**init** Primer proceso que se inicia una vez que se han cargado el kernel de Linux y el `initramfs`. A partir del proceso `init` se inician todos los demás procesos. A partir de RHEL 7, el proceso `init` fue reemplazado por Systemd. ^gloss104

**initramfs** Sistema de archivos RAM inicial. Contiene controladores y otros archivos necesarios en las primeras etapas del arranque de un sistema Linux. En Red Hat Enterprise Linux, el `initramfs` se genera durante la instalación y puede volver a crearse manualmente mediante la utilidad **`dracut`**. ^gloss105

**inode** Estructura que contiene la administración completa de un archivo. Todo archivo en Linux tiene un *inode*, y este contiene todas las propiedades del archivo excepto el nombre del archivo. ^gloss106

**input module (módulo de entrada)** En `rsyslog`, módulo que permite a `rsyslog` recibir mensajes de registro desde orígenes específicos. ^gloss107

**interface (interfaz)** En redes Linux, conjunto de parámetros de configuración que pueden activarse para un dispositivo específico. Pueden existir varias configuraciones de interfaz para un dispositivo, pero solo una interfaz puede estar activa a la vez para ese dispositivo. ^gloss108

**internal command (comando interno)** Comando que forma parte de la *shell* y no existe como un archivo en disco. ^gloss109

**Internet Protocol (IP)** Protocolo principal de comunicaciones utilizado por los ordenadores para comunicarse. El protocolo IP existe en dos versiones (IPv4 e IPv6). Además del direccionamiento de nodos, define el enrutamiento, lo que permite que los nodos se contacten entre sí. ^gloss110

**IP** *Véase* `Internet Protocol`. ^gloss111

**iptables** Solución más antigua para crear reglas de *firewall* en el sistema operativo Linux. Interactúa con la funcionalidad de *firewall* `netfilter` del kernel de Linux y era la solución predeterminada para crear *firewalls* por software en versiones anteriores de RHEL. A partir de RHEL 7, `iptables` fue reemplazado por `firewalld`. ^gloss112

**IPv4** Versión 4 del protocolo Internet Protocol. Se desarrolló en la década de 1970 y se introdujo en 1981. Permite direccionar un máximo teórico de unos 4 mil millones de nodos mediante un espacio de direcciones de 32 bits. Sigue siendo la versión de IP más importante en uso. ^gloss113

**IPv6** Versión 6 del protocolo Internet Protocol. Se desarrolló en la década de 1990 para resolver la escasez de direcciones IPv4. Utiliza un espacio de direcciones de 128 bits que permite direccionar 3,4e38 nodos y, por tanto, se considera un espacio de direcciones prácticamente ilimitado. ^gloss114

**iteration (iteración)** En *shell scripting*, cada una de las veces que se procesa un bucle condicional hasta alcanzar el resultado deseado. ^gloss115

## J

**job (trabajo)** En una *shell* de Linux, tarea que se ejecuta en el terminal actual. Los trabajos pueden iniciarse en primer plano y en segundo plano. Todo trabajo también es visible como un proceso. ^gloss116

**journalctl** Comando utilizado para gestionar `systemd-journald`. ^gloss117

**journald** *Véase* `systemd-journald`. ^gloss118

## K

**kernel** Componente central del sistema operativo. Gestiona las solicitudes de E/S del software y las traduce en instrucciones de procesamiento de datos para el hardware del ordenador. ^gloss119

**kernel ring buffer (búfer circular del kernel)** Parte de la memoria donde se almacenan los mensajes generados por el kernel. El comando **`dmesg`** permite leer el contenido del *kernel ring buffer*. ^gloss120

**kernel space (espacio de kernel)** Parte de la memoria reservada para ejecutar instrucciones privilegiadas. El espacio de kernel suele ser accesible por el kernel del sistema operativo, las extensiones del kernel y la mayoría de los controladores de dispositivos. Normalmente, las aplicaciones se ejecutan en espacio de usuario (*user space*), lo que garantiza que una aplicación defectuosa no pueda bloquear todo el sistema informático. ^gloss121

**Kernel-based Virtual Machine (KVM)** Módulo del kernel de Linux que actúa como hipervisor y permite ejecutar máquinas virtuales directamente sobre el kernel de Linux. ^gloss122

**key-based login (inicio de sesión basado en claves)** En SSH, inicio de sesión que utiliza claves pública/privada para demostrar la identidad del usuario que desea iniciar sesión. Por lo general, el inicio de sesión basado en claves se considera más seguro que el inicio de sesión basado en contraseña. ^gloss123

**kill** Comando que puede utilizarse para enviar una señal a un proceso de Linux. Hay muchas señales definidas (véase **`man 7 signal`**), pero solo unas pocas se utilizan habitualmente, entre ellas `SIGTERM` y `SIGKILL`, ambas empleadas para detener procesos. ^gloss124

**Kubernetes** Estándar en la orquestación de contenedores y también la base de Red Hat OpenShift. ^gloss125

**KVM** *Véase* `Kernel-based Virtual Machine`. ^gloss126

## L

**label** (etiqueta) Nombre que se puede asignar a un sistema de archivos. Usar etiquetas puede ser una buena idea porque, una vez asignada una etiqueta, nunca cambiará, lo que garantiza que el sistema de archivos pueda seguir montándose aunque cambien otros parámetros como el nombre del dispositivo. Sin embargo, los UUID se consideran más seguros que las etiquetas, ya que la probabilidad de tener una etiqueta duplicada por accidente es mucho mayor que la de tener un UUID duplicado. *Véase también* universally unique ID (UUID). ^gloss127

**line anchor** (anclaje de línea) En expresiones regulares, carácter que hace referencia a una posición específica dentro de una línea. ^gloss128

**linger** Funcionalidad de Systemd necesaria para iniciar *units* de usuario de Systemd durante el arranque del sistema y no al iniciar sesión el usuario. ^gloss129

**Linux** Sistema operativo tipo UNIX que consta de un *kernel* desarrollado originalmente por Linus Torvalds (de ahí el nombre Linux). Un sistema operativo Linux actual consta de un *kernel* y numerosas herramientas de código abierto que conforman un sistema operativo completo. Linux se empaqueta en forma de distribución. Actualmente, Red Hat Enterprise Linux se encuentra entre las distribuciones Linux más utilizadas. ^gloss130

**log rotation** (rotación de logs) Servicio que garantiza que los archivos de log no crezcan demasiado. Los archivos de log se supervisan según parámetros específicos, como una antigüedad o un tamaño máximos. Una vez alcanzado dicho parámetro, se cierra el archivo de log y se abre uno nuevo. Los archivos de log antiguos se conservan durante un período limitado y se eliminan, a menudo tras solo un par de semanas. ^gloss131

**logical extent** (extensión lógica) Bloque de construcción utilizado en LVM para crear *logical volumes*. Normalmente tiene un tamaño de unos pocos megabytes que corresponde al tamaño de las *physical extents* utilizadas. ^gloss132

**logical partition** (partición lógica) Partición que se crea dentro de una partición extendida. *Véase también* extended partition. ^gloss133

**logical volume** En LVM, entidad sobre la que se crea un sistema de archivos. Los *logical volumes* se utilizan con frecuencia en RHEL porque ofrecen ventajas importantes, como la opción de redimensionar dinámicamente el *logical volume* y el sistema de archivos que aloja. ^gloss134

**Logical Volume Manager (LVM)** Software que permite trabajar con *logical volumes*. ^gloss135

**login shell** *Shell* que se abre directamente después de que un usuario haya iniciado sesión. ^gloss136

**LVM** *Véase* Logical Volume Manager. ^gloss137

## M

**masquerading** (enmascaramiento) Solución que permite acceder a un rango de direcciones IP privadas que no es directamente accesible desde redes externas utilizando una única dirección IP pública expuesta en un enrutador. Esto también se conoce como Network Address Translation (NAT). ^gloss138

**Master Boot Record (MBR)** En un sistema BIOS, los primeros 512 bytes del disco duro principal. Contiene un *bootloader* y una tabla de particiones que dan acceso a las distintas particiones del disco duro de ese equipo. ^gloss139

**MBR** *Véase* Master Boot Record. ^gloss140

**module** (módulo) Fragmento de código acoplable. Diversos sistemas en Linux utilizan módulos, como el *kernel*, GRUB 2, `rsyslog`, entre otros. Mediante módulos, los componentes de Linux pueden ampliarse fácilmente, y añadir funcionalidad no requiere reescribir por completo el software. ^gloss141

**module (in dnf)** (módulo en dnf) Colección de paquetes de software que puede gestionarse como una única entidad y que puede contener diferentes versiones de una solución de software. ^gloss142

**mount** (montaje) Conexión que se establece entre un dispositivo y un directorio. Para acceder a los archivos de determinados dispositivos de almacenamiento, es necesario montar el dispositivo de almacenamiento en un directorio. Esto configura el directorio especificado como punto de acceso a los archivos del dispositivo de almacenamiento. Por lo general, los montajes los organiza el administrador del sistema y no son visibles para los usuarios finales. ^gloss143

**multiplier** (multiplicador) En expresiones regulares, carácter que indica que se hace referencia a múltiples repeticiones del carácter anterior. ^gloss144

## N

**namespace** Entorno aislado creado por el *kernel* de Linux que permite ejecutar contenedores en completo aislamiento. Existen *namespaces* para múltiples aspectos del sistema operativo, incluidos montajes, procesos, usuarios y otros. ^gloss145

**netfilter** Parte del *kernel* de Linux que implementa el filtrado de *firewall*. ^gloss146

**netmask** *Véase* subnet mask. ^gloss147

**Network Address Translation (NAT)** *Véase* masquerading. ^gloss148

**Network File System (NFS)** Solución habitual de UNIX para exportar sistemas de archivos físicos a otros *hosts* de la red. Los demás *hosts* pueden montar el directorio NFS exportado en su sistema de archivos local. ^gloss149

**network time** (hora de red) Hora que se proporciona a través de la red. ^gloss150

**Network Time Protocol (NTP)** Estándar utilizado para proporcionar una hora fiable a los servidores de una red. En RHEL 10, NTP se implementa mediante el servicio `chronyd`. ^gloss151

**NFS** *Véase* Network File System. ^gloss152

**nftables** Servicio que gestiona el *firewall* del *kernel*. Sustituye al antiguo servicio `iptables`. ^gloss153

**nice** Método para cambiar la prioridad de los procesos de Linux. Un valor `nice` negativo hace que el proceso sea más agresivo, otorgándole mayor prioridad (lo cual se expresa mediante un número de prioridad más bajo); un valor `nice` positivo hace que un proceso sea menos exigente para que ceda prioridad a otros procesos. ^gloss154

**NTP** *Véase* Network Time Protocol. ^gloss155

## O

**octal** Esquema de numeración que utiliza únicamente los dígitos del 0 al 7. Se emplea al trabajar con permisos en Linux mediante el ajuste **`umask`** o el comando **`chmod`**. ^gloss156

**OpenShift** Plataforma de Red Hat, basada en Kubernetes, que se utiliza para la orquestación de contenedores. ^gloss157

**OR** Operación lógica en la que el segundo comando solo se ejecuta si el primer comando no logra ejecutarse. ^gloss158

**orchestration** (orquestación) Técnica que garantiza que los contenedores puedan ofrecerse de forma escalable y redundante en entornos corporativos. ^gloss159

**output module** (módulo de salida) En `rsyslog`, módulo que se utiliza para enviar mensajes de log a un destino específico. Los módulos de salida hacen que `rsyslogd` sea flexible y permiten utilizar destinos de log que no son nativos de `rsyslog`. ^gloss160

**ownership** (propiedad) En los permisos de sistemas de archivos, la base de los permisos efectivos que tiene un usuario. Cada archivo tiene asignado un usuario propietario y un grupo propietario. ^gloss161

## P

**package** (paquete) Conjunto empaquetado que se utiliza para distribuir software. Un paquete suele contener un archivo comprimido de ficheros y metadatos que incluyen instrucciones sobre cómo instalar esos archivos. ^gloss162

**package group** (grupo de paquetes) Grupo de paquetes que puede instalarse como tal mediante el comando **`dnf groups install`**. ^gloss163

**package group (in dnf)** (grupo de paquetes en dnf) Grupo de paquetes de software que puede instalarse con un único comando. ^gloss164

**pager** (paginador) Programa que puede usarse para desplazarse página a página por un archivo de texto. La utilidad **`less`** proporciona uno de los paginadores más comunes en Linux. ^gloss165

**parent shell** (*shell* padre) Entorno desde el cual se inicia un script de *shell* o un programa. Los procesos o scripts hijos heredan la configuración del *parent shell*. ^gloss166

**partition** (partición) Subdivisión de un disco duro sobre la que se puede crear un sistema de archivos para montarlo en la estructura de directorios. ^gloss167

**passphrase** (frase de contraseña) Básicamente una contraseña, pero pensada para ser más larga y segura que una contraseña convencional. ^gloss168

**password** (contraseña) Token que se utiliza en la autenticación. La contraseña es una palabra secreta que pueden establecer los usuarios individuales y que se almacena de forma cifrada. ^gloss169

**path** (ruta) Referencia completa a la ubicación de un archivo. ^gloss170

**permissions** (permisos) Atributos que se pueden establecer en archivos o directorios para permitir a usuarios o grupos el acceso a dichos archivos o directorios. ^gloss171

**permissive mode** (modo permisivo) Modo de SELinux en el que no se bloquea nada, pero todo se registra en el log de auditoría. Este modo se utiliza normalmente para diagnosticar problemas de SELinux. ^gloss172

**physical extent** (extensión física) Bloque de construcción físico que se utiliza al crear *physical volumes* de LVM. Normalmente, su tamaño es de varios megabytes. ^gloss173

**physical volume** Bloque de construcción fundamental de una configuración de LVM. El *physical volume* suele corresponder a una partición o a un dispositivo de disco completo. ^gloss174

**PID** *Véase* process identification number. ^gloss175

**pipe** (tubería) Estructura que puede utilizarse para reenviar la salida de un comando con el fin de usarla como entrada para otro comando. ^gloss176

**policy** *Véase* SELinux policy. ^gloss177

**port** (puerto) Número que utiliza un proceso para ofrecer acceso a dicho proceso a través de una conexión de red. ^gloss178

**port forwarding** (reenvío de puertos) Técnica de *firewall* en la que el tráfico entrante en un puerto específico se reenvía a otro puerto, que puede estar en el mismo *host* o en un *host* diferente. ^gloss179

**Portable Operating System Interface (POSIX)** Estándar creado para mantener la compatibilidad entre sistemas operativos. El estándar se aplica principalmente a UNIX y garantiza que distintas variantes de Linux y UNIX sean compatibles entre sí. ^gloss180

**portmapper** Servicio de Remote Procedure Call que debe ejecutarse en sistemas que proporcionan servicios RPC. Portmapper utiliza puertos dinámicos que no corresponden a puertos TCP o UDP específicos; el servicio elige un puerto UDP o TCP que se utilizará mientras el proceso esté activo. Cuando se reinicia el proceso, es probable que se utilicen puertos diferentes. Deben mapearse a puertos UDP y TCP fijos para poder abrir el *firewall* para esos puertos. Portmapper sigue siendo utilizado por componentes del servicio NFS. ^gloss181

**POSIX** *Véase* Portable Operating System Interface. ^gloss182

**primary group** (grupo primario) Grupo que figura en el campo de pertenencia a grupo de un usuario en `/etc/passwd`. Todo usuario de Linux es miembro de un grupo primario. Además, los usuarios pueden hacerse miembros de grupos secundarios. ^gloss183

**primary partition** (partición primaria) En MBR, una de un máximo de cuatro particiones que se pueden crear en el Master Boot Record. *Véase también* extended partition. ^gloss184

**priority (in process handling)** (prioridad en la gestión de procesos) Especifica la importancia de un proceso. La prioridad del proceso se expresa con un número (que puede modificarse mediante **`nice`**). Los procesos con un número de prioridad más bajo se atienden antes que los procesos con un número de prioridad más alto. ^gloss185

**priority (in rsyslog)** (prioridad en rsyslog) Se utiliza para especificar la gravedad de un evento registrado. Según la gravedad, pueden tomarse acciones específicas. ^gloss186

**private key** (clave privada) En el cifrado de clave pública/privada, la clave que se utiliza para generar datos cifrados. ^gloss187

**privileged user** (usuario privilegiado) *Véase* root. ^gloss188

**proc** Interfaz del *kernel* que proporciona acceso a información del *kernel* y a parámetros ajustables del *kernel*. Esta interfaz está disponible a través del sistema de archivos `/proc`. ^gloss189

**process** (proceso) Tarea que se ejecuta en una máquina Linux. A grandes rasgos, un proceso corresponde a un programa, aunque un mismo programa puede iniciar múltiples procesos. ^gloss190

**process identification number (PID)** Número único que se utiliza para identificar un proceso que se ejecuta en un sistema Linux. ^gloss191

**profile** (perfil) En **`tuned`**, colección de ajustes de rendimiento que pueden aplicarse fácilmente. ^gloss192

**protocol** (protocolo) Conjunto de reglas que se utiliza en informática, por ejemplo en redes de computadoras, para establecer comunicaciones entre dos equipos. ^gloss193

**public key** (clave pública) En criptografía, clave que normalmente envía un servidor a un cliente para que este pueda devolver datos cifrados. ^gloss194

**PV** *Véase* physical volume. ^gloss195

## Q

**queue** (cola) En la gestión de procesos, lugar donde esperan los procesos antes de poder ejecutarse. ^gloss196

## R

**real-time clock (RTC)** Reloj de hardware que está instalado en la placa base del equipo. ^gloss197

**reboot** (reinicio) Procedimiento de detener el equipo y volver a iniciarlo. ^gloss198

**Red Hat Customer Portal** Plataforma que ofrece Red Hat para proporcionar parches a los clientes que cuentan con una suscripción activa. Para proporcionar estos parches y actualizaciones, Red Hat Network facilita los repositorios necesarios para este fin. ^gloss199

**Red Hat Enterprise Linux (RHEL)** Nombre del software para el que Red Hat vende suscripciones. Está disponible en una edición para servidores y una edición para escritorio. ^gloss200

**Red Hat Package Manager (RPM)** Nombre del formato de paquetes utilizado en RHEL para paquetes de software y del software de gestión de paquetes. RPM también se ha convertido en el estándar para la gestión de paquetes en muchas otras distribuciones Linux. ^gloss201

**reference clock** (reloj de referencia) Reloj que se utiliza como fuente de tiempo en una configuración horaria NTP. Por lo general, un reloj de referencia es un reloj altamente fiable en Internet, aunque también puede ser un reloj interno de la placa base del equipo. ^gloss202

**registry** (registro) Ubicación desde la que se inician las imágenes de contenedores. ^gloss203

**regular expression** (expresión regular) Patrón de búsqueda que permite a los usuarios buscar patrones de texto de forma flexible. No debe confundirse con los *shell metacharacters*. ^gloss204

**relative filename** (nombre de archivo relativo) Nombre de archivo que es relativo a un directorio distinto del directorio raíz. ^gloss205

**Remote Procedure Calls (RPC)** Método de comunicación entre procesos que permite a un programa ejecutar código en otro espacio de direcciones. Remote Procedure Calls es un protocolo antiguo y, como tal, todavía se utiliza en Network File System. ^gloss206

**repository** (repositorio) Fuente de instalación que contiene paquetes instalables y un índice con información sobre los paquetes instalables, de modo que el programa de instalación **`dnf`** pueda comparar la versión de los paquetes instalados actualmente con la versión de los paquetes disponibles en el repositorio. ^gloss207

**resident memory** (memoria residente) Páginas de memoria que están siendo utilizadas por un programa. ^gloss208

**resolver** (resolutor) Parte cliente de DNS que contiene una lista de servidores DNS con los que contactar para resolver consultas DNS. ^gloss209

**RHEL** *Véase* Red Hat Enterprise Linux. ^gloss210

**rich rules** Reglas en `firewalld` que permiten el uso de una sintaxis más elaborada para poder definir reglas más complejas. ^gloss211

**Rocky Linux** Alternativa gratuita y de código abierto a Red Hat Enterprise Linux, que consiste en el código fuente de RHEL con todo el licenciamiento eliminado. ^gloss212

**root** Cuenta de usuario privilegiada que se utiliza para tareas de administración del sistema. El usuario `root` tiene acceso a todas las capacidades, lo que significa que los permisos no se aplican al usuario `root` y que la cuenta de usuario `root` es prácticamente ilimitada. ^gloss213

**root directory** (directorio raíz) Punto de partida de la jerarquía del sistema de archivos, representado como `/`. ^gloss214

**RPC** *Véase* Remote Procedure Calls. ^gloss215

**RPM** *Véase* Red Hat Package Manager. ^gloss216

**rsyslogd** *Daemon* genérico que registra mensajes. ^gloss217

**RTC** *Véase* real-time clock. ^gloss218

## S

**Samba** Nombre del servicio de Linux que implementa el protocolo SMB. ^gloss219

**SAN** *Véase* storage-area network. ^gloss220

**scheduler** (planificador) Parte del *kernel* de Linux que supervisa la cola de procesos ejecutables y asigna tiempo de CPU a dichos procesos. ^gloss221

**secondary group** (grupo secundario) Grupo del que un usuario es miembro, pero cuya pertenencia no está definida en el archivo `/etc/passwd`. Cuando se crean archivos nuevos, el grupo secundario no se convierte automáticamente en el propietario de esos archivos. ^gloss222

**Secure Shell (SSH)** Solución que permite a los usuarios abrir un *shell* en un servidor remoto donde la seguridad se implementa mediante criptografía de clave pública/privada. ^gloss223

**Secure Sockets Layer (SSL)** *Véase* Transport Layer Security (TLS). ^gloss224

**SELinux** Módulo de seguridad del *kernel* de Linux que proporciona un mecanismo para dar soporte a políticas de seguridad de control de acceso. ^gloss225

**SELinux Policy** (política de SELinux) Colección de reglas que se utiliza para definir la seguridad de SELinux. ^gloss226

**Server Message Block (SMB)** Protocolo de nivel de aplicación que se utiliza para proporcionar acceso compartido a archivos, impresoras y puertos serie, el cual en Linux se implementa en el servidor Samba. ^gloss227

**service (in firewalld)** (servicio en firewalld) Configuración de ajustes de *firewall* que se utiliza para permitir el acceso a procesos específicos. ^gloss228

**services (in Systemd)** (servicios en Systemd) Procesos que deben iniciarse para proporcionar una funcionalidad específica. ^gloss229

**share** (recurso compartido) Directorio al que se configura acceso remoto mediante un protocolo de sistema de archivos remoto como NFS o CIFS. ^gloss230

**shebang** Caracteres utilizados en un script para indicar qué *shell* debe usarse para ejecutar el código del script de *shell*. Si no se utiliza un *shebang*, el código del script será interpretado por el *parent shell*, lo que en algunos casos puede provocar errores. Un *shebang* comienza con `#`, seguido de `!` y la ruta completa del *shell*, como `#!/bin/bash`. ^gloss231

**shell** Entorno desde el cual se pueden ejecutar comandos. Bash es el *shell* predeterminado en Linux, aunque también existen otros *shells*. ^gloss232

**shell metacharacters** (metacaracteres del *shell*) Caracteres como `*`, `?` y `[a-z]` que permiten a los usuarios hacer referencia a caracteres en nombres de archivo de forma flexible. ^gloss233

**signal** (señal) Instrucción que se puede enviar a un proceso. Existen señales comunes, como `SIGTERM` y `SIGKILL`, pero el *kernel* de Linux permite utilizar un total de 32 señales diferentes. Para enviar una señal a un proceso, utiliza el comando **`kill`**. ^gloss234

**SMB** *Véase* Server Message Block. ^gloss235

**snapshot** (instantánea) Una «foto» del estado real de un sistema de archivos. ^gloss236

**software time** (hora de software) *Véase* system time. ^gloss237

**source context** (contexto de origen) En SELinux, el *context* de los procesos o usuarios que inician una acción. Un *context* en SELinux es una etiqueta que identifica las operaciones permitidas. Todo en un entorno SELinux tiene un *context*. ^gloss238

**SSH** *Véase* Secure Shell. ^gloss239

**standard error (STDERR)** (error estándar) Ubicación predeterminada a la que un programa envía los mensajes de error. ^gloss240

**standard input (STDIN)** (entrada estándar) Ubicación predeterminada de la que un programa obtiene su entrada. ^gloss241

**standard output (STDOUT)** (salida estándar) Ubicación predeterminada a la que un programa envía su salida normal. ^gloss242

**star** Versión extendida heredada de **`tar`**, que ofrece soporte para atributos extendidos. Actualmente ya no es necesaria, ya que toda su funcionalidad se ha integrado en **`tar`**. ^gloss243

**static route** (ruta estática) Ruta que define manualmente un administrador de red. ^gloss244

**STDERR** *Véase* standard error. ^gloss245

**STDIN** *Véase* standard input. ^gloss246

**STDOUT** *Véase* standard output. ^gloss247

**storage-area network (SAN)** Solución en la que los dispositivos de disco se comparten a nivel de bloque a través de la red. De este modo, pueden utilizarse de la misma manera que los dispositivos de disco locales en un sistema Linux. iSCSI y Fibre Channel son los protocolos SAN habituales. ^gloss248

**stratum** En la sincronización horaria, se utiliza para indicar la distancia entre un servidor y una fuente horaria autoritativa de Internet. ^gloss249

**subnet mask** (máscara de subred) Subdivisión lógica de una red IP. ^gloss250

**subshell** *Shell* que se inicia desde otro *shell*. Por lo general, un *subshell* se inicia al ejecutar un script de *shell*. ^gloss251

**symbolic link** Tipo especial de archivo que contiene una referencia a otro archivo o directorio en forma de ruta absoluta o relativa. ^gloss252

**sysfs** Interfaz del *kernel* que se monta en el directorio `/sys` y que se utiliza para proporcionar acceso a parámetros que pueden emplearse para gestionar la configuración de hardware. ^gloss253

**system call** (llamada al sistema) Instrucción de bajo nivel del sistema operativo. ^gloss254

**system time** (hora del sistema) Hora que mantiene el sistema operativo. Cuando arranca un sistema Linux, la hora del sistema se establece según la hora de hardware actual y, mientras el sistema operativo está en ejecución, suele sincronizarse mediante Network Time Protocol (NTP). ^gloss255

**Systemd** Gestor de servicios en RHEL 10; Systemd es el primer proceso que se inicia después de que se haya cargado el *kernel* y se encarga de iniciar todos los demás procesos y servicios en un sistema Linux. ^gloss256

**systemd-journald** Parte de Systemd que se encarga de registrar información sobre los eventos que han estado ocurriendo. La introducción de `journald` garantiza que la información sobre todos los servicios pueda registrarse, independientemente de cómo esté configurado el propio servicio para gestionar la información que debe registrarse. ^gloss257

## T

**tainted kernel** (*kernel* contaminado) *Kernel* en el que se han cargado módulos del *kernel* no soportados. ^gloss258

**tar** *Tape Archiver*; la utilidad predeterminada de Linux que se utiliza para crear y extraer copias de seguridad. ^gloss259

**target** En Systemd, colección de archivos de *unit* que pueden gestionarse conjuntamente. ^gloss260

**target context** (contexto de destino) *Context* de SELinux que se asigna a un objeto de destino, como un puerto, un archivo o un directorio. ^gloss261

**terminal** Originalmente, la pantalla que utilizaba un usuario para escribir comandos. En los sistemas Linux modernos, pueden utilizarse pseudoterminales como reemplazo. Una pseudoterminal ofrece una ventana de *shell* desde la cual los usuarios introducen los comandos que deben ejecutarse. ^gloss262

**thin allocation** (asignación ligera) En almacenamiento, enfoque que permite al sistema presentar al usuario de almacenamiento más capacidad de la que realmente hay disponible utilizando tecnologías inteligentes para almacenar datos, como la deduplicación. ^gloss263

**thread** (hilo) Un hilo es una subdivisión de un proceso. Muchos procesos son de un solo hilo (*single-threaded*), lo que significa que el proceso es básicamente una sola entidad que debe atenderse. En un sistema informático multinúcleo o con múltiples CPU, trabajar con procesos multihilo tiene sentido. De ese modo, los distintos núcleos pueden utilizarse para gestionar los diferentes hilos, lo que permite que un proceso aproveche entornos multinúcleo o multihilo. ^gloss264

**time synchronization** (sincronización horaria) Sistema que garantiza que múltiples servidores utilicen exactamente la misma hora. Para lograr la sincronización horaria, es habitual utilizar un servidor horario externo, tal como se define en Network Time Protocol (NTP). ^gloss265

**timer** Tipo de *unit* de Systemd que puede utilizarse como alternativa a los trabajos *cron* y ejecutar *units* en un momento específico. ^gloss266

**timestamp** (marca de tiempo) Identificador que puede utilizarse en archivos, registros de bases de datos y otros tipos de datos para indicar cuándo se aplicó la última modificación. Muchos servicios dependen de las marcas de tiempo. Para garantizar que los sistemas basados en marcas de tiempo funcionen correctamente, debe configurarse la sincronización horaria. ^gloss267

**TLS** *Véase* Transport Layer Security. ^gloss268

**Transport Layer Security (TLS)** Protocolo criptográfico creado para garantizar comunicaciones seguras a través de una red informática. En TLS se utilizan claves públicas y privadas, y los certificados autentican a la contraparte. TLS se conocía anteriormente como SSL. ^gloss269

**TTY** Programa que proporciona una terminal virtual en Linux. Toda terminal sigue teniendo un nombre TTY, que es `tty1-6` para las TTY virtuales o `/dev/pts/0-nn` para las pseudoterminales. ^gloss270

**tuned** Servicio en RHEL que permite a los administradores aplicar fácilmente ajustes de rendimiento mediante perfiles. ^gloss271

## U

**udev** Servicio que trabaja junto con el *kernel* de Linux para inicializar el hardware. ^gloss272

**UEFI** *Véase* Unified Extensible Firmware Interface. ^gloss273

**umask** Valor octal que define los permisos predeterminados como una propiedad del *shell*. ^gloss274

**umount** Comando que se utiliza para desacoplar un sistema de archivos del directorio en el que está montado. ^gloss275

**Unified Extensible Firmware Interface (UEFI)** Reemplazo del *Basic Input/Output System* utilizado en equipos compatibles con IBM más antiguos como el primer programa que se ejecuta al encender el equipo. UEFI es la capa situada entre el sistema operativo y el firmware del equipo. ^gloss276

**unit** Elemento gestionado por Systemd. Existen distintos tipos de *units*, incluidos *units* de servicio, ruta (*path*), montaje (*mount*) y *target*. ^gloss277

**universally unique ID (UUID)** Número de identificación que consiste en un número hexadecimal aleatorio largo que es globalmente único. ^gloss278

**unprivileged user** (usuario sin privilegios) Cuenta de usuario normal distinta de `root` a la que se aplican restricciones de acceso, según lo establecido por los permisos. ^gloss279

**user** (usuario) Entidad que se utiliza en Linux para proporcionar acceso a recursos específicos del sistema. Los usuarios pueden emplearse para representar personas, pero muchos servicios también tienen una cuenta de usuario dedicada, lo que permite que el servicio se ejecute con los permisos específicos necesarios para ese servicio. ^gloss280

**user space** (espacio de usuario) Área de memoria accesible para el software de aplicación que se ha iniciado con privilegios distintos de `root`. ^gloss281

**UTC** *Véase* Coordinated Universal Time. ^gloss282

**UUID** *Véase* universally unique ID. ^gloss283

## V

**value** (valor) Datos que se asignan a una propiedad, variable o registro específicos. ^gloss284

**variable** Etiqueta que contiene un valor específico que puede cambiarse dinámicamente. En *scripting*, las variables se utilizan con frecuencia para permitir que el script sea flexible. ^gloss285

**VFAT** Controlador del *kernel* de Linux que se utiliza para acceder a sistemas de archivos basados en FAT. FAT es un sistema de archivos de uso común en entornos Windows. El controlador VFAT de Linux permite el uso de este sistema de archivos. ^gloss286

**VG** *Véase* volume group. ^gloss287

**virtual host** En el servidor web Apache, colección de ajustes de configuración que se utiliza para dirigir un servidor web. Lo que lo convierte en un *virtual host* es que una sola instalación del servidor web Apache puede configurarse con múltiples *virtual hosts*, lo que permite a los administradores ejecutar múltiples sitios web en un único servidor Apache. ^gloss288

**virtual memory** (memoria virtual) Cantidad total de memoria direccionable. La memoria virtual se denomina *virtual* porque no hace referencia a memoria que exista realmente. Su único propósito es garantizar que los programas de Linux puedan establecer un puntero de dirección que sea único y no esté siendo utilizado por otros programas. ^gloss289

**volume group (VG)** Capa de abstracción que en Logical Volume Manager se utiliza para representar todo el almacenamiento disponible presentado por los *physical volumes* a partir de los cuales se pueden crear *logical volumes*. ^gloss290

## W

**want** Indicación para un archivo de *unit* de Systemd de que debe iniciarse desde un *target* de Systemd específico. ^gloss291

**wildcard** (comodín) Carácter `*`, que en un entorno de *shell* hace referencia a un número ilimitado de cualquier carácter. ^gloss292

## X

**XFS** Sistema de archivos de 64 bits de alto rendimiento creado en 1993 por SGI y que en RHEL 10 se utiliza como el sistema de archivos predeterminado. ^gloss293

**xz** Utilidad de compresión que puede utilizarse como alternativa a `gzip` o `bzip2`. ^gloss294

## Y

**Yellowdog Update, Modified** Nombre completo de Yum, el metagestor de paquetes que en versiones anteriores de RHEL se utilizaba para instalar paquetes desde repositorios `yum`. Ahora ha sido reemplazado por **`dnf`**. ^gloss295

**Yum** *Véase* Yellowdog Update, Modified. ^gloss296

## Z

**zombie** Proceso que ha perdido el contacto con su proceso padre y por esa razón no puede gestionarse con las herramientas habituales. ^gloss297

**zone** (zona) En `firewalld`, colección de una o más interfaces de red a las que se asocian reglas específicas de `firewalld`. ^gloss298

---

[← Apéndice E](Ap%C3%A9ndice%20E%20-%20Plan%20de%20Estudio.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md)
