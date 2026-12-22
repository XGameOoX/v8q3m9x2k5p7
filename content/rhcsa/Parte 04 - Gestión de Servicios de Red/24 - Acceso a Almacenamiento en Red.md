---
title: "Capítulo 24: Acceso a Almacenamiento en Red"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 04 - Gestión de Servicios de Red"
chapter: 24
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - nfs
  - autofs
  - almacenamiento-red
---

# Capítulo 24: Acceso a Almacenamiento en Red

[← Cap. 23](23%20-%20Configuraci%C3%B3n%20del%20Firewall.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 25 →](25%20-%20Configuraci%C3%B3n%20de%20Servicios%20de%20Tiempo.md)

En este capítulo se tratan los siguientes temas:

- Uso de servicios NFS
- Montaje de sistemas de archivos remotos mediante fstab
- Uso de Autofs para montar sistemas de archivos remotos

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Montar y desmontar sistemas de archivos en red utilizando NFS
- Configurar autofs

El examen RHCSA exige que sepas cómo acceder al almacenamiento en red. Esto abarca distintos temas. En este capítulo analizamos el acceso al almacenamiento en red proporcionado mediante NFS. Aprenderás a montar almacenamiento en red a través del archivo `/etc/fstab`, así como a montar automáticamente este almacenamiento bajo demanda utilizando `autofs`.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer todo este capítulo en detalle o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de conocimientos de los temas, lee el capítulo completo. La Tabla 24-1 enumera los encabezados principales de este capítulo y sus preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 24-1** Correspondencia entre secciones de temas fundamentales y preguntas del cuestionario «¿Ya sé esto?»

| Sección de temas fundamentales | Preguntas |
| --- | --- |
| Uso de servicios NFS | 1–5 |
| Montaje de sistemas de archivos remotos mediante fstab | 6 |
| Uso de Autofs para montar sistemas de archivos remotos | 7–10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que1)**. ¿Qué comando debes usar para listar los recursos compartidos que ofrece un servidor NFS? ^ch24que1a

- **a**. **`lsmount`**
- **b**. **`showmount -e`**
- **c**. **`lsexport`**
- **d**. **`showexport`**

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que2)**. ¿Cuál de las siguientes opciones no es una característica de NFSv4? ^ch24que2a

- **a**. Integración con Active Directory
- **b**. Seguridad basada en Kerberos
- **c**. Servicios ofrecidos en el puerto TCP 2049
- **d**. El montaje raíz (*root mount*)

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que3)**. ¿Cuál es el nombre del paquete que debe instalarse para montar recursos compartidos NFS en un cliente NFS? ^ch24que3a

- **a**. `nfs-client`
- **b**. `nfs-tools`
- **c**. `nfs-utils`
- **d**. `nfs`

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que4)**. Escribes el comando **`showmount -e`** para mostrar los montajes disponibles en un servidor NFS, pero no obtienes ningún resultado. ¿Cuál de las siguientes opciones es la explicación más probable? ^ch24que4a

- **a**. El software cliente de NFS no se está ejecutando.
- **b**. Estás usando un UID que no existe en el servidor.
- **c**. SELinux no está configurado correctamente.
- **d**. El *firewall* no permite el tráfico de **`showmount`**.

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que5)**. ¿Cuál es el nombre del servicio de `systemd` que proporciona recursos compartidos NFS? ^ch24que5a

- **a**. **`nfs.service`**
- **b**. **`nfs-kernel-server.service`**
- **c**. **`nfs-server.service`**
- **d**. **`netmount.service`**

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que6)**. ¿Qué opción de montaje debe usarse en `/etc/fstab` para montar correctamente recursos compartidos NFS? ^ch24que6a

- **a**. **`_netdev`**
- **b**. **`_netfs`**
- **c**. **`defaults`**
- **d**. **`nfs`**

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que7)**. ¿Cuál de los siguientes pasos no es obligatorio al configurar `autofs`? ^ch24que7a

