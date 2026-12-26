---
title: "Capítulo 10: Gestión de Procesos"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 02 - Operación de Sistemas en Ejecución"
chapter: 10
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - procesos
  - senales
---

# Capítulo 10: Gestión de Procesos

[← Cap. 09](09%20-%20Gesti%C3%B3n%20de%20Software.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 11 →](11%20-%20Trabajo%20con%20Systemd.md)

En este capítulo se cubren los siguientes temas:

- Introducción a la gestión de procesos
- Gestión de trabajos de *shell*
- Uso de herramientas comunes de línea de comandos para la gestión de procesos
- Uso de **`top`** para gestionar procesos
- Uso de **`tuned`** para optimizar el rendimiento

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Identificar procesos con alto consumo de CPU/memoria y finalizar procesos
- Ajustar la planificación de procesos
- Gestionar perfiles de ajuste (*tuning profiles*)

La gestión de procesos es una tarea importante para un administrador Linux. En este capítulo aprenderás lo que necesitas saber para gestionar procesos desde la perspectiva de la operación diaria de un servidor. Aprenderás a trabajar con trabajos de *shell* y procesos genéricos. También conocerás la optimización del rendimiento del sistema mediante **`tuned`**.

## Contenido del capítulo

- [10.1 Cuestionario «¿Ya sé esto?»](10%20-%20Gesti%C3%B3n%20de%20Procesos/10.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [10.2 Introducción a la gestión de procesos](10%20-%20Gesti%C3%B3n%20de%20Procesos/10.02%20-%20Introducci%C3%B3n%20a%20la%20gesti%C3%B3n%20de%20procesos.md)
- [10.3 Gestión de trabajos de *shell*](10%20-%20Gesti%C3%B3n%20de%20Procesos/10.03%20-%20Gesti%C3%B3n%20de%20trabajos%20de%20shell.md)
- [10.4 Uso de herramientas comunes de línea de comandos para la gestión de procesos](10%20-%20Gesti%C3%B3n%20de%20Procesos/10.04%20-%20Uso%20de%20herramientas%20comunes%20de%20l%C3%ADnea%20de%20comandos%20para%20la%20gesti%C3%B3n%20de.md)
- [10.5 Uso de top para gestionar procesos](10%20-%20Gesti%C3%B3n%20de%20Procesos/10.05%20-%20Uso%20de%20top%20para%20gestionar%20procesos.md)
- [10.6 Uso de tuned para optimizar el rendimiento](10%20-%20Gesti%C3%B3n%20de%20Procesos/10.06%20-%20Uso%20de%20tuned%20para%20optimizar%20el%20rendimiento.md)
- [10.7 Resumen Repaso y Laboratorio](10%20-%20Gesti%C3%B3n%20de%20Procesos/10.07%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 09](09%20-%20Gesti%C3%B3n%20de%20Software.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 11 →](11%20-%20Trabajo%20con%20Systemd.md)
