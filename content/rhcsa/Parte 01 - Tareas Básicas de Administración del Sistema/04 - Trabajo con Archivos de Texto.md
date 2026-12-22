---
title: "Capítulo 4: Trabajo con Archivos de Texto"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 01 - Tareas Básicas de Administración del Sistema"
chapter: 4
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - texto
  - regex
  - grep
---

# Capítulo 4: Trabajo con Archivos de Texto

[← Cap. 03](03%20-%20Herramientas%20Esenciales%20de%20Gesti%C3%B3n%20de%20Archivos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 05 →](05%20-%20Conexi%C3%B3n%20a%20Red%20Hat%20Enterprise%20Linux.md)

En este capítulo se tratan los siguientes temas:

- Uso de herramientas comunes relacionadas con archivos de texto
- Introducción al uso de expresiones regulares
- Uso de **`grep`** para analizar texto
- Trabajo con otras utilidades prácticas de procesamiento de texto

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Usar **`grep`** y expresiones regulares para analizar texto
- Crear y editar archivos de texto

Desde los primeros días de UNIX, trabajar con archivos de texto ha sido una habilidad fundamental para cualquier administrador. Incluso en versiones modernas de Linux como Red Hat Enterprise Linux 10, manejar archivos de texto sigue siendo una competencia esencial, ya que todo lo que haces en Linux se almacena como un archivo de texto. Al aplicar las herramientas adecuadas, podrás localizar y modificar fácilmente la configuración de cualquier componente. Este capítulo trata sobre dichas herramientas. Asegúrate de dominarlas bien, porque un buen conocimiento de ellas te facilitará enormemente el trabajo como administrador de Linux y, al mismo tiempo, aumentará tus probabilidades de aprobar el examen RHCSA.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer todo este capítulo en profundidad o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de conocimientos respecto a los temas, lee el capítulo completo. La Tabla 4-1 enumera las secciones principales de este capítulo y sus preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 4-1** Correspondencia entre secciones y preguntas de «¿Ya sé esto?»

| Sección de temas fundamentales | Preguntas |
| --- | --- |
| Uso de herramientas comunes relacionadas con archivos de texto | 1–5 |
| Introducción al uso de expresiones regulares | 6–8 |
| Uso de **`grep`** para analizar texto | 10 |
| Trabajo con otras utilidades prácticas de procesamiento de texto | 9 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que1)**. ¿Qué comando se desarrolló para mostrar únicamente las primeras líneas de un archivo de texto? ^ch04que1a

- **a**. **`head`**
- **b**. **`top`**
- **c**. **`first`**
- **d**. **`cat`**

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que2)**. ¿Qué comando te permite contar el número de palabras en un archivo de texto? ^ch04que2a

- **a**. **`count`**
- **b**. **`list`**
- **c**. **`ls -l`**
- **d**. **`wc`**

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que3)**. ¿Qué tecla del teclado utilizas en **`less`** para ir a la última línea del archivo de texto actual? ^ch04que3a

- **a**. Fin (`End`)
- **b**. Av Pág (`Page Down`)
- **c**. `q`
- **d**. `G`

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que4)**. ¿Qué opción falta (…) en el siguiente comando, suponiendo que deseas filtrar el primer campo del archivo `/etc/passwd` y que el carácter utilizado como delimitador de campo es `:`? ^ch04que4a

```text
cut ... : -f 1 /etc/passwd
```

- **a**. **`-d`**
- **b**. **`-c`**
- **c**. **`-t`**
- **d**. **`-x`**

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que5)**. ¿Qué opción falta (…) si deseas ordenar la tercera columna de la salida del comando **`ps aux`**? ^ch04que5a

```text
ps aux | sort ...
```

- **a**. **`-k3`**
- **b**. **`-s3`**
- **c**. **`-k f 3`**
- **d**. **`-f 3`**

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que6)**. ¿Cuál de los siguientes comandos mostraría únicamente las líneas del archivo `/etc/passwd` que comienzan con el texto *anna*? ^ch04que6a

- **a**. **`grep anna /etc/passwd`**
- **b**. **`grep -v anna /etc/passwd`**
- **c**. **`grep $anna /etc/passwd`**
- **d**. **`grep ^anna /etc/passwd`**

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que7)**. ¿Qué expresión regular utilizas para hacer que el carácter anterior sea opcional? ^ch04que7a

- **a**. `?`
- **b**. `.`
- **c**. `*`
- **d**. `&`

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que8)**. ¿Qué expresión regular utilizas si deseas que el carácter anterior aparezca al menos una vez? ^ch04que8a

- **a**. `?`
- **b**. `.`
- **c**. `*`
- **d**. `+`

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que9)**. Suponiendo que se usa el delimitador de campo `:`, ¿qué comando imprime el cuarto campo de una línea del archivo `/etc/passwd` si el texto *user* aparece en esa línea? ^ch04que9a

- **a**. **`awk '/user/ { print $4 }' /etc/passwd`**
- **b**. **`awk -d : '/user/ { print $4 }' /etc/passwd`**
- **c**. **`awk -F : '/user/ $4' /etc/passwd`**
- **d**. **`awk -F : '/user/ { print $4 }' /etc/passwd`**

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que10)**. ¿Qué opción utilizarías con **`grep`** para mostrar únicamente las líneas que *no* contienen la expresión regular indicada? ^ch04que10a

