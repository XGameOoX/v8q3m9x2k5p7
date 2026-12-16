# Resumen técnico — Capítulo 3: Escaneo de redes

[← Cap. 2](02%20-%20Resumen%20-%20Cap%C3%ADtulo%202%20-%20Familiariz%C3%A1ndose%20con%20la%20familia%20de%20Nmap.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 3 completo](../03%20-%20Cap%C3%ADtulo%203%20-%20Escaneo%20de%20redes.md) | [Cap. 4 →](04%20-%20Resumen%20-%20Cap%C3%ADtulo%204%20-%20Tareas%20de%20reconocimiento.md)

## 1. Matriz de técnicas de *ping scan*

La opción `-sn` omite la fase de *port scanning* y ejecuta únicamente el descubrimiento de *hosts*. Para inspección de paquetes enviados y recibidos en cualquier técnica, se emplea `--packet-trace`.

| Flag | Técnica | Sonda enviada | Por defecto | Respuesta de *host* activo | Sin privilegios (*fallback*) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `-PS[puertos]` | TCP SYN ping | Paquete TCP SYN | Puerto `80` | `SYN/ACK` (abierto, Nmap responde `RST`) o `RST` (cerrado) | Usa `connect()` (`SYN/ACK` = éxito; `RST` = `ECONNREFUSED`) |
| `-PA[puertos]` | TCP ACK ping | Paquete TCP vacío con flag `ACK` | Puerto `80` | `RST` (al no existir conexión previa) | Degrada a TCP SYN ping vía `connect()` |
| `-PU[puertos]` | UDP ping | Paquete UDP vacío | Puerto objetivo | ICMP *port unreachable* | Requiere *raw packets* / puertos cerrados óptimos |
| `-PE` | ICMP Echo | *ICMP echo request* (type 8 / code 0) | — | *ICMP echo reply* (type 0 / code 0) | — |
| `-PP` | ICMP Timestamp | *ICMP timestamp request* | — | *ICMP timestamp reply* | — |
| `-PM` | ICMP Address Mask | *ICMP address mask request* | — | *ICMP address mask reply* | — |
| `-PY[puertos]` | SCTP INIT ping | Paquete SCTP INIT | Puerto `80` | `SCTP ACK` / `INIT ACK` (abierto) o `ABORT` (cerrado) | **Sin *fallback***: falla en Unix sin privilegios |
| `-PO[protos]` | IP Protocol ping | Paquetes IP con cabeceras de protocolo | `1` (ICMP), `2` (IGMP), `4` (IP-in-IP) | Respuesta de cualquiera de los protocolos | Requiere privilegios |
| `-PR` | ARP ping | Solicitud ARP (*who-has*) | LAN Ethernet local | *ARP reply* (revela IP y MAC) | Automático en LAN privada; en IPv6 usa ICMPv6 Neighbor Discovery |

---

## 2. *Ping scans* de capa de transporte (`-PS`, `-PA`, `-PU`, `-PY`)

### TCP SYN (`-PS`) y TCP ACK (`-PA`)

```bash
# TCP SYN ping (puerto 80 por defecto o lista/rango personalizado)
nmap -sn -PS 192.168.1.1/24
nmap -sn -PS80,21,53 <target>
nmap -sn -PS1-1000 <target>
nmap -sn -PS80,100-1000 <target>

# TCP ACK ping (útil si se bloquean SYN e ICMP echo)
nmap -sn -PA 192.168.0.1/24
nmap -sn -PA21,22,80 <target>
nmap -sn -PA80-150 <target>
nmap -sn -PA22,1000-65535 <target>
```

- **Selección por sistema objetivo**: en redes Windows conviene sondear puertos habituales como `139` y `445` con `-PS`.
- **Limitaciones ante *firewalls***:
  - Si un *firewall* descarta paquetes `RST`, `-PS` solo detectará el *host* si se sondea un puerto abierto (`SYN/ACK`).
  - Los *firewalls* modernos con inspección de estado (*stateful*) suelen bloquear `-PA` al detectar paquetes `ACK` sin conexión establecida.
