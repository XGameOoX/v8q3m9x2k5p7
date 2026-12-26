---
title: "Capítulo 12: Programación de Tareas"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 02 - Operación de Sistemas en Ejecución"
chapter: 12
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - cron
  - systemd-timers
---

# Capítulo 12: Programación de Tareas

[← Cap. 11](11%20-%20Trabajo%20con%20Systemd.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 13 →](13%20-%20Configuraci%C3%B3n%20de%20Registros%20%28Logging%29.md)

En este capítulo se tratan los siguientes temas:

- Comprensión de las opciones de programación de tareas en RHEL
- Uso de timers de Systemd
- Configuración de cron para automatizar tareas recurrentes
- Configuración de at para programar tareas futuras

En este capítulo se cubre el siguiente objetivo del examen RHCSA:

- Programar tareas utilizando `at` y `cron`

En un servidor Linux es importante que determinadas tareas se ejecuten en momentos concretos. Esto puede realizarse mediante los servicios `at` y `cron`, que permiten configurar la ejecución de tareas en el futuro. El servicio `at` sirve para ejecutar tareas futuras una sola vez, mientras que el servicio `cron` se utiliza para ejecutar tareas periódicas recurrentes. Además de estos servicios, presentes en todas las versiones anteriores de RHEL, Systemd ofrece unidades de tipo *timer* que pueden utilizarse como alternativa. En este capítulo aprenderás a configurar tanto `cron` y `at` como los *timers* de Systemd.

## Contenido del capítulo

- [12.1 Cuestionario «¿Ya sé esto?»](12%20-%20Programaci%C3%B3n%20de%20Tareas/12.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [12.2 Comprensión de las opciones de programación de tareas en RHEL](12%20-%20Programaci%C3%B3n%20de%20Tareas/12.02%20-%20Comprensi%C3%B3n%20de%20las%20opciones%20de%20programaci%C3%B3n%20de%20tareas%20en%20RHEL.md)
- [12.3 Uso de timers de Systemd](12%20-%20Programaci%C3%B3n%20de%20Tareas/12.03%20-%20Uso%20de%20timers%20de%20Systemd.md)
- [12.4 Configuración de cron para automatizar tareas recurrentes](12%20-%20Programaci%C3%B3n%20de%20Tareas/12.04%20-%20Configuraci%C3%B3n%20de%20cron%20para%20automatizar%20tareas%20recurrentes.md)
- [12.5 Configuración de at para programar tareas futuras](12%20-%20Programaci%C3%B3n%20de%20Tareas/12.05%20-%20Configuraci%C3%B3n%20de%20at%20para%20programar%20tareas%20futuras.md)
- [12.6 Resumen Repaso y Laboratorio](12%20-%20Programaci%C3%B3n%20de%20Tareas/12.06%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 11](11%20-%20Trabajo%20con%20Systemd.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 13 →](13%20-%20Configuraci%C3%B3n%20de%20Registros%20%28Logging%29.md)
