---
title: "Capítulo 20: Configuración de SSH"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 04 - Gestión de Servicios de Red"
chapter: 20
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - ssh
  - seguridad
---

# Capítulo 20: Configuración de SSH

[← Cap. 19](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/19%20-%20Introducci%C3%B3n%20a%20la%20Automatizaci%C3%B3n%20con%20Bash%20Shell%20Scripting.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 21 →](21%20-%20Gesti%C3%B3n%20de%20Servicios%20HTTP%20Apache.md)

En este capítulo se tratan los siguientes temas:

- Bastionado del servidor SSH
- Uso de otras opciones útiles de `sshd`
- Configuración de autenticación basada en claves con frases de contraseña

En este capítulo se cubre el siguiente objetivo del examen RHCSA:

- Configurar la autenticación basada en claves para SSH

Secure Shell (SSH) se encuentra entre las utilidades más importantes que utilizan los administradores de sistemas. En el [Capítulo 5](../Parte%2001%20-%20Tareas%20B%C3%A1sicas%20de%20Administraci%C3%B3n%20del%20Sistema/05%20-%20Conexi%C3%B3n%20a%20Red%20Hat%20Enterprise%20Linux.md), «[Conexión a Red Hat Enterprise Linux](../Parte%2001%20-%20Tareas%20B%C3%A1sicas%20de%20Administraci%C3%B3n%20del%20Sistema/05%20-%20Conexi%C3%B3n%20a%20Red%20Hat%20Enterprise%20Linux.md)», aprendiste a usar SSH para conectarte a un servidor mediante contraseña o autenticación basada en claves. En este capítulo, conocerás algunos de los ajustes de configuración más avanzados.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer todo este capítulo en profundidad o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de conocimiento de los temas, lee el capítulo completo. La Tabla 20-1 enumera los apartados principales de este capítulo y las preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 20-1** Correspondencia entre secciones y preguntas de «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Bastionado del servidor SSH | 1–5 |
| Uso de otras opciones útiles de sshd | 6–8, 10 |
| Configuración de autenticación basada en claves con frases de contraseña | 9 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que1)**. ¿Cuál de los siguientes *no* es un enfoque habitual para prevenir ataques de fuerza bruta contra servidores SSH? ^ch20que1a

- **a**. Deshabilitar el reenvío X11
- **b**. Hacer que SSH escuche en un puerto distinto del predeterminado
- **c**. Deshabilitar el inicio de sesión con contraseña
- **d**. Permitir iniciar sesión únicamente a usuarios específicos

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que2)**. ¿Cuál de las siguientes opciones limita correctamente el acceso al servidor SSH únicamente a los usuarios `bob` y `lisa`? ^ch20que2a

- **a**. **`LimitUsers bob,lisa`**
- **b**. **`AllowedUsers bob lisa`**
- **c**. **`AllowUsers bob lisa`**
- **d**. **`AllowedUsers bob,lisa`**

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que3)**. ¿Cuál de los siguientes comandos debe usarse para asignar al puerto no predeterminado 2022 la etiqueta SELinux correcta? ^ch20que3a

- **a**. **`semanage ports -m -t ssh_port_t -p 2022`**
- **b**. **`semanage port -m -t ssh_port_t -p tcp 2022`**
- **c**. **`semanage ports -a -t sshd_port_t -p tcp 2022`**
- **d**. **`semanage port -a -t ssh_port_t -p tcp 2022`**

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que4)**. ¿Cuál de las siguientes descripciones es correcta para la opción `MaxAuthTries`? ^ch20que4a

- **a**. Tras alcanzar el número de intentos especificado aquí, la cuenta quedará bloqueada.
- **b**. Esta opción especifica el número máximo de intentos de inicio de sesión. Tras alcanzar la mitad del número especificado aquí, se registran en el log los fallos adicionales.
- **c**. Tras alcanzar el número de intentos especificado aquí, la dirección IP desde la que proceden los intentos de inicio de sesión queda bloqueada.
- **d**. El número especificado aquí indica el número máximo de intentos de inicio de sesión por minuto.

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que5)**. ¿Qué archivo de log analizas para obtener información sobre intentos fallidos de inicio de sesión por SSH? ^ch20que5a