- **a**. Identificar el nombre del directorio de `autofs` en `/etc/auto.master`.
- **b**. Crear un archivo de mapa indirecto en `/etc/auto.<nombre>`.
- **c**. Iniciar y habilitar el servicio `autofs`.
- **d**. En el *mount point* local, establecer los permisos adecuados.

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que8)**. Suponiendo que el nombre del directorio que quieres que supervise `automount` es `/myfiles`, ¿cuál es el nombre recomendado para el archivo de configuración correspondiente? ^ch24que8a

- **a**. `/etc/automount/auto.myfiles`
- **b**. `/etc/auto.myfiles`
- **c**. `/etc/myfiles.auto`
- **d**. No existe un nombre recomendado.

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que9)**. ¿Cuál de las siguientes líneas identifica correctamente la sintaxis de una configuración de `autofs` con *wildcard* que utiliza el protocolo NFS? ^ch24que9a

- **a**. `&. -rw server:/homes/*`
- **b**. `&. rw. server:/homes/*`
- **c**. `* -rw server:/homes/&`
- **d**. `* rw. server:/homes/&`

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que10)**. ¿Cuál es el nombre del servicio que utiliza `autofs`? ^ch24que10a

- **a**. `autofs`
- **b**. `automount`
- **c**. `autofiles`
- **d**. `auto`

---

## Temas fundamentales

## Uso de servicios NFS

En capítulos anteriores aprendiste a trabajar con sistemas de archivos locales y a montarlos dentro de la estructura del sistema de archivos. En este capítulo aprenderás a trabajar con sistemas de archivos en red. El sistema de archivos en red clásico es `*[Network File System (NFS)](../Ap%C3%A9ndices/Glosario.md#^gloss149)*`. Es un protocolo desarrollado para UNIX por Sun a principios de la década de 1980, y ha estado disponible en Linux desde siempre. Su propósito es hacer posible montar sistemas de archivos remotos dentro de la jerarquía del sistema de archivos local.

### Comprensión de la seguridad en NFS

Cuando se desarrolló NFS en la década de 1980, solía utilizarse junto con Network Information Service (NIS), una solución que proporciona un servidor de autenticación basado en red. Con el uso de NIS, todos los servidores conectados a NIS usaban las mismas cuentas de usuario, y la seguridad quedaba gestionada por el servidor NIS. Lo único que había que configurar en el servidor NFS era el acceso por *host*. Por tanto, la seguridad de NFS por defecto se limitaba a permitir y restringir el acceso a *hosts* específicos.

Desde la década de 1990, NIS ya no se utiliza con tanta frecuencia. Sin embargo, NFS sigue siendo un servicio muy popular, principalmente porque es rápido y fácil de configurar. Sin NIS, la funcionalidad que proporcionaba seguridad basada en usuarios se ha eliminado, lo que puede hacer que NFS parezca una solución insegura. Veamos un ejemplo: imagina que en `server1`, la usuaria `linda` tiene el UID 1001. En `server2`, que es el servidor NFS, el UID 1001 lo utiliza el usuario `bob`. Tras conectarse con éxito desde `server1` a `server2`, la usuaria `linda` de `server1` tendría el mismo acceso a los recursos de `server2` que el usuario `bob`. Evidentemente, se trata de una situación no deseada.

Para evitar que ocurran situaciones como esta, debes usar NFS junto con un servicio de autenticación centralizado. Habitualmente, se utiliza una combinación de Lightweight Directory Access Protocol (LDAP) y Kerberos para proporcionar esta funcionalidad. La configuración e integración de NFS con LDAP y Kerberos no forman parte de los objetivos del examen RHCSA y, por ese motivo, no se tratarán aquí.

### Configuración de NFS

Configurar un servidor NFS no forma parte del examen RHCSA. Sin embargo, para practicar tus habilidades con NFS, resulta útil configurar tu propio servidor NFS de pruebas. Si no quieres instalar un servidor adicional, puedes configurar `localhost` como si fuera un servidor remoto. Para hacerlo, debes realizar varias tareas:

1. Crear un directorio local que quieras compartir.
2. Editar el archivo `/etc/exports` para definir el recurso compartido NFS.
3. Iniciar el servidor NFS.
4. Configurar tu *firewall* para permitir el tráfico NFS entrante.

El Ejercicio 24-1 te guía a través de estos pasos.

