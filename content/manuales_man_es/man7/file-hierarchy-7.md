---
title: "file-hierarchy(7)"
description: "Descripción general de la jerarquía del sistema de archivos"
pagina: "file-hierarchy(7)"
seccion: 7
paquete: "systemd"
version: "255.4-1ubuntu8.19"
traducido: "2026-12-25"
estado: "al día"
language: es
type: reference
tags:
  - linux
  - manual
  - man
  - man7
  - file-hierarchy
---

# FILE-HIERARCHY(7) — file-hierarchy

[Sección 7](index.md) | [Índice General](../index.md)

## NOMBRE

`file-hierarchy` — Descripción general de la jerarquía del sistema de archivos

## DESCRIPCIÓN

Los sistemas operativos que utilizan el administrador de sistema y servicios `systemd(1)` se organizan según una jerarquía del sistema de archivos inspirada en UNIX; más específicamente, la jerarquía descrita en la especificación [File System Hierarchy][1] y en `hier(7)`, con diversas extensiones documentadas parcialmente en la [XDG Base Directory Specification][2] y en [XDG User Directories][3]. Esta página del manual describe un subconjunto más generalizado, aunque minimalista y modernizado, de dichas especificaciones, que define de forma más estricta las sugerencias y restricciones que `systemd` establece sobre la jerarquía del sistema de archivos.

Muchas de las rutas descritas aquí pueden consultarse con la herramienta `systemd-path(1)`.

## ESTRUCTURA GENERAL

### `/`

La raíz del sistema de archivos. Por lo general tiene permisos de escritura, pero esto no es obligatorio. Posiblemente sea un sistema de archivos temporal (`tmpfs`). No se comparte con otros *hosts* (a menos que sea de solo lectura).

*Añadido en la versión 215.*

### `/boot/`

La partición de arranque (*boot partition*) utilizada para iniciar el sistema. En sistemas EFI, es posible que se trate de la *EFI System Partition (ESP)*; véase también `systemd-gpt-auto-generator(8)`. Este directorio suele ser estrictamente local al *host* y debe considerarse de solo lectura, excepto cuando se instala un nuevo *kernel* o *boot loader* (cargador de arranque). Este directorio solo existe en sistemas que se ejecutan en hardware físico o emulado que requiere *boot loaders*.

*Añadido en la versión 215.*

### `/efi/`

Si la partición de arranque `/boot/` se mantiene separada de la *EFI System Partition (ESP)*, esta última se monta aquí. Las herramientas que necesiten operar sobre la partición del sistema EFI deben buscarla primero en este punto de montaje (*mount point*) y, en caso de no estar disponible, recurrir a `/boot/` si la primera no cumple los requisitos (por ejemplo, si no es un punto de montaje o no tiene el tipo de sistema de archivos correcto `MSDOS_SUPER_MAGIC`).

*Añadido en la versión 239.*

### `/etc/`

Configuración específica del sistema. Este directorio puede o no ser de solo lectura. Con frecuencia, viene precargado con archivos de configuración proporcionados por el fabricante (*vendor*), pero las aplicaciones no deben asumir que esté completamente poblado —ni poblado en absoluto— y deben recurrir a valores predeterminados (*fallbacks*) si falta la configuración.

*Añadido en la versión 215.*

### `/home/`

La ubicación de los directorios personales (*home directories*) de los usuarios normales. Posiblemente esté compartida con otros sistemas y nunca es de solo lectura. Este directorio debe utilizarse únicamente para usuarios normales, nunca para usuarios del sistema. Este directorio —y posiblemente los directorios que contiene— podría estar disponible o ser escribible solo en una fase tardía del arranque o incluso únicamente tras la autenticación del usuario. Además, podría residir en sistemas de archivos de red con funcionalidad limitada; por lo tanto, las aplicaciones no deben asumir que la totalidad de la *API* de archivos está disponible en este directorio. En general, las aplicaciones no deben hacer referencia a este directorio directamente, sino mediante la variable de entorno `$HOME` de cada usuario o mediante el campo del directorio personal en la base de datos de usuarios.

*Añadido en la versión 215.*

### `/root/`

El directorio personal del usuario `root`. Se ubica fuera de `/home/` para garantizar que el usuario `root` pueda iniciar sesión incluso cuando `/home/` no esté disponible ni montado.

