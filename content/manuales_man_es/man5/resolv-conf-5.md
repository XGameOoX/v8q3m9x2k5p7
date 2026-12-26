---
title: "resolv.conf(5)"
description: "Archivo de configuración del resolver"
pagina: "resolv.conf(5)"
seccion: 5
paquete: "manpages"
version: "6.7-2"
traducido: "2026-12-25"
estado: "al día"
language: es
type: reference
tags:
  - linux
  - manual
  - man
  - man5
  - resolv-conf
---

# RESOLV.CONF(5) — resolv.conf

[← passwd(5)](passwd-5.md) | [Sección 5](index.md) | [Índice General](../index.md) | [shadow(5) →](shadow-5.md)

## NOMBRE

`resolv.conf` — Archivo de configuración del *resolver*

## SINOPSIS

```text
/etc/resolv.conf
```

## DESCRIPCIÓN

El *resolver* es un conjunto de rutinas de la biblioteca de C que dan acceso al sistema de nombres de dominio de Internet (DNS). El archivo de configuración del *resolver* contiene información que esas rutinas leen la primera vez que un proceso las invoca. El archivo está diseñado para que lo puedan leer las personas y contiene una lista de palabras clave con valores que proporcionan distintos tipos de información. Se considera una fuente fiable de información de DNS; véase la opción `trust-ad`, más abajo, para más detalles.

Si este archivo no existe, solo se consulta el servidor de nombres de la máquina local, y la lista de búsqueda contiene el nombre de dominio local, que se deduce del *hostname*.

Las opciones de configuración son:

### `nameserver` Dirección IP del servidor de nombres

Dirección de Internet de un servidor de nombres que el *resolver* debe consultar. Puede ser una dirección IPv4 (con notación de puntos) o una dirección IPv6 con dos puntos (y quizá puntos), según RFC 2373. Se pueden indicar hasta `MAXNS` servidores de nombres (actualmente 3, véase `<resolv.h>`), uno por palabra clave. Si hay varios servidores, la biblioteca los consulta en el orden en que aparecen. Si no hay ninguna entrada `nameserver`, lo predeterminado es usar el servidor de nombres de la máquina local. (El algoritmo consiste en probar un servidor y, si la consulta agota el tiempo de espera, probar el siguiente hasta agotarlos todos. Después se repite el proceso con todos los servidores hasta alcanzar un número máximo de reintentos).

### `search` Lista de búsqueda para nombres de *host*

De forma predeterminada, la lista de búsqueda contiene una entrada: el nombre de dominio local. Se determina a partir del *hostname* local que devuelve `gethostname(2)`: el dominio local es todo lo que sigue al primer `.`. Si el *hostname* no contiene ningún `.`, se asume el dominio raíz como nombre de dominio local.

Esto se puede cambiar escribiendo la ruta de búsqueda de dominios deseada después de la palabra clave `search`, con espacios o tabuladores entre los nombres. Las consultas con menos de `ndots` puntos (1 de forma predeterminada) se intentan con cada componente de la ruta de búsqueda, por orden, hasta encontrar una coincidencia. En entornos con varios subdominios, lea la opción `ndots:n`, más abajo, para evitar ataques *man-in-the-middle* y tráfico innecesario hacia los servidores DNS raíz. Tenga en cuenta que este proceso puede ser lento y generar mucho tráfico de red si los servidores de los dominios indicados no son locales, y que las consultas agotarán el tiempo de espera si no hay ningún servidor disponible para uno de los dominios.

Si hay varias directivas `search`, solo se usa la lista de búsqueda de la última.

En glibc 2.25 y anteriores, la lista de búsqueda está limitada a seis dominios con un total de 256 caracteres. Desde glibc 2.26, la lista no tiene límite.

La directiva `domain` es un nombre obsoleto de la directiva `search` que solo admite una entrada en la lista de búsqueda.

### `sortlist`

Esta opción permite ordenar las direcciones que devuelve `gethostbyname(3)`. Una `sortlist` se especifica con pares de dirección IP y máscara de red. La máscara es opcional y, de forma predeterminada, es la máscara natural de la red. La dirección IP y la red opcional se separan con una barra. Se pueden especificar hasta 10 pares. Este es un ejemplo:

```text
sortlist 130.155.160.0/255.255.240.0 130.155.0.0
```

### `options`

`options` permite modificar ciertas variables internas del *resolver*. La sintaxis es

```text
options option ...
```

donde `option` es una de las siguientes:

