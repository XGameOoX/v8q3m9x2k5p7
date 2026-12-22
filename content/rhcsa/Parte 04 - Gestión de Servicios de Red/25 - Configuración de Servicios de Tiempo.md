---
title: "Capítulo 25: Configuración de Servicios de Tiempo"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 04 - Gestión de Servicios de Red"
chapter: 25
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - chrony
  - ntp
  - tiempo
---

# Capítulo 25: Configuración de Servicios de Tiempo

[← Cap. 24](24%20-%20Acceso%20a%20Almacenamiento%20en%20Red.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 26 →](26%20-%20Preparaci%C3%B3n%20Final.md)

En este capítulo se tratan los siguientes temas:

- Comprensión de la hora local
- Uso de Network Time Protocol
- Gestión de la hora en Red Hat Enterprise Linux

En este capítulo se cubre el siguiente objetivo del examen RHCSA:

- Configurar clientes de servicios de tiempo

Un número cada vez mayor de servicios ofrecidos a través de servidores Linux depende de la correcta configuración de la hora en el servidor. Piensa en servicios como la sincronización de bases de datos, la autenticación Kerberos y muchos otros. En este capítulo aprenderás cómo se configura la hora en un servidor Linux.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer todo este capítulo en profundidad o saltar a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de conocimientos de los temas, lee el capítulo completo. La Tabla 25-1 enumera los apartados principales de este capítulo y sus correspondientes preguntas del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 25-1** Correspondencia entre secciones y preguntas de «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Comprensión de la hora local | 1–2 |
| Uso de Network Time Protocol | 4–5 |
| Gestión de la hora en Red Hat Enterprise Linux | 3, 6–10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que1)**. Cuando se inicia un sistema, ¿de dónde obtiene inicialmente la hora del sistema? ^ch25que1a

- **a**. NTP
- **b**. Hora de software
- **c**. El reloj de hardware
- **d**. Hora de red

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que2)**. ¿Cuál de las siguientes afirmaciones *no* es cierta acerca de la hora local? ^ch25que2a

- **a**. La hora local es la hora actual en la zona horaria actual.
- **b**. En la hora local se tiene en cuenta el horario de verano (DST).
- **c**. La hora del sistema normalmente debe corresponder a la hora local actual.
- **d**. La hora de hardware normalmente corresponde a la hora local actual.

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que3)**. ¿Cuál es el comando recomendado en RHEL 10 para establecer la zona horaria local? ^ch25que3a

- **a**. **`hwclock`**
- **b**. **`tz`**
- **c**. **`date`**
- **d**. **`timedatectl`**

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que4)**. ¿Qué tipo de reloj recomendarías en un servidor que *no* está conectado a ningún otro servidor, pero que necesita configurarse con la hora más precisa posible? ^ch25que4a

- **a**. RTC
- **b**. UTC
- **c**. Un reloj atómico
- **d**. NTP

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que5)**. ¿Qué archivo de configuración contiene la lista predeterminada de servidores NTP que deben consultarse en RHEL 10? ^ch25que5a

- **a**. `/etc/ntp/ntp.conf`
- **b**. `/etc/ntp.conf`
- **c**. `/etc/chrony/chronyd.conf`
- **d**. `/etc/chrony.conf`

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que6)**. ¿Cuál de las siguientes opciones muestra la sintaxis correcta para establecer la hora actual del sistema a las 9:30 p. m.? ^ch25que6a

- **a**. **`date 9:30`**
- **b**. **`date --set 9.30 PM`**
- **c**. **`date -s 21:30`**
- **d**. **`date 2130`**

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que7)**. ¿Qué comando traduce correctamente el tiempo epoch a formato legible por humanos? ^ch25que7a

- **a**. **`date --date '@1420987251'`**
- **b**. **`time --date '\$1420987251'`**
- **c**. **`time --date '#1420987251'`**
- **d**. **`time --date '1420987251'`**

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que8)**. ¿Qué comando utilizas para establecer la hora del sistema según la hora de hardware actual? ^ch25que8a

- **a**. **`hwclock --hctosys`**
- **b**. **`hwclock --systohc`**
- **c**. **`date --set-hc`**
- **d**. **`ntpdate`**

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que9)**. ¿Qué comando te permite mostrar la información actual que incluye la hora local, la hora de hardware y la zona horaria en la que se encuentra el sistema? ^ch25que9a

