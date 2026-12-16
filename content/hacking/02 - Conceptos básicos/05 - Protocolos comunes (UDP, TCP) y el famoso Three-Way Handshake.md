---
title: "Protocolos comunes (UDP, TCP) y el famoso Three-Way Handshake"
source_video: "05 - Protocolos comunes (UDP, TCP) y el famoso Three-Way Handshake.mp4"
duration: "00:09:16"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - redes
  - hack4u
---

# Protocolos comunes (UDP, TCP) y el famoso Three-Way Handshake

Un servicio puede escuchar en un puerto TCP, en uno UDP o en otros protocolos. Como atacante tienes que saber por cuál escanear, porque un escaneo TCP y uno UDP no se hacen igual. En esta lección se comparan TCP y UDP, se observa el *Three-Way Handshake* en Wireshark con `nc` y se repasan los puertos y servicios más habituales.

## Objetivos de aprendizaje

- Diferenciar TCP (orientado a conexión) de UDP (sin conexión).
- Explicar las tres fases del Three-Way Handshake: `SYN` → `SYN-ACK` → `ACK`.
- Capturar un handshake real en Wireshark con `nc`.
- Memorizar los puertos y servicios TCP y UDP más comunes.

## Protocolos de red (⏱️ 00:00:06)

Existen muchos protocolos: **TCP**, **UDP**, **SCTP**, etc. TCP y UDP son los más comunes y son los que trata esta lección.

### TCP frente a UDP (⏱️ 00:00:06 – 00:00:57)

| Característica | TCP | UDP |
|---|---|---|
| Conexión | **Orientado a conexión** | **Sin conexión** |
| Verificación de errores | Sí | No |
| Entrega garantizada | Sí | No |
| Orden de los paquetes | Garantiza el orden de envío | No lo garantiza |
| Funcionamiento | Establece la conexión antes de enviar datos | Envía datos continuamente **sin comprobar** que lleguen |
| Uso | La mayoría de comunicaciones por Internet. Uno de los protocolos principales de TCP/IP | Servicios donde prima la velocidad o que no necesitan confirmación |

## El Three-Way Handshake (⏱️ 00:00:57)

Al establecer una conexión TCP se intercambian tres paquetes:

```text
SYN > SYN ACK > ACK
```

El instructor lo compara con una conversación:

1. **`SYN`**: tú inicias la conversación con un compañero.
2. **`SYN-ACK`**: el compañero responde y reconoce tu petición. `ACK` viene de *acknowledgement* (reconocimiento).
3. **`ACK`**: tú confirmas y la conexión queda establecida (⏱️ 00:01:43).

## Ver el handshake en Wireshark (⏱️ 00:01:45)

El instructor abre **Wireshark** en segundo plano y captura en la interfaz **loopback** (`lo`). Divide la terminal Kitty en dos paneles:

**Panel inferior: ponerse en escucha en el puerto 4646** (⏱️ 00:02:14)

```bash
nc -nlvp 4646
```

**Panel superior: conectarse a su propia IP en ese puerto** (⏱️ 00:02:37)

```bash
nc 192.168.111.42 4646
```

> [!note]
> **Netcat** (`nc`) sirve para hacer conexiones de red, entre otras cosas. Más adelante se usa mucho para escuchar conexiones, enviar y recibir datos y, sobre todo, recibir *reverse shells*. Sus parámetros se explican en clases posteriores.

### Filtrar por TCP (⏱️ 00:03:19)

La captura incluye algo de tráfico UDP. Para ver solo TCP, escribe en la barra de filtros de Wireshark:

```text
tcp
```

Los **tres últimos paquetes** muestran el handshake de la conexión al puerto 4646: `SYN`, `SYN, ACK` y `ACK` (⏱️ 00:03:46). Este patrón aparece en **cualquier conexión TCP**: al navegar por una web, al conectarte a un servicio, etc.

> [!tip] Por qué importa al escanear (⏱️ 00:04:15)
> Un servicio puede escuchar por TCP, por UDP o por otros protocolos. La herramienta de escaneo del curso, **Nmap**, usa **parámetros distintos** para TCP y para UDP. Tienes que decidir qué protocolo escaneas, porque no sabes de antemano qué puertos tiene abiertos la máquina ni en qué protocolo.

## Puertos y servicios comunes (⏱️ 00:05:06)

Hay **65 535 puertos** por protocolo. Se enumeran con Nmap. El instructor apunta en un archivo con `nvim` los que más se ven en auditorías y CTF:

```text
TCP
-----------------

21 -> FTP
22 -> SSH
23 -> (Telnet)
25 -> (SMTP)
53 -> (DNS)
80 -> HTTP
443 -> HTTPS
110 -> (POP3)
139, 445 -> (SMB)
143 -> (IMAP)

UDP
-----------------
53 -> (DNS)
69 -> (TFTP)
161 -> (SNMP)
```

### Servicios TCP (⏱️ 00:05:31 – 00:07:47)

| Puerto | Servicio | Descripción |
|---|---|---|
| 21 | FTP | Transferencia de archivos. |
| 22 | SSH | Acceso remoto a una máquina con usuario y contraseña o con pares de claves pública/privada. Es el más abundante en Internet, auditorías y CTF. |
| 23 | Telnet | Acceso remoto para manejar otra máquina como si estuvieras delante. |
| 25 | SMTP | *Simple Mail Transfer Protocol*: envío y recepción de correo electrónico. |
| 53 | DNS | Resolución de nombres de dominio. |
| 80 | HTTP | Páginas web. |
| 443 | HTTPS | Páginas web cifradas, las del "candadito". |
| 110 | POP3 | Recepción de correo. |
| 139, 445 | SMB | Recursos compartidos. Muy común en máquinas Windows y Linux, y sobre todo en **redes internas de empresa**. |
| 143 | IMAP | Acceso al correo. |

> [!warning] SMB en redes internas (⏱️ 00:06:45)
> SMB "hace mucho daño" en las auditorías de redes internas. Ataques como el **SMB Relay** se verán en el futuro curso de **Active Directory**.

### Servicios UDP (⏱️ 00:07:47 – 00:08:53)

| Puerto | Servicio | Descripción |
|---|---|---|
| 53 | DNS | Igual que por TCP. |
| 69 | TFTP | *Trivial File Transfer Protocol*. |
| 161 | SNMP | Muy frecuente en CTF. Si la *community string* es predecible (`public`, `private`…), permite recoger información interna privilegiada de la máquina. |

Por UDP hay menos servicios comunes, porque la mayoría opera por TCP.

> [!tip]
> El instructor recomienda investigar cada servicio y protocolo por tu cuenta para entender qué hace cada uno.

## Práctica Guiada (Manos a la Obra)

1. Abre Wireshark y captura en la interfaz `lo`.
2. En una terminal, ponte en escucha:
   ```bash
   nc -nlvp 4646
   ```
3. En otra terminal, conéctate:
   ```bash
   nc 127.0.0.1 4646
   ```
4. En Wireshark, filtra con `tcp.port == 4646` y localiza los paquetes `SYN`, `SYN, ACK` y `ACK`.
5. Escribe algo en una terminal y comprueba que llega a la otra. Observa los paquetes `PSH, ACK`.
6. Consulta los servicios asociados a los puertos comunes en tu sistema:
   ```bash
   grep -wE "21|22|23|25|53|69|80|110|139|143|161|443|445" /etc/services
   ```

- [ ] Handshake `SYN`/`SYN-ACK`/`ACK` identificado en Wireshark.
- [ ] Diferencias entre TCP y UDP entendidas.
- [ ] Tabla de puertos comunes memorizada.

## Preguntas de Repaso

> [!question]- ¿Cuál es la diferencia principal entre TCP y UDP?
> TCP está orientado a conexión: verifica errores, garantiza la entrega y el orden. UDP no establece conexión ni comprueba que los datos lleguen.

> [!question]- Describe el Three-Way Handshake.
> El cliente envía `SYN`. El servidor responde `SYN-ACK`, reconociendo la petición. El cliente confirma con `ACK` y la conexión TCP queda establecida.

> [!question]- ¿Cómo se observa un handshake en local con las herramientas de la clase?
> Se captura la interfaz `lo` con Wireshark, se escucha con `nc -nlvp 4646`, se conecta con `nc <IP> 4646` y se filtra por `tcp`. Los tres paquetes del handshake aparecen al final.

> [!question]- ¿Por qué importa distinguir TCP de UDP al escanear con Nmap?
> Porque un servicio puede escuchar por cualquiera de los dos. Nmap usa parámetros distintos para cada protocolo, y si escaneas solo uno puedes perder servicios del otro.

> [!question]- ¿Qué servicios corren por defecto en los puertos 22, 445 y 161/UDP?
> 22: SSH. 445: SMB (junto con 139). 161/UDP: SNMP.

> [!question]- ¿Por qué SNMP es interesante en un CTF?
> Si la *community string* es predecible (`public`, `private`), permite extraer información interna y privilegiada de la máquina.
