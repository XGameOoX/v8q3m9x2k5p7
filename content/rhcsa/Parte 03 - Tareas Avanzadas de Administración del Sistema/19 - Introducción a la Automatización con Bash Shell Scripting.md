---
title: "Capítulo 19: Introducción a la Automatización con Bash Shell Scripting"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 03 - Tareas Avanzadas de Administración del Sistema"
chapter: 19
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - bash
  - scripting
---

# Capítulo 19: Introducción a la Automatización con Bash Shell Scripting

[← Cap. 18](18%20-%20Habilidades%20Esenciales%20de%20Resoluci%C3%B3n%20de%20Problemas.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 20 →](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/20%20-%20Configuraci%C3%B3n%20de%20SSH.md)

En este capítulo se cubren los siguientes temas:

- Comprensión de los elementos fundamentales del shell scripting
- Uso de variables y entrada de datos
- Uso de bucles condicionales

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Ejecutar código de forma condicional (uso de `if`, `test`, `[]`, etc.)
- Usar estructuras de bucle (`for`, etc.) para procesar archivos y entradas de línea de comandos
- Procesar entradas de script (`$1`, `$2`, etc.)
- Procesar la salida de comandos del shell dentro de un script

El *shell scripting* es toda una ciencia en sí mismo. Sin embargo, en este capítulo no aprenderás todos los entresijos de esta disciplina. En su lugar, aprenderás a aplicar los elementos básicos del *shell scripting*, lo que te permitirá escribir un shell script sencillo y analizar qué está ocurriendo dentro de uno.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer este capítulo completo en profundidad o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de conocimientos de los temas, lee el capítulo completo. La Tabla 19-1 enumera los encabezados principales de este capítulo y las preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 19-1** Correspondencia entre secciones y preguntas del cuestionario «¿Ya sé esto?»

| Sección de temas fundamentales | Preguntas |
| --- | --- |
| Comprensión de los elementos fundamentales del shell scripting | 1–2 |
| Uso de variables y entrada de datos | 3–5 |
| Uso de bucles condicionales | 6–10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que1)**. ¿Con qué línea debería comenzar todo shell script de Bash? ^ch19que1a

- **a**. **`/bin/bash`**
- **b**. **`#!/bin/bash`**
- **c**. **`!#/bin/bash`**
- **d**. **`!/bin/bash`**

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que2)**. ¿Cuál es el propósito del comando **`exit 0`** que puede utilizarse al final de un script? ^ch19que2a

- **a**. Informa al shell padre de que el script se ejecutó sin ningún problema.
- **b**. Garantiza que el script pueda detenerse correctamente.
- **c**. Solo es necesario si se ha utilizado un bucle **`for`** para cerrar la estructura del bucle **`for`**.
- **d**. Se utiliza para finalizar una estructura condicional en el script.

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que3)**. ¿Cómo detienes un script para permitir que un usuario proporcione una entrada de datos? ^ch19que3a

- **a**. **`pause`**
- **b**. **`break`**
- **c**. **`read`**
- **d**. **`stop`**

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que4)**. ¿Qué línea almacena en la variable `NAME` el valor del primer argumento proporcionado al iniciar un script? ^ch19que4a

- **a**. **`NAME = $1`**
- **b**. **`$1 = NAME`**
- **c**. **`NAME = $@`**
- **d**. **`NAME=$1`**

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que5)**. ¿Cuál es la mejor manera de distinguir entre los distintos argumentos que se han pasado a un shell script? ^ch19que5a

- **a**. **`$?`**
- **b**. **`$#`**
- **c**. `$*`
- **d**. **`$@`**

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que6)**. ¿Qué se utiliza para cerrar una estructura **`if`**? ^ch19que6a

- **a**. **`end`**
- **b**. **`exit`**
- **c**. **`stop`**
- **d**. **`fi`**

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que7)**. ¿Qué falta en el siguiente script en la posición de los puntos suspensivos? ^ch19que7a

```bash
if [ -f $1 ]
then
     echo "$1 is a file"
….. [ -d $1 ]
then
       echo "$1 is a directory"
else
      echo "I do not know what \$1 is"
fi
```

- **a**. **`else`**
- **b**. **`if`**
- **c**. **`elif`**
- **d**. **`or`**

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que8)**. ¿Qué falta en el siguiente script en la posición de los puntos suspensivos? ^ch19que8a

```bash
for (( counter=100; counter>1; counter-- )); .......
          echo $counter
done
exit 0
```

