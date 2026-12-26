---
title: "Mercado Laboral de Ingeniería Inversa (2025–2026)"
description: "Investigación profunda del mercado laboral de Ingeniería Inversa (Reverse Engineering) en ciberseguridad en 6 idiomas: ramas, salarios, stack técnico y hoja de ruta."
language: es
type: research
tags:
  - investigacion
  - mercado-laboral
  - ingenieria-inversa
  - reverse-engineering
  - malware-analysis
  - ciberseguridad
  - carrera
---

# Investigación Profunda: Mercado Laboral de Ingeniería Inversa (*Reverse Engineering*) en Ciberseguridad (2025–2026)

[← Mercado Laboral de SysAdmin](investigacion_sysadmin.md) | [Índice de Investigaciones](index.md) | [Biblioteca de Estudio](../index.md)

> **Alcance multilingüe y multiplataforma:** Este informe analiza el nicho de la **Ingeniería Inversa** (análisis de malware, investigación de vulnerabilidades, firmware/automotriz y seguridad móvil/anti-cheat) a partir de ofertas reales, datos salariales y consensos de *hiring managers* en **6 idiomas** (inglés, español, francés, alemán, portugués y japonés) en plataformas como LinkedIn, Indeed, Glassdoor, IT Jobs Watch, Tecnoempleo, InfoJobs, StepStone, Welcome to the Jungle, Levtech y comunidades técnicas (`r/ReverseEngineering`, `r/Malware`).

---

## 1. Resumen Ejecutivo: La Realidad del Nicho

La **Ingeniería Inversa (RE)** es una de las disciplinas con **mayor barrera técnica de entrada**, **menor saturación real de talento cualificado** y **bandas salariales más altas** dentro de la ciberseguridad. Sin embargo, su dinámica laboral difiere mucho del mercado generalista:

* **Mercado sesgado a perfiles Mid/Senior:** Muy pocas empresas publican vacantes con el título literal *"Junior Reverse Engineer"* porque formar desde cero a alguien sin base en sistemas y bajo nivel exige mucha mentoría. La mayoría de las contrataciones se concentran en perfiles *Mid* y *Senior*, o en juniors que demuestran capacidad técnica verificable (blogs, CTFs, GitHub) o vienen de roles adyacentes (DFIR, SOC L2/L3, desarrollo C/C++/embebido).
* **El título universitario y las certificaciones importan menos que el portafolio:** A diferencia de GRC o SOC corporativo, en RE existe un consenso casi unánime entre *hiring managers*: **un blog técnico con 3 a 5 análisis profundos de muestras reales o *crackmes* + reglas YARA/scripts en GitHub pesa más que un CV lleno de certificados teóricos.**
* **Expansión más allá del malware de Windows:** En 2025–2026, el crecimiento más acelerado no está solo en el malware tradicional x86/x64, sino en **firmware/IoT/automotriz (ARM/MIPS/RTOS)**, **binarios en Go y Rust**, **seguridad móvil/anti-cheat (Android/iOS)** e **investigación de vulnerabilidades asistida por IA**.

---

## 2. Las 5 Grandes Ramas Laborales de la Ingeniería Inversa

Antes de preparar tu perfil, conviene elegir una rama principal, ya que el tipo de empleador, el volumen de ofertas y el día a día cambian drásticamente:

| Rama de Especialización | Qué Harás en el Día a Día | Principales Empleadores | Accesibilidad para Primer Empleo |
| :--- | :--- | :--- | :--- |
| **1. Análisis de Malware, DFIR y CTI** | Triaje estático/dinámico, *unpacking*, extracción de configuraciones C2, escritura de reglas YARA/Sigma e informes de amenazas (APT, ransomware, infostealers). | Vendors de seguridad (CrowdStrike, Mandiant/Google, ESET, Kaspersky), MSSPs/MDRs, CERTs nacionales (ANSSI, INCIBE, BSI), bancos y consultoras Big Four. | **Media-Alta** *(La puerta de entrada más viable, sobre todo vía SOC L2/DFIR o Detection Engineering).* |
| **2. Investigación de Vulnerabilidades (VR) y Exploit Dev** | Búsqueda de *0-days*, *fuzzing*, análisis de parches (*patch diffing*), explotación de kernel/navegadores/móvil y *red teaming* avanzado (incl. laboratorios de IA). | Empresas de defensa/inteligencia, boutiques ofensivas (ej. Synacktiv), firmas forenses (Cellebrite, Magnet Forensics), Big Tech y laboratorios de IA. | **Baja** *(Muy bien pagada, pero exige nivel muy alto o historial previo de CVEs / Bug Bounty / Pwn CTFs).* |
| **3. Firmware, IoT, OT y Automotriz** | Extracción de firmware (UART/JTAG/SPI), emulación con QEMU, análisis de RTOS (FreeRTOS, VxWorks), ECUs automotrices (CAN-Bus, TriCore, ARM) y cumplimiento ISO/SAE 21434 / CRA. | Fabricantes automotrices y Tier-1 (Bosch, VW, BMW, Continental), defensa/aeroespacial (Thales, Safran, Indra) y fabricantes de hardware/chips. | **Media** *(Excelente puerta si tienes base en electrónica, sistemas embebidos o C/C++).* |
| **4. Anti-Cheat, Videojuegos y Protección Móvil (RASP/DRM)** | Análisis de *cheats*, *hooking* (Frida), detección de emuladores/root/jailbreak, ofuscación, *packing* y endurecimiento en Android (ART/ARM64) e iOS (Mach-O/XNU). | Estudios de videojuegos y esports (Riot Games, Krafton, Valve, Tencent, Cygames), firmas de protección móvil (Guardsquare) y banca móvil. | **Media** *(Muy receptiva a perfiles apasionados por modding/hacking de juegos con sólido C++ y ARM).* |
| **5. Ingeniería de Detección y Automatización / SecAI** | Construir pipelines automatizados de análisis binario, plugins de IDA/Ghidra/Binary Ninja, descompilación asistida por LLMs y reglas de detección a escala. | Empresas de EDR/XDR, plataformas de *threat intel* y equipos internos de seguridad de Big Tech. | **Media-Alta** *(Ideal si vienes de desarrollo de software / Python y te atrae el análisis binario).* |

---

## 3. Cómo se Mueve el Mercado Global (6 Idiomas y Regiones)

### 3.1 Radiografía por Mercado

