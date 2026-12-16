# Resumen técnico — Capítulo 5: Escaneo de servidores web

[← Cap. 4](04%20-%20Resumen%20-%20Cap%C3%ADtulo%204%20-%20Tareas%20de%20reconocimiento.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 5 completo](../05%20-%20Cap%C3%ADtulo%205%20-%20Escaneo%20de%20servidores%20web.md) | [Cap. 6 →](06%20-%20Resumen%20-%20Cap%C3%ADtulo%206%20-%20Escaneo%20de%20bases%20de%20datos.md)

---

## 1. Métodos HTTP soportados y riesgosos (`http-methods`, `http-trace`)

La mayoría de scripts de este capítulo usan las librerías configurables `http` y `httpspider` (Apéndice A).

```bash
# Probar todos los métodos predefinidos (GET, HEAD, POST, OPTIONS, TRACE, DELETE, CONNECT, PUT)
$ nmap -p80,443 --script http-methods --script-args http-methods.test-all=true <target>

# Comprobar individualmente el código de respuesta de cada método anunciado por OPTIONS
$ nmap -sV --script http-methods --script-args http-methods.retest <target>

# Probar una ruta base diferente a '/'
# nmap -sV --script http-methods --script-args http-methods.url-path=/mypath/ <target>

# Verificación de TRACE / riesgo XST (Cross-Site Tracing)
$ nmap -sV --script http-methods,http-trace --script-args http-methods.retest <target>
$ nmap -sV --script http-methods,http-trace --script-args http-methods.retest,http-trace.path=/secret/,http-methods.url-path=/secret/ <target>
```

| Método | Riesgo técnico principal |
| :--- | :--- |
| `TRACE` | Susceptible a **XST** (*Cross-Site Tracing*); puede exponer *cookies* `httpOnly` o cabeceras reflejadas. |
| `CONNECT` | Permite abusar del servidor como proxy web no autorizado. |
| `PUT` / `DELETE` | Modificación o borrado de archivos si los permisos son inseguros. |

> [!important] Limitación de `OPTIONS`
> Que `OPTIONS` anuncie un método no garantiza que sea accesible (puede estar filtrado), y `TRACE` podría estar activo sin figurar en `OPTIONS`. Usar siempre `http-methods.retest` o `http-methods.test-all`.

---

## 2. Descubrimiento de archivos, directorios y aplicaciones (`http-enum`)

Usa la base de datos de huellas `/nselib/data/http-fingerprints.lua` (tablas Lua con `category`, `probes`, `matches`) para detectar rutas, backups, paneles, READMEs y versiones.

```bash
$ nmap -sV --script http-enum <target>
$ nmap -sV --script http-enum --script-args http-enum.basepath=/web/ <target>
$ nmap -sV --script http-enum --script-args http-enum.displayall <target>
$ nmap -sV --script http-enum --script-args http-enum.fingerprintfile=./myfingerprints.txt <target>
$ nmap -sV --script http-enum --script-args http-enum.nikto-db-path=<path_to_nikto_db> <target>
```

---

## 3. Auditoría de credenciales HTTP y formularios web

### Autenticación HTTP (`Basic`, `Digest`, `NTLM`) — `http-brute`

Usa `/nselib/data/usernames.lst` y `/nselib/data/passwords.lst` mediante las librerías `unpwdb` y `brute` (Apéndice B).

```bash
$ nmap -p80 --script http-brute <target>
$ nmap -sV --script http-brute --script-args userdb=/var/usernames.txt,passdb=/var/passwords.txt <target>
$ nmap -sV --script http-brute --script-args brute.firstOnly <target>
$ nmap -sV --script http-brute --script-args unpwdb.timelimit=0 <target>     # Sin límite (o 60m)
```

