---
title: "systemd.timer(5)"
description: "Configuración de unidades timer"
pagina: "systemd.timer(5)"
seccion: 5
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
  - man5
  - systemd-timer
---

# SYSTEMD.TIMER(5) — systemd.timer

[← shadow(5)](shadow-5.md) | [Sección 5](index.md) | [Índice General](../index.md)

## NOMBRE

`systemd.timer` — Configuración de unidades *timer*

## SINOPSIS

```text
timer.timer
```

## DESCRIPCIÓN

Un archivo de configuración de unidad cuyo nombre termina en `.timer` contiene información sobre un temporizador (*timer*) controlado y supervisado por systemd, para la activación basada en tiempo.

Esta página de manual enumera las opciones de configuración específicas de este tipo de unidad. Consulte `systemd.unit(5)` para conocer las opciones comunes a todos los archivos de configuración de unidades. Los elementos comunes se configuran en las secciones genéricas `[Unit]` e `[Install]`. Las opciones específicas de los *timers* se configuran en la sección `[Timer]`.

Por cada archivo *timer* debe existir un archivo de unidad correspondiente que describa la unidad que se activará cuando venza el temporizador. De forma predeterminada se activa un servicio con el mismo nombre que el *timer* (excepto el sufijo). Ejemplo: un archivo `foo.timer` activa el servicio correspondiente `foo.service`. La unidad que se activa se puede controlar con `Unit=` (véase más abajo).

Tenga en cuenta que, si la unidad que se va a activar ya está activa cuando vence el *timer*, no se reinicia, sino que simplemente sigue en ejecución. En este caso no se crean instancias nuevas del servicio. Por eso, los servicios con `RemainAfterExit=yes` (que permanecen activos de forma continua incluso después de que termine su proceso principal) normalmente no son adecuados para activarse con *timers* repetitivos: solo se activarían una vez y después permanecerían activos para siempre. Las unidades *target*, que de forma predeterminada no se desactivan solas, pueden activarse repetidamente con *timers* si se establece en ellas `StopWhenUnneeded=yes`. Esto hace que la unidad *target* se detenga inmediatamente después de activarse, si no es una dependencia de otra unidad en ejecución.

## DEPENDENCIAS AUTOMÁTICAS

### Dependencias implícitas

Las siguientes dependencias se añaden de forma implícita:

- Las unidades *timer* obtienen automáticamente una dependencia `Before=` respecto al servicio que deben activar.

### Dependencias predeterminadas

Las siguientes dependencias se añaden, salvo que se establezca `DefaultDependencies=no`:

- Las unidades *timer* tienen automáticamente dependencias de tipo `Requires=` y `After=` de `sysinit.target`, una dependencia de tipo `Before=` de `timers.target`, y también `Conflicts=` y `Before=` de `shutdown.target`, para garantizar que se detengan de forma limpia antes del apagado del sistema. Solo deben desactivar la opción `DefaultDependencies=` las unidades *timer* que intervienen al principio del arranque o al final del apagado.
- Las unidades *timer* con al menos una directiva `OnCalendar=` adquieren un par de dependencias `After=` adicionales de `time-set.target` y `time-sync.target`, para evitar que se inicien antes de que el reloj del sistema se haya ajustado correctamente. Consulte `systemd.special(7)` para más detalles sobre estos dos *targets*.

## OPCIONES

Los archivos de unidad *timer* pueden incluir las secciones `[Unit]` e `[Install]`, que se describen en `systemd.unit(5)`.

Los archivos de unidad *timer* deben incluir una sección `[Timer]`, que contiene información sobre el temporizador que define. Las opciones específicas de la sección `[Timer]` son las siguientes:

### `OnActiveSec=`, `OnBootSec=`, `OnStartupSec=`, `OnUnitActiveSec=`, `OnUnitInactiveSec=`

Define temporizadores monótonos (*monotonic timers*) relativos a distintos puntos de partida:

**Tabla 1. Ajustes y sus puntos de partida**

