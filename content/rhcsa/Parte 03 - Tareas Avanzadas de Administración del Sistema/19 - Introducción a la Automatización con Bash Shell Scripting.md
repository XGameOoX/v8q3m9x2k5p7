---
title: "Capítulo 19: Introducción a la Automatización con Bash Shell Scripting"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 03 - Tareas Avanzadas de Administración del Sistema"
chapter: 19
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - bash
  - scripting
---

# Capítulo 19: Introducción a la Automatización con Bash Shell Scripting

[← Cap. 18](18%20-%20Habilidades%20Esenciales%20de%20Resoluci%C3%B3n%20de%20Problemas.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 20 →](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/20%20-%20Configuraci%C3%B3n%20de%20SSH.md)

En este capítulo se cubren los siguientes temas:

- Comprensión de los elementos fundamentales del shell scripting
- Uso de variables y entrada de datos
- Uso de bucles condicionales

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Ejecutar código de forma condicional (uso de `if`, `test`, `[]`, etc.)
- Usar estructuras de bucle (`for`, etc.) para procesar archivos y entradas de línea de comandos
- Procesar entradas de script (`$1`, `$2`, etc.)
- Procesar la salida de comandos del shell dentro de un script

El *shell scripting* es toda una ciencia en sí mismo. Sin embargo, en este capítulo no aprenderás todos los entresijos de esta disciplina. En su lugar, aprenderás a aplicar los elementos básicos del *shell scripting*, lo que te permitirá escribir un shell script sencillo y analizar qué está ocurriendo dentro de uno.

## Contenido del capítulo

- [19.1 Cuestionario «¿Ya sé esto?»](19%20-%20Introducci%C3%B3n%20a%20la%20Automatizaci%C3%B3n%20con%20Bash%20Shell%20Scripting/19.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [19.2 Comprensión de los elementos fundamentales del shell scripting](19%20-%20Introducci%C3%B3n%20a%20la%20Automatizaci%C3%B3n%20con%20Bash%20Shell%20Scripting/19.02%20-%20Comprensi%C3%B3n%20de%20los%20elementos%20fundamentales%20del%20shell%20scripting.md)
- [19.3 Uso de variables y entrada de datos](19%20-%20Introducci%C3%B3n%20a%20la%20Automatizaci%C3%B3n%20con%20Bash%20Shell%20Scripting/19.03%20-%20Uso%20de%20variables%20y%20entrada%20de%20datos.md)
- [19.4 Uso de bucles condicionales](19%20-%20Introducci%C3%B3n%20a%20la%20Automatizaci%C3%B3n%20con%20Bash%20Shell%20Scripting/19.04%20-%20Uso%20de%20bucles%20condicionales.md)
- [19.5 Resumen Repaso y Laboratorio](19%20-%20Introducci%C3%B3n%20a%20la%20Automatizaci%C3%B3n%20con%20Bash%20Shell%20Scripting/19.05%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 18](18%20-%20Habilidades%20Esenciales%20de%20Resoluci%C3%B3n%20de%20Problemas.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 20 →](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/20%20-%20Configuraci%C3%B3n%20de%20SSH.md)
