---
title: "Apéndice C: Tablas de Memoria"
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

# Apéndice C: Tablas de Memoria

[← Apéndice A](Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Apéndice D →](Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)

> [!tip] Clave de respuestas
> Comprueba tus tablas de memoria completadas con el [Apéndice D - Clave de respuestas de las tablas de memoria](Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md).

## Capítulo 2

**Tabla 2-2** Descripción general de entrada, salida y error estándar

| Nombre | Destino predeterminado | Uso en redirección | Número de descriptor de archivo |
| --- | --- | --- | --- |
|  | Teclado de la computadora | < (igual que 0<) | 0 |
|  | Monitor de la computadora | > (igual que 1>) | 1 |
| STDERR |  | 2> | 2 |

**Tabla 2-3** Redireccionadores comunes de Bash

| Redireccionador | Explicación |
| --- | --- |
| (igual que 1>) | Redirige STDOUT. Si la redirección es a un archivo, el contenido actual de ese archivo se sobrescribe. |
| (igual que 1>>) | Redirige STDOUT en modo de adición (*append*). Si la salida se escribe en un archivo, la salida se añade al final de ese archivo. |
|  | Redirige STDERR. |
|  | Redirige STDERR al mismo destino que STDOUT. Ten en cuenta que esto debe usarse en combinación con una redirección de salida normal, como en **`ls whuhiu > errout 2>&1`**. |
| &> |  |
| (igual que 0<) | Redirige STDIN. |

**Tabla 2-4** Comandos esenciales de **vim**

| Comando de vim | Explicación |
| --- | --- |
|  | Cambia del modo de inserción al modo de comandos. Pulsa esta tecla antes de escribir cualquier comando. |
|  | Cambia del modo de comandos al modo de inserción en la posición actual del cursor (**i**) o después de ella (**a**). |
|  | Abre una línea nueva debajo de la posición actual del cursor y entra en modo de inserción. |
|  | Guarda el archivo actual y sale. |
|  | Sale del archivo sin aplicar ningún cambio. El símbolo `!` fuerza al comando a realizar su tarea. Añade el `!` solo si sabes realmente lo que estás haciendo. |
|  | Guarda el archivo actual con un nombre de archivo nuevo. |
|  | Elimina la línea actual y coloca el contenido de la línea eliminada en memoria. |
|  | Copia la línea actual. |
|  | Pega el contenido que se ha cortado o copiado en memoria. |
|  | Entra en modo visual, lo que te permite seleccionar un bloque de texto usando las teclas de flecha. Usa **`d`** para cortar la selección o **`y`** para copiarla. |
|  | Deshace el último comando. Repite tantas veces como sea necesario. |
|  | Rehace la última acción deshecha. (No se puede repetir más de una vez). |
|  | Va a la primera línea del documento. |
|  | Va a la última línea del documento. |
|  | Busca *text* desde la posición actual del cursor hacia adelante. |
|  | Busca *text* desde la posición actual del cursor hacia atrás. |
|  | Va a la primera posición de la línea actual. |
|  | Va a la última posición de la línea actual. |
|  | Añade la salida de **`ls`** (o cualquier otro comando) en el archivo actual. |
|  | Reemplaza todas las ocurrencias de *old* por *new*. |

## Capítulo 3

**Tabla 3-2** Descripción general del FHS

| Directorio | Uso |
| --- | --- |
| / |  |
| /boot |  |
| /dev |  |
| /etc |  |
| /home |  |
| /media, /mnt |  |
| /opt |  |
| /proc |  |
| /root |  |
| /run |  |
| /srv |  |
| /sys |  |
| /tmp |  |
| /usr |  |
| /var |  |

## Capítulo 4

**Tabla 4-2** Herramientas esenciales para gestionar el contenido de archivos de texto

