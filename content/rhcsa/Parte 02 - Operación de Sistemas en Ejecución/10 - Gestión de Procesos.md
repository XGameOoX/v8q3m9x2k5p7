---
title: "Capítulo 10: Gestión de Procesos"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 02 - Operación de Sistemas en Ejecución"
chapter: 10
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - procesos
  - senales
---

# Capítulo 10: Gestión de Procesos

[← Cap. 09](09%20-%20Gesti%C3%B3n%20de%20Software.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 11 →](11%20-%20Trabajo%20con%20Systemd.md)

En este capítulo se cubren los siguientes temas:

- Introducción a la gestión de procesos
- Gestión de trabajos de *shell*
- Uso de herramientas comunes de línea de comandos para la gestión de procesos
- Uso de **`top`** para gestionar procesos
- Uso de **`tuned`** para optimizar el rendimiento

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Identificar procesos con alto consumo de CPU/memoria y finalizar procesos
- Ajustar la planificación de procesos
- Gestionar perfiles de ajuste (*tuning profiles*)

La gestión de procesos es una tarea importante para un administrador Linux. En este capítulo aprenderás lo que necesitas saber para gestionar procesos desde la perspectiva de la operación diaria de un servidor. Aprenderás a trabajar con trabajos de *shell* y procesos genéricos. También conocerás la optimización del rendimiento del sistema mediante **`tuned`**.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer todo este capítulo en detalle o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de conocimientos respecto a estos temas, lee el capítulo completo. La Tabla 10-1 enumera los encabezados principales de este capítulo y las preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 10-1** Correspondencia entre secciones y preguntas del cuestionario «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Introducción a la gestión de procesos | 1 |
| Gestión de trabajos de *shell* | 2–3 |
| Uso de herramientas comunes de línea de comandos para la gestión de procesos | 4–8 |
| Uso de **`top`** para gestionar procesos | 9 |
| Uso de **`tuned`** para optimizar el rendimiento | 10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que1)**. ¿Cuáles de los siguientes no se consideran generalmente un tipo de proceso? (Elige dos.) ^ch10que1a

- **a**. Un trabajo de *shell* (*shell job*)
- **b**. Una tarea de cron (*cron job*)
- **c**. Un *daemon*
- **d**. Un hilo (*thread*)

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que2)**. ¿Cuál de las siguientes opciones puede usarse para mover un trabajo a segundo plano? ^ch10que2a

- **a**. Pulsar `&`
- **b**. Pulsar Ctrl-Z y luego escribir **`bg`**
- **c**. Pulsar Ctrl-D y luego escribir **`bg`**
- **d**. Pulsar Ctrl-Z, seguido de **`&`**

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que3)**. ¿Qué combinación de teclas te permite cancelar el trabajo interactivo de *shell* actual? ^ch10que3a

- **a**. Ctrl-C
- **b**. Ctrl-D
- **c**. Ctrl-Z
- **d**. Ctrl-Break

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que4)**. ¿Cuáles de las siguientes afirmaciones sobre los hilos (*threads*) son verdaderas? (Elige dos.) ^ch10que4a

- **a**. Los hilos no pueden ser gestionados individualmente por un administrador.
- **b**. Los procesos multihilo pueden hacer más eficiente el funcionamiento de los procesos.
- **c**. Los hilos solo pueden usarse en plataformas compatibles.
- **d**. En general, usar múltiples procesos es más eficiente que usar múltiples hilos.

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que5)**. ¿Cuál de los siguientes comandos es el más apropiado si buscas información detallada sobre el comando y cómo se inició? ^ch10que5a

- **a**. **`ps ef`**
- **b**. **`ps aux`**
- **c**. **`ps`**
- **d**. **`ps fax`**

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que6)**. De los siguientes valores de **`nice`**, ¿cuál aumentará la prioridad del proceso seleccionado? ^ch10que6a

- **a**. 100
- **b**. 20
- **c**. −19
- **d**. −100

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que7)**. ¿Cuál de las siguientes opciones muestra la sintaxis correcta para cambiar la prioridad del proceso actual con PID 1234? ^ch10que7a

- **a**. **`nice -n 5 1234`**
- **b**. **`renice 5 1234`**
- **c**. **`renice 5 -p 1234`**
- **d**. **`nice 5 -p 1234`**

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que8)**. ¿Cuál de los siguientes comandos no puede usarse para enviar señales a procesos? ^ch10que8a

- **a**. **`kill`**
- **b**. **`mkill`**
- **c**. **`pkill`**
- **d**. **`killall`**

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que9)**. ¿Cuál de los siguientes comandos usarías desde **`top`** para cambiar la prioridad de un proceso? ^ch10que9a

- **a**. **`r`**
- **b**. **`n`**
- **c**. **`c`**
- **d**. **`k`**

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que10)**. ¿Cuál de los siguientes comandos establecerá el perfil de rendimiento actual en `powersave`? ^ch10que10a

- **a**. **`tuneadm profile set powersave`**
- **b**. **`tuned-adm profile powersave`**
- **c**. **`tuneadm profile --set powersave`**
- **d**. **`tuned-adm profile --set powersave`**

---

## Temas fundamentales

## Introducción a la gestión de procesos

