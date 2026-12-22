---
title: "Apéndice D: Clave de Respuestas de las Tablas de Memoria"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Apéndices"
type: "appendix"
tags:
  - rhcsa
  - rhel10
  - tablas-memoria
  - apendice
---

# Apéndice D: Clave de Respuestas de las Tablas de Memoria

[← Apéndice C](Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Apéndice E →](Ap%C3%A9ndice%20E%20-%20Plan%20de%20Estudio.md)

> [!tip] Tablas de memoria en blanco
> Practica rellenando primero estas tablas en [Apéndice C - Tablas de Memoria](Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md).

## Capítulo 2

**Tabla 2-2** Resumen de entrada estándar, salida estándar y error estándar

| Nombre | Destino predeterminado | Uso en redirección | Número de descriptor de archivo |
| --- | --- | --- | --- |
| STDIN | Teclado del equipo | `<` (igual que `0<`) | 0 |
| STDOUT | Monitor del equipo | `>` (igual que `1>`) | 1 |
| STDERR | Monitor del equipo | `2>` | 2 |

**Tabla 2-3** Redireccionadores comunes de Bash

| Redireccionador | Explicación |
| --- | --- |
| `>` (igual que `1>`) | Redirige STDOUT. Si la redirección es hacia un archivo, se sobrescribe el contenido actual de ese archivo. |
| `>>` (igual que `1>>`) | Redirige STDOUT en modo de anexado (*append*). Si la salida se escribe en un archivo, esta se añade al final de dicho archivo. |
| `2>` | Redirige STDERR. |
| `2>&1` | Redirige STDERR al mismo destino que STDOUT. Ten en cuenta que debe utilizarse junto con una redirección de salida normal, como en **`ls whuhiu > errout 2>&1`**. |
| `&>` | Igual que `2>&1`. |
| `<` (igual que `0<`) | Redirige STDIN. |

**Tabla 2-4** Comandos esenciales de **vim**

| Comando de vim | Explicación |
| --- | --- |
| Esc | Cambia del modo de inserción al modo de comandos. Pulsa esta tecla antes de escribir cualquier comando. |
| **`i, a`** | Cambia del modo de comandos al modo de inserción en la posición actual del cursor (**`i`**) o después de esta (**`a`**). |
| **`o`** | Abre una nueva línea debajo de la posición actual del cursor y pasa al modo de inserción. |
| **`:wq`** | Guarda el archivo actual y sale. |
| **`:q!`** | Sale del archivo sin aplicar ningún cambio. El signo **`!`** fuerza al comando a realizar su acción. Añade **`!`** solo si realmente sabes lo que estás haciendo. |
| **`:w archivo`** | Guarda el archivo actual con un nuevo nombre de archivo. |
| **`dd`** | Elimina la línea actual. |
| **`yy`** | Copia la línea actual. |
| **`p`** | Pega el contenido que se ha cortado o copiado en memoria. |
| **`v`** | Entra en modo visual, lo que te permite seleccionar un bloque de texto usando las teclas de flecha. Usa **`d`** para cortar la selección o **`y`** para copiarla. |
| **`u`** | Deshace el último comando. Repite tantas veces como sea necesario. |
| Ctrl-R | Rehace el último deshacer. (No puede repetirse más de una vez). |
| **`gg`** | Va a la primera línea del documento. |
| **`G`** | Va a la última línea del documento. |
| **`/texto`** | Busca *texto* desde la posición actual del cursor hacia adelante. |
| **`?texto`** | Busca *texto* desde la posición actual del cursor hacia atrás. |
| **`^`** | Va a la primera posición de la línea actual. |
| **`$`** | Va a la última posición de la línea actual. |
| **`!ls`** | Añade la salida de **`ls`** (o de cualquier otro comando) en el archivo actual. |
| **`:%s/antiguo/nuevo/g`** | Reemplaza todas las apariciones de *antiguo* por *nuevo*. |

## Capítulo 3

**Tabla 3-2** Resumen de FHS

| Directorio | Uso |
| --- | --- |
| `/`| Especifica el directorio raíz. Aquí es donde comienza el árbol del sistema de archivos. |
| `/boot` | Contiene todos los archivos y directorios necesarios para arrancar el *kernel* de Linux. |
| `/dev` | Contiene archivos de dispositivo que se utilizan para acceder a dispositivos físicos. Este directorio es esencial durante el arranque. |
| `/etc` | Contiene archivos de configuración utilizados por los programas y servicios de tu servidor. Este directorio es esencial durante el arranque. |
| `/home` | Se utiliza para los directorios personales (*home*) de los usuarios locales. |
| `/media`, `/mnt` | Contienen directorios que se utilizan para montar dispositivos en el árbol del sistema de archivos. |
| `/opt` | Se utiliza para paquetes opcionales que pueden instalarse en tu servidor. |
| `/proc` | Utilizado por el sistema de archivos `proc`. Es una estructura de sistema de archivos que da acceso a información del *kernel*. |
| `/root` | Especifica el directorio personal (*home*) del usuario `root`. |
| `/run` | Contiene información específica de procesos y usuarios creada desde el último arranque. |
| `/srv` | Puede utilizarse para datos de servicios como NFS, FTP y HTTP. |
| `/sys` | Se utiliza como interfaz hacia diferentes dispositivos de hardware gestionados por el *kernel* de Linux y procesos asociados. |
| `/tmp` | Contiene archivos temporales que pueden eliminarse sin previo aviso durante el arranque. |
| `/usr` | Contiene subdirectorios con archivos de programas, bibliotecas para estos archivos de programas y documentación sobre ellos. |
| `/var` | Contiene archivos cuyo tamaño puede cambiar dinámicamente, como archivos de registro (*logs*), buzones de correo y archivos de cola (*spool*). |

