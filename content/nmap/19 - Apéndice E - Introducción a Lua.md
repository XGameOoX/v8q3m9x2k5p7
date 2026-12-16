# Apéndice E: Introducción a Lua

[← Apéndice D](18%20-%20Ap%C3%A9ndice%20D%20-%20Opciones%20adicionales%20de%20salida.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Apéndice F →](20%20-%20Ap%C3%A9ndice%20F%20-%20Referencias%20y%20lecturas%20adicionales.md)

Este apéndice sirve como referencia para los conceptos básicos de programación en Lua. Esta sección procede de otra de mis publicaciones, *Mastering the Nmap Scripting Engine*. Si te interesa profundizar en el desarrollo con NSE, te recomiendo leer también ese libro.

## Estructuras de control de flujo

En Lua se implementan algunas estructuras de control clásicas, como las sentencias condicionales `if`-`then`, distintos tipos de bucles y las instrucciones de salto como `break`. Repasemos brevemente estas estructuras.

### Sentencias condicionales: `if`, `then`, `elseif`

La sentencia condicional `if`-`then` evalúa una expresión y ejecuta un bloque de código si el resultado es verdadero:

```lua
if status.body then
--Hacer algo end
```

Lua también soporta una sentencia condicional `elseif` mediante la palabra clave `elseif`:

```lua
if status.body then
--Hacer algo elseif
--Hacer otra cosa end
```

> [!important] Nota importante
> Las sentencias `if`-`then` deben finalizar con la palabra clave de cierre `end`.

### Bucles: `while`

El bucle `while` funciona de forma similar a otros lenguajes de programación:

```lua
local x = 1 while(x<1337)
print x
x = x + 1 end
```

> [!important] Nota importante
> Los bucles `while` deben finalizar con la palabra clave de cierre `end`.

### Bucles: `repeat`

El bucle `repeat` ejecuta el cuerpo hasta que la condición establecida se vuelve verdadera:

```text
done = false repeat
--Hacer algo until done
```

### Bucles: `for`

Existen dos formatos de bucle: uno para iterar sobre índices numéricos y otro para trabajar con iteradores. Observa el siguiente código:

```text
for x = 1,1337 do print(x)
end
```

El paso de incremento (que puede ser negativo) se puede establecer pasando un tercer argumento a la sentencia del bucle:

```text
for x = 1337,1,-1 do print(x)
end
```

La salida será la siguiente:

```text
1337
1336
1335
…
1
```

> [!important] Nota importante
> Los bucles `for` deben finalizar con la palabra clave de cierre `end`.

La función iteradora `pairs()` permite recorrer las claves y los valores de una *table* dada:

```text
t = {}
t["nmap"] = "FTW"
t[1337] = "b33r"
for index, value in pairs(t) do
  print(index, value)
end
```

El fragmento anterior producirá la siguiente salida:

```text
nmap, ftw
1337, b33r
```

No está garantizado que los elementos devueltos por el iterador `pairs()` aparezcan en orden numérico. Utiliza la función `ipairs()` si necesitas devolver los valores ordenados por una clave numérica:

```text
a = {}
a[2] = "FTW"
a[1] = "NMAP"
for i, val in ipairs(a) do
  print(i,val)
end
```

La salida será la siguiente:

```text
1, NMAP
2, FTW
```

## Tipos de datos

Lua cuenta con los siguientes tipos de datos básicos:

- **Number**: Almacena números enteros y de coma flotante de doble precisión.
- **String**: Almacena una secuencia de bytes.
- **Boolean**: Tiene dos valores: `false` y `true`.
- **Table**: Almacena arreglos asociativos que pueden utilizarse para representar múltiples estructuras de datos.
- **Function**: Objeto de una función.
- **Nil**: Indica la ausencia de valor en un tipo de dato o variable.
- **Userdata**: Expone los valores de objetos de C (u otros objetos externos a Lua).
- **Thread**: Hilo independiente de ejecución.

## Manejo de cadenas

La librería `string` de Lua ofrece numerosas operaciones muy prácticas sobre cadenas. Como es lógico, las cadenas se utilizan con mucha frecuencia al escribir scripts NSE porque representan secuencias de bytes. Repasemos las funciones más habituales para el manejo de cadenas.