- **a**. **`timedatectl --all`**
- **b**. **`timedatectl --tz`**
- **c**. **`timedatectl -ht`**
- **d**. **`timedatectl`**

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que10)**. ¿Qué comando puedes usar para verificar que un cliente de tiempo que ejecuta el servicio chrony se ha sincronizado correctamente? ^ch25que10a

- **a**. **`timedatectl`**
- **b**. **`chronyc sources`**
- **c**. **`systemctl chrony status`**
- **d**. **`chronyc status`**

---

## Temas fundamentales

## Comprensión de la hora local

> [!important] Tema clave

Cuando arranca un servidor Linux, se lee el reloj de hardware, también denominado `*[reloj en tiempo real (RTC)](../Ap%C3%A9ndices/Glosario.md#^gloss197)*`. Este reloj suele residir en el hardware del equipo y la hora que define se conoce como `*[hora de hardware](../Ap%C3%A9ndices/Glosario.md#^gloss099)*`. Por lo general, el reloj de hardware es un circuito integrado en la placa base que es completamente independiente del estado actual del sistema operativo y sigue funcionando incluso cuando el equipo está apagado, siempre que la batería de la placa base o la fuente de alimentación lo alimente. Del reloj de hardware obtiene el sistema su ajuste horario inicial.

La hora del reloj de hardware en servidores Linux suele configurarse en `*[Tiempo Universal Coordinado (UTC)](../Ap%C3%A9ndices/Glosario.md#^gloss046)*`. UTC es una hora que es igual en todo el planeta y, a partir de UTC, se calcula la hora local actual. (Más adelante en este capítulo aprenderás cómo funciona esto).

> [!important] Tema clave

El sistema operativo mantiene la `*[hora del sistema](../Ap%C3%A9ndices/Glosario.md#^gloss255)*`. Una vez que el sistema ha arrancado, el reloj del sistema es completamente independiente del reloj de hardware. Por lo tanto, cuando se modifica la hora del sistema, la nueva hora del sistema no se sincroniza automáticamente con el reloj de hardware.

La hora del sistema que mantiene el sistema operativo se guarda en UTC. Las aplicaciones que se ejecutan en el servidor convierten la hora del sistema a hora local. La hora local es la hora real en la zona horaria actual. En la hora local se tiene en cuenta el horario de verano (DST, *daylight saving time*) para mostrar siempre una hora precisa para ese sistema. La Tabla 25-2 ofrece una visión general de los diferentes conceptos que intervienen en la gestión de la hora en Linux.

> [!important] Tema clave

**Tabla 25-2** Comprensión de la hora en Linux

| Concepto | Explicación |
| --- | --- |
| Reloj de hardware (*hardware clock*) | El reloj de hardware que reside en la placa principal de un sistema informático |
| Reloj en tiempo real (*real-time clock*, RTC) | Igual que el reloj de hardware |
| Hora del sistema (*system time*) | La hora que mantiene el sistema operativo |
| Reloj de software (*software clock*) | Similar a la hora del sistema |
| Tiempo Universal Coordinado (UTC) | Una hora estándar a nivel mundial |
| Horario de verano (*daylight saving time*, DST) | Cálculo que se realiza para cambiar la hora automáticamente cuando se producen cambios de horario de verano |
| Hora local (*local time*) | La hora que corresponde a la hora en la zona horaria actual |

## Uso de Network Time Protocol

Como aprendiste, la hora actual del sistema se basa en un reloj de hardware. Este reloj de hardware suele formar parte de la placa base del equipo y puede ser poco fiable. Debido a su posible falta de fiabilidad, es buena idea usar la hora procedente de una fuente más fiable. En términos generales, hay dos soluciones disponibles.

Una opción es adquirir un reloj de hardware más fiable. Puede ser, por ejemplo, un reloj atómico muy preciso conectado directamente a tu equipo. Cuando se utiliza un reloj tan fiable, se garantiza una mayor precisión de la hora del sistema. Usar un reloj de hardware externo es una solución habitual para garantizar que se mantenga la hora del centro de datos, incluso si la conexión con redes externas para la `*[sincronización de hora](../Ap%C3%A9ndices/Glosario.md#^gloss265)*` no está disponible temporalmente.