- **a**. **`in`**
- **b**. **`do`**
- **c**. **`run`**
- **d**. **`start`**

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que9)**. ¿Qué comando se utiliza para enviar un mensaje con el asunto «error» al usuario `root` si algo no funcionó bien en un script? ^ch19que9a

- **a**. **`mail error root`**
- **b**. **`mail -s error root`**
- **c**. **`mail -s error root`**.
- **d**. **`mail -s error root <`**.

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que10)**. En una sentencia **`case`**, es una buena práctica incluir una línea que aplique a todas las demás situaciones. ¿Cuál de las siguientes opciones haría eso? ^ch19que10a

- **a**. `*)`
- **b**. `*`
- **c**. **`else`**
- **d**. **`or`**

---

## Temas fundamentales

## Comprensión de los elementos fundamentales del shell scripting

Básicamente, un shell script es una lista de comandos que se ejecuta de forma secuencial, con algo de lógica de scripting opcional que permite ejecutar código únicamente bajo condiciones específicas. Para comprender shell scripts complejos, empecemos examinando un script muy básico, que se muestra en el Ejemplo 19-1.

**Ejemplo 19-1** Script básico

```bash
#!/bin/bash
#
# Este es un script que saluda al mundo
# Uso: ./hello

clear
echo hello world

exit 0
```