*Añadido en la versión 215.*

### `/srv/`

El lugar para almacenar el *payload* general de servidores, administrado por el administrador del sistema. No existen restricciones sobre cómo se organiza internamente este directorio. Por lo general es escribible y posiblemente se comparta entre sistemas. Este directorio podría estar disponible o ser escribible únicamente en una fase muy tardía durante el arranque.

*Añadido en la versión 215.*

### `/tmp/`

El lugar para archivos temporales pequeños. Este directorio suele montarse como una instancia de `tmpfs` y, por lo tanto, no debe utilizarse para archivos grandes (use `/var/tmp/` para archivos de mayor tamaño). Normalmente se vacía al arrancar el sistema. Asimismo, los archivos a los que no se accede durante cierto tiempo pueden eliminarse automáticamente.

Si las aplicaciones encuentran definida la variable de entorno `$TMPDIR`, deben utilizar el directorio especificado en ella en lugar de `/tmp/` (véanse `environ(7)` e [IEEE Std 1003.1][4] para más detalles).

Dado que `/tmp/` es accesible para otros usuarios del sistema, es esencial que los archivos y subdirectorios bajo este directorio se creen únicamente mediante `mkstemp(3)`, `mkdtemp(3)` y llamadas similares. Para más detalles, véase [Using /tmp/ and /var/tmp/ Safely][5].

*Añadido en la versión 215.*

## DATOS EN TIEMPO DE EJECUCIÓN (*RUNTIME DATA*)

### `/run/`

Un sistema de archivos `tmpfs` para que los paquetes del sistema almacenen datos en tiempo de ejecución (*runtime data*), archivos de *socket* y similares. Este directorio se vacía al arrancar y generalmente solo permite escritura a programas con privilegios. Siempre tiene permisos de escritura.

*Añadido en la versión 215.*

### `/run/log/`

Registros (*logs*) del sistema en tiempo de ejecución. Los componentes del sistema pueden colocar *logs* privados en este directorio. Siempre tiene permisos de escritura, incluso cuando `/var/log/` aún no esté accesible.

*Añadido en la versión 215.*

### `/run/user/`

Contiene directorios de tiempo de ejecución por usuario, cada uno montado habitualmente como una instancia individual de `tmpfs`. Siempre tiene permisos de escritura y se vacía en cada reinicio y cuando el usuario cierra sesión. El código de usuario no debe hacer referencia a este directorio directamente, sino mediante la variable de entorno `$XDG_RUNTIME_DIR`, tal como se documenta en la [XDG Base Directory Specification][2].

*Añadido en la versión 215.*

## RECURSOS DEL SISTEMA OPERATIVO PROPORCIONADOS POR EL FABRICANTE

### `/usr/`

Recursos del sistema operativo proporcionados por el fabricante (*vendor*). Por lo general es de solo lectura, aunque no es obligatorio. Posiblemente se comparta entre varios *hosts*. El administrador no debe modificar este directorio, salvo al instalar o desinstalar paquetes proporcionados por el fabricante.

*Añadido en la versión 215.*

### `/usr/bin/`

Binarios y ejecutables para comandos de usuario que deben aparecer en la ruta de búsqueda `$PATH`. Se recomienda no colocar en este directorio binarios que no sean útiles para invocarse desde una *shell* (como binarios de *daemons*); estos deben ubicarse en un subdirectorio de `/usr/lib/` en su lugar.

*Añadido en la versión 215.*

### `/usr/include/`

Archivos de cabecera de la *API* de C y C++ de las bibliotecas del sistema.

*Añadido en la versión 215.*

### `/usr/lib/`

Datos estáticos y privados del fabricante compatibles con todas las arquitecturas (aunque no necesariamente independientes de la arquitectura). Tenga en cuenta que esto incluye ejecutables internos u otros binarios que no se invocan habitualmente desde una *shell*. Dichos binarios pueden pertenecer a cualquier arquitectura soportada por el sistema. No coloque bibliotecas públicas en este directorio; utilice `$libdir` (véase más abajo) en su lugar.

*Añadido en la versión 215.*

### `/usr/lib/arch-id/`

