---
title: "Validación del objetivo (fijando un target en HackerOne)"
source_video: "19 - Validación del objetivo (Fijando un target en HackerOne).mp4"
duration: "00:12:56"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - reconocimiento
  - bug-bounty
  - hack4u
---

# Validación del objetivo (fijando un target en HackerOne)

Buscar vulnerabilidades en una empresa **sin autorización es ilegal**. Las plataformas de *bug bounty* como **HackerOne** (o Bugcrowd) hacen de intermediarias: firman los contratos con las empresas y definen un **alcance (scope)** dentro del cual puedes auditar y reportar a cambio de recompensas. Para dar un enfoque realista a la fase de reconocimiento, en esta lección se elige un objetivo autorizado: **Tinder** (`*.tinder.com`).

## Objetivos de aprendizaje

- Entender qué es una plataforma de *bug bounty* y por qué da autorización legal.
- Usar **Hacktivity** para aprender de vulnerabilidades reales reportadas.
- Leer la política de un programa: recompensas, elementos fuera de scope y scope.
- Distinguir los programas que pagan de los que no (insignia *Good Samaritan*).

## ¿Qué es HackerOne? (⏱️ 00:00:06)

- Plataforma (como Bugcrowd) donde los analistas de seguridad encuentran y reportan vulnerabilidades a empresas.
- **Hace de intermediaria**: firma los contratos con las empresas y te autoriza a auditar **dentro de un alcance** (⏱️ 00:00:32).
- **Te pagan** por las vulnerabilidades válidas. No todas las empresas pagan, pero sí la mayoría (⏱️ 00:00:58).

> [!warning]
> Auditar una empresa sin contrato ni autorización es ilegal. Trabaja siempre dentro del scope de un programa.

## Hacktivity: aprender de reportes reales (⏱️ 00:01:18)

En la pestaña **Hacktivity** aparecen las vulnerabilidades reportadas por los usuarios. Muchas veces se ve dónde, cómo se descubrió y cómo se explotó. Ejemplos que comenta el instructor:

| Empresa | Vulnerabilidad | Criticidad | Recompensa |
|---|---|---|---|
| Nextcloud | *Unencrypted communications* | Baja | — |
| Sony | **LFI** (*Local File Inclusion*) mediante un parámetro de la URL. Permitió leer `/etc/passwd` y `/proc/version`. Clasificada como *command injection*, porque un LFI puede derivar en ejecución remota de comandos | Alta | *SWAG* (botín), sin cifra pública |
| GitHub | **DoS** abusando de la API como usuario autenticado | Media | 4000 $ |
| GitLab | **RCE** (ejecución remota de comandos) | Crítica | 33 000 $ y 32 000 $ |

- El reporte de Sony se envió hace dos años y se cerró hace dos días, una vez parcheado (⏱️ 00:03:34 – 00:04:27).
- En el perfil de cada usuario se ve lo que gana: uno sumó casi 14 000 $ en un mes con DoS en GitHub y GitLab, y otro más de 40 000 $ en un mes (⏱️ 00:05:23 – 00:07:35).
- Un mismo hallazgo puede servir para encontrar fallos similares en otros activos (⏱️ 00:06:15).

> [!tip]
> Hacktivity sirve para entrenar con casos reales, no solo con CTF, y para entender el enfoque del día a día (⏱️ 00:06:35).

> [!note]
> LFI y RFI (*Remote File Inclusion*) se ven más adelante, en la parte de hacking web del curso.

## Programas que no pagan (⏱️ 00:08:05)

El instructor encontró en **Worklytics** una vulnerabilidad que permitía volcar toda la base de datos. No le pagaron: solo recibió la insignia **Good Samaritan**, porque la empresa **no tenía programa de recompensas**.

> [!important]
> Lee siempre la política antes de invertir horas. En **Directory** puedes activar el filtro **Offers bounties** para ver solo los programas que pagan, con sus importes mínimo y máximo (⏱️ 00:08:52 – 00:09:21).

## Leer un programa (⏱️ 00:09:45)

En cada programa (por ejemplo, **MoonPay**) revisa:

1. **Política y reglas** del programa de *bug bounty*.
2. **Out of scope**: vulnerabilidades que no aceptan. En MoonPay, por ejemplo, *clickjacking* o la enumeración de usuarios (⏱️ 00:10:08 – 00:10:31).
3. **Rewards**, **Program eligibility** y la parte legal.
4. **Scope**: los activos que sí se pueden auditar, como el dominio principal o `*.moonpaycloud.com` con sus subdominios (⏱️ 00:10:54).

## El objetivo del curso: Tinder (⏱️ 00:11:23)

| Criticidad | Recompensa máxima |
|---|---|
| Crítica | 20 000 $ |
| Alta | 10 000 $ |
| Media | 2000 $ |
| Baja | 500 $ |

Scope: **`*.tinder.com`**. Interesan el dominio principal y **cualquier subdominio** (⏱️ 00:11:51 – 00:12:21).

> [!note] Siguiente paso (⏱️ 00:12:21)
> La mayoría de los ataques reales empiezan con **phishing**, así que enumerar los **correos electrónicos** de una empresa forma parte del reconocimiento. Se ve en la clase siguiente, aunque no aplica directamente a este programa.

## Práctica Guiada (Manos a la Obra)

1. Regístrate en `https://hackerone.com` e inicia sesión.
2. En **Hacktivity**, abre tres reportes públicos con detalle. Anota el tipo de vulnerabilidad, la criticidad, la recompensa y cómo se explotó.
3. En **Directory**, activa **Offers bounties** y elige un programa.
4. Lee su política. Anota:
   - Los activos **in scope**.
   - Las vulnerabilidades **out of scope**.
   - La tabla de recompensas.
5. Localiza el programa de **Tinder** y comprueba su scope (`*.tinder.com`).

- [ ] Cuenta creada en HackerOne.
- [ ] Tres reportes de Hacktivity analizados.
- [ ] Scope y out of scope de un programa anotados.

## Preguntas de Repaso

> [!question]- ¿Por qué HackerOne permite auditar legalmente a una empresa?
> Porque firma los contratos con la empresa y define un alcance (scope) autorizado. Fuera de él, auditar sería ilegal.

> [!question]- ¿Qué es Hacktivity y para qué sirve?
> Es el panel de vulnerabilidades reportadas en la plataforma. Sirve para aprender de casos reales: qué se encontró, cómo y cuánto se pagó.

> [!question]- ¿Qué significa que una vulnerabilidad esté "out of scope"?
> Que el programa no la acepta como válida. Aunque la encuentres, no cuenta ni se paga.

> [!question]- ¿Qué indica la insignia "Good Samaritan"?
> Que reportaste una vulnerabilidad a una empresa sin programa de recompensas: te lo reconocen, pero no te pagan.

> [!question]- ¿Qué scope tiene el objetivo elegido en el curso?
> `*.tinder.com`: el dominio de Tinder y todos sus subdominios.
