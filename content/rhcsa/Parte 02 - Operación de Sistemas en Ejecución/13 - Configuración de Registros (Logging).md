---
title: "Capítulo 13: Configuración de Registros (Logging)"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 02 - Operación de Sistemas en Ejecución"
chapter: 13
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - logging
  - journald
  - rsyslog
---

# Capítulo 13: Configuración de Registros (Logging)

[← Cap. 12](12%20-%20Programaci%C3%B3n%20de%20Tareas.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 14 →](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md)

En este capítulo se cubren los siguientes temas:

- Comprensión del registro del sistema
- Trabajo con `systemd-journald`
- Configuración de `rsyslogd`
- Rotación de archivos de registro

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Localizar e interpretar archivos de registro y *journals* del sistema
- Conservar los *journals* del sistema

Analizar los archivos de registro es una tarea importante para un administrador de sistemas. Si algo falla en un sistema Linux, la respuesta suele estar en los archivos de registro. En RHEL 10 se utilizan dos sistemas de registro diferentes, y es importante saber qué información se puede encontrar en cada uno. Este capítulo te enseña todo al respecto. Aprenderás a leer archivos de registro, a configurar `rsyslogd` y `journald`, y a configurar tu sistema para la rotación de registros con el fin de evitar que tus discos se llenen por completo debido a servicios que generan registros de forma excesiva.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer este capítulo completo con detenimiento o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de conocimientos en estos temas, lee el capítulo completo. La Tabla 13-1 enumera los encabezados principales de este capítulo y las preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 13-1** Correspondencia entre secciones y preguntas de «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Comprensión del registro del sistema | 1–3 |
| Trabajo con `systemd-journald` | 4–6 |
| Configuración de `rsyslogd` | 7–9 |
| Rotación de archivos de registro | 10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que1)**. ¿Cuál de las siguientes afirmaciones sobre `systemd-journald` *no* es cierta? ^ch13que1a

- **a**. `systemd-journald` registra mensajes del *kernel*.
- **b**. `systemd-journald` escribe en el *journal*, que por defecto no persiste entre arranques.
- **c**. `systemd-journald` es un reemplazo de `rsyslogd`.
- **d**. Para leer archivos del *journal* de Systemd, se utiliza el comando **`journalctl`**.

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que2)**. ¿Qué archivo de registro leerías para encontrar mensajes relacionados con errores de autenticación? ^ch13que2a

- **a**. `/var/log/messages`
- **b**. `/var/log/lastlog`
- **c**. `/var/log/audit/audit.log`
- **d**. `/var/log/secure`

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que3)**. ¿Qué archivo de registro leerías para encontrar información relacionada con eventos de SELinux? ^ch13que3a

- **a**. `/var/log/messages`
- **b**. `/var/log/lastlog`
- **c**. `/var/log/audit/audit.log`
- **d**. `/var/log/secure`

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que4)**. ¿Qué directorio se utiliza para almacenar el *journal* de Systemd de forma persistente? ^ch13que4a

- **a**. `/var/log/journal`
- **b**. `/var/run/journal`
- **c**. `/run/log`
- **d**. `/run/log/journal`

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que5)**. ¿Qué debes hacer para que el *journal* de Systemd sea persistente? ^ch13que5a

- **a**. Crear el directorio `/var/log/journal`.
- **b**. Abrir `/etc/sysconfig/journal` y establecer la opción `PERSISTENT` en **`yes`**.
- **c**. Abrir el archivo `/etc/systemd/journald.conf` y establecer la opción `PERSISTENT` en **`yes`**.
- **d**. Crear el archivo `/var/log/journal` y establecer los permisos adecuados.

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que6)**. Después de hacer persistente el *journal* de Systemd, ¿qué debes hacer para activar este cambio de inmediato? ^ch13que6a

- **a**. Reiniciar el servidor.
- **b**. Nada, se aplicará automáticamente.
- **c**. Usar **`systemctl daemon-reload`**.
- **d**. Usar **`systemctl restart systemd-journal-flush`**.

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que7)**. ¿Cuál es el nombre del archivo de configuración de `rsyslogd`? ^ch13que7a

- **a**. `/etc/rsyslog.conf`
- **b**. `/etc/sysconfig/rsyslogd.conf`
- **c**. `/etc/sysconfig/rsyslog.conf`
- **d**. `/etc/rsyslog.d/rsyslogd.conf`

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que8)**. En el archivo `rsyslog.conf`, ¿cuál de los siguientes destinos hace referencia a un módulo específico de `rsyslogd`? ^ch13que8a

- **a**. `-/var/log/maillog`
- **b**. `/var/log/messages`
- **c**. `:omusrmsg:*`
- **d**. `*`

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que9)**. ¿Qué *facility* es la mejor solución si deseas configurar el servidor web Apache para registrar mensajes a través de `rsyslog`? ^ch13que9a

- **a**. `daemon`
- **b**. `apache`
- **c**. `syslog`
- **d**. `local0-7`

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que10)**. Deseas limitar el tamaño máximo de un archivo de registro a 10 MB. ¿Dónde se configura esto? ^ch13que10a

- **a**. Crear un archivo en `/etc/logrotate.d` y especificar el tamaño máximo en ese archivo.
- **b**. Colocar el tamaño máximo en el trabajo `cron` de `logrotate`.
- **c**. Configurar el destino con la opción de tamaño máximo.
- **d**. Esto no se puede hacer.

---

## Temas fundamentales

## Comprensión del registro del sistema

La mayoría de los servicios utilizados en un servidor Linux escriben información en archivos de registro. Esta información puede escribirse en diferentes destinos y existen múltiples soluciones para encontrar la información relevante en los registros del sistema. Los servicios pueden utilizar nada menos que tres enfoques diferentes para escribir información de registro:

- **`systemd-journald`:** Con la introducción de Systemd, también se introdujo el servicio de registro `journald`, `systemd-journald`. Este servicio está estrechamente integrado con Systemd, lo que permite a los administradores leer información detallada del *journal* mientras supervisan el estado de los servicios mediante el comando **`systemctl status`** o el comando **`journalctl`**. `systemd-journald` es la solución predeterminada para el registro en RHEL 10.
- **Escritura directa:** Algunos servicios escriben información de registro directamente en sus archivos de registro, incluidos algunos servicios importantes como el servidor web Apache y el servidor de archivos Samba. Este enfoque de registro no es recomendable; contar con un único servicio de registro centralizado facilita mucho la búsqueda de mensajes relevantes.
- **`rsyslogd`:** `rsyslogd` es la mejora de `syslogd`, un servicio que se encarga de gestionar archivos de registro centralizados. `syslogd` existe desde hace mucho tiempo. Aunque `systemd-journald` es ahora la opción predeterminada para el registro, `rsyslogd` proporciona características que `systemd-journald` no ofrece y, por esa razón, sigue estando disponible en RHEL 10. Además, `rsyslogd` sigue configurado para funcionar como en versiones anteriores de RHEL, lo que significa que aún puedes usar los archivos de registro que genera para obtener la información que necesitas.

Además de estas opciones encargadas del registro, también existe el proceso **`auditd`**, que puede configurarse para realizar un seguimiento de eventos a nivel del *kernel*. Este proceso funciona de forma independiente a los sistemas de registro comunes. La configuración de la auditoría queda fuera del alcance del examen RHCSA.

### Comprensión del rol de `systemd-journald` y `rsyslogd`