### Clases de caracteres

Las clases de caracteres son operadores especiales utilizados en patrones. Las necesitamos para buscar coincidencias o extraer subcadenas, así que tenlas presentes cuando repasemos los patrones y las operaciones con cadenas. Las clases de caracteres son las siguientes:

![Figura 19.1 – Clases de caracteres](assets/table-19-01.jpg)

### Caracteres mágicos

Los siguientes caracteres cumplen funciones especiales dentro de los patrones:

![Figura 19.2 – Caracteres mágicos](assets/table-19-02.jpg)

### Patrones

Los patrones se utilizan para buscar coincidencias en cadenas y son muy potentes. Piensa en ellos como expresiones regulares simplificadas en Lua. Las clases de caracteres y las capturas se combinan con los patrones para permitir a los programadores realizar búsquedas avanzadas, sustituciones y extracciones de cadenas.

Por ejemplo, la clase de caracteres que representa un byte nulo (`0x90`) es `%z`. Para eliminar todos los bytes nulos de un búfer, podríamos hacer algo como lo siguiente:

```text
buffer = io.read()
buffer = string.gsub(buffer, "%z", "") --Esto eliminará todos los bytes nulos del búfer
```

Supongamos que queremos buscar coincidencias en una cadena que contiene un número de versión con el siguiente formato:

```text
Version 1.21
```

Un patrón de coincidencia podría ser el siguiente:

```text
Version%s%d%p%d%d
```

Y el patrón anterior coincidirá con cadenas como las siguientes:

```text
Version 1.21
Version 8,32
Version 4!20
```

Podemos crear conjuntos de caracteres utilizando corchetes. Un conjunto coincidirá con cualquiera de los caracteres incluidos entre los corchetes:

```text
> print(string.match("Nmap", "[mn]ap"))
map
> print(string.match("Hakin9 sucks!", "Hackin[g9]"))
Hakin9
> print(string.match("Error code:52c", "%d%d[0-9,abc]")) 52c
```

> [!important] Nota importante
> Internamente, en Lua los patrones no son más que cadenas, por lo que se les aplican las mismas reglas.

### Capturas

Las capturas se delimitan mediante paréntesis y se utilizan para extraer información de un patrón coincidente. El siguiente ejemplo es un fragmento del script `http-majordomo2- dir-traversal`. Utiliza una captura para almacenar el contenido de un archivo remoto obtenido mediante una vulnerabilidad de seguridad si se encuentra una coincidencia:

```lua
local _, _, rfile_content = string.find(response.body, '<pre>(.*)<!%-%- Majordomo help_foot format file %-%->')
```

### Operadores de repetición

Los siguientes operadores de repetición afectan al carácter o conjunto de caracteres anterior de diferentes formas según el operador. Esta funcionalidad nos permite buscar coincidencias en cadenas de longitud desconocida:

![Figura 19.3 – Operadores de repetición](assets/table-19-03.jpg)

Observa los siguientes ejemplos:

```text
> print(string.match("52c111d111", "[0-9,abc]+")) 52c111
> print(string.match("XX", "[0-9,abc]?XX")) XX
> print(string.match("1XX", "[0-9,abc]?XX")) 1XX
> print(string.match("dXX", "[0-9,abc]?XX")) XX
```

### Concatenación

Para concatenar cadenas, utiliza el operador `..`:

```lua
local c = "Hey "
local b = c.."nmaper!"
print(b)
```

La salida será la siguiente:

```text
Hey nmaper!
```

> [!important] Nota importante
> Lua realiza de forma automática la conversión de cadena a número (y viceversa).

### Búsqueda de subcadenas

Habrá muchas ocasiones en las que necesites saber si una determinada cadena es una subcadena de otro objeto de cadena; por ejemplo, para comprobar la respuesta de una petición de red. Podemos hacer esto en Lua de distintas maneras con ayuda de las siguientes funciones:

```text
string.find(s, pattern [, init [, plain]])
string.match(s, pat)
string.gmatch(s, pat)
```

