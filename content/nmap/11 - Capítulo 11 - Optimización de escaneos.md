# Capítulo 11: Optimización de escaneos

[← Capítulo 10](10%20-%20Cap%C3%ADtulo%2010%20-%20Escaneo%20de%20mainframes.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 12 →](12%20-%20Cap%C3%ADtulo%2012%20-%20Generaci%C3%B3n%20de%20informes%20de%20escaneo.md)

Una de las cosas que más me gustan de Nmap es lo personalizable que es. Si se configura adecuadamente, Nmap puede utilizarse para escanear desde objetivos individuales hasta millones de direcciones IP en una sola ejecución. Sin embargo, debemos ser cuidadosos y comprender las opciones de configuración y las fases de escaneo que pueden afectar al rendimiento, pero sobre todo debemos pensar de antemano en nuestro objetivo de escaneo. ¿Necesitamos la información de la resolución DNS inversa? ¿Sabemos si todos los objetivos están en línea? ¿Está congestionada la red? ¿Responden los objetivos lo suficientemente rápido? Estos y muchos otros aspectos pueden incrementar el tiempo de escaneo.

Por lo tanto, optimizar los escaneos es fundamental y puede ahorrarnos horas cuando trabajamos con muchos objetivos. Este capítulo comienza presentando las distintas fases de escaneo y las opciones de temporización (*timing*) y rendimiento. A menos que tengamos una comprensión sólida de lo que ocurre entre bastidores durante un escaneo, no podremos optimizarlo por completo. Las plantillas de temporización (*timing templates*) están diseñadas para funcionar en escenarios habituales, pero queremos ir más allá y recortar esos segundos adicionales por *host* durante nuestros escaneos. Recuerda que la configuración de temporización no solo puede mejorar el rendimiento, sino también la precisión. Quizá aquellos objetivos o servicios marcados como desconectados o cerrados simplemente tardaban demasiado en responder a las sondas que enviaste.

Al final del capítulo también cubrimos una herramienta no oficial llamada dnmap, que puede ayudarnos a distribuir escaneos de Nmap entre varios clientes mediante una arquitectura clásica cliente-servidor, permitiéndonos ahorrar tiempo y aprovechar recursos adicionales de ancho de banda y CPU. Este capítulo es breve, pero está lleno de consejos para optimizar tus escaneos. ¡Prepárate para profundizar en el funcionamiento interno de Nmap, especialmente en los parámetros de temporización y rendimiento!

Este capítulo cubre las siguientes recetas:

- Omitir fases para acelerar los escaneos
- Seleccionar la plantilla de temporización adecuada
- Ajustar los parámetros de temporización
- Ajustar los parámetros de rendimiento
- Distribuir un escaneo entre varios clientes con dnmap
- Ajustar los grupos de escaneo

## Omitir fases para acelerar los escaneos

Los escaneos de Nmap se dividen en fases. Cuando trabajamos con muchos *hosts*, podemos ahorrar tiempo omitiendo pruebas o fases que devuelven información que no necesitamos o que ya tenemos. Al seleccionar cuidadosamente nuestras opciones de temporización y rendimiento, podemos mejorar de forma significativa la velocidad de nuestros escaneos.

Esta receta explica el proceso que tiene lugar entre bastidores al escanear, las configuraciones de rendimiento y temporización que pueden ajustarse, y cómo omitir determinadas fases para acelerar los escaneos.

### Cómo hacerlo...

1. Para realizar un escaneo completo de puertos con la plantilla de temporización en modo agresivo (`-T4`), y sin resolución DNS inversa (`-n`) ni *ping* (`-Pn`), utiliza el siguiente comando:

   ```bash
   # nmap -T4 -n -Pn -p- <target>
   ```
2. Fíjate en el tiempo de escaneo al final del informe:

   ```text
   Nmap scan report for 74.207.244.221 Host is up (0.11s latency).
   Not shown: 65532 closed ports PORT   STATE SERVICE
   22/tcp     open ssh 80/tcp open http 9929/tcpopen     nping-echo
   Nmap done: 1 IP address (1 host up) scanned in 60.84 seconds
   ```
3. Ahora compara el tiempo de ejecución que obtenemos si no omitimos ninguna prueba:

   ```bash
   # nmap -p- scanme.nmap.org
   Nmap scan report for scanme.nmap.org (74.207.244.221) Host is up (0.11s latency).
   Not shown: 65532 closed ports PORT
   22/tcp          ssh
   80/tcp          http
   9929/tcpopen    nping-echo
   Nmap done: 1 IP address (1 host up) scanned in 77.45 seconds
   ```

Aunque la diferencia de tiempo no es muy drástica en este caso, se acumula cuando trabajas con muchos *hosts*. Te recomiendo reflexionar sobre tus objetivos y la información que necesitas para valorar la posibilidad de omitir algunas de las fases de escaneo que describiremos a continuación.

### Cómo funciona...

