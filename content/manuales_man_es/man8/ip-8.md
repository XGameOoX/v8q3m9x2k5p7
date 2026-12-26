---
title: "ip(8)"
description: "Muestra y manipula el enrutamiento, los dispositivos de red, las interfaces y los túneles"
pagina: "ip(8)"
seccion: 8
paquete: "iproute2"
version: "6.1.0-1ubuntu6.4"
traducido: "2026-12-25"
estado: "al día"
language: es
type: reference
tags:
  - linux
  - manual
  - man
  - man8
  - ip
---

# IP(8) — ip

[← apt(8)](apt-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [ip-address(8) →](ip-address-8.md)

## NOMBRE

`ip` — Muestra y manipula el enrutamiento, los dispositivos de red, las interfaces y los túneles

## SINOPSIS

```text
ip [ OPTIONS ] OBJECT { COMMAND | help }

ip [ -force ] -batch filename

OBJECT := { link | address | addrlabel | route | rule | neigh | ntable | tunnel | tuntap |
            maddress | mroute | mrule | monitor | xfrm | netns | l2tp | tcp_metrics | token |
            macsec | vrf | mptcp | ioam | stats }

OPTIONS := { -V[ersion] | -h[uman-readable] | -s[tatistics] | -d[etails] | -r[esolve] | -iec |
             -f[amily] { inet | inet6 | link } | -4 | -6 | -B | -0 |
             -l[oops] { maximum-addr-flush-attempts } | -o[neline] | -rc[vbuf] [size] |
             -t[imestamp] | -ts[hort] | -n[etns] name | -N[umeric] | -a[ll] | -c[olor] |
             -br[ief] | -j[son] | -p[retty] }
```

## OPCIONES

### `-V`, `-Version`

Muestra la versión de la utilidad `ip` y termina.

### `-h`, `-human`, `-human-readable`

Muestra las estadísticas con valores legibles para las personas, seguidos de un sufijo.

### `-b`, `-batch <FILENAME>`

Lee comandos del archivo indicado o de la entrada estándar y los ejecuta. El primer fallo hace que `ip` termine.

### `-force`

No termina `ip` cuando hay errores en el modo por lotes (*batch*). Si se produjo algún error durante la ejecución de los comandos, el código de retorno de la aplicación será distinto de cero.

### `-s`, `-stats`, `-statistics`

Muestra más información. Si la opción aparece dos o más veces, aumenta la cantidad de información. Por lo general, se trata de estadísticas o de valores de tiempo.

### `-d`, `-details`

Muestra información más detallada.

### `-l`, `-loops <COUNT>`

Especifica el número máximo de bucles que intentará la lógica de `ip address flush` antes de rendirse. El valor predeterminado es 10. Cero (0) significa repetir hasta que se eliminen todas las direcciones.

### `-f`, `-family <FAMILY>`

Especifica la familia de protocolos que se va a usar. El identificador puede ser `inet`, `inet6`, `bridge`, `mpls` o `link`. Si no se indica esta opción, la familia se deduce de los demás argumentos. Si el resto de la línea de comandos no da información suficiente para deducirla, `ip` recurre a la predeterminada, normalmente `inet` o `any`. `link` es un identificador especial que significa que no interviene ningún protocolo de red.

### `-4`

Atajo de `-family inet`.

### `-6`

Atajo de `-family inet6`.

### `-B`

Atajo de `-family bridge`.

### `-M`

Atajo de `-family mpls`.

### `-0`

Atajo de `-family link`.

### `-o`, `-oneline`

Muestra cada registro en una sola línea y sustituye los saltos de línea por el carácter `\`. Es práctico cuando se quieren contar registros con `wc(1)` o filtrar la salida con `grep(1)`.

### `-r`, `-resolve`

Usa el sistema de resolución de nombres para mostrar nombres DNS en lugar de direcciones de *host*.

### `-n`, `-netns <NETNS>`

Cambia `ip` al *network namespace* (espacio de nombres de red) `NETNS` especificado. En realidad, solo simplifica la ejecución de:

```text
ip netns exec NETNS ip [ OPTIONS ] OBJECT { COMMAND | help }
```

que se convierte en:

```text
ip -n[etns] NETNS [ OPTIONS ] OBJECT { COMMAND | help }
```

### `-N`, `-Numeric`

Muestra directamente el número del protocolo, *scope*, *dsfield*, etc., en lugar de convertirlo en un nombre legible.

### `-a`, `-all`

Ejecuta el comando especificado sobre todos los objetos, siempre que el comando admita esta opción.

### `-c[color][={always|auto|never}`

Configura la salida en color. Si se omite el parámetro o vale `always`, el color se activa sea cual sea el estado de `stdout`. Si vale `auto`, se comprueba que `stdout` sea un terminal antes de activar el color. Si vale `never`, el color se desactiva. Si se especifica varias veces, prevalece la última. Esta opción se ignora si también se indica `-json`.

La paleta de colores puede ajustarse con la variable de entorno `COLORFGBG` (véase «Entorno»).

### `-t`, `-timestamp`

Muestra la hora actual cuando se usa la opción `monitor`.

### `-ts`, `-tshort`

Como `-timestamp`, pero con un formato más corto.

### `-rc`, `-rcvbuf<SIZE>`

Establece el tamaño del *buffer* de recepción del *socket* netlink. El valor predeterminado es 1MB.

### `-iec`

Muestra las tasas legibles en unidades IEC (por ejemplo, 1Ki = 1024).

### `-br`, `-brief`

Muestra solo la información básica en formato de tabla para facilitar la lectura. Actualmente, esta opción solo la admiten los comandos `ip addr show`, `ip link show` e `ip neigh show`.

### `-j`, `-json`

Muestra los resultados en JavaScript Object Notation (JSON).

### `-p`, `-pretty`

El formato JSON predeterminado es compacto y más eficiente de analizar, pero difícil de leer para la mayoría de los usuarios. Esta opción añade sangría para facilitar la lectura.

### `-echo`

Pide al *kernel* que devuelva la configuración aplicada.

## IP - SINTAXIS DE LOS COMANDOS

### `OBJECT` (objeto)

| Objeto | Descripción |
| --- | --- |
| `address` | dirección de protocolo (IP o IPv6) de un dispositivo |
| `addrlabel` | configuración de etiquetas para la selección de direcciones de protocolo |
| `ioam` | gestiona los *namespaces* y los esquemas de IOAM |
| `l2tp` | túnel Ethernet sobre IP (L2TPv3) |
| `link` | dispositivo de red |
| `maddress` | dirección *multicast* |
| `monitor` | observa los mensajes de netlink |
| `mptcp` | gestiona el *path manager* (gestor de rutas) de MPTCP |
| `mroute` | entrada de la caché de enrutamiento *multicast* |
| `mrule` | regla de la base de datos de políticas de enrutamiento *multicast* |
| `neighbour` | gestiona las entradas de la caché ARP o NDISC |
| `netns` | gestiona los *network namespaces* |
| `ntable` | gestiona el funcionamiento de la caché de vecinos |
| `route` | entrada de la tabla de enrutamiento |
| `rule` | regla de la base de datos de políticas de enrutamiento |
| `stats` | gestiona y muestra las estadísticas de las interfaces |
| `tcp_metrics/tcpmetrics` | gestiona las métricas de TCP |
| `token` | gestiona los identificadores de interfaz tokenizados |
| `tunnel` | túnel sobre IP |
| `tuntap` | gestiona los dispositivos TUN/TAP |
| `vrf` | gestiona los dispositivos VRF (*virtual routing and forwarding*) |
| `xfrm` | gestiona las políticas de IPSec |

Los nombres de todos los objetos se pueden escribir completos o abreviados. Por ejemplo, `address` puede abreviarse como `addr` o simplemente `a`.

### `COMMAND` (comando)

Especifica la acción que se realizará sobre el objeto. Las acciones posibles dependen del tipo de objeto. Por lo general es posible añadir (`add`), eliminar (`delete`) y mostrar (`show` o `list`) objetos, pero algunos no permiten todas estas operaciones o tienen comandos adicionales. El comando `help` está disponible para todos los objetos: muestra una lista de los comandos disponibles y las convenciones de sintaxis de sus argumentos.

Si no se indica ningún comando, se asume uno predeterminado. Suele ser `list` o, si los objetos de esa clase no se pueden listar, `help`.

## ENTORNO

### `COLORFGBG`

Si está definida, su valor se usa para detectar si el fondo es oscuro o claro y usar colores que contrasten.

La variable de entorno `COLORFGBG` suele contener dos o tres valores separados por punto y coma; en ambos casos interesa el último. Si ese valor es 0-6 u 8, se eligen colores adecuados para un fondo oscuro:

```bash
COLORFGBG=";0" ip -c a
```

## ESTADO DE SALIDA

El estado de salida es 0 si el comando tuvo éxito y 1 si hay un error de sintaxis. Si el *kernel* informó de un error, el estado de salida es 2.

## EJEMPLOS

| Comando | Qué hace |
| --- | --- |
| `ip addr` | Muestra las direcciones asignadas a todas las interfaces de red. |
| `ip neigh` | Muestra la tabla de vecinos actual del *kernel*. |
| `ip link set x up` | Activa la interfaz `x`. |
| `ip link set x down` | Desactiva la interfaz `x`. |
| `ip route` | Muestra las rutas de la tabla. |

## HISTORIA

Alexey N. Kuznetsov escribió `ip`, que se añadió en Linux 2.2.

## VÉASE TAMBIÉN

[ip-address(8)](ip-address-8.md), `ip-addrlabel(8)`, `ip-ioam(8)`, `ip-l2tp(8)`, `ip-link(8)`, `ip-maddress(8)`, `ip-monitor(8)`, `ip-mptcp(8)`, `ip-mroute(8)`, `ip-neighbour(8)`, `ip-netns(8)`, `ip-ntable(8)`, `ip-route(8)`, `ip-rule(8)`, `ip-stats(8)`, `ip-tcp_metrics(8)`, `ip-token(8)`, `ip-tunnel(8)`, `ip-vrf(8)`, `ip-xfrm(8)`

Referencia de comandos IP: `ip-cref.ps`

## INFORMAR DE ERRORES

Informe de cualquier error en la lista de correo Network Developers <netdev@vger.kernel.org>, donde se realiza la mayor parte del desarrollo y el mantenimiento. No es necesario estar suscrito a la lista para enviar un mensaje.

## AUTOR

Página de manual original de Michail Litvak <mci@owl.openwall.com>

---

[← apt(8)](apt-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [ip-address(8) →](ip-address-8.md)
