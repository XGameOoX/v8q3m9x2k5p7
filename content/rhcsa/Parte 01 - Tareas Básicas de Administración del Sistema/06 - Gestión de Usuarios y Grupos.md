---
title: "Capítulo 6: Gestión de Usuarios y Grupos"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 01 - Tareas Básicas de Administración del Sistema"
chapter: 6
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - usuarios
  - grupos
  - sudo
---

# Capítulo 6: Gestión de Usuarios y Grupos

[← Cap. 05](05%20-%20Conexi%C3%B3n%20a%20Red%20Hat%20Enterprise%20Linux.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 07 →](07%20-%20Gesti%C3%B3n%20de%20Permisos.md)

En este capítulo se tratan los siguientes temas:

- Comprender los diferentes tipos de usuarios
- Crear y gestionar cuentas de usuario
- Crear y gestionar cuentas de grupo

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Crear, eliminar y modificar cuentas de usuario locales
- Cambiar contraseñas y ajustar la caducidad de contraseñas para cuentas de usuario locales
- Crear, eliminar y modificar grupos locales y la pertenencia a grupos
- Configurar el acceso de superusuario

En un sistema Linux suelen utilizarse diversos procesos. Estos procesos necesitan acceso a recursos específicos del sistema Linux. Para determinar cómo se puede acceder a esos recursos, se distingue entre los procesos que se ejecutan en modo *kernel* y los procesos que se ejecutan sin permisos completos sobre el sistema operativo. En este último caso, las cuentas de usuario son necesarias no solo para conceder los permisos requeridos a los procesos, sino también para garantizar que las personas puedan hacer su trabajo. En este capítulo se explica cómo configurar cuentas de usuario y de grupo.

## Contenido del capítulo

- [6.1 Cuestionario «¿Ya sé esto?»](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos/06.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [6.2 Comprender los diferentes tipos de usuarios](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos/06.02%20-%20Comprender%20los%20diferentes%20tipos%20de%20usuarios.md)
- [6.3 Creación y gestión de cuentas de usuario](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos/06.03%20-%20Creaci%C3%B3n%20y%20gesti%C3%B3n%20de%20cuentas%20de%20usuario.md)
- [6.4 Creación y gestión de cuentas de grupo](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos/06.04%20-%20Creaci%C3%B3n%20y%20gesti%C3%B3n%20de%20cuentas%20de%20grupo.md)
- [6.5 Resumen Repaso y Laboratorio](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos/06.05%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 05](05%20-%20Conexi%C3%B3n%20a%20Red%20Hat%20Enterprise%20Linux.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 07 →](07%20-%20Gesti%C3%B3n%20de%20Permisos.md)