Los escaneos de Nmap se dividen en varias fases. Algunas requieren especificar determinados argumentos para ejecutarse, pero otras, como la resolución DNS inversa, se ejecutan por defecto. Revisemos las fases que pueden omitirse y sus correspondientes *flags* de Nmap:

- **Enumeración de objetivos**: en esta fase, Nmap analiza (*parses*) la lista de objetivos. Esta fase no puede omitirse como tal, pero puedes ahorrarte consultas DNS directas utilizando únicamente las direcciones IP como objetivos.
- **Descubrimiento de hosts**: es la fase en la que Nmap determina si los objetivos están en línea y en la red. Por defecto, Nmap envía una solicitud *ICMP echo request* y algunas sondas adicionales, aunque admite varias técnicas de descubrimiento de *hosts* que incluso pueden combinarse. Para omitir la fase de descubrimiento de *hosts*, usa el *flag* `-Pn`. Podemos comprobar fácilmente qué sondas hemos omitido comparando las trazas de paquetes (*packet traces*) de ambos escaneos:

  ```bash
  $ nmap -Pn -p80 -n --packet-trace scanme.nmap.org
  SENT (0.0864s) TCP 106.187.53.215:62670 > 74.207.244.221:80 S
  ttl=46 id=4184 iplen=44    seq=3846739633 win=1024 <mss 1460>
  RCVD (0.1957s) TCP 74.207.244.221:80 > 106.187.53.215:62670 SA
  ttl=56 id=0 iplen=44  seq=2588014713 win=14600 <mss 1460>
  Nmap scan report for scanme.nmap.org (74.207.244.221)
  Host is up (0.11s latency).
  PORT STATE SERVICE
  80/tcp open     http
  Nmap done: 1 IP address (1 host up) scanned in 0.22 seconds
  ```

  Para escanear sin omitir el descubrimiento de *hosts*, utilizamos el siguiente comando:

  ```bash
  $ nmap -p80 -n --packet-trace scanme.nmap.org
  SENT (0.1099s) ICMP 106.187.53.215 > 74.207.244.221 Echo request
  (type=8/code=0) ttl=59 id=12270 iplen=28
  SENT (0.1101s) TCP 106.187.53.215:43199 > 74.207.244.221:443 S
  ttl=59 id=38710 iplen=44   seq=1913383349 win=1024 <mss 1460>
  SENT (0.1101s) TCP 106.187.53.215:43199 > 74.207.244.221:80 A
  ttl=44 id=10665 iplen=40   seq=0 win=1024
  SENT (0.1102s) ICMP 106.187.53.215 > 74.207.244.221 Timestamprequest (type=13/code=0) ttl=51 id=42939 iplen=40
  RCVD (0.2120s) ICMP 74.207.244.221 > 106.187.53.215 Echo reply
  (type=0/code=0) ttl=56 id=2147 iplen=28
  SENT (0.2731s) TCP 106.187.53.215:43199 > 74.207.244.221:80 S
  ttl=51 id=34952 iplen=44   seq=2609466214 win=1024 <mss 1460> RCVD (0.3822s) TCP 74.207.244.221:80 > 106.187.53.215:43199 SA
  ttl=56 id=0 iplen=44  seq=4191686720 win=14600 <mss 1460>
  Nmap scan report for scanme.nmap.org (74.207.244.221)
  Host is up (0.10s latency).
  PORT  STATE SERVICE
  80/tcp open     http
  Nmap done: 1 IP address (1 host up) scanned in 0.41 seconds
  ```