Ubicación donde se colocan las bibliotecas dinámicas, también denominada `$libdir`. El identificador de arquitectura que debe utilizarse se define en la lista [Multiarch Architecture Specifiers (Tuples)][6]. Las ubicaciones heredadas (*legacy*) de `$libdir` son `/usr/lib/` y `/usr/lib64/`. Este directorio no debe utilizarse para datos específicos de paquetes, a menos que dichos datos también dependan de la arquitectura. Para consultar `$libdir` correspondiente a la arquitectura principal del sistema, ejecute:

```sh
# systemd-path system-library-arch
```

*Añadido en la versión 215.*

### `/usr/share/`

Recursos compartidos entre varios paquetes, como documentación, páginas del manual (*man pages*), información de zonas horarias, fuentes y otros recursos. Por lo general, la ubicación y el formato exactos de los archivos almacenados bajo este directorio están sujetos a especificaciones que garantizan la interoperabilidad.

*Añadido en la versión 215.*

### `/usr/share/doc/`

Documentación del sistema operativo o de los paquetes del sistema.

*Añadido en la versión 215.*

### `/usr/share/factory/etc/`

Repositorio de archivos de configuración predeterminados proporcionados por el fabricante. Este directorio debe poblarse con las versiones originales (*pristine*) del fabricante de todos los archivos de configuración que puedan colocarse en `/etc/`. Esto resulta útil para comparar la configuración local de un sistema con los valores predeterminados del fabricante y para poblar la configuración local con dichos valores.

*Añadido en la versión 215.*

### `/usr/share/factory/var/`

Similar a `/usr/share/factory/etc/`, pero para las versiones del fabricante de los archivos ubicados en el directorio de datos variables y persistentes `/var/`.

*Añadido en la versión 215.*

## DATOS VARIABLES PERSISTENTES DEL SISTEMA

### `/var/`

Datos del sistema variables y persistentes. Tiene permisos de escritura durante el funcionamiento normal del sistema. Este directorio puede venir precargado con datos del fabricante, pero las aplicaciones deben ser capaces de reconstruir los archivos y directorios necesarios en esta subjerarquía si faltan, ya que el sistema puede arrancar sin que este directorio esté poblado. La persistencia es recomendable, pero opcional, para admitir sistemas efímeros. Este directorio podría estar disponible o ser escribible solo en una fase muy tardía del arranque. Por lo tanto, los componentes que necesiten operar durante el arranque temprano no deben depender incondicionalmente de este directorio.

*Añadido en la versión 215.*

### `/var/cache/`

Datos de caché persistentes del sistema. Los componentes del sistema pueden almacenar datos no esenciales en este directorio. Vaciar este directorio no debe afectar al funcionamiento de los programas, salvo por un posible aumento en los tiempos de ejecución necesario para reconstruir dichas cachés.

*Añadido en la versión 215.*

### `/var/lib/`

Datos persistentes del sistema. Los componentes del sistema pueden almacenar datos privados en este directorio.

*Añadido en la versión 215.*

### `/var/log/`

Registros (*logs*) persistentes del sistema. Los componentes del sistema pueden almacenar *logs* privados en este directorio, aunque se recomienda realizar la mayor parte del registro mediante las llamadas `syslog(3)` y `sd_journal_print(3)`.

*Añadido en la versión 215.*

### `/var/spool/`

Datos persistentes de cola (*spool*) del sistema, como colas de impresión o de correo.

*Añadido en la versión 215.*

### `/var/tmp/`

El lugar para archivos temporales más grandes y persistentes. A diferencia de `/tmp/`, este directorio suele montarse sobre un sistema de archivos físico persistente y, por tanto, puede admitir archivos de mayor tamaño (use `/tmp/` para archivos efímeros pequeños). En general no se vacía al arrancar, pero se aplica una limpieza basada en el tiempo para los archivos a los que no se ha accedido durante un período determinado.

Si las aplicaciones encuentran definida la variable de entorno `$TMPDIR`, deben utilizar el directorio especificado en ella en lugar de `/var/tmp/` (véase `environ(7)` para más detalles).

Se aplican las mismas restricciones de seguridad que en `/tmp/`: deben utilizarse `mkstemp(3)`, `mkdtemp(3)` y llamadas similares. Para más información sobre este directorio, véase [Using /tmp/ and /var/tmp/ Safely][5].

*Añadido en la versión 215.*

