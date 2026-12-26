---
title: "apt(8)"
description: "Interfaz de línea de comandos"
pagina: "apt(8)"
seccion: 8
paquete: "apt"
version: "2.8.4ubuntu0.1"
traducido: "2026-12-25"
estado: "al día"
language: es
type: reference
tags:
  - linux
  - manual
  - man
  - man8
  - apt
---

# APT(8) — apt

[Sección 8](index.md) | [Índice General](../index.md) | [ip(8) →](ip-8.md)

## NOMBRE

`apt` — Interfaz de línea de comandos

## SINOPSIS

```text
apt [-h] [-o=config_string] [-c=config_file] [-t=target_release] [-a=architecture]
    {list | search | show | update |
     install pkg [{=pkg_version_number | /target_release}]... | remove pkg... |
     upgrade | full-upgrade | edit-sources | {-v | --version} | {-h | --help}}
```

## DESCRIPCIÓN

`apt` ofrece una interfaz de línea de comandos de alto nivel para el sistema de gestión de paquetes. Está pensada como interfaz para el usuario final y activa de forma predeterminada algunas opciones más adecuadas para el uso interactivo que las herramientas APT más especializadas, como `apt-get(8)` y `apt-cache(8)`.

Igual que el propio `apt`, su página de manual está pensada para el usuario final. Por eso solo menciona los comandos y opciones más usados, en parte para no duplicar información en varios sitios y en parte para no abrumar al lector con una avalancha de opciones y detalles.

### `update` (`apt-get(8)`)

`update` sirve para descargar la información de los paquetes desde todas las fuentes configuradas. Otros comandos trabajan con esos datos, por ejemplo para actualizar paquetes, o para buscar y mostrar detalles de todos los paquetes disponibles para instalar.

### `upgrade` (`apt-get(8)`)

`upgrade` sirve para instalar las actualizaciones disponibles de todos los paquetes instalados actualmente en el sistema, desde las fuentes configuradas en `sources.list(5)`. Se instalan paquetes nuevos si hacen falta para satisfacer dependencias, pero nunca se eliminan paquetes existentes. Si la actualización de un paquete exige eliminar un paquete instalado, esa actualización no se realiza.

Si se indica un paquete como argumento, se instala antes de la actualización.

### `full-upgrade` (`apt-get(8)`)

`full-upgrade` hace lo mismo que `upgrade`, pero elimina paquetes instalados si es necesario para actualizar el sistema en su conjunto.

Si se indica un paquete como argumento, se instala antes de la actualización.

### `install`, `reinstall`, `remove`, `purge` (`apt-get(8)`)

Realiza la acción solicitada sobre uno o más paquetes especificados mediante `regex(7)`, `glob(7)` o coincidencia exacta. La acción se puede cambiar para paquetes concretos: añada un signo más (`+`) al nombre del paquete para instalarlo, o un signo menos (`-`) para eliminarlo.

Se puede elegir la versión de un paquete que se va a instalar escribiendo, después del nombre, un signo igual (`=`) y la versión. También se puede elegir la versión de una distribución concreta escribiendo, después del nombre, una barra (`/`) y el nombre en clave (`bookworm`, `trixie`, `sid`, etc.) o el nombre de la *suite* (`stable`, `testing`, `unstable`). En ese caso también se eligen las versiones de esa distribución para las dependencias del paquete, si hace falta para satisfacer la solicitud.

Al eliminar un paquete se borran todos sus datos empaquetados, pero normalmente se conservan los archivos de configuración del usuario (modificados), que suelen ser pequeños, por si la eliminación fue un accidente. En ese caso, basta con volver a solicitar la instalación del paquete eliminado por error para que funcione como antes. Por otro lado, puede deshacerse de esos restos con `purge`, incluso en paquetes ya eliminados. Tenga en cuenta que esto no afecta a los datos ni a la configuración guardados en su directorio personal.

### `autoremove` (`apt-get(8)`)