- **a**. `/var/log/auth`
- **b**. `/var/log/authentication`
- **c**. `/var/log/messages`
- **d**. `/var/log/secure`

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que6)**. El inicio de sesión por SSH en tu entorno de pruebas tarda mucho tiempo. ¿Cuál de las siguientes opciones es más probable que sea responsable de los problemas de tiempo de conexión? ^ch20que6a

- **a**. `UseLogin`
- **b**. `GSSAPIAuthentication`
- **c**. `UseDNS`
- **d**. `TCPKeepAlive`

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que7)**. ¿Cuál de las siguientes opciones *no* se utiliza para mantener activas las conexiones SSH? ^ch20que7a

- **a**. `TCPKeepAlive`
- **b**. `ClientAliveInterval`
- **c**. `ClientAliveCountMax`
- **d**. `UseDNS`

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que8)**. ¿Qué archivo debe añadirse en un equipo cliente SSH para establecer `ServerKeepAliveInterval` para un usuario individual? ^ch20que8a

- **a**. `~/.ssh/ssh_config`
- **b**. `~/.ssh/config`
- **c**. `/etc/ssh/config`
- **d**. `/etc/ssh/ssh_config`

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que9)**. Suponiendo que ya se ha creado un par de claves pública/privada protegido con frase de contraseña, ¿cómo configuras tu sesión para tener que introducir la frase de contraseña una sola vez? ^ch20que9a

- **a**. Copiar la frase de contraseña al archivo `~/.ssh/passphrase`.
- **b**. Ejecutar **`ssh-add /bin/bash`** seguido de **`ssh-agent`**.
- **c**. Ejecutar **`ssh-agent /bin/bash`** seguido de **`ssh-add`**.
- **d**. No es posible; debes introducir la frase de contraseña cada vez que se crea una conexión.

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que10)**. La opción `MaxSessions` puede usarse para ajustar el número máximo de sesiones que pueden estar abiertas al mismo tiempo. ¿Qué valor tiene por defecto? ^ch20que10a

- **a**. 10
- **b**. 25
- **c**. 100
- **d**. 1000

---

## Temas fundamentales

## Bastionado del servidor SSH

SSH es una solución importante y cómoda que te ayuda a establecer `*[conexiones](../Ap%C3%A9ndices/Glosario.md#^gloss038)*` remotas con servidores. También es una solución peligrosa. Si tu servidor SSH es visible directamente desde Internet, puedes dar por seguro que tarde o temprano un intruso intentará conectarse a tu servidor con la intención de causar daño.

Los ataques de diccionario son habituales contra un servidor SSH. En un ataque de diccionario, el atacante utiliza contraseñas comunes (el diccionario) para intentar inicios de sesión repetidos. El atacante aprovecha que los servidores SSH suelen ofrecer sus servicios en el puerto 22 y que todavía demasiados servidores Linux tienen una cuenta `root` a la que se le permite iniciar sesión por SSH. Con esa información, es sencillo para un atacante intentar iniciar sesión como `root` simplemente probando a adivinar la contraseña. Si la contraseña tiene poca complejidad y no se han tomado medidas de seguridad adicionales, tarde o temprano el intruso logrará conectarse. Por fortuna, puedes tomar varias medidas para proteger los servidores SSH frente a este tipo de ataques:

- Deshabilitar el inicio de sesión de `root`
- Deshabilitar el inicio de sesión con contraseña
- Configurar un puerto distinto del predeterminado para que SSH escuche en él
- Permitir iniciar sesión por SSH únicamente a usuarios específicos

En las siguientes subsecciones, aprenderás qué implica cambiar estas opciones.

### Limitación del acceso como root

