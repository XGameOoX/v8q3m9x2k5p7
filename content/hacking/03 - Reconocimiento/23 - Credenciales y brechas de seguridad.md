---
title: "Credenciales y brechas de seguridad"
source_video: "23 - Credenciales y brechas de seguridad.mp4"
duration: "00:08:50"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - reconocimiento
  - osint
  - brechas
  - hack4u
---

# Credenciales y brechas de seguridad

Muchos accesos no autorizados se producen **sin explotar ninguna vulnerabilidad**. Los empleados usan el correo corporativo para registrarse en servicios de terceros. Si uno de esos servicios sufre una brecha, su base de datos acaba vendida o publicada, y hay plataformas que agregan esas filtraciones. En esta lección se usa **DeHashed** para comprobar qué credenciales de un dominio aparecen en brechas conocidas, y se ve cómo cruzar esos datos con otras fuentes OSINT.

> [!warning] Ética y legalidad
> Consultar y, sobre todo, **usar** credenciales filtradas de terceros solo es aceptable dentro de una auditoría con autorización expresa. Probarlas en sistemas reales fuera de ese marco es acceso no autorizado. En estas notas se omiten los usuarios, correos y contraseñas que aparecen en el vídeo.

## Objetivos de aprendizaje

- Entender cómo llegan las credenciales corporativas a bases de datos filtradas.
- Usar DeHashed para buscar filtraciones de un dominio o un correo.
- Distinguir credenciales en texto claro de credenciales *hasheadas*, y estimar el tipo de hash por su longitud.
- Cruzar datos (LinkedIn, patrones de correo, reconocimiento facial) para identificar perfiles de interés.

## Cómo se filtran las credenciales (⏱️ 00:00:31)

1. Un empleado se registra en un servicio externo con su correo de empresa.
2. Ese servicio sufre una brecha y los atacantes obtienen su base de datos.
3. La base de datos se vende en la *dark web* y la recopilan servicios de agregación.
4. Cualquiera que pague puede consultarla por dominio o correo (⏱️ 00:00:58).

## DeHashed (⏱️ 00:01:30)

Al buscar `tinder.com` aparecen resultados de varias brechas (por ejemplo, Dubsmash, una app de vídeo-mensajes, y recopilaciones como *AntiPublic*), pero **ocultos** sin suscripción. El instructor contrata el plan semanal de unos **5,49 $** para mostrarlo (⏱️ 00:02:15 – 00:02:46).

Con suscripción se ven, según la brecha:

- **Usuario y correo**.
- **Contraseña en texto claro**, en las bases de datos que no las cifraban (mala práctica).
- **Hash de la contraseña**, en la mayoría.
- Otros datos personales, como direcciones (⏱️ 00:04:02).

### Identificar el tipo de hash por su longitud (⏱️ 00:03:39)

```bash
echo -n "<hash>" | wc -c
# 32 caracteres -> posible MD5
# 40 caracteres -> posible SHA-1
```

En el vídeo el hash tenía 40 caracteres, así que no era MD5.

> [!tip]
> Las contraseñas en claro revelan **patrones** (nombre + números, año, etc.). Con ellos se pueden generar diccionarios personalizados para una auditoría de contraseñas autorizada (⏱️ 00:04:30).

## Cruzar datos: perfiles de interés (⏱️ 00:04:30)

El atacante busca perfiles con **privilegios** (directivos, administradores, equipos de seguridad) y cruza fuentes:

1. **LinkedIn**: página de la empresa → lista de empleados y cargos (⏱️ 00:05:21).
2. **Patrón de correo**: a partir de los correos conocidos (`nombre@`, `nombre.apellido@`, `inicial.apellido@`…), deducir el correo de un empleado y **validarlo** con las herramientas de la lección de correos (⏱️ 00:06:15).
3. **Reconocimiento facial** (PimEyes) para encontrar otras webs, por ejemplo una web personal con datos de contacto. Los resultados pueden ser ambiguos: rasgos parecidos dan falsos positivos (⏱️ 00:06:40 – 00:08:06).
4. Buscar el correo en DeHashed y probar la credencial en los **portales de autenticación** del dominio que estén dentro del scope (⏱️ 00:04:55).

> [!important]
> Los datos cruzados valen oro: un nombre de usuario repetido en varios servicios o un patrón de contraseña pueden abrir la puerta sin explotar nada.

## Práctica Guiada (Manos a la Obra)

1. Comprueba si **tu propio correo** aparece en brechas conocidas en `haveibeenpwned.com` (gratis).
2. En DeHashed, busca tu propio dominio o correo y observa qué tipos de datos muestra cada brecha, aunque estén ocultos.
3. Calcula la longitud de un hash de ejemplo para estimar su tipo:
   ```bash
   echo -n "hola" | md5sum
   echo -n "5d41402abc4b2a76b9719d911017c592" | wc -c
   ```
4. Si has aparecido en alguna brecha, cambia esa contraseña y activa el 2FA.

- [ ] Exposición del correo propio comprobada.
- [ ] Tipo de hash estimado por longitud.
- [ ] Medidas aplicadas si procede.

## Preguntas de Repaso

> [!question]- ¿Cómo acaban las credenciales corporativas en bases de datos filtradas?
> Los empleados usan su correo de empresa en servicios de terceros. Si esos servicios sufren una brecha, sus datos se venden y luego se agregan en plataformas consultables.

> [!question]- ¿Qué aporta DeHashed en un reconocimiento?
> Permite buscar por dominio o correo y ver usuarios, contraseñas (en claro o hasheadas) y otros datos de brechas conocidas.

> [!question]- ¿Cómo puedes estimar si un hash es MD5?
> Por su longitud: un MD5 tiene 32 caracteres hexadecimales. Un SHA-1 tiene 40.

> [!question]- ¿Por qué interesan los patrones de contraseña?
> Porque la gente reutiliza esquemas parecidos. Conocerlos permite crear diccionarios dirigidos con muchas más probabilidades de acierto.

> [!question]- ¿Cómo se deduce el correo de un empleado encontrado en LinkedIn?
> Aplicando el patrón de correo de la empresa a su nombre y validando el resultado con un verificador de correos.
