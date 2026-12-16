---
title: "Ingeniería Social (Social Engineering)"
aliases:
  - "Social Engineering"
  - "Phishing y Gophish"
course: eJPT
module: "Host & Network Penetration Testing"
type: note
tags:
  - ine/ejpt/social-engineering
  - tipo/note
lang: es
---

# Ingeniería Social (Social Engineering)

← [Inicio](../../README.md) / [eJPT](../README.md) / **Ingeniería Social**

> [!info] ⚡ Prerrequisitos
> - Conceptos básicos de redes y ciberseguridad

> [!abstract] 📕 Objetivos de aprendizaje
> - Realizar ataques de **phishing** y **watering hole**
> - Describir los fundamentos de la **Ingeniería Social** (*Social Engineering*)
> - Identificar técnicas y escenarios reales

🗒️ La **ingeniería social** (*social engineering*) es un tipo de ciberataque que explota la psicología humana para obtener acceso a información o sistemas sensibles. En lugar de utilizar *exploits* técnicos para vulnerar un sistema, los atacantes manipulan a las personas para que entreguen información confidencial (*recopilación de información*) o ejecuten acciones que comprometen la seguridad (*obtención de acceso*).

El éxito de los ataques de ingeniería social depende de la capacidad del atacante para **crear un escenario convincente** que provoque una *respuesta emocional —como curiosidad, miedo o urgencia— en la víctima*.

La ingeniería social aplicada a la seguridad física es una táctica eficaz para obtener **acceso físico** a un edificio o a un área de oficinas restringida.

Ejemplos de ataques de manipulación:

- Phishing, Vishing, Smishing
- Suplantación de identidad (*Impersonation*)
- *Pretexting* (creación de un pretexto creíble)
- Manipulación emocional y urgencia (*Emotional pull, Urgency*)
- *Quid pro quo* y chantaje (*Blackmail*)
- *Watering hole*

> [!warning] Precaución
> **Es fundamental mantenerse alerta frente a ataques de phishing y desconfiar de cualquier mensaje no solicitado que pida información personal o sensible.**

## Phishing

🗒️ El **phishing** es la forma más común de ataque de ingeniería social. Los atacantes envían correos electrónicos fraudulentos que simulan provenir de una fuente legítima —como un banco o una red social— para engañar a la víctima y lograr que revele sus credenciales de acceso, números de tarjetas de crédito u otra información sensible.

- **Por ejemplo:** correos con enlaces maliciosos y/o archivos adjuntos.

Tipos comunes de ataques de *phishing*:

- `Spear Phishing` — *ataque dirigido en el que el atacante investiga y personaliza el mensaje para aumentar la probabilidad de éxito*.
- `Whaling` — *dirigido a objetivos de alto perfil*, como ejecutivos o celebridades, que tienen acceso a información confidencial o recursos financieros.
- `Smishing` — ataque de *phishing* que *utiliza mensajes de texto SMS para engañar a la víctima y hacer que revele información sensible o descargue malware*.
- `Vishing` — ataque de *phishing* que utiliza *comunicación por voz, como una llamada telefónica, para engañar a la víctima y obtener información sensible*.
- `Baiting` — *dejar un dispositivo físico, como una memoria USB, en un lugar público para que la víctima lo recoja y lo conecte a su equipo, instalando involuntariamente malware, un keylogger o una backdoor*.

Ganarse la confianza de las personas es una parte central del *phishing* y puede lograrse mediante distintos enfoques, como redirigir tráfico web de forma maliciosa, comprometer un sitio confiable para usarlo contra la víctima (**watering hole**), comprometer el correo corporativo (**BEC**, *Business Email Compromise*), *spoofing* y suplantación de identidad.

