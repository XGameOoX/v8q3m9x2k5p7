---
title: "InfoSec — Reverse Engineering"
course: "InfoSec — Reverse Engineering"
instructor: "Carolyn Ahlers"
type: moc
lessons: 37
language: es
tags:
  - curso
  - ciberseguridad
  - ingenieria-inversa
  - malware-analysis
  - reverse-engineering
  - indice
  - moc
---

# InfoSec — Reverse Engineering

Ruta de formación **Reverse Engineering Skills Path** de *InfoSec Skills* (instructora: **Carolyn Ahlers**), organizada en **7 módulos** y **37 lecciones** desde los fundamentos del análisis de malware hasta el desempaquetado manual, la depuración avanzada en IDA Pro y la mitigación operativa.

> [!warning] Seguridad operativa en laboratorio
> Las técnicas y demostraciones de este curso emplean muestras reales de malware. Cualquier ejecución dinámica o depuración debe realizarse exclusivamente en máquinas virtuales aisladas (Windows + REMnux/INetSim) con *snapshots* limpios y sin acceso a Internet.

## [Módulo 01 — Introducción al Análisis de Malware](01%20-%20Introducci%C3%B3n%20al%20An%C3%A1lisis%20de%20Malware/index.md)

Marco conceptual de la ingeniería inversa, taxonomía de malware, los cinco ejes de comportamiento malicioso, el flujo de trabajo de análisis y las técnicas anti-análisis más frecuentes.

- [1.1 Introducción al Análisis de Malware](01%20-%20Introducci%C3%B3n%20al%20An%C3%A1lisis%20de%20Malware/01.01%20-%20Introducci%C3%B3n%20al%20An%C3%A1lisis%20de%20Malware.md)
- [1.2 Tipos de Malware](01%20-%20Introducci%C3%B3n%20al%20An%C3%A1lisis%20de%20Malware/01.02%20-%20Tipos%20de%20Malware.md)
- [1.3 Comportamiento Común del Malware](01%20-%20Introducci%C3%B3n%20al%20An%C3%A1lisis%20de%20Malware/01.03%20-%20Comportamiento%20Com%C3%BAn%20del%20Malware.md)
- [1.4 El Proceso de Análisis de Malware](01%20-%20Introducci%C3%B3n%20al%20An%C3%A1lisis%20de%20Malware/01.04%20-%20El%20Proceso%20de%20An%C3%A1lisis%20de%20Malware.md)
- [1.5 Técnicas Anti-Análisis](01%20-%20Introducci%C3%B3n%20al%20An%C3%A1lisis%20de%20Malware/01.05%20-%20T%C3%A9cnicas%20Anti-An%C3%A1lisis.md)

## [Módulo 02 — Análisis Estático Básico](02%20-%20An%C3%A1lisis%20Est%C3%A1tico%20B%C3%A1sico/index.md)

Triaje inicial sin ejecutar el binario: obtención de hashes y metadatos, extracción y filtrado de cadenas (strings), inspección de cabeceras PE con PEview y CFF Explorer, análisis de IAT/EAT y desempaquetado automatizado.

- [2.1 Qué es el Análisis Estático Básico (Triage Analysis)](02%20-%20An%C3%A1lisis%20Est%C3%A1tico%20B%C3%A1sico/02.01%20-%20Qu%C3%A9%20es%20el%20An%C3%A1lisis%20Est%C3%A1tico%20B%C3%A1sico.md)
- [2.2 Obtención de Metadatos de Archivos de Malware](02%20-%20An%C3%A1lisis%20Est%C3%A1tico%20B%C3%A1sico/02.02%20-%20Obtenci%C3%B3n%20de%20Metadatos%20de%20Archivos%20de%20Malware.md)
- [2.3 Análisis de Cadenas (Strings) en Malware](02%20-%20An%C3%A1lisis%20Est%C3%A1tico%20B%C3%A1sico/02.03%20-%20An%C3%A1lisis%20de%20Cadenas%20en%20Malware.md)
- [2.4 Demostración Práctica: Análisis de Cadenas en Gh0stRAT](02%20-%20An%C3%A1lisis%20Est%C3%A1tico%20B%C3%A1sico/02.04%20-%20Demostraci%C3%B3n%20Pr%C3%A1ctica%20An%C3%A1lisis%20de%20Cadenas%20en%20Gh0stRAT.md)
- [2.5 Uso de PEview y CFF Explorer para el Análisis de Cabeceras PE](02%20-%20An%C3%A1lisis%20Est%C3%A1tico%20B%C3%A1sico/02.05%20-%20Uso%20de%20PEview%20y%20CFF%20Explorer%20para%20Cabeceras%20PE.md)
- [2.6 Análisis de Importaciones y Exportaciones (IAT y EAT) con PEview](02%20-%20An%C3%A1lisis%20Est%C3%A1tico%20B%C3%A1sico/02.06%20-%20An%C3%A1lisis%20de%20Importaciones%20y%20Exportaciones%20con%20PEview.md)
- [2.7 Desempaquetado Automatizado de Malware (UPX, PE Explorer) y Verificación de Entropía](02%20-%20An%C3%A1lisis%20Est%C3%A1tico%20B%C3%A1sico/02.07%20-%20Desempaquetado%20Automatizado%20de%20Malware%20y%20Entrop%C3%ADa.md)

