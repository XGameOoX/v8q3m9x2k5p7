# Resumen técnico — Capítulo 7: Escaneo de servidores de correo

[← Cap. 6](06%20-%20Resumen%20-%20Cap%C3%ADtulo%206%20-%20Escaneo%20de%20bases%20de%20datos.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 7 completo](../07%20-%20Cap%C3%ADtulo%207%20-%20Escaneo%20de%20servidores%20de%20correo.md) | [Cap. 8 →](08%20-%20Resumen%20-%20Cap%C3%ADtulo%208%20-%20Escaneo%20de%20sistemas%20Windows.md)

---

## 1. Mapa rápido de protocolos, puertos y scripts NSE

| Protocolo | Puertos estándar | Scripts NSE principales | Propósito técnico |
| :--- | :--- | :--- | :--- |
| **SMTP** | `25`, `465`, `587` | `smtp-open-relay`, `smtp-brute`, `smtp-strangeport`, `smtp-enum-users`, `smtp-ntlm-info` | Detección de *open relays*, auditoría de credenciales, servidores no autorizados, enumeración de usuarios y *fingerprinting* NTLM. |
| **IMAP** | `143`, `993` | `imap-brute`, `imap-capabilities` | Auditoría de credenciales y consulta de capacidades (RFC 3501). |
| **POP3** | `110`, `995` | `pop3-brute`, `pop3-capabilities` | Auditoría de credenciales y consulta de capacidades (RFC 2449). |

---

## 2. Detección de *open relays* SMTP (`smtp-open-relay`)

Ejecuta 16 combinaciones predefinidas de `MAIL FROM` y `RCPT TO` para comprobar si el servidor permite retransmisión abierta sin autenticación. Se dispara en puertos `25`, `465`, `587` o servicios `smtp`, `smtps`, `submission`. Si recibe respuesta `503` (autenticación requerida), finaliza.

```bash
# Prueba estándar con detalle de combinaciones exitosas (-v)
$ nmap -sV --script smtp-open-relay -v <target>

# Personalizar IP, dominio, remitente y destinatario de prueba
$ nmap -sV --script smtp-open-relay --script-args smtp-open-relay.ip=<ip> <target>
$ nmap -sV --script smtp-open-relay --script-args smtp-open-relay.domain=<domain> <target>
$ nmap -sV --script smtp-open-relay -v --script-args smtp-open-relay.to=<dest>,smtp-open-relay.from=<src> <target>
```

| Argumento | Función |
| :--- | :--- |
| `smtp-open-relay.ip` | Define una IP alternativa para las pruebas. |
| `smtp-open-relay.domain` | Define un dominio alternativo. |
| `smtp-open-relay.from` / `.to` | Fija remitente y destinatario reales para verificar entrega efectiva. |

---

## 3. Enumeración de usuarios SMTP (`smtp-enum-users`)

Consulta existencia de cuentas mediante los comandos SMTP `RCPT`, `VRFY` y `EXPN` (p. ej., `250` usuario válido frente a `550 User unknown`).

```bash
$ nmap -p25 --script smtp-enum-users <target>
$ nmap -p25 --script smtp-enum-users --script-args smtp-enum-users.methods={VRFY,EXPN,RCPT} <target>
$ nmap -p25 --script smtp-enum-users --script-args smtp-enum-users.domain=<domain> <target>
```

- **Requisitos:** solo funciona en servidores SMTP que **no** exigen autenticación previa.
- **Dependencia:** usa la librería `unpwdb` (configurable según Apéndice B). No escribe resultados directamente a archivo; requiere parseo externo.

---

## 4. Detección y monitorización de servidores SMTP no autorizados (`smtp-strangeport`)

Compara los puertos donde `-sV` identifica un servicio SMTP contra los puertos estándar (`25`, `465`, `587`). Cualquier otro puerto genera alerta de posible servidor *rogue* o *malware*.

```bash
$ nmap -sV --script smtp-strangeport <target>
```