La función `string.find` devuelve la posición inicial y final de la coincidencia de la cadena, o `nil` si no se encuentra. Debe utilizarse cuando necesitamos buscar una cadena y requerimos los desplazamientos (*offsets*) de posición:

```text
> print(string.find("hello", "ello")) 2    5
```

Por otro lado, si no necesitas los índices de posición, puedes utilizar la función `string.match` de la siguiente manera:

```lua
If string.match(resp.body, "root:") then
--Hacer algo aquí
end
```

`string.find` y `string.match` solo operan sobre la primera aparición de la cadena. Si existen múltiples apariciones, debes usar `string.gmatch` (la `g` corresponde a *global*) para obtener un iterador de los elementos encontrados:

```text
> for i in string.gmatch("a1b2c3d4e5f6","%d") do
print(i)
end
```

La salida será la siguiente:

```text
1
2
3
4
5
6
```

### Repetición de cadenas

Para concatenar *n* veces la cadena *s* en Lua, disponemos de la función `string.rep`:

```text
string.rep(string, number)
```

Aquí tienes un ejemplo:

```text
> print(string.rep("a", 13))
aaaaaaaaaaaaa
```

### Longitud de cadenas

Para determinar la longitud de una cadena, utiliza la función `string.len`:

```text
string.len(string)
```

### Formateo de cadenas

Podemos crear cadenas con un formato determinado y variables. Esto ahorra tiempo y produce mejor código (más fácil de leer) que encadenar múltiples operadores de concatenación:

```text
string.format(string, arg1, arg2, …)
```

Observa el siguiente ejemplo:

```lua
--Aquí ambas cadenas son iguales, pero la segunda es mucho más fácil de leer
local string1 = "hey "..var1..":"
local string2 = string.format("hey %:", var1)
```

### División y unión de cadenas

Aunque no existe una función integrada para dividir y unir cadenas, la librería `stdnse` de NSE se encarga de ello:

```text
stdnse.strjoin(delimeter, list) stdnse.strsplit(pattern, text)
```

Observa el siguiente ejemplo:

```lua
local stdnse = require "stdnse"
…
Local csv_str = "a@test.com,b@foo.com,c@nmap.org"
local csv_to_emails = stdnse.strsplit(" ,", emails)
for email in pairs(csv_to_emails) do
  print(email)
end
```

La salida será la siguiente:

```text
a@test.com
b@foo.com
c@nmap.org
```

## Estructuras de datos comunes

En Lua utilizarás el tipo de dato `table` para implementar todas tus estructuras de datos. Este tipo de dato ofrece excelentes capacidades, como poder almacenar funciones y asignarse dinámicamente, entre muchas otras. Con suerte, tras repasar algunas estructuras de datos comunes, te encantará su flexibilidad.

### *Tables*

Las *tables* resultan muy prácticas y nos permiten implementar estructuras de datos como diccionarios, conjuntos, listas y arreglos de manera muy eficiente. Una *table* puede inicializarse vacía o con algunos valores:

```text
T1={} --tabla vacía
T2={"a","b","c"}
```

Se pueden utilizar **índices** enteros o **claves *hash*** para asignar o desreferenciar los valores de una *table*. Algo importante que conviene tener en cuenta es que podemos combinar ambos tipos en una misma *table*:

```text
t={}
t[1] = "hey "
t["nmap"] = "hi " --Esto es válido
```

Para obtener el número de elementos almacenados en una *table*, puedes anteponer el operador `#`:

```lua
if #users>1 then
print(string.format("There are %d user(s) online.", #users))
--Hacer otra cosa
end
```

> [!important] Nota importante
> Ten en cuenta que el operador `#` solo cuenta las entradas con índices enteros y no es determinista. Si trabajas con índices enteros no lineales, debes iterar sobre la *table* para obtener el número de elementos:
>
> `function tlength(t)`
>
> `local count =0`
>
> `for _ in pairs(t) do`
>
> `count = count + 1`
>
> `end`
>
> `return count`
>
> `end`

### Arreglos (*arrays*)

Los arreglos (*arrays*) pueden implementarse simplemente utilizando *tables* con índices enteros. No es necesario declarar el tamaño de la *table* al principio, y puedes ampliarlo según sea necesario:

