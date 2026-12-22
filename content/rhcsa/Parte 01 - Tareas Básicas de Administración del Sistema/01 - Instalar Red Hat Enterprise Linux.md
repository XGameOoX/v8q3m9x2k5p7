---
title: "Capítulo 1: Instalar Red Hat Enterprise Linux"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 01 - Tareas Básicas de Administración del Sistema"
chapter: 1
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - instalacion
---

# Capítulo 1: Instalar Red Hat Enterprise Linux

[Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 02 →](02%20-%20Uso%20de%20Herramientas%20Esenciales.md)



## Cuestionario «¿Ya sé esto?»

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que1)**. Quieres instalar un entorno de pruebas para practicar para el examen RHCSA. ¿Cuál de las siguientes distribuciones debes evitar? ^ch01que1a

- **a**. La versión más reciente de Fedora
- **b**. CentOS Stream
- **c**. AlmaLinux
- **d**. Todas ellas

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que2)**. ¿Cuál de las siguientes características está disponible tanto en RHEL como en CentOS Stream? ^ch01que2a

- **a**. Certificación de hardware
- **b**. Certificación de software
- **c**. El derecho a realizar llamadas de soporte técnico
- **d**. Actualizaciones de software

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que3)**. ¿Por qué deberías instalar el patrón de instalación *Server with GUI* (Servidor con interfaz gráfica)? ^ch01que3a

- **a**. Para prepararte para RHCSA necesitas algunas herramientas que solo se ejecutan en una GUI.
- **b**. La instalación mínima está incompleta.
- **c**. Si no instalas una GUI de inmediato, resulta difícil añadirla más adelante.
- **d**. *Server with GUI* es la instalación predeterminada recomendada por Red Hat.

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que4)**. ¿Cuál es el sistema de archivos predeterminado que se utiliza en RHEL 10? ^ch01que4a

- **a**. Ext3
- **b**. Ext4
- **c**. XFS
- **d**. Btrfs

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que5)**. ¿Qué característica es compatible con Ext4 pero no con XFS? ^ch01que5a

- **a**. La capacidad de reducir el tamaño del sistema de archivos
- **b**. *Snapshots* (instantáneas)
- **c**. Cuotas de sistema de archivos
- **d**. Un tamaño máximo que supera los 2 TB

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que6)**. ¿Cuál de las siguientes no es una razón por la que se deba evitar Fedora? ^ch01que6a

- **a**. Fedora contiene características que pueden o no estar disponibles en futuras versiones de RHEL.
- **b**. Las distribuciones de Fedora reflejan un estado de desarrollo mucho más avanzado que RHEL.
- **c**. El software de Fedora no es estable.
- **d**. El software en Fedora puede diferir del mismo software en RHEL.

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que7)**. ¿Cuál de las siguientes opciones no está disponible en la pantalla *Installation Summary* (Resumen de instalación)? ^ch01que7a

- **a**. Time & Date (Fecha y hora)
- **b**. Keyboard (Teclado)
- **c**. Language Support (Soporte de idioma)
- **d**. Troubleshoot an Existing Installation (Solucionar problemas de una instalación existente)

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que8)**. Después de establecer la contraseña de `root` que quieres usar, no puedes continuar con la instalación. ¿Cuál es la razón más probable? ^ch01que8a

- **a**. La contraseña es insegura y no se aceptan contraseñas inseguras.
- **b**. La contraseña no cumple los requisitos de la política de contraseñas.
- **c**. También necesitas crear un usuario.
- **d**. Si se utiliza una contraseña insegura, debes hacer clic dos veces en *Done* (Listo).

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que9)**. ¿Qué afirmación sobre el idioma del sistema *no* es cierta? ^ch01que9a

- **a**. Puedes cambiar el idioma del sistema desde la pantalla *Installation Summary* (Resumen de instalación).
- **b**. Puedes cambiar el idioma del sistema inmediatamente después de arrancar desde el medio de instalación.
- **c**. Al configurar el idioma de instalación, también puedes seleccionar una distribución de teclado.
- **d**. Después de la instalación, no puedes cambiar la configuración del idioma.

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que10)**. Al instalar un servidor que utiliza volúmenes lógicos LVM (*Logical Volumes*), obtendrás al menos tres volúmenes de almacenamiento (particiones o LVM). ¿Cuál de los siguientes no forma parte de ellos? ^ch01que10a

- **a**. `/boot`
- **b**. `/var`
- **c**. `/`
- **d**. `swap`