- **Resolución DNS inversa**: los nombres de *host* suelen revelar información adicional por sí mismos, y Nmap utiliza consultas DNS inversas para obtenerlos. Este paso puede omitirse añadiendo el argumento `-n` a los parámetros del escaneo. Veamos el tráfico generado por ambos escaneos, con y sin resolución DNS inversa. Primero, omitamos la resolución DNS inversa añadiendo `-n` al comando:

  ```bash
  $ nmap -n -Pn -p80 --packet-trace scanme.nmap.org
  SENT (0.1832s) TCP 106.187.53.215:45748 > 74.207.244.221:80 S
  ttl=37 id=33309 iplen=44   seq=2623325197 win=1024 <mss 1460>
  RCVD (0.2877s) TCP 74.207.244.221:80 > 106.187.53.215:45748 SA
  ttl=56 id=0 iplen=44  seq=3220507551 win=14600 <mss 1460>
  Nmap scan report for scanme.nmap.org (74.207.244.221)
  Host is up (0.10s latency).
  PORT  STATE SERVICE
  80/tcpopen http
  Nmap done: 1 IP address (1 host up) scanned in 0.32 seconds
  ```

  Y si probamos el mismo comando sin omitir la resolución DNS inversa, el resultado es el siguiente:

  ```bash
  $ nmap -Pn -p80 --packet-trace scanme.nmap.org
  NSOCK (0.0600s) UDP connection requested to 106.187.36.20:53 (IOD #1) EID 8
  NSOCK (0.0600s) Read request from IOD #1 [106.187.36.20:53]
  (timeout: -1ms) EID 18
  NSOCK (0.0600s) UDP connection requested to 106.187.35.20:53 (IOD #2) EID 24
   NSOCK (0.0600s) Read request from IOD #2 [106.187.35.20:53]
  (timeout: -1ms) EID 34
  NSOCK (0.0600s) UDP connection requested to 106.187.34.20:53 (IOD #3) EID 40
  NSOCK (0.0600s) Read request from IOD #3 [106.187.34.20:53]
  (timeout: -1ms) EID 50
  NSOCK (0.0600s) Write request for 45 bytes to IOD #1 EID 59 [106.187.36.20:53]:
  =............221.244.207.74.in-addr.arpa.....
  NSOCK (0.0600s) Callback: CONNECT SUCCESS for EID 8 [106.187.36.20:53]
  NSOCK (0.0600s) Callback: WRITE SUCCESS for EID 59 [106.187.36.20:53]
  NSOCK (0.0600s) Callback: CONNECT SUCCESS for EID 24 [106.187.35.20:53]
  NSOCK (0.0600s) Callback: CONNECT SUCCESS for EID 40 [106.187.34.20:53]
  NSOCK (0.0620s) Callback: READ SUCCESS for EID 18 [106.187.36.20:53] (174 bytes)
  NSOCK (0.0620s) Read request from IOD #1 [106.187.36.20:53]
  (timeout: -1ms) EID 66
  NSOCK (0.0620s) nsi_delete() (IOD #1)
  NSOCK (0.0620s) msevent_cancel() on event #66 (type READ) NSOCK (0.0620s) nsi_delete() (IOD #2)
  NSOCK (0.0620s) msevent_cancel() on event #34 (type READ)
  NSOCK (0.0620s) nsi_delete() (IOD #3)
  NSOCK (0.0620s) msevent_cancel() on event #50 (type READ) SENT (0.0910s) TCP 106.187.53.215:46089 > 74.207.244.221:80 S
  ttl=42 id=23960 ip
  len=44     seq=1992555555 win=1024 <mss 1460>
  RCVD (0.1932s) TCP 74.207.244.221:80 > 106.187.53.215:46089 SA
  ttl=56 id=0 iplen
  =44  seq=4229796359 win=14600 <mss 1460>
  Nmap scan report for scanme.nmap.org (74.207.244.221)
  Host is up (0.10s latency).
  PORT STATE SERVICE
  80/tcpopen http
  Nmap done: 1 IP address (1 host up) scanned in 0.22 seconds
  ```
- **Escaneo de puertos**: en esta fase, Nmap determina el estado de los puertos. Por defecto, utiliza escaneo SYN o *TCP connect* según los privilegios del usuario, pero admite muchas otras técnicas de escaneo de puertos. Aunque puede no resultar tan obvio, Nmap puede hacer varias cosas con los objetivos sin escanear puertos, como resolver sus nombres DNS o comprobar si están en línea. Por este motivo, esta fase puede omitirse con el argumento `-sn`:

  ```bash
  $ nmap -sn -R --packet-trace 74.207.244.221
  SENT (0.0363s) ICMP 106.187.53.215 > 74.207.244.221 Echo request
  (type=8/code=0) ttl=56 id=36390 iplen=28
  SENT (0.0364s) TCP 106.187.53.215:53376 > 74.207.244.221:443 S
  ttl=39 id=22228 iplen=44   seq=155734416 win=1024 <mss 1460>
  SENT (0.0365s) TCP 106.187.53.215:53376 > 74.207.244.221:80 A
  ttl=46 id=36835 iplen=40   seq=0 win=1024
  SENT (0.0366s) ICMP 106.187.53.215 > 74.207.244.221 Timestamp
  request (type=13/code=0) ttl=50 id=2630 iplen=40
  RCVD (0.1377s) TCP 74.207.244.221:443 > 106.187.53.215:53376 RA
  ttl=56 id=0 iplen=40  seq=0 win=0
  NSOCK (0.1660s) UDP connection requested to 106.187.36.20:53 (IOD #1) EID 8
  NSOCK (0.1660s) Read request from IOD #1 [106.187.36.20:53]
  (timeout: -1ms) EID 18
  NSOCK (0.1660s) UDP connection requested to 106.187.35.20:53 (IOD #2) EID 24
  NSOCK (0.1660s) Read request from IOD #2 [106.187.35.20:53]
  (timeout: -1ms) EID 34
  NSOCK (0.1660s) UDP connection requested to 106.187.34.20:53 (IOD #3) EID 40
  NSOCK (0.1660s) Read request from IOD #3 [106.187.34.20:53]
  (timeout: -1ms) EID 50
  NSOCK (0.1660s) Write request for 45 bytes to IOD #1 EID 59 [106.187.36.20:53]: [.   221.244.207.74.
  in-addr.arpa.....
  NSOCK (0.1660s) Callback: CONNECT SUCCESS for EID 8 [106.187.36.20:53]
  NSOCK (0.1660s) Callback: WRITE SUCCESS for EID 59 [106.187.36.20:53]
  NSOCK (0.1660s) Callback: CONNECT SUCCESS for EID 24 [106.187.35.20:53]
  NSOCK (0.1660s) Callback: CONNECT SUCCESS for EID 40 [106.187.34.20:53]
  NSOCK (0.1660s) Callback: READ SUCCESS for EID 18 [106.187.36.20:53] (174 bytes)
  NSOCK (0.1660s) Read request from IOD #1 [106.187.36.20:53]
  (timeout: -1ms) EID 66
  NSOCK (0.1660s) nsi_delete() (IOD #1)
  NSOCK (0.1660s) msevent_cancel() on event #66 (type READ) NSOCK (0.1660s) nsi_delete() (IOD #2)
  NSOCK (0.1660s) msevent_cancel() on event #34 (type READ)
  NSOCK (0.1660s) nsi_delete() (IOD #3)
  NSOCK (0.1660s) msevent_cancel() on event #50 (type READ)
  Nmap scan report for scanme.nmap.org (74.207.244.221)
  Host is up (0.10s latency).
  Nmap done: 1 IP address (1 host up) scanned in 0.17 seconds
  ```