- **Privilegios**: sin permisos de *raw packets*, `-PS` usa `connect()` y `-PA` deja de enviar `ACK` para convertirse en un TCP SYN ping vía `connect()`.

### UDP (`-PU`) y SCTP INIT (`-PY`)

```bash
# UDP ping (útil ante filtrado TCP estricto con UDP expuesto)
nmap -sn -PU <target>
nmap -sn -PU1337,11111 <target>
nmap -sn -PU1337-1339 <target>

# SCTP INIT ping
nmap -sn -PY <target>
nmap -sn -PY21,22,80 <target>
nmap -sn -PY22,1000-1005 <target>
```

> [!warning] Falsos negativos en `-PU` y restricción en `-PY`
> - En **UDP (`-PU`)**, los servicios en puertos **abiertos** suelen ignorar paquetes UDP vacíos y marcarán erróneamente al *host* como desconectado. Selecciona **puertos cerrados** para provocar respuestas ICMP *port unreachable*.
> - En **SCTP INIT (`-PY`)**, la ejecución requiere privilegios en sistemas Unix; no existe mecanismo alternativo (*fallback*) si se lanza sin privilegios.

---

## 3. *Ping scans* ICMP, protocolo IP y ARP (`-PE`, `-PP`, `-PM`, `-PO`, `-PR`)

### ICMP (`-PE`, `-PP`, `-PM`)

```bash
nmap -sn -PE <target>   # ICMP echo request
nmap -sn -PP <target>   # ICMP timestamp request
nmap -sn -PM <target>   # ICMP address mask request
```

- Aunque el tráfico ICMP suele bloquearse en redes remotas, es efectivo en redes locales.
- `-PP` y `-PM` pueden evadir *firewalls* mal configurados que solo filtran *ICMP echo* (`-PE`).

### Protocolo IP (`-PO`)

```bash
# Por defecto envía ICMP (1), IGMP (2) e IP-in-IP (4)
nmap -sn -PO <target>

# Selección manual de protocolos IP (ej. ICMP, IGMP, UDP)
nmap -sn -PO1,2,17 <target>

# Añadir payload aleatorio (por defecto los paquetes van vacíos)
nmap -sn -PO --data-length 100 <target>
```

Protocolos IP cuyas cabeceras rellena Nmap por completo al usar `-PO` (cualquier otro número envía únicamente la cabecera IP):

| Protocolo | Número IP |
| :--- | :---: |
| ICMP | `1` |
| IGMP | `2` |
| IP-in-IP | `4` |
| TCP | `6` |
| UDP | `17` |
| SCTP | `132` |

### ARP (`-PR`) y comportamiento en LAN

```bash
# ARP ping scan (muestra IP, latencia y dirección MAC/fabricante)
nmap -sn -PR 192.168.0.1/24

# Desactivar ARP automático en LAN privada y forzar sondas IP
nmap -sn -PS --send-ip 192.168.1.254

# Suplantar la dirección MAC de origen (evasión de IDS)
nmap -sn -PR --spoof-mac <mac_address> <target>
```

> [!important] Prioridad de ARP en redes locales
> Al escanear direcciones privadas en la misma LAN Ethernet, Nmap ejecuta **ARP automáticamente** aunque se indiquen otros flags (como `-PS`), porque necesita resolver la MAC antes de enviar cualquier paquete. Para omitir ARP y forzar el envío de sondas IP de capa 3, añade `--send-ip`. En redes IPv6, `-PR` utiliza **ICMPv6 Neighbor Discovery**.

---

## 4. *Ping scans* avanzados (combinación de sondas)

Nmap permite combinar múltiples técnicas de descubrimiento en un solo comando para reducir falsos negativos y adaptarse a reglas de filtrado mixtas:

```bash
nmap -sn --send-ip \
  -PS21,22,23,25,80,445,443,3389,8080 \
  -PA80,443,8080 \
  -PO1,2,4,6 \
  -PU631,161,137,123 \
  192.168.1.1/24
```

- `--send-ip` evita que Nmap resuelva el escaneo en LAN únicamente mediante ARP.
- Enviar más sondas aumenta la tasa de detección, pero incrementa el ruido en red y reduce el sigilo.
- Conviene ajustar las sondas al entorno objetivo (p. ej., incluir puertos SMB en redes Windows). Referencia de eficacia de sondas de David Fifield y Fyodor: `https://www.bamsoftware.com/wiki/Nmap/EffectivenessOfPingProbes`.

---

## 5. Descubrimiento *broadcast* mediante NSE (`broadcast-ping`)

El script NSE `broadcast-ping` envía solicitudes *ICMP echo request* a la dirección de *broadcast* local `255.255.255.255` y escucha respuestas *ICMP echo reply* (IP y MAC) sin necesidad de especificar objetivos previos ni sondear cada equipo individualmente.

```bash
# Descubrimiento básico sin objetivo explícito
nmap --script broadcast-ping

# Ajustar sondas, timeout e interfaz
nmap --script broadcast-ping --script-args broadcast-ping.num_probes=5
nmap --script broadcast-ping --script-args broadcast-ping.timeout=10000
nmap --script broadcast-ping --script-args broadcast-ping.interface=wlan3

# Añadir dinámicamente los hosts descubiertos a la cola de escaneo
nmap --script broadcast-ping --script-args=newtargets
nmap --script broadcast-ping --script-args max-newtargets=3
```

| Argumento (`--script-args`) | Función |
| :--- | :--- |
| `broadcast-ping.num_probes=<n>` | Aumenta el número de *ICMP echo requests* enviadas |
| `broadcast-ping.timeout=<ms>` | Aumenta el tiempo de espera en ms (útil en redes grandes o con alta latencia) |
| `broadcast-ping.interface=<iface>` | Limita el envío a una interfaz concreta (por defecto usa todas las interfaces con IPv4) |
| `newtargets` | Biblioteca `target`: añade dinámicamente las IP descubiertas a la cola de escaneo de Nmap |
| `max-newtargets=<n>` | Limita el número máximo de nuevos objetivos añadidos dinámicamente |

---

## 6. Escaneo y descubrimiento en IPv6 (`-6`)

La opción `-6` habilita el modo IPv6 para *port scanning* TCP (incluidos *raw packets*), detección de servicios, detección de SO (`-O`), escaneo agresivo (`-A`), scripts NSE y descubrimiento de vecinos IPv6 (*IPv6 neighbor discovery*).

```bash
# Colocar -6 al inicio para inicializar Nsock en modo IPv6 cuanto antes
nmap -6 <target>
nmap -6 -sT <target>
nmap -6 -O <target>
nmap -6 -A <target>
```

- La base de datos de huellas (*fingerprints*) de SO para IPv6 tiene un formato distinto al de IPv4 (`https://nmap.org/book/osdetect-ipv6-methods.html`).
- Como el escaneo por fuerza bruta del espacio IPv6 es inviable, Nmap provee scripts NSE *multicast* para descubrir objetivos en la LAN:

| Script NSE | Mecanismo de descubrimiento | Ejemplo de uso |
| :--- | :--- | :--- |
| `targets-ipv6-multicast-mld` | Solicitudes **MLD** (*Multicast Listener Discovery*) en LAN | `nmap -6 --script targets-ipv6-multicast-mld --script-args interface=en0` |
| `targets-ipv6-multicast-slaac` | ICMPv6 Router Advertisements para activar **SLAAC** | `nmap -6 --script targets-ipv6-multicast-slaac --script-args interface=en0 -sn` |
| `targets-ipv6-multicast-echo` | *ICMPv6 echo request* a la dirección *multicast* de todos los nodos (`ff02::1`) | `nmap -6 --script targets-ipv6-multicast-echo --script-args 'newtargets,interface=eth0' -sL` |
| `targets-ipv6-multicast-invalid-dst` | Solicitudes ICMPv6 con cabecera de extensión inválida a `ff02::1` | `nmap -6 --script=targets-ipv6-multicast-invalid-dst.nse --script-args 'newtargets,interface=eth0' -sn` |