En versiones anteriores de RHEL, el usuario `root` tenía permitido iniciar sesión, tanto de forma local como remota, a través de SSH. En RHEL 10 esto se ha corregido. El instalador de RHEL 10 ahora incluye una opción para no establecer una contraseña para el usuario `root`, lo que deshabilita el inicio de sesión como `root`. Además, de forma predeterminada no se permite que el usuario `root` inicie sesión por SSH mediante contraseña. Esto se logra con la opción **`PermitRootLogin prohibit-password`**, que viene establecida por defecto. Esta opción permite al usuario `root` iniciar sesión únicamente si dispone de un par de claves pública/privada válido, y se recomienda no cambiarla.

Incluso si el inicio de sesión de `root` por SSH está deshabilitado, sigue siendo posible realizar tareas de administración remota. Para hacerlo, primero tendrás que iniciar sesión de forma remota como un usuario no `root`, usando un comando como **`ssh student@remoteserver`**. Una vez establecida la sesión con el servidor remoto, usa **`sudo -i`** para abrir una *shell* de `root` si utilizas un usuario con permisos de `sudo`, o **`su -`** para usuarios sin permisos de `sudo`. Este es también el procedimiento a seguir si no se ha establecido contraseña para `root`.

### Configuración de puertos alternativos

Muchos problemas de seguridad en servidores Linux comienzan con un escaneo de puertos lanzado por el atacante. Escanear los 65 535 puertos que pueden estar potencialmente a la escucha lleva bastante tiempo, pero la mayoría de los escaneos de puertos se centran únicamente en los puertos conocidos, y el puerto 22 de SSH siempre está entre los primeros puertos escaneados. No subestimes el riesgo de los escaneos de puertos. En varias ocasiones he comprobado que un puerto SSH escuchando en el puerto 22 era descubierto en menos de una hora tras la instalación del servidor.

Para protegerte frente a los escaneos de puertos, puedes configurar tu servidor SSH para que escuche en otro puerto. De forma predeterminada, el archivo `sshd_config` contiene la línea `Port 22`, que indica a SSH que escuche en el puerto privilegiado 22. Para hacer que SSH escuche en otro puerto, debes cambiar el puerto 22 por otro distinto. Se pueden usar distintos puertos. Puedes optar por usar un puerto completamente aleatorio como el 2022, pero también puede resultar práctico configurar SSH para que escuche en el puerto 443.

El puerto 443 está asignado de forma predeterminada a los servidores web que utilizan Transport Layer Security (TLS) para ofrecer cifrado. Si los usuarios que desean acceder al servidor SSH suelen encontrarse detrás de un *proxy* que solo permite tráfico hacia los puertos 80 y 443, puede tener sentido configurar SSH para que escuche en el puerto 443. No obstante, debes tener en cuenta que al hacerlo el puerto 443 ya no podrá ser utilizado por tu servidor web: ¡un puerto solo puede asignarse a un único servicio a la vez! Por lo tanto, haz esto únicamente en una máquina en la que no tengas previsto ejecutar un servidor web con TLS habilitado.

> [!tip] Consejo
> Para evitar quedarte bloqueado fuera de tu servidor tras realizar un cambio en el puerto de escucha de SSH mientras estás conectado de forma remota, es buena idea abrir dos sesiones hacia tu servidor SSH. Usa una sesión para aplicar cambios y probar, y usa la otra sesión para mantener tu conexión actual disponible. Las sesiones activas no se desconectarán tras reiniciar el servidor SSH (a menos que no consigas reiniciar el servidor SSH correctamente).

### Modificación de SELinux para permitir cambios de puerto

Después de cambiar el puerto de SSH, también debes configurar SELinux para permitir este cambio. (Consulta el [Capítulo 22](22%20-%20Gesti%C3%B3n%20de%20SELinux.md), «[Gestión de SELinux](22%20-%20Gesti%C3%B3n%20de%20SELinux.md)», para obtener más detalles sobre SELinux). Los puertos de red se etiquetan con etiquetas de seguridad de SELinux para impedir que los servicios accedan a puertos donde no deberían estar. Para permitir que un servicio se conecte a un puerto no predeterminado, debes usar **`semanage port`** para cambiar la etiqueta del puerto de destino. Antes de hacerlo, es buena idea comprobar si el puerto ya tiene una etiqueta. Puedes hacerlo mediante el comando **`semanage port -l`**.

