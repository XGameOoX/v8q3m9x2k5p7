---
title: "Problemas y preguntas de repaso"
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 8
section: "8.11"
tags:
  - redes
  - kurose-ross
  - capitulo-8
  - seguridad
---

# Problemas y preguntas de repaso

[← 8.10 Resumen](10%20-%208.10%20-%20Resumen.md) | [Índice Cap. 8](00%20-%20Cap%C3%ADtulo%208%20-%20Seguridad%20en%20redes%20de%20computadoras.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Laboratorios y entrevista →](12%20-%20Laboratorios%20y%20entrevista.md)

## Preguntas de repaso del Capítulo 8

### Sección 8.1

**R1.** ¿Cuáles son las diferencias entre confidencialidad de mensajes e integridad de mensajes? ¿Es posible tener confidencialidad sin integridad? ¿Es posible tener integridad sin confidencialidad? Justifique su respuesta.

**R2.** Las entidades de Internet (*routers*, *switches*, servidores DNS, servidores Web, sistemas finales de usuario, etc.) a menudo necesitan comunicarse de forma segura. Dé tres ejemplos concretos de pares de entidades de Internet que podrían requerir comunicación segura.

### Sección 8.2

**R3.** Desde una perspectiva de servicio, ¿cuál es una diferencia importante entre un sistema de clave simétrica y un sistema de clave pública?

**R4.** Suponga que un intruso posee un mensaje cifrado así como la versión descifrada de ese mismo mensaje. ¿Puede el intruso montar un ataque de solo *ciphertext*, un ataque de *plaintext* conocido o un ataque de *plaintext* elegido?

**R5.** Considere un cifrado por bloques (*block cipher*) de 8 bits. ¿Cuántos bloques de entrada posibles tiene este cifrado? ¿Cuántas correspondencias (*mappings*) posibles existen? Si consideramos cada correspondencia como una clave, ¿cuántas claves posibles tiene este cifrado?

**R6.** Suponga que $N$ personas desean comunicarse con cada una de las otras $N - 1$ personas utilizando cifrado de clave simétrica. Toda comunicación entre dos personas cualesquiera, $i$ y $j$, es visible para el resto de las personas de este grupo de $N$, y ninguna otra persona del grupo debería poder decodificar su comunicación. ¿Cuántas claves se requieren en el sistema en su conjunto? Ahora suponga que se utiliza cifrado de clave pública. ¿Cuántas claves se requieren en este caso?

**R7.** Suponga que $n = 10{,}000$, $a = 10{,}023$ y $b = 10{,}004$. Utilice una identidad de la aritmética modular para calcular mentalmente $(a \times b) \bmod n$.

**R8.** Suponga que desea cifrar el mensaje `10101111` cifrando el número decimal que corresponde al mensaje. ¿Cuál es ese número decimal?

### Secciones 8.3–8.4

**R9.** ¿De qué manera un *hash* proporciona una mejor verificación de integridad de mensajes que un *checksum* (como el *checksum* de Internet)?

**R10.** ¿Es posible «descifrar» el *hash* de un mensaje para obtener el mensaje original? Explique su respuesta.

**R11.** Considere una variante del algoritmo MAC (Figura 8.9) en la que el emisor envía $(m, H(m) + s)$, donde $H(m) + s$ es la concatenación de $H(m)$ y $s$. ¿Presenta fallos esta variante? ¿Por qué sí o por qué no?

**R12.** ¿Qué significa que un documento firmado sea verificable e infalsificable (*nonforgeable*)?

**R13.** ¿De qué manera el *hash* del mensaje cifrado con clave pública proporciona una mejor firma digital que el mensaje completo cifrado con clave pública?

**R14.** Suponga que `certifier.com` crea un certificado para `foo.com`. Por lo general, el certificado completo se cifraría con la clave pública de `certifier.com`. ¿Verdadero o falso?

**R15.** Suponga que Alice tiene un mensaje que está dispuesta a enviar a cualquiera que se lo solicite. Miles de personas desean obtener el mensaje de Alice, pero cada una quiere estar segura de la integridad del mensaje. En este contexto, ¿considera que es más adecuado un esquema de integridad basado en MAC o uno basado en firmas digitales? ¿Por qué?

