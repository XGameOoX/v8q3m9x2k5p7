---
title: "ss(8)"
description: "Otra utilidad para investigar sockets"
pagina: "ss(8)"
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
  - ss
---

# SS(8) — ss

[← shutdown(8)](shutdown-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [sudo(8) →](sudo-8.md)

## NOMBRE

`ss` — Otra utilidad para investigar *sockets*

## SINOPSIS

```text
ss [options] [ FILTER ]
```

## DESCRIPCIÓN

`ss` sirve para volcar estadísticas de *sockets*. Muestra información similar a la de `netstat`, y puede mostrar más información de TCP y de estado que otras herramientas.

## OPCIONES

Cuando no se usa ninguna opción, `ss` muestra una lista de los *sockets* abiertos que no están a la escucha (por ejemplo, TCP/UNIX/UDP) y que tienen una conexión establecida.

### `-h`, `--help`

Muestra un resumen de las opciones.

### `-V`, `--version`

Muestra la información de la versión.

### `-H`, `--no-header`

Omite la línea de cabecera.

### `-O`, `--oneline`

Muestra los datos de cada *socket* en una sola línea.

### `-n`, `--numeric`

No intenta resolver los nombres de los servicios. Muestra los valores exactos de ancho de banda, en lugar de valores legibles para las personas.

### `-r`, `--resolve`

Intenta resolver las direcciones y los puertos numéricos.

### `-a`, `--all`

Muestra tanto los *sockets* a la escucha como los que no lo están (en TCP, esto último significa conexiones establecidas).

### `-l`, `--listening`

Muestra solo los *sockets* a la escucha (que se omiten de forma predeterminada).

### `-o`, `--options`

Muestra información de los temporizadores. En el protocolo TCP, el formato de salida es:

```text
timer:(<timer_name>,<expire_time>,<retrans>)
```

`<timer_name>` es el nombre del temporizador. Hay cinco tipos:

| Nombre | Significado |
| --- | --- |
| `on` | uno de estos temporizadores: retransmisión de TCP, retransmisión anticipada (*early retrans*) de TCP o *tail loss probe* |
| `keepalive` | temporizador *keep alive* de TCP |
| `timewait` | temporizador de la fase *timewait* |
| `persist` | temporizador de sondeo de ventana cero (*zero window probe*) |
| `unknown` | ninguno de los anteriores |

`<expire_time>` es el tiempo que falta para que venza el temporizador.

`<retrans>` es el número de retransmisiones que se han producido.

### `-e`, `--extended`

Muestra información detallada de los *sockets*. El formato de salida es:

```text
uid:<uid_number> ino:<inode_number> sk:<cookie>
```

| Campo | Significado |
| --- | --- |
| `<uid_number>` | el ID del usuario al que pertenece el *socket* |
| `<inode_number>` | el número de inodo del *socket* en el VFS |
| `<cookie>` | un UUID del *socket* |

### `-m`, `--memory`

Muestra el uso de memoria de los *sockets*. El formato de salida es:

```text
skmem:(r<rmem_alloc>,rb<rcv_buf>,t<wmem_alloc>,tb<snd_buf>,
       f<fwd_alloc>,w<wmem_queued>,o<opt_mem>,
       bl<back_log>,d<sock_drop>)
```

| Campo | Significado |
| --- | --- |
| `<rmem_alloc>` | la memoria asignada para recibir paquetes |
| `<rcv_buf>` | la memoria total que se puede asignar para recibir paquetes |
| `<wmem_alloc>` | la memoria usada para enviar paquetes (que ya se han enviado a la capa 3) |
| `<snd_buf>` | la memoria total que se puede asignar para enviar paquetes |
| `<fwd_alloc>` | la memoria asignada por el *socket* como caché, pero que todavía no se usa para recibir o enviar paquetes. Si se necesita memoria para enviar o recibir un paquete, se usa la de esta caché antes de asignar memoria adicional. |
| `<wmem_queued>` | la memoria asignada para enviar paquetes (que todavía no se han enviado a la capa 3) |
| `<opt_mem>` | la memoria usada para almacenar opciones del *socket*, por ejemplo la clave de la firma TCP MD5 |
| `<back_log>` | la memoria usada por la cola *backlog* del *sk*. En el contexto de un proceso, si este está recibiendo un paquete y llega otro, el nuevo se pone en esta cola para que el proceso pueda recibirlo de inmediato. |
| `<sock_drop>` | el número de paquetes descartados antes de demultiplexarse en el *socket* |

### `-p`, `--processes`

Muestra el proceso que usa el *socket*.

### `-T`, `--threads`

Muestra el hilo (*thread*) que usa el *socket*. Implica `-p`.

### `-i`, `--info`

Muestra información interna de TCP. Pueden aparecer los siguientes campos:

| Campo | Significado |
| --- | --- |
| `ts` | muestra la cadena `ts` si la opción *timestamp* está activada |
| `sack` | muestra la cadena `sack` si la opción *sack* está activada |
| `ecn` | muestra la cadena `ecn` si está activada la opción de notificación explícita de congestión (*explicit congestion notification*) |
| `ecnseen` | muestra la cadena `ecnseen` si se encuentra el indicador *saw ecn* en los paquetes recibidos |
| `fastopen` | muestra la cadena `fastopen` si la opción *fastopen* está activada |
| `cong_alg` | el nombre del algoritmo de congestión; el predeterminado es `cubic` |
| `wscale:<snd_wscale>:<rcv_wscale>` | si se usa la opción de escala de ventana (*window scale*), muestra el factor de escala de envío y el de recepción |
| `rto:<icsk_rto>` | valor del tiempo de espera de retransmisión de TCP, en milisegundos |
| `backoff:<icsk_backoff>` | se usa para la retransmisión con *backoff* exponencial; el tiempo de espera real es `icsk_rto << icsk_backoff` |
| `rtt:<rtt>/<rttvar>` | `rtt` es el tiempo medio de ida y vuelta (*round trip time*) y `rttvar` es la desviación media de `rtt`, ambos en milisegundos |
| `ato:<ato>` | tiempo de espera de ACK en milisegundos, usado en el modo de ACK retardado (*delay ack*) |
| `mss:<mss>` | tamaño máximo de segmento |
| `cwnd:<cwnd>` | tamaño de la ventana de congestión |
| `pmtu:<pmtu>` | valor de la MTU de la ruta (*path MTU*) |
| `ssthresh:<ssthresh>` | umbral de arranque lento (*slow start*) de la ventana de congestión de TCP |
| `bytes_acked:<bytes_acked>` | bytes confirmados con ACK |
| `bytes_received:<bytes_received>` | bytes recibidos |
| `segs_out:<segs_out>` | segmentos enviados |
| `segs_in:<segs_in>` | segmentos recibidos |
| `send <send_bps>bps` | bps de salida (*egress*) |
| `lastsnd:<lastsnd>` | tiempo transcurrido desde el último paquete enviado, en milisegundos |
| `lastrcv:<lastrcv>` | tiempo transcurrido desde el último paquete recibido, en milisegundos |
| `lastack:<lastack>` | tiempo transcurrido desde el último ACK recibido, en milisegundos |
| `pacing_rate <pacing_rate>bps/<max_pacing_rate>bps` | la tasa de *pacing* (envío espaciado) y la tasa máxima |
| `rcv_space:<rcv_space>` | variable auxiliar para el ajuste automático interno de TCP del *buffer* de recepción del *socket* |
| `tcp-ulp-mptcp flags:[MmBbJjecv] token:<rem_token(rem_id)/loc_token(loc_id)> seq:<sn> sfseq:<ssn> ssnoff:<off> maplen:<maplen>` | información del subflujo de MPTCP |

### `--tos`

Muestra información de ToS y de prioridad. Pueden aparecer los siguientes campos:

| Campo | Significado |
| --- | --- |
| `tos` | byte *Type-of-Service* de IPv4 |
| `tclass` | byte *Traffic Class* de IPv6 |
| `class_id` | ID de clase establecido por el *cgroup* `net_cls`. Si la clase es cero, muestra la prioridad establecida con `SO_PRIORITY`. |

### `--cgroup`

Muestra información de *cgroups*. Pueden aparecer los siguientes campos:

- `cgroup`: ruta de *Cgroup v2*, relativa al punto de montaje de la jerarquía.

### `--tipcinfo`

Muestra información interna de los *sockets* TIPC.

### `-K`, `--kill`

Intenta cerrar *sockets* de manera forzada. Esta opción muestra los *sockets* que se cierran correctamente y omite sin avisar los que el *kernel* no permite cerrar. Solo admite *sockets* IPv4 e IPv6.

### `-s`, `--summary`

Muestra estadísticas resumidas. Esta opción no analiza las listas de *sockets*, sino que obtiene el resumen de varias fuentes. Es útil cuando hay tantos *sockets* que analizar `/proc/net/tcp` resulta muy costoso.

### `-E`, `--events`

Muestra de forma continua los *sockets* a medida que se destruyen.

### `-Z`, `--context`

Como la opción `-p`, pero muestra también el contexto de seguridad del proceso. Si se usa la opción `-T`, muestra también el contexto de seguridad del hilo.

En los *sockets* `netlink(7)`, el contexto del proceso iniciador se muestra así:

1. Si el PID es válido, se muestra el contexto del proceso.
2. Si el destino es el *kernel* (pid = 0), se muestra el contexto inicial del *kernel*.
3. Si el *kernel* o el usuario de netlink ha asignado un identificador único, el contexto se muestra como `unavailable`. Normalmente indica que un proceso tiene más de un *socket* netlink activo.

### `-z`, `--contexts`

Como la opción `-Z`, pero muestra también el contexto del *socket*. Se obtiene del inodo asociado y no es el contexto real que mantiene el *kernel*. Los *sockets* suelen etiquetarse con el contexto del proceso que los crea. Aun así, el contexto mostrado refleja las reglas de transición de rol, tipo o rango que se hayan aplicado, por lo que es una referencia útil.

### `-N NSNAME`, `--net=NSNAME`

Cambia al *network namespace* con el nombre especificado.

### `-b`, `--bpf`

Muestra los filtros BPF clásicos de los *sockets* (solo los administradores pueden obtener esta información).

### `-4`, `--ipv4`

Muestra solo los *sockets* de IP versión 4 (alias de `-f inet`).

### `-6`, `--ipv6`

Muestra solo los *sockets* de IP versión 6 (alias de `-f inet6`).

### `-0`, `--packet`

Muestra los *sockets* PACKET (alias de `-f link`).

### `-t`, `--tcp`

Muestra los *sockets* TCP.

### `-u`, `--udp`

Muestra los *sockets* UDP.

### `-d`, `--dccp`

Muestra los *sockets* DCCP.

### `-w`, `--raw`

Muestra los *sockets* RAW.

### `-x`, `--unix`

Muestra los *sockets* de dominio Unix (alias de `-f unix`).

### `-S`, `--sctp`

Muestra los *sockets* SCTP.

### `--tipc`

Muestra los *sockets* TIPC (alias de `-f tipc`).

### `--vsock`

Muestra los *sockets* vsock (alias de `-f vsock`).

### `--xdp`

Muestra los *sockets* XDP (alias de `-f xdp`).

### `-M`, `--mptcp`

Muestra los *sockets* MPTCP.

### `--inet-sockopt`

Muestra las opciones de los *sockets* inet.

### `-f FAMILY`, `--family=FAMILY`

Muestra los *sockets* de la familia `FAMILY`. Actualmente se admiten: `unix`, `inet`, `inet6`, `link`, `netlink`, `vsock`, `tipc` y `xdp`.

### `-A QUERY`, `--query=QUERY`, `--socket=QUERY`

Lista de tablas de *sockets* que se van a volcar, separadas por comas. Se admiten los siguientes identificadores: `all`, `inet`, `tcp`, `udp`, `raw`, `unix`, `packet`, `netlink`, `unix_dgram`, `unix_stream`, `unix_seqpacket`, `packet_raw`, `packet_dgram`, `dccp`, `sctp`, `tipc`, `vsock_stream`, `vsock_dgram`, `xdp` y `mptcp`. Cualquier elemento de la lista puede ir precedido de un signo de exclamación (`!`) para excluir esa tabla.

### `-D FILE`, `--diag=FILE`

No muestra nada; solo vuelca en `FILE` la información en bruto de los *sockets* TCP después de aplicar los filtros. Si `FILE` es `-`, se usa `stdout`.

### `-F FILE`, `--filter=FILE`

Lee la información del filtro de `FILE`. Cada línea de `FILE` se interpreta como una opción de la línea de comandos. Si `FILE` es `-`, se usa `stdin`.

### `FILTER`

```text
FILTER := [ state STATE-FILTER ] [ EXPRESSION ]
```

Consulte la documentación oficial para más detalles sobre los filtros.

## FILTRO DE ESTADO (STATE-FILTER)

`STATE-FILTER` permite construir un conjunto arbitrario de estados con los que comparar. Su sintaxis es una secuencia de las palabras clave `state` y `exclude`, seguidas de un identificador de estado.

Los identificadores disponibles son:

- Todos los estados estándar de TCP: `established`, `syn-sent`, `syn-recv`, `fin-wait-1`, `fin-wait-2`, `time-wait`, `closed`, `close-wait`, `last-ack`, `listening` y `closing`.
- `all`: todos los estados.
- `connected`: todos los estados excepto `listening` y `closed`.
- `synchronized`: todos los estados conectados (`connected`) excepto `syn-sent`.
- `bucket`: los estados que se mantienen como *minisockets*, es decir, `time-wait` y `syn-recv`.
- `big`: lo contrario de `bucket`.

## EXPRESIÓN (EXPRESSION)

`EXPRESSION` permite filtrar según criterios concretos. Consiste en una serie de predicados combinados con operadores booleanos. Los operadores posibles, en orden creciente de precedencia, son `or` (o `|` o `||`), `and` (o `&` o `&&`) y `not` (o `!`). Si no hay ningún operador entre dos predicados consecutivos, se asume un `and` implícito. Las subexpresiones se pueden agrupar con `(` y `)`.

Se admiten los siguientes predicados:

### `{dst|src} [=] HOST`

Comprueba si el destino o el origen coincide con `HOST`. Consulte «Sintaxis de host» para más detalles.

### `{dport|sport} [OP] [FAMILY:]:PORT`

Compara el puerto de destino o de origen con `PORT`. `OP` puede ser `<`, `<=`, `=`, `!=`, `>=` o `>`, según las reglas aritméticas habituales. `FAMILY` y `PORT` se describen en «Sintaxis de host», más abajo.

### `dev [=|!=] DEVICE`

Compara según el dispositivo que usa la conexión. `DEVICE` puede ser el nombre de un dispositivo o el índice de la interfaz.

### `fwmark [=|!=] MASK`

Compara según el valor de *fwmark* de la conexión. Puede ser un valor de marca concreto, o un valor seguido de `/` y de una máscara de bits que indica qué bits se comparan. Por ejemplo, `fwmark = 0x01/0x03` coincide si los dos bits menos significativos de *fwmark* son 0x01.

### `cgroup [=|!=] PATH`

Coincide si la conexión forma parte de un *cgroup* en la ruta indicada.

### `autobound`

Coincide si el puerto o la ruta de la dirección de origen se asignó automáticamente (en lugar de especificarse de forma explícita).

### Alias de los operadores

La mayoría de los operadores tienen alias. Si no se indica ningún operador, se asume `=`. Los operadores de cada uno de estos grupos son equivalentes:

- `=` `==` `eq`
- `!=` `ne` `neq`
- `>` `gt`
- `<` `lt`
- `>=` `ge` `geq`
- `<=` `le` `leq`
- `!` `not`
- `|` `||` `or`
- `&` `&&` `and`

## SINTAXIS DE HOST

La sintaxis general de un *host* es `[FAMILY:]ADDRESS[:PORT]`.

`FAMILY` debe ser una de las familias que admite la opción `-f`. Si no se indica, se usa la familia indicada con la opción `-f` y, si tampoco está, se asume `inet` o `inet6`. Tenga en cuenta que todas las condiciones de *host* de la expresión deben ser de la misma familia, o bien solo de `inet` e `inet6`. Con cualquier otra mezcla de familias, los resultados probablemente serán inesperados.

La forma de `ADDRESS` y `PORT` depende de la familia. Se puede usar `*` como comodín tanto para la dirección como para el puerto. Los detalles de cada familia son:

### `unix`

`ADDRESS` es un patrón *glob* (véase `fnmatch(3)`) que se compara con la dirección del *socket* Unix sin distinguir mayúsculas de minúsculas. Se admiten tanto rutas como nombres abstractos. Las direcciones Unix no admiten puerto, y `*` no se puede usar como comodín.

### `link`

`ADDRESS` es el nombre de un protocolo Ethernet, sin distinguir mayúsculas de minúsculas. `PORT` es el nombre o el índice del dispositivo de enlace deseado, tal como aparece en la salida de `ip link`.

### `netlink`

`ADDRESS` es un descriptor de la familia netlink. Los valores posibles proceden de `/etc/iproute2/nl_protos`. `PORT` es el ID de puerto del *socket*, que suele coincidir con el ID del proceso propietario. Se puede usar el valor `kernel` para representar al *kernel* (ID de puerto 0).

### `vsock`

`ADDRESS` es un número entero que representa la dirección CID, y `PORT` es el puerto.

### `inet` e `inet6`

`ADDRESS` es una dirección IP (v4 o v6, según la familia) o un nombre de *host* DNS que se resuelve en una dirección IP de la versión requerida. Una dirección IPv6 debe ir entre `[` y `]` para distinguirla del separador del puerto. La dirección puede llevar además una longitud de prefijo en notación CIDR (una barra seguida de la longitud del prefijo en bits). `PORT` es el número de puerto del *socket* o el nombre del servicio correspondiente.

## EJEMPLOS DE USO

| Comando | Qué hace |
| --- | --- |
| `ss -t -a` | Muestra todos los *sockets* TCP. |
| `ss -t -a -Z` | Muestra todos los *sockets* TCP con los contextos de seguridad SELinux de los procesos. |
| `ss -u -a` | Muestra todos los *sockets* UDP. |
| `ss -o state established '( dport = :ssh or sport = :ssh )'` | Muestra todas las conexiones SSH establecidas. |
| `ss -x src /tmp/.X11-unix/*` | Busca todos los procesos locales conectados al servidor X. |
| `ss -o state fin-wait-1 '( sport = :http or sport = :https )' dst 193.233.7/24` | Lista todos los *sockets* TCP en estado FIN-WAIT-1 de nuestro apache hacia la red 193.233.7/24 y muestra sus temporizadores. |
| `ss -a -A 'all,!tcp'` | Lista los *sockets* en todos los estados de todas las tablas excepto TCP. |

## VÉASE TAMBIÉN

[ip(8)](ip-8.md)

RFC 793 (estados de TCP): <https://tools.ietf.org/rfc/rfc793.txt>

## AUTOR

Alexey Kuznetsov <kuznet@ms2.inr.ac.ru> escribió `ss`.

Michael Prokop <mika@grml.org> escribió esta página de manual para el proyecto Debian (aunque pueden usarla otros).

---

[← shutdown(8)](shutdown-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [sudo(8) →](sudo-8.md)
