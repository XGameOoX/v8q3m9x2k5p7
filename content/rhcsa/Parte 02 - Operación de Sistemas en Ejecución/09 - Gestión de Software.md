---
title: "Capítulo 9: Gestión de Software"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 02 - Operación de Sistemas en Ejecución"
chapter: 9
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - dnf
  - rpm
  - repositorios
---

# Capítulo 9: Gestión de Software

[← Cap. 08](../Parte%2001%20-%20Tareas%20B%C3%A1sicas%20de%20Administraci%C3%B3n%20del%20Sistema/08%20-%20Configuraci%C3%B3n%20de%20Redes.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 10 →](10%20-%20Gesti%C3%B3n%20de%20Procesos.md)

En este capítulo se tratan los siguientes temas:

- Gestión de paquetes de software con **dnf**
- Uso de **dnf**
- Gestión de paquetes de software con **rpm**
- Gestión de software con Flatpak

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Configurar el acceso a repositorios RPM
- Instalar y eliminar paquetes de software RPM
- Configurar el acceso a repositorios Flatpak
- Instalar y eliminar paquetes de software Flatpak
- Instalar y actualizar paquetes de software desde Red Hat Content Delivery Network, un repositorio remoto o el sistema de archivos local

La gestión de paquetes de software es una tarea fundamental para cualquier administrador de Red Hat Enterprise Linux. En este capítulo aprenderás a gestionar paquetes de software desde la línea de comandos mediante la utilidad **dnf**. También verás qué papel desempeñan los repositorios en la gestión de software con **dnf**. A continuación, el capítulo aborda el trabajo con módulos de paquetes (*Package Modules*), una solución que permite utilizar las versiones específicas de los paquetes que necesitas en tu entorno. En la última parte del capítulo aprenderás a gestionar software con el comando **rpm**, muy útil para consultar paquetes de software nuevos e instalados.

## Contenido del capítulo

- [9.1 Cuestionario «¿Ya sé esto?»](09%20-%20Gesti%C3%B3n%20de%20Software/09.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [9.2 Gestión de paquetes de software con dnf](09%20-%20Gesti%C3%B3n%20de%20Software/09.02%20-%20Gesti%C3%B3n%20de%20paquetes%20de%20software%20con%20dnf.md)
- [9.3 Uso de dnf](09%20-%20Gesti%C3%B3n%20de%20Software/09.03%20-%20Uso%20de%20dnf.md)
- [9.4 Gestión de paquetes de software con rpm](09%20-%20Gesti%C3%B3n%20de%20Software/09.04%20-%20Gesti%C3%B3n%20de%20paquetes%20de%20software%20con%20rpm.md)
- [9.5 Gestión de software con Flatpak](09%20-%20Gesti%C3%B3n%20de%20Software/09.05%20-%20Gesti%C3%B3n%20de%20software%20con%20Flatpak.md)
- [9.6 Resumen Repaso y Laboratorio](09%20-%20Gesti%C3%B3n%20de%20Software/09.06%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 08](../Parte%2001%20-%20Tareas%20B%C3%A1sicas%20de%20Administraci%C3%B3n%20del%20Sistema/08%20-%20Configuraci%C3%B3n%20de%20Redes.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 10 →](10%20-%20Gesti%C3%B3n%20de%20Procesos.md)