Otra solución más común es configurar tu servidor para usar `*[Network Time Protocol (NTP)](../Ap%C3%A9ndices/Glosario.md#^gloss151)*`. NTP es un método para mantener la hora del sistema que se proporciona a través de servidores NTP en Internet. Es una solución sencilla para proporcionar una hora precisa a los servidores porque la mayoría de los servidores ya están conectados a Internet.

Para determinar qué servidor NTP de Internet debe utilizarse, se emplea el concepto de *stratum*. El `*[stratum](../Ap%C3%A9ndices/Glosario.md#^gloss249)*` define la fiabilidad de una fuente de tiempo NTP. Cuanto menor es el *stratum*, más fiable es. Normalmente, los servidores de hora de Internet utilizan *stratum* 1 o 2. Al configurar servidores de hora locales, puedes usar un número de *stratum* más alto para configurar el servidor de hora local como respaldo, de modo que nunca se utilice cuando la hora de Internet esté disponible.

Es una buena práctica, por ejemplo, establecer *stratum* 5 en un servidor de hora local con un reloj de hardware muy fiable y *stratum* 8 en un servidor de hora local que no sea muy fiable. Puede usarse un ajuste de *stratum* 10 para el reloj local en cada nodo que utilice hora NTP. Esta configuración permite que el servidor siga teniendo la hora sincronizada cuando no haya conexión externa disponible. Los relojes que quieren indicar que no deben utilizarse para la sincronización de hora emplean *stratum* 15.

> [!important] Tema clave

Configurar un servidor para usar la hora NTP en RHEL 10 es sencillo si el servidor ya está conectado a Internet. Si es así, el archivo `/etc/chrony.conf` viene configurado con una lista estándar de servidores NTP en Internet que deben consultarse. Lo único que tiene que hacer el administrador es activar NTP mediante **`timedatectl set-ntp 1`**.

## Gestión de la hora en Red Hat Enterprise Linux

En la gestión de la hora en Red Hat Enterprise Linux intervienen distintos comandos. La Tabla 25-3 ofrece una visión general.

> [!important] Tema clave

**Tabla 25-3** Comandos relacionados con la gestión de la hora en RHEL 10

| Comando | Descripción breve |
| --- | --- |
| **`date`** | Gestiona la hora local |
| **`hwclock`** | Gestiona la hora de hardware |
| **`timedatectl`** | Desarrollado para gestionar todos los aspectos de la hora en RHEL 7 y versiones posteriores |

> [!important] Tema clave

En un sistema Linux, la hora se calcula como un desplazamiento respecto al tiempo epoch. El `*[tiempo epoch](../Ap%C3%A9ndices/Glosario.md#^gloss068)*` es el número de segundos transcurridos desde el 1 de enero de 1970 en UTC. En algunos registros (como `/var/log/audit/audit.log`), encontrarás marcas de tiempo en tiempo epoch y no en formato legible por humanos. Para convertir una marca de tiempo epoch de este tipo a formato legible por humanos, puedes usar la opción **`--date`**, seguida de la cadena epoch comenzando por una `@`:

```text
date --date '@1420987251'
```

El uso del tiempo epoch también genera un posible problema de temporización en Linux. En un sistema de 32 bits, el número de segundos que pueden contarse en el campo reservado para la notación de tiempo se superará en 2037. (Prueba a establecer la hora en algún momento de 2050 si estás en un *kernel* de 32 bits; no funcionará). Sin embargo, los sistemas de 64 bits pueden direccionar el tiempo hasta bien entrado el siglo XXII.

### Uso de date

El comando **`date`** te permite gestionar la hora del sistema. También puedes usarlo para mostrar la hora actual en diferentes formatos. A continuación se enumeran algunos ejemplos comunes de uso de **`date`**:

- **`date`**: muestra la hora actual del sistema
- **`date +%d-%m-%y`**: muestra el día del mes, el mes y el año actuales del sistema
- **`date -s 16:03`**: establece la hora actual a las 4:03 p. m.

### Uso de hwclock

El comando **`date`** te permite establecer y mostrar la hora actual del sistema. Usar el comando **`date`** no cambiará la hora de hardware que utiliza tu sistema. Para gestionar la hora de hardware, puedes emplear el comando **`hwclock`**. El comando **`hwclock`** tiene muchas opciones, algunas de las cuales resultan de especial interés:

- **`hwclock --systohc`**: sincroniza la hora actual del sistema con el reloj de hardware
- **`hwclock --hctosys`**: sincroniza la hora actual del reloj de hardware con el reloj del sistema

### Uso de timedatectl

El comando **`timedatectl`** se introdujo en RHEL 7; te permite gestionar muchos aspectos de la hora. Como se muestra en el Ejemplo 25-1, cuando se usa sin argumentos, este comando muestra información detallada sobre la fecha y hora actuales. También muestra la zona horaria en la que se encuentra tu sistema, además de información sobre el uso de `*[hora de red](../Ap%C3%A9ndices/Glosario.md#^gloss150)*` NTP y sobre el uso del horario de verano (DST).

**Ejemplo 25-1** Uso de **`timedatectl`** para obtener información detallada sobre la configuración horaria actual

```bash
[root@server1 ~]# timedatectl
                 Local time: Thu 2025-10-23 08:34:47 EDT
             Universal time: Thu 2025-10-23 12:34:47 UTC
                   RTC time: Thu 2025-10-23 12:34:48
                  Time zone: America/New_York (EDT, -0400)
System clock synchronized: yes
               NTP service: active
           RTC in local TZ: no
```

El comando **`timedatectl`** funciona con subcomandos para realizar operaciones de tiempo. La Tabla 25-4 ofrece una visión general de los comandos relevantes.

> [!important] Tema clave

**Tabla 25-4** Resumen de comandos de **`timedatectl`**

| Comando | Explicación |
| --- | --- |
| **`status`** | Muestra la configuración horaria actual |
| **`set-time TIME`** | Establece la hora actual |
| **`set-timezone ZONE`** | Establece la zona horaria actual |
| **`list-timezone`** | Muestra una lista de todas las zonas horarias |
| **`set-local-rtc [0\|1]`** | Controla si el RTC (reloj de hardware) está en hora local |
| **`set-ntp [0\|1]`** | Controla si NTP está habilitado |

El comando **`timedatectl`** se desarrolló como una solución genérica para gestionar la hora en RHEL. Tiene algunas funciones que se ofrecen mediante otros comandos, pero el propósito del comando es sustituir con el tiempo a otros comandos utilizados para gestionar la configuración de fecha y hora. Cuando usas **`timedatectl`** para activar la hora NTP, este se comunica con el proceso **`chronyd`**. El Ejercicio 25-1 te guía por algunas opciones habituales para gestionar la hora en un servidor RHEL 10.

> [!example] Ejercicio 25-1: Gestión de la hora local
> 1. Abre una *shell* de root y escribe **`date`**.
> 2. Escribe **`hwclock`** y comprueba si muestra aproximadamente la misma hora que **`date`** en el paso 1.
> 3. Escribe **`timedatectl status`** para mostrar la configuración horaria actual.
> 4. Escribe **`timedatectl list-timezones`** para mostrar una lista de todas las definiciones de zonas horarias.
> 5. Escribe **`timedatectl set-timezone Europe/Amsterdam`** para establecer la zona horaria actual en Ámsterdam.
> 6. Escribe **`timedatectl show`** y observa las diferencias con la salida anterior.
> 7. Escribe **`timedatectl set-ntp 1`** para activar el uso de NTP. Es posible que veas el error «failed to issue method call». Si obtienes este mensaje, escribe **`dnf -y install chrony`** e inténtalo de nuevo.
> 8. Abre el archivo de configuración `/etc/chrony.conf` y busca la línea `pool`. Esta se utiliza para especificar el grupo (*pool*) de servidores NTP que debe usarse para la sincronización horaria NTP.
> 9. Escribe **`systemctl status chronyd`** y verifica que el servicio chrony esté iniciado y habilitado. Si no es así, usa **`systemctl start chronyd; systemctl enable chronyd`** para asegurarte de que esté operativo.
> 10. Escribe **`systemctl status -l chronyd`** y lee la información de estado. El Ejemplo 25-2 te muestra qué aspecto debería tener la salida del comando.

**Ejemplo 25-2** Supervisión del estado actual de la sincronización horaria