## SISTEMAS DE ARCHIVOS VIRTUALES DEL KERNEL Y DE API

### `/dev/`

El directorio raíz para los nodos de dispositivo (*device nodes*). Por lo general, este directorio se monta como una instancia de `devtmpfs`, aunque puede ser de un tipo distinto en entornos aislados (*sandboxed*) o con contenedores. Este directorio es gestionado conjuntamente por el *kernel* y `systemd-udevd(8)`, y otros componentes no deben escribir en él. Debajo de este directorio pueden montarse varios sistemas de archivos virtuales de propósito especial.

*Añadido en la versión 215.*

### `/dev/shm/`

Lugar para segmentos de memoria compartida POSIX creados mediante `shm_open(3)`. Este directorio se vacía al arrancar y es un sistema de archivos `tmpfs`. Dado que todos los usuarios tienen permiso de escritura en este directorio, se debe tener especial cuidado para evitar colisiones de nombres y vulnerabilidades. En el caso de usuarios normales, los segmentos de memoria compartida en este directorio suelen eliminarse cuando el usuario cierra sesión. Por lo general, es mejor utilizar archivos mapeados en memoria (*memory-mapped files*) en `/run/` (para programas del sistema) o en `$XDG_RUNTIME_DIR` (para programas de usuario) en lugar de segmentos de memoria compartida POSIX, ya que estos directorios no son escribibles por todos (*world-writable*) y, por tanto, no son vulnerables a colisiones de nombres sensibles para la seguridad.

*Añadido en la versión 215.*

### `/proc/`

Un sistema de archivos virtual del *kernel* que expone la lista de procesos y otras funcionalidades. Este sistema de archivos es principalmente una *API* para interactuar con el *kernel* y no un lugar donde puedan almacenarse archivos normales. Para más detalles, véase `proc(5)`. Debajo de este directorio pueden montarse varios sistemas de archivos virtuales de propósito especial.

*Añadido en la versión 215.*

### `/proc/sys/`

Una jerarquía bajo `/proc/` que expone diversos parámetros ajustables del *kernel* (*kernel tunables*). La forma principal de configurar los ajustes en este árbol de archivos de *API* es mediante archivos `sysctl.d(5)`. En entornos aislados (*sandboxed*) o con contenedores, este directorio suele montarse como solo lectura.

*Añadido en la versión 215.*

### `/sys/`

Un sistema de archivos virtual del *kernel* que expone los dispositivos descubiertos y otras funcionalidades. Este sistema de archivos es principalmente una *API* para interactuar con el *kernel* y no un lugar donde puedan almacenarse archivos normales. En entornos aislados (*sandboxed*) o con contenedores, este directorio suele montarse como solo lectura. Debajo de este directorio pueden montarse varios sistemas de archivos virtuales de propósito especial.

*Añadido en la versión 215.*

### `/sys/fs/cgroup/`

Un sistema de archivos virtual del *kernel* que expone los grupos de control de procesos (*cgroups*). Este sistema de archivos es principalmente una *API* para interactuar con el *kernel* y no un lugar donde puedan almacenarse archivos normales. En sistemas actuales que se ejecutan en el modo predeterminado `unified`, este directorio sirve como punto de montaje para el sistema de archivos `cgroup2`, el cual proporciona una jerarquía unificada de *cgroups* para todos los controladores de recursos. En sistemas con configuraciones no predeterminadas, este directorio puede ser en su lugar un sistema de archivos `tmpfs` que contiene puntos de montaje para varios controladores de recursos `cgroup` (v1); en tales configuraciones, si `cgroup2` está montado, lo estará en `/sys/fs/cgroup/unified/`, pero `cgroup2` no tendrá controladores de recursos asociados. En entornos aislados (*sandboxed*) o con contenedores, este directorio puede no existir o incluir solo un subconjunto de funcionalidades.

*Añadido en la versión 251.*

## ENLACES SIMBÓLICOS DE COMPATIBILIDAD (*COMPATIBILITY SYMLINKS*)

### `/bin/`, `/sbin/`, `/usr/sbin/`

Estos *symlinks* de compatibilidad apuntan a `/usr/bin/`, garantizando que los *scripts* y binarios que referencian estas rutas heredadas (*legacy*) encuentren correctamente sus binarios.

*Añadido en la versión 215.*

