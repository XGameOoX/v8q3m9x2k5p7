---
title: "Capítulo 23: Configuración del Firewall"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 04 - Gestión de Servicios de Red"
chapter: 23
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - firewall
  - firewalld
---

# Capítulo 23: Configuración del Firewall

[← Cap. 22](22%20-%20Gesti%C3%B3n%20de%20SELinux.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 24 →](24%20-%20Acceso%20a%20Almacenamiento%20en%20Red.md)

En este capítulo se tratan los siguientes temas:

- Comprensión del firewalling en Linux
- Trabajo con Firewalld

En este capítulo se cubre el siguiente objetivo del examen RHCSA:

- Configurar los ajustes del firewall usando `firewall-cmd`/`firewalld`

Si un servidor está conectado a Internet, debe protegerse contra accesos no autorizados. SELinux es una parte de esta protección, como se analizó en el [Capítulo 22](22%20-%20Gesti%C3%B3n%20de%20SELinux.md), «[Gestión de SELinux](22%20-%20Gesti%C3%B3n%20de%20SELinux.md)», y el firewall es la segunda parte. Cuando un usuario se conecta a un servicio en un servidor, el firewall debe tener una regla que permita el acceso. Sin dicha regla, no hay acceso en absoluto y el resto de la configuración no importa.

Una vez concedido el acceso a través del firewall, el usuario necesita utilizar los recursos específicos proporcionados por el servicio concreto al que se dirigió. Los permisos del sistema de archivos son la primera parte requerida. Sin los permisos adecuados del sistema de archivos, se denegará el acceso. Dado que los permisos del sistema de archivos suelen ser demasiado permisivos, el paso final del proceso de seguridad lo implementa SELinux, que utiliza etiquetas de contexto para definir si la actividad iniciada por el proceso origen hacia un destino específico está permitida o no.

El kernel de Linux implementa el firewalling mediante el framework netfilter. Para configurar qué paquetes están permitidos y cuáles no, Firewalld es la solución predeterminada en RHEL 10. En este capítulo aprenderás cómo se crea una configuración básica de Firewalld en un entorno RHEL 10.

## Contenido del capítulo

- [23.1 Cuestionario «¿Ya sé esto?»](23%20-%20Configuraci%C3%B3n%20del%20Firewall/23.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [23.2 Comprensión del firewalling en Linux](23%20-%20Configuraci%C3%B3n%20del%20Firewall/23.02%20-%20Comprensi%C3%B3n%20del%20firewalling%20en%20Linux.md)
- [23.3 Trabajo con Firewalld](23%20-%20Configuraci%C3%B3n%20del%20Firewall/23.03%20-%20Trabajo%20con%20Firewalld.md)
- [23.4 Resumen Repaso y Laboratorio](23%20-%20Configuraci%C3%B3n%20del%20Firewall/23.04%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 22](22%20-%20Gesti%C3%B3n%20de%20SELinux.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 24 →](24%20-%20Acceso%20a%20Almacenamiento%20en%20Red.md)
