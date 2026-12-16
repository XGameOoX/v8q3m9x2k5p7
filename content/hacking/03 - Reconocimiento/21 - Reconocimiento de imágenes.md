---
title: "Reconocimiento de imágenes"
source_video: "21 - Reconocimiento de imágenes.mp4"
duration: "00:04:54"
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

# Reconocimiento de imágenes

Después de recolectar correos, un atacante intenta **correlacionar datos** de cada víctima potencial. Una técnica es el **reconocimiento facial inverso**: subir la foto de una persona y encontrar en qué webs aparece su rostro. En esta lección se usa **PimEyes** con la foto de un exempleado de la empresa objetivo.

> [!warning] Ética y legalidad
> El reconocimiento facial de personas afecta a su **privacidad** y a sus datos biométricos, protegidos por normas como el RGPD. En el vídeo, el instructor cuenta que fotografiaba a desconocidos en cafeterías para identificarlos. **No lo hagas**: puede ser ilegal y vulnera derechos de terceros. Usa esta técnica solo en auditorías con un alcance que la autorice expresamente, o con tu propia imagen para conocer tu exposición. En estas notas se omiten los datos de la persona del ejemplo.

## Objetivos de aprendizaje

- Entender qué aporta el reconocimiento facial inverso al OSINT.
- Conocer el funcionamiento y las limitaciones de PimEyes.
- Valorar los riesgos legales y éticos de esta técnica.

## PimEyes (⏱️ 00:00:33)

1. Guarda la imagen (*Open image in new tab* → guardar).
2. En `pimeyes.com`, pulsa **Upload a photo** y sube la imagen.
3. Elige **Safe Search** o **Deep Search**. Cuantas más fotos de la persona subas, mejor resultado.
4. Pulsa **Start Search** (⏱️ 00:01:02 – 00:01:27).

### Límites del plan gratuito

- **3 búsquedas al día** sin pagar. Con plan de pago, unas 25 al día (⏱️ 00:00:33).
- Muestra miniaturas y dominios (por ejemplo, CDN o proxies de imágenes), pero **para ver la URL completa hay que pagar**. El plan mensual cuesta unos 35,99 € (⏱️ 00:02:06).

### Resultados (⏱️ 00:01:27)

Aparecen varias fotos de la misma persona en distintas webs, una de ellas con el logotipo de Tinder de fondo, lo que la relaciona con el objetivo. Los dominios encontrados, aunque no se vea la ruta exacta, se pueden abrir aparte para investigarlos (⏱️ 00:03:04).

> [!note]
> El instructor menciona que también usa scripts propios en Python que combinan varias fuentes con análisis facial (⏱️ 00:00:06).

## Qué aporta al reconocimiento

- Relaciona a una persona con perfiles en redes sociales y otras webs.
- Permite **cruzar datos** (nombre, empresa, intereses) que pueden servir para ingeniería social.
- En una auditoría ayuda a medir la **exposición digital** de los empleados y a recomendar medidas.

## Siguiente paso (⏱️ 00:04:09)

El programa de Tinder permite auditar **cualquier subdominio de `tinder.com`**. Aparece también `gotinder.com`, el dominio de los correos encontrados con Clearbit. La siguiente clase trata la **enumeración de subdominios**.

## Práctica Guiada (Manos a la Obra)

1. Sube a PimEyes **una foto tuya**, de la que tengas derechos, y revisa en qué sitios aparece tu rostro.
2. Anota los dominios donde aparece y valora si esa exposición es deseable.
3. Revisa las opciones de exclusión (*opt-out*) que ofrece la plataforma.
4. Escribe dos recomendaciones de concienciación para empleados sobre la exposición de fotos en redes.

- [ ] Búsqueda hecha solo con imagen propia.
- [ ] Exposición personal valorada.
- [ ] Recomendaciones redactadas.

## Preguntas de Repaso

> [!question]- ¿Qué es el reconocimiento facial inverso?
> Buscar en Internet otras imágenes con el mismo rostro a partir de una foto, para encontrar perfiles y webs donde aparece la persona.

> [!question]- ¿Qué limitaciones tiene PimEyes en su versión gratuita?
> Unas 3 búsquedas al día y sin acceso a la URL completa de los resultados, que requiere plan de pago.

> [!question]- ¿Para qué sirve esta técnica en una auditoría autorizada?
> Para correlacionar datos de los empleados y medir su exposición digital frente a la ingeniería social.

> [!question]- ¿Por qué hay que limitar su uso?
> Porque trata datos biométricos y afecta a la privacidad. Usarla sobre desconocidos sin base legal puede ser ilegal.