### Hay más...

También te recomiendo ejecutar un par de escaneos de prueba para medir la velocidad de distintos servidores DNS. He comprobado que los proveedores de servicios de internet suelen tener los servidores DNS más lentos, pero puedes hacer que Nmap utilice otros servidores DNS especificando el argumento `--dns-servers`. Por ejemplo, para usar los servidores DNS de Google, ejecuta el siguiente comando:

```bash
# nmap -R --dns-servers 8.8.8.8,8.8.4.4 -O scanme.nmap.org
```

Puedes comprobar la velocidad de tu servidor DNS comparando los tiempos de escaneo. El siguiente comando le indica a Nmap que no envíe *ping* ni escanee puertos, y que realice únicamente una consulta DNS inversa:

```bash
$ nmap -R -Pn -sn 74.207.244.221
Nmap scan report for scanme.nmap.org (74.207.244.221) Host is up.
Nmap done: 1 IP address (1 host up) scanned in 1.01 seconds
```

> [!important] Nota importante
> Para personalizar aún más tus escaneos, debes comprender las fases de escaneo de Nmap. Consulta el *Apéndice F*, *Referencias y lecturas adicionales*, para obtener más información.

## Seleccionar la plantilla de temporización adecuada

Nmap incluye seis plantillas que establecen distintos argumentos de temporización y rendimiento para optimizar tus escaneos en función de las condiciones de la red. Aunque Nmap ajusta automáticamente algunos de estos valores, se recomienda elegir la plantilla de temporización adecuada para indicarle a Nmap la velocidad de tu conexión de red y el tiempo de respuesta del objetivo.

Esta receta te enseñará en qué consisten las plantillas de temporización de Nmap y cómo elegir la más apropiada.

### Cómo hacerlo...

Abre tu terminal y escribe el siguiente comando para usar la plantilla de temporización agresiva (`-T4`). Activemos también el modo de depuración (`-d`) para ver qué valores de temporización establece la opción `-T4` de Nmap:

```bash
# nmap -T4 -d 192.168.4.20
--------------- Timing report ---------------
hostgroups: min 1, max 100000
rtt-timeouts: init 500, min 100, max 1250
max-scan-delay: TCP 10, UDP 1000, SCTP 10
parallelism: min 0, max 0
max-retries: 6, host-timeout: 0
min-rate: 0, max-rate: 0
---------------------------------------------
<Scan output removed for clarity>
```

Para las plantillas de temporización, puedes utilizar los números enteros entre `0` y `5`.

### Cómo funciona...

La opción `-T` se utiliza para definir la plantilla de temporización en Nmap. Nmap proporciona seis plantillas de temporización para ayudar a los usuarios a ajustar los argumentos de temporización y rendimiento. Las plantillas disponibles y sus valores de configuración iniciales son los siguientes:

- **Paranoid (`-T0`)**: esta plantilla es útil para evadir sistemas de detección que miden el intervalo entre conexiones para bloquear el escaneo de puertos, pero resulta extremadamente lenta porque solo escanea un puerto a la vez y el tiempo de espera entre sondas es de 5 minutos:

  ```text
  --------------- Timing report ---------------
  hostgroups: min 1, max 100000
  rtt-timeouts: init 300000, min 100, max 300000
  max-scan-delay: TCP 1000, UDP 1000, SCTP 1000
  parallelism: min 0, max 1
  max-retries: 10, host-timeout: 0
  min-rate: 0, max-rate: 0
  ```
