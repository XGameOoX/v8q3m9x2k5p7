---
title: "Introducción"
aliases:
  - "Introduction"
  - "eJPT - Introducción"
course: eJPT
module: "Prerrequisitos de Pentesting"
type: note
tags:
  - ine/ejpt/prerequisites
  - tipo/note
lang: es
---

# Introducción

> **Navegación:** [Inicio](../../README.md) › [eJPT](../README.md) › [Prerrequisitos de Pentesting](README.md)

## El campo de la Seguridad de la Información

> [!info] Uso en Pentesting
>
> - Conocer el campo de la seguridad de la información (**`infosec`**)
> - Oportunidades profesionales
> - Comunicarse con precisión con otros colegas

### Cultura InfoSec

Tiene raíces profundas en la escena *underground* del *hacking*.

**`Hacker`** = se refiere a las personas que prefieren entender cómo funciona un sistema, siendo curiosas, inteligentes y motivadas por la búsqueda del conocimiento.

Por lo general, un *hacker* se aproxima a los sistemas con curiosidad para poder:

- Encontrar nuevas formas de utilizar los sistemas informáticos
- Evadir (*bypass*) restricciones impuestas
- Comprender fallos y debilidades de seguridad

*Realizar un ataque* significa **entender** la tecnología y el funcionamiento del sistema objetivo.

*Ser un Hacker* significa **mejorar** tus habilidades cada día, impulsado por la **curiosidad** y el hambre de **conocimiento**.

> [!note] Nota
> ¡Siempre hay algo nuevo que aprender! El *hacking* es un estilo de vida.

*Ser un profesional de InfoSec* significa perseguir el conocimiento desafiándote constantemente a ti mismo y a tus colegas, ser honesto contigo mismo y no detenerte nunca.