## [Módulo 03 — Análisis Estático Avanzado](03%20-%20An%C3%A1lisis%20Est%C3%A1tico%20Avanzado/index.md)

Desensamblado profundo: arquitectura y lenguaje ensamblador x86, manejo de IDA Pro, reconocimiento de construcciones de C en ensamblador, y análisis sistemático de imports, exports, funciones y referencias cruzadas.

- [3.1 ¿Qué es el Análisis Estático Avanzado?](03%20-%20An%C3%A1lisis%20Est%C3%A1tico%20Avanzado/03.01%20-%20Qu%C3%A9%20es%20el%20An%C3%A1lisis%20Est%C3%A1tico%20Avanzado.md)
- [3.2 Lenguaje Ensamblador x86](03%20-%20An%C3%A1lisis%20Est%C3%A1tico%20Avanzado/03.02%20-%20Lenguaje%20Ensamblador%20x86.md)
- [3.3 Uso de IDA Pro (IDA Freeware) para Análisis de Malware](03%20-%20An%C3%A1lisis%20Est%C3%A1tico%20Avanzado/03.03%20-%20Uso%20de%20IDA%20Pro%20para%20An%C3%A1lisis%20de%20Malware.md)
- [3.4 Identificación de Construcciones de Código C en Ensamblador](03%20-%20An%C3%A1lisis%20Est%C3%A1tico%20Avanzado/03.04%20-%20Identificaci%C3%B3n%20de%20Construcciones%20de%20C%C3%B3digo%20C%20en%20Ensamblador.md)
- [3.5 Análisis de Imports y Exports en IDA Pro](03%20-%20An%C3%A1lisis%20Est%C3%A1tico%20Avanzado/03.05%20-%20An%C3%A1lisis%20de%20Imports%20y%20Exports%20en%20IDA%20Pro.md)
- [3.6 Análisis Sistemático de Funciones, Nombres y Cadenas en IDA Pro](03%20-%20An%C3%A1lisis%20Est%C3%A1tico%20Avanzado/03.06%20-%20An%C3%A1lisis%20Sistem%C3%A1tico%20de%20Funciones%20Nombres%20y%20Cadenas%20en%20IDA%20Pro.md)

## [Módulo 04 — Análisis Dinámico Básico](04%20-%20An%C3%A1lisis%20Din%C3%A1mico%20B%C3%A1sico/index.md)

Ejecución controlada de ejecutables y DLLs en laboratorio aislado: monitorización de procesos, cambios en sistema de archivos y Registro con Regshot y Autoruns, emulación de servicios con INetSim y captura de tráfico de red.

- [4.1 ¿Qué es el Análisis Dinámico Básico?](04%20-%20An%C3%A1lisis%20Din%C3%A1mico%20B%C3%A1sico/04.01%20-%20Qu%C3%A9%20es%20el%20An%C3%A1lisis%20Din%C3%A1mico%20B%C3%A1sico.md)
- [4.2 Ejecución y Monitorización de un Archivo Ejecutable](04%20-%20An%C3%A1lisis%20Din%C3%A1mico%20B%C3%A1sico/04.02%20-%20Ejecuci%C3%B3n%20y%20Monitorizaci%C3%B3n%20de%20un%20Archivo%20Ejecutable.md)
- [4.3 Ejecución y Monitorización de una DLL con rundll32.exe](04%20-%20An%C3%A1lisis%20Din%C3%A1mico%20B%C3%A1sico/04.03%20-%20Ejecuci%C3%B3n%20y%20Monitorizaci%C3%B3n%20de%20una%20DLL%20con%20rundll32.md)
- [4.4 Detección de Cambios en el Sistema de Archivos y Registro con Regshot y Autoruns](04%20-%20An%C3%A1lisis%20Din%C3%A1mico%20B%C3%A1sico/04.04%20-%20Detecci%C3%B3n%20de%20Cambios%20en%20Sistema%20de%20Archivos%20y%20Registro.md)
- [4.5 Emulación de Servicios de Internet con INetSim en REMnux](04%20-%20An%C3%A1lisis%20Din%C3%A1mico%20B%C3%A1sico/04.05%20-%20Emulaci%C3%B3n%20de%20Servicios%20de%20Internet%20con%20INetSim%20en%20REMnux.md)
- [4.6 Análisis del Tráfico de Red de Malware con Wireshark, Burp Suite, FakeDNS, ApateDNS y TCPView](04%20-%20An%C3%A1lisis%20Din%C3%A1mico%20B%C3%A1sico/04.06%20-%20An%C3%A1lisis%20del%20Tr%C3%A1fico%20de%20Red%20de%20Malware.md)

## [Módulo 05 — Análisis Dinámico Avanzado](05%20-%20An%C3%A1lisis%20Din%C3%A1mico%20Avanzado/index.md)

