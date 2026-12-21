---
title: "Manual de awk / mawk (MAWK(1))"
language: es
tags:
  - linux
  - cli
  - awk
  - mawk
  - regex
  - manual
---

# MAWK(1) — Manual de usuario (`awk`)

> **Fuente:** `man awk` → `mawk(1)` (Versión 1.3.4 · 2024-01-23) — Traducido íntegramente al español técnico.

## NOMBRE

`mawk` — lenguaje de escaneo de patrones y procesamiento de texto.

## SINOPSIS

```bash
mawk [-W option] [-F value] [-v var=value] [--] 'program text' [file ...]
mawk [-W option] [-F value] [-v var=value] [-f program-file] [--] [file ...]
```

## DESCRIPCIÓN

`mawk` es un intérprete del lenguaje de programación **AWK**. El lenguaje AWK es útil para manipular archivos de datos, extraer y procesar texto, y prototipar o experimentar con algoritmos. `mawk` es un *new awk*, es decir, implementa el lenguaje AWK tal como se define en Aho, Kernighan y Weinberger, *The AWK Programming Language* (Addison-Wesley Publishing, 1988, en adelante «el libro de AWK»). `mawk` cumple con la definición POSIX 1003.2 (borrador 11.3) de AWK —que incluye algunas características no descritas en el libro de AWK— y añade un pequeño conjunto de extensiones propias.

Un programa AWK es una secuencia de pares `pattern {action}` y definiciones de funciones. Los programas cortos se escriben en la línea de comandos, normalmente entre comillas simples `' '` para evitar su interpretación por la *shell*. Los programas más largos pueden leerse desde un archivo con la opción `-f`. Los datos de entrada se leen de la lista de archivos de la línea de comandos o de la entrada estándar (`stdin`) si la lista está vacía. La entrada se divide en registros (*records*) según la variable separadora de registros `RS`. Inicialmente `RS = "\n"`, por lo que los registros equivalen a líneas. Cada registro se evalúa contra cada `pattern` y, si coincide, se ejecuta el código de `{action}`.

---

## OPCIONES

- `-F value`  
  Establece el separador de campos (`FS`) en `value`.

- `-f file`  
  Lee el texto del programa desde `file` en lugar de la línea de comandos. Se permiten múltiples opciones `-f`.

- `-v var=value`  
  Asigna `value` a la variable de programa `var`.

- `--`  
  Indica de forma inequívoca el final de las opciones.

Las opciones anteriores están disponibles en cualquier implementación de AWK compatible con POSIX. Las opciones específicas de la implementación llevan el prefijo `-W`. `mawk` ofrece las siguientes:

- `-W dump`  
  Escribe en `stdout` un listado similar a ensamblador de la representación interna del programa y termina con código `0` (si la compilación tiene éxito).

- `-W exec file`  
  Lee el texto del programa desde `file` y actúa como última opción. Resulta una alternativa útil a `-f` en sistemas que soportan la convención *shebang* (`#!`) para *scripts* ejecutables, los cuales pasan implícitamente la ruta del *script* como parámetro final y admiten como máximo una opción con `-` en la línea `#!`. Como `mawk` permite combinar varias opciones `-W` separadas por comas, puede usarse cuando se necesita una opción `-W` adicional.

- `-W help`  
  Imprime un mensaje de uso en `stderr` y finaliza (igual que `-W usage`).

- `-W interactive`  
  Configura escrituras sin *buffer* (*unbuffered*) en `stdout` y lecturas con *buffer* por línea en `stdin`. Los registros de `stdin` son líneas independientemente del valor de `RS`.

- `-W posix`  
  Modifica el comportamiento de `mawk` para ser más estricto con POSIX:
  - Fuerza a `mawk` a no considerar `\n` como espacio.
  - El nombre original `posix_space` sigue reconociéndose, pero está obsoleto (*deprecated*).

- `-W random=num`  
  Invoca `srand` con el parámetro indicado (y anula el comportamiento de inicialización automática de semilla).

- `-W sprintf=num`  
  Ajusta el tamaño del *buffer* interno de `sprintf` de `mawk` a `num` bytes. Si necesita esta opción con frecuencia, conviene recompilar `mawk`.

- `-W traditional`  
  Omite características como las expresiones de intervalo (`{n,m}`) que no estaban soportadas en el `awk` tradicional.

- `-W usage`  
  Imprime un mensaje de uso en `stderr` y finaliza (igual que `-W help`).

- `-W version`  
  Escribe la versión y el copyright de `mawk` en `stdout`, los límites compilados en `stderr` y termina con `0`.

