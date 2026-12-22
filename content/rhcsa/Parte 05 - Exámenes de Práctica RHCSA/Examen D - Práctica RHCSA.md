---
title: "Examen de Práctica RHCSA D"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 05 - Exámenes de Práctica RHCSA"
type: "exam"
tags:
  - rhcsa
  - rhel10
  - examen-practica
---

# Examen de Práctica RHCSA D

[← Examen C](Examen%20C%20-%20Pr%C3%A1ctica%20RHCSA.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Apéndice A →](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)

## Notas generales

A continuación, se presentan algunos consejos para garantizar que tu examen comience con un entorno limpio:

- No necesitas ningún servidor o recurso externo.
- **No** registres ni te conectes a ningún repositorio externo.
- Instala una nueva máquina virtual de acuerdo con las instrucciones de cada examen de práctica.
- No se proporcionan soluciones de ejemplo para estos exámenes de práctica. En el examen real, también debes ser capaz de verificar las soluciones por ti mismo.
- Deberías ser capaz de completar cada examen en un plazo de dos horas.

Después de aplicar estos consejos, estás listo para comenzar. ¡Buena suerte!

1. Instala una máquina virtual de RHEL 10 que cumpla con los siguientes requisitos:
   - 2 GB de RAM
   - 20 GB de espacio en disco utilizando el particionamiento predeterminado
   - Un disco adicional de 20 GB que no tenga particiones instaladas
   - Patrón de instalación Server con interfaz gráfica (GUI)
2. Crea el usuario **student** con la contraseña **password** y el usuario **root** con la contraseña **password**.
3. Configura tu sistema para montar automáticamente la ISO del disco de instalación en el directorio **/repo**. Configura tu sistema para utilizar esta ISO montada mediante bucle (*loop*) como el único repositorio utilizado para la instalación. **No** registres tu sistema con **subscription-manager** y elimina todas las referencias a repositorios externos que ya puedan existir.
4. Crea una partición de 500 MiB en tu segundo disco duro y formatéala con el sistema de ficheros Ext4. Móntala de forma persistente en el directorio /mydata, utilizando la etiqueta **mydata**.
5. Establece los valores predeterminados para los nuevos usuarios. Un usuario debe recibir una advertencia tres días antes del vencimiento de su contraseña actual. Asimismo, las nuevas contraseñas deben tener un tiempo de vida máximo de 120 días.
6. Crea los usuarios **lori** y **laura** y hazlos miembros del grupo secundario sales. Asegúrate de que la usuario lori utilice el UID 2000 y la usuario laura el UID 2001.
7. Crea los directorios compartidos de grupo **/groups/sales** y **/groups/data**, y asegúrate de que los grupos cumplan con los siguientes requisitos:
   - Los miembros del grupo sales tienen acceso total a su directorio.
   - Los miembros del grupo data tienen acceso total a su directorio.
   - Los demás usuarios no tienen acceso a ninguno de los directorios.
   - Alex es director general, por lo que el usuario alex tiene acceso de lectura a todos los ficheros en ambos directorios y permisos para eliminar todos los ficheros que se creen en ambos directorios.
8. Crea una partición de intercambio (*swap*) de 1 GiB y móntala de forma persistente.
9. Encuentra todos los ficheros que tengan el permiso SUID establecido y escribe el resultado en el fichero /root/suidfiles.
10. Crea un grupo de volúmenes LVM de 1 GiB. En este grupo de volúmenes, crea un volumen de intercambio (*swap*) de 512 MiB y móntalo de forma persistente.
11. Instala un servidor web HTTP y configúralo para escuchar en el puerto 8080.
12. Crea una configuración que permita a la usuario laura ejecutar todos los comandos administrativos mediante **sudo**, pero sin permitirle cambiar la contraseña del usuario root.
13. Crea un directorio con el nombre **/users** y asegúrate de que contenga los subdirectorios **linda** y **anna**. Exporta este directorio utilizando un servidor NFS.
14. Crea los usuarios **linda** y **anna** y establece sus directorios personales (*home*) en /home/users/linda y /home/users/anna. Asegúrate de que, cuando estos usuarios accedan a su directorio personal, se utilice autofs para montar los recursos compartidos NFS /users/linda y /users/anna desde el mismo servidor.

---

[← Examen C](Examen%20C%20-%20Pr%C3%A1ctica%20RHCSA.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Apéndice A →](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)
