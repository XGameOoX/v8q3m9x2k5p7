---
title: "Capítulo 2: Uso de Herramientas Esenciales"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 01 - Tareas Básicas de Administración del Sistema"
chapter: 2
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - herramientas-esenciales
  - shell
---

# Capítulo 2: Uso de Herramientas Esenciales

[← Cap. 01](01%20-%20Instalar%20Red%20Hat%20Enterprise%20Linux.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 03 →](03%20-%20Herramientas%20Esenciales%20de%20Gesti%C3%B3n%20de%20Archivos.md)

En este capítulo se tratan los siguientes temas:

- Habilidades básicas del shell
- Edición de archivos con **`vim`**
- Edición de archivos con **`nano`**
- Comprensión del entorno del shell
- Búsqueda de ayuda

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Usar redirección de entrada y salida (`>`, `>>`, `|`, `2>`, etc.)
- Acceder a un *prompt* de shell y ejecutar comandos con la sintaxis correcta
- Crear y editar archivos de texto
- Localizar, leer y usar la documentación del sistema, incluyendo `man`, `info` y los archivos en `/usr/share/doc`

Este capítulo está dedicado a cubrir las habilidades básicas de Linux que toda persona debe dominar antes de intentar presentarse al examen RHCSA.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer este capítulo completo en profundidad o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de tu conocimiento de los temas, lee el capítulo completo. La Tabla 2-1 enumera los encabezados principales de este capítulo y las preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y a las preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 2-1** Correspondencia entre secciones y preguntas de «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Habilidades básicas del shell | 1, 3–7 |
| Edición de archivos con **`vim`** | 8 |
| Comprensión del entorno del shell | 2, 9 |
| Búsqueda de ayuda | 10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que1)**. ¿Cuál de los siguientes comandos te permite redirigir tanto la salida estándar como el error estándar hacia un archivo? ^ch02que1a

- **a**. **`1&2> file`**
- **b**. **`&> file`**
- **c**. **`>1&2 file`**
- **d**. **`1>2& file`**

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que2)**. Quieres definir una variable local que esté disponible para todos los usuarios tanto en una *login shell* como en una *subshell*. ¿Cuál de los siguientes archivos debes usar? ^ch02que2a

- **a**. `/etc/profile`
- **b**. `/etc/bashrc`
- **c**. `~/.bash_profile`
- **d**. `~/.bashrc`

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que3)**. Un usuario ha creado un script con el nombre `myscript`. El usuario intenta ejecutar el script usando el comando **`myscript`**, pero este no inicia. El usuario ha verificado que los permisos del script están configurados como ejecutables. ¿Cuál de las siguientes es la explicación más probable? ^ch02que3a

- **a**. Un comando interno está impidiendo el inicio del script.
- **b**. Los usuarios no tienen permiso para ejecutar scripts.
- **c**. El directorio que contiene el script no está en la variable **`$PATH`**.
- **d**. El script no tiene los permisos adecuados.

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que4)**. Necesitas que la salida del comando **`ls`** se utilice como entrada para el comando **`less`**. ¿Cuál de los siguientes ejemplos logrará esto? ^ch02que4a

- **a**. **`ls > less`**
- **b**. **`ls >> less`**
- **c**. **`ls >| less`**
- **d**. **`ls | less`**

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que5)**. Un usuario escribió accidentalmente una contraseña, que ahora aparece como el elemento 299 en el historial. ¿Cuál de las siguientes opciones recomiendas para garantizar que la contraseña no quede almacenada en el historial? ^ch02que5a

- **a**. Eliminar el archivo `~/.bash_history` y ejecutar **`history -c`**.
- **b**. Ejecutar **`history -c`**.
- **c**. Eliminar el archivo `~/.bash_history`.
- **d**. Ejecutar **`history -d 299`**.

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que6)**. ¿Cuál de los siguientes *no* es un método válido para repetir un comando del historial? ^ch02que6a

- **a**. Pulsar Ctrl-R y comenzar a escribir una parte del comando.
- **b**. Escribir **`!`** seguido de las primeras letras del comando.
- **c**. Escribir **`!`** seguido del número del comando tal como aparece en el historial.
- **d**. Pulsar Ctrl-X seguido del número en el historial.

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que7)**. ¿Para cuál de los siguientes elementos se puede usar el autocompletado de Bash (*Bash completion*)? ^ch02que7a

- **a**. Comandos
- **b**. Archivos
- **c**. Variables
- **d**. Todas las anteriores

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que8)**. ¿Cuál de los siguientes comandos te permite reemplazar cada aparición de *old* por *new* en un archivo de texto abierto con **`vim`**? ^ch02que8a

- **a**. **`:%s/old/new/g`**
- **b**. **`:%r/old/new/`**
- **c**. **`:%s/old/new/`**
- **d**. **`r:/old/new`**

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que9)**. ¿Qué enfoque funciona mejor si durante el proceso de inicio de sesión quieres mostrar un mensaje a todos los usuarios que acaban de iniciar sesión en una sesión de shell en tu servidor? ^ch02que9a

- **a**. Colocar el mensaje en `/etc/issue`.
- **b**. Colocar el mensaje en `/etc/motd`.
- **c**. Colocar el mensaje en `/etc/profile`.
- **d**. Colocar el mensaje en `/etc/bashrc`.

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que10)**. Estás ejecutando **`man -k user`**, pero obtienes el mensaje «nothing appropriate». ¿Cuál de las siguientes soluciones es más probable que resuelva este problema? ^ch02que10a

- **a**. Ejecutar **`sudo updatedb`** para actualizar la base de datos `mandb`.
- **b**. Ejecutar **`sudo makewhatis`** para actualizar la base de datos `mandb`.
- **c**. Ejecutar **`sudo mandb`** para actualizar la base de datos `mandb`.
- **d**. Usar **`man -K`**, no **`man -k`**.

---

## Temas fundamentales

## Habilidades básicas del shell

