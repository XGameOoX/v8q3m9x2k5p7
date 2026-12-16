# Resumen técnico — Capítulo 6: Escaneo de bases de datos

[← Cap. 5](05%20-%20Resumen%20-%20Cap%C3%ADtulo%205%20-%20Escaneo%20de%20servidores%20web.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 6 completo](../06%20-%20Cap%C3%ADtulo%206%20-%20Escaneo%20de%20bases%20de%20datos.md) | [Cap. 7 →](07%20-%20Resumen%20-%20Cap%C3%ADtulo%207%20-%20Escaneo%20de%20servidores%20de%20correo.md)

## 1. Referencia rápida de motores, puertos y scripts NSE

| Motor | Puerto estándar | Scripts NSE principales | Librerías / Datos clave |
| --- | --- | --- | --- |
| **MySQL** | `3306/tcp` | `mysql-databases`, `mysql-users`, `mysql-variables`, `mysql-brute`, `mysql-empty-password`, `mysql-audit` | `brute`, `nselib/data/mysql-cis.audit` |
| **Oracle** | `1521/tcp` (`oracle-tns`) | `oracle-brute`, `oracle-sid-brute` | `brute`, `nselib/data/oracle-default-accounts.lst`, `nselib/data/oracle-sids` |
| **MS SQL** | `1433/tcp`, `1434/udp`, `445/tcp` (SMB) | `ms-sql-info`, `ms-sql-brute`, `ms-sql-dump-hashes`, `ms-sql-xp-cmdshell`, `ms-sql-empty-password`, `ms-sql-ntlm-info` | `mssql`, `brute` |
| **MongoDB** | `27017/tcp` | `mongodb-info`, `mongodb-brute`, `mongodb-databases` | `mongodb` |
| **CouchDB** | `5984/tcp` (HTTP) | `couchdb-databases`, `couchdb-stats` | API HTTP REST (`/_all_dbs`, `/_stats/`) |
| **Apache Cassandra** | `9160/tcp` | `cassandra-brute` | `brute` |
| **Redis** | `6379/tcp` | `redis-brute` | `brute` |

- Para servicios ejecutándose en puertos no estándar, combinar `-sV` con el script NSE o indicar el puerto explícitamente con `-p<puerto>`.

## 2. MySQL

### Scripts NSE y argumentos

| Script NSE | Función | Argumentos (`--script-args`) |
| --- | --- | --- |
| `mysql-databases` | Lista las bases de datos de la instancia. | `mysqluser=<user>`, `mysqlpass=<pass>` |
| `mysql-users` | Enumera los usuarios si la cuenta tiene acceso a la tabla `mysql.user`. | `mysqluser=<user>`, `mysqlpass=<pass>` |
| `mysql-variables` | Lista variables de sistema y entorno (versión, SO, rutas, *timeouts*, juegos de caracteres). | `mysqluser=<user>`, `mysqlpass=<pass>` |
| `mysql-brute` | Auditoría por fuerza bruta basada en diccionario (depende de la librería `brute`). | Opciones de librería `brute` |
| `mysql-empty-password` | Comprueba contraseña vacía en las cuentas `root` y `anonymous` (`""`). | Ninguno (lista modificable en el archivo `.nse`) |
| `mysql-audit` | Audita la configuración frente a controles del benchmark CIS MySQL (`PASS`, `FAIL`, `REVIEW`). | `mysql-audit.username`, `mysql-audit.password`, `mysql-audit.filename`, `mysql-audit.fingerprintfile` |

### Comandos de enumeración y auditoría