| Comando | Explicación |
| --- | --- |
|  | Abre el archivo de texto en un paginador, lo que permite una lectura fácil |
|  | Vuelca el contenido del archivo de texto en la pantalla |
|  | Muestra el principio del archivo de texto |
|  | Muestra el final del archivo de texto |
|  | Se usa para filtrar columnas o caracteres específicos de un archivo de texto |
|  | Ordena el contenido de un archivo de texto |
|  | Cuenta el número de líneas, palabras y caracteres de un archivo de texto |

**Tabla 4-3** Expresiones regulares más significativas

| Expresión regular | Uso |
| --- | --- |
|  | Coincide con la línea que empieza por el texto especificado. |
|  | Coincide con la línea que termina con el texto especificado. |
|  | Comodín. (Coincide con cualquier carácter individual). |
|  | Coincide con *a, b* o *c*. |
|  | Expresión regular extendida que coincide con cero o una aparición del carácter precedente. |
|  | Expresión regular extendida que coincide con una o más apariciones del carácter precedente. |
|  | Coincide con cero hasta un número infinito de apariciones del carácter anterior. |
|  | Coincide exactamente con dos apariciones del carácter anterior. |
|  | Coincide con un mínimo de una y un máximo de tres apariciones del carácter anterior. |
|  | Coincide con cero o una aparición del carácter anterior. Esto hace que el carácter anterior sea opcional, lo que en este ejemplo coincidiría tanto con *color* como con *colour*. |
|  | Se usa para agrupar múltiples caracteres de modo que la expresión regular pueda aplicarse al grupo. |

**Tabla 4-4** Opciones más útiles de **grep**

| Opción | Uso |
| --- | --- |
|  | Coincide con letras mayúsculas y minúsculas (es decir, no distingue entre mayúsculas y minúsculas). |
|  | Muestra solo las líneas que *no* contienen la expresión regular. |
|  | Busca en archivos del directorio actual y de todos los subdirectorios. |
|  | Busca líneas que coincidan con más de una expresión regular. Usa **`-e`** antes de cada expresión regular que quieras utilizar. |
|  | Interpreta el patrón de búsqueda como una expresión regular extendida. |
|  | Muestra `<número>` líneas después de la expresión regular coincidente. |
|  | Muestra `<número>` líneas antes de la expresión regular coincidente. |

## Capítulo 5

**Tabla 5-2** Opciones comunes de **ssh**

| Opción | Uso |
| --- | --- |
|  | Modo detallado (*verbose*); muestra en detalle lo que está ocurriendo mientras se establece la conexión |
| **`-i`** |  |
|  | Se usa para conectarse a un servicio SSH que no está escuchando en el puerto predeterminado 22 |

**Tabla 5-3** Opciones comunes de **rsync**

| Opción | Uso |
| --- | --- |
|  | Sincroniza todo el árbol de directorios |
|  | Copia los *symbolic links* como *symbolic links* |
|  | Preserva los permisos |
|  | Realiza solo una ejecución de prueba (*dry run*), sin sincronizar nada realmente |
|  | Usa el modo archivo (*archive*), asegurando así que se sincronicen árboles completos de subdirectorios y todas las propiedades de los archivos |
|  | Usa el modo archivo (*archive*) y, además, sincroniza las ACL |
|  | Sincroniza también el *context* de SELinux |

## Capítulo 6

**Tabla 6-2** Métodos para ejecutar tareas con permisos elevados

| Método | Descripción |
| --- | --- |
|  | Abre una *subshell* como un usuario diferente, con la ventaja de que los comandos se ejecutan como root solo en la *subshell* |
|  | Permite a usuarios autorizados trabajar con privilegios de administrador. Se puede configurar de forma sofisticada para permitir el acceso solo a tareas específicas |
|  | Te permite configurar utilidades gráficas para que se ejecuten con privilegios administrativos |

## Capítulo 7

**Tabla 7-2** Uso de los permisos de lectura, escritura y ejecución

| Permiso | Aplicado a archivos | Aplicado a directorios |
| --- | --- | --- |
| Lectura |  |  |
| Escritura |  |  |
| Ejecución |  |  |

**Tabla 7-3** Representación numérica de los permisos

