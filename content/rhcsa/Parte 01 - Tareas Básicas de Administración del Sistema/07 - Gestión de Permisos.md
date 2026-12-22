---
title: "Capítulo 7: Gestión de Permisos"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 01 - Tareas Básicas de Administración del Sistema"
chapter: 7
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - permisos
  - acl
---

# Capítulo 7: Gestión de Permisos

[← Cap. 06](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 08 →](08%20-%20Configuraci%C3%B3n%20de%20Redes.md)

En este capítulo se tratan los siguientes temas:

- Gestión de la propiedad de archivos
- Gestión de permisos básicos
- Gestión de permisos avanzados
- Configuración de permisos predeterminados con **`umask`**
- Trabajo con atributos extendidos de usuario

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Gestionar permisos predeterminados
- Listar, establecer y modificar permisos estándar `ugo`/`rwx`
- Crear y configurar directorios con set-GID para colaboración
- Diagnosticar y corregir problemas de permisos de archivos

Para acceder a archivos en Linux, se utilizan permisos. Estos permisos se asignan a tres entidades: el propietario del archivo (usuario), el grupo propietario y la entidad de otros (que corresponde a todos los demás). En este capítulo aprenderás cómo aplicar permisos. El capítulo comienza con una visión general de los permisos básicos, tras la cual se analizan los permisos especiales. Al final del capítulo aprenderás a configurar permisos predeterminados mediante **`umask`** y a gestionar atributos extendidos de usuario.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer todo este capítulo en detalle o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de conocimientos en estos temas, lee el capítulo completo. La Tabla 7-1 enumera los encabezados principales de este capítulo y sus preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 7-1** Correspondencia entre secciones y preguntas del cuestionario «¿Ya sé esto?»

| Sección de temas fundamentales | Preguntas |
| --- | --- |
| Gestión de la propiedad de archivos | 1–3 |
| Gestión de permisos básicos | 4–5 |
| Gestión de permisos avanzados | 6–7 |
| Configuración de permisos predeterminados con **`umask`** | 8–9 |
| Trabajo con atributos extendidos de usuario | 10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que1)**. Un usuario necesita trabajar en una sesión en la que todos los archivos nuevos que cree tengan como grupo propietario al grupo `sales`, hasta que se cierre la sesión. ¿Qué comando lograría esto? ^ch07que1a

- **a**. **`chgrp sales`**
- **b**. **`setgid sales`**
- **c**. **`newgrp sales`**
- **d**. **`setgroup sales`**

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que2)**. ¿Qué comando te permite encontrar todos los archivos de un sistema que pertenecen a la usuaria `linda`? ^ch07que2a

- **a**. **`find / -user linda`**
- **b**. **`find / -uid linda`**
- **c**. **`ls -l | grep linda`**
- **d**. **`ls -R | find linda`**

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que3)**. ¿Qué comando NO asigna la propiedad de grupo al grupo `sales` para el archivo `myfile`? ^ch07que3a

- **a**. **`chgrp sales myfile`**
- **b**. **`chown .sales myfile`**
- **c**. **`chgrp myfile sales`**
- **d**. **`chown :sales myfile`**

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que4)**. ¿Qué comando se utilizaría para conceder permisos de lectura y escritura al usuario propietario y al grupo propietario, y ningún permiso a los demás? ^ch07que4a

- **a**. **`chown 007 filename`**
- **b**. **`chmod 077 filename`**
- **c**. **`chmod 660 filename`**
- **d**. **`chmod 770 filename`**

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que5)**. Quieres aplicar el permiso de ejecución de forma recursiva, de modo que solo todos los subdirectorios —y no los archivos dentro de esos directorios— reciban el permiso de ejecución. ¿Cómo puedes hacerlo? ^ch07que5a

- **a**. Usar `chmod +x */`
- **b**. Usar `chmod +X *`
- **c**. Usar **`umask 444`** y luego usar `chmod +x *`
- **d**. Usar **`umask 444`** y a continuación usar `chmod +X *`

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que6)**. ¿Qué comando te permite establecer el permiso SGID en un directorio? ^ch07que6a

- **a**. **`chmod u+s /dir`**
- **b**. **`chmod g-s /dir`**
- **c**. **`chmod g+s /dir`**
- **d**. **`chmod 1770 /dir`**

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que7)**. Mientras revisas la configuración actual de permisos, notas que el archivo del programa **`passwd`** tiene establecido el permiso de ejecución. ¿Qué deberías hacer? ^ch07que7a

- **a**. Ejecutar un análisis de seguridad en tu sistema, porque evidentemente algo está mal.
- **b**. Revisar los logs del sistema para averiguar quién ha aplicado erróneamente este permiso.
- **c**. Comprobar si el permiso de ejecución también está establecido. Si no es así, no es un problema grave.
- **d**. Nada, porque el archivo del programa **`passwd`** necesita el permiso SUID para poder actualizar contraseñas en el archivo protegido `/etc/shadow`.

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que8)**. ¿Cómo puedes asegurarte de que el usuario `root` tenga un **`umask`** distinto al de los usuarios ordinarios? ^ch07que8a

- **a**. No tienes que hacer nada; esto ocurre de forma predeterminada.
- **b**. Configurar el **`umask`** predeterminado en `/etc/login.defs`.
- **c**. Configurar un **`umask`** específico para el usuario `root` en el archivo `~/bash_profile`.
- **d**. Usar una sentencia **`if`** para aplicar un **`umask`** específico al usuario `root` en el archivo `/etc/profile`.

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que9)**. ¿Cuál de las siguientes configuraciones de **`umask`** cumple estos requisitos? ^ch07que9a

