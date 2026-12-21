---
title: "Manual de grep (GREP(1))"
language: es
tags:
  - linux
  - cli
  - grep
  - regex
  - manual
---

# GREP(1) — Manual de usuario

> **Fuente:** `man grep` (GNU grep 3.11 · 2019-12-29) — Adaptado y traducido íntegramente al español técnico.

## NOMBRE

`grep`, `egrep`, `fgrep`, `rgrep` — muestran líneas que concuerdan con un patrón.

## SINOPSIS

```bash
grep [OPCIÓN...] PATRONES [ARCHIVO...]
grep [OPCIÓN...] -e PATRONES ... [ARCHIVO...]
grep [OPCIÓN...] -f ARCHIVO_PATRÓN ... [ARCHIVO...]
```

## DESCRIPCIÓN

`grep` busca `PATRONES` en cada `ARCHIVO`. `PATRONES` consiste en uno o más patrones separados entre sí por un salto de línea; `grep` mostrará cada línea donde encuentre una coincidencia con alguno de dichos patrones. Por lo general, los patrones deben ir entrecomillados cuando se invoca `grep` desde una *shell*.

Si `ARCHIVO` se especifica como `-`, se leerá desde la entrada estándar (`stdin`). Si no se proporciona ningún `ARCHIVO`, las búsquedas recursivas examinan el directorio de trabajo actual y las búsquedas no recursivas leen de la entrada estándar.

Debian también incluye los programas variantes `egrep`, `fgrep` y `rgrep`, que equivalen respectivamente a `grep -E`, `grep -F` y `grep -r`. Estas variantes están obsoletas (*deprecated*) en el proyecto original (*upstream*), aunque Debian las mantiene por compatibilidad hacia atrás (*backward compatibility*). Por motivos de portabilidad, se recomienda evitar las variantes y utilizar `grep` junto con la opción correspondiente.

---

## OPCIONES

### Información genérica de la aplicación

- `--help`  
  Muestra un breve mensaje de uso y finaliza.

- `-V`, `--version`  
  Muestra la versión de `grep` y termina.

### Sintaxis del patrón

- `-E`, `--extended-regexp`  
  Interpreta `PATRONES` como expresiones regulares extendidas (*ERE*, véase más adelante).

- `-F`, `--fixed-strings`  
  Interpreta `PATRONES` como cadenas literales fijas, no como expresiones regulares.

- `-G`, `--basic-regexp`  
  Interpreta `PATRONES` como expresiones regulares básicas (*BRE*, véase más adelante). Es el comportamiento predeterminado.

- `-P`, `--perl-regexp`  
  Interpreta `PATRONES` como expresiones regulares compatibles con Perl (*PCRE*). Esta opción sigue siendo experimental cuando se combina con `-z` (`--null-data`), y `grep -P` puede emitir advertencias sobre funcionalidades no implementadas.

### Control de coincidencias

- `-e PATRONES`, `--regexp=PATRONES`  
  Utiliza `PATRONES` como patrones de búsqueda. Si esta opción se usa varias veces o se combina con `-f` (`--file`), se buscan todos los patrones indicados. Resulta útil para proteger un patrón que comience por `-`.

- `-f ARCHIVO`, `--file=ARCHIVO`  
  Obtiene los patrones desde `ARCHIVO`, uno por línea. Si esta opción se utiliza varias veces o se combina con `-e` (`--regexp`), se buscan todos los patrones proporcionados. Un archivo vacío contiene cero patrones y, por lo tanto, no coincide con nada. Si `ARCHIVO` es `-`, los patrones se leen desde la entrada estándar.

- `-i`, `--ignore-case`  
  Ignora las diferencias entre mayúsculas y minúsculas tanto en los patrones como en los datos de entrada, de modo que caracteres que difieran únicamente en mayúscula/minúscula coincidirán.

- `--no-ignore-case`  
  No ignora las diferencias entre mayúsculas y minúsculas en los patrones ni en los datos de entrada (comportamiento predeterminado). Esta opción es útil para pasarla a *scripts* de *shell* que ya utilizan `-i`, ya que ambas opciones se anulan entre sí.

