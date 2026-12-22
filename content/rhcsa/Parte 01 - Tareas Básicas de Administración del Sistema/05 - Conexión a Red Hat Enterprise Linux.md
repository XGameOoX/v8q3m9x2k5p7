---
title: "Capítulo 5: Conexión a Red Hat Enterprise Linux"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 01 - Tareas Básicas de Administración del Sistema"
chapter: 5
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - ssh
  - cockpit
  - terminales
---

# Capítulo 5: Conexión a Red Hat Enterprise Linux

[← Cap. 04](04%20-%20Trabajo%20con%20Archivos%20de%20Texto.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 06 →](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos.md)

En este capítulo se tratan los siguientes temas:

- Trabajo en consolas locales
- Uso de SSH y utilidades relacionadas
- Uso de Cockpit

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Acceder a sistemas remotos usando SSH
- Iniciar sesión y cambiar de usuario en *targets* multiusuario
- Arrancar, reiniciar y apagar un sistema normalmente
- Transferir archivos de forma segura entre sistemas
- Configurar la autenticación basada en claves para SSH

Ya has aprendido cómo iniciar sesión en Linux desde un entorno gráfico. En este capítulo aprenderás otros métodos para acceder a una *shell* de Linux y empezar a trabajar. Aprenderás a trabajar desde consolas locales y mediante Secure Shell (SSH) para conectarte a Linux. También aprenderás a realizar algunas tareas básicas desde estos entornos.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer este capítulo completo con detenimiento o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de conocimientos respecto a los temas, lee el capítulo entero. La Tabla 5-1 enumera los encabezados principales de este capítulo y las preguntas correspondientes del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 5-1** Correspondencia entre secciones y preguntas de «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Trabajo en consolas locales | 1–5 |
| Uso de SSH y utilidades relacionadas | 6–8 |
| Uso de Cockpit | 9–10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que1)**. ¿Cuál es el término correcto para la siguiente descripción? ^ch05que1a

«Se utiliza para referirse a la pantalla física que estás mirando actualmente como usuario»

- **a**. Terminal
- **b**. Consola
- **c**. Shell
- **d**. Interfaz

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que2)**. ¿Cuál es el término correcto para la siguiente descripción? ^ch05que2a

«El entorno desde el cual se utiliza una *shell* donde los usuarios pueden introducir sus comandos»

- **a**. Terminal
- **b**. Consola
- **c**. Shell
- **d**. Interfaz

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que3)**. ¿Cuál es el término correcto para la siguiente descripción? ^ch05que3a

«El entorno que ofrece una línea de comandos en la que los usuarios escriben los comandos que desean utilizar»

- **a**. Terminal
- **b**. Consola
- **c**. Shell
- **d**. Interfaz

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que4)**. ¿Qué archivo de dispositivo está asociado a la consola virtual que se abre tras usar la secuencia de teclas `Alt-F6`? ^ch05que4a

- **a**. `/dev/console6`
- **b**. `/dev/tty6`
- **c**. `/dev/vty6`
- **d**. `/dev/pts/6`

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que5)**. ¿Cuál de los siguientes métodos abrirá un dispositivo pseudoterminal? (Elige dos). ^ch05que5a

- **a**. Iniciar sesión mediante una sesión SSH
- **b**. Pulsar `Alt-F2` para abrir un nuevo inicio de sesión no gráfico
- **c**. Escribir **`terminal`** en el menú de búsqueda y abrirlo
- **d**. Introducir tu nombre de usuario y contraseña en una consola no gráfica

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que6)**. ¿Cuál de las siguientes afirmaciones es verdadera sobre el acceso remoto a servidores Linux desde un entorno Windows? ^ch05que6a

- **a**. Abre una terminal de *shell* en Windows y escribe **`ssh`** para acceder de forma remota a servidores Linux. El comando **`ssh`** está disponible de forma predeterminada como parte del sistema operativo Windows.
- **b**. Configura el Acceso remoto en Windows si quieres acceder a servidores Linux que ejecuten el proceso `sshd`.
- **c**. Instala el programa PuTTY en Windows para acceder a los servicios `sshd` en Linux desde Windows.
- **d**. No puedes acceder de forma remota a equipos Linux desde Windows.

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que7)**. ¿Cuál es el nombre del archivo en el que se almacena la huella de clave pública (*public key fingerprint*) de los servidores SSH a los que te has conectado anteriormente? ^ch05que7a

- **a**. `/etc/ssh/remote_hosts`
- **b**. `/etc/ssh/known_hosts`
- **c**. `~/.ssh/remote_hosts`
- **d**. `~/.ssh/known_hosts`

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que8)**. ¿Cuál de las siguientes afirmaciones sobre la autenticación SSH basada en claves es verdadera? ^ch05que8a

- **a**. Después de crear el par de claves, debes copiar la clave privada al servidor remoto.
- **b**. Usa **`scp`** para copiar la clave pública al servidor remoto.
- **c**. Usa **`ssh-copy-id`** para copiar la clave pública al servidor remoto.
- **d**. Usa **`ssh-keygen`** en el servidor para generar un par de claves que coincida con las claves del cliente.

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que9)**. ¿A qué puerto hay que dirigirse para acceder a Cockpit? ^ch05que9a

- **a**. 7070
- **b**. 8080
- **c**. 9090
- **d**. 10001

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que10)**. ¿Cuál de las siguientes interfaces de Cockpit no proporciona opciones suficientes para completar tareas en el examen RHCSA? ^ch05que10a

- **a**. SELinux
- **b**. Gestión de almacenamiento
- **c**. Actualizaciones de software
- **d**. Registros (*Logs*)

---

## Temas fundamentales

## Trabajo en consolas locales

Ya has aprendido a iniciar sesión en Linux mediante una consola gráfica. En esta sección conocerás algunas posibilidades adicionales al trabajar tanto desde una consola gráfica de Linux como desde una consola Linux basada en texto.