### `/lib/`

Este *symlink* de compatibilidad apunta a `/usr/lib/`, garantizando que los programas que referencian esta ruta heredada encuentren correctamente sus recursos.

*Añadido en la versión 215.*

### `/lib64/`

En algunas *ABI* de arquitectura, este *symlink* de compatibilidad apunta a `$libdir`, garantizando que los binarios que referencian esta ruta heredada encuentren correctamente su cargador dinámico (*dynamic loader*). Este *symlink* solo existe en arquitecturas cuya *ABI* ubica el cargador dinámico en dicha ruta.

*Añadido en la versión 215.*

### `/var/run/`

Este *symlink* de compatibilidad apunta a `/run/`, garantizando que los programas que referencian esta ruta heredada encuentren correctamente sus datos en tiempo de ejecución.

*Añadido en la versión 215.*

## DIRECTORIO PERSONAL (*HOME DIRECTORY*)

Es posible que las aplicaciones de usuario necesiten almacenar archivos y directorios en el directorio personal del usuario. Deben seguir la siguiente estructura básica. Tenga en cuenta que algunos de estos directorios también están estandarizados (aunque de manera menos estricta) por la [XDG Base Directory Specification][2]. Las ubicaciones adicionales para recursos de usuario de alto nivel están definidas por [xdg-user-dirs][3].

### `~/.cache/`

Datos de caché persistentes del usuario. Los programas de usuario pueden colocar datos no esenciales en este directorio. Vaciar este directorio no debe afectar al funcionamiento de los programas, salvo por un posible aumento en los tiempos de ejecución necesario para reconstruir dichas cachés. Si una aplicación encuentra definida `$XDG_CACHE_HOME`, debe utilizar el directorio especificado en ella en lugar de este directorio.

*Añadido en la versión 215.*

### `~/.config/`

Configuración de aplicaciones. Cuando se crea un nuevo usuario, este directorio estará vacío o no existirá en absoluto. Las aplicaciones deben recurrir a valores predeterminados si falta su configuración en este directorio. Si una aplicación encuentra definida `$XDG_CONFIG_HOME`, debe utilizar el directorio especificado en ella en lugar de este directorio.

*Añadido en la versión 215.*

### `~/.local/bin/`

Ejecutables que deben aparecer en la ruta de búsqueda `$PATH` del usuario. Se recomienda no colocar en este directorio ejecutables que no sean útiles para invocarse desde una *shell*; estos deben ubicarse en un subdirectorio de `~/.local/lib/` en su lugar. Debe tenerse precaución al colocar binarios dependientes de la arquitectura en esta ubicación, ya que podría resultar problemático si el directorio personal se comparte entre varios *hosts* con diferentes arquitecturas.

*Añadido en la versión 215.*

### `~/.local/lib/`

Datos estáticos y privados del fabricante compatibles con todas las arquitecturas.

*Añadido en la versión 215.*

### `~/.local/lib/arch-id/`

Ubicación para colocar bibliotecas dinámicas públicas. El identificador de arquitectura que debe utilizarse se define en la lista [Multiarch Architecture Specifiers (Tuples)][6].

*Añadido en la versión 215.*

### `~/.local/share/`

Recursos compartidos entre varios paquetes, como fuentes o material gráfico. Por lo general, la ubicación y el formato exactos de los archivos almacenados bajo este directorio están sujetos a especificaciones que garantizan la interoperabilidad. Si una aplicación encuentra definida `$XDG_DATA_HOME`, debe utilizar el directorio especificado en ella en lugar de este directorio.

*Añadido en la versión 215.*

### `~/.local/state/`

Estado de las aplicaciones. Cuando se crea un nuevo usuario, este directorio estará vacío o no existirá en absoluto. Las aplicaciones deben recurrir a valores predeterminados si falta su estado en este directorio. Si una aplicación encuentra definida `$XDG_STATE_HOME`, debe utilizar el directorio especificado en ella en lugar de este directorio.

*Añadido en la versión 254.*

## ACCESO DE ESCRITURA

### Acceso de escritura sin privilegios

Por lo general, los procesos sin privilegios carecen de acceso de escritura en la mayor parte de la jerarquía.

