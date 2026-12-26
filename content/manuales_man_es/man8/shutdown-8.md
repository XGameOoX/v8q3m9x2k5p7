---
title: "shutdown(8)"
description: "Detiene, apaga o reinicia la máquina"
pagina: "shutdown(8)"
seccion: 8
paquete: "systemd-sysv"
version: "255.4-1ubuntu8.19"
traducido: "2026-12-25"
estado: "al día"
language: es
type: reference
tags:
  - linux
  - manual
  - man
  - man8
  - shutdown
---

# SHUTDOWN(8) — shutdown

[← lsblk(8)](lsblk-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [ss(8) →](ss-8.md)

## NOMBRE

`shutdown` — Detiene, apaga o reinicia la máquina

## SINOPSIS

```text
shutdown [OPTIONS...] [TIME] [WALL...]
```

## DESCRIPCIÓN

`shutdown` permite detener, apagar o reiniciar la máquina.

El primer argumento puede ser una cadena de tiempo (normalmente `now`). Opcionalmente, puede ir seguida de un mensaje *wall* que se enviará a todos los usuarios con sesión iniciada antes del apagado.

La cadena de tiempo puede tener el formato `hh:mm` (horas y minutos), que especifica la hora a la que se ejecutará el apagado en formato de 24 horas. También puede tener la sintaxis `+m`, que indica el número de minutos `m` a partir de ahora. `now` es un alias de `+0`, es decir, provoca un apagado inmediato. Si no se especifica ningún argumento de tiempo, se asume `+1`.

Tenga en cuenta que, para especificar un mensaje *wall*, también debe especificar un argumento de tiempo.

Si se usa el argumento de tiempo, 5 minutos antes del apagado se crea el archivo `/run/nologin` para que no se permitan nuevos inicios de sesión.

## OPCIONES

Se admiten las siguientes opciones:

### `--help`

Muestra un breve texto de ayuda y termina.

### `-H`, `--halt`

Detiene la máquina.

### `-P`, `--poweroff`

Apaga la máquina (es la acción predeterminada).

### `-r`, `--reboot`

Reinicia la máquina.

### `-h`

Igual que `--poweroff`, pero no sustituye la acción si esta es «detener» (*halt*). Por ejemplo, `shutdown --reboot -h` significa «apagar» (*poweroff*), pero `shutdown --halt -h` significa «detener» (*halt*).

### `-k`

No detiene, apaga ni reinicia; solo escribe el mensaje *wall*.

### `--no-wall`

No envía el mensaje *wall* antes de detener, apagar o reiniciar.

### `-c`

Cancela un apagado pendiente. Sirve para anular el efecto de haber invocado `shutdown` con un argumento de tiempo distinto de `+0` o `now`.

### `--show`

Muestra la acción de apagado pendiente y su hora, si existe.

*Añadido en la versión 250.*

## ESTADO DE SALIDA

Si todo va bien, devuelve 0; en caso contrario, un código de error distinto de cero.

## COMPATIBILIDAD

En sistemas de inicio anteriores (incluido *sysvinit*), el comando `shutdown` pasaba de forma predeterminada al modo monousuario (*single-user mode*) en lugar de apagar la máquina. Para pasar al modo monousuario, use `systemctl rescue` en su lugar.

## VÉASE TAMBIÉN

`systemd(1)`, [systemctl(1)](../man1/systemctl-1.md), `halt(8)`, `wall(1)`

---

[← lsblk(8)](lsblk-8.md) | [Sección 8](index.md) | [Índice General](../index.md) | [ss(8) →](ss-8.md)
