---
title: "Encontrar el Servidor Secreto"
aliases:
  - "Find the Secret Server"
  - "eJPT - Encontrar el Servidor Secreto"
course: eJPT
module: "Laboratorios de Prerrequisitos PTSv1"
type: lab
tags:
  - ine/ejpt/prerequisites
  - ine/ejpt/labs
  - tipo/lab
lang: es
---

# 🔬 Encontrar el Servidor Secreto

> **Navegación:** [Inicio](../../../README.md) › [eJPT](../../README.md) › [Preparación para el Examen - Laboratorios](../README.md) › [Laboratorios de Prerrequisitos PTSv1](README.md) › Encontrar el Servidor Secreto

La instancia con interfaz gráfica de Kali OS está alojada en la web de INE, donde:

* `10.175.34.0/24` - es la red a la que está conectada la instancia de Kali.
* `172.16.88.81` - servidor web de la empresa dentro de la red `172.16.88.0/24`.
* `192.168.222.199` - servidor web secreto dentro de la red `192.168.222.0/24`.
* `192.168.241.12` - servidor web de pruebas dentro de la red `192.168.241.0/24`.

_Objetivo_: Configurar las rutas en la máquina Kali para alcanzar todos los hosts de las redes.

## Solución

* Comprobar las rutas actuales y la dirección IP de la instancia de Kali:

    * **`route`**
    * **`ip -br -c a`**

    ```shell
    └─# route
    Kernel IP routing table
    Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
    default         10.1.0.1        0.0.0.0         UG    0      0        0 adlab0
    10.1.0.0        0.0.0.0         255.255.255.0   U     0      0        0 adlab0
    10.175.34.0     0.0.0.0         255.255.255.0   U     0      0        0 eth1
    172.16.88.0     10.175.34.1     255.255.255.0   UG    0      0        0 eth1
    192.168.241.0   10.175.34.1     255.255.255.0   UG    0      0        0 eth1
    └─# ip -br -c a
    lo               UNKNOWN        127.0.0.1/8 ::1/128 
    adlab0           UP             10.1.0.5/24 fe80::a00:27ff:fef9:76b6/64 
    eth1             UP             10.175.34.140/24 fe80::a00:27ff:fed4:ee5d/64 
    eth2             UP 
    ```

    * `10.175.34.1` es el _default gateway_ (puerta de enlace predeterminada) para alcanzar otras redes fuera de `10.175.34.0/24`.
    * Las últimas 2 rutas se utilizan para las comunicaciones con los servidores web de la empresa y de pruebas, accesibles mediante HTTP.
    * Al intentar hacer **`ping`** y acceder al servidor web secreto en `http://192.168.222.199`, no se obtiene respuesta:

    ```shell
    └─# ping 192.168.222.199
    PING 192.168.222.199 (192.168.222.199) 56(84) bytes of data.
    From 10.1.0.5 icmp_seq=1 Destination Host Unreachable
    From 10.1.0.5 icmp_seq=2 Destination Host Unreachable
    ^C
    --- 192.168.222.199 ping statistics ---
    7 packets transmitted, 0 received, +7 errors, 100% packet loss, time 7151ms
    pipe 4
    ```

![](assets/image-20220224111826243.png)

* El servidor secreto no es accesible en `192.168.222.199`. Añade manualmente una ruta adicional para alcanzar su red `192.168.222.0/24` a través del gateway de Kali `10.175.34.1`.

    * **`ip route help`** - ayuda del comando `ip route`
    * **`ip route add 192.168.222.0/24 via 10.175.34.1 dev eth1`**
    * **`route`** - comprobar las rutas actuales
    * **`ping 192.168.222.199`** - comprobar conectividad con el servidor web (no es estrictamente necesario, usa protocolo ICMP)

    ```shell
    └─# ip route
    default via 10.1.0.1 dev adlab0 onlink 
    10.1.0.0/24 dev adlab0 proto kernel scope link src 10.1.0.5 
    10.175.34.0/24 dev eth1 proto kernel scope link src 10.175.34.140 
    172.16.88.0/24 via 10.175.34.1 dev eth1 
    192.168.241.0/24 via 10.175.34.1 dev eth1 
    
    └─# ip route add 192.168.222.0/24 via 10.175.34.1 dev eth1
    
    └─# route           
    Kernel IP routing table
    Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
    default         10.1.0.1        0.0.0.0         UG    0      0        0 adlab0
    10.1.0.0        0.0.0.0         255.255.255.0   U     0      0        0 adlab0
    10.175.34.0     0.0.0.0         255.255.255.0   U     0      0        0 eth1
    172.16.88.0     10.175.34.1     255.255.255.0   UG    0      0        0 eth1
    192.168.222.0   10.175.34.1     255.255.255.0   UG    0      0        0 eth1
    192.168.241.0   10.175.34.1     255.255.255.0   UG    0      0        0 eth1
    
    └─# ping 192.168.222.199                                  
    PING 192.168.222.199 (192.168.222.199) 56(84) bytes of data.
    64 bytes from 192.168.222.199: icmp_seq=1 ttl=63 time=1.70 ms
    64 bytes from 192.168.222.199: icmp_seq=2 ttl=63 time=0.857 ms
    ```

* Una vez añadida la ruta correctamente, navega a `http://192.168.222.199` en el navegador web:

![](assets/image-20220224113119068.png)

> [!success] ¡Laboratorio resuelto!