```text
a={}
for i=1,10 do
  a[i] = 0
end
```

Otro ejemplo es el siguiente:

```text
a = {4,5,6}
print(a[1]) --imprimirá 4
print(a[3]) --imprimirá 6
a[5] = 9 --Esta asignación es válida.
print(a[5]) --Esto imprimirá 9
```

### Listas enlazadas

Dado que las *tables* pueden almacenar referencias a otras *tables*, podemos implementar listas enlazadas de manera bastante directa asignando un campo como la referencia al siguiente enlace:

```lua
linked_list = nil
contactA = { name="Paulino Calderon", num=123456789 } contactB = { name="John Doe", num=1111111 }
contactC = { name="Mr T", num=123 }
linked_list = {data = contactA, ptr = linked_list } linked_list = {data = contactB, ptr = linked_list } linked_list = {data = contactC, ptr = linked_list } local head = linked_list
while head do
  print(string.format("%s:%s", head.data["name"], head.data[" num"])
head = head.ptr
end
```

La salida será la siguiente:

```text
Mr T:123
John Doe:1111111
Paulino Calderon:123456789
```

### Conjuntos (*sets*)

Los conjuntos (*sets*) se utilizan habitualmente como tablas de búsqueda (*lookup tables*), y como en Lua podemos usar claves *hash* como índices, las búsquedas se ejecutan en tiempo constante y de forma muy eficiente:

```lua
set={}
items = { "2013-02-01", "2013-02-02", "2013-02-03" }
for _, key in pairs(items) do
  set[key]=true
end
--Para buscar una clave, simplemente accedemos al campo.
if set["2013-02-01"] then
  print("Record found.")
end
```

### Colas (*queues*)

Una cola FIFO también puede implementarse con muy pocas líneas de código fuente:

```lua
--Inicializa una nueva cola
--@return Tabla de índices
function queue_new ()
  return {head = 0, tail = -1}
end
--Añade un elemento a la cola
--Las inserciones son FIFO
--@param queue Cola
--@param value Valor del nuevo elemento
function queue_add (queue, value)
  local last = queue.tail + 1
  queue.tail = last queue[last] = value
end
--Elimina un elemento de la cola
--Las eliminaciones son FIFO
--@param queue Cola
--@return True si la operación tuvo éxito
--@return Cadena de error
function queue_remove (queue)
  local first = queue.head
  if first > queue.tail then
    return false, "Queue is empty"
  end
  local value = queue[first]
  queue[first] = nil
  queue.head = first + 1
  return true, value
end
--Devuelve true si la cola está vacía
--@param queue Cola
--@return True si la cola dada está vacía
function queue_is_empty(queue)
if queue.head > queue.tail then
  return true
end
  return false
end
```

### Estructuras de datos personalizadas

Las *tables* también pueden utilizarse para representar muchas otras estructuras de datos personalizadas. Algunos scripts NSE emplean *tables* almacenadas en archivos como bases de datos. Además, las *tables* pueden referenciar a otras *tables* o incluso almacenar funciones, lo cual resulta muy práctico al modelar datos.

## Operaciones de E/S

La **manipulación de archivos** en Lua se realiza mediante descriptores de archivo implícitos o explícitos. Nos centraremos en el uso de descriptores de archivo explícitos para realizar la mayoría de las operaciones.

> [!important] Nota importante
> Si trabajamos con descriptores de archivo implícitos, Lua utilizará `stdin` y `stdout`, respectivamente, de forma predeterminada. Como alternativa, podemos establecer los descriptores de salida y entrada con `io.output` e `io.input`.

### Modos

Están disponibles los siguientes modos de archivo:

![Figura 19.4 – Modos de archivo en Lua](assets/table-19-04.jpg)

### Abrir un archivo

La función `io.open` devuelve un descriptor de archivo si tiene éxito:

```text
file = io.open (filename [, mode])
```

Cuando falla, devuelve `nil` junto con el mensaje de error correspondiente (como la mayoría de las funciones en Lua).

### Leer un archivo

Para leer un archivo utilizando un descriptor de archivo explícito, utiliza la función `io.read`:

```text
file = io.open(filename) val = file:io.read("%d")
```

