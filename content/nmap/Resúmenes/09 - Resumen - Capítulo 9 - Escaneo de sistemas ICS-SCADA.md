# Resumen técnico — Capítulo 9: Escaneo de sistemas ICS-SCADA

[← Cap. 8](08%20-%20Resumen%20-%20Cap%C3%ADtulo%208%20-%20Escaneo%20de%20sistemas%20Windows.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 9 completo](../09%20-%20Cap%C3%ADtulo%209%20-%20Escaneo%20de%20sistemas%20ICS-SCADA.md) | [Cap. 10 →](10%20-%20Resumen%20-%20Cap%C3%ADtulo%2010%20-%20Escaneo%20de%20mainframes.md)

## 1. Principios de escaneo seguro en redes ICS/SCADA

> [!warning] Fragilidad de pilas TCP/IP industriales
> Muchos dispositivos ICS/SCADA poseen pilas de red frágiles susceptibles a condiciones de denegación de servicio (*DoS*), reinicios o paradas de servicio ante barridos de *ping*, detección de sistema operativo (`-O`), detección de versiones (`-sV`) o scripts NSE agresivos. El escaneo de puertos debe considerarse el último recurso para inventariar redes de producción.

| Flag | Función | Justificación en ICS/SCADA |
| :--- | :--- | :--- |
| `-Pn` | Deshabilita el descubrimiento de *hosts* | Evita enviar sondas SYN, ACK e ICMP personalizadas que pueden desestabilizar equipos legacy. |
| `-sT` | Escaneo TCP Connect | Abre y cierra cada conexión TCP de forma completa y limpia (evita estados semiabiertos). |
| `-sU` | Escaneo UDP | Necesario para protocolos industriales sobre UDP (BACnet, EtherNet/IP, Omron FINS). |
| `--scan-delay 1s` | Retardo entre sondas | Reduce la tasa de paquetes para no saturar la pila de red del dispositivo. |
| `--max-parallelism 1` | Concurrencia máxima de 1 sonda | Impide sondas simultáneas sobre dispositivos con recursos limitados. |
| `-p <lista>` | Lista acotada de puertos | Limita el sondeo únicamente a puertos relevantes de protocolos o fabricantes presentes. |

- **Alternativa a `-O` / `-sV`**: muchos equipos exponen interfaces de administración o protocolos de diagnóstico sin autenticación que permiten identificar el sistema operativo, modelo y firmware sin enviar paquetes malformados (por ejemplo, estaciones HMI en Windows con SMBv1 o el protocolo Niagara Fox).

## 2. Reconocimiento inicial de puertos comunes ICS/SCADA

Comando conservador para identificar servicios ICS/SCADA habituales en un objetivo:

```bash
nmap -Pn -sT --scan-delay 1s --max-parallelism 1 -p80,102,443,502,530,593,789,1089-1091,1911,1962,2222,2404,4000,4840,4843,4911,9600,19999,20000,20547,34962-34964,34980,44818,46823,46824,55000-55003 <target>
```

- La lista se basa en la recopilación de puertos de sistemas de control de DigitalBond (`https://github.com/digitalbond`) ampliada con puertos adicionales de distintos fabricantes.
- Un puerto abierto en este barrido inicial puede corresponder a otro servicio (falso positivo); conviene reducir la lista a los fabricantes conocidos del entorno antes de lanzar el escaneo.

## 3. Localización de sistemas HMI

Las interfaces hombre-máquina (**HMI**, *Human-Machine Interface*) suelen ejecutarse en equipos PC (frecuentemente Windows) y utilizar puertos altos no estándar distintos a los de los PLC.

```bash
nmap -Pn -sT -p46824 <target>
```

- **Sielco Sistemi Winlog**: escucha en `46824/tcp`. Está documentada una vulnerabilidad crítica de ejecución remota de código (*RCE*) asociada al módulo de Metasploit `winlog_runtime_2`.
- **Consideración operativa**: si se confirma que el HMI corre sobre un PC moderno, su pila de red suele ser más robusta que la de un PLC embebido para sondear puertos altos.
- **Referencia de puertos HMI**: repositorio comunitario `https://github.com/cldrn/hmi-port-list`.