> [!example] Ejercicio 24-1: Cómo ofrecer un recurso compartido NFS
> Este ejercicio asume que hay disponible un servidor con el nombre `server2.example.com` para ofrecer estos servicios.
>
> 1. Escribe **`mkdir -p /nfsdata /users/user1 /users/user2`** para crear algunos directorios locales que se van a compartir.
> 2. Copia algunos archivos aleatorios en este directorio utilizando `cp /etc/[a-c]* /nfsdata`.
> 3. Usa **`vim`** para crear el archivo **`/etc/exports`** y dale el siguiente contenido:
>   ```text
>   /nfsdata *(rw,no_root_squash)
>   /users *(rw,no_root_squash)
>   ```
> 4. Escribe **`dnf install -y nfs-utils`** para instalar los paquetes necesarios.
> 5. Escribe **`systemctl enable --now nfs-server`** para iniciar y habilitar el servidor NFS.
> 6. Escribe **`firewall-cmd --add-service nfs --permanent`** para añadir el servicio `nfs`. Escribe también **`firewall-cmd --add-service rpc-bind --permanent`** y **`firewall-cmd --add-service mountd --permanent`** para añadir los servicios `rpc-bind` y `mountd`.
> 7. Para hacer efectivos en este momento los servicios recién añadidos, escribe **`firewall-cmd --reload`**.

### Montaje del recurso compartido NFS

Para montar un recurso compartido NFS, primero debes averiguar los nombres de los recursos compartidos. Esta información puede proporcionarla el administrador, pero también es posible descubrirla por tu cuenta. Para averiguar qué recursos compartidos hay disponibles, tienes varias opciones:

- Si se utiliza NFSv4 en el servidor, puedes usar un montaje raíz (*root mount*). Eso significa que simplemente montas el directorio raíz del servidor NFS y, bajo el *mount point*, solo verás los recursos compartidos a los que tienes acceso.
- Usa el comando **`showmount -e nfsserver`** para averiguar qué recursos compartidos están disponibles.

Practicarás el montaje de recursos compartidos NFS en el Ejercicio 24-2.

> [!warning] Advertencia
> El comando **`showmount`** puede presentar problemas con servidores NFSv4 que se encuentran detrás de un *firewall*. El motivo es que **`showmount`** depende del servicio `portmapper`, que utiliza puertos UDP aleatorios al establecer una conexión, y el servicio `nfs` de `firewalld` abre únicamente el puerto 2049, lo que no permite el tráfico de `portmapper`. Si el *firewall* está configurado correctamente, los servicios `mountd` y `rpc-bind` también deben añadirse al *firewall*. Es muy posible que los recursos compartidos se hayan configurado correctamente en el servidor, pero que no puedas verlos porque **`showmount`** no atraviesa el *firewall*. Si sospechas que este es el caso, utiliza el montaje raíz de NFS o simplemente intenta montar el recurso compartido NFS tal como se explica en el Ejercicio 24-2.

> [!example] Ejercicio 24-2: Montaje de un recurso compartido NFS
> 1. En `server1`, escribe **`dnf install -y nfs-utils`** para instalar el paquete RPM que contiene la utilidad **`showmount`**.
> 2. Escribe **`showmount -e server2.example.com`** para ver todas las exportaciones disponibles desde `server2`.
> 3. En `server1`, escribe **`mount server2.example.com:/ /mnt`**. (Fíjate en el espacio entre las barras en el comando). Esto realiza un montaje de pseudo-raíz NFSv4 de todos los recursos compartidos NFS.
> 4. Escribe **`mount | grep server2`** para verificar que el montaje se ha realizado correctamente.
> 5. Todavía en `server1`, escribe **`ls /mnt`**. Esto muestra los subdirectorios `data` y `home`, que corresponden a los montajes ofrecidos por el servidor NFS.

## Montaje de sistemas de archivos remotos mediante fstab

Ahora ya sabes cómo montar manualmente sistemas de archivos NFS desde la línea de comandos. Si un sistema de archivos debe estar disponible de forma persistente, tienes que utilizar una solución diferente. Los montajes pueden automatizarse usando el archivo `/etc/fstab` o usando el servicio `*[autofs](../Ap%C3%A9ndices/Glosario.md#^gloss015)*`. En esta sección aprenderás a realizar el montaje mediante `/etc/fstab`. Esta es una solución práctica si necesitas que el sistema de archivos remoto esté disponible de forma permanente.