### Flujo de monitorización continua con Ndiff y `cron`

1. Generar línea base XML:
   ```bash
   $ nmap -oX /usr/local/share/nmap-mailmon/base.xml -sV -p- -Pn <target>
   ```
2. Ejecutar periódicamente vía `cron` un script Bash que lanza `nmap -oX newscanresults.xml -sV -Pn -p- -T4 --script smtp-strangeport <target>`, compara con `ndiff base.xml newscanresults.xml > ndiff.log` y envía correo con `mail` si el *diff* tiene líneas (`wc -l > 0`).

---

## 5. Auditoría de contraseñas (SMTP, IMAP y POP3)

Los tres scripts comparten los diccionarios por defecto `/nselib/data/usernames.lst` y `/nselib/data/passwords.lst` y dependen de la librería configurable `brute` (Apéndice B).

| Script | Puerto habitual | Métodos de autenticación soportados | Comando base |
| :--- | :---: | :--- | :--- |
| `smtp-brute` | `25` | `LOGIN`, `PLAIN`, `CRAM-MD5`, `DIGEST-MD5`, `NTLM` | `nmap -p25 --script smtp-brute <target>` |
| `imap-brute` | `143` | `LOGIN`, `PLAIN`, `CRAM-MD5`, `DIGEST-MD5`, `NTLM` | `nmap -p143 --script imap-brute <target>` |
| `pop3-brute` | `110` | Autenticación POP3 estándar | `nmap -p110 --script pop3-brute <target>` |

> [!important] Nombres de usuario FQDN
> La mayoría de los servidores de correo requieren nombres de usuario en formato completo (*FQDN*, p. ej. `usuario@dominio.com`). Ejecutar estos scripts con las listas por defecto rara vez arroja resultados; conviene suministrar diccionarios personalizados vía argumentos de `brute`.

---

## 6. Obtención de capacidades (IMAP y POP3)

| Script | Protocolo / RFC | Comando interno | Comandos Nmap |
| :--- | :--- | :--- | :--- |
| `imap-capabilities` | IMAP / IMAPS (RFC 3501) | `CAPABILITY` | `nmap -p143,993 --script imap-capabilities <target>`<br>`nmap -sV -p1234 --script imap-capabilities <target>` |
| `pop3-capabilities` | POP3 / POP3S (RFC 2449) | `CAPA` (también busca cadena `implementation` y políticas del sitio) | `nmap -p110 --script pop3-capabilities <target>`<br>`nmap -sV --script pop3-capabilities <target>` |

- Usar `-sV` permite activar ambos scripts cuando IMAP o POP3 corren en puertos no estándar.

---

## 7. *Fingerprinting* de servidores SMTP con autenticación NTLM (`smtp-ntlm-info`)

Envía una petición de autenticación con credenciales nulas/malformadas; el servidor responde con un mensaje `NTLMSSP` que divulga sin autenticación previa:
- `Target_Name`, `NetBIOS_Domain_Name`, `NetBIOS_Computer_Name`
- `DNS_Domain_Name`, `DNS_Computer_Name`, `DNS_Tree_Name`
- `Product_Version` (versión de *build* del SO)

```bash
$ nmap -p25,465,587 --script smtp-ntlm-info --script-args smtp-ntlm-info.domain=<target_domain> <target>
```

- **Técnica extensible a otros protocolos con NTLM:** `http-ntlm-info`, `telnet-ntlm-info`, `nntp-ntlm-info` y `pop3-ntlm-info`.

---

[← Cap. 6](06%20-%20Resumen%20-%20Cap%C3%ADtulo%206%20-%20Escaneo%20de%20bases%20de%20datos.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 7 completo](../07%20-%20Cap%C3%ADtulo%207%20-%20Escaneo%20de%20servidores%20de%20correo.md) | [Cap. 8 →](08%20-%20Resumen%20-%20Cap%C3%ADtulo%208%20-%20Escaneo%20de%20sistemas%20Windows.md)