* **Estados Unidos y Reino Unido *(Inglés)*:** Mayor volumen y remuneración del mundo. Gran peso de contratistas de defensa/inteligencia (Washington D. C./Maryland, donde una habilitación de seguridad dispara los salarios), proveedores de EDR/DFIR (CrowdStrike, Mandiant, Magnet Forensics) y, como tendencia 2025–2026, laboratorios de IA y equipos de *Product Security* contratando investigadores de vulnerabilidades. En Reino Unido (*IT Jobs Watch*), la mediana de *Vulnerability Researcher* ronda £85,000 con fuerte demanda en banca y defensa.
* **Alemania / DACH *(Alemán)*:** Uno de los mercados europeos más interesantes para RE gracias a dos pilares: el **sector automotriz/industrial** (análisis de firmware de ECUs, ARM/TriCore, norma *ISO/SAE 21434*, *Cyber Resilience Act*) y organismos públicos como el **BSI** junto a consultoras DFIR. Las vacantes suelen publicarse en StepStone o *jobvector* bajo términos como *Malware Analyst*, *Reverse Engineer Firmware* o *Automotive Security Specialist*.
* **Francia *(Francés)*:** Ecosistema técnico de altísimo nivel impulsado por soberanía digital y defensa: **ANSSI / CERT-FR**, ComCyber, defensa (Thales, Safran, Naval Group), telcos (Orange Cyberdefense, Bouygues Telecom) y boutiques de referencia mundial en investigación ofensiva y RE (como *Synacktiv*). Los juniors suelen entrar por prácticas de fin de máster (Bac+5 / titulaciones *SecNumedu*) o desde DFIR/SOC, y se valora muchísimo el desempeño en plataformas como **Root-Me** y CTFs.
* **España *(Español)*:** Mercado más pequeño en volumen de plazas "RE puras", pero muy sólido en consultoras/defensa y MSSPs (Telefónica Tech, Indra/SIA, S21sec, Entelgy Innotec, banca) y creciente contratación remota para multinacionales europeas/estadounidenses. Muchas vacantes de RE están integradas dentro de equipos **DFIR / CERT / CTI**.
* **Latinoamérica Hispana y Brasil *(Español / Portugués)*:** En la región hispana el mercado local de RE puro es reducido (banca, CERTs nacionales, grandes telcos), pero existe fuerte oportunidad trabajando **en remoto para multinacionales globales** (ESET, Kaspersky, CrowdStrike, Mandiant y consultoras internacionales) si dominas el inglés. En **Brasil**, el foco está en grandes bancos/fintechs (Itaú, Bradesco, Nubank), MDRs y consultoras (Tempest, Kryptus, Stefanini, Big Four) en São Paulo, Río y Brasilia, con alta adopción de modalidad remota/híbrida.
* **Japón *(Japonés)*:** Demanda intensa en análisis de malware e *Incident Response* por ataques de ransomware y cadena de suministro. Contratan especialistas dedicados en firmas puras de seguridad (FFRI Security, Cyber Defense Institute, Mitsui Bussan Secure Directions), grandes SIers (NEC, NTT Data, Canon ITS), consultoras (PwC) y estudios de videojuegos (como Cygames). El mercado japonés ofrece **potencial de contratación a perfiles sin experiencia formal previa** si demuestran alto nivel en CTFs, *Bug Bounty* o blogs técnicos de análisis.

### 3.2 Tabla Salarial Comparativa (Ingeniería Inversa / Malware / VR)

| Región | Junior / Entrada (0–2 años) | Mid / Confirmado (2–5 años) | Senior / Principal / VR |
| :--- | :--- | :--- | :--- |
| **Estados Unidos (USD)** | $95,000 – $125,000 | $130,000 – $185,000 | $190,000 – $300,000+ *(TC con equity)* |
| **Reino Unido (GBP)** | £45,000 – £60,000 | £75,000 – £95,000 | £100,000 – £140,000+ |
| **Alemania (EUR)** | €48,000 – €60,000 | €70,000 – €85,000 | €90,000 – €120,000+ |
| **Francia (EUR)** | €45,000 – €55,000 *(IDF)* | €55,000 – €75,000 | €75,000 – €100,000+ |
| **España (EUR)** | €30,000 – €40,000 | €40,000 – €55,000 | €55,000 – €75,000+ |
| **Brasil (BRL / mensual)** | R$ 4.500 – R$ 8.000 / mes | R$ 8.000 – R$ 13.000 / mes | R$ 13.000 – R$ 22.000+ / mes |
| **LATAM Hispana (USD)** | $15,000 – $24,000 *(local)* | $24,000 – $42,000 *(local)* | $36,000 – $72,000+ *(remoto USD)* |
| **Japón (JPY)** | ¥5M – ¥6.5M | ¥6M – ¥9M | ¥9M – ¥15M – ¥18M |

---

## 4. Requisitos Técnicos Reales en Ofertas (2025–2026)

### 4.1 Stack Técnico Imprescindible (Lo que Filtran las Empresas)

