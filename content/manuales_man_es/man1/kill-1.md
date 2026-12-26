---
title: "kill(1)"
description: "Envía una señal a un proceso"
pagina: "kill(1)"
seccion: 1
paquete: "procps"
version: "2:4.0.4-4ubuntu3.3"
traducido: "2026-12-25"
estado: "al día"
language: es
type: reference
tags:
  - linux
  - manual
  - man
  - man1
  - kill
---

# KILL(1) — kill

[← journalctl(1)](journalctl-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [passwd(1) →](passwd-1.md)

## NOMBRE

`kill` — Envía una señal a un proceso

## SINOPSIS

```text
kill [options] <pid> [...]
```

## DESCRIPCIÓN

La señal predeterminada de `kill` es `TERM`. Use `-l` o `-L` para listar las señales disponibles. Entre las señales más útiles están `HUP`, `INT`, `KILL`, `STOP`, `CONT` y `0`. Se pueden especificar otras señales de tres formas: `-9`, `-SIGKILL` o `-KILL`. Se pueden usar valores de PID negativos para elegir grupos de procesos completos; véase la columna `PGID` en la salida del comando `ps`. Un PID de `-1` es especial: indica todos los procesos excepto el propio proceso `kill` e `init`.

## OPCIONES

### `<pid> [...]`

Envía la señal a cada `<pid>` indicado.

### `-<signal>`, `-s <signal>`, `--signal <signal>`

Especifica la señal que se va a enviar, por nombre o por número. El comportamiento de las señales se explica en la página de manual `signal(7)`.

### `-q`, `--queue value`

Usa `sigqueue(3)` en lugar de `kill(2)`. El argumento `value` especifica un número entero que se envía con la señal. Si el proceso receptor ha instalado un manejador para esta señal con el indicador `SA_SIGINFO` de `sigaction(2)`, puede obtener este dato mediante el campo `si_value` de la estructura `siginfo_t`.

### `-l`, `--list [signal]`

Lista los nombres de las señales. Esta opción admite un argumento opcional, que convierte un número de señal en su nombre, o al revés.

### `-L`, `--table`

Lista los nombres de las señales en una tabla con buen formato.

### Notas

Es posible que su *shell* (intérprete de línea de comandos) tenga un comando `kill` integrado. Para resolver el conflicto, puede que tenga que ejecutar el comando descrito aquí como `/bin/kill`.

## EJEMPLOS

| Comando | Qué hace |
| --- | --- |
| `kill -9 -1` | Mata todos los procesos que usted puede matar. |
| `kill -l 11` | Traduce el número 11 al nombre de la señal. |
| `kill -L` | Lista las señales disponibles en una tabla con buen formato. |
| `kill 123 543 2341 3453` | Envía la señal predeterminada, `SIGTERM`, a todos esos procesos. |

## VÉASE TAMBIÉN

`kill(2)`, `killall(1)`, `nice(1)`, `pkill(1)`, `renice(1)`, `signal(7)`, `sigqueue(3)`, `skill(1)`

## ESTÁNDARES

Este comando cumple los estándares correspondientes. La opción `-L` es específica de Linux.

## AUTOR

Albert Cahalan escribió `kill` en 1999 para sustituir el de *bsdutils*, que no cumplía los estándares. Es posible que el de *util-linux* también funcione correctamente.

## INFORMAR DE ERRORES

Envíe los informes de errores a <procps@freelists.org>.

---

[← journalctl(1)](journalctl-1.md) | [Sección 1](index.md) | [Índice General](../index.md) | [passwd(1) →](passwd-1.md)
