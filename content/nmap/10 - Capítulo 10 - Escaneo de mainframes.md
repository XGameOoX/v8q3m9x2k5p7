# Capítulo 10: Escaneo de mainframes

[← Capítulo 9](09%20-%20Cap%C3%ADtulo%209%20-%20Escaneo%20de%20sistemas%20ICS-SCADA.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 11 →](11%20-%20Cap%C3%ADtulo%2011%20-%20Optimizaci%C3%B3n%20de%20escaneos.md)

Aunque se suponía que los *mainframes* y su uso desaparecerían en el mundo actual, la realidad es que un gran número de empresas sigue dependiendo de ellos para procesar enormes volúmenes de datos. Esto significa que permanecerán vigentes durante aún más tiempo, incluso con la existencia de tecnologías en la nube (*cloud*) de bajo coste. En particular, Nmap carecía inicialmente del soporte necesario para identificar y escanear *mainframes* de forma adecuada. Sin embargo, gracias al arduo trabajo de *Soldier of FORTRAN* (<https://github.com/mainframed>), esto ya no es así.

Este capítulo te presentará las librerías y los scripts disponibles para trabajar con *mainframes* de IBM, en concreto con el sistema operativo **z/OS**. El sistema operativo insignia de IBM está diseñado para operaciones de gran volumen teniendo presentes la seguridad y la estabilidad. Aprenderás a recopilar información y a lanzar ataques de enumeración y de fuerza bruta contra este tipo de sistemas antiguos, pero todavía muy presentes.

En este capítulo cubriremos las siguientes recetas:

- Listado de ID de transacción **Customer Information Control System** (**CICS**) en *mainframes* de IBM
- Enumeración de ID de usuario CICS para la pantalla de inicio de sesión CESL/CESN
- Fuerza bruta de nombres de nodo JES **Network Job Entry** (**NJE**) en z/OS
- Enumeración de ID de usuario TSO en z/OS
- Ataques de fuerza bruta contra cuentas TSO
- Listado de pantallas de aplicación **Virtual Telecommunications Access Method** (**VTAM**)

## Listado de ID de transacción CICS en mainframes IBM

Los ID de transacción CICS de los *mainframes* de IBM se pueden enumerar. Estos ID de transacción se utilizan para buscar el programa correspondiente que se invoca.

En la siguiente receta aprenderás a enumerar los ID de transacción CICS.

### Cómo hacerlo...

Abre la terminal e introduce el siguiente comando de Nmap:

```bash
$ nmap --script cics-enum -sV <target>
```

La salida contendrá los resultados del script `cics-enum`, que enumera los ID de transacción válidos dentro del sistema escaneado:

```text
PORT   STATE SERVICE
23/tcp open  tn3270
| cics-enum:
|   Accounts:
|     CBAM: Valid - CICS Transaction ID
|     CETR: Valid - CICS Transaction ID
|     CEST: Valid - CICS Transaction ID
|     CMSG: Valid - CICS Transaction ID
|     CEDA: Valid - CICS Transaction ID
|     DSNC: Valid - CICS Transaction ID
|_  Statistics: Performed 31 guesses in 114 seconds, average tps: 0
```

### Cómo funciona...

El comando de Nmap `nmap --script cics-enum -sV <target>` lanza el script NSE `cics-enum` cuando se identifica el servicio `tn3270`. Esta regla de ejecución se activa cuando los puertos TCP `23` y `992` están abiertos o si el motor de detección de versiones identifica el servicio `tn3270` en cualquiera de los puertos. De forma predeterminada, utiliza una lista integrada de ID de transacción CICS habituales extraída de la documentación de IBM en <https://www.ibm.com/support/knowledgecenter/en/SSGMCP_5.2.0/com.ibm.cics.ts.systemprogramming.doc/topics/dfha726.html>.

### Hay más...

El script puede almacenar capturas de pantalla de las pantallas de aplicación válidas que se hayan identificado configurando el argumento de script `cics-enum.path` con un directorio local donde guardará dichas capturas:

```bash
$ nmap -sV --script cics-enum --script-args cics-enum.path="cics-screenshots/" <target>
```

Además, puedes utilizar autenticación en este proceso estableciendo los argumentos de script `cics-enum.user` y `cics-enum.pass`, tal como se muestra a continuación:

```bash
$ nmap -sV --script cics-enum --script-args cics-enum.user=user,cics-enum.pass=password <target>
```

El script utilizará el comando CICS `cics` para intentar acceder a CICS. Sin embargo, si necesitas establecer otros comandos o macros VTAM, utiliza el argumento de script `cics-enum.commands` de la siguiente manera:

```bash
$ nmap -sV --script cics-enum --script-args cics-enum.commands="exit;logon applid(cics42)" <target>
```

Estas opciones adicionales hacen que Nmap resulte útil en escenarios que no utilizan configuraciones predeterminadas.

## Enumeración de ID de usuario CICS para la pantalla de inicio de sesión CESL/CESN

CESN y CESL son transacciones de inicio de sesión único (*single sign-on*) en CICS. En estas pantallas, los usuarios introducen sus credenciales. Como atacantes, es posible enumerar ID de usuario válidos para autenticarse en el *mainframe*.

En la siguiente receta aprenderás a usar Nmap para enumerar ID de usuario CICS en pantallas de inicio de sesión CESL/CESN.

### Cómo hacerlo...

Para encontrar ID de usuario válidos en la pantalla de inicio de sesión CESL/CESN, utiliza el siguiente comando de Nmap:

```bash
$ nmap -sV --script cics-user-enum <target>
```

Si el script encuentra un ID de usuario válido, lo incluirá en los resultados de la siguiente forma:

```text
PORT   STATE SERVICE
23/tcp open  tn3270
| cics-user-enum:
|   Accounts:
|     PLAGUE: Valid - CICS User ID
|_  Statistics: Performed 31 guesses in 114 seconds, average tps: 0
```

### Cómo funciona...

El comando `nmap -sV --script cics-user-enum <target>` lanza el script NSE `cics-user-enum` cuando los puertos TCP `23` y `992` están abiertos o si se detecta el servicio `tn3270` en cualquier puerto. Este script se conecta a la pantalla de inicio de sesión CESL/CESN e intenta un ataque de diccionario para enumerar ID de usuario CICS válidos. Se utiliza el motor `brute` para que el script emplee la base de datos interna de nombres de usuario de Nmap de la lista integrada de transacciones CICS disponible en <https://www.ibm.com/support/knowledgecenter/en/SSGMCP_5.2.0/com.ibm.cics.ts.systemprogramming.doc/topics/dfha726.html>.

### Hay más...

De forma predeterminada, el script utiliza el comando `cics` para acceder a CICS, pero puedes personalizarlo mediante el argumento de script `cics-user-enum.commands`:

```bash
$ nmap -sV --script cics-user-enum --script-args cics-user-enum.commands="exit;logon applid(cics42)" <target>
```

La transacción `CESL`, y en ocasiones `CESN`, se utiliza para invocar la pantalla de inicio de sesión. Si necesitas establecer un ID de transacción diferente, usa el argumento de script `cics-user-enum.transaction`:

```bash
$ nmap -sV --script cics-user-enum --script-args cics-user-enum.transaction="CESN" <target>
```

No olvides cambiar el valor de la transacción si no obtienes los resultados correctos.

## Fuerza bruta de nombres de nodo JES NJE en z/OS

La comunicación entre nodos NJE requiere intercambiar el nombre del cliente y el nombre del nodo de destino. Aunque el nombre del cliente puede establecerse de forma arbitraria, el valor OHOST o nombre de nodo suele ser desconocido. Con Nmap, puedes intentar adivinar un nombre de nodo válido realizando un ataque de fuerza bruta.

Esta receta presenta el script `nje-node-brute`, que permite la enumeración por fuerza bruta de JES NJE en z/OS.

### Cómo hacerlo...

Abre la terminal e introduce el siguiente comando de Nmap para aplicar fuerza bruta al nombre del nodo de destino:

```bash
$ nmap -sV --script nje-node-brute <target>
```

El script devolverá cualquier nombre de nodo válido encontrado siguiendo el formato de salida de la librería NSE `brute`:

```text
PORT    STATE SERVICE REASON
175/tcp open  nje     syn-ack
| nje-node-brute:
|   Node Name:
|     POTATO:CACTUS - Valid credentials
|_  Statistics: Performed 6 guesses in 14 seconds, average tps: 0
```

### Cómo funciona...

En z/OS NJE, el paquete de *handshake* está formado por 33 bytes que contienen el tipo de registro, el nombre del cliente (RHOST), la dirección IP (RIP), el nombre de destino (OHOST), la IP de destino (OIP) y el valor de respuesta. El script `nje-node-brute` genera este paquete iterando a través de la lista de posibles contraseñas —que, en este caso, incluye los nombres de nodo de destino— para intentar encontrar un valor válido. NJE indica en el campo de respuesta si el nombre de nodo de destino utilizado es correcto o no.

El puerto predeterminado habitual para NJE es el puerto TCP `175`, pero el script puede ejecutarse automáticamente cuando la detección de versiones está habilitada. Dado que el script utiliza la librería NSE `brute`, admite todas las funciones presentes en los scripts habituales de la categoría `brute`, como el paralelismo y todas las opciones de configuración en tiempo de ejecución.

### Hay más...

La lista de nombres de *host* de los nodos que se va a utilizar puede definirse mediante el argumento de script `nje-node-brute.hostlist`, de la siguiente manera:

```bash
nmap --script=nje-node-brute --script-args=hostlist=nje_names.txt -p 175 <target>
```

No olvides que solo existe un valor para el nombre de destino (OHOST). Puedes utilizar el argumento de librería `brute.firstonly` para detener la ejecución del script en cuanto se encuentre el primer valor.

## Enumeración de ID de usuario TSO en z/OS

En los *mainframes* de IBM (z/OS), el panel de inicio de sesión de TSO revela información sobre los usuarios autorizados a través de mensajes de error. Los atacantes pueden aprovechar esta información para enumerar ID de usuario válidos del sistema.

Esta receta muestra cómo enumerar **ID de usuario TSO** de z/OS con Nmap.

### Cómo hacerlo...

Para enumerar ID de usuario TSO en z/OS con Nmap, introduce el siguiente comando:

```bash
$ nmap -sV --script tso-enum <target>
```

Todos los usuarios válidos aparecerán listados en la salida del script:

```text
PORT   STATE SERVICE VERSION
23/tcp open  tn3270  IBM Telnet TN3270
| tso-enum:
|   TSO User ID:
|     TSO User:PETE -  Valid User ID
|     TSO User:YOLI -  Valid User ID
|     TSO User:PABLO -  Valid User ID
|_  Statistics: Performed 6 guesses in 3 seconds, average tps: 2
```

El script emula una pantalla `TN3270`. A continuación, veremos cómo puede configurarse si necesitamos comandos adicionales o diferentes para acceder a la pantalla de inicio de sesión de TSO.

### Cómo funciona...

El script `tso-enum` utiliza la librería NSE `TN3270` para emular la pantalla del *mainframe* y lee los mensajes de error para determinar si un usuario es válido o no. El script lista todos los usuarios válidos encontrados en el formato tradicional empleado por la librería NSE `brute`:

```text
|_    TSO User:PABLO -  Valid User ID
```

El error mostrado en la pantalla de TSO, que los scripts detectan al validar los ID de usuario, es el siguiente:

```text
IKJ56420I Userid <user ID> not authorized to use TSO
```

Los ID de usuario TSO no pueden superar los siete caracteres ni comenzar por un número, por lo que el espacio de caracteres es limitado y vulnerable a ataques de fuerza bruta o de diccionario. El comando de Nmap `nmap -sV --script tso-enum` inicia el script NSE `tso-enum` cuando se detecta el protocolo `tn3270` o si los puertos TCP `23`, `992` o `623` están abiertos.

### Hay más...

El script puede configurarse para usar comandos personalizados con el fin de invocar el panel de inicio de sesión de TSO si fuera necesario:

```bash
$nmap -sV --script tso-enum --script-args tso-enum.commands="logon applid(tso)" <target>
```

El script `tso-enum` utiliza internamente la librería NSE `brute`, por lo que dispone de todas las características del motor de fuerza bruta, como listas de palabras (*wordlists*) personalizables y paralelismo.

## Ataques de fuerza bruta contra cuentas TSO en z/OS

Las cuentas TSO de z/OS suelen utilizar identificadores fáciles de adivinar mediante ataques de fuerza bruta o de diccionario. Es posible automatizar el procedimiento de inicio de sesión e intentar ataques de fuerza bruta contra la propia contraseña, por lo que debemos tener en cuenta que las cuentas TSO con contraseñas débiles están en riesgo.

En esta receta aprenderás a lanzar ataques de auditoría de contraseñas por fuerza bruta contra cuentas TSO de z/OS.

### Cómo hacerlo...

Para comenzar a realizar ataques de fuerza bruta sobre cuentas TSO de z/OS, ejecuta simplemente el siguiente comando de Nmap:

```bash
$ nmap -sV --script tso-brute <target>
```

Si tenemos suerte, el script devolverá credenciales válidas que podremos utilizar en la pantalla de inicio de sesión de TSO. Las credenciales válidas aparecerán listadas indicando si algún usuario tiene una sesión iniciada:

```text
23/tcp open  tn3270  syn-ack IBM Telnet TN3270
| tso-brute:
|   Node Name:
|     IBMUSER:<skipped> - User logged on. Skipped.
|     ZERO:<skipped> - User logged on. Skipped.
|     COOL:secret - Valid credentials
|_  Statistics: Performed 6 guesses in 6 seconds, average tps: 1
Final times for host: srtt: 96305 rttvar: 72303  to: 385517
```

### Cómo funciona...

El comando `-sV --script tso-brute` indica a Nmap que realice un ataque de fuerza bruta sobre cuentas con credenciales débiles cuando se detecta el protocolo `tn3270`. El script es bastante robusto y detecta distintas situaciones, como cuentas sin permisos para usar TSO, usuarios con sesión iniciada y cuentas bloqueadas. Dado que los ID de usuario están limitados a una longitud máxima de siete caracteres, es factible aplicar fuerza bruta contra estas cuentas.

Si un usuario tiene una sesión iniciada, el script omitirá automáticamente la cuenta para evitar expulsar al usuario de su sesión. El script marcará esas cuentas como válidas, pero no realizará intentos de inicio de sesión:

```text
IBMUSER:<skipped> - User logged on. Skipped.
```

### Hay más...

El script puede configurarse para adivinar las contraseñas de cuentas válidas que aún tienen una sesión iniciada estableciendo el argumento de script `tso-brute.always_logon`:

```bash
 $ nmap -sV --script tso-brute --script-args tso-brute.always_logon <target>
```

Solo recuerda que, si se encuentra la contraseña, el usuario será expulsado de su sesión.

## Listado de pantallas de aplicación VTAM

Muchos *mainframes* utilizan pantallas VTAM para acceder a aplicaciones como CICS, IMS, TSO y otras. Dado que los ID de aplicación están limitados a tan solo 8 bytes, es posible aplicarles fuerza bruta para localizar pantallas VTAM.

La siguiente receta te mostrará cómo usar Nmap para aplicar fuerza bruta y listar los ID de aplicación VTAM válidos.

### Cómo hacerlo...

Para enumerar ID de aplicación VTAM, utiliza el siguiente comando de Nmap:

```bash
$ nmap -sV --script vtam-enum <target>
```

Todos los ID de aplicación VTAM encontrados se listarán debajo de la salida del script `vtam-enum`:

```text
PORT   STATE SERVICE VERSION
23/tcp open  tn3270  IBM Telnet TN3270
| vtam-enum:
|   VTAM Application ID:
|     applid:TSO - Valid credentials
|     applid:CICSTS51 - Valid credentials
|_  Statistics: Performed 14 guesses in 5 seconds, average tps: 2
```

Además, para evitar depender de herramientas externas, el script puede guardar capturas de pantalla (*screenshots*) de los ID de transacción válidos.

### Cómo funciona...

El comando `-sV --script vtam-enum` indica a Nmap que intente aplicar fuerza bruta a los ID de aplicación VTAM cuando se detecta el protocolo `tn3270` o si los puertos TCP `23` y `992` están abiertos. El script puede guardar las pantallas de las aplicaciones VTAM válidas y ofrece la posibilidad de personalizar los comandos de acceso a VTAM. Dado que los ID de aplicación están limitados a un máximo de 8 bytes, es factible aplicarles fuerza bruta. De forma predeterminada, el script utiliza una lista interna, aunque puedes emplear tu propia lista mediante argumentos.

### Hay más...

El script puede configurarse para almacenar localmente capturas de las pantallas VTAM mediante el argumento de script `vtam-enum.path`:

```bash
 $ nmap -sV --script vtam-enum --script-args vtam-enum.path=/screens/ <target>
```

Los comandos para acceder a VTAM también pueden configurarse mediante el argumento de script `vtam-enum.commands` si necesitas personalizarlos:

```bash
 $ nmap -sV --script vtam-enum --script-args vtam-enum.commands="exit;logon applid(logos)" <target>
```

Por último, recuerda que el script utiliza la librería `brute` y que todas las opciones del motor de fuerza bruta están disponibles, incluido el paralelismo.

---

[← Capítulo 9](09%20-%20Cap%C3%ADtulo%209%20-%20Escaneo%20de%20sistemas%20ICS-SCADA.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Capítulo 11 →](11%20-%20Cap%C3%ADtulo%2011%20-%20Optimizaci%C3%B3n%20de%20escaneos.md)