1. **Desensambladores, Descompiladores y Automatización (no basta con "abrir el binario"):**
   * **IDA Pro (Hex-Rays):** Estándar corporativo; las ofertas piden cada vez más **IDAPython** para desofuscar cadenas y automatizar tareas repetitivas.
   * **Ghidra:** Estándar *open-source*, defensa y equipos de presupuesto ajustado; se valora scripting *Headless* (Python/Java) y procesadores Sleigh.
   * **Binary Ninja:** Muy popular en investigación de vulnerabilidades por su API limpia y sus representaciones intermedias (LLIL/MLIL/HLIL).
   * **Depuradores e Instrumentación:** `x64dbg` y `WinDbg` (Windows user/kernel), `GDB` / `pwndbg` (Linux), y **Frida** (instrumentación dinámica en móvil y aplicaciones nativas).
2. **Bajo Nivel y Sistemas Operativos:**
   * **Lenguajes:** Lectura fluida de **Assembly** (`x86`, `x64` y cada vez más **`ARM/AArch64`** y **`MIPS`**), dominio de **C/C++** para entender estructuras en memoria y **Python** para escribir extractores de configuración, decodificadores y emulación (`pefile`, `capstone`, `unicorn`).
   * **El giro de 2025–2026 — Go y Rust:** El malware moderno multiplataforma y de nube se escribe masivamente en **Golang** y **Rust**. Los analistas ya deben saber lidiar con convenciones de llamada de Go, recuperación de símbolos y binarios inflados/monomorfizados de Rust.
   * **Formatos e Internals:** Dominio práctico de **PE** (Windows: DOS/NT headers, IAT, secciones, PEB, WinAPIs, *Direct/Indirect Syscalls*, *unhooking*), **ELF** (Linux: GOT/PLT, segmentos) y **Mach-O** (macOS/iOS) o **APK/DEX/ART** (Android).
3. **Ecosistema Específico por Rama:**
   * *Malware/DFIR:* **FLARE VM**, **REMnux**, sandboxes (**CAPEv2**, Any.Run), **Procmon / Process Hacker**, Wireshark, desempacado manual (*unpacking*), scripts ofuscados (PowerShell/VBA/JS) y reglas **YARA / Sigma**.
   * *Firmware/IoT:* **Binwalk**, **unblob**, **QEMU** (rehosting/emulación), UART/JTAG/SPI, RTOS.
4. **El Papel de la IA en Ingeniería Inversa (2025–2026):**
   * Las empresas esperan que sepas usar LLMs y plugins de descompilación asistida para acelerar el renombrado de funciones, resúmenes iniciales y generación de scripts.
   * **Pero cuidado:** la IA alucina con frecuencia ante código muy optimizado, ofuscado o con *packers* propios. Por eso, las entrevistas siguen evaluando tu lectura cruda de ensamblador y tu capacidad de verificar y corregir lo que sugiere el modelo.

### 4.2 Certificaciones Específicas de Ingeniería Inversa (ROI Real)

| Certificación / Formación                                           | Nivel                     | Coste Relativo     | Valor en el Mercado (Visión de *Hiring Managers*)                                                                                           |
| :------------------------------------------------------------------ | :------------------------ | :----------------- | :------------------------------------------------------------------------------------------------------------------------------------------ |
| **PMAT (curso) + PMRP** *(antes PJMR — TCM / HuskyHacks)*           | Principiante → Intermedio | Bajo–Medio         | **Mejor punto de partida calidad/precio.** Curso 100 % práctico (FLARE VM, triaje, Ghidra) + examen práctico **PMRP** (5 días de análisis + 2 días de informe y reglas YARA). |
| **Zero2Automated** *(0ffset Training)*                              | Intermedio → Avanzado     | Bajo–Medio *(desde £149.99, pago único)* | **Altísimo respeto técnico.** Trata malware real moderno, *custom packers*, inyección en memoria y automatización; incluye acceso de por vida y examen teórico-práctico. |
| **GREM** *(GIAC Reverse Engineering Malware / SANS FOR610)*         | Intermedio → Senior       | Muy Alto (>$8,000) | **Estándar de oro en filtros corporativos y gobierno.** No la pagues de tu bolsillo si empiezas; deja que te la financie tu futura empresa. |
| **OSED** *(OffSec Exploit Developer)*                               | Avanzado                  | Alto (~$1,650+)    | Orientada a desarrollo de exploits en Windows; señal indiscutible de dominio de ensamblador y depuración.                                   |
| **CREST (CRT/CMA) / OSCP / IPA RISS** *(Japón)*                     | Variado                   | Medio–Alto         | Complementarias según región (CREST en UK/Brasil, OSCP en Europa/LATAM, IPA en Japón).                                                      |