```bash
# Enumeración autenticada (bases de datos, usuarios, variables)
nmap -p3306 --script mysql-databases --script-args mysqluser=<user>,mysqlpass=<password> <target>
nmap -p3306 --script mysql-users --script-args mysqluser=<username>,mysqlpass=<password> <target>
nmap -p3306 --script mysql-variables --script-args mysqluser=<root>,mysqlpass=<pass> <target>

# Encadenado automático cuando existe contraseña vacía de root
nmap -sV --script mysql-empty-password,mysql-databases,mysql-users,mysql-variables <target>

# Fuerza bruta y comprobación de contraseña vacía
nmap -p3306 --script mysql-brute <target>
nmap -p3306 --script mysql-empty-password <target>

# Detección en puerto no estándar
nmap -p1234 -sV --script mysql-brute <target>

# Auditoría CIS de configuración
nmap -p3306 --script mysql-audit \
  --script-args 'mysql-audit.username="<username>",mysql-audit.password="<password>",mysql-audit.filename=/usr/local/share/nmap/nselib/data/mysql-cis.audit' \
  <target>
```

### Mecánica interna y personalización

- **Encadenamiento de credenciales**: si no se pasan `mysqluser` y `mysqlpass`, scripts como `mysql-databases`, `mysql-users` y `mysql-variables` reutilizan automáticamente las credenciales obtenidas en la misma ejecución por `mysql-empty-password` o `mysql-brute`.
- **Usuarios personalizados en `mysql-empty-password.nse`**: editar la tabla local en el archivo del script:
  ```lua
  -- Por defecto: local users = {"", "root"}
  local users = {"plesk", "root", "cpanel", "test", "db"}
  ```
- **Personalización de `mysql-audit`**:
  - Añadir cuentas administrativas adicionales en `<nmap_path>/nselib/data/mysql-cis.audit` modificando `local ADMIN_ACCOUNTS={"root", "debian-sys-maint", "<otra>"}`.
  - Cargar archivos de reglas propios mediante `mysql-audit.fingerprintfile`. Formato de regla Lua:
    ```lua
    test {
      id="3.1",
      desc="Skip symbolic links",
      sql="SHOW variables WHERE Variable_name = 'log_error' AND Value IS NOT NULL",
      check=function(rowstab)
        return { status = not(isEmpty(rowstab[1])) }
      end
    }
    ```

## 3. Oracle

### Scripts NSE, argumentos y archivos de datos

| Script NSE | Función | Argumentos (`--script-args`) | Archivo de datos por defecto |
| --- | --- | --- | --- |
| `oracle-sid-brute` | Enumera nombres SID válidos mediante diccionario contra el servicio TNS *listener* (`oracle-tns` o `1521/tcp`). | `oraclesids=<ruta>` | `<nmap_path>/nselib/data/oracle-sids` |
| `oracle-brute` | Fuerza bruta de credenciales contra un SID específico (depende de la librería `brute`). | `oracle-brute.sid=<SID>`, `userdb=<ruta>`, `passdb=<ruta>` | `nselib/data/oracle-default-accounts.lst` |

### Comandos

```bash
# 1. Enumerar nombres SID contra TNS listener
nmap -sV --script oracle-sid-brute <target>
nmap -sV --script oracle-sid-brute --script-args oraclesids=/ruta/sids.txt <target>

# 2. Fuerza bruta de credenciales contra un SID conocido
nmap -sV --script oracle-brute --script-args oracle-brute.sid=TEST <target>
nmap --script oracle-brute --script-args oracle-brute.sid=TEST,userdb=<userdb>,passdb=<passdb> <target>
```

- `oracle-brute` utiliza la base de datos integrada de cuentas predeterminadas si no se especifican `userdb` y `passdb`.

## 4. Microsoft SQL Server (MS SQL)

### Scripts NSE