#### `debug`

Activa `RES_DEBUG` en `_res.options` (solo tiene efecto si glibc se compiló con soporte de depuración; véase `resolver(3)`).

#### `ndots:n`

Establece el número mínimo de puntos que deben aparecer en un nombre pasado a `res_query(3)` (véase `resolver(3)`) para que se haga primero una consulta absoluta. El valor predeterminado de `n` es 1, lo que significa que, si el nombre contiene algún punto, se prueba primero como nombre absoluto antes de añadirle elementos de la lista de búsqueda. El valor de esta opción se limita a 15 sin avisar.

#### `timeout:n`

Establece cuánto tiempo espera el *resolver* la respuesta de un servidor de nombres remoto antes de reintentar la consulta con otro servidor. Puede no ser el tiempo total que tarda una llamada a la API del *resolver*, y no se garantiza que una llamada corresponda a un único tiempo de espera. Se mide en segundos y el valor predeterminado es `RES_TIMEOUT` (actualmente 5, véase `<resolv.h>`). El valor de esta opción se limita a 30 sin avisar.

#### `attempts:n`

Establece cuántas veces envía el *resolver* una consulta a sus servidores de nombres antes de rendirse y devolver un error a la aplicación. El valor predeterminado es `RES_DFLRETRY` (actualmente 2, véase `<resolv.h>`). El valor de esta opción se limita a 5 sin avisar.

#### `rotate`

Activa `RES_ROTATE` en `_res.options`, lo que hace que los servidores de nombres se elijan por turnos (*round-robin*) entre los indicados. Así se reparte la carga de consultas entre todos los servidores, en lugar de que todos los clientes prueben siempre primero el primero de la lista.

#### `no-aaaa` (desde glibc 2.36)

Activa `RES_NOAAAA` en `_res.options`, lo que suprime las consultas AAAA que hace el *stub resolver*, incluidas las que provocan las interfaces basadas en NSS, como `getaddrinfo(3)`. Solo afecta a las búsquedas DNS: se siguen usando los datos IPv6 de `hosts(5)`, `getaddrinfo(3)` con `AI_PASSIVE` sigue produciendo direcciones IPv6 y se siguen usando los servidores de nombres IPv6 configurados. Para producir resultados *Name Error* (NXDOMAIN) correctos, las consultas AAAA se convierten en consultas A. Esta opción está pensada sobre todo para diagnóstico, para descartar que las consultas DNS AAAA tengan un efecto perjudicial. Es incompatible con el uso de EDNS0 y con la validación DNSSEC por parte de las aplicaciones.

#### `no-check-names`

Activa `RES_NOCHECKNAME` en `_res.options`, lo que desactiva la comprobación moderna de BIND que busca caracteres no válidos, como el guion bajo (`_`), caracteres no ASCII o de control, en los nombres de *host* y de correo entrantes.

#### `inet6`

Activa `RES_USE_INET6` en `_res.options`. Hace que se pruebe una consulta AAAA antes que una consulta A dentro de la función `gethostbyname(3)`, y que las respuestas IPv4 se conviertan a la «forma tunelizada» de IPv6 si no se encuentran registros AAAA pero sí existe un conjunto de registros A. Desde glibc 2.25, esta opción está obsoleta; las aplicaciones deben usar `getaddrinfo(3)` en lugar de `gethostbyname(3)`.

Algunos programas se comportan de forma extraña cuando esta opción está activada.

#### `ip6-bytestring` (de glibc 2.3.4 a glibc 2.24)

Activa `RES_USEBSTRING` en `_res.options`. Hace que las búsquedas inversas de IPv6 usen el formato *bit-label* descrito en RFC 2673. Si esta opción no está activada (lo predeterminado), se usa el formato *nibble*. Se eliminó en glibc 2.25, porque dependía de una extensión de DNS incompatible con versiones anteriores que nunca se desplegó en Internet.

#### `ip6-dotint`/`no-ip6-dotint` (de glibc 2.3.4 a glibc 2.24)

Desactiva o activa `RES_NOIP6DOTINT` en `_res.options`. Cuando está desactivada (`ip6-dotint`), las búsquedas inversas de IPv6 se hacen en la zona `ip6.int` (obsoleta). Cuando está activada (`no-ip6-dotint`), se hacen de forma predeterminada en la zona `ip6.arpa`. Estas opciones están disponibles hasta glibc 2.24, donde `no-ip6-dotint` es la predeterminada. Como hace mucho que `ip6-dotint` dejó de estar disponible en Internet, estas opciones se eliminaron en glibc 2.25.

