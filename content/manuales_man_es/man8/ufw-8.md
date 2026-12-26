---
title: "ufw(8)"
description: "Programa para gestionar un firewall netfilter"
pagina: "ufw(8)"
seccion: 8
paquete: "ufw"
version: "0.36.2-6"
traducido: "2026-12-25"
estado: "al día"
language: es
type: reference
tags:
  - linux
  - manual
  - man
  - man8
  - ufw
---

# UFW(8) — ufw

[← sudo(8)](sudo-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [useradd(8) →](useradd-8.md)

## NOMBRE

`ufw` — Programa para gestionar un *firewall* netfilter

## DESCRIPCIÓN

Este programa sirve para gestionar un *firewall* de Linux y pretende ofrecer al usuario una interfaz fácil de usar.

## USO

```text
ufw [--dry-run] enable|disable|reload

ufw [--dry-run] default allow|deny|reject [incoming|outgoing|routed]

ufw [--dry-run] logging on|off|LEVEL

ufw [--dry-run] reset

ufw [--dry-run] status [verbose|numbered]

ufw [--dry-run] show REPORT

ufw [--dry-run] [delete] [insert NUM] [prepend] allow|deny|reject|limit [in|out]
    [log|log-all] [ PORT[/PROTOCOL] | APPNAME ] [comment COMMENT]

ufw [--dry-run] [rule] [delete] [insert NUM] [prepend] allow|deny|reject|limit
    [in|out [on INTERFACE]] [log|log-all] [proto PROTOCOL]
    [from ADDRESS [port PORT | app APPNAME ]] [to ADDRESS [port PORT | app APPNAME ]]
    [comment COMMENT]

ufw [--dry-run] route [delete] [insert NUM] [prepend] allow|deny|reject|limit
    [in|out on INTERFACE] [log|log-all] [proto PROTOCOL]
    [from ADDRESS [port PORT | app APPNAME]] [to ADDRESS [port PORT | app APPNAME]]
    [comment COMMENT]

ufw [--dry-run] [--force] delete NUM

ufw [--dry-run] app list|info|default|update
```

## OPCIONES

### `--version`

Muestra el número de versión del programa y termina.

### `-h`, `--help`

Muestra el mensaje de ayuda y termina.

### `--dry-run`

No modifica nada, solo muestra los cambios.

### `enable`

Recarga el *firewall* y lo habilita en el arranque.

### `disable`

Descarga el *firewall* y lo deshabilita en el arranque.

### `reload`

Recarga el *firewall*.

### `default allow|deny|reject DIRECTION`

Cambia la política predeterminada del tráfico en la dirección `DIRECTION`, que puede ser `incoming` (entrante), `outgoing` (saliente) o `routed` (enrutado). Tenga en cuenta que, al cambiar la política predeterminada, habrá que migrar a mano las reglas existentes. Consulte «Sintaxis de las reglas» para más información sobre `deny` y `reject`.

### `logging on|off|LEVEL`

Activa o desactiva el registro (*logging*). Los paquetes registrados usan la *facility* `LOG_KERN` de *syslog*. Los sistemas configurados con soporte para *rsyslog* también pueden registrar en `/var/log/ufw.log`. Si se especifica `LEVEL`, se activa el registro con ese nivel. El nivel predeterminado es `low`. Consulte «Registro» para más detalles.

### `reset`

Deshabilita el *firewall* y lo restablece a los valores de instalación. También se puede indicar la opción `--force` para restablecerlo sin pedir confirmación.

### `status`

Muestra el estado del *firewall* y las reglas gestionadas por `ufw`. Use `status verbose` para obtener más información. En la salida, `Anywhere` es sinónimo de `any`, 0.0.0.0/0 (IPv4) y ::/0 (IPv6). Tenga en cuenta que `status` informa de las interfaces con una sutil diferencia. Por ejemplo, si se añaden las siguientes reglas:

```bash
ufw allow in on eth0 from 192.168.0.0/16
ufw allow out on eth1 to 10.0.0.0/8
ufw route allow in on eth0 out on eth1 to 10.0.0.0/8 from 192.168.0.0/16
ufw limit 2222/tcp comment 'SSH port'
```

`ufw status` mostrará:

```text
To                   Action      From
--                   ------      ----
Anywhere on eth0     ALLOW       192.168.0.0/16
10.0.0.0/8           ALLOW OUT   Anywhere on eth1
10.0.0.0/8 on eth1   ALLOW FWD   192.168.0.0/16 on eth0
Anywhere             LIMIT       Anywhere                  # SSH port
```

En las reglas de entrada y salida, la interfaz se muestra respecto al sistema del *firewall* como extremo de la comunicación. En las reglas `route`, se muestra respecto a la dirección en que los paquetes atraviesan el *firewall*.

### `show REPORT`

Muestra información sobre el *firewall* en ejecución. Consulte «Informes».

### `allow ARGS`

Añade una regla `allow` (permitir). Consulte «Sintaxis de las reglas».

### `deny ARGS`

Añade una regla `deny` (denegar). Consulte «Sintaxis de las reglas».

### `reject ARGS`

Añade una regla `reject` (rechazar). Consulte «Sintaxis de las reglas».

### `limit ARGS`

Añade una regla `limit` (limitar). Consulte «Sintaxis de las reglas».

### `delete RULE|NUM`

Elimina la regla (`RULE`) correspondiente.

### `insert NUM RULE`

Inserta la regla (`RULE`) correspondiente con el número de regla `NUM`.

### `prepend RULE`

Inserta la regla (`RULE`) correspondiente al principio del conjunto de reglas.

## SINTAXIS DE LAS REGLAS

Los usuarios pueden especificar reglas con una sintaxis simple o con una completa. La sintaxis simple solo especifica el puerto y, opcionalmente, el protocolo que se permitirá o denegará en el *host*.

Ambas sintaxis permiten añadir un comentario a la regla. En las reglas existentes, especificar otro comentario lo actualiza y especificar `''` lo elimina (tenga en cuenta que `insert` y `prepend` no sirven para actualizar el comentario).

Ejemplos de reglas con la sintaxis simple:

```bash
ufw allow 53
```

Esta regla permite el puerto 53 de TCP y UDP hacia cualquier dirección de este *host*. Para especificar un protocolo, añada `/protocol` al puerto. Por ejemplo:

```bash
ufw allow 25/tcp
```

Esto permite el puerto TCP 25 hacia cualquier dirección de este *host*. `ufw` también consulta el puerto y el protocolo en `/etc/services` si se especifica un servicio por su nombre. Por ejemplo:

```bash
ufw allow smtp
```

`ufw` admite el filtrado de entrada y de salida. Opcionalmente, los usuarios pueden especificar la dirección `in` para el tráfico entrante u `out` para el saliente. Si no se indica ninguna, la regla se aplica al tráfico entrante. Por ejemplo:

```bash
ufw allow in http
ufw reject out smtp
ufw reject telnet comment 'telnet is unencrypted'
```

Los usuarios también pueden usar una sintaxis más completa, que especifica las direcciones y los puertos de origen y destino. Esta sintaxis se basa vagamente en la de PF de OpenBSD. Por ejemplo:

```bash
ufw deny proto tcp to any port 80
```

Esto deniega todo el tráfico hacia el puerto TCP 80 de este *host*. Otro ejemplo:

```bash
ufw deny proto tcp from 10.0.0.0/8 to 192.168.0.1 port 25
```

Esto deniega todo el tráfico desde la red de clase A de RFC1918 hacia el puerto TCP 25 de la dirección 192.168.0.1.

```bash
ufw deny proto tcp from 2001:db8::/32 to any port 25
```

Esto deniega todo el tráfico desde la red IPv6 2001:db8::/32 hacia el puerto TCP 25 de este *host*. Para que el *firewall* funcione con IPv6, debe estar habilitado en `/etc/default/ufw`.

```bash
ufw deny in on eth0 to 224.0.0.1 proto igmp
```

Esto deniega todo el tráfico IGMP hacia 224.0.0.1 en la interfaz `eth0`.

```bash
ufw allow in on eth0 to 192.168.0.1 proto gre
```

Esto permite todo el tráfico GRE hacia 192.168.0.1 en la interfaz `eth0`.

```bash
ufw allow proto tcp from any to any port 80,443,8080:8090 comment 'web app'
```

Lo anterior permite todo el tráfico hacia los puertos TCP 80, 443 y del 8080 al 8090 (`8080-8090`), ambos incluidos, y añade un comentario a la regla. Al especificar varios puertos, la lista debe ser numérica, no puede contener espacios y debe modificarse en conjunto. Por ejemplo, en el caso anterior no se puede eliminar después solo el puerto `443`. No se pueden especificar más de 15 puertos (los rangos cuentan como 2, así que el ejemplo anterior suma 4).

`ufw` admite varios protocolos. Los siguientes son válidos en cualquier regla y se habilitan cuando no se especifica el protocolo:

- `tcp`
- `udp`

Los siguientes tienen ciertas restricciones y no se habilitan cuando no se especifica el protocolo:

| Protocolo | Restricción |
| --- | --- |
| `ah` | válido sin número de puerto |
| `esp` | válido sin número de puerto |
| `gre` | válido sin número de puerto |
| `vrrp` | válido sin número de puerto |
| `ipv6` | válido para direcciones IPv4 y sin número de puerto |
| `igmp` | válido para direcciones IPv4 y sin número de puerto |

Si el tráfico no va destinado al propio *host*, sino que debe enrutarse o reenviarse a través del *firewall*, hay que escribir la palabra clave `route` antes de la regla. Las reglas de enrutamiento se diferencian bastante de la sintaxis de PF, porque tienen en cuenta las convenciones de la cadena FORWARD de netfilter. Por ejemplo:

```bash
ufw route allow in on eth1 out on eth2
```

Esto permite que atraviese el *firewall* todo el tráfico que entra por `eth1` y se enruta hacia `eth2`.

```bash
ufw route allow in on eth0 out on eth1 to 12.34.45.67 port 80 proto tcp
```

Esta regla permite que los paquetes que entran por `eth0` atraviesen el *firewall* y salgan por `eth1` hacia el puerto TCP 80 de 12.34.45.67.

Además de las reglas y la política de enrutamiento, también debe configurar el reenvío IP (*IP forwarding*). Puede hacerlo con estas líneas en `/etc/ufw/sysctl.conf`:

```text
net/ipv4/ip_forward=1
net/ipv6/conf/default/forwarding=1
net/ipv6/conf/all/forwarding=1
```

y reiniciando después el *firewall*:

```bash
ufw disable
ufw enable
```

Tenga en cuenta que la configuración de parámetros del *kernel* depende del sistema operativo y que los ajustes *sysctl* de `ufw` pueden quedar anulados. Consulte la página de manual de `sysctl` para más detalles.

`ufw` admite la limitación de la tasa de conexiones, útil para protegerse de ataques de fuerza bruta contra el inicio de sesión. Con una regla `limit`, `ufw` normalmente permite la conexión, pero la deniega si una dirección IP intenta iniciar 6 o más conexiones en 30 segundos. Consulte <http://www.debian-administration.org/articles/187> para más detalles. El uso típico es:

```bash
ufw limit ssh/tcp
```

A veces conviene que el emisor sepa que se le deniega el tráfico, en lugar de simplemente ignorarlo. En esos casos, use `reject` en lugar de `deny`. Por ejemplo:

```bash
ufw reject auth
```

De forma predeterminada, `ufw` aplica las reglas a todas las interfaces disponibles. Para limitarlas, especifique `DIRECTION on INTERFACE`, donde `DIRECTION` es `in` u `out` (no se admiten alias de interfaz). Por ejemplo, para permitir todas las conexiones HTTP entrantes nuevas en `eth0`, use:

```bash
ufw allow in on eth0 to any port 80 proto tcp
```

Para eliminar una regla, basta con anteponer `delete` a la regla original, con o sin su comentario. Por ejemplo, si la regla original era:

```bash
ufw deny 80/tcp
```

use esto para eliminarla:

```bash
ufw delete deny 80/tcp
```

También puede indicar la regla por su número (`NUM`), tal como aparece en la salida de `status numbered`. Por ejemplo, para eliminar la regla número `3`, use:

```bash
ufw delete 3
```

Si tiene IPv6 habilitado y elimina una regla genérica que se aplica tanto a IPv4 como a IPv6 (por ejemplo, `ufw allow 22/tcp`), al eliminarla por número solo se borra la regla indicada. Para eliminar ambas con un solo comando, anteponga `delete` a la regla original.

Para insertar una regla, escríbala de la forma habitual, pero anteponga el número de regla en el que se insertará. Por ejemplo, si tiene cuatro reglas y quiere insertar una nueva como regla número tres, use:

```bash
ufw insert 3 deny to any port 22 from 10.0.0.135 proto tcp
```

Del mismo modo, para añadir una regla antes que todas las demás del mismo tipo de IP, use `prepend`:

```bash
ufw prepend deny from 1.2.3.4
```

Esto es especialmente útil para *firewalls* dinámicos, como los de un IPS. Es importante saber que, si la regla especificada es IPv4, se coloca antes que todas las demás reglas IPv4. Si es IPv6, se coloca antes que todas las reglas IPv6.

Para ver una lista numerada de las reglas, use:

```bash
ufw status numbered
```

`ufw` admite el registro por regla. De forma predeterminada, no se registra nada cuando un paquete coincide con una regla. Si se especifica `log`, se registran todas las conexiones nuevas que coincidan con la regla; con `log-all`, se registran todos los paquetes que coincidan. Por ejemplo, para permitir y registrar todas las conexiones SSH nuevas, use:

```bash
ufw allow log 22/tcp
```

Consulte «Registro» para más información.

## EJEMPLOS

Denegar todo el acceso al puerto 53:

```bash
ufw deny 53
```

Permitir todo el acceso al puerto TCP 80:

```bash
ufw allow 80/tcp
```

Permitir todo el acceso desde las redes RFC1918 a este *host*:

```bash
ufw allow from 10.0.0.0/8
ufw allow from 172.16.0.0/12
ufw allow from 192.168.0.0/16
```

Denegar el acceso al puerto UDP 514 desde el *host* 1.2.3.4:

```bash
ufw deny proto udp from 1.2.3.4 to any port 514
```

Permitir el acceso por UDP al puerto 5469 de 1.2.3.4 desde el puerto 5469 de 1.2.3.5:

```bash
ufw allow proto udp from 1.2.3.5 port 5469 to 1.2.3.4 port 5469
```

## GESTIÓN REMOTA

Al ejecutar `ufw enable` o iniciar `ufw` con su *script* de inicio, `ufw` vacía sus cadenas. Esto es necesario para que `ufw` mantenga un estado coherente, pero puede cortar conexiones existentes (por ejemplo, SSH). `ufw` permite añadir reglas antes de habilitar el *firewall*, así que los administradores pueden ejecutar:

```bash
ufw allow proto tcp from any to any port 22
```

antes de `ufw enable`. Las reglas se vaciarán igualmente, pero el puerto SSH quedará abierto después de habilitar el *firewall*. Tenga en cuenta que, una vez habilitado, `ufw` no vacía las cadenas al añadir o eliminar reglas (aunque sí al modificar una regla o cambiar la política predeterminada). De forma predeterminada, `ufw` pide confirmación al habilitar el *firewall* si se ejecuta a través de SSH. Se puede evitar con `ufw --force enable`.

## INTEGRACIÓN CON APLICACIONES

`ufw` se integra con las aplicaciones leyendo los perfiles situados en `/etc/ufw/applications.d`. Para listar los nombres de los perfiles que conoce `ufw`, use:

```bash
ufw app list
```

Los usuarios pueden indicar el nombre de una aplicación al añadir una regla (entre comillas si el nombre del perfil contiene espacios). Por ejemplo, con la sintaxis simple:

```bash
ufw allow <name>
```

O con la sintaxis extendida:

```bash
ufw allow from 192.168.0.0/16 to any app <name>
```

No debe especificar el protocolo con ninguna de las dos sintaxis y, con la extendida, debe usar `app` en lugar de la cláusula `port`.

Los detalles del perfil de *firewall* de una aplicación se pueden ver con:

```bash
ufw app info <name>
```

donde `<name>` es una de las aplicaciones que muestra el comando `app list`. También se puede indicar `all` para ver los perfiles de todas las aplicaciones conocidas.

La sintaxis de los perfiles de aplicación es un formato .INI sencillo:

```ini
[<name>]
title=<title>
description=<description>
ports=<ports>
```

El campo `ports` puede contener una lista de puertos/protocolos separados por `|`, donde el protocolo es opcional. También se puede usar una lista separada por comas o un rango (especificado como `start:end`) para indicar varios puertos; en ese caso, el protocolo es obligatorio. Por ejemplo:

```ini
[SomeService]
title=Some title
description=Some description
ports=12/udp|34|56,78:90/tcp
```

En este ejemplo, `SomeService` se puede usar en reglas `app` y especifica el puerto UDP 12, el puerto 34 de TCP y UDP, y los puertos TCP 56 y del 78 al 90 (`78-90`), ambos incluidos.

Después de crear o editar un perfil de aplicación, los usuarios pueden ejecutar:

```bash
ufw app update <name>
```

Este comando actualiza automáticamente el *firewall* con la información del perfil. Si se especifica `all` como nombre, se actualizan todos los perfiles. Para actualizar un perfil y añadir automáticamente una regla nueva al *firewall*, los usuarios pueden ejecutar:

```bash
ufw app update --add-new <name>
```

El comportamiento del comando `update --add-new` se configura con:

```bash
ufw app default <policy>
```

La política de aplicación predeterminada es `skip`, que significa que `update --add-new` no hace nada. Los usuarios también pueden especificar la política `allow` o `deny` para que `update --add-new` actualice automáticamente el *firewall*.

> [!warning] Advertencia
> Usar `allow` como política predeterminada de los perfiles de aplicación puede ser un riesgo de seguridad. Piense bien en las consecuencias antes de hacerlo.

## REGISTRO (LOGGING)

`ufw` admite varios niveles de registro. Si no se especifica ninguno, usa `low`. Los usuarios pueden especificar un nivel con:

```bash
ufw logging LEVEL
```

`LEVEL` puede ser `off`, `low`, `medium`, `high` o `full`. Los niveles se definen así:

| Nivel | Qué registra |
| --- | --- |
| `off` | desactiva el registro gestionado por `ufw` |
| `low` | todos los paquetes bloqueados que no coinciden con la política definida (con limitación de tasa) y los paquetes que coinciden con reglas con registro |
| `medium` | lo mismo que `low`, más todos los paquetes permitidos que no coinciden con la política definida, todos los paquetes INVALID y todas las conexiones nuevas. Todo con limitación de tasa. |
| `high` | lo mismo que `medium` (sin limitación de tasa), más todos los paquetes con limitación de tasa |
| `full` | lo mismo que `high`, sin limitación de tasa |

Los niveles superiores a `medium` generan muchos registros y pueden llenar el disco rápidamente. El nivel `medium` puede generar muchos registros en un sistema con mucha actividad.

Especificar `on` simplemente activa el registro con el nivel `low` si no estaba activado.

## INFORMES

Se admiten los siguientes informes. Todos se basan en el sistema en funcionamiento y, excepto `listening`, están en el formato en bruto de `iptables`:

- `raw`
- `builtins`
- `before-rules`
- `user-rules`
- `after-rules`
- `logging-rules`
- `listening`
- `added`

El informe `raw` muestra el *firewall* completo, mientras que los demás muestran una parte de su contenido.

El informe `listening` muestra los puertos del sistema que están en estado de escucha en TCP y en estado abierto en UDP, junto con la dirección de la interfaz y el ejecutable que escucha en el puerto. Se usa un `*` en lugar de la dirección de la interfaz cuando el ejecutable está asociado a todas las interfaces en ese puerto. A continuación aparece una lista de las reglas que pueden afectar a las conexiones en ese puerto. Las reglas se muestran en el orden en que las evalúa el *kernel*, y se aplica la primera que coincide. Tenga en cuenta que no se muestra la política predeterminada, y que `tcp6` y `udp6` solo aparecen si IPV6 está habilitado.

El informe `added` muestra la lista de reglas tal como se añadieron en la línea de comandos. No muestra el estado del *firewall* en ejecución (para eso, use `ufw status`). Como `ufw` normaliza las reglas, pueden tener un aspecto distinto del original. Además, `ufw` no guarda el orden de los comandos, así que usa un orden equivalente, en el que las reglas exclusivas de IPv6 aparecen después de las demás.

## NOTAS

Al instalarse, `ufw` está deshabilitado, con la política predeterminada `deny` para el tráfico entrante, `deny` para el reenvío y `allow` para el saliente, y con seguimiento de estado de las conexiones NEW entrantes y reenviadas. Además, se establece un conjunto de reglas predeterminado que hace lo siguiente:

- DROP de los paquetes con cabeceras RH0
- DROP de los paquetes INVALID
- ACCEPT de ciertos paquetes ICMP (INPUT y FORWARD): `destination-unreachable`, `source-quench`, `time-exceeded`, `parameter-problem` y `echo-request` en IPv4; `destination-unreachable`, `packet-too-big`, `time-exceeded`, `parameter-problem` y `echo-request` en IPv6
- ACCEPT de los paquetes ICMPv6 de autoconfiguración sin estado (INPUT)
- ACCEPT de las respuestas de *ping* desde direcciones IPv6 locales del enlace (ffe8::/10) (INPUT)
- ACCEPT del tráfico de cliente DHCP (INPUT)
- DROP del tráfico no local (INPUT)
- ACCEPT de mDNS (zeroconf/bonjour/avahi, 224.0.0.251 en IPv4 y ff02::fb en IPv6) para el descubrimiento de servicios (INPUT)
- ACCEPT de UPnP (239.255.255.250 en IPv4 y ff02::f en IPv6) para el descubrimiento de servicios (INPUT)

> [!note] Nota de traducción
> El original dice `ffe8::/10`. Parece una errata: las direcciones IPv6 locales del enlace son `fe80::/10`.

El orden de las reglas es importante y se aplica la primera que coincide. Por eso, al añadir reglas, ponga primero las más específicas y después las más generales.

`ufw` no pretende ofrecer toda la funcionalidad de un *firewall* mediante su interfaz de comandos, sino una forma fácil de añadir o eliminar reglas sencillas.

El comando `status` muestra información básica sobre el estado del *firewall* y las reglas gestionadas con el comando `ufw`. No muestra las reglas de los archivos de `/etc/ufw`. Para ver el estado completo, los usuarios pueden ejecutar `ufw show raw`, que muestra las tablas `filter`, `nat`, `mangle` y `raw` usando:

```bash
iptables -n -L -v -x -t <table>
ip6tables -n -L -v -x -t <table>
```

Consulte la documentación de `iptables` e `ip6tables` para más detalles.

Si la política predeterminada es REJECT, `ufw` puede interferir con reglas añadidas fuera de su propio marco. Consulte el README para más detalles.

IPV6 está permitido de forma predeterminada. Para cambiar este comportamiento y aceptar solo el tráfico IPv6 de la interfaz de *loopback*, establezca `IPV6` en `no` en `/etc/default/ufw` y recargue `ufw`. Con IPv6 habilitado, puede especificar reglas de la misma forma que con IPv4, y se mostrarán con `ufw status`. Las reglas que coinciden con direcciones IPv4 e IPv6 se aplican a ambas versiones. Por ejemplo, con IPv6 habilitado, la siguiente regla permite el acceso al puerto 22 tanto para el tráfico IPv4 como para el IPv6:

```bash
ufw allow 22
```

Los túneles IPv6 sobre IPv4 y 6to4 se admiten mediante el protocolo `ipv6` (`41`), que solo se puede usar con la sintaxis completa. Por ejemplo:

```bash
ufw allow to 10.0.0.1 proto ipv6
ufw allow to 10.0.0.1 from 10.4.0.0/16 proto ipv6
```

IPSec se admite mediante los protocolos `esp` (`50`) y `ah` (`51`), que solo se pueden usar con la sintaxis completa. Por ejemplo:

```bash
ufw allow to 10.0.0.1 proto esp
ufw allow to 10.0.0.1 from 10.4.0.0/16 proto esp
ufw allow to 10.0.0.1 proto ah
ufw allow to 10.0.0.1 from 10.4.0.0/16 proto ah
```

*keepalived* se admite mediante el protocolo `vrrp` (`112`), que solo se puede usar con la sintaxis completa. Por ejemplo:

```bash
ufw allow to 224.0.0.0/24 from 10.0.0.1 proto vrrp
```

Además de la interfaz de línea de comandos, `ufw` ofrece un marco (*framework*) que permite a los administradores modificar el comportamiento predeterminado y aprovechar todo netfilter. Consulte la página de manual `ufw-framework` para más información.

## VÉASE TAMBIÉN

`ufw-framework(8)`, `iptables(8)`, `ip6tables(8)`, `iptables-restore(8)`, `ip6tables-restore(8)`, `sysctl(8)`, `sysctl.conf(5)`

## AUTOR

`ufw` es Copyright 2008-2023, Canonical Ltd.

---

[← sudo(8)](sudo-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [useradd(8) →](useradd-8.md)