## Capítulo 4

**Tabla 4-2** Herramientas esenciales para gestionar el contenido de archivos de texto

| Comando | Explicación |
| --- | --- |
| **`less`** | Abre el archivo de texto en un paginador, lo que permite una lectura cómoda |
| **`cat`** | Vuelca el contenido del archivo de texto en la pantalla |
| **`head`** | Muestra las diez primeras líneas del archivo de texto |
| **`tail`** | Muestra las diez últimas líneas del archivo de texto |
| **`cut`** | Se utiliza para filtrar columnas o caracteres específicos de un archivo de texto |
| **`sort`** | Ordena el contenido de un archivo de texto |
| **`wc`** | Cuenta el número de líneas, palabras y caracteres de un archivo de texto |

**Tabla 4-3** Expresiones regulares más significativas

| Expresión regular | Uso |
| --- | --- |
| `^texto` | Coincide con la línea que comienza con el texto especificado. |
| `texto$` | Coincide con la línea que termina con el texto especificado. |
| `.` | Comodín. (Coincide con cualquier carácter único). |
| `[abc]` | Coincide con *a*, *b* o *c*. |
| `?` | Expresión regular extendida que coincide con cero o una aparición del carácter anterior. |
| `+` | Expresión regular extendida que coincide con una o más apariciones del carácter anterior. |
| `*` | Coincide con cero hasta un número infinito de apariciones del carácter anterior. |
| `\{2\}` | Coincide exactamente con dos apariciones del carácter anterior. |
| `\{1,3\}` | Coincide con un mínimo de una y un máximo de tres apariciones del carácter anterior. |
| `colou?r` | Coincide con cero o una aparición del carácter anterior. Esto hace que el carácter anterior sea opcional, por lo que en este ejemplo coincidiría tanto con *color* como con *colour*. |
| `(…)` | Se utiliza para agrupar varios caracteres de modo que la expresión regular pueda aplicarse al grupo. |

**Tabla 4-4** Opciones más útiles de **grep**

| Opción | Uso |
| --- | --- |
| **`-i`** | Coincide con letras mayúsculas y minúsculas (es decir, no distingue entre mayúsculas y minúsculas). |
| **`-v`** | Muestra solo las líneas que *no* contienen la expresión regular. |
| **`-r`** | Busca en archivos del directorio actual y de todos los subdirectorios. |
| **`-e`** | Busca líneas que coincidan con más de una expresión regular. Usa **`-e`** antes de cada expresión regular que quieras utilizar. |
| **`-E`** | Interpreta el patrón de búsqueda como una expresión regular extendida. |
| **`-A <número>`** | Muestra `<número>` de líneas después de la expresión regular coincidente. |
| **`-B <número>`** | Muestra `<número>` de líneas antes de la expresión regular coincidente. |

## Capítulo 5

**Tabla 5-2** Opciones comunes de **ssh**

| Opción | Uso |
| --- | --- |
| **`-v`** | Modo detallado (*verbose*); muestra en detalle lo que ocurre mientras se establece la conexión |
| **`-i`** | Especifica la clave privada SSH que se va a utilizar |
| **`-p <PUERTO>`** | Se utiliza para conectarse a un servicio SSH que no está escuchando en el puerto predeterminado 22 |

**Tabla 5-3** Opciones comunes de **rsync**

| Opción | Uso |
| --- | --- |
| **`-r`** | Sincroniza todo el árbol de directorios |
| **`-l`** | Copia los *symbolic links* como *symbolic links* |
| **`-p`** | Conserva los permisos |
| **`-n`** | Realiza únicamente una ejecución de prueba (*dry run*), sin sincronizar nada realmente |
| **`-a`** | Utiliza el modo archivo (*archive mode*), asegurando así que se sincronicen árboles completos de subdirectorios y todas las propiedades de los archivos |
| **`-A`** | Utiliza el modo archivo y, además, sincroniza las ACL |
| **`-X`** | Sincroniza también el *context* de SELinux |

## Capítulo 6

**Tabla 6-2** Métodos para ejecutar tareas con permisos elevados

