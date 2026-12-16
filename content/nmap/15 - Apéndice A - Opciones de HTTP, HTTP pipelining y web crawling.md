# Apéndice A: Opciones de configuración de HTTP, HTTP pipelining y web crawling

[← Capítulo 14](14%20-%20Cap%C3%ADtulo%2014%20-%20Explotaci%C3%B3n%20de%20vulnerabilidades%20con%20NSE.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Apéndice B →](16%20-%20Ap%C3%A9ndice%20B%20-%20Opciones%20de%20auditor%C3%ADa%20de%20contrase%C3%B1as%20por%20fuerza%20bruta.md)

Este apéndice cubre las opciones de configuración de las bibliotecas NSE encargadas del protocolo HTTP, el *HTTP pipelining* y el *web crawling*.

### HTTP user agent

Existen algunos productos de filtrado de paquetes que bloquean las solicitudes que utilizan el *HTTP user agent* predeterminado de Nmap. Puedes usar un *HTTP user agent* distinto estableciendo el argumento `http.useragent`:

```bash
$ nmap -p80 --script http-methods --script-args http.useragent="Mozilla 42"
<target>
```

### HTTP pipelining

Algunos servidores web permiten encapsular más de una solicitud HTTP en un único paquete. Esto puede acelerar la ejecución de un *script* HTTP de NSE, y se recomienda utilizarlo si el servidor web lo admite. Por defecto, la biblioteca `http` intenta enviar 40 solicitudes en *pipeline* y ajusta automáticamente el número de solicitudes según las condiciones del tráfico, en función del encabezado `Keep-Alive`:

```bash
$ nmap -p80 --script http-methods --script-args http.pipeline=25 <target>
```

Además, puedes usar el argumento `http.max-pipeline` para establecer el número máximo de solicitudes HTTP que se añadirán al *pipeline*. Si el parámetro de *script* `http.pipeline` está definido, este argumento se ignorará:

```bash
$nmap -p80 --script http-methods --script-args http.max-pipeline=10
<target>
```

### Configuración de la biblioteca NSE httpspider

Los *scripts* `http-unsafe-output-escaping` y `http-phpself-xss` dependen de la biblioteca `httpspider`. Esta biblioteca puede configurarse para ampliar su cobertura y ajustar su comportamiento general.

Por ejemplo, de forma predeterminada la biblioteca solo rastreará 20 páginas, pero podemos configurar el argumento `httpspider.maxpagecount` según corresponda para sitios más grandes:

```bash
$nmap -p80 --script http-phpself-xss --script-args httpspider.maxpagecount=200 <target>
```

Otro argumento interesante es `httpspider.withinhost`, que limita el *web crawler* a un *host* determinado. Viene activado por defecto, pero puedes usar el siguiente comando para deshabilitar este comportamiento:

```bash
$nmap -p80 --script http-phpself-xss --script-args httpspider.withinhost=false <target>
```

También podemos definir la profundidad máxima de directorios que queremos cubrir. Por defecto, este valor es solo `3`, así que si observas que el servidor web tiene archivos con muchos niveles de anidamiento, especialmente cuando se implementan *pretty URLs* (URL amigables) como `/blog/5/news/comment/`, te recomiendo actualizar este argumento de la biblioteca mediante el siguiente comando:

```bash
$nmap -p80 --script http-phpself-xss --script-args http spider.maxdepth=10
<target>
```

La documentación oficial de la biblioteca puede consultarse en <https://nmap.org/nsedoc/lib/httpspider.html>.

---

[← Capítulo 14](14%20-%20Cap%C3%ADtulo%2014%20-%20Explotaci%C3%B3n%20de%20vulnerabilidades%20con%20NSE.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Apéndice B →](16%20-%20Ap%C3%A9ndice%20B%20-%20Opciones%20de%20auditor%C3%ADa%20de%20contrase%C3%B1as%20por%20fuerza%20bruta.md)