| Script NSE | Función | Notas clave |
| --- | --- | --- |
| `ms-sql-info` | Obtiene nombre del servidor Windows, instancia, versión, producto, *service pack*, parches, puerto TCP/UDP y estado de clúster. | Consulta SQL Server Browser (`1434/udp`), sonda directa (`1433/tcp`) o *pipes* SMB (`445/tcp`). |
| `ms-sql-brute` | Auditoría por fuerza bruta de credenciales contra MS SQL. | Depende de las librerías `mssql` y `brute`. |
| `ms-sql-empty-password` | Comprueba si la cuenta `sa` tiene contraseña vacía. | Soporta transporte directo (`1433/tcp`) y *pipes* SMB (`445/tcp`). |
| `ms-sql-dump-hashes` | Extrae hashes de contraseñas en formato compatible con John the Ripper. | No escribe directamente a archivo; requiere parsear la salida estándar. |
| `ms-sql-xp-cmdshell` | Verifica si `xp_cmdshell` está habilitado y ejecuta comandos del sistema operativo. | Comando por defecto: `ipconfig /all`. |
| `ms-sql-ntlm-info` | Extrae información previa a la autenticación (NetBIOS, DNS y `Product_Version`) en instancias con NTLM habilitado. | Envía una solicitud NTLM sobre MS-TDS malformada para provocar una respuesta NTLMSSP. |

### Argumentos comunes (`mssql` y scripts)

| Argumento (`--script-args`) | Efecto |
| --- | --- |
| `mssql.instance-name=<nombre>` | Especifica una instancia concreta (obligatorio al operar vía *pipes* SMB en puerto `445/tcp`). |
| `mssql.instance-all` | Opera sobre todas las instancias descubiertas (obligatorio como alternativa a `mssql.instance-name` vía SMB). |
| `mssql.scanned-ports-only` | Restringe los scripts `ms-sql-*` a conectarse únicamente a los puertos incluidos en el escaneo original. |
| `mssql.username=<user>`, `mssql.password=<pass>` | Credenciales para la librería `mssql` (usadas en `ms-sql-xp-cmdshell`, etc.). |
| `username=<user>`, `password=<pass>` | Credenciales explícitas pasadas a `ms-sql-dump-hashes`. |
| `ms-sql-xp-cmdshell.cmd="<comando>"` | Define el comando de sistema a ejecutar mediante `xp_cmdshell`. |

### Comandos

```bash
# Información del servidor (puerto estándar y vía pipes SMB)
nmap -p1433 --script ms-sql-info <target>
nmap -sV -p445 --script ms-sql-info --script-args mssql.instance-name=MSSQLSERVER -v <target>
nmap -sV -p445 --script ms-sql-info --script-args mssql.instance-all -v <target>

# Limitar scripts ms-sql-* solo a puertos escaneados
nmap -p1433 --script ms-sql-* --script-args mssql.scanned-ports-only -v <target>

# Fuerza bruta (directo y vía SMB)
nmap -p1433 --script ms-sql-brute <target>
nmap -p445 --script ms-sql-brute --script-args mssql.instance-all <target>

# Contraseña vacía de sa (directo y vía SMB)
nmap -p1433 --script ms-sql-empty-password -v <target>
nmap -sV -p445 --script ms-sql-empty-password --script-args mssql.instance-all -v <target>

# Volcado de hashes (encadenado con sa vacía o con credenciales)
nmap -p1433 --script ms-sql-empty-password,ms-sql-dump-hashes <target>
nmap -p1433 --script ms-sql-dump-hashes --script-args username=<user>,password=<password> <target>

# Ejecución de comandos con xp_cmdshell
nmap -p1433 --script ms-sql-xp-cmdshell --script-args 'mssql.username="<user>",mssql.password="<password>"' <target>
nmap -p1433 --script ms-sql-xp-cmdshell --script-args 'ms-sql-xp-cmdshell.cmd="<command>",mssql.username="<user>",mssql.password=""' <target>
nmap -p1433 --script ms-sql-xp-cmdshell,ms-sql-empty-password <target>

# Información NTLM sin autenticación
nmap -p1433 --script ms-sql-ntlm-info <target>
```

> [!important] Restricciones y comportamiento interno en MS SQL
> - **Puertos fuera de alcance**: los scripts `ms-sql-brute`, `ms-sql-config.nse`, `ms-sql-empty-password`, `ms-sql-hasdbaccess.nse`, `ms-sql-info.nse`, `ms-sql-query.nse`, `ms-sql-tables.nse` y `ms-sql-xp-cmdshell.nse` pueden intentar conectarse a puertos no especificados inicialmente en `-p` salvo que se utilice `mssql.scanned-ports-only`.
> - **Cuenta `sa` en `ms-sql-brute`**: el usuario `sa` no está incluido en la lista de usuarios predeterminada de Nmap; debe añadirse manualmente al diccionario para auditarlo.
> - **Otros protocolos con divulgación NTLM**: la misma técnica previa a la autenticación aplica mediante `http-ntlm-info`, `smtp-ntlm-info`, `telnet-ntlm-info`, `nntp-ntlm-info` y `pop3-ntlm-info`.