---

## 5. Cómo Son las Entrevistas Técnicas y Pruebas Prácticas Reales

Casi todos los procesos de selección de RE incluyen una **entrevista técnica profunda** y una **prueba práctica de 1 a 3 horas** (o un reto *take-home*) en una máquina virtual aislada.

### 5.1 Preguntas Clásicas de Entrevista
* **Formatos binarios:** Estructura de un archivo PE (`MZ`, `e_lfanew`, `Optional Header`, `Data Directories`, IAT, entropía y discrepancia entre *Virtual Size* y *Raw Size* como señal de *packing*) vs. ELF (`GOT`/`PLT`, `PT_LOAD`).
* **Windows Internals y Ensamblador:** Qué es el **PEB** y cómo lo usa el malware para resolver APIs dinámicamente (*API hashing*) sin tocar la IAT; convenciones de llamada (`cdecl`, `stdcall`, `fastcall`, x64 Microsoft con `RCX, RDX, R8, R9` + *shadow space*).
* **Evasión y Defensa:** Cómo funcionan los *inline hooks* en modo usuario de los EDRs y cómo los evade el malware (*Direct/Indirect Syscalls*, *DLL unhooking*).
* **Metodología de Unpacking:** Cómo hallar el **OEP** (*Original Entry Point*) en `x64dbg`, volcar el binario de memoria y reconstruir la IAT (ej. con *Scylla*).

### 5.2 Estructura Típica de la Prueba Práctica
1. **Fase 1 — Triaje estático (15–20 min):** Calcular hashes, revisar encabezados PE/ELF, entropía, cadenas y detectar empaquetadores (*Detect It Easy*, `pestudio`, `floss`).
2. **Fase 2 — Desempacado / Desofuscación (30–45 min):** Trazar dinámicamente un cargador o *packer*, localizar el OEP y extraer la carga útil limpia.
3. **Fase 3 — Análisis en Ghidra/IDA + Python (45–60 min):** Analizar una rutina concreta (p. ej., descifrado XOR/RC4 de configuración) y **escribir un pequeño script en Python** que extraiga el C2 o descifre las cadenas de forma estática.
4. **Fase 4 — Comportamiento e Indicadores (20 min):** Identificar persistencia (registro/tareas programadas), tráfico C2 y redactar una **regla YARA** limpia que detecte la familia sin falsos positivos.

---

## 6. Guía Sin Humo: Cómo Conseguir tu Primer Empleo en Ingeniería Inversa

### 6.1 Rutas de Entrada Reales (No Solo "Aplicar a Reverse Engineer")

```mermaid
flowchart TD
    Start["Aspirante a Ingeniería Inversa\n(Sin experiencia formal previa)"] --> P1["Ruta 1: Roles Puente Defensivos\n(SOC Tier 2, DFIR Junior,\nDetection Engineer, CTI)"]
    Start --> P2["Ruta 2: Roles Puente de Ingeniería\n(Dev C/C++, Sistemas Embebidos,\nLinux/Windows Internals)"]
    Start --> P3["Ruta 3: Entrada Directa por Portafolio\n(Blog técnico + GitHub + CTFs /\nPrácticas R&D / CERT)"]
    P1 --> M["Asumes el triaje de binarios,\nreglas YARA y análisis de incidentes"]
    P2 --> M2["Aportas dominio real de código\ncompilado, memoria y arquitectura"]
    P3 --> Target["Primer Empleo Especializado\n(Malware Analyst / Junior Reverse\nEngineer / Firmware / Anti-Cheat)"]
    M --> Target
    M2 --> Target
```

