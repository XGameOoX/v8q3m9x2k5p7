---
title: "Capítulo 7: Gestión de Permisos"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 01 - Tareas Básicas de Administración del Sistema"
chapter: 7
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - permisos
  - acl
---

# Capítulo 7: Gestión de Permisos

[← Cap. 06](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 08 →](08%20-%20Configuraci%C3%B3n%20de%20Redes.md)

En este capítulo se tratan los siguientes temas:

- Gestión de la propiedad de archivos
- Gestión de permisos básicos
- Gestión de permisos avanzados
- Configuración de permisos predeterminados con **`umask`**
- Trabajo con atributos extendidos de usuario

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Gestionar permisos predeterminados
- Listar, establecer y modificar permisos estándar `ugo`/`rwx`
- Crear y configurar directorios con set-GID para colaboración
- Diagnosticar y corregir problemas de permisos de archivos

Para acceder a archivos en Linux, se utilizan permisos. Estos permisos se asignan a tres entidades: el propietario del archivo (usuario), el grupo propietario y la entidad de otros (que corresponde a todos los demás). En este capítulo aprenderás cómo aplicar permisos. El capítulo comienza con una visión general de los permisos básicos, tras la cual se analizan los permisos especiales. Al final del capítulo aprenderás a configurar permisos predeterminados mediante **`umask`** y a gestionar atributos extendidos de usuario.

## Contenido del capítulo

- [7.1 Cuestionario «¿Ya sé esto?»](07%20-%20Gesti%C3%B3n%20de%20Permisos/07.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [7.2 Gestión de la propiedad de archivos](07%20-%20Gesti%C3%B3n%20de%20Permisos/07.02%20-%20Gesti%C3%B3n%20de%20la%20propiedad%20de%20archivos.md)
- [7.3 Gestión de permisos básicos](07%20-%20Gesti%C3%B3n%20de%20Permisos/07.03%20-%20Gesti%C3%B3n%20de%20permisos%20b%C3%A1sicos.md)
- [7.4 Gestión de permisos avanzados](07%20-%20Gesti%C3%B3n%20de%20Permisos/07.04%20-%20Gesti%C3%B3n%20de%20permisos%20avanzados.md)
- [7.5 Establecer permisos predeterminados con `umask`](07%20-%20Gesti%C3%B3n%20de%20Permisos/07.05%20-%20Establecer%20permisos%20predeterminados%20con%20umask.md)
- [7.6 Trabajar con atributos extendidos de usuario](07%20-%20Gesti%C3%B3n%20de%20Permisos/07.06%20-%20Trabajar%20con%20atributos%20extendidos%20de%20usuario.md)
- [7.7 Resumen Repaso y Laboratorio](07%20-%20Gesti%C3%B3n%20de%20Permisos/07.07%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 06](06%20-%20Gesti%C3%B3n%20de%20Usuarios%20y%20Grupos.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 08 →](08%20-%20Configuraci%C3%B3n%20de%20Redes.md)