#### `edns0` (desde glibc 2.6)

Activa `RES_USE_EDNS0` en `_res.options`. Habilita el soporte de las extensiones de DNS descritas en RFC 2671.

#### `single-request` (desde glibc 2.10)

Activa `RES_SNGLKUP` en `_res.options`. Desde glibc 2.9, glibc hace de forma predeterminada las búsquedas IPv4 e IPv6 en paralelo. Algunos servidores DNS de *appliances* no gestionan bien estas consultas y hacen que se agote el tiempo de espera. Esta opción desactiva ese comportamiento y hace que glibc realice las consultas IPv6 e IPv4 una tras otra (a costa de ralentizar algo la resolución).

#### `single-request-reopen` (desde glibc 2.9)

Activa `RES_SNGLKUPREOP` en `_res.options`. El *resolver* usa el mismo *socket* para las consultas A y AAAA. Algunos equipos devuelven por error una sola respuesta. Cuando eso ocurre, el cliente se queda esperando la segunda respuesta. Con esta opción activada, si dos consultas enviadas desde el mismo puerto no se gestionan correctamente, se cierra el *socket* y se abre uno nuevo antes de enviar la segunda.

#### `no-tld-query` (desde glibc 2.14)

Activa `RES_NOTLDQUERY` en `_res.options`. Hace que `res_nsearch()` no intente resolver un nombre no cualificado como si fuera un dominio de nivel superior (TLD). Esta opción puede causar problemas si el sitio tiene `localhost` como TLD, en lugar de tener *localhost* en uno o más elementos de la lista de búsqueda. No tiene efecto si no está activada `RES_DEFNAMES` ni `RES_DNSRCH`.

#### `use-vc` (desde glibc 2.14)

Activa `RES_USEVC` en `_res.options`. Obliga a usar TCP en las resoluciones DNS.

#### `no-reload` (desde glibc 2.26)

Activa `RES_NORELOAD` en `_res.options`. Desactiva la recarga automática del archivo de configuración cuando cambia.

#### `trust-ad` (desde glibc 2.31)

Activa `RES_TRUSTAD` en `_res.options`. Esta opción controla el comportamiento del bit AD en el *stub resolver*. Si un *resolver* validador activa el bit AD en una respuesta, indica que sus datos se verificaron según el protocolo DNSSEC. Para poder fiarse del bit AD, el sistema local tiene que confiar tanto en el *resolver* que valida DNSSEC como en la ruta de red hasta él; por eso hay que activarlo de forma explícita. Si la opción `trust-ad` está activada, el *stub resolver* activa el bit AD en las consultas DNS salientes (para habilitar su uso) y lo conserva en las respuestas. Sin esta opción, el bit AD no se activa en las consultas y siempre se elimina de las respuestas antes de devolverlas a la aplicación. Esto significa que las aplicaciones pueden confiar en el bit AD de las respuestas si la opción `trust-ad` se ha configurado correctamente.

En glibc 2.30 y anteriores, el bit AD no se activa automáticamente en las consultas y se pasa sin cambios a las aplicaciones en las respuestas.

### Sustituir los valores por proceso

La palabra clave `search` del archivo `resolv.conf` del sistema se puede sustituir para un proceso concreto con la variable de entorno `LOCALDOMAIN`, cuyo valor es una lista de dominios de búsqueda separados por espacios.

La palabra clave `options` del archivo `resolv.conf` del sistema se puede modificar para un proceso concreto con la variable de entorno `RES_OPTIONS`, cuyo valor es una lista de opciones del *resolver* separadas por espacios, como se explicó en `options`.

La palabra clave y el valor deben aparecer en una sola línea, y la palabra clave (por ejemplo, `nameserver`) debe estar al principio. El valor va después, separado por espacios en blanco.

Las líneas que contienen un punto y coma (`;`) o una almohadilla (`#`) en la primera columna se tratan como comentarios.

## ARCHIVOS

`/etc/resolv.conf`, `<resolv.h>`

## VÉASE TAMBIÉN

`gethostbyname(3)`, `resolver(3)`, `host.conf(5)`, `hosts(5)`, `nsswitch.conf(5)`, `hostname(7)`, `named(8)`

*Name Server Operations Guide for BIND*

---

[← passwd(5)](passwd-5.md) | [Sección 5](index.md) | [Índice General](../index.md) | [shadow(5) →](shadow-5.md)
