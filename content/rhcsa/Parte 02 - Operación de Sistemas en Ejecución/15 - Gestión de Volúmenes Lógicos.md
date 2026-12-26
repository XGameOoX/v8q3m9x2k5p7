---
title: "Capítulo 15: Gestión de Volúmenes Lógicos"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 02 - Operación de Sistemas en Ejecución"
chapter: 15
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - lvm
  - almacenamiento
---

# Capítulo 15: Gestión de Volúmenes Lógicos

[← Cap. 14](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 16 →](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/16%20-%20Gesti%C3%B3n%20B%C3%A1sica%20del%20Kernel.md)

En este capítulo se tratan los siguientes temas:

- Comprensión de LVM
- Creación de volúmenes lógicos LVM
- Redimensionamiento de volúmenes lógicos LVM

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Crear y eliminar volúmenes físicos (*physical volumes*)
- Asignar volúmenes físicos a grupos de volúmenes (*volume groups*)
- Crear y eliminar volúmenes lógicos (*logical volumes*)
- Ampliar volúmenes lógicos existentes

En el [Capítulo 14](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md), «[Gestión de almacenamiento](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md)», aprendiste a administrar particiones en un disco duro. Crear múltiples particiones en un disco resulta útil porque permite mantener distintos tipos de datos en particiones separadas, pero no ofrece demasiada flexibilidad. En este capítulo aprenderás a trabajar con *Logical Volume Manager* (LVM), que proporciona funciones como el redimensionamiento sencillo y los volúmenes multidispositivo, lo que hace mucho más flexible el trabajo con el almacenamiento. Para realizar los ejercicios de este capítulo necesitas disponer de un total de cuatro discos, tal como se describe en el [Capítulo 14](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md).

## Contenido del capítulo

- [15.1 Cuestionario «¿Ya sé esto?»](15%20-%20Gesti%C3%B3n%20de%20Vol%C3%BAmenes%20L%C3%B3gicos/15.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [15.2 Comprensión de LVM](15%20-%20Gesti%C3%B3n%20de%20Vol%C3%BAmenes%20L%C3%B3gicos/15.02%20-%20Comprensi%C3%B3n%20de%20LVM.md)
- [15.3 Creación de volúmenes lógicos LVM](15%20-%20Gesti%C3%B3n%20de%20Vol%C3%BAmenes%20L%C3%B3gicos/15.03%20-%20Creaci%C3%B3n%20de%20vol%C3%BAmenes%20l%C3%B3gicos%20LVM.md)
- [15.4 Redimensionamiento de volúmenes lógicos LVM](15%20-%20Gesti%C3%B3n%20de%20Vol%C3%BAmenes%20L%C3%B3gicos/15.04%20-%20Redimensionamiento%20de%20vol%C3%BAmenes%20l%C3%B3gicos%20LVM.md)
- [15.5 Resumen Repaso y Laboratorio](15%20-%20Gesti%C3%B3n%20de%20Vol%C3%BAmenes%20L%C3%B3gicos/15.05%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 14](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 16 →](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/16%20-%20Gesti%C3%B3n%20B%C3%A1sica%20del%20Kernel.md)