## 4. Matriz de scripts NSE para enumeración ICS/SCADA

| Protocolo / Sistema | Puerto(s) y transporte | Script NSE | Argumentos (`--script-args`) | Información recuperada |
| :--- | :--- | :--- | :--- | :--- |
| Siemens SIMATIC S7 (`s7comm`) | `102/tcp` (`iso-tsap`) | `s7-info` | — | Módulo, hardware básico, versión, nombre del sistema, tipo de módulo, número de serie, copyright. |
| Modbus TCP/IP | `502/tcp` (`modbus`) | `modbus-discover` | `modbus-discover.aggressive=true` | *Slave IDs* (`sid<id>`), datos de esclavo e identificación del dispositivo. |
| BACnet | `47808/udp` (`bacnet`) | `bacnet-info` | — | Vendor ID/Name, Object-identifier, firmware, versión de aplicación, nombre de objeto, descripción, ubicación. |
| EtherNet/IP (CIP) | `44818/udp` (`EtherNet-IP-2`) | `enip-info` | — | Fabricante, nombre de producto, número de serie, tipo de dispositivo, código de producto, revisión, IP interna. |
| Niagara Fox (Tridium) | `1911/tcp`, `4911/tcp` (`niagara-fox`) | `fox-info` | — | Versión Fox, hostname, dirección IP, aplicación y versión, nombre/versión de JVM, SO, zona horaria, IDs. |
| ProConOS | `20547/tcp` (`ProConOS`) | `proconos-info` | — | *Runtime* de lógica en escalera, tipo de PLC, nombre de proyecto, proyecto de arranque, nombre de código fuente. |
| Omron FINS | `9600/udp` (y `9600/tcp`) | `omron-info` | — | Modelo y versión del controlador, áreas de memoria (programa, IOM, DM), temporizadores/contadores, tarjeta de memoria. |
| PCWorx | `1962/tcp` (`pcworx`) | `pcworx-info` | — | Tipo de PLC, número de modelo, versión, fecha y hora de firmware. |

## 5. Enumeración de protocolos industriales sobre TCP

### 5.1 Siemens SIMATIC S7 (`s7-info`)

```bash
nmap -Pn -sT -p102 --script s7-info <target>
```

- Protocolo `s7comm` utilizado por la familia Siemens S7 300/400 sobre `102/tcp` (`iso-tsap`).
- Emplea funciones de diagnóstico del protocolo para obtener identificación del equipo sin autenticación.
- Diseñado para replicar la funcionalidad de **PLCScan**, que puede ofrecer campos adicionales y soporte para otros protocolos como Modbus.

### 5.2 Modbus TCP/IP (`modbus-discover`)

```bash
# Consulta del primer Slave ID (comportamiento por defecto)
nmap -Pn -sT -p502 --script modbus-discover <target>

# Enumeración de los primeros 256 Slave IDs
nmap -Pn -sT -p502 --script modbus-discover --script-args modbus-discover.aggressive=true <target>
```

- Basado en la herramienta **Modscan**; identifica cada esclavo mediante la cadena `sid<id>` (p. ej., `sid0x0`, `sid0x64`) junto con `Slave ID data` y, cuando el equipo lo soporta, `Device identification`.
- Por defecto solo consulta el primer SID para minimizar el tráfico; el argumento `aggressive=true` amplía el sondeo a los primeros 256 SID.

### 5.3 Niagara Fox (`fox-info`)

```bash
nmap -Pn -sT -p1911,4911 --script fox-info <target>
```

- Consulta sistemas Tridium Niagara sin autenticación en `1911/tcp` y `4911/tcp`.
- Extrae metadatos del sistema (`os.name`, `vm.name`, `vm.version`, `app.name`, `app.version`, `timeZone`, `hostId`, `vmUuid`, `brandId`).