**R16.** ¿Cuál es el propósito de un *nonce* en un protocolo de autenticación de extremo (*endpoint*)?

**R17.** ¿Qué significa decir que un *nonce* es un valor único en la vida (*once-in-a-lifetime*)? ¿En la vida de quién?

**R18.** ¿Es el esquema de integridad de mensajes basado en HMAC susceptible a ataques de reproducción (*playback attacks*)? De ser así, ¿cómo se puede incorporar un *nonce* en el esquema para eliminar esta susceptibilidad?

### Secciones 8.5–8.8

**R19.** Suponga que Bob recibe un mensaje PGP de Alice. ¿Cómo sabe Bob con certeza que fue Alice quien creó el mensaje (y no, por ejemplo, Trudy)? ¿Utiliza PGP un MAC para la integridad de los mensajes?

**R20.** En el registro TLS (*TLS record*), existe un campo para los números de secuencia de TLS. ¿Verdadero o falso?

**R21.** ¿Cuál es el propósito de los *nonces* aleatorios en el *handshake* de TLS?

**R22.** Suponga que una sesión TLS emplea un cifrado por bloques con CBC. Verdadero o falso: el servidor envía al cliente el IV en texto claro.

**R23.** Suponga que Bob inicia una conexión TCP con Trudy, quien se hace pasar por Alice. Durante el *handshake*, Trudy envía a Bob el certificado de Alice. ¿En qué paso del algoritmo de *handshake* de TLS descubrirá Bob que no se está comunicando con Alice?

**R24.** Considere el envío de un flujo de paquetes desde el *Host* A hacia el *Host* B utilizando IPsec. Por lo general, se establecerá una nueva SA para cada paquete enviado en el flujo. ¿Verdadero o falso?

**R25.** Suponga que se ejecuta TCP sobre IPsec entre la sede central y la sucursal en la Figura 8.28. Si TCP retransmite el mismo paquete, entonces los dos paquetes correspondientes enviados por R1 tendrán el mismo número de secuencia en la cabecera ESP. ¿Verdadero o falso?

**R26.** Una SA de IKE y una SA de IPsec son la misma cosa. ¿Verdadero o falso?

**R27.** Considere WEP para 802.11. Suponga que los datos son `10101100` y el flujo de claves (*keystream*) es `1111000`. ¿Cuál es el *ciphertext* resultante?

### Sección 8.9

**R28.** Los filtros de paquetes con estado (*stateful*) mantienen dos estructuras de datos. Nómbrelas y describa brevemente qué hace cada una.

**R29.** Considere un filtro de paquetes tradicional (sin estado o *stateless*). Este filtro de paquetes puede filtrar paquetes basándose en los bits de banderas (*flags*) de TCP, así como en otros campos de cabecera. ¿Verdadero o falso?

**R30.** En un filtro de paquetes tradicional, cada interfaz puede tener su propia lista de control de acceso (*ACL*). ¿Verdadero o falso?

**R31.** ¿Por qué una pasarela de aplicación (*application gateway*) debe trabajar en conjunto con un filtro de *router* para ser efectiva?

**R32.** Los IDS e IPS basados en firmas inspeccionan el interior de los *payloads* de los segmentos TCP y UDP. ¿Verdadero o falso?

## Problemas

**P1.** Utilizando el cifrado monoalfabético de la Figura 8.3, codifique el mensaje «This is an easy problem.». Decodifique el mensaje «rmij’u uamu xyj.».

**P2.** Demuestre que el ataque de *plaintext* conocido de Trudy, en el cual conoce los pares de traducción (*ciphertext*, *plaintext*) de siete letras, reduce el número de sustituciones posibles que deben comprobarse en el ejemplo de la Sección 8.2.1 en un factor aproximado de $10^9$.

**P3.** Considere el sistema polialfabético mostrado en la Figura 8.4. ¿Será suficiente un ataque de *plaintext* elegido capaz de obtener la codificación del mensaje «The quick brown fox jumps over the lazy dog.» para decodificar todos los mensajes? ¿Por qué sí o por qué no?

