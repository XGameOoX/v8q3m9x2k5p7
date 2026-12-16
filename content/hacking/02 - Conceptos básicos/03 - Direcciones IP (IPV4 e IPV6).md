---
title: "Direcciones IP (IPv4 e IPv6)"
source_video: "03 - Direcciones IP (IPV4 e IPV6).mp4"
duration: "00:06:42"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - redes
  - hack4u
---

# Direcciones IP (IPv4 e IPv6)

## Consultar tu dirección IP (⏱️ 00:00:06)

El instructor trabaja en su máquina virtual Linux, personalizada en el curso *Personalización de Linux* de la academia. La **Polybar** de arriba a la izquierda muestra su IP: `192.168.111.42`.

### Con `ifconfig` (⏱️ 00:00:27)

```bash
ifconfig
```

```text
ens33: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.111.42  netmask 255.255.255.0  broadcast 192.168.111.255
        inet6 fe80::6662:9a7c:3f04:86b5  prefixlen 64  scopeid 0x20<link>
        ether 00:0c:29:e1:6d:92  txqueuelen 1000  (Ethernet)
        RX packets 1095784  bytes 1191357201 (1.1 GiB)
        RX errors 0  dropped 170  overruns 0  frame 0
        TX packets 465584  bytes 53608566 (51.1 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        ...
```

- `lo` es la interfaz **loopback**. Aquí se ignora.
- `ens33` es la interfaz de red real. El campo `inet` muestra la IP privada de la red local (`192.168.111.42`). Es la misma IP que aparece en la Polybar y la que identifica al equipo en la red.

### Con `hostname -I` (⏱️ 00:00:49)

Para ver solo la IP, sin el detalle de las interfaces:

```bash
hostname -I
```

## ¿Qué es una dirección IP? (⏱️ 00:00:49)

> [!important] Definición
> Una dirección IP es una **etiqueta numérica** que identifica de forma **lógica y jerárquica** a una interfaz de red de un dispositivo que usa el protocolo de Internet (IP).

## Estructura de una IPv4: octetos y bits (⏱️ 00:01:13)

Al final, una IP son **bits** (ceros y unos):

- Una IPv4 tiene **4 octetos**. Se llaman así porque cada uno tiene **8 bits** (1 byte).
- 4 octetos × 8 bits = **32 bits** en total.

### Convertir cada octeto a binario con `bc` (⏱️ 00:01:43 – 00:03:33)

`bc` es la calculadora de consola. La variable `obase=2` indica que el resultado se muestre en **base 2** (binario).

```bash
echo "obase=2; 192" | bc
# 11000000

echo "obase=2; 168" | bc
# 10101000

echo "obase=2; 111" | bc
# 1101111

echo "obase=2; 42" | bc
# 101010
```

El instructor junta las cuatro conversiones en una sola línea con sustitución de comandos `$(...)` para ver la IP completa en binario:

```bash
echo "$(echo "obase=2; 192" | bc).$(echo "obase=2; 168" | bc).$(echo "obase=2; 111" | bc).$(echo "obase=2; 42" | bc)"
# 11000000.10101000.1101111.101010
```

> [!note]
> `bc` no añade ceros a la izquierda. Con 8 bits completos, `111` es `01101111` y `42` es `00101010`. La IP completa es:
> `11000000.10101000.01101111.00101010`

## ¿Cuántas IPv4 existen? (⏱️ 00:03:33)

Con 32 bits, el número de combinaciones es 2³²:

```bash
echo "2^32" | bc
# 4294967296
```

Son unos **4.294 millones** de direcciones IPv4.

### IPv4 frente a la población mundial (⏱️ 00:03:59)

Según `countrymeters.info`, la población mundial supera los **8.000 millones** de personas. Hay **más habitantes que direcciones IPv4 posibles**. Por eso las direcciones IPv4 se están agotando.

## IPv6 (⏱️ 00:04:21)

**IPv6** resuelve el agotamiento de IPv4. Usa **128 bits**, así que ofrece 2¹²⁸ direcciones (≈ 3,4 × 10³⁸). Según el instructor, es una cantidad que la humanidad nunca llegará a agotar. Por ahora no se profundiza en IPv6.

```bash
echo "2^128" | bc
# 340282366920938463463374607431768211456
```

En la salida de `ifconfig`, la línea `inet6` muestra la dirección IPv6 de la interfaz (`fe80::6662:9a7c:3f04:86b5`) (⏱️ 00:05:53).

## Por qué importa en pentesting (⏱️ 00:05:07)

En una auditoría, un pentest o al atacar una máquina, el proceso empieza así:

1. Averiguar la **dirección IP** del objetivo.
2. Ver qué **puertos** están abiertos.
3. **Enumerar los servicios** que corren en ellos.

Más adelante el curso enseña a hacer reconocimiento de red para descubrir equipos conectados a una red local.

> [!tip] Anticipo: netmask y broadcast (⏱️ 00:05:53)
> `ifconfig` también muestra `netmask 255.255.255.0` y `broadcast 192.168.111.255`. Se explican a fondo en el bloque de **subnetting**. Sirven al atacante para saber **cuántas IP puede haber** en la red local a la que está conectado.

## Práctica Guiada (Manos a la Obra)

1. Consulta tu IP y tus interfaces:
   ```bash
   ifconfig
   hostname -I
   ```
2. Pasa a binario cada octeto de tu IP:
   ```bash
   for o in $(hostname -I | awk '{print $1}' | tr '.' ' '); do echo "obase=2; $o" | bc; done
   ```
3. Rellena con ceros a la izquierda hasta 8 bits:
   ```bash
   for o in $(hostname -I | awk '{print $1}' | tr '.' ' '); do printf "%08d." "$(echo "obase=2; $o" | bc)"; done; echo
   ```
4. Calcula el total de direcciones IPv4 e IPv6:
   ```bash
   echo "2^32" | bc
   echo "2^128" | bc
   ```

- [ ] IP propia identificada en `ifconfig`.
- [ ] IP convertida a binario de 32 bits.
- [ ] Total de direcciones IPv4 e IPv6 calculado.

## Preguntas de Repaso

> [!question]- ¿Qué es una dirección IP?
> Una etiqueta numérica que identifica de forma lógica y jerárquica a una interfaz de red de un dispositivo que usa el protocolo IP.

> [!question]- ¿Por qué cada bloque de una IPv4 se llama "octeto"?
> Porque tiene 8 bits (1 byte). Cuatro octetos suman 32 bits.

> [!question]- ¿Qué hace `echo "obase=2; 192" | bc`?
> Envía la expresión a `bc` con la base de salida en 2. El resultado es 192 en binario: `11000000`.

> [!question]- ¿Cuántas direcciones IPv4 existen y por qué es un problema?
> 2³² ≈ 4.294 millones. Hay más de 8.000 millones de personas, así que las IPv4 se agotan. IPv6 (128 bits) lo resuelve.

> [!question]- ¿Qué diferencia hay entre `ifconfig` y `hostname -I`?
> `ifconfig` muestra todas las interfaces con detalle (IP, máscara, broadcast, IPv6, MAC y estadísticas). `hostname -I` muestra solo las direcciones IP del equipo.

> [!question]- ¿Por qué la IP es el primer dato que busca un pentester?
> Porque sin la IP no se pueden buscar puertos abiertos ni enumerar servicios, que son los pasos siguientes de la auditoría.