Las excepciones para los usuarios normales son `/tmp/`, `/var/tmp/`, `/dev/shm/`, así como el directorio personal `$HOME` (ubicado normalmente bajo `/home/`) y el directorio de tiempo de ejecución `$XDG_RUNTIME_DIR` (ubicado bajo `/run/user/`) del usuario, todos ellos con permisos de escritura.

Para los procesos del sistema sin privilegios, únicamente `/tmp/`, `/var/tmp/` y `/dev/shm/` permiten escritura. Si un proceso del sistema sin privilegios necesita un directorio privado escribible en `/var/` o `/run/`, se recomienda crearlo antes de soltar privilegios (*dropping privileges*) en el código del *daemon*, crearlo mediante fragmentos `tmpfiles.d(5)` durante el arranque, o mediante las directivas `StateDirectory=` y `RuntimeDirectory=` de las unidades de servicio (*service units*; véase `systemd.unit(5)` para más detalles).

`/tmp/`, `/var/tmp/` y `/dev/shm/` deben montarse con `nosuid` y `nodev`, lo que significa que el modo *set-user-id* y los dispositivos especiales de caracteres o bloques no se interpretan en esos sistemas de archivos. En general no es posible montarlos con `noexec`, porque varios programas usan esos directorios para código generado u optimizado dinámicamente, y con ese *flag* dichos casos de uso dejarían de funcionar. Utilizar este *flag* es aceptable en instalaciones o sistemas de propósito especial donde todo el software que puede instalarse es conocido y no requiere dicha funcionalidad. Véase la explicación de `nosuid`/`nodev`/`noexec` en `mount(8)` y de `PROT_EXEC` en `mmap(2)`.

### Falta de acceso de escritura en sistemas de solo lectura y durante la recuperación del sistema

Como se señaló anteriormente, algunos sistemas operan con las jerarquías `/usr` y `/etc` montadas como solo lectura, permitiendo posiblemente el acceso de escritura únicamente durante las actualizaciones de paquetes. Otras partes de la jerarquía suelen montarse con lectura y escritura (en particular `/var` y `/var/tmp`), pero pueden quedar en solo lectura cuando el *kernel* remonta el sistema de archivos en solo lectura en respuesta a errores, o cuando el sistema se arranca en solo lectura con fines de recuperación. En la medida de lo razonable, las aplicaciones deben estar preparadas para ejecutarse sin acceso de escritura, de modo que, por ejemplo, un fallo al guardar datos no esenciales en `/var/cache/` o al crear un archivo de *log* personalizado bajo `/var/log` no impida que la aplicación se ejecute.

El directorio `/run/` está disponible desde el arranque más temprano y siempre tiene permisos de escritura. Debe utilizarse para cualquier dato en tiempo de ejecución y *sockets*, de manera que no se necesite acceso de escritura en, por ejemplo, `/etc` o `/var`.

## TIPOS DE NODO (*NODE TYPES*)

Los sistemas de archivos Unix admiten diferentes tipos de nodos de archivo, incluidos archivos regulares, directorios, *symlinks*, nodos de dispositivo de caracteres y de bloques, *sockets* y *FIFOs* (tuberías con nombre).

Se recomienda encarecidamente que `/dev/` sea la única ubicación bajo la cual se coloquen nodos de dispositivo. De forma similar, `/run/` debe ser la única ubicación para colocar *sockets* y *FIFOs*. Los archivos regulares, directorios y *symlinks* pueden utilizarse en todos los directorios.

## PAQUETES DEL SISTEMA

Los desarrolladores de paquetes del sistema deben seguir reglas estrictas al ubicar sus archivos en el sistema de archivos. La siguiente tabla enumera las ubicaciones recomendadas para tipos específicos de archivos suministrados por el fabricante.

**Tabla 1. Ubicaciones de archivos del fabricante para paquetes del sistema**

