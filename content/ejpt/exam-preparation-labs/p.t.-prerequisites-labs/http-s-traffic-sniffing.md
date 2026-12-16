---
title: "Sniffing de Tráfico HTTP(S)"
aliases:
  - "HTTP(S) Traffic Sniffing"
  - "eJPT - Sniffing de Tráfico HTTP(S)"
course: eJPT
module: "Laboratorios de Prerrequisitos PTSv1"
type: lab
tags:
  - ine/ejpt/prerequisites
  - ine/ejpt/labs
  - tipo/lab
lang: es
---

# 🔬 Sniffing de Tráfico HTTP(S)

> **Navegación:** [Inicio](../../../README.md) › [eJPT](../../README.md) › [Preparación para el Examen - Laboratorios](../README.md) › [Laboratorios de Prerrequisitos PTSv1](README.md) › Sniffing de Tráfico HTTP(S)

1. Conéctate a la VPN del laboratorio (INE en este caso) utilizando OpenVPN y el archivo **.ovpn** proporcionado (en este caso, INE proporcionó un enlace directo al laboratorio con una instancia GUI de Kali abierta en otra pestaña).
   * Desde la terminal, comprueba si las máquinas son alcanzables:

       `ping demo.ine.local`

       `ping demossl.ine.local`
   * Comprueba los puertos abiertos con `nmap`:

       `nmap demo.ine.local`

       `nmap demossl.ine.local`
   * Comprueba el nombre de la interfaz de red en la máquina Kali:

       `ifconfig`

![](assets/image-20220126224915778.png)

2. Abre Wireshark e inicia la captura en la interfaz de red de la VPN.
   * O bien, utiliza la terminal:

```bash
wireshark -i eth1
```

3. Genera tráfico desde el navegador accediendo a la página web **HTTP** (`http://demo.ine.local`) e intenta iniciar sesión.

4. El *sniffer* registra el tráfico entre el navegador y el servidor. Haz clic derecho sobre un paquete y selecciona `Follow TCP Stream` para inspeccionar el intercambio de tráfico.
   * En el caso del protocolo HTTP, el tráfico en texto plano (*clear-text*) puede capturarse fácilmente. El contenido de los paquetes es legible para cualquier persona.

![](assets/image-20220126221608902.png)

5. Reinicia la captura para limpiar los resultados. Intenta el mismo inicio de sesión en la página web **HTTPS** (`https://demossl.ine.local`) y revisa el flujo TCP (*TCP Stream*) en el tráfico capturado.
   * Revisa el certificado haciendo clic en el icono del candado.
   * En el caso del protocolo HTTPS, el tráfico está cifrado, es ilegible y queda protegido.
   * HTTPS (HTTP sobre TLS) protege el contenido de la comunicación.

![](assets/image-20220126222042593.png)

6. El tráfico capturado puede filtrarse en Wireshark mediante *display filters* (filtros de visualización).

> [!success] ¡Laboratorio resuelto!
