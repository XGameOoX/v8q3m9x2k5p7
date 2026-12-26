---
title: "Capítulo 14: Gestión de Almacenamiento"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 02 - Operación de Sistemas en Ejecución"
chapter: 14
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - almacenamiento
  - particiones
  - fstab
---

# Capítulo 14: Gestión de Almacenamiento

[← Cap. 13](13%20-%20Configuraci%C3%B3n%20de%20Registros%20%28Logging%29.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 15 →](15%20-%20Gesti%C3%B3n%20de%20Vol%C3%BAmenes%20L%C3%B3gicos.md)

En este capítulo se cubren los siguientes temas:

- Comprensión de las particiones MBR y GPT
- Gestión de particiones y sistemas de archivos
- Montaje de sistemas de archivos

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Listar, crear y eliminar particiones en discos MBR y GPT
- Configurar sistemas para montar sistemas de archivos al arrancar mediante identificador único universal (UUID) o etiqueta (*label*)
- Añadir nuevas particiones, volúmenes lógicos y espacio *swap* a un sistema de forma no destructiva
- Crear, montar, desmontar y utilizar sistemas de archivos `vfat`, `ext4` y `xfs`

Trabajar con almacenamiento es una tarea fundamental para un administrador Linux. En este capítulo adquirirás el primer conjunto de habilidades esenciales de almacenamiento. Aprenderás a crear y gestionar particiones, formatearlas con el sistema de archivos que necesites utilizar y montar dichos sistemas de archivos.

Para seguir este capítulo, debes añadir tres discos adicionales a tu máquina virtual. En los ejercicios asumo que el disco principal es `/dev/sda` y que los discos adicionales aparecen como `/dev/sdb`, `/dev/sdc` y `/dev/sdd`. Sin embargo, estos nombres pueden variar según la configuración de hardware que estés utilizando. La Tabla 14-3 ofrece una visión general de los nombres de dispositivo más comunes que puedes encontrar.

## Contenido del capítulo

- [14.1 Cuestionario «¿Ya sé esto?»](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento/14.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [14.2 Comprensión de las particiones MBR y GPT](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento/14.02%20-%20Comprensi%C3%B3n%20de%20las%20particiones%20MBR%20y%20GPT.md)
- [14.3 Gestión de particiones y sistemas de archivos](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento/14.03%20-%20Gesti%C3%B3n%20de%20particiones%20y%20sistemas%20de%20archivos.md)
- [14.4 Montaje de sistemas de archivos](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento/14.04%20-%20Montaje%20de%20sistemas%20de%20archivos.md)
- [14.5 Resumen Repaso y Laboratorio](14%20-%20Gesti%C3%B3n%20de%20Almacenamiento/14.05%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 13](13%20-%20Configuraci%C3%B3n%20de%20Registros%20%28Logging%29.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 15 →](15%20-%20Gesti%C3%B3n%20de%20Vol%C3%BAmenes%20L%C3%B3gicos.md)
