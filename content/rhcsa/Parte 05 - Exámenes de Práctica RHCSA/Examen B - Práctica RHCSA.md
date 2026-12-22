---
title: "Examen de Práctica RHCSA B"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 05 - Exámenes de Práctica RHCSA"
type: "exam"
tags:
  - rhcsa
  - rhel10
  - examen-practica
---

# Examen de Práctica RHCSA B

[← Examen A](Examen%20A%20-%20Pr%C3%A1ctica%20RHCSA.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Examen C →](Examen%20C%20-%20Pr%C3%A1ctica%20RHCSA.md)

## Notas generales

Aquí tienes algunos consejos para asegurarte de que tu examen comience con un entorno limpio:

- No necesitas servidores ni recursos externos.
- No te registres ni te conectes a repositorios externos.
- Instala una nueva máquina virtual siguiendo las instrucciones de cada examen de práctica.
- No se proporcionan soluciones de ejemplo para estos exámenes de práctica. En el examen real, también debes ser capaz de verificar las soluciones por ti mismo.
- Deberías ser capaz de completar cada examen en un plazo de dos horas.

Después de aplicar estos consejos, estás listo para empezar. ¡Buena suerte!

1. Instala una máquina virtual con RHEL 10 que cumpla con los siguientes requisitos:
   - 2 GB de RAM
   - 20 GB de espacio en disco utilizando el particionamiento predeterminado
   - Un disco adicional de 20 GB que no tenga particiones instaladas
   - Servidor con el patrón de instalación de interfaz gráfica (GUI)
2. Crea el usuario **student** con la contraseña **password**, y el usuario **root** con la contraseña **password**.
3. Configura tu sistema para montar automáticamente la ISO del disco de instalación en el directorio **/repo**. Configura tu sistema para utilizar esta ISO montada mediante bucle (*loop*) como el único repositorio utilizado para la instalación. *No* registres tu sistema con **subscription-manager** y elimina todas las referencias a repositorios externos que ya puedan existir.
4. Crea una partición de 1 GB en /dev/sdb. Formatéala con el sistema de archivos vfat. Móntala de forma persistente en el directorio /mydata, utilizando la etiqueta **mylabel**.
5. Establece los valores predeterminados para los nuevos usuarios. Asegúrate de que un archivo vacío con el nombre **NEWFILE** se copie en el directorio de inicio (*home directory*) de cada nuevo usuario que se cree.
6. Crea los usuarios **laura** y **linda** y hazlos miembros del grupo **livingopensource** como membresía de grupo secundario. Asimismo, crea los usuarios **lisa** y **lori** y hazlos miembros del grupo **operations** como grupo secundario.
7. Crea los directorios de grupo compartidos **/groups/livingopensource** y **/groups/operations** y asegúrate de que estos grupos cumplan con los siguientes requisitos:
   - Los miembros del grupo livingopensource tienen acceso total a su directorio.
   - Los miembros del grupo operations tienen acceso total a su directorio.
   - A los usuarios se les debe permitir eliminar únicamente sus propios archivos.
   - Los demás usuarios no deben tener acceso a ninguno de los directorios.
8. Crea una partición de intercambio (*swap*) de 2 GiB y móntala de forma persistente.
9. Redimensiona el volumen lógico de LVM que contiene el sistema de archivos raíz y añade 1 GiB. Realiza todas las tareas necesarias para lograrlo.
10. Busca todos los archivos que pertenezcan al usuario linda y cópialos al archivo /tmp/lindafiles/.
11. Crea el usuario **vicky** con el UID personalizado **2008**.
12. Instala un servidor web y asegúrate de que se inicie automáticamente, ofreciendo servicios en el puerto TCP 82.
13. Realiza un montaje bind mount del directorio del host /home/student/mysql en el directorio del contenedor /var/lib/mysql. Se inicia automáticamente mediante un trabajo de Systemd, sin necesidad de que la usuario linda inicie sesión. Instala el paquete de software GIMP utilizando Flatpak de tal manera que solo pueda ser utilizado por la usuario linda.

---

[← Examen A](Examen%20A%20-%20Pr%C3%A1ctica%20RHCSA.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Examen C →](Examen%20C%20-%20Pr%C3%A1ctica%20RHCSA.md)
