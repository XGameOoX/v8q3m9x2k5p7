---
title: "Capítulo 8: Configuración de Redes"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 01 - Tareas Básicas de Administración del Sistema"
chapter: 8
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - redes
  - nmcli
---

# Capítulo 8: Configuración de Redes

[← Cap. 07](07%20-%20Gesti%C3%B3n%20de%20Permisos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 09 →](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/09%20-%20Gesti%C3%B3n%20de%20Software.md)

En este capítulo se cubren los siguientes temas:

- Fundamentos de redes
- Administración de direcciones e interfaces de red
- Validación de la configuración de red
- Administración de la configuración de red con **`nmtui`** y **`nmcli`**
- Configuración del *hostname* y la resolución de nombres

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Configurar direcciones IPv4 e IPv6
- Configurar la resolución de *hostname*

La configuración de red es uno de los elementos más esenciales en un servidor moderno. En RHEL 10, la red se administra mediante el servicio NetworkManager. El antiguo servicio `network` ya no existe, lo que significa que las herramientas modernas asociadas a NetworkManager, como **`nmcli`** y **`nmtui`**, son la única forma de administrar los ajustes de red.

## Contenido del capítulo

- [8.1 Cuestionario «¿Ya sé esto?»](08%20-%20Configuraci%C3%B3n%20de%20Redes/08.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [8.2 Fundamentos de redes](08%20-%20Configuraci%C3%B3n%20de%20Redes/08.02%20-%20Fundamentos%20de%20redes.md)
- [8.3 Administración de direcciones e interfaces de red](08%20-%20Configuraci%C3%B3n%20de%20Redes/08.03%20-%20Administraci%C3%B3n%20de%20direcciones%20e%20interfaces%20de%20red.md)
- [8.4 Validación de la configuración de red](08%20-%20Configuraci%C3%B3n%20de%20Redes/08.04%20-%20Validaci%C3%B3n%20de%20la%20configuraci%C3%B3n%20de%20red.md)
- [8.5 Gestión de la configuración de red con nmtui y nmcli](08%20-%20Configuraci%C3%B3n%20de%20Redes/08.05%20-%20Gesti%C3%B3n%20de%20la%20configuraci%C3%B3n%20de%20red%20con%20nmtui%20y%20nmcli.md)
- [8.6 Configuración del hostname y la resolución de nombres](08%20-%20Configuraci%C3%B3n%20de%20Redes/08.06%20-%20Configuraci%C3%B3n%20del%20hostname%20y%20la%20resoluci%C3%B3n%20de%20nombres.md)
- [8.7 Resumen Repaso y Laboratorio](08%20-%20Configuraci%C3%B3n%20de%20Redes/08.07%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 07](07%20-%20Gesti%C3%B3n%20de%20Permisos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 09 →](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/09%20-%20Gesti%C3%B3n%20de%20Software.md)