> [!TIP]
> **Palabras clave para encontrar vacantes "ocultas":** Muchas empresas no llaman al puesto *"Reverse Engineer"*. Busca también por:
> * **EN:** *Malware Analyst, Threat Researcher, Detection Engineer, DFIR Analyst, Vulnerability Researcher, Firmware Security Engineer, Anti-Cheat Engineer, Threat Intelligence Analyst*.
> * **ES:** *Analista de Malware, Análisis Forense / DFIR, Inteligencia de Amenazas (CTI), Especialista CERT, Seguridad Embebida*.
> * **FR / DE / PT:** *Analyste Malware / Rétro-ingénierie*, *IT-Forensiker Schadsoftware / Automotive Security*, *Analista de Resposta a Incidentes / Threat Hunter*.

### 6.2 El Arma Definitiva: Cómo Construir tu Portafolio y Blog Técnico

Cuando no tienes experiencia laboral previa, tu portafolio **es tu experiencia**. Sigue estas reglas que repiten los *hiring managers* de equipos de malware y VR:

1. **Evita analizar solo muestras quemadas:** No hagas otro análisis básico de *WannaCry* o *Emotet* repetido mil veces. Descarga muestras recientes y poco documentadas de **MalwareBazaar** (abuse.ch), resuelve retos de **Crackmes.one**, o publica *write-ups* de desafíos de **Flare-On**, **Root-Me** o **HTB (categoría Reverse/Pwn)**.
2. **Publica de 3 a 5 informes con estructura profesional de industria:**
   * *Resumen ejecutivo* (3–5 líneas comprensibles para un manager o cliente).
   * *Triaje inicial* (SHA-256, tipo de archivo, arquitectura, señales de ofuscación/packing).
   * *Análisis técnico paso a paso* (capturas limpias de Ghidra/IDA/x64dbg, llamadas a API clave, flujo de control).
   * *Comportamiento de red y persistencia* (IOCs neutralizados / *defanged*).
   * *Artefactos accionables* (**reglas YARA** propias + **script en Python** para extraer la configuración o descifrar strings).
3. **Sube herramientas útiles a GitHub:** Incluso un pequeño plugin de Ghidra/IDAPython que descifre strings de un *infostealer* real o un extractor de configuraciones en Python te separa instantáneamente del 95 % de los candidatos junior.

### 6.3 Hoja de Ruta Recomendada (12 a 18 Meses)

| Fase | Objetivo | Recursos Gratuitos / Alto ROI | Entregable de Portafolio |
| :--- | :--- | :--- | :--- |
| **Fase 1 (Meses 1–3): Cimiento de Bajo Nivel** | Dominar arquitectura de computadores, C, memoria y Assembly x86-64 (o ARM si vas a firmware/móvil). | **OpenSecurityTraining2 (OST2)** *(gratis, nivel universitario)* + **pwn.college** *(gratis)* + practicar leyendo tu propio código C compilado en Ghidra. | 5 *crackmes* de `crackmes.one` resueltos y explicados en GitHub. |
| **Fase 2 (Meses 4–6): Laboratorio y Triaje de Malware** | Montar laboratorio aislado seguro (**FLARE VM** + **REMnux**) y dominar análisis estático/dinámico básico. | **PMAT (Practical Malware Analysis & Triage)** + libro *Practical Malware Analysis* (clásico) + *Windows Internals* (conceptos clave). | Primeros 2 artículos técnicos en blog (GitHub Pages/Medium) analizando muestras reales de MalwareBazaar + reglas YARA. |
| **Fase 3 (Meses 7–12): Profundización Real** | Superar *packers*, anti-debugging, inyección de procesos, binarios Go/Rust o firmware/Frida según tu rama. | **Zero2Automated** *(malware)* o retos pasados de **Flare-On** *(gratis)* / **Root-Me** / laboratorios de **Frida** o **QEMU/Binwalk**. | 2 análisis profundos con **script Python extractor de configuración** o plugin de Ghidra/IDA publicado en GitHub. |
| **Fase 4 (Meses 9–18): Estrategia de Entrada al Mercado** | Conseguir entrevistas técnicas y tu primera oferta formal. | Optimizar LinkedIn con palabras clave exactas + enlace visible al blog/GitHub. Aplicar a **Malware Analyst Jr**, **DFIR/CERT**, **Detection Engineer**, **SOC L2** o **prácticas R&D** (y empresas de *embedded*/juegos si es tu rama). | Preparación de pruebas prácticas cronometradas (triaje → unpack → script Python → YARA). |