| Método | Descripción |
| --- | --- |
| **`su`** | Abre una *subshell* como otro usuario, con la ventaja de que los comandos se ejecutan como `root` únicamente dentro de esa *subshell* |
| **`sudo`** | Permite a los usuarios autorizados trabajar con privilegios de administrador. Puede configurarse de forma avanzada para permitir el acceso únicamente a tareas específicas |
| PolicyKit | Permite configurar utilidades gráficas para que se ejecuten con privilegios administrativos |

## Capítulo 7

**Tabla 7-2** Uso de permisos de lectura, escritura y ejecución

| Permiso | Aplicado a archivos | Aplicado a directorios |
| --- | --- | --- |
| Lectura | Ver el contenido del archivo | Listar el contenido del directorio |
| Escritura | Modificar el contenido de un archivo | Crear y eliminar archivos |
| Ejecución | Ejecutar un archivo de programa | Entrar en el directorio |

**Tabla 7-3** Representación numérica de los permisos

| Permiso | Representación numérica |
| --- | --- |
| Lectura | 4 |
| Escritura | 2 |
| Ejecución | 1 |

**Tabla 7-4** Trabajo con SUID, SGID y Sticky Bit

| Permiso | Valor numérico | Valor relativo | En archivos | En directorios |
| --- | --- | --- | --- | --- |
| SUID | 4 | `u+s` | El usuario ejecuta el archivo con los permisos del propietario del archivo. | Sin significado. |
| SGID | 2 | `g+s` | El usuario ejecuta el archivo con los permisos del grupo propietario. | Los archivos creados en el directorio obtienen el mismo grupo propietario. |
| Sticky bit | 1 | `+t` | Sin significado. | Impide que los usuarios eliminen archivos de otros usuarios. |

**Tabla 7-5** Valores de **umask** y su resultado

| Valor | Aplicado a archivos | Aplicado a directorios |
| --- | --- | --- |
| 0 | Lectura y escritura | Todo |
| 1 | Lectura y escritura | Lectura y escritura |
| 2 | Lectura | Lectura y ejecución |
| 3 | Lectura | Lectura |
| 4 | Escritura | Escritura y ejecución |
| 5 | Escritura | Escritura |
| 6 | Nada | Ejecución |
| 7 | Nada | Nada |

## Capítulo 8

**Tabla 8-2** Resumen de conversión binario-decimal

| Valor binario | Valor decimal |
| --- | --- |
| 00000000 | 0 |
| 00100000 | 32 |
| 01000000 | 64 |
| 01100000 | 96 |
| 10000000 | 128 |
| 10100000 | 160 |
| 11000000 | 192 |
| 11100000 | 224 |

## Capítulo 9

**Tabla 9-2** Opciones clave en archivos .repo

| Opción | Explicación |
| --- | --- |
| `[label]` | Contiene la etiqueta utilizada como identificador en el archivo de repositorio. |
| `name=` | Opción obligatoria que especifica el nombre del repositorio. |
| `mirrorlist=` | Parámetro opcional que hace referencia a una URL donde puede obtenerse información sobre servidores réplica (*mirror*) para este servidor. Normalmente se utiliza solo para grandes repositorios en línea. |
| `baseurl=` | Opción obligatoria que hace referencia a la URL base donde se encuentran los paquetes RPM. |
| `gpgcheck=` | Se establece en `1` si debe realizarse una comprobación de integridad GNU Privacy Guard (GPG) sobre los paquetes. Si se establece en `1`, se requiere una clave GPG. |
| `gpgkey=` | Especifica la ubicación de la clave GPG que se utiliza para comprobar la integridad de los paquetes. |

**Tabla 9-3** Tareas comunes de **dnf**

| Tarea | Explicación |
| --- | --- |
| **`search`** | Busca paquetes por una cadena que aparezca en el nombre del paquete o en el resumen. |
| **`search all`** | Busca paquetes por una cadena que aparezca en el nombre del paquete, el resumen o la descripción. |
| [**what**]`provides */name` | Realiza una búsqueda profunda en el paquete para localizar archivos específicos dentro del paquete. |
| **`info`** | Proporciona más información sobre el paquete. |
| **`install`** | Instala el paquete. |
| **`remove`** | Elimina el paquete. |
| **`list`** [**`all`** \| **`installed`**] | Lista todos los paquetes o los paquetes instalados. |
| **`group list`** | Lista los grupos de paquetes. |
| **`group install`** | Instala todos los paquetes de un grupo. |
| **`update`** | Actualiza los paquetes especificados. |
| **`clean all`** | Elimina todos los metadatos almacenados. |

**Tabla 9-4** Comandos comunes de consulta RPM