**P4.** Considere el cifrado por bloques de la Figura 8.5. Suponga que cada cifrado por bloques $T_i$ simplemente invierte el orden de los ocho bits de entrada (de modo que, por ejemplo, `11110000` se convierte en `00001111`). Suponga además que el mezclador (*scrambler*) de 64 bits no modifica ningún bit (de modo que el valor de salida del $m$-ésimo bit es igual al valor de entrada del $m$-ésimo bit).

- **a.** Con $n = 3$ y la entrada original de 64 bits igual a `10100000` repetido ocho veces, ¿cuál es el valor de la salida?
- **b.** Repita el apartado (a), pero cambiando ahora el último bit de la entrada original de 64 bits de `0` a `1`.
- **c.** Repita los apartados (a) y (b), pero suponiendo ahora que el mezclador (*scrambler*) de 64 bits invierte el orden de los 64 bits.

**P5.** Considere el cifrado por bloques de la Figura 8.5. Para una «clave» dada, Alice y Bob necesitarían mantener ocho tablas, cada una de 8 bits por 8 bits. Para que Alice (o Bob) almacene las ocho tablas, ¿cuántos bits de almacenamiento se necesitan? ¿Cómo se compara este número con la cantidad de bits requerida para un cifrado por bloques de 64 bits con tabla completa?

**P6.** Considere el cifrado por bloques de 3 bits de la Tabla 8.1. Suponga que el *plaintext* es `100100100`.

- **a.** Suponga inicialmente que no se utiliza CBC. ¿Cuál es el *ciphertext* resultante?
- **b.** Suponga que Trudy intercepta (*sniffs*) el *ciphertext*. Asumiendo que sabe que se está empleando un cifrado por bloques de 3 bits sin CBC (pero desconoce el cifrado específico), ¿qué puede deducir?
- **c.** Ahora suponga que se utiliza CBC con $\text{IV} = 111$. ¿Cuál es el *ciphertext* resultante?

**P7.**

- **a.** Utilizando RSA, elija $p = 3$ y $q = 11$, y codifique la palabra «dog» cifrando cada letra por separado. Aplique el algoritmo de descifrado a la versión cifrada para recuperar el mensaje original en *plaintext*.
- **b.** Repita el apartado (a), pero ahora cifre «dog» como un único mensaje $m$.

**P8.** Considere RSA con $p = 5$ y $q = 11$.

- **a.** ¿Cuáles son los valores de $n$ y $z$?
- **b.** Sea $e = 3$. ¿Por qué es esta una elección aceptable para $e$?
- **c.** Encuentre un valor $d$ tal que $de = 1 \pmod{z}$ y $d < 160$.
- **d.** Cifre el mensaje $m = 8$ utilizando la clave $(n, e)$. Denote mediante $c$ el *ciphertext* correspondiente. Muestre todo el procedimiento. *Pista:* para simplificar los cálculos, utilice la propiedad:

$$[(a \bmod n) \times (b \bmod n)] \bmod n = (a \times b) \bmod n$$

**P9.** En este problema exploramos el algoritmo de cifrado de clave pública Diffie-Hellman (DH), el cual permite que dos entidades acuerden una clave compartida. El algoritmo DH hace uso de un número primo grande $p$ y de otro número grande $g$ menor que $p$. Tanto $p$ como $g$ se hacen públicos (de modo que un atacante los conocería). En DH, Alice y Bob eligen cada uno de forma independiente claves secretas, $S_A$ y $S_B$, respectivamente. A continuación, Alice calcula su clave pública, $T_A$, elevando $g$ a $S_A$ y tomando luego $\bmod\ p$. De manera similar, Bob calcula su propia clave pública, $T_B$, elevando $g$ a $S_B$ y tomando luego $\bmod\ p$. Alice y Bob intercambian entonces sus claves públicas a través de Internet. Después, Alice calcula la clave secreta compartida $S$ elevando $T_B$ a $S_A$ y tomando luego $\bmod\ p$. De forma análoga, Bob calcula la clave compartida $S'$ elevando $T_A$ a $S_B$ y tomando luego $\bmod\ p$.