| Permiso | Representación numérica |
| --- | --- |
| Lectura |  |
| Escritura |  |
| Ejecución |  |

**Tabla 7-4** Trabajo con SUID, SGID y sticky bit

| Permiso | Valor numérico | Valor relativo | En archivos | En directorios |
| --- | --- | --- | --- | --- |
| SUID |  |  | El usuario ejecuta el archivo con los permisos del propietario del archivo. | Sin significado. |
| SGID |  |  | El usuario ejecuta el archivo con los permisos del grupo propietario. | Los archivos creados en el directorio reciben el mismo grupo propietario. |
| Sticky bit |  |  | Sin significado. | Impide que los usuarios eliminen archivos de otros usuarios. |

**Tabla 7-5** Valores de **umask** y su resultado

| Valor | Aplicado a archivos | Aplicado a directorios |
| --- | --- | --- |
| 0 |  | Todo |
| 1 | Lectura y escritura |  |
| 2 | Lectura |  |
| 3 |  | Lectura |
| 4 | Escritura |  |
| 5 | Escritura |  |
| 6 | Nada |  |
| 7 |  | Nada |

## Capítulo 8

**Tabla 8-2** Descripción general de conversión binario-decimal

| Valor binario | Valor decimal |
| --- | --- |
|  | 0 |
|  | 32 |
|  | 64 |
|  | 96 |
|  | 128 |
|  | 160 |
|  | 192 |
|  | 224 |

## Capítulo 9

**Tabla 9-2** Opciones clave en archivos .repo

| Opción | Explicación |
| --- | --- |
|  | Contiene la etiqueta usada como identificador en el archivo de repositorio. |
|  | Opción obligatoria que especifica el nombre del repositorio. |
|  | Parámetro opcional que hace referencia a una URL donde se puede obtener información sobre servidores espejo (*mirror*) para este servidor. Normalmente solo se usa para grandes repositorios en línea. |
|  | Opción obligatoria que hace referencia a la URL base donde se encuentran los paquetes RPM. |
|  | Establécelo en 1 si es necesario realizar una comprobación de integridad GNU Privacy Guard (GPG) en los paquetes. Si se establece en 1, se requiere una clave GPG. |
|  | Especifica la ubicación de la clave GPG que se utiliza para comprobar la integridad del paquete. |

**Tabla 9-3** Tareas comunes de **dnf**

| Tarea | Explicación |
| --- | --- |
|  | Busca paquetes por una cadena que aparezca en el nombre del paquete o en el resumen. |
|  | Busca paquetes por una cadena que aparezca en el nombre del paquete, el resumen o la descripción. |
|  | Realiza una búsqueda profunda en el paquete para localizar archivos específicos dentro del paquete. |
|  | Proporciona más información sobre el paquete. |
|  | Instala el paquete. |
|  | Elimina el paquete. |
|  | Lista todos los paquetes o los paquetes instalados. |
|  | Lista grupos de paquetes. |
|  | Instala todos los paquetes de un grupo. |
|  | Actualiza los paquetes especificados. |
|  | Elimina todos los metadatos almacenados. |

**Tabla 9-4** Comandos comunes de consulta RPM

| Comando | Descripción |
| --- | --- |
|  | Usa un nombre de archivo como argumento para encontrar el paquete RPM específico al que pertenece un archivo. |
|  | Usa la base de datos de RPM para proporcionar una lista de archivos en el paquete RPM. |
|  | Usa la base de datos de RPM para proporcionar información del paquete (equivalente a **`yum info`**). |
|  | Usa la base de datos de RPM para mostrar toda la documentación disponible en el paquete. |
|  | Usa la base de datos de RPM para mostrar todos los archivos de configuración disponibles en el paquete. |
|  | Usa la base de datos de RPM para mostrar los scripts que se utilizan en el paquete. Esto es particularmente útil si se combina con la opción **`-p`**. |
|  | La opción **`-p`** se usa con todas las opciones enumeradas anteriormente para consultar archivos de paquete RPM individuales en lugar de la base de datos de paquetes RPM. Usar esta opción antes de la instalación te ayuda a averiguar qué contiene realmente el paquete antes de instalarlo. |
|  | Muestra las dependencias de un paquete específico. Añade la opción **`p`** para hacerlo sobre un archivo de paquete. |
|  | Muestra qué partes de un paquete específico han cambiado desde la instalación. |
|  | Verifica todos los paquetes instalados y muestra qué partes del paquete han cambiado desde la instalación. Esta es una forma fácil y cómoda de realizar una comprobación de integridad de paquetes. |
|  | Lista todos los paquetes que están instalados en este servidor. |

