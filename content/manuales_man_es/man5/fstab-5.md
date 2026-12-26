---
title: "fstab(5)"
description: "Información estática sobre los sistemas de archivos"
pagina: "fstab(5)"
seccion: 5
paquete: "mount"
version: "2.39.3-9ubuntu6.7"
traducido: "2026-12-25"
estado: "al día"
language: es
type: reference
tags:
  - linux
  - manual
  - man
  - man5
  - fstab
---

# FSTAB(5) — fstab

[← crontab(5)](crontab-5.md) | [Sección 5](index.md) | [Índice General](../index.md) | [passwd(5) →](passwd-5.md)

## NOMBRE

`fstab` — Información estática sobre los sistemas de archivos

## SINOPSIS

```text
/etc/fstab
```

## DESCRIPCIÓN

El archivo `fstab` contiene información descriptiva sobre los sistemas de archivos que el sistema puede montar. Los programas solo leen `fstab`, no lo escriben: es responsabilidad del administrador del sistema crear y mantener correctamente este archivo. El orden de los registros en `fstab` es importante, porque `fsck(8)`, `mount(8)` y `umount(8)` lo recorren de forma secuencial para hacer su trabajo.

Cada sistema de archivos se describe en una línea independiente. Los campos de cada línea se separan con tabuladores o espacios. Las líneas que empiezan con `#` son comentarios. Las líneas en blanco se ignoran.

Este es un ejemplo típico de una entrada de `fstab`:

```text
LABEL=t-home2   /home      ext4    defaults,auto_da_alloc      0  2
```

### Primer campo (`fs_spec`)

Este campo describe el dispositivo especial de bloques, el sistema de archivos remoto o la imagen de sistema de archivos para un dispositivo *loop* que se va a montar, o bien el archivo o dispositivo de intercambio (*swap*) que se va a habilitar.

En los montajes normales contiene (un enlace a) un nodo de dispositivo especial de bloques, como los que crea `mknod(2)`, del dispositivo que se va a montar, por ejemplo `/dev/cdrom` o `/dev/sdb7`. En los montajes NFS, este campo es `<host>:<dir>`, por ejemplo `knuth.aeb.nl:/`. En los sistemas de archivos sin almacenamiento se puede usar cualquier cadena, que aparecerá por ejemplo en la salida de `df(1)`. Lo habitual es usar `proc` para `procfs`, y `mem`, `none` o `tmpfs` para `tmpfs`. Otros sistemas de archivos especiales, como `udev` y `sysfs`, normalmente no figuran en `fstab`.

En lugar del nombre de un dispositivo se puede indicar `LABEL=<label>` o `UUID=<uuid>`. Es el método recomendado, porque los nombres de dispositivo suelen depender del orden en que se detecta el hardware y pueden cambiar al añadir o quitar otros discos. Por ejemplo, `LABEL=Boot` o `UUID=3e6be9de-8139-11d1-9106-a43f08d823a6`. (Use una herramienta específica del sistema de archivos, como `e2label(8)`, `xfs_admin(8)` o `fatlabel(8)`, para establecer etiquetas en los sistemas de archivos).

También es posible usar `PARTUUID=` y `PARTLABEL=`. Estos identificadores de partición se admiten, por ejemplo, en GUID Partition Table (GPT).

Consulte `mount(8)`, `blkid(8)` o `lsblk(8)` para más detalles sobre los identificadores de dispositivos.

Tenga en cuenta que `mount(8)` trata los UUID como cadenas. La representación del UUID como cadena debe estar en minúsculas. En cambio, al especificar el ID de volumen de los sistemas de archivos FAT o NTFS se usan mayúsculas (por ejemplo, `UUID="A40D-85E7"` o `UUID="61DB7756DB7779B3"`).

### Segundo campo (`fs_file`)

Este campo describe el punto de montaje (destino) del sistema de archivos. Para un área de intercambio (*swap*), debe especificarse como `none`. Si el nombre del punto de montaje contiene espacios o tabuladores, se pueden escapar como `\040` y `\011`, respectivamente.

### Tercer campo (`fs_vfstype`)

