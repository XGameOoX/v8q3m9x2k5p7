---
title: "El modelo OSI: en qué consiste y cómo estructura la actividad de red en capas"
source_video: "06 - El modelo OSI – ¿En qué consiste y cómo se estructura la actividad de red en capas.mp4"
duration: "00:05:48"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - redes
  - hack4u
---

# El modelo OSI: en qué consiste y cómo estructura la actividad de red en capas

Enviar una petición a un servidor se parece a enviar un paquete por correo: pasa por varios pasos hasta llegar a su destino. El **modelo OSI** describe esos pasos como siete capas. Esta lección explica cada capa con la analogía del servicio de correos.

## Objetivos de aprendizaje

- Definir qué es el modelo OSI y para qué sirve.
- Enumerar las 7 capas en orden.
- Describir la función de cada capa y sus protocolos o dispositivos típicos.
- Usar el modelo OSI para diagnosticar problemas de red.

## ¿Qué es el modelo OSI? (⏱️ 00:00:06)

> [!important] Definición
> El modelo **OSI** es un **estándar para los protocolos de red**. Agrupa los protocolos (las reglas de comunicación entre dos o más ordenadores) en **capas** específicas.

Una petición a un servidor web sale de tu equipo por cable o por Wi-Fi. Después pasa por tu proveedor de Internet y por varios servidores hasta llegar al destino. La respuesta hace el camino inverso (⏱️ 00:00:32 – 00:00:55). El modelo OSI explica cómo sabe la petición qué camino tomar.

## Las 7 capas (⏱️ 00:00:55)

El modelo se enumera de la capa superior (7) a la inferior (1):

| Capa | Nombre | Analogía de correos | Función | Ejemplos |
|---|---|---|---|---|
| 7 | **Aplicación** | El destinatario usa el contenido | Capa donde se **consumen los datos** | HTTP, FTP, correo, acceso remoto |
| 6 | **Presentación** | Traductor | **Traduce** los datos para la capa de aplicación: conversión de códigos a caracteres, compresión y **cifrado** | Codificación, TLS/cifrado |
| 5 | **Sesión** | Abrir y cerrar el trato | **Establece y termina** la conexión entre hosts. Da soporte de logs y tareas de seguridad | Gestión de sesiones |
| 4 | **Transporte** | Camiones y carteros | **Garantiza el envío y la recepción** de los paquetes de la capa 3 | **TCP**, **UDP** |
| 3 | **Red** | Oficina de correos | **Direccionamiento IP** de origen y destino, prioridad de paquetes y elección de **ruta** | IP |
| 2 | **Enlace de datos** | Inspector | **Detecta y corrige errores** del medio físico y **controla el flujo** | Direcciones MAC |
| 1 | **Física** | Carreteras | **Medios de transmisión** y dispositivos | Cables de red, hubs |

## Las capas una a una, de abajo arriba

### Capa 1: Física (⏱️ 00:01:15)

Son las **carreteras**: el camino que siguen los paquetes. Incluye dispositivos como los **hubs** y medios de transmisión como los **cables de red**. Los datos viajan por estos medios y se procesan en la capa siguiente.

### Capa 2: Enlace de datos (⏱️ 00:01:42)

Es el **inspector**. Revisa si el paquete tiene algún defecto de formato y **controla el flujo** de envío. Verifica los datos recibidos del medio físico y, si hay errores, intenta corregirlos. Gracias a ella, las capas superiores pueden asumir una transmisión prácticamente sin errores (⏱️ 00:02:05).

### Capa 3: Red (⏱️ 00:02:05)

Es la **oficina de correos**. Al enviar una carta, la oficina comprueba el destinatario y el remitente. Si hay demasiados envíos, decide cuáles van primero y por qué ruta. Es quizá la capa **más activa**, sobre todo en Internet. En ella está el **direccionamiento IP de origen y destino** (⏱️ 00:02:33).

### Capa 4: Transporte (⏱️ 00:03:03)

Son los **camiones y los carteros**. Garantiza el envío y la recepción de los paquetes que llegan de la capa 3. Sus protocolos típicos son **TCP** y **UDP**, vistos en la clase anterior.

### Capa 5: Sesión (⏱️ 00:03:03)

**Establece y termina** la conexión entre hosts. También da soporte de **registros (logs)** y de **tareas de seguridad** (⏱️ 00:03:29).

### Capa 6: Presentación (⏱️ 00:03:29)

**Traduce** los datos para la capa de aplicación: convierte códigos a caracteres, comprime los datos y, si hace falta, los **cifra**.

### Capa 7: Aplicación (⏱️ 00:03:56)

Es la última capa, donde **se consumen los datos**: enviar correos, transferir archivos, acceder a webs o conectarse a máquinas remotas. Aquí están los protocolos más conocidos, como **HTTP** y **FTP**.

## Para qué sirve en la práctica (⏱️ 00:04:23)

Lo esencial es saber que hay siete capas y qué hace cada una.

> [!tip] Diagnóstico por capas
> En soporte técnico, el modelo OSI ayuda a resolver incidencias **de abajo arriba**: primero la capa física (cables, Ethernet, conexiones) y después las capas superiores una a una. No es su único uso, pero es un buen ejemplo.

> [!note] Próximas clases (⏱️ 00:05:16)
> El siguiente bloque es **subnetting**: la máscara `255.255.255.0`, la dirección de broadcast, etc. El instructor avisa de que "se vienen curvas" y pide atención, porque es un tema muy importante.

## Práctica Guiada (Manos a la Obra)

1. Escribe de memoria las 7 capas de abajo arriba. Una regla mnemotécnica en inglés: *"Please Do Not Throw Sausage Pizza Away"* (Physical, Data link, Network, Transport, Session, Presentation, Application).
2. Relaciona cada comando con la capa que más se acerca:
   ```bash
   ip link show        # Capas 1-2: estado del enlace y MAC
   ip addr show        # Capa 3: direcciones IP
   ss -tuln            # Capa 4: puertos TCP/UDP en escucha
   curl -I http://example.com   # Capa 7: petición HTTP
   ```
3. Abre una captura de Wireshark de una petición HTTP. En el panel de detalle, localiza Ethernet II (capa 2), Internet Protocol (capa 3), Transmission Control Protocol (capa 4) e Hypertext Transfer Protocol (capa 7).

- [ ] Las 7 capas memorizadas en orden.
- [ ] Cada comando asociado a su capa.
- [ ] Capas identificadas en un paquete de Wireshark.

## Preguntas de Repaso

> [!question]- ¿Qué es el modelo OSI?
> Un estándar que agrupa los protocolos de red en siete capas, desde el medio físico hasta la aplicación que consume los datos.

> [!question]- Enumera las 7 capas del modelo OSI de la 7 a la 1.
> 7 Aplicación, 6 Presentación, 5 Sesión, 4 Transporte, 3 Red, 2 Enlace de datos, 1 Física.

> [!question]- ¿En qué capa está el direccionamiento IP y en cuál operan TCP y UDP?
> El direccionamiento IP está en la capa 3 (Red). TCP y UDP están en la capa 4 (Transporte).

> [!question]- ¿Qué capa se encarga del cifrado y de la conversión de datos?
> La capa 6 (Presentación).

> [!question]- ¿Qué hace la capa de enlace de datos?
> Verifica los datos del medio físico, detecta y corrige errores, y controla el flujo de transmisión.

> [!question]- ¿Cómo ayuda el modelo OSI a resolver una incidencia de red?
> Permite revisar el problema por capas, empezando por la física (cables, Ethernet) y subiendo hasta la aplicación.