**Tabla 9-5** Comandos comunes de Flatpak

| Comando | Descripción |
| --- | --- |
| **`flatpak remote-add`** | Añade un remoto a la configuración del usuario actual. |
|  | Lista los remotos disponibles para el usuario actual. |
|  | Muestra las aplicaciones en los remotos configurados para este usuario. |
|  | Busca aplicaciones en los remotos configurados actualmente. |
|  | Instala una aplicación desde los remotos configurados. |
|  | Muestra las aplicaciones instaladas actualmente. |
|  | Solicita información sobre las aplicaciones instaladas actualmente. |
| **`flatpak update`** | Actualiza una aplicación Flatpak. |

## Capítulo 10

**Tabla 10-2** Descripción general de gestión de trabajos

| Comando | Uso |
| --- | --- |
|  | Inicia el comando inmediatamente en segundo plano. |
|  | Detiene temporalmente el trabajo para poder gestionarlo. Por ejemplo, se puede mover a segundo plano. |
|  | Envía el carácter EOF al trabajo actual para indicar que debe dejar de esperar más entrada. |
|  | Se puede usar para cancelar el trabajo interactivo actual. |
|  | Continúa en segundo plano el trabajo que acaba de pausarse usando Ctrl-Z. |
|  | Trae de vuelta a primer plano el último trabajo que se movió a ejecución en segundo plano. |
|  | Muestra qué trabajos se están ejecutando actualmente desde esta *shell*. Muestra números de trabajo que pueden usarse como argumento para los comandos **`bg`** y **`fg`**. |

**Tabla 10-3** Descripción general de estados de procesos en Linux

| Estado | Significado |
| --- | --- |
|  | El proceso está actualmente activo y usando tiempo de CPU, o en la cola de procesos ejecutables esperando recibir servicio. |
|  | El proceso está esperando a que se complete un evento. |
|  | El proceso está en un estado de suspensión que no puede detenerse. Esto suele ocurrir mientras un proceso espera operaciones de E/S. |
|  | El proceso se ha detenido, lo que normalmente le ha ocurrido a un proceso interactivo de *shell* usando la secuencia de teclas Ctrl-Z. |
|  | El proceso se ha detenido, pero su proceso padre no ha podido eliminarlo, lo que lo ha dejado en un estado inmanejable. |

**Tabla 10-4** Descripción general de perfiles de **tuned**

| Perfil | Uso |
| --- | --- |
|  | El mejor equilibrio entre consumo de energía y rendimiento |
|  | Basado en el perfil balanced, pero ajustado para ofrecer una mejor respuesta a aplicaciones interactivas |
|  | Ajustado para máximo rendimiento (*throughput*) |
|  | Basado en latency-performance, pero con opciones adicionales para reducir la latencia de red |
|  | Basado en throughput-performance, optimiza CPU antiguas para contenido en streaming |
|  | Ajusta para el máximo ahorro de energía. Úsalo si estás utilizando una máquina virtual RHEL en tu portátil y quieres que la batería dure mucho |
|  | Ajusta para máximo rendimiento (*throughput*) |
|  | Optimiza Linux para ejecutarse como máquina virtual |
|  | Optimiza Linux para usarse como anfitrión KVM |

## Capítulo 11

**Tabla 11-2** Descripción general de estados de Systemd