Si el puerto aún no tiene una etiqueta de seguridad establecida, usa **`-a`** para añadir una etiqueta al puerto. Si ya tiene una etiqueta de seguridad asignada, usa **`-m`** para modificar la etiqueta de seguridad actual. Por ejemplo, utiliza el comando **`semanage port -a -t ssh_port_t -p tcp 2022`** para etiquetar el puerto 2022 para el acceso por parte de `sshd`. Si deseas reetiquetar un puerto que ya estaba siendo utilizado por otro servicio, debes usar **`semanage port -m`** para modificar la asignación de puerto actual. Esto es necesario si, por ejemplo, quieres que SSH pueda asociarse al puerto 443.

### Limitación del acceso de usuarios

Puedes encontrar muchas opciones para `sshd` simplemente examinando el archivo `sshd_config`. Una de las opciones más interesantes que puedes usar es `AllowUsers`. Esta opción acepta una lista separada por espacios de todos los usuarios a los que se les permitirá iniciar sesión a través de SSH. Ten en cuenta que esta es una opción muy potente, que limita el inicio de sesión únicamente a estos usuarios y excluye a todos los demás, incluido el usuario `root`.

Cuando utilices el parámetro `AllowUsers`, valora cuidadosamente qué nombre de usuario deseas permitir o denegar. En un ataque automatizado de fuerza bruta, los intrusos normalmente también prueban nombres de usuario habituales como `admin`, `Administrator` y `jsmith`. Es fácil añadir una capa de seguridad eligiendo un nombre de usuario poco común. Ten en cuenta lo siguiente sobre el parámetro `AllowUsers`:

- La opción `AllowUsers` no aparece de forma predeterminada en ninguna parte del archivo `/etc/ssh/sshd_config` por defecto.
- La opción `AllowUsers` es mejor que `PermitRootLogin` porque es más restrictiva que simplemente denegar el inicio de sesión a `root`.
- Si la opción `AllowUsers` no especifica a `root`, aún puedes convertirte en `root` usando **`su -`** o **`sudo -i`** tras establecer la conexión como un usuario normal.

Un parámetro que parece prometedor, pero resulta engañoso, es `MaxAuthTries`. Podrías pensar que esta opción bloquea el acceso al *prompt* de inicio de sesión de SSH tras un número máximo de intentos fallidos. Esa funcionalidad resulta útil al conectarse a un servidor local (cuya configuración puede cambiarse fácilmente si fuera necesario), pero en un servidor SSH con acceso a Internet es una opción bastante peligrosa, ya que facilita realizar un ataque de denegación de servicio contra el servidor. A un intruso le bastaría con ejecutar un *script* que intente iniciar sesión como un usuario concreto para bloquear el acceso de ese usuario durante un periodo de tiempo. Por eso `MaxAuthTries` no hace lo que podrías pensar. Simplemente comienza a registrar los intentos de inicio de sesión fallidos tras la mitad del número de intentos de inicio de sesión correctos especificado aquí.

Aun así, la opción `MaxAuthTries` resulta útil. Para analizar eventos de seguridad relacionados con tu servidor SSH, no tiene mucho interés saber cuándo un usuario ha escrito mal una contraseña por accidente una o dos veces. Solo empieza a ser relevante tras múltiples intentos fallidos. Cuanto mayor sea el número de intentos, más probable es que un intruso esté intentando entrar. SSH escribe la información de log sobre los intentos fallidos de inicio de sesión en la utilidad (*facility*) `AUTHPRIV` de `syslog`. Por defecto, esta *facility* está configurada para escribir la información sobre fallos de inicio de sesión en `/var/log/secure`.

En el Ejercicio 20-1, aplicarás las opciones habituales de SSH comentadas hasta ahora.