| Directorio | Propósito |
| --- | --- |
| `/usr/bin/` | Ejecutables del paquete que deben aparecer en la ruta de búsqueda de ejecutables `$PATH`, compilados para cualquiera de las arquitecturas soportadas compatibles con el sistema operativo. No se recomienda colocar en este directorio binarios internos o que no suelan invocarse desde la *shell*, como binarios de *daemons*. Dado que este directorio se comparte con la mayoría de los demás paquetes del sistema, debe tenerse especial cuidado al elegir nombres únicos para los archivos que se coloquen aquí, de modo que no entren en conflicto con los archivos de otros paquetes. |
| `/usr/lib/arch-id/` | Bibliotecas compartidas públicas del paquete. Como en el caso anterior, evite usar nombres demasiado genéricos y elija nombres únicos para sus bibliotecas a fin de evitar colisiones de nombres. |
| `/usr/lib/package/` | Recursos estáticos privados del fabricante pertenecientes al paquete, incluidos binarios y bibliotecas privados, o cualquier otro tipo de dato de solo lectura del fabricante. |
| `/usr/lib/arch-id/package/` | Otros recursos privados del fabricante pertenecientes al paquete que son específicos de la arquitectura y no pueden compartirse entre arquitecturas. Tenga en cuenta que esto generalmente no incluye ejecutables privados, ya que los binarios de una arquitectura específica pueden invocarse libremente desde cualquier otra arquitectura del sistema soportada. |
| `/usr/include/package/` | *APIs* públicas de C/C++ de las bibliotecas compartidas públicas del paquete. |

Los archivos estáticos adicionales del fabricante pueden instalarse en la jerarquía `/usr/share/`, en las ubicaciones definidas por las diversas especificaciones pertinentes.

El paquete debe utilizar los siguientes directorios para la configuración local y los archivos creados en tiempo de ejecución:

**Tabla 2. Ubicaciones de archivos variables para paquetes del sistema**

| Directorio | Propósito |
| --- | --- |
| `/etc/package/` | Configuración específica del sistema para el paquete. Se recomienda recurrir a valores predeterminados seguros si falta esta configuración, siempre que sea posible. De forma alternativa, puede usarse un fragmento `tmpfiles.d(5)` para copiar o crear un *symlink* hacia los archivos y directorios necesarios desde `/usr/share/factory/` durante el arranque, mediante las directivas `"L"` o `"C"`. |
| `/run/package/` | Datos en tiempo de ejecución del paquete. Los paquetes deben ser capaces de crear por sí mismos los subdirectorios necesarios en este árbol, ya que el directorio se vacía automáticamente al arrancar. De forma alternativa, puede usarse un fragmento `tmpfiles.d(5)` para crear los directorios necesarios durante el arranque, o la directiva `RuntimeDirectory=` de las unidades de servicio para crearlos al iniciar el servicio (véase `systemd.unit(5)` para más detalles). |
| `/run/log/package/` | Datos de *log* en tiempo de ejecución del paquete. Como en el caso anterior, el paquete debe asegurarse de crear este directorio si es necesario, ya que se vacía en cada arranque. |
| `/var/cache/package/` | Datos de caché persistentes del paquete. Si se vacía este directorio, la aplicación debe funcionar correctamente en la siguiente invocación, aunque posiblemente de forma más lenta debido a la necesidad de reconstruir cualquier archivo de caché local. La aplicación debe ser capaz de recrear este directorio en caso de que falte y sea necesario. Para crear un directorio vacío, puede usarse un fragmento `tmpfiles.d(5)` o la directiva `CacheDirectory=` de las unidades de servicio (véase `systemd.unit(5)`). |
| `/var/lib/package/` | Datos privados persistentes del paquete. Este es el lugar principal para almacenar datos persistentes que no encajen en las otras categorías enumeradas. Los paquetes deben ser capaces de crear por sí mismos los subdirectorios necesarios en este árbol, ya que el directorio podría faltar al arrancar. Para crear un directorio vacío, puede usarse un fragmento `tmpfiles.d(5)` o la directiva `StateDirectory=` de las unidades de servicio (véase `systemd.unit(5)`). |
| `/var/log/package/` | Datos de *log* persistentes del paquete. Como en el caso anterior, el paquete debe asegurarse de crear este directorio si es necesario —posiblemente mediante `tmpfiles.d(5)` o `LogsDirectory=` (véase `systemd.exec(5)`)—, ya que podría faltar. |
| `/var/spool/package/` | Datos persistentes de cola (*spool/queue*) del paquete. Como en el caso anterior, el paquete debe asegurarse de crear este directorio si es necesario, ya que podría faltar. |

## PAQUETES DE USUARIO