| Estado | Descripción |
| --- | --- |
|  | El archivo de *unit* se ha procesado y la *unit* está activa. |
|  | La *unit* se está ejecutando con uno o más procesos activos. |
|  | La *unit* ha completado con éxito una ejecución única. |
|  | La *unit* se está ejecutando y esperando un evento. |
|  | La *unit* no se está ejecutando. |
|  | La *unit* se iniciará en el arranque. |
|  | La *unit* no se iniciará en el arranque. |
|  | La *unit* no se puede habilitar, pero puede ser iniciada automáticamente por otra *unit*. |

**Tabla 11-3** Comandos de descripción general de *units* de **systemctl**

| Comando | Descripción |
| --- | --- |
|  | Muestra solo las *units* de tipo service |
|  | Muestra todas las *units* de tipo service activas (mismo resultado que el comando anterior) |
|  | Muestra las *units* de tipo service inactivas así como las activas |
|  | Muestra todos los servicios que han fallado |
|  | Muestra información de estado detallada sobre servicios específicos |

## Capítulo 13

**Tabla 13-2** Descripción general de archivos de registro del sistema

| Archivo de registro | Explicación |
| --- | --- |
|  | Este es el archivo de registro usado con más frecuencia; es el archivo de registro genérico donde se escribe la mayoría de los mensajes. |
|  | Contiene mensajes de registro del *kernel*. |
|  | Contiene mensajes relacionados con la autenticación. Mira aquí para ver qué errores de autenticación han ocurrido en un servidor. |
|  | Contiene mensajes relacionados con el arranque del sistema. |
|  | Contiene mensajes de auditoría. SELinux escribe en este archivo. |
|  | Contiene mensajes relacionados con el correo. |
|  | Contiene archivos de registro escritos por el servidor web Apache (si está instalado). Ten en cuenta que Apache escribe mensajes en estos archivos directamente y no a través de rsyslog. |

**Tabla 13-4** Facilidades de rsyslogd

| Facilidad | Usada por |
| --- | --- |
|  | Mensajes relacionados con la autenticación. |
|  | Mensajes generados por el servicio **`crond`**. |
|  | Facilidad genérica que se puede usar para *daemons* no especificados. |
|  | Mensajes del *kernel*. |
|  | Mensajes generados a través del sistema de impresión heredado lpd. |
|  | Mensajes relacionados con el correo electrónico. |
|  | Facilidad especial que se puede usar para escribir una marca periódicamente. |
|  | Mensajes generados por el sistema de noticias NNTP. |
|  | Igual que auth/authpriv. Ya no debe utilizarse. |
|  | Mensajes generados por el sistema syslog. |
|  | Mensajes generados en espacio de usuario. |
|  | Mensajes generados por el sistema heredado UUCP. |
|  | Mensajes generados por servicios configurados mediante cualquiera de las facilidades local0 a local7. |

**Tabla 13-5** Prioridades de rsyslogd

| Prioridad | Descripción |
| --- | --- |
|  | Mensajes de depuración que ofrecerán la mayor cantidad posible de información sobre el funcionamiento del servicio. |
|  | Mensajes informativos sobre el funcionamiento normal del servicio. |
|  | Mensajes informativos sobre elementos que podrían convertirse en un problema más adelante. |
|  | Algo es subóptimo, pero todavía no hay un error real. |
|  | Ha ocurrido un error no crítico. |
|  | Ha ocurrido un error crítico. |
|  | Mensaje usado cuando la disponibilidad del servicio está a punto de interrumpirse. |
|  | Mensaje generado cuando la disponibilidad del servicio se interrumpe. |

## Capítulo 14

**Tabla 14-3** Tipos comunes de dispositivos de disco

