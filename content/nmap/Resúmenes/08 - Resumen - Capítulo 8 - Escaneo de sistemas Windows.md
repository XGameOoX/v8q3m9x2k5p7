# Resumen técnico — Capítulo 8: Escaneo de sistemas Windows

[← Cap. 7](07%20-%20Resumen%20-%20Cap%C3%ADtulo%207%20-%20Escaneo%20de%20servidores%20de%20correo.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 8 completo](../08%20-%20Cap%C3%ADtulo%208%20-%20Escaneo%20de%20sistemas%20Windows.md) | [Cap. 9 →](09%20-%20Resumen%20-%20Cap%C3%ADtulo%209%20-%20Escaneo%20de%20sistemas%20ICS-SCADA.md)

---

## 1. *Fingerprinting* y configuración de seguridad SMB/NetBIOS

| Script NSE | Puertos | Qué obtiene / verifica | Notas técnicas |
| :--- | :--- | :--- | :--- |
| `smb-os-discovery` | `139/tcp`, `445/tcp` | Versión de Windows, *build*, CPE, nombre NetBIOS, dominio, bosque AD, FQDN, *workgroup*, hora del sistema. | Usa `SMB_COM_SESSION_SETUP_ANDX` de SMBv1 **sin autenticación**; menos ruidoso que `-O`. |
| `smb-protocols` | `445/tcp` | Dialectos soportados: `NT LM 0.12` (SMBv1), `2.0.2`, `2.1`, `3.0`, `3.0.2`, `3.1.1`. | Negociación estándar; alerta si SMBv1 está activo. |
| `smb2-capabilities` | `445/tcp` | Capacidades por dialecto SMB2/3 (`Encryption`, `DFS`, `Leasing`, `Multi-credit`). | Lee respuesta `SMB2_COM_NEGOTIATE` sin autenticación. |
| `smb-security-mode` / `smb2-security-mode` | `137/udp`, `139/tcp`, `445/tcp` | Estado de *SMB message signing* (`disabled`, `enabled but not required`, `required`). | Deshabilitado por defecto salvo en Controladores de Dominio (riesgo de *SMB relaying/MitM*; herramientas relacionadas: `smbrelayx.py`, `Responder`). |
| `nbstat` | `137/udp` | Nombre NetBIOS, usuario, dirección MAC; con `-v` lista todos los nombres y sufijos NetBIOS registrados (`<00>`, `<20>`, `<1e>`, `<1d>`, etc.). | Requiere escaneo UDP (`-sU -p137`). |

```bash
$ nmap -p139,445 --script smb-os-discovery <target>
$ nmap -p445 --script smb-protocols,smb2-capabilities <target>
$ nmap -p137,139,445 --script smb-security-mode,smb2-security-mode <target>
$ nmap -sU -p137 -v --script nbstat <target>
```

> [!important] Tráfico TCP filtrado
> Si `139/tcp` y `445/tcp` están bloqueados, varios scripts SMB (`smb-security-mode`, `smb-enum-users`, `smb-enum-shares`) pueden probarse por UDP en el puerto `137` (`nmap -sU -p137 --script ...`).

---

## 2. Enumeración de usuarios, *shares* y sesiones SMB

| Script NSE | Técnica / Requisitos | Comandos y argumentos |
| :--- | :--- | :--- |
| `smb-enum-users` | Enumeración **SAMR** y fuerza bruta **LSA** (más ruidosa). Requiere credenciales en Windows modernos; anónimo en Windows 2000. `-v` añade RID, descripción y *flags*. | `nmap -v -p139,445 --script smb-enum-users <target>`<br>`--script-args samronly=true` o `lsaonly=true` |
| `smb-enum-shares` | Lista recursos compartidos y permisos (`READ`/`WRITE`). Sin credenciales infiere nombres comunes; con cuenta admin muestra ruta local, usuarios y comentarios. | `nmap -p139,445 --script smb-enum-shares --script-args smbusername=Administrator,smbpassword=Password <target>` |
| `smb-enum-sessions` | Basado en `PSLoggedOn.exe` (MSRPC). Lista usuarios con sesión local y sesiones SMB activas (IP origen, inactividad). Requiere privilegios admin en Windows modernos. | `nmap -p445 --script smb-enum-sessions <target>` |
| `smb-brute` | Auditoría de contraseñas SMB con diccionarios de usuarios y contraseñas. | `nmap -p445 --script smb-brute --script-args userdb=users.txt,passdb=passwords.txt <target>` |