| Ajuste | Significado |
| --- | --- |
| `OnActiveSec=` | Define un temporizador relativo al momento en que se activa la propia unidad *timer*. |
| `OnBootSec=` | Define un temporizador relativo al arranque de la máquina. En los contenedores, para la instancia del gestor del sistema, equivale a `OnStartupSec=`. |
| `OnStartupSec=` | Define un temporizador relativo al primer inicio del gestor de servicios. En las unidades *timer* del sistema es muy parecido a `OnBootSec=`, porque el gestor de servicios del sistema suele iniciarse muy pronto en el arranque. Es útil sobre todo en unidades que se ejecutan en el gestor de servicios por usuario, que normalmente se inicia en el primer inicio de sesión y no durante el arranque. |
| `OnUnitActiveSec=` | Define un temporizador relativo a la última vez que se activó la unidad que el *timer* activa. |
| `OnUnitInactiveSec=` | Define un temporizador relativo a la última vez que se desactivó la unidad que el *timer* activa. |

Se pueden combinar varias directivas del mismo tipo o de tipos distintos. En ese caso, la unidad *timer* se dispara cada vez que vence cualquiera de las expresiones especificadas. Por ejemplo, combinando `OnBootSec=` y `OnUnitActiveSec=` se puede definir un temporizador que vence a intervalos regulares y activa un servicio concreto cada vez. Además, en la misma unidad *timer* se pueden combinar expresiones de tiempo monótonas y expresiones de calendario `OnCalendar=`.

Los argumentos de las directivas son intervalos de tiempo en segundos. Ejemplo: `OnBootSec=50` significa 50s después del arranque. El argumento también puede incluir unidades de tiempo. Ejemplo: `OnBootSec=5h 30min` significa 5 horas y 30 minutos después del arranque. Para conocer la sintaxis de los intervalos de tiempo, consulte `systemd.time(7)`.

Si un temporizador configurado con `OnBootSec=` o `OnStartupSec=` ya está en el pasado cuando se activa la unidad *timer*, vence de inmediato y se inicia la unidad configurada. Esto no ocurre con los temporizadores definidos con las demás directivas.

Son temporizadores monótonos, independientes de la hora del reloj y de las zonas horarias. Si el equipo se suspende temporalmente, el reloj monótono normalmente también se detiene. Tenga en cuenta que, si se usa `WakeSystem=`, se elige un reloj monótono distinto, que sigue avanzando mientras el sistema está suspendido y que, por tanto, puede servir para reanudarlo.

Si se asigna una cadena vacía a cualquiera de estas opciones, se reinicia la lista de temporizadores (tanto los monótonos como los `OnCalendar=`, véase más abajo) y todas las asignaciones anteriores quedan sin efecto.

Tenga en cuenta que los temporizadores no vencen necesariamente a la hora exacta configurada con estos ajustes, ya que dependen del ajuste `AccuracySec=`, descrito más abajo.

### `OnCalendar=`

Define temporizadores de tiempo real (es decir, según el reloj) con expresiones de eventos de calendario. Consulte `systemd.time(7)` para más información sobre la sintaxis de estas expresiones. Por lo demás, la semántica es similar a la de `OnActiveSec=` y los ajustes relacionados.

Tenga en cuenta que los temporizadores no vencen necesariamente a la hora exacta configurada con este ajuste, ya que depende del ajuste `AccuracySec=`, descrito más abajo.

Se puede especificar más de una vez. En ese caso, la unidad *timer* se dispara cada vez que vence cualquiera de las expresiones especificadas. Además, en la misma unidad *timer* se pueden combinar temporizadores de calendario y monótonos (véase más arriba).

Si se asigna una cadena vacía a cualquiera de estas opciones, se reinicia la lista de temporizadores (tanto los `OnCalendar=` como los monótonos, véase más arriba) y todas las asignaciones anteriores quedan sin efecto.

Tenga en cuenta que los temporizadores de calendario pueden dispararse en momentos inesperados si el reloj de tiempo real del sistema no está bien ajustado. En concreto, en los sistemas que no tienen un reloj de tiempo real (RTC) con batería puede ser conveniente habilitar `systemd-time-wait-sync.service`, para garantizar que el reloj se ajuste a una fuente de tiempo de red antes de configurar el evento. Las unidades *timer* con al menos una expresión `OnCalendar=` se ordenan automáticamente después de `time-sync.target`, y `systemd-time-wait-sync.service` se ordena antes de ese *target*.