| Nombre de dispositivo | Descripción |
| --- | --- |
| /dev/sda | Un disco duro que utiliza el controlador SCSI. Se usa para dispositivos de disco SCSI y SATA. Común en servidores físicos, pero también en máquinas virtuales VMware. |
|  | El primer disco duro en una interfaz NVM Express (NVMe). NVMe es un método de nivel de servidor para direccionar dispositivos SSD avanzados. Fíjate al final del nombre del dispositivo en que el primer disco en este caso se denomina *n1* en lugar de *a* (como es habitual en los otros tipos). |
|  | El tipo de dispositivo de disco IDE (heredado). Rara vez verás este tipo de dispositivo en computadoras modernas. |
|  | Un disco en una máquina virtual KVM que utiliza el controlador de disco virtio. Este es el tipo de dispositivo de disco común para máquinas virtuales KVM. |
|  | Un disco en una máquina virtual Xen que utiliza el controlador de disco virtual de Xen. Verás esto al instalar RHEL como máquina virtual en virtualización Xen. RHEL 10 no puede usarse como hipervisor Xen, pero podrías ver máquinas virtuales RHEL sobre el hipervisor Xen utilizando estos tipos de disco. |

**Tabla 14-4** Descripción general de sistemas de archivos

| Sistema de archivos | Descripción |
| --- | --- |
|  | El sistema de archivos predeterminado en RHEL 10. |
|  | El sistema de archivos predeterminado en versiones anteriores de RHEL; sigue disponible y soportado en RHEL 10. |
|  | La versión anterior de Ext4. En RHEL 10, ya no hay necesidad de usar Ext3. |
|  | Un sistema de archivos muy básico que se desarrolló a principios de la década de 1990. Ya no hay necesidad de usar este sistema de archivos en RHEL 10. |
|  | Un sistema de archivos relativamente nuevo que no está soportado en RHEL 10. |
|  | Un sistema de archivos compatible con Windows que no está soportado en RHEL 10. |
|  | Un sistema de archivos que ofrece compatibilidad con Windows y macOS y es el equivalente funcional del sistema de archivos FAT32. Resulta útil en memorias USB que intercambian datos con otras computadoras, pero no en los discos duros de un servidor. |

**Tabla 14-5** Campos de `/etc/fstab`

| Campo | Descripción |
| --- | --- |
|  | El dispositivo que debe montarse. Se puede usar un nombre de dispositivo, un UUID o una etiqueta (*label*). |
|  | El directorio o la interfaz del *kernel* donde debe montarse el dispositivo. |
|  | El tipo de sistema de archivos. |
|  | Opciones de montaje. |
|  | Usa 1 para habilitar el soporte de copias de seguridad mediante la utilidad **`dump`**. Esto puede ser necesario para algunas soluciones de respaldo. |
|  | Este campo especifica si el sistema de archivos debe comprobarse automáticamente al arrancar. Usa 0 para deshabilitar la comprobación automática, 1 si este es el sistema de archivos raíz y debe comprobarse automáticamente, y 2 para todos los demás sistemas de archivos que necesiten comprobación automática durante el arranque. Los sistemas de archivos de red deben tener esta opción establecida en 0. |

**Tabla 14-6** Opciones de montaje comunes

| Opción | Uso |
| --- | --- |
|  | Monta o no monta el sistema de archivos automáticamente. |
|  | Monta el sistema de archivos en modo de solo lectura. |
|  | Deshabilita o habilita las modificaciones de la hora de acceso. |
|  | Deniega o permite la ejecución de archivos de programa desde el sistema de archivos. |

## Capítulo 15

**Tabla 15-2** Comandos esenciales de gestión de LVM

| Comando | Explicación |
| --- | --- |
|  | Crea *Physical Volumes* |
|  | Muestra un resumen de los *Physical Volumes* disponibles |
|  | Muestra una lista de *Physical Volumes* y sus propiedades |
|  | Elimina la firma de *Physical Volume* de un dispositivo de bloques |
|  | Crea *Volume Groups* |
|  | Muestra un resumen de los *Volume Groups* disponibles |
|  | Muestra una lista detallada de *Volume Groups* y sus propiedades |
|  | Elimina un *Volume Group* |
|  | Crea *Logical Volumes* |
|  | Muestra un resumen de todos los *Logical Volumes* disponibles |
|  | Muestra una lista detallada de los *Logical Volumes* disponibles y sus propiedades |
|  | Elimina un *Logical Volume* |

