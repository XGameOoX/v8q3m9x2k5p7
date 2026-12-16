# Resumen técnico — Capítulo 10: Escaneo de mainframes

[← Cap. 9](09%20-%20Resumen%20-%20Cap%C3%ADtulo%209%20-%20Escaneo%20de%20sistemas%20ICS-SCADA.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 10 completo](../10%20-%20Cap%C3%ADtulo%2010%20-%20Escaneo%20de%20mainframes.md) | [Cap. 11 →](11%20-%20Resumen%20-%20Cap%C3%ADtulo%2011%20-%20Optimizaci%C3%B3n%20de%20escaneos.md)

---

## 1. Matriz de servicios IBM z/OS y scripts NSE

Todos los scripts de este capítulo utilizan la librería NSE `brute` (paralelismo, *wordlists* y opciones de ejecución configurables) y, en los servicios de terminal, la librería `tn3270`.

| Subsistema z/OS | Puertos / Servicio disparador | Script NSE | Función |
| :--- | :--- | :--- | :--- |
| **CICS** | `23/tcp`, `992/tcp` o servicio `tn3270` | `cics-enum` | Enumera IDs de transacción CICS válidos. |
| **CICS (CESL/CESN)** | `23/tcp`, `992/tcp` o servicio `tn3270` | `cics-user-enum` | Enumera IDs de usuario CICS en pantalla SSO CESL/CESN. |
| **JES NJE** | `175/tcp` o servicio `nje` | `nje-node-brute` | Descubre el nombre del nodo destino (`OHOST`). |
| **TSO** | `23/tcp`, `992/tcp`, `623/tcp` o `tn3270` | `tso-enum` | Enumera IDs de usuario TSO válidos (máx. 7 caracteres, no inician con número). |
| **TSO** | `23/tcp`, `992/tcp` o `tn3270` | `tso-brute` | Auditoría de contraseñas en cuentas TSO. |
| **VTAM** | `23/tcp`, `992/tcp` o `tn3270` | `vtam-enum` | Enumera IDs de aplicación VTAM (`applid`, máx. 8 bytes). |

---

## 2. Enumeración en CICS (`cics-enum`, `cics-user-enum`)

### IDs de transacción CICS (`cics-enum`)

Usa una lista integrada de transacciones CICS estándar de IBM. Por defecto accede mediante el comando `cics`.

```bash
$ nmap -sV --script cics-enum <target>
$ nmap -sV --script cics-enum --script-args cics-enum.path="cics-screenshots/" <target>
$ nmap -sV --script cics-enum --script-args cics-enum.user=user,cics-enum.pass=password <target>
$ nmap -sV --script cics-enum --script-args cics-enum.commands="exit;logon applid(cics42)" <target>
```

| Argumento `cics-enum` | Efecto |
| :--- | :--- |
| `cics-enum.path` | Guarda capturas de las pantallas de aplicación válidas en el directorio indicado. |
| `cics-enum.user` / `.pass` | Credenciales para enumeración autenticada. |
| `cics-enum.commands` | Secuencia personalizada de comandos/macros VTAM para llegar a CICS. |

### IDs de usuario CICS en CESL/CESN (`cics-user-enum`)

```bash
$ nmap -sV --script cics-user-enum <target>
$ nmap -sV --script cics-user-enum --script-args cics-user-enum.commands="exit;logon applid(cics42)" <target>
$ nmap -sV --script cics-user-enum --script-args cics-user-enum.transaction="CESN" <target>
```

- `cics-user-enum.transaction`: cambia la transacción de inicio de sesión entre `CESL` (por defecto) y `CESN` u otra personalizada.

---

## 3. Descubrimiento de nodos JES NJE (`nje-node-brute`)

- **Mecánica:** construye el paquete de *handshake* NJE de **33 bytes** (tipo de registro, `RHOST`, `RIP`, `OHOST`, `OIP`, respuesta) e itera nombres de nodo destino (`OHOST`) verificando el campo de respuesta.
- Solo existe un `OHOST` válido por nodo, por lo que conviene combinarlo con `brute.firstonly`.

```bash
$ nmap -sV --script nje-node-brute <target>
$ nmap -p 175 --script nje-node-brute --script-args hostlist=nje_names.txt,brute.firstonly <target>
```

---

## 4. Enumeración y auditoría de cuentas TSO (`tso-enum`, `tso-brute`)

### Enumeración de usuarios (`tso-enum`)

Emula pantalla `TN3270` y evalúa el mensaje de error `IKJ56420I Userid <user ID> not authorized to use TSO` para distinguir usuarios válidos.

```bash
$ nmap -sV --script tso-enum <target>
$ nmap -sV --script tso-enum --script-args tso-enum.commands="logon applid(tso)" <target>
```

### Auditoría de contraseñas (`tso-brute`)

Detecta cuentas sin permiso TSO, cuentas bloqueadas y usuarios con sesión activa.

```bash
$ nmap -sV --script tso-brute <target>
$ nmap -sV --script tso-brute --script-args tso-brute.always_logon <target>
```

> [!warning] Usuarios con sesión activa
> Por defecto, `tso-brute` marca las cuentas conectadas como `<skipped> - User logged on. Skipped.` para no interrumpir sesiones. Activar `tso-brute.always_logon` intentará iniciar sesión y **expulsará al usuario activo** si acierta la contraseña.

---

## 5. Listado de aplicaciones VTAM (`vtam-enum`)

Enumera IDs de aplicación VTAM (`applid`, p. ej. `TSO`, `CICSTS51`; longitud máxima de 8 bytes) y permite guardar capturas de las pantallas descubiertas.

```bash
$ nmap -sV --script vtam-enum <target>
$ nmap -sV --script vtam-enum --script-args vtam-enum.path=/screens/ <target>
$ nmap -sV --script vtam-enum --script-args vtam-enum.commands="exit;logon applid(logos)" <target>
```

---

[← Cap. 9](09%20-%20Resumen%20-%20Cap%C3%ADtulo%209%20-%20Escaneo%20de%20sistemas%20ICS-SCADA.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 10 completo](../10%20-%20Cap%C3%ADtulo%2010%20-%20Escaneo%20de%20mainframes.md) | [Cap. 11 →](11%20-%20Resumen%20-%20Cap%C3%ADtulo%2011%20-%20Optimizaci%C3%B3n%20de%20escaneos.md)