- **a.** Demuestre que, en general, Alice y Bob obtienen la misma clave simétrica; es decir, demuestre que $S = S'$.
- **b.** Con $p = 11$ y $g = 2$, suponga que Alice y Bob eligen las claves privadas $S_A = 5$ y $S_B = 12$, respectivamente. Calcule las claves públicas de Alice y de Bob, $T_A$ y $T_B$. Muestre todo el procedimiento.
- **c.** Continuando con el apartado (b), calcule ahora $S$ como la clave simétrica compartida. Muestre todo el procedimiento.
- **d.** Proporcione un diagrama de tiempos que muestre cómo Diffie-Hellman puede ser atacado mediante un ataque *man-in-the-middle*. El diagrama de tiempos debe tener tres líneas verticales: una para Alice, una para Bob y una para la atacante Trudy.

**P10.** Suponga que Alice desea comunicarse con Bob mediante criptografía de clave simétrica utilizando una clave de sesión $K_S$. En la Sección 8.2 aprendimos cómo se puede utilizar la criptografía de clave pública para distribuir la clave de sesión de Alice a Bob. En este problema exploramos cómo distribuir la clave de sesión —sin criptografía de clave pública— utilizando un centro de distribución de claves (*Key Distribution Center*, KDC). El KDC es un servidor que comparte una clave simétrica secreta única con cada usuario registrado. Para Alice y Bob, denote estas claves mediante $K_{A\text{-}KDC}$ y $K_{B\text{-}KDC}$. Diseñe un esquema que utilice el KDC para distribuir $K_S$ a Alice y a Bob. Su esquema debe emplear tres mensajes para distribuir la clave de sesión: un mensaje de Alice al KDC; un mensaje del KDC a Alice; y, finalmente, un mensaje de Alice a Bob. El primer mensaje es $K_{A\text{-}KDC}(A, B)$. Utilizando la notación $K_{A\text{-}KDC}$, $K_{B\text{-}KDC}$, $K_S$, $A$ y $B$, responda a las siguientes preguntas.

- **a.** ¿Cuál es el segundo mensaje?
- **b.** ¿Cuál es el tercer mensaje?

**P11.** Calcule un tercer mensaje, diferente de los dos mensajes de la Figura 8.8, que tenga el mismo *checksum* que los mensajes de la Figura 8.8.

**P12.** Suponga que Alice y Bob comparten dos claves secretas: una clave de autenticación $S_1$ y una clave de cifrado simétrico $S_2$. Amplíe la Figura 8.9 de modo que se proporcionen tanto integridad como confidencialidad.

**P13.** En el protocolo P2P de distribución de archivos BitTorrent (véase el Capítulo 2), el *seed* divide el archivo en bloques y los *peers* redistribuyen los bloques entre sí. Sin ninguna protección, un atacante puede provocar fácilmente el caos en un *torrent* haciéndose pasar por un *peer* benigno y enviando bloques falsos a un pequeño subconjunto de *peers* del *torrent*. Estos *peers* desprevenidos redistribuyen luego los bloques falsos a otros *peers*, los cuales a su vez los redistribuyen a aún más *peers*. Por lo tanto, es fundamental que BitTorrent cuente con un mecanismo que permita a un *peer* verificar la integridad de un bloque, de modo que no redistribuya bloques falsos. Suponga que cuando un *peer* se une a un *torrent*, obtiene inicialmente un archivo `.torrent` de una fuente *totalmente* confiable. Describa un esquema sencillo que permita a los *peers* verificar la integridad de los bloques.

**P14.** El protocolo de enrutamiento OSPF utiliza un MAC en lugar de firmas digitales para proporcionar integridad de mensajes. ¿Por qué cree que se eligió un MAC en lugar de firmas digitales?

**P15.** Considere nuestro protocolo de autenticación de la Figura 8.18 en el cual Alice se autentica ante Bob, y que vimos que funciona bien (es decir, no encontramos fallos en él). Suponga ahora que mientras Alice se autentica ante Bob, Bob también debe autenticarse ante Alice. Proporcione un escenario mediante el cual Trudy, haciéndose pasar por Alice, puede ahora autenticarse ante Bob como Alice. (*Pista:* considere que las secuencias de operaciones del protocolo —una iniciada por Trudy y otra iniciada por Bob— pueden intercalarse de forma arbitraria. Preste especial atención al hecho de que tanto Bob como Alice utilizarán un *nonce*, y que si no se tiene cuidado, el mismo *nonce* puede usarse de forma maliciosa).