Los programas que se ejecutan en contexto de usuario deben seguir reglas estrictas al ubicar sus propios archivos en el directorio personal del usuario. La siguiente tabla enumera las ubicaciones recomendadas en el directorio personal para tipos específicos de archivos suministrados por el fabricante cuando la aplicación se instala en dicho directorio (las aplicaciones de usuario instaladas para todo el sistema se rigen por las reglas descritas anteriormente para los archivos del fabricante).

**Tabla 3. Ubicaciones de archivos del fabricante para paquetes de usuario bajo el directorio personal**

| Directorio | Propósito |
| --- | --- |
| `~/.local/bin/` | Ejecutables del paquete que deben aparecer en la ruta de búsqueda de ejecutables `$PATH`. No se recomienda colocar en este directorio ejecutables internos o que no suelan invocarse desde la *shell*, como ejecutables de *daemons*. Dado que este directorio se comparte con la mayoría de los demás paquetes del usuario, debe tenerse especial cuidado al elegir nombres únicos para los archivos que se coloquen aquí, de modo que no entren en conflicto con los archivos de otros paquetes. |
| `~/.local/lib/arch-id/` | Bibliotecas compartidas públicas del paquete. Como en el caso anterior, evite usar nombres demasiado genéricos y elija nombres únicos para sus bibliotecas a fin de evitar colisiones de nombres. |
| `~/.local/lib/package/` | Recursos estáticos privados del fabricante pertenecientes al paquete, compatibles con cualquier arquitectura, o cualquier otro tipo de dato de solo lectura del fabricante. |
| `~/.local/lib/arch-id/package/` | Otros recursos privados del fabricante pertenecientes al paquete que son específicos de la arquitectura y no pueden compartirse entre arquitecturas. |

Los archivos estáticos adicionales del fabricante pueden instalarse en la jerarquía `~/.local/share/`, reflejando los subdirectorios especificados anteriormente en la sección «Recursos del sistema operativo proporcionados por el fabricante».

El paquete debe utilizar los siguientes directorios para la configuración local por usuario y los archivos creados en tiempo de ejecución:

**Tabla 4. Ubicaciones de archivos variables para paquetes de usuario**

| Directorio | Propósito |
| --- | --- |
| `~/.config/package/` | Configuración y estado específicos del usuario para el paquete. Es obligatorio recurrir a valores predeterminados seguros si falta esta configuración. |
| `$XDG_RUNTIME_DIR/package/` | Datos en tiempo de ejecución del usuario para el paquete. |
| `~/.cache/package/` | Datos de caché persistentes del paquete. Si se vacía este directorio, la aplicación debe funcionar correctamente en la siguiente invocación, aunque posiblemente de forma más lenta debido a la necesidad de reconstruir cualquier archivo de caché local. La aplicación debe ser capaz de recrear este directorio en caso de que falte y sea necesario. |

## VÉASE TAMBIÉN

`systemd(1)`, `hier(7)`, `systemd-path(1)`, `systemd-gpt-auto-generator(8)`, `sysctl.d(5)`, `tmpfiles.d(5)`, `pkg-config(1)`, `systemd.unit(5)`

## NOTAS

1. File System Hierarchy — <http://refspecs.linuxfoundation.org/FHS_3.0/fhs-3.0.html>
2. XDG Base Directory Specification — <https://standards.freedesktop.org/basedir-spec/basedir-spec-latest.html>
3. XDG User Directories — <https://www.freedesktop.org/wiki/Software/xdg-user-dirs>
4. IEEE Std 1003.1 — <http://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap08.html#tag_08_03>
5. Using /tmp/ and /var/tmp/ Safely — <https://systemd.io/TEMPORARY_DIRECTORIES>
6. Multiarch Architecture Specifiers (Tuples) — <https://wiki.debian.org/Multiarch/Tuples>

[1]: http://refspecs.linuxfoundation.org/FHS_3.0/fhs-3.0.html
[2]: https://standards.freedesktop.org/basedir-spec/basedir-spec-latest.html
[3]: https://www.freedesktop.org/wiki/Software/xdg-user-dirs
[4]: http://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap08.html#tag_08_03
[5]: https://systemd.io/TEMPORARY_DIRECTORIES
[6]: https://wiki.debian.org/Multiarch/Tuples

---

*systemd 255 — FILE-HIERARCHY(7)*

---

[Sección 7](index.md) | [Índice General](../index.md)
