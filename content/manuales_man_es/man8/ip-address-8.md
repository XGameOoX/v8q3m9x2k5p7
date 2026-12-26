---
title: "ip-address(8)"
description: "Gestión de direcciones de protocolo"
pagina: "ip-address(8)"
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
  - ip-address
---

# IP-ADDRESS(8) — ip-address

[← ip(8)](ip-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [lsblk(8) →](lsblk-8.md)

## NOMBRE

`ip-address` — Gestión de direcciones de protocolo

## SINOPSIS

```text
ip [ OPTIONS ] address  { COMMAND | help }

ip address { add | change | replace } IFADDR dev IFNAME [ LIFETIME ] [ CONFFLAG-LIST ]

ip address del IFADDR dev IFNAME [ mngtmpaddr ]

ip address { save | flush } [ dev IFNAME ] [ scope SCOPE-ID ] [ metric METRIC ] [ to PREFIX ]
        [ FLAG-LIST ] [ label PATTERN ] [ up ]

ip address [ show [ dev IFNAME ] [ scope SCOPE-ID ] [ to PREFIX ] [ FLAG-LIST ]
        [ label PATTERN ] [ master DEVICE ] [ type TYPE ] [ vrf NAME ] [ up ] [ nomaster ] ]

ip address { showdump | restore }

IFADDR := PREFIX | ADDR peer PREFIX [ broadcast ADDR ] [ anycast ADDR ] [ label LABEL ]
        [ scope SCOPE-ID ]

SCOPE-ID := [ host | link | global | NUMBER ]

FLAG-LIST := [ FLAG-LIST ] FLAG

FLAG := [ [-]permanent | [-]dynamic | [-]secondary | [-]primary | [-]tentative |
        [-]deprecated | [-]dadfailed | [-]temporary | CONFFLAG-LIST ]

CONFFLAG-LIST := [ CONFFLAG-LIST ] CONFFLAG

CONFFLAG := [ home | mngtmpaddr | nodad | optimistic | noprefixroute | autojoin ]

LIFETIME := [ valid_lft LFT ] [ preferred_lft LFT ]

LFT := [ forever | SECONDS ]

TYPE := [ bridge | bridge_slave | bond | bond_slave | can | dummy | hsr | ifb | ipoib |
        macvlan | macvtap | vcan | veth | vlan | vxlan | ip6tnl | ipip | sit | gre | gretap |
        erspan | ip6gre | ip6gretap | ip6erspan | vti | vrf | nlmon | ipvlan | lowpan |
        geneve | macsec ]
```

## DESCRIPCIÓN

Una `address` es una dirección de protocolo (IPv4 o IPv6) asociada a un dispositivo de red. Cada dispositivo debe tener al menos una dirección para usar el protocolo correspondiente. Un mismo dispositivo puede tener varias direcciones. No se hace distinción entre ellas, así que el término *alias* no es del todo adecuado y no se usa en este documento.

El comando `ip address` muestra las direcciones y sus propiedades, añade direcciones nuevas y elimina las antiguas.

### `ip address add`: añadir una dirección de protocolo

#### `dev IFNAME`

El nombre del dispositivo al que se añade la dirección.

#### `local ADDRESS` (predeterminado)

La dirección de la interfaz. Su formato depende del protocolo: en IP son cuatro números separados por puntos, y en IPv6 es una secuencia de grupos hexadecimales de 16 bits separados por dos puntos. `ADDRESS` puede ir seguida de una barra y un número decimal que indica la longitud del prefijo de red.

#### `peer ADDRESS`

La dirección del extremo remoto en las interfaces punto a punto. También aquí `ADDRESS` puede ir seguida de una barra y un número decimal que indica la longitud del prefijo de red. Si se especifica una dirección `peer`, la dirección local no puede tener longitud de prefijo. El prefijo de red se asocia al extremo remoto, no a la dirección local.

#### `broadcast ADDRESS`

La dirección de *broadcast* de la interfaz.

Se pueden usar los símbolos especiales `+` y `-` en lugar de la dirección de *broadcast*. En ese caso, la dirección se obtiene poniendo a uno (`+`) o a cero (`-`) los bits de *host* del prefijo de la interfaz.

#### `label LABEL`

Cada dirección se puede marcar con una etiqueta de texto. La longitud total máxima de la etiqueta es de 15 caracteres.

#### `scope SCOPE_VALUE`

El ámbito en el que esta dirección es válida. Los ámbitos disponibles se enumeran en el archivo `/etc/iproute2/rt_scopes`. Los valores predefinidos son:

| Ámbito | Significado |
| --- | --- |
| `global` | la dirección es válida globalmente |
| `site` | (solo IPv6, obsoleto) la dirección es local del sitio, es decir, válida dentro de este sitio |
| `link` | la dirección es local del enlace, es decir, válida solo en este dispositivo |
| `host` | la dirección es válida solo dentro de este *host* |

#### `metric NUMBER`

Prioridad de la ruta de prefijo asociada a la dirección.

#### `valid_lft LFT`

El tiempo de vida válido de esta dirección; véase la sección 5.5.4 de RFC 4862. Cuando vence, el *kernel* elimina la dirección. El valor predeterminado es `forever` (para siempre).

#### `preferred_lft LFT`

El tiempo de vida preferido de esta dirección; véase la sección 5.5.4 de RFC 4862. Cuando vence, la dirección deja de usarse para nuevas conexiones salientes. El valor predeterminado es `forever` (para siempre).

#### `home`

(Solo IPv6) Designa esta dirección como *home address*, según se define en RFC 6275.

#### `mngtmpaddr`

(Solo IPv6) Hace que el *kernel* gestione direcciones temporales creadas a partir de esta, usada como plantilla, para las *Privacy Extensions* (RFC3041). Para que se active, el ajuste de *sysctl* `use_tempaddr` debe tener un valor mayor que cero. La dirección indicada debe tener una longitud de prefijo de 64. Este indicador permite usar las extensiones de privacidad en una red configurada a mano, como si la autoconfiguración sin estado estuviera activa.

#### `nodad`

(Solo IPv6) No realiza la detección de direcciones duplicadas (*Duplicate Address Detection*, RFC 4862) al añadir esta dirección.

#### `optimistic`

(Solo IPv6) Al realizar la detección de direcciones duplicadas, usa la variante optimista de RFC 4429.

#### `noprefixroute`

No crea automáticamente una ruta para el prefijo de red de la dirección añadida, ni busca una para eliminarla al quitar la dirección. Si se modifica una dirección para añadir este indicador, se elimina la ruta de prefijo añadida automáticamente. Si se modifica para quitarlo, la ruta de prefijo se crea automáticamente.

#### `autojoin`

Unirse a grupos *multicast* a nivel Ethernet con el comando `ip maddr` no funciona si se está conectado a un *switch* Ethernet que hace *IGMP snooping*. El *switch* no replicaría los paquetes *multicast* en los puertos que no hayan enviado informes IGMP para esas direcciones.

Las interfaces VXLAN de Linux creadas con `ip link add vxlan` tienen la opción `group`, que les permite hacer la unión necesaria.

El indicador `autojoin`, al añadir una dirección *multicast*, habilita una función similar para las interfaces VXLAN de Openvswitch y para otros mecanismos de túnel que necesitan recibir tráfico *multicast*.

### `ip address delete`: eliminar una dirección de protocolo

Los argumentos coinciden con los de `ip addr add`. El nombre del dispositivo es obligatorio; los demás son opcionales. Si no se indica ningún argumento, se elimina la primera dirección.

### `ip address show`: consultar las direcciones de protocolo

#### `dev IFNAME` (predeterminado, con `show`)

Nombre del dispositivo.

#### `scope SCOPE_VAL`

Lista solo las direcciones con este ámbito.

#### `to PREFIX`

Lista solo las direcciones que coinciden con este prefijo.

#### `label PATTERN`

Lista solo las direcciones cuya etiqueta coincide con `PATTERN`, un patrón con el estilo habitual de la *shell*.

#### `master DEVICE`

Lista solo las interfaces subordinadas a este dispositivo maestro.

#### `vrf NAME`

Lista solo las interfaces subordinadas a este VRF.

#### `type TYPE`

Lista solo las interfaces del tipo indicado.

Tenga en cuenta que el nombre del tipo no se comprueba contra la lista de tipos admitidos, sino que se envía tal cual al *kernel*. Después se usa para filtrar la lista de interfaces devuelta, comparándolo con el atributo correspondiente, por si el *kernel* no la filtró ya. Por tanto, se acepta cualquier cadena, pero la salida puede quedar vacía.

#### `up`

Lista solo las interfaces en funcionamiento.

#### `nomaster`

Lista solo las interfaces sin dispositivo maestro.

#### `dynamic` y `permanent`

(Solo IPv6) Lista solo las direcciones instaladas por la configuración de direcciones sin estado, o solo las permanentes (no dinámicas). Estos dos indicadores son inversos: `-dynamic` equivale a `permanent` y `-permanent` equivale a `dynamic`.

#### `tentative`

(Solo IPv6) Lista solo las direcciones que todavía no han superado la detección de direcciones duplicadas.

#### `-tentative`

(Solo IPv6) Lista solo las direcciones que no están actualmente en proceso de detección de direcciones duplicadas.

#### `deprecated`

(Solo IPv6) Lista solo las direcciones obsoletas (*deprecated*).

#### `-deprecated`

(Solo IPv6) Lista solo las direcciones que no están obsoletas.

#### `dadfailed`

(Solo IPv6) Lista solo las direcciones que no superaron la detección de direcciones duplicadas.

#### `-dadfailed`

(Solo IPv6) Lista solo las direcciones en las que no ha fallado la detección de direcciones duplicadas.

#### `temporary` o `secondary`

Lista solo las direcciones IPv6 temporales o las IPv4 secundarias. El *kernel* de Linux usa un único bit para ambas, así que en realidad son alias, aunque su significado depende de la familia de direcciones.

#### `-temporary` o `-secondary`

Estos indicadores son alias de `primary`.

#### `primary`

Lista solo las direcciones primarias; en IPv6 excluye las temporales. Este indicador es el inverso de `temporary` y `secondary`.

#### `-primary`

Es un alias de `temporary` o `secondary`.

### `ip address flush`: vaciar las direcciones de protocolo

Este comando elimina todas las direcciones de protocolo que cumplen ciertos criterios.

Tiene los mismos argumentos que `show`, excepto los selectores `type` y `master`, que no se admiten. Otra diferencia es que no se ejecuta si no se indica ningún argumento.

> [!warning] Advertencia
> Este comando y los demás comandos `flush` son implacables: eliminan sin contemplaciones todas las direcciones.

Con la opción `-statistics`, el comando da más detalles: muestra el número de direcciones eliminadas y el número de pasadas realizadas para vaciar la lista. Si la opción se indica dos veces, `ip address flush` también vuelca todas las direcciones eliminadas con el formato descrito en la subsección anterior.

## EJEMPLOS

| Comando | Qué hace |
| --- | --- |
| `ip address show` | Muestra las direcciones IPv4 e IPv6 asignadas a todas las interfaces de red. Se puede omitir el subcomando `show`. |
| `ip address show up` | Igual que el anterior, pero solo muestra las direcciones asignadas a interfaces de red activas. |
| `ip address show dev eth0` | Muestra las direcciones IPv4 e IPv6 asignadas a la interfaz de red `eth0`. |
| `ip address add 2001:0db8:85a3::0370:7334/64 dev eth1` | Añade una dirección IPv6 a la interfaz de red `eth1`. |
| `ip address delete 2001:0db8:85a3::0370:7334/64 dev eth1` | Elimina la dirección IPv6 añadida antes. |
| `ip address flush dev eth4 scope global` | Elimina todas las direcciones IPv4 e IPv6 globales del dispositivo `eth4`. Sin `scope global`, eliminaría todas las direcciones, incluidas las IPv6 locales del enlace. |

## VÉASE TAMBIÉN

[ip(8)](ip-8.md)

## AUTOR

Página de manual original de Michail Litvak <mci@owl.openwall.com>

---

[← ip(8)](ip-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [lsblk(8) →](lsblk-8.md)
