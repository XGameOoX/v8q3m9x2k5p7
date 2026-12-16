# Apéndice C: Depuración de NSE

[← Apéndice B](16%20-%20Ap%C3%A9ndice%20B%20-%20Opciones%20de%20auditor%C3%ADa%20de%20contrase%C3%B1as%20por%20fuerza%20bruta.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Apéndice D →](18%20-%20Ap%C3%A9ndice%20D%20-%20Opciones%20adicionales%20de%20salida.md)

Este apéndice cubre la depuración y el manejo de errores en el Nmap Scripting Engine (NSE).

## Depuración de scripts NSE

Si ocurre algo inesperado, activa el modo de depuración para obtener información adicional. Nmap utiliza el *flag* `-d` para fines de depuración y permite indicar cualquier número entero entre `0` y `9`:

```bash
$ nmap -p80 --script http-google-email -d4 <target>
```

## Manejo de excepciones

La biblioteca `nmap` proporciona un mecanismo de manejo de excepciones para los *scripts* NSE, diseñado para facilitar las tareas de E/S (*I/O*) de red.

El mecanismo de manejo de excepciones de la biblioteca `nmap` funciona tal como se espera. Envolvemos el código que queremos supervisar ante excepciones dentro de una llamada a `nmap.try()`. El primer valor devuelto por la función indica el estado de finalización. Si devuelve `false` o `nil`, el segundo valor devuelto debe ser una cadena de error. El resto de los valores de retorno en una ejecución exitosa pueden definirse y utilizarse según tus necesidades. La función `catch` definida mediante `nmap.new_try()` se ejecutará cuando se lance una excepción.

El siguiente ejemplo es un fragmento de código del *script* `mysql-vuln-cve2012-2122.nse` (<https://nmap.org/nsedoc/scripts/mysql-vuln-cve2012-2122.html>). En este *script*, una función `catch` realiza una recolección de basura básica si queda un *socket* abierto:

```lua
local catch = function()   socket:close() end local try = nmap.new_try(catch)
…
try( socket:connect(host, port) )
response = try( mysql.receiveGreeting(socket) )
```

La documentación oficial de la biblioteca NSE `nmap` puede consultarse en <https://nmap.org/nsedoc/lib/nmap.html>.

---

[← Apéndice B](16%20-%20Ap%C3%A9ndice%20B%20-%20Opciones%20de%20auditor%C3%ADa%20de%20contrase%C3%B1as%20por%20fuerza%20bruta.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Apéndice D →](18%20-%20Ap%C3%A9ndice%20D%20-%20Opciones%20adicionales%20de%20salida.md)