- **Sneaky (`-T1`)**: esta plantilla es útil para evadir sistemas de detección, pero sigue siendo muy lenta:

  ```text
  --------------- Timing report ---------------
  hostgroups: min 1, max 100000
  rtt-timeouts: init 15000, min 100, max 15000
  max-scan-delay: TCP 1000, UDP 1000, SCTP 1000
  parallelism: min 0, max 1
  max-retries: 10, host-timeout: 0
  min-rate: 0, max-rate: 0
  ---------------------------------------------
  ```
- **Polite (`-T2`)**: esta plantilla se utiliza cuando el escaneo no debe interferir con el sistema objetivo y constituye una configuración muy conservadora y segura:

  ```text
  --------------- Timing report ---------------
  hostgroups: min 1, max 100000
  rtt-timeouts: init 1000, min 100, max 10000
  max-scan-delay: TCP 1000, UDP 1000, SCTP 1000
  parallelism: min 0, max 1
  max-retries: 10, host-timeout: 0
  min-rate: 0, max-rate: 0
  ---------------------------------------------
  ```
- **Normal (`-T3`)**: es la plantilla de temporización predeterminada de Nmap, la cual se emplea cuando no se especifica el argumento `-T`:

  ```text
  --------------- Timing report ---------------
  hostgroups: min 1, max 100000
  rtt-timeouts: init 1000, min 100, max 10000
  max-scan-delay: TCP 1000, UDP 1000, SCTP 1000
  parallelism: min 0, max 0
  max-retries: 10, host-timeout: 0
  min-rate: 0, max-rate: 0
  --------------------------------------------
  ```
- **Aggressive (`-T4`)**: es la plantilla de temporización recomendada para conexiones de banda ancha y Ethernet:

  ```text
  --------------- Timing report ---------------
  hostgroups: min 1, max 100000
  rtt-timeouts: init 500, min 100, max 1250
  max-scan-delay: TCP 10, UDP 1000, SCTP 10
  parallelism: min 0, max 0
  max-retries: 6, host-timeout: 0
  min-rate: 0, max-rate: 0
  ---------------------------------------------
  ```
- **Insane (`-T5`)**: esta plantilla de temporización sacrifica precisión a cambio de velocidad:

  ```text
  --------------- Timing report ---------------
  hostgroups: min 1, max 100000
  rtt-timeouts: init 250, min 50, max 300
  max-scan-delay: TCP 5, UDP 1000, SCTP 5
  parallelism: min 0, max 0
  max-retries: 2, host-timeout: 900000
  min-rate: 0, max-rate: 0
  ---------------------------------------------
  ```

### Hay más...

El modo interactivo de Nmap permite a los usuarios pulsar teclas para modificar dinámicamente variables en tiempo de ejecución, como el nivel de detalle (*verbose*), la depuración y la traza de paquetes (*packet tracing*). Aunque el debate sobre incluir opciones de temporización y rendimiento en el modo interactivo ha surgido varias veces en la lista de correo de desarrollo, hasta la fecha esto aún no se ha implementado. Sin embargo, existe un parche no oficial enviado en junio de 2012 que permite cambiar dinámicamente los valores mínimos y máximos de tasa de paquetes (`--max-rate` y `--min-rate`). Si deseas probarlo, se encuentra disponible en <https://seclists.org/nmap-dev/2012/q2/883>.

## Ajustar los parámetros de temporización

Nmap no solo se adapta automáticamente a distintas condiciones de red y de los objetivos durante el escaneo, sino que también puede ajustarse con precisión mediante opciones de temporización para mejorar el rendimiento. Nmap calcula de forma automática el tiempo de ida y vuelta de los paquetes (*round trip time*), el tiempo de espera (*timeout*) y los valores de retardo, pero estos valores también pueden establecerse manualmente mediante parámetros específicos.

Esta receta describe los parámetros de temporización admitidos por Nmap.

### Cómo hacerlo...

Utiliza las siguientes opciones de Nmap para ajustar el tiempo de espera inicial de ida y vuelta, el retardo entre sondas y un tiempo límite para cada *host* escaneado:

```bash
# nmap -T4 --scan-delay 1s --initial-rtt-timeout 150ms --host-timeout 15m -d scanme.nmap.org
--------------- Timing report ---------------
hostgroups: min 1, max 100000
rtt-timeouts: init 150, min 100, max 1250
max-scan-delay: TCP 1000, UDP 1000, SCTP 1000
parallelism: min 0, max 0
max-retries: 6, host-timeout: 900000
min-rate: 0, max-rate: 0
---------------------------------------------
```

Ajustar las opciones de temporización y rendimiento resulta útil y, en ocasiones, necesario para evadir mecanismos de detección. Un aspecto a tener en cuenta es no establecer `--max-scan-delay` demasiado bajo, ya que lo más probable es que se pasen por alto puertos abiertos. La combinación deberá ajustarse a las condiciones actuales de tu red y a tus objetivos.

### Hay más...

Si deseas que Nmap desista de escanear un *host* tras un determinado periodo de tiempo, puedes configurar la opción `--host-timeout`:

```bash
# nmap -sV -A -p- --host-timeout 5m <target>
```

#### Estimación de los tiempos de ida y vuelta con nping

Para usar `nping` con el fin de estimar el tiempo de ida y vuelta (*round trip time*) entre el objetivo y tu equipo, puedes ejecutar el siguiente comando:

```bash
# nping -c30 <target>
```

Esto hará que `nping` envíe 30 paquetes *ICMP echo request* y, al finalizar, mostrará los valores medio, mínimo y máximo de **Round Trip Time** (**RTT**) obtenidos:

```bash
# nping -c30 scanme.nmap.org
...
SENT (29.3569s) ICMP 50.116.1.121 > 74.207.244.221 Echo request
(type=8/code=0) ttl=64 id=27550 iplen=28
RCVD (29.3576s) ICMP 74.207.244.221 > 50.116.1.121 Echo reply
(type=0/code=0) ttl=63 id=7572 iplen=28
Max rtt: 10.170ms | Min rtt: 0.316ms | Avgrtt: 0.851ms
Raw packets sent: 30 (840B) | Rcvd: 30 (840B) | Lost: 0 (0.00%) Tx time: 29.09096s | Tx bytes/s: 28.87 | Txpkts/s: 1.03
Rx time: 30.09258s | Rx bytes/s: 27.91 | Rx pkts/s: 1.00 Nping done: 1 IP address pinged in 30.47 seconds
```

Examina los tiempos de ida y vuelta y usa el valor máximo para establecer los valores adecuados de `--initial-rtt-timeout` y `--max-rtt-timeout`. La documentación oficial recomienda emplear el doble del valor máximo de RTT para `--initial-rtt-timeout`, y hasta cuatro veces el valor máximo de tiempo de ida y vuelta para `--max-rtt-timeout`.

#### Mostrar la configuración de temporización

Activa el modo de depuración para que Nmap te informe de la configuración de temporización antes de iniciar el escaneo:

```bash
$ nmap -d <target>
--------------- Timing report ---------------
hostgroups: min 1, max 100000
rtt-timeouts: init 1000, min 100, max 10000
max-scan-delay: TCP 1000, UDP 1000, SCTP 1000
parallelism: min 0, max 0
max-retries: 10, host-timeout: 0
min-rate: 0, max-rate: 0
---------------------------------------------
```

Para personalizar aún más tus escaneos, debes comprender las fases de escaneo de Nmap. Consulta el *Apéndice F*, *Referencias y lecturas adicionales*, para obtener más información.

## Ajustar los parámetros de rendimiento

Nmap no solo se adapta automáticamente a distintas condiciones de red y de los objetivos durante el escaneo, sino que también admite varios parámetros que afectan a su comportamiento, como el número de *hosts* escaneados de forma concurrente, el número de reintentos y el número de sondas permitidas. Aprender a ajustar estos parámetros correctamente puede reducir de forma considerable el tiempo de escaneo.

Esta receta explica los parámetros de Nmap que pueden ajustarse para mejorar el rendimiento.

### Cómo hacerlo...

Introduce el siguiente comando, ajustando los valores según tu objetivo y las condiciones de la red:

```bash
$ nmap --min-hostgroup 100 --max-hostgroup 500 --max-retries 2 <target>
```

### Cómo funciona...

El comando mostrado anteriormente le indica a Nmap que escanee e informe agrupando no menos de 100 (`--min-hostgroup 100`) y no más de 500 *hosts* (`--max-hostgroup 500`). También le indica que reintente solo dos veces antes de desistir con cualquier puerto (`--max-retries 2`):

```bash
# nmap --min-hostgroup 100 --max-hostgroup 500 --max-retries 2 <target>
```

Es importante señalar que configurar estos valores de forma incorrecta probablemente perjudicará el rendimiento o la precisión en lugar de mejorarlos. Nmap envía muchas sondas durante la fase de escaneo de puertos debido a la ambigüedad de lo que implica la falta de respuesta: el paquete puede haberse perdido, el servicio puede estar filtrado o el servicio puede no estar abierto. Por defecto, Nmap ajusta el número de reintentos según las condiciones de la red, pero puedes fijar este valor con el argumento `--max-retries`. Al aumentar el número de reintentos podemos mejorar la precisión de Nmap, pero ten en cuenta que esto sacrifica velocidad:

```bash
$ nmap --max-retries 10 <target>
```

Los argumentos `--min-hostgroup` y `--max-hostgroup` controlan el número de *hosts* que se sondean de forma concurrente. Ten en cuenta que los informes también se generan en función de este valor, así que ajústalo según la frecuencia con la que desees ver los resultados del escaneo. Los grupos más grandes son óptimos para mejorar el rendimiento, pero en redes lentas puede convenirte utilizar grupos de *hosts* más pequeños:

```bash
# nmap -A -p- --min-hostgroup 100 --max-hostgroup 500 <target>
```