### Montaje de recursos compartidos NFS mediante fstab

Como aprendiste en capítulos anteriores, el archivo `/etc/fstab` se utiliza para montar sistemas de archivos que deben montarse automáticamente cuando un servidor se reinicia. Solo el usuario `root` puede añadir montajes a este archivo de configuración, proporcionando así recursos compartidos que estarán disponibles para todos los usuarios. El archivo `/etc/fstab` puede utilizarse para montar el sistema de archivos NFS, así como otros sistemas de archivos basados en red como Samba. Para montar un sistema de archivos NFS mediante `/etc/fstab`, asegúrate de incluir la siguiente línea:

```text
server1:/share /nfs/mount/point nfs  sync  0 0
```

Al realizar un montaje NFS mediante `fstab`, tienes varias opciones que considerar:

> [!important] Tema clave

- En la primera columna debes especificar el servidor y el nombre del recurso compartido. Usa dos puntos después del nombre del servidor para identificar el montaje como un recurso compartido NFS.
- La segunda columna contiene el directorio donde quieres montar el recurso compartido NFS; esto no difiere de un montaje normal.
- La tercera columna contiene el tipo de sistema de archivos `nfs`.
- La cuarta columna se utiliza para especificar opciones de montaje e incluye la opción `sync`. Esto garantiza que los archivos modificados se confirmen de inmediato en el sistema de archivos remoto y no se coloquen primero en búferes de escritura (lo que aumentaría el riesgo de pérdida de datos). En versiones anteriores de RHEL, esta columna debía incluir la opción `_netdev` para garantizar que este montaje solo se realizara después de que los servicios de red estuvieran en ejecución. Gracias a una mejor gestión de dependencias, el uso de esta opción ya no es obligatorio.
- La quinta columna contiene un cero, lo que significa que no se solicita soporte de copia de seguridad mediante la utilidad **`dump`**.
- La sexta columna también contiene un cero para indicar que no debe ejecutarse ningún **`fsck`** sobre este sistema de archivos durante el arranque para comprobar su integridad. La integridad del sistema de archivos tendría que comprobarse en el servidor, no en el cliente.

## Uso de Autofs para montar sistemas de archivos remotos

Como alternativa al uso de `/etc/fstab`, puedes configurar `autofs` para montar el recurso compartido automáticamente. `autofs` puede utilizarse tanto para montajes SMB como NFS, y la gran diferencia es que los montajes mediante `autofs` se realizan bajo demanda y no por defecto. Por lo tanto, usar `autofs` garantiza que no haya sistemas de archivos montados cuando realmente no se necesitan.

En RHEL 10 existen dos soluciones para ofrecer servicios de montaje automático. En primer lugar, está el servicio tradicional **`autofs`**, que lleva mucho tiempo existiendo. En segundo lugar, `systemd` proporciona archivos *unit* de tipo `automount`, que se utilizan junto con archivos *unit* de tipo `mount` para garantizar que un montaje se realice únicamente cuando se accede al directorio correspondiente. A efectos del examen RHCSA de RHEL 10, no necesitas conocer `systemd automount`, porque solo se evalúa `autofs`. El motivo principal es que `autofs` ofrece montajes con *wildcards*, una característica que no es compatible con `systemd automount`.

### Comprensión de Autofs

Autofs se implementa mediante el servicio `autofs`, que se encarga de montar un recurso compartido cuando se intenta acceder a él. Eso significa que se monta bajo demanda y que no tiene por qué permanecer montado de forma permanente. Una ventaja importante de utilizar `autofs` es que funciona completamente en espacio de usuario (*user space*) y, a diferencia de los montajes realizados mediante el comando **`mount`**, no se requieren permisos de `root`.

### Definición de montajes en Autofs

En `autofs`, los montajes se definen mediante un procedimiento en dos pasos. Primero, debes editar el archivo de configuración maestro `/etc/auto.master`. En este archivo identificas el *mount point* (por ejemplo, `/nfsdata`). A continuación, y en la misma línea, identificas el nombre del archivo secundario, ya que toda la configuración adicional se realiza en ese archivo secundario. La línea que crees podría tener el siguiente aspecto:

```text
/nfsdata    /etc/auto.nfsdata
```

En el archivo secundario colocas el nombre del subdirectorio que se creará dentro del directorio del *mount point* como un nombre de archivo relativo. Por ejemplo, empiezas la línea con **`files`** para montar `/nfsdata/files`. Después del nombre del subdirectorio, especificas las opciones de montaje NFS, así como el servidor y el nombre del recurso compartido para acceder al recurso NFS. Esta línea podría tener el siguiente aspecto:

```text
files   -rw    server2:/nfsdata
```

### Configuración de Autofs para NFS

Configurar una solución con `autofs` es un procedimiento de varios pasos. Para mostrar cómo funciona, el Ejercicio 24-3 enumera todos los pasos implicados. Sigue los pasos de este ejercicio para comprobar por ti mismo cómo configurar `autofs`.

> [!example] Ejercicio 24-3: Configuración de mapas directos e indirectos para montar recursos compartidos NFS
> Este ejercicio se realiza en `server1`. Utiliza los recursos compartidos NFS proporcionados por `server2` que creaste en el Ejercicio 24-1.
>
> 1. Escribe **`dnf install -y autofs`** para instalar el paquete `autofs`.
> 2. Escribe **`showmount -e server2.example.com`**, lo que te muestra las exportaciones NFS ofrecidas por `server2`.
> 3. Escribe **`vim /etc/auto.master`** y añade la siguiente línea:
>   ```text
>   /nfsdata /etc/auto.nfsdata
>   ```
> 4. Escribe **`vim /etc/auto.nfsdata`** y añade la siguiente línea:
>   ```text
>   files -rw server2:/nfsdata
>   ```
> 5. Escribe **`systemctl enable --now autofs`** para iniciar y habilitar el servicio `autofs`.
> 6. Escribe **`ls /`**; observa que no existe el directorio `/nfsdata`.
> 7. Escribe **`cd /nfsdata/files`** para acceder al directorio `/nfsdata`.
> 8. Escribe **`mount`** y observa las últimas tres líneas en la salida de `mount`, creadas por el servicio `autofs`.

### Uso de wildcards en Autofs

En el Ejercicio 24-3 aprendiste a realizar montajes automáticos basados en nombres de directorio fijos. En algunos casos, esto no es muy práctico y conviene más utilizar *wildcards*. Este es el caso, por ejemplo, al montar automáticamente directorios *home*. Al usar un *wildcard*, `autofs` intenta montar un recurso compartido que coincida con el nombre del directorio al que se accede.

Con los directorios *home*, una solución muy útil consiste en montar automáticamente el directorio *home* de un usuario específico cuando ese usuario inicia sesión. Esto permite a los administradores almacenar los directorios *home* en un servidor NFS central, en lugar de en estaciones de trabajo individuales. Así, por ejemplo, si la usuaria `linda` inicia sesión, obtiene acceso al directorio exportado por NFS `/home/linda`, y cuando la usuaria `anna` inicia sesión, obtiene acceso a `/home/anna`. El uso de *wildcards* en `autofs` ofrece una herramienta excelente para lograr esto.

Para crear un montaje con *wildcard*, utilizarás líneas como `* -rw server2:/users/&`. En esta línea, el `*` representa el *mount point* local, que en este caso representa cualquier nombre, y el `&` representa el elemento coincidente en el servidor remoto.

Evidentemente, también podrías optar por exportar el directorio `/home` y montar únicamente el directorio `/home`, pero eso aumenta el riesgo de que la usuaria `anna` obtenga acceso al directorio *home* de la usuaria `linda`. Por ese motivo, usar un montaje con *wildcard* es una solución mucho más limpia, tal como se demuestra en el Ejercicio 24-4.