| Comando | Descripción |
| --- | --- |
| **`rpm -qf`** | Utiliza un nombre de archivo como argumento para encontrar el paquete RPM específico al que pertenece un archivo. |
| **`rpm -ql`** | Utiliza la base de datos RPM para proporcionar una lista de los archivos incluidos en el paquete RPM. |
| **`rpm -qi`** | Utiliza la base de datos RPM para proporcionar información del paquete (equivalente a **`yum info`**). |
| **`rpm -qd`** | Utiliza la base de datos RPM para mostrar toda la documentación disponible en el paquete. |
| **`rpm -qc`** | Utiliza la base de datos RPM para mostrar todos los archivos de configuración disponibles en el paquete. |
| **`rpm -q --scripts`** | Utiliza la base de datos RPM para mostrar los scripts que se utilizan en el paquete. Esto es especialmente útil si se combina con la opción **`-p`**. |
| `rpm -qp <paquete>` | La opción **`-p`** se utiliza con todas las opciones listadas anteriormente para consultar archivos de paquete RPM individuales en lugar de la base de datos de paquetes RPM. Usar esta opción antes de la instalación te ayuda a averiguar qué contiene realmente el paquete antes de instalarlo. |
| **`rpm -qR`** | Muestra las dependencias de un paquete específico. Añade la opción **`p`** para hacer esto sobre un archivo de paquete. |
| **`rpm -V`** | Muestra qué partes de un paquete específico han cambiado desde la instalación. |
| **`rpm -Va`** | Verifica todos los paquetes instalados y muestra qué partes del paquete han cambiado desde la instalación. Es una forma fácil y práctica de realizar una comprobación de integridad de paquetes. |
| **`rpm -qa`** | Lista todos los paquetes que están instalados en este servidor. |

**Tabla 9-5** Comandos comunes de Flatpak

| Comando | Descripción |
| --- | --- |
| **`flatpak remote-add`** | Añade un repositorio remoto (*remote*) a la configuración del usuario actual. |
| **`flatpak remotes`** | Lista los repositorios remotos disponibles para el usuario actual. |
| **`flatpak remote-ls --app`** | Muestra las aplicaciones en los repositorios remotos configurados para este usuario. |
| **`flatpak search`** | Busca aplicaciones en los repositorios remotos configurados actualmente. |
| **`flatpak install`** | Instala una aplicación desde los repositorios remotos configurados. |
| **`flatpak list`** | Muestra las aplicaciones instaladas actualmente. |
| **`flatpak info`** | Solicita información sobre aplicaciones instaladas actualmente. |
| **`flatpak update`** | Actualiza una aplicación Flatpak. |

## Capítulo 10

**Tabla 10-2** Resumen de gestión de trabajos

| Comando | Uso |
| --- | --- |
| **`&`** (usado al final de una línea de comandos) | Inicia el comando inmediatamente en segundo plano. |
| Ctrl-Z | Detiene temporalmente el trabajo para poder gestionarlo. Por ejemplo, puede pasarse a segundo plano. |
| Ctrl-D | Envía el carácter EOF al trabajo actual para indicar que debe dejar de esperar más entrada. |
| Ctrl-C | Puede utilizarse para cancelar el trabajo interactivo actual. |
| **`bg`** | Continúa en segundo plano el trabajo que acaba de pausarse usando `Ctrl-Z`. |
| **`fg`** | Trae de vuelta a primer plano el último trabajo que se pasó a ejecución en segundo plano. |
| **`jobs`** | Muestra qué trabajos se están ejecutando actualmente desde esta *shell*. Muestra números de trabajo que pueden usarse como argumento para los comandos **`bg`** y **`fg`**. |

**Tabla 10-3** Resumen de estados de procesos en Linux

| Estado | Significado |
| --- | --- |
| Running (R) | El proceso está actualmente activo y usando tiempo de CPU, o en la cola de procesos ejecutables esperando recibir atención. |
| Sleeping (S) | El proceso está esperando a que se complete un evento. |
| Uninterruptible sleep (D) | El proceso está en un estado de espera que no puede detenerse. Esto suele ocurrir mientras un proceso espera una operación de E/S (*I/O*). |
| Stopped (T) | El proceso se ha detenido, lo que normalmente ocurre con un proceso interactivo de *shell* usando la combinación de teclas `Ctrl-Z`. |
| Zombie (Z) | El proceso se ha detenido pero no pudo ser eliminado por su proceso padre, lo que lo ha dejado en un estado no gestionable. |

**Tabla 10-4** Resumen de perfiles de **tuned**

| Perfil | Uso |
| --- | --- |
| **`balanced`** | El mejor compromiso entre consumo energético y rendimiento |
| **`desktop`** | Basado en el perfil `balanced`, pero ajustado para una mejor respuesta en aplicaciones interactivas |
| **`latency-performance`** | Ajustado para obtener el máximo rendimiento (*throughput*) |
| **`network-latency`** | Basado en `latency-performance`, pero con opciones adicionales para reducir la latencia de red |
| **`network-throughput`** | Basado en `throughput-performance`, optimiza CPUs antiguas para transmisión de contenido (*streaming*) |
| **`powersave`** | Ajusta para el máximo ahorro de energía. Úsalo si estás utilizando una máquina virtual RHEL en tu portátil y quieres que la batería dure más |
| **`throughput-performance`** | Ajusta para obtener el máximo rendimiento (*throughput*) |
| **`virtual-guest`** | Optimiza Linux para ejecutarse como máquina virtual |
| **`virtual-host`** | Optimiza Linux para utilizarse como host KVM |

