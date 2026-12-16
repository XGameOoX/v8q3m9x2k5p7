---
title: "Tshark, ARP y WiFi"
aliases:
  - "Tshark, ARP, WiFi"
  - "ARP Poisoning y análisis de tráfico WiFi"
course: eJPT
module: "Host & Network Penetration Testing — Network Attacks"
type: lab
tags:
  - ine/ejpt/network
  - tipo/lab
lang: es
---

# 🔬 Tshark, ARP y WiFi

← [Inicio](../../../README.md) / [eJPT](../../README.md) / [Ataques basados en red](../2-network-attack.md) / **Tshark, ARP y WiFi**

## Lab 1

> [!example] 🔬 [Getting Started: Tshark](https://attackdefense.com/challengedetails?cid=1)
> - Uso básico de **Tshark**

```bash
tshark -v
```

```bash
TShark (Wireshark) 2.6.1 (Git v2.6.1 packaged as 2.6.1-0ubuntu2~16.04.0)
```

> [!note] Hallazgo
> La versión de Tshark en ejecución es `2.6.1`.

```bash
tshark -D
```

- Estas son todas las interfaces de red soportadas para monitorización:

![tshark -D](assets/image-20230324111823330.png)

- Captura (*sniff*) de tráfico en `eth0`:

```bash
tshark -i eth0
```

![tshark -i eth0](assets/image-20230324112011882.png)

> [!note] Permisos
> El usuario `student` no tiene permisos para capturar tráfico en la interfaz `eth0`.

- Muestra la lista de paquetes del archivo `.pcap`:

```bash
tshark -r HTTP_traffic.pcap
```

- Cuenta el número de líneas del archivo `.pcap` para obtener el total de paquetes:

```bash
tshark -r HTTP_traffic.pcap | wc -l
	30418 # lines in the file
```

![tshark -r HTTP_traffic.pcap](assets/2025-04-07_22-05-18_970.png)

- Lee los primeros 100 paquetes del archivo `.pcap`:

```bash
tshark -r HTTP_traffic.pcap -c 100
```

- Lista las estadísticas de jerarquía de protocolos (*Protocol Hierarchy Statistics*) del archivo `.pcap`:

```bash
tshark -r HTTP_traffic.pcap -z io,phs -q
```

![tshark -r HTTP_traffic.pcap -z io,phs -q](assets/image-20230324113306740.png)

------

## Lab 2

> [!example] 🔬 [Filtering Basics: HTTP](https://attackdefense.com/challengedetails?cid=2)
> - Uso y filtrado con **Tshark**

### Filtrado (Filtering)

- Muestra el tráfico `HTTP` de un archivo `.pcap`:

```bash
tshark -r HTTP_traffic.pcap -Y 'http'
tshark -r HTTP_traffic.pcap -Y 'http' | more
```

![tshark -r HTTP_traffic.pcap -Y 'http'](assets/image-20230324115801714.png)

- Muestra únicamente los paquetes IP enviados desde la dirección IP `192.168.252.128` hacia la dirección IP `52.32.74.91`:

```bash
tshark -r HTTP_traffic.pcap -Y "ip.src==192.168.252.128 && ip.dst==52.32.74.91"
```

![tshark -r HTTP_traffic.pcap -Y "ip.src==192.168.252.128 && ip.dst==52.32.74.91"](assets/image-20230324120102950.png)

- Imprime únicamente los paquetes que contienen peticiones `GET`:

```bash
tshark -r HTTP_traffic.pcap -Y "http.request.method==GET"
```

![tshark -r HTTP_traffic.pcap -Y "http.request.method==GET"](assets/image-20230324120221796.png)

- Imprime únicamente los paquetes con la marca de tiempo del *frame*, la IP de origen y la URL para todas las peticiones `GET`:

```bash
tshark -r HTTP_traffic.pcap -Y "http.request.method==GET" -Tfields -e frame.time -e ip.src -e http.request.full_uri
```

![tshark -r HTTP_traffic.pcap -Y "http.request.method==GET" -Tfields -e frame.time -e ip.src -e http.request.full_uri](assets/image-20230324120636235.png)

- Imprime los paquetes que contienen una cadena específica:

```bash
tshark -r HTTP_traffic.pcap -Y "http contains password"
```

![tshark -r HTTP_traffic.pcap -Y "http contains password"](assets/image-20230324120756645.png)

> [!note] Resultado
> `4` paquetes HTTP contienen la cadena `password`.

- Comprueba la **IP de destino** para las peticiones `GET` enviadas a `www.nytimes.com`:

```bash
tshark -r HTTP_traffic.pcap -Y "http.request.method==GET && http.host==www.nytimes.com" -Tfields -e ip.dst
```

![tshark -r HTTP_traffic.pcap -Y "http.request.method==GET && http.host==www.nytimes.com" -Tfields -e ip.dst](assets/image-20230324121036977.png)

> [!note] Resultado
> `170.149.159.130` es la IP de destino de `www.nytimes.com`.

- Comprueba el **session ID** utilizado por `192.168.252.128` para `amazon.in`:

```bash
tshark -r HTTP_traffic.pcap -Y "ip contains amazon.in && ip.src==192.168.252.128" -Tfields -e ip.src -e http.cookie
```

![tshark -r HTTP_traffic.pcap -Y "ip contains amazon.in && ip.src==192.168.252.128" -Tfields -e ip.src -e http.cookie](assets/image-20230324121407664.png)

> [!note] Resultado
> `278-7381968-4337153` es el *session ID*.

- Identifica el tipo de **sistema operativo (OS)** de la máquina con IP `192.168.252.128`:

```bash
tshark -r HTTP_traffic.pcap -Y "ip.src==192.168.252.128 && http" -Tfields -e http.user_agent
```

![tshark -r HTTP_traffic.pcap -Y "ip.src==192.168.252.128 && http" -Tfields -e http.user_agent](assets/image-20230324121744533.png)

- Usa la cadena `User_agent` para identificar la distribución específica:

`Mozilla/5.0 (X11; Linux x86_64; rv:31.0) Gecko/20100101 Firefox/31.0 Iceweasel/31.8.0`

> [!note] Resultado
> El sistema operativo es `Linux x86_64; rv:31.0` — [user-agents.net](https://user-agents.net/string/mozilla-5-0-x11-linux-x86-64-rv-31-0-gecko-20100101-firefox-31-0-iceweasel-31-8-0)

------

## Lab 3 - ARP Poisoning

> [!example] 🔬 *Laboratorio de la plataforma INE*
> - Ataque de **ARP Poisoning** contra un servidor `telnet`
>   - La máquina cliente se autentica con el servidor `telnet` cada 30 segundos
> - Obtener las credenciales de acceso a `telnet`
> - Herramientas: **`arpspoof`** y **`Wireshark`**

- Monitoriza el tráfico en la interfaz `eth1` de la máquina atacante Kali:

```bash
ip -br -c a
	eth1  UP  10.100.13.140/24
```

### Enumeración

```bash
nmap 10.100.13.0/24
```

```bash
Nmap scan report for 10.100.13.1
    22/tcp   open  ssh
    3389/tcp open  ms-wbt-server
# ^^ Gateway machine, do not attack

Nmap scan report for 10.100.13.36
    22/tcp open  ssh
    23/tcp open  telnet
# ^^ Telnet server machine

Nmap scan report for 10.100.13.140
    3389/tcp open  ms-wbt-server
    5910/tcp open  cm
# ^^ Client machine
```

![nmap 10.100.13.0/24](assets/image-20230324125014246.png)

### Ataque de ARP Poisoning

- Para interceptar el tráfico de otras máquinas, configura la VM atacante Kali para reenviar paquetes IP (*IP forwarding*):

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
```

- Inicia el ataque de *ARP poisoning* con la herramienta [**`arpspoof`**](https://www.kali.org/tools/dsniff/#arpspoof):

```bash
arpspoof -i eth1 -t 10.100.13.37 -r 10.100.13.36
# -t = target
# -r = host
```

- Abre `Wireshark` e inicia la captura de tráfico en `eth1`:
  - Aplica el filtro `telnet`

![Captura de tráfico telnet en Wireshark](assets/image-20230324130442438.png)

- Sigue el flujo TCP (**Follow TCP Stream**) y encuentra las credenciales de `telnet`:
  - Detén la captura y la herramienta `arpspoof`

![Credenciales de telnet en Follow TCP Stream](assets/image-20230324130614957.png)

> [!note] Credenciales obtenidas
> Las credenciales de `Telnet` son `admin`:`MyS3cr3tP455`.

```bash
telnet 10.100.13.36
```

![Verificación de acceso por Telnet](assets/2023-03-24_13-11.png)

------

## Lab 4 - Análisis de tráfico WiFi

> [!example] 🔬 [WiFi Security: Traffic Analysis I](https://attackdefense.com/challengedetails?cid=1141)
> - Análisis básico de tráfico **WiFi** con `Wireshark`

- Encuentra el nombre del SSID abierto (*Open SSID*) en la captura de paquetes usando el filtro:
  - Beacon frame = `0x0008`
  - Wlan tag `48` = **[RSN-IE](https://mrncciew.com/2014/08/21/cwsp-rsn-information-elements/)** (*Robust Security Network Information Element*)

```bash
(wlan.fc.type_subtype == 0x0008) && (!(wlan.wfa.ie.wpa.version == 1)) &&
!(wlan.tag.number == 48)
```

![Filtro de Open SSID en Wireshark](assets/image-20230324134003319.png)

> [!success]- Revelar Flag — El nombre del Open SSID es: 🚩
> `SecurityTube_Open`

- Encuentra el canal en el que opera `Home_Network`:

```bash
wlan contains Home_Network
```

![Canal de Home_Network en Wireshark](assets/image-20230324134539505.png)

> [!success]- Revelar Flag — `Home_Network` opera en el canal: 🚩
> `6`

- Identifica qué mecanismo de seguridad tiene configurado el SSID `LazyArtists`:

```bash
wlan contains LazyArtists
```

![Seguridad de LazyArtists en Wireshark](assets/image-20230324134946480.png)

> [!success]- Revelar Flag — La seguridad configurada en `LazyArtists` es: 🚩
> `WPA2-PSK`

- Comprueba la configuración de **WPS** para el SSID `Amazon Wood`:

```bash
(wlan.ssid contains "Amazon") && (wlan.fc.type_subtype == 0x0008)
```

> [!note] Hallazgo
> WPS está habilitado.

![Configuración WPS en Amazon Wood](assets/image-20230324142851202.png)

- Cuenta los paquetes del dispositivo con dirección MAC `e8:de:27:16:87:18`:
  - `wlan.ta` = transmitidos (*transmitter address*)
  - `wlan.ra` = recibidos (*receiver address*)

```bash
(wlan.ta == e8:de:27:16:87:18)  ||  (wlan.ra == e8:de:27:16:87:18)
```

![Conteo de paquetes por dirección MAC](assets/image-20230324143309045.png)

> [!success]- Revelar Flag — El número total de paquetes es: 🚩
> `5701`

- Encuentra una **dirección MAC específica** que intercambia datos con el SSID `SecurityTube_Open`:
  - `SecurityTube_Open` está alojado en el BSSID `e8:de:27:16:87:18`

```bash
(wlan.bssid == e8:de:27:16:87:18) && (wlan.fc.type_subtype == 0x0020)
```

![Dirección MAC intercambiando datos con SecurityTube_Open](assets/image-20230324143952217.png)

> [!success]- Revelar Flag — La dirección MAC es: 🚩
> `5c:51:88:31:a0:3b`

- Encuentra la marca de tiempo TSF (*TSF timestamp*) del paquete **Association Response** enviado desde el punto de acceso `SecurityTube_Open` a una estación:

```bash
((wlan.bssid == e8:de:27:16:87:18) && (wlan.addr==5c:51:88:31:a0:3b)) &&
(wlan.fc.type_subtype == 0x0001)
```

![TSF timestamp de Association Response](assets/image-20230324144333613.png)

> [!success]- Revelar Flag — El TSF timestamp es: 🚩
> `115152625`

------

## Lab 5 - Filtrado de tráfico WiFi

> [!example] 🔬 [Filtering Advanced: WiFi](https://attackdefense.com/challengedetails?cid=4)
> - Uso y filtrado avanzado con **Tshark**

- Muestra únicamente tráfico WiFi:

```bash
tshark -r WiFi_traffic.pcap -Y "wlan"
```

![tshark -r WiFi_traffic.pcap -Y "wlan" | more](assets/image-20230324145113459.png)

- Muestra únicamente los paquetes de desautenticación (*deauthentication*):
  - *Cada management frame en WiFi se clasifica según un **tipo (type)** y un **subtipo (subtype)***
  - `wlan.fc.type_subtype == 0x000c` — el AP envía *deauthentication frames*

```bash
tshark -r WiFi_traffic.pcap -Y "wlan.fc.type_subtype==0x000c"
```

![tshark -r WiFi_traffic.pcap -Y "wlan.fc.type_subtype==0x000c"](assets/image-20230324145545783.png)

- Muestra únicamente los paquetes del `WPA handshake`:
  - **EAPoL** (*Extensible Authentication Protocol over LAN*) se utiliza para el *WPA handshake*

```bash
tshark -r WiFi_traffic.pcap -Y "eapol"
```

![tshark -r WiFi_traffic.pcap -Y "eapol"](assets/image-20230324145657998.png)

- Muestra únicamente los valores de **SSID** y **BSSID** de todos los *beacon frames*:

```bash
tshark -r WiFi_traffic.pcap -Y "wlan.fc.type_subtype==8" -Tfields -e wlan.ssid -e wlan.bssid
```

![tshark -r WiFi_traffic.pcap -Y "wlan.fc.type_subtype==8" -Tfields -e wlan.ssid -e wlan.bssid](assets/image-20230324150035789.png)

- Comprueba el BSSID del SSID `LazyArtists`:

```bash
tshark -r WiFi_traffic.pcap -Y "wlan.ssid==LazyArtists" -Tfields -e wlan.bssid
```

![tshark -r WiFi_traffic.pcap -Y "wlan.ssid==LazyArtists" -Tfields -e wlan.bssid](assets/image-20230324150413400.png)

> [!note] Resultado
> El BSSID de `LazyArtists` es **`fc:b0:c4:91:71:e0`**.

- Muestra el canal en el que opera `Home_Network`:

```bash
tshark -r WiFi_traffic.pcap -Y "wlan.ssid==Home_Network" -Tfields -e wlan_radio.channel
```

![tshark -r WiFi_traffic.pcap -Y "wlan.ssid==Home_Network" -Tfields -e wlan_radio.channel](assets/image-20230324150612379.png)

> [!note] Resultado
> El canal operativo de `Home_Network` es **`6`**.

- Muestra los dos dispositivos que recibieron los mensajes de desautenticación (*deauth*):

```bash
tshark -r WiFi_traffic.pcap -Y "wlan.fc.type_subtype==0x000c" -Tfields -e wlan.ra
```

![tshark -r WiFi_traffic.pcap -Y "wlan.fc.type_subtype==0x000c" -Tfields -e wlan.ra](assets/image-20230324150852601.png)

> [!note] Resultado
> Las direcciones MAC de los dos dispositivos son `6c:19:8f:5f:81:74` y `bc:ae:c5:c3:5e:01`.

- Comprueba el fabricante (*vendor*) y el modelo del dispositivo con dirección MAC `5c:51:88:31:a0:3b`:

```bash
tshark -r WiFi_traffic.pcap -Y "wlan.ta==5c:51:88:31:a0:3b && http" -Tfields -e http.user_agent
```

![tshark -r WiFi_traffic.pcap -Y "wlan.ta==5c:51:88:31:a0:3b && http" -Tfields -e http.user_agent](assets/image-20230324151147182.png)

> [!note] Resultado
> El dispositivo es un **Motorola MotoG3**.

------