```bash
[root@server1 ~]# systemctl status -l chronyd
• chronyd.service - NTP client/server
     Loaded: loaded (/usr/lib/systemd/system/chronyd.service; enabled;
preset: enabled)
     Active: active (running) since Mon 2025-10-20 12:09:07 EDT; 2
days ago
 Invocation: d43984e5351f4f33a7532ead091ba239
       Docs: man:chronyd(8)
             man:chrony.conf(5)
    Process: 926 ExecStart=/usr/sbin/chronyd $OPTIONS (code=exited,
status=0/SUCCESS)
   Main PID: 967 (chronyd)
      Tasks: 1 (limit: 22704)
     Memory: 4.1M (peak: 4.6M)
        CPU: 86ms
     CGroup: /system.slice/chronyd.service
             └─967 /usr/sbin/chronyd -F 2
Oct 22 01:00:29 server2.example.com chronyd[967]: Forward time jump
detected!
Oct 22 02:23:51 server2.example.com chronyd[967]: Forward time jump
detected!
Oct 22 15:44:55 server2.example.com chronyd[967]: Forward time jump
detected!
Oct 22 18:00:41 server2.example.com chronyd[967]: Forward time jump
detected!
Oct 22 20:25:21 server2.example.com chronyd[967]: Forward time jump
detected!
Oct 22 22:47:40 server2.example.com chronyd[967]: Forward time jump
detected!
Oct 23 00:50:08 server2.example.com chronyd[967]: Forward time jump
detected!
Oct 23 02:06:15 server2.example.com chronyd[967]: Forward time jump
detected!
Oct 23 03:14:24 server2.example.com chronyd[967]: Forward time jump
detected!
Oct 23 08:15:19 server2.example.com chronyd[967]: Forward time jump
detected!
```

### Gestión de la configuración de zona horaria

Entre servidores Linux, la hora se comunica normalmente en UTC. De este modo, los servidores situados en distintas zonas horarias pueden utilizar los mismos ajustes horarios, lo que facilita mucho la gestión del tiempo en grandes organizaciones. Sin embargo, para ponérselo más fácil a los usuarios finales, también debe configurarse la hora local. Para ello, es necesario seleccionar la zona horaria adecuada.

En Red Hat Enterprise Linux 10 dispones de tres enfoques para establecer la zona horaria local correcta:

- Ve al directorio `/usr/share/zoneinfo`, donde encontrarás distintos subdirectorios que contienen archivos para cada zona horaria definida. Para establecer la zona horaria local en un servidor, puedes crear un *symbolic link* con el nombre `/etc/localtime` hacia el archivo de zona horaria correspondiente. Por ejemplo, si quieres establecer la hora local a la hora de Los Ángeles, utiliza **`ln -sf /usr/share/zoneinfo/America/Los_Angeles /etc/localtime`**.
- Utiliza la utilidad **`tzselect`**. Esta herramienta inicia la interfaz que se muestra en el Ejemplo 25-3, desde la cual se pueden seleccionar la región y la configuración regional adecuadas.
- Utiliza **`timedatectl`** para establecer la información de zona horaria; este es el método recomendado.

**Ejemplo 25-3** Selección de la zona horaria mediante **`tzselect`**

