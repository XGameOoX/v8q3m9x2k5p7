---
title: "Capítulo 16: Gestión Básica del Kernel"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 03 - Tareas Avanzadas de Administración del Sistema"
chapter: 16
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - kernel
  - modulos
---

# Capítulo 16: Gestión Básica del Kernel

[← Cap. 15](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/15%20-%20Gesti%C3%B3n%20de%20Vol%C3%BAmenes%20L%C3%B3gicos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 17 →](17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque.md)

En este capítulo se tratan los siguientes temas:

- Comprender el rol del kernel de Linux
- Trabajar con módulos del kernel
- Actualizar el kernel de Linux

El kernel de Linux es el corazón del sistema operativo Linux. Se encarga de muchas tareas, incluida la gestión del hardware. En este capítulo aprenderás todo lo que necesitas saber sobre el kernel de Linux desde la perspectiva del examen RHCSA. De hecho, aprenderás incluso un poco más. Los temas tratados en este capítulo *no* están incluidos en los objetivos actuales del examen RHCSA, pero cualquier administrador Linux serio debe ser capaz de resolver problemas relacionados con el kernel, por lo que los abordo en este capítulo.

## Contenido del capítulo

- [16.1 Cuestionario «¿Ya sé esto?»](16%20-%20Gesti%C3%B3n%20B%C3%A1sica%20del%20Kernel/16.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [16.2 Comprender el rol del kernel de Linux](16%20-%20Gesti%C3%B3n%20B%C3%A1sica%20del%20Kernel/16.02%20-%20Comprender%20el%20rol%20del%20kernel%20de%20Linux.md)
- [16.3 Trabajo con módulos del kernel](16%20-%20Gesti%C3%B3n%20B%C3%A1sica%20del%20Kernel/16.03%20-%20Trabajo%20con%20m%C3%B3dulos%20del%20kernel.md)
- [16.4 Actualización del kernel Linux](16%20-%20Gesti%C3%B3n%20B%C3%A1sica%20del%20Kernel/16.04%20-%20Actualizaci%C3%B3n%20del%20kernel%20Linux.md)
- [16.5 Resumen Repaso y Laboratorio](16%20-%20Gesti%C3%B3n%20B%C3%A1sica%20del%20Kernel/16.05%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 15](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/15%20-%20Gesti%C3%B3n%20de%20Vol%C3%BAmenes%20L%C3%B3gicos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 17 →](17%20-%20Gesti%C3%B3n%20y%20Comprensi%C3%B3n%20del%20Procedimiento%20de%20Arranque.md)