- Para hacerte una idea de los ideales de la comunidad *underground* de *hacking*, lee [The Conscience of a Hacker](http://phrack.org/issues/7/3.html).

![](assets/TheConscienceOfAHacker_TheMentor_pic.png)

### Oportunidades profesionales

Las empresas y los organismos gubernamentales utilizan tecnología avanzada para almacenar y procesar datos confidenciales. Usar habilidades de *hacking* con fines defensivos y éticos también se ha vuelto crítico para la seguridad nacional.

*Los datos se transmiten* a través de redes privadas y públicas. Es **imprescindible**:

- **Proteger la información sensible**
- Implementar sistemas defensivos de hardware y software
- Proteger los `activos digitales` frente a grandes **ciberamenazas** como:
  - Sindicatos cibernéticos globales
  - *Hackers* a sueldo (*hackers for hire*)
  - *Hacktivistas*
  - Terroristas
  - *Hackers* patrocinados por Estados (*state-sponsored hackers*)

*Capacitar a la organización* para garantizar que:

- Se desarrollen aplicaciones seguras
- Se adopten medidas defensivas adecuadas
- Exista un uso apropiado de los datos de la empresa

*Contratar a un penetration tester* para asegurar que un sistema esté protegido contra ciberataques.

**`Penetration Testers`** (también conocidos como **`pentesters`**) = son profesionales contratados para simular un ataque de *hacking* contra una red, un sistema informático, una aplicación web o toda una organización. Descubren vulnerabilidades en los sistemas evaluados dominando las mismas herramientas y técnicas que utilizan los *hackers* maliciosos. Suelen trabajar:

- Como independientes (*freelancers*)
- En una empresa de servicios de seguridad TI
- Como empleados internos (*in-house*)

Los *pentesters* pueden especializarse en sectores específicos de InfoSec:

- Ataques a sistemas
- Aplicaciones Web
- Análisis de Malware
- Ingeniería Inversa (*Reverse Engineering*)
- Aplicaciones Móviles
- Pentesting de Redes (*Network Pentesting*)
- Ingeniería Social (*Social Engineering*)
- Otros...

> [!tip] Nota clave
> ¡Mantén la pasión, desarrolla tus habilidades y conserva el hambre de conocimiento!

------

### Términos de Seguridad de la Información

Es fundamental hablar el lenguaje propio del dominio de InfoSec.

------

**`WHITE HAT HACKER`**

- Es un *pentester* profesional o ***ethical hacker*** que realiza ataques *autorizados* contra un sistema para ayudar al cliente a *resolver* sus problemas de seguridad.
- NO realiza acciones ilegales.

------

**`BLACK HAT HACKER`**

- Es un *hacker* que realiza ataques *no autorizados* contra un sistema con el propósito de *causar daño* u obtener un *beneficio económico*.
- Una categoría de *black hat hackers* se conoce como "*crackers*".

------

**`USER`**

- Es un usuario de un sistema informático (un empleado del cliente o un usuario externo).

------

**`MALICIOUS USER`**

- Es un usuario que hace un *uso indebido* o *ataca* sistemas informáticos y aplicaciones.

------

**`ROOT / ADMINISTRATOR`**

- Son los usuarios que administran redes TI o sistemas individuales.
- Tienen los *máximos privilegios* sobre un sistema.

------

**`PRIVILEGES`**

- Identifican las acciones que un usuario tiene *permitido* realizar.
- Cuanto mayores sean los privilegios, mayor será el control.

------

**`SECURITY THROUGH OBSCURITY`** *(Seguridad por oscuridad)*

- Consiste en utilizar el *secreto del diseño*, de la implementación o de la configuración como mecanismo para proporcionar seguridad.
- *No puede detener* a un atacante hábil y motivado.

------

**`ATTACK`**

- Es cualquier tipo de acción dirigida a hacer un *uso indebido* o *tomar el control* de un sistema informático o una aplicación:
  - Acceso no autorizado a un área de administración
  - Robo de credenciales de usuario
  - Provocar una denegación de servicio (*Denial of Service*)
  - Interceptación o escucha de comunicaciones (*eavesdropping*)

------

**`PRIVILEGE ESCALATION`**

- **`privesc`** es un ataque en el que un usuario malicioso *obtiene privilegios elevados* sobre un sistema.

------

**`DENIAL OF SERVICE`**

- Un **`ataque DoS`** es utilizado por un atacante para dejar un sistema o servicio inaccesible o sin respuesta, provocando la caída del servicio o la saturación de sus recursos.

------

**`REMOTE CODE EXECUTION`**

- Durante un **`ataque RCE`**, un usuario malicioso ejecuta *código* controlado por el atacante en una máquina víctima *remota*.
- Las vulnerabilidades RCE pueden ser *explotadas* a través de la red por un atacante remoto.

------

**`SHELL CODE`**

- Es un fragmento de código personalizado que proporciona al atacante una **`shell`** en la máquina víctima, utilizado generalmente durante ataques RCE.

------

## Protocolos Criptográficos y VPNs

> [!info] Uso en Pentesting
>
> - Saber cómo se transmite la información a través de las redes, utilizando el protocolo adecuado para la transmisión
> - Protección del tráfico

### Protocolos en texto plano (*Clear-text Protocols*)

- **No** deben utilizarse para la transmisión de información crítica o privada, ya que es fácil de interceptar.
- Utiliza protocolos en texto plano únicamente en redes de confianza, si es realmente necesario.

### Protocolos Criptográficos

- Se utilizan para proteger la comunicación mediante el *cifrado* de la información transmitida frente a posibles escuchas (*eavesdropping*).
- Utiliza siempre un protocolo **criptográfico** para nombres de usuario y contraseñas.

La información de un protocolo en texto plano puede encapsularse dentro de un protocolo criptográfico, como un *túnel VPN*.

### Redes Privadas Virtuales (VPN)

Una **`VPN`** (*Virtual Private Network*) establece una conexión segura, cifrada y protegida entre una red privada y una red pública (o Internet), utilizando un túnel privado para los datos.

- El cliente queda conectado directamente a la red privada.

------

## Wireshark

- **`Wireshark`** es una herramienta *sniffer* de red y analizador de paquetes que permite capturar los datos transmitidos a través de la red.

> [!example] Laboratorio de práctica
> Consulta el laboratorio [*HTTP(s) Traffic Sniffing*](../exam-preparation-labs/p.t.-prerequisites-labs/http-s-traffic-sniffing.md).

------

## Fundamentos de Aritmética Binaria

> [!info] Uso en Pentesting
>
> - Lógica computacional y booleana: los datos se representan en formato binario
> - Direccionamiento de red (*Network addressing*)

### Bases Binaria y Decimal

La notación **`Binaria`** utiliza solo dos símbolos para representar números: **0** (**cero**) y **1** (**uno**).

La notación **`Decimal`** utiliza diez símbolos (del 0 al 9).

- *Contar* en binario: se comienza desde 0; al llegar a 1, se incrementa el dígito situado a su izquierda.
  - 0, 1, 10, 11, 100, 101, 110, 111, 1000 ... y así sucesivamente.

- *Convertir* de **bin**ario a **dec**imal: utilizando la posición de los dígitos.
  $$
  \text{De binario } 11011 \text{ a decimal} \\
  11011_{(2)} = 1 \cdot 2^0 + 1 \cdot 2^1 + 0 \cdot 2^2 + 1 \cdot 2^3 + 1 \cdot 2^4 = 27_{(10)}
  $$

- *Convertir* de **dec**imal a **bin**ario:

  - Dividiendo sucesivamente el número decimal por 2 (base 2), anotando el resto y continuando hasta llegar a 0 como dividendo.

  $$
  \text{De decimal } 26 \text{ a binario} \\
  26 / 2 = 13 \\
  \text{resto } 0 \\
  13 / 2 = 6 \\
  \text{resto } 1 \\
  6 / 2 = 3 \\
  \text{resto } 0 \\
  3 / 2 = 1 \\
  \text{resto } 1 \\
  1 / 2 = 0 \\
  \text{resto } 1
  $$
  $$
  26_{(10)} = 11010_{(2)}
  $$

  - O bien utilizando las potencias de dos en una "tabla de base 2":

  $$
  \text{Potencias de 2} \\
  2^0 = 1 \\
  2^1 = 2 \\
  2^2 = 4 \\
  2^3 = 8 \\
  2^4 = 16 \\
  2^5 = 32 \\
  2^6 = 64 \\
  2^7 = 128 \\
  2^8 = 256 \\
  2^9 = 512 \\
  2^{10} = 1024 \\
  2^{11} = 2048 \\
  2^{12} = 4096 \\
  2^{13} = 8192 \\
  2^{14} = 16384 \\
  2^{15} = 32768
  $$

  $$
  \text{Ejemplo} \\
  2^4 + 2^3 + 2^1 = 16 + 8 + 2 = 26 \\
  2^4\ \text{SÍ}\ \dashrightarrow 1 \\
  2^3\ \text{SÍ}\ \dashrightarrow 1 \\
  2^2\ \text{NO}\ \dashrightarrow 0 \\
  2^1\ \text{SÍ}\ \dashrightarrow 1 \\
  2^0\ \text{NO}\ \dashrightarrow 0 \\
  26_{(10)} = 11010_{(2)}
  $$

### Operaciones a nivel de bits (*Bitwise operations*)

- **`NOT`** invierte los bits: cero pasa a uno y uno pasa a cero.
  $$
  NOT(11011) = 00100
  $$

- **`AND`** realiza un AND lógico (**&**) entre los bits de los operandos.
  $$
  \text{Si ambos bits son } = 1\text{, el resultado es } 1. \\
  0\ \&\ 0 = 0 \\
  0\ \&\ 1 = 0 \\
  1\ \&\ 0 = 0 \\
  1\ \&\ 1 = 1
  $$

  $$
  1010\ \&\ 1101 = 1000
  $$

- **`OR`** realiza un OR lógico (**|**) entre los bits de los operandos.
  $$
  \text{Si al menos un bit es } = 1\text{, el resultado es } 1. \\
  0\ |\ 0 = 0 \\
  0\ |\ 1 = 1 \\
  1\ |\ 0 = 1 \\
  1\ |\ 1 = 1
  $$

  $$
  1010\ |\ 1100 = 1110
  $$

- **`XOR`** realiza un OR exclusivo lógico (**^** , **⊕**) entre los bits de los operandos.
  $$
  \text{Si solo un bit es } = 1\text{, el resultado es } 1. \\
  0 \oplus 0 = 0 \\
  0 \oplus 1 = 1 \\
  1 \oplus 0 = 1 \\
  1 \oplus 1 = 0
  $$

  $$
  1010 \oplus 1101 = 0111 = 111
  $$

La calculadora de Windows resulta muy útil para estos cálculos en modo "Programador".

![](assets/image-20220131231201595.png)

### Aritmética Hexadecimal

El sistema **`Hexadecimal`** también se utiliza ampliamente en informática. Emplea 16 símbolos (usando letras para los valores de dos dígitos):

- `0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F`

Para distinguir un número hexadecimal de uno decimal, se añade "**0x**" al principio o "**h**" al final.

- *Convertir* de **hex**adecimal a **dec**imal: utilizando la posición de los dígitos.
  $$
  0x4a1 = 0x(4\ 10\ 1) \\
  0x4a1 = 1 \cdot 16^0 + 10 \cdot 16^1 + 4 \cdot 16^2 = 1 + 160 + 1024 = 1185_{(10)}
  $$

- *Convertir* de **dec**imal a **hex**adecimal:

  - Dividiendo sucesivamente el número decimal por 16 (base 16), anotando el resto y continuando hasta llegar a 0.
  $$
  \text{De decimal } 1185 \text{ a hexadecimal} \\
  1185 / 16 = 74,0625 \\
  \text{resto } 0,0625 \\
  74 / 16 = 4,625 \\
  \text{resto } 0,625 \\
  4 / 16 = 0,25 \\
  \text{resto } 0,25 \\
  0 / 16 = \text{no se puede dividir } 0.
  $$

  $$
  0.25 \cdot 16 = 4 \\
  0.625 \cdot 16 = 10\ (a) \\
  0.0625 \cdot 16 = 1
  $$

  $$
  1185_{(10)} = 4a1_{(16)} = 0x4a1
  $$

> [!tip] Nota clave
> Los conversores en línea ayudan a agilizar los cálculos; por ejemplo, aquí puedes encontrar varias herramientas de conversión: [Binary Hex Converters](https://www.binaryhexconverter.com/).

------
