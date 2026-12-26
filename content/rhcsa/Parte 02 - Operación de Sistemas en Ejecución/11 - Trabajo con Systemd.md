---
title: "Capítulo 11: Trabajo con Systemd"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 02 - Operación de Sistemas en Ejecución"
chapter: 11
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - systemd
  - servicios
---

# Capítulo 11: Trabajo con Systemd

[← Cap. 10](10%20-%20Gesti%C3%B3n%20de%20Procesos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 12 →](12%20-%20Programaci%C3%B3n%20de%20Tareas.md)

En este capítulo se tratan los siguientes temas:

- Comprensión de Systemd
- Gestión de units a través de Systemd

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Iniciar, detener y comprobar el estado de los servicios de red
- Iniciar y detener servicios y configurar servicios para que se inicien automáticamente en el arranque

En este capítulo aprenderás sobre Systemd, que es el gestor de sistemas y servicios utilizado en RHEL desde RHEL 7. Descubrirás todo lo que Systemd puede hacer y, tras adquirir una buena comprensión general, aprenderás a trabajar con los servicios de Systemd. Systemd también participa en el arranque del sistema en un estado deseado, denominado *target*. Ese tema se trata en el [Capítulo 17](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque.md), «[Gestión y comprensión del procedimiento de arranque](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque.md)».

## Contenido del capítulo

- [11.1 Cuestionario «¿Ya sé esto?»](11%20-%20Trabajo%20con%20Systemd/11.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [11.2 Comprensión de Systemd](11%20-%20Trabajo%20con%20Systemd/11.02%20-%20Comprensi%C3%B3n%20de%20Systemd.md)
- [11.3 Gestión de units a través de Systemd](11%20-%20Trabajo%20con%20Systemd/11.03%20-%20Gesti%C3%B3n%20de%20units%20a%20trav%C3%A9s%20de%20Systemd.md)
- [11.4 Resumen Repaso y Laboratorio](11%20-%20Trabajo%20con%20Systemd/11.04%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 10](10%20-%20Gesti%C3%B3n%20de%20Procesos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 12 →](12%20-%20Programaci%C3%B3n%20de%20Tareas.md)