## Capítulo 11

**Tabla 11-2** Resumen de estados de systemd

| Estado | Descripción |
| --- | --- |
| Loaded | El archivo de *unit* se ha procesado y la *unit* está activa. |
| Active(running) | La *unit* se está ejecutando con uno o más procesos activos. |
| Active(exited) | La *unit* ha completado con éxito una ejecución única. |
| Active(waiting) | La *unit* se está ejecutando y esperando un evento. |
| Inactive(dead) | La *unit* no se está ejecutando. |
| Enabled | La *unit* se iniciará durante el arranque. |
| Disabled | La *unit* no se iniciará durante el arranque. |
| Static | La *unit* no puede habilitarse, pero otra *unit* puede iniciarla automáticamente. |

**Tabla 11-3** Comandos de resumen de *units* con **systemctl**

| Comando | Descripción |
| --- | --- |
| **`systemctl -t service`** | Muestra solo *units* de tipo servicio |
| **`systemctl list-units -t service`** | Muestra todas las *units* de servicio activas (mismo resultado que el comando anterior) |
| **`systemctl list-units -t service --all`** | Muestra *units* de servicio inactivas además de las *units* de servicio activas |
| **`systemctl --failed -t service`** | Muestra todos los servicios que han fallado |
| **`systemctl status -l some.service`** | Muestra información detallada de estado sobre servicios específicos |

## Capítulo 13

**Tabla 13-2** Resumen de archivos de registro (*log*) del sistema

| Archivo de registro | Explicación |
| --- | --- |
| `/var/log/messages` | Es el archivo de registro más utilizado; es el archivo de registro genérico donde se escribe la mayoría de los mensajes. |
| `/var/log/dmesg` | Contiene mensajes de registro del *kernel*. |
| `/var/log/secure` | Contiene mensajes relacionados con la autenticación. Consulta aquí para ver qué errores de autenticación se han producido en un servidor. |
| `/var/log/boot.log` | Contiene mensajes relacionados con el inicio del sistema. |
| `/var/log/audit/audit.log` | Contiene mensajes de auditoría. SELinux escribe en este archivo. |
| `/var/log/maillog` | Contiene mensajes relacionados con el correo. |
| `/var/log/httpd/` | Contiene archivos de registro escritos por el servidor web Apache (si está instalado). Ten en cuenta que Apache escribe mensajes en estos archivos directamente y no a través de `rsyslog`. |

**Tabla 13-4** Facilidades (*facilities*) de rsyslogd

| Facilidad | Usada por |
| --- | --- |
| `auth` / `authpriv` | Mensajes relacionados con la autenticación. |
| `cron` | Mensajes generados por el servicio **`crond`**. |
| `daemon` | Facilidad genérica que puede usarse para *daemons* no especificados. |
| `kern` | Mensajes del *kernel*. |
| `lpr` | Mensajes generados mediante el sistema de impresión heredado `lpd`. |
| `mail` | Mensajes relacionados con el correo electrónico. |
| `mark` | Facilidad especial que puede usarse para escribir una marca periódicamente. |
| `news` | Mensajes generados por el sistema de noticias NNTP. |
| `security` | Igual que `auth`/`authpriv`. Ya no debería utilizarse. |
| `syslog` | Mensajes generados por el sistema `syslog`. |
| `user` | Mensajes generados en el espacio de usuario. |
| `uucp` | Mensajes generados por el sistema heredado UUCP. |
| `local0-7` | Mensajes generados por servicios configurados mediante cualquiera de las facilidades `local0` a `local7`. |

**Tabla 13-5** Prioridades de rsyslogd

| Prioridad | Descripción |
| --- | --- |
| `debug` | Mensajes de depuración que proporcionan tanta información como sea posible sobre el funcionamiento del servicio. |
| `info` | Mensajes informativos sobre el funcionamiento normal del servicio. |
| `notice` | Mensajes informativos sobre elementos que podrían convertirse en un problema más adelante. |
| `warning` (`warn`) | Algo es subóptimo, pero todavía no hay un error real. |
| `err` (`error`) | Se ha producido un error no crítico. |
| `crit` | Se ha producido un error crítico. |
| `alert` | Mensaje utilizado cuando la disponibilidad del servicio está a punto de interrumpirse. |
| `emerg` (`panic`) | Mensaje generado cuando la disponibilidad del servicio se ha interrumpido. |

## Capítulo 14

**Tabla 14-3** Tipos comunes de dispositivos de disco

