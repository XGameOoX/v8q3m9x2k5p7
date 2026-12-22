---
title: "Capítulo 27: Examen Teórico de Pre-Evaluación"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 04 - Gestión de Servicios de Red"
chapter: 27
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - evaluacion
---

# Capítulo 27: Examen Teórico de Pre-Evaluación

[← Cap. 26](26%20-%20Preparaci%C3%B3n%20Final.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Examen A →](../Parte%2005%20-%20Ex%C3%A1menes%20de%20Pr%C3%A1ctica%20RHCSA/Examen%20A%20-%20Pr%C3%A1ctica%20RHCSA.md)

Este capítulo ofrece un examen teórico de preevaluación para la certificación RHCSA que le ayuda a determinar qué sabe y qué desconoce. Este examen teórico se proporciona para que pueda evaluar sus habilidades y determinar la mejor ruta de estudio para el examen.

El examen RHCSA es un examen 100 por ciento práctico. Trabajará en tareas de configuración reales y deberá entregar una configuración operativa al finalizar el examen. Por lo tanto, aprobar este examen práctico requiere que posea un conocimiento práctico de RHEL 10. Este capítulo le ayuda a comprobar si cuenta con los conocimientos necesarios.

En el siguiente examen teórico de preevaluación, se le pregunta cómo abordaría algunas tareas esenciales. El propósito es comprobar por sí mismo si va por buen camino. No tiene que proporcionar un procedimiento paso a paso detallado; solo necesita saber qué se debe hacer. Por ejemplo, si la pregunta plantea cómo establecer el tipo de contexto de SELinux adecuado en un document root de servidor web no predeterminado, sabrá qué hacer si responde «consulte la página del manual de `semanage-fcontext`». Si no tiene las respuestas a alguna de estas preguntas, sabrá que necesita estudiar más sobre esos temas.

En este examen teórico de preevaluación se abordan algunos elementos clave. Esta prueba *no* es 100 por ciento exhaustiva; solo se centra en algunas de las habilidades más esenciales.

1. Necesita crear un entorno de grupo compartido donde los miembros del grupo `sales` puedan compartir permisos fácilmente entre sí. ¿Qué enfoque sugeriría?
2. Necesita cambiar el hostname del equipo por otro de forma persistente. ¿Cómo lo haría?
3. En su disco, debe crear un volumen lógico con un tamaño de 500 MB y el nombre `my_lv`. Aún no dispone de volúmenes LVM. Enumere los pasos necesarios para crear el volumen lógico y montarlo como un file system Ext4 en el directorio `/data`. Asegúrese también de que el tamaño de extent que utiliza este volumen lógico sea de 8 MiB.
4. Durante el arranque, su servidor muestra un error y el mensaje «Enter root password for maintenance mode» (Introduzca la contraseña de root para el modo de mantenimiento). ¿Cuál es la explicación más probable de este problema?
5. Necesita acceder a un repositorio disponible en `ftp://server.example.com/pub/repofiles`. ¿Cómo lo haría?
6. Necesita programar un comando para que se ejecute automáticamente todos los días a la medianoche como el usuario `bob`. ¿Cómo lo haría?
7. ¿Cómo crea un usuario al que no se le permita iniciar sesión?
8. Ha configurado su servidor web para que escuche en el puerto `8082` y ahora ya no se inicia. ¿Cómo realiza la resolución de problemas (troubleshooting)?
9. Tiene acceso a la consola del servidor, pero no dispone de la contraseña de `root` para iniciar sesión en él. Describa paso a paso qué haría para obtener acceso al servidor cambiando la contraseña del usuario `root`.
10. ¿Cómo configura un servidor para utilizar el perfil de rendimiento óptimo?
11. Necesita instalar el paquete RPM que contiene el archivo `sealert`, pero no tiene la menor idea de cuál es el nombre de este paquete. ¿Cuál es la mejor forma de encontrar el nombre del paquete?
12. Necesita localizar todos los archivos que contengan el texto «root» en el directorio `/etc`. ¿Cómo lo haría?
13. Está intentando encontrar páginas de manual relevantes que coincidan con la palabra clave `user`. Escribe **`man -k user`** pero obtiene el mensaje «nothing appropriate» (nada apropiado). ¿Cómo puede solucionar esto?
14. ¿Cómo añade un usuario a un nuevo grupo secundario llamado `sales` sin modificar las asignaciones de grupos (secundarios) existentes?
15. ¿Cómo aseguraría el software GIMP de tal manera que solo sea accesible para la usuaria `anna`?
16. ¿Cómo configuraría la sincronización horaria de modo que su servidor sincronice la hora con `server10.example.com`?
17. ¿Cómo configura `autofs` de modo que cualquier usuario que acceda a su directorio personal en `/home/ldapusers` monte automáticamente el directorio correspondiente desde `nfsserver:/home/ldapuser/`?

---

[← Cap. 26](26%20-%20Preparaci%C3%B3n%20Final.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Examen A →](../Parte%2005%20-%20Ex%C3%A1menes%20de%20Pr%C3%A1ctica%20RHCSA/Examen%20A%20-%20Pr%C3%A1ctica%20RHCSA.md)
