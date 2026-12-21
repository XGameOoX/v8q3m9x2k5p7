---
title: "Manual de sed (SED(1))"
language: es
tags:
  - linux
  - cli
  - sed
  - regex
  - manual
---

# SED(1) — Manual de usuario

> **Fuente:** `man sed` (GNU sed 4.9 · Abril 2026) — Traducido íntegramente al español técnico.

## NOMBRE

`sed` — editor de flujo (*stream editor*) para filtrar y transformar texto.

## SINOPSIS

```bash
sed [-V] [--version] [--help] [-n] [--quiet] [--silent]
    [-l N] [--line-length=N] [-u] [--unbuffered]
    [-E] [-r] [--regexp-extended]
    [-e script] [--expression=script]
    [-f script-file] [--file=script-file]
    [script-if-no-other-script]
    [file...]
```

## DESCRIPCIÓN

`sed` es un editor de flujo (*stream editor*). Un editor de flujo se utiliza para realizar transformaciones básicas de texto sobre un flujo de entrada (un archivo o la entrada procedente de un *pipeline*). Aunque en algunos aspectos es similar a un editor que permite ediciones mediante *scripts* (como `ed`), `sed` funciona realizando una única pasada sobre la entrada, por lo que resulta mucho más eficiente. Sin embargo, es su capacidad para filtrar texto dentro de un *pipeline* lo que lo distingue especialmente de otros tipos de editores.

### Opciones

- `-n`, `--quiet`, `--silent`  
  Suprime la impresión automática del *pattern space* (espacio de patrones).

- `--debug`  
  Anota la ejecución del programa para depuración.

- `-e script`, `--expression=script`  
  Añade `script` a los comandos que se van a ejecutar.

- `-f script-file`, `--file=script-file`  
  Añade el contenido de `script-file` a los comandos que se van a ejecutar.

- `--follow-symlinks`  
  Sigue enlaces simbólicos (*symlinks*) al procesar archivos *in-place* (en el mismo archivo).

- `-i[SUFFIX]`, `--in-place[=SUFFIX]`  
  Edita los archivos *in-place* (crea una copia de respaldo si se proporciona `SUFFIX`).

- `-l N`, `--line-length=N`  
  Especifica la longitud deseada de ajuste de línea (*line-wrap*) para el comando `l`.

- `--posix`  
  Deshabilita todas las extensiones de GNU.

- `-E`, `-r`, `--regexp-extended`  
  Utiliza expresiones regulares extendidas (*ERE*) en el *script* (por portabilidad, use la opción POSIX `-E`).

- `-s`, `--separate`  
  Considera los archivos de entrada de forma separada en lugar de como un único flujo largo y continuo.

- `--sandbox`  
  Opera en modo *sandbox* (deshabilita los comandos `e`, `r` y `w`).

- `-u`, `--unbuffered`  
  Carga cantidades mínimas de datos de los archivos de entrada y vacía (*flush*) los *buffers* de salida con mayor frecuencia.

- `-z`, `--null-data`  
  Separa las líneas mediante caracteres `NUL`.

- `--help`  
  Muestra la ayuda y finaliza.

- `--version`  
  Muestra la información de versión y finaliza.

Si no se proporciona ninguna opción `-e`, `--expression`, `-f` ni `--file`, el primer argumento que no sea una opción se toma como el *script* de `sed` a interpretar. Todos los argumentos restantes son nombres de archivos de entrada; si no se especifica ninguno, se lee la entrada estándar (`stdin`).

- Página principal de GNU `sed`: `https://www.gnu.org/software/sed/`
- Ayuda general de software GNU: `https://www.gnu.org/gethelp/`
- Informes de errores: `bug-sed@gnu.org`

Empaquetado por Debian. Copyright © 2022 Free Software Foundation, Inc. Licencia GPLv3+: GNU GPL versión 3 o posterior (`https://gnu.org/licenses/gpl.html`). Esto es software libre: usted es libre de modificarlo y redistribuirlo. NO existe GARANTÍA, en la medida permitida por la ley.

---

## SINOPSIS DE COMANDOS

Esto es solo una breve sinopsis de los comandos de `sed` a modo de recordatorio para quienes ya conocen la herramienta; consulte documentación más extensa (como el manual Texinfo) para descripciones completas.