| Nombre del dispositivo | Descripción |
| --- | --- |
| `/dev/sda` | Disco duro que utiliza el controlador SCSI. Se emplea para dispositivos de disco SCSI y SATA. Es habitual en servidores físicos, pero también en máquinas virtuales VMware. |
| `/dev/nvme0n1` | El primer disco duro en una interfaz NVM Express (NVMe). NVMe es un método de nivel empresarial para direccionar dispositivos SSD avanzados. Observa al final del nombre del dispositivo que, en este caso, el primer disco se denomina *n1* en lugar de *a* (como es habitual en los demás tipos). |
| `/dev/hda` | Tipo de dispositivo de disco IDE (heredado). Rara vez verás este tipo de dispositivo en equipos modernos. |
| `/dev/vda` | Disco en una máquina virtual KVM que utiliza el controlador de disco virtio. Es el tipo de dispositivo de disco habitual en máquinas virtuales KVM. |
| `/dev/xvda` | Disco en una máquina virtual Xen que utiliza el controlador de disco virtual Xen. Se observa al instalar RHEL como máquina virtual en virtualización Xen. RHEL 10 no puede utilizarse como hipervisor Xen, pero podrías ver máquinas virtuales RHEL sobre el hipervisor Xen utilizando estos tipos de disco. |

**Tabla 14-4** Visión general de sistemas de archivos

| Sistema de archivos | Descripción |
| --- | --- |
| XFS | Sistema de archivos predeterminado en RHEL 10. |
| Ext4 | Sistema de archivos predeterminado en versiones anteriores de RHEL; sigue disponible y soportado en RHEL 10. |
| Ext3 | Versión anterior a Ext4. En RHEL 10 ya no es necesario utilizar Ext3. |
| Ext2 | Sistema de archivos muy básico desarrollado a principios de la década de 1990. Ya no es necesario utilizar este sistema de archivos en RHEL 10. |
| BtrFS | Sistema de archivos relativamente reciente que no está soportado en RHEL 10. |
| NTFS | Sistema de archivos compatible con Windows que no está soportado en RHEL 10. |
| VFAT | Sistema de archivos que ofrece compatibilidad con Windows y macOS y es el equivalente funcional del sistema de archivos FAT32. Resulta útil en unidades flash USB para intercambiar datos con otros equipos, pero no en los discos duros de un servidor. |

**Tabla 14-5** Campos de `/etc/fstab`

| Campo | Descripción |
| --- | --- |
| Dispositivo | El dispositivo que debe montarse. Puede utilizarse un nombre de dispositivo, un UUID o una etiqueta (*label*). |
| *Mount Point* | El directorio o interfaz del *kernel* donde debe montarse el dispositivo. |
| Sistema de archivos | El tipo de sistema de archivos. |
| Opciones de montaje | Opciones de montaje. |
| Soporte de *dump* | Usa `1` para habilitar el soporte de copias de seguridad mediante la utilidad **`dump`**. Esto puede ser necesario para algunas soluciones de respaldo. |
| Comprobación automática | Este campo especifica si el sistema de archivos debe comprobarse automáticamente durante el arranque. Usa `0` para deshabilitar la comprobación automática, `1` si se trata del sistema de archivos raíz y debe comprobarse automáticamente, y `2` para el resto de los sistemas de archivos que requieran comprobación automática al arrancar. Los sistemas de archivos de red deben tener esta opción establecida en `0`. |

**Tabla 14-6** Opciones de montaje comunes

| Opción | Uso |
| --- | --- |
| **`auto` / `noauto`** | Monta o no monta el sistema de archivos automáticamente. |
| **`ro`** | Monta el sistema de archivos en modo de solo lectura. |
| **`atime` / `noatime`** | Deshabilita o habilita las modificaciones de la hora de acceso. |
| **`noexec` / `exec`** | Deniega o permite la ejecución de archivos de programa desde el sistema de archivos. |

## Capítulo 15

**Tabla 15-2** Comandos esenciales de gestión de LVM

| Comando | Explicación |
| --- | --- |
| **`pvcreate`** | Crea *Physical Volumes* |
| **`pvs`** | Muestra un resumen de los *Physical Volumes* disponibles |
| **`pvdisplay`** | Muestra una lista de los *Physical Volumes* y sus propiedades |
| **`pvremove`** | Elimina la firma de *Physical Volume* de un dispositivo de bloques |
| **`vgcreate`** | Crea *Volume Groups* |
| **`vgs`** | Muestra un resumen de los *Volume Groups* disponibles |
| **`vgdisplay`** | Muestra una lista detallada de los *Volume Groups* y sus propiedades |
| **`vgremove`** | Elimina un *Volume Group* |
| **`lvcreate`** | Crea *Logical Volumes* |
| **`lvs`** | Muestra un resumen de todos los *Logical Volumes* disponibles |
| **`lvdisplay`** | Muestra una lista detallada de los *Logical Volumes* disponibles y sus propiedades |
| **`lvremove`** | Elimina un *Logical Volume* |

## Capítulo 16

**Tabla 16-2** Visión general de la gestión de módulos del *kernel* Linux