Este script básico contiene varios elementos que deberían usarse en todos los scripts. Para empezar, está el *[shebang](../Ap%C3%A9ndices/Glosario.md#^gloss231)*. Se trata de la línea `#!/bin/bash`. Cuando se inicia un script desde un entorno de *[shell padre](../Ap%C3%A9ndices/Glosario.md#^gloss166)*, se abre una subshell. En esta *[subshell](../Ap%C3%A9ndices/Glosario.md#^gloss251)* se ejecutan los distintos comandos. Estos comandos pueden interpretarse de diversas formas, y para dejar claro cómo deben interpretarse se utiliza el *shebang*. En este caso, el *shebang* deja claro que el script es un shell script de Bash. También pueden especificarse otros shells. Por ejemplo, si tu script contiene código Perl, el *shebang* debería ser `#!/usr/bin/perl`.

Es una buena práctica comenzar un script con un *shebang*; si se omite, el código del script se ejecutará con el mismo shell que se esté utilizando en el shell padre. Dado que tus scripts también podrían ser ejecutados, por ejemplo, por usuarios de `ksh`, usar un *shebang* para invocar `/bin/bash` como subshell es importante para evitar confusiones.

Justo después del *shebang*, hay una parte que explica de qué trata el script. Es una buena idea incluir algunas líneas de comentario en cada script. En un script corto, suele resultar obvio lo que hace. Sin embargo, a medida que el script crece y más personas participan en escribirlo y mantenerlo, suele volverse menos evidente qué pretendía hacer el autor original. Para evitar esa situación, asegúrate de incluir líneas de comentario que empiecen por `#`. Inclúyelas no solo al principio del script, sino también al comienzo de cada subsección. Los comentarios sin duda te serán útiles si lees tu script unos meses más tarde y no recuerdas con exactitud qué estabas intentando hacer al crearlo. También puedes usar comentarios dentro de las líneas. Sin importar en qué posición se coloque el carácter `#`, todo lo que va desde `#` hasta el final de la línea es texto de comentario.

A continuación está el cuerpo del script. En el Ejemplo 19-1, el cuerpo es simplemente un script sencillo que contiene unos pocos comandos que se ejecutan secuencialmente. El cuerpo puede crecer a medida que se desarrolla el script.

Al final del script incluí la sentencia **`exit 0`**. Una sentencia **`exit`** le indica al shell padre si el script se ejecutó con éxito. Un `0` significa que tuvo éxito, y cualquier otro valor indica que el script encontró un problema. El código de salida (*exit status*) del último comando del script es el código de salida del propio script, a menos que se utilice el comando **`exit`** al final. No obstante, conviene saber que puedes trabajar con **`exit`** para informar al shell padre de cómo salió todo. Para consultar el código de salida del último comando desde el shell padre, utiliza el comando **`echo $?`**. Esta consulta puede resultar útil para determinar si algo falló y por qué.

Después de escribir un script, asegúrate de que pueda ejecutarse. La forma más habitual de hacerlo es asignarle el permiso de ejecución. Así, si el script se llama `hello`, usa **`chmod +x hello`** para hacerlo ejecutable. El script también puede ejecutarse como argumento del comando **`bash`**, por ejemplo. Usa **`bash hello`** para ejecutar el script `hello`. Si se inicia como argumento del comando **`bash`**, el script no necesita tener permiso de ejecución.

Básicamente puedes guardar el script en cualquier ubicación que desees, pero si lo guardas en una ubicación que no está incluida en `$PATH`, tendrás que ejecutarlo anteponiendo `./` al nombre del script. Por lo tanto, escribir simplemente **`hello`** no basta para ejecutar tu script; escribe **`./hello`** para ejecutarlo. Ten en cuenta que `./` también es obligatorio si quieres ejecutar el script desde el directorio actual, ya que en Linux el directorio actual no está incluido en la variable `$PATH`. También puedes colocarlo en un directorio estándar que sí esté incluido en la variable `$PATH`, como `/usr/local/bin`. En el Ejercicio 19-1 aplicarás estas habilidades y escribirás un shell script sencillo.

> [!example] Ejercicio 19-1: Escritura de un shell script sencillo
> 1. Usa **`vim`** para crear un script llamado **`hello`** en tu directorio personal (*home*).
> 2. Añade a este script el contenido que ves en el Ejemplo 19-1 y ciérralo.
> 3. Usa **`./hello`** para intentar ejecutarlo. Recibirás un mensaje de error de permiso denegado («permission denied»).
> 4. Escribe **`chmod +x hello`** e intenta ejecutarlo de nuevo. Verás que ahora funciona.

## Uso de variables y entrada de datos

Los scripts de Bash en Linux son mucho más que una simple lista de comandos ejecutados secuencialmente. Una de las grandes ventajas de los scripts es que pueden trabajar con variables y entrada de datos para volverse flexibles. En esta sección aprenderás a trabajar con variables y entrada de datos.

### Uso de parámetros posicionales

Al iniciar un script, puedes utilizar argumentos. Un *argumento* es cualquier elemento que coloques detrás del comando del script al iniciarlo. Los argumentos sirven para hacer que un script sea más flexible. Toma como ejemplo el comando **`useradd lisa`**. En este ejemplo, el comando es **`useradd`**, y el argumento **`lisa`** especifica qué debe hacerse. En este caso, debe crearse un usuario llamado **`lisa`**. Aquí, **`lisa`** es el argumento del comando **`useradd`**. Dentro de un script, al primer argumento se hace referencia como **`$1`**, al segundo argumento como **`$2`**, y así sucesivamente. El script del Ejemplo 19-2 muestra cómo puede usarse un argumento. ¡Anímate a probarlo con los argumentos que quieras!

**Ejemplo 19-2** Script que utiliza argumentos

```bash
#!/bin/bash
# ejecuta este script con algunos argumentos
echo The first argument is $1
echo The second argument is $2
echo The third argument is $3
```

Si probaste a ejecutar el código de ejemplo del Ejemplo 19-2, quizá notaste que su diseño no es perfecto. Si pasas tres argumentos al ejecutar el script, funcionará perfectamente. Si solo pasas dos argumentos, el tercer `echo` imprimirá la línea sin ningún valor para `$3`. Si pasas cuatro argumentos, el cuarto valor (que se almacenaría en `$4`) nunca se utilizará. Por tanto, si quieres trabajar con argumentos, te convendrá emplear un enfoque más flexible. El Ejemplo 19-3 muestra un script que utiliza un enfoque más flexible.

**Ejemplo 19-3** Script que utiliza argumentos de forma flexible

```bash
#!/bin/bash
# ejecuta este script con algunos argumentos
echo you have entered $# arguments
for i in $@
do
  echo $i
done
exit 0
```

En el Ejemplo 19-3 se introducen dos nuevos elementos relacionados con los argumentos:

- `$#` es un contador que indica cuántos argumentos se utilizaron al iniciar el script.
- `$@` hace referencia a todos los argumentos que se utilizaron al iniciar el script.

Para evaluar los argumentos que se usaron al iniciar este script, puedes utilizar un bucle condicional con **`for`**. En los bucles condicionales con **`for`**, los comandos se ejecutan mientras la condición sea verdadera. En este script, la condición es **`for i in $@`**, que significa «para cada argumento». Cada vez que el script recorre el bucle, se asigna un valor de la variable `$@` a la variable `$i`. Así, mientras queden argumentos, el cuerpo del script se ejecutará. El cuerpo de un bucle **`for`** siempre comienza con **`do`** y se cierra con **`done`**, y entre ambos se enumeran los comandos que deben ejecutarse. De este modo, el script del Ejemplo 19-3 usará **`echo`** para mostrar el valor de cada argumento y se detendrá cuando no queden más argumentos disponibles. En el Ejercicio 19-2 puedes probarlo por ti mismo escribiendo un script que trabaje con parámetros posicionales.

> [!example] Ejercicio 19-2: Trabajo con parámetros posicionales
> 1. Abre un editor, crea un script llamado **`ex192`** y copia en él el contenido del Ejemplo 19-2.
> 2. Guarda el script y hazlo ejecutable.
> 3. Ejecuta el comando **`./ex192 a b c`**. Verás que se imprimen tres líneas.
> 4. Ejecuta el comando **`./ex192 a b c d e f`**. Verás que siguen imprimiéndose tres líneas.
> 5. Abre un editor para crear el script **`ex193`** y copia en él el contenido del Ejemplo 19-3.
> 6. Guarda el script y hazlo ejecutable.
> 7. Ejecuta el comando **`./ex193 a b c d e`**. Verás que se imprimen cinco líneas.
> 8. Ejecuta el comando **`./ex193`** sin argumentos. Verás que el comando no muestra ningún argumento, pero sí indica que se introdujeron cero argumentos.

### Trabajo con variables

> [!important] Tema clave

Una *[variable](../Ap%C3%A9ndices/Glosario.md#^gloss285)* es una etiqueta que se utiliza para hacer referencia a una ubicación específica en memoria que contiene un valor determinado. Las variables pueden definirse de forma estática mediante `NAME=value` o de forma dinámica. Existen dos soluciones para definir una variable de forma dinámica:

> [!important] Tema clave

- Usar **`read`** en el script para pedir entrada de datos al usuario que ejecuta el script.
- Usar sustitución de comandos (*command substitution*) para aprovechar el resultado de un comando y asignarlo a una variable. Por ejemplo, el comando **`date +%d-%m-%y`** muestra la fecha actual en formato día-mes-año. Para asignar esa fecha a una variable en un script, podrías usar el comando **`TODAY=$(date +%d-%m-%y)`**.
- En la sustitución de comandos, solo tienes que encerrar entre paréntesis el comando cuyo resultado deseas utilizar, con un signo de dólar precediendo al paréntesis de apertura. Como alternativa a esta notación, puedes usar comillas invertidas (*backquotes*). Así, el comando **`` TODAY=`date +%d-%m-%y` ``** haría exactamente lo mismo.

En la sección anterior sobre parámetros posicionales aprendiste a proporcionar argumentos al iniciar un script. En algunos casos, un enfoque más eficiente consiste en solicitar la información cuando se detecta que falta algo esencial. El script del Ejemplo 19-4 muestra cómo hacerlo utilizando **`read`**.

**Ejemplo 19-4** Script que utiliza el comando **`read`**

```bash
#!/bin/bash
if [ -z $1 ]; then
         echo enter a name
         read NAME
else
         NAME=$1
fi
echo you have entered the text $NAME
exit 0
```

En el Ejemplo 19-4 se utiliza una sentencia **`if ... then ... else ... fi`** para comprobar si el argumento **`$1`** existe. Esto se hace mediante el comando **`test`**, que puede escribirse de dos maneras: **`test`** o **`[ ... ]`**. En el Ejemplo 19-4, la línea **`if [ -z $1 ]`** se ejecuta para verificar si la evaluación **`-z $1`** es verdadera. La prueba **`-z`** comprueba si `$1` no existe. Dicho de otro modo, la línea **`if [ -z $1 ]`** comprueba si `$1` está vacío; si es así, significa que no se proporcionó ningún argumento al iniciar este script. En ese caso, se ejecutan los comandos situados después de la sentencia **`then`**. Ten en cuenta que, al escribir el comando **`test`** con corchetes, es imprescindible incluir un espacio después del corchete de apertura y un espacio antes del corchete de cierre; sin estos espacios, el comando no funcionará.

Observa que la sentencia **`then`** aparece inmediatamente después del comando **`test`**. Esto es posible porque se utiliza un punto y coma (`;`). El punto y coma es un separador de comandos y puede sustituir a un salto de línea en un script. Dentro de la rama **`then`** se ejecutan dos comandos: un comando **`echo`** que muestra un mensaje en pantalla y un comando **`read`**. El comando **`read`** detiene el script para que la entrada del usuario pueda procesarse y almacenarse en la variable `NAME`. Así, la línea **`read NAME`** guarda toda la entrada del usuario en la variable `NAME`, que se utilizará más adelante en el script.

En el Ejemplo 19-4, la siguiente parte comienza con la sentencia **`else`**. Los comandos que siguen a la sentencia **`else`** se ejecutan en todos los demás casos, lo que aquí significa «si se proporcionó un argumento». Si ese es el caso, se define la variable `NAME` y se le asigna el valor actual de `$1`.

Fíjate en cómo se define la variable: inmediatamente después del nombre de la variable hay un signo `=`, seguido por `$1`. Ten en cuenta que nunca debes usar espacios al definir variables.

Después, la estructura **`if`** se cierra con una sentencia **`fi`**. Una vez completada la estructura **`if`**, tienes la certeza de que la variable `NAME` está definida y tiene un valor. La última línea del script lee el valor de la variable `NAME` y lo muestra por `STDOUT` mediante el comando **`echo`**. Observa que, para consultar el valor actual de una variable, el script hace referencia al nombre de la variable precedido por un signo `$`.

En el Ejercicio 19-3 puedes practicar el trabajo con entrada de datos.

> [!example] Ejercicio 19-3: Trabajo con entrada de datos
> 1. Abre un editor y crea un script llamado **`ex193`**. Introduce el contenido del Ejemplo 19-4 en este script.
> 2. Guarda el script en disco y usa **`chmod +x ex193`** para hacerlo ejecutable.
> 3. Ejecuta el script usando **`./ex193`** sin argumentos adicionales. Verás que solicita una entrada de datos.
> 4. Ejecuta el script usando **`hello`** como argumento. Mostrará «you have entered the text hello» por `STDOUT`.

## Uso de bucles condicionales

Como ya has visto, puedes utilizar *[bucles condicionales](../Ap%C3%A9ndices/Glosario.md#^gloss037)* en un script. Estos bucles condicionales se ejecutan únicamente si se cumple una determinada condición. En Bash se utilizan con frecuencia los siguientes bucles condicionales:

> [!important] Tema clave

- **`if … then … else`:** se utiliza para ejecutar código si una condición específica es verdadera.
- **`for`:** se utiliza para ejecutar comandos para un rango de valores.
- **`while`:** se utiliza para ejecutar código mientras una condición específica sea verdadera.
- **`until`:** se utiliza para ejecutar código hasta que una condición específica sea verdadera.
- **`case`:** se utiliza para evaluar valores específicos, cuando se espera de antemano un número limitado de valores.

### Trabajar con if … then … else

La construcción **`if … then … else`** es habitual para evaluar condiciones específicas. Ya viste un ejemplo de ella en el Ejemplo 19-4. Este bucle condicional suele utilizarse junto con el comando **`test`**, que viste en acción anteriormente para comprobar si existe un archivo. Este comando también te permite hacer muchas otras cosas, como comparar archivos, comparar números enteros y mucho más.

> [!tip] Consejo
> Consulta la página `man` del comando **`test`**.

La construcción básica con **`if`** es **`if ... then ... fi`**. Esta construcción evalúa una única condición, como en el siguiente ejemplo:

```bash
if [ -z $1 ]
then
       echo no value provided
fi
```

En el Ejemplo 19-4 viste cómo se pueden evaluar dos condiciones incluyendo **`else`** en la sentencia. El Ejemplo 19-5 muestra cómo se pueden evaluar múltiples condiciones contrayendo **`else`** con **`if`** para formar **`elif`**. Esta construcción resulta útil cuando es necesario comprobar muchos valores diferentes. En el Ejemplo 19-5 observa que también se utilizan varios comandos **`test`**.

**Ejemplo 19-5** Script con **`if … then … else`**

```bash
#!/bin/bash
# ejecuta este script con un argumento
# el objetivo es averiguar si el argumento es un archivo o un directorio
if [ -f $1 ]
then
       echo "$1 is a file"
elif [ -d $1 ]
then
       echo "$1 is a directory"
else
       echo "I do not know what \$1 is"
fi
exit 0
```

Observa también el uso de la barra invertida (`\`) en el Ejemplo 19-5. Este carácter indica al shell que no debe interpretar el carácter siguiente, lo que se conoce como *escapar* el carácter. Evidentemente, si quisieras que se imprimiera el valor de **`$1`** en lugar de la cadena **`$1`**, tendrías que eliminar la **`\`**.

### Uso de || y &&

En lugar de escribir sentencias **`if ... then`** completas, puedes utilizar los operadores lógicos **`||`** y **`&&`**. **`||`** es un operador lógico *[OR](../Ap%C3%A9ndices/Glosario.md#^gloss158)* y ejecutará la segunda parte de la sentencia solo si la primera parte no es verdadera; **`&&`** es el operador lógico *[AND](../Ap%C3%A9ndices/Glosario.md#^gloss007)* y ejecutará la segunda parte de la sentencia solo si la primera parte es verdadera. Considera estos dos comandos de una línea (*one-liners*):

```text
[ -z $1 ] && echo no argument provided
ping -c 1 10.0.0.20 2>/dev/null || echo node is not available
```

En el primer ejemplo se realiza una comprobación (utilizando la sintaxis alternativa del comando **`test`**) para ver si `$1` está vacío. Si esa comprobación es verdadera (lo que básicamente significa que el comando **`test`** finaliza con el código de salida 0), se ejecuta el segundo comando.

En el segundo ejemplo se utiliza un comando **`ping`** para comprobar la disponibilidad de un host. En este ejemplo se emplea el operador lógico OR para mostrar con `echo` el texto «node is not available» en caso de que el comando **`ping`** no haya tenido éxito. A menudo verás que, en lugar de sentencias **`if … then`** escritas por completo, se utilizan las construcciones **`&&`** y **`||`**. En el Ejercicio 19-4 puedes practicar algunas habilidades con **`if … then … else`**, utilizando ya sea **`if ... then … else`** o **`&&`** y **`||`**.

> [!example] Ejercicio 19-4: Uso de if ... then ... else
> En este ejercicio, trabajarás en un script que comprueba si el argumento es un archivo, un directorio o ninguno de los dos.
>
> 1. Abre un editor y crea un script con el nombre **`filechk`**.
> 2. Copia el contenido del Ejemplo 19-5 en este script.
> 3. Ejecuta un par de pruebas con él, como:
>   ```text
>   ./filechk /etc/hosts
>   ./filechk /usr
>   ./filechk non-existing-file
>   ```

### Aplicación de for

El condicional **`for`** ofrece una solución excelente para procesar rangos de datos. En el Ejemplo 19-6 puedes ver el primer script con **`for`**, donde se define un rango y se procesa mientras queden valores sin procesar en dicho rango.

**Ejemplo 19-6** Script con **`for`**

```bash
#!/bin/bash
#
for (( COUNTER=100; COUNTER>1; COUNTER-- )); do
          echo $COUNTER
done
exit 0
```

Una sentencia condicional **`for`** siempre comienza con **`for`**, seguido de la condición que debe comprobarse. Luego viene **`do`**, seguido de los comandos que deben ejecutarse si la condición es verdadera, y la sentencia condicional se cierra con **`done`**.

En el Ejemplo 19-6 puedes ver que la condición es un rango de números asignados a la variable `COUNTER`. Primero se inicializa la variable con el valor 100 y, mientras el valor sea mayor que 1, en cada *[iteración](../Ap%C3%A9ndices/Glosario.md#^gloss115)* se resta 1. Mientras la condición sea verdadera, se muestra el valor de la variable `$COUNTER` mediante los comandos **`echo`**.

El Ejemplo 19-7 muestra uno de mis comandos de una línea favoritos con **`for`**. En esta ocasión, el rango se define como una serie de números que comienza en 100 y llega hasta 104.

**Ejemplo 19-7** Comando de una línea con **`for`**

```bash
for i in {100..104}; do ping -c 1 192.168.4.$i >/dev/null && echo
  192.168.4.$i is up; done
```

Fíjate en cómo se define el rango: especificas el primer número, seguido de dos puntos y cerrado con el último número del rango. Con **`for i in`**, cada uno de estos números se asigna a la variable **`i`**. Para cada uno de estos números se ejecuta un comando **`ping`**, donde la opción **`-c 1`** garantiza que solo se envíe una solicitud de ping.

En este comando **`ping`**, lo que importa no es la salida, razón por la cual el resultado se redirige al dispositivo `/dev/null`. En función del estado de salida (*exit status*) del comando **`ping`**, se ejecuta la parte que sigue a **`&&`**. Así, si se pudo alcanzar el host, se muestra una línea indicando que está activo.

### Comprensión de while y until

Mientras que la sentencia **`for`** que acabas de leer resulta útil para recorrer rangos de elementos, la sentencia **`while`** es útil si deseas monitorizar algo como la disponibilidad de un proceso. En el Ejemplo 19-8 puedes ver cómo se utiliza **`while`** para monitorizar la actividad de un proceso.

**Ejemplo 19-8** Monitorización de procesos con **`while`**

```bash
#!/bin/bash
#
# uso: monitor <processname>
while ps aux | grep $1 | grep -v grep > ~/output.txt
do
      sleep 5
done

clear
echo your process has stopped
logger $1 is no longer present
```

El script del Ejemplo 19-8 consta de dos partes. En primer lugar, está el bucle **`while`**. En segundo lugar, está todo lo que debe ejecutarse cuando el bucle **`while`** deja de evaluarse como verdadero. El núcleo del bucle **`while`** es el comando **`ps`**, cuya salida se filtra con `grep` buscando la aparición de `$1`. Fíjate en el uso de **`grep -v grep`**, que excluye del resultado las líneas que contienen el comando **`grep`**. Ten en cuenta que el comando **`ps`** incluirá todos los comandos en ejecución, incluido el propio comando **`grep`** al que se redirige por tubería (*pipeline*) la salida del comando **`ps`**. Esto puede provocar una coincidencia de falso positivo. Los resultados del comando **`ps aux`** se redirigen al archivo `~/output.txt`. Eso permite leer los resultados más tarde desde `~/output.txt` si es necesario, pero no se muestran de forma predeterminada.

Los comandos que deben ejecutarse si la sentencia se evalúa como verdadera van después de la sentencia **`while`**. En este caso, el comando es **`sleep 5`**, que básicamente pausará el script durante 5 segundos. Mientras el comando del **`while`** se evalúe como verdadero, seguirá ejecutándose. Cuando deje de hacerlo (lo que en este caso significa que el proceso ya no está disponible), se detiene y se pueden ejecutar los comandos que siguen al bucle **`while`**.

La contraparte de **`while`** es **`until`**, que abre una iteración que dura hasta que la condición sea verdadera. En el Ejemplo 19-9 se utiliza **`until`** para filtrar la salida del comando **`users`** en busca de la aparición de `$1`, que sería un nombre de usuario. Hasta que este comando sea verdadero, la iteración continúa. Cuando se encuentra el nombre de usuario en la salida de **`users`**, la iteración se cierra y se ejecutan los comandos posteriores al bucle **`until`**.

**Ejemplo 19-9** Monitorización del inicio de sesión de un usuario con **`until`**

```bash
#!/bin/bash
#
until users | grep $1 > /dev/null
do
    echo $1 is not logged in yet
    sleep 5
done
echo $1 has just logged in
```

### Comprensión de case

El último de los bucles de iteración importantes es **`case`**. La sentencia **`case`** se utiliza para evaluar un conjunto de valores esperados. En particular, la sentencia **`case`** resulta importante en los scripts de inicio de Linux que se utilizaban para arrancar servicios en versiones anteriores de RHEL. En una sentencia **`case`**, defines cada argumento específico que esperas, seguido del comando que debe ejecutarse si se utilizó dicho argumento.

En el Ejemplo 19-10 puedes ver la estructura base de la sentencia **`case`** que se utilizaba en los scripts de servicio en versiones anteriores de RHEL para iniciar casi cualquier servicio. Esta sentencia trabaja sobre `$1`, que es el nombre de un script de inicio. Después del nombre del script, el usuario puede escribir **`start`**, **`stop`**, **`restart`**, etc.

**Ejemplo 19-10** Evaluación de casos específicos con **`case`**

```bash
case "$1" in
   start)
            start;;
   stop)
            rm -f $lockfile
            stop;;
   restart)
            restart;;
   reload)
            reload;;
   status)
            status
            ;;
   *)
            echo "Usage: $0 (start|stop|restart|reload|status) "
            ;;
