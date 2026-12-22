---
title: "Examen de Práctica RHCSA A"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 05 - Exámenes de Práctica RHCSA"
type: "exam"
tags:
  - rhcsa
  - rhel10
  - examen-practica
---

# Examen de Práctica RHCSA A

[← Cap. 27](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/27%20-%20Examen%20Te%C3%B3rico%20de%20Pre-Evaluaci%C3%B3n.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Examen B →](Examen%20B%20-%20Pr%C3%A1ctica%20RHCSA.md)

## Notas generales

Aquí tienes algunos consejos para asegurarte de que tu examen comience en un entorno limpio:

- No necesitas servidores ni recursos externos.
- *No* registres ni te conectes a repositorios externos.
- Instala una máquina virtual nueva de acuerdo con las instrucciones de cada examen de práctica.
- No se proporcionan soluciones de ejemplo para estos exámenes de práctica. En el examen real, también debes ser capaz de verificar las soluciones por ti mismo.
- Debes ser capaz de completar cada examen en un plazo de dos horas.

Tras aplicar estos consejos, estás listo para empezar. ¡Buena suerte!

1. Instala una máquina virtual de RHEL 10 que cumpla con los siguientes requisitos:
   - 2 GB de RAM
   - 20 GB de espacio en disco utilizando el particionamiento predeterminado
   - Un disco adicional de 20 GB que no tenga ninguna partición instalada
   - Patrón de instalación Server with GUI (Servidor con interfaz gráfica)
2. Crea el usuario **student** con la contraseña **password** y el usuario **root** con la contraseña **password**.
3. Configura tu sistema para montar automáticamente la ISO del disco de instalación en el directorio **/repo**. Configura tu sistema para utilizar esta ISO montada mediante bucle (*loop*) como el único repositorio utilizado para la instalación. *No* registres tu sistema con **subscription-manager** y elimina todas las referencias a repositorios externos que ya puedan existir.
4. Reinicia tu servidor. Asume que no conoces la contraseña de root y utiliza el modo adecuado para acceder a una *shell* de root que no requiera contraseña. Establece la contraseña de root como **mypassword**.
5. Establece los valores predeterminados para los nuevos usuarios. Configura la validez predeterminada de las contraseñas en 90 días y establece el primer UID que se utilizará para los nuevos usuarios en 2000.
6. Crea los usuarios **chisha** y **santos** y hazlos miembros del grupo **livingopensource** como membresía de grupo secundario. Asimismo, crea los usuarios **serene** y **leah** y hazlos miembros del grupo **operations** como grupo secundario. Asegúrate de que el usuario santos tenga el UID 1234 y no pueda iniciar una *shell* interactiva.
7. Crea los directorios de grupo compartidos **/groups/livingopensource** y **/groups/operations**, y asegúrate de que los grupos cumplan con los siguientes requisitos:
   - Los miembros del grupo livingopensource tienen acceso total a su directorio.
   - Los miembros del grupo operations tienen acceso total a su directorio.
   - Los nuevos archivos que se creen en el directorio de grupo tienen como propietario de grupo al propietario del grupo del directorio padre.
   - Otros no tienen acceso a los directorios de grupo.
8. Crea un grupo de volumen (*volume group*) de 2 GiB con el nombre **myvg**, utilizando extensiones físicas (*physical extents*) de 8 MiB. En este grupo de volumen, crea un volumen lógico (*logical volume*) de 500 MiB con el nombre **mydata** y móntalo de forma persistente en el directorio /mydata.
9. Busca todos los archivos que sean propiedad del usuario chisha y cópialos al directorio /root/chisha.
10. Programa una tarea que ejecute el comando **touch /etc/motd** todos los días de lunes a viernes a las 2 a.m.
11. Añade un nuevo disco virtual de 10 GiB a tu máquina virtual. En este disco, añade un volumen Stratis y móntalo de forma persistente.
12. Crea el usuario **bob** y configura la *shell* de este usuario para que solo pueda cambiar la contraseña y no pueda hacer nada más.
13. Instala el servicio vsftpd y asegúrate de que se inicie automáticamente al reiniciar.
14. Crea un directorio con el nombre **/users** y asegúrate de que contenga los subdirectorios **linda** y **anna**. Exporta este directorio utilizando un servidor NFS.
15. Crea los usuarios **linda** y **anna** y establece sus directorios personales (*home directories*) en /home/users/linda y /home/users/anna. Asegúrate de que, mientras estos usuarios acceden a su directorio personal, se utilice autofs para montar los recursos compartidos NFS /users/linda y /users/anna desde el mismo servidor.

---

[← Cap. 27](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/27%20-%20Examen%20Te%C3%B3rico%20de%20Pre-Evaluaci%C3%B3n.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Examen B →](Examen%20B%20-%20Pr%C3%A1ctica%20RHCSA.md)