**P16.** Una pregunta natural es si podemos utilizar un *nonce* y criptografía de clave pública para resolver el problema de autenticación de extremo de la Sección 8.4. Considere el siguiente protocolo natural: (1) Alice envía el mensaje «Soy Alice» a Bob. (2) Bob elige un *nonce*, $R$, y se lo envía a Alice. (3) Alice utiliza su clave *privada* para cifrar el *nonce* y envía el valor resultante a Bob. (4) Bob aplica la clave pública de Alice al mensaje recibido. Así, Bob calcula $R$ y autentica a Alice.

- **a.** Represente mediante un diagrama este protocolo, utilizando la notación para claves públicas y privadas empleada en el libro de texto.
- **b.** Suponga que no se utilizan certificados. Describa cómo Trudy puede convertirse en una atacante *woman-in-the-middle* interceptando los mensajes de Alice y haciéndose pasar luego por Alice ante Bob.

**P17.** La Figura 8.21 muestra las operaciones que Alice debe realizar con PGP para proporcionar confidencialidad, autenticación e integridad. Represente en un diagrama las operaciones correspondientes que Bob debe realizar sobre el paquete recibido de Alice.

**P18.** Suponga que Alice desea enviar un correo electrónico a Bob. Bob tiene un par de claves pública-privada $(K_B^+, K_B^-)$, y Alice posee el certificado de Bob. Sin embargo, Alice no tiene un par de claves pública-privada. Alice y Bob (y el resto del mundo) comparten la misma función *hash* $H(\cdot)$.

- **a.** En esta situación, ¿es posible diseñar un esquema para que Bob pueda verificar que fue Alice quien creó el mensaje? Si es así, muestre cómo mediante un diagrama de bloques para Alice y Bob.
- **b.** ¿Es posible diseñar un esquema que proporcione confidencialidad al enviar el mensaje de Alice a Bob? Si es así, muestre cómo mediante un diagrama de bloques para Alice y Bob.

**P19.** Considere la salida de Wireshark correspondiente a una porción de una sesión SSL.

- **a.** ¿El paquete 112 de Wireshark es enviado por el cliente o por el servidor?
- **b.** ¿Cuál es la dirección IP y el número de puerto del servidor?
- **c.** Suponiendo que no haya pérdidas ni retransmisiones, ¿cuál será el número de secuencia del siguiente segmento TCP enviado por el cliente?
- **d.** ¿Cuántos registros SSL (*SSL records*) contiene el paquete 112 de Wireshark?
- **e.** ¿Contiene el paquete 112 un *Master Secret*, un *Encrypted Master Secret* o ninguno de los dos?
- **f.** Suponiendo que el campo de tipo de *handshake* ocupa 1 byte y que cada campo de longitud ocupa 3 bytes, ¿cuáles son los valores del primer y del último byte del *Master Secret* (o *Encrypted Master Secret*)?
- **g.** ¿Cuántos registros SSL tiene en cuenta el mensaje de *handshake* cifrado del cliente?
- **h.** ¿Cuántos registros SSL tiene en cuenta el mensaje de *handshake* cifrado del servidor?

*(Captura de pantalla de Wireshark reproducida con permiso de Wireshark Foundation.)*

**P20.** En la Sección 8.6.1 se muestra que, sin números de secuencia, Trudy (como atacante *woman-in-the-middle*) puede causar estragos en una sesión TLS intercambiando segmentos TCP. ¿Puede Trudy lograr algo similar eliminando un segmento TCP? ¿Qué necesita hacer para tener éxito en el ataque de eliminación? ¿Qué efecto producirá?

**P21.** Suponga que Alice y Bob se comunican a través de una sesión TLS. Suponga que un atacante, que no posee ninguna de las claves compartidas, inserta un segmento TCP falso en un flujo de paquetes con el *checksum* y los números de secuencia TCP correctos (así como las direcciones IP y números de puerto correctos). ¿Aceptará TLS en el lado receptor el paquete falso y pasará el *payload* a la aplicación receptora? ¿Por qué sí o por qué no?

**P22.** Las siguientes preguntas de verdadero o falso corresponden a la Figura 8.28.