| Comando | Uso |
| --- | --- |
| **`lsmod`** | Lista los módulos del *kernel* cargados actualmente |
| **`modinfo`** | Muestra información sobre módulos del *kernel* |
| **`modprobe`** | Carga módulos del *kernel*, incluidas todas sus dependencias |
| **`modprobe -r`** | Descarga módulos del *kernel*, teniendo en cuenta las dependencias entre módulos del *kernel* |

## Capítulo 18

**Tabla 18-2** Visión general de la configuración y resolución de problemas de las fases de arranque

| Fase de arranque | Cómo configurarla | Cómo solucionarla |
| --- | --- | --- |
| POST | Configuración de hardware (`F2`, `Esc`, `F10` u otra tecla). | Reemplazar el hardware. |
| Selección del dispositivo de arranque | Configuración de BIOS/UEFI o menú de arranque del hardware. | Reemplazar el hardware o utilizar un sistema de rescate. |
| Carga del *bootloader* | **`grub2-install`** y ediciones en `/etc/defaults/grub`. | Utilizar el prompt de arranque de GRUB y editar `/etc/defaults/grub`, seguido de **`grub2-mkconfig`**. |
| Carga del *kernel* | Ediciones en la configuración de GRUB y `/etc/ dracut.conf`. | Utilizar el prompt de arranque de GRUB y editar `/etc/defaults/grub`, seguido de **`grub2-mkconfig`**. |
| Inicio de `/sbin/init` | Compilado dentro de *initramfs*. | Utilizar el argumento de arranque del *kernel* **`init=`** o el argumento de arranque del *kernel* **`rd.break`**. |
| Procesamiento de `initrd.target` | Compilado dentro de *initramfs*. | Utilizar el comando **`dracut`**. (Rara vez tendrás que resolver problemas aquí). |
| Cambio al sistema de archivos raíz | Ediciones en el archivo `/etc/fstab`. | Aplicar ediciones al archivo `/etc/fstab`. |
| Ejecución del *target* predeterminado | Utilizar **`systemctl set-default`** para crear el *symbolic link* `/etc/systemd/system/default.target`. | Iniciar `emergency.target` o `rescue.target` como argumento de arranque del *kernel*. |

## Capítulo 20

**Tabla 20-2** Opciones de configuración más útiles de `sshd`

| Opción | Uso |
| --- | --- |
| `Port` | Define el puerto TCP de escucha. |
| `PermitRootLogin` | Indica si se permite o se prohíbe el inicio de sesión como `root`. |
| `MaxAuthTries` | Especifica el número máximo de intentos de autenticación. Tras alcanzar la mitad de este número, los fallos se registran en `syslog`. |
| `MaxSessions` | Indica el número máximo de sesiones que pueden estar abiertas desde una misma dirección IP. |
| `AllowUsers` | Especifica una lista separada por espacios de usuarios a los que se les permite conectarse al servidor. |
| `PasswordAuthentication` | Especifica si se permite la autenticación por contraseña. Esta opción está habilitada por defecto. |
| `TCPKeepAlive` | Especifica si se deben limpiar o no las conexiones TCP inactivas. |
| `ClientAliveInterval` | Especifica el intervalo, en segundos, con el que se envían paquetes al cliente para comprobar si sigue activo. |
| `ClientAliveCountMax` | Especifica el número de paquetes de comprobación de actividad del cliente que deben enviarse. |
| `UseDNS` | Si está activada, utiliza la resolución de nombres DNS para asociar las direcciones IP entrantes con nombres. |
| `ServerAliveInterval` | Especifica el intervalo, en segundos, con el que un cliente envía un paquete al servidor para mantener vivas las conexiones. |
| `ServerAliveCountMax` | Especifica el número máximo de paquetes que un cliente envía a un servidor para mantener vivas las conexiones. |

## Capítulo 22

**Tabla 22-2** Elementos principales de SELinux

| Elemento | Uso |
| --- | --- |
| Política (*Policy*) | Conjunto de reglas que definen qué origen tiene acceso a qué destino. |
| Dominio de origen (*Source domain*) | El objeto que intenta acceder a un destino. Normalmente un usuario o un proceso. |
| Dominio de destino (*Target domain*) | El recurso al que intenta acceder un dominio de origen. Normalmente un archivo o un puerto. |
| *Context* | Etiqueta de seguridad utilizada para categorizar objetos en SELinux. |
| Regla (*Rule*) | Parte específica de la política que determina qué permisos de acceso tiene un dominio de origen sobre un dominio de destino. |
| Etiqueta (*label*) | También denominada etiqueta de contexto (*context label*), definida para determinar qué dominio de origen tiene acceso a qué dominio de destino. |

## Capítulo 23

**Tabla 23-2** Zonas predeterminadas de Firewalld

