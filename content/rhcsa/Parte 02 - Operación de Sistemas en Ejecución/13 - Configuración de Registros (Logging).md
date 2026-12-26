---
title: "Capítulo 13: Configuración de Registros (Logging)"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 02 - Operación de Sistemas en Ejecución"
chapter: 13
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - logging
  - journald
  - rsyslog
---

# Capítulo 13: Configuración de Registros (Logging)

[← Cap. 12](12%20-%20Programaci%C3%B3n%20de%20Tareas.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 14 →](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md)

En este capítulo se cubren los siguientes temas:

- Comprensión del registro del sistema
- Trabajo con `systemd-journald`
- Configuración de `rsyslogd`
- Rotación de archivos de registro

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Localizar e interpretar archivos de registro y *journals* del sistema
- Conservar los *journals* del sistema

Analizar los archivos de registro es una tarea importante para un administrador de sistemas. Si algo falla en un sistema Linux, la respuesta suele estar en los archivos de registro. En RHEL 10 se utilizan dos sistemas de registro diferentes, y es importante saber qué información se puede encontrar en cada uno. Este capítulo te enseña todo al respecto. Aprenderás a leer archivos de registro, a configurar `rsyslogd` y `journald`, y a configurar tu sistema para la rotación de registros con el fin de evitar que tus discos se llenen por completo debido a servicios que generan registros de forma excesiva.

## Contenido del capítulo

- [13.1 Cuestionario «¿Ya sé esto?»](13%20-%20Configuraci%C3%B3n%20de%20Registros%20%28Logging%29/13.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [13.2 Comprensión del registro del sistema](13%20-%20Configuraci%C3%B3n%20de%20Registros%20%28Logging%29/13.02%20-%20Comprensi%C3%B3n%20del%20registro%20del%20sistema.md)
- [13.3 Trabajo con `systemd-journald`](13%20-%20Configuraci%C3%B3n%20de%20Registros%20%28Logging%29/13.03%20-%20Trabajo%20con%20systemd-journald.md)
- [13.4 Configuración de rsyslogd](13%20-%20Configuraci%C3%B3n%20de%20Registros%20%28Logging%29/13.04%20-%20Configuraci%C3%B3n%20de%20rsyslogd.md)
- [13.5 Rotación de archivos de registro](13%20-%20Configuraci%C3%B3n%20de%20Registros%20%28Logging%29/13.05%20-%20Rotaci%C3%B3n%20de%20archivos%20de%20registro.md)
- [13.6 Resumen Repaso y Laboratorio](13%20-%20Configuraci%C3%B3n%20de%20Registros%20%28Logging%29/13.06%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 12](12%20-%20Programaci%C3%B3n%20de%20Tareas.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 14 →](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md)
