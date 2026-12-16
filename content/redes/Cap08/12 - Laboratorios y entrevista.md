---
title: "Laboratorios y entrevista"
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 8
section: "8.12"
tags:
  - redes
  - kurose-ross
  - capitulo-8
  - seguridad
---

# Laboratorios y entrevista

[← Problemas y preguntas de repaso](11%20-%20Problemas%20y%20preguntas%20de%20repaso.md) | [Índice Cap. 8](00%20-%20Cap%C3%ADtulo%208%20-%20Seguridad%20en%20redes%20de%20computadoras.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md)

## Laboratorio de Wireshark: SSL

En este laboratorio (disponible en el sitio web del libro), investigamos el protocolo *Secure Sockets Layer* (SSL). Recuerda de la Sección 8.6 que SSL se utiliza para asegurar una conexión TCP y que se emplea ampliamente en la práctica para realizar transacciones seguras en Internet. En este laboratorio, nos centraremos en los registros SSL (*SSL records*) enviados a través de la conexión TCP. Intentaremos delimitar y clasificar cada uno de los registros, con el objetivo de comprender el porqué y el cómo de cada registro. Investigamos los distintos tipos de registros SSL, así como los campos de los mensajes SSL. Lo hacemos analizando una traza de los registros SSL enviados entre tu *host* y un servidor de comercio electrónico.

## Laboratorio de IPsec

En este laboratorio (disponible en el sitio web del libro), exploraremos cómo crear SAs (*Security Associations*) de IPsec entre equipos Linux. Puedes realizar la primera parte del laboratorio con dos equipos Linux convencionales, cada uno con un adaptador Ethernet. Sin embargo, para la segunda parte del laboratorio necesitarás cuatro equipos Linux, dos de los cuales deberán tener dos adaptadores Ethernet. En la segunda mitad del laboratorio, crearás SAs de IPsec utilizando el protocolo ESP en modo túnel (*tunnel mode*). Lo harás primero creando las SAs manualmente y, después, haciendo que IKE cree las SAs.

## Entrevista a Steven M. Bellovin

> [!info] Perfil biográfico: Steven M. Bellovin
> Steven M. Bellovin se incorporó al cuerpo docente de Columbia University tras muchos años en el Network Services Research Lab de AT&T Labs Research en Florham Park, Nueva Jersey. Su enfoque se centra en las redes, la seguridad y por qué ambas son incompatibles. En 1995, recibió el *Usenix Lifetime Achievement Award* por su trabajo en la creación de Usenet, la primera red de intercambio de grupos de noticias que enlazó dos o más computadoras y permitió a los usuarios compartir información y participar en debates. Steve también es miembro electo de la *National Academy of Engineering*. Obtuvo su licenciatura (*BA*) por Columbia University y su doctorado (*PhD*) por la University of North Carolina at Chapel Hill.

**¿Qué te llevó a especializarte en el área de la seguridad en redes?**

> [!quote]
> Esto va a sonar extraño, pero la respuesta es sencilla: era divertido. Mi formación provenía de la programación de sistemas y la administración de sistemas, lo cual conduce de forma bastante natural hacia la seguridad. Además, siempre me han interesado las comunicaciones, desde mis trabajos a tiempo parcial en programación de sistemas cuando estaba en la universidad.
>
> Mi trabajo en seguridad sigue estando motivado por dos cosas: el deseo de mantener útiles las computadoras, lo que significa que su funcionamiento no pueda ser corrompido por atacantes, y el deseo de proteger la privacidad.

**¿Cuál era tu visión para Usenet en el momento en que la estabas desarrollando? ¿Y ahora?**

> [!quote]
> Originalmente la veíamos como una forma de hablar sobre ciencias de la computación y programación en todo el país, con mucho uso local para asuntos administrativos, anuncios de compraventa y demás. De hecho, mi predicción original era de uno a dos mensajes al día, procedentes de entre 50 y 100 sitios como máximo en toda su historia. Sin embargo, el crecimiento real se produjo en temas relacionados con las personas, incluidas —aunque no limitadas a ellas— las interacciones humanas con las computadoras. Mis grupos de noticias favoritos, a lo largo de los años, han sido cosas como `rec.woodworking`, además de `sci.crypt`.
>
> Hasta cierto punto, las *netnews* han sido desplazadas por la Web. Si empezara a diseñarlas hoy, tendrían un aspecto muy diferente. Pero siguen destacando como una vía para llegar a una audiencia muy amplia interesada en un tema, sin tener que depender de sitios web concretos.

**¿Alguien te ha inspirado profesionalmente? ¿De qué maneras?**

> [!quote]
> El profesor Fred Brooks —fundador y primer director del departamento de ciencias de la computación de la University of North Carolina at Chapel Hill, responsable del equipo que desarrolló el IBM S/360 y el OS/360, y autor de *The Mythical Man-Month*— ejerció una enorme influencia en mi carrera. Más que ninguna otra cosa, me enseñó perspectiva y compromisos de diseño (*trade-offs*): cómo analizar los problemas en el contexto del mundo real (y lo mucho más desordenado que es el mundo real de lo que le gustaría a un teórico) y cómo equilibrar intereses contrapuestos al diseñar una solución. La mayor parte del trabajo en computación es ingeniería: el arte de tomar los compromisos adecuados para satisfacer muchos objetivos contradictorios.

**¿Cuál es tu visión del futuro de las redes y la seguridad?**

> [!quote]
> Hasta ahora, gran parte de la seguridad que tenemos ha provenido del aislamiento. Un *firewall*, por ejemplo, funciona bloqueando el acceso a determinadas máquinas y servicios. Pero estamos en una era de conectividad creciente: se ha vuelto más difícil aislar las cosas. Peor aún, nuestros sistemas de producción requieren muchas más piezas independientes, interconectadas mediante redes. Asegurar todo eso es uno de nuestros mayores desafíos.

**¿Cuáles dirías que han sido los mayores avances en seguridad? ¿Cuánto camino nos queda por recorrer?**

> [!quote]
> Al menos desde el punto de vista científico, sabemos cómo hacer criptografía. Eso ha sido de gran ayuda. Pero la mayoría de los problemas de seguridad se deben a código con errores (*buggy code*), y ese es un problema mucho más difícil. De hecho, es el problema sin resolver más antiguo de las ciencias de la computación, y creo que seguirá siéndolo. El desafío consiste en averiguar cómo asegurar los sistemas cuando tenemos que construirlos a partir de componentes inseguros. Ya sabemos hacerlo para lograr fiabilidad frente a fallos de *hardware*; ¿podremos hacer lo mismo para la seguridad?

**¿Tienes algún consejo para los estudiantes sobre Internet y la seguridad en redes?**

> [!quote]
> Aprender los mecanismos es la parte fácil. Aprender a «pensar de forma paranoica» es más difícil. Hay que recordar que las distribuciones de probabilidad no aplican: los atacantes pueden encontrar, y encontrarán, condiciones improbables. Y los detalles importan —y mucho—.

---

[← Problemas y preguntas de repaso](11%20-%20Problemas%20y%20preguntas%20de%20repaso.md) | [Índice Cap. 8](00%20-%20Cap%C3%ADtulo%208%20-%20Seguridad%20en%20redes%20de%20computadoras.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md)