| Nombre de zona | Configuración predeterminada |
| --- | --- |
| `block` | Las conexiones de red entrantes se rechazan con un mensaje `icmp-host-prohibited`. Solo se permiten las conexiones de red iniciadas desde este sistema. |
| `dmz` | Para equipos en la zona desmilitarizada. Solo se aceptan conexiones entrantes seleccionadas y se permite un acceso limitado a la red interna. |
| `drop` | Se descarta cualquier paquete entrante sin enviar respuesta. |
| `external` | Para redes externas con *masquerading* (Network Address Translation [NAT]) habilitado, utilizado especialmente en *routers*. Solo se aceptan conexiones entrantes seleccionadas. |
| `home` | Para redes domésticas. Se confía en la mayoría de los equipos de la misma red y solo se aceptan conexiones entrantes seleccionadas. |
| `internal` | Para redes internas. Se confía en la mayoría de los equipos de la misma red y solo se aceptan conexiones entrantes seleccionadas. |
| `public` | Para áreas públicas. No se confía en los demás equipos de la misma red y se aceptan conexiones limitadas. Es la zona predeterminada para todas las interfaces de red recién creadas. |
| `trusted` | Se aceptan todas las conexiones de red. |
| `work` | Para entornos laborales. Se confía en la mayoría de los equipos de la misma red y solo se aceptan conexiones entrantes seleccionadas. |

**Tabla 23-3** Opciones comunes de **`firewall-cmd`**

| Opción de `firewall-cmd` | Explicación |
| --- | --- |
| **`--get-zones`** | Lista todas las zonas disponibles |
| **`--get-default-zone`** | Muestra la zona establecida actualmente como predeterminada |
| `--set-default-zone=<*ZONE*>` | Cambia la zona predeterminada |
| **`--get-services`** | Muestra todos los servicios disponibles |
| **`--list-services`** | Muestra los servicios actualmente en uso |
| `--add-service=<*service-name*> [--zone=<*ZONE*>]` | Añade un servicio a la zona predeterminada actual o a la zona especificada |
| `--remove-service=<*service-name*>` | Elimina un servicio de la configuración |
| **`--list-all-zones`** | Muestra la configuración de todas las zonas |
| `--add-port=<port/protocol> [--zone=<*ZONE*>]` | Añade un puerto y protocolo |
| `--remove-port=<port/protocol> [--zone=<*ZONE*>]` | Elimina un puerto de la configuración |
| `--add-interface=<*INTERFACE*> [--zone=<*ZONE*>]` | Añade una interfaz a la zona predeterminada o a una zona específica indicada |
| `--remove-interface=<*INTERFACE*> [--zone=<*ZONE*>]` | Elimina una interfaz de una zona específica |
| `--add-source=<*ipaddress/netmask*> [--zone=<*ZONE*>]` | Añade una dirección IP específica |
| `--remove-source=<*ipaddress/netmask*> [--zone=<*ZONE*>]` | Elimina una dirección IP de la configuración |
| **`--permanent`** | Escribe la configuración en disco y no en tiempo de ejecución (*runtime*) |
| **`--runtime-to-permanent`** | Añade la configuración actual de tiempo de ejecución (*runtime*) a la configuración permanente |
| **`--reload`** | Recarga la configuración almacenada en disco |

## Capítulo 25

**Tabla 25-2** Comprensión del tiempo en Linux

| Concepto | Explicación |
| --- | --- |
| Reloj de hardware | El reloj de hardware que reside en la placa principal de un sistema informático |
| Reloj en tiempo real (*Real-time clock*) | Igual que el reloj de hardware |
| Hora del sistema | La hora mantenida por el sistema operativo |
| Reloj de software | Similar a la hora del sistema |
| Tiempo Universal Coordinado (UTC) | Una hora estándar mundial |
| Horario de verano (*Daylight saving time*) | Cálculo realizado para cambiar la hora automáticamente cuando se producen cambios de horario de verano (DST) |
| Hora local | La hora que corresponde a la zona horaria actual |

**Tabla 25-3** Comandos relacionados con la gestión del tiempo en RHEL 10

| Comando | Descripción breve |
| --- | --- |
| **`date`** | Gestiona la hora local |
| **`hwclock`** | Gestiona la hora del hardware |
| **`timedatectl`** | Desarrollado para gestionar todos los aspectos del tiempo en RHEL 7 y posteriores |

**Tabla 25-4** Visión general del comando **`timedatectl`**

| Comando | Explicación |
| --- | --- |
| **`status`** | Muestra la configuración horaria actual |
| **`set-time TIME`** | Establece la hora actual |
| **`set-timezone ZONE`** | Establece la zona horaria actual |
| **`list-timezone`** | Muestra una lista de todas las zonas horarias |
| **`set-local-rtc [0\|1]`** | Controla si el RTC (reloj de hardware) está en hora local |
| **`set-ntp [0\|1]`** | Controla si NTP está habilitado |

---

[← Apéndice C](Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Apéndice E →](Ap%C3%A9ndice%20E%20-%20Plan%20de%20Estudio.md)