- Concede todos los permisos al propietario del archivo
- Concede permisos de lectura al grupo propietario del archivo
- No concede ningún permiso a otros

- **a**. 740
- **b**. 750
- **c**. 027
- **d**. 047

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que10)**. ¿Qué comando te permite comprobar todos los atributos establecidos actualmente en `myfile`? ^ch07que10a

- **a**. **`ls --attr myfile`**
- **b**. **`getattr myfile`**
- **c**. **`lsattr myfile`**
- **d**. **`listattr myfile`**

---

## Temas fundamentales

## Gestión de la propiedad de archivos

Antes de hablar de permisos, necesitas comprender el papel de la *[propiedad](../Ap%C3%A9ndices/Glosario.md#^gloss161)* de archivos y directorios. La propiedad de archivos y directorios es fundamental para trabajar con permisos. En esta sección, primero aprenderás cómo visualizar la propiedad. Después aprenderás a cambiar la propiedad de usuario y de grupo en archivos y directorios.

### Visualización de la propiedad

En Linux, cada archivo y cada directorio tiene dos propietarios: un usuario propietario y un grupo propietario. Aparte de eso, existe la entidad «otros» (*others*), que también se considera una entidad para determinar los permisos que tiene un usuario. En conjunto, los propietarios de usuario, grupo y otros (`ugo`) se muestran al listar los permisos con el comando **`ls -l`**.

Estos propietarios se asignan cuando se crea un archivo o directorio. Al crearlo, el usuario que crea el archivo se convierte en el usuario propietario, y el grupo primario de ese usuario se convierte en el grupo propietario. Para determinar si tú, como usuario, tienes permisos sobre un archivo o directorio, el *shell* comprueba la propiedad. Esto ocurre en el siguiente orden:

1. El *shell* comprueba si eres el usuario propietario del archivo al que quieres acceder, al que también se denomina el *usuario* del archivo. Si eres ese usuario, obtienes los permisos establecidos para el usuario y el *shell* no sigue buscando.
2. Si no eres el usuario propietario, el *shell* comprueba si eres miembro del grupo propietario, al que también se denomina el *grupo* del archivo. Si eres miembro del grupo, obtienes acceso al archivo con los permisos del grupo y el *shell* no sigue buscando.
3. Si no eres ni el usuario propietario ni miembro del grupo propietario, obtienes los permisos de la entidad de otros.

Para ver las asignaciones actuales de propiedad, puedes usar el comando **`ls -l`**. Este comando muestra el usuario propietario y el grupo propietario. En el Ejemplo 7-1 puedes ver la configuración de propiedad de los directorios en `/home`.

**Ejemplo 7-1** Visualización de la propiedad actual de archivos

```bash
[root@server1 home]# ls -l
total 8
drwx------. 3 bob bob             74 Feb 6 10:13 bob
drwx------. 3 caroline caroline  74 Feb 6 10:13 caroline
drwx------. 3 fozia fozia        74 Feb 6 10:13 fozia
drwx------. 3 lara lara          74 Feb 6 10:13 lara
drwx------. 5 lisa lisa          4096 Feb 6 10:12 lisa
drwx------. 14 user user         4096 Feb 5 10:35 user
```

Con el comando **`ls`** puedes mostrar la propiedad de los archivos de un directorio concreto. En ocasiones puede resultar útil obtener una lista de todos los archivos del sistema que pertenecen a un usuario o grupo determinado. Para ello, puedes usar **`find`** con el argumento **`-user`**. Por ejemplo, el siguiente comando muestra todos los archivos cuyo propietario es la usuaria `linda`:

```text
find / -user linda -type f
```

También puedes usar **`find`** para buscar archivos que tengan un grupo específico como propietario. Por ejemplo, el siguiente comando busca todos los archivos que pertenecen al grupo `users`:

```text
find / -group users -type f
```

### Cambio de la propiedad de usuario

Para aplicar los permisos adecuados, lo primero que debes considerar es la propiedad. Para modificarla, puedes usar el comando **`chown`**. La sintaxis de este comando no es difícil de entender:

```bash
chown who what
```

Por ejemplo, el siguiente comando cambia la propiedad del archivo (o directorio) `files` a la usuaria `linda`:

```bash
chown linda files
```

El comando **`chown`** tiene varias opciones, de las cuales una es especialmente útil: **`-R`**. Quizás adivines qué hace, ya que esta opción también está disponible en muchos otros comandos. Permite establecer la propiedad de forma recursiva, lo que posibilita asignar la propiedad del directorio actual y de todo lo que se encuentra debajo de él. El siguiente comando cambia la propiedad del directorio `/files` y de todo lo que contiene a la usuaria `linda`:

```bash
chown -R linda /files
```

### Cambio de la propiedad de grupo

En realidad, existen dos formas de cambiar la propiedad de grupo. Puedes hacerlo usando **`chown`**, pero también hay un comando específico llamado **`chgrp`** que realiza esa tarea. Si quieres usar el comando **`chown`**, coloca un **`.`** o **`:`** delante del nombre del grupo. El siguiente comando cambia el grupo propietario del directorio `/home/account` al grupo `account`:

```bash
chown .account /home/account
```

Puedes usar **`chown`** para cambiar la propiedad de usuario y/o de grupo de varias maneras, como se resume a continuación:

- **`chown lisa myfile`** Establece a la usuaria `lisa` como propietaria de `myfile`
- **`chown lisa.sales myfile`** Establece a la usuaria `lisa` como usuaria propietaria y al grupo `sales` como grupo propietario de `myfile`
- **`chown lisa:sales myfile`** Establece a la usuaria `lisa` como usuaria propietaria y al grupo `sales` como grupo propietario de `myfile`
- **`chown .sales myfile`** Establece al grupo `sales` como grupo propietario de `myfile` sin cambiar el usuario propietario
- **`chown :sales myfile`** Establece al grupo `sales` como grupo propietario de `myfile` sin cambiar el usuario propietario

También puedes usar el comando **`chgrp`** para cambiar la propiedad de grupo. Observa el siguiente ejemplo, donde se utiliza **`chgrp`** para asignar la propiedad de grupo del directorio `/home/account` al grupo `account`:

```text
chgrp account /home/account
```

Al igual que con **`chown`**, también puedes usar la opción **`-R`** con **`chgrp`** para cambiar la propiedad de grupo de forma recursiva.

### Comprensión de la propiedad predeterminada

Es posible que hayas notado que, cuando un usuario crea un archivo, se aplica una propiedad predeterminada. El usuario que crea el archivo se convierte automáticamente en el usuario propietario, y el grupo primario de ese usuario se convierte automáticamente en el grupo propietario. Normalmente, se trata del grupo definido en el archivo `/etc/passwd` como grupo primario del usuario. Sin embargo, si el usuario es miembro de más grupos, puede utilizar el comando **`newgrp`** para cambiar su grupo primario efectivo, de modo que los archivos nuevos reciban ese nuevo grupo primario como grupo propietario.

Para mostrar el grupo primario actual, un usuario puede utilizar el comando **`groups`**. De los grupos listados, el grupo primario es el primer nombre que aparece después del carácter `:`:

```bash
[root@server1 ~]# groups lisa
lisa : lisa account sales
```

Si la usuaria actual `linda` quiere cambiar su grupo primario efectivo, puede ejecutar el comando **`newgrp`** seguido del nombre del grupo que desea establecer como nuevo grupo primario efectivo. Esto abrirá un nuevo *shell* en el que estará activo el nuevo grupo primario temporal. Este grupo seguirá utilizándose como grupo primario efectivo hasta que la usuaria `linda` ejecute el comando **`exit`** o cierre sesión. El Ejemplo 7-2 muestra cómo utiliza este comando para convertir `sales` en su grupo primario efectivo.

**Ejemplo 7-2** Uso de **`newgrp`** para cambiar el grupo primario efectivo

```bash
[lisa@server1 ~]$ groups
lisa account sales
[lisa@server1 ~]$ newgrp sales
[lisa@server1 ~]$ groups
sales lisa account
[lisa@server1 ~]$ touch file1
[lisa@server1 ~]$ ls -l
total 0
-rw-r--r--. 1 lisa sales 0 Feb 6 10:06 file1
```

Después de cambiar el grupo primario efectivo, todos los archivos nuevos que cree el usuario recibirán ese grupo como grupo propietario. Para volver a la configuración original del grupo primario, usa **`exit`**.

Para poder utilizar el comando **`newgrp`**, el usuario debe ser miembro de ese grupo. De forma alternativa, se puede establecer una contraseña de grupo mediante el comando **`gpasswd`**, aunque esto es poco habitual. Si un usuario ejecuta el comando **`newgrp`** pero no es miembro del grupo de destino, el *shell* solicitará la contraseña del grupo. Tras introducir la contraseña correcta del grupo, se establecerá el nuevo grupo primario efectivo.

## Gestión de permisos básicos

El sistema de permisos de Linux se inventó en la década de 1970. Como las necesidades informáticas en aquellos años eran limitadas, el sistema básico de permisos que se creó también era bastante limitado. Este sistema básico utiliza tres permisos que se pueden aplicar a archivos y directorios. En esta sección aprenderás cómo funciona el sistema y cómo modificar estos permisos.

### Comprensión de los permisos de lectura, escritura y ejecución

Los tres *[permisos](../Ap%C3%A9ndices/Glosario.md#^gloss171)* básicos permiten a los usuarios leer, escribir y ejecutar archivos. El efecto de estos permisos difiere según se apliquen a archivos o a directorios. Cuando se aplica a un archivo, el permiso de lectura otorga el derecho a abrir el archivo para verlo. Por lo tanto, puedes leer su contenido, pero también significa que tu equipo puede abrir el archivo para hacer algo con él. Por ejemplo, un archivo de programa que necesite acceder a una biblioteca requiere acceso de lectura a dicha biblioteca. De esto se deduce que el permiso de lectura es el permiso más básico que necesitas para trabajar con archivos.

Cuando se aplica a un directorio, el permiso de lectura te permite listar el contenido de ese directorio. Debes tener en cuenta que este permiso no te permite leer también los archivos dentro del directorio. El sistema de permisos de Linux no contempla la *[herencia](../Ap%C3%A9ndices/Glosario.md#^gloss103)*, y la única forma de leer un archivo es mediante los permisos de lectura sobre ese archivo. Sin embargo, para abrir un archivo para lectura, es necesario tener permisos de lectura y de ejecución sobre el directorio, ya que de lo contrario no podrías ver el archivo.

Como probablemente puedas imaginar, el permiso de escritura, cuando se aplica a un archivo, te permite modificar su contenido. Dicho de otro modo, el permiso de escritura permite modificar el contenido de archivos existentes. Sin embargo, no te permite crear ni eliminar archivos nuevos. Para hacer eso, necesitas permiso de escritura en el directorio donde quieres crear el archivo. Para modificar los permisos de un archivo, no necesitas permisos sobre el archivo; solo tienes que ser el propietario o `root`. En los directorios, este permiso también te permite crear y eliminar nuevos subdirectorios.

El permiso de ejecución es lo que necesitas para ejecutar un archivo de programa. Además, necesitas el permiso de ejecución en un directorio si quieres hacer cualquier operación dentro de ese directorio. El permiso de ejecución nunca se establece por defecto en los archivos, lo que hace que Linux sea casi completamente inmune a los virus. Solo el usuario propietario y el usuario `root` pueden aplicar el permiso de ejecución.

Mientras que tener permiso de ejecución en archivos significa que puedes ejecutar un archivo de programa, aplicarlo a un directorio significa que puedes usar el comando **`cd`** para entrar en ese directorio. Esto implica que el permiso de ejecución es un permiso importante para los directorios, y verás que normalmente se aplica como permiso predeterminado en ellos. Sin él, no hay manera de cambiar a ese directorio. La Tabla 7-2 resume el uso de los permisos básicos.

> [!important] Tema clave

**Tabla 7-2** Uso de los permisos de lectura, escritura y ejecución

| Permiso | Aplicado a archivos | Aplicado a directorios |
| --- | --- | --- |
| Lectura | Ver el contenido del archivo | Listar el contenido del directorio |
| Escritura | Modificar el contenido de un archivo | Crear y eliminar archivos y subdirectorios |
| Ejecución | Ejecutar un archivo de programa | Entrar en el directorio |

### Aplicación de los permisos de lectura, escritura y ejecución

Para aplicar permisos, utilizas el comando **`chmod`**. Al usar **`chmod`**, puedes establecer permisos para usuario, grupo y otros. Puedes utilizar este comando en dos modos: el modo relativo y el modo absoluto. En el modo absoluto se emplean tres dígitos para establecer los permisos básicos. Los tres dígitos se aplican respectivamente a usuario, grupo y otros. La Tabla 7-3 ofrece un resumen de los permisos y su representación numérica.

> [!important] Tema clave

**Tabla 7-3** Representación numérica de los permisos

| Permiso | Representación numérica |
| --- | --- |
| Lectura | 4 |
| Escritura | 2 |
| Ejecución | 1 |

Al establecer permisos, calcula el valor que necesitas. Por ejemplo, si deseas establecer lectura, escritura y ejecución para el usuario, lectura y ejecución para el grupo, y lectura y ejecución para otros en el archivo `somefile`, utiliza el siguiente comando **`chmod`**:

```bash
chmod 755 somefile
```

Cuando usas **`chmod`** de esta manera, todos los permisos actuales se reemplazan por los permisos que especificas. Si quieres modificar permisos en relación con los permisos actuales, puedes usar **`chmod`** en modo relativo. Al usar **`chmod`** en modo relativo, trabajas con tres indicadores para especificar qué quieres hacer:

- Primero especificas para quién quieres cambiar los permisos. Para ello puedes elegir entre usuario (**`u`**), grupo (**`g`**), otros (**`o`**) y todos (**`a`**).
- Luego utilizas un operador para añadir o quitar permisos del modo actual, o para establecerlos de forma absoluta.
- Al final usas **`r`**, **`w`** y **`x`** para indicar qué permisos deseas establecer.

Al cambiar permisos en modo relativo, puedes omitir la parte de «a quién» para añadir o quitar un permiso a todas las entidades. Por ejemplo, el siguiente comando añade el permiso de ejecución a todos los usuarios:

```bash
chmod +x somefile
```

Al trabajar en modo relativo, también puedes utilizar comandos más complejos. Por ejemplo, el siguiente comando añade el permiso de escritura al grupo y quita el de lectura a otros:

```bash
chmod g+w,o-r somefile
```

Cuando se aplica de forma recursiva, el permiso de ejecución requiere especial atención. En el siguiente procedimiento puedes comprobar por qué:

1. Abre un *shell* de `root` y escribe **`mkdir ~/files`**
2. Ejecuta `cp /etc/[a-e]* ~/files`. Ignora los errores y advertencias que aparezcan.
3. Escribe `ls -l ~/files/*` y observa los permisos establecidos en los archivos. Deberías notar que los archivos actualmente no son ejecutables.
4. Ejecuta **`chmod -R a+x ~/files`**
5. Escribe `ls -l ~/files/*` de nuevo. Observarás que todos los archivos también se han vuelto ejecutables.

El hecho de que los archivos se vuelvan ejecutables de manera descontrolada supone un grave problema de seguridad. Por ese motivo, si deseas aplicar el permiso de ejecución de forma recursiva, debes aplicarlo como `X` (también conocido como «`X` especial»), y no como `x`. Así que, en lugar de usar **`chmod -R a+x files`**, usa **`chmod -R a+X files`**. Esto garantiza que los subdirectorios obtengan el permiso de ejecución, pero que dicho permiso no se aplique a ningún archivo.

En el Ejercicio 7-1 aprenderás a trabajar con permisos básicos creando una estructura de directorios para los usuarios y grupos que creaste en los laboratorios de la lección 6. También asignarás los permisos correctos a estos directorios.

> [!example] Ejercicio 7-1: Gestión de permisos básicos
> 1. Desde un *shell* de `root`, escribe **`mkdir -p /data/sales /data/account`**.
> 2. Antes de establecer los permisos, cambia los propietarios de estos directorios usando **`chown linda:sales /data/sales`** y **`chown linda:account /data/account`**.
> 3. Establece los permisos para permitir que el usuario y el grupo propietarios escriban archivos en estos directorios y deniega todo acceso a los demás: **`chmod 770 /data/sales`** y luego **`chmod 770 /data/account`**.
> 4. Usa **`su - laura`** para cambiar a la usuaria `laura` y entra en el directorio `/data/account`. Usa **`touch emptyfile`** para crear un archivo en este directorio. ¿Funciona? Escribe **`groups`** para averiguar por qué.
> 5. Todavía como la usuaria `laura`, ejecuta **`cd /data/sales`** y usa **`touch emptyfile`** para crear un archivo en este directorio. ¿Funciona? Escribe **`groups`** para averiguar por qué.

## Gestión de permisos avanzados

Además de los permisos básicos que acabas de estudiar, Linux cuenta también con un conjunto de permisos avanzados. No son permisos que vayas a configurar con frecuencia, pero en ocasiones aportan un complemento útil para resolver escenarios más complejos. En esta sección aprenderás cuáles son y cómo establecerlos.

### Comprender los permisos avanzados

Existen tres permisos avanzados. El primero es el permiso *set user ID* (SUID). De forma predeterminada, un usuario que ejecuta un archivo ejecutable lo hace con sus propios permisos. Para los usuarios normales, esto suele significar que el uso del programa está restringido. Sin embargo, en algunos casos el usuario necesita permisos especiales únicamente para ejecutar una tarea determinada.

Considera, por ejemplo, la situación en la que un usuario necesita cambiar su contraseña. Para lograrlo, debe escribir su nueva contraseña en el archivo `/etc/shadow`. No obstante, este archivo no tiene permisos de escritura para los usuarios que no disponen de privilegios de `root`:

```bash
[root@hnl ~]# ls -l /etc/shadow
----------. 1 root root 1184 Apr 30 16:54 /etc/shadow
```

El permiso SUID ofrece una solución para este problema. En la utilidad `/usr/bin/passwd`, este permiso viene aplicado de forma predeterminada. Esto significa que, cuando un usuario cambia su contraseña, adquiere temporalmente permisos de `root` porque el propietario de `/usr/bin/passwd` es el usuario `root`, lo que le permite escribir en el archivo `/etc/shadow`. Con **`ls -l`** puedes ver el permiso SUID como una **`s`** en la posición donde normalmente esperarías ver la **`x`** de los permisos del usuario (la **`s`** minúscula indica que están activados tanto SUID como el permiso de ejecución, mientras que una **`S`** mayúscula indica que solo está activado SUID):

```bash
[root@hnl ~]# ls -l /usr/bin/passwd
-rwsr-xr-x. 1 root root 32680 Jan 28 /usr/bin/passwd
```

El permiso SUID puede parecer útil (y lo es en casos muy concretos), pero al mismo tiempo resulta potencialmente peligroso. Si se aplica de forma incorrecta, podrías otorgar permisos de `root` por accidente. Por lo tanto, recomiendo utilizarlo únicamente con extremo cuidado o, mejor aún, no aplicarlo nunca a ningún archivo. Viene establecido en algunos archivos del sistema operativo y debe mantenerse ahí, pero en realidad no existe ninguna buena razón para configurarlo manualmente en archivos.

El segundo permiso especial es *set group ID* (SGID). Este permiso tiene dos efectos. Si se aplica a un archivo ejecutable, concede al usuario que lo ejecuta los permisos del grupo propietario de dicho archivo. Así pues, SGID puede lograr más o menos lo mismo que SUID. Sin embargo, apenas se utiliza con este propósito. Al igual que ocurre con el permiso SUID, SGID se aplica de forma predeterminada a algunos archivos del sistema.

Cuando se aplica a un directorio, SGID resulta muy útil, ya que permite establecer la propiedad de grupo predeterminada para los archivos y subdirectorios que se creen dentro de ese directorio. De forma predeterminada, cuando un usuario crea un archivo, el grupo primario efectivo del usuario se asigna como grupo propietario de ese archivo. Esto no siempre es práctico, sobre todo porque en Red Hat Enterprise Linux los usuarios tienen como grupo primario un grupo con el mismo nombre que el usuario y del cual son el único miembro. En consecuencia, por defecto, los archivos que crea un usuario no se comparten a nivel de grupo con nadie más.

Imagina una situación en la que las usuarias `linda` y `lori` trabajan en el departamento de contabilidad y ambas son miembros del grupo `account`. De forma predeterminada, estas usuarias pertenecen a su grupo privado, del cual son el único miembro. Sin embargo, ambas pertenecen también al grupo de contabilidad como grupo secundario.

En la configuración predeterminada, cuando cualquiera de estas usuarias crea un archivo, su grupo primario se convierte en el propietario. Por ello, por defecto, la usuaria `linda` no puede acceder a los archivos que ha creado `lori` y viceversa. No obstante, si creas un directorio compartido de grupo (por ejemplo, `/groups/account`) y te aseguras de aplicar el permiso SGID a ese directorio y de establecer el grupo `account` como su grupo propietario, todos los archivos creados en ese directorio y en todos sus subdirectorios recibirán automáticamente el grupo de contabilidad como grupo propietario predeterminado. Por ese motivo, SGID es un permiso muy útil para los directorios compartidos de grupo.

El permiso SGID aparece en la salida de **`ls -l`** como una **`s`** en la posición donde normalmente se encuentra el permiso de ejecución de grupo (una **`s`** minúscula indica que están establecidos tanto SGID como ejecución, mientras que una **`S`** mayúscula indica que solo está establecido SGID):

```bash
[root@hnl data]# ls -ld account
drwxr-sr-x. 2 root account 4096 Apr 30 21:28 account
```

El tercero de los permisos especiales es el *sticky bit*. Este permiso sirve para proteger los archivos frente a eliminaciones accidentales en entornos donde varios usuarios tienen permisos de escritura en el mismo directorio. Si se aplica el *sticky bit*, un usuario solo puede eliminar un archivo si es el usuario propietario del archivo o del directorio que lo contiene. Por esta razón, el *sticky bit* viene aplicado de forma predeterminada al directorio `/tmp`, y también resulta muy útil en directorios compartidos de grupo.

Sin el *sticky bit*, si un usuario puede crear archivos en un directorio, también puede eliminar archivos de ese directorio. En un entorno de grupo compartido, esto puede ser problemático. Imagina de nuevo a las usuarias `linda` y `lori`, que tienen permisos de escritura en el directorio `/data/account` gracias a su pertenencia al grupo de contabilidad. Como resultado, la usuaria `linda` podría eliminar archivos creados por `lori` y viceversa.

Cuando aplicas el *sticky bit*, un usuario solo puede eliminar archivos si se cumple una de las siguientes condiciones:

- El usuario tiene acceso de `root`.
- El usuario es el propietario del archivo.
- El usuario es el propietario del directorio donde reside el archivo.

Al ejecutar **`ls -l`**, puedes ver el *sticky bit* como una **`T`** en la posición donde normalmente aparece el permiso de ejecución para otros (una **`t`** minúscula indica que están activados tanto el *sticky bit* como el permiso de ejecución para la entidad *others*, mientras que una **`T`** mayúscula indica que solo está activado el *sticky bit*):

```bash
[root@hnl data]# ls -ld account/
drwxr-sr-T 2 root account 4096 Apr 30 21:28 account/
```

> [!tip] Consejo
> Asegúrate de dominar la gestión de estos permisos avanzados. Los objetivos del examen RHCSA mencionan específicamente que debes saber utilizar SGID para crear un directorio compartido de grupo.

### Aplicar permisos avanzados

Para aplicar SUID, SGID y *sticky bit*, también puedes utilizar **`chmod`**. SUID tiene el valor numérico `4`, SGID tiene el valor numérico `2` y *sticky bit* tiene el valor numérico `1`. Si deseas aplicar estos permisos, debes pasar un argumento de cuatro dígitos a **`chmod`**, donde el primer dígito corresponde a los permisos especiales. Por ejemplo, la siguiente línea añade el permiso SGID a un directorio y establece `rwx` para el usuario y `rx` para el grupo y otros:

```bash
chmod 2755 /somedir
```

Resulta poco práctico tener que consultar los permisos actuales antes de usar **`chmod`** en modo absoluto (ya que te arriesgas a sobrescribir permisos existentes si no lo haces). Por ello, recomiendo trabajar en modo relativo siempre que necesites aplicar cualquiera de los permisos especiales:

- Para SUID, usa **`chmod u+s`**
- Para SGID, usa **`chmod g+s`**
- Para *sticky bit*, usa **`chmod +t`**, seguido del nombre del archivo o directorio sobre el que deseas establecer los permisos

La Tabla 7-4 resume todo lo esencial que debes saber sobre la gestión de permisos especiales.

> [!important] Tema clave

**Tabla 7-4** Trabajar con SUID, SGID y *sticky bit*

| Permiso | Valor numérico | Valor relativo | En archivos | En directorios |
| --- | --- | --- | --- | --- |
| SUID | 4 | `u+s` | El usuario ejecuta el archivo con los permisos del propietario del archivo. | Sin significado. |
| SGID | 2 | `g+s` | El usuario ejecuta el archivo con los permisos del grupo propietario. | Los archivos creados en el directorio reciben el mismo grupo propietario. |
| Sticky bit | 1 | `+t` | Sin significado. | Impide que los usuarios eliminen archivos de otros usuarios. |

En el Ejercicio 7-2 utilizarás permisos especiales para facilitar que los miembros de un grupo compartan archivos dentro de un directorio compartido de grupo. Asegúrate de haber completado el Ejercicio 7-1 antes de comenzar este. Asignarás el bit SGID y el *sticky bit*, y comprobarás cómo, tras configurarlos, se habilitan comportamientos que facilitan el trabajo colaborativo de los miembros del grupo.

> [!example] Ejercicio 7-2: Trabajar con permisos especiales
> 1. Inicia este ejercicio desde una *shell* de `root`.
> 2. Usa **`su - linda`** para abrir una sesión de terminal como la usuaria `linda`.
> 3. Usa **`cd /data/sales`** para desplazarte al directorio `sales`. Ejecuta **`touch linda1`** y **`touch linda2`** para crear dos archivos cuyo propietario sea `linda`.
> 4. Escribe **`exit`** para volver a la *shell* de `root` y, a continuación, usa **`su - laura`** para cambiar la identidad del usuario actual a la usuaria `laura`, que también es miembro del grupo `sales`.
> 5. Ejecuta **`cd /data/sales`** de nuevo y, desde ese directorio, ejecuta **`ls -l`**. Verás los dos archivos creados por la usuaria `linda`, cuyo grupo propietario es el grupo `linda`. Ejecuta `rm -f linda*`. Esto eliminará ambos archivos.
> 6. Usa el comando **`touch laura1 laura2`** para crear dos archivos propiedad de la usuaria `laura`.
> 7. Usa **`su -`** para escalar tus permisos actuales al nivel de `root`.
> 8. Ejecuta **`chmod g+s,o+t /data/sales`** para establecer tanto el bit SGID como el *sticky bit* en el directorio compartido de grupo.
> 9. Usa **`su - linda`** y escribe **`cd /data/sales`**. Primero, ejecuta **`touch linda3 linda4`**. Ahora deberías ver que los dos archivos que has creado pertenecen al grupo `sales`, que es el grupo propietario del directorio `/data/sales`.
> 10. Ejecuta `rm -rd laura*`. Normalmente, el *sticky bit* te impediría hacerlo, pero como la usuaria `linda` es la propietaria del directorio que contiene los archivos, se te permite eliminarlos de todos modos.

## Establecer permisos predeterminados con `umask`

Para establecer permisos predeterminados se utilizan ACL de archivos o **`umask`**. Las ACL formaban parte del temario de versiones anteriores del examen RHCSA, pero no necesitas conocerlas para el examen RHCSA 10. En esta sección aprenderás a modificar los permisos predeterminados usando **`umask`**.

Probablemente hayas notado que, al crear un archivo nuevo, se le asignan ciertos permisos predeterminados. Estos permisos están determinados por la configuración de **`umask`**. Este ajuste de la *shell* se aplica a todos los usuarios al iniciar sesión en el sistema. En la configuración de **`umask`** se emplea un valor numérico que se resta de los permisos máximos que se pueden asignar automáticamente a un archivo; el valor máximo para archivos es `666` y para directorios es `777`.

Al igual que en los argumentos numéricos del comando **`chmod`**, en los dígitos de **`umask`** el primer dígito corresponde a los permisos del usuario, el segundo a los permisos del grupo y el último a los permisos predeterminados asignados a otros. El valor predeterminado de **`umask`** de `022` produce `644` para todos los archivos nuevos y `755` para todos los directorios nuevos creados en el servidor. La Tabla 7-5 muestra un resumen completo de todos los valores numéricos de **`umask`** y su resultado.

> [!important] Tema clave

**Tabla 7-5** Valores de **`umask`** y su resultado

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

Una forma sencilla de ver cómo funciona la configuración de **`umask`** es la siguiente: parte de los permisos predeterminados de un archivo, fijados en `666`, y resta el valor de **`umask`** para obtener los permisos efectivos. Para un directorio, parte de sus permisos predeterminados, fijados en `777`, y resta el valor de **`umask`** para obtener los permisos efectivos.

Existen dos formas de cambiar la configuración de **`umask`**: para todos los usuarios o para usuarios individuales. Si deseas establecer la **`umask`** para todos los usuarios, debes asegurarte de que la configuración de **`umask`** se cargue al iniciar los archivos de entorno de la *shell* indicados por `/etc/profile`. El enfoque correcto consiste en crear un script de *shell* llamado `umask.sh` en el directorio `/etc/profile.d` y especificar en él la **`umask`** que deseas utilizar. Si se cambia la **`umask`** en este archivo, se aplicará a todos los usuarios después de iniciar sesión en el servidor.

Una alternativa a configurar la **`umask`** a través de `/etc/profile` y los archivos relacionados (donde se aplica a todos los usuarios que inician sesión en el sistema) consiste en modificar la configuración de **`umask`** en un archivo llamado `.profile`, ubicado en el directorio *home* de un usuario concreto. Los ajustes definidos en este archivo se aplican únicamente a ese usuario individual, por lo que es un buen método si necesitas mayor granularidad. Personalmente, me gusta esta característica para cambiar la **`umask`** predeterminada del usuario `root` a `027`, mientras los usuarios normales trabajan con la **`umask`** predeterminada `022`.

## Trabajar con atributos extendidos de usuario

Cuando trabajas con permisos, siempre existe una relación entre un objeto de usuario o grupo y los permisos que dicho usuario o grupo tiene sobre un archivo o directorio. Un método alternativo para proteger archivos en un servidor Linux consiste en trabajar con atributos. Los *[atributos](../Ap%C3%A9ndices/Glosario.md#^gloss012)* actúan con independencia del usuario que acceda al archivo.

Hay muchos atributos documentados. Algunos están disponibles pero todavía no se han implementado; no los uses, ya que no aportan ningún efecto. A continuación se describen los atributos más útiles que puedes aplicar:

- **`A`** Este atributo garantiza que no se modifique la hora de acceso (*access time*) del archivo. Normalmente, cada vez que se abre un archivo, su hora de acceso debe escribirse en los metadatos del archivo. Esto afecta negativamente al rendimiento; por ello, en archivos a los que se accede con frecuencia, puede usarse el atributo **`A`** para desactivar esta característica.
- **`a`** Este atributo permite añadir contenido a un archivo, pero impide eliminarlo.
- **`c`** Si utilizas un sistema de archivos que admita compresión a nivel de volumen, este atributo garantiza que el archivo se comprima la primera vez que se active el motor de compresión.
- **`D`** Este atributo garantiza que los cambios en los archivos se escriban directamente en disco de inmediato, en lugar de pasar primero por la caché. Es un atributo útil en archivos importantes de bases de datos para evitar que se pierdan datos entre la caché de archivos y el disco duro.
- **`d`** Este atributo garantiza que el archivo no se incluya en copias de seguridad realizadas con la utilidad heredada **`dump`**.
- **`I`** Este atributo habilita la indexación para el directorio en el que se activa.
- **`i`** Este atributo hace que el archivo sea inmutable. Por lo tanto, no se puede realizar ningún cambio en el archivo, lo cual resulta útil para archivos que requieren una capa adicional de protección.
- **`s`** Este atributo sobrescribe con ceros (`0`) los bloques donde estaba almacenado el archivo una vez eliminado. Así se asegura que no sea posible recuperar el archivo tras su borrado.
- **`u`** Este atributo guarda información de recuperación (*undelete*). Esto permite que una utilidad diseñada para trabajar con esa información pueda rescatar archivos eliminados.

> [!note] Nota
> Aunque existen bastantes atributos disponibles, ten en cuenta que muchos de ellos solo sirven si se utiliza una aplicación capaz de trabajar con dicho atributo. Por ejemplo, no tiene sentido aplicar el atributo **`u`** si no se dispone de una aplicación capaz de utilizar ese atributo para recuperar archivos eliminados.

Si deseas aplicar atributos, puedes usar el comando **`chattr`**. Por ejemplo, ejecuta **`chattr +s somefile`** para aplicar el atributo a `somefile`. ¿Necesitas volver a quitar el atributo? Entonces ejecuta **`chattr -s somefile`** y quedará eliminado. Conviene que pruebes lo siguiente para comprobar cómo los atributos representan uno de los pocos casos en los que incluso puedes bloquear el acceso al usuario `root`:

**Paso 1**. Abre una *shell* de `root`.

**Paso 2**. Crea un archivo con **`touch /root/myfile`**.

**Paso 3**. Establece el atributo inmutable con **`chattr +i /root/myfile`**.

**Paso 4**. Intenta eliminar el archivo: **`rm -f /root/myfile`**. No podrás hacerlo.

**Paso 5**. Elimina de nuevo el atributo: **`chattr -i /root/myfile`**.

Para obtener una vista general de todos los atributos aplicados actualmente, utiliza el comando **`lsattr`**.

## Resumen

En este capítulo has aprendido a trabajar con permisos. Has estudiado tanto los tres permisos básicos como los permisos avanzados. También has aprendido a usar la configuración de **`umask`** para aplicar permisos predeterminados. Hacia el final del capítulo, has aprendido a utilizar los atributos extendidos de usuario para añadir un nivel adicional de seguridad al sistema de archivos.

---

## Tareas de preparación para el examen

Tal como se menciona en la sección «Cómo usar este libro» de la Introducción, dispones de varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 7-6 presenta una referencia de estos temas clave y la página en la que se encuentra cada uno.

> [!important] Tema clave

**Tabla 7-6** Temas clave del Capítulo 7

| Elemento de tema clave | Descripción |
| --- | --- |
| Tabla 7-2 | Uso de los permisos de lectura, escritura y ejecución |
| Tabla 7-3 | Representación numérica de los permisos |
| Tabla 7-4 | Trabajar con SUID, SGID y *sticky bit* |
| Tabla 7-5 | Valores de **`umask`** y su resultado |

## Completar tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de respuestas de tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completas para que puedas verificar tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[propiedad](../Ap%C3%A9ndices/Glosario.md#^gloss161)

[permisos](../Ap%C3%A9ndices/Glosario.md#^gloss171)

[herencia](../Ap%C3%A9ndices/Glosario.md#^gloss103)

[atributo](../Ap%C3%A9ndices/Glosario.md#^gloss012)

## Preguntas de repaso

Las siguientes preguntas utilizan un formato abierto pensado para ayudarte a evaluar tu dominio de los conceptos, la terminología y la amplitud de tus conocimientos. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que-R1)**. ¿Cómo se utiliza **`chown`** para establecer el grupo propietario de un archivo? ^ch07que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que-R2)**. ¿Qué comando busca todos los archivos que pertenecen a un usuario específico? ^ch07que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que-R3)**. ¿Cómo aplicarías permisos de lectura, escritura y ejecución a todos los archivos de `/data` para el usuario y el grupo propietarios sin conceder ningún permiso a otros? ^ch07que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que-R4)**. ¿Qué comando te permite, en modo de permisos relativo, añadir el permiso de ejecución a un archivo que deseas hacer ejecutable? ^ch07que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que-R5)**. ¿Qué comando te permite garantizar que la propiedad de grupo de todos los archivos nuevos que se creen en un directorio se asigne al grupo propietario de ese directorio? ^ch07que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que-R6)**. Quieres asegurarte de que los usuarios solo puedan eliminar archivos de los que son propietarios o archivos que se encuentren en un directorio del que son propietarios. ¿Qué comando logra esto? ^ch07que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que-R7)**. ¿Qué **`umask`** debes establecer si nunca deseas que «otros» reciban ningún permiso en los archivos nuevos? ^ch07que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que-R8)**. ¿Qué comando garantiza que nadie pueda eliminar `myfile` por accidente? ^ch07que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que-R9)**. ¿Cómo puedes buscar todos los archivos que tienen establecido el permiso SUID? ^ch07que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch07que-R10)**. ¿Qué comando utilizas para comprobar si se ha aplicado algún atributo? ^ch07que-R10a

---

## Laboratorio de fin de capítulo

En el [Capítulo 6](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos.md), «[Gestión de usuarios y grupos](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos.md)», creaste algunos usuarios y grupos. Necesitarás esos usuarios y grupos para realizar los ejercicios de este laboratorio.

## Laboratorio 7.1

1. Configura un entorno de grupo compartido. Si aún no has creado estos directorios en un ejercicio anterior, crea dos directorios: `/data/account` y `/data/sales`. Establece el grupo `sales` como propietario del directorio `sales` y el grupo `account` como propietario del directorio `account`.
2. Configura los permisos para que el usuario propietario (que debe ser `root`) y el grupo propietario tengan acceso completo al directorio. No debe haber ningún permiso asignado a la entidad *others*.
3. Asegúrate de que todos los archivos nuevos creados en ambos directorios hereden el grupo propietario de su respectivo directorio. Esto significa que todos los archivos que se creen en `/data/sales` pertenecerán al grupo `sales` y todos los archivos en `/data/account` pertenecerán al grupo `account`.
4. Asegúrate de que los usuarios solo puedan eliminar los archivos de los que sean propietarios.

---

[← Cap. 06](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 08 →](08%20-%20Configuraci%C3%B3n%20de%20Redes.md)