---

## 7. Suplantación de IP de origen: *Idle Scanning* (`-sI`)

El *idle scanning* (creado por Salvatore Sanfilippo en 1998) permite escanear puertos suplantando la IP de origen mediante un tercer equipo inactivo (*zombie host*) que genere números de secuencia **IP ID incrementales**.

### 1) Localizar un *zombie host* válido

Buenos candidatos suelen ser dispositivos sencillos y con poco tráfico (*routers* domésticos, impresoras, cámaras IP).

```bash
# Con el script NSE ipidseq (buscar resultado: Incremental!)
nmap -p80 --script ipidseq <red>/24
nmap -p80 --script ipidseq -iR 1000

# Alternativa con detección de SO en modo verbose
nmap -sV -v -O <target>
```

### 2) Ejecutar el *idle scan*

```bash
nmap -Pn -sI <zombie_host> <target>
```

### Mecánica interna

1. Nmap consulta la secuencia IP ID actual del *zombie host*.
2. Envía un paquete TCP `SYN` al objetivo **suplantando la IP de origen** del *zombie*.
3. Si el puerto del objetivo está **abierto**, este responde `SYN/ACK` al *zombie*, provocando que el *zombie* incremente su IP ID (al responder con `RST`).
4. Nmap vuelve a sondear el IP ID del *zombie* y evalúa el incremento para inferir el estado del puerto en el objetivo.

> [!warning] Requisitos críticos y riesgos de exposición
> - **Actividad del *zombie***: si otros *hosts* se comunican con el *zombie* durante el escaneo, su IP ID aumentará y generará falsos positivos.
> - **Clase de IP ID**: los sistemas operativos modernos ya no usan secuencias IP ID incrementales (si el *zombie* devuelve `All zeros` o no responde en el puerto 80, Nmap aborta con `QUITTING!`).
> - **Filtrado de ISP**: muchos ISP bloquean paquetes suplantados o reescriben la IP de origen por tu **IP real**. Nmap no puede detectar esta reescritura, lo que expondría tu IP verdadera al objetivo.

---

## 8. Uso de *port scanning* para el descubrimiento de *hosts*

Es posible omitir la fase de descubrimiento (`-Pn`) y la resolución DNS inversa (`-n`), apoyándose exclusivamente en un escaneo de puertos dirigidos (p. ej., puerto `80` en rangos de servidores web):

```bash
nmap -Pn -p80 -n <target>
```

- **Equivalencia de tráfico**: `nmap -Pn -p80 -n <target>` (usando *SYN scan* por defecto) genera el **mismo tráfico de red** que `nmap -sn -PS80 -n <target>`, verificable con `--packet-trace`:
  1. Envía TCP `SYN` al puerto `80`.
  2. `RST` indica puerto cerrado; `SYN/ACK` indica puerto abierto (Nmap envía `RST` para cerrar la conexión).
- **Sin privilegios**: tanto el *port scan* como el *SYN ping scan* recurren a la llamada al sistema `connect()` cuando no se dispone de permisos para enviar *raw packets*, produciendo resultados equivalentes para determinar si el *host* está activo.

---

[← Cap. 2](02%20-%20Resumen%20-%20Cap%C3%ADtulo%202%20-%20Familiariz%C3%A1ndose%20con%20la%20familia%20de%20Nmap.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 3 completo](../03%20-%20Cap%C3%ADtulo%203%20-%20Escaneo%20de%20redes.md) | [Cap. 4 →](04%20-%20Resumen%20-%20Cap%C3%ADtulo%204%20-%20Tareas%20de%20reconocimiento.md)