## 5. MongoDB

### Scripts NSE (`27017/tcp`, librería `mongodb`)

| Script NSE | Función | Salida destacada |
| --- | --- | --- |
| `mongodb-info` | Extrae metadatos de compilación (`bits`, `version`, `gitVersion`, `sysInfo`) y estado del servidor (`mem`, `globalLock`, `uptime`, conexiones). | Bloques `MongoDB Build info` y `Server status`. |
| `mongodb-brute` | Realiza auditoría de credenciales por fuerza bruta y detecta instancias sin autenticación habilitada. | `No authentication needed` si el control de acceso está desactivado. |
| `mongodb-databases` | Lista las bases de datos de la instancia junto con su tamaño en disco (`sizeOnDisk`, `empty`, `totalSize`). | Nombres de bases de datos (`local`, `admin`, `test`, etc.). |

### Comandos

```bash
nmap -p27017 --script mongodb-info <target>
nmap -p27017 --script mongodb-brute <target>
nmap -p27017 --script mongodb-databases <target>
```

- Por defecto, MongoDB no habilita el control de acceso; si no se configuran usuarios y roles manualmente, `mongodb-brute` informa ausencia de autenticación y `mongodb-databases` enumera las bases de datos directamente.

## 6. CouchDB

### Scripts NSE (`5984/tcp`, API HTTP)

| Script NSE | Endpoint consultado | Función |
| --- | --- | --- |
| `couchdb-databases` | `/_all_dbs` | Lista todas las bases de datos disponibles parseando el arreglo JSON devuelto (p. ej. `["nmap","packtpub"]`). |
| `couchdb-stats` | `/_stats/` | Recupera estadísticas en tiempo de ejecución (peticiones HTTP por método y código de estado, bases de datos abiertas, descriptores de archivo, tiempo de petición) e indica si la autenticación está deshabilitada (`admin party`). |

### Comandos

```bash
nmap -p5984 --script couchdb-databases <target>
nmap -p5984 --script couchdb-stats <target>
```

- En instalaciones expuestas sin autenticación, los URIs administrativos de la interfaz web relevantes para inspección son `/_utils/`, `/_utils/status.html` y `/_utils/config.html`.

## 7. Apache Cassandra y Redis

### Comparativa de scripts NSE

| Motor | Puerto estándar | Script NSE | Dependencia | Comportamiento ante ausencia de autenticación |
| --- | --- | --- | --- | --- |
| **Apache Cassandra** | `9160/tcp` | `cassandra-brute` | Librería `brute` | Sin autenticación por defecto; devuelve `Any username and password would do, 'default' was used to test`. |
| **Redis** | `6379/tcp` | `redis-brute` | Librería `brute` | Solo admite autenticación por contraseña (sin usuarios); si no está configurada devuelve `Server does not require authentication`. |

### Comandos

```bash
# Apache Cassandra: fuerza bruta y detección de acceso sin autenticación
nmap -p9160 --script cassandra-brute <target>

# Redis: fuerza bruta de contraseña y detección de instancia abierta
nmap -p6379 --script redis-brute <target>
```

---

[← Cap. 5](05%20-%20Resumen%20-%20Cap%C3%ADtulo%205%20-%20Escaneo%20de%20servidores%20web.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 6 completo](../06%20-%20Cap%C3%ADtulo%206%20-%20Escaneo%20de%20bases%20de%20datos.md) | [Cap. 7 →](07%20-%20Resumen%20-%20Cap%C3%ADtulo%207%20-%20Escaneo%20de%20servidores%20de%20correo.md)