---

## Temas fundamentales

### ¿Qué es Red Hat Enterprise Linux 10 Server?

RHEL 10 es una *[distribución](../Ap%C3%A9ndices/Glosario.md#^gloss059)* de Linux. Como probablemente sabes, *[Linux](../Ap%C3%A9ndices/Glosario.md#^gloss130)* es un sistema operativo libre y gratuito. Eso significa que el código fuente de todos los programas está disponible sin coste. Sin embargo, algunas distribuciones empresariales de Linux se venden como productos comerciales con soporte y mantenimiento incluidos, como ocurre con RHEL 10. Para usar RHEL 10 de forma gratuita, puedes registrarte en una suscripción gratuita para desarrolladores de Red Hat en [https://developers.redhat.com](https://developers.redhat.com). Con esta suscripción puedes ejecutar hasta 16 instancias sin soporte de RHEL en cualquier entorno que desees.

Para usar RHEL 10, se recomienda disponer de una suscripción. Solo con una suscripción válida puedes obtener acceso a parches y actualizaciones gratuitos. La suscripción para desarrolladores cuenta como una suscripción válida. Si no utilizas una suscripción, no podrás acceder a parches ni actualizaciones, que es lo que vamos a hacer en este libro. Cuando pagas por Red Hat Enterprise Linux, *[Red Hat](../Ap%C3%A9ndices/Glosario.md#^gloss199)* te ofrece un sistema operativo Enterprise Linux con soporte, lo que aporta varias ventajas clave que suelen ser un requisito habitual en entornos corporativos:

- Actualizaciones y parches supervisados que han pasado por un riguroso procedimiento de pruebas
- Diferentes niveles de soporte y asistencia, según el tipo de suscripción que hayas adquirido
- Un sistema operativo certificado con garantía de funcionamiento y soporte en modelos de hardware específicos
- Una plataforma certificada para ejecutar aplicaciones empresariales como middleware de SAP, Oracle Database y muchas más
- Acceso al Red Hat Customer Portal en [https://access.redhat.com](https://access.redhat.com), donde encontrarás documentación muy detallada disponible únicamente para clientes

Red Hat entiende que no todos los clientes potenciales están interesados en estas características empresariales. Por eso Red Hat también participa en dos alternativas gratuitas:

- CentOS Stream
- Fedora

Aparte de estas, también existen iniciativas comunitarias que ofrecen alternativas gratuitas a RHEL, con el mismo software pero sin la marca de Red Hat:

- Rocky Linux
- AlmaLinux

Aprenderás más sobre estas alternativas gratuitas en las próximas secciones de este capítulo.

### Obtención del software

Existen distintas formas de obtener el software necesario para realizar todos los ejercicios de este libro. En esta sección conocerás cuáles son tus opciones.

#### Uso de Red Hat Enterprise Linux

Si quieres aprender a trabajar con los distintos programas, herramientas y servicios que ofrece Red Hat Enterprise Linux 10, la forma más sencilla es utilizar el programa para desarrolladores que proporciona Red Hat. Visita [https://developers.redhat.com](https://developers.redhat.com) para registrarte en el programa gratuito para desarrolladores. Este programa te da acceso gratuito a Red Hat Enterprise Linux, lo que te permite trabajar con RHEL en tu propio entorno de pruebas sin tener que comprarlo. También te permite obtener acceso gratuito a otros productos de Red Hat.

Lo más importante que obtienes con la versión oficial de RHEL 10 Server es el acceso al Red Hat Customer Portal. A través de este portal dispones de una gran variedad de información sobre RHEL, además de las actualizaciones suministradas mediante Red Hat Network (RHN). En concreto, la base de conocimientos (*knowledge base*) de Red Hat resulta inestimable; puedes usarla para encontrar respuestas a muchos problemas habituales publicadas allí por consultores de Red Hat.

Al descargar el archivo ISO necesario para la instalación, asegúrate de utilizar la ISO completa en formato DVD (`rhel-10.0-x86_64-dvd.iso`), que tiene un tamaño aproximado de 8 GiB. NO utilices la ISO de arranque (*boot ISO*), que es mucho más pequeña, porque no es compatible con muchas de las tareas descritas en este libro.

#### Uso de CentOS Stream

*[CentOS](../Ap%C3%A9ndices/Glosario.md#^gloss028)* corresponde a *Community Enterprise Operating System*. CentOS nació como una versión recompilada de RHEL a la que se le eliminaban todos los elementos del software de RHEL que no estaban disponibles de forma gratuita. Básicamente, solo se cambiaba el nombre y se eliminaba el logotipo de Red Hat (que es propietario) de todos los paquetes de software de CentOS. Antes de 2020, CentOS ofrecía una alternativa buena y completamente gratuita a RHEL.

En los últimos años, Red Hat adquirió CentOS y cambió su política. Hoy en día CentOS se distribuye como CentOS Stream. CentOS Stream es una distribución de Linux en la que se introducen las nuevas características que se publicarán en la siguiente versión de RHEL. En el ciclo de desarrollo de RHEL, las novedades se introducen primero en Fedora. Tras probarse en Fedora, algunas características pasan a CentOS Stream, que se utiliza como última plataforma de pruebas antes de incorporarlas a RHEL. Las nuevas características se integran de forma continua en CentOS Stream y, por ese motivo, no cuenta con subversiones como RHEL 10.1. Por esta razón, CentOS Stream no es un buen candidato para entornos de producción.

#### Otras distribuciones

Otra distribución de Linux estrechamente relacionada con Red Hat Enterprise Linux es *[Fedora](../Ap%C3%A9ndices/Glosario.md#^gloss076)*, una distribución de Linux completamente *open source* y disponible de forma gratuita. Red Hat dedica mucho personal a contribuir al proyecto Fedora, ya que utiliza Fedora como plataforma de desarrollo para RHEL. Como resultado, Fedora ofrece acceso al software más reciente y avanzado, que en la mayoría de los casos es mucho más actual que los componentes de software exhaustivamente probados de RHEL (motivo por el cual no debes usar Fedora para preparar el examen RHCSA). Red Hat también emplea Fedora como campo de pruebas para nuevas características que podrían incluirse o no en futuras versiones de RHEL. Si eligieras Fedora, trabajarías con elementos que no están disponibles en RHEL, lo que significaría que tendrías que hacer las cosas de forma distinta en el examen. Así que no la uses.

*[AlmaLinux](../Ap%C3%A9ndices/Glosario.md#^gloss005)* y *[Rocky Linux](../Ap%C3%A9ndices/Glosario.md#^gloss212)* son distribuciones comunitarias que proporcionan el mismo software que RHEL, pero sin restricciones de licencia ni soporte. Estas distribuciones se desarrollan de manera independiente y no están supervisadas en modo alguno por Red Hat. No te recomiendo usarlas para estudiar para el examen, ya que Red Hat Certified Systems Administrator trata sobre Red Hat Enterprise Linux y nada más.

### Comprensión del acceso a repositorios

Una diferencia importante entre RHEL y el resto de distribuciones es el acceso a los repositorios. Un *repositorio* es el origen de instalación utilizado para instalar software. Si utilizas software gratuito como AlmaLinux, los repositorios adecuados se configuran automáticamente y no es necesaria ninguna acción adicional. Si utilizas Red Hat Enterprise Linux con una suscripción, tendrás que usar el software Subscription Manager para obtener acceso a los repositorios.

> [!tip] Consejo
> Si instalas Red Hat desde el disco de instalación de RHEL 10 pero no lo registras, no tendrás acceso a repositorios, por lo que necesitas saber cómo configurar manualmente el acceso a un repositorio. Configurar un repositorio de forma manual es una habilidad clave que debes dominar en el examen. En el [Capítulo 10](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/10%20-%20Gesti%C3%B3n%20de%20Procesos.md), «[Gestión de procesos](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/10%20-%20Gesti%C3%B3n%20de%20Procesos.md)», aprenderás a hacerlo. No utilices Subscription Manager para registrar tu instancia de RHEL; en su lugar, configura los repositorios siguiendo las instrucciones del [Capítulo 10](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/10%20-%20Gesti%C3%B3n%20de%20Procesos.md).

### Requisitos de configuración

RHEL 10 puede instalarse tanto en hardware físico como en hardware virtual. Para la disponibilidad de características específicas, no importa realmente qué tipo de hardware se utilice, siempre que se cumplan las siguientes condiciones mínimas:

- 1 GiB de RAM
- Un disco duro de 10 GiB
- Una tarjeta de red

> [!tip] Consejo
> Un GB equivale a 1000 × 1000 × 1000 bytes. Entre los fabricantes de hardware es habitual trabajar con múltiplos de 1000; sin embargo, eso no se corresponde con el funcionamiento interno de un ordenador, motivo por el cual la mayoría del software informático utiliza KiB, MiB y GiB en su lugar. En este contexto, un GiB equivale a 1024 × 1024 × 1024 bytes (es decir, 1,07 GB).

Los requisitos anteriores permiten ejecutar una instalación mínima de RHEL, pero si quieres crear un entorno que te permita realizar todos los ejercicios descritos en este libro, asegúrate de cumplir estos requisitos mínimos:

- Soporte de plataforma de 64 bits, ya sea basada en Intel o en ARM
- 2 GiB de RAM
- Un disco duro de 20 GiB
- Una unidad de DVD, ya sea virtual o física
- Una tarjeta de red

> [!note] Nota
> Algunos recursos en Internet mencionan requisitos mínimos diferentes. Esto no supone ningún problema para el examen RHCSA.

### Descripción del entorno de la guía de certificación

Para configurar un entorno con el que avanzar a lo largo de este libro, te sugiero empezar instalando un servidor RHEL 10 siguiendo las instrucciones de la siguiente sección. Para los capítulos de la Parte IV, «Gestión de servicios de red», resulta útil contar también con un segundo servidor. Este segundo servidor no tiene requisitos específicos.

Para montar el entorno de la guía de certificación, recomiendo utilizar una solución de virtualización de escritorio, como VMware Workstation (o VMware Fusion si utilizas Mac), Microsoft Hyper-V u Oracle VM VirtualBox. Usar una de estas soluciones tiene la ventaja de que permite trabajar con *snapshots* (instantáneas), lo que facilita volver a un estado anterior de la configuración. Otras soluciones de virtualización, como KVM, también son compatibles, pero como KVM se ejecuta en Linux, ya necesitarás ciertos conocimientos previos de Linux si deseas empezar con KVM. También puedes instalar en hardware real, aunque esa solución resultará menos flexible.

> [!tip] Consejo
> En todos los capítulos encontrarás ejercicios paso a paso que indican exactamente qué hacer para configurar servicios específicos. Al final de todos los capítulos hallarás laboratorios de fin de capítulo que proponen tareas similares a las que encontrarás en el examen. Para aprovechar al máximo los laboratorios de fin de capítulo, conviene partir de un entorno limpio. La forma más eficiente de lograrlo es crear *snapshots* del estado de tus máquinas virtuales al comenzar cada capítulo. Este enfoque te permite revertir tus máquinas virtuales al estado en que se encontraban cuando empezaste a trabajar en el capítulo, conservando al mismo tiempo todo el trabajo realizado en capítulos anteriores.

## Realizar una instalación

Aunque RHEL 10 puede instalarse desde otros medios como un servidor de instalación o una memoria USB, la instalación más habitual parte del DVD de instalación o, cuando se trabaja en una máquina virtual, del archivo ISO del DVD de instalación. Por lo tanto, toma tu DVD de instalación (o su imagen ISO) y arranca el equipo en el que deseas instalar el software. Los siguientes pasos describen cómo proceder desde el momento en que aparece la pantalla de arranque del DVD de instalación:

> [!important] Tema clave

**Paso 1**. Tras arrancar desde el DVD, verás el menú de arranque de RHEL 10. En este menú puedes elegir entre distintas opciones:

- **Install Red Hat Enterprise Linux 10.0:** elige esta opción para una instalación normal.
- **Test This Media & Install Red Hat Enterprise Linux 10.0:** selecciona esta opción si deseas comprobar el medio de instalación antes de instalar. Ten en cuenta que la comprobación lleva bastante tiempo y no suele ser necesaria en la mayoría de los casos.
- **Troubleshooting:** selecciona esta opción para acceder a diversas herramientas de resolución de problemas. Resulta útil si no puedes arrancar normalmente desde el disco duro del equipo después de haber instalado RHEL en él.

Cuando se inicia el programa de instalación, puedes pasar opciones de arranque al *kernel* para habilitar o deshabilitar funciones específicas. Para acceder al *prompt* donde añadir estas opciones, pulsa la tecla Tab desde el menú de instalación. Esto muestra la línea de arranque del *kernel* que se utilizará y te permite modificar los parámetros de arranque.

**Paso 2**. Para iniciar una instalación normal, selecciona la opción de arranque **Install Red Hat Enterprise Linux 10.0** (véase la Figura 1-1). Ten en cuenta que la subversión exacta cambiará si instalas una versión posterior de RHEL 10.

![Figura 1-1 Selecciona Install Red Hat Enterprise Linux 10.0 para iniciar la instalación](../assets/01fig01.jpg)

***Figura 1-1** Selecciona Install Red Hat Enterprise Linux 10.0 para iniciar la instalación*

**Paso 3**. Una vez cargado el sistema base desde el que realizarás la instalación, verás la pantalla Welcome to Red Hat Enterprise Linux 10.0. En esta pantalla puedes seleccionar el idioma y la configuración del teclado. Para prepararte para el examen RHCSA, no tiene sentido elegir otro idioma que no sea inglés, ya que en el examen trabajarás sobre una instalación de RHEL en inglés. Si utilizas un teclado distinto al estadounidense, puedes seleccionar la distribución de teclado en esta pantalla. Asegúrate de elegir la configuración de teclado adecuada y, a continuación, haz clic en **Continue** para proseguir (véase la Figura 1-2).

![Figura 1-2 Selecciona el idioma y la configuración de teclado adecuados antes de continuar](../assets/01fig02.jpg)

***Figura 1-2** Selecciona el idioma y la configuración de teclado adecuados antes de continuar*

**Paso 4**. Tras seleccionar los ajustes de teclado e idioma, aparece la pantalla Installation Summary (véase la Figura 1-3). Desde esta pantalla se especifican todos los ajustes que deseas utilizar. Aquí dispones de varias opciones diferentes:

- **Keyboard:** se utiliza para cambiar la distribución del teclado.
- **Language Support:** se utiliza para añadir soporte para idiomas adicionales.
- **Time & Date:** se utiliza para especificar la fecha y hora actuales, así como la zona horaria.
- **Root Account:** se utiliza para habilitar o deshabilitar el usuario `root` y, si está habilitado, establecer una contraseña.
  ![Figura 1-3 Especifica la configuración completa de tu servidor desde la pantalla Installation Summary](../assets/01fig03.jpg)

  ***Figura 1-3** Especifica la configuración completa de tu servidor desde la pantalla Installation Summary*
- **User Creation:** se utiliza para crear una cuenta de usuario no `root` y, opcionalmente, marcar este usuario como administrador.
- **Connect to Red Hat:** se utiliza para registrar el sistema con Red Hat antes de iniciar la instalación. ¡Ten en cuenta que todos los ejercicios de este libro asumen que tu sistema no está registrado con Red Hat!
- **Installation Source:** se utiliza para especificar desde dónde se realizará la instalación. Normalmente instalarás desde el DVD de instalación, que aparece denominado como Local Media.
- **Software Selection:** ofrece distintos patrones de instalación para instalar fácilmente un conjunto predeterminado de paquetes.
- **Installation Destination:** se utiliza para identificar en qué disco o discos se copiarán los archivos durante la instalación.
- **KDUMP:** te permite utilizar un *kernel* KDUMP. Se trata de un *kernel* que genera un *core dump* si algo falla, el cual puede enviarse posteriormente a Red Hat Support para determinar la causa del fallo.
- **Network & Host Name:** te permite establecer la dirección IP y los ajustes de red relacionados.
  Desde esta pantalla Installation Summary puedes ver qué elementos aún necesitan configurarse; dichos elementos aparecen marcados con un signo de exclamación y una descripción en texto rojo. Mientras existan elementos pendientes, no podrás hacer clic en el botón Begin Installation (es decir, permanecerá deshabilitado). No siempre tendrás que modificar los ajustes de todas las opciones, pero, para que la explicación sea completa, los pasos siguientes describen las diferentes opciones disponibles en la pantalla Installation Summary, indicando los cambios recomendados cuando proceda.

**Paso 5**. Haz clic en la opción **Keyboard** para ver los ajustes de configuración de la distribución del teclado. Desde esta pantalla también puedes seleccionar una distribución de teclado secundaria, lo que resulta útil si el servidor lo administran personas que utilizan distribuciones de teclado distintas. No solo se admiten distintos idiomas, sino también diferentes disposiciones de hardware. Por ejemplo, si muchos administradores utilizan un equipo Apple Mac, puedes seleccionar la distribución estándar de teclado para Mac de la región correspondiente.

Tras añadir otra distribución de teclado, también puedes configurar las opciones de cambio de distribución. Se trata de una secuencia de teclas utilizada para alternar entre los diferentes tipos de teclado. Selecciona **Options** para especificar la combinación de teclas que deseas usar con este propósito. Una vez especificada la configuración deseada, haz clic en **Done** para volver a la pantalla Installation Summary.

**Paso 6**. La opción Language Support de la pantalla Installation Summary es la misma opción Language Support que utilizaste en el paso 3 de este procedimiento. Si ya configuraste los ajustes de idioma que vas a utilizar, no es necesario cambiar nada aquí.

**Paso 7**. Haz clic en **Time & Date** para seleccionar tu región y ciudad en los cuadros de lista desplegables correspondientes (véase la Figura 1-4). También puedes ajustar la fecha y la hora actuales y, una vez configurada la red, especificar el protocolo NTP (*Network Time Protocol*) para sincronizar la hora con servidores de tiempo en Internet. Esta opción no está disponible si no hay acceso a la red; tendrás que configurar primero la conexión de red para poder utilizarla. Al usar la hora de red, puedes añadir los servidores de tiempo haciendo clic en el icono de configuración situado en la parte superior derecha de la pantalla. Una vez especificados los ajustes deseados, haz clic en **Done** en la esquina superior izquierda de la pantalla para guardar los cambios.

![Figura 1-4 Selección de los ajustes de fecha y hora (Time & Date)](../assets/01fig04.jpg)

***Figura 1-4** Selección de los ajustes de fecha y hora (Time & Date)*

**Paso 8**. En la sección User Settings, selecciona **Root Account**. Esta selección abre la pantalla que se muestra en la Figura 1-5. De forma predeterminada, la cuenta del usuario `root` está deshabilitada, lo que en general se considera una buena práctica. Si deseas poder iniciar sesión directamente como `root`, debes establecer una contraseña aquí. Introduce la misma contraseña dos veces y luego haz clic en **Done** para continuar. Ten en cuenta que, si no puedes avanzar, el motivo más probable es que hayas introducido una contraseña insegura, en cuyo caso deberás hacer clic en **Done** dos veces. Recuerda que, por motivos de seguridad, es preferible no iniciar sesión directamente como `root`, sino crear un usuario con privilegios administrativos, iniciar sesión con ese usuario y emplear **`sudo`** para ejecutar tareas que requieran privilegios administrativos.

![Figura 1-5 Es mejor dejar deshabilitado el usuario root](../assets/01fig05.jpg)

***Figura 1-5** Es mejor dejar deshabilitado el usuario root*

**Paso 9**. Una vez hayas decidido qué hacer con el usuario `root`, desplázate hacia abajo para acceder a la opción **User Creation**. Haz clic para abrirla y verás la pantalla que aparece en la Figura 1-6. En esta pantalla, introduce **`student`** en los campos Full Name y User Name y establece una contraseña. Además, marca la opción **Add Administrator Privileges to This User Account** y haz clic en **Done** para continuar.

![Figura 1-6 Creación de un usuario administrador](../assets/01fig06.jpg)

***Figura 1-6** Creación de un usuario administrador*

**Paso 10**. En la sección Software de la pantalla Installation Summary, haz clic en **Installation Source** para ver la pantalla que se muestra en la Figura 1-7. Si has arrancado desde un disco de instalación normal, no hay nada que especificar. Si has arrancado desde un entorno de arranque mínimo, puedes indicar la URL de red donde se encuentran los paquetes adicionales, así como los repositorios adicionales que deban utilizarse. No tienes que hacer esto para el examen RHCSA, pero si alguna vez montas un servidor de instalación, resulta útil saber que esta opción existe. Haz clic en **Done**.

![Figura 1-7 Selección de la fuente de instalación (Installation Source)](../assets/01fig07.jpg)

***Figura 1-7** Selección de la fuente de instalación (Installation Source)*

**Paso 11**. Haz clic en **Software Selection** para acceder a una parte importante del procedimiento de instalación (véase la Figura 1-8). Desde aquí seleccionas el entorno base y eliges software adicional disponible para el entorno seleccionado. La opción Minimal Install es muy habitual. Este entorno base permite instalar RHEL en un disco duro de tamaño mínimo, proporcionando únicamente el software esencial y nada más. Para este libro, asumo que instalas el servidor con la opción **Server with GUI**, ya que algunas tareas requieren la interfaz gráfica de usuario. Para realizar las tareas exigidas en el examen RHCSA, dispones de varias herramientas gráficas fáciles de usar, por lo que tiene sentido instalar un servidor con interfaz gráfica de usuario (GUI), aunque nunca harías esto en un entorno de producción. Todos los paquetes adicionales pueden añadirse más adelante. En este punto no necesitas seleccionar ningún paquete adicional. Haz clic en **Done**.

![Figura 1-8 Asegúrate de seleccionar Server with GUI en todos los servidores que vayas a utilizar para los ejercicios de este libro](../assets/01fig08.jpg)

***Figura 1-8** Asegúrate de seleccionar Server with GUI en todos los servidores que vayas a utilizar para los ejercicios de este libro*

> [!note] Nota
> Algunas personas afirman que los administradores *de verdad* no utilizan el patrón de instalación Server with GUI. Prepararse para el examen RHCSA no trata sobre ser un «administrador de verdad». La gran ventaja de usar el patrón de instalación Server with GUI es que proporciona una interfaz fácil de usar. Algunas herramientas tratadas en este libro solo funcionan en una GUI. Además, al usar un servidor con GUI, puedes abrir varias ventanas de terminal simultáneamente, ¡y eso hace que trabajar con la línea de comandos de RHEL sea mucho más cómodo!

**Paso 12**. Tras seleccionar el software, debes especificar dónde quieres instalarlo. Haz clic en **Installation Destination** en la pantalla Installation Summary. De forma predeterminada está seleccionado el particionado automático y solo necesitas aprobar el dispositivo de disco que quieres utilizar para dicho particionado automático (véase la Figura 1-9). El nombre exacto del dispositivo de disco depende de tu hardware. Es posible que veas `sda`, `vda` o `nvme0n1`. También existen muchas opciones avanzadas para configurar el almacenamiento; aprenderás sobre ellas en capítulos posteriores de este libro. Puedes instalar utilizando la opción Automatic en Storage Configuration para asegurarte de que, independientemente de cómo arranque tu servidor, todo quede configurado para arrancar correctamente y tus sistemas de archivos utilicen el sistema de archivos XFS predeterminado. Como alternativa, podrías usar Ext4. Utilízalo únicamente si necesitas la posibilidad de reducir más adelante el tamaño del sistema de archivos. En todos los demás casos, utiliza el sistema de archivos XFS predeterminado.

![Figura 1-9 Haz clic en Done para continuar y crear automáticamente la configuración de almacenamiento](../assets/01fig09.jpg)

***Figura 1-9** Haz clic en Done para continuar y crear automáticamente la configuración de almacenamiento*

**Paso 13**. La siguiente sección de la pantalla Installation Summary permite configurar la red. Ten en cuenta que debes configurar algo aquí. Si no haces nada, es posible que tu servidor no pueda conectarse a ninguna red. Haz clic en **Network & Host Name** para configurar la red. Esta selección abre la pantalla que ves en la Figura 1-10.

![Figura 1-10 En la pantalla Network & Host Name, asegúrate de que la tarjeta de red esté conectada](../assets/01fig10.jpg)

***Figura 1-10** En la pantalla Network & Host Name, asegúrate de que la tarjeta de red esté conectada*

Tras activar la conexión de red (si aún no lo estaba), establece el *hostname* como **`server1.example.com`**. A continuación, podrías hacer clic en **Configure** para añadir configuraciones adicionales. Las redes se tratan en detalle en el [Capítulo 8](08%20-%20Configuraci%C3%B3n%20de%20Redes.md), «[Configuración de redes](08%20-%20Configuraci%C3%B3n%20de%20Redes.md)», por lo que no necesitas hacer eso ahora y puedes dejar los ajustes predeterminados para obtener una dirección IP del servidor DHCP (*Dynamic Host Configuration Protocol*). Haz clic en **Done** al terminar para volver a la pantalla principal.

**Paso 14**. Una vez especificados todos los ajustes en las opciones de la pantalla Installation Summary, puedes hacer clic en **Begin Installation** para iniciar la instalación. Al hacer clic en esta opción se inicia inmediatamente el proceso de instalación y aparece la pantalla mostrada en la Figura 1-11, donde puedes seguir el progreso de la instalación.

![Figura 1-11 Inicio de la instalación](../assets/01fig11.jpg)

***Figura 1-11** Inicio de la instalación*

**Paso 15**. Cuando finalice la instalación, verás la pantalla que se muestra en la Figura 1-12. Ahora debes hacer clic en **Reboot System** para reiniciar el equipo y finalizar la instalación.

![Figura 1-12 Reinicia el sistema para finalizar la instalación](../assets/01fig12.jpg)

***Figura 1-12** Reinicia el sistema para finalizar la instalación*

**Paso 16**. Tras reiniciar, tendrás que completar un par de pasos adicionales para configurar tu entorno de usuario. Primero se te ofrecerá hacer un recorrido guiado. Puedes seleccionar No Thanks para omitir este recorrido, que de lo contrario te presentaría el funcionamiento del entorno de escritorio gráfico GNOME. A continuación, verás un aviso indicando que el sistema no está registrado. Haz clic para descartar este aviso; NO debes registrar tu sistema en este momento, ya que eso complicará todos los ejercicios sobre gestión de repositorios que encontrarás en el [Capítulo 9](../Parte%2002%20-%20Operaci%C3%B3n%20de%20Sistemas%20en%20Ejecuci%C3%B3n/09%20-%20Gesti%C3%B3n%20de%20Software.md).

## Resumen

En este capítulo has aprendido qué es Red Hat Enterprise Linux y cómo se relaciona con otras distribuciones Linux. También has aprendido a instalar Red Hat Enterprise Linux 10. Ahora estás listo para configurar un entorno básico que podrás utilizar para trabajar en todos los ejercicios de este libro.

---

## Tareas de preparación para el examen

Como se mencionó en la sección «Cómo usar este libro» de la Introducción, dispones de varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](../Parte%2004%20-%20Gesti%C3%B3n%20de%20Servicios%20de%20Red/26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 1-2 ofrece una referencia de estos temas clave y la página en la que se encuentra cada uno.

> [!important] Tema clave

**Tabla 1-2** Temas clave del Capítulo 1

| Elemento de tema clave | Descripción |
| --- | --- |
| Lista | Cómo realizar una instalación de RHEL 10 |

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[AlmaLinux](../Ap%C3%A9ndices/Glosario.md#^gloss005)

[CentOS](../Ap%C3%A9ndices/Glosario.md#^gloss028)

[distribución](../Ap%C3%A9ndices/Glosario.md#^gloss059)

[Fedora](../Ap%C3%A9ndices/Glosario.md#^gloss076)

[Linux](../Ap%C3%A9ndices/Glosario.md#^gloss130)

[Red Hat](../Ap%C3%A9ndices/Glosario.md#^gloss199)

[Rocky Linux](../Ap%C3%A9ndices/Glosario.md#^gloss212)

## Preguntas de repaso

Las siguientes preguntas tienen como objetivo ayudarte a poner a prueba tu conocimiento de los conceptos, la terminología y la amplitud de lo aprendido. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que-R1)**. No quieres comprar una licencia de RHEL, pero deseas crear un entorno para practicar de cara al examen. ¿Qué distribución deberías usar? ^ch01que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que-R2)**. ¿Qué ocurre con la configuración de red si no especificas nada durante la instalación? ^ch01que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que-R3)**. Quieres instalar un sistema mínimo. ¿Cuánta RAM necesitas? ^ch01que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que-R4)**. ¿Por qué es recomendable disponer de acceso a Internet en todos los servidores que instales? ^ch01que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que-R5)**. Quieres instalar una máquina virtual en un equipo que no tiene unidad de disco óptico. ¿Cuál es la alternativa más sencilla para realizar la instalación? ^ch01que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que-R6)**. ¿Por qué es recomendable instalar una GUI? ^ch01que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que-R7)**. ¿Cuál es el sistema de archivos predeterminado en RHEL 10? ^ch01que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que-R8)**. ¿Puedes instalar RHEL si no tienes acceso a Internet? ^ch01que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que-R9)**. ¿Cuál es la ventaja más importante de utilizar Subscription Manager para registrar tu instalación de RHEL 10? ^ch01que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch01que-R10)**. ¿Qué patrón de instalación deberías utilizar si dispones de un espacio en disco muy limitado? ^ch01que-R10a

---

## Laboratorio de fin de capítulo

En este capítulo has aprendido a configurar Red Hat Enterprise Linux. En este punto deberías tener un servidor en funcionamiento. Para los ejercicios de capítulos posteriores de este libro se necesita un servidor adicional.

## Laboratorio 1.1

Repite el procedimiento «Realizar una instalación» para instalar un servidor más. Los detalles sobre la configuración adicional en este servidor aparecen en los ejercicios de capítulos posteriores. Por ahora, basta con asegurarse de cumplir las siguientes condiciones:

- Utiliza el nombre de servidor `server2.example.com`.
- Establece la configuración de red para obtener una dirección IP automáticamente.
- Instala este servidor utilizando el patrón Minimal Installation.

---

[Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 02 →](02%20-%20Uso%20de%20Herramientas%20Esenciales.md)