También existe un argumento muy importante que puede utilizarse para limitar el número de paquetes enviados por segundo por Nmap. Los argumentos `--min-rate` y `--max-rate` deben usarse con cuidado para evitar efectos no deseados. Nmap establece estas tasas de forma automática si no se especifican dichos argumentos:

```bash
# nmap -A -p- --min-rate 50 --max-rate 100 <target>
```

Por último, los argumentos `--min-parallelism` y `--max-parallelism` pueden utilizarse para controlar el número de sondas de un grupo de *hosts*. Al definir estos argumentos, Nmap dejará de ajustar los valores dinámicamente:

```bash
# nmap -A --max-parallelism 1 <target>
# nmap -A --min-parallelism 10 --max-parallelism 250 <target>
```

### Hay más...

Si deseas que Nmap desista de escanear un *host* tras un determinado periodo de tiempo, puedes configurar el argumento `--host-timeout`, como se muestra en el siguiente comando:

```bash
# nmap -sV -A -p- --host-timeout 5m <target>
```

El modo interactivo de Nmap permite a los usuarios pulsar teclas para modificar dinámicamente variables en tiempo de ejecución, como el nivel de detalle (*verbose*), la depuración y la traza de paquetes (*packet tracing*). Aunque el debate sobre incluir opciones de temporización y rendimiento en el modo interactivo ha surgido varias veces en la lista de correo de desarrollo, hasta la fecha esto aún no se ha implementado. Sin embargo, existe un parche no oficial enviado en junio de 2012 que permite cambiar dinámicamente los valores mínimos y máximos de tasa de paquetes (`--max-rate` y `--min-rate`). Si deseas probarlo, se encuentra disponible en <https://seclists.org/nmap-dev/2012/q2/883>.

> [!important] Nota importante
> Para personalizar aún más tus escaneos, debes comprender las fases de escaneo de Nmap. Consulta el *Apéndice F*, *Referencias y lecturas adicionales*, para obtener más información.

## Ajustar los grupos de escaneo

Nmap utiliza grupos de escaneo (*scan groups*) cuando procesa múltiples objetivos en paralelo. Esto es importante porque los nuevos grupos de escaneo no comenzarán hasta que hayan finalizado todos los *hosts* del grupo actual. Si estamos realizando tareas lentas o que consumen mucho tiempo, o si un *host* queda atascado en la ejecución de algún *script*, no veremos resultados de los demás *hosts* del grupo actual ni de otros grupos hasta que se procesen todos los *hosts* del grupo en curso. Reducir el tamaño de un grupo de escaneo es una buena opción si planeas usar la función `resume` de Nmap o si deseas ver resultados en lotes más pequeños, a costa de un menor paralelismo en tus escaneos.

La siguiente receta describe cómo ajustar el tamaño de los grupos de escaneo en Nmap.

### Cómo hacerlo...

Utiliza el argumento `--max-hostgroup` de Nmap para establecer el tamaño máximo de los grupos de escaneo. Un número bajo mostrará resultados en pantalla más rápido a costa de un menor paralelismo durante el escaneo:

```bash
# nmap -iL list.txt --max-hostgroup 5
```

El comando anterior lee los objetivos desde una lista (`-iL <list>`) y establece el número máximo de *hosts* por grupo en `5`. Esto significa que los resultados se procesarán en lotes de cinco y no se escanearán más de cinco *hosts* en paralelo, lo que podría afectar al tiempo total de escaneo. Si encuentras problemas durante un escaneo y parece que Nmap se ha quedado bloqueado, conviene volver a intentarlo con un tamaño de grupo de escaneo menor para identificar con precisión el *host* que está causando el problema.

### Hay más...

Recuerda que puedes reanudar escaneos de Nmap con el argumento `--resume`. Para esta opción, Nmap utiliza un archivo de salida en texto normal para determinar qué *hosts* ya han sido procesados y dónde continuar. Si trabajamos con grupos de *hosts* grandes, esto significa que cada vez que detengamos el escaneo, los resultados de todos los demás *hosts* del mismo grupo tendrán que volver a ejecutarse al reanudarlo. Si cada *host* tarda un tiempo considerable, se recomienda trabajar con un tamaño pequeño para reanudar el escaneo con facilidad:

```bash
# nmap -iL list.txt --max-hostgroup 5
# nmap --resume <nmap resume file>
```

Para *hosts* con pocos puertos abiertos, aumentar el tamaño del grupo de escaneo incrementará drásticamente la velocidad del escaneo. De forma similar a `--max-hostgroup`, existe la opción `--min-hostgroup` de Nmap, que puede utilizarse para fijar un número mínimo elevado de *hosts* que se escanearán en paralelo:

```bash
# nmap -iL list.txt --min-hostgroup 2048
```

> [!important] Nota importante
> Para personalizar aún más tus escaneos, debes comprender las fases de escaneo de Nmap. Consulta el *Apéndice F*, *Referencias y lecturas adicionales*, para obtener más información.