### Comandos sin dirección (*Zero-address commands*)

- `: label`  
  Define una etiqueta (*label*) para los comandos `b` y `t`.

- `#comment`  
  Comentario; se extiende hasta el siguiente salto de línea (o hasta el final de un fragmento de *script* `-e`).

- `}`  
  Llave de cierre de un bloque `{ }`.

### Comandos de cero o una dirección

- `=`  
  Imprime el número de línea actual.

- `a \` + `text`  
  Añade (`append`) `text` después de la línea actual; cada salto de línea incrustado en `text` debe ir precedido por una barra invertida (`\`).

- `i \` + `text`  
  Inserta (`insert`) `text` antes de la línea actual; cada salto de línea incrustado en `text` debe ir precedido por una barra invertida (`\`).

- `q [exit-code]`  
  Sale inmediatamente del *script* de `sed` sin procesar más entrada, salvo que si la impresión automática no está deshabilitada se imprimirá el *pattern space* actual. El argumento `exit-code` es una extensión de GNU.

- `Q [exit-code]`  
  Sale inmediatamente del *script* de `sed` sin procesar más entrada ni imprimir el *pattern space*. Es una extensión de GNU.

- `r filename`  
  Añade el texto leído desde `filename`.

- `R filename`  
  Añade una línea leída desde `filename`. Cada invocación del comando lee la siguiente línea del archivo. Es una extensión de GNU.

### Comandos que aceptan rangos de direcciones

- `{`  
  Inicia un bloque de comandos (finaliza con `}`).

- `b label`  
  Salta (*branch*) a `label`; si se omite `label`, salta al final del *script*.

- `c \` + `text`  
  Reemplaza las líneas seleccionadas con `text`; cada salto de línea incrustado debe ir precedido por una barra invertida (`\`).

- `d`  
  Elimina el *pattern space* e inicia el siguiente ciclo.

- `D`  
  Si el *pattern space* no contiene saltos de línea, inicia un nuevo ciclo normal como si se hubiera ejecutado `d`. De lo contrario, elimina el texto del *pattern space* hasta el primer salto de línea y reinicia el ciclo con el *pattern space* resultante sin leer una nueva línea de entrada.

- `h`, `H`  
  Copia (`h`) o añade (`H`) el *pattern space* al *hold space* (espacio de retención).

- `g`, `G`  
  Copia (`g`) o añade (`G`) el *hold space* al *pattern space*.

- `l`  
  Lista la línea actual de una forma «visualmente inequívoca».

- `l width`  
  Lista la línea actual de una forma «visualmente inequívoca», partiéndola cada `width` caracteres. Es una extensión de GNU.

- `n`, `N`  
  Lee (`n`) o añade (`N`) la siguiente línea de entrada en el *pattern space*.

- `p`  
  Imprime el *pattern space* actual.

- `P`  
  Imprime hasta el primer salto de línea incrustado del *pattern space* actual.

- `s/regexp/replacement/`  
  Intenta hacer coincidir `regexp` con el *pattern space*. Si tiene éxito, reemplaza la porción coincidente con `replacement`. `replacement` puede contener el carácter especial `&` para referirse a la porción del *pattern space* que coincidió, y las secuencias de escape `\1` hasta `\9` para referirse a las subexpresiones coincidentes correspondientes en `regexp`.

- `t label`  
  Si algún comando `s///` realizó una sustitución exitosa desde que se leyó la última línea de entrada y desde el último comando `t` o `T`, salta a `label`; si se omite `label`, salta al final del *script*.

- `T label`  
  Si ningún comando `s///` realizó una sustitución exitosa desde que se leyó la última línea de entrada y desde el último comando `t` o `T`, salta a `label`; si se omite `label`, salta al final del *script*. Es una extensión de GNU.

- `w filename`  
  Escribe el *pattern space* actual en `filename`.

- `W filename`  
  Escribe la primera línea del *pattern space* actual en `filename`. Es una extensión de GNU.

- `x`  
  Intercambia el contenido del *hold space* y el *pattern space*.

- `y/source/dest/`  
  Translitera los caracteres del *pattern space* que aparecen en `source` por el carácter correspondiente en `dest`.