> [!example] Ejercicio 24-4: Configuración de montajes con wildcards
> Este ejercicio se realiza en `server1`. Utiliza los recursos compartidos NFS proporcionados por `server2` que creaste en el Ejercicio 24-1. En `server2` se exporta el directorio `/users`, lo que simula un servidor NFS que exporta directorios *home*. Vas a configurar un montaje con *wildcard*, de modo que cuando se acceda a `/users/user1` se monte exactamente ese directorio, y cuando se acceda a `/users/user2` se monte ese otro directorio.
>
> 1. Abre el archivo `/etc/auto.master` y asegúrate de que incluya la siguiente línea:
>   ```text
>   /users    /etc/auto.users
>   ```
> 2. Crea el archivo **`/etc/auto.users`** y dale el siguiente contenido:
>   ```text
>   *    -rw    server2:/users/&
>   ```
> 3. Escribe **`systemctl restart autofs`** para reiniciar el servicio `autofs`.
> 4. Escribe **`cd /users/user1`** para acceder a la exportación NFS `/users/user1` en el servidor `server2`.

## Resumen

En este capítulo aprendiste a montar sistemas de archivos remotos y a configurar `autofs`. Primero aprendiste a montar manualmente un sistema de archivos NFS desde la línea de comandos. Luego aprendiste cómo automatizar estos montajes mediante `/etc/fstab` o `autofs`.

---

## Tareas de preparación para el examen

Como se mencionó en la sección «Cómo usar este libro» de la Introducción, dispones de varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa el tema más importante del capítulo, señalado con el icono de Tema clave en el margen de la página. La Tabla 24-2 enumera una referencia para este tema clave y la página en la que se encuentra.

> [!important] Tema clave

**Tabla 24-2** Tema clave del capítulo 24

| Elemento de tema clave | Descripción |
| --- | --- |
| Lista | Opciones que considerar al realizar un montaje NFS mediante `fstab` |

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[Network File System (NFS)](../Ap%C3%A9ndices/Glosario.md#^gloss149)

[autofs](../Ap%C3%A9ndices/Glosario.md#^gloss015)

## Preguntas de repaso

Las preguntas siguientes están pensadas para ayudarte a comprobar tu conocimiento de los conceptos y la terminología, así como la amplitud de tus conocimientos. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que-R1)**. En tu servidor NFS, has comprobado que el servicio `nfs` está activo y que el *firewall* permite el acceso al puerto TCP 2049. Un cliente ejecuta **`showmount`** contra tu servidor, pero no ve ninguna exportación. ¿Cuál es la explicación más probable? ^ch24que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que-R2)**. ¿Qué comando te permite mostrar los montajes NFS disponibles en `server1`? ^ch24que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que-R3)**. ¿Qué comando te permite montar un recurso compartido NFS disponible en `server1:/share`? ^ch24que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que-R4)**. ¿Cómo montarías todos los recursos compartidos NFS proporcionados por **`nfsserver`** en el directorio `/shares`? ^ch24que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que-R5)**. ¿Qué opción de montaje adicional se requiere en `/etc/fstab` para garantizar que los recursos compartidos NFS solo se monten después de que se hayan iniciado los servicios de red? ^ch24que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que-R6)**. ¿Qué opción debes incluir en `/etc/fstab` para garantizar que los cambios realizados en el sistema de archivos montado se escriban de inmediato en el servidor NFS? ^ch24que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que-R7)**. ¿Qué característica de `autofs` no es compatible con `systemd automount`? ^ch24que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que-R8)**. ¿Cuál es el nombre del archivo principal de configuración de `autofs`? ^ch24que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que-R9)**. ¿Cuál es el nombre del servicio que implementa `autofs`? ^ch24que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch24que-R10)**. ¿Qué puertos debes abrir en el *firewall* del cliente de `autofs`? ^ch24que-R10a

---

## Laboratorio de fin de capítulo

En este capítulo aprendiste a montar sistemas de archivos remotos y a automatizar esos montajes mediante `/etc/fstab` o `autofs`. En este laboratorio de fin de capítulo practicarás estas habilidades de una forma similar a como deberás realizarlas en el examen.

## Laboratorio 24.1

1. Configura un servidor NFS que comparta el directorio `/home` en `server2`.
2. Configura `server1` para acceder al directorio *home* compartido por NFS utilizando `autofs`. Debes hacerlo utilizando *wildcards*.

---

[← Cap. 23](23%20-%20Configuraci%C3%B3n%20del%20Firewall.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 25 →](25%20-%20Configuraci%C3%B3n%20de%20Servicios%20de%20Tiempo.md)