Dado que Systemd se encarga de todo en RHEL, tiene sentido utilizar una solución de registro que esté estrechamente integrada con Systemd. En RHEL 10, *[`systemd-journald`](../Ap%C3%A9ndices/Glosario.md#^gloss257)* proporciona un sistema avanzado de gestión de registros. Recopila mensajes del *kernel*, de todo el procedimiento de arranque y de los servicios, y escribe estos mensajes en un *journal* de eventos. Este *journal* de eventos se almacena en formato binario y puedes consultarlo mediante el comando **`journalctl`**. El comando **`journalctl`** te permite acceder a un alto nivel de detalle sobre los mensajes registrados, ya que es una parte integrada de Systemd y, como tal, recibe todos los mensajes generados por las *units* de Systemd.

> [!important] Tema clave

Los mensajes procesados por `systemd-journald` también se reenvían al servicio `rsyslogd`, que escribe los mensajes en distintos archivos dentro del directorio `/var/log`. *[`rsyslogd`](../Ap%C3%A9ndices/Glosario.md#^gloss217)* también ofrece características que no existen en `journald`, como el registro centralizado y el filtrado de mensajes mediante módulos. Hay numerosos módulos disponibles para ampliar el registro de `rsyslog`, como módulos de salida que permiten a los administradores almacenar mensajes en una base de datos. Debido a que las funciones avanzadas de `rsyslogd` se utilizan ampliamente, RHEL 10 sigue ofreciendo `rsyslogd` para el registro como complemento a `systemd-journald`.

> [!important] Tema clave

`systemd-journald` está estrechamente integrado con Systemd; por lo tanto, registra todo lo que está haciendo tu servidor. `rsyslogd` le añade algunas capacidades adicionales. En particular, se encarga de escribir la información de registro en archivos específicos (que serán persistentes entre reinicios) y te permite configurar el registro remoto y servidores de registro.

Aparte de `rsyslogd` y `systemd-journald`, existe el servicio `auditd`. Este servicio proporciona auditoría, un seguimiento exhaustivo de lo que han estado haciendo determinados servicios, procesos o usuarios. La configuración de la auditoría está fuera del alcance del examen RHCSA, pero notarás que SELinux, por ejemplo, registra mensajes detallados en el servicio `auditd`.

Para obtener más información sobre lo que ha estado sucediendo en una máquina que ejecuta RHEL, los administradores deben emplear tres enfoques:

- Usar el comando **`journalctl`** para obtener información más detallada del *journal*.
- Usar el comando **`systemctl status <unit>`** para obtener una breve descripción general de los eventos significativos más recientes que hayan sido registrados por las *units* de Systemd a través de `systemd-journald`. Este comando muestra el estado de los servicios, así como las entradas de registro más recientes que se han escrito. El Ejemplo 13-1 muestra algunos mensajes de registro de estado generados para este servicio.
- Supervisar los archivos en `/var/log` que son escritos por `rsyslogd`.

**Ejemplo 13-1** Uso de `systemctl status` para mostrar información de registro relevante

```bash
[root@server1 ~]# systemctl status sshd -l
• sshd.service - OpenSSH server daemon
    Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled;
preset: enabled)
    Active: active (running) since Wed 2025-10-15 13:30:38 EDT; 1h
49min ago
 Invocation: 7872ab46a61d4964b49f7d2e822fb0ad
      Docs: man:sshd(8)
             man:sshd_config(5)
   Main PID: 1154 (sshd)
     Tasks: 1 (limit: 22704)
    Memory: 992K (peak: 1.3M)
       CPU: 4ms
    CGroup: /system.slice/sshd.service
            └─1154 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"

Oct 15 13:30:38 server2.example.com systemd[1]: Starting sshd.service
- OpenSSH server daemon...
Oct 15 13:30:38 server2.example.com (sshd)[1154]: sshd.service:
Referenced but unset environment variable evaluates to an empty
string: OPTIONS
Oct 15 13:30:38 server2.example.com sshd[1154]: Server listening on
0.0.0.0 port 22.
Oct 15 13:30:38 server2.example.com sshd[1154]: Server listening on ::
port 22.
Oct 15 13:30:38 server2.example.com systemd[1]: Started sshd.service -
OpenSSH server daemon.
```

### Lectura de archivos de registro

Además de los mensajes escritos por `systemd-journald` en el *journal* y que pueden leerse utilizando el comando *[`journalctl`](../Ap%C3%A9ndices/Glosario.md#^gloss117)*, en un sistema Linux también encontrarás distintos archivos de registro en el directorio `/var/log`. La mayoría de los archivos en este directorio son gestionados por `rsyslogd`, aunque también pueden ser creados directamente por servicios específicos. Puedes leer estos archivos utilizando una utilidad de paginación como **`less`**.

El número exacto de archivos en el directorio `/var/log` depende de la configuración del servidor y de los servicios que se estén ejecutando en él. Sin embargo, algunos archivos existen en la mayoría de los casos y, como administrador, debes saber cuáles son y qué contenido esperar en ellos. La Tabla 13-2 ofrece una descripción general de algunos de los archivos estándar que se crean en este directorio.

> [!important] Tema clave

**Tabla 13-2** Descripción general de los archivos de registro del sistema

| Archivo de registro | Explicación |
| --- | --- |
| `/var/log/messages` | Es el archivo de registro más utilizado; se trata del archivo genérico donde se escriben la mayoría de los mensajes. |
| `/var/log/dmesg` | Contiene mensajes de registro del *kernel*. |
| `/var/log/secure` | Contiene mensajes relacionados con la autenticación. Consulta este archivo para ver qué errores de autenticación se han producido en un servidor. |
| `/var/log/boot.log` | Contiene mensajes relacionados con el inicio del sistema. |
| `/var/log/audit/audit.log` | Contiene mensajes de auditoría. SELinux escribe en este archivo. |
| `/var/log/maillog` | Contiene mensajes relacionados con el correo. |
| `/var/log/httpd/` | Contiene archivos de registro escritos por el servidor web Apache (si está instalado). Ten en cuenta que Apache escribe mensajes directamente en estos archivos y no a través de `rsyslog`. |

### Comprensión del contenido de los archivos de registro

Como administrador, debes ser capaz de interpretar el contenido de los archivos de registro. Por ejemplo, el Ejemplo 13-2 muestra contenido parcial del archivo `/var/log/messages`.

**Ejemplo 13-2** Contenido de ejemplo de `/var/log/messages`

```bash
[root@localhost ~]# tail -10 /var/log/messages
Oct 15 14:52:57 server2 systemd[1]: Starting dnf-makecache.service -
dnf makecache...
Oct 15 14:52:57 server2 dnf[8350]: Updating Subscription Management
repositories.
Oct 15 14:52:57 server2 dnf[8350]: Unable to read consumer identity
Oct 15 14:52:57 server2 dnf[8350]: This system is not registered with
an entitlement server. You can use "rhc" or "subscription-manager" to
register.
Oct 15 14:52:57 server2 dnf[8350]: Metadata cache refreshed recently.
Oct 15 14:52:57 server2 systemd[1]: dnf-makecache.service: Deactivated
successfully.
Oct 15 14:52:57 server2 systemd[1]: Finished dnf-makecache.service -
dnf makecache.
Oct 15 15:12:59 server2 pipewire[5137]: pw.node: (alsa_output.pci-
0000_01_01.0.analog-stereo-54) graph xrun not-triggered (3 suppressed)
Oct 15 15:12:59 server2 pipewire[5137]: pw.node: (alsa_output.pci-
0000_01_01.0.analog-stereo-54) xrun state:0xffffbbc06008 pending:1/2
s:6158700396427 a:6158700490739 f:6158704363214 waiting:94312
process:3872475 status:triggered
Oct 15 15:12:59 server2 pipewire[5137]: pw.node: (Mutter-76) xrun
state:0xffffbbbdb008 pending:0/1 s:6158721757364 a:6158700413714
f:6158700469664 waiting:18446744073688207966 process:55950
status:triggered
```

Como puedes ver en el Ejemplo 13-2, cada línea registrada tiene elementos específicos:

- **Fecha y hora:** Cada mensaje de registro comienza con una marca de tiempo (*timestamp*). A efectos de filtrado, la marca de tiempo se escribe en formato de 24 horas.
- **Host:** El *host* desde el que se originó el mensaje. Esto es relevante porque `rsyslogd` también puede configurarse para gestionar el registro remoto.
- **Nombre del servicio o proceso y PID:** El nombre del servicio o proceso que generó el mensaje.
- **Contenido del mensaje:** El contenido del mensaje, que incluye el texto exacto que se ha registrado.

Para leer el contenido de un archivo de registro, puedes usar una utilidad de paginación, como **`less`**, o supervisar en vivo lo que ocurre en el archivo de registro, como se describe en la siguiente sección.

### Supervisión de archivos de registro en tiempo real

Cuando configuras servicios en Linux, puede resultar útil ver en tiempo real lo que está sucediendo. Por ejemplo, podrías abrir dos sesiones de terminal al mismo tiempo. En una sesión de terminal, configuras y pruebas el servicio. En la otra sesión de terminal, observas en tiempo real lo que está pasando. El comando **`tail -f <logfile>`** muestra en tiempo real qué líneas se añaden al archivo de registro. El Ejercicio 13-1 de la siguiente sección muestra un pequeño ejemplo donde se utiliza **`tail -f`**. Cuando supervisas un archivo de registro con **`tail -f`**, la salida permanece abierta hasta que pulsas Ctrl-C para cerrarla.

## Trabajo con `systemd-journald`

El servicio `systemd-journald` almacena los mensajes de registro en el *journal*, un archivo binario que se guarda temporalmente en `/run/log/journal`. Este archivo puede examinarse mediante el comando **`journalctl`**.

### Uso de `journalctl` para encontrar eventos

La forma más sencilla de usar **`journalctl`** es simplemente escribir el comando. Muestra los eventos recientes que se han escrito en el *journal* desde el último inicio del servidor. El resultado de este comando se presenta en el paginador **`less`** y, por defecto, verás el principio del *journal*. Dado que el *journal* se escribe desde el momento en que arranca el servidor, el inicio de la salida muestra mensajes de registro relacionados con el arranque. Si deseas ver los últimos mensajes registrados, puedes usar **`journalctl -f`**, que muestra las últimas líneas de mensajes y añade automáticamente las nuevas líneas de registro a medida que llegan. También puedes escribir **`journalctl`** y pulsar **`G`** (en mayúscula) para ir al final del *journal*. Ten en cuenta además que las opciones de búsqueda **`/`** y **`?`** funcionan dentro de la salida de **`journalctl`**. El Ejemplo 13-3 muestra un resultado parcial de este comando.

**Ejemplo 13-3** Visualización de información de registro generada por `systemd-journald`

```text
Oct 15 14:52:57 server2.example.com systemd[1]: Starting dnf-
makecache.service - dnf makecache...
Oct 15 14:52:57 server2.example.com dnf[8350]: Updating Subscription
Management repositories.
Oct 15 14:52:57 server2.example.com dnf[8350]: Unable to read consumer
identity
Oct 15 14:52:57 server2.example.com dnf[8350]: This system is
not registered with an entitlement server. You can use "rhc" or
"subscription-manager" to regi>
Oct 15 14:52:57 server2.example.com dnf[8350]: Metadata cache
refreshed recently.
Oct 15 14:52:57 server2.example.com systemd[1]: dnf-makecache.service:
Deactivated successfully.
Oct 15 14:52:57 server2.example.com systemd[1]: Finished dnf-
makecache.service - dnf makecache.
Oct 15 15:01:01 server2.example.com CROND[8382]: (root) CMD (run-parts
/etc/cron.hourly)
Oct 15 15:01:01 server2.example.com run-parts[8385]: (/etc/cron.
hourly) starting 0anacron
Oct 15 15:01:01 server2.example.com run-parts[8391]: (/etc/cron.
hourly) finished 0anacron
Oct 15 15:01:01 server2.example.com CROND[8381]: (root) CMDEND (run-
parts /etc/cron.hourly)
Oct 15 15:09:01 server2.example.com anacron[7602]: Job `cron.weekly'
started
Oct 15 15:09:01 server2.example.com anacron[7602]: Job `cron.weekly'
terminated
```

Lo que convierte a **`journalctl`** en un comando flexible es que sus numerosas opciones de filtrado te permiten mostrar exactamente lo que necesitas. El Ejercicio 13-1 te permite explorar algunas de las opciones más interesantes.

> [!example] Ejercicio 13-1: Exploración de `journalctl`
> 1. Escribe **`journalctl`**. Verás el contenido del *journal* desde el último inicio del servidor, comenzando por el principio del *journal*. El contenido se muestra en **`less`**, por lo que puedes usar los comandos habituales de **`less`** para desplazarte por el archivo.
> 2. Escribe **`q`** para salir del paginador. Ahora escribe **`journalctl --no-pager`**. Esto muestra el contenido del *journal* sin utilizar un paginador.
> 3. Escribe **`journalctl -f`**. Esto abre el modo de visualización en vivo de **`journalctl`**, que te permite ver los nuevos mensajes desplazándose en tiempo real. Pulsa Ctrl-C para interrumpirlo.
> 4. Escribe **`journalctl`**, pulsa la barra espaciadora y luego pulsa la tecla Tab dos veces. Cuando se te pregunte si deseas ver todas las posibilidades, escribe **`y`** y pulsa la tecla Enter. Esto muestra opciones específicas que pueden usarse para filtrar. Escribe, por ejemplo, **`journalctl _UID=1000`** para mostrar los mensajes que se han registrado para tu cuenta de usuario `student`.
> 5. Escribe **`journalctl -n 20`**. La opción **`-n 20`** muestra las últimas 20 líneas del *journal* (igual que **`tail -n 20`**).
> 6. Escribe **`journalctl -p err`**. Este comando muestra únicamente los errores.
> 7. Si deseas ver mensajes del *journal* escritos en un periodo de tiempo específico, puedes usar las opciones **`--since`** y **`--until`**. Ambas opciones aceptan el parámetro de tiempo en formato `YYYY-MM-DD hh:mm:ss`. También puedes usar **`yesterday`**, **`today`** y **`tomorrow`** como parámetros. Así que escribe **`journalctl --since yesterday`** para mostrar todos los mensajes escritos desde ayer.
> 8. **`journalctl`** también permite combinar diferentes opciones. Por lo tanto, si deseas mostrar todos los mensajes con prioridad de error que se han escrito desde ayer, usa **`journalctl --since yesterday -p err`**.
> 9. Si necesitas el máximo nivel de detalle posible, usa **`journalctl -o verbose`**. Esto muestra los diferentes campos utilizados al escribir en el *journal* (consulta el Ejemplo 13-4). Todos estos campos pueden utilizarse para indicar al comando **`journalctl`** qué información específica estás buscando. Escribe, por ejemplo, **`journalctl -u sshd.service`** para mostrar más información sobre la *unit* de Systemd `sshd`.
> 10. Escribe **`journalctl --dmesg`**. Esto muestra únicamente los mensajes relacionados con el *kernel*. No mucha gente utiliza este comando, ya que el comando **`dmesg`** ofrece exactamente el mismo resultado.

En el ejercicio anterior escribiste **`journalctl -o verbose`** para mostrar una salida detallada. El Ejemplo 13-4 muestra un ejemplo de la salida **`verbose`**. Como puedes ver, este ejemplo proporciona información detallada sobre todos los elementos registrados, incluido el PID, el ID de la cuenta de usuario y grupo asociada, el comando asociado y mucho más. Esta información detallada puede ayudarte a depurar *units* específicas de Systemd.

**Ejemplo 13-4** Visualización de información de registro detallada con `journalctl -o verbose`

```bash
root@server2:~# journalctl -u sshd.service -o verbose
Wed 2025-10-15 13:30:38.591357 EDT [s=194fe65c54114ea9ad3d7a7b594e62eb
;i=747;b=46d2e1938ac74ffe83ea1f615106d786;m=10a0400;t=64135dbe59183;x=f
493fd860591d3fd]
    PRIORITY=6
    _BOOT_ID=46d2e1938ac74ffe83ea1f615106d786
    _MACHINE_ID=0104ea2eb84d433e8f612e383a0c0f3c
    _HOSTNAME=server2.example.com
    SYSLOG_FACILITY=3
    SYSLOG_IDENTIFIER=systemd
    _UID=0
    _GID=0
    _TRANSPORT=journal
    TID=1
    CODE_FILE=src/core/job.c
    CODE_LINE=627
    CODE_FUNC=job_emit_start_message
    JOB_TYPE=start
    MESSAGE_ID=7d4958e842da4a758f6c1cdc7b36dcc5
    _PID=1
    _COMM=systemd
    _EXE=/usr/lib/systemd/systemd
    _CAP_EFFECTIVE=1ffffffffff
    _SYSTEMD_CGROUP=/init.scope
    _SYSTEMD_UNIT=init.scope
    _SYSTEMD_SLICE=-.slice
    _RUNTIME_SCOPE=system
    _CMDLINE=/usr/lib/systemd/systemd --switched-root --system
--deserialize=49 rhgb
    _SELINUX_CONTEXT=system_u:system_r:init_t:s0
```

Existen algunas otras opciones interesantes para utilizar con el comando **`journalctl`**. La opción **`-b`** muestra el registro de arranque, que incluye solo los mensajes generados durante el inicio del sistema. La opción **`-x`** añade explicaciones a la información mostrada. En ocasiones, esta explicación facilita la interpretación de mensajes concretos. También debes tener en cuenta la opción **`-u`**, que te permite ver únicamente los mensajes registrados para una *unit* de Systemd específica. Usa, por ejemplo, **`journalctl -u sshd.service`** para ver todos los mensajes registrados para el servicio `sshd`. La Tabla 13-3 ofrece un resumen de las opciones más interesantes de **`journalctl`**.

> [!important] Tema clave

**Tabla 13-3** Opciones más útiles de **`journalctl`**

| Opción | Uso |
| --- | --- |
| **`-f`** | Muestra el final del *journal* y añade en tiempo real los nuevos mensajes que se generan |
| **`-b`** | Muestra el registro de arranque |
| **`-x`** | Añade explicaciones adicionales a los elementos registrados |
| **`-u`** | Filtra los mensajes de registro únicamente para una *unit* específica |
| **`-p`** | Permite filtrar mensajes con una prioridad específica |

### Conservación del *journal* de Systemd

De forma predeterminada, el *journal* se almacena en el archivo `/run/log/journal`. Todo el directorio `/run` se utiliza únicamente para información de estado de procesos actuales, lo que significa que el *journal* se borra cuando el sistema se reinicia. Para hacer que el *journal* sea persistente entre reinicios del sistema, debes crear el directorio `/var/log/journal`. Crear este directorio no hace que el *journal* sea persistente de inmediato; debes usar **`systemctl restart systemd-journal-flush`** (o reiniciar) para activarlo.

Almacenar el *journal* de forma permanente requiere el parámetro `Storage=auto` en el archivo de configuración `journald.conf` (`/usr/lib/systemd/journald.conf`), que viene establecido por defecto. Este parámetro puede tomar distintos valores; si deseas cambiarlo, asegúrate de crear un nuevo archivo `/etc/systemd/journald.conf`, ya que las configuraciones en `/usr/lib` son gestionadas por paquetes y nunca deben modificarse manualmente:

- **`Storage=auto`** El *journal* se escribirá en disco si existe el directorio `/var/log/journal`.
- **`Storage=volatile`** El *journal* se almacenará únicamente en el directorio `/run/log/journal`.
- **`Storage=persistent`** El *journal* se almacenará en disco en el directorio `/var/log/journal`. Este directorio se creará automáticamente si no existe.
- **`Storage=none`** No se almacenará ningún dato, pero el reenvío a otros destinos como el búfer de registro del *kernel* o `syslog` seguirá funcionando.

Incluso cuando el *journal* se escribe en el almacenamiento permanente en `/var/log/journal`, eso no significa que se conserve indefinidamente. El *journal* cuenta con una *[rotación de registros (`log rotation`)](../Ap%C3%A9ndices/Glosario.md#^gloss131)* integrada que se aplica mensualmente. Además, el *journal* está limitado a un tamaño máximo del 10 por ciento del tamaño del sistema de archivos donde se encuentra, y dejará de crecer si queda libre menos del 15 por ciento del sistema de archivos. Si eso ocurre, los mensajes más antiguos del *journal* se descartan automáticamente para dejar espacio a los nuevos. Para cambiar esta configuración, puedes modificar el archivo `/etc/systemd/journald.conf`, como se muestra en el Ejemplo 13-5 (junto con otros parámetros que puedes establecer).

**Ejemplo 13-5** Personalización de parámetros de `journald` mediante `/etc/systemd/journald.conf`

```text
[Journal]
#Storage=auto
#Compress=yes
#Seal=yes
#SplitMode=uid
#SyncIntervalSec=5m
#RateLimitIntervalSec=30s
#RateLimitBurst=10000
#SystemMaxUse=
#SystemKeepFree=
#SystemMaxFileSize=
#SystemMaxFiles=100
#RuntimeMaxUse=
#RuntimeKeepFree=
#RuntimeMaxFileSize=
#RuntimeMaxFiles=100
#MaxRetentionSec=
#MaxFileSec=1month
#ForwardToSyslog=no
#ForwardToKMsg=no
#ForwardToConsole=no
#ForwardToWall=yes
#TTYPath=/dev/console
#MaxLevelStore=debug
#MaxLevelSyslog=debug
```

Hacer que el *journal* de Systemd sea permanente no es difícil. El Ejercicio 13-2 muestra cómo proceder.

> [!important] Tema clave

> [!example] Ejercicio 13-2: Cómo hacer persistente el *journal* de Systemd
> 1. Abre una *shell* de `root` y escribe **`mkdir /var/log/journal`**.
> 2. Usa **`systemctl restart systemd-journal-flush`** para recargar los nuevos parámetros de `systemd-journald`.
> 3. El *journal* de Systemd ahora es persistente entre reinicios.

## Configuración de rsyslogd

Para garantizar que la información que debe registrarse se escriba en la ubicación donde deseas encontrarla, puedes configurar el servicio `rsyslogd` mediante el archivo `/etc/rsyslog.conf` y archivos *drop-in* opcionales en `/etc/rsyslog.d`. En el archivo `/etc/rsyslog.conf`, distintas secciones te permiten especificar dónde y cómo debe escribirse la información.

### Comprensión de los archivos de configuración de rsyslogd

Al igual que muchos otros servicios en RHEL, la configuración de `rsyslogd` no se define en un único archivo de configuración. El archivo `/etc/rsyslog.conf` es la ubicación central donde se configura `rsyslogd`. Desde este archivo se incluye el contenido del directorio `/etc/rsyslog.d`. Este directorio puede poblarse al instalar paquetes RPM en un servidor. Cuando busques una configuración de registro específica, asegúrate de revisar siempre también el contenido de este directorio.

### Comprensión de las secciones de rsyslog.conf

El archivo `rsyslog.conf` se utiliza para especificar qué debe registrarse y dónde debe registrarse. Para indicar estos detalles, encontrarás distintas secciones en el archivo `rsyslog.conf`:

- **`#### GLOBAL DIRECTIVES ####`:** Esta sección se utiliza para especificar parámetros globales, como la ubicación donde se escriben los archivos auxiliares o el formato de marca de tiempo predeterminado.
- **`#### MODULES ####`:** `rsyslogd` es modular. Se incluyen módulos para ampliar las funcionalidades compatibles con `rsyslogd`.
- **`#### RULES ####`:** Esta es la parte más importante del archivo `rsyslog.conf`. Contiene las reglas que especifican qué información debe registrarse y en qué destino.

### Comprensión de *facilities*, prioridades y destinos de registro

Para especificar qué información debe registrarse y en qué destino, `rsyslogd` utiliza *facilities*, prioridades y destinos:

- Una *[*facility*](../Ap%C3%A9ndices/Glosario.md#^gloss075)* especifica una categoría de información que se registra. `rsyslogd` utiliza una lista fija de *facilities* que no se puede ampliar. El motivo de esto es la compatibilidad con versiones anteriores del servicio `syslog` heredado.
- Una *[prioridad](../Ap%C3%A9ndices/Glosario.md#^gloss185)* (*priority*) se utiliza para definir la gravedad del mensaje que debe registrarse. Cuando especificas una prioridad, de forma predeterminada se registran todos los mensajes con esa prioridad y todas las prioridades superiores.
- Un *[destino](../Ap%C3%A9ndices/Glosario.md#^gloss053)* (*destination*) define dónde debe escribirse el mensaje. Los destinos habituales son archivos, pero también pueden utilizarse módulos de `rsyslog` como destino para permitir un procesamiento adicional a través de un módulo de `rsyslogd`.

El Ejemplo 13-6 muestra la sección `RULES` en `rsyslog`.

**Ejemplo 13-6** La sección RULES en rsyslog.conf

```text
#### RULES ####

# Registra todos los mensajes del kernel en la consola.
# Registrar demasiadas cosas adicionales satura la pantalla.
#kern.* /dev/console

# Registra cualquier mensaje (excepto correo) de nivel info o superior.
# ¡No registres mensajes privados de autenticación!
*.info;mail.none;authpriv.none;cron.none /var/log/messages

# El archivo authpriv tiene acceso restringido.
authpriv.* /var/log/secure

# Registra todos los mensajes de correo en un solo lugar.
mail.* -/var/log/maillog

# Registra los eventos de cron
cron.* /var/log/cron

# Todos reciben los mensajes de emergencia
*.emerg :omusrmsg:*

# Guarda los errores de noticias (news) de nivel crit y superior en un archivo especial.
uucp,news.crit /var/log/spooler
```

En el Ejemplo 13-6 puedes ver cómo se utilizan distintas *facilities* y prioridades para definir las ubicaciones donde puede registrarse la información. Las *facilities* y prioridades disponibles son fijas y no se pueden añadir nuevas. La Tabla 13-4 muestra las *facilities* disponibles y la Tabla 13-5 presenta una lista de todas las prioridades.

Al especificar un destino, suele utilizarse un archivo. Si el nombre del archivo comienza con un guion (como en `-/var/log/maillog`), los mensajes de registro no se escriben de inmediato en el archivo, sino que se almacenan en un *buffer* para hacer las escrituras más eficientes. También pueden usarse archivos de dispositivo, como `/dev/console`. Si se utiliza este dispositivo, los mensajes se escriben en tiempo real en la consola. En servidores modernos, este enfoque a menudo no tiene sentido porque los administradores suelen iniciar sesión de forma remota y no ven lo que ocurre en la consola del servidor.

> [!important] Tema clave

**Tabla 13-4** *Facilities* de rsyslogd

| *Facility* | Utilizada por |
| --- | --- |
| `auth`/`authpriv` | Mensajes relacionados con la autenticación. |
| `cron` | Mensajes generados por el servicio **`crond`**. |
| `daemon` | *Facility* genérica que puede utilizarse para *daemons* no especificados. |
| `kern` | Mensajes del *kernel*. |
| `lpr` | Mensajes generados por el sistema de impresión heredado `lpd`. |
| `mail` | Mensajes relacionados con el correo electrónico. |
| `mark` | *Facility* especial que puede usarse para escribir un marcador periódicamente. |
| `news` | Mensajes generados por el sistema de noticias NNTP. |
| `security` | Igual que `auth`/`authpriv`. Esta *facility* ya no debería utilizarse. |
| `syslog` | Mensajes generados por el sistema `syslog`. |
| `user` | Mensajes generados en el espacio de usuario (*user space*). |
| `uucp` | Mensajes generados por el sistema heredado UUCP. |
| `local0`-`7` | Mensajes generados por servicios configurados mediante cualquiera de las *facilities* `local0` a `local7`. |

Las *facilities* de `syslog` se definieron en la década de 1980 y, para garantizar la compatibilidad con versiones anteriores, no se pueden añadir nuevas *facilities*. Como resultado, algunas *facilities* existentes prácticamente ya no cumplen ninguna función, y algunos servicios que cobraron relevancia posteriormente no tienen su propia *facility*. Como solución, pueden utilizarse dos tipos específicos de *facilities*. La *facility* `daemon` es una *facility* genérica que puede emplear cualquier *daemon*. Además, pueden utilizarse las *facilities* `local0` a `local7`.

Si los servicios que no disponen de su propia *facility* de `rsyslogd` necesitan escribir de todos modos mensajes de registro en un archivo de registro específico, pueden configurarse para usar cualquiera de las *facilities* `local0` a `local7`. A continuación, debes configurar también los servicios para que utilicen esas *facilities*. El procedimiento que sigas para hacerlo es específico del servicio que estés utilizando. Luego deberás añadir una regla al archivo `rsyslog.conf` para enviar los mensajes que lleguen a través de esa *facility* a un archivo de registro específico.

Para determinar qué tipos de mensajes deben registrarse, puedes usar distintos niveles de gravedad en las líneas de `rsyslog.conf`. Estos niveles de gravedad son las prioridades de `syslog`. La Tabla 13-5 ofrece un resumen de las prioridades disponibles en orden ascendente.

> [!important] Tema clave

**Tabla 13-5** Prioridades de rsyslogd

| Prioridad | Descripción |
| --- | --- |
| `debug` | Mensajes de depuración que proporcionan la mayor cantidad de información posible sobre el funcionamiento del servicio. |
| `info` | Mensajes informativos sobre el funcionamiento normal del servicio. |
| `notice` | Mensajes informativos sobre elementos que podrían convertirse en un problema más adelante. |
| `warning` (`warn`) | Algo funciona de forma subóptima, pero todavía no hay un error real. |
| `error` (`err`) | Ha ocurrido un error no crítico. |
| `crit` | Ha ocurrido un error crítico. |
| `alert` | Mensaje utilizado cuando la disponibilidad del servicio está a punto de interrumpirse. |
| `emerg` (`panic`) | Mensaje generado cuando la disponibilidad del servicio se ha interrumpido. |

Cuando se utiliza una prioridad específica, todos los mensajes con esa prioridad y superior se registran según las especificaciones definidas en esa regla concreta. Si necesitas configurar el registro de forma detallada, de modo que los mensajes con distintas prioridades se envíen a archivos diferentes, puedes especificar la prioridad precedida por un signo igual (`=`), como en la siguiente línea, que escribirá todos los mensajes de `cron` que tengan únicamente la prioridad `debug` en un archivo específico llamado `/var/log/cron.debug`. El signo `-` delante de la ruta especifica que los cambios no se escriben directamente en el archivo, sino que se acumulan en *buffers* de escritura que luego pueden volcarse al disco de manera más eficiente.

```text
cron.=debug -/var/log/cron.debug
```

> [!tip] Consejo
> No necesitas aprenderte de memoria los nombres de las *facilities* y prioridades de `rsyslogd`. Todas ellas figuran en **`man 5 rsyslog.conf`**. En el examen tienes acceso a las páginas `man`, por lo que esta información estará fácilmente disponible.

El Ejercicio 13-3 muestra cómo modificar `rsyslog.conf`. Configurarás el servicio Apache para que registre mensajes a través de `syslog` y crearás una regla que registre los mensajes de depuración (`debug`) en un archivo de registro específico.

> [!example] Ejercicio 13-3: Modificación de reglas en rsyslog.conf
> 1. Abre una *shell* de `root`.
> 2. De forma predeterminada, el servicio Apache no registra a través de `rsyslog`, sino que mantiene su propio registro. Vas a cambiar eso. Para comenzar, escribe **`dnf install -y httpd`** para asegurarte de que el servicio Apache esté instalado.
> 3. Tras instalar el servicio Apache, abre su archivo de configuración `/etc/httpd/conf/httpd.conf` y asegúrate de que contenga la siguiente línea:
>   ```text
>   ErrorLog syslog:local1
>   ```
> 4. Escribe `systemctl restart httpd`.
> 5. Crea una línea en el archivo `/etc/rsyslog.conf` que envíe todos los mensajes que reciba para la *facility* `local1` (que ahora utiliza el servicio `httpd`) al archivo `/var/log/httpd-error.log`. Para ello, incluye la siguiente línea en la sección `#### RULES ####` del archivo:
>   ```text
>   local1.error /var/log/httpd-error.log
>   ```
> 6. Indica a `rsyslogd` que recargue su configuración ejecutando **`systemctl restart rsyslog`**.
> 7. A partir de ahora, todos los mensajes de error de Apache se escribirán en el archivo `httpd-error.log`.
> 8. Desde el navegador Firefox, ve a [http://localhost/index.html](http://localhost/index.html). Como todavía no existe ninguna página `index.html`, esto quedará registrado en el registro de errores.
> 9. Crea también un archivo *drop-in* que registre los mensajes de depuración en un archivo específico. Para ello, escribe `echo "*.debug /var/log/messages-debug" > /etc/rsyslog.d/debug.conf`.
> 10. Reinicia nuevamente `rsyslogd` usando **`systemctl restart rsyslog`**.
> 11. Usa el comando **`tail -f /var/log/messages-debug`** para abrir un seguimiento en tiempo real sobre el archivo recién creado.
> 12. Desde una segunda terminal, escribe **`logger -p daemon.debug "Daemon Debug Message"`**. Verás aparecer el mensaje de depuración.
> 13. Pulsa `Ctrl-C` para cerrar el seguimiento del archivo de registro de depuración.

## Rotación de archivos de registro

Para evitar que los mensajes de `syslog` llenen completamente tu sistema, puedes rotar los archivos de registro. Esto significa que, al alcanzarse un determinado umbral, el archivo de registro antiguo se cierra y se abre uno nuevo. La utilidad `logrotate` se ejecuta periódicamente mediante la *unit* `logrotate.timer` para encargarse de la rotación de los archivos de registro.

Cuando se rota un archivo de registro, el archivo antiguo suele copiarse a un archivo que incluye la fecha de rotación en su nombre. Por ejemplo, si `/var/log/messages` se rota el 8 de junio de 2026, el nombre del archivo rotado será `/var/log/messages-20260608`. De forma predeterminada, se conservan cuatro archivos de registro antiguos en el sistema. Los archivos más antiguos que ese periodo se eliminan del sistema automáticamente.

> [!warning] Advertencia
> Los archivos de registro que ya han sido eliminados tras la rotación no se guardan en ningún otro lugar; simplemente desaparecen. Si la política de tu empresa exige poder acceder a información sobre eventos ocurridos hace más de cinco semanas, por ejemplo, debes realizar copias de seguridad de los archivos de registro o configurar un servidor de registros centralizado donde `logrotate` conserve los mensajes rotados durante un periodo significativamente mayor.

Los ajustes predeterminados para la rotación de registros se guardan en el archivo `/etc/logrotate.conf` (véase el Ejemplo 13-7). Pueden añadirse archivos de configuración *drop-in* adicionales en el directorio `/etc/logrotate.d/`, que se aplicarán de forma automática.

**Ejemplo 13-7** Contenido de muestra de /etc/logrotate.conf

```bash
[root@server1 cron.d]# cat /etc/logrotate.conf
# consulta "man logrotate" para más detalles

# las opciones globales no afectan a las directivas include anteriores

# rota los archivos de registro semanalmente
weekly

# conserva 4 semanas de registros históricos
rotate 4

# crea nuevos archivos de registro (vacíos) tras rotar los antiguos
create

# usa la fecha como sufijo del archivo rotado
dateext

# descomenta esto si deseas comprimir tus archivos de registro
#compress

# los paquetes colocan información de rotación de registros en este directorio
include /etc/logrotate.d

# los registros específicos del sistema también pueden configurarse aquí.
```

Los parámetros más importantes utilizados en este archivo de configuración indican a `logrotate` que rote los archivos semanalmente y conserve cuatro versiones antiguas del archivo. Puedes obtener más información sobre otros parámetros de este archivo mediante el comando **`man logrotate`**.

Si determinados archivos requieren ajustes específicos, puedes crear un archivo de configuración para ellos en `/etc/logrotate.d`. Los ajustes para ese archivo concreto sobrescriben la configuración predeterminada de `/etc/logrotate.conf`. Observarás que en este directorio ya existen varios archivos encargados de gestionar algunos de los registros del sistema.

### Uso de logger

El comando **`logger`** permite a los usuarios escribir mensajes en `rsyslog` desde la línea de comandos o desde un script. Usar este comando es sencillo: basta con escribir **`logger`** seguido del mensaje que deseas escribir en los registros. De este modo, la utilidad **`logger`** ofrece una solución práctica para escribir mensajes desde scripts, lo que te permite hacer que un script escriba en `syslog` si ocurre algún problema. El comando **`logger`** también pueden utilizarlo usuarios no administrativos.

Al usar **`logger`**, puedes especificar la prioridad y la *facility* en la que registrar. Por ejemplo, el comando **`logger -p kern.err hello`** escribe **`hello`** en la *facility* `kern` usando la prioridad `err` (la prioridad y la *facility* se trataron con más detalle anteriormente en este capítulo). Esta opción te permite probar el funcionamiento de *facilities* específicas de `rsyslog`. En el Ejercicio 13-4 utilizarás **`tail -f`** para monitorizar un archivo de registro en tiempo real y **`logger`** para escribir mensajes en un archivo de registro.

> [!example] Ejercicio 13-4: Uso de monitorización de registros en tiempo real y logger
> 1. Abre una *shell* de `root`.
> 2. Desde la *shell* de `root`, escribe **`tail -f /var/log/messages`**.
> 3. Abre una segunda ventana de terminal. En esta ventana, escribe **`su - student`** para abrir una *subshell* como el usuario `student`.
> 4. Escribe **`su -`** para abrir una *shell* de `root`, pero introduce una contraseña incorrecta.
> 5. Observa el archivo `/var/log/messages`. Verás que aquí se ha registrado un mensaje de error.
> 6. Desde la *shell* de `student`, escribe **`logger hello`**. A continuación verás aparecer el mensaje en el archivo `/var/log/messages` en tiempo real.
> 7. En la terminal con **`tail -f`**, pulsa `Ctrl-C` para detener el seguimiento del archivo `messages`.
> 8. Escribe **`tail -20 /var/log/secure`**. Esto muestra las últimas 20 líneas de `/var/log/secure`, donde también aparecen los mensajes generados previamente por los errores de contraseña de **`su -`**.

## Resumen

En este capítulo has aprendido a configurar el registro de eventos (*logging*). Has visto cómo se utilizan los servicios `rsyslogd` y `journald` en RHEL para conservar la información de registro y has aprendido a administrar los registros escritos por estos servicios. También has aprendido a configurar la rotación de registros y a hacer persistente el *journal*.

---

## Tareas de preparación para el examen

Como se menciona en la sección «Cómo usar este libro» de la Introducción, dispones de varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 13-6 enumera una referencia para estos temas clave y la página en la que se encuentra cada uno.

> [!important] Tema clave

**Tabla 13-6** Temas clave del Capítulo 13

| Elemento de tema clave | Descripción |
| --- | --- |
| Párrafo | Explicación de `systemd-journald` |
| Párrafo | Explicación de `rsyslogd` |
| Tabla 13-2 | Resumen de archivos de registro del sistema |
| Tabla 13-3 | Opciones más útiles de **`journalctl`** |
| Ejercicio 13-2 | Cómo hacer persistente el *journal* de systemd |
| Tabla 13-4 | *Facilities* de `rsyslogd` |
| Tabla 13-5 | Prioridades de `rsyslogd` |

## Completar tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de respuestas de tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completas para que compruebes tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[systemd-journald](../Ap%C3%A9ndices/Glosario.md#^gloss257)

[rsyslogd](../Ap%C3%A9ndices/Glosario.md#^gloss217)

[**journalctl**](../Ap%C3%A9ndices/Glosario.md#^gloss117)

[rotación de registros (log rotation)](../Ap%C3%A9ndices/Glosario.md#^gloss131)

[facility](../Ap%C3%A9ndices/Glosario.md#^gloss075)

[prioridad (priority)](../Ap%C3%A9ndices/Glosario.md#^gloss185)

[destino (destination)](../Ap%C3%A9ndices/Glosario.md#^gloss053)

## Preguntas de repaso

Las siguientes preguntas tienen como objetivo ayudarte a poner a prueba tu conocimiento de conceptos y terminología, así como la amplitud de tus conocimientos. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que-R1)**. ¿Qué archivo se utiliza para configurar `rsyslogd`? ^ch13que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que-R2)**. ¿Qué archivo de registro contiene mensajes relacionados con la autenticación? ^ch13que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que-R3)**. Si no configuras nada, ¿cuánto tiempo pasará antes de que los archivos de registro se eliminen por rotación? ^ch13que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que-R4)**. ¿Qué comando te permite registrar un mensaje desde la línea de comandos en la *facility* `user`, utilizando la prioridad `notice`? ^ch13que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que-R5)**. ¿Qué línea añadirías para escribir todos los mensajes con prioridad `info` en el archivo `/var/log/messages.info`? ^ch13que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que-R6)**. ¿Qué archivo de configuración te permite autorizar que el *journal* crezca más allá de sus restricciones de tamaño predeterminadas? ^ch13que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que-R7)**. ¿Qué comando te permite consultar los mensajes de arranque del *journal* de systemd incluyendo una explicación? ^ch13que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que-R8)**. ¿Qué comando te permite ver todos los mensajes de `journald` escritos para el PID 1 entre las 9:00 a. m. y las 3:00 p. m.? ^ch13que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que-R9)**. ¿Qué comando utilizas para ver todos los mensajes que se han registrado para el servicio `sshd`? ^ch13que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch13que-R10)**. ¿Qué procedimiento te permite hacer persistente el *journal* de systemd? ^ch13que-R10a

---

## Laboratorio de fin de capítulo

Ahora ya has aprendido a trabajar con el registro de eventos (*logging*) en Red Hat Enterprise Linux 10 y sabes cómo configurar `rsyslogd` y `journald`. Ya puedes completar el laboratorio de fin de capítulo para reforzar estas habilidades recién adquiridas.

## Laboratorio 13.1

1. Configura el *journal* para que sea persistente tras los reinicios del sistema.
2. Crea un archivo de configuración que escriba todos los mensajes con prioridad `info` en el archivo `/var/log/messages.info`.
3. Configura `logrotate` para que conserve 10 versiones antiguas de los archivos de registro.

---

[← Cap. 12](12%20-%20Programaci%C3%B3n%20de%20Tareas.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 14 →](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md)
