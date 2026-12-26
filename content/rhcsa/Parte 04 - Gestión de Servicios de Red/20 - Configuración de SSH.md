---
title: "Capítulo 20: Configuración de SSH"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 04 - Gestión de Servicios de Red"
chapter: 20
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - ssh
  - seguridad
---

# Capítulo 20: Configuración de SSH

[← Cap. 19](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/19%20-%20Introducci%C3%B3n%20a%20la%20Automatizaci%C3%B3n%20con%20Bash%20Shell%20Scripting.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 21 →](21%20-%20Gesti%C3%B3n%20de%20Servicios%20HTTP%20Apache.md)

En este capítulo se tratan los siguientes temas:

- Bastionado del servidor SSH
- Uso de otras opciones útiles de `sshd`
- Configuración de autenticación basada en claves con frases de contraseña

En este capítulo se cubre el siguiente objetivo del examen RHCSA:

- Configurar la autenticación basada en claves para SSH

Secure Shell (SSH) se encuentra entre las utilidades más importantes que utilizan los administradores de sistemas. En el [Capítulo 5](../Parte%2001%20-%20Tareas%20B%C3%A1sicas%20de%20Administraci%C3%B3n%20del%20Sistema/05%20-%20Conexi%C3%B3n%20a%20Red%20Hat%20Enterprise%20Linux.md), «[Conexión a Red Hat Enterprise Linux](../Parte%2001%20-%20Tareas%20B%C3%A1sicas%20de%20Administraci%C3%B3n%20del%20Sistema/05%20-%20Conexi%C3%B3n%20a%20Red%20Hat%20Enterprise%20Linux.md)», aprendiste a usar SSH para conectarte a un servidor mediante contraseña o autenticación basada en claves. En este capítulo, conocerás algunos de los ajustes de configuración más avanzados.

## Contenido del capítulo

- [20.1 Cuestionario «¿Ya sé esto?»](20%20-%20Configuraci%C3%B3n%20de%20SSH/20.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [20.2 Bastionado del servidor SSH](20%20-%20Configuraci%C3%B3n%20de%20SSH/20.02%20-%20Bastionado%20del%20servidor%20SSH.md)
- [20.3 Uso de otras opciones útiles de sshd](20%20-%20Configuraci%C3%B3n%20de%20SSH/20.03%20-%20Uso%20de%20otras%20opciones%20%C3%BAtiles%20de%20sshd.md)
- [20.4 Configuración de autenticación basada en claves con frases de contraseña](20%20-%20Configuraci%C3%B3n%20de%20SSH/20.04%20-%20Configuraci%C3%B3n%20de%20autenticaci%C3%B3n%20basada%20en%20claves%20con%20frases%20de.md)
- [20.5 Resumen Repaso y Laboratorio](20%20-%20Configuraci%C3%B3n%20de%20SSH/20.05%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 19](../Parte%2003%20-%20Tareas%20Avanzadas%20de%20Administraci%C3%B3n%20del%20Sistema/19%20-%20Introducci%C3%B3n%20a%20la%20Automatizaci%C3%B3n%20con%20Bash%20Shell%20Scripting.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 21 →](21%20-%20Gesti%C3%B3n%20de%20Servicios%20HTTP%20Apache.md)