## Capítulo 16

**Tabla 16-2** Descripción general de la gestión de módulos del kernel Linux

| Comando | Uso |
| --- | --- |
|  | Lista los módulos del kernel cargados actualmente |
|  | Muestra información sobre los módulos del kernel |
|  | Carga módulos del kernel, incluidas todas sus dependencias |
|  | Descarga módulos del kernel, teniendo en cuenta las dependencias entre módulos del kernel |

## Capítulo 18

**Tabla 18-2** Descripción general de la configuración y resolución de problemas de las fases de arranque

| Fase de arranque | Configuración | Resolución de problemas |
| --- | --- | --- |
|  | Configuración de hardware (F2, Esc, F10 u otra tecla). | Reemplazar el hardware. |
|  | Configuración de BIOS/UEFI o menú de arranque del hardware. | Reemplazar el hardware o usar el sistema de rescate. |
|  | **`grub2-install`** y ediciones en `/etc/defaults/grub`. | Usar el prompt de arranque de GRUB y editar `/etc/defaults/grub`, seguido de **`grub2-mkconfig`**. |
|  | Ediciones en la configuración de GRUB y en `/etc/ dracut.conf`. | Usar el prompt de arranque de GRUB y editar `/etc/defaults/grub`, seguido de **`grub2-mkconfig`**. |
|  | Compilado dentro de initramfs. | Usar el argumento de arranque del kernel **`init=`**, o el argumento de arranque del kernel **`rd.break`**. |
|  | Compilado dentro de initramfs. | Usar el comando **`dracut`**. (No tendrás que resolver problemas de esto con frecuencia). |
|  | Ediciones en el archivo `/etc/fstab`. | Aplicar ediciones en el archivo `/etc/fstab`. |
|  | Usar **`systemctl set-default`** para crear el symbolic link `/etc/systemd/system/default.target`. | Iniciar `emergency.target` o `rescue.target` como argumento de arranque del kernel. |

## Capítulo 20

**Tabla 20-2** Opciones de configuración más útiles de `sshd`

| Opción | Uso |
| --- | --- |
|  | Define el puerto TCP de escucha. |
|  | Indica si se permite o se prohíbe el inicio de sesión como root. |
|  | Especifica el número máximo de intentos de autenticación. Tras alcanzar la mitad de este número, los fallos se registran en syslog. |
|  | Indica el número máximo de sesiones que pueden abrirse desde una misma dirección IP. |
|  | Especifica una lista separada por espacios de los usuarios que tienen permiso para conectarse al servidor. |
|  | Especifica si se permite la autenticación mediante contraseña. Esta opción está activada por defecto. |
|  | Especifica si se deben limpiar o no las conexiones TCP inactivas. |
|  | Especifica el intervalo, en segundos, con el que se envían paquetes al cliente para comprobar si sigue activo. |
|  | Especifica la cantidad de paquetes de comprobación de actividad (*client alive*) que deben enviarse. |
|  | Si está activada, utiliza la resolución de nombres DNS para asociar las direcciones IP entrantes con nombres. |
|  | Especifica el intervalo, en segundos, con el que un cliente envía un paquete al servidor para mantener las conexiones activas. |
|  | Especifica el número máximo de paquetes que un cliente envía al servidor para mantener las conexiones activas. |

## Capítulo 22

**Tabla 22-2** Elementos principales de SELinux

| Elemento | Uso |
| --- | --- |
|  | Conjunto de reglas que definen qué origen tiene acceso a qué destino. |
|  | El objeto que intenta acceder a un destino. Normalmente un usuario o un proceso. |
|  | El elemento al que intenta acceder un dominio de origen. Normalmente un archivo o un puerto. |
|  | Etiqueta de seguridad que se utiliza para categorizar objetos en SELinux. |
|  | Parte específica de la política que determina qué dominio de origen tiene qué permisos de acceso sobre qué dominio de destino. |
|  | También denominada etiqueta de contexto, definida para determinar qué dominio de origen tiene acceso a qué dominio de destino. |