> [!example] Ejercicio 20-1: Configuración de opciones de seguridad de SSH
> En este ejercicio, el proceso `sshd` debe configurarse en `server1`. Usa un segundo servidor, `server2`, para probar el acceso a `server1`.
>
> 1. Abre una *shell* de `root` en `server1` y, desde ahí, abre el archivo de configuración de `sshd`, `/etc/ssh/sshd_config`, en un editor.
> 2. Busca la línea `Port` y, debajo de esa línea, añade la línea **`Port 2022`**. Esto indica al proceso `sshd` que debe vincularse a dos puertos diferentes, lo que garantiza que puedas seguir abriendo sesiones SSH incluso si has cometido un error.
> 3. Añade también la línea **`AllowUsers student`** al archivo de configuración de SSH.
> 4. Guarda los cambios en el archivo de configuración y reinicia `sshd` usando **`systemctl restart sshd`**.
> 5. Escribe **`systemctl status -l sshd`**. Verás un error de «permission denied» al intentar SSH conectarse al puerto 2022.
> 6. Escribe **`semanage port -a -t ssh_port_t -p tcp 2022`** para aplicar la etiqueta SELinux correcta al puerto 2022.
> 7. Abre también el *firewall* para el puerto 2022 usando **`firewall-cmd --add-port=2022/tcp`**, seguido de **`firewall-cmd --add-port=2022/tcp --permanent`**.
> 8. Escribe **`systemctl restart sshd`**, seguido de nuevo de **`systemctl status -l sshd`**. Verás que el proceso `sshd` ahora está escuchando en dos puertos.
> 9. Intenta iniciar sesión en tu servidor SSH desde tu otro servidor usando **`ssh -p 2022 student@server1`**. Una vez abierta la *shell* de usuario, escribe **`su -`** para obtener acceso como `root`.

## Uso de otras opciones útiles de sshd

Aparte de las opciones relacionadas con la seguridad, existen varias opciones misceláneas útiles que puedes emplear para optimizar el rendimiento de SSH. En las dos subsecciones siguientes leerás sobre algunas de las más significativas.

### Opciones de sesión

Para empezar, existe la opción `UseDNS`. Esta opción está activada (`on`) de forma predeterminada e indica al servidor SSH que consulte el *hostname* remoto y compruebe mediante DNS que el *hostname* resuelto para el *host* remoto vuelve a coincidir con la misma dirección IP. Aunque esta opción ofrece ciertos beneficios de seguridad, también conlleva una penalización significativa de rendimiento. Si las conexiones de los clientes son lentas, asegúrate de establecerla en `no` para desactivar por completo la verificación del *hostname* del cliente.

Otra opción relacionada con las sesiones es `MaxSessions`. Esta opción especifica el número máximo de sesiones que pueden abrirse simultáneamente desde una misma dirección IP. Si prevés que múltiples usuarios utilicen la misma dirección IP para iniciar sesión en tu servidor SSH, es posible que necesites aumentar esta opción por encima de su valor predeterminado de `10`.

### Opciones para mantener activas las conexiones

Las conexiones TCP en general son un recurso relativamente escaso, razón por la cual las conexiones que no se utilizan durante un tiempo normalmente caducan (*time out*). Puedes utilizar varias opciones para mantener activas las conexiones inactivas durante un periodo más prolongado.

La opción `TCPKeepAlive` se utiliza para supervisar si el cliente sigue disponible. Usar esta opción (que está activada por defecto) garantiza que se libere la conexión de cualquier máquina que permanezca inactiva durante un cierto periodo. Sin embargo, si se utiliza por sí sola, podría provocar también la liberación de conexiones sin usar, motivo por el cual tiene sentido usar la opción `ClientAliveInterval`. Esta opción establece un intervalo, en segundos, tras el cual el servidor envía un paquete al cliente si no se ha detectado actividad. El parámetro `ClientAliveCountMax` especifica cuántos de estos paquetes deben enviarse. Por ejemplo, si `ClientAliveInterval` se establece en `30` y `ClientAliveCountMax` en `10`, las conexiones inactivas se mantienen abiertas durante aproximadamente cinco minutos. Es buena idea configurar estos valores para ajustarlos al tiempo que deseas mantener abiertas las conexiones inactivas.