Cuando el sistema entra temporalmente en reposo (suspensión o hibernación), el reloj de tiempo real no se detiene. Si un temporizador de calendario vence mientras el sistema está en reposo, no se actúa de inmediato, pero al reanudarse el sistema se pone al día y procesa todos los temporizadores que se dispararon mientras dormía. Tenga en cuenta que, si un temporizador de calendario venció más de una vez durante un mismo periodo de reposo, solo producirá una activación del servicio. Si `WakeSystem=` (véase más abajo) está habilitado, un evento de calendario que venza con el sistema suspendido hará que este se despierte (siempre que el hardware admita el despertar programado).

*Añadido en la versión 197.*

### `AccuracySec=`

Especifica la precisión con la que debe vencer el temporizador. El valor predeterminado es `1min`. El vencimiento se programa dentro de una ventana de tiempo que empieza en el momento especificado con `OnCalendar=`, `OnActiveSec=`, `OnBootSec=`, `OnStartupSec=`, `OnUnitActiveSec=` u `OnUnitInactiveSec=` y termina cuando transcurre el tiempo configurado con `AccuracySec=`. Dentro de esa ventana, el vencimiento se sitúa en una posición aleatoria pero estable, específica del *host* y sincronizada entre todas las unidades *timer* locales. Esto se hace para optimizar el consumo de energía, evitando despertares innecesarios de la CPU. Para obtener la mejor precisión, establezca esta opción en `1us`. Tenga en cuenta que el temporizador también depende de la holgura (*timer slack*) configurada con el ajuste `TimerSlackNSec=` de `systemd-system.conf(5)`. Consulte `prctl(2)` para más detalles. Para optimizar el consumo de energía, establezca este valor tan alto como sea posible y tan bajo como sea necesario.

Tenga en cuenta que este ajuste es, sobre todo, una opción de ahorro de energía que permite agrupar los despertares de la CPU. No debe confundirse con `RandomizedDelaySec=` (véase más abajo), que añade un valor aleatorio al próximo vencimiento y cuyo propósito es el contrario: repartir los eventos en un periodo más largo para reducir los picos de carga. Más abajo encontrará más detalles y una explicación de cómo interactúan ambos ajustes.

*Añadido en la versión 209.*

### `RandomizedDelaySec=`

Retrasa el temporizador un tiempo elegido al azar, con distribución uniforme, entre 0 y el valor especificado. El valor predeterminado es 0, que indica que no se aplica ningún retraso aleatorio. Cada unidad *timer* determina este retraso al azar antes de cada iteración y lo añade al siguiente vencimiento calculado, salvo que se modifique con `FixedRandomDelay=` (véase más abajo).

Este ajuste es útil para repartir en un intervalo de tiempo los eventos de temporizadores con una configuración similar y evitar que se disparen todos a la vez, lo que podría congestionar los recursos.

Observe la relación con `AccuracySec=`: aquel permite al gestor de servicios agrupar eventos dentro de un rango de tiempo para minimizar los despertares, mientras que este hace lo contrario: reparte los eventos en un intervalo para que sea poco probable que se disparen a la vez. Si se usan juntos `RandomizedDelaySec=` y `AccuracySec=`, primero se añade el retraso aleatorio y después el resultado puede desplazarse más para agruparlo con otros eventos del sistema. Como se ha dicho, `AccuracySec=` vale 1 minuto de forma predeterminada y `RandomizedDelaySec=` vale 0, lo que favorece la agrupación de eventos. Para repartir los eventos de forma óptima en un rango de tiempo, establezca `AccuracySec=1us` y dé a `RandomizedDelaySec=` un valor más alto.

*Añadido en la versión 229.*

### `FixedRandomDelay=`

Admite un argumento booleano. Si se habilita, el desplazamiento aleatorio especificado con `RandomizedDelaySec=` se reutiliza en todos los disparos del mismo temporizador. Para una unidad *timer* dada, el desplazamiento depende del ID de la máquina, del identificador de usuario y del nombre del *timer*, así que es estable entre reinicios del gestor. En la práctica, crea un desplazamiento fijo para cada temporizador, lo que reduce la variación (*jitter*) de sus disparos y sigue evitando que coincida con otros temporizadores configurados de forma similar.

Este ajuste no tiene efecto si `RandomizedDelaySec=` vale 0. El valor predeterminado es `false`.

*Añadido en la versión 247.*

### `OnClockChange=`, `OnTimezoneChange=`