Existe una función llamada `io.lines` que recibe un nombre de archivo como argumento y devuelve un iterador para recorrer cada línea del archivo. Esta función puede ayudarnos a procesar archivos en bloques divididos por saltos de línea:

```lua
for line in io.lines(filename) do
  if string.match(line, "<password>(.*)</password>") then
    … --Hacer algo aquí
  end
end
```

### Escribir un archivo

La función `io.write` recibe *n* argumentos de tipo cadena y los escribe en el descriptor de archivo correspondiente:

```text
io.write(args,…)
```

Observa el siguiente ejemplo:

```lua
local filename
str1 = "hello "
str2 = "nmaper"
file = io.open (filename [, mode])
file:write(str1, str2)
```

### Cerrar un archivo

Cuando hayas terminado, debes cerrar el archivo para liberar el descriptor de archivo con la función `io.close`:

```text
io.close ([file])
```

## *Coroutines*

Las *coroutines* permiten la multitarea colaborativa y constituyen un aspecto muy interesante de Lua. Ten en cuenta que las *coroutines* no son hilos (*threads*). Usar *coroutines* te ayudará a ahorrar tiempo cuando necesites varios trabajadores (*workers*) compartiendo el mismo contexto, además de producir un código más fácil de leer y, por tanto, de mantener.

### Crear una *coroutine*

Para crear una *coroutine*, utiliza la función `coroutine.create`. Esta función únicamente crea la *coroutine*, pero no la ejecuta todavía:

```lua
local nt = coroutine.create(function() print("w00t!")
end)
```

### Ejecutar una *coroutine*

Para ejecutar una *coroutine*, utiliza la función `coroutine.resume`:

```text
coroutine.resume(<coroutine>)
```

También puedes pasar parámetros a la función de la *coroutine* como argumentos adicionales de la función `coroutine.resume`:

```lua
local nt = coroutine.create(function(x, y, z) print(x,y,z)
end)
coroutine.resume(nt, 1, 2, 3)
```

La salida será la siguiente:

```text
1,2,3
```

> [!important] Nota importante
> Existe una función llamada `coroutine.wrap` que puede reemplazar la necesidad de ejecutar `coroutine.create` y `coroutine.resume`. La única diferencia es que la *coroutine* debe asignarse a una función:
>
> `local ntwrapped = coroutine.wrap(function() print("w00t!")`
>
> `end)`
>
> `ntwrapped() --Imprimirá w00t!`

### Determinar la *coroutine* actual

Para obtener la *coroutine* que se está ejecutando actualmente, utiliza la función `coroutine.running`:

```lua
nt = coroutine.create(function() print("New CO!") print(coroutine.running())
end)
print(coroutine.running()) coroutine.resume(nt)
```

La salida será la siguiente:

```text
thread: 0x931a008     true New CO!
thread: 0x931da78     false
```

### Obtener el estado de una *coroutine*

Para obtener el estado actual de una *coroutine*, podemos utilizar la función `coroutine.status`. Esta función puede devolver uno de los siguientes valores:

![Figura 19.5 – Valores de estado de una coroutine](assets/table-19-05.jpg)

Aquí tienes un ejemplo:

```lua
local nt=coroutine.create(function()
print(string.format("I'm aliveee! The status of the coroutine is:%s", coroutine.status(coroutine.running())))
end) coroutine.resume(nt)
print("Now I'm "..coroutine.status(nt))
```

La salida será la siguiente:

```text
I'm aliveee! The status of the coroutine is:running
Now I'm dead
```

### Suspender una *coroutine* (*yielding*)

Para poner una *coroutine* en modo suspendido con la función `coroutine.yield`, haz lo siguiente:

```lua
local nt=coroutine.wrap(function(msg)
print(msg)
coroutine.yield()
print("Resumed!")
coroutine.yield()
print("Resumed again")
coroutine.yield()
print("Resumed once more")
end)
nt("Hello nmaper!")
nt()
nt()
nt()
```

La salida será la siguiente:

```text
Hello nmaper!
Resumed!
Resumed again
Resumed once more
```

## *Metatables*