Para todo lo que sucede en un servidor Linux se inicia un proceso. Por ese motivo, la gestión de procesos es una de las habilidades clave que todo administrador debe dominar. Para hacerlo de forma eficiente, necesitas saber con qué tipo de **[proceso](../Ap%C3%A9ndices/Glosario.md#^gloss190)** estás tratando. Se puede establecer una distinción principal entre tres tipos de procesos:

- *Trabajos de shell* (*shell jobs*): son comandos iniciados desde la línea de comandos. Están asociados con la *shell* que estaba activa cuando se inició el proceso. A los trabajos de *shell* también se les denomina *procesos interactivos*.
- *Daemons*: son procesos que proporcionan servicios. Normalmente se inician al arrancar el equipo y con frecuencia (aunque ciertamente no en todos los casos) se ejecutan con privilegios de root.
- *Hilos del kernel* (*kernel threads*): forman parte del *kernel* de Linux. No puedes gestionarlos mediante las herramientas comunes, pero para monitorizar el rendimiento de un sistema es importante mantenerlos bajo vigilancia.

Cuando se inicia un proceso, este puede utilizar múltiples hilos. Un **[hilo](../Ap%C3%A9ndices/Glosario.md#^gloss264)** (*thread*) es una tarea iniciada por un proceso que puede ser atendida por una CPU dedicada. La *shell* de Linux no ofrece herramientas para gestionar hilos individuales; la gestión de hilos debe realizarse desde el propio comando.

Si quieres gestionar un proceso de manera eficiente, es primordial que sepas con qué tipo de proceso estás tratando. Los trabajos de *shell* requieren un enfoque distinto al de los procesos que se inician automáticamente al arrancar un equipo.

## Gestión de trabajos de *shell*

Cuando un usuario escribe un comando, se inicia un *[trabajo](../Ap%C3%A9ndices/Glosario.md#^gloss116)* de *shell*. Si no se ha tomado ninguna medida especial, el trabajo se inicia como un *[proceso en primer plano](../Ap%C3%A9ndices/Glosario.md#^gloss085)* (*foreground*), ocupando la terminal desde la que se lanzó hasta que termina su tarea. Como administrador Linux, necesitas saber cómo iniciar trabajos de *shell* como procesos en primer plano o como *[procesos en segundo plano](../Ap%C3%A9ndices/Glosario.md#^gloss017)* (*background*) y qué acciones puedes realizar para gestionar trabajos de *shell*.

### Ejecución de trabajos en primer plano y en segundo plano

De forma predeterminada, cualquier comando ejecutado se inicia como un trabajo en primer plano. Esto significa que no puedes hacer nada en la terminal donde se lanzó el comando hasta que este finalice. Para muchos comandos esto no supone un problema real, ya que suelen tardar muy poco en completarse y enseguida devuelven el control a la *shell* desde la que se iniciaron. Sin embargo, en ocasiones resulta útil iniciar comandos en segundo plano. Esto tiene sentido para procesos que no requieren interacción del usuario y tardan un tiempo considerable en terminar. Un proceso que sí requiere interacción del usuario no podrá recibirla mientras se ejecuta en segundo plano y, por ese motivo, normalmente quedará bloqueado al moverlo a segundo plano. Puedes usar dos enfoques distintos para ejecutar un proceso en segundo plano.

Si sabes de antemano que un trabajo tardará mucho en completarse, puedes iniciarlo añadiendo **`&`** al final. Esto inicia el trabajo inmediatamente en segundo plano para dejar libre la línea de comandos para otras tareas. Para devolver a primer plano el último trabajo que se inició en segundo plano, usa el comando **`fg`**. Este comando trae de vuelta inmediatamente, y sin pedir confirmación, el último trabajo al primer plano. Si actualmente hay varios trabajos ejecutándose en segundo plano, puedes devolver uno en concreto al primer plano indicando su ID de trabajo, tal como lo muestra el comando **`jobs`**.

A veces puede ocurrir que se haya iniciado un trabajo que tarda (mucho) más de lo previsto. Si eso sucede, puedes usar Ctrl-Z para detener temporalmente el trabajo. Esto no elimina el trabajo de la memoria; simplemente lo pausa para que pueda gestionarse. Una vez pausado, puedes reanudarlo como un trabajo en segundo plano usando el comando **`bg`**. Una secuencia de teclas alternativa para gestionar trabajos de *shell* es Ctrl-C. Esta combinación de teclas detiene el trabajo actual y lo elimina de la memoria.

Una combinación de teclas relacionada es Ctrl-D, que envía el carácter de fin de archivo (*End Of File*, EOF) al trabajo actual. El resultado es que el trabajo deja de esperar más entrada para poder completar lo que estaba haciendo. El efecto de pulsar Ctrl-D es a veces similar al de pulsar Ctrl-C, pero existe una diferencia: cuando se usa Ctrl-C, el trabajo simplemente se cancela y nada se cierra de forma ordenada; cuando se usa Ctrl-D, el trabajo deja de esperar más entrada y a continuación finaliza, lo que suele ser justo lo necesario para terminar correctamente.

### Gestión de trabajos de *shell*

Cuando mueves trabajos entre primer y segundo plano, puede ser útil tener una vista general de todos los trabajos actuales. Para obtener esa vista general, usa el comando **`jobs`**. Como puedes ver en la Tabla 10-2, este comando ofrece un resumen de todos los trabajos que se ejecutan actualmente en segundo plano, incluido el número de trabajo asignado al iniciarlo en segundo plano. Estos números de trabajo pueden usarse como argumento de los comandos **`fg`** y **`bg`** para realizar tareas de gestión de trabajos. En el Ejercicio 10-1 aprenderás a realizar tareas habituales de gestión de trabajos desde la *shell*.

> [!important] Tema clave

**Tabla 10-2** Resumen de gestión de trabajos

| Comando | Uso |
| --- | --- |
| **`&`** (usado al final de una línea de comandos) | Inicia el comando inmediatamente en segundo plano. |
| Ctrl-Z | Detiene el trabajo temporalmente para que pueda gestionarse. Por ejemplo, puede moverse a segundo plano. |
| Ctrl-D | Envía el carácter EOF al trabajo actual para indicarle que deje de esperar más entrada. |
| Ctrl-C | Se puede usar para cancelar el trabajo interactivo actual. |
| **`bg`** | Continúa en segundo plano el trabajo que acaba de pausarse con Ctrl-Z. |
| **`fg`** | Devuelve a primer plano el último trabajo que se movió a ejecución en segundo plano. |
| **`jobs`** | Muestra qué trabajos se están ejecutando actualmente desde esta *shell*. Muestra los números de trabajo que pueden usarse como argumento de los comandos **`bg`** y **`fg`**. |

> [!example] Ejercicio 10-1: Gestión de trabajos
> 1. Abre una *shell* de root y escribe los siguientes comandos:
>   ```text
>   sleep 3600 &
>   dd if=/dev/zero of=/dev/null &
>   sleep 7200
>   ```
> 2. Como iniciaste el último comando sin **`&`** al final, tendrías que esperar 2 horas antes de recuperar el control de la *shell*. Pulsa Ctrl-Z para detener el comando.
> 3. Escribe **`jobs`**. Verás los tres trabajos que acabas de iniciar. Los dos primeros tienen el estado Running y el último se encuentra actualmente en el estado Stopped.
> 4. Escribe **`bg 3`** para continuar ejecutando el trabajo 3 en segundo plano. Ten en cuenta que, como fue el último trabajo iniciado, en realidad no hacía falta añadir el número 3.
> 5. Escribe **`fg 1`** para mover el trabajo 1 a primer plano.
> 6. Pulsa Ctrl-C para cancelar el trabajo número 1 y escribe **`jobs`** para confirmar que ya ha desaparecido.
> 7. Usa el mismo método para cancelar también los trabajos 2 y 3.
> 8. Abre una segunda terminal en tu servidor.
> 9. Desde esa segunda terminal, escribe **`dd if=/dev/zero of=/dev/null &`**
> 10. Escribe **`exit`** para cerrar la segunda terminal.
> 11. Desde la otra terminal, inicia **`top`**. Verás que el trabajo **`dd`** sigue ejecutándose. Debería aparecer en la parte superior de la lista de procesos en ejecución. Desde **`top`**, pulsa **`k`** para finalizar el trabajo **`dd`**. Te pedirá un PID para finalizar; asegúrate de introducir el PID del proceso que deseas terminar y luego pulsa Intro para aplicar los valores predeterminados.

> [!note] Nota
> En esta sección aprendiste a gestionar trabajos interactivos de *shell*. Ten en cuenta que todos estos trabajos también son procesos. Como usuario que inició el trabajo, también puedes gestionarlo. En la siguiente sección aprenderás a usar la gestión de procesos para administrar trabajos iniciados por otros usuarios.

### Comprensión de las relaciones padre–hijo

Cuando un proceso se inicia desde una *shell*, se convierte en un proceso hijo de esa *shell*. En la gestión de procesos, la relación padre–hijo entre procesos es muy importante. El padre es necesario para gestionar al hijo. Por ese motivo, todos los procesos iniciados desde una *shell* finalizan cuando se detiene esa *shell*. Esto también ofrece una forma sencilla de terminar procesos que ya no se necesitan.

Los procesos iniciados en segundo plano no se finalizan cuando se mata la *shell* padre desde la que se iniciaron. Para terminar estos procesos necesitas usar el comando **`kill`**, como se describe más adelante en este capítulo.

> [!note] Nota
> En versiones anteriores de Linux, los procesos en segundo plano también finalizaban cuando se cerraba la *shell* desde la que se habían iniciado. Para evitarlo, el proceso podía iniciarse anteponiendo el comando **`nohup`**. Usar **`nohup`** con este propósito ya no es necesario en RHEL 10. Si un proceso padre muere mientras el proceso hijo sigue activo, el proceso hijo pasa a ser hijo de **Systemd**.

## Uso de herramientas comunes de línea de comandos para la gestión de procesos

En un sistema Linux suelen ejecutarse muchos procesos. En un servidor o equipo de escritorio promedio, a menudo hay más de 100 procesos activos. Con tantos procesos en ejecución, pueden surgir problemas. Si eso ocurre, conviene saber cómo detener procesos no interactivos o cómo ajustar la prioridad de estos procesos para liberar más recursos del sistema para otros procesos.

### Comprensión de procesos e hilos (threads)

Las tareas en Linux suelen iniciarse como procesos. Un proceso puede iniciar varios hilos de trabajo (*worker threads*). Trabajar con hilos tiene sentido porque, si el proceso tiene mucha carga, los distintos núcleos o CPUs disponibles en la máquina pueden encargarse de ellos. Como administrador de Linux, no puedes gestionar hilos individuales; sin embargo, sí puedes gestionar procesos. Es el programador de la aplicación multihilo quien debe definir cómo se relacionan los hilos entre sí.

Antes de hablar de las distintas formas de gestionar procesos, conviene saber que existen dos tipos diferentes de procesos en segundo plano: los hilos del *kernel* (*kernel threads*) y los procesos *daemon*. Los *hilos del kernel* forman parte del *kernel* de Linux y cada uno se inicia con su propio **[número de identificación de proceso (PID)](../Ap%C3%A9ndices/Glosario.md#^gloss191)**. Al gestionar procesos, puedes reconocer fácilmente los procesos del *kernel* porque su nombre aparece entre corchetes. El Ejemplo 10-1 muestra una lista de algunos procesos como salida del comando **`ps aux | head`** (que se analiza más adelante en este capítulo), donde puedes ver un par de hilos del *kernel*.

Como administrador, debes saber que los hilos del *kernel* no se pueden gestionar. No puedes ajustar su prioridad ni tampoco es posible matarlos, salvo apagando la máquina por completo.

**Ejemplo 10-1** Visualización de hilos del *kernel* con `ps aux`

```bash
root@server2:~# ps aux | head
USER          PID %CPU %MEM     VSZ   RSS TTY      STAT START   TIME
COMMAND
root            1  0.0  1.1   49488 40732 ?        Ss   13:30   0:00
/usr/lib/systemd/systemd --switched-root --system --deserialize=49
rhgb
root            2  0.0   0.0      0     0 ?        S    13:30   0:00
[kthreadd]
root            3  0.0   0.0      0     0 ?        S    13:30   0:00
[pool_workqueue_release]
root            4  0.0   0.0      0     0 ?        I<   13:30   0:00
[kworker/R-rcu_gp]
root            5  0.0   0.0      0     0 ?        I<   13:30   0:00
[kworker/R-sync_wq]
root            6  0.0   0.0      0     0 ?        I<   13:30   0:00
[kworker/R-slub_flushwq]
root            7  0.0   0.0      0     0 ?        I<   13:30   0:00
[kworker/R-netns]
root           12  0.0   0.0      0     0 ?        I<   13:30   0:00
[kworker/R-mm_percpu_wq]
root           14  0.0   0.0      0     0 ?        I    13:30   0:00
[rcu_tasks_kthread]
```

### Uso de `ps` para obtener información de procesos

El comando más común para obtener una vista general de los procesos que se están ejecutando actualmente es **`ps`**. Si se utiliza sin argumentos, el comando **`ps`** solo muestra los procesos iniciados por el usuario actual. Puedes usar muchas opciones distintas para mostrar diferentes propiedades de los procesos. Si buscas un resumen breve de los procesos activos, utiliza **`ps aux`** (como viste en el Ejemplo 10-1). Si no solo necesitas el nombre del proceso, sino también el comando exacto que se utilizó para iniciarlo, usa **`ps -ef`** (consulta el Ejemplo 10-2). También existen formas alternativas de usar **`ps`**, como el comando **`ps fax`**, que muestra las relaciones jerárquicas entre procesos padre e hijo (consulta el Ejemplo 10-3).

**Ejemplo 10-2** Uso de **`ps -ef`** para ver el comando exacto utilizado para iniciar procesos

```bash
[root@server3 ~]# ps -ef
UID         PID    PPID  C STIME TTY      TIME      CMD
…
student     6790     2777  0 13:30 ?        00:00:00 /usr/libexec/
tracker-miner-fs-3
student     6794     2777  0 13:30 ?        00:00:17 /usr/bin/ptyxis
--gapplication-service
student     6809     6794  0 13:30 ?        00:00:00 /usr/libexec/
ptyxis-agent --socket-fd=3
student     6828     2777  0 13:30 ?        00:00:00 catatonit -P
student     6859     6809  0 13:30 pts/0    00:00:00 /usr/bin/bash
root        6915     6859  0 13:30 pts/0    00:00:00 sudo -i
root        6922        1  0 13:31 ?         00:00:00 /usr/lib/
systemd/systemd --user
root        6924     6922  0 13:31 ?         00:00:00 (sd-pam)
root        6939     6915  0 13:31 pts/1    00:00:00 sudo -i
root        6940     6939  0 13:31 pts/1    00:00:00 -bash
root        7260        2  0 13:40 ?         00:00:00
[kworker/0:0-mm_percpu_wq]
root        7602        1  0 14:01 ?         00:00:00 /usr/sbin/anacron -s
root        7626        2  0 14:02 ?         00:00:00 [kworker/1:0]
root        7629        2  0 14:02 ?         00:00:00 [kworker/u8:0]
root        7649        2  0 14:08 ?         00:00:00
[kworker/0:2-events]
root        7657      752  0 14:11 ?        00:00:00 systemd-
userwork: waiting...
root        7658      752  0 14:11 ?        00:00:00 systemd-
userwork: waiting...
root        7659      752  0 14:11 ?        00:00:00 systemd-
userwork: waiting...
root        7672     6940  0 14:13 pts/1    00:00:00 ps -ef
```

> [!note] Nota
> En muchos comandos, las opciones deben comenzar con un guion. En algunos comandos no es así y el uso del guion es opcional. El comando **`ps`** es uno de esos casos por motivos históricos. En los primeros tiempos de UNIX existían dos variantes principales: la variante System V, en la que era obligatorio anteponer guiones a las opciones, y la variante BSD, en la que usar guiones era opcional. El comando **`ps`** se basa en ambas variantes y, por esa razón, algunas opciones no tienen que empezar con un guion.

**Ejemplo 10-3** Uso de **`ps fax`** para mostrar las relaciones padre-hijo entre procesos

```bash
[root@server3 ~]# ps fax
      PID TTY       STAT   TIME      COMMAND
      2 ?         S      0:00 [kthreadd]
      3 ?         S      0:00  \_ [pool_workqueue_release]
      4 ?         I<     0:00  \_ [kworker/R-rcu_gp]
      5 ?         I<     0:00  \_ [kworker/R-sync_wq]
      6 ?         I<     0:00  \_ [kworker/R-slub_flushwq]
      7 ?         I<     0:00  \_ [kworker/R-netns]
...
   6353 ?         Sl     0:00  \_ /usr/libexec/ibus-x11
   6417 ?         Ssl    0:00  \_ /usr/libexec/xdg-desktop-portal-gtk
   6790 ?         SNsl   0:00  \_ /usr/libexec/tracker-miner-fs-3
   6794 ?         Ssl    0:20  \_ /usr/bin/ptyxis
--gapplication-service
   6809 ?         Ssl    0:00  |   \_ /usr/libexec/ptyxis-agent
--socket-fd=3
   6859 pts/0     Ss     0:00  |       \_ /usr/bin/bash
   6915 pts/0     S+     0:00  |           \_ sudo -i
   6939 pts/1     Ss     0:00  |               \_ sudo -i
   6940 pts/1     S      0:00  |                   \_ -bash
   7686 pts/1     R+     0:00  |                       \_ ps fax
   6828 ?         S      0:00  \_ catatonit -P
```

Un dato importante que se obtiene del comando **`ps`** es el PID. Muchas tareas requieren el PID para operar y, por ello, es muy habitual usar un comando como **`ps aux`** | **`grep dd`**, que muestra detalles del proceso **`dd`**, incluido su PID. Una forma alternativa de obtener el mismo resultado es utilizar el comando **`pgrep`**. Usa **`pgrep dd`** para obtener una lista de todos los PIDs cuyo nombre contenga la cadena «dd».

### Comprensión de las prioridades de procesos

En los sistemas Linux modernos, se utilizan *cgroups* para asignar recursos del sistema. En los *cgroups* se definen tres áreas del sistema, denominadas *slices*:

- **`system`:** Aquí se ejecutan todos los procesos gestionados por Systemd.
- **`user`:** Aquí se ejecutan todos los procesos de usuario (incluidos los procesos de `root`).
- **`machine`:** Este *slice* opcional se utiliza para máquinas virtuales y contenedores.

De forma predeterminada, todos los *slices* tienen el mismo `CPUWeight`. Eso significa que la capacidad de CPU se reparte por igual entre los *slices* cuando hay una alta demanda. Todos los procesos del *slice* `system` obtienen tantos ciclos de CPU como todos los procesos del *slice* `user`, lo que puede provocar un comportamiento sorprendente. Dentro de un *slice*, la prioridad de los procesos se puede gestionar mediante **[`nice`](../Ap%C3%A9ndices/Glosario.md#^gloss154)** y **`renice`**.

#### Exploración de las relaciones entre *slices*

Como se mencionó antes, de forma predeterminada todos los procesos del *slice* `system` reciben tantos ciclos de CPU como todos los procesos del *slice* `user`. No te harán preguntas sobre esto en el examen RHCSA, pero como puede generar situaciones sorprendentes, conviene saber cómo funciona de todos modos. Aplica el siguiente procedimiento para comprobar cuál puede ser el resultado.

**Paso 1**. Abre una *shell* como `root` y clona el repositorio Git del curso: **`git clone` [https://github.com/sandervanvugt/rhcsa](https://github.com/sandervanvugt/rhcsa)**. Es posible que primero tengas que instalar **`git`** usando **`dnf install -y git`**.

**Paso 2**. Ejecuta `cp rhcsa/stress* /etc/systemd/system`.

**Paso 3**. Escribe **`systemctl daemon-reload`** para asegurarte de que Systemd detecte los nuevos archivos.

**Paso 4**. Escribe **`systemctl start stress1`**, seguido de **`systemctl start stress2`**.

**Paso 5**. Usa **`top`** para supervisar el uso de CPU de los procesos. Verás que hay dos procesos **`dd`** muy activos y que cada uno obtiene alrededor del 50 por ciento de toda la capacidad de CPU. Mantén abierta la pantalla de **`top`**.

**Paso 6**. Abre una terminal y, como usuario sin privilegios de `root`, escribe **`while true; do true; done`**.

**Paso 7**. Observa lo que ocurre en **`top`**. Si tienes un sistema con un solo núcleo, verás que ambos procesos **`dd`** reciben en conjunto el 50 por ciento de todos los ciclos de CPU y que el proceso `bash` del usuario que acabas de iniciar también recibe el 50 por ciento de todos los ciclos de CPU. Esto demuestra que un único proceso de usuario con mucha carga puede tener consecuencias drásticas para los procesos del sistema.

**Paso 8**. Si en el paso anterior no observas el comportamiento descrito, pulsa **`1`** en la interfaz de **`top`**. Esto mostrará una línea por cada núcleo de CPU de tu sistema. Deberías ver varios núcleos de CPU.

**Paso 9**. Para desactivar temporalmente un núcleo de CPU, usa el comando **`echo 0 > /sys/bus/cpu/devices/cpu1/online`**. Repite este comando para cada CPU, excepto `cpu0`.

**Paso 10**. Para volver a habilitar cualquier núcleo de CPU que hayas desactivado, usa **`echo 1 > /sys/bus/cpu/devices/cpu1/online`** o **`reboot`**.

**Paso 11**. Usa **`killall dd`** para asegurarte de que terminan todos los procesos **`dd`**.

Como acabas de comprobar, la configuración estándar de los *slices* de *cgroups* puede producir resultados inesperados. Si no te convence este comportamiento, puedes aumentar la prioridad del *slice* `system`. Usa **`systemctl set-property system.slice CPUWeight=800`** para establecer el `CPUWeight` de todos los procesos del *slice* `system` en un valor ocho veces superior al de todos los procesos del *slice* `user`.

#### Gestión de prioridades de procesos

Cuando se inician procesos en Linux, lo hacen con una prioridad específica. De forma predeterminada, todos los procesos normales son iguales y se inician con la misma prioridad, que corresponde al número de prioridad 20, tal como muestran utilidades como **`top`**. En algunos casos resulta útil cambiar la prioridad predeterminada asignada al proceso al iniciarse. Puedes hacerlo con los comandos **`nice`** y **`renice`**. Utiliza **`nice`** si quieres iniciar un proceso con una prioridad ajustada. Utiliza **`renice`** para cambiar la prioridad de un proceso que ya está activo. Como alternativa, puedes usar el comando **`r`** desde la utilidad **`top`** para modificar la prioridad de un proceso en ejecución.

Cambiar la prioridad de un proceso tiene sentido en dos escenarios distintos. Supón, por ejemplo, que vas a iniciar una tarea de copia de seguridad que no necesita terminar rápido. Por lo general, las copias de seguridad consumen bastantes recursos, así que quizá quieras iniciar la tarea reduciendo su prioridad para no afectar demasiado a otros usuarios.

Otro ejemplo es cuando vas a iniciar una tarea de cálculo muy importante. Para garantizar que se procese lo más rápido posible, puedes asignarle una prioridad más alta, restando tiempo de CPU a otros procesos.

En versiones anteriores de Linux podía resultar peligroso aumentar demasiado la prioridad de una tarea, debido al riesgo de bloquear por completo otros procesos (incluidos procesos vitales del *kernel*). En los *kernels* de Linux actuales, ese riesgo se ha minimizado por las siguientes razones:

- Los *kernels* de Linux modernos diferencian entre hilos esenciales del *kernel* que se inician como procesos en tiempo real y procesos normales de usuario. Aumentar la prioridad de un proceso de usuario nunca podrá bloquear los hilos del *kernel* ni otros procesos iniciados en tiempo real.
- Los equipos modernos suelen contar con múltiples núcleos de CPU. Un proceso de un solo hilo que se ejecute con la prioridad más alta nunca podrá sobrepasar los límites de la CPU en la que se está ejecutando.
- Como leíste anteriormente, los procesos se ejecutan en *slices* y, de forma predeterminada, cada *slice* puede reclamar tantos ciclos de CPU como cualquier otro *slice*.

Al utilizar **`nice`** o **`renice`** para ajustar la prioridad de un proceso, puedes elegir valores comprendidos entre –20 y 19. El valor de *niceness* predeterminado de un proceso es 0 (lo que da como resultado un valor de prioridad de 20). Al aplicar un valor de *niceness* negativo, aumentas la prioridad. Usa un valor de *niceness* positivo para reducir la prioridad. Conviene no emplear los valores extremos de inmediato; en su lugar, utiliza incrementos de 5 y comprueba cómo afecta a la aplicación.

> [!tip] Consejo
> No establezcas la prioridad de un proceso en –20; corres el riesgo de impedir que otros procesos reciban atención del sistema.

Veamos algunos ejemplos de cómo usar **`nice`** y **`renice`**:

1. Ejecuta el comando **`nice -n 5 dd if=/dev/zero of=/dev/null &`** para iniciar una tarea infinita intensiva en E/S, pero con un valor de *niceness* ajustado para que también quede margen para otros procesos.
2. Usa **`ps aux | grep dd`** para encontrar el PID del comando **`dd`** que acabas de iniciar. El PID aparece en la segunda columna de la salida del comando.
3. Usa **`renice -n 10 -p 1234`** (suponiendo que `1234` es el PID que acabas de encontrar).
4. Usa **`top`** para verificar la prioridad ajustada del proceso y detener el proceso **`dd`** que acabas de iniciar.

Ten en cuenta que los usuarios normales solo pueden reducir la prioridad de un proceso en ejecución. Debes ser `root` para otorgar mayor prioridad a los procesos mediante valores negativos de **`nice`**.

### Envío de señales a procesos con `kill`, `killall` y `pkill`

Antes de pensar en usar el comando *[`kill`](../Ap%C3%A9ndices/Glosario.md#^gloss124)* o enviar otras *[señales](../Ap%C3%A9ndices/Glosario.md#^gloss234)* a los procesos, conviene saber que los procesos de Linux mantienen una relación jerárquica. Todo proceso tiene un proceso padre y, mientras siga vivo, el proceso padre es responsable de los procesos hijo que ha creado. En versiones antiguas de Linux, matar un proceso padre también mataba todos sus procesos hijo. En RHEL 10, si matas un proceso padre, todos sus procesos hijo pasan a ser hijos del proceso Systemd.

El *kernel* de Linux permite enviar muchas señales a los procesos. Usa **`man 7 signal`** para ver una descripción completa de todas las señales disponibles. Tres de estas señales funcionan con todos los procesos:

> [!important] Tema clave

- La señal `SIGTERM` (15) se utiliza para solicitar a un proceso que se detenga.
- La señal `SIGKILL` (9) se utiliza para forzar la detención de un proceso.
- La señal `SIGHUP` (1) se utiliza para colgar (*hang up*) un proceso. Su efecto es que el proceso vuelve a leer sus archivos de configuración, por lo que resulta muy útil tras realizar modificaciones en el archivo de configuración de un proceso.

Para enviar una señal a un proceso, se utiliza el comando **`kill`**. El uso más habitual es detener un proceso, lo que se hace ejecutando **`kill`** seguido del PID del proceso. Esto envía la señal `SIGTERM` al proceso, que normalmente hace que cese su actividad y cierre todos los archivos abiertos.

En ocasiones, el comando **`kill`** no funciona porque el proceso que deseas detener puede ignorar la señal. En ese caso, puedes usar **`kill -9`** para enviar la señal `SIGKILL` al proceso. Como la señal `SIGKILL` no se puede ignorar, fuerza la detención del proceso, pero también corres el riesgo de perder datos al usar este comando. En general, es mala idea usar **`kill -9`**:

- Corres el riesgo de perder datos.
- Tu sistema puede volverse inestable si otros procesos dependen del proceso que acabas de matar.

> [!tip] Consejo
> Usa **`kill -l`** para mostrar una lista de las señales disponibles que se pueden utilizar con **`kill`**.

Existen algunos comandos relacionados con `kill`: **`killall`** y **`pkill`**. El comando **`pkill`** resulta algo más fácil de usar porque acepta como argumento el nombre del proceso en lugar de su PID. Puedes emplear el comando **`killall`** cuando necesitas terminar simultáneamente varios procesos que comparten el mismo nombre. No obstante, se recomienda utilizar **`kill`** seguido del PID exacto de los procesos que deseas detener, ya que de lo contrario corres el riesgo de finalizar procesos que no necesitaban detenerse.

El uso de **`killall`** era especialmente habitual cuando los entornos Linux funcionaban con multiprocesamiento en lugar de multihilo. En un entorno multiproceso donde un servidor inicia varios comandos con el mismo nombre, no resulta sencillo detenerlos uno a uno por su PID individual. Usar **`killall`** permite terminar todos esos procesos simultáneamente.

En un entorno multihilo, la necesidad de usar **`killall`** es menor. Como a menudo hay un único proceso que genera varios hilos, todos esos hilos finalizan automáticamente al detener el proceso que los inició. Aun así, puedes seguir usando **`killall`** para terminar gran cantidad de procesos con el mismo nombre que se hayan iniciado en tu servidor. En el Ejercicio 10-2 practicarás el uso de **`ps`**, **`nice`**, **`kill`** y utilidades relacionadas para gestionar procesos.

> [!example] Ejercicio 10-2: Gestión de procesos desde la línea de comandos
> 1. Abre una *shell* como `root`. Desde esta *shell*, escribe **`dd if=/dev/zero of=/dev/null &`**. Repite este comando tres veces.
> 2. Escribe **`ps aux | grep dd`**. Este comando muestra todas las líneas de salida que contienen las letras *dd*; verás algo más que solo los procesos **`dd`**, pero eso no importa demasiado. Los procesos que acabas de iniciar aparecen al final de la lista.
> 3. Usa el PID de uno de los procesos **`dd`** para ajustar su *niceness* mediante `renice -n 5 <PID>`.
> 4. Escribe **`ps fax | grep -B5 dd`**. La opción **`-B5`** muestra las líneas coincidentes junto con las cinco líneas anteriores. Como **`ps fax`** muestra las relaciones jerárquicas entre procesos, también deberías localizar la *shell* y su PID desde la que se iniciaron todos los procesos **`dd`**.
> 5. Localiza el PID de la *shell* desde la que se iniciaron los procesos **`dd`** y escribe `kill -9 <PID>`, sustituyendo **`<PID>`** por el PID de la *shell* que acabas de encontrar. Como los procesos **`dd`** se iniciaron en segundo plano, no mueren cuando se mata su *shell* padre; en su lugar, suben en la jerarquía y pasan a ser hijos del proceso Systemd.
> 6. Usa **`killall`** para terminar todos los procesos **`dd`** restantes.

### Eliminación de procesos zombie

Los **[procesos zombie](../Ap%C3%A9ndices/Glosario.md#^gloss297)** son procesos con un estado especial. Se trata de procesos que ya finalizaron su ejecución, pero que siguen apareciendo en la tabla de procesos. Puedes comprobar si tienes procesos zombie usando **`ps aux | grep defunct`**. Aunque los procesos zombie son inofensivos, resulta molesto tenerlos y es posible que quieras limpiarlos.

El problema con los procesos zombie es que no puedes matarlos de la misma forma que los procesos normales. Reiniciar el sistema es una solución, pero resulta excesivo para procesos que en realidad no están causando ningún daño. Por suerte, en sistemas RHEL recientes a menudo —aunque no en todos los casos— puedes deshacerte de los procesos zombie aplicando el siguiente procedimiento:

**Paso 1**. Asegúrate de haber clonado el repositorio Git del libro mediante **`git clone` [https://github.com/sandervanvugt/rhcsa](https://github.com/sandervanvugt/rhcsa)**.

**Paso 2**. Entra en el directorio `rhcsa` usando **`cd rhcsa`** y ejecuta **`./zombie`** para iniciar el proceso zombie de demostración.

**Paso 3**. Usa **`ps aux | grep zombie`** para verificar que el proceso zombie está en ejecución. Deberías ver dos procesos: uno es el padre responsable del zombie y el otro es el propio zombie.

**Paso 4**. Usa **`kill <childpid>`**, sustituyendo **`<childpid>`** por el PID real del proceso hijo que encontraste en el paso 3. Observa que esto falla.

**Paso 5**. Usa **`kill -SIGCHLD <parentpid>`**. Esto indicará al proceso padre que elimine sus procesos hijo. Ahora el zombie será adoptado por Systemd y, tras unos segundos, desaparecerá.

**Paso 6**. Si el proceso zombie no se eliminó con este procedimiento, usa **`kill -9`** para matar el proceso padre.

## Uso de top para gestionar procesos

Una herramienta práctica para gestionar procesos es **`top`**. Para tareas habituales de gestión de procesos, **`top`** resulta excelente porque ofrece una vista general de los procesos más activos que se están ejecutando actualmente (de ahí el nombre **`top`**). Esto te permite localizar fácilmente los procesos que podrían requerir atención. Desde **`top`**, también puedes realizar tareas comunes de gestión de procesos, como ajustar la prioridad actual de un proceso y finalizar procesos. La Figura 10-1 muestra la interfaz que aparece cuando inicias **`top`**.

![Figura 10-1 El uso de top facilita la gestión de procesos](../assets/10fig01.jpg)

***Figura 10-1** El uso de `top` facilita la gestión de procesos*

Entre la información que puedes obtener cómodamente de la utilidad **`top`** se encuentra el estado del proceso. La Tabla 10-3 ofrece un resumen de los distintos estados de proceso que puedes observar.

> [!important] Tema clave

**Tabla 10-3** Resumen de los estados de proceso en Linux

| Estado | Significado |
| --- | --- |
| En ejecución (`R`) | El proceso está activo actualmente y consumiendo tiempo de CPU, o se encuentra en la cola de procesos ejecutables esperando recibir servicio. |
| En espera (`S`) | El proceso está esperando a que se complete un evento. |
| Espera ininterrumpible (`D`) | El proceso se encuentra en un estado de espera que no se puede detener. Esto suele ocurrir mientras un proceso espera operaciones de I/O. Este estado también se conoce como estado de bloqueo. |
| Detenido (`T`) | El proceso ha sido detenido, lo cual suele suceder con un proceso interactivo de la *shell* mediante la combinación de teclas `Ctrl-Z`. |
| Zombie (`Z`) | El proceso se ha detenido, pero su proceso padre no ha podido eliminarlo, lo que lo ha dejado en un estado inmanejable. |

Ahora que sabes cómo usar los comandos **`kill`** y **`nice`** desde la línea de comandos, utilizar la misma funcionalidad desde **`top`** resulta aún más sencillo. Desde **`top`**, pulsa **`k`**; **`top`** te pedirá entonces el PID del proceso al que deseas enviar una señal. Por defecto, se selecciona el proceso más activo. Después de introducir el PID, **`top`** te pregunta qué señal deseas enviar. Por defecto, se utiliza la señal `15` para `SIGTERM`. Sin embargo, si quieres insistir un poco más, puedes escribir **`9`** para `SIGKILL`. A continuación, pulsa `Enter` para finalizar el proceso.

Para modificar la prioridad (*renice*) de un proceso en ejecución desde **`top`**, pulsa **`r`**. Primero se te pedirá el PID del proceso cuya prioridad deseas cambiar. Tras introducir el PID, se te pedirá el valor de **`nice`** que quieres utilizar. Introduce un valor positivo para disminuir la prioridad del proceso o un valor negativo para aumentarla.

Otro parámetro importante que puedes obtener de **`top`** es el *load average* (carga promedio). El *load average* se expresa como el número de procesos que se encuentran en estado ejecutable (`R`) o en estado de bloqueo (`D`). Los procesos están en estado ejecutable si se están ejecutando actualmente o esperando a ser atendidos. Los procesos están en estado de bloqueo si están esperando operaciones de I/O. El *load average* se muestra para el último 1, 5 y 15 minutos, y puedes consultar los valores actuales en la esquina superior derecha de la pantalla de **`top`**. Como alternativa, puedes usar el comando **`uptime`** para mostrar las estadísticas actuales de *load average* (consulta el Ejemplo 10-4).

**Ejemplo 10-4** Uso de **`uptime`** para obtener información sobre el *load average*

```bash
[root@server3 ~]# uptime

 12:43:03 up  4:17,  3 users,  load average: 4.90, 0.98, 0.19
```

Como regla general, el *load average* no debería ser superior al número de núcleos de CPU de tu sistema. Puedes averiguar cuántos núcleos de CPU tiene tu sistema utilizando el comando **`lscpu`**. Si el *load average* durante un periodo prolongado supera el número de CPUs de tu sistema, es posible que tengas un problema de rendimiento. En el Ejercicio 10-3 investigarás las estadísticas de *load average* y aprenderás cómo gestionarlo.

> [!example] Ejercicio 10-3: Gestión del load average
> 1. Abre una *shell* como `root`. Desde esta *shell*, escribe **`dd if=/dev/zero of=/dev/null &`**. Repite este comando tres veces.
> 2. Escribe **`top`** y observa el *load average* actual. Pasados unos segundos, pulsa **`q`** para salir de **`top`**.
> 3. Desde la línea de comandos, escribe **`uptime`**. Deberías ver que los números mostrados como *load average* aumentan lentamente.
> 4. Escribe **`lscpu`** y busca el número de `CPU(s)`. Busca también el parámetro `Core(s) per CPU` para poder calcular el número total de núcleos de CPU.
> 5. Usa **`killall dd`** para finalizar todos los procesos **`dd`**.

## Uso de tuned para optimizar el rendimiento

Para ofrecer el mejor rendimiento posible desde el principio, RHEL 10 incluye **`tuned`**. Este proporciona un *daemon* que monitoriza la actividad del sistema y ofrece diversos perfiles. Mediante los *[perfiles](../Ap%C3%A9ndices/Glosario.md#^gloss192)*, un administrador puede ajustar automáticamente un sistema para lograr la mejor latencia, el mayor *throughput* o el menor consumo de energía posible.

En función de las propiedades del sistema instalado, se selecciona automáticamente un perfil de *[tuned](../Ap%C3%A9ndices/Glosario.md#^gloss192)* durante la instalación, y después de esta es posible cambiar manualmente el perfil activo. Los administradores también pueden modificar parámetros dentro de un perfil de **`tuned`**. La Tabla 10-4 ofrece una vista general de los perfiles predeterminados más importantes.

**Tabla 10-4** Resumen de perfiles de **`tuned`**

| Perfil | Uso |
| --- | --- |
| **`balanced`** | El mejor equilibrio entre consumo de energía y rendimiento |
| **`desktop`** | Basado en el perfil `balanced`, pero ajustado para ofrecer mejor respuesta a las aplicaciones interactivas |
| **`latency-performance`** | Ajustado para obtener el máximo *throughput* |
| **`network-latency`** | Basado en `latency-performance`, pero con opciones adicionales para reducir la latencia de red |
| **`network-throughput`** | Basado en `throughput-performance`; optimiza CPUs más antiguas para contenido en *streaming* |
| **`powersave`** | Ajusta el sistema para lograr el máximo ahorro de energía. Úsalo si estás ejecutando una máquina virtual RHEL en tu portátil y quieres que la batería dure más |
| **`throughput-performance`** | Ajustado para obtener el máximo *throughput* |
| **`virtual-guest`** | Optimiza Linux para ejecutarse como máquina virtual |
| **`virtual-host`** | Optimiza Linux para su uso como host KVM |

Es relativamente sencillo crear perfiles personalizados. Además, al instalar paquetes específicos, pueden añadirse nuevos perfiles, por lo que es posible que encuentres algunos perfiles de rendimiento adicionales en tu servidor.

Para gestionar el perfil de rendimiento se proporciona el comando **`tuned-adm`**. Este se comunica con el *daemon* **`tuned`**, por lo que antes de poder usarlo debes ejecutar **`systemctl enable --now tuned`** para iniciar el *daemon* **`tuned`**. A continuación, usa **`tuned-adm active`** para averiguar qué perfil está seleccionado actualmente. Para ver un resumen de los perfiles disponibles en tu servidor, escribe **`tuned-adm list`**. Para seleccionar otro perfil, escribe **`tuned-adm profile profile-name`**. El servicio **`tuned`** también puede recomendar un perfil de **`tuned`** para tu sistema: utiliza **`tuned-adm recommend`**. En el Ejercicio 10-4 puedes practicar el trabajo con **`tuned`**.

> [!example] Ejercicio 10-4: Uso de tuned
> 1. Usa **`dnf -y install tuned`** para asegurarte de que **`tuned`** está instalado. (Probablemente ya lo esté.)
> 2. Escribe **`systemctl status tuned`** para comprobar si **`tuned`** se está ejecutando actualmente. Si no es así, ejecuta **`systemctl enable --now tuned`**.
> 3. Escribe **`tuned-adm active`** para ver qué perfil se está utilizando actualmente.
> 4. Escribe **`tuned-adm recommend`** para ver qué perfil de **`tuned`** se recomienda.
> 5. Para seleccionar y activar el perfil **`throughput-performance`**, escribe **`tuned-adm profile throughput-performance`**.

## Resumen

La gestión de procesos es una tarea habitual para un administrador de sistemas Linux. En este capítulo has aprendido a localizar procesos específicos y a modificar su prioridad mediante **`nice`** y **`kill`**. También has aprendido a utilizar **`tuned`** para seleccionar el perfil de rendimiento que mejor se adapte a la carga de trabajo de tu servidor.

---

## Tareas de preparación para el examen

Tal como se menciona en la sección «Cómo usar este libro» de la Introducción, dispones de varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 10-5 muestra una referencia de estos temas clave y el número de página en el que se encuentra cada uno.

> [!important] Tema clave

**Tabla 10-5** Temas clave del Capítulo 10

| Elemento de tema clave | Descripción |
| --- | --- |
| Tabla 10-2 | Resumen de la gestión de trabajos |
| Lista | Resumen de señales esenciales |
| Tabla 10-3 | Resumen de los estados de proceso en Linux |

## Completar tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de respuestas de las tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completadas para que compruebes tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[proceso](../Ap%C3%A9ndices/Glosario.md#^gloss190)

[hilo (*thread*)](../Ap%C3%A9ndices/Glosario.md#^gloss264)

[trabajo (*job*)](../Ap%C3%A9ndices/Glosario.md#^gloss116)

[proceso en primer plano (*foreground process*)](../Ap%C3%A9ndices/Glosario.md#^gloss085)

[proceso en segundo plano (*background process*)](../Ap%C3%A9ndices/Glosario.md#^gloss017)

[número de identificación de proceso (PID)](../Ap%C3%A9ndices/Glosario.md#^gloss191)

[**nice**](../Ap%C3%A9ndices/Glosario.md#^gloss154)

[**kill**](../Ap%C3%A9ndices/Glosario.md#^gloss124)

[señal (*signal*)](../Ap%C3%A9ndices/Glosario.md#^gloss234)

[zombie](../Ap%C3%A9ndices/Glosario.md#^gloss297)

[perfil (*profile*)](../Ap%C3%A9ndices/Glosario.md#^gloss192)

[**tuned**](../Ap%C3%A9ndices/Glosario.md#^gloss192)

## Preguntas de repaso

Las siguientes preguntas tienen como objetivo ayudarte a poner a prueba tu conocimiento sobre los conceptos, la terminología y la amplitud de tu dominio del tema. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que-R1)**. ¿Qué comando ofrece una vista general de todos los trabajos (*jobs*) actuales de la *shell*? ^ch10que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que-R2)**. ¿Cómo detienes el trabajo actual de la *shell* para continuar ejecutándolo en segundo plano? ^ch10que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que-R3)**. ¿Qué combinación de teclas puedes usar para cancelar el trabajo actual de la *shell*? ^ch10que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que-R4)**. Un usuario te pide que canceles uno de los trabajos que ha iniciado. No puedes acceder a la *shell* desde la que está trabajando ese usuario actualmente. ¿Qué puedes hacer para cancelar su trabajo de todos modos? ^ch10que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que-R5)**. ¿Qué comando utilizarías para mostrar las relaciones padre–hijo entre procesos? ^ch10que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que-R6)**. ¿Qué comando te permite cambiar la prioridad del PID `1234` a una prioridad más alta? ^ch10que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que-R7)**. En tu sistema se están ejecutando actualmente 20 procesos **`dd`**. ¿Cuál es la forma más sencilla de detenerlos todos? ^ch10que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que-R8)**. ¿Qué comando te permite detener el comando con el nombre **`mycommand`**? ^ch10que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que-R9)**. ¿Qué comando utilizas desde **`top`** para finalizar un proceso? ^ch10que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch10que-R10)**. ¿Qué se necesita para seleccionar un perfil de rendimiento que se adapte mejor a las necesidades de tu sistema? ^ch10que-R10a

---

## Laboratorio de fin de capítulo

En este laboratorio de fin de capítulo aplicarás algunas de las tareas más importantes de gestión de procesos. Utiliza las herramientas que consideres más cómodas para realizar estos laboratorios.

## Laboratorio 10.1

1. Inicia el comando **`dd if=/dev/zero of=/dev/null`** tres veces como trabajo en segundo plano.
2. Aumenta la prioridad de uno de estos comandos utilizando el valor de **`nice`** **`-5`**. Cambia de nuevo la prioridad del mismo proceso, pero esta vez utiliza el valor **`-15`**. Observa la diferencia.
3. Finaliza todos los procesos **`dd`** que acabas de iniciar.
4. Asegúrate de que **`tuned`** está instalado y activo, y establece el perfil que funcione mejor para una máquina virtual que se ejecuta en un portátil que no está conectado a una fuente de alimentación.

---

[← Cap. 09](09%20-%20Gesti%C3%B3n%20de%20Software.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 11 →](11%20-%20Trabajo%20con%20Systemd.md)