`mawk` acepta abreviaciones para cualquiera de estas opciones; por ejemplo, `-W v` y `-Wv` muestran la versión. También permite combinar varias opciones `-W` separándolas con comas (por ejemplo, `-Wsprint=2000,posix` o `-Winteractive,exec`), útil en invocaciones `#!` donde solo se admite un único argumento.

---

## EL LENGUAJE AWK

### 1. Estructura del programa

Un programa AWK es una secuencia de pares `pattern {action}` y definiciones de funciones de usuario.

Un `pattern` puede ser:
- `BEGIN`
- `END`
- `expression`
- `expression , expression`

Se puede omitir `pattern` o `{action}`, pero no ambos. Si se omite `{action}`, el valor implícito es `{ print }`. Si se omite `pattern`, coincide implícitamente con todos los registros. Los patrones `BEGIN` y `END` requieren obligatoriamente una acción.

Las sentencias terminan con saltos de línea, punto y coma (`;`) o ambos. Los grupos de sentencias (acciones o cuerpos de bucles) se delimitan con `{ ... }` como en C. La última sentencia de un bloque no necesita terminador. Las líneas en blanco carecen de significado; una sentencia vacía termina en `;`. Las sentencias largas pueden continuarse en la siguiente línea con una barra invertida (`\`), o partirse sin barra invertida después de una coma, llave izquierda `{`, `&&`, `||`, `do`, `else`, el paréntesis derecho de `if`, `while` o `for`, y el paréntesis derecho de una definición de función. Un comentario comienza con `#` y se extiende hasta el final de la línea.

Sentencias de control de flujo dentro de bloques:

```awk
if ( expr ) statement
if ( expr ) statement else statement
while ( expr ) statement
do statement while ( expr )
for ( opt_expr ; opt_expr ; opt_expr ) statement
for ( var in array ) statement
continue
break
```

### 2. Tipos de datos, conversión y comparación

Existen dos tipos de datos básicos: **numérico** y **cadena** (*string*). Las constantes numéricas pueden ser enteras (`-2`), decimales (`1.08`) o en notación científica (`-1.1e4`, `.28E-3`). Todos los números se representan internamente y se calculan en aritmética de coma flotante (*floating point*). Por ejemplo, `0.2e2 == 20` es verdadero y verdadero se representa como `1.0`.

Las constantes de cadena van entre comillas dobles:

```awk
"This is a string with a newline at the end.\n"
```

Las cadenas pueden continuar en la siguiente línea escapando (`\`) el salto de línea. Secuencias de escape reconocidas:

| Secuencia | Significado |
| :--- | :--- |
| `\\` | `\` |
| `\"` | `"` |
| `\a` | Alerta (*alert*, ASCII 7) |
| `\b` | Retroceso (*backspace*, ASCII 8) |
| `\t` | Tabulación (*tab*, ASCII 9) |
| `\n` | Salto de línea (*newline*, ASCII 10) |
| `\v` | Tabulación vertical (*vertical tab*, ASCII 11) |
| `\f` | Avance de página (*formfeed*, ASCII 12) |
| `\r` | Retorno de carro (*carriage return*, ASCII 13) |
| `\ddd` | 1, 2 o 3 dígitos octales para ASCII `ddd` |
| `\xhh` | 1 o 2 dígitos hexadecimales para ASCII `hh` |

Si se escapa cualquier otro carácter `\c`, se obtiene `\c` (es decir, `mawk` ignora el escape).

En realidad existe un tercer tipo básico: **número y cadena** (*number and string*), que posee simultáneamente valor numérico y valor de cadena. Las variables definidas por el usuario se crean en su primera referencia y se inicializan a `null` (valor numérico `0` y cadena `""`). Los datos no triviales de tipo *number and string* provienen de la entrada y suelen almacenarse en campos (véase la sección 4).

El tipo de una expresión depende de su contexto y se aplica conversión automática cuando es necesario. Por ejemplo:

```awk
y = x + 2 ; z = x "hello"
```

`y` recibirá un valor numérico (convirtiendo `x` a número si no lo es) y `z` recibirá una cadena (convirtiendo `x` a cadena y concatenándola con `"hello"`), sin modificar el valor ni el tipo almacenados en `x`. Una cadena se convierte a número tomando su prefijo numérico más largo (como `atof(3)`). Un número se convierte a cadena mediante `sprintf(CONVFMT, expr)`, salvo que pueda representarse exactamente como entero en la máquina anfitriona, en cuyo caso se convierte con `sprintf("%d", expr)`. `CONVFMT` se inicializa en `"%.6g"`. Las conversiones explícitas pueden forzarse con `expr ""` (a cadena) y `expr+0` (a número).

Al evaluar `expr1 rel-op expr2`: si ambos operandos son numéricos o *number and string*, la comparación es numérica; si ambos son cadena, la comparación es lexicográfica (cadena); si uno es cadena y el otro no, el no-cadena se convierte a cadena y la comparación es de cadena. El resultado es numérico (`1` o `0`).

En contextos booleanos como `if ( expr ) statement`, una cadena es verdadera si y solo si no es `""`, y un número si y solo si no es cero.

### 3. Expresiones regulares

En AWK, los registros, campos y cadenas se evalúan frecuentemente contra expresiones regulares delimitadas por barras:

```awk
expr ~ /r/
```

Esta expresión evalúa a `1` si `expr` coincide con `r` (alguna subcadena de `expr` pertenece al lenguaje definido por `r`) y a `0` en caso contrario. El operador `!~` invierte el resultado. Como pares patrón-acción:

```awk
/r/ { action }   # equivalente a:   $0 ~ /r/ { action }
```

De hecho, `/r/` equivale a `($0 ~ /r/)` en cualquier lugar, excepto a la derecha de `~` / `!~` o como argumento de una función integrada que espera una expresión regular.

AWK utiliza expresiones regulares extendidas (*ERE*), como `grep -E`. Los metacaracteres son:

```text
\ ^ $ . [ ] | ( ) * + ? { }
```

Si se usa `-W traditional`, `{` y `}` se omiten como metacaracteres de intervalo.

Construcción desde caracteres:
- `c`: coincide con cualquier carácter no metacarácter `c`.
- `\c`: coincide con la secuencia de escape correspondiente o con el carácter literal `c`.
- `.`: coincide con cualquier carácter (incluido el salto de línea `\n`).
- `^`: coincide con el inicio de la cadena.
- `$`: coincide con el final de la cadena.
- `[c1c2c3...]`: coincide con cualquier carácter de la clase (los rangos se denotan `c1-c2`).
- `[^c1c2c3...]`: coincide con cualquier carácter que **no** pertenezca a la clase.

Construcción a partir de otras expresiones regulares:
- `r1r2`: concatenación.
- `r1 | r2`: alternancia.
- `r*`: cero o más repeticiones.
- `r+`: una o más repeticiones.
- `r?`: cero o una repetición.
- `(r)`: agrupación.
- `r{n}`: exactamente `n` repeticiones.
- `r{n,}`: `n` o más repeticiones.
- `r{n,m}`: de `n` a `m` repeticiones (inclusive).
- `r{,m}`: de `0` a `m` repeticiones (extensión no estándar).

Orden de precedencia creciente: **alternancia < concatenación < repetición < agrupación**.

Por ejemplo, `/^[_a-zA-Z][_a-zA-Z0-9]*$/` y `/^[-+]?([0-9]+\.?|\.[0-9])[0-9]*([eE][-+]?[0-9]+)?$/` coinciden respectivamente con identificadores y constantes numéricas de AWK.

Cualquier expresión puede aparecer a la derecha de `~` o `!~` o pasarse a funciones que esperan una expresión regular; si es necesario se convierte a cadena y se interpreta dinámicamente como expresión regular:

```awk
BEGIN { identifier = "[_a-zA-Z][_a-zA-Z0-9]*" }
$0 ~ "^" identifier
```

`mawk` reconoce la expresión regular vacía `//`, que coincide con la cadena vacía al principio, al final y entre cada carácter:

```bash
echo abc | mawk '{ gsub(//, "X"); print }'
# Salida: XaXbXcX
```

### 4. Registros y campos

Los registros se leen de uno en uno y se almacenan en `$0`. Cada registro se divide en campos almacenados en `$1`, `$2`, ..., `$NF`. La variable integrada `NF` guarda el número de campos, y `NR` y `FNR` se incrementan en `1`. Los campos por encima de `$NF` valen `""`.

Asignar a `$0` recalcula los campos y `NF`. Asignar a `NF` o a un campo reconstruye `$0` concatenando los `$i` separados por `OFS`. Asignar a un campo con índice mayor que `NF` aumenta `NF` y reconstruye `$0`.

Los datos leídos en campos son de tipo cadena, salvo que el campo completo tenga formato numérico, en cuyo caso es *number and string*:

```bash
echo 24 24E | mawk '{ print($1>100, $1>"100", $2>100, $2>"100") }'
# Salida: 0 1 1 1
```

Aquí `$0` y `$2` son cadenas y `$1` es *number and string*: la primera comparación es numérica, la segunda de cadena, la tercera de cadena (`100` se convierte a `"100"`) y la última de cadena.

### 5. Expresiones y operadores

La sintaxis de expresiones es similar a C. Las expresiones primarias son constantes numéricas, constantes de cadena, variables, campos, *arrays* y llamadas a funciones. Los identificadores pueden contener letras, dígitos y guiones bajos (`_`), sin empezar por dígito. Las variables no se declaran; existen al referenciarse por primera vez con valor inicial `null`.

Operadores en orden de precedencia creciente:

| Categoría | Operadores |
| :--- | :--- |
| Asignación | `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `^=` |
| Condicional | `? :` |
| OR lógico | `||` |
| AND lógico | `&&` |
| Pertenencia a *array* | `in` |
| Coincidencia (*matching*) | `~`, `!~` |
| Relacionales | `<`, `>`, `<=`, `>=`, `==`, `!=` |
| Concatenación | *(sin operador explícito)* |
| Aditivos | `+`, `-` |
| Multiplicativos | `*`, `/`, `%` |
| Unarios | `+`, `-` |
| NOT lógico | `!` |
| Exponenciación | `^` |
| Incremento y decremento | `++`, `--` (prefijo y postfijo) |
| Campo | `$` |

La asignación, el operador condicional y la exponenciación asocian de derecha a izquierda; el resto, de izquierda a derecha.

### 6. Arreglos (*Arrays*)

AWK ofrece arreglos unidimensionales indexados como `array[expr]`. `expr` se convierte internamente a cadena, por lo que `A[1]` y `A["1"]` son el mismo elemento (índice `"1"`). Se denominan **arreglos asociativos** (*associative arrays*). Inicialmente un arreglo está vacío y sus elementos se crean al acceder a ellos. `expr in array` evalúa a `1` si `array[expr]` existe y a `0` en caso contrario.

El bucle `for ( var in array ) statement` recorre todos los índices de `array` en un orden no definido.

La sentencia `delete array[expr]` elimina el elemento `array[expr]`. `mawk` también soporta `delete array`, que elimina todos los elementos del arreglo.

Los arreglos multidimensionales se simulan concatenando índices con `SUBSEP`: `array[expr1,expr2]` equivale a `array[expr1 SUBSEP expr2]`. Para comprobar pertenencia se usan paréntesis:

```awk
if ( (i, j) in A ) print A[i, j]
```

### 7. Variables predefinidas (*Built-in variables*)

Inicializadas antes de ejecutar el programa:

| Variable | Descripción |
| :--- | :--- |
| `ARGC` | Número de argumentos de la línea de comandos. |
| `ARGV` | Arreglo de argumentos de la línea de comandos (`0..ARGC-1`). |
| `CONVFMT` | Formato para conversión interna de números a cadena (inicial: `"%.6g"`). |
| `ENVIRON` | Arreglo indexado por variables de entorno (`ENVIRON[var] = value`). |
| `FILENAME` | Nombre del archivo de entrada actual. |
| `FNR` | Número de registro actual dentro de `FILENAME`. |
| `FS` | Expresión regular que divide registros en campos. |
| `NF` | Número de campos del registro actual. |
| `NR` | Número de registro actual en todo el flujo de entrada. |
| `OFMT` | Formato de impresión de números (inicial: `"%.6g"`). |
| `OFS` | Separador insertado entre campos en la salida (inicial: `" "`). |
| `ORS` | Terminador de cada registro en la salida (inicial: `"\n"`). |
| `RLENGTH` | Longitud establecida por la última llamada a `match()`. |
| `RS` | Separador de registros de entrada (inicial: `"\n"`). |
| `RSTART` | Índice establecido por la última llamada a `match()`. |
| `SUBSEP` | Separador usado para construir subíndices múltiples (inicial: `"\034"`). |

### 8. Funciones integradas (*Built-in functions*)

#### Funciones de cadena

- `gsub(r,s,t)` / `gsub(r,s)`  
  Sustitución global: reemplaza cada coincidencia de la expresión regular `r` en `t` por `s` y devuelve el número de sustituciones. Si se omite `t`, usa `$0`. En `s`, `&` representa la subcadena coincidente; `\&` y `\\` insertan `&` y `\` literales.
- `index(s,t)`  
  Devuelve la posición (empezando en `1`) donde aparece la subcadena `t` en `s`, o `0` si no aparece.
- `length(s)`  
  Devuelve la longitud de la cadena o del *array* `s`.
- `match(s,r)`  
  Devuelve el índice de la primera coincidencia más larga de `r` en `s`, o `0` si no coincide. Establece `RSTART` al valor devuelto y `RLENGTH` a la longitud de la coincidencia (o `-1` si no hubo coincidencia). Si coincide con la cadena vacía, `RLENGTH` es `0` y devuelve `1` al inicio o `length(s)+1` al final.
- `split(s,A,r)` / `split(s,A)`  
  Divide `s` en campos mediante `r` (o `FS` si se omite `r`), los carga en el *array* `A` y devuelve el número de campos (véase la sección 11).
- `sprintf(format,expr-list)`  
  Devuelve una cadena formateada según `format` (véase `printf()`).
- `sub(r,s,t)` / `sub(r,s)`  
  Sustitución simple: igual que `gsub()`, pero realiza como máximo una sustitución.
- `substr(s,i,n)` / `substr(s,i)`  
  Devuelve la subcadena de `s` comenzando en `i` de longitud `n` (o hasta el final si se omite `n`).
- `tolower(s)`  
  Devuelve una copia de `s` en minúsculas.
- `toupper(s)`  
  Devuelve una copia de `s` en mayúsculas.

#### Funciones de tiempo

Disponibles en sistemas con soporte C de `mktime` y `strftime`:

- `mktime(specification)`  
  Convierte una especificación de fecha en un *timestamp* (mismas unidades que `systime`). La cadena contiene enteros decimales: `YYYY` (año), `MM` (mes, 1–12), `DD` (día, 1–31), `HH` (hora, 0–23), `MM` (minuto, 0–59), `SS` (segundo, 0–59) y opcionalmente `DST` (horario de verano: positivo = activo, cero = inactivo [defecto], negativo = determinar automáticamente con la zona horaria del sistema).
- `strftime([format [, timestamp [, utc ]]])`  
  Formatea `timestamp` usando `format` (vía `strftime` de C). Si falta `format` usa `"%c"`; si falta `timestamp` usa `systime()`; si `utc` es distinto de cero usa UTC en lugar de la hora local.
- `systime()`  
  Devuelve la hora actual en segundos desde el *Epoch* (`1970-01-01 00:00:00 UTC` en sistemas POSIX).

#### Funciones aritméticas

- `atan2(y,x)`: arcotangente de `y/x` entre `-pi` y `pi`.
- `cos(x)`: coseno de `x` (en radianes).
- `exp(x)`: función exponencial.
- `int(x)`: parte entera de `x` truncada hacia cero.
- `log(x)`: logaritmo natural.
- `rand()`: número aleatorio entre `0` y `1`.
- `sin(x)`: seno de `x` (en radianes).
- `sqrt(x)`: raíz cuadrada de `x`.
- `srand(expr)` / `srand()`: inicializa la semilla del generador pseudoaleatorio (usando el reloj si se omite `expr`) y devuelve la semilla anterior. `mawk` suele inicializar la semilla desde el reloj al arrancar, aunque puede anularse con `-Wrandom`.

### 9. Entrada y salida

Sentencias de salida:
- `print`: escribe `$0 ORS` en `stdout`.
- `print expr1, expr2, ..., exprn`: escribe `expr1 OFS expr2 OFS ... exprn ORS` en `stdout`, convirtiendo números con `OFMT` (o `"%d"` para enteros exactos).
- `printf format, expr-list`: replica la función `printf` de C ANSI (`%c`, `%d`, `%e`, `%E`, `%f`, `%g`, `%G`, `%i`, `%o`, `%s`, `%u`, `%x`, `%X`, `%%` y calificadores `h` y `l`).

La lista de argumentos puede ir opcionalmente entre paréntesis. La salida puede redirigirse añadiendo `> file`, `>> file` o `| command`. La redirección abre el archivo o comando una sola vez y las redirecciones posteriores añaden al flujo abierto. Por convención, `mawk` asocia:
- `"/dev/stderr"` con `stderr`
- `"/dev/stdout"` con `stdout`
- `"-"` y `"/dev/stdin"` con `stdin`

Variaciones de la función de entrada `getline`:
- `getline`: lee en `$0` y actualiza los campos, `NF`, `NR` y `FNR`.
- `getline < file`: lee en `$0` desde `file` y actualiza los campos y `NF`.
- `getline var`: lee el siguiente registro en `var` y actualiza `NR` y `FNR`.
- `getline var < file`: lee el siguiente registro de `file` en `var`.
- `command | getline`: lee un registro desde el *pipe* de `command` en `$0` y actualiza los campos y `NF`.
- `command | getline var`: lee un registro desde `command` en `var`.

`getline` devuelve `0` en fin de archivo (*EOF*), `-1` en caso de error y `1` si leyó correctamente. Los comandos de *pipes* se ejecutan mediante `/bin/sh`.

Otras funciones de E/S y sistema:
- `close(expr)`: cierra el archivo o *pipe* asociado a `expr`. Devuelve `0` para un archivo abierto, el estado de salida para un comando en *pipe* y `-1` en otro caso.
- `fflush(expr)`: vacía (*flush*) el *buffer* del archivo o *pipe* de salida asociado a `expr` (`0` si éxito, `-1` si falla). Sin argumento vacía `stdout`; con `""` vacía todas las salidas abiertas.
- `system(expr)`: ejecuta `expr` mediante la llamada `system` de C y devuelve su estado (`-1` si falló la llamada, el código de salida si terminó normalmente, o `señal + 256` si terminó por señal como `SIGHUP`). Los cambios en `ENVIRON` no se propagan a los subprocesos de `system` ni a los *pipes*.

### 10. Funciones definidas por el usuario

```awk
function name( args ) { statements }
```

El cuerpo puede incluir `return opt_expr` (opcional). Las llamadas pueden ser anidadas o recursivas. Las expresiones se pasan por valor y los *arrays* por referencia. Los parámetros adicionales actúan como variables locales inicializadas a `null`:

```awk
function csplit(s, A,    n, i)
{
  n = length(s)
  for (i = 1; i <= n; i++) A[i] = substr(s, i, 1)
  return n
}
```

Por convención se dejan espacios extra entre los parámetros pasados y las variables locales. Las funciones pueden invocarse antes de definirse, pero el nombre de la función y el `(` deben ir pegados para evitar ambigüedad con la concatenación.

### 11. División de cadenas, registros y archivos

AWK usa el mismo algoritmo para `split()` y para dividir registros en campos mediante `FS`, y `mawk` usa esencialmente el mismo algoritmo para dividir archivos en registros con `RS`.

Funcionamiento de `split(expr, A, sep)`:
1. Si se omite `sep`, se usa `FS`. Si `sep` es una expresión no cadena, se convierte a cadena.
2. Si `sep == " "` (un único espacio), se recorta `<SPACE>` (`/[ \t\n]+/`) al inicio y al final de `expr` y `sep` pasa a ser `<SPACE>`. En caso contrario, `sep` se trata como expresión regular, salvo que en cadenas de longitud 1 se ignoran los metacaracteres (p. ej., `split(x, A, "*")` equivale a `split(x, A, /\*/)`).
3. Si `expr` no es cadena, se convierte a cadena. Si queda `""`, `split()` devuelve `0` y `A` queda vacío. Si no, todas las coincidencias no solapadas, no vacías y más largas de `sep` dividen `expr` en `A[1]..A[n]` y devuelve `n`. Los fragmentos con forma numérica quedan tipados como *number and string*.

Para registros, `RS` actúa en realidad como **terminador** más que como separador (al igual que `ORS`). Por ejemplo, con `FS = ":+"` y `$0 = "a::b:"`, `NF = 3` (`"a"`, `"b"`, `""`); pero en un archivo con `"a::b:"` y `RS = ":+"`, solo hay dos registros (`"a"` y `"b"`). `RS = " "` no tiene trato especial. Si `FS = ""`, `mawk` divide el registro en caracteres individuales (igual que `split(s, A, "")`).

### 12. Registros multilínea

Como `mawk` interpreta `RS` como expresión regular, manejar registros multilínea es sencillo. Fijar `RS = "\n\n+"` hace que una o más líneas en blanco separen registros. Con `FS = " "` (por defecto), los saltos de línea simples actúan como separadores de campo gracias a `<SPACE>`:

- En un archivo con `"a b\nc\n\n"` y `RS = "\n\n+"`:
  - con `FS = " "`: 1 registro (`"a b\nc"`) y 3 campos (`"a"`, `"b"`, `"c"`);
  - con `FS = "\n"`: 2 campos (`"a b"` y `"c"`);
  - con `FS = ""`: 1 campo idéntico al registro.

Para considerar en blanco líneas con espacios o tabulaciones, use `RS = "\n([ \t]*\n)+"`. Por compatibilidad, `RS = ""` elimina líneas en blanco iniciales y finales y actúa como `RS = "\n\n+"`. Generalmente conviene ajustar también `ORS = "\n\n"` para conservar la separación en la salida.

### 13. Ejecución del programa

Primero se establece `ARGC` al número total de argumentos pasados a la fase de ejecución: `ARGV[0]` es el nombre del intérprete y `ARGV[1]..ARGV[ARGC-1]` contienen los argumentos restantes (excluyendo opciones y código fuente). Por ejemplo:

```bash
mawk -f prog v=1 A t=hello B
```

produce `ARGC = 5` con `ARGV[0]="mawk"`, `ARGV[1]="v=1"`, `ARGV[2]="A"`, `ARGV[3]="t=hello"`, `ARGV[4]="B"`.

A continuación se ejecutan en orden todos los bloques `BEGIN`. Si el programa solo contiene bloques `BEGIN`, termina; en caso contrario abre el flujo de entrada (desde `stdin` si `ARGC == 1`, o examinando `ARGV[1..ARGC-1]`).

Los argumentos se dividen en tres tipos: archivos, asignaciones (`var=string`) y cadenas vacías `""` (que se omiten). Si un archivo no puede abrirse, termina con código `2`. Si no hay argumentos de archivo, se lee de `stdin` (`"-"` también representa `stdin`).

Una vez abierto el flujo, cada registro se prueba contra cada patrón y se ejecutan las acciones correspondientes. Un rango `expr1,expr2` coincide con todos los registros entre `expr1` y `expr2` (inclusive). Al llegar a *EOF* de un archivo se pasa al siguiente argumento; cuando no quedan archivos, se ejecutan los bloques `END`.

Control de flujo a nivel de `pattern {action}`:
- `next`: lee el siguiente registro y reinicia la evaluación desde el primer par `pattern {action}`.
- `nextfile`: detiene el procesamiento del archivo actual, pasa al siguiente archivo en `FILENAME` y reinicia `FNR` a `1`.
- `exit opt_expr`: salta inmediatamente a los bloques `END` (o termina el programa si no hay `END` o si se invoca dentro de `END`), fijando `opt_expr` como código de salida.

---

## ENTORNO

`mawk` reconoce las siguientes variables de entorno:

- `MAWKBINMODE`  
  Véase la sección **COMPATIBILIDAD**.

- `MAWK_LONG_OPTIONS`  
  Define cómo maneja `mawk` las opciones largas estilo GNU:
  - `allow`: comprueba la opción contra el pequeño conjunto de opciones largas que reconoce (derivadas de `-W`, p. ej. `--version` de `-Wversion`).
  - `error`: muestra un mensaje de error y finaliza (comportamiento predeterminado si está configurada así o si no está definida).
  - `ignore`: ignora la opción salvo que sea una de las reconocidas.
  - `warn`: muestra una advertencia y por lo demás ignora la opción.

- `WHINY_USERS`  
  Característica de `gawk` 3.1.0 (eliminada en 4.0.0) que indica a `mawk` ordenar los índices de un *array* antes de iterar sobre sus elementos.

---

## COMPATIBILIDAD

### `mawk` 1.3.3 frente a POSIX 1003.2 borrador 11.3

POSIX 1003.2 extiende el AWK del libro con mejoras de SystemVR4 `nawk`:
- Nuevas funciones: `toupper()`, `tolower()`.
- Nuevas variables: `ENVIRON[]`, `CONVFMT`.
- Especificadores ANSI C en `printf()` y `sprintf()`.
- Opciones `-v var=value`, múltiples `-f` y opciones `-W`.
- En sistemas con `setmode` (MS-DOS/Windows): `MAWKBINMODE` y la variable integrada `BINMODE` (bit 0: entrada binaria / `RS="\r\n"`; bit 1: salida binaria / `ORS="\r\n"`; bit 2: suprimir asignación de `CR/LF` para compatibilidad con finales de línea Unix).

A diferencia de POSIX AWK (orientado línea a línea), `mawk` permite usar expresiones regulares en `RS`, lo que simplifica y acelera programas como el conteo de palabras únicas o la eliminación de comentarios en C:

```awk
# Contar palabras únicas usando cada palabra como registro
BEGIN { RS = "[^A-Za-z]+" }
{ word[$0] = "" }
END {
  delete word[""]
  for (i in word) cnt++
  print cnt
}
```

```awk
# Reemplazar cada comentario en un archivo C por un espacio
BEGIN {
  RS = "/\\*([^*]|\\*+[^/*])*\\*+/"
  ORS = " "
  getline hold
}
{ print hold; hold = $0 }
END { printf "%s", hold }
```

Otras diferencias relevantes con POSIX:
- En `mawk`, `x ~ /a\+b/`, `x ~ "a\+b"` y `x ~ "a\\+b"` son equivalentes porque ignora el escape sobre caracteres no escapables en cadenas (para máxima portabilidad use doble escape).
- POSIX AWK no reconoce `"/dev/std{in,out,err}"` ni secuencias hexadecimales `\x` (en `mawk`, `\x` admite hasta 2 dígitos para caracteres de 8 bits).
- POSIX deja indefinido `FS = ""`.
- `fflush` (aprobado para POSIX en 2012) y `delete array` (aprobado en 2018) forman parte de `mawk`.

### Números aleatorios

POSIX no especifica cómo inicializar los números aleatorios al arranque (muchas implementaciones usan semilla inicial `1`). `mawk` puede invocar `srand` al inicio con el reloj, salvo que se deshabilite en compilación o con `-Wrandom`.

### Extensiones de compatibilidad con `gawk` y BWK

- `nextfile`: extensión de `gawk` y BWK `awk` (aprobada para POSIX en 2012).
- `mktime`, `strftime`, `systime`: extensiones de `gawk`.
- `"/dev/stdin"` (añadido tras `mawk` 1.3.4; `"-"` existía desde 1.3.3).
- Expresiones de intervalo `{m,n}` en ERE (añadidas en IEEE 1003.1-2001 / Unix 03 e implementadas en `mawk` a partir de la propuesta de James Parkinson de 2016).
- Opciones largas de `gawk` reconocidas para compatibilidad de *scripts*: `--help`, `--posix`, `-r`, `--re-interval`, `--traditional`, `--version`.

### Diferencias sutiles no cubiertas por POSIX ni el libro de AWK

- `substr(s, i, n)` devuelve los caracteres en la intersección de `[1, length(s)]` y `[i, i+n)` (p. ej., `substr("ABC", 1, 0) == ""` y `substr("ABC", -4, 6) == "A"`).
- Toda cadena (incluida `""`) coincide con `//` y `""` al inicio (`s ~ //` y `match(s, //)` devuelven `1`, con `RLENGTH = 0`).
- `index(s, "")` devuelve siempre `1` por coherencia con `match()`.
- Si `getline var` encuentra *EOF*, deja `var` intacta. Al entrar en `END`, `$0`, los campos y `NF` conservan el valor del último registro.

---

## ERRORES (*BUGS*)

`mawk` implementa `printf()` y `sprintf()` usando las funciones de la biblioteca C del sistema, por lo que hereda sus posibles limitaciones (por ejemplo, el calificador `h` puede no estar disponible).

---

## EJEMPLOS

### 1. Emular `cat`

```awk
{ print }
```

### 2. Emular `wc`

```awk
{
  chars += length($0) + 1  # suma 1 por el \n
  words += NF
}
END { print NR, words, chars }
```

### 3. Contar el número de palabras únicas

```awk
BEGIN { FS = "[^A-Za-z]+" }
{ for (i = 1; i <= NF; i++) word[$i] = "" }
END {
  delete word[""]
  for (i in word) cnt++
  print cnt
}
```

### 4. Sumar el segundo campo según el valor del primero

```awk
$1 ~ /credit|gain/ { sum += $2 }
$1 ~ /debit|loss/  { sum -= $2 }
END { print sum }
```

### 5. Ordenar un archivo comparando como cadena (*insertion sort*)

```awk
{ line[NR] = $0 "" }  # fuerza tipo cadena por si alguna línea parece numérica

END {
  isort(line, NR)
  for (i = 1; i <= NR; i++) print line[i]
}

# Insertion sort de A[1..n]
function isort(A, n,    i, j, hold)
{
  for (i = 2; i <= n; i++) {
    hold = A[j = i]
    while (A[j-1] > hold) {
      j--
      A[j+1] = A[j]
    }
    A[j] = hold
  }
  # Se creará el centinela A[0] = "" si es necesario
}
```

---

## AUTORES

Mike Brennan (`brennan@whidbey.com`) y Thomas E. Dickey (`dickey@invisible-island.net`).

## VÉASE TAMBIÉN

`grep(1)`, `mawk-arrays(7)`, `mawk-code(7)`, *The AWK Programming Language* (Aho, Kernighan y Weinberger, 1988) y *The GAWK Manual* (Free Software Foundation, 1991).