## Capítulo 23

**Tabla 23-2** Zonas predeterminadas de Firewalld

| Nombre de zona | Configuración predeterminada |
| --- | --- |
|  | Las conexiones de red entrantes se rechazan con un mensaje «icmp-host-prohibited». Solo se permiten las conexiones de red iniciadas desde este sistema. |
|  | Para uso en equipos de la zona desmilitarizada (DMZ). Solo se aceptan las conexiones entrantes seleccionadas y se permite un acceso limitado a la red interna. |
|  | Cualquier paquete entrante se descarta (*drop*) y no se envía respuesta. |
|  | Para uso en redes externas con enmascaramiento (*masquerading*, Network Address Translation [NAT]) habilitado, utilizado especialmente en routers. Solo se aceptan las conexiones entrantes seleccionadas. |
|  | Para uso en redes domésticas. Se confía en la mayoría de los equipos de la misma red y solo se aceptan las conexiones entrantes seleccionadas. |
|  | Para uso en redes internas. Se confía en la mayoría de los equipos de la misma red y solo se aceptan las conexiones entrantes seleccionadas. |
|  | Para uso en áreas públicas. No se confía en otros equipos de la misma red y se aceptan conexiones limitadas. Es la zona predeterminada para todas las interfaces de red recién creadas. |
|  | Se aceptan todas las conexiones de red. |
|  | Para uso en áreas de trabajo. Se confía en la mayoría de los equipos de la misma red y solo se aceptan las conexiones entrantes seleccionadas. |

**Tabla 23-3** Opciones comunes de **`firewall-cmd`**

| Opción de `firewall-cmd` | Explicación |
| --- | --- |
|  | Lista todas las zonas disponibles |
|  | Muestra la zona configurada actualmente como zona predeterminada |
|  | Cambia la zona predeterminada |
|  | Muestra todos los servicios disponibles |
|  | Muestra los servicios actualmente en uso |
|  | Añade un servicio a la zona predeterminada actual o a la zona especificada |
|  | Elimina un servicio de la configuración |
|  | Muestra la configuración de todas las zonas |
|  | Añade un puerto y un protocolo |
|  | Elimina un puerto de la configuración |
|  | Añade una interfaz a la zona predeterminada o a una zona específica indicada |
|  | Elimina una interfaz de una zona específica |
|  | Añade una dirección IP específica |
|  | Elimina una dirección IP de la configuración |
|  | Escribe la configuración en disco y no en el entorno de ejecución (*runtime*) |
|  | Añade la configuración actual en ejecución (*runtime*) a la configuración permanente |
|  | Recarga la configuración almacenada en disco |

## Capítulo 25

**Tabla 25-2** Comprensión del tiempo en Linux

| Concepto | Explicación |
| --- | --- |
|  | El reloj de hardware que reside en la placa base de un sistema informático |
|  | Igual que el reloj de hardware |
|  | La hora que mantiene el sistema operativo |
|  | Similar a la hora del sistema |
|  | Una hora estándar mundial |
|  | Cálculo que se realiza para cambiar la hora automáticamente cuando se producen cambios de horario de verano (DST) |
|  | La hora que corresponde a la hora de la zona horaria actual |

**Tabla 25-3** Comandos relacionados con la gestión del tiempo en RHEL 10

| Comando | Descripción breve |
| --- | --- |
|  | Gestiona la hora local |
|  | Gestiona la hora de hardware |
|  | Desarrollado para gestionar todos los aspectos del tiempo en RHEL 7 y versiones posteriores |

**Tabla 25-4** Descripción general del comando **`timedatectl`**

| Comando | Explicación |
| --- | --- |
|  | Muestra la configuración de hora actual |
|  | Establece la hora actual |
|  | Establece la zona horaria actual |
|  | Muestra una lista de todas las zonas horarias |
|  | Controla si el RTC (reloj de hardware) está en hora local |
|  | Controla si NTP está habilitado |

---

[← Apéndice A](Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Apéndice D →](Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)