---

## 3. Localización de Controladores de Dominio (DC)

| Método | Comando | Indicador de DC |
| :--- | :--- | :--- |
| **Detección LDAP** | `nmap -p389 -sV <target>` | `Microsoft Windows AD LDAP (Domain:..., Site:...)` |
| **Master Browser (*broadcast*)** | `nmap -sn --script broadcast-netbios-master-browser` | IP, nombre de servidor (PDC) y dominio |
| **Servidor DNS local** | `nmap -R -sn google.com --packet-trace -Pn` | Línea `UDP connection requested to <IP>:53` (en redes AD suele ser un DC) |

---

## 4. Detección de vulnerabilidades SMB y puertas traseras

| Script NSE | Vulnerabilidad / CVE | Mecánica de detección |
| :--- | :--- | :--- |
| `smb-vuln-ms08-067` | **MS08-067** (`CVE-2008-4250`) | Comprueba vulnerabilidad RCE en servicio Server (Windows 2000/XP/2003/Vista/2008). |
| `smb-vuln-ms17-010` | **MS17-010 / EternalBlue** (`CVE-2017-0143`) | Se conecta al árbol `IPC$` en SMBv1 y verifica la respuesta para determinar si falta el parche. |
| `smb-vuln-double-pulsar-backdoor` | **DOUBLEPULSAR** (implante SMB) | Envía paquete `TRANS2_SESSION_SETUP`; respuesta con código `0x51` confirma infección activa. |
| `smb2-vuln-uptime` | Parches faltantes por *boot-time* (p. ej. `MS17-010` / `CVE-2017-0147`) | Lee el campo *boot-time* de negociación SMB2/3 (sin alertas IDS/AV) y lo contrasta con fechas de publicación de parches. Solo aplica a Windows previos a *Fall Creators Update* (no funciona en Samba). |

```bash
$ nmap -p445 --script smb-vuln-ms08-067,smb-vuln-ms17-010 <target>
$ nmap -p445 --script smb-vuln-double-pulsar-backdoor <target>
$ nmap -p445 --script smb2-vuln-uptime <target>
$ nmap -p445 --script smb-vuln-* <target>   # Reemplaza al antiguo smb-check-vulns
```

---

## 5. Divulgación de nombres cortos Windows 8.3 en IIS (`iis-short-name-brute`)

- **Alcance:** servidores Microsoft IIS `6.0` a `8.0` vulnerables al carácter virgulilla (`~`).
- **Impacto:** revela nombres cortos Windows 8.3 (6 caracteres + 3 de extensión, p. ej. `backup~1.zip`, `admini~1`) en el *webroot*, facilitando descubrir archivos ocultos o provocar DoS.

```bash
$ nmap -sV --script iis-short-name-brute <target>

# Fuerza bruta posterior de caracteres faltantes (herramienta externa citada)
$ ./8dot3-brute.py -u <target> -d 'DOCUME' -v
```

- Alternativa cuando hay restricciones de métodos HTTP: **IIS ShortName Scanner**.

---

[← Cap. 7](07%20-%20Resumen%20-%20Cap%C3%ADtulo%207%20-%20Escaneo%20de%20servidores%20de%20correo.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 8 completo](../08%20-%20Cap%C3%ADtulo%208%20-%20Escaneo%20de%20sistemas%20Windows.md) | [Cap. 9 →](09%20-%20Resumen%20-%20Cap%C3%ADtulo%209%20-%20Escaneo%20de%20sistemas%20ICS-SCADA.md)