### 6.4 Errores Críticos a Evitar al Empezar en Ingeniería Inversa
* **Saltar directo a IDA/Ghidra sin saber C ni arquitectura:** Si no entiendes punteros, *stack frames*, estructuras y cómo un compilador traduce un `for` o `switch`, el código desensamblado te parecerá ruido incomprensible.
* **Depender ciegamente del descompilador (F5) o de la IA:** El descompilador falla ante ofuscación, llamadas indirectas y *shellcode*. Acostúmbrate desde el principio a contrastar siempre con la vista de ensamblador.
* **No cuidar la seguridad de tu laboratorio:** Analizar muestras reales sin instantáneas (*snapshots*), red aislada (*host-only* / INetSim en REMnux) y carpetas compartidas desactivadas es un riesgo real.
* **Esperar a sentirte "experto" para postular o publicar:** Nadie domina todas las arquitecturas ni todos los sistemas operativos. Publica tus análisis con rigor y honestidad técnica; demostrar metodología, persistencia y capacidad de aprendizaje es exactamente lo que buscan los equipos de RE.

---

## 7. Fuentes y Referencias Consultadas

* **Inglés (Global / EE. UU. / UK):** LinkedIn, Indeed, Glassdoor, IT Jobs Watch (UK), Hex-Rays / Binary Ninja job trends, GIAC/SANS (GREM), OffSec (OSED), TCM Security (PMAT), 0ffset (Zero2Automated), OpenSecurityTraining2, pwn.college, Flare-On, ZipRecruiter/Greenhouse (Anti-Cheat/Mobile RE) y discusiones técnicas de *hiring managers* en Reddit (`r/ReverseEngineering`, `r/Malware`, `r/SecurityCareerAdvice`).
* **Español (España y LATAM):** Tecnoempleo, InfoJobs, LinkedIn España/LATAM y análisis de perfiles DFIR/Malware en consultoras y CERTs hispanos.
* **Francés (Francia):** ANSSI / CERT-FR, BlueCoders (grillas salariales RE/Malware Francia), Indeed France, Root-Me y ecosistema *SecNumedu*.
* **Alemán (Alemania / DACH):** StepStone, jobvector, gehalt.de, BSI, normativa NIS2 / ISO/SAE 21434 y mercado automotriz/firmware.
* **Portugués (Brasil):** LinkedIn Brasil, Indeed Brasil, Levels.fyi (referencia salarial) y ecosistema de bancos/MDRs brasileños (Tempest, Bradesco, Minsait).
* **Japonés (Japón):** Indeed Japan, Mynavi, JAC Recruitment, BizReach, Recruit Agent y ofertas de firmas especializadas (FFRI Security, Cyber Defense Institute, NEC, NTT Data, Cygames).

---

[← Mercado Laboral de SysAdmin](investigacion_sysadmin.md) | [Índice de Investigaciones](index.md) | [Biblioteca de Estudio](../index.md)