- `-v`, `--invert-match`  
  Invierte el sentido de la coincidencia, seleccionando las líneas que **no** concuerdan con el patrón.

- `-w`, `--word-regexp`  
  Selecciona únicamente las líneas que contienen coincidencias que forman palabras completas. La comprobación exige que la subcadena coincidente esté al principio de la línea o precedida por un carácter que no forme parte de una palabra, y de forma análoga, al final de la línea o seguida por un carácter que no forme parte de una palabra. Los caracteres constitutivos de palabra son letras, dígitos y el guion bajo (`_`). Esta opción no tiene efecto si también se especifica `-x`.

- `-x`, `--line-regexp`  
  Selecciona únicamente las líneas que coinciden en su totalidad con el patrón. Para patrones de expresión regular, equivale a rodear el patrón con paréntesis entre `^` y `$`.

### Control general de la salida

- `-c`, `--count`  
  Suprime la salida normal; en su lugar imprime el número de líneas coincidentes por cada archivo de entrada. Con `-v` (`--invert-match`), cuenta las líneas que no coinciden.

- `--color[=CUANDO]`, `--colour[=CUANDO]`  
  Rodea las cadenas coincidentes (no vacías), líneas coincidentes, nombres de archivo, números de línea, desplazamientos de bytes (*byte offsets*) y separadores (para campos y grupos de líneas de contexto) con secuencias de escape para resaltarlos en color en el terminal. Los colores se definen mediante la variable de entorno `GREP_COLORS`. `CUANDO` puede ser `never`, `always` o `auto`.

- `-L`, `--files-without-match`  
  Suprime la salida normal; en su lugar muestra el nombre de cada archivo de entrada del que normalmente no se habría impreso ninguna salida.

- `-l`, `--files-with-matches`  
  Suprime la salida normal; en su lugar muestra el nombre de cada archivo de entrada del que normalmente se habría impreso salida. La exploración de cada archivo se detiene en la primera coincidencia.

- `-m NÚM`, `--max-count=NÚM`  
  Detiene la lectura de un archivo tras `NÚM` líneas coincidentes. Si `NÚM` es cero, `grep` se detiene de inmediato sin leer la entrada. Un valor de `NÚM` igual a `-1` se trata como infinito y `grep` no se detiene (comportamiento por defecto). Si la entrada proviene de la entrada estándar asociada a un archivo regular y se emiten `NÚM` líneas coincidentes, `grep` garantiza que el puntero de la entrada estándar quede posicionado justo después de la última línea coincidente antes de salir, independientemente de la presencia de líneas de contexto posteriores; esto permite que un proceso invocador reanude la búsqueda. Cuando `grep` se detiene tras `NÚM` líneas coincidentes, imprime igualmente las líneas de contexto posteriores que correspondan. Si también se usa `-c` o `--count`, `grep` no imprimirá un recuento superior a `NÚM`. Si también se usa `-v` o `--invert-match`, `grep` se detiene tras imprimir `NÚM` líneas no coincidentes.

- `-o`, `--only-matching`  
  Imprime únicamente las partes coincidentes (no vacías) de una línea que concuerde, colocando cada parte en una línea independiente.

- `-q`, `--quiet`, `--silent`  
  Modo silencioso; no escribe nada en la salida estándar. Finaliza inmediatamente con estado de salida `0` en cuanto se encuentra una coincidencia, incluso si se detectó algún error. Véase también `-s` o `--no-messages`.

- `-s`, `--no-messages`  
  Suprime los mensajes de error sobre archivos inexistentes o ilegibles.

### Control de prefijos en las líneas de salida

- `-b`, `--byte-offset`  
  Imprime el desplazamiento de bytes (*byte offset*, empezando en `0`) dentro del archivo de entrada antes de cada línea de salida. Si se especifica `-o` (`--only-matching`), imprime el desplazamiento de la propia parte coincidente.

- `-H`, `--with-filename`  
  Imprime el nombre de archivo para cada coincidencia. Es el comportamiento por defecto cuando hay más de un archivo en el que buscar. Es una extensión de GNU.

- `-h`, `--no-filename`  
  Suprime el prefijo con el nombre de archivo en la salida. Es el comportamiento por defecto cuando solo hay un archivo (o únicamente la entrada estándar) en el que buscar.