Depuración a bajo nivel: modelo de memoria durante la depuración, uso de IDA Freeware e Immunity Debugger, breakpoints de software y hardware, depuración de Gh0stRAT, identificación de cifrado/codificación y desempaquetado manual (OEP e IAT).

- [5.1 Qué es el Análisis Dinámico Avanzado](05%20-%20An%C3%A1lisis%20Din%C3%A1mico%20Avanzado/05.01%20-%20Qu%C3%A9%20es%20el%20An%C3%A1lisis%20Din%C3%A1mico%20Avanzado.md)
- [5.2 Uso de la Memoria Durante la Depuración](05%20-%20An%C3%A1lisis%20Din%C3%A1mico%20Avanzado/05.02%20-%20Uso%20de%20la%20Memoria%20Durante%20la%20Depuraci%C3%B3n.md)
- [5.3 Fundamentos Prácticos de Depuración: IDA Freeware e Immunity Debugger](05%20-%20An%C3%A1lisis%20Din%C3%A1mico%20Avanzado/05.03%20-%20Fundamentos%20Pr%C3%A1cticos%20de%20Depuraci%C3%B3n.md)
- [5.4 Breakpoints: Fundamentos Teóricos y Tipos](05%20-%20An%C3%A1lisis%20Din%C3%A1mico%20Avanzado/05.04%20-%20Breakpoints%20Fundamentos%20Te%C3%B3ricos%20y%20Tipos.md)
- [5.5 Uso de Breakpoints (Hardware y Software) en IDA Pro](05%20-%20An%C3%A1lisis%20Din%C3%A1mico%20Avanzado/05.05%20-%20Uso%20de%20Breakpoints%20en%20IDA%20Pro.md)
- [5.6 Depuración Práctica de Malware Real (Gh0st RAT) en IDA Pro](05%20-%20An%C3%A1lisis%20Din%C3%A1mico%20Avanzado/05.06%20-%20Depuraci%C3%B3n%20Pr%C3%A1ctica%20de%20Malware%20Real%20Gh0stRAT%20en%20IDA%20Pro.md)
- [5.7 Identificación de Codificación, Hashing y Cifrado en Malware](05%20-%20An%C3%A1lisis%20Din%C3%A1mico%20Avanzado/05.07%20-%20Identificaci%C3%B3n%20de%20Codificaci%C3%B3n%20Hashing%20y%20Cifrado%20en%20Malware.md)
- [5.8 Desempaquetado Manual de Malware (UPX, OEP, Volcado y Reconstrucción de IAT)](05%20-%20An%C3%A1lisis%20Din%C3%A1mico%20Avanzado/05.08%20-%20Desempaquetado%20Manual%20de%20Malware.md)

## [Módulo 06 — Informes y Mitigación](06%20-%20Informes%20y%20Mitigaci%C3%B3n/index.md)

Redacción de informes técnicos accionables de análisis de malware, estrategias de contención, erradicación y prevención, y demostración práctica de mitigación sobre Gh0stRAT.

- [6.1 Elaboración de Informes Técnicos de Análisis de Malware](06%20-%20Informes%20y%20Mitigaci%C3%B3n/06.01%20-%20Elaboraci%C3%B3n%20de%20Informes%20T%C3%A9cnicos%20de%20An%C3%A1lisis%20de%20Malware.md)
- [6.2 Técnicas de Mitigación y Prevención de Malware](06%20-%20Informes%20y%20Mitigaci%C3%B3n/06.02%20-%20T%C3%A9cnicas%20de%20Mitigaci%C3%B3n%20y%20Prevenci%C3%B3n%20de%20Malware.md)
- [6.3 Demostración Práctica de Mitigación para una Muestra de Malware (Gh0st RAT)](06%20-%20Informes%20y%20Mitigaci%C3%B3n/06.03%20-%20Demostraci%C3%B3n%20Pr%C3%A1ctica%20de%20Mitigaci%C3%B3n%20para%20Gh0stRAT.md)

## [Módulo 07 — Proyecto Final de Ingeniería Inversa](07%20-%20Proyecto%20Final%20de%20Ingenier%C3%ADa%20Inversa/index.md)

Integración de todo el flujo de análisis en el proyecto final: pistas metodológicas, uso combinado de las VMs Windows 7 y REMnux y resolución guiada del escenario de evaluación.

- [7.1 Pistas y Metodología para el Proyecto Final de Ingeniería Inversa](07%20-%20Proyecto%20Final%20de%20Ingenier%C3%ADa%20Inversa/07.01%20-%20Pistas%20y%20Metodolog%C3%ADa%20para%20el%20Proyecto%20Final.md)
- [7.2 Guía del Reto Final de Ingeniería Inversa (Walkthrough del Escenario)](07%20-%20Proyecto%20Final%20de%20Ingenier%C3%ADa%20Inversa/07.02%20-%20Gu%C3%ADa%20del%20Reto%20Final%20de%20Ingenier%C3%ADa%20Inversa.md)
