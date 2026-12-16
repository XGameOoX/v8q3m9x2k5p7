---
title: "Fundamentos de Auditoría"
aliases:
  - "Auditing Fundamentals"
  - "eJPT - Fundamentos de Auditoría"
course: eJPT
module: "1. Assessment Methodologies & Auditing"
type: note
tags:
  - ine/ejpt/assessment-methodologies
  - tipo/note
lang: es
---

# Fundamentos de Auditoría

> **Navegación:** [Inicio](../../README.md) › [eJPT](../README.md) › [1. Metodologías de Evaluación y Auditoría](README.md)

> [!info] Prerrequisitos
> * Conceptos básicos de redes

> [!abstract] Objetivos de aprendizaje
> * Describir la ciberseguridad y explicar la madurez en ciberseguridad
> * Identificar frameworks comunes y normativas aplicables
> * Realizar auditorías de red

> [!warning] Advertencia
> _**Se requiere autorización previa para realizar auditorías de sistemas.**_

## Conceptos Básicos de Ciberseguridad

🗒️ La **ciberseguridad**, o seguridad de las tecnologías de la información (TI), *es el proceso de proteger sistemas, redes, programas, dispositivos y datos mediante la prevención, detección y respuesta frente a ataques digitales*. Su objetivo es reducir el riesgo de ciberataques y proteger contra el uso no autorizado o indebido de la tecnología involucrada.

La información protegida puede incluir:

* **PII** (**P**ersonally **I**dentifiable **I**nformation - información de identificación personal)
* Información de salud
* Datos financieros
* Propiedad intelectual
* Secretos comerciales
* Operaciones del negocio

Los datos deben protegerse frente a:

* Delincuentes informáticos
* Competidores
* Amenazas internas (_Insider Threats_)
* Actores maliciosos

### Tríada CIA

🗒️ La **Tríada CIA** (**C**onfidentiality, **I**ntegrity y **A**vailability — Confidencialidad, Integridad y Disponibilidad) *es un modelo de referencia utilizado para describir la seguridad de la información*, útil también para gestionar productos y datos de investigación.

Las políticas y controles de seguridad que reducen las amenazas sobre estos tres pilares esenciales forman parte de un *plan integral de seguridad de la información* y se equilibran según las necesidades del negocio.

![Tríada CIA de Seguridad de la Información](assets/CIA-TRIAD.png)

|        Tríada CIA         | Descripción                                                                                                                                                                     |
| :-----------------------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Confidencialidad**      | *Proteger la información frente al acceso no autorizado*, permitiendo únicamente a usuarios autorizados acceder a determinados datos                                           |
| **Integridad**            | *Garantizar que los datos sean confiables, completos, precisos y que no hayan sido alterados o modificados accidentalmente ni por usuarios no autorizados*. Deben poder recuperarse intactos en el futuro |
| **Disponibilidad**        | *Garantizar que los datos sean accesibles cuando se necesiten*                                                                                                                  |

### Defensa en Profundidad

🗒️ La **Defensa en Profundidad** (_Defense-in-Depth_) es *una estrategia que emplea múltiples capas de protección de seguridad* y ayuda a reducir vulnerabilidades, contener amenazas y mitigar riesgos.

Dependiendo de *qué* y *cómo* necesite protegerse una organización, la estrategia debe diseñarse considerando un plan de gestión de riesgos.

🗒️ La **gestión de riesgos** (_Risk Management_) es *el proceso de identificar, evaluar y controlar los riesgos financieros, legales, estratégicos y de seguridad sobre el **capital** y los ingresos de una organización*. Constituye un factor determinante en cualquier organización.

## Cumplimiento Normativo (Compliance)

🗒️ El **cumplimiento en ciberseguridad** (_Cybersecurity Compliance_) *consiste en satisfacer diversos controles para proteger la confidencialidad, integridad y disponibilidad de los datos*.

Los requisitos de cumplimiento (generalmente establecidos por una autoridad reguladora, una ley o un organismo sectorial) suelen implicar la aplicación de un conjunto específico de procesos organizativos y tecnologías para salvaguardar los datos. Los controles provienen de diversos frameworks y normativas de ciberseguridad, tales como:

* [PCI DSS](https://www.pcisecuritystandards.org/) (Payment Card Industry Data Security Standard)
  * Exigido por las marcas de tarjetas de pago, creado para reforzar los controles sobre los datos de titulares de tarjetas
  * Reduce el fraude con tarjetas
* [GDPR](https://gdpr.eu/) (General Data Protection Regulation)
  * Ley de protección de datos y privacidad en la UE (Unión Europea) y el EEE (Espacio Económico Europeo)
* [HIPAA](https://www.hhs.gov/hipaa/index.html) (Health Insurance Portability and Accountability Act)
  * Normativa de Estados Unidos para el uso y divulgación de **PHI** (**P**rotected **H**ealth **I**nformation)
  * Salvaguardas administrativas, físicas y técnicas
* [CCPA](https://leginfo.legislature.ca.gov/faces/codes_displayText.xhtml?lawCode=CIV&division=3.&title=1.81.5.&part=4.&chapter=&article=) (California Consumer Privacy Act)
  * Refuerza los derechos de privacidad y la protección al consumidor para residentes de California (EE. UU.)

> [!quote] Recursos relacionados
> 📖 [Cybersecurity Compliance: A Comprehensive Guide - Celerium](https://www.celerium.com/cyber-security-compliance-a-comprehensive-guide)

## Frameworks y Madurez

🗒️ Los [**frameworks** de ciberseguridad](https://www.celerium.com/cybersecurity-frameworks-a-comprehensive-guide) son *conjuntos de controles que, al cumplirse, representan un programa de ciberseguridad plenamente funcional*.

* [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) (National Institute of Standards and Technology)
  * Identify, Protect, Detect, Respond, Recover (mejores prácticas)
  * Aplicable a cualquier organización
  * [NIST 800-53](https://csrc.nist.gov/Projects/risk-management/sp800-53-controls/release-search) diseñado para su aplicación en agencias del Gobierno Federal de EE. UU.
* [ISO/IEC 27001](https://www.iso.org/isoiec-27001-information-security.html) (International Organization for Standardization e International Electrotechnical Commission)
  * Sistemas de gestión de seguridad de la información: requisitos
  * [ISO/IEC 27002](https://www.iso.org/standard/75652.html): código de buenas prácticas para controles de seguridad de la información
* [COBIT por ISACA](https://www.isaca.org/resources/cobit)
  * Orientado a la gestión de negocio y gobierno general de TI
* [CIS](https://www.cisecurity.org/) (Center for Internet Security)
  * 18 Controles CIS para mitigar los ciberataques más conocidos
* [CMMC](https://dodcio.defense.gov/CMMC/) (Cybersecurity Maturity Model Certification)
  * Simplifica el cumplimiento permitiendo la autoevaluación para ciertos requisitos
  * Establece prioridades para proteger la información del Departamento de Defensa (DoD)
  * Refuerza la cooperación entre el DoD y la industria frente a amenazas cibernéticas en evolución
* [ASD Essential 8](https://www.upguard.com/blog/essential-eight) (Australian Signals Directorate)

## Auditoría

🗒️ Una **auditoría de seguridad** (_Security Audit_) es *una evaluación exhaustiva del sistema de información de una organización* que mide su postura de seguridad frente a una lista de verificación basada en mejores prácticas de la industria, legislación gubernamental o estándares definidos externamente.

La auditoría es un componente necesario dentro de un plan de cumplimiento.

* *Entrevistas* sobre concienciación, formación y prácticas de seguridad: CISO, administradores de sistemas, empleados
* *Revisión documental*: cómo se conservan los registros y logs
* *Evaluaciones técnicas*: uso de herramientas automatizadas para detectar software y dispositivos conformes, así como evaluaciones de vulnerabilidades
* Como auditor o pentester, tomar *buenas notas* resulta clave durante la recopilación de información y para redactar el reporte final
* *Mapas mentales* (_Mind maps_): útiles y fáciles de comprender para el cliente
* *Reportes*: entregable fundamental que aporta valor real a la empresa como resultado de un pentest

## SCAP

🗒️ [**SCAP**](https://public.cyber.mil/stigs/scap/) (**S**ecurity **C**ontent **A**utomation **P**rotocol) es *una especificación para expresar y manipular datos de seguridad de forma estandarizada. Utiliza estándares específicos para ayudar a las organizaciones a automatizar la monitorización continua, la gestión de vulnerabilidades y los reportes de evaluación de cumplimiento de políticas de seguridad.*

DISA **[STIG Viewer](https://public.cyber.mil/stigs/srg-stig-tools/)** es una aplicación gráfica basada en Java que permite abrir contenido y generar listas de verificación (_checklists_) para gestionar las configuraciones de seguridad de un sistema o una red.

![STIG Viewer](assets/image-20230227114909530.png)

## Gestión de Activos (Asset Management)

### [nmap](https://nmap.org/)

* Auditoría general de dispositivos internos mediante un escaneo de red interna con la herramienta **`nmap`** para detectar servicios activos y puertos abiertos:

```bash
nmap 192.168.50.0/24

nmap -A 192.168.50.1,5,10
# Escaneo agresivo (SYN, servicios, S.O. y scripts por defecto) sobre IPs específicas
```

### [Nessus](https://www.tenable.com/products/nessus/nessus-essentials)

**`nessus`** es una herramienta de escaneo de vulnerabilidades de red, alojada localmente y utilizada para realizar evaluaciones de vulnerabilidades (Vulnerability Assessment).

* `Nessus Essentials` es la versión gratuita de la herramienta de VA desarrollada por [Tenable](https://www.tenable.com/blog/nessus-home-is-now-nessus-essentials):
  * Limitada a 16 direcciones IP para VA
  * Incluye información integrada sobre las vulnerabilidades más recientes
  * Sin límite de tiempo de uso
  * Exportación de reportes en formatos PDF, HTML y CSV
* [Documentación de Nessus](https://docs.tenable.com/nessus/Content/GettingStarted.htm)

![Nessus](assets/image-20230227120920771.png)

***