- `--label=ETIQUETA`  
  Muestra la entrada procedente de la entrada estándar como si proviniera de un archivo llamado `ETIQUETA`. Esto resulta especialmente útil al implementar herramientas como `zgrep`, por ejemplo: `gzip -cd foo.gz | grep --label=foo -H 'algún patrón'`. Véase también la opción `-H`.

- `-n`, `--line-number`  
  Antepone a cada línea de salida su número de línea (empezando en `1`) dentro del archivo de entrada.

- `-T`, `--initial-tab`  
  Asegura que el primer carácter del contenido real de la línea comience en una parada de tabulación (*tab stop*), de modo que la alineación de tabulaciones se vea normal. Es útil junto con opciones que anteponen prefijos al contenido real: `-H`, `-n` y `-b`. Para mejorar la probabilidad de que las líneas de un mismo archivo empiecen en la misma columna, también hace que el número de línea y el desplazamiento de bytes (si están presentes) se impriman con un ancho de campo mínimo.

- `-Z`, `--null`  
  Emite un byte cero (el carácter ASCII `NUL`) en lugar del carácter que normalmente sigue a un nombre de archivo. Por ejemplo, `grep -lZ` imprime un byte cero después de cada nombre de archivo en lugar del salto de línea habitual. Esta opción elimina ambigüedades en la salida, incluso ante nombres de archivo con caracteres inusuales como saltos de línea. Puede combinarse con comandos como `find -print0`, `perl -0`, `sort -z` y `xargs -0` para procesar nombres de archivo arbitrarios.

### Control de líneas de contexto

- `-A NÚM`, `--after-context=NÚM`  
  Imprime `NÚM` líneas de contexto posterior después de cada línea coincidente. Inserta una línea con un separador de grupo (`--`) entre grupos contiguos de coincidencias. Con `-o` o `--only-matching`, no tiene efecto y emite una advertencia.

- `-B NÚM`, `--before-context=NÚM`  
  Imprime `NÚM` líneas de contexto anterior antes de cada línea coincidente. Inserta una línea con un separador de grupo (`--`) entre grupos contiguos de coincidencias. Con `-o` o `--only-matching`, no tiene efecto y emite una advertencia.

- `-C NÚM`, `-NÚM`, `--context=NÚM`  
  Imprime `NÚM` líneas de contexto tanto anterior como posterior. Inserta una línea con un separador de grupo (`--`) entre grupos contiguos de coincidencias. Con `-o` o `--only-matching`, no tiene efecto y emite una advertencia.

- `--group-separator=SEP`  
  Cuando se utilizan `-A`, `-B` o `-C`, imprime `SEP` en lugar de `--` entre grupos de líneas.

- `--no-group-separator`  
  Cuando se utilizan `-A`, `-B` o `-C`, no imprime ningún separador entre grupos de líneas.

### Selección de archivos y directorios

- `-a`, `--text`  
  Procesa un archivo binario como si fuera texto; equivale a `--binary-files=text`.

- `--binary-files=TIPO`  
  Si los datos o metadatos de un archivo indican que contiene datos binarios, asume que el archivo es de tipo `TIPO`. Los bytes no textuales indican datos binarios; se trata de bytes de salida codificados incorrectamente para el *locale* actual o bytes nulos de entrada cuando no se especifica `-z`.

  Por defecto, `TIPO` es `binary`, y `grep` suprime la salida tras detectar datos de entrada binarios o suprime la salida tras detectar datos de salida codificados incorrectamente. Cuando se suprime la salida, `grep` muestra en la salida de error estándar (`stderr`) un mensaje de una línea indicando que un archivo binario coincidió.

  Si `TIPO` es `without-match`, `grep` asume que un archivo binario no contiene coincidencias una vez detectados datos binarios; equivale a la opción `-I`.

  Si `TIPO` es `text`, `grep` procesa un archivo binario como si fuera texto; equivale a la opción `-a`.

  Cuando `TIPO` es `binary`, `grep` puede tratar los bytes no textuales como terminadores de línea incluso sin la opción `-z`. Esto implica que elegir `binary` frente a `text` puede afectar a si un patrón coincide o no con un archivo. Por ejemplo, con `binary` el patrón `q$` podría coincidir con una `q` seguida inmediatamente de un byte nulo, mientras que con `text` no coincidiría. A la inversa, con `binary` el patrón `.` (punto) podría no coincidir con un byte nulo.

  > [!warning] Advertencia
  > La opción `-a` puede emitir basura binaria, lo que puede provocar efectos secundarios indeseados si la salida es un terminal y su controlador interpreta parte de esos bytes como comandos. Por otro lado, al leer archivos cuya codificación de texto es desconocida, puede resultar útil emplear `-a` o establecer `LC_ALL='C'` en el entorno para encontrar más coincidencias, aunque no sea seguro mostrarlas directamente.

