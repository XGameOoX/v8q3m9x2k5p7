---
title: "Descubrimiento de equipos en la red local (ARP e ICMP) y tips"
source_video: "18 - Descubrimiento de equipos en la red local (ARP e ICMP) y Tips.mp4"
duration: "00:20:37"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - reconocimiento
  - descubrimiento-hosts
  - hack4u
---

# Descubrimiento de equipos en la red local (ARP e ICMP) y tips

Antes de auditar equipos hay que **descubrir cuáles están activos** en el segmento de red. En esta lección se comparan varias técnicas: *ping sweep* con Nmap, `arp-scan`, `netdiscover`, scripts propios en Bash (por ICMP y por puertos TCP comunes) y **masscan**, que es mucho más rápido. También se da un tip de auditorías reales: escanear más allá de lo que indica la máscara de red.

## Objetivos de aprendizaje

- Descubrir hosts con `nmap -sn`, `arp-scan` y `netdiscover`.
- Construir `hostDiscovery.sh` con `ping` + `timeout` e hilos.
- Descubrir hosts que no responden a ICMP probando puertos TCP comunes.
- Usar `masscan` con `--rate` para escanear redes grandes.
- Entender por qué conviene escanear `/16` aunque la máscara diga `/24`.

## Punto de partida (⏱️ 00:00:06)

`hostname -I` o `ifconfig` muestran la IP `192.168.111.42` y la máscara `255.255.255.0` → red **`/24`** (clase C).

## Herramientas de descubrimiento

### Nmap: *ping sweep* (⏱️ 00:00:36)

```bash
nmap -sn 192.168.111.0/24
```

### `arp-scan` (⏱️ 00:01:09)

Descubre hosts enviando **solicitudes ARP**, no ICMP. A menudo es más rápido:

```bash
arp-scan -I ens33 --localnet --ignoredups
```

- `-I ens33`: tu interfaz. La tuya puede llamarse `eth0` u otro nombre.
- `--ignoredups`: oculta las respuestas duplicadas (`DUP`) (⏱️ 00:02:05).

### `netdiscover` (⏱️ 00:02:29)

```bash
netdiscover -i ens33
```

Barre automáticamente un rango muy amplio (`/16`, de `0.0` a `255.255`). Puede servir para descubrir equipos fuera de tu `/24`. El instructor **no lo usa mucho** y prefiere `arp-scan`.

## Tip de auditorías reales: escanea más allá de tu máscara (⏱️ 00:03:06)

> [!important]
> Aunque tu máscara sea `255.255.255.0` (`/24`), escanea también la `/16` (`192.168.0.0/16`). En auditorías a empresas es habitual encontrar equipos en otros rangos (por ejemplo, `192.168.87.16`). El cliente asegura que hay **segmentación**, pero confunde **subnetting con segmentación**. El subnetting no aísla los equipos entre sí (⏱️ 00:03:37 – 00:05:05).

## Descubrimiento manual por ICMP (⏱️ 00:05:05)

```bash
ping -c1 192.168.111.1          # Responde -> código de estado 0
ping -c1 192.168.111.191        # No existe -> tarda y devuelve un código distinto de 0
```

Para que un host apagado no te haga esperar, limita el tiempo a 1 segundo con `timeout` y oculta toda la salida (⏱️ 00:06:01):

```bash
timeout 1 bash -c "ping -c1 192.168.111.191" &>/dev/null
echo $?
# 124  -> no responde (código de timeout)

timeout 1 bash -c "ping -c1 192.168.111.1" &>/dev/null && echo "[+] El host está activo"
```

### `hostDiscovery.sh` por ICMP (⏱️ 00:07:27)

```bash
#!/bin/bash

function ctrl_c(){
  echo -e "\n\n[!] Saliendo...\n"
  tput cnorm; exit 1
}

# Ctrl+C
trap ctrl_c SIGINT

tput civis

for i in $(seq 1 254); do
  timeout 1 bash -c "ping -c1 192.168.111.$i" &>/dev/null && echo "[+] Host 192.168.111.$i - ACTIVE" &
done

wait

tput cnorm
```

- `seq 1 254`: excluye el network ID (`.0`) y la broadcast (`.255`) (⏱️ 00:07:53).
- `&` al final de la línea lanza cada ping **en un hilo** para no esperar un segundo por cada host apagado (⏱️ 00:08:48).

Resultado: `.1`, `.36`, `.37`, `.40`, `.42`, `.43`, `.49` activos (⏱️ 00:09:44).

### Si el host no acepta ping: puertos comunes (⏱️ 00:10:12)

Algunas máquinas bloquean ICMP. La alternativa es probar **puertos TCP comunes** con `/dev/tcp`. Se usa un **bucle anidado**: por cada IP se prueban todos los puertos de la lista (⏱️ 00:11:03 – 00:11:31).