```bash
[root@localhost ~]# tzselect
Please identify a location so that time zone rules can be set
  correctly.
Please select a continent, ocean, "coord", or "TZ".
 1) Africa
 2) Americas
 3) Antarctica
 4) Asia
 5) Atlantic Ocean
 6) Australia
 7) Europe
 8) Indian Ocean
 9) Pacific Ocean
10) coord - I want to use geographical coordinates.
11) TZ - I want to specify the time zone using the Posix TZ format.
#? 1
Please select a country whose clocks agree with yours.
 1) Algeria              20) Gambia           39) Sao Tome & Principe
 2) Angola               21) Ghana            40) Senegal
 3) Benin                22) Guinea           41) Sierra Leone
 4) Botswana             23) Guinea-Bissau    42) Somalia
 5) Burkina Faso         24) Kenya            43) South Africa
 6) Burundi              25) Lesotho          44) South Sudan
 7) Côte d’Ivoire        26) Liberia          45) Spain
 8) Cameroon             27) Libya            46) St Helena
 9) Central African Rep. 28) Madagascar       47) Sudan
10) Chad                 29) Malawi           48) Swaziland
11) Comoros              30) Mali             49) Tanzania
12) Congo (Dem. Rep.)    31) Mauritania       50) Togo
13) Congo (Rep.)         32) Mayotte          51) Tunisia
14) Djibouti             33) Morocco          52) Uganda
15) Egypt                34) Mozambique       53) Western Sahara
16) Equatorial Guinea    35) Namibia          54) Zambia
17) Eritrea              36) Niger            55) Zimbabwe
18) Ethiopia             37) Nigeria
19) Gabon                38) Rwanda
#? 54
The following information has been given:
         Zambia
         Central Africa Time

Therefore TZ='Africa/Maputo' will be used.
Selected time is now: Mon Jul 22 12:03:41 CAT 2019.
Universal Time is now: Mon Jul 22 10:03:41 UTC 2019.
Is the above information OK?
1) Yes
2) No
#? 1

You can make this change permanent for yourself by appending the line
  TZ='Africa/Maputo'; export TZ to the file '.profile' in your home
  directory; then log out and log in again.
Here is that TZ value again, this time on standard output so that you
  can use the /usr/bin/tzselect command in shell scripts: Africa/
Maputo
```

### Configuración de clientes de servicios de tiempo