- **a.** Cuando un *host* en `172.16.1/24` envía un datagrama a un servidor de `Amazon.com`, el *router* R1 cifrará el datagrama utilizando IPsec.
- **b.** Cuando un *host* en `172.16.1/24` envía un datagrama a un *host* en `172.16.2/24`, el *router* R1 cambiará las direcciones de origen y de destino del datagrama IP.
- **c.** Suponga que un *host* en `172.16.1/24` inicia una conexión TCP con un servidor Web en `172.16.2/24`. Como parte de esta conexión, todos los datagramas enviados por R1 tendrán el número de protocolo 50 en el campo de protocolo de la cabecera IPv4 más externa (izquierda).
- **d.** Considere el envío de un segmento TCP desde un *host* en `172.16.1/24` hacia un *host* en `172.16.2/24`. Suponga que la confirmación (*acknowledgment*) de este segmento se pierde, de modo que TCP reenvía el segmento. Debido a que IPsec utiliza números de secuencia, R1 no reenviará el segmento TCP.

**P23.** Considere el ejemplo de la Figura 8.28. Suponga que Trudy es una atacante *woman-in-the-middle* capaz de insertar datagramas en el flujo de datagramas que va de R1 a R2. Como parte de un ataque de reproducción (*replay attack*), Trudy envía una copia duplicada de uno de los datagramas enviados de R1 a R2. ¿Descifrará R2 el datagrama duplicado y lo reenviará a la red de la sucursal? Si no es así, describa en detalle cómo detecta R2 el datagrama duplicado.

**P24.** Proporcione una tabla de filtrado y una tabla de conexiones para un *firewall* con estado (*stateful*) que sea lo más restrictivo posible, pero que cumpla con lo siguiente:

- **a.** Permita que todos los usuarios internos establezcan sesiones Telnet con *hosts* externos.
- **b.** Permita que los usuarios externos naveguen por el sitio Web de la empresa en `222.22.0.12`.
- **c.** Bloquee todo el resto del tráfico entrante y saliente.

La red interna es `222.22/16`. En su solución, suponga que la tabla de conexiones almacena actualmente en caché tres conexiones, todas desde el interior hacia el exterior. Deberá inventar direcciones IP y números de puerto apropiados.

**P25.** Suponga que Alice desea visitar el sitio Web `activist.com` utilizando un servicio similar a Tor. Este servicio emplea dos servidores *proxy* que no cooperan entre sí (*non-colluding*), Proxy1 y Proxy2. Alice obtiene primero los certificados (cada uno con su clave pública) de Proxy1 y Proxy2 desde algún servidor central. Denote mediante $K_1^+(\cdot)$, $K_1^-(\cdot)$, $K_2^+(\cdot)$ y $K_2^-(\cdot)$ el cifrado y descifrado con las claves RSA públicas y privadas.

- **a.** Mediante un diagrama de tiempos, proporcione un protocolo (lo más sencillo posible) que permita a Alice establecer una clave de sesión compartida $S_1$ con Proxy1. Denote mediante $S_1(m)$ el cifrado/descifrado de los datos $m$ con la clave compartida $S_1$.
- **b.** Mediante un diagrama de tiempos, proporcione un protocolo (lo más sencillo posible) que permita a Alice establecer una clave de sesión compartida $S_2$ con Proxy2 *sin revelar su dirección IP a Proxy2*.
- **c.** Suponga ahora que las claves compartidas $S_1$ y $S_2$ ya están establecidas. Mediante un diagrama de tiempos, proporcione un protocolo (lo más sencillo posible y *sin utilizar criptografía de clave pública*) que permita a Alice solicitar una página HTML a `activist.com` *sin revelar su dirección IP a Proxy2* y *sin revelar a Proxy1 qué sitio está visitando*. Su diagrama debe finalizar con una solicitud HTTP llegando a `activist.com`.

---

[← 8.10 Resumen](10%20-%208.10%20-%20Resumen.md) | [Índice Cap. 8](00%20-%20Cap%C3%ADtulo%208%20-%20Seguridad%20en%20redes%20de%20computadoras.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Laboratorios y entrevista →](12%20-%20Laboratorios%20y%20entrevista.md)