`autoremove` sirve para eliminar paquetes que se instalaron automáticamente para satisfacer dependencias de otros paquetes y que ya no son necesarios, porque las dependencias cambiaron o porque entretanto se eliminaron los paquetes que los necesitaban.

Compruebe que la lista no incluya aplicaciones a las que se haya aficionado, aunque en su día se instalaran solo como dependencia de otro paquete. Puede marcar un paquete como instalado manualmente con `apt-mark(8)`. Los paquetes que haya instalado explícitamente con `install` nunca se proponen para la eliminación automática.

### `satisfy` (`apt-get(8)`)

`satisfy` satisface cadenas de dependencias como las que se usan en `Build-Depends`. También gestiona conflictos si se antepone `Conflicts: ` a un argumento.

Ejemplo:

```bash
apt satisfy "foo, bar (>= 1.0)" "Conflicts: baz, fuzz"
```

### `search` (`apt-cache(8)`)

`search` permite buscar los términos `regex(7)` indicados en la lista de paquetes disponibles y mostrar las coincidencias. Es útil, por ejemplo, si busca paquetes con una función concreta. Si busca el paquete que incluye un archivo determinado, pruebe `apt-file(1)`.

### `show` (`apt-cache(8)`)

Muestra información sobre los paquetes indicados: dependencias, tamaño de instalación y de descarga, fuentes en las que está disponible, descripción del contenido y mucho más. Puede ser útil consultar esta información antes de permitir que `apt(8)` elimine un paquete o al buscar paquetes nuevos para instalar.

### `list`

`list` se parece a `dpkg-query --list` en que puede mostrar una lista de paquetes que cumplen ciertos criterios. Admite patrones `glob(7)` para los nombres de paquetes, `apt-patterns(7)` y opciones para listar las versiones instaladas (`--installed`), actualizables (`--upgradeable`) o todas las disponibles (`--all-versions`).

### `edit-sources` (en desarrollo)

`edit-sources` le permite editar los archivos `sources.list(5)` en su editor de texto preferido y además hace comprobaciones básicas de validez.

### `showsrc`, `depends`, `rdepends`, `policy` (resumidos en `apt-cache(8)`)

*(Sin descripción propia en el original).*

### `source`, `build-dep`, `download`, `changelog`, `clean`, `distclean`, `autoclean` (resumidos en `apt-get(8)`)

*(Sin descripción propia en el original).*

## USO EN SCRIPTS Y DIFERENCIAS CON OTRAS HERRAMIENTAS APT

La línea de comandos de `apt(8)` está diseñada como herramienta para el usuario final y su comportamiento puede cambiar entre versiones. Aunque intenta no romper la compatibilidad, tampoco la garantiza si un cambio parece beneficioso para el uso interactivo.

Todas las funciones de `apt(8)` están disponibles también en herramientas APT específicas, como `apt-get(8)` y `apt-cache(8)`. `apt(8)` solo cambia el valor predeterminado de algunas opciones (véase `apt.conf(5)` y, en concreto, el ámbito `Binary`). Por eso, en sus *scripts* es preferible usar esos comandos (quizá con algunas opciones adicionales activadas), ya que mantienen la compatibilidad todo lo posible.

## VÉASE TAMBIÉN

`apt-get(8)`, `apt-cache(8)`, `sources.list(5)`, `apt.conf(5)`, `apt-config(8)`, `apt-patterns(7)`, la guía del usuario de APT en `/usr/share/doc/apt-doc/`, `apt_preferences(5)`, el *APT Howto*.

## DIAGNÓSTICOS

`apt` devuelve cero si todo va bien y el decimal 100 en caso de error.

## ERRORES

Página de errores de APT[^1]. Si quiere informar de un error en APT, consulte `/usr/share/doc/debian/bug-reporting.txt` o el comando `reportbug(1)`.

## AUTOR

Equipo de APT

## NOTAS

[^1]: Página de errores de APT: <https://bugs.debian.org/src:apt>

---

[Sección 8](index.md) | [Índice General](../index.md) | [ip(8) →](ip-8.md)