> [!important] Fingerprinting pasivo del SO y JVM
> Los campos `os.name` y `vm.version` permiten identificar el sistema operativo subyacente y la versión exacta de Java sin recurrir a sondas intrusivas de detección de SO (`-O`).

### 5.4 ProConOS (`proconos-info`)

```bash
nmap -Pn -sT -p20547 --script proconos-info <target>
```

- Enumera el motor de ejecución de PLC **ProConOS** (embebido o en PC) en `20547/tcp` sin autenticación.
- Devuelve `LadderLogicRuntime`, `PLC Type`, `Project Name`, `Boot Project` y `Project Source Code`.
- **Referencia de seguridad**: aviso `ICSA-15-013-03` — las aplicaciones ProConOS de Phoenix Contact Software carecen de autenticación, lo que permite la modificación remota de la lógica en escalera en redes no segmentadas.

### 5.5 PCWorx (`pcworx-info`)

```bash
nmap -Pn -sT -p1962 --script pcworx-info <target>
```

- Realiza consultas sin autenticación en `1962/tcp` para recuperar `PLC Type`, `Model Number`, `Firmware Version`, `Firmware Date` y `Firmware Time`.

## 6. Enumeración de protocolos industriales sobre UDP

### 6.1 BACnet (`bacnet-info`)

```bash
nmap -Pn -sU -p47808 --script bacnet-info <target>
```

- Protocolo habitual en automatización de edificios (HVAC, energía, ventilación) sobre `47808/udp`.
- Extrae fabricante (`Vendor ID`/`Vendor Name`), identificador y nombre de objeto, versión de firmware, software de aplicación, descripción y ubicación.
- **Detección ante errores de especificación**: si el equipo usa una versión antigua o no conforme y devuelve `BACNetADPU Type: Error (5)`, esa respuesta sigue confirmando que se trata de un dispositivo BACnet.
- **Descubrimiento de BBMD** (*BACnet Broadcast Management Device*): no está incluido en el script oficial `bacnet-info`; requiere el script `BACnet-discover-enumerate.nse` del repositorio Redpoint de DigitalBond.

### 6.2 EtherNet/IP (`enip-info`)

```bash
nmap -Pn -sU -p44818 --script enip-info <target>
```

- Protocolo industrial que transporta **CIP** (*Common Industrial Protocol*) sobre Ethernet en `44818/udp`.
- Envía un paquete de solicitud de identidad (*request identity*) y devuelve fabricante, nombre de producto, número de serie, código de producto, revisión, IP interna y `Device Type` (útil para distinguir roles como `Human-Machine Interface (24)` o `Communications Adapter (12)`).

### 6.3 PLC Omron FINS (`omron-info`)

```bash
nmap -Pn -sU -p9600 --script omron-info <target>
```

- Protocolo **FINS** utilizado por PLC Omron; el script envía un comando de lectura de datos del controlador y extrae modelo, versión y parámetros de memoria (`Program Area Size`, `IOM size`, `No. DM Words`, `Timer/Counter`, `Expansion DM Size`, tarjeta de memoria).
- *Nota*: en el texto del capítulo el comando aparece escrito como `omrom-info`, mientras que la salida de Nmap muestra el nombre real `omron-info`.
- **Transporte dual**: los PLC Omron también pueden operar FINS sobre TCP (`9600/tcp`), por lo que conviene comprobar ambos protocolos.
- **Referencia de seguridad**: aviso `ICSA-15-274-01` — exposición de información sensible en texto plano en el segmento de red.

---

[← Cap. 8](08%20-%20Resumen%20-%20Cap%C3%ADtulo%208%20-%20Escaneo%20de%20sistemas%20Windows.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 9 completo](../09%20-%20Cap%C3%ADtulo%209%20-%20Escaneo%20de%20sistemas%20ICS-SCADA.md) | [Cap. 10 →](10%20-%20Resumen%20-%20Cap%C3%ADtulo%2010%20-%20Escaneo%20de%20mainframes.md)