El *[shell](../Ap%C3%A9ndices/Glosario.md#^gloss232)* es el entorno de trabajo predeterminado para un administrador Linux. Es el entorno donde los usuarios y administradores introducen los comandos que ejecuta el sistema operativo. Existen distintos shells disponibles para Linux, pero Bash es el más común. Por lo tanto, cuando hablamos de «el shell» en este libro, en realidad nos referimos al shell *[Bash](../Ap%C3%A9ndices/Glosario.md#^gloss019)*. Este capítulo ofrece una visión general de algunos de los elementos con los que te encontrarás al trabajar con el shell.

### Comprensión de los comandos

Trabajar con el shell consiste, ante todo, en manejar la sintaxis de los comandos. Por lo general, la sintaxis de un comando consta de tres partes básicas: el comando, sus opciones y sus argumentos.

El comando es la orden en sí, como **`ls`**. Este comando muestra una lista de los archivos en el directorio actual. Para modificar el comportamiento del comando, puedes utilizar *opciones*. Las opciones forman parte del código del programa y modifican lo que hace el comando. Por ejemplo, cuando utilizas la opción **`-l`** (la letra *l* minúscula, no el número 1) con el comando **`ls`**, se muestra un listado largo con los nombres de archivo y sus propiedades.

La palabra *argumento* resulta un poco confusa. En términos generales, se refiere a cualquier elemento al que se dirige el comando, por lo que todo lo que coloques después del comando es un argumento (incluidas las opciones). Además de las opciones que pueden usarse como argumento, los comandos también pueden recibir otros argumentos que actúan como objetivo del comando.

Veamos un ejemplo: el comando **`ls -l /etc`**. Este comando tiene dos argumentos diferentes: **`-l`** y **`/etc`**. El primer argumento es una opción que modifica el comportamiento del comando. El segundo argumento es un objetivo que especifica dónde debe realizar su trabajo el comando. Encontrarás estos tres elementos en casi todos los comandos con los que trabajes en un entorno Linux.

### Ejecución de comandos

El propósito del shell de Linux es proporcionar un entorno en el que puedan ejecutarse comandos. El shell se encarga de interpretar correctamente el comando que ha introducido el usuario. Para ello, el shell distingue entre tres tipos de comandos:

- Alias
- Comandos internos
- Comandos externos

Un *alias* es un comando que el usuario puede definir según sus necesidades. Algunos alias vienen configurados de forma predeterminada; escribe **`alias`** en la línea de comandos para ver un resumen. Para definir un alias, utiliza **`alias newcommand='oldcommand'`** (como en el alias predeterminado **`ll='ls -l --color=auto'`** que ya viene creado en tu sistema). Los alias se ejecutan antes que cualquier otra cosa. Por lo tanto, si tienes un alias llamado **`ll`** y además un comando llamado **`ll`**, el alias siempre tendrá prioridad sobre el comando, a menos que se utilice una ruta completa como `/usr/bin/ls`.

Un *[comando interno](../Ap%C3%A9ndices/Glosario.md#^gloss109)*, también conocido como *shell builtin*, es un comando que forma parte del propio shell y, como tal, no necesita cargarse desde el disco por separado. Un *[comando externo](../Ap%C3%A9ndices/Glosario.md#^gloss074)* es un comando que existe como archivo ejecutable en el disco del equipo. Debido a que debe leerse desde el disco la primera vez que se utiliza, resulta un poco más lento. Cuando un usuario ejecuta un comando, el shell comprueba primero si se trata de un comando interno; si no lo es, busca en el disco un archivo ejecutable cuyo nombre coincida con el del comando. Para averiguar si un comando es un comando interno de Bash o un archivo ejecutable en disco, puedes utilizar el comando **`type`**. Por ejemplo, usa **`type pwd`** para comprobar que el comando **`pwd`** que se va a ejecutar es un *shell builtin*.

Para cambiar la forma en que el shell localiza los comandos externos, utiliza la variable *[`$PATH`](../Ap%C3%A9ndices/Glosario.md#^gloss001)*. Esta variable define una lista de directorios en los que el shell busca un nombre de archivo coincidente cuando un usuario introduce un comando. Para saber qué comando exacto utilizará el shell, puedes usar el comando **`which`**. Por ejemplo, escribe **`which ls`** para averiguar de dónde obtendrá el shell el comando **`ls`**. Un comando aún más potente es **`type`**, que también funciona con comandos internos y alias.

Debes tener en cuenta que, por motivos de seguridad, el directorio actual no forma parte de la variable **`$PATH`**, y Linux no busca en el directorio actual para comprobar si un comando específico está disponible allí. Por eso, para iniciar un comando que se encuentra en el directorio actual pero en ningún directorio de **`$PATH`**, debes incluir **`./`** delante de su nombre. El punto representa el directorio actual y, al ejecutarlo con **`./`**, le indicas a Bash que busque el comando en el directorio actual. Aunque ejecutar comandos de esta forma no es muy habitual, tendrás que emplear este método para ejecutar scripts que hayas creado en tu directorio actual.

La variable **`$PATH`** puede configurarse para usuarios concretos, pero en general la mayoría de los usuarios utilizarán la misma variable **`$PATH`**. La única excepción es el usuario `root`, que necesita acceso a comandos de administración específicos. En el Ejercicio 2-1 aprenderás algunos aspectos básicos sobre el trabajo con comandos.

> [!example] Ejercicio 2-1: Uso de comandos internos y externos desde el shell
> 1. En el servidor `server1` que creaste en el [Capítulo 1](01%20-%20Instalar%20Red%20Hat%20Enterprise%20Linux.md), «[Instalar Red Hat Enterprise Linux](01%20-%20Instalar%20Red%20Hat%20Enterprise%20Linux.md)», autentícate con el usuario que creaste en el [Capítulo 1](01%20-%20Instalar%20Red%20Hat%20Enterprise%20Linux.md) al instalar el servidor.
> 2. En la barra de búsqueda situada en la parte superior de la interfaz gráfica de GNOME, escribe **`term`** y haz clic en el icono de terminal para abrir una terminal. Todos los ejercicios de este libro están pensados para ejecutarse en una terminal. Si no ves la barra de búsqueda, haz clic en el logotipo de Red Hat en la esquina superior izquierda de la pantalla.
> 3. Haz doble clic en la barra de título de la ventana que se acaba de abrir para maximizarla. Para aumentar el tamaño de la fuente, utiliza la combinación de teclas `Ctrl-Shift` seguida de `+`.
> 4. Escribe **`time ls`**. Esto ejecuta el comando **`ls`** mientras el comando interno **`time`** de Bash muestra información sobre el tiempo que tardó en completarse el comando.
> 5. Escribe **`which time`**. Esto muestra la ruta del archivo `/usr/bin/time` encontrada en la variable **`$PATH`**.
> 6. Escribe **`type time`**, que utiliza el comando **`type`** para mostrar que **`time`** es una palabra clave del shell (*shell keyword*).
> 7. Escribe **`echo $PATH`** para mostrar el contenido de la variable **`$PATH`**. Podrás ver que `/usr/bin` está incluido en la lista, pero como también existe un comando interno **`time`**, el comando **`time`** de la ruta no se ejecutará a menos que se lo indiques explícitamente al shell; el comando del paso 4 ejecutó el comando interno debido a la precedencia de comandos.
> 8. Escribe **`/usr/bin/time ls`** para ejecutar el comando **`/usr/bin/time`** al lanzar **`ls`**. Observa que la salida es completamente distinta. Ignora el significado de la salida; volveremos sobre ello más adelante. Lo que importa por ahora es que te des cuenta de que en realidad se trata de dos comandos diferentes.

### Redirección de E/S

De forma predeterminada, cuando se ejecuta un comando, muestra sus resultados en la pantalla del equipo en el que estás trabajando. El monitor del equipo se utiliza como destino estándar para la salida, también denominado `STDOUT`. El shell también dispone de destinos estándar predeterminados para enviar mensajes de error (`STDERR`) y para aceptar entrada (`STDIN`). La Tabla 2-2 ofrece un resumen de los tres.

**Tabla 2-2** Resumen de entrada estándar, salida estándar y error estándar

| Nombre | Destino predeterminado | Uso en redirección | Número de descriptor de archivo |
| --- | --- | --- | --- |
| *[STDIN](../Ap%C3%A9ndices/Glosario.md#^gloss246)* | Teclado del equipo | `<` (igual que `0<`) | 0 |
| *[STDOUT](../Ap%C3%A9ndices/Glosario.md#^gloss247)* | Monitor del equipo | `>` (igual que `1>`) | 1 |
| *[STDERR](../Ap%C3%A9ndices/Glosario.md#^gloss245)* | Monitor del equipo | `2>` | 2 |

Si ejecutas un comando, ese comando esperará recibir entrada desde el teclado y normalmente enviará su salida al monitor del equipo sin distinguir entre la salida normal y los errores. Sin embargo, algunos comandos se inician en segundo plano y no desde una sesión de terminal activa, por lo que no disponen de un monitor ni de una sesión de consola a la que enviar su salida, ni escuchan la entrada del teclado para recibir su entrada estándar. Aquí es donde resulta útil la redirección, ya que te permite enviar `STDOUT` y `STDERR` a un destino específico. La *redirección* también resulta útil cuando deseas trabajar con entrada procedente de una ubicación alternativa, como un archivo.

Los programas iniciados desde la línea de comandos no saben desde dónde están leyendo ni hacia dónde están escribiendo. Simplemente leen de lo que el kernel de Linux denomina descriptor de archivo 0 cuando desean leer de la entrada estándar, escriben en el descriptor de archivo número 1 para mostrar la salida sin errores (también conocida como «salida estándar») y escriben en el descriptor de archivo 2 si tienen mensajes de error que emitir. De forma predeterminada, estos *[descriptores de archivo](../Ap%C3%A9ndices/Glosario.md#^gloss078)* están conectados al teclado y a la pantalla. Si utilizas símbolos de redirección como `<`, `>` y `|`, el shell conecta los descriptores de archivo con archivos u otros comandos. Veamos primero los redireccionadores `<` y `>`. Más adelante analizaremos los *pipes* (el símbolo `|`). La Tabla 2-3 muestra los redireccionadores más comunes que se utilizan desde el shell Bash.

**Tabla 2-3** Redireccionadores comunes de Bash

| Redireccionador | Explicación |
| --- | --- |
| `>` (igual que `1>`) | Redirige `STDOUT`. Si la redirección se realiza hacia un archivo, se sobrescribe el contenido actual de dicho archivo. |
| `>>` (igual que `1>>`) | Redirige `STDOUT` en modo de adición (*append*). Si la salida se escribe en un archivo, se añade al final de dicho archivo. |
| `2>` | Redirige `STDERR`. |
| `2>&1` | Redirige `STDERR` al mismo destino que `STDOUT`. Ten en cuenta que este redireccionador debe utilizarse en combinación con la redirección de salida normal, como en **`ls whuhiu > errout 2>&1`**. |
| `&>` | Funciona igual que `2>&1`. |
| `<` (igual que `0<`) | Redirige `STDIN`. |

En la redirección de E/S se pueden utilizar archivos para sustituir los valores predeterminados de `STDIN`, `STDOUT` y `STDERR`. También puedes redirigir hacia *[archivos de dispositivo](../Ap%C3%A9ndices/Glosario.md#^gloss055)*. Un archivo de dispositivo en Linux es un archivo que se utiliza para acceder a hardware específico. Tu disco duro, por ejemplo, puede denominarse `/dev/sda`, la consola de tu servidor se conoce como `/dev/console` o `/dev/tty1` y, si quieres descartar la salida de un comando, puedes redirigirla a `/dev/null`. Ten en cuenta que para acceder a la mayoría de los archivos de dispositivo necesitas privilegios de `root`.

### Uso de pipes

Mientras que un redireccionador de E/S se utiliza como alternativa al teclado y al monitor del equipo para enviar la salida, un *[pipe](../Ap%C3%A9ndices/Glosario.md#^gloss176)* permite capturar la salida de un comando y utilizarla como entrada para un segundo comando. Si un usuario ejecuta el comando **`ls`**, por ejemplo, la salida del comando se muestra en pantalla, ya que la pantalla es el `STDOUT` predeterminado. Si el usuario ejecuta **`ls | less`**, los comandos **`ls`** y **`less`** se inician en paralelo. La salida estándar del comando **`ls`** se conecta a la entrada estándar de **`less`**. Todo lo que **`ls`** escriba en la salida estándar quedará disponible para su lectura desde la entrada estándar en **`less`**. El resultado es que la salida de **`ls`** se muestra en el paginador **`less`**, donde el usuario puede desplazarse arriba y abajo por los resultados con facilidad.

Como administrador Linux, utilizarás *pipes* constantemente. El uso de *pipes* convierte a Linux en un sistema operativo flexible; al combinar varios comandos mediante *pipes*, puedes crear «supercomandos» con los que prácticamente cualquier cosa es posible. En el Ejercicio 2-2 utilizarás redireccionadores de E/S y *pipes*.

> [!example] Ejercicio 2-2: Uso de redirección de E/S y pipes
> 1. Abre un shell como el usuario **`student`** y escribe **`cd`** sin argumentos. Este comando garantiza que el directorio personal (*home*) de este usuario sea el directorio actual mientras realizas el ejercicio. Escribe **`pwd`** para verificarlo.
> 2. Escribe **`ls`**. Verás la salida del comando **`ls`** en pantalla.
> 3. Escribe **`ls > /dev/null`**. Esto redirige `STDOUT` al dispositivo nulo, con el resultado de que no verás ninguna salida.
> 4. Escribe **`ls ilwehgi > /dev/null`**. Este comando muestra en pantalla un mensaje de error del tipo «no such file or directory». Ves el mensaje porque no corresponde a `STDOUT`, sino que es un mensaje de error escrito en `STDERR`.
> 5. Escribe **`ls ilwehgi 2> /dev/null`**. Ahora ya no verás el mensaje de error.
> 6. Escribe **`ls ilwehgi /etc 2> /dev/null`**. Esto muestra el contenido de la carpeta `/etc` mientras oculta el mensaje de error.
> 7. Escribe **`ls ilwehgi /etc 2> /dev/null > output`**. En este comando sigues enviando el mensaje de error a `/dev/null` mientras rediriges `STDOUT` a un archivo llamado `output` que se creará en tu directorio personal.
> 8. Escribe **`cat output`** para mostrar el contenido de este archivo.
> 9. Escribe **`echo hello > output`**. Esto sobrescribe el contenido del archivo `output`. Verifícalo ejecutando **`cat output`** de nuevo.
> 10. Escribe **`ls >> output`**. Esto añade el resultado del comando **`ls`** al final del archivo `output`. Escribe **`cat output`** para verificarlo.
> 11. Escribe **`ls -R /`**. Esto muestra una extensa lista de archivos y carpetas desplazándose por el monitor del equipo. (Puedes pulsar `Ctrl-C` para detenerlo [o esperar un tiempo]).
> 12. Escribe **`ls -R /. | less`**. Esto muestra el mismo resultado, pero dentro del paginador **`less`**, donde puedes desplazarte hacia arriba y hacia abajo con las teclas de flecha del teclado.
> 13. Pulsa **`q`** para cerrar **`less`**. Esto también finalizará el programa **`ls`**.
> 14. Escribe **`ls > /dev/tty1`**. Esto devuelve un mensaje de error porque estás ejecutando el comando como un usuario normal, y los usuarios normales no pueden escribir directamente en archivos de dispositivo (a menos que hayas iniciado sesión en `tty1`). Solo el usuario `root` tiene permisos para escribir directamente en archivos de dispositivo.

### Historial

Una función muy práctica del shell Bash es el historial de Bash. Por defecto, Bash está configurado para conservar los últimos 1000 comandos utilizados por un usuario. Cuando se cierra una sesión del shell, el historial de esa sesión se guarda en el archivo de historial. El nombre de este archivo es `.bash_history` y se crea en el directorio personal del usuario que inició dicha sesión del shell. Ten en cuenta que el archivo de historial solo se actualiza cuando se cierra la sesión del shell; hasta ese momento, todos los comandos del historial se mantienen en memoria.

La función de historial facilita la repetición de comandos complejos. Existen varias formas de trabajar con el historial:

- Escribe **`history`** para mostrar una lista de todos los comandos del historial de Bash.
- Pulsa `Ctrl-R` para abrir el *prompt* desde el que puedes realizar búsquedas hacia atrás entre los comandos que has utilizado anteriormente. Solo tienes que escribir una cadena de texto y Bash buscará hacia atrás en el historial cualquier comando que contenga esa cadena como nombre del comando o como uno de sus argumentos. Pulsa `Ctrl-R` de nuevo para repetir la última búsqueda hacia atrás.
- Escribe **`!number`** para ejecutar un comando con un número específico del historial.
- Utiliza **`history -d number`** para eliminar un comando específico del historial. Ten en cuenta que este comando volverá a numerar todas las demás líneas del historial: si eliminas la línea 31, la línea que antes tenía el número 32 pasará a ser la línea 31.
- Escribe **`!sometext`** para ejecutar el último comando que comience por *sometext*. Ten en cuenta que este comando es potencialmente peligroso porque el comando encontrado se ejecuta de inmediato.

En algunos casos es posible que necesites eliminar entradas del historial de Bash. Esta capacidad resulta útil, por ejemplo, si has escrito accidentalmente una contraseña en texto plano. Si ocurre eso, puedes escribir **`history -c`** para borrar todo el historial actual. Los comandos de esta sesión no se escribirán en el archivo de historial cuando salgas de la sesión actual. Si deseas eliminar tanto el historial actual como el contenido del archivo `.bash_history`, escribe **`history -w`** inmediatamente después de ejecutar el comando **`history -c`**. Como alternativa, utiliza **`history -d number`** para eliminar un comando concreto del historial.

El Ejercicio 2-3 te guía a través de varias funciones del historial.

> [!example] Ejercicio 2-3: Trabajo con el historial
> 1. Asegúrate de tener abierto un shell como el usuario **`student`**.
> 2. Escribe **`history`** para obtener una vista general de los comandos que has utilizado anteriormente.
> 3. Escribe algunos comandos, como los siguientes:
>   El objetivo es llenar un poco el historial.
>   ```text
>   ls
>   pwd
>   cat /etc/hosts
>   ls -l
>   ```
> 4. Abre una segunda terminal en tu servidor. Para hacerlo, haz clic en el «menú hamburguesa» (que parece tres guiones apilados uno sobre otro) en la esquina superior derecha de la ventana de terminal actual y selecciona **New Window**.
> 5. Escribe **`history`** desde esta segunda ventana de terminal. Observa que no ves los comandos que acabas de escribir en la otra terminal. El motivo es que el archivo de historial aún no se ha actualizado, por lo que todo el historial es local a la terminal donde escribiste el comando.
> 6. Desde la primera sesión de terminal, pulsa `Ctrl-R`. En el *prompt* que se abre, escribe **`ls`**. Verás el último comando **`ls`** que utilizaste. Pulsa `Ctrl-R` de nuevo. Ahora verás que estás buscando hacia atrás y que queda resaltado el comando **`ls`** anterior. Pulsa `Enter` para ejecutarlo.
> 7. Escribe **`history | grep cat`**. El comando **`grep`** busca en la salida del historial cualquier comando que contenga el texto *cat*. Anota el número de comando de uno de los comandos **`cat`** que hayas utilizado antes.
> 8. Escribe **`!nn`**, sustituyendo *nn* por el número que anotaste en el paso 7. Verás que se repite ese comando **`cat`**.
> 9. Cierra esta terminal escribiendo **`exit`**.
> 10. En la ventana de terminal restante, escribe **`history -c`**. Esto borra todo el historial que se encuentra actualmente en memoria. Cierra también esta sesión de terminal.
> 11. Abre una nueva sesión de terminal y escribe **`history`**. El resultado puede parecer un poco inesperado, pero seguirás viendo una lista de comandos. El motivo es que **`history -c`** borra el historial en memoria, pero no elimina el archivo `.bash_history` de tu directorio personal.

### Autocompletado de Bash

Otra función muy útil del shell Bash es el autocompletado en la línea de comandos. Esta función te ayuda a encontrar el comando que necesitas y también funciona con variables y nombres de archivo.

El autocompletado de Bash resulta especialmente práctico al trabajar con comandos. Basta con escribir el principio de un comando y pulsar la tecla `Tab`. Si solo existe una opción posible para completar, Bash completará el comando automáticamente por ti. Si hay varias opciones, tendrás que pulsar `Tab` una vez más para ver un resumen de todas las opciones disponibles. En el Ejercicio 2-4 aprenderás a utilizar estas útiles funciones.

> [!example] Ejercicio 2-4: Uso del autocompletado de Bash
> 1. Todavía desde un shell de usuario, escribe **`fd`** y pulsa `Tab`. Verás que no ocurre nada.
> 2. Pulsa `Tab` de nuevo. Ahora Bash muestra una breve lista de todos los comandos que comienzan por las letras *fd*.
> 3. Para indicarle claramente a Bash lo que quieres, escribe **`i`** (de modo que tu *prompt* muestre en este punto el comando **`fdi`**). Pulsa `Tab` de nuevo. Ahora Bash completa el comando a **`fdisk`**. Pulsa `Enter` para lanzarlo; mostrará un mensaje de uso y finalizará.
> 4. Utiliza **`cd /etc`** para ir al directorio `/etc`.
> 5. Escribe **`cat pas`** y pulsa `Tab`. Como solo existe un archivo que comienza por *pas*, Bash sabe qué hacer y completa automáticamente el nombre de archivo a `passwd`. Pulsa `Enter` para ejecutar el comando.

## Edición de archivos con vim

Administrar Linux suele implicar trabajar con archivos. La mayoría de los aspectos que se configuran en Linux se gestionan mediante archivos. Para completar tareas administrativas, a menudo necesitarás modificar el contenido de un archivo de configuración con un editor de texto.

> [!tip] Consejo
> Se recomienda aprender **`vim`** porque es un editor potente con multitud de funciones. Sin embargo, **`nano`** es mucho más sencillo. Si acabas de empezar tu camino en el aprendizaje de Linux, quizá prefieras centrarte en otros temas en lugar de **`vim`** y utilizar **`nano`** en el examen para editar archivos. La siguiente sección de este capítulo ofrece una breve introducción a **`nano`**.

A lo largo de los años se han creado muchos editores de texto para Linux. No obstante, hay un editor que realmente importa, y ese es **`vi`**. Aunque otros editores de texto sean más fáciles de usar, **`vi`** es el único editor de texto que siempre está disponible. Por eso, como administrador de Linux, debes saber trabajar con **`vi`**. Una alternativa muy extendida es **`vim`**, o «**vi** improved» (*vi mejorado*); se trata de una reescritura completa de **`vi`** con numerosas mejoras que facilitan el trabajo, como el resaltado de sintaxis para muchos archivos de configuración, lo que permite detectar fácilmente los errores tipográficos que hayas cometido. Todo lo que aprendas en esta sección sobre **`vim`** también funciona en **`vi`**.

Un concepto importante al trabajar con **`vim`** es que utiliza diferentes modos. Dos de ellos son especialmente relevantes: el *modo de comandos* (*command mode*) y el *modo de inserción* (*input mode*). Estos modos suelen generar confusión porque en el modo de comandos solo puedes introducir comandos y no puedes editar el contenido de un archivo de texto. Para modificar el contenido de un archivo de texto, debes pasar al modo de inserción.

El reto al trabajar con **`vim`** radica en la enorme cantidad de comandos disponibles. Algunas personas incluso han elaborado hojas de referencia (*cheat sheets*) de **`vim`** que enumeran todos los comandos existentes. No las uses. En su lugar, céntrate en el conjunto mínimo de comandos que son realmente importantes. La Tabla 2-4 resume los comandos más esenciales de **`vim`**. Usa estos comandos (y solo estos) y te desenvolverás sin problemas.

> [!tip] Consejo
> *No* intentes trabajar con la mayor cantidad posible de comandos al usar **`vim`**. Limítate a utilizar un conjunto mínimo de comandos y úsalos con frecuencia. Ya verás: te acostumbrarás a ellos y los recordarás en el examen. Además, puede que te resulte útil el comando **`vimtutor`**. (Es posible que tengas que ejecutar **`dnf install vim-enhanced`** para instalarlo; el [Capítulo 9](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/09%20-%20Gesti%C3%B3n%20de%20Software.md), «[Gestión de Software](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/09%20-%20Gesti%C3%B3n%20de%20Software.md)», ofrece más detalles sobre la instalación de software). Este comando abre un tutorial de **`vim`** que te guía a través de varios ejercicios adicionales muy útiles.

> [!important] Tema clave

**Tabla 2-4** Comandos esenciales de **vim**

| Comando de vim | Explicación |
| --- | --- |
| Esc | Cambia del modo de inserción al modo de comandos. Pulsa esta tecla antes de escribir cualquier comando. |
| **`i, a`** | Cambia del modo de comandos al modo de inserción en (**`i`**) o después de (**`a`**) la posición actual del cursor. |
| **`o`** | Abre una línea nueva debajo de la posición actual del cursor y pasa al modo de inserción. |
| **`:wq`** | Guarda el archivo actual y sale del editor. |
| **`:q!`** | Sale del archivo sin aplicar ningún cambio. El símbolo **`!`** fuerza la ejecución del comando. Añade **`!`** solo si sabes exactamente lo que estás haciendo. |
| **`:w filename`** | Guarda el archivo actual con un nombre de archivo nuevo. |
| **`dd`** | Elimina la línea actual y guarda el contenido de la línea eliminada en memoria. |
| **`yy`** | Copia la línea actual. |
| **`p`** | Pega el contenido que se haya cortado o copiado en memoria. |
| **`v`** | Entra en modo visual, que te permite seleccionar un bloque de texto usando las teclas de dirección. Usa **`d`** para cortar la selección o **`y`** para copiarla. |
| **`u`** | Deshace el último comando. Repítelo tantas veces como sea necesario. |
| Ctrl-R | Rehace la última acción deshecha. (No se puede repetir más de una vez). |
| **`gg`** | Va a la primera línea del documento. |
| **`G`** | Va a la última línea del documento. |
| **`/text`** | Busca *text* hacia delante a partir de la posición actual del cursor. |
| **`?text`** | Busca *text* hacia atrás a partir de la posición actual del cursor. |
| **`^`** | Va a la primera posición de la línea actual. |
| **`$`** | Va a la última posición de la línea actual. |
| **`!ls`** | Inserta la salida de **`ls`** (o de cualquier otro comando) en el archivo actual. |
| **`:%s/old/new/g`** | Reemplaza todas las apariciones de *old* por *new*. |

Ahora ya conoces los comandos más esenciales para trabajar con **`vim`**. El Ejercicio 2-5 te ofrece la oportunidad de ponerlos a prueba.

> [!example] Ejercicio 2-5: Práctica con vim
> 1. Escribe **`vim ~/testfile`**. Esto inicia **`vim`** y abre un archivo llamado `testfile` en `~`, que representa tu directorio personal actual.
> 2. Pulsa **`i`** para entrar en el modo de inserción y, a continuación, escribe el siguiente texto:
>   ```text
>    cow
>    sheep
>    ox
>    chicken
>    snake
>    fish
>    oxygen
>   ```
> 3. Pulsa `Esc` para volver al modo de comandos y escribe **`:w`** para guardar el archivo con el mismo nombre.
> 4. Escribe **`:3`** para ir a la línea número 3.
> 5. Escribe **`dd`** para eliminar esta línea.
> 6. Vuelve a escribir **`dd`** para eliminar otra línea.
> 7. Pulsa **`u`** para deshacer la última eliminación.
> 8. Pulsa **`o`** para abrir una nueva línea.
> 9. Introduce algo más de texto en la posición actual del cursor:
>   ```text
>    tree
>    farm
>   ```
> 10. Pulsa `Esc` para volver al modo de comandos.
> 11. Escribe **`:%s/ox/OX/g`** y observa los cambios en la línea que contenía *ox*.
> 12. Escribe **`:wq`** para guardar el archivo y salir. Si por algún motivo eso no funciona, usa **`:wq!`**.

## Edición de archivos con nano

Aunque a largo plazo agradecerás dominar **`vim`**, es posible que te convenga más usar **`nano`** en el examen. Utilizar **`nano`** es muy sencillo. Empiezas escribiendo el nombre del comando seguido del nombre del archivo que deseas editar, como **`nano myfile`**. A continuación, simplemente empiezas a escribir. Cuando termines, encontrarás todos los comandos disponibles en la parte inferior de la pantalla (consulta la Figura 2-1).

![Figura 2-1 La interfaz del editor nano](../assets/02fig01.jpg)

***Figura 2-1** La interfaz del editor `nano`*

Todos los comandos de la parte inferior de la pantalla de **`nano`** empiezan por `^`, que hace referencia a la tecla `Ctrl`, o por `M`, que hace referencia a la tecla `Meta`. En un PC se corresponde con la tecla `Alt`; en un Mac, con la tecla `Option`. Cuando hayas terminado de introducir texto y quieras guardar los cambios y salir, pulsa `Ctrl-X`. **`nano`** te pedirá primero confirmación del nombre del archivo y, a continuación, escribirá los cambios en disco.

## Comprensión del entorno de la shell

Cuando trabajas desde una shell, se crea un *[entorno](../Ap%C3%A9ndices/Glosario.md#^gloss067)* (*environment*) para garantizar que todo funcione de la manera adecuada. Este entorno consta de variables que definen el entorno de usuario, como la variable **`$PATH`** analizada anteriormente. En esta sección obtendrás una breve visión general del entorno de la shell y de cómo se crea.

### Comprensión de las variables

El entorno de la shell de Linux se compone de numerosas variables. Las *[variables](../Ap%C3%A9ndices/Glosario.md#^gloss285)* son nombres fijos a los que se les pueden asignar valores dinámicos que hacen referencia a la configuración específica que deseas utilizar. Un ejemplo de variable es **`$LANG`**, que en mi shell está establecida en **`en_US.UTF-8`**. Este valor (que puede diferir en tu sistema) garantiza que pueda trabajar en inglés utilizando ajustes habituales de ese idioma (piensa, por ejemplo, en cómo se muestran la fecha y la hora).

La ventaja de trabajar con variables en scripts y programas es que el programa solo tiene que usar el nombre de la variable sin preocuparse por el valor concreto que tenga asignado. Dado que distintos usuarios tienen distintas necesidades, las variables definidas en el entorno de cada usuario variarán. Para obtener una vista general de las variables definidas actualmente en el entorno de tu shell, ejecuta el comando **`env`**, que mostrará las variables de entorno utilizadas para establecer configuraciones importantes del sistema. El Ejemplo 2-1 muestra algunas líneas de la salida de este comando.

**Ejemplo 2-1** Visualización del entorno actual

```bash
[user@server1 ~]$ env
MAIL=/var/spool/mail/user
PATH=/usr/local/bin:/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/home/
user/.local/bin:/home/user/bin
PWD=/home/user
LANG=en_US.UTF-8
HISTCONTROL=ignoredups
SHLVL=1
HOME=/home/user
LOGNAME=user
LESSOPEN=||/usr/bin/lesspipe.sh %s
_=/bin/env
OLDPWD=/etc
```

Como puedes ver en el Ejemplo 2-1, para definir una variable se escribe su nombre seguido de un signo igual (**`=`**) y del valor que se le asigna. Para leer el valor de una variable, puedes usar el comando **`echo`** (entre otros), seguido del nombre de la variable, como en **`echo $PATH`**, que lee el valor actual de la variable **`$PATH`** y lo imprime en STDOUT. Por ahora, no necesitas saber mucho más sobre variables. Puedes leer sobre un uso más avanzado de las variables en el [Capítulo 19](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/19%20-%20Introducci%C3%B3n%20a%20la%20Automatizaci%C3%B3n%20con%20Bash%20Shell%20Scripting.md), «[Introducción a la Automatización con Bash Shell Scripting](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/19%20-%20Introducci%C3%B3n%20a%20la%20Automatizaci%C3%B3n%20con%20Bash%20Shell%20Scripting.md)».

### Reconocimiento de los archivos de configuración del entorno

Cuando un usuario inicia sesión, se crea automáticamente un entorno para él. Esto ocurre a partir de los cuatro archivos de configuración siguientes, donde se puede especificar código de script y definir variables:

- **`/etc/profile`:** Es el archivo genérico que procesan todos los usuarios al iniciar sesión.
- **`/etc/bashrc`:** Este archivo se procesa cuando se inician subshells.
- **`~/.bash_profile`:** En este archivo, que puede crearse en el directorio personal de cualquier usuario, se pueden definir variables específicas de usuario para la login shell.
- **`~/.bashrc`:** En este archivo específico de usuario se pueden definir variables para las subshells.

Como has visto, en estos archivos se distingue entre una *[login shell](../Ap%C3%A9ndices/Glosario.md#^gloss136)* y una *[subshell](../Ap%C3%A9ndices/Glosario.md#^gloss251)*. Una login shell es la primera shell que se abre para un usuario tras iniciar sesión. Desde la login shell, el usuario puede ejecutar scripts, lo que iniciará una subshell dependiente de esa login shell. Bash permite crear un entorno diferente en la login shell y en la subshell, pero si quieres asegurarte de que se apliquen los mismos ajustes en todas las shells, conviene incluir también la configuración de la subshell en la login shell.

También conviene saber que no deberías editar estos archivos directamente. En Linux se utilizan muchos archivos de configuración, como `/etc/profile`. Para gestionar las personalizaciones del usuario, la mayoría de los archivos de configuración disponen de un directorio correspondiente en el que puedes crear tus propios archivos. En el caso de `/etc/profile`, por ejemplo, existe `/etc/profile.d`. Por tanto, en lugar de modificar el archivo `/etc/profile`, añadirías un archivo dentro de `/etc/profile.d`. Este enfoque garantiza que, si los archivos de configuración predeterminados se actualizan durante una actualización del sistema, nunca perderás tus cambios.

### Uso de /etc/motd y /etc/issue

Para mostrar mensajes durante el proceso de inicio de sesión, Bash utiliza los archivos `/etc/motd` y `/etc/issue`. Los mensajes contenidos en `/etc/motd` se muestran después de que un usuario haya iniciado sesión correctamente en una shell. (Ten en cuenta que los usuarios en un entorno gráfico no ven su contenido tras un inicio de sesión gráfico). Usar `/etc/motd` puede ser una forma práctica para que los administradores de sistemas informen a los usuarios sobre una incidencia o una política de seguridad, por ejemplo. Seguir creando estos archivos tiene sentido, ya que a menudo los usuarios se conectan a Linux mediante una sesión remota de Secure Shell (SSH), que está basada en texto.

Otra forma de enviar información a los usuarios es utilizar `/etc/issue`. El contenido de este archivo se muestra antes de que el usuario inicie sesión desde una interfaz de consola basada en texto. Usar este archivo ofrece un medio excelente para indicar instrucciones de inicio de sesión a usuarios que todavía no se han autenticado.

En el Ejercicio 2-6 puedes practicar los temas que se han tratado en esta sección.

> [!example] Ejercicio 2-6: Gestión del entorno de la shell
> 1. Abre una shell en la que seas el usuario **`student`**.
> 2. Escribe **`echo $LANG`** para mostrar el contenido de la variable que define la configuración de teclado e idioma de tu sistema.
> 3. Escribe **`ls --help`**. Verás que la ayuda sobre el comando **`ls`** se muestra en la configuración de idioma actual de tu equipo.
> 4. Escribe **`LANG=es_ES.UTF-8`**. Esto establece temporalmente la variable de idioma en español. Vuelve a escribir **`ls --help`** para comprobarlo.
> 5. Escribe **`exit`** para cerrar la ventana del terminal. Como no has modificado el contenido de ninguno de los archivos mencionados anteriormente, al abrir una nueva shell se utilizará el valor original de la variable **`LANG`**.
> 6. Vuelve a abrir una shell como el usuario **`student`**.
> 7. Verifica el valor actual de la variable **`LANG`** escribiendo **`echo $LANG`**.
> 8. Escribe **`vim .bashrc`** para abrir el archivo de configuración `.bashrc`.
> 9. En este archivo, añade la línea **`COLOR=red`** para definir una variable con el nombre **`COLOR`** y asignarle el valor **`red`**. Ten en cuenta que esta variable en realidad no cambia nada en tu sistema; simplemente define una variable.
> 10. Cierra la shell de usuario y abre una nueva shell de usuario.
> 11. Verifica que la variable **`COLOR`** se haya definido ejecutando **`echo $COLOR`**. Como el archivo `.bashrc` se incluye en el procedimiento de inicio de sesión, la variable queda definida tras iniciar sesión.

## Búsqueda de ayuda

En un sistema Linux promedio hay cientos de comandos disponibles —demasiados como para poder recordarlos todos—, por lo que utilizar los recursos de ayuda de tu equipo resulta sumamente importante. El comando **`man`** es el recurso principal para obtener ayuda sobre la sintaxis y el uso de los comandos. Además, puedes mostrar una lista compacta de las opciones de un comando mediante **`command --help`**.

### Uso de `--help`

La forma más rápida de obtener una visión general de cómo usar un comando es ejecutarlo con la opción **`--help`**. Casi todos los comandos muestran un resumen de uso cuando se emplea esta opción. En dicho resumen verás todas las opciones disponibles para el comando. Ten en cuenta que no existe un orden estricto para las opciones; puedes especificarlas en el orden que prefieras.

La lista de opciones que se muestra de esta manera resulta útil principalmente cuando ya tienes una idea general de cómo funciona el comando y necesitas un repaso rápido de las opciones disponibles. No ofrece información detallada que ayude a usuarios que aún no conocen el comando.

> [!tip] Consejo
> Casi todos los comandos ofrecen un breve resumen de ayuda cuando se utiliza la opción **`--help`**. Algunos comandos no admiten esta opción y la consideran errónea. Afortunadamente, estos comandos suelen ser lo bastante amables como para mostrar un mensaje de error en el que aparecen las opciones válidas del comando, lo que en la práctica significa que obtendrás lo que necesitabas de todos modos.

### Uso de `man`

Al trabajar en la línea de comandos de Linux, tarde o temprano tendrás que consultar páginas `man`. El comando **`man`** es lo que hace viable trabajar desde la línea de comandos. Si no sabes cómo utilizar un comando, su página `man` te proporcionará información muy valiosa. Por ejemplo, usa **`man ls`** para obtener más información sobre el uso del comando **`ls`**, y pulsa **`q`** para salir de la página `man`. Esta sección cubre algunos aspectos esenciales de **`man`**.

Para empezar, las partes más importantes de una página `man` suelen encontrarse al final. Allí hallarás dos secciones clave: en muchos casos hay ejemplos; si no hay ejemplos, siempre existe una sección «See Also» (Véase también). Los temas que aparecen ahí corresponden a páginas `man` relacionadas, lo cual resulta muy útil si no has dado exactamente con la página `man` correcta. Para desplazarte al final de la página `man` lo más rápido posible, utiliza el comando **`G`**. También puedes escribir **`/example`** para buscar ejemplos dentro de la página `man`. La Figura 2-2 muestra qué aspecto puede tener el final de una página `man`.

![Figura 2-2 Contenido de ejemplo de una página man](../assets/02fig02.jpg)

***Figura 2-2** Contenido de ejemplo de una página man*

### Búsqueda de la página `man` adecuada

Para encontrar información en las páginas `man`, puedes buscar en la base de datos `mandb` utilizando **`apropos`** o **`man -k`**. Si la base de datos está actualizada, acceder a la información que necesitas resulta sencillo. Basta con escribir **`man -k`** seguido de la palabra clave que deseas buscar. Este comando examina el resumen de todas las páginas `man` almacenadas en la base de datos `mandb`. Si obtienes el mensaje «nothing appropriate» al ejecutar este comando, consulta la sección «Actualización de `mandb`» más adelante en este capítulo antes de continuar. El Ejemplo 2-2 muestra un resultado parcial de este comando.

**Ejemplo 2-2** Búsqueda en páginas `man` con **`man -k`**

```bash
student@server1:~$ man -k partition
proc_partitions (5)  - major and minor numbers of partitions
addpart (8)          - tell the kernel about the existence of a
partition
cfdisk (8)           - display or manipulate a disk partition table
cryptsetup-luksFormat (8) - initialize a LUKS partition and set the
initial passphrase
delpart (8)          - tell the kernel to forget about a partition
fdisk (8)            - manipulate disk partition table
kernel-install (8)   - Add and remove kernel and initrd images to and
from the boot partition
kpartx (8)           - Create device maps from partition tables.
mpartition (1)       - partition an MSDOS hard disk
nvme-boot-part-log (1) - Retrieves a Boot Partition log page from an
NVMe device
parted (8)           - a partition manipulation program
partprobe (8)        - inform the OS of partition table changes
partx (8)            - tell the kernel about the presence and
numbering of on-disk partitions
repart.d (5)         - Partition Definition Files for Automatic
Boot-Time Repartitioning
resizepart (8)       - tell the kernel about the new size of a
partition
sfdisk (8)           - display or manipulate a disk partition table
systemd-gpt-auto-generator (8) - Generator for automatically
discovering and mounting root, /home/, /s...
systemd-repart (8)   - Automatically grow and add partitions, and
generate disk images (DDIs).
systemd-repart.service (8) - Automatically grow and add partitions,
and generate disk images (DDIs).
```

Con la información que te devuelve **`man -k`**, probablemente podrás identificar la página `man` que necesitas consultar para realizar la tarea que buscas. Sin embargo, ten en cuenta que **`man -k`** no es perfecto: solo busca en el breve resumen de cada comando instalado. Si tu palabra clave no aparece en ese resumen, no encontrarás nada y recibirás el mensaje de error «nothing appropriate».

> [!tip] Consejo
> En lugar de usar **`man -k`**, puedes utilizar el comando **`apropos`**, que es equivalente a **`man -k`**.

Cuando usas **`man -k`** para buscar información específica en las páginas `man`, a veces obtendrás una gran cantidad de resultados. Si eso ocurre, conviene filtrarlos un poco utilizando el comando **`grep`**. No obstante, para hacerlo, es importante saber exactamente qué estás buscando.

Las páginas `man` se clasifican en distintas secciones. Las secciones más relevantes para los administradores de sistemas son las siguientes:

> [!important] Tema clave

- **1:** Programas ejecutables o comandos de *shell*
- **5:** Formatos de archivo y convenciones
- **8:** Comandos de administración del sistema

También existen secciones que proporcionan detalles profundos sobre tu sistema Linux, como las dedicadas a llamadas al sistema (*system calls*) y llamadas a bibliotecas (*library calls*). Al usar **`man -k`**, obtendrás resultados de todas estas secciones, pero para tareas generales de administración de sistemas no necesitas esa información. Para limitar los resultados mostrados, tiene sentido usar **`grep`** de modo que solo aparezcan las secciones relevantes para lo que buscas. Así, si buscas el archivo de configuración relacionado con las contraseñas, usa **`man -k password | grep 5`**; o si buscas el comando que un administrador utilizaría para crear particiones, usa **`man -k partition | grep 8`**.

Otra opción útil de `man` es **`-f`**. El comando **`man -f <somecommand>`** muestra una breve descripción del elemento tal como figura en la base de datos `mandb`. Esta descripción puede ayudarte a decidir si esa página `man` contiene la información que estás buscando.

### Actualización de `mandb`

Como se mencionó anteriormente, al usar el comando **`man -k`** se consulta la base de datos `mandb`. Esta base de datos se crea automáticamente mediante una tarea programada. En ocasiones, es posible que busques algo que evidentemente debería estar documentado, pero solo recibas el mensaje «nothing appropriate». Si eso sucede, quizá debas actualizar manualmente la base de datos `mandb`. Hacerlo es sencillo: ejecuta el comando **`mandb`** como `root` sin ningún argumento. Comprobará si se han instalado nuevas páginas `man` y actualizará la base de datos `mandb` en consecuencia.

> [!tip] Consejo
> No intentes memorizar todos los comandos necesarios para realizar tareas concretas. En su lugar, memoriza cómo encontrar dichos comandos y cómo localizar qué página `man` leer para obtener más información sobre ellos. En el Ejercicio 2-7 verás cómo funciona esto.

Supón que estás buscando un comando con **`man -k`**, pero lo único que obtienes es el mensaje «nothing appropriate» y no recuerdas cómo solucionarlo. El Ejercicio 2-7 muestra qué puedes hacer en ese caso.

> [!example] Ejercicio 2-7: Uso de `man -k`
> 1. Asegúrate de haber iniciado sesión con la cuenta **`student`**.
> 2. Suponiendo que **`man -k`** no te devuelva el resultado esperado, tiene sentido consultar la página `man` del comando **`man`** para obtener información adicional sobre **`man -k`**. Escribe **`man man`** para abrir la página `man` de **`man`**. Una vez dentro, escribe **`/-k`** para buscar una descripción de la opción **`-k`**. Pulsa **`n`** varias veces hasta llegar a la línea que describe dicha opción. Verás que **`man -k`** es equivalente a **`apropos`** y que puedes leer la página `man` de **`apropos`** para más detalles. Por tanto, pulsa **`q`** para salir de esta página `man`.
> 3. Escribe **`man apropos`** y lee los primeros párrafos de la descripción. Verás que la base de datos en la que busca **`apropos`** se actualiza mediante el programa **`mandb`**.
> 4. Escribe **`man mandb`**. Esta página `man` explica cómo ejecutar **`mandb`** para actualizar la base de datos `mandb`. Como podrás leer, todo lo que necesitas hacer es escribir **`mandb`**, y el comando hará el trabajo por ti.
> 5. Escribe **`sudo mandb`** para actualizar la base de datos `mandb`. Introduce tu contraseña cuando **`sudo`** te la solicite. Observa que no se añadirán muchas páginas `man` si la base de datos `mandb` ya estaba actualizada.

### Uso de RHEL Lightspeed

Desde RHEL 10 existe una nueva forma de obtener ayuda: RHEL Lightspeed. Se basa en inteligencia artificial (IA) y, mediante el comando **`c`**, puedes formular cualquier pregunta al sistema de IA proporcionado por Red Hat. Sin embargo, esta herramienta no te servirá en el examen RHCSA, ya que para usar RHEL Lightspeed necesitas estar conectado a Internet, mientras que en el examen trabajarás en un entorno sin conexión (*offline*).

Para usar RHEL Lightspeed también debes registrar tu sistema, puesto que solo tendrás acceso a los servidores de IA de Red Hat con una suscripción válida de RHEL. Tras registrarlo con el comando **`sudo subscription-manager register`**, puedes ejecutar **`sudo dnf install command-line-assistant`** y, a continuación, hacer cualquier pregunta usando el comando **`c`**. Siéntete libre de probarlo, pero ten en cuenta que para los ejercicios de capítulos posteriores de este libro deberás trabajar en un servidor que no esté registrado. En el Ejemplo 2-3 puedes ver un ejemplo de un *prompt* de RHEL Lightspeed.

**Ejemplo 2-3** Uso de RHEL Lightspeed

```bash
student@server1:~$ c "how do i create a user with the name santos and
make sure this user has administrator privileges"
-++ Asking RHEL Lightspeed
This feature uses AI technology. Do not include any personal information
or other sensitive information
in your input. Interactions may be used to improve Red Hat's products
or services.
-----------------------------------------------------------------------
To create a new user named santos with administrator privileges in
Red Hat Enterprise Linux (RHEL), follow these steps:
 
1. Create the user:
 
   Open a terminal and run the following command as root or with
sudo:
 
   ``bash
   useradd -m santos
   `
 
   This command creates the user's home directory (-m) if it doesn't
already exist.
 
2. Set a password for the user:
```

## Resumen

En este capítulo has leído sobre tareas esenciales de administración en Linux. Aprendiste algunos fundamentos importantes del *shell*, como la redirección de E/S, el trabajo con el historial y la gestión del entorno. También aprendiste a editar archivos de texto con el editor **`vim`** o **`nano`**. En la última parte del capítulo, aprendiste a buscar información usando **`man`** y comandos relacionados.

---

## Tareas de preparación para el examen

Como se menciona en la sección «Cómo usar este libro» de la Introducción, dispones de varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 2-5 recoge una referencia de estos temas clave y el número de página donde se encuentra cada uno.

> [!important] Tema clave

**Tabla 2-5** Temas clave del Capítulo 2

| Elemento de tema clave | Descripción |
| --- | --- |
| Tabla 2-4 | Comandos esenciales de **`vim`** |
| Lista | Secciones importantes en **`man`** |

## Completar tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de respuestas de tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completas para que puedas comprobar tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[shell](../Ap%C3%A9ndices/Glosario.md#^gloss232)

[Bash](../Ap%C3%A9ndices/Glosario.md#^gloss019)

[comando interno](../Ap%C3%A9ndices/Glosario.md#^gloss109)

[comando externo](../Ap%C3%A9ndices/Glosario.md#^gloss074)

[`$PATH`](../Ap%C3%A9ndices/Glosario.md#^gloss001)

[STDIN](../Ap%C3%A9ndices/Glosario.md#^gloss246)

[STDOUT](../Ap%C3%A9ndices/Glosario.md#^gloss247)

[STDERR](../Ap%C3%A9ndices/Glosario.md#^gloss245)

redirección

[descriptor de archivo](../Ap%C3%A9ndices/Glosario.md#^gloss078)

[archivo de dispositivo](../Ap%C3%A9ndices/Glosario.md#^gloss055)

[pipe](../Ap%C3%A9ndices/Glosario.md#^gloss176)

[entorno](../Ap%C3%A9ndices/Glosario.md#^gloss067)

[variable](../Ap%C3%A9ndices/Glosario.md#^gloss285)

[login shell](../Ap%C3%A9ndices/Glosario.md#^gloss136)

[subshell](../Ap%C3%A9ndices/Glosario.md#^gloss251)

## Preguntas de repaso

Las preguntas que siguen tienen como objetivo ayudarte a poner a prueba tu conocimiento de los conceptos, la terminología y la amplitud de lo aprendido. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que-R1)**. ¿Qué es una variable? ^ch02que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que-R2)**. ¿Qué comando te permite encontrar la página `man` correcta a partir de una palabra clave? ^ch02que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que-R3)**. ¿Qué archivo debes modificar si quieres que una variable quede establecida para el usuario `bob` cuando este inicie sesión? ^ch02que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que-R4)**. Al analizar cómo usar un comando, lees que la documentación se mantiene con el sistema Techinfo. ¿Cómo puedes leer esa información? ^ch02que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que-R5)**. ¿Cuál es el nombre del archivo donde Bash almacena su historial? ^ch02que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que-R6)**. ¿Qué comando te permite actualizar la base de datos que contiene las palabras clave de `man`? ^ch02que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que-R7)**. ¿Cómo puedes deshacer la última modificación aplicada en **`vim`**? ^ch02que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que-R8)**. ¿Qué puedes añadir a un comando para asegurarte de que no muestre ningún mensaje de error, asumiendo que tampoco te interesa conservar la información de dichos mensajes? ^ch02que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que-R9)**. ¿Cómo se lee el contenido actual de la variable **`$PATH`**? ^ch02que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch02que-R10)**. ¿Cómo repites el último comando que utilizaste y que contiene la cadena *dog* en alguna parte del comando? ^ch02que-R10a

---

## Laboratorio de fin de capítulo

Ahora ya has aprendido algunas de las habilidades básicas más importantes que debe dominar un administrador de Linux. Aplica estas habilidades realizando el siguiente laboratorio de fin de capítulo. Los laboratorios de fin de capítulo no tienen soluciones; deberías ser capaz de completarlos sin ayuda adicional.

## Laboratorio 2.1

1. Modifica el entorno de tu *shell* para que en cada *subshell* que se inicie quede definida una variable. El nombre de la variable debe ser **`COLOR`** y su valor debe establecerse en **`red`**. Comprueba que funciona correctamente.
2. Utiliza las herramientas adecuadas para encontrar el comando que puedes usar para cambiar la contraseña de un usuario. ¿Necesitas permisos de `root` para usar este comando?
3. Desde tu directorio personal (*home*), escribe el comando `ls -al wergihl *` y asegúrate de que tanto los errores como la salida normal se redirijan a un archivo con el nombre `/tmp/lsoutput`.

---

[← Cap. 01](01%20-%20Instalar%20Red%20Hat%20Enterprise%20Linux.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 03 →](03%20-%20Herramientas%20Esenciales%20de%20Gesti%C3%B3n%20de%20Archivos.md)