| Configuración `brute` | Comportamiento |
| :--- | :--- |
| `brute.mode=user` | Para cada usuario en `userdb`, prueba todas las contraseñas de `passdb`. |
| `brute.mode=pass` | Para cada contraseña en `passdb`, prueba todos los usuarios de `userdb`. |
| `brute.mode=creds,brute.credfile=./creds.txt` | Prueba pares usuario/contraseña de un archivo. |
| *Timeouts* por plantilla | `-T1`/`-T2`/`-T3`: **10 min** \| `-T4`: **5 min** \| `-T5`: **3 min**. |

### Formularios web y CMS (`http-form-brute`, WordPress, Joomla)

- `http-form-brute` detecta campos automáticamente (soporta WordPress, Joomla!, Django, Drupal, MediaWiki, WebSphere). Definir `http-form-brute.passvar` desactiva la autodetección.
- `http-joomla-brute` gestiona automáticamente el token dinámico de seguridad de Joomla.

```bash
# Formulario genérico
$ nmap -sV --script http-form-brute <target>
$ nmap -sV --script http-form-brute --script-args http-form-brute.passvar=contrasenia,http-form-brute.uservar=usuario,http-form-brute.onsuccess=Exito <target>

# WordPress
$ nmap -sV --script http-wordpress-brute --script-args http-wordpress-brute.threads=5,http-wordpress-brute.hostname="jolly.coffee",http-wordpress-brute.uri="/hidden-wp-login.php",http-wordpress-brute.uservar=usuario,http-wordpress-brute.passvar=pasguord <target>

# Joomla
$ nmap -sV --script http-joomla-brute --script-args http-joomla-brute.threads=5,http-joomla-brute.uservar=usuario,http-joomla-brute.passvar=pasguord <target>
```

---

## 4. Detección y *fingerprinting* de WAF / IPS (`http-waf-detect`, `http-waf-fingerprint`)

- `http-waf-detect`: compara una petición `GET` limpia con peticiones que incluyen sondas en parámetros aleatorios para detectar cambios de código HTTP (p. ej. `403`) o cuerpo.
- `http-waf-fingerprint`: identifica productos (Cloudflare, Imperva Incapsula, ModSecurity, USP-SES, Cisco ACE XML Gateway) mediante cabeceras y *cookies*.

```bash
$ nmap -sV --script http-waf-detect,http-waf-fingerprint <target>
$ nmap -sV --script http-waf-detect --script-args="http-waf-detect.detectBodyChanges" <target>
$ nmap -sV --script http-waf-detect --script-args="http-waf-detect.aggro" <target>
$ nmap -p80 --script http-waf-fingerprint --script-args http-waf-fingerprint.intensive=1 <target>
$ nmap -p80 --script http-waf-detect,http-waf-fingerprint --script-args http-waf-detect.uri=/webapp/,http-waf-fingerprint.root=/webapp/ <target>
```

---

## 5. Detección de vulnerabilidades XSS e inyección SQL

| Script NSE | Mecánica de detección | Limitaciones / Notas |
| :--- | :--- | :--- |
| `http-unsafe-output-escaping` | Rastrea parámetros e inserta `ghz%3Ehzx%22zxc%27xcv` para detectar reflexión sin codificar de `>`, `"`, `'`. | Requiere verificación manual. |
| `http-phpself-xss` | Rastrea archivos `.php` y prueba sanitización de `$_SERVER["PHP_SELF"]` anexando una sonda reflejada a la URI. | Aplica a servidores PHP; *spidering* limitado por defecto (`maxdepth=3`, `maxpagecount=20`). |
| `http-xssed` | Consulta la base de datos pública `xssed.com` por reportes previos (corregidos y sin corregir). | Pasivo / dependencia externa. |
| `http-sql-injection` | Rastrea formularios y URIs con parámetros; busca errores SQL listados en `/nselib/data/http-sql-errors.lst` (fuzzdb). | **No detecta *blind SQLi***; usar `sqlmap` para pruebas booleanas, basadas en tiempo, `UNION` o *stacked queries*. |

