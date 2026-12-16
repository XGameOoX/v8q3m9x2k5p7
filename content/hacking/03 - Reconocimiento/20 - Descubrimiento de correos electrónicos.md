---
title: "Descubrimiento de correos electrónicos"
source_video: "20 - Descubrimiento de correos electrónicos.mp4"
duration: "00:10:12"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - reconocimiento
  - osint
  - hack4u
---

# Descubrimiento de correos electrónicos

Una empresa no solo se compromete atacando sus dominios. Muchos ataques son **dirigidos a las personas**, y el más común es el **phishing**. Por eso, en una auditoría con ese alcance, enumerar los correos de la organización forma parte del reconocimiento. Esta lección presenta herramientas OSINT para recolectar y validar correos de un dominio, usando `tinder.com` como ejemplo.

> [!warning] Ética y alcance
> Recolectar correos y simular phishing solo es legítimo **dentro de una auditoría autorizada** que lo incluya expresamente (por ejemplo, una campaña de concienciación contratada). En estas notas se omiten los nombres y correos de personas reales que aparecen en el vídeo.

## Objetivos de aprendizaje

- Entender por qué los correos son un activo clave en el reconocimiento.
- Usar **hunter.io**, **intelx.io**, **phonebook.cz** y **Clearbit** para recolectar correos.
- Validar si un correo existe con **verify-email-address.org** y **email-checker.net**.
- Entender la importancia de correlacionar datos de las víctimas potenciales.

## Por qué importan los correos (⏱️ 00:00:06)

El phishing consiste en enviar un correo que lleva a la víctima a una web, a descargar algo o a abrir un documento ofimático malicioso, por ejemplo con una macro, para ganar acceso a su equipo (⏱️ 00:00:20).

El instructor describe un escenario típico (⏱️ 00:03:38 – 00:04:03):

1. Registrar un dominio parecido al legítimo (*typosquatting*, como `tlder.com` en lugar de `tinder.com`).
2. Suplantar a un responsable de la empresa con un correo de "restablece tu contraseña".
3. Llevar a la víctima a un panel falso que captura sus credenciales.

> [!important] Escala (⏱️ 00:04:30)
> Cuantos más correos tenga el atacante, más probable es que alguien caiga. De 100 envíos pueden caer 3. De 1000, más de cien. Por eso conocer la superficie de correos expuestos es relevante en una auditoría y en concienciación.

## Herramientas de recolección

| Herramienta | Uso | Notas |
|---|---|---|
| **hunter.io** (⏱️ 00:00:44) | Buscar un dominio y obtener correos con su fuente (por ejemplo, LinkedIn) | Requiere registro. El plan gratuito muestra unos 20 resultados para `tinder.com`. |
| **intelx.io** (⏱️ 00:02:27) | Buscador de inteligencia: correos, filtraciones, credenciales de brechas… | Requiere cuenta. Gran parte de los resultados aparecen censurados (*redacted*) sin plan de pago, que es caro. |
| **phonebook.cz** (⏱️ 00:02:52) | Lista masiva de correos de un dominio | Gratuito. Devuelve muchísimos correos. |
| **Clearbit Connect** (⏱️ 00:04:57) | Extensión de **Chrome** asociada a Gmail | Permite filtrar por rol (CEO, Engineering, Customer Service…) y por cargo (ejecutivo, director, manager). Muestra LinkedIn y Twitter del empleado. |

> [!note]
> Clearbit devolvió correos con el dominio `gotinder.com`, distinto de `tinder.com`. Puede ser el dominio interno de correo de la empresa. Merece la pena investigar esas diferencias (⏱️ 00:07:02).

> [!tip]
> Las redes sociales de los empleados pueden revelar información sensible, como fotos tomadas dentro de la oficina (⏱️ 00:06:40).

## Validar los correos (⏱️ 00:07:32)

Los resultados pueden incluir falsos positivos o cuentas dadas de baja. Para comprobarlos:

- **`verify-email-address.org`** → *Verify email now* → "Seems to be valid".
- **`email-checker.net`** → *Check* → "Result: OK — The email address is valid". La web explica cómo hace la comprobación (⏱️ 00:08:23).

> [!note]
> **theHarvester** es una herramienta de consola para lo mismo. El instructor la omite porque últimamente da muchos problemas (⏱️ 00:08:45).

## Correlacionar datos (⏱️ 00:09:05)

Un atacante investiga a fondo a cada víctima potencial: sus cuentas y los sitios donde aparece. Los **datos cruzados valen oro**, porque nunca se sabe qué punto conecta con otro. El siguiente paso es el reconocimiento de imágenes.

## Práctica Guiada (Manos a la Obra)

> Usa un dominio **propio** o uno de un programa de *bug bounty* cuyo scope lo permita.

1. Crea una cuenta en `hunter.io` y busca el dominio. Anota el **patrón** de los correos (por ejemplo, `nombre@dominio` o `nombre.apellido@dominio`) y sus fuentes.
2. Busca el mismo dominio en `phonebook.cz` y compara cuántos resultados da cada herramienta.
3. Valida dos correos en `verify-email-address.org` y en `email-checker.net`.
4. Escribe una conclusión breve: ¿qué superficie de correos expuestos tiene la organización? ¿Qué medidas de concienciación recomendarías?

- [ ] Patrón de correos identificado.
- [ ] Resultados de dos herramientas comparados.
- [ ] Correos validados.

## Preguntas de Repaso

> [!question]- ¿Por qué la enumeración de correos forma parte del reconocimiento?
> Porque el phishing es uno de los vectores más comunes, y los correos son el punto de entrada para ataques dirigidos a las personas.

> [!question]- ¿Qué diferencia hay entre hunter.io, intelx.io y phonebook.cz?
> hunter.io da pocos correos con su fuente. intelx.io es un buscador de inteligencia muy amplio, pero censura los resultados sin plan de pago. phonebook.cz da listas masivas gratis.

> [!question]- ¿Qué ventaja tiene Clearbit?
> Permite filtrar empleados por rol y cargo, y muestra sus redes sociales, lo que ayuda a priorizar objetivos.

> [!question]- ¿Por qué hay que validar los correos encontrados?
> Porque puede haber falsos positivos o cuentas ya dadas de baja.

> [!question]- ¿Qué es el typosquatting y cómo se usa en phishing?
> Registrar un dominio casi igual al legítimo (por ejemplo, cambiando una letra) para que el enlace o el remitente parezcan auténticos.