Los *metamethods* nos permiten modificar el comportamiento de una *table* escribiendo funciones personalizadas para distintos operadores, como la comparación de objetos y las operaciones aritméticas. Por ejemplo, supongamos que queremos sobrecargar la funcionalidad `add` de nuestro objeto `table` con una nueva función que sume determinados campos. Normalmente, la operación de suma no es válida sobre *tables*, pero podemos sobrescribir el *metamethod* `add` para realizar lo que necesitemos.

### *Metamethods* aritméticos

Los siguientes son los *metamethods* aritméticos disponibles:

![Figura 19.6 – Metamethods aritméticos](assets/table-19-06.jpg)

### *Metamethods* relacionales

Los siguientes son los *metamethods* relacionales disponibles:

![Figura 19.7 – Metamethods relacionales](assets/table-19-07.jpg)

La función `setmetatable` se utiliza para establecer la *metatable* de una *table*:

```lua
local vuln1 = {criticity_level = 10, name="Vuln #1"}
local vuln2= {criticity_level = 4, name="Vuln #2"}
local mt = {
   add = function (l1, l2) --Sobrescribe la función "add"
return { criticity_level = l1.criticity_level + l2.criticity_level }
end
}
setmetatable(vuln1, mt)
setmetatable(vuln2, mt) local total = vuln1 + vuln2
print(total.criticity_level) --Imprime 14 cuando normalmente fallaría antes de llegar a esta sentencia.
```

## Aspectos a recordar al trabajar con Lua

Los siguientes son conceptos que debes tener en cuenta al trabajar con Lua.

### Comentarios

Un comentario puede ser cualquier texto situado entre un doble guion y el final de la línea:

```text
--Esto es un comentario
```

También se soportan bloques de comentarios, delimitados por los caracteres `--[[` y `]]`:

```text
--[[
Este es un bloque de comentario multilínea.
]]
```

### Asignaciones ficticias (*dummy assignments*)

Hay ocasiones en las que no necesitas toda la información devuelta por una función, y en Lua puedes usar asignaciones ficticias (*dummy assignments*) para descartar un valor de retorno. El operador es `_` (guion bajo):

```lua
local _, _, item = string.find(<string>, <pattern with capture>)
```

### Índices

Los índices comienzan en uno, no en cero:

```text
z={"a","b","c"}
z[1]="b" --Esta asignación cambiará el contenido de la tabla a
{"b","b","c"}
```

Sin embargo, puedes inicializar un arreglo a partir de cualquier valor:

```bash
nmap = {}
for x=-1337, 0 do nmap[x] = 1
end
```

> [!important] Nota importante
> Ten en cuenta que todas las librerías de Lua se ajustan a esta convención.

### Semántica

Debido a su flexibilidad, es posible encontrar distintas formas sintácticas. En el siguiente ejemplo, ambas llamadas a la función `gmatch` son perfectamente válidas y producen el mismo resultado:

```text
Local str = "nmap" string.gmatch(str, "%z"); str:gmatch("%z")
```

> [!tip] Consejo
> Solo las funciones con un máximo de un parámetro pueden invocarse mediante la notación `obj:func`.

### Coerción

Lua proporciona conversión automática entre cadenas y números:

```text
surprise = "Pi = "..math.pi
--La cadena ahora contiene "Pi = 3.1415926535898" sin necesidad de conversión explícita.
```

### Lenguaje seguro

Lua se considera un lenguaje seguro porque siempre puedes rastrear y detectar los errores del propio programa y, en principio, no puedes provocar corrupción de memoria hagas lo que hagas. Sin embargo, igualmente debes tener cuidado cuando incorporas tus propios módulos en C.

### Booleanos

Todos los valores excepto `false` y `nil` se evalúan como verdaderos (`true`):

```lua
str = "AAA" num = -1
zero = 0
--la siguiente sentencia se evaluará como "true"
if str and num and zero then… -- Esto se ejecutará porque incluso 0 se evalúa como true
end
```

---

[← Apéndice D](18%20-%20Ap%C3%A9ndice%20D%20-%20Opciones%20adicionales%20de%20salida.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Apéndice F →](20%20-%20Ap%C3%A9ndice%20F%20-%20Referencias%20y%20lecturas%20adicionales.md)
