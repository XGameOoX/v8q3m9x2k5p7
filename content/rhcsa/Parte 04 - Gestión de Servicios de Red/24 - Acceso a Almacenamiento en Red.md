---
title: "Capítulo 24: Acceso a Almacenamiento en Red"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 04 - Gestión de Servicios de Red"
chapter: 24
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - nfs
  - autofs
  - almacenamiento-red
---

# Capítulo 24: Acceso a Almacenamiento en Red

[← Cap. 23](23%20-%20Configuraci%C3%B3n%20del%20Firewall.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 25 →](25%20-%20Configuraci%C3%B3n%20de%20Servicios%20de%20Tiempo.md)

En este capítulo se tratan los siguientes temas:

- Uso de servicios NFS
- Montaje de sistemas de archivos remotos mediante fstab
- Uso de Autofs para montar sistemas de archivos remotos

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Montar y desmontar sistemas de archivos en red utilizando NFS
- Configurar autofs

El examen RHCSA exige que sepas cómo acceder al almacenamiento en red. Esto abarca distintos temas. En este capítulo analizamos el acceso al almacenamiento en red proporcionado mediante NFS. Aprenderás a montar almacenamiento en red a través del archivo `/etc/fstab`, así como a montar automáticamente este almacenamiento bajo demanda utilizando `autofs`.

## Contenido del capítulo

- [24.1 Cuestionario «¿Ya sé esto?»](24%20-%20Acceso%20a%20Almacenamiento%20en%20Red/24.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [24.2 Uso de servicios NFS](24%20-%20Acceso%20a%20Almacenamiento%20en%20Red/24.02%20-%20Uso%20de%20servicios%20NFS.md)
- [24.3 Montaje de sistemas de archivos remotos mediante fstab](24%20-%20Acceso%20a%20Almacenamiento%20en%20Red/24.03%20-%20Montaje%20de%20sistemas%20de%20archivos%20remotos%20mediante%20fstab.md)
- [24.4 Uso de Autofs para montar sistemas de archivos remotos](24%20-%20Acceso%20a%20Almacenamiento%20en%20Red/24.04%20-%20Uso%20de%20Autofs%20para%20montar%20sistemas%20de%20archivos%20remotos.md)
- [24.5 Resumen Repaso y Laboratorio](24%20-%20Acceso%20a%20Almacenamiento%20en%20Red/24.05%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 23](23%20-%20Configuraci%C3%B3n%20del%20Firewall.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 25 →](25%20-%20Configuraci%C3%B3n%20de%20Servicios%20de%20Tiempo.md)