- `-D ACCIÓN`, `--devices=ACCIÓN`  
  Si un archivo de entrada es un dispositivo, una tubería con nombre (*FIFO*) o un *socket*, utiliza `ACCIÓN` para procesarlo. Por defecto, `ACCIÓN` es `read`, lo que significa que los dispositivos se leen como si fueran archivos ordinarios. Si `ACCIÓN` es `skip`, los dispositivos se omiten silenciosamente.

- `-d ACCIÓN`, `--directories=ACCIÓN`  
  Si un archivo de entrada es un directorio, utiliza `ACCIÓN` para procesarlo. Por defecto, `ACCIÓN` es `read`, lo que lee directorios como si fueran archivos ordinarios. Si `ACCIÓN` es `skip`, los directorios se omiten silenciosamente. Si `ACCIÓN` es `recurse`, lee todos los archivos bajo cada directorio de forma recursiva, siguiendo enlaces simbólicos (*symlinks*) únicamente si se especifican en la línea de comandos; esto equivale a la opción `-r`.

- `--exclude=GLOB`  
  Omite cualquier archivo pasado en la línea de comandos cuyo sufijo de nombre coincida con el patrón `GLOB` mediante coincidencia con comodines (*wildcard matching*); un sufijo de nombre es bien el nombre completo, bien una parte final que comienza con un carácter distinto de `/` inmediatamente después de una barra (`/`) en el nombre. En búsquedas recursivas, omite cualquier subarchivo cuyo nombre base (*basename*, la parte tras la última `/`) coincida con `GLOB`. Un patrón puede usar `*`, `?` y `[...]` como comodines, y `\` para escapar literalmente un comodín o una barra invertida.

- `--exclude-from=ARCHIVO`  
  Omite archivos cuyo nombre base coincida con cualquiera de los patrones de nombre contenidos en `ARCHIVO` (usando coincidencia con comodines tal como se describe en `--exclude`).

- `--exclude-dir=GLOB`  
  Omite cualquier directorio indicado en la línea de comandos cuyo sufijo de nombre coincida con `GLOB`. Al buscar recursivamente, omite cualquier subdirectorio cuyo nombre base coincida con `GLOB`. Se ignoran las barras finales redundantes en `GLOB`.

- `-I`  
  Procesa un archivo binario como si no contuviera coincidencias; equivale a `--binary-files=without-match`.

- `--include=GLOB`  
  Busca únicamente en archivos cuyo nombre base coincida con `GLOB` (usando coincidencia con comodines tal como se describe en `--exclude`). Si se especifican opciones `--include` y `--exclude` contradictorias, prevalece la última que coincida. Si ninguna opción `--include` ni `--exclude` coincide, el archivo se incluye salvo que la primera de estas opciones sea `--include`.

- `-r`, `--recursive`  
  Lee recursivamente todos los archivos bajo cada directorio, siguiendo enlaces simbólicos únicamente si figuran en la línea de comandos. Si no se indica ningún operando de archivo, `grep` busca en el directorio de trabajo actual. Equivale a `-d recurse`.

- `-R`, `--dereference-recursive`  
  Lee recursivamente todos los archivos bajo cada directorio y sigue todos los enlaces simbólicos, a diferencia de `-r`.

### Otras opciones

- `--line-buffered`  
  Utiliza almacenamiento en *buffer* por línea (*line buffering*) para la salida. Puede provocar una penalización de rendimiento.

- `-U`, `--binary`  
  Trata los archivos como binarios. Por defecto, en MS-DOS y MS-Windows, `grep` deduce si un archivo es de texto o binario según lo descrito en `--binary-files`. Si determina que es de texto, elimina los caracteres `CR` del contenido original (para que las expresiones regulares con `^` y `$` funcionen correctamente). Especificar `-U` anula esta heurística y hace que todos los archivos se lean y pasen literalmente al motor de coincidencias; si un archivo de texto usa pares `CR/LF` al final de cada línea, algunas expresiones regulares fallarán. Esta opción no tiene efecto en plataformas distintas de MS-DOS y MS-Windows.

- `-z`, `--null-data`  
  Trata los datos de entrada y salida como secuencias de líneas terminadas por un byte cero (el carácter ASCII `NUL`) en lugar de un salto de línea. Al igual que `-Z` (`--null`), esta opción puede combinarse con comandos como `sort -z` para procesar nombres de archivo arbitrarios.

---

## EXPRESIONES REGULARES

Una expresión regular es un patrón que describe un conjunto de cadenas de caracteres. Se construyen de forma análoga a las expresiones aritméticas, utilizando diversos operadores para combinar expresiones más pequeñas.

`grep` entiende tres versiones diferentes de sintaxis de expresiones regulares: **básica** (*BRE*), **extendida** (*ERE*) y **Perl** (*PCRE*). En GNU `grep`, las expresiones regulares básicas y extendidas son simplemente notaciones distintas para la misma funcionalidad de coincidencia de patrones. En otras implementaciones, las expresiones regulares básicas suelen ser menos potentes que las extendidas, aunque ocasionalmente ocurre lo contrario. La siguiente descripción se aplica a las expresiones regulares extendidas; las diferencias respecto a las básicas se resumen al final. Las expresiones regulares compatibles con Perl (*PCRE*) disponen de funcionalidades distintas documentadas en `pcre2syntax(3)` y `pcre2pattern(3)`, pero solo funcionan si el soporte PCRE está habilitado.

Los bloques fundamentales son las expresiones regulares que coinciden con un único carácter. La mayoría de los caracteres, incluidas todas las letras y dígitos, son expresiones regulares que coinciden consigo mismos. Cualquier metacarácter con significado especial puede escaparse precediéndolo de una barra invertida (`\`).

El punto `.` coincide con cualquier carácter único. No está especificado si coincide con un error de codificación.

### Clases de caracteres y expresiones entre corchetes

Una expresión entre corchetes (*bracket expression*) es una lista de caracteres encerrada entre `[` y `]`. Coincide con cualquier carácter individual de esa lista. Si el primer carácter de la lista es el acento circunflejo (`^`), coincide con cualquier carácter que **no** esté en la lista (no está especificado si coincide con un error de codificación). Por ejemplo, `[0123456789]` coincide con cualquier dígito individual.

Dentro de una expresión entre corchetes, una expresión de rango consiste en dos caracteres separados por un guion (`-`). Coincide con cualquier carácter individual comprendido entre ambos, inclusive, según la secuencia de ordenación (*collating sequence*) y el juego de caracteres del *locale* activo. Por ejemplo, en el *locale* predeterminado `C`, `[a-d]` equivale a `[abcd]`. Muchos *locales* ordenan en orden de diccionario, donde `[a-d]` normalmente no equivale a `[abcd]`, sino que podría equivaler a `[aBbCcDd]`. Para obtener la interpretación tradicional, se puede usar el *locale* `C` estableciendo la variable de entorno `LC_ALL=C`.

Existen además ciertas clases de caracteres con nombre predefinidas dentro de expresiones entre corchetes:

- `[:alnum:]`, `[:alpha:]`, `[:blank:]`, `[:cntrl:]`, `[:digit:]`, `[:graph:]`, `[:lower:]`, `[:print:]`, `[:punct:]`, `[:space:]`, `[:upper:]` y `[:xdigit:]`.

Por ejemplo, `[[:alnum:]]` representa la clase de números y letras en el *locale* actual. En el *locale* `C` con codificación ASCII equivale a `[0-9A-Za-z]`. (Obsérvese que los corchetes en estos nombres de clase forman parte del nombre simbólico y deben incluirse además de los corchetes que delimitan la expresión). La mayoría de los metacaracteres pierden su significado especial dentro de corchetes: para incluir un `]` literal colóquelo primero en la lista; para incluir un `^` literal colóquelo en cualquier posición excepto la primera; para incluir un `-` literal colóquelo al final.

### Anclaje

El acento circunflejo `^` y el signo de dólar `$` son metacaracteres que coinciden respectivamente con la cadena vacía al principio y al final de una línea.

### La barra invertida y expresiones especiales

Los símbolos `\<` y `\>` coinciden con la cadena vacía al principio y al final de una palabra, respectivamente. El símbolo `\b` coincide con la cadena vacía en el borde de una palabra, y `\B` coincide con la cadena vacía siempre que **no** esté en el borde de una palabra. El símbolo `\w` es sinónimo de `[_[:alnum:]]` y `\W` es sinónimo de `[^_[:alnum:]]`.

### Repetición

Una expresión regular puede ir seguida de uno de los siguientes operadores de repetición:

| Operador | Significado |
| :--- | :--- |
| `?` | El elemento precedente es opcional y coincide como máximo una vez. |
| `*` | El elemento precedente coincide cero o más veces. |
| `+` | El elemento precedente coincide una o más veces. |
| `{n}` | El elemento precedente coincide exactamente `n` veces. |
| `{n,}` | El elemento precedente coincide `n` o más veces. |
| `{,m}` | El elemento precedente coincide como máximo `m` veces (extensión GNU). |
| `{n,m}` | El elemento precedente coincide al menos `n` veces, pero no más de `m` veces. |

### Concatenación

Dos expresiones regulares pueden concatenarse; la expresión resultante coincide con cualquier cadena formada por la concatenación de dos subcadenas que coincidan respectivamente con cada subexpresión.

### Alternancia

Dos expresiones regulares pueden unirse mediante el operador infijo `|`; la expresión resultante coincide con cualquier cadena que coincida con alguna de las dos subexpresiones.

### Precedencia

La repetición tiene precedencia sobre la concatenación, la cual a su vez tiene precedencia sobre la alternancia. Una subexpresión completa puede encerrarse entre paréntesis `(...)` para alterar estas reglas de precedencia y formar un grupo.

### Retrorreferencias y subexpresiones

La retrorreferencia (*back-reference*) `\n`, donde `n` es un dígito simple, coincide con la subcadena que coincidió previamente con la `n`-ésima subexpresión entre paréntesis de la expresión regular.

### Expresiones regulares básicas frente a extendidas

En las expresiones regulares básicas (*BRE*), los metacaracteres `?`, `+`, `{`, `|`, `(` y `)` pierden su significado especial; en su lugar deben emplearse las versiones escapadas con barra invertida: `\?`, `\+`, `\{`, `\|`, `\(` y `\)`.

---

## ESTADO DE SALIDA

Normalmente, el estado de salida es `0` si se selecciona alguna línea, `1` si no se selecciona ninguna y `2` si ocurre algún error. Sin embargo, si se emplea `-q`, `--quiet` o `--silent` y se selecciona una línea, el estado de salida es `0` incluso si se produjo un error.

---

## ENTORNO

El comportamiento de `grep` se ve afectado por las siguientes variables de entorno.

El *locale* para la categoría `LC_foo` se determina examinando las tres variables de entorno `LC_ALL`, `LC_foo` y `LANG`, en ese orden; la primera que esté definida establece el *locale*. Por ejemplo, si `LC_ALL` no está definida pero `LC_MESSAGES` tiene el valor `pt_BR`, se emplea portugués de Brasil para la categoría `LC_MESSAGES`. Se utiliza el *locale* `C` si ninguna de estas variables está definida, si el catálogo del *locale* no está instalado o si `grep` no fue compilado con soporte nacional de idiomas (*NLS*). El comando `locale -a` lista los *locales* disponibles en el sistema.

### `GREP_COLORS`

Controla cómo resalta la salida la opción `--color`. Su valor es una lista de capacidades separadas por dos puntos (`:`) cuyo valor predeterminado es:

```text
ms=01;31:mc=01;31:sl=:cx=:fn=35:ln=32:bn=32:se=36
```

con las capacidades booleanas `rv` y `ne` omitidas (es decir, `false`). Las capacidades soportadas son:

- `sl=`  
  Subcadena *SGR* (*Select Graphic Rendition*) para líneas seleccionadas completas (líneas coincidentes cuando se omite `-v`, o líneas no coincidentes cuando se especifica `-v`). Si además se especifican tanto la capacidad booleana `rv` como `-v`, se aplica en su lugar a las líneas de contexto coincidentes. Por defecto está vacía (par de colores predeterminado del terminal).

- `cx=`  
  Subcadena SGR para líneas de contexto completas (líneas no coincidentes cuando se omite `-v`, o líneas coincidentes cuando se especifica `-v`). Si se especifican tanto `rv` como `-v`, se aplica en su lugar a las líneas seleccionadas no coincidentes. Por defecto está vacía.

- `rv`  
  Valor booleano que invierte (intercambia) el significado de las capacidades `sl=` y `cx=` cuando se especifica `-v`. Por defecto es falso (se omite).

- `mt=01;31`  
  Subcadena SGR para texto coincidente no vacío en cualquier línea coincidente (una línea seleccionada sin `-v`, o una línea de contexto con `-v`). Establecerla equivale a fijar `ms=` y `mc=` simultáneamente al mismo valor. Por defecto: texto rojo en negrita sobre el fondo actual de la línea.

- `ms=01;31`  
  Subcadena SGR para texto coincidente no vacío en una línea seleccionada (solo se usa cuando se omite `-v`). El efecto de `sl=` (o `cx=` si `rv` está activo) sigue vigente. Por defecto: rojo en negrita sobre el fondo actual.

- `mc=01;31`  
  Subcadena SGR para texto coincidente no vacío en una línea de contexto (solo se usa cuando se especifica `-v`). El efecto de `cx=` (o `sl=` si `rv` está activo) sigue vigente. Por defecto: rojo en negrita sobre el fondo actual.

- `fn=35`  
  Subcadena SGR para nombres de archivo que preceden a cualquier línea de contenido. Por defecto: texto magenta sobre el fondo predeterminado del terminal.

- `ln=32`  
  Subcadena SGR para números de línea que preceden a cualquier línea de contenido. Por defecto: texto verde sobre el fondo predeterminado.

- `bn=32`  
  Subcadena SGR para desplazamientos de bytes que preceden a cualquier línea de contenido. Por defecto: texto verde sobre el fondo predeterminado.

- `se=36`  
  Subcadena SGR para los separadores insertados entre campos de línea seleccionada (`:`), entre campos de línea de contexto (`-`) y entre grupos de líneas adyacentes cuando se especifica contexto distinto de cero (`--`). Por defecto: texto cian sobre el fondo predeterminado.

- `ne`  
  Valor booleano que impide borrar hasta el final de la línea usando *Erase in Line* (`EL` hacia la derecha, `\33[K`) cada vez que finaliza un elemento coloreado. Es necesario en terminales que no soportan `EL` y útil en terminales donde la capacidad booleana `back_color_erase` (`bce`) de `terminfo` no aplica, cuando los colores elegidos no afectan al fondo, o cuando `EL` es demasiado lento o causa parpadeo. Por defecto es falso (se omite).

Las capacidades booleanas no llevan parte `=...`; se omiten (`false`) por defecto y pasan a `true` al especificarse.

Consulte la sección *Select Graphic Rendition (SGR)* de la documentación de su terminal para los valores permitidos. Estas subcadenas son enteros decimales concatenables con punto y coma (`;`), que `grep` ensambla en una secuencia SGR completa (`\33[...m`). Valores habituales: `1` (negrita), `4` (subrayado), `5` (parpadeo), `7` (inverso), `39` (color de texto por defecto), `30`–`37` (colores de texto), `90`–`97` (colores de texto en modo 16 colores), `38;5;0`–`38;5;255` (colores de texto en modos 88 y 256 colores), `49` (color de fondo por defecto), `40`–`47` (colores de fondo), `100`–`107` (colores de fondo en modo 16 colores) y `48;5;0`–`48;5;255` (colores de fondo en modos 88 y 256 colores).

### Variables de *locale* y POSIX

- `LC_ALL`, `LC_COLLATE`, `LANG`  
  Especifican el *locale* para la categoría `LC_COLLATE`, que determina la secuencia de ordenación utilizada al interpretar expresiones de rango como `[a-z]`.

- `LC_ALL`, `LC_CTYPE`, `LANG`  
  Especifican el *locale* para la categoría `LC_CTYPE`, que determina el tipo de caracteres (por ejemplo, cuáles son espacios en blanco) y la codificación de caracteres (UTF-8, ASCII u otra). En los *locales* `C` o `POSIX`, todos los caracteres se codifican en un solo byte y cada byte es un carácter válido.

- `LC_ALL`, `LC_MESSAGES`, `LANG`  
  Especifican el *locale* para la categoría `LC_MESSAGES`, que determina el idioma de los mensajes de `grep`. El *locale* predeterminado `C` usa mensajes en inglés estadounidense.

- `POSIXLY_CORRECT`  
  Si está definida, `grep` se comporta según los requisitos de POSIX; de lo contrario, se comporta como el resto de programas GNU. POSIX exige que las opciones que aparecen después de los nombres de archivo se traten como nombres de archivo; por defecto, dichas opciones se permutan al inicio de la lista de operandos y se interpretan como opciones. Asimismo, POSIX requiere diagnosticar las opciones no reconocidas como *"illegal"*, mientras que por defecto se diagnostican como *"invalid"*.

---

## NOTAS

Esta página de manual se mantiene solo de forma moderada; la documentación completa suele estar más actualizada.

## COPYRIGHT

Copyright 1998-2000, 2002, 2005-2023 Free Software Foundation, Inc.

Esto es software libre; consulte el código fuente para conocer las condiciones de distribución. NO existe garantía alguna; ni siquiera acerca de la COMERCIALIZACIÓN o la IDONEIDAD PARA UN FIN CONCRETO.

## ERRORES (*BUGS*)

### Informar de errores

Envíe informes de errores a `bug-grep@gnu.org`. Hay disponibles un archivo de correo (`https://lists.gnu.org/mailman/listinfo/bug-grep`) y un gestor de incidencias (`https://debbugs.gnu.org/cgi/pkgreport.cgi?package=grep`).

### Errores conocidos

Números de repetición grandes en la construcción `{n,m}` pueden hacer que `grep` consuma grandes cantidades de memoria. Además, ciertas expresiones regulares complejas requieren tiempo y espacio exponenciales y pueden agotar la memoria de `grep`.

Las retrorreferencias son muy lentas y pueden requerir tiempo exponencial.

## EJEMPLO

El siguiente ejemplo imprime la ubicación y el contenido de cualquier línea que contenga `f` y termine en `.c`, dentro de todos los archivos del directorio actual cuyo nombre contenga `g` y termine en `.h`. La opción `-n` muestra los números de línea, el argumento `--` trata las expansiones de `*g*.h` que empiecen por `-` como nombres de archivo y no como opciones, y el archivo vacío `/dev/null` fuerza que se muestren los nombres de archivo incluso si solo coincide un único archivo con `*g*.h`:

```bash
$ grep -n -- 'f.*\.c$' *g*.h /dev/null
argmatch.h:1:/* definiciones y prototipos para argmatch.c
```

La única línea coincidente es la línea 1 de `argmatch.h`. Obsérvese que la sintaxis de expresiones regulares empleada en el patrón difiere de la sintaxis de *globbing* que utiliza la *shell* para expandir nombres de archivo.

## VÉASE TAMBIÉN

### Páginas de manual relacionadas

`awk(1)`, `cmp(1)`, `diff(1)`, `find(1)`, `perl(1)`, `sed(1)`, `sort(1)`, `xargs(1)`, `read(2)`, `pcre2(3)`, `pcre2syntax(3)`, `pcre2pattern(3)`, `terminfo(5)`, `glob(7)`, `regex(7)`.

### Documentación completa

Existe un manual completo en `https://www.gnu.org/software/grep/manual/`. Si los programas `info` y `grep` están instalados correctamente en el sistema, el comando:

```bash
info grep
```

proporciona acceso al manual completo.