```bash
$ nmap -sV --script http-unsafe-output-escaping <target>
$ nmap -sV --script http-phpself-xss,http-unsafe-output-escaping <target>
$ nmap -sV --script http-xssed <target>
$ nmap -sV --script http-sql-injection <target>
```

---

## 6. Credenciales por defecto en aplicaciones web (`http-default-accounts`)

Usa `/nselib/data/http-default-accounts-fingerprints.lua` (tablas Lua con campos `name`, `category`, `paths`, `target_check`, `login_combos`, `login_check`).

```bash
$ nmap -sV --script http-default-accounts <target>
$ nmap -sV --script http-default-accounts --script-args http-default-accounts.category=routers <target>
$ nmap -sV --script http-default-accounts --script-args http-default-accounts.basepath=/web/ <target>
$ nmap -sV --script http-default-accounts --script-args http-default-accounts.fingerprintfile=./more-signatures.txt <target>
```

- **Categorías disponibles:** `web`, `routers` (*Router*), `voip`, `security`, `industrial` (ICS), `printer`, `storage`, `virtualization`, `console`.

---

## 7. Políticas *cross-domain* inseguras (`http-cross-domain-policy`)

Analiza `/crossdomain.xml` (Flash/Java/Reader) y `/clientaccesspolicy.xml` (Silverlight) en busca de comodines (`*`) o permisos excesivos que habiliten CSRF o lectura de datos por terceros.

```bash
$ nmap --script http-cross-domain-policy <target>

# Comprobar si alguno de los dominios de confianza está disponible para registro
$ nmap --script http-cross-domain-policy --script-args http-cross-domain-policy.domain-lookup=true <target>
```

---

## 8. Repositorios de código fuente expuestos (`http-git`, `http-svn-*`)

| Script NSE | Objetivo | Información extraída |
| :--- | :--- | :--- |
| `http-git` | `/.git/` expuesto | Descripción, *remotes*, coincidencias en `.git/config`, último *commit*, tipo de proyecto. |
| `http-svn-info` | Repositorios Subversion | URL raíz, UUID, revisión, autor y fecha del último cambio. |
| `http-svn-enum` | Repositorios Subversion | Enumeración de usuarios a partir de *logs* de *commits*. |

```bash
$ nmap -sV --script http-git <target>
$ nmap -sV --script http-svn-info <target>
$ nmap -p443 --script http-svn-enum <target>
```

---

## 9. Auditoría SSL/TLS y *cipher suites* (`ssl-enum-ciphers` y familia `ssl*`)

`ssl-enum-ciphers` enumera versiones SSLv3/TLS, algoritmos de cifrado, compresión, preferencia del servidor, advertencias (p. ej. 3DES/SWEET32) y calificación de fortaleza.

```bash
$ nmap -sV --script ssl-enum-ciphers <target>
$ nmap -p443 --script ssl* <target>   # Ejecuta toda la familia de scripts SSL/TLS
```

| Script SSL NSE | Comprobación / CVE |
| :--- | :--- |
| `ssl-ccs-injection` | CCS Injection (`CVE-2014-0224`) |
| `ssl-cert` | Metadatos del certificado SSL/TLS |
| `ssl-cert-intaddr` | Direcciones IP privadas filtradas en el certificado |
| `ssl-dh-params` | Logjam (`CVE-2015-4000`) |
| `ssl-heartbleed` | Heartbleed (`CVE-2014-0160`) |
| `ssl-poodle` | POODLE (`CVE-2014-3566`) |
| `sslv2-drown` | DROWN (`CVE-2015-3197`, `CVE-2016-0703`, `CVE-2016-0800`) |

---

[← Cap. 4](04%20-%20Resumen%20-%20Cap%C3%ADtulo%204%20-%20Tareas%20de%20reconocimiento.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 5 completo](../05%20-%20Cap%C3%ADtulo%205%20-%20Escaneo%20de%20servidores%20web.md) | [Cap. 6 →](06%20-%20Resumen%20-%20Cap%C3%ADtulo%206%20-%20Escaneo%20de%20bases%20de%20datos.md)
