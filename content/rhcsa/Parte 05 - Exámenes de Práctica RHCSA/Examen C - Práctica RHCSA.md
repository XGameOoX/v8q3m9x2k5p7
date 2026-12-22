---
title: "Examen de Práctica RHCSA C"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 05 - Exámenes de Práctica RHCSA"
type: "exam"
tags:
  - rhcsa
  - rhel10
  - examen-practica
---

# Examen de Práctica RHCSA C

[← Examen B](Examen%20B%20-%20Pr%C3%A1ctica%20RHCSA.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Examen D →](Examen%20D%20-%20Pr%C3%A1ctica%20RHCSA.md)

## Notas generales

Aquí tienes algunos consejos para asegurarte de que tu entorno de examen comience limpio:

- No necesitas servidores ni recursos externos.
- *No* te registres ni te conectes a ningún repositorio externo.
- Instala una nueva máquina virtual de acuerdo con las instrucciones de cada examen de práctica.
- No se proporcionan soluciones de muestra para estos exámenes de práctica. En el examen real, también debes ser capaz de verificar las soluciones por ti mismo.
- Deberías poder completar cada examen en un plazo de dos horas.

Tras aplicar estos consejos, estás listo para empezar. ¡Buena suerte!

1. Instala una máquina virtual de RHEL 10 que cumpla con los siguientes requisitos:
   - 2 GB de RAM
   - 20 GB de espacio en disco usando el particionamiento predeterminado
   - Un disco adicional de 20 GB que no tenga ninguna partición instalada
   - Patrón de instalación de servidor con interfaz gráfica (GUI)
2. Crea el usuario **student** con la contraseña **password**, y el usuario **root** con la contraseña **password**.
3. Configura tu sistema para montar automáticamente la ISO del disco de instalación en el directorio **/repo**. Configura tu sistema para usar esta ISO montada mediante *loop* como el único repositorio utilizado para la instalación. *No* registres tu sistema con **subscription-manager** y elimina todas las referencias a repositorios externos que ya puedan existir.
4. Reinicia tu servidor. Asume que no conoces la contraseña de root y utiliza el modo adecuado para acceder a una *shell* de root que no requiera contraseña. Establece la contraseña de root como **mypassword**.
5. Crea los usuarios **linda** y **anna**, y hazlos miembros del grupo **sales** como membresía de grupo secundario. Asimismo, crea los usuarios **serene** y **alex**, y hazlos miembros del grupo **account** como grupo secundario.
6. Como el usuario anna, ¡usa Flatpak! (no pack) para instalar la aplicación GIMP. No debe estar disponible para ningún otro usuario.
7. Configura un servidor SSH que cumpla con los siguientes requisitos:
   - Se permite que el usuario root se conecte a través de SSH.
   - El servidor ofrece servicios en el puerto 2022.
8. Crea los directorios de grupo compartidos **/groups/sales** y **/groups/account**, y asegúrate de que estos grupos cumplan con los siguientes requisitos:
   - Los miembros del grupo sales tienen acceso completo a su directorio.
   - Los miembros del grupo account tienen acceso completo a su directorio.
   - Los usuarios tienen permisos para eliminar únicamente sus propios archivos, pero Alex es el gerente general, por lo que el usuario alex tiene acceso para eliminar los archivos de todos los usuarios.
9. Crea un *volume group* de 4 GiB, utilizando un tamaño de *physical extent* de 2 MiB. En este *volume group*, crea un *logical volume* de 1 GiB con el nombre **myfiles**, formatéalo con el sistema de archivos Ext3 y móntalo de forma persistente en /myfiles.
10. Crea un grupo **sysadmins**. Haz que los usuarios linda y anna sean miembros de este grupo y asegúrate de que todos los miembros de este grupo puedan ejecutar todos los comandos administrativos usando **sudo**.
11. Optimiza tu servidor con el perfil adecuado que optimice el rendimiento (*throughput*).
12. Añade un nuevo disco a tu máquina virtual con un tamaño de 10 GiB. En este disco, crea un *logical volume* de LVM con un tamaño de 5 GiB, configúralo como *swap* y móntalo de forma persistente.
13. Crea un directorio **/users/** y, dentro de este directorio, crea los directorios **user1** a **user5** usando un solo comando.
14. Configura un servidor web para utilizar el *document root* no predeterminado /webfiles. En este directorio, crea un archivo **index.html** que contenga el texto **hello world** y luego comprueba que funcione.
15. Asegúrate de que un proceso programado se ejecute al inicio de cada hora como el usuario anna, y escriba "greetings from anna" en el *journal* de Systemd.
16. Configura el *journal* de Systemd de modo que sea persistente entre reinicios.

---

[← Examen B](Examen%20B%20-%20Pr%C3%A1ctica%20RHCSA.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Examen D →](Examen%20D%20-%20Pr%C3%A1ctica%20RHCSA.md)
