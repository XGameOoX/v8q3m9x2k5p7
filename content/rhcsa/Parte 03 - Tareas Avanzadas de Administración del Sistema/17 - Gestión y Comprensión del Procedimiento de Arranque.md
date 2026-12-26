---
title: "Capítulo 17: Gestión y Comprensión del Procedimiento de Arranque"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 03 - Tareas Avanzadas de Administración del Sistema"
chapter: 17
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - arranque
  - grub2
  - systemd
---

# Capítulo 17: Gestión y Comprensión del Procedimiento de Arranque

[← Cap. 16](16%20-%20Gesti%C3%B3n%20B%C3%A1sica%20del%20Kernel.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 18 →](18%20-%20Habilidades%20Esenciales%20de%20Resoluci%C3%B3n%20de%20Problemas.md)

En este capítulo se tratan los siguientes temas:

- Gestión de targets de Systemd
- Trabajo con GRUB 2

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Configurar sistemas para que arranquen automáticamente en un target específico
- Modificar el boot loader del sistema

En este capítulo aprenderá cómo se organiza el procedimiento de arranque en Red Hat Enterprise Linux. En la primera parte, conocerá los targets de Systemd y cómo puede utilizarlos para arrancar su sistema Linux en un estado específico. En la segunda parte, se analiza GRUB 2 y cómo aplicar cambios al boot loader GRUB 2. La resolución de problemas no forma parte de este capítulo; se aborda en el [Capítulo 18](18%20-%20Habilidades%20Esenciales%20de%20Resoluci%C3%B3n%20de%20Problemas.md), «[Habilidades esenciales de resolución de problemas](18%20-%20Habilidades%20Esenciales%20de%20Resoluci%C3%B3n%20de%20Problemas.md)».

## Contenido del capítulo

- [17.1 Cuestionario «¿Ya sé esto?»](17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque/17.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [17.2 Gestión de targets de Systemd](17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque/17.02%20-%20Gesti%C3%B3n%20de%20targets%20de%20Systemd.md)
- [17.3 Trabajo con GRUB 2](17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque/17.03%20-%20Trabajo%20con%20GRUB%202.md)
- [17.4 Resumen Repaso y Laboratorio](17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque/17.04%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 16](16%20-%20Gesti%C3%B3n%20B%C3%A1sica%20del%20Kernel.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 18 →](18%20-%20Habilidades%20Esenciales%20de%20Resoluci%C3%B3n%20de%20Problemas.md)