De forma predeterminada, el servicio **`chrony`** está configurado para obtener la hora correcta desde Internet. Como configuración predeterminada, se utilizan los servidores de tiempo altamente fiables de [pool.ntp.org](http://pool.ntp.org) para sincronizar la hora. Sin embargo, en un entorno corporativo no siempre es deseable que los clientes de tiempo salgan a Internet, por lo que en su lugar deben usarse servicios de tiempo locales. Esto puede configurarse realizando una sencilla modificación en el archivo de configuración `chrony.conf`.

De forma predeterminada, el archivo de configuración `chrony.conf` contiene la línea `pool` [2.rhel.pool.ntp.org](http://2.rhel.pool.ntp.org). Si comentas esta línea poniendo una almohadilla delante y añades la línea `server` `yourtimeserver.example.com`, se utilizará tu servidor de tiempo en lugar de los servidores de [pool.ntp.org](http://pool.ntp.org). El Ejercicio 25-2 explica cómo realizar esta modificación. Ten en cuenta que este ejercicio requiere acceso a dos servidores, en los que `server1` se configura como servidor de tiempo y `server2` se configura como cliente de tiempo.

> [!example] Ejercicio 25-2: Configuración de un cliente de hora NTP
> 1. En `server1`, abre una *shell* de root y usa **`vim /etc/chrony.conf`** para editar el archivo de configuración principal de chrony.
> 2. Deshabilita la línea `pool` [2.rhel.pool.ntp.org](http://2.rhel.pool.ntp.org) poniendo un signo `#` delante de ella.
> 3. Incluye la línea **`allow 192.168.0.0/16`** para permitir el acceso desde todos los clientes que utilicen una dirección IP local que empiece por `192.168`.
> 4. Incluye también la línea **`local stratum 8`**. Esto garantiza que el servidor de tiempo local se anunciará con un *stratum* de 8, lo que significa que los clientes lo utilizarán, pero solo si no hay servidores de tiempo de Internet disponibles. A continuación, cierra el archivo de configuración.
> 5. Usa **`systemctl restart chronyd`** para reiniciar el proceso chrony con la nueva configuración.
> 6. Todavía en `server1`, escribe **`firewall-cmd --add-service ntp --permanent`**, seguido de **`firewall-cmd --reload`**. Esto abre el *firewall* para los servicios de tiempo.
> 7. Abre una *shell* de root en `server2`.
> 8. En `server2`, abre el archivo de configuración `/etc/chrony.conf` y deshabilita la línea **`pool` [2.rhel.pool.ntp.org](http://2.rhel.pool.ntp.org)**.
> 9. Añade la línea **`server` `server1.example.com`**. Asegúrate de que la resolución de nombres hacia `server1.example.com` esté configurada y, si no lo está, utiliza en su lugar la dirección IP de `server1`.
> 10. Escribe **`systemctl restart chronyd`** para reiniciar el servicio chrony con la nueva configuración.
> 11. En `server2`, escribe el comando **`chronyc sources`**. Debería mostrar el nombre o la dirección IP de `server1`, el *stratum* de 8 que se anuncia y un estado de sincronización que indique que `server2` ha sincronizado correctamente su hora.

## Resumen

En este capítulo has aprendido cómo funciona la hora en Linux. Has visto cómo tu sistema operativo puede obtener su hora mediante la hora de hardware, la hora del sistema y la hora local. También has aprendido a gestionar la hora utilizando los comandos **`date`**, **`hwclock`** y **`timedatectl`**.

---

## Tareas de preparación para el examen

Como se menciona en la sección «Cómo usar este libro» de la Introducción, dispones de varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 25-5 recoge una referencia de estos temas clave y la página en la que se encuentra cada uno.

> [!important] Tema clave

**Tabla 25-5** Temas clave del Capítulo 25

| Elemento de tema clave | Descripción |
| --- | --- |
| Párrafo | Definición de hora de hardware |
| Párrafo | Definición de hora del sistema |
| Tabla 25-2 | Comprensión de la hora en Linux |
| Párrafo | Uso de la hora NTP |
| Tabla 25-3 | Comandos relacionados con la gestión de la hora en RHEL 10 |
| Párrafo | Explicación del tiempo epoch |
| Tabla 25-4 | Resumen de comandos de **`timedatectl`** |

## Completar tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de respuestas de las tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completadas para comprobar tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[reloj en tiempo real (RTC)](../Ap%C3%A9ndices/Glosario.md#^gloss197)

[hora de hardware](../Ap%C3%A9ndices/Glosario.md#^gloss099)

[Tiempo Universal Coordinado (UTC)](../Ap%C3%A9ndices/Glosario.md#^gloss046)

[hora del sistema](../Ap%C3%A9ndices/Glosario.md#^gloss255)

[sincronización de hora](../Ap%C3%A9ndices/Glosario.md#^gloss265)

[Network Time Protocol (NTP)](../Ap%C3%A9ndices/Glosario.md#^gloss151)

[stratum](../Ap%C3%A9ndices/Glosario.md#^gloss249)

[tiempo epoch](../Ap%C3%A9ndices/Glosario.md#^gloss068)

[hora de red](../Ap%C3%A9ndices/Glosario.md#^gloss150)

## Preguntas de repaso

Las preguntas que siguen tienen como objetivo ayudarte a poner a prueba tu conocimiento de los conceptos y la terminología, así como la amplitud de tus conocimientos. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que-R1)**. ¿Qué comando te permite establecer la hora del sistema a las 4:24 p. m.? ^ch25que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que-R2)**. ¿Qué comando establece la hora de hardware según la hora actual del sistema? ^ch25que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que-R3)**. ¿Qué comando te permite mostrar el tiempo epoch como hora legible por humanos? ^ch25que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que-R4)**. ¿Qué comando te permite sincronizar el reloj del sistema con la hora de hardware? ^ch25que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que-R5)**. ¿Qué servicio se utiliza para gestionar la hora NTP en RHEL 10? ^ch25que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que-R6)**. ¿Qué comando te permite usar la hora NTP en tu servidor? ^ch25que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que-R7)**. ¿Qué archivo de configuración contiene la lista de servidores NTP que se utilizarán? ^ch25que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que-R8)**. ¿Qué comando te permite listar las zonas horarias? ^ch25que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que-R9)**. ¿Qué comando te permite establecer la zona horaria actual? ^ch25que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch25que-R10)**. ¿Cómo usas chrony para establecer la hora del sistema? ^ch25que-R10a

---

## Laboratorio de fin de capítulo

En este capítulo has aprendido a gestionar la hora en servidores Linux. Como es muy importante asegurarse de que un servidor utilice la hora correcta, ahora puedes practicar algunas de las habilidades más esenciales que has adquirido en este capítulo.

## Laboratorio 25.1

1. Compara la hora de hardware actual con la hora del sistema. Si hay alguna diferencia, asegúrate de sincronizar la hora.
2. Establece la zona horaria para que corresponda con la hora actual en Boston (costa este de EE. UU.).

---

[← Cap. 24](24%20-%20Acceso%20a%20Almacenamiento%20en%20Red.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 26 →](26%20-%20Preparaci%C3%B3n%20Final.md)