- **a**. **`-x`**
- **b**. **`-v`**
- **c**. **`-u`**
- **d**. **`-q`**

---

## Temas fundamentales

## Uso de herramientas comunes relacionadas con archivos de texto

Antes de empezar a hablar sobre la mejor manera posible de buscar archivos de texto que contengan texto específico, veamos cómo puedes mostrar archivos de texto de forma eficiente. La Tabla 4-2 ofrece una visión general de algunos comandos habituales que se utilizan con frecuencia para este fin.

> [!important] Tema clave

**Tabla 4-2** Herramientas esenciales para gestionar el contenido de archivos de texto

| Comando | Explicación |
| --- | --- |
| **`less`** | Abre el archivo de texto en un paginador (*pager*), lo que facilita su lectura |
| **`cat`** | Vuelca el contenido del archivo de texto en la pantalla |
| **`head`** | Muestra el inicio del archivo de texto |
| **`tail`** | Muestra el final del archivo de texto |
| **`cut`** | Se utiliza para filtrar columnas o caracteres específicos de un archivo de texto |
| **`sort`** | Ordena el contenido de un archivo de texto |
| **`wc`** | Cuenta el número de líneas, palabras y caracteres en un archivo de texto |

Además de su uso directo sobre un archivo de texto, estos comandos también resultan muy útiles cuando se emplean con tuberías (*pipes*). Puedes usar el comando **`less /etc/passwd`**, por ejemplo, para abrir el contenido del archivo `/etc/passwd` en el *[pager](../Ap%C3%A9ndices/Glosario.md#^gloss165)* **`less`**, pero también puedes utilizar el comando **`ps aux | less`**, que envía la salida del comando **`ps aux`** al paginador **`less`** para facilitar su lectura.

### Hacer más con less

En muchos casos, como administrador de Linux necesitarás leer el contenido de archivos de texto. La utilidad **`less`** ofrece una forma cómoda de hacerlo. Para abrir el contenido de un archivo de texto en **`less`**, solo tienes que escribir **`less`** seguido del nombre del archivo que quieres ver, como en **`less /etc/passwd`**.

Dentro de **`less`**, puedes usar las teclas Re Pág (`Page Up`) y Av Pág (`Page Down`) de tu teclado para desplazarte por el contenido del archivo. ¿Ya has visto suficiente? Entonces puedes pulsar **`q`** para salir de **`less`**. También resulta muy útil poder buscar contenido específico en **`less`** mediante **`/sometext`** para buscar hacia adelante y **`?sometext`** para buscar hacia atrás. Repite la última búsqueda usando **`n`**.

Si te parece que esto suena familiar, así es. Has visto un comportamiento similar en **`vim`** y **`man`**. El motivo es que todos estos comandos se basan en el mismo código.

> [!note] Nota
> Érase una vez que **`less`** se desarrolló porque ofrecía más funciones que la herramienta clásica de UNIX **`more`**, creada para recorrer el contenido de un archivo página a página. Así que la idea era hacer más con **`less`** («menos» en inglés). A los desarrolladores de **`more`** no les gustó eso, por lo que también ampliaron las capacidades del comando **`more`**. El resultado es que tanto **`more`** como **`less`** ofrecen muchas funciones similares, y ya no importa demasiado cuál de las dos herramientas utilices. Sin embargo, existe una diferencia importante: la utilidad **`more`** finaliza al llegar al final del archivo. Para evitar este comportamiento, puedes iniciar **`more`** con la opción **`-p`**. Otra diferencia es que la herramienta **`more`** forma parte estándar de cualquier instalación de Linux y UNIX, lo cual no ocurre con **`less`**, que en ocasiones debe instalarse por separado.

En el Ejercicio 4-1 pondrás en práctica algunas habilidades básicas con **`less`** para trabajar con el contenido de archivos y la salida de comandos.

> [!example] Ejercicio 4-1: Aplicación de habilidades básicas con less
> 1. Desde una terminal, escribe **`less /etc/passwd`**. Esto abre el archivo `/etc/passwd` en el paginador **`less`**.
> 2. Escribe **`/root`** para buscar el texto *root*. Verás que todas las apariciones del texto *root* quedan resaltadas.
> 3. Pulsa **`G`** para ir a la última línea del archivo.
> 4. Pulsa **`q`** para salir de **`less`**.
> 5. Escribe **`ps aux | less`**. Esto envía la salida del comando **`ps aux`** (que muestra un listado de todos los procesos) a **`less`**. Recorre la lista.
> 6. Pulsa **`q`** para salir de **`less`**.

### Mostrar el contenido de archivos con cat

La utilidad **`less`** es útil para leer archivos de texto extensos. Si un archivo de texto no es muy largo, probablemente te convenga usar **`cat`**, que simplemente vuelca el contenido del archivo de texto en la terminal desde la que se ejecutó. Esto resulta práctico cuando el archivo es corto. Sin embargo, si el archivo de texto es largo, verás todo el contenido desplazarse por la pantalla y solo quedarán visibles las líneas que quepan en la ventana de la terminal. Usar **`cat`** es sencillo: escribe **`cat`** seguido del nombre del archivo que quieres ver. Por ejemplo, usa **`cat /etc/passwd`** para mostrar el contenido de este archivo en la pantalla de tu equipo.

> [!tip] Consejo
> La utilidad **`cat`** vuelca el contenido de un archivo en la pantalla desde el principio hasta el final, lo que significa que, en un archivo largo, solo verás las últimas líneas. Si te interesan las primeras líneas, puedes usar la utilidad **`tac`**, que devuelve el resultado inverso al de **`cat`**.

### Mostrar las primeras o últimas líneas de un archivo con head y tail

Si un archivo de texto contiene mucha información, puede ser útil filtrar un poco la salida. Para ello puedes utilizar las utilidades **`head`** y **`tail`**. Al ejecutar **`head`** sobre un archivo de texto se muestran por defecto las primeras diez líneas de ese archivo. Al ejecutar **`tail`** sobre un archivo de texto se muestran por defecto las últimas diez líneas. Puedes ajustar el número de líneas que se muestran añadiendo **`-n`** seguido de la cantidad que deseas ver. Así, **`tail -n 5 /etc/passwd`** muestra las últimas cinco líneas del archivo `/etc/passwd`.

> [!tip] Consejo
> En versiones anteriores de **`head`** y **`tail`**, tenías que usar la opción **`-n`** para especificar el número de líneas que querías ver. En las versiones actuales de ambas utilidades, también puedes omitir la opción **`-n`**. Por lo tanto, usar **`tail -5 /etc/passwd`** o **`tail -n 5 /etc/passwd`** te da exactamente el mismo resultado.

Otra opción muy útil que puedes usar con **`tail`** es **`-f`**. Esta opción comienza mostrando las últimas diez líneas del archivo que hayas especificado, pero actualiza la pantalla a medida que se añaden nuevas líneas al archivo. Esto resulta muy práctico para monitorizar archivos de registro (*logs*). El comando **`tail -f /var/log/messages`** (que debe ejecutarse como usuario `root`) es un comando habitual para ver en tiempo real los mensajes que se escriben en el archivo de registro principal `/var/log/messages`. Para finalizar este comando, pulsa `Ctrl-C`.

Combinando **`tail`** y **`head`**, también puedes realizar operaciones ingeniosas. Supón, por ejemplo, que quieres ver la línea número 11 del archivo `/etc/passwd`. Para lograrlo, usa **`head -n 11 /etc/passwd | tail -n 1`**. El comando anterior a la tubería (*pipe*) muestra las primeras 11 líneas del archivo. El resultado se envía a través de la tubería y, sobre ese resultado, se aplica **`tail -n 1`**, lo que hace que se muestre únicamente la línea número 11. En el Ejercicio 4-2 aplicarás algunas operaciones básicas de **`head`** y **`tail`** para obtener exactamente los resultados que necesitas.

> [!example] Ejercicio 4-2: Uso de operaciones básicas con head y tail
> 1. Desde una *shell* de `root`, escribe **`tail -f /var/log/messages`**. Verás que se muestran las últimas líneas de `/var/log/messages`. El archivo no se cierra automáticamente.
> 2. Pulsa `Ctrl-C` para finalizar el comando anterior.
> 3. Escribe **`head -n 5 /etc/passwd`** para mostrar las primeras cinco líneas de `/etc/passwd`.
> 4. Escribe **`tail -n 2 /etc/passwd`** para mostrar las últimas dos líneas de `/etc/passwd`.
> 5. Escribe **`head -n 5 /etc/passwd | tail -n 1`** para mostrar únicamente la línea número 5 del archivo `/etc/passwd`.

### Filtrar columnas específicas con cut

Al trabajar con archivos de texto, puede resultar útil filtrar campos específicos. Imagina que necesitas ver una lista de todos los usuarios en el archivo `/etc/passwd`. En este archivo se definen varios campos, de los cuales el primero contiene el nombre de los usuarios definidos. Para filtrar un campo concreto, el comando **`cut`** resulta muy útil. Para hacerlo, utiliza la opción **`-d`** para especificar el delimitador de campo, seguida de **`-f`** con el número del campo específico que deseas extraer. Así, el comando completo es **`cut -d : -f 1 /etc/passwd`** si quieres filtrar el primer campo del archivo `/etc/passwd`. Puedes ver el resultado en el Ejemplo 4-1.

**Ejemplo 4-1** Filtrado de campos específicos con `cut`

```bash
[root@localhost ~]# cut -d : -f 1 /etc/passwd
root
bin
daemon
adm
lp
sync
shutdown
halt
...
```

### Ordenar el contenido de archivos y la salida con sort

Otro comando muy útil para trabajar con archivos de texto es **`sort`**. Como probablemente puedas intuir, este comando ordena texto. Si escribes **`sort /etc/passwd`**, por ejemplo, el contenido del archivo `/etc/passwd` se ordena por orden de bytes. También puedes usar el comando **`sort`** sobre la salida de otro comando, como en **`cut -f 1 -d : /etc/passwd | sort`**, que ordena el contenido de la primera columna del archivo `/etc/passwd`.

Por defecto, el comando **`sort`** ordena en orden de bytes, es decir, el orden en el que aparecen los caracteres en la tabla de texto ASCII. Ten en cuenta que esto se parece al orden alfabético, pero no lo es, ya que todas las letras mayúsculas se muestran antes que las minúsculas. Así, *Zoo* aparecería listado antes que *apple*. En algunos casos, esto no resulta conveniente porque el contenido que debe ordenarse puede ser numérico o tener otro formato. El comando **`sort`** ofrece distintas opciones para ayudar a ordenar estos tipos específicos de datos. Por ejemplo, escribe **`cut -f 3 -d : /etc/passwd | sort -n`** para ordenar el tercer campo del archivo `/etc/passwd` en orden numérico. También puede ser útil ordenar en sentido inverso; si ejecutas el comando **`du -h | sort -rn`**, obtienes una lista de archivos ordenada mostrando primero el archivo de mayor tamaño en ese directorio.

También puedes utilizar el comando **`sort`** especificando qué columna deseas ordenar. Para ello, usa por ejemplo **`sort -k3 -t : /etc/passwd`**, que emplea el separador de campos `:` para ordenar la tercera columna del archivo `/etc/passwd`. Añade **`-n`** al comando para ordenar en orden numérico y no en orden alfabético.

En el Ejemplo 4-2 se muestra otro caso, en el que se ordena la salida del comando **`ps aux`**. Este comando ofrece una visión general de los procesos en ejecución en un sistema Linux. La cuarta columna indica el porcentaje de uso de memoria y, al aplicar una ordenación numérica a la salida del comando, puedes ver los procesos ordenados según su consumo de memoria, de modo que el proceso que más memoria consume aparece al final.

**Ejemplo 4-2** Uso de **`ps aux`** para encontrar los procesos con mayor consumo en un servidor Linux

```bash
[root@localhost ~]# ps aux | sort -k 4 -n
root         897  0.3   1.1 348584 42200 ?         v  08:12   0:00
   /usr/bin/python3 -s /usr/sbin/firewalld --nofork --nopid
student     2657  1.0   1.1 2936188 45200 ?       Ssl  08:14   0:00
   /usr/bin/gjs /usr/share/org.gnome.Characters/org.gnome.Characters.
BackgroundService
student     2465  0.3   1.3 143976 52644 ?        S    08:14   0:00
   /usr/bin/Xwayland :0 -rootless -noreset -accessx -core -auth /
   run/user/1000/.mutter-Xwaylandauth.0SRUV1 -listenfd 4 -listenfd 5
   -displayfd 6 -initfd 7
student     2660  1.9   1.4 780200 53412 ?        Ssl  08:14   0:00
   /usr/libexec/gnome-terminal-server
root        2480  2.1   1.6 379000 61568 ?        Ssl  08:14   0:00
   /usr/bin/python3 /usr/libexec/rhsm-service
student     2368  0.9   1.6 1057048 61096 ?       Sl   08:14   0:00
   /usr/libexec/evolution-data-server/evolution-alarm-notify
root        1536  0.6   1.8 555908 69916 ?        Ssl  08:12   0:00
   /usr/libexec/packagekitd
student     2518  0.6   1.8 789408 70336 ?        Ssl  08:14   0:00
   /usr/libexec/gsd-xsettings
student     2540  0.5   1.8 641720 68828 ?        Sl   08:14   0:00
   /usr/libexec/ibus-x11 --kill-daemon
student     2381  4.7   1.9 1393476 74756 ?       Sl   08:14   0:00
   /usr/bin/gnome-software --gapplication-service
student     2000 16.0   7.8 3926096 295276 ?      Ssl  08:14   0:03
   /usr/bin/gnome-shell
```

### Contar líneas, palabras y caracteres con wc

Al trabajar con archivos de texto, en ocasiones obtendrás una gran cantidad de salida. Antes de decidir qué enfoque funciona mejor para gestionar ese volumen de datos en un caso concreto, puede que quieras hacerte una idea de la cantidad de texto con la que estás tratando. En ese caso, el comando **`wc`** resulta muy útil. En su salida, este comando ofrece tres resultados diferentes: el número de líneas, el número de palabras y el número de caracteres.

Considera, por ejemplo, el comando **`ps aux`**. Este comando muestra una lista de todos los procesos que se están ejecutando en un servidor. Una solución para contar exactamente cuántos procesos hay consiste en redirigir la salida de **`ps aux`** a través de una tubería hacia **`wc`**, como en **`ps aux | wc`**. Puedes ver el resultado del comando en el Ejemplo 4-3, donde se observa que el número total de líneas es 90 y que hay 1045 palabras y 7583 caracteres en la salida del comando.

**Ejemplo 4-3** Conteo del número de líneas, palabras y caracteres con **`wc`**

```bash
[root@localhost ~]# ps aux | wc
    90       1045   7583
```

## Introducción al uso de expresiones regulares

Trabajar con archivos de texto es una habilidad fundamental para cualquier administrador de Linux. No solo debes saber cómo crear y modificar archivos de texto existentes, sino también cómo encontrar el archivo de texto que contiene una cadena específica.

En ocasiones tendrás muy claro qué texto exacto estás buscando; en otras, no tanto. Por ejemplo, ¿estás buscando *color* o *colour*? Ambas grafías podrían ofrecer una coincidencia. Este es solo un ejemplo de por qué utilizar patrones flexibles al buscar texto puede resultar tan útil. En Linux, estos patrones flexibles se conocen como *[expresiones regulares](../Ap%C3%A9ndices/Glosario.md#^gloss204)* (*regular expressions*), a menudo abreviadas también como *regex*.

Para comprender mejor las expresiones regulares, veamos un ejemplo de archivo de texto en el Ejemplo 4-4. Este archivo contiene las últimas seis líneas de `/etc/passwd` (este archivo se utiliza para almacenar cuentas de Linux; consulta el [Capítulo 6](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos.md), «[Gestión de Usuarios y Grupos](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos.md)», para obtener más detalles).

**Ejemplo 4-4** Líneas de ejemplo de **`/etc/passwd`**

```bash
[root@localhost ~]# tail -n 6 /etc/passwd
anna:x:1000:1000::/home/anna:/bin/bash
rihanna:x:1001:1001::/home/rihanna:/bin/bash
annabel:x:1002:1002::/home/annabel:/bin/bash
anand:x:1003:1003::/home/anand:/bin/bash
joanna:x:1004:1004::/home/joanna:/bin/bash
joana:x:1005:1005::/home/joana:/bin/bash
```

Ahora supón que estás buscando al usuario `anna`. En ese caso, podrías usar el analizador general de expresiones regulares **`grep`** para buscar esa cadena específica en el archivo `/etc/passwd` mediante el comando **`grep anna /etc/passwd`**. El Ejemplo 4-5 muestra los resultados de dicho comando y, como puedes ver, devuelve demasiadas coincidencias, ya que la cadena *anna* también aparece dentro de otras cadenas.

**Ejemplo 4-5** Ejemplo de por qué necesitas conocer las expresiones regulares

```bash
[root@localhost ~]# grep anna /etc/passwd
anna:x:1000:1000::/home/anna:/bin/bash
rihanna:x:1001:1001::/home/rihanna:/bin/bash
annabel:x:1002:1002::/home/annabel:/bin/bash
joanna:x:1004:1004::/home/joanna:/bin/bash
```

Una *expresión regular* es un patrón de búsqueda que permite localizar texto específico de una manera avanzada y flexible.

> [!important] Tema clave

### Uso de anclas de línea

En el Ejemplo 4-5, supón que deseas especificar que buscas líneas que comiencen con el texto *anna*. El tipo de expresión regular que indica en qué posición de una línea de salida se espera el resultado se conoce como *[ancla de línea](../Ap%C3%A9ndices/Glosario.md#^gloss128)* (*line anchor*).

Para mostrar únicamente las líneas que comienzan con el texto que estás buscando, puedes usar la expresión regular `^` (en este caso, para indicar que solo buscas líneas donde *anna* se encuentre al inicio de la línea; consulta el Ejemplo 4-6).

**Ejemplo 4-6** Búsqueda de líneas que comienzan con un patrón específico

```bash
[root@localhost ~]# grep ^anna /etc/passwd
anna:x:1000:1000::/home/anna:/bin/bash
annabel:x:1002:1002::/home/annabel:/bin/bash
```

Otra expresión regular relacionada con la posición de un texto concreto dentro de una línea es `$`, que indica que la línea termina con un texto determinado. Por ejemplo, el comando **`grep ash$ /etc/passwd`** muestra todas las líneas del archivo `/etc/passwd` que terminan con el texto *ash*. Este comando muestra todas las cuentas que disponen de una shell y pueden iniciar sesión (consulta el [Capítulo 6](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos.md) para más detalles).

### Uso de caracteres de escape en expresiones regulares

Aunque no es obligatorio, cuando utilices expresiones regulares conviene aplicar *[escape](../Ap%C3%A9ndices/Glosario.md#^gloss069)* (*escaping*) para evitar que la shell las interprete. Cuando se introduce una línea de comandos, la shell Bash analiza la línea en busca de caracteres especiales como `*`, `$` y `?`, y a continuación los interpreta. La cuestión es que las expresiones regulares también emplean algunos de estos caracteres y, para asegurarte de que la shell Bash no los interprete, debes aplicarles escape.

En muchos casos no es estrictamente necesario usar escape, ya que a menudo no aparecen caracteres especiales; sin embargo, en otros casos la expresión regular fallará si no se escapa. Para evitar que esto suceda en cualquier circunstancia, es buena práctica encerrar la expresión regular entre comillas simples. Así, en lugar de escribir **`grep ^anna /etc/passwd`**, es mejor usar **`grep '^anna' /etc/passwd`**, aunque en este caso concreto ambos ejemplos funcionen.

### Uso de comodines y multiplicadores

En algunos casos sabrás qué texto estás buscando, pero no cómo está escrito exactamente. O puede que simplemente quieras usar una sola expresión regular para que coincida con distintos patrones. En esas situaciones, los comodines (*wildcards*) y los multiplicadores (*multipliers*) resultan muy prácticos.

Para empezar, existe la expresión regular del punto (`.`). Se utiliza como carácter *[comodín](../Ap%C3%A9ndices/Glosario.md#^gloss292)* (*wildcard*) para representar un único carácter cualquiera. Así, la expresión regular **`r.t`** coincidirá con las cadenas *rat*, *rot* y *rut*, así como con cualquier otra cadena de tres caracteres que comience por *r* y termine en *t*.

En ocasiones querrás ser más específico respecto a los caracteres que buscas. En tal caso, puedes indicar un rango o conjunto de caracteres válidos. Por ejemplo, la expresión regular **`r[aou]t`** coincide con las cadenas *rat*, *rot* y *rut*, pero no con *rit* ni *ret* ni con ninguna otra cadena de tres caracteres que comience por *r* y termine en *t*.

Otra expresión regular muy útil es el *[multiplicador](../Ap%C3%A9ndices/Glosario.md#^gloss144)* (*multiplier*) `*`. Coincide con cero o más repeticiones del carácter anterior. Puede que a primera vista no parezca muy útil, pero realmente lo es, como verás en los ejemplos al final de esta sección.

Si sabes exactamente cuántas repeticiones del carácter anterior estás buscando, también puedes especificar un número, como en **`re\{2\}d`**, que coincidiría con *reed*, pero no con *red*. La última expresión regular que conviene conocer es `?`, que coincide con cero o una aparición del carácter anterior. La Tabla 4-3 ofrece un resumen de las expresiones regulares más importantes.

> [!important] Tema clave

**Tabla 4-3** Expresiones regulares más relevantes

| Expresión regular | Uso |
| --- | --- |
| `^text` | Coincide con la línea que comienza con el texto especificado. |
| `text$` | Coincide con la línea que termina con el texto especificado. |
| `.` | Comodín (coincide con cualquier carácter individual). |
| `[abc]` | Coincide con *a*, *b* o *c*. |
| `?` | Expresión regular extendida que coincide con cero o una aparición del carácter precedente. |
| `+` | Expresión regular extendida que coincide con una o más apariciones del carácter precedente. |
| `*` | Coincide con desde cero hasta un número infinito de apariciones del carácter anterior. |
| `\{2\}` | Coincide con exactamente dos apariciones del carácter anterior. |
| `\{1,3\}` | Coincide con un mínimo de una y un máximo de tres apariciones del carácter anterior. |
| `colou?r` | Coincide con cero o una aparición del carácter anterior. Esto hace opcional al carácter anterior, por lo que en este ejemplo coincidiría tanto con *color* como con *colour*. |
| `(…)` | Se utiliza para agrupar varios caracteres de modo que la expresión regular pueda aplicarse al grupo completo. |

### Uso de expresiones regulares extendidas

Lo que a veces hace que las expresiones regulares resulten algo difíciles de comprender es el hecho de que existan distintos conjuntos de expresiones regulares. Las expresiones regulares básicas analizadas hasta ahora son compatibles con herramientas como **`grep`**. También existe un conjunto de expresiones regulares extendidas que no está habilitado de forma predeterminada. Al usarlas con **`grep`**, tendrás que añadir la opción **`-E`** para indicar que se trata de una expresión regular extendida. El símbolo `+` puede emplearse para indicar que un carácter debe aparecer una o más veces, y `?` se utiliza para indicar que un carácter debe aparecer cero o una vez. Cuando las utilices en **`grep`**, ¡no olvides emplear **`grep -E`** para garantizar que se interpreten como expresiones regulares extendidas! Como alternativa, utiliza la utilidad **`egrep`** cuando trabajes con expresiones regulares extendidas.

Veamos un ejemplo de expresión regular procedente de la página `man` de `semanage-fcontext`, relacionada con la administración de SELinux (consulta el [Capítulo 22](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/22%20-%20Gesti%C3%B3n%20de%20SELinux.md), «[Gestión de SELinux](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/22%20-%20Gesti%C3%B3n%20de%20SELinux.md)»). La línea de ejemplo contiene la siguiente expresión regular:

```text
"web(/.*)?"
```

En esta expresión regular se hace referencia al texto */web*. Esta cadena de texto puede ir seguida de la expresión regular `(/.*)?`. Para entender esta expresión regular, empieza por el `?`, que se refiere a la parte entre paréntesis e indica que dicha parte puede aparecer cero o una vez. Dentro de los paréntesis, el patrón comienza con una barra diagonal (`/`), que representa literalmente una barra, seguida de un punto (`.`), que representa un carácter, el cual a su vez va seguido de un `*`, que indica cero o más repeticiones del carácter precedente. Por tanto, esto significa que coincide únicamente el nombre del directorio, pero también el nombre del directorio seguido solo de una barra, o de una barra seguida de un nombre de archivo.

Lo que complica las expresiones regulares es que no existe un único conjunto de ellas, sino que también existen las expresiones regulares extendidas. Y para hacer el concepto aún más complejo, las expresiones regulares extendidas requieren comandos específicos. El conocido comando **`grep`** (que se trata a continuación) trabaja de forma predeterminada con expresiones regulares básicas. Si deseas utilizar expresiones regulares extendidas, necesitas **`grep -E`** o **`egrep`**.

Dos expresiones regulares extendidas habituales son `+` y `?`. El símbolo `+` busca un patrón en el que el carácter precedente aparezca una o más veces, mientras que `?` busca un patrón en el que el carácter precedente no aparezca o aparezca una sola vez. Sigue el siguiente procedimiento para comprobar cómo pueden resultar confusas estas expresiones regulares extendidas:

**Paso 1**. Crea un archivo de texto con el nombre **`regex.txt`** y el siguiente contenido:

```text
bat
boot
boat
bt
```

**Paso 2**. Usa `grep 'b.*t' regex.txt` para ver cualquier línea que comience por *b* y termine en *t*.

**Paso 3**. Usa **`grep 'b.+t' regex.txt`**. Podrías esperar ver solo las líneas que tengan al menos tres caracteres, pero no ocurre así porque estás utilizando una expresión regular extendida y, sin opciones adicionales, **`grep`** no la reconoce.

**Paso 4**. Usa **`grep -E 'b.+t' regex.txt`**. Ahora comprobarás que la expresión regular extendida sí funciona según lo esperado.

## Uso de grep para analizar texto

La utilidad por excelencia para trabajar con expresiones regulares es **`grep`**, cuyas siglas corresponden a *general regular expression parser* (analizador general de expresiones regulares). Bastantes de los ejemplos que ya has visto se basaban en el comando **`grep`**. El comando **`grep`** dispone de varias opciones muy prácticas para hacerlo aún más eficiente. La Tabla 4-4 describe algunas de las opciones más útiles.

> [!important] Tema clave

**Tabla 4-4** Opciones más útiles de **`grep`**

| Opción | Uso |
| --- | --- |
| **`-i`** | Coincide con letras mayúsculas y minúsculas (es decir, no distingue entre mayúsculas y minúsculas). |
| **`-v`** | Muestra únicamente las líneas que *no* contienen la expresión regular. |
| **`-r`** | Busca en los archivos del directorio actual y en todos sus subdirectorios. |
| **`-e`** | Busca líneas que coincidan con más de una expresión regular. Usa **`-e`** delante de cada expresión regular que quieras utilizar. |
| **`-E`** | Interpreta el patrón de búsqueda como una expresión regular extendida. |
| **`-A <número>`** | Muestra `<número>` líneas posteriores a la coincidencia con la expresión regular. |
| **`-B <número>`** | Muestra `<número>` líneas anteriores a la coincidencia con la expresión regular. |

En el Ejercicio 4-3 practicarás algunos ejemplos utilizando estas opciones de **`grep`**.

> [!example] Ejercicio 4-3: Uso de opciones comunes de grep
> 1. Escribe **`grep '^#' /etc/services`**. Esto muestra que el archivo `/etc/services` contiene numerosas líneas que comienzan con el símbolo de comentario, `#`.
> 2. Para ver las líneas de configuración que realmente importan, escribe **`grep -v '^#' /etc/services`**. Esto muestra solo las líneas que no comienzan por `#`.
> 3. Escribe **`grep -v '^#' /etc/services -B 5`**. Esto muestra las líneas que no comienzan con el símbolo `#`, además de las cinco líneas inmediatamente anteriores a cada una de ellas, lo cual resulta útil porque en las líneas precedentes suelen encontrarse comentarios sobre cómo utilizar esos parámetros concretos. Sin embargo, también observarás que se muestran muchas líneas en blanco.
> 4. Escribe **`grep -v -e '^#' -e '^$' /etc/services`**. Esto excluye todas las líneas en blanco y las líneas que comienzan por `#`.

## Trabajo con otras utilidades útiles de procesamiento de texto

La utilidad **`grep`** es una herramienta potente que te permite trabajar con expresiones regulares, aunque no es la única. Existen utilidades incluso más potentes, como **`awk`** y **`sed`**, ambas extremadamente completas y merecedoras de un libro propio. Estas utilidades se desarrollaron en una época en la que los ordenadores no solían tener pantallas conectadas y, por ese motivo, son excelentes para tratar archivos de texto mediante scripts.

Como administrador de Linux en el siglo XXI, ya no necesitas ser un especialista en estas utilidades. No obstante, sí tiene sentido saber cómo realizar algunas tareas comunes con ellas. Los casos de uso más útiles se resumen en los siguientes ejemplos.

Este comando muestra el cuarto campo de `/etc/passwd`:

```bash
awk -F :   '{ print $4 }'  /etc/passwd
```

Esto también puede hacerse con la utilidad **`cut`**, pero **`awk`** resulta más eficaz a la hora de distinguir los campos presentes en la salida de comandos o archivos. En resumen, si **`cut`** no funciona, deberías probar la utilidad **`awk`**.

También puedes utilizar **`awk`** para tareas en las que normalmente usarías **`grep`**. Observa el siguiente ejemplo:

```bash
awk -F : '/user/ { print $4 }' /etc/passwd
```

Este comando busca el texto *user* en el archivo `/etc/passwd` e imprime el cuarto campo de cada línea que coincida.

En este ejemplo, el editor de flujos (*stream editor*) **`sed`** se utiliza para imprimir la quinta línea del archivo `/etc/passwd`:

```bash
sed -n 5p /etc/passwd
```

La utilidad **`sed`** es una herramienta muy potente para filtrar texto en archivos (como **`grep`**), pero con la ventaja de que también permite aplicar modificaciones a los archivos de texto, tal como se muestra en el siguiente ejemplo:

```bash
sed -i s/old-text/new-text/g ~/myfile
```

En este ejemplo, **`sed`** se utiliza para buscar el texto *old-text* en `~/myfile` y reemplazar todas sus apariciones por el texto *new-text*. Ten en cuenta que el comportamiento predeterminado de **`sed`** consiste en escribir la salida en STDOUT, pero la opción **`-i`** escribirá el resultado directamente en el archivo. Asegúrate de saber bien lo que haces antes de ejecutar este comando, ya que puede resultar difícil revertir modificaciones aplicadas de esta manera.

El siguiente ejemplo te resultará muy útil si alguna vez te encuentras con un archivo que contiene una línea concreta errónea:

```bash
sed -i -e '2d' ~/myfile
```

Con este comando puedes eliminar una línea basándote en un número de línea específico. También puedes hacer referencias más complejas a los números de línea. Usa, por ejemplo, **`sed -i -e '2d;20,25d' ~/myfile`** para eliminar la línea 2 y las líneas de la 20 a la 25 en el archivo `~/myfile`.

> [!tip] Consejo
> No te centres demasiado en **`awk`** y **`sed`**. Son utilidades extraordinarias, pero muchas de las tareas que permiten realizar también pueden resolverse con otras herramientas. Las utilidades **`awk`** y **`sed`** son muy extensas y es fácil perderse en ellas si intentas profundizar demasiado.

## Resumen

En este capítulo aprendiste a trabajar con archivos de texto. Adquiriste habilidades importantes como buscar en archivos de texto con **`grep`** y mostrar archivos de texto completos o parciales mediante distintas utilidades. También aprendiste cómo utilizar las expresiones regulares para afinar los resultados de búsqueda. Por último, conociste las sofisticadas utilidades **`awk`** y **`sed`**, que permiten realizar operaciones más avanzadas sobre archivos de texto.

---

## Tareas de preparación para el examen

Como se menciona en la sección «Cómo usar este libro» de la Introducción, dispones de varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación Final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 4-5 enumera una referencia de estos temas clave y el número de página donde se encuentra cada uno.

> [!important] Tema clave

**Tabla 4-5** Temas clave del Capítulo 4

| Elemento de tema clave | Descripción |
| --- | --- |
| Tabla 4-2 | Herramientas esenciales para gestionar el contenido de archivos de texto |
| Párrafo | Definición de una expresión regular |
| Tabla 4-3 | Expresiones regulares más relevantes |
| Tabla 4-4 | Opciones más útiles de **`grep`** |

## Completar tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de Memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de Respuestas de Tablas de Memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completadas para verificar tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[paginador (pager)](../Ap%C3%A9ndices/Glosario.md#^gloss165)

[expresión regular (regular expression)](../Ap%C3%A9ndices/Glosario.md#^gloss204)

[ancla de línea (line anchor)](../Ap%C3%A9ndices/Glosario.md#^gloss128)

[escape (escaping)](../Ap%C3%A9ndices/Glosario.md#^gloss069)

[comodín (wildcard)](../Ap%C3%A9ndices/Glosario.md#^gloss292)

[multiplicador (multiplier)](../Ap%C3%A9ndices/Glosario.md#^gloss144)

## Preguntas de repaso

Las siguientes preguntas tienen como objetivo ayudarte a poner a prueba tu conocimiento de conceptos, terminología y la amplitud de tu dominio del tema. Puedes consultar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que-R1)**. ¿Qué comando te permite ver los resultados del comando **`ps aux`** de modo que puedas desplazarte fácilmente hacia arriba y hacia abajo por la salida? ^ch04que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que-R2)**. ¿Qué comando te permite mostrar las últimas cinco líneas de `~/samplefile`? ^ch04que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que-R3)**. ¿Qué comando utilizas si quieres saber cuántas palabras contiene `~/samplefile`? ^ch04que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que-R4)**. Después de abrir la salida de un comando con **`tail -f ~/mylogfile`**, ¿cómo detienes la visualización de la salida? ^ch04que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que-R5)**. ¿Qué opción de **`grep`** utilizas para excluir todas las líneas que comienzan por `#` o por `;`? ^ch04que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que-R6)**. ¿Qué expresión regular utilizas para que coincida con una o más apariciones del carácter precedente? ^ch04que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que-R7)**. ¿Qué comando **`grep`** te permite ver tanto *text* como *TEXT* en un archivo? ^ch04que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que-R8)**. ¿Qué comando **`grep`** te permite mostrar todas las líneas que comienzan por *PATH*, así como las cinco líneas inmediatamente anteriores a cada una? ^ch04que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que-R9)**. ¿Qué comando **`sed`** utilizas para mostrar la línea 9 de `~/samplefile`? ^ch04que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch04que-R10)**. ¿Qué comando te permite reemplazar todas las apariciones de la palabra *user* por la palabra *users* en `~/samplefile`? ^ch04que-R10a

---

## Laboratorio de fin de capítulo

En este laboratorio de fin de capítulo trabajarás con algunas de las utilidades más relevantes de procesamiento de texto.

## Laboratorio 4.1

1. Describe dos formas de mostrar la línea 5 del archivo `/etc/passwd`.
2. ¿Cómo localizarías todos los archivos de texto de tu servidor que contengan la dirección IP actual? ¿Necesitas una expresión regular para hacerlo?
3. Acabas de ejecutar un comando **`sed`** que reemplaza todas las apariciones del texto *Administrator* por *root*. A tus administradores de Windows no les ha hecho mucha gracia. ¿Cómo lo reviertes?
4. Suponiendo que en el comando **`ps aux`** la quinta línea contiene información sobre el uso de memoria, ¿cómo procesarías la salida de ese comando para mostrar primero en la lista de resultados el proceso con mayor consumo de memoria?
5. ¿Qué comando te permite filtrar la sexta columna de la salida de **`ps aux`**?
6. ¿Cómo eliminas la sexta línea del archivo `~/myfile`?

---

[← Cap. 03](03%20-%20Herramientas%20Esenciales%20de%20Gesti%C3%B3n%20de%20Archivos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 05 →](05%20-%20Conexi%C3%B3n%20a%20Red%20Hat%20Enterprise%20Linux.md)
