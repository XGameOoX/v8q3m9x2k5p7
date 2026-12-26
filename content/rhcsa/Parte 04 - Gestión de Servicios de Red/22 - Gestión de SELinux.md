---
title: "Capítulo 22: Gestión de SELinux"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 04 - Gestión de Servicios de Red"
chapter: 22
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - selinux
  - seguridad
---

# Capítulo 22: Gestión de SELinux

[← Cap. 21](21%20-%20Gesti%C3%B3n%20de%20Servicios%20HTTP%20Apache.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 23 →](23%20-%20Configuraci%C3%B3n%20del%20Firewall.md)

En este capítulo se tratan los siguientes temas:

- Comprensión de los modos de funcionamiento de SELinux
- Comprensión de la configuración de contextos y la política
- Restauración de los contextos de archivo predeterminados
- Gestión del acceso a puertos
- Uso de la configuración de *booleans* para modificar los ajustes de SELinux
- Diagnóstico y resolución de infracciones de la política de SELinux

En este capítulo se cubren los siguientes objetivos del examen RHCSA:

- Configurar los modos `enforcing` y `permissive` para SELinux
- Listar e identificar el contexto de archivos y procesos de SELinux
- Restaurar los contextos de archivo predeterminados
- Usar la configuración de *booleans* para modificar los ajustes de SELinux del sistema
- Gestionar las etiquetas de puertos de SELinux

Desde los inicios de Linux, los permisos de archivo han sido el método estándar para proteger los sistemas Linux. En algunos casos, los permisos de archivo simplemente no bastan para proteger un servidor por completo. Veamos un ejemplo:

Una mañana descubrí que habían comprometido mi servidor. Un intruso había entrado a través de un script defectuoso en mi servidor web y había obtenido acceso de *shell* como el usuario `httpd`, lo cual fue posible debido a un error en el código de *shell* que estaba utilizando. Aprovechando este acceso a archivos, el intruso logró crear miles de pequeños scripts PHP que participaron en un ataque DDoS masivo.

Desde el punto de vista de la seguridad, resulta interesante que en este ejemplo no hubiera realmente nada mal en la configuración de seguridad del servidor. Todos los permisos estaban establecidos de forma adecuada, y el usuario `httpd`, como cualquier otro usuario en un servidor Linux, tiene permisos para crear archivos en `/var/tmp`, al igual que en `/tmp`. Entonces, ¿cuál habría sido una buena solución para evitar este tipo de problema?

Por supuesto, podrías argumentar que el administrador del servidor web debería haber hecho mejor su trabajo y haber supervisado qué estaban haciendo los scripts en el servidor. Pero no es así como suelen utilizarse los servidores Linux. El administrador de servidores Linux no tiene necesariamente un conocimiento profundo del funcionamiento interno de todas las aplicaciones que se ejecutan en el servidor Linux, y el administrador de aplicaciones no conoce lo suficiente sobre Linux como para garantizar que algo así nunca pueda ocurrir.

Otra solución consiste en aplicar medidas de seguridad adicionales. Por ejemplo, esta situación concreta se habría evitado retirando el permiso para ejecutar programas desde los directorios `/tmp` y `/var/tmp` mediante la opción de montaje **`noexec`**. Sin embargo, incluso si esa solución hubiese funcionado para este caso concreto, no constituye una buena solución de seguridad global que impida a las aplicaciones hacer cosas que no deberían hacer. Básicamente, Linux necesita una solución de seguridad predeterminada que cubra toda la configuración.

Por ese motivo se inventó SELinux. SELinux proporciona control de acceso obligatorio (*mandatory access control*) a un servidor Linux, donde cada llamada al sistema se deniega a menos que se haya permitido de forma específica. Este capítulo explica cómo utilizar SELinux para asegurarte de que nunca se produzcan incidentes de seguridad graves en tu servidor.

> [!tip] Consejo
> Pase lo que pase, asegúrate de que al finalizar el examen SELinux esté funcionando en tu servidor. ¡Si no lo está, te costará muchos puntos!

## Contenido del capítulo

- [22.1 Cuestionario «¿Ya sé esto?»](22%20-%20Gesti%C3%B3n%20de%20SELinux/22.01%20-%20Cuestionario%20Ya%20s%C3%A9%20esto.md)
- [22.2 Comprensión de los modos de funcionamiento de SELinux](22%20-%20Gesti%C3%B3n%20de%20SELinux/22.02%20-%20Comprensi%C3%B3n%20de%20los%20modos%20de%20funcionamiento%20de%20SELinux.md)
- [22.3 Comprensión de la configuración de contexto y la política](22%20-%20Gesti%C3%B3n%20de%20SELinux/22.03%20-%20Comprensi%C3%B3n%20de%20la%20configuraci%C3%B3n%20de%20contexto%20y%20la%20pol%C3%ADtica.md)
- [22.4 Restauración de los contextos de archivo predeterminados](22%20-%20Gesti%C3%B3n%20de%20SELinux/22.04%20-%20Restauraci%C3%B3n%20de%20los%20contextos%20de%20archivo%20predeterminados.md)
- [22.5 Gestión del acceso a puertos](22%20-%20Gesti%C3%B3n%20de%20SELinux/22.05%20-%20Gesti%C3%B3n%20del%20acceso%20a%20puertos.md)
- [22.6 Uso de la configuración de booleanos para modificar SELinux](22%20-%20Gesti%C3%B3n%20de%20SELinux/22.06%20-%20Uso%20de%20la%20configuraci%C3%B3n%20de%20booleanos%20para%20modificar%20SELinux.md)
- [22.7 Diagnóstico y resolución de infracciones de la política de SELinux](22%20-%20Gesti%C3%B3n%20de%20SELinux/22.07%20-%20Diagn%C3%B3stico%20y%20resoluci%C3%B3n%20de%20infracciones%20de%20la%20pol%C3%ADtica%20de%20SELinux.md)
- [22.8 Resumen Repaso y Laboratorio](22%20-%20Gesti%C3%B3n%20de%20SELinux/22.08%20-%20Resumen%20Repaso%20y%20Laboratorio.md)

---

[← Cap. 21](21%20-%20Gesti%C3%B3n%20de%20Servicios%20HTTP%20Apache.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 23 →](23%20-%20Configuraci%C3%B3n%20del%20Firewall.md)