Estas opciones admiten argumentos booleanos. Si valen `true`, la unidad de servicio se dispara cuando el reloj del sistema (`CLOCK_REALTIME`) salta respecto al reloj monótono (`CLOCK_MONOTONIC`), o cuando se modifica la zona horaria local del sistema. Se pueden usar solas o combinadas con otras expresiones de temporizador (véase más arriba) en la misma unidad *timer*. El valor predeterminado es `false`.

*Añadido en la versión 242.*

### `Unit=`

La unidad que se activa cuando vence este temporizador. El argumento es un nombre de unidad cuyo sufijo no es `.timer`. Si no se especifica, el valor predeterminado es un servicio con el mismo nombre que la unidad *timer*, excepto el sufijo (véase más arriba). Se recomienda que la unidad que se activa y la unidad *timer* tengan el mismo nombre, excepto el sufijo.

### `Persistent=`

Admite un argumento booleano. Si vale `true`, se guarda en disco la hora en que se disparó por última vez la unidad de servicio. Al activar el *timer*, la unidad de servicio se dispara de inmediato si se habría disparado al menos una vez mientras el *timer* estuvo inactivo. Aun así, este disparo está sujeto al retraso que impone `RandomizedDelaySec=`. Es útil para recuperar las ejecuciones perdidas de un servicio mientras el sistema estaba apagado. Tenga en cuenta que este ajuste solo afecta a los temporizadores configurados con `OnCalendar=`. El valor predeterminado es `false`.

Use `systemctl clean --what=state ...` sobre la unidad *timer* para eliminar del disco el archivo de marca de tiempo que mantiene esta opción. En concreto, use este comando antes de desinstalar una unidad *timer*. Consulte `systemctl(1)` para más detalles.

*Añadido en la versión 212.*

### `WakeSystem=`

Admite un argumento booleano. Si vale `true`, el vencimiento de un temporizador reanuda el sistema si está suspendido y si el sistema lo admite. Tenga en cuenta que esta opción solo garantiza que el sistema se reanude en el momento adecuado; no se encarga de volver a suspenderlo cuando termine el trabajo pendiente. El valor predeterminado es `false`.

Tenga en cuenta que esta función requiere privilegios, así que normalmente solo está disponible en el gestor de servicios del sistema.

Tenga en cuenta que esta opción cambia el comportamiento de los temporizadores de reloj monótono (configurados con `OnActiveSec=`, `OnBootSec=`, `OnStartupSec=`, `OnUnitActiveSec=` y `OnUnitInactiveSec=`, véase más arriba). Si vale `false`, se usa un reloj monótono que se detiene durante la suspensión (`CLOCK_MONOTONIC`). Si vale `true`, se usa otro reloj monótono que sigue avanzando durante la suspensión (`CLOCK_BOOTTIME`). Consulte `clock_getres(2)` para más detalles.

*Añadido en la versión 212.*

### `RemainAfterElapse=`

Admite un argumento booleano. Si vale `true`, el *timer* permanece cargado y se puede consultar su estado incluso después de que venza y de que la unidad asociada (configurada con `Unit=`, véase más arriba) se haya desactivado de nuevo. Si vale `false`, una unidad *timer* vencida que ya no puede volver a vencer se descarga cuando su unidad asociada se desactiva. Desactivar esta opción es especialmente útil para las unidades *timer* transitorias. Tenga en cuenta que este ajuste influye al iniciar repetidamente una unidad *timer*. Si `RemainAfterElapse=` está activado, iniciar el *timer* por segunda vez no tiene efecto. Si está desactivado y la unidad *timer* ya se descargó, se puede volver a iniciar, y así el servicio puede dispararse varias veces. El valor predeterminado es `true`.

*Añadido en la versión 229.*

Consulte `systemd.unit(5)`, `systemd.exec(5)` y `systemd.kill(5)` para conocer más ajustes.

## VÉASE TAMBIÉN

En las unidades disparadas se establecen variables de entorno con detalles sobre el disparador. Consulte la sección «Environment Variables Set or Propagated by the Service Manager» de `systemd.exec(5)` para más detalles.

`systemd(1)`, [systemctl(1)](../man1/systemctl-1.md), `systemd.unit(5)`, `systemd.service(5)`, `systemd.time(7)`, `systemd.directives(7)`, `systemd-system.conf(5)`, `prctl(2)`

---

[← shadow(5)](shadow-5.md) | [Sección 5](index.md) | [Índice General](../index.md)