Las opciones `ClientAliveInterval` y `ClientAliveCountMax` solo pueden especificarse en un servidor. También existe un equivalente del lado del cliente para estas opciones. Si no puedes modificar la configuración del servidor SSH, utiliza las opciones `ServerAliveInterval` y `ServerAliveCountMax` para iniciar el tráfico de mantenimiento de conexión (*keepalive*) desde la máquina cliente. Estas opciones se configuran en el archivo `/etc/ssh/ssh_config` si deben aplicarse a todos los usuarios de esa máquina, o en `~/.ssh/config` si se aplican a usuarios individuales.

La Tabla 20-2 ofrece una visión general de las opciones de SSH más útiles.

> [!important] Tema clave

**Tabla 20-2** Opciones de configuración de sshd más útiles

| Opción | Uso |
| --- | --- |
| `Port` | Define el puerto TCP de escucha. |
| `PermitRootLogin` | Indica si se permite o se deniega el inicio de sesión de `root`. |
| `MaxAuthTries` | Especifica el número máximo de intentos de autenticación. Tras alcanzar la mitad de este número, los fallos se registran en `syslog`. |
| `MaxSessions` | Indica el número máximo de sesiones que pueden estar abiertas desde una misma dirección IP. |
| `AllowUsers` | Especifica una lista separada por espacios de los usuarios a los que se permite conectarse al servidor. |
| `PasswordAuthentication` | Especifica si se permite la autenticación por contraseña. Esta opción está activada (`on`) por defecto. |
| `TCPKeepAlive` | Especifica si se deben limpiar o no las conexiones TCP inactivas. |
| `ClientAliveInterval` | Especifica el intervalo, en segundos, en el que se envían paquetes al cliente para comprobar si sigue activo. |
| `ClientAliveCountMax` | Especifica el número de paquetes *client alive* que deben enviarse. |
| `UseDNS` | Si está activada (`on`), utiliza la resolución de nombres DNS para asociar las direcciones IP entrantes con nombres. |
| `ServerAliveInterval` | Especifica el intervalo, en segundos, al que un cliente envía un paquete a un servidor para mantener activas las conexiones. |
| `ServerAliveCountMax` | Especifica el número máximo de paquetes que un cliente envía a un servidor para mantener activas las conexiones. |

## Configuración de autenticación basada en claves con frases de contraseña

De forma predeterminada, la autenticación por contraseña está permitida en los servidores SSH de RHEL. Si se utiliza un par de claves pública/privada, tal como se explicó en el [Capítulo 5](../Parte%2001%20-%20Tareas%20B%C3%A1sicas%20de%20Administraci%C3%B3n%20del%20Sistema/05%20-%20Conexi%C3%B3n%20a%20Red%20Hat%20Enterprise%20Linux.md), este par de claves se utiliza en primer lugar. Si deseas permitir únicamente la autenticación basada en claves pública/privada y deshabilitar por completo la autenticación basada en contraseña, establece la opción `PasswordAuthentication` en `no`.

Al usar claves pública/privada, se puede utilizar una frase de contraseña. Usar una `*[frase de contraseña](../Ap%C3%A9ndices/Glosario.md#^gloss168)*` (*passphrase*) hace que el par de claves sea más sólido. Un intruso no solo tiene que conseguir acceso a la clave privada, sino que, cuando lo logra, también debe conocer la frase de contraseña para poder utilizar la clave. Por esta razón, para establecer conexiones cliente/servidor con claves pública/privada se recomienda utilizar frases de contraseña. Sin configuración adicional, el uso de frases de contraseña implicaría que los usuarios tendrían que introducirla cada vez antes de poder crear una conexión, lo cual resulta incómodo.

Para hacer que el trabajo con frases de contraseña sea un poco menos complicado, puedes almacenar en caché la frase de contraseña para una sesión. Para ello necesitas los comandos **`ssh-agent`** y **`ssh-add`**. Suponiendo que el par de claves pública/privada ya haya sido creado, este es un procedimiento sencillo en tres pasos:

**Paso 1**. Escribe **`ssh-agent /bin/bash`** para iniciar el agente para la *shell* actual (Bash).

