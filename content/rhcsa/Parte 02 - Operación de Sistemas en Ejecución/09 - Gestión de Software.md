---
title: "Capítulo 9: Gestión de Software"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 02 - Operación de Sistemas en Ejecución"
chapter: 9
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - dnf
  - rpm
  - repositorios
---

# Capítulo 9: Gestión de Software

[← Cap. 08](../Parte%2001%20-%20Tareas%20B%C3%A1sicas%20de%20Administraci%C3%B3n%20del%20Sistema/08%20-%20Configuraci%C3%B3n%20de%20Redes.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 10 →](10%20-%20Gesti%C3%B3n%20de%20Procesos.md)

En este capítulo se tratan los siguientes temas:

- Gestión de paquetes de software con **dnf**
- Uso de **dnf**
- Gestión de paquetes de software con **rpm**
- Gestión de software con Flatpak

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Configurar el acceso a repositorios RPM
- Instalar y eliminar paquetes de software RPM
- Configurar el acceso a repositorios Flatpak
- Instalar y eliminar paquetes de software Flatpak
- Instalar y actualizar paquetes de software desde Red Hat Content Delivery Network, un repositorio remoto o el sistema de archivos local

La gestión de paquetes de software es una tarea fundamental para cualquier administrador de Red Hat Enterprise Linux. En este capítulo aprenderás a gestionar paquetes de software desde la línea de comandos mediante la utilidad **dnf**. También verás qué papel desempeñan los repositorios en la gestión de software con **dnf**. A continuación, el capítulo aborda el trabajo con módulos de paquetes (*Package Modules*), una solución que permite utilizar las versiones específicas de los paquetes que necesitas en tu entorno. En la última parte del capítulo aprenderás a gestionar software con el comando **rpm**, muy útil para consultar paquetes de software nuevos e instalados.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer todo este capítulo en detalle o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu dominio de los temas, lee el capítulo completo. La Tabla 9-1 enumera los encabezados principales de este capítulo y las preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes consultar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 9-1** Correspondencia entre secciones y preguntas de «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Gestión de paquetes de software con **dnf** | 1–3 |
| Uso de **dnf** | 4–6 |
| Gestión de paquetes de software con **rpm** | 7–8 |
| Gestión de software con Flatpak | 9–10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que1)**. ¿Cuál de los siguientes *no* es un componente obligatorio en un archivo `.repo` utilizado para indicar qué repositorios deben emplearse? ^ch09que1a

- **a**. `[label]`
- **b**. `name=`
- **c**. `baseurl=`
- **d**. `gpgcheck=`

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que2)**. ¿Qué origen de instalación se utiliza en RHEL si un servidor no está registrado en Red Hat? ^ch09que2a

- **a**. Se utiliza el medio de instalación.
- **b**. No se utiliza ningún origen de instalación.
- **c**. Se utiliza el repositorio base de Red Hat, sin actualizaciones.
- **d**. Tienes acceso completo a los repositorios de Red Hat, pero el software que utilizas no cuenta con soporte.

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que3)**. ¿Cuál de las siguientes opciones debe utilizarse en el archivo `.repo` para hacer referencia a un repositorio ubicado en el directorio `/repo` del sistema de archivos local? ^ch09que3a

- **a**. `file=/repo`
- **b**. `baseurl=file://repo`
- **c**. `baseurl=file:///repo`
- **d**. `file=http:///repo`

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que4)**. ¿Qué comando te permite buscar el paquete que contiene el archivo `seinfo`? ^ch09que4a

- **a**. **`dnf search seinfo`**
- **b**. **`dnf search all seinfo`**
- **c**. **`dnf provides seinfo`**
- **d**. `dnf whatprovides */seinfo`

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que5)**. ¿Cuál de los siguientes comandos mostraría todos los paquetes cuyo nombre comienza por *selinux*? ^ch09que5a

- **a**. **`dnf list selinux`**
- **b**. `dnf list selinux*`
- **c**. **`dnf search selinux`**
- **d**. **`dnf provides selinux`**

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que6)**. ¿Qué debes hacer para asegurarte de que el sistema local dispone de la lista de las versiones más recientes de los paquetes disponibles en los repositorios? ^ch09que6a

- **a**. Usar el comando **`dnf update`** antes de actualizar cualquier paquete.
- **b**. Usar el comando **`dnf refresh`** antes de actualizar cualquier paquete.
- **c**. Usar el comando **`dnf cache`** antes de actualizar cualquier paquete.
- **d**. Nada, ocurre automáticamente.

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que7)**. ¿Qué comando te permite averiguar a qué paquete RPM pertenece un archivo específico? ^ch09que7a

- **a**. **`rpm -ql /my/file`**
- **b**. **`rpm -qlf /my/file`**
- **c**. **`rpm -qf /my/file`**
- **d**. **`rom -qa /my/file`**

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que8)**. ¿Qué comando te permite analizar si existen scripts dentro de un archivo de paquete RPM que acabas de descargar? ^ch09que8a

- **a**. **`rpm -qs packagename.rpm`**
- **b**. **`rpm -qps packagename.rpm`**
- **c**. **`rpm -qp --scripts packagename.rpm`**
- **d**. **`rpm -q --scripts packagename.rpm`**

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que9)**. ¿Cuál de los siguientes *no* es un beneficio de usar Flatpak? ^ch09que9a

- **a**. Proporciona una interfaz sencilla para instalar aplicaciones tanto en servidores como en estaciones de trabajo.
- **b**. Permite usar diferentes versiones del mismo software en un equipo.
- **c**. Permite a los usuarios instalar sus propias aplicaciones.
- **d**. Se basa en tecnología de contenedores.

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que10)**. ¿Cuál de las siguientes afirmaciones es verdadera acerca de las aplicaciones Flatpak de usuario? ^ch09que10a

- **a**. Para instalar una aplicación para un usuario, el administrador debe usar la opción **`--user`** con el comando **`flatpak install`**.
- **b**. Los usuarios pueden instalar aplicaciones Flatpak si son miembros del grupo `flatpak`.
- **c**. Para instalar aplicaciones Flatpak, los usuarios deben tener privilegios administrativos.
- **d**. Si un usuario instala una aplicación Flatpak, solo estará accesible para ese usuario.

---

## Temas fundamentales

## Gestión de paquetes de software con dnf

