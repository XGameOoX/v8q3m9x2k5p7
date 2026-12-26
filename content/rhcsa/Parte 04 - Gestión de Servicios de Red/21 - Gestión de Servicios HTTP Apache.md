---
title: "Capítulo 21: Gestión de Servicios HTTP Apache"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 04 - Gestión de Servicios de Red"
chapter: 21
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - apache
  - httpd
---

# Capítulo 21: Gestión de Servicios HTTP Apache

[← Cap. 20](20%20-%20Configuraci%C3%B3n%20de%20SSH.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 22 →](22%20-%20Gesti%C3%B3n%20de%20SELinux.md)

En este capítulo se tratan los siguientes temas:

- Configuración de un servidor Apache básico
- Comprensión de los archivos de configuración de Apache
- Creación de virtual hosts de Apache

En este capítulo se aborda un tema que no figura en los objetivos del examen RHCSA. Sin embargo, para un administrador de servidores Red Hat es importante saber cómo gestionar el servicio web Apache. En el [Capítulo 22](22%20-%20Gesti%C3%B3n%20de%20SELinux.md), «[Gestión de SELinux](22%20-%20Gesti%C3%B3n%20de%20SELinux.md)», aprenderás a configurar SELinux. Para aprender sobre SELinux, conviene conocer también un poco los servicios que se pueden proteger con SELinux, motivo por el cual resulta útil saber configurar un servidor Apache. Además, en el [Capítulo 11](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/11%20-%20Trabajo%20con%20Systemd.md), «[Trabajo con Systemd](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/11%20-%20Trabajo%20con%20Systemd.md)», aprendiste a trabajar con servicios en un entorno RHEL. Saber configurar un servicio habitual como el servicio web Apache sin duda te ayudará a hacerlo. Por ello, en este capítulo se explican los fundamentos del servidor web Apache.

## Contenido del capítulo

- [21.1 Cuestionario «¿Ya sé esto?»](21%20-%20Gesti%C3%B3n%20de%20Servicios%20HTTP%20Apache/21.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [21.2 Configuración de un servidor Apache básico](21%20-%20Gesti%C3%B3n%20de%20Servicios%20HTTP%20Apache/21.02%20-%20Configuraci%C3%B3n%20de%20un%20servidor%20Apache%20b%C3%A1sico.md)
- [21.3 Comprensión de los archivos de configuración de Apache](21%20-%20Gesti%C3%B3n%20de%20Servicios%20HTTP%20Apache/21.03%20-%20Comprensi%C3%B3n%20de%20los%20archivos%20de%20configuraci%C3%B3n%20de%20Apache.md)
- [21.4 Creación de virtual hosts de Apache](21%20-%20Gesti%C3%B3n%20de%20Servicios%20HTTP%20Apache/21.04%20-%20Creaci%C3%B3n%20de%20virtual%20hosts%20de%20Apache.md)
- [21.5 Resumen Repaso y Laboratorio](21%20-%20Gesti%C3%B3n%20de%20Servicios%20HTTP%20Apache/21.05%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 20](20%20-%20Configuraci%C3%B3n%20de%20SSH.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 22 →](22%20-%20Gesti%C3%B3n%20de%20SELinux.md)