Este campo describe el tipo de sistema de archivos. Linux admite muchos tipos: `ext4`, `xfs`, `btrfs`, `f2fs`, `vfat`, `ntfs`, `hfsplus`, `tmpfs`, `sysfs`, `proc`, `iso9660`, `udf`, `squashfs`, `nfs`, `cifs` y muchos más. Para más detalles, consulte `mount(8)`.

Una entrada `swap` indica un archivo o una partición que se usará como espacio de intercambio; véase `swapon(8)`. Una entrada `none` es útil para los montajes *bind* o *move*.

Se puede especificar más de un tipo en una lista separada por comas.

`mount(8)` y `umount(8)` admiten subtipos de sistemas de archivos. El subtipo se define con el sufijo `.subtype`, por ejemplo `fuse.sshfs`. Se recomienda usar la notación de subtipo en lugar de añadir un prefijo al primer campo de `fstab` (por ejemplo, `sshfs#example.com` está obsoleto).

### Cuarto campo (`fs_mntops`)

Este campo describe las opciones de montaje asociadas al sistema de archivos.

Tiene el formato de una lista de opciones separadas por comas y es opcional para `mount(8)` o `swapon(8)`. Lo habitual es usar al menos la palabra clave `defaults`.

Normalmente contiene el tipo de montaje (`ro` o `rw`; el valor predeterminado es `rw`), más las opciones adicionales adecuadas para el tipo de sistema de archivos (incluidas las de ajuste de rendimiento). Para más detalles, consulte `mount(8)` o `swapon(8)`.

Las opciones básicas independientes del sistema de archivos son:

| Opción | Significado |
| --- | --- |
| `defaults` | Usa las opciones predeterminadas, que dependen del *kernel* y del sistema de archivos. `mount(8)` no tiene ningún conjunto fijo de opciones predeterminadas. Los valores del *kernel* suelen ser `rw`, `suid`, `dev`, `exec`, `auto`, `nouser` y `async`. |
| `noauto` | No monta el sistema de archivos cuando se ejecuta `mount -a` (por ejemplo, durante el arranque). |
| `user` | Permite que un usuario lo monte. |
| `owner` | Permite que lo monte el propietario del dispositivo. |
| `comment` o `x-<name>` | Para uso de los programas que mantienen `fstab`. |
| `nofail` | No informa de errores de este dispositivo si no existe. |

### Quinto campo (`fs_freq`)

`dump(8)` usa este campo para determinar de qué sistemas de archivos hay que hacer una copia (*dump*). Si no está presente, su valor predeterminado es cero (no se copia).

### Sexto campo (`fs_passno`)

`fsck(8)` usa este campo para determinar el orden en que se comprueban los sistemas de archivos durante el arranque. El sistema de archivos raíz debe especificarse con un `fs_passno` de 1. Los demás deben tener un `fs_passno` de 2. Los sistemas de archivos de un mismo disco se comprueban de forma secuencial, pero los de discos distintos se comprueban a la vez para aprovechar el paralelismo del hardware. Si no está presente, su valor predeterminado es cero (no se comprueba el sistema de archivos).

## ARCHIVOS

`/etc/fstab`, `<fstab.h>`

## NOTAS

La forma correcta de leer registros de `fstab` es usar las rutinas `getmntent(3)` o `libmount`.

La palabra clave `ignore` como tipo de sistema de archivos (tercer campo) ya no la admite la utilidad `mount` basada únicamente en `libmount` (desde *util-linux* v2.22).

## HISTORIA

El antecesor de este formato de archivo `fstab` apareció en 4.0BSD.

## VÉASE TAMBIÉN

`getmntent(3)`, `fs(5)`, `findmnt(8)`, `mount(8)`, `swapon(8)`

## INFORMAR DE ERRORES

Para informar de errores, use el sistema de seguimiento de incidencias en <https://github.com/util-linux/util-linux/issues>.

## DISPONIBILIDAD

`fstab` forma parte del paquete *util-linux*, que se puede descargar de Linux Kernel Archive: <https://www.kernel.org/pub/linux/utils/util-linux/>.

---

[← crontab(5)](crontab-5.md) | [Sección 5](index.md) | [Índice General](../index.md) | [passwd(5) →](passwd-5.md)