```bash
#!/bin/bash

function ctrl_c(){
  echo -e "\n\n[!] Saliendo...\n"
  tput cnorm; exit 1
}

trap ctrl_c SIGINT

tput civis

for i in $(seq 1 254); do
  for port in 21 22 23 25 80 139 443 445 8080; do
    timeout 1 bash -c "echo '' > /dev/tcp/192.168.111.$i/$port" 2>/dev/null && echo "[+] Host 192.168.111.$i - Port $port (OPEN)" &
  done
done

wait

tput cnorm
```

> [!warning]
> El instructor se olvidó al principio del `/$port` en la ruta y el script no mostraba nada. El formato correcto es `/dev/tcp/<IP>/<PUERTO>` (⏱️ 00:13:23).

Con este método se pierden algunos hosts: por ejemplo, `.36` responde a ping pero no tiene abierto ninguno de esos puertos comunes. Se trata de tener **varios frentes**: si `netdiscover` y Nmap no encuentran nada, prueba otra técnica (⏱️ 00:13:51 – 00:14:45).

## masscan (⏱️ 00:14:45)

Hace lo mismo que Nmap, pero es **mucho más potente y rápido**:

- Nmap puede escanear unos **1000 hosts por minuto**. masscan, **varios millones**.
- masscan puede descubrir todos los puertos abiertos de un host con un solo paquete. Nmap envía un paquete por puerto, de forma secuencial (⏱️ 00:15:30).

```bash
masscan -p21,22,139,445,8080,80,443 -Pn 192.168.0.0/16 --rate=10000
```

| Parámetro | Función |
|---|---|
| `-p` | Puertos o rangos. |
| `-Pn` | Considera todos los hosts activos. |
| `192.168.0.0/16` | Rango amplio, aunque la máscara sea `/24` (el tip de antes). |
| `--rate` | Paquetes por segundo, como `--min-rate`/`--max-rate` de Nmap. 10 000 es un valor correcto. |

> [!tip] SMB en redes empresariales (⏱️ 00:16:45 – 00:17:19)
> En entornos de Active Directory, **SMB (445)** está casi siempre expuesto. Según el instructor, en el 80% de los equipos o más. Un primer escaneo por el 445 es una buena forma de descubrir equipos.

### Velocidad frente a exhaustividad (⏱️ 00:18:52)

Con `--rate=10000` sobre la `/16`, masscan solo encuentra el router. Al bajar a `5000` y luego a `1000`, o al acotar a `/24`, aparecen más hosts (`.43` con el 445, `.40` con el 22).

> [!important]
> **Cuanto más rápido vas, más información puedes perder.** Pasa con Nmap, con masscan y con cualquier escáner (⏱️ 00:19:21).

## Práctica Guiada (Manos a la Obra)

> [!warning]
> Solo en tu red o con autorización.

1. Descubre hosts con tres herramientas y compara los resultados:
   ```bash
   sudo nmap -sn <RED>/24
   sudo arp-scan -I <interfaz> --localnet --ignoredups
   sudo netdiscover -i <interfaz>
   ```
2. Escribe `hostDiscovery.sh` (versión ICMP) y ejecútalo.
3. Escribe la versión por puertos comunes y compara qué hosts detecta cada una.
4. Prueba masscan con distintas velocidades:
   ```bash
   sudo masscan -p22,80,443,445 -Pn <RED>/24 --rate=10000
   sudo masscan -p22,80,443,445 -Pn <RED>/24 --rate=1000
   ```

- [ ] Tres herramientas de descubrimiento comparadas.
- [ ] Script ICMP funcionando.
- [ ] Script por puertos comunes funcionando.
- [ ] Efecto de `--rate` en masscan comprobado.

## Preguntas de Repaso

> [!question]- ¿Qué diferencia hay entre `nmap -sn` y `arp-scan`?
> `nmap -sn` hace un *ping sweep* (ICMP, entre otros sondeos). `arp-scan` envía solicitudes ARP en la red local, suele ser más rápido y muestra el fabricante por la MAC.

> [!question]- ¿Por qué se usa `timeout 1 bash -c "ping -c1 IP"`?
> Para no esperar varios segundos por cada host apagado. El comando se corta al segundo y devuelve el código 124.

> [!question]- ¿Cómo se descubren hosts que bloquean ICMP?
> Probando puertos TCP comunes (21, 22, 80, 445…) con `/dev/tcp/IP/PUERTO`. Si alguno conecta, el host está activo.

> [!question]- ¿Por qué conviene escanear una `/16` aunque tu máscara sea `/24`?
> Porque el cliente suele confundir subnetting con segmentación, y puede haber equipos accesibles en otros rangos.

> [!question]- ¿Qué ventaja tiene masscan sobre Nmap?
> Es muchísimo más rápido (millones de hosts por minuto frente a unos 1000) y detecta puertos abiertos con muy pocos paquetes. Es ideal para redes grandes.

> [!question]- ¿Qué pasa si subes mucho el `--rate`?
> El escaneo va más rápido, pero puede perder hosts o puertos. Con valores más bajos se descubren más equipos.