## Distribuir un escaneo entre varios clientes con dnmap

**dnmap** es un proyecto excelente para distribuir escaneos de Nmap entre distintos clientes. Los recursos adicionales disponibles (CPU y ancho de banda) nos permiten escanear más objetivos en menos tiempo cuando el tiempo es un factor limitante. La principal ventaja de usar dnmap es contar con el Nmap Scripting Engine disponible para tareas personalizadas contra los *hosts* objetivo.

Esta receta te mostrará cómo realizar escaneos de puertos distribuidos con dnmap.

### Preparación

Descarga la última versión de dnmap desde los repositorios oficiales de SourceForge en <https://sourceforge.net/projects/dnmap/files/>.

dnmap depende de la biblioteca `twisted` de Python. Si utilizas un sistema basado en Debian, puedes instalarla con el siguiente comando:

```bash
# apt-get install libssl-dev python-twisted
```

También conviene mencionar que Nmap no viene incluido en dnmap; debemos instalarlo por separado en cada cliente. Consulta la receta *Compilar Nmap desde el código fuente* en el [*Capítulo 1*](01%20-%20Cap%C3%ADtulo%201%20-%20Fundamentos%20de%20Nmap.md), *Fundamentos de Nmap*, para ver las instrucciones de instalación de Nmap.

### Cómo hacerlo...

1. Crea el archivo donde almacenarás tus comandos de Nmap con tu editor de texto favorito. Cada comando debe ir separado por una nueva línea:

   ```bash
   #cat cmds.txt
   nmap -sU -p1-10000 -sV scanme.nmap.org
   nmap -sU -p10000-20000 -sV scanme.nmap.org
   nmap -sU -p20000-30000 -sV scanme.nmap.org
   nmap -sU -p40000-50000 -sV scanme.nmap.org
   nmap -sU -p50001-60000 -sV scanme.nmap.org
   ```
2. Inicia `dnmap_server.py`:

   ```bash
   #python dnmap_server.py -f cmds.txt
   ```

   La salida del comando anterior se muestra en la siguiente captura de pantalla:

   ![Figura 11.1 – Servidor dnmap a la espera de clientes](assets/fig-11-01.jpg)
3. En tus clientes, ejecuta el siguiente comando. Deberás indicar el identificador del cliente y la dirección IP del servidor:

   ```bash
   #python dnmap_client.py -a <handle> -s <server ip>
   #python dnmap_client.py -a bot_1 -s 192.168.1.100
   ```

   En cuanto se conecten al servidor, el cliente debería empezar a procesar los escaneos pendientes de Nmap especificados en el archivo indicado con el *flag* `-f` en el servidor dnmap:

![Figura 11.2 – Cliente dnmap conectado al servidor y procesando comandos](assets/fig-11-02.jpg)

### Cómo funciona...

dnmap es un conjunto de *scripts* en Python 2 publicado por *Sebastian García* para distribuir escaneos de Nmap mediante un modelo de conexión cliente-servidor. Los comandos se almacenan en un archivo que lee el servidor. El *script* `dnmap_server.py` gestiona todas las conexiones entrantes y asigna comandos a los clientes que se conectan al servidor. Cada cliente ejecuta únicamente un comando de Nmap a la vez:

```text
|--------------------|
| nmap commands file |
|--------------------|
|
\|/
|--------------|
| dnmap_server |
|--------------|
|
|     |--------------|
|- | dnmap_client |-> Packets to the net...
|     |--------------|
|
|     |--------------|
|- | dnmap_client |-> Packets to the net...
|     |--------------|
|
|     |--------------|
|- | dnmap_client |-> Packets to the net...
|     |--------------|
```

### Hay más...

Puedes aumentar el nivel de depuración en el servidor utilizando el argumento `-d[1-5]`:

```bash
#python dnmap_server.py -f cmds.txt -d 5
```

El servidor gestiona las desconexiones reinsertando los comandos al final del archivo. dnmap crea un archivo llamado `.dnmap-trace` para llevar un registro del estado actual de progreso. Si el propio servidor pierde conectividad, los clientes intentarán reconectarse automáticamente de forma indefinida hasta que el servidor vuelva a estar en línea.

#### Estadísticas de dnmap

El servidor de dnmap devuelve las siguientes estadísticas:

- Número de comandos ejecutados
- Última vez en línea
- Versión y tiempo de actividad (*uptime*)
- Comandos por minuto y su valor promedio
- Permisos de usuario
- Estado

Las estadísticas anteriores pueden verse en la siguiente captura de pantalla:

![Figura 11.3 – Servidor dnmap mostrando un cliente conectado y ejecutando un escaneo](assets/fig-11-03.jpg)

---

[← Capítulo 10](10%20-%20Cap%C3%ADtulo%2010%20-%20Escaneo%20de%20mainframes.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 12 →](12%20-%20Cap%C3%ADtulo%2012%20-%20Generaci%C3%B3n%20de%20informes%20de%20escaneo.md)