> [!info] Referencias e informes
> - 📌 [FBI IC3 - 2022 Internet Crime Report](https://www.ic3.gov/Media/PDF/AnnualReport/2022_IC3Report.pdf)
>
> ![Informe IC3 - 2022 (parte 1)](assets/image-20230430173841740.png)
>
> ![Informe IC3 - 2022 (parte 2)](assets/image-20230430173938810.png)
>
> ![Informe IC3 - 2022 (parte 3)](assets/image-20230430174159761.png)
>
> - 📌 [Trendmicro Security 101: Business Email Compromise (BEC) Schemes](https://www.trendmicro.com/vinfo/fr/security/news/cybercrime-and-digital-threats/business-email-compromise-bec-schemes)
> - 📌 [CEO Fraud Attacks - KnowBe4](https://www.knowbe4.com/ceo-fraud)

Es esencial que las organizaciones se tomen en serio los ataques de ingeniería social e implementen medidas integrales de ciberseguridad que incluyan **formación para empleados**, **programas de concienciación en seguridad** y **auditorías y controles periódicos** para identificar y corregir vulnerabilidades en sus sistemas y procesos. *Al mantenerse alerta y capacitar al personal para identificar y responder ante ataques de ingeniería social, las organizaciones pueden **reducir significativamente el riesgo** de sufrir un ciberataque exitoso.*

## Casos de estudio

- [Google and Facebook fake invoicing](https://www.trendmicro.com/vinfo/fr/security/news/cybercrime-and-digital-threats/google-and-facebook-fraudster-pleads-guilty-to-100-million-scam)
- [FACC CEO fraud](https://www.trendmicro.com/vinfo/pl/security/news/cybercrime-and-digital-threats/austrian-aeronautics-company-loses-42m-to-bec-scam)
- [Robinhood Vishing](https://www.bleepingcomputer.com/news/security/robinhood-discloses-data-breach-impacting-7-million-customers/)
- [Fake Excel file - Emotet](https://unit42.paloaltonetworks.com/new-emotet-infection-method/)
- [HTML Table Windows Logo](https://www.microsoft.com/en-us/security/blog/2021/08/18/trend-spotting-email-techniques-how-modern-phishing-emails-hide-in-plain-sight/)
- [FIN7 USB in Mail](https://www.bleepingcomputer.com/news/security/fbi-hackers-use-badusb-to-target-defense-firms-with-ransomware/)

## Penetration Testing

El propósito de la **ingeniería social en un test de intrusión** (*penetration test*) es *identificar debilidades en los sistemas y procesos de seguridad de una organización, y concienciar a los empleados sobre los riesgos de los ataques de ingeniería social.*

> [!info] Recursos adicionales
> - 📌 [Social Engineering Penetration Testing: Attacks, Methods, & Steps - Purplesec.us](https://purplesec.us/social-engineering-penetration-testing/)
> - 📌 [Social Engineering Community at DEFCON](https://www.se.community/)

- **Information Gathering** — *OSINT, dumpster diving (búsqueda en basura), shoulder surfing (observación sobre el hombro), pretexting*.
- **Acceso externo** a la infraestructura de TI interna — *malware, ataques de credenciales, reverse shells*.
- **Acceso físico** — *intento de obtener acceso físico a las instalaciones de la organización suplantando empleados o contratistas, escaneo de tarjetas de acceso (badges), USBs maliciosos, suplantación de personal técnico*.

## 🔬 [Gophish](https://getgophish.com/)

[**`Gophish`**](https://github.com/gophish/gophish) — *un framework de phishing open-source, potente y fácil de usar, diseñado para ayudar a pentesters y empresas a ejecutar **simulaciones de phishing realistas**.*

> [!warning] Aviso legal y ético
> **Las campañas de phishing solo deben llevarse a cabo con fines legítimos de evaluación de seguridad**, y nunca con intención maliciosa. Además, es imprescindible contar con **autorización** y **consentimiento informado** del cliente involucrado en la campaña.

```bash
# Linux Install
cd /opt/

# Get the latest version link from https://github.com/gophish/gophish/releases/
sudo wget https://github.com/gophish/gophish/releases/download/v0.12.1/gophish-v0.12.1-linux-64bit.zip

sudo unzip -d gophish gophish-v0.12.1-linux-64bit.zip

sudo chmod +x gophish/gophish

cd /opt/gophish && sudo ./gophish
```

- Para crear una instancia de demostración con una campaña simulada, puedes usar `docker` con este comando, publicado por el mantenedor de Gophish [Jordan Wright](https://github.com/jordan-wright):
  - [Creating the Gophish Demo: Part One](https://getgophish.com/blog/post/2019-01-04-creating-the-gophish-demo-part-one/)
  - [Creating the Gophish Demo: Part Two](https://getgophish.com/blog/post/2019-01-11-creating-the-gophish-demo-part-two/)

```bash
docker run -ti -p 3333:3333 --rm gophish/demo
```

Los pasos básicos para crear una campaña de *phishing* con Gophish son:

- Crear un `Sending Profile` (perfil de envío):

![Configuración de Sending Profile en Gophish](assets/image-20230430215816312.png)

- Configurar una nueva `Landing Page` — la página web o formulario al que será redirigida la víctima tras hacer clic en el enlace de *phishing*:

![Configuración de Landing Page en Gophish](assets/image-20230430220314084.png)

- Personalizar la `Email Template` — Gophish ofrece plantillas preconstruidas, aunque también pueden crearse usando el editor HTML o importando una plantilla existente. Personaliza el correo para que resulte convincente y relevante para el público objetivo:

![Configuración de Email Template en Gophish](assets/image-20230430220437682.png)

- Crear `Users & Groups` — especifica los correos de los usuarios objetivo o importa usuarios de forma masiva:

![Configuración de Users & Groups en Gophish](assets/image-20230430220810824.png)

- Crear una `Campaign` — asigna un nombre a la campaña, selecciona el tipo de campaña de *phishing* (por ejemplo, captura de credenciales o adjunto malicioso) y define los objetivos y la plantilla de correo:

![Configuración de Campaign en Gophish](assets/image-20230430220159433.png)

- `Launch the campaign` (lanzar la campaña) — Gophish enviará automáticamente los correos de *phishing* a la lista de objetivos y registrará quién hizo clic en el enlace y envió datos.
- Analiza los resultados proporcionados por Gophish, que incluyen métricas detalladas sobre aperturas de correos, clics en enlaces y envíos de credenciales exitosos.

------