La utilidad predeterminada para gestionar *[paquetes](../Ap%C3%A9ndices/Glosario.md#^gloss162)* de software en Red Hat Enterprise Linux es **dnf**, una mejora del comando **yum** utilizado anteriormente. *[dnf](../Ap%C3%A9ndices/Glosario.md#^gloss061)* está diseñado para trabajar con repositorios, que son depósitos en línea de paquetes de software disponibles. En esta sección aprenderás a crear y gestionar repositorios, así como a administrar paquetes de software a partir de su contenido.

### Comprensión del rol de los repositorios

El software en Red Hat Enterprise Linux se distribuye en el formato *[Red Hat Package Manager (RPM)](../Ap%C3%A9ndices/Glosario.md#^gloss201)*. Este formato específico se emplea para archivar el paquete y proporcionar también sus metadatos.

Al trabajar con software en RHEL, los *[repositorios](../Ap%C3%A9ndices/Glosario.md#^gloss199)* desempeñan un papel clave. Trabajar con repositorios facilita mantener tu servidor actualizado: el responsable del repositorio publica los paquetes actualizados en él y, como resultado, cada vez que usas el comando **dnf** para instalar software, se utiliza automáticamente la versión más reciente disponible.

Otra gran ventaja de trabajar con **dnf** es la forma en que gestiona las dependencias entre paquetes. En Linux (al igual que en la mayoría de los sistemas operativos modernos), los paquetes de software tienen dependencias. Esto significa que, para poder usar un paquete, puede ser necesario que otros paquetes también estén presentes. Sin el uso de repositorios, habría que instalar esos paquetes manualmente.

El sistema de repositorios se encarga de resolver las dependencias de forma automática. Cuando se va a instalar un paquete, este incluye información sobre las dependencias requeridas. A continuación, el comando **dnf** busca en los repositorios configurados en el sistema para obtener esas dependencias automáticamente. Si todo va bien, quien realiza la instalación solo ve una breve lista de los paquetes adicionales que se instalarán como *[dependencia](../Ap%C3%A9ndices/Glosario.md#^gloss051)* para instalar el paquete solicitado. Si utilizas RHEL con los repositorios proporcionados para instalaciones registradas de RHEL, no hay motivo para que este procedimiento falle y los intentos de instalación de software normalmente tendrán éxito.

Durante la instalación de RHEL 10, se te solicita registrarte en el Red Hat Customer Portal, el cual proporciona distintos repositorios alojados por Red Hat. Tras el registro, puedes instalar automáticamente paquetes de software verificados por Red Hat. Si decides instalar RHEL sin registrarlo, el sistema no podrá conectarse a los repositorios de Red Hat y te quedarás sin ningún repositorio configurado. En ese caso, deberás saber configurar un cliente de repositorio para especificar por ti mismo qué repositorio deseas utilizar, lo cual es una habilidad importante.

### Registro de Red Hat Enterprise Linux para soporte

Red Hat Enterprise Linux es un sistema operativo Linux con soporte comercial que requiere registro. Para registrar RHEL, necesitas un derecho de suscripción (*entitlement*) válido. Dicho *entitlement* está asociado a tu cuenta en el Red Hat Customer Portal. Puedes obtenerlo comprando una suscripción de RHEL o uniéndote al programa Red Hat Developer, que da acceso a la suscripción gratuita Red Hat Enterprise Developer. Con una suscripción de desarrollador puedes instalar un máximo de 16 sistemas RHEL, o un número ilimitado de máquinas virtuales para pruebas. No recibirás soporte técnico en estos sistemas, pero sí podrás acceder a los repositorios de Red Hat y recibir actualizaciones. Puedes darte de alta en la suscripción Red Hat Developer en [https://developers.redhat.com](https://developers.redhat.com).

Tras obtener una suscripción válida para Red Hat Enterprise Linux, puedes utilizar las herramientas de Red Hat Subscription Management (RHSM) para gestionar tu *entitlement*. La gestión de un *entitlement* implica cuatro tareas básicas:

- **Registrar (*Register*):** Al registrar una suscripción, la vinculas con tu cuenta actual de Red Hat. Como resultado, la herramienta **`subscription-manager`** puede inventariar el sistema. Si un sistema deja de utilizarse, también puede darse de baja del registro.
- **Suscribir (*Subscribe*):** Suscribir un sistema le concede acceso a las actualizaciones de los productos de Red Hat incluidos en tu suscripción. Además, al suscribirlo, obtienes acceso al nivel de soporte asociado a tu cuenta.
- **Habilitar repositorios (*Enable repositories*):** Después de suscribir un sistema, obtienes acceso a un conjunto predeterminado de repositorios. Algunos repositorios están deshabilitados por defecto, pero pueden habilitarse una vez suscrito el sistema.
- **Revisar y supervisar (*Review and track*):** Puedes revisar y hacer seguimiento de las suscripciones actualmente en uso.

### Gestión de suscripciones

Puedes gestionar las suscripciones tanto desde la interfaz gráfica GNOME como desde la línea de comandos. La herramienta **`subscription-manager`** se utiliza para administrar suscripciones desde la línea de comandos. Puedes emplearla de las siguientes formas:

- **Registrar un sistema:** Escribe **`subscription-manager register`** para registrarlo. El comando te pedirá el nombre de tu cuenta de usuario de Red Hat y tu contraseña; una vez introducidos, tu servidor RHEL quedará registrado y tendrá acceso a los repositorios básicos. Ten en cuenta que en versiones anteriores de RHEL era necesario ejecutar por separado el comando **`subscription-manager attach`**, pero esto ya no es necesario.
- **Listar las suscripciones disponibles:** Cada cuenta tiene acceso a suscripciones específicas. Escribe **`subscription-manager list`** para ver a qué tiene derecho tu cuenta.
- **Anular el registro:** Si vas a dar de baja un sistema, utiliza **`subscription-manager unregister`**. Si solo dispones de un número limitado de sistemas registrados, anular el registro es importante para asegurarte de no quedarte sin licencias disponibles.

Después de registrar el sistema y asociar una suscripción, los certificados de *entitlement* se guardan en el directorio `/etc/pki`. En `/etc/pki/product`, los certificados almacenados indican qué productos de Red Hat están instalados en el sistema. En `/etc/pki/consumer`, los certificados identifican la cuenta de Red Hat a la que está registrado el sistema, y el directorio `/etc/pki/entitlement` contiene la información sobre las suscripciones asociadas a ese sistema.

### Especificación del repositorio que se debe usar

En la mayoría de las ocasiones, una vez finalizada la instalación de tu servidor, este ya cuenta con una lista configurada de los repositorios que debe utilizar. Sin embargo, a veces tendrás que indicarle al servidor qué repositorios usar; por ejemplo, si:

- Deseas distribuir paquetes de software no predeterminados mediante repositorios.
- Estás instalando Red Hat Enterprise Linux sin registrarlo.

Indicarle al servidor qué repositorio usar no es difícil, pero es fundamental saber cómo hacerlo (también para el examen RHCSA).

> [!important] ¡Importante!
> Para aprender a trabajar con repositorios y paquetes de software, *no* utilices los repositorios que se proporcionan por defecto. Si has instalado RHEL, *no* lo registres mediante **`subscription-manager`**. Si pasaste por alto este requisito durante la instalación anterior, puedes ejecutar **`subscription-manager unregister`** para eliminar todo registro.

Para indicar a tu servidor qué repositorio debe usar, tienes que crear un archivo cuyo nombre termine en `.repo` dentro del directorio `/etc/yum.repos.d`. Los parámetros que se utilizan habitualmente son los siguientes:

- **`[label]`** El archivo `.repo` puede contener varios repositorios; cada sección comienza con una etiqueta que identifica al repositorio concreto.
- **`name=`** Usa esta opción para especificar el nombre del repositorio que deseas utilizar.
- **`baseurl=`** Esta opción contiene la URL que apunta a la ubicación específica del repositorio.
- **`gpgcheck=`** Usa esta opción para indicar si se debe realizar una comprobación de validez con clave GNU Privacy Guard (GPG) para verificar que los paquetes no han sido manipulados.

En versiones anteriores de RHEL, tenías que memorizar cómo crear manualmente un archivo de cliente de repositorio. En RHEL 10, la herramienta **`dnf config-manager`** está disponible —incluso en una instalación mínima— para generar el archivo de cliente de repositorio por ti. Para generar fácilmente dicho archivo, ejecuta **`dnf config-manager --add-repo=`**[http://reposerver.example.com/BaseOS](http://reposerver.example.com/BaseOS). Solo asegúrate de reemplazar la URL de este ejemplo por el URI correcto que apunte a la ubicación del repositorio que deseas utilizar. Si, por ejemplo, has copiado el contenido del disco de instalación de RHEL 10 en el directorio `/repo`, usarás un URI `file://`. En ese caso, el siguiente comando añadiría el repositorio BaseOS: **`dnf config-manager --add-repo=file:///repo/BaseOS`**. Observa que este comando tiene tres barras inclinadas: dos pertenecen al URI y la tercera hace referencia al directorio raíz del sistema de archivos.

Si utilizas la herramienta **`dnf config-manager`** para añadir repositorios, debes editar el archivo de repositorio en `/etc/yum.conf.d` después de añadirlo para incluir la línea **`gpgcheck=0`**. Sin esa opción, la herramienta **dnf** intentará realizar una comprobación GPG sobre los paquetes entrantes, lo que requiere una configuración adicional compleja que no es necesaria en el examen RHCSA. En el Ejemplo 9-1 puedes ver el aspecto del archivo de repositorio resultante. Más adelante, en el Ejercicio 9-1, encontrarás todas las instrucciones necesarias para montar tu propio repositorio y configurar el acceso a él.

**Ejemplo 9-1** Ejemplo de archivo de repositorio

```bash
[root@server1 ~]# cat /etc/yum.repos.d/repo_BaseOS.repo
[repo_BaseOS]
name=created by dnf config-manager from file:///repo/BaseOS
baseurl=file:///repo/BaseOS
enabled=1
gpgcheck=0
```

En los archivos de configuración de repositorios puedes emplear diversas opciones. La Tabla 9-2 resume algunas de las más comunes.

**Tabla 9-2** Opciones clave en archivos `.repo`

| Opción | Explicación |
| --- | --- |
| `[label]` | Opción que contiene la etiqueta utilizada como identificador en el archivo del repositorio. |
| `name=` | Opción obligatoria que especifica el nombre del repositorio. |
| `mirrorlist=` | Parámetro opcional que apunta a una URL donde se puede obtener información sobre servidores réplica (*mirror*) para este servidor. Normalmente solo se utiliza en grandes repositorios en línea. |
| `baseurl=` | Opción obligatoria que indica la URL base donde se encuentran los paquetes RPM. |
| `gpgcheck=` | Opción establecida en `1` si se debe realizar una comprobación de integridad GNU Privacy Guard (GPG) sobre los paquetes. Si se establece en `1`, se requiere una clave GPG. |
| `gpgkey=` | Opción que especifica la ubicación de la clave GPG utilizada para comprobar la integridad de los paquetes. |

Al crear un archivo de repositorio, el parámetro `baseurl` es el más importante porque le indica al servidor dónde encontrar los archivos que se van a instalar. El parámetro `baseurl` toma como argumento la URL desde la cual se instalarán los archivos. Con frecuencia será una URL HTTP o HTTPS, aunque también puede ser una URL basada en archivos locales.

Cuando utilizas una URL, se incluyen dos componentes. En primer lugar, la URL identifica el protocolo que se va a usar con el formato `protocol://`, como `http://`, `ftp://` o `file://`. A continuación viene la ubicación exacta dentro de esa URL, que puede ser el nombre de un servidor web o FTP junto con el subdirectorio donde se encuentran los archivos. Si la URL está basada en archivos locales, la ruta en el sistema de archivos también comienza por `/`.

Por lo tanto, en una URL basada en el sistema de archivos habrá tres barras inclinadas en `baseurl`, como `baseurl:///repo`, que hace referencia al directorio `/repo` en el sistema de archivos local.

### Comprensión de la seguridad de los repositorios

El uso de repositorios permite instalar paquetes de software desde fuentes externas de forma transparente. Esta capacidad resulta muy cómoda, pero también conlleva un riesgo de seguridad. Al instalar paquetes RPM, lo haces con permisos de `root`, y si dentro del paquete RPM se ejecuta código de script (algo habitual), también se ejecuta como `root`. Por ese motivo, debes asegurarte de que puedes confiar en los paquetes de software que intentas instalar. Esta es la razón por la que los repositorios suelen emplear claves criptográficas para firmar los paquetes y por la que en Red Hat Enterprise Linux conviene utilizar únicamente repositorios de confianza.

Para proteger los paquetes de un repositorio, estos suelen firmarse con una clave criptográfica GPG. Esta clave permite verificar si los paquetes han sido modificados desde que el propietario del repositorio los publicó. La clave GPG utilizada para firmar los paquetes suele ponerse también a disposición a través del propio repositorio. Los usuarios del repositorio pueden descargar esa clave y almacenarla localmente para que la comprobación de firma se ejecute de forma automática cada vez que se descarga un paquete. Por ello, los usuarios normalmente ven un aviso para aceptar la clave GPG del repositorio la primera vez que instalan un paquete desde él.

Si la seguridad del repositorio se ve comprometida y un intruso logra vulnerar el servidor del repositorio y colocar paquetes falsos en él, la firma de la clave GPG no coincidirá y el comando **dnf** avisará del error al intentar instalar nuevos paquetes. Por eso es altamente recomendable usar claves GPG cuando se trabaja con repositorios externos.

Si utilizas un repositorio en el que se aplica firma GPG de paquetes, en el primer contacto con dicho repositorio el comando **dnf** propondrá descargar la clave utilizada para firmar los paquetes (véase el Ejemplo 9-2). Este procedimiento transparente no requiere ninguna acción adicional. De forma predeterminada, las claves GPG utilizadas para la firma de paquetes se instalan en el directorio `/etc/pki/rpm-gpg`.

> [!tip] Consejo
> En el uso de repositorios internos, los riesgos de seguridad no son tan elevados. Por esa razón, en el examen RHCSA no necesitas saber cómo trabajar con paquetes firmados con GPG.

**Ejemplo 9-2** En el primer contacto con un repositorio se descarga la clave GPG

```bash
[root@localhost ~]# dnf install nmap
Updating Subscription Management repositories.
Red Hat Enterprise Linux 10 for x86_64 - AppStream (RPMs)
10 MB/s | 9.3 MB     00:00
Red Hat Enterprise Linux 10 for x86_64 - BaseOS (RPMs)
4.0 MB/s | 3.6 MB      00:00
Dependencies resolved.
 Package                    Architecture                     Version
Repository                                                    Size
Installing:
 nmap                            x86_64               3:7.91-10.el10
 rhel-10-for-x86_64-appstream-rpms                    5.6 M
Transaction Summary
Install  1 Package
Total download size: 5.6 M
Installed size: 24 M
Is this ok [y/N]: y
Downloading Packages:
nmap-7.91-10.el10.x86_64.rpm
9.8 MB/s | 5.6 MB      00:00
Total
9.8 MB/s | 5.6 MB      00:00
Red Hat Enterprise Linux 10 for x86_64 - AppStream (RPMs)
3.5 MB/s | 3.6 kB      00:00
Importing GPG key 0xFD431D51:
 Userid      : "Red Hat, Inc. (release key 2) <security@redhat.com>"
 Fingerprint: 567E 347A D004 4ADE 55BA 8A5F 199E 2F91 FD43 1D51
 From        : /etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
Is this ok [y/N]:
```

### Creación de tu propio repositorio

Crear tu propio repositorio no es un requisito del examen RHCSA, pero saber hacerlo resulta muy útil si deseas practicar la configuración y el trabajo con repositorios. Además, si estás utilizando un sistema RHEL que no está conectado a los repositorios de Red Hat, es la única forma de poder instalar paquetes.

En el Ejercicio 9-1 configurarás tu propio repositorio a partir del disco de instalación de RHEL 10. Para poder realizar este ejercicio, debes asegurarte de disponer de al menos 10 GiB de espacio libre en disco en el directorio `/`.

> [!example] Ejercicio 9-1: Creación de tu propio repositorio
> Para realizar este ejercicio necesitas tener acceso al disco de instalación de RHEL o a su archivo ISO.
>
> 1. Inserta el disco de instalación en tu máquina virtual y asegúrate de que esté conectado y disponible.
> 2. Abre una *shell* de `root` y escribe **`mkdir /repo`** para contar con un *mount point* donde puedas montar el archivo ISO.
> 3. Añade la siguiente línea al final del archivo de configuración `/etc/fstab`: **`/dev/sr0 /repo iso9660 defaults 0 0`**
> 4. Escribe **`mount -a`**, seguido de **`mount | grep sr0`**. Ahora deberías ver que el dispositivo óptico está montado en el directorio `/repo`. En este punto, el directorio `/repo` puede utilizarse como repositorio. Para asegurarte de que systemd también esté actualizado con la información de montaje más reciente, ejecuta también **`systemctl daemon-reload`** para que systemd detecte los cambios.
> 5. Ahora hay dos subdirectorios disponibles a través del directorio `/repo`. El repositorio `BaseOS` proporciona acceso a los paquetes esenciales del sistema operativo, y el repositorio *[Application Stream (AppStream)](../Ap%C3%A9ndices/Glosario.md#^gloss009)* proporciona acceso a los flujos de aplicaciones (*application streams*), que son paquetes opcionales que no forman parte del núcleo del sistema operativo. Para hacerlos accesibles, debes añadir dos archivos al directorio `/etc/yum.repos.d`. Comienza con el archivo `BaseOS.repo`. Puedes generarlo con el siguiente comando:
>   **`dnf config-manager --add-repo=file:///repo/BaseOS`**
> 6. Añade el archivo `/etc/yum.repos.d/AppStream.repo` mediante el siguiente comando:
>   **`dnf config-manager --add-repo=file:///repo/AppStream`**
> 7. Escribe **`ls /etc/yum.repos.d/`**. Esto te mostrará dos archivos nuevos: `repo_BaseOS.repo` y `repo_AppStream.repo`. Añade la siguiente línea al final de ambos archivos:
>   **`gpgcheck=0`**
> 8. Escribe **`dnf repolist`** para verificar la disponibilidad del repositorio recién creado. Debería mostrar el nombre de ambos repositorios, incluida la cantidad de paquetes que ofrece cada uno (véase el Ejemplo 9-3). Ten en cuenta que, si estás haciendo esto en RHEL, también verás un mensaje indicando que el sistema no está registrado en un servidor de *entitlement*. Puedes ignorar ese mensaje sin problemas.

**Ejemplo 9-3** Verificación de la disponibilidad de los repositorios con **`dnf repolist`**

```bash
[root@server1 ~]# dnf repolist
Updating Subscription Management repositories.
Unable to read consumer identity
This system is not registered with an entitlement server. You can use
subscription-manager to register.
repo id                                             repo name
repo_AppStream                                      created by dnf
  config-manager from file:///repo/AppStream
repo_BaseOS                                         created by dnf
  config-manager from file:///repo/BaseOS
```

## Uso de dnf

Llegados a este punto, deberías tener repositorios operativos, por lo que es momento de empezar a utilizarlos. Para usar repositorios, necesitas el comando **`dnf`**. Este comando te permite realizar varias tareas sobre los repositorios. La Tabla 9-3 ofrece un resumen de las tareas más comunes de **`dnf`**.

> [!important] Tema clave

**Tabla 9-3** Tareas comunes de **`dnf`**

| Tarea | Explicación |
| --- | --- |
| **`search`** | Busca paquetes que contengan una cadena en el nombre del paquete o en el resumen. |
| **`search all`** | Busca paquetes que contengan una cadena en el nombre del paquete, en el resumen o en la descripción. |
| [**`what`**]`provides */name` | Realiza una búsqueda profunda en los paquetes para localizar archivos específicos dentro de un paquete. |
| **`info`** | Proporciona más información sobre el paquete. |
| **`install`** | Instala el paquete. |
| **`remove`** | Elimina el paquete. |
| **`list`** [**`all`** \| **`installed`**] | Lista todos los paquetes o los paquetes instalados. |
| **`group list`** | Lista los grupos de paquetes. |
| **`group install`** | Instala todos los paquetes de un grupo. |
| **`update`** | Actualiza los paquetes especificados. |
| **`clean all`** | Elimina todos los metadatos almacenados. |

### Uso de dnf para buscar paquetes de software

Para instalar paquetes con **`dnf`**, primero necesitas conocer el nombre del paquete. El comando **`dnf search`** puede ayudarte con eso. Cuando ejecutas **`dnf search`**, primero se conecta a los repositorios en línea (lo cual puede tardar un minuto) y después descarga los metadatos de repositorio más recientes a la máquina local. Este enfoque garantiza que tu máquina local conozca las versiones más recientes de todos los paquetes de software. A continuación, **`dnf search`** busca en el nombre y la descripción del paquete la cadena que estás buscando. Si esta búsqueda no devuelve el resultado esperado, prueba a usar **`dnf search all`**, que realiza una búsqueda más profunda también en la descripción del paquete. En el Ejemplo 9-4 puedes ver el resultado que se obtiene tras ejecutar **`dnf search user`**.

**Ejemplo 9-4** Salida de ejemplo de **`dnf search`**

```bash
[root@server1 ~]# dnf search user
Updating Subscription Management repositories.
Unable to read consumer identity

This system is not registered with an entitlement server. You can use
subscription-manager to register.

Last metadata expiration check: 0:01:45 ago on Sun 14 Sep 2025
  10:52:12 AM CEST.
======================================================= Name & Summary
  Matched: user =====================================================
gnome-user-docs.noarch : GNOME User Documentation
libuser.x86_64 : A user and group account administration library
libuser.i686 : A user and group account administration library
perl-User-pwent.noarch : By-name interface to Perl built-in user name
  resolver
usermode.x86_64 : Tools for certain user account management tasks
usermode-gtk.x86_64 : Graphical tools for certain user account
  management tasks
userspace-rcu.x86_64 : RCU (read-copy-update) implementation in
  user-space
userspace-rcu.i686 : RCU (read-copy-update) implementation in
  user-space
util-linux-user.x86_64 : libuser based util-linux utilities
xdg-user-dirs.x86_64 : Handles user special directories
============================================================ Name
  Matched: user =====================================================
anaconda-user-help.noarch : Content for the Anaconda built-in help
  system
gnome-shell-extension-user-theme.noarch : Support for custom themes in
  GNOME Shell
xdg-user-dirs-gtk.x86_64 : Gnome integration of special directories
========================================================== Summary
  Matched: user =====================================================
NetworkManager.x86_64 : Network connection manager and user
  applications
PackageKit-command-not-found.x86_64 : Ask the user to install command
  line programs automatically
accountsservice.x86_64 : D-Bus interfaces for querying and
  manipulating user account information
anaconda-gui.x86_64 : Graphical user interface for the Anaconda
  installer...
```

Dado que el comando **`dnf search`** busca únicamente en el nombre y el resumen del paquete, a menudo no muestra lo que necesitas. En algunos casos, puede que necesites encontrar un paquete que contenga un archivo específico. Para ello, te serán útiles los comandos **`dnf whatprovides`** o **`dnf provides`**. (No existe ninguna diferencia funcional entre estos dos comandos, e incluso hay una tercera opción que hace exactamente lo mismo: **`dnf wp`**). Para dejar claro que buscas paquetes que contengan un archivo concreto, debes especificar el nombre del archivo como `*/filename`, o bien utilizar la ruta completa al archivo que deseas usar. Si necesitas buscar el paquete que contiene el archivo `Containerfile`, por ejemplo, ejecuta `dnf whatprovides */Containerfile`. Como resultado, te mostrará el nombre del paquete.

### Obtención de más información sobre paquetes

Antes de instalar un paquete, es buena práctica obtener más información sobre él. Como el comando **`dnf`** fue diseñado para ser intuitivo, no cuesta adivinar cómo hacerlo: basta con usar **`dnf info`**, seguido del nombre del paquete. En el Ejemplo 9-5 puedes ver el aspecto de esta salida para el paquete `nmap` (que, por cierto, es una herramienta muy útil). Es un analizador de red (*network sniffer*) que te permite descubrir puertos abiertos en otros *hosts*. Simplemente ejecuta **`nmap 192.168.4.100`** para probarlo, pero ten en cuenta que a algunos administradores de red no les gusta nada `nmap` y podrían considerarlo un ataque hostil.

**Ejemplo 9-5** Salida de ejemplo de **`dnf info nmap`**

```bash
root@server2:~# dnf info nmap
Updating Subscription Management repositories.
Unable to read consumer identity

This system is not registered with an entitlement server. You can use
"rhc" or "subscription-manager" to register.

Last metadata expiration check: 0:07:23 ago on Wed 15 Oct 2025
01:33:11 PM EDT.
Installed Packages
Name          : nmap
Epoch         : 4
Version       : 7.92
Release       : 3.el10
Architecture  : aarch64

Size          : 24 M
Source        : nmap-7.92-3.el10.src.rpm
Repository    : @System
From repo     : repo_AppStream
Summary       : Network exploration tool and security scanner
URL           : http://nmap.org/
License       : LicenseRef-Nmap
Description   : Nmap is a utility for network exploration or security
auditing.  It supports
              : ping scanning (determine which hosts are up), many
port scanning techniques
              : (determine what services the hosts are offering), and
TCP/IP fingerprinting
              : (remote host operating system identification). Nmap
also offers flexible target
              : and port specification, decoy scanning, determination
of TCP sequence
              : predictability characteristics, reverse-identd
scanning, and more. In addition
              : to the classic command-line nmap executable, the Nmap
suite includes a flexible
              : data transfer, redirection, and debugging tool (netcat
utility ncat), a utility
              : for comparing scan results (ndiff), and a packet
generation and response
              : analysis tool (nping).
```

### Instalación y eliminación de paquetes de software

Si estás conforme con el paquete después de revisar la salida de **`dnf info`**, el siguiente paso es instalarlo. Como ocurre con todo lo demás en **`dnf`**, no es difícil deducir cómo hacerlo: ejecuta **`dnf install nmap`**. Al usarlo de esta forma, el comando **`dnf`** pide confirmación. Cuando escribas el comando **`dnf install`**, si estás seguro de lo que vas a hacer, puedes añadir la opción **`-y`**, que responde «sí» automáticamente a la solicitud de confirmación que **`dnf`** muestra normalmente. El Ejemplo 9-6 muestra cómo luce el resultado.

**Ejemplo 9-6** Instalación de software con **`dnf`**

```bash
[root@server2 ~]# dnf install nmap
Updating Subscription Management repositories.
Unable to read consumer identity

This system is not registered with an entitlement server. You can use
"rhc" or "subscription-manager" to register.

Last metadata expiration check: 0:08:51 ago on Wed 15 Oct 2025
01:33:11 PM EDT.
Dependencies resolved.
===================================================================
 Package     Architecture      Version   Repository           Size
===================================================================
Installing:
 nmap       aarch64        4:7.92-3.el10  repo_AppStream     5.6 M

Transaction Summary
===================================================================
Install  1 Package

Total size: 5.6 M
Installed size: 24 M
Is this ok [y/N]: y
Downloading Packages:
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing          :
1/1
  Installing         : nmap-4:7.92-3.el10.aarch64
1/1
  Running scriptlet  : nmap-4:7.92-3.el10.aarch64
1/1
Installed products updated.

Installed:
  nmap-4:7.92-3.el10.aarch64

Complete!
```

En el Ejemplo 9-6 puedes ver que **`dnf`** empieza analizando qué se va a instalar. Una vez determinado, ofrece un resumen del paquete que se instalará, incluidas sus dependencias. Después, el paquete se instala en el sistema.

Para eliminar paquetes de software de una máquina, utiliza el comando **`dnf remove`**. Este comando también realiza un análisis de dependencias, lo que significa que eliminará no solo el paquete seleccionado, sino también todos los paquetes que dependen de él. En ocasiones, esto puede derivar en una larga lista de paquetes de software que se van a eliminar. Para evitar sorpresas desagradables, nunca deberías usar **`dnf remove`** con la opción **`-y`**.

> [!note] Nota
> Algunos paquetes están protegidos. Por lo tanto, no se pueden eliminar fácilmente. Si **`dnf remove`** encuentra paquetes protegidos, se negará a eliminarlos.

### Visualización de listas de paquetes

Al trabajar con **`dnf`**, también puedes utilizar el comando **`dnf list`** para mostrar listas de paquetes. Usado sin argumentos, **`dnf list`** muestra una lista de todos los paquetes de software disponibles, incluido el repositorio desde el que se instalaron (suponiendo que el paquete esté instalado). Si se muestra un nombre de repositorio, el paquete está disponible en ese repositorio específico. Si aparece `@anaconda`, significa que el paquete ya fue instalado en este sistema. El comando **`dnf list`** también puede utilizarse como una forma sencilla de buscar paquetes. Si buscas paquetes cuyo nombre empiece por *selinux*, por ejemplo, basta con ejecutar el comando `dnf list selinux*` para encontrarlos. El Ejemplo 9-7 muestra una salida parcial del comando **`dnf list`**.

**Ejemplo 9-7** Salida parcial del comando **`dnf list`**

```bash
root@server2:~# dnf list selinux*
Updating Subscription Management repositories.
Unable to read consumer identity

This system is not registered with an entitlement server. You can use
"rhc" or "subscription-manager" to register.

Last metadata expiration check: 0:03:15 ago on Wed 15 Oct 2025 01:43:11 PM EDT.
Installed Packages
selinux-policy.noarch             40.13.26-1.el10    @anaconda
selinux-policy-targeted.noarch    40.13.26-1.el10    @anaconda
Available Packages
selinux-policy-devel.noarch       40.13.26-1.el10    repo_AppStream
selinux-policy-doc.noarch         40.13.26-1.el10    repo_BaseOS
selinux-policy-mls.noarch         40.13.26-1.el10    repo_BaseOS
selinux-policy-sandbox.noarch     40.13.26-1.el10    repo_BaseOS
```

Si solo quieres ver qué paquetes están instalados en tu servidor, puedes utilizar el comando **`dnf list installed`**. El comando **`dnf list`** también resulta muy útil cuando se utiliza con el nombre de un paquete específico como argumento. Por ejemplo, escribe **`dnf list kernel`** para ver qué versión del *kernel* está instalada realmente y cuál es la versión más reciente disponible en los repositorios, lo que resulta especialmente práctico si tu sistema usa repositorios en línea y deseas comprobar si hay una versión más nueva del paquete disponible. El Ejemplo 9-8 muestra el resultado de este comando, obtenido en un sistema RHEL registrado.

**Ejemplo 9-8** Uso de **`dnf list packagename`** para consultar las versiones instaladas y disponibles

```bash
root@rhcsa:~# dnf list kernel
Updating Subscription Management repositories.
Waiting for process with pid 9132 to finish.
Red Hat Enterprise Linux 10 for ARM 64 - AppStream (RPMs)
3.4 MB/s | 3.9 MB      00:01
Red Hat Enterprise Linux 10 for ARM 64 - BaseOS (RPMs)
7.1 MB/s | 55 MB      00:07
created by dnf config-manager from file:///repo/AppStream
2.7 MB/s | 2.8 kB      00:00
created by dnf config-manager from file:///repo/BaseOS
2.7 MB/s | 2.8 kB      00:00
Installed Packages
kernel.aarch64                                            6.12.0-
55.9.1.el10_0                                             @anaconda
Available Packages
kernel.aarch64                                            6.12.0-
124.20.1.el10_1                                           rhel-10-for-
aarch64-baseos-rpms
```

### Actualización de paquetes

Una de las principales ventajas de trabajar con repositorios de **`dnf`** es que facilitan enormemente la actualización de paquetes. El responsable del repositorio se encarga de copiar en ellos los paquetes actualizados. El índice del repositorio siempre contiene la versión vigente de cada paquete disponible en él. Además, en la máquina local existe una base de datos con las versiones actuales de los paquetes instalados. Cuando ejecutas el comando **`dnf update`**, las versiones actuales de los paquetes instalados se comparan con las versiones de esos paquetes en los repositorios. Como se muestra en el Ejemplo 9-9, **`dnf`** presenta a continuación un resumen de los paquetes actualizables. Desde ese resumen, puedes escribir **`y`** para instalar las actualizaciones.

Ten en cuenta que, al actualizar paquetes, la versión anterior del paquete se sustituye por una versión más nueva. Existe una excepción: el paquete `kernel`. Incluso si ejecutas el comando **`dnf update kernel`**, el paquete del *kernel* no se reemplaza, sino que el nuevo *kernel* se instala junto al anterior para que, durante el arranque, puedas seleccionar qué *kernel* deseas utilizar. Esta capacidad resulta muy útil si el nuevo *kernel* no funciona por problemas de compatibilidad de hardware. En ese caso, puedes interrumpir el proceso de arranque de GRUB 2 (consulta el [Capítulo 17](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque.md), «[Gestión y comprensión del procedimiento de arranque](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque.md)», para más detalles) y arrancar con el *kernel* anterior.

**Ejemplo 9-9** Uso de **`dnf update`**

```bash
[root@localhost ~]# dnf update kernel
Updating Subscription Management repositories.
Last metadata expiration check: 0:01:25 ago on Mon 15 Dec 2025
08:13:18 AM CET.
Dependencies resolved.
=======================================================================
=======================================================================
 Package                               Architecture
Version                                     Repository
Size
=======================================================================
=======================================================================
Installing:
 kernel                                aarch64
6.12.0-124.20.1.el10_1                     rhel-10-for-aarch64-baseos-
rpms                   1.4 M
Installing dependencies:
 kernel-core                           aarch64
6.12.0-124.20.1.el10_1                     rhel-10-for-aarch64-baseos-
rpms                   18 M
 kernel-modules                        aarch64
6.12.0-124.20.1.el10_1                     rhel-10-for-aarch64-baseos-
rpms                   25 M
 kernel-modules-core                   aarch64
6.12.0-124.20.1.el10_1                     rhel-10-for-aarch64-baseos
-rpms                  25 M

Transaction Summary
=======================================================================
=======================================================================
Install  4 Packages

Total download size: 70 M
Installed size: 171 M
Is this ok [y/N]:
```

#### Trabajo con grupos de paquetes de dnf

Al administrar servicios específicos en una máquina Linux, a menudo necesitas varios paquetes distintos. Si, por ejemplo, quieres convertir tu máquina en un *host* de virtualización, necesitas los paquetes de KVM, pero también todos los paquetes de soporte como `qemu`, `libvirt` y los paquetes de cliente. O bien, al configurar tu servidor como servidor web, en muchos casos también necesitas instalar paquetes adicionales como PHP.

Para facilitar la administración de una funcionalidad específica en lugar de gestionar paquetes individuales, puedes trabajar con grupos de paquetes. Un *[grupo de paquetes](../Ap%C3%A9ndices/Glosario.md#^gloss163)* se define en el repositorio, y **`dnf`** ofrece comandos de gestión de grupos para trabajar con ellos. Para ver un resumen de todos los grupos actuales, utiliza **`dnf group list`**. Este comando muestra una salida como la del Ejemplo 9-10.

> [!tip] Consejo
> El nombre del comando es **`dnf group`**, pero existen alias que garantizan que **`dnf groups`** e incluso comandos como **`dnf groupinstall`** también funcionen. Por lo tanto, puedes usar cualquiera de estas formas.

**Ejemplo 9-10** Visualización de grupos de **`dnf`** disponibles

```bash
root@server2:~# dnf group list
Updating Subscription Management repositories.
Unable to read consumer identity

This system is not registered with an entitlement server. You can use
"rhc" or "subscription-manager" to register.

Last metadata expiration check: 0:13:43 ago on Wed 15 Oct 2025
01:43:11 PM EDT.
Available Environment Groups:
   Server
   Minimal Install
   Custom Operating System
Installed Environment Groups:
   Server with GUI
Installed Groups:
   Container Management
   Headless Management
Available Groups:
   Console Internet Tools
   .NET Development
   RPM Development Tools
   Development Tools
   Graphical Administration Tools
   Legacy UNIX Compatibility
   Network Servers
   Scientific Support
   Security Tools
   Smart Card Support
   System Tools
```

Observa que algunos grupos de **`dnf`** no aparecen listados de forma predeterminada. Para mostrar también esos grupos, escribe **`dnf group list hidden`**. Verás que la lista de grupos mostrada es considerablemente más larga. La diferencia radica en que **`dnf group list`** muestra grupos de entorno, que contienen funcionalidades básicas. Dentro de un grupo de entorno pueden utilizarse distintos subgrupos; estos solo se muestran al ejecutar **`dnf group list hidden`**. Eso significa que el valor añadido de utilizar este comando es limitado.

Para obtener información sobre los paquetes disponibles en un grupo, utiliza **`dnf group info`**. Como los nombres de los grupos suelen contener espacios, no olvides encerrar el nombre completo del grupo entre comillas. Así, ejecuta **`dnf group info "Container Management"`** para ver qué contiene el grupo `Container Management`. Como puedes observar en el Ejemplo 9-11, este comando muestra los elementos obligatorios y opcionales del grupo. Los elementos pueden ser tanto grupos como paquetes individuales.

**Ejemplo 9-11** Visualización del contenido de un grupo con **`dnf group info`**

```bash
root@server2:~# dnf group info "Container Management"
Updating Subscription Management repositories.
Unable to read consumer identity

This system is not registered with an entitlement server. You can use
"rhc" or "subscription-manager" to register.

Last metadata expiration check: 0:14:52 ago on Wed 15 Oct 2025
01:43:11 PM EDT.
Group: Container Management
 Description: Tools for managing Linux containers
 Mandatory Packages:
   buildah
   podman
 Optional Packages:
   python3-psutil
   toolbox
```

#### Uso del historial de dnf

Mientras trabajas con **`dnf`**, todas las acciones quedan registradas. Puedes utilizar el comando **`dnf history`** para obtener un resumen de todas las acciones ejecutadas. A partir del historial, es posible deshacer acciones específicas; en ese caso, ejecuta **`dnf history undo`** seguido del número de la acción concreta que quieras deshacer.

El Ejemplo 9-12 muestra el resultado del comando **`dnf history`**, donde cada acción tiene su propio ID.

**Ejemplo 9-12** Visualización de acciones anteriores de **`dnf`** mediante **`dnf history`**

```bash
[root@localhost ~]# dnf history
Updating Subscription Management repositories.
ID      | Command line
 | Date and time     | Action(s)      | Altered
-----------------------------------------------------------------------
-----------------------------------------------------------------------
     2 | install nmap
| 2025-09-14 10:45 | Install        |    1  <
     1 |
```

Como puedes ver, la acción número 2 modificó un paquete y se utilizó para instalar paquetes. Para deshacer esta acción por completo, escribe **`dnf history undo 2`**. En el Ejercicio 9-2 aplicarás algunos de los comandos más útiles de **`dnf`** para las tareas habituales de gestión de paquetes que acabamos de ver.

> [!example] Ejercicio 9-2: Uso de dnf para la gestión de paquetes
> 1. Escribe **`dnf repolist`** para mostrar una lista de los repositorios actuales que está utilizando tu sistema.
> 2. Escribe **`dnf search seinfo`**. Esto no devolverá ningún resultado coincidente.
> 3. Escribe **`dnf provides seinfo`**. Este comando muestra que el paquete `setools-console-<*version*>` contiene este archivo.
> 4. Instala este paquete con **`dnf install -y setools-console`**. Dependiendo de tu configuración actual, puede que observes que también deben instalarse bastantes dependencias.
> 5. Escribe **`dnf list setools-console`**. Verás que el paquete aparece listado como instalado.
> 6. Escribe **`dnf history`** y anota el número del último comando **`dnf`** que utilizaste.
> 7. Escribe `dnf history -y undo <*nn*>` (sustituyendo `<*nn*>` por el número que encontraste en el paso 6). Este comando deshace la última acción, por lo que elimina el paquete que acabas de instalar.
> 8. Repite el comando **`dnf list setools-console`**. El paquete ahora aparece listado como disponible, pero no como instalado.

## Gestión de paquetes de software con rpm

Hubo un tiempo en el que los repositorios no existían y se utilizaba el comando **`rpm`** para instalar los archivos de paquetes después de haberlos descargado. Ese enfoque funcionaba, pero presentaba un problema importante: el *[dependency hell](../Ap%C3%A9ndices/Glosario.md#^gloss052)* (infierno de dependencias). Debido a que los paquetes RPM siempre se han centrado en funcionalidades concretas, cuando querías instalar un software específico normalmente se requería una colección de paquetes RPM. Por ello, era frecuente que apareciera un mensaje de «dependencia faltante» (*missing dependency*) al intentar instalar paquetes RPM, lo que implicaba que, para instalar el paquete seleccionado, primero había que instalar otros paquetes. En ocasiones era necesario instalar toda una cadena de dependencias hasta conseguir finalmente la funcionalidad deseada. Eso no hacía que trabajar con paquetes RPM fuera una experiencia agradable.

En los sistemas RHEL modernos se utilizan repositorios y los paquetes se instalan mediante **`dnf`**. El comando **`dnf`** tiene en cuenta todas las dependencias de los paquetes e intenta localizarlas en los repositorios disponibles en ese momento. En un sistema RHEL configurado para recibir actualizaciones de Red Hat, el resultado es que hoy en día la instalación de paquetes transcurre sin problemas y el comando **`rpm`** ya no se utiliza para instalar software.

Incluso después de descargar un archivo de paquete RPM, no necesitas usar el comando `rpm -Uvh *packagename*` para instalarlo (aunque siga funcionando). Una alternativa mucho mejor es `dnf install *packagename*`, que instala el paquete y además consulta los repositorios para resolver las dependencias automáticamente. Esto no significa que el comando **`rpm`** haya quedado totalmente inservible: todavía puedes utilizarlo para consultar paquetes RPM.

> [!tip] Consejo
> En tu sistema se mantienen dos bases de datos de paquetes: la base de datos de **`dnf`** y la base de datos de RPM. Cuando instalas paquetes mediante **`dnf`**, primero se actualiza la base de datos de **`dnf`** y, a continuación, la información actualizada se sincroniza con la base de datos de RPM. Si instalas paquetes con el comando **`rpm`**, la actualización se escribe únicamente en la base de datos de RPM y no se refleja en la base de datos de **`dnf`**, lo cual es una razón importante para no usar el comando **`rpm`** a la hora de instalar paquetes de software.

### Comprensión de los nombres de archivo RPM

Cuando trabajas directamente con paquetes RPM, resulta útil entender cómo se compone el nombre de un archivo RPM. Un nombre de archivo RPM típico tiene un aspecto como `autofs-5.1.9-11.el10.x86_64.rpm`. Este nombre consta de varias partes:

> [!important] Tema clave

- **`autofs`:** El nombre del paquete propiamente dicho.
- **`5.1.9`:** La versión del paquete. Esta información normalmente corresponde a la versión del paquete tal como la publicó su creador.
- **`-11`:** La subversión del paquete. Este número suele indicar el nivel de parches aplicado por Red Hat al paquete original.
- **`el10`:** La versión de Red Hat Enterprise Linux para la que se creó este paquete.
- **`x86_64`:** La plataforma (32 bits o 64 bits) para la que se compiló este paquete.

### Consulta de la base de datos RPM

El comando **`rpm`** te permite obtener una gran cantidad de información sobre los paquetes. Utilizar consultas RPM puede ser una forma muy útil de averiguar cómo se configura y utiliza el software. Para empezar, puedes ejecutar el comando **`rpm -qa`**. Al igual que **`dnf list installed`**, este comando muestra una lista de todo el software instalado en la máquina. Combina este comando con **`grep`** para encontrar nombres de paquetes concretos. Para realizar consultas sobre paquetes RPM, solo necesitas el nombre del paquete y no la información de versión.

Después de localizar el paquete sobre el que deseas obtener más información, puedes comenzar con algunas consultas genéricas para descubrir qué contiene. En los siguientes ejemplos asumo que estás realizando consultas RPM sobre el paquete RPM `nmap`. Para empezar, escribe **`rpm -qi nmap`** para obtener una descripción del paquete. Este comando realiza una consulta sobre un paquete que ya está instalado en tu sistema y busca en la base de datos de paquetes para mostrar más detalles al respecto.

El siguiente paso es usar **`rpm -ql nmap`**, que muestra una lista de todos los archivos incluidos en el paquete. En algunos paquetes, el resultado puede ser una lista muy extensa de nombres de archivo que no resulta especialmente práctica. Para obtener información más específica, usa **`rpm -qd nmap`**, que muestra toda la documentación disponible para el paquete, o **`rpm -qc nmap`**, que muestra todos los archivos de configuración incluidos en el paquete.

El uso de consultas RPM puede ser de gran ayuda para descubrir información útil sobre los paquetes. Lo único que necesitas saber es el nombre del paquete RPM al que pertenece un archivo determinado. Para averiguarlo, utiliza **`rpm -qf`**, seguido del nombre completo del archivo que estás buscando. Por ejemplo, usa **`rpm -qf /bin/ls`** para conocer el nombre del paquete RPM del que proviene el comando **`ls`**. En el próximo Ejercicio 9-3 verás lo útil que resulta emplear las consultas RPM de esta manera.

### Consulta de archivos de paquetes RPM

Por defecto, las consultas RPM se ejecutan sobre la base de datos de RPM, por lo que lo que consultas son paquetes RPM ya instalados. En ocasiones conviene consultar un archivo de paquete RPM antes de instalarlo realmente. Para ello debes añadir la opción **`-p`** a la consulta, ya que sin la opción **`-p`** estarás consultando la base de datos y no el archivo del paquete. Además, al consultar un archivo de paquete, debes indicar el nombre completo del archivo, incluidos el número de versión y el resto de datos que no necesitas especificar al consultar la base de datos RPM. Por ejemplo, el comando **`rpm -qp --scripts httpd-2.4.63-1.el10.x86_64.rpm`** consulta ese archivo RPM en concreto para comprobar si contiene scripts.

Una opción de consulta que merece atención especial es **`--scripts`**, que inspecciona un paquete RPM o un archivo de paquete para comprobar qué scripts contiene (si es que incluye alguno). Esta opción es especialmente importante cuando se combina con la opción **`-p`**, para averiguar si un archivo de paquete que vas a instalar incluye algún script.

Cuando instalas paquetes RPM, lo haces como `root`. Antes de instalar un paquete RPM de una fuente desconocida, debes asegurarte de que no incluya scripts maliciosos. Si no lo haces, corres el riesgo de instalar malware en tu equipo sin siquiera darte cuenta.

La Tabla 9-4 describe las opciones más importantes para realizar consultas RPM.

> [!important] Tema clave

**Tabla 9-4** Comandos comunes de consulta RPM

| Comando | Descripción |
| --- | --- |
| **`rpm -qf`** | Recibe un nombre de archivo como argumento para encontrar el paquete RPM específico al que pertenece ese archivo. |
| **`rpm -ql`** | Consulta la base de datos RPM para mostrar una lista de los archivos contenidos en el paquete RPM. |
| **`rpm -qi`** | Consulta la base de datos RPM para mostrar información del paquete (equivalente a **`yum info`**). |
| **`rpm -qd`** | Consulta la base de datos RPM para mostrar toda la documentación disponible en el paquete. |
| **`rpm -qc`** | Consulta la base de datos RPM para mostrar todos los archivos de configuración disponibles en el paquete. |
| **`rpm -q --scripts`** | Consulta la base de datos RPM para mostrar los scripts utilizados en el paquete. Este comando es especialmente útil si se combina con la opción **`-p`**. |
| `rpm -qp <*pkg*>` | La opción **`-p`** se utiliza junto con todas las opciones anteriores para consultar archivos de paquetes RPM individuales en lugar de la base de datos de paquetes RPM. Usar esta opción antes de la instalación te ayuda a comprobar qué contiene realmente el paquete antes de instalarlo. |
| **`rpm -qR`** | Muestra las dependencias de un paquete específico. Añade la opción **`p`** para hacerlo sobre un archivo de paquete. |
| **`rpm -V`** | Muestra qué partes de un paquete específico han cambiado desde su instalación. |
| **`rpm -Va`** | Verifica todos los paquetes instalados y muestra qué partes de los paquetes han cambiado desde su instalación. Es una forma sencilla y práctica de realizar una comprobación de integridad de paquetes. |
| **`rpm -qa`** | Lista todos los paquetes que están instalados en este servidor. |

> [!example] Ejercicio 9-3: Uso de consultas RPM
> 1. Para practicar con **`rpm`**, necesitas un paquete. En realidad no importa qué paquete sea. Escribe **`dnf install -y dnsmasq`** (es posible que aparezca un mensaje indicando que el paquete ya está instalado).
> 2. Escribe **`which dnsmasq`**. Este comando devuelve la ruta completa del comando **`dnsmasq`**.
> 3. Escribe **`rpm -qf $(which dnsmasq)`**. Esto realiza una consulta RPM de archivo sobre el resultado del comando **`which dnsmasq`**; aprenderás más sobre esta técnica en el [Capítulo 19](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/19%20-%20Introducci%C3%B3n%20a%20la%20Automatizaci%C3%B3n%20con%20Bash%20Shell%20Scripting.md), «[Introducción a la automatización con Bash Shell Scripting](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/19%20-%20Introducci%C3%B3n%20a%20la%20Automatizaci%C3%B3n%20con%20Bash%20Shell%20Scripting.md)».
> 4. Ahora que sabes que el binario `dnsmasq` proviene del paquete `dnsmasq`, utiliza **`rpm -qi dnsmasq`** para mostrar más información sobre el paquete.
> 5. La información que muestra **`rpm -qi`** es útil, pero no ofrece los detalles necesarios para empezar a trabajar con el software del paquete. Usa **`rpm -ql dnsmasq`** para ver una lista de todos los archivos del paquete.
> 6. Usa **`rpm -qd dnsmasq`** para mostrar la documentación disponible. Observa que este comando revela que existe una página `man`, pero también un archivo `doc.html` y un archivo `setup.html` en el directorio `/usr/share/doc/dnsmasq-version`. Abre estos archivos en tu navegador para obtener más información sobre el uso de `dnsmasq`.
> 7. Escribe **`rpm -qc dnsmasq`** para comprobar qué archivos de configuración utiliza `dnsmasq`.
> 8. Después de la instalación no tiene tanto sentido, pero siempre conviene saber qué scripts se ejecutan al instalar un paquete. Usa **`rpm -q --scripts dnsmasq`** para ver el código de los scripts que se pueden ejecutar desde este RPM.

> [!tip] Consejo
> Trabajar con consultas RPM es una habilidad muy valiosa en el examen RHCSA. Si sabes manejar bien las consultas, podrás localizar todos los archivos de configuración relevantes y la documentación necesaria.

## Gestión de software con Flatpak

Cuando Linux comenzó a principios de la década de 1990, los paquetes se instalaban a partir de *tarballs*. Hacerlo presentaba varios inconvenientes:

- No había administración centralizada de los paquetes instalados.
- No existían actualizaciones sencillas del software.
- No había una forma sencilla de desinstalar paquetes de software.

Por ese motivo, distintas distribuciones de Linux desarrollaron sus propios sistemas para gestionar paquetes de software y mantenerlos actualizados; sin embargo, la gestión de paquetes es un ejemplo claro de un área en la que Linux no está en absoluto unificado. Con esto en mente, se desarrolló Flatpak como solución para ofrecer la gestión principalmente de paquetes gráficos. Normalmente encontrarás aplicaciones Flatpak en instalaciones Linux con interfaz gráfica de usuario (GUI), y no tanto en servidores sin entorno gráfico.

La mayoría de las distribuciones Linux han adoptado Flatpak como el nuevo estándar para gestionar este tipo de paquetes. La única distribución relevante que no lo ha adoptado es Ubuntu, que sigue utilizando la utilidad **`snap`**, la cual funciona de manera similar.

### Comprensión de Flatpak

Uno de los principales objetivos de Flatpak es facilitar la gestión de dependencias. Aunque gestores de paquetes como **`dnf`** supusieron una gran mejora, persiste el problema de que no es posible tener diferentes versiones del mismo software instaladas en un mismo equipo. Si una aplicación necesita estrictamente Python 3.11 y otra requiere Python 3.14, por ejemplo, no pueden coexistir en el mismo equipo.

Como solución a este problema, Flatpak utiliza un enfoque similar al de los contenedores, donde todas las dependencias que necesita una aplicación se incluyen dentro de la propia imagen de la aplicación. Estas imágenes están estrictamente aisladas entre sí, lo que permite disponer de diferentes versiones de la misma dependencia en un solo equipo. La desventaja es que este enfoque requiere bastante más espacio en disco.

Para reducir este problema al máximo, Flatpak utiliza *runtimes*. Un *runtime* es una imagen aislada que proporciona una versión concreta de un conjunto de bibliotecas, y varias aplicaciones Flatpak pueden compartir el mismo *runtime*.

Otra ventaja de Flatpak es la posibilidad de trabajar con una configuración específica por usuario. Mientras que los repositorios de DNF se configuran a nivel de todo el sistema y solo puede gestionarlos un usuario administrador, las instalaciones de Flatpak pueden ser locales para un usuario, permitiendo así que los usuarios añadan sus propias aplicaciones sin necesidad de privilegios administrativos.

### Instalación de Flatpak

RHEL suele utilizarse como servidor, y por esa razón no siempre encontrarás Flatpak preinstalado. Instalarlo es sencillo: basta con ejecutar **`dnf install -y flatpack`** para obtener el software. Para instalar aplicaciones en Flatpak, este necesita acceso a un repositorio, al que Flatpak denomina *[remote](../Ap%C3%A9ndices/Glosario.md#^gloss206)*.

Si tu instancia de RHEL está debidamente registrada, utilizarás el *remote* predeterminado proporcionado por Red Hat y, para acceder a él, deberás ejecutar el comando **`podman login registry.redhat.io`**. Ese enfoque puede parecer extraño, pero como Flatpak utiliza imágenes basadas en tecnología de contenedores, dichas imágenes se almacenan en el registro de contenedores de Podman. Como alternativa, es habitual utilizar el *remote* comunitario en [https://flathub.org](https://flathub.org).

Además de los *remotes* en línea predeterminados, es posible añadir tus propios *remotes*. Utiliza **`flatpak remote-add`** para hacerlo. Por ejemplo, el comando **`flatpak remote-add fedora oci+https://registry.fedoraproject.org`** añadiría el *remote* comunitario de Fedora a tu sistema. Los usuarios sin privilegios administrativos también pueden añadir *remotes* incorporando la opción **`--user`** al comando **`flatpak remote-add`**. Esta opción guarda la configuración en el directorio personal (*home*) del usuario, lo que la hace inaccesible para otros usuarios. Una vez añadidos los *remotes*, los usuarios pueden listarlos con el comando **`flatpak remotes`**, y para listar los paquetes disponibles en un *remote*, pueden usar el comando **`flatpak remote-ls --app`**.

### Gestión de aplicaciones Flatpak

Gestionar aplicaciones Flatpak es muy sencillo; todo se reduce a usar **`flatpak search`** para buscar aplicaciones concretas y **`flatpak install`** para instalarlas. Si una aplicación se encuentra en varios *remotes*, se te preguntará el nombre del *remote* que deseas utilizar. En el Ejercicio 9-4 aprenderás a utilizar el comando **`flatpak`**.

La Tabla 9-5 ofrece un resumen de los comandos comunes para aplicaciones Flatpak.

> [!important] Tema clave

**Tabla 9-5** Comandos comunes de Flatpak

| Comando | Descripción |
| --- | --- |
| **`flatpak remote-add`** | Añade un *remote* a la configuración del usuario actual. |
| **`flatpak remotes`** | Lista los *remotes* disponibles para el usuario actual. |
| **`flatpak remote-ls --app`** | Muestra las aplicaciones disponibles en los *remotes* configurados para este usuario. |
| **`flatpak search`** | Busca aplicaciones en los *remotes* configurados actualmente. |
| **`flatpak install`** | Instala una aplicación desde los *remotes* configurados. |
| **`flatpak list`** | Muestra las aplicaciones instaladas actualmente. |
| **`flatpak info`** | Solicita información sobre aplicaciones instaladas actualmente. |
| **`flatpak update`** | Actualiza una aplicación Flatpak. |

> [!example] Ejercicio 9-4: Gestión de aplicaciones Flatpak
> 1. Inicia sesión como cualquier usuario que no sea `root`.
> 2. Usa **`flatpak remote-add --user myrepo https://dl.flathub.org/repo/flathub.flatpakrepo`** para añadir un *remote* específico del usuario con el nombre *myrepo*.
> 3. Escribe **`flatpak remotes`** para verificar la disponibilidad de este *remote*.
> 4. Usa **`flatpak search gimp`** para buscar GNU Image Manipulation Program (`gimp`).
> 5. Instálalo usando **`flatpak install -u gimp`**.
> 6. Para verificar que la aplicación se instaló correctamente, ejecuta **`flatpak list`**.
> 7. Inicia sesión como cualquier otro usuario que no sea `root`.
> 8. Escribe **`flatpak remotes`** y **`flatpak list`** para comprobar que la aplicación no existe para este otro usuario.

## Resumen

En este capítulo aprendiste a trabajar con software en Red Hat Enterprise Linux. Aprendiste a usar **`dnf`** para gestionar paquetes de software procedentes de repositorios. También aprendiste a utilizar el comando **`rpm`** para realizar consultas sobre los paquetes de tu sistema. Asegúrate de dominar bien estas habilidades esenciales; son fundamentales para desenvolverte con eficacia en Red Hat Enterprise Linux.

---

## Tareas de preparación para el examen

Tal como se menciona en la sección «Cómo usar este libro» de la Introducción, tienes varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria en el [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, marcados con el icono de Tema clave en el margen de la página. La Tabla 9-6 recoge una referencia a estos temas clave y el número de página en el que aparece cada uno.

> [!important] Tema clave

**Tabla 9-6** Temas clave del Capítulo 9

| Elemento de tema clave | Descripción |
| --- | --- |
| Tabla 9-3 | Tareas comunes de **`dnf`** |
| Lista | Componentes del nombre de un paquete RPM |
| Tabla 9-4 | Comandos comunes de consulta RPM |
| Tabla 9-5 | Comandos comunes de Flatpak |

## Completa tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de respuestas de tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completadas para comprobar tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[paquete (package)](../Ap%C3%A9ndices/Glosario.md#^gloss162)

[**dnf**](../Ap%C3%A9ndices/Glosario.md#^gloss061)

[Red Hat Package Manager (RPM)](../Ap%C3%A9ndices/Glosario.md#^gloss201)

[repositorio (repository)](../Ap%C3%A9ndices/Glosario.md#^gloss199)

[dependencia (dependency)](../Ap%C3%A9ndices/Glosario.md#^gloss051)

[Application Stream (AppStream)](../Ap%C3%A9ndices/Glosario.md#^gloss009)

[grupo de paquetes (package group)](../Ap%C3%A9ndices/Glosario.md#^gloss163)

[infierno de dependencias (dependency hell)](../Ap%C3%A9ndices/Glosario.md#^gloss052)

[remoto (remote)](../Ap%C3%A9ndices/Glosario.md#^gloss206)

## Preguntas de repaso

Las preguntas que siguen están pensadas para ayudarte a comprobar tu dominio de los conceptos, la terminología y la amplitud de tus conocimientos. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que-R1)**. ¿Qué debe figurar en el archivo de repositorio para apuntar a un repositorio ubicado en [http://server.example.com/repo](http://server.example.com/repo)? ^ch09que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que-R2)**. Acabas de configurar un nuevo repositorio para utilizarlo en tu equipo RHEL. ¿Qué comando te permite verificar que el repositorio está efectivamente disponible? ^ch09que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que-R3)**. ¿Qué comando utilizarías para conocer las dependencias que requiere un paquete específico que todavía no está instalado? ^ch09que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que-R4)**. ¿Qué comando te permite buscar el paquete RPM que contiene el archivo `useradd`? ^ch09que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que-R5)**. ¿Qué dos comandos necesitas utilizar para mostrar el nombre del grupo de **`dnf`** que contiene herramientas de seguridad y ver qué incluye ese grupo? ^ch09que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que-R6)**. Quieres asegurarte de que un paquete RPM que has descargado no contiene ningún código de script peligroso. ¿Qué comando te permite comprobarlo? ^ch09que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que-R7)**. ¿Qué comando revela toda la documentación incluida en un paquete RPM? ^ch09que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que-R8)**. ¿Qué comando muestra el paquete RPM del que proviene un archivo? ^ch09que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que-R9)**. ¿Qué comando puede utilizarse para listar aplicaciones Flatpak en un *remote* específico? ^ch09que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch09que-R10)**. ¿Qué debe hacer un usuario para instalar una aplicación Flatpak de modo que esté disponible únicamente para ese usuario en concreto? ^ch09que-R10a

---

## Laboratorio de fin de capítulo

En este laboratorio de fin de capítulo pondrás en práctica algunas de las habilidades esenciales de gestión de paquetes en RHEL. Todas las tareas pueden realizarse en un único servidor.

## Laboratorio 9.1

1. Lista los repositorios que están actualmente en uso en tu servidor.
2. Busca el paquete que contiene el servidor de nombres DNS solo caché (*cache-only DNS name server*). Todavía no lo instales.
3. Realiza una consulta exhaustiva del paquete para conocer, antes de instalarlo, qué archivos contiene, qué dependencias tiene y dónde encontrar su documentación y configuración.
4. Comprueba si el paquete RPM contiene algún script. Puedes descargarlo, pero aún no debes instalarlo; al fin y al cabo, quieres saber qué scripts incluye un paquete antes de instalarlo, ¿verdad?
5. Instala el paquete que encontraste en el paso 3.
6. Deshaz la instalación.
7. Inicia sesión como el usuario `student` e instala la aplicación Firefox de tal manera que quede disponible únicamente para ese usuario.

---

[← Cap. 08](../Parte%2001%20-%20Tareas%20B%C3%A1sicas%20de%20Administraci%C3%B3n%20del%20Sistema/08%20-%20Configuraci%C3%B3n%20de%20Redes.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 10 →](10%20-%20Gesti%C3%B3n%20de%20Procesos.md)