---

## DIRECCIONES (*ADDRESSES*)

Los comandos de `sed` pueden especificarse sin direcciones (en cuyo caso el comando se ejecuta para todas las líneas de entrada), con una dirección (solo se ejecuta para las líneas que coincidan con esa dirección) o con dos direcciones (se ejecuta para todas las líneas que coincidan con el rango inclusivo desde la primera dirección hasta la segunda).

Tres puntos importantes sobre los rangos de direcciones:
1. La sintaxis es `addr1,addr2` (direcciones separadas por una coma).
2. La línea con la que coincidió `addr1` siempre se acepta, incluso si `addr2` selecciona una línea anterior.
3. Si `addr2` es una expresión regular, no se evalúa sobre la misma línea con la que coincidió `addr1`.

Después de la dirección (o rango de direcciones) y antes del comando, puede insertarse un `!`, que indica que el comando solo se ejecutará si la dirección (o rango) **no** coincide.

### Tipos de dirección soportados

- `number`  
  Coincide únicamente con el número de línea especificado (que se incrementa de forma acumulativa entre archivos, salvo que se especifique `-s` en la línea de comandos).

- `first~step`  
  Coincide con cada línea en intervalos de `step` empezando por la línea `first`. Por ejemplo, `sed -n 1~2p` imprime todas las líneas impares del flujo de entrada, y la dirección `2~5` coincide con cada quinta línea empezando por la segunda. `first` puede ser cero; en ese caso, `sed` actúa como si fuera igual a `step`. (Es una extensión de GNU).

- `$`  
  Coincide con la última línea.

- `/regexp/`  
  Coincide con las líneas que cumplan la expresión regular `regexp`. La evaluación se realiza sobre el *pattern space* actual, que puede haber sido modificado previamente por comandos como `s///`.

- `\cregexpc`  
  Coincide con las líneas que cumplan la expresión regular `regexp`, utilizando cualquier carácter `c` como delimitador.

### Formas especiales de 2 direcciones en GNU `sed`

- `0,addr2`  
  Comienza en estado de «primera dirección ya coincidente» hasta encontrar `addr2`. Es similar a `1,addr2`, salvo que si `addr2` coincide con la mismísima primera línea de entrada, `0,addr2` termina su rango inmediatamente, mientras que `1,addr2` seguiría al comienzo de su rango. Solo funciona cuando `addr2` es una expresión regular.

- `addr1,+N`  
  Coincide con `addr1` y las `N` líneas siguientes a `addr1`.

- `addr1,~N`  
  Coincide con `addr1` y las líneas siguientes hasta la próxima línea cuyo número de línea de entrada sea múltiplo de `N`.

---

## EXPRESIONES REGULARES

Las expresiones regulares básicas (*BRE*) de POSIX.2 deberían estar soportadas, aunque no lo están por completo debido a problemas de rendimiento. La secuencia `\n` en una expresión regular coincide con el carácter de salto de línea, y de manera similar para `\a`, `\t` y otras secuencias. La opción `-E` cambia al uso de expresiones regulares extendidas (*ERE*); ha sido soportada durante años por GNU `sed` y actualmente forma parte del estándar POSIX.

## ERRORES (*BUGS*)

Envíe informes de errores a `bug-sed@gnu.org`. Incluya además la salida de `sed --version` en el cuerpo del informe siempre que sea posible.

## AUTORES

Escrito por Jay Fenlason, Tom Lord, Ken Pizzini, Paolo Bonzini, Jim Meyering y Assaf Gordon.

Esta compilación de `sed` incluye soporte para SELinux (deshabilitado en este sistema).

## VÉASE TAMBIÉN

`awk(1)`, `ed(1)`, `grep(1)`, `tr(1)`, `perlre(1)`, `sed.info`, libros sobre `sed`, las *sed FAQ* (`http://sed.sf.net/grabbag/tutorials/sedfaq.txt`) y `http://sed.sf.net/grabbag/`.

La documentación completa de `sed` se mantiene como manual Texinfo. Si los programas `info` y `sed` están instalados correctamente, el comando:

```bash
info sed
```

proporciona acceso al manual completo.