Antes de entrar en detalles, conviene destacar la diferencia entre las palabras *[consola](../Ap%C3%A9ndices/Glosario.md#^gloss040)* y *[terminal](../Ap%C3%A9ndices/Glosario.md#^gloss262)*. En este libro sigo la noción habitual de consola como el entorno que el usuario está mirando. La consola es básicamente lo que ves cuando miras la pantalla de tu equipo.

> [!important] Tema clave

Una terminal es un entorno que se abre en la consola y proporciona acceso a una *shell* no gráfica, normalmente Bash. Este es el entorno de línea de comandos que se puede utilizar para escribir comandos. Una terminal puede ofrecerse a través de una ventana mientras se utiliza una consola gráfica, pero también puede abrirse como lo único que ves en una consola textual. Asimismo, puedes abrir una terminal remota mediante SSH.

En un entorno textual, las palabras *consola* y *terminal* son más o menos equivalentes. En un entorno gráfico, no lo son. Piénsalo así: puedes tener múltiples terminales abiertas en una consola, pero no puedes tener múltiples consolas abiertas en una sola terminal.

### Inicio de sesión en una consola local

A grandes rasgos, hay dos formas de identificarte ante un servidor Linux. A veces simplemente te sientas frente a la consola de Linux e inicias sesión de forma interactiva desde el indicador de inicio de sesión (*login prompt*) que se muestra. En otros casos, se establece una conexión remota. La segunda parte de este capítulo trata sobre el inicio de sesión desde una sesión remota; en esta parte aprenderás a trabajar desde una consola local.

Si un servidor Linux arranca con un entorno gráfico (el llamado *target* gráfico), verás una pantalla de inicio de sesión que te pide seleccionar un nombre de usuario e introducir una contraseña. Sin embargo, muchos servidores Linux no utilizan ningún entorno gráfico y presentan simplemente una consola basada en texto, como se muestra en la Figura 5-1.

![Figura 5-1 Inicio de sesión desde una consola de texto](../assets/05fig01.jpg)

***Figura 5-1** Inicio de sesión desde una consola de texto*

Para iniciar sesión desde una consola de texto, debes saber qué cuenta de usuario utilizar. En muchas instalaciones está disponible el usuario administrador sin restricciones `root`, pero usar esta cuenta para hacer tu trabajo no suele ser una buena idea. El usuario `root` no tiene limitaciones de acceso al sistema y, por lo tanto, puede causar muchos daños. Un pequeño error puede tener un impacto enorme. En versiones anteriores de RHEL, el usuario `root` venía habilitado de forma predeterminada. En RHEL 10, durante la instalación puedes indicar si el usuario `root` debe tener contraseña o no. Si el usuario `root` no recibe una contraseña, solo podrás iniciar sesión como un usuario administrador. Este es un usuario que obtendrá los superpoderes de `root` únicamente cuando utilice el comando **`sudo`**.

Aunque el usuario `root` esté habilitado, no deberías usarlo. Por lo general, es mejor iniciar sesión como uno de los usuarios definidos localmente, y existen muchas razones para hacerlo, entre ellas las siguientes:

- Iniciar sesión de esta manera hará más difícil cometer errores críticos.
- En muchas ocasiones, de todos modos no necesitarás permisos de `root`.
- Si solo permites el acceso a usuarios normales y no a `root`, un atacante se verá obligado a adivinar dos cosas diferentes: el nombre de ese usuario específico y la contraseña de ese usuario.
- Si de todas formas necesitas acceso de `root`, puedes usar el comando **`sudo -i`** desde el entorno del usuario local para abrir una *shell* de `root`. Ten en cuenta que solo puedes hacer esto si tienes privilegios de **`sudo`**, y tendrás que introducir la contraseña de tu usuario actual tras ejecutar el comando.
- Si conoces la contraseña del usuario `root`, usa **`su -`** para abrir una *shell* de `root`. Este comando solicitará la contraseña del usuario `root`, y podrás trabajar como `root` hasta que escribas **`exit`**. Observa que el comando **`sudo -i`** funciona únicamente para usuarios autorizados y no requiere que el usuario introduzca la contraseña de `root`; por esa razón, se considera más seguro.
- Puedes utilizar **`sudo`** para configurar tareas de administración específicas solo para usuarios concretos. Consulta el [Capítulo 6](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos.md), «[Gestión de usuarios y grupos](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos.md)», para obtener más información.

### Cambio entre terminales en un entorno gráfico

Cuando trabajas en un entorno gráfico, puedes abrir con relativa facilidad varios entornos de trabajo distintos, como diferentes ventanas de terminal en las que trabajar desde una *shell*. Haz clic en el icono del menú de Red Hat en la parte superior izquierda de la interfaz gráfica y, en la barra de búsqueda que aparece, escribe **`term`**, lo que mostrará un icono para abrir una terminal. Dado que las terminales se abren como una *[subshell](../Ap%C3%A9ndices/Glosario.md#^gloss251)*, no tienes que volver a iniciar sesión en cada terminal y obtendrás acceso con la misma cuenta de usuario que se utilizó originalmente para iniciar sesión en el entorno gráfico (véase la Figura 5-2).

![Figura 5-2 Uso de distintas ventanas de terminal desde el entorno gráfico](../assets/05fig02.jpg)

***Figura 5-2** Uso de distintas ventanas de terminal desde el entorno gráfico*

Trabajar desde un entorno gráfico resulta cómodo. Como administrador, puedes abrir varias ventanas de terminal y, en cada ventana de terminal, puedes usar el comando **`su -`** para abrir una *shell* en la que trabajar con una identidad de usuario diferente, o usar **`sudo -i`** para abrir una *shell* de `root`. De este modo, puedes probar funcionalidades con facilidad y ver los resultados de esas pruebas de inmediato. El Ejercicio 5-1 te guía a través de un escenario habitual en el que puedes hacer esto y comprobar lo práctico que resulta probar acciones desde una ventana de terminal mientras monitorizas desde otra.

> [!example] Ejercicio 5-1: Trabajo simultáneo desde varias ventanas de terminal
> 1. Inicia tu equipo y asegúrate de iniciar sesión con una cuenta de usuario que no sea `root` desde la ventana gráfica de inicio de sesión que aparece. Deberías tener un usuario local llamado **`student`** y una contraseña que puedes utilizar para este propósito.
> 2. Haz clic en el icono de Red Hat en la esquina superior izquierda de la pantalla y, en la barra de búsqueda, escribe **`term`**. A continuación, haz clic en el icono de la terminal para abrir una nueva ventana de terminal.
> 3. Desde el menú de hamburguesa en la esquina superior derecha, selecciona **New Window** (*Nueva ventana*).
> 4. Desde una de las ventanas de terminal, escribe el comando **`sudo -i`** e introduce la contraseña del usuario `student`. Luego escribe **`tail -f /var/log/secure`** para abrir un seguimiento en tiempo real sobre el archivo `/var/log/secure`, donde podrás monitorizar eventos de seguridad al instante.
> 5. Desde la otra ventana de terminal, escribe **`su -`**. Cuando se te pida una contraseña, normalmente introducirías la contraseña del usuario `root`. Introduce una contraseña incorrecta. Ten en cuenta que este método también funcionará aunque nunca hayas establecido una contraseña para `root`.
> 6. Ahora observa la terminal donde sigue abierto el seguimiento de `/var/log/secure`. Verás que se ha escrito un mensaje de error en este archivo.
> 7. Pulsa `Ctrl-C` para cerrar la sesión de **`tail -f`** sobre el archivo `/var/log/secure`.

### Trabajo con múltiples terminales en un entorno no gráfico

En la sección anterior aprendiste a trabajar con múltiples terminales en un entorno gráfico. Esta tarea es relativamente sencilla porque solo tienes que abrir una nueva ventana de terminal. En un entorno no gráfico solo hay disponible una interfaz de terminal, lo que dificulta un poco más trabajar en distintos entornos de *shell* de usuario.

Para ofrecer una opción que permita trabajar desde varias consolas en el mismo servidor, Linux utiliza el concepto de *terminal virtual* (*virtual terminal*). Esta característica te permite abrir seis ventanas de terminal distintas desde la misma consola al mismo tiempo y usar secuencias de teclas para desplazarte entre ellas. Para abrir estas ventanas de terminal, puedes usar las secuencias de teclas de `Alt-F1` a `Alt-F6`. Están disponibles las siguientes consolas virtuales:

- **F1:** Da acceso al inicio de sesión gráfico de GNOME Display Manager (GDM)
- **F2:** Proporciona acceso a la consola gráfica actual
- **F3–F6:** Dan acceso a consolas no gráficas

> [!tip] Consejo
> Una alternativa cómoda al uso de las secuencias de teclas `Alt`-Función la ofrece el comando **`chvt`**. Este comando te permite cambiar directamente a un entorno virtual diferente desde el entorno actual. Si te encuentras ahora mismo en una consola gráfica, abre una terminal y escribe **`chvt 4`**. Este comando te lleva a un indicador de inicio de sesión en la terminal virtual 4. Vuelve al entorno gráfico mediante el comando **`chvt 3`**, o usa **`chvt 1`** para regresar a la pantalla gráfica de inicio de sesión.

De estas consolas virtuales, la primera se utiliza como la consola predeterminada. Se conoce comúnmente como la *consola virtual tty1* y tiene un archivo de dispositivo correspondiente en el directorio `/dev` con el nombre `/dev/tty1`. Las demás consolas virtuales también tienen sus correspondientes archivos de dispositivo, numerados de `/dev/tty1` a `/dev/tty6`.

Cuando trabajas desde un entorno gráfico, también es posible abrir distintas consolas virtuales. Como las combinaciones entre la tecla `Alt` y las teclas de función suelen tener ya un significado en el entorno gráfico, necesitas utilizar en su lugar una combinación `Ctrl-Alt`-tecla de función. Por lo tanto, no uses `Alt-F4` para abrir `/dev/tty4` desde un entorno gráfico, sino `Ctrl-Alt-F4`. Para volver a la consola gráfica, puedes usar la secuencia de teclas `Alt-F3`. Las secuencias `Alt-F6` y `Ctrl-Alt-F6` son esencialmente lo mismo. Es importante usar también la tecla `Ctrl` al pasar de una interfaz gráfica (GUI) a un entorno de texto. Para regresar del entorno de texto al entorno GUI, el uso de la tecla `Ctrl` es opcional.

Ten en cuenta que si utilizas una máquina virtual, es probable que el sistema operativo anfitrión capture las secuencias de teclas `Ctrl-Alt`-Función. Tendrás que cambiar la configuración de tu software de virtualización para modificar ese comportamiento.

> [!note] Nota
> Hace mucho tiempo, los grandes ordenadores centrales se conectaban a terminales tontas (*dumb terminals*). Estos dispositivos consistían únicamente en un monitor y un teclado conectados a ellos. Desde cada una de estas terminales tontas podías iniciar una sesión de consola en el sistema operativo. En un servidor Linux moderno no hay terminales tontas conectadas; han sido reemplazadas por las terminales virtuales descritas aquí.

### Comprensión de los dispositivos pseudoterminal

Cada terminal utilizada en un entorno Linux tiene un archivo de dispositivo asociado. Acabas de aprender que las terminales iniciadas en un entorno no gráfico suelen referenciarse mediante los dispositivos `/dev/tty1` a `/dev/tty6`.

Para las ventanas de terminal que se inician desde un entorno gráfico, se abren pseudoterminales (*pseudo terminals*). Estas pseudoterminales se referencian mediante números dentro del directorio `/dev/pts`. Así, la primera ventana de terminal que se inicia desde un entorno gráfico aparece como `/dev/pts/1`, la segunda ventana de terminal aparece como `/dev/pts/2`, y así sucesivamente. En el Ejercicio 5-2 aprenderás a trabajar con estos dispositivos pseudoterminal y a ver qué usuario está activo en cada pseudoterminal.

> [!note] Nota
> En versiones anteriores de Linux, las pseudoterminales se veían como dispositivos `pty`. Estos tipos de terminales ahora están obsoletos y han sido sustituidos por los tipos de terminal `pts`, como se describió anteriormente.

> [!example] Ejercicio 5-2: Trabajo con pseudoterminales
> 1. Inicia sesión en la consola gráfica con una cuenta de usuario que no sea `root`.
> 2. Abre una ventana de terminal.
> 3. Desde la ventana de terminal, escribe **`w`**. Esto te dará un resumen de todos los usuarios que tienen sesión iniciada actualmente. Fíjate en la columna que indica la `tty` en la que están los usuarios; `tty2` hace referencia a la ventana de terminal.
> 4. Abre otra ventana de terminal gráfica. Escribe **`sudo -i`** para abrir una *shell* de `root`.
> 5. Escribe **`w`** para mostrar una vez más un resumen de todos los usuarios conectados actualmente. Observa que la segunda terminal no aparece como una cuenta de usuario adicional porque ambas se iniciaron desde la interfaz gráfica, que es `tty2`.

Llegado a este punto, ya sabes cómo trabajar con la consola, las terminales, las terminales virtuales y las pseudoterminales. En la sección «Uso de SSH y utilidades relacionadas» más adelante en este capítulo, usarás SSH para abrir sesiones de terminal en tu servidor. Esas sesiones también aparecerán como pseudoterminales.

### Arranque, reinicio y apagado de sistemas

Como administrador de un servidor Linux, de vez en cuando tendrás que *[reiniciar](../Ap%C3%A9ndices/Glosario.md#^gloss198)* el servidor Linux. Reiniciar un servidor no suele ser un requisito frecuente, pero puede facilitarte mucho el trabajo porque garantiza que todos los procesos y tareas que estaban ejecutándose en el servidor hayan vuelto a leer sus configuraciones y se hayan inicializado correctamente.

> [!tip] Consejo
> Reiniciar un servidor Linux es una tarea importante en el examen RHCSA. Todo lo que hayas configurado debe seguir funcionando después de que el servidor se haya reiniciado. Asegúrate de reiniciar al menos una vez durante el examen y también después de realizar modificaciones críticas en la configuración del servidor. Si tu servidor ya no puede reiniciar tras aplicar cambios críticos en su configuración, al menos sabrás dónde buscar para solucionar los problemas.

Para un administrador que conozca Linux muy a fondo, rara vez es necesario reiniciar un servidor. Los administradores experimentados a menudo pueden activar el parámetro adecuado para forzar a un proceso a volver a leer sus configuraciones. Sin embargo, existen algunos escenarios en los que incluso los administradores Linux experimentados tienen que reiniciar:

> [!important] Tema clave

- Para recuperarse de problemas graves como bloqueos del servidor y *kernel panics*
- Para aplicar actualizaciones del *kernel*
- Para aplicar cambios en módulos del *kernel* que se están utilizando actualmente y que, por tanto, no se pueden recargar fácilmente

Cuando se reinicia un servidor, todos los procesos en ejecución deben detenerse de forma ordenada. Si simplemente apagas el servidor desconectando el cable de alimentación, lo habitual es que se pierdan muchos datos. La razón es que los procesos que han escrito datos normalmente no los escriben directamente en el disco, sino que los almacenan en búferes de memoria (una caché), desde donde se confirman en el disco cuando resulta conveniente para el sistema operativo.

Para ejecutar un reinicio adecuado, debes avisar al proceso Systemd. El proceso *[Systemd](../Ap%C3%A9ndices/Glosario.md#^gloss256)* es el primer proceso que se inició cuando arrancó el servidor y es el responsable de gestionar todos los demás procesos, directa o indirectamente. En consecuencia, durante los reinicios o detenciones del sistema, el proceso Systemd debe asegurarse de que todos esos procesos se detengan. Para indicarle al proceso Systemd que esto debe suceder, puedes usar algunos comandos:

- **`systemctl reboot`** o **`reboot`**
- **`systemctl halt`** o **`halt`**
- **`systemctl poweroff`** o **`poweroff`**

Al detener una máquina, puedes usar el comando **`systemctl halt`** o el comando **`systemctl poweroff`**. La diferencia entre ambos comandos es que **`systemctl poweroff`** se comunica con la gestión de energía del equipo para cortar la alimentación de la máquina. Este intercambio a menudo no se produce al utilizar **`systemctl halt`**.

> [!note] Nota
> El uso de los métodos que se acaban de describir normalmente reiniciará o detendrá tu máquina. En algunos casos, es posible que estos comandos no funcionen. Para esos escenarios, también existe una opción de reinicio de emergencia. Utilizar esta opción puede resultar útil si el equipo no es físicamente accesible. Para forzar el reinicio de una máquina, desde una *shell* de `root` puedes escribir **`echo b > /proc/sysrq-trigger`**. Este comando reinicia el equipo de inmediato sin guardar nada. Ten en cuenta que este comando solo debe utilizarse si no existen otras opciones.

## Uso de SSH y utilidades relacionadas

En las secciones anteriores de este capítulo, aprendiste a acceder a un terminal si tienes acceso directo a la consola del servidor. Muchos administradores trabajan con servidores a los que no tienen acceso físico. Para gestionar estos servidores, normalmente se utiliza Secure Shell (SSH). En esta sección, aprenderás a trabajar con SSH.

En las distribuciones modernas de Linux, Secure Shell es el método habitual para acceder a otros equipos a través de la red. En SSH se utiliza criptografía para garantizar que te estás conectando al servidor previsto. Además, el tráfico viaja cifrado durante su transmisión.

### Acceso a sistemas remotos mediante SSH

Para acceder a un servidor mediante SSH, necesitas el proceso servidor `sshd`, así como un cliente SSH. En el servidor remoto al que deseas acceder, el servicio `sshd` debe estar en ejecución y ofreciendo servicio, lo cual hace en su puerto predeterminado 22, y no debe estar bloqueado por el firewall. Tras la instalación, Red Hat Enterprise Linux inicia el proceso `sshd` automáticamente y, de forma predeterminada, el firewall no lo bloquea.

Si el puerto SSH está abierto, puedes acceder a él usando el comando **`ssh`** desde la línea de comandos. De forma predeterminada, el comando **`ssh`** intenta alcanzar el proceso `sshd` en el puerto 22 del servidor. Si has configurado el proceso `sshd` para ofrecer sus servicios en un puerto diferente, utiliza **`ssh -p`** seguido del número de puerto al que deseas conectarte.

El comando **`ssh`** está disponible en todas las distribuciones de Linux, así como en equipos Apple Mac, donde puede ejecutarse desde un terminal de Mac.

Si tienes una versión de Windows que no cuenta con Windows Subsystem for Linux (WSL), el comando **`ssh`** no forma parte nativa del sistema operativo Windows. Si deseas acceder a servidores Linux mediante SSH desde un equipo con Windows, debes instalar un cliente SSH como PuTTY en Windows. Desde PuTTY se pueden establecer distintos tipos de sesiones remotas con equipos Linux. También existen clientes SSH alternativos para Windows, como MobaXterm, KiTTY, RemoteNG, Bitvise y Xshell.

Acceder a otro equipo Linux desde un terminal de Linux es relativamente sencillo. Solo tienes que escribir **`ssh`** seguido del nombre o la dirección IP del otro equipo Linux. Después de conectar, se te solicitará una contraseña si se emplea la configuración predeterminada. Esta es la contraseña de una cuenta de usuario con el mismo nombre que tu cuenta de usuario actual, la cual debe existir en el equipo remoto.

Al conectarse de forma remota a un servidor Linux, el cliente SSH intenta conectarse con la cuenta de usuario con la que has iniciado sesión actualmente en el equipo local. Si deseas conectarte con una cuenta de usuario diferente, puedes especificar el nombre de ese usuario en la línea de comandos con el formato `user@server`. Por ejemplo, si quieres establecer una sesión SSH como el usuario `anna` en un servidor remoto, escribe **`ssh anna@remoteserver`**. En el Ejercicio 5-3 aprenderás a iniciar sesión en un servidor remoto mediante SSH.

> [!example] Ejercicio 5-3: Uso de SSH para iniciar sesión en un servidor remoto
> Este ejercicio asume que hay un servidor remoto disponible y accesible. En este ejercicio, `server1` se utiliza como el servidor local y `server2` es el servidor remoto en el que el proceso `sshd` debe estar activo y en ejecución. Si no puedes acceder a un servidor remoto para realizar los pasos del ejercicio, puedes sustituir `server2` por `localhost` como alternativa. Es obvio que, al hacerlo, no iniciarás sesión en un servidor remoto, pero seguirás utilizando el comando **`ssh`** para conectarte a un proceso `sshd` y obtendrás la experiencia completa de trabajar con **`ssh`**.
>
> 1. Abre un shell de `root` en `server2`. Escribe **`systemctl status sshd`**. Esto debería mostrarte que el proceso `sshd` está actualmente activo y en ejecución.
> 2. Escribe **`ip a | grep 'inet'`**. (Observa el espacio entre **`inet`** y la comilla de cierre.) Fíjate en la dirección IPv4 que está usando actualmente tu servidor. En el resto de este ejercicio se asume que `server2` utiliza la dirección IP `192.168.4.220`. Sustituye esa dirección por la que hayas encontrado aquí.
> 3. Abre un shell como usuario sin privilegios en `server1`.
> 4. En `server1`, escribe **`ssh 192.168.4.220`**. Esto se conecta al proceso `sshd` en `server2` y abre un shell.
> 5. Antes de que se te solicite una contraseña, verás un mensaje que indica que no se puede establecer la autenticidad del host `192.168.4.220` (consulta el Ejemplo 5-1). Este mensaje aparece porque el host al que te conectas todavía no es conocido en tu host actual, lo que podría implicar un riesgo de seguridad. Escribe **`yes`** para continuar.
> 6. Cuando se te solicite, introduce la contraseña del usuario remoto. Después de introducirla, habrás iniciado sesión en `server2`.
> 7. Escribe **`w`**. Observa que la sesión SSH que acabas de abrir aparece simplemente como otra sesión de pseudoterminal, pero verás la dirección IP de origen en la columna `FROM`.
> 8. Escribe **`exit`** para cerrar la sesión SSH.

**Ejemplo 5-1** Mensaje de seguridad mostrado al iniciar sesión en un servidor remoto por primera vez

```bash
[student@localhost ~]$ ssh 192.168.29.161
The authenticity of host '192.168.29.161 (192.168.29.161)' can't be
established.
ED25519 key fingerprint is SHA256:+1vqdHo9iV/
  RNOq26LHsgcASPPW1ga6kxEVjYyAKWIk.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? y
```

> [!note] Nota
> En algunas ocasiones, usar **`ssh`** para acceder a un servidor puede resultar lento. Si quieres saber el motivo, utiliza la opción **`-v`** con el comando **`ssh`**. Este comando iniciará SSH en modo detallado (*verbose*) y mostrará todos los componentes individuales con los que se establece contacto. Al revisar estos componentes, podrás obtener un indicio de por qué tu servidor está respondiendo con lentitud.

El mensaje de seguridad del Ejemplo 5-1 se muestra porque nunca antes se ha establecido contacto con el servidor remoto y, por lo tanto, no hay forma de verificar su identidad. Después de conectarte al servidor remoto, se almacena la huella digital (*fingerprint*) de una clave pública en el archivo `~/.ssh/known_hosts`.

La próxima vez que te conectes al mismo servidor, esta huella digital se comparará con la clave de cifrado enviada por el servidor remoto para iniciar el contacto. Si la huella digital coincide, dejarás de ver este mensaje.

En algunos casos, la huella digital de la clave del host remoto no coincide con la huella digital almacenada localmente. Esta es una situación potencialmente peligrosa: en lugar de estar conectado al servidor previsto, podrías estar conectado al servidor de un atacante. Sin embargo, esta situación también ocurre si te conectas a una dirección IP a la que te habías conectado antes, pero que ahora está siendo utilizada por un servidor diferente, o si el servicio `sshd` ha sido eliminado y reinstalado.

Si encuentras una discrepancia de este tipo entre la clave de host presentada y la que tienes en caché, solo tienes que eliminar la huella digital de la clave del archivo `~/.ssh/known_hosts` en el equipo cliente. Puedes hacerlo fácilmente utilizando **`sed`**. Por ejemplo, usa **`sed -i -e '25d' ~/.ssh/known_hosts`** para eliminar la línea 25 del archivo `known_hosts` (suponiendo que esa sea la línea que contiene la clave errónea).

Como has podido notar, el comando **`ssh`** ofrece varias opciones. La Tabla 5-2 muestra algunas de las opciones más comunes disponibles.

> [!important] Tema clave

**Tabla 5-2** Opciones comunes de **`ssh`**

| Opción | Uso |
| --- | --- |
| **`-v`** | Modo detallado (*verbose*); muestra en detalle qué ocurre mientras se establece la conexión |
| **`-i`** | Especifica la clave privada SSH que se va a utilizar (se trata más adelante) |
| **`-p <PORT>`** | Se conecta a un servicio SSH que no está escuchando en el puerto predeterminado 22 |

### Transferencia segura de archivos entre sistemas

Si un host ejecuta el servicio `sshd`, dicho servicio también puede utilizarse para transferir archivos de forma segura entre sistemas. Para ello, puedes usar el comando **`scp`** si deseas copiar el archivo, o **`rsync`** si deseas sincronizarlo. Además, el comando **`sftp`** forma parte de la solución SSH y permite a los usuarios emplear una sintaxis de línea de comandos de tipo FTP para transferir archivos a través de `sshd`.

#### Uso de `scp` para copiar archivos de forma segura

El comando **`scp`** es similar al comando **`cp`**, que se utiliza para copiar archivos locales, pero incluye además soporte para trabajar con hosts remotos. Puedes usar **`scp`** para copiar archivos y subdirectorios hacia y desde hosts remotos. Por ejemplo, para copiar el archivo `/etc/hosts` al directorio `/tmp` en `server2` utilizando tu cuenta de usuario actual, ejecuta el siguiente comando:

```text
scp /etc/hosts server2:/tmp
```

También puedes utilizar **`scp`** para copiar una estructura completa de subdirectorios. Para hacerlo, utiliza la opción **`-r`**, como en el siguiente comando:

```text
scp -r server2:/etc/ /tmp
```

Ten en cuenta que el comando **`scp`** también puede configurarse para conectarse a un puerto SSH no predeterminado. Este detalle resulta algo confuso, pero para lograrlo con el comando **`scp`** necesitas la opción **`-P`** seguida del número de puerto al que deseas conectarte. Fíjate en que **`ssh`** utiliza **`-p`** (en minúscula) para especificar el puerto al que debe conectarse, mientras que el comando **`scp`** utiliza **`-P`** en mayúscula.

#### Uso de `sftp` para transferir archivos de forma segura

El comando **`sftp`** ofrece una alternativa para transferir archivos de forma segura. Mientras que el comando **`scp`** proporciona una interfaz similar a la del comando **`cp`**, el comando **`sftp`** ofrece una interfaz similar a la de FTP. Dado que incluso los servidores FTP modernos siguen transfiriendo contraseñas y otros datos sensibles sin cifrar, **`sftp`** debe considerarse como alternativa.

Al trabajar con **`sftp`**, abres una sesión de cliente FTP hacia el servidor remoto, donde el único requisito en dicho servidor es que tenga en ejecución el proceso `sshd`. Desde la sesión del cliente FTP, utilizas los comandos típicos de un cliente FTP, como **`put`** para subir un archivo o **`get`** para descargar un archivo.

Ten en cuenta que cuando trabajas con **`sftp`**, el directorio local es importante, aunque tras abrir la sesión FTP solo veas el directorio remoto en el servidor. Al descargar un archivo con el comando **`get`**, este se guardará en el directorio local actual, y al subir un archivo con **`put`**, el archivo se buscará en el directorio local. El Ejercicio 5-4 te ofrece un recorrido guiado sobre el uso del comando **`sftp`** (y a continuación se aborda el comando **`rsync`**).

> [!example] Ejercicio 5-4: Uso de SFTP para gestionar archivos en un servidor remoto
> 1. Desde un shell con `sudo`, añade una línea que asocie la dirección IP de `server2` al hostname `server2`.
> 2. Desde un terminal, escribe **`sftp student@server2`**. Esto te dará acceso a un prompt de SFTP abierto en `server2`.
> 3. Escribe **`ls`**. Verás los archivos en el directorio de trabajo actual del servidor remoto.
> 4. Escribe **`pwd`**. Esto muestra el directorio actual en el servidor remoto.
> 5. Escribe **`lpwd`**. Esto muestra tu directorio actual local.
> 6. Escribe **`lcd /tmp`**. Esto cambia el directorio actual local a `/tmp`.
> 7. Escribe **`put /etc/hosts`**. Este comando subirá el archivo `/etc/hosts` desde `server1` al directorio personal del usuario `student` en `server2`.
> 8. Escribe **`exit`** para cerrar tu sesión SFTP.

#### Uso de `rsync` para sincronizar archivos

El comando **`rsync`** utiliza SSH para sincronizar archivos entre un directorio remoto y un directorio local. La ventaja de sincronizar archivos es que solo es necesario tener en cuenta las diferencias. Así, por ejemplo, si sincronizas un archivo de 100 MiB en el que solo han cambiado unos pocos bloques desde la sincronización anterior, únicamente se sincronizarán los bloques modificados. Este enfoque también se conoce como sincronización diferencial (*delta sync*).

Cuando utilizas el comando **`rsync`**, dispones de múltiples opciones. La Tabla 5-3 ofrece una visión general.

**Tabla 5-3** Opciones comunes de **`rsync`**

| Opción | Uso |
| --- | --- |
| **`-r`** | Sincroniza todo el árbol de directorios |
| **`-l`** | Copia los symbolic links como symbolic links |
| **`-p`** | Conserva los permisos |
| **`-n`** | Realiza únicamente un simulacro (*dry run*), sin sincronizar realmente nada |
| **`-a`** | Utiliza el modo archivo (*archive mode*), garantizando así que se sincronicen árboles completos de subdirectorios y todas las propiedades de los archivos |
| **`-A`** | Utiliza el modo archivo y, además, sincroniza las ACL |
| **`-X`** | Sincroniza también el context de SELinux |

### Configuración de la autenticación basada en claves para SSH

Si se utiliza SSH en Internet, permitir inicios de sesión con contraseña puede no ser una buena idea. SSH es más seguro cuando se utilizan claves pública/privada para la autenticación. Este método de autenticación normalmente está habilitado de forma predeterminada porque es más seguro que la autenticación basada en contraseña. Solo si no es posible utilizarlo se recurre al inicio de sesión con contraseña. Lo único que debes hacer para habilitar el *[inicio de sesión basado en claves](../Ap%C3%A9ndices/Glosario.md#^gloss123)* es crear un par de claves; todo lo demás ya viene configurado de forma predeterminada.

Al utilizar la autenticación basada en claves pública/privada, el usuario que desea conectarse a un servidor genera un par de claves pública/privada. La clave privada debe mantenerse en secreto y nunca debe distribuirse. La *[clave pública](../Ap%C3%A9ndices/Glosario.md#^gloss194)* se almacena en el directorio personal del usuario de destino en el servidor SSH, dentro del archivo `.ssh/authorized_keys`.

Al autenticarse mediante pares de claves, el usuario genera un hash derivado de la *[clave privada](../Ap%C3%A9ndices/Glosario.md#^gloss187)*. Este hash se envía al servidor y, si en el servidor demuestra coincidir con la clave pública almacenada allí, el usuario queda autenticado.

### ¿Usar frases de contraseña (*passphrases*) o no?

Al crear un par de claves pública/privada, se te solicita una frase de contraseña (*passphrase*). Si deseas la máxima seguridad, debes introducir una frase de contraseña. Se te pedirá dicha frase de contraseña cada vez que utilices la clave privada para autenticarte en un host remoto. Ese enfoque es muy seguro, pero no resulta muy cómodo. Para crear una configuración que ofrezca la máxima comodidad, puedes simplemente pulsar la tecla Enter dos veces al generar el par de claves pública/privada para confirmar que no deseas establecer una frase de contraseña. Esta es una configuración habitual para la autenticación entre servidores en un entorno de confianza donde, de todos modos, no es posible el acceso externo.

Para crear un par de claves, utiliza el comando **`ssh-keygen`**. A continuación, utiliza el comando **`ssh-copy-id`** para copiar la clave pública al servidor de destino. En el Ejercicio 5-5 crearás un par de claves pública/privada para iniciar sesión en el host `server2`. (Si no hay ningún host remoto disponible, puedes usar `localhost` como alternativa para verificar el procedimiento.)

> [!example] Ejercicio 5-5: Conexión a un servidor remoto con claves pública/privada
> 1. En `server1`, abre un terminal.
> 2. Escribe **`ssh-keygen`**.
> 3. Cuando se te pregunte el nombre de archivo en el que guardar la clave (privada), acepta el nombre predeterminado `~/.ssh/id_ed25519`.
> 4. Cuando se te pida introducir una frase de contraseña (*passphrase*), pulsa Enter dos veces.
> 5. La clave privada se escribe ahora en el archivo `~/.ssh/id_ed25519` y la clave pública se escribe en el archivo `~/.ssh/id_ed25519.pub`.
> 6. Usa **`ssh-copy-id server2`** para copiar a `server2` la clave pública que acabas de crear. A continuación se te pedirá la contraseña del servidor remoto por última vez.
> 7. Después de copiar la clave pública, comprueba que efectivamente se puede utilizar para la autenticación. Para ello, escribe **`ssh server2`**. Ahora deberías autenticarte sin tener que introducir la contraseña de la cuenta de usuario remota.

Después de copiar la clave pública al host remoto, esta se escribirá en el archivo `~/.ssh/authorized_keys` de ese host. Ten en cuenta que, si varios usuarios utilizan claves para iniciar sesión con esa cuenta específica, el archivo `authorized_keys` puede contener muchas claves públicas. Asegúrate de no sobrescribirlo nunca, ya que eso también borraría todas las claves utilizadas por los demás usuarios.

## Uso de Cockpit

Para tener éxito con RHEL, necesitas aprender a usar la línea de comandos. Para facilitar el acceso a las tareas habituales, los administradores ocasionales pueden utilizar *Cockpit*. Cockpit es una interfaz basada en web que facilita la realización de tareas comunes a quienes no están acostumbrados a trabajar en la línea de comandos.

### Comprensión de Cockpit

Cockpit es proporcionado por el servicio de Systemd `cockpit`. Este servicio es activado por el socket de Systemd `cockpit`, que escucha continuamente el tráfico entrante en el puerto 9090 en RHEL. El puerto está accesible a través del firewall `firewalld` de forma predeterminada, por lo que todo lo que necesita hacer un usuario para acceder a Cockpit es abrir un navegador y conectarse al servidor de destino en el puerto 9090.

Para realizar tareas de administración, los usuarios deben iniciar sesión en Cockpit. Pueden hacerlo directamente como el usuario `root` (no recomendado) o utilizando cualquier usuario con permisos de `sudo`. En la Figura 5-3 puedes ver el aspecto de la interfaz de usuario de Cockpit tras iniciar sesión como un usuario distinto de `root`.

![Figura 5-3 Interfaz de usuario de Cockpit](../assets/05fig03.jpg)

***Figura 5-3** Interfaz de usuario de Cockpit*

Para obtener acceso administrativo completo en Cockpit, haz clic en **Turn on Administrator Access**, lo que te permite realizar tareas en las distintas categorías listadas.

### Realización de tareas comunes con Cockpit

Las tareas en Cockpit están organizadas en distintas categorías. Aparecen en el panel del lado izquierdo de la interfaz de Cockpit. Se ofrecen las siguientes categorías de tareas:

- **Overview:** Proporciona una visión general del estado actual del servidor.
- **Logs:** Ofrece una interfaz web para los eventos registrados recientemente. De forma predeterminada solo se muestran errores. Puedes utilizar la lista desplegable para ver también eventos de otras categorías.
- **Storage:** Da acceso a una amplia variedad de tareas relacionadas con el almacenamiento, incluidas opciones para supervisar el uso actual del almacenamiento y crear dispositivos de almacenamiento.
- **Networking:** Proporciona acceso a estadísticas de uso de red, así como a una amplia variedad de opciones de configuración de red.
- **Podman containers:** Permite gestionar y supervisar contenedores.
- **Accounts:** Proporciona acceso a opciones de gestión de cuentas, lo que permite crear nuevas cuentas de usuario y grupos, y gestionar cuentas existentes.
- **Services:** Da acceso a todos los tipos de unit de Systemd, como servicios, sockets, targets y más.
- **Applications:** Proporciona acceso a una interfaz que permite instalar aplicaciones adicionales para gestionarlas desde Cockpit, como gestión de archivos, gestión de clústeres de alta disponibilidad (HA) y gestión de modo de imagen (*image mode*).
- **Diagnostics reports:** Permite generar un informe para su análisis posterior por parte del soporte de Red Hat.
- **Kernel dump:** Ofrece una opción para configurar el volcado automático del kernel (*kernel dump*), que alerta al personal de soporte cualificado sobre qué ha fallado si tu servidor sufre un bloqueo crítico (*crash*).
- **SELinux:** Da acceso a un número limitado de tareas relacionadas con SELinux.
- **Software updates:** Permite gestionar las actualizaciones del software instalado en tu sistema.
- **Subscription:** Proporciona acceso a la interfaz de Red Hat Subscription Manager.
- **Terminal:** Da acceso a un terminal.

La mejor forma de conocer Cockpit es explorar todas sus opciones. Navega por la interfaz, prueba las distintas funciones y valora por ti mismo cuáles te resultan útiles. No obstante, debes tener en cuenta que no es posible aprobar el examen RHCSA utilizando únicamente Cockpit.

## Resumen

En este capítulo aprendiste a conectarte a Red Hat Enterprise Linux 10 y a realizar tareas de administración. Aprendiste la diferencia entre consolas, terminales y shells, así como a configurar sesiones de terminal tanto locales como remotas. También aprendiste a usar SSH para conectarte a un servidor remoto y a copiar archivos de forma segura entre servidores, además de conocer la interfaz web Cockpit.

---

## Tareas de preparación para el examen

Como se menciona en la sección «Cómo usar este libro» de la Introducción, dispones de varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria en el [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 5-4 ofrece una referencia de estos temas clave y la página en la que se encuentra cada uno.

> [!important] Tema clave

**Tabla 5-4** Temas clave del Capítulo 5

| Elemento de tema clave | Descripción |
| --- | --- |
| Párrafo | Definiciones de los términos *consola* y *terminal* |
| Lista | Situaciones que normalmente requieren reiniciar un servidor |
| Tabla 5-2 | Opciones comunes de **`ssh`** |

## Completa las tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de respuestas de las tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completadas para comprobar tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[consola](../Ap%C3%A9ndices/Glosario.md#^gloss040)

[terminal](../Ap%C3%A9ndices/Glosario.md#^gloss262)

[subshell](../Ap%C3%A9ndices/Glosario.md#^gloss251)

[reboot](../Ap%C3%A9ndices/Glosario.md#^gloss198)

[Systemd](../Ap%C3%A9ndices/Glosario.md#^gloss256)

[inicio de sesión basado en claves](../Ap%C3%A9ndices/Glosario.md#^gloss123)

[clave pública](../Ap%C3%A9ndices/Glosario.md#^gloss194)

[clave privada](../Ap%C3%A9ndices/Glosario.md#^gloss187)

Cockpit

## Preguntas de repaso

Las preguntas siguientes utilizan un formato abierto pensado para ayudarte a evaluar tu dominio de los conceptos, la terminología y la amplitud de tus conocimientos. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que-R1)**. ¿Qué es la consola? ^ch05que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que-R2)**. En un servidor que actualmente tiene una interfaz gráfica operativa, te encuentras en un prompt de inicio de sesión en modo texto. ¿Qué secuencia de teclas utilizas para volver a tu trabajo actual en la interfaz gráfica? ^ch05que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que-R3)**. ¿Qué comando o comandos muestran a todos los usuarios que tienen actualmente una sesión de terminal abierta en un servidor Linux? ^ch05que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que-R4)**. En un servidor donde no hay ninguna GUI operativa, ¿cuál esperarías que fuera el nombre de dispositivo utilizado por la primera sesión SSH que se abra en ese servidor? ^ch05que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que-R5)**. ¿Qué comando utilizarías para obtener información detallada sobre lo que está haciendo SSH durante el inicio de sesión? ^ch05que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que-R6)**. ¿Cómo se llama el archivo en el que el cliente SSH guarda información sobre los hosts con los que se ha conectado previamente? ^ch05que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que-R7)**. ¿Cómo copias el archivo `/etc/hosts` al directorio `/tmp` en `server2` utilizando el nombre de usuario `lisa`? ^ch05que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que-R8)**. ¿Cómo se llama el archivo en el que se almacenan las claves públicas de los usuarios remotos que desean iniciar sesión en esta máquina mediante autenticación basada en claves? ^ch05que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que-R9)**. ¿Qué comando te permite generar un par de claves pública/privada de SSH? ^ch05que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch05que-R10)**. ¿Qué unit de Systemd se utiliza para ofrecer los servicios de Cockpit? ^ch05que-R10a

---

## Laboratorios de fin de capítulo

Los laboratorios de fin de capítulo te ayudan a practicar lo que aprendiste a lo largo del capítulo. El primer laboratorio trata sobre cómo conectarse a RHEL 10 de forma local y el segundo laboratorio trata sobre cómo usar SSH para iniciar sesión en un servidor remoto.

## Laboratorio 5.1

1. Inicia sesión en la consola local en `server1`. Asegúrate de que `server1` *ya no* muestre una interfaz gráfica, sino únicamente un prompt de inicio de sesión en modo texto.
2. Inicia sesión desde ese entorno y activa `tty6`. Desde `tty6`, vuelve a activar la interfaz gráfica y utiliza la secuencia de teclas correcta para cambiar a la interfaz gráfica.

## Laboratorio 5.2

1. Configura la autenticación basada en SSH. Desde `server2`, utiliza SSH para conectarte a `server1`.
2. Configura la autenticación basada en claves de modo que no sea necesario introducir ninguna contraseña al conectarse al servidor remoto.

---

[← Cap. 04](04%20-%20Trabajo%20con%20Archivos%20de%20Texto.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 06 →](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos.md)