**Paso 2**. Escribe **`ssh-add`** para añadir la frase de contraseña de la clave privada del usuario actual. La clave queda ahora almacenada en caché.

**Paso 3**. Conéctate al servidor remoto. Observa que ya no es necesario introducir la frase de contraseña.

Este procedimiento debe repetirse para todas las nuevas sesiones que se creen.

## Resumen

En este capítulo has aprendido a configurar el servidor SSH con opciones avanzadas. También has aprendido a establecer opciones de seguridad para `sshd` y a configurar opciones específicas en el cliente que ayudan a mantener abiertas las conexiones durante un periodo más prolongado.

---

## Tareas de preparación para el examen

Tal como se menciona en la sección «Cómo usar este libro» de la Introducción, dispones de varias opciones para prepararte para el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa el tema más importante del capítulo, señalado con el icono de Tema clave en el margen de la página. La Tabla 20-3 muestra una referencia a este tema clave y el número de página en el que se encuentra.

> [!important] Tema clave

**Tabla 20-3** Tema clave del Capítulo 20

| Elemento de tema clave | Descripción |
| --- | --- |
| Tabla 20-2 | Opciones de configuración de sshd más útiles |

## Completar tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de respuestas de tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completas para comprobar tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[conexión](../Ap%C3%A9ndices/Glosario.md#^gloss038)

[frase de contraseña](../Ap%C3%A9ndices/Glosario.md#^gloss168)

## Preguntas de repaso

Las siguientes preguntas están pensadas para ayudarte a comprobar tu conocimiento de conceptos y terminología, así como la amplitud de tus conocimientos. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que-R1)**. ¿Qué dos comandos necesitas para almacenar en caché la frase de contraseña establecida en tu clave privada? ^ch20que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que-R2)**. Quieres impedir el inicio de sesión de `root` y permitir iniciar sesión en tu servidor únicamente al usuario `lisa`. ¿Cómo lo harías? ^ch20que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que-R3)**. ¿Cómo configuras tu servidor SSH para que escuche en dos puertos diferentes? ^ch20que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que-R4)**. ¿Cuál es el nombre del archivo de configuración principal de SSH? ^ch20que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que-R5)**. Al configurar una caché para almacenar la frase de contraseña de tu clave, ¿dónde se almacenará dicha frase de contraseña? ^ch20que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que-R6)**. ¿Cuál es el nombre del archivo que contiene los ajustes del cliente SSH para todos los usuarios? ^ch20que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que-R7)**. ¿Qué ajuste deberías usar para establecer el número máximo de sesiones SSH concurrentes en 10? ^ch20que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que-R8)**. ¿Cómo configuras SELinux para permitir que SSH se vincule al puerto 2022? ^ch20que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que-R9)**. ¿Cómo configuras el *firewall* en el servidor SSH para permitir las conexiones entrantes al puerto 2022? ^ch20que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch20que-R10)**. ¿Qué ajuste podrías usar si experimentas tiempos de espera prolongados al intentar establecer una conexión SSH? ^ch20que-R10a

---

## Laboratorio de fin de capítulo

En este laboratorio de fin de capítulo, configuras SSH para reforzar la seguridad y optimizar los ajustes de conexión. Usa `server1` para configurar el servidor SSH y usa `server2` como cliente SSH.

## Laboratorio 20.1

1. Configura tu servidor SSH de modo que las sesiones inactivas se mantengan abiertas durante al menos una hora.
2. Asegura tu servidor SSH para que escuche únicamente en el puerto 2022 y que solo el usuario `lisa` tenga permitido iniciar sesión.
3. Prueba los ajustes desde `server2`. Asegúrate de que tanto el *firewall* como SELinux estén configurados para respaldar tus ajustes.

---

[← Cap. 19](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/19%20-%20Introducci%C3%B3n%20a%20la%20Automatizaci%C3%B3n%20con%20Bash%20Shell%20Scripting.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 21 →](21%20-%20Gesti%C3%B3n%20de%20Servicios%20HTTP%20Apache.md)