esac
```

La sentencia **`case`** tiene algunas particularidades. Para empezar, la sintaxis genérica es `case` *elemento-a-evaluar* `in`. Esta sintaxis va seguida de una lista de todos los posibles valores que deben evaluarse. Cada elemento se cierra con un paréntesis de cierre. Este `)` va seguido de una lista de comandos que deben ejecutarse si se utilizó un argumento específico. La lista de comandos se cierra con un doble punto y coma. Este `;;` puede colocarse directamente después del último comando o en una línea aparte. Observa también que `*)` hace referencia a todas las demás opciones no especificadas previamente. Es una cláusula comodín (*catchall*). La sentencia **`case`** se cierra con una sentencia **`esac`**.

Ten en cuenta que las evaluaciones en **`case`** se realizan en orden. Cuando se produce la primera coincidencia, la sentencia **`case`** no evaluará nada más. Dentro de la evaluación se pueden utilizar patrones de tipo comodín (*wildcard*). Esto se ve en la evaluación `*)`, que coincide con todo. Pero también podrías usar evaluaciones como `start|Start|START)` para contemplar el uso de distintas combinaciones de mayúsculas y minúsculas.

### Depuración de scripts de shell Bash

Cuando un script no hace lo que esperas que haga, resulta útil depurarlo. Prueba a ejecutarlo como argumento del comando **`bash -x`**. Este comando te muestra línea por línea lo que el script está intentando hacer y también te indica errores específicos si no funciona. El Ejemplo 19-11 muestra un script ejecutado con **`bash -x`** donde queda inmediatamente claro que el comando **`grep`** no sabe qué se espera que haga; el motivo es que le falta un argumento sobre el que trabajar.

**Ejemplo 19-11** Uso de **`bash -x`** para depurar scripts

```bash
[root@server1 ~]# bash -x 319.sh
+ grep
Usage: grep [OPTION]... PATTERN [FILE]...
Try 'grep --help' for more information.
+ users
+ echo is not logged in yet
is not logged in yet
+ sleep 5
```

## Resumen

En este capítulo aprendiste a escribir scripts de shell. También trabajaste con varios ejemplos y ahora estás familiarizado con algunos de los elementos básicos necesarios para crear un script con éxito.

---

## Tareas de preparación para el examen

Como se menciona en la sección «Cómo usar este libro» de la Introducción, tienes varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria en el [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 19-2 enumera una referencia para estos temas clave y el número de página en el que se encuentra cada uno.

> [!important] Tema clave

**Tabla 19-2** Temas clave del Capítulo 19

| Elemento de tema clave | Descripción |
| --- | --- |
| Párrafo | Definición de variable |
| Lista | Definición dinámica de variables |
| Lista | Descripción general de los bucles condicionales |

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[shebang](../Ap%C3%A9ndices/Glosario.md#^gloss231)

[parent shell](../Ap%C3%A9ndices/Glosario.md#^gloss166)

[subshell](../Ap%C3%A9ndices/Glosario.md#^gloss251)

[variable](../Ap%C3%A9ndices/Glosario.md#^gloss285)

[bucle condicional](../Ap%C3%A9ndices/Glosario.md#^gloss037)

[OR](../Ap%C3%A9ndices/Glosario.md#^gloss158)

[AND](../Ap%C3%A9ndices/Glosario.md#^gloss007)

[iteración](../Ap%C3%A9ndices/Glosario.md#^gloss115)

## Preguntas de repaso

Las preguntas que siguen están pensadas para ayudarte a comprobar tu conocimiento de los conceptos y la terminología, así como la amplitud de tus conocimientos. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que-R1)**. ¿Qué efecto tiene que un script *no* comience con un shebang? ^ch19que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que-R2)**. ¿Cómo puedes comprobar si una variable `VAR` no tiene valor? ^ch19que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que-R3)**. ¿Qué utilizarías en un script para contar el número de argumentos que se han empleado? ^ch19que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que-R4)**. ¿Qué utilizarías para hacer referencia a todos los argumentos que se han empleado al iniciar el script? ^ch19que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que-R5)**. ¿Cómo procesas la entrada del usuario en un script? ^ch19que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que-R6)**. ¿Cuál es la forma más sencilla de comprobar si un archivo existe y ejecutar el comando **`echo "file does not exist"`** si no existe? ^ch19que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que-R7)**. ¿Qué comprobación realizarías para averiguar si un elemento es un archivo o un directorio? ^ch19que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que-R8)**. ¿Qué construcción utilizarías para evaluar un rango de elementos? ^ch19que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que-R9)**. ¿Cómo cierras una sentencia **`elif`** en un script? ^ch19que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch19que-R10)**. En una sentencia **`case`**, evalúas un rango de elementos. Para cada uno de esos elementos, ejecutas uno o más comandos. ¿Qué debes utilizar después del último comando para cerrar ese elemento específico? ^ch19que-R10a

---

## Laboratorio de fin de capítulo

En este laboratorio de fin de capítulo aplicarás tus habilidades de scripting para escribir dos scripts sencillos.

## Laboratorio 19.1

1. Escribe un script que trabaje con argumentos. Si se utiliza el argumento **`one`**, el script debe crear un archivo llamado `/tmp/one`. Si se utiliza el argumento **`two`**, el script debe enviar un mensaje con el asunto «two» al usuario `root`.
2. Escribe un script de cuenta regresiva. El script debe utilizar un argumento (y no más de uno). Este argumento especifica el número de minutos de la cuenta regresiva. Debe comenzar con ese número de minutos y descontar segundo a segundo, escribiendo el texto «there are nn seconds remaining» en cada iteración. Utiliza **`sleep`** para definir los segundos. Cuando ya no quede tiempo, el script debe mostrar con `echo` «time is over» y finalizar.

---

[← Cap. 18](18%20-%20Habilidades%20Esenciales%20de%20Resoluci%C3%B3n%20de%20Problemas.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 20 →](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/20%20-%20Configuraci%C3%B3n%20de%20SSH.md)
