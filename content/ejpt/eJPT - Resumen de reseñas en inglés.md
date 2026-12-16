---
tags: [ejpt, certificaciones, pentesting, preparacion]
fecha: 2026-12-07
fuentes: 55 enlaces de reseñas en inglés (22 leídas, 33 inaccesibles)
relacionado: "[[eJPT - Resumen de reseñas en español]]"
---

# eJPT: resumen de reseñas en inglés

Esta nota resume las reseñas en inglés de la eJPT (INE Security) que se pudieron leer. Se centra en **qué herramientas dominar** y **qué servicios y puertos aparecen**. Es la continuación de [[eJPT - Resumen de reseñas en español]].

> [!warning] Antes de leer
> - **Solo se pudieron leer 22 de los 55 enlaces.** Medium e InfoSec Write-ups bloquean las lecturas automáticas (HTTP 403) y varios blogs ya no existen (404). La lista está en la sección 9.
> - **Ninguna reseña da números de puerto.** Los puertos de la tabla de servicios son los estándar.
> - **Dos reseñas son de 2026, posteriores a la actualización de INE** (Soflaky, junio 2026, y Khush M, mayo 2026). Las dos hablan de **45 preguntas**. Es la primera confirmación de primera mano del cambio. Sus datos están marcados con 🆕.

---

## 1. Fuentes leídas

### eJPTv2 y 2026

| Autor | Fecha | Versión | Nota | Tiempo | Enlace |
|---|---|---|---|---|---|
| 🆕 Mahmoud Elganzory (Soflaky) | 06/2026 | 2026 | 91 % | 4,5 h | [soflaky](https://soflaky.github.io/Portfolio/ejpt.html) |
| 🆕 Khush M | 01/05/2026 | 2026 | 88 % | 6–10 h de trabajo | [khush-613](https://khush-613.github.io/posts/ejpt-my-first-cert-and-what-i-actually-think/) |
| Navaneeth M S | 13/09/2025 | v2 | aprobado | 25 h con descansos | [navnee1h](https://navnee1h.github.io/posts/ejpt-passed) |
| HAMZAOUI Mohamed | 27/03/2025 | v2 | — | — | [ishamzaoui](https://ishamzaoui.github.io/posts/eJPTv2-Certification-Achieve) |
| Muhammad Abdullah | 08/01/2025 | v2 | aprobado | — | [iabdullah](https://iabdullah.vercel.app/posts/ejpt-exam-review) |
| Vigneshwar Sundararajan | 23/12/2024 | v2 | 94 % | 6 h | [vgnshwar](https://vgnshwar.rocks/blog/ejpt-experience/) |
| Moetez Ben Abdallah | examen 10/2024 | v2 | aprobado | ~9 h | [moetezbenabdallah](https://moetezbenabdallah.github.io/posts/eJPT-Review/) |
| Yasir Mehmood (le0pard) | 24/07/2024 | v2 | aprobado | ~10 h | [le0pard](https://le0pard.vercel.app/blog/INE-eJPTv2-Exam-Review-July-2024) |
| blueh0rse | 10/04/2024 | v2 | aprobado | — | [blueh0rse](https://blueh0rse.github.io/posts/ejpt-review) |
| Natan Maia Morette | 10/12/2023 | v2 | aprobado | — | [nmmorette](https://nmmorette.github.io/posts/2023/12/review-ejptv2-junior-penetration-tester) |
| Abdulrahman Alomairah | 08/09/2023 | v2 | aprobado | — | [alomairah](https://alomairah.com/blog/ejptv2) |
| S4MY9 | 09/05/2023 | v2 | aprobado | < 4 h | [s4my9](https://s4my9.github.io/posts/ejptv2) |
| x3m1sec | — | v2 | 98 % | 4–6 h | [x3m1sec](https://x3m1sec.gitbook.io/notes/my-certifications/ejpt/ejptv2) |
| xhuntr3ss | — | v2 | aprobado | — | [xhuntr3ss](https://xhuntr3ss.gitbook.io/xhuntr3sss-hack-vault/usd-vault/vaultusd-cert-reviews/ejpt-review-english) |
| l4nk0n3 | — | v2 | — | — | [l4nk0n3](https://l4nk0n3.gitbook.io/whoami-l4nk0n3/en/certifications/ejptv2/preparation) |
| pwnaisec (solo metadatos) | 16/06 | v2 | 88 % | — | [hashnode](https://hashnode.com/posts/how-i-passed-ejptv2-with-88-on-my-first-attempt/6a31530a39a1a4e40087b00b) |

### eJPT v1 (antes de 2023)

| Autor | Fecha | Nota | Tiempo | Enlace |
|---|---|---|---|---|
| Iván Santos (HackCommander) | 01/09/2022 | 20/20 | ~10 h | [hackcommander](https://blog.hackcommander.com/posts/2022/09/01/ejpt-certification-review) |
| Navaneeth Sivakumar | 27/06/2021 | aprobado | 4 h | [navisk13](https://navisk13.github.io/blog/2021/ejpt) |
| Andrew Roderos | 30/05/2021 | aprobado | 5 h 19 min | [andrewroderos](https://andrewroderos.com/passed-ejpt/) |
| Lily Clark (INE) | 23/02/2021 | 14/20 → 17/20 en el reintento | — | [INE blog](https://ine.com/blog/my-ejpt-experience-lily-clark) |
| Eno Leriand (0x3n0) | 21/12/2020 | 18/20 | ~6 h | [0x3n0](https://0x3n0.github.io/Exam-eJPT) |
| mstreet | 23/09/2020 | aprobado | — | [mstreet97](https://mstreet97.github.io/2020/09/23/eLearnSecurity-eJPT-review.html) |

---

## 2. Formato del examen

| Aspecto | eJPTv2 (2023–2025) | 🆕 Versión 2026 | v1 (hasta 2022) |
|---|---|---|---|
| Duración | 48 h | 48 h | 72 h |
| Preguntas | 35 | **~45** (Soflaky, Khush) | 20 |
| Aprobado | 70 % global **y un mínimo por dominio** (le0pard) | 70 % | 15/20 |
| Entorno | Kali en el navegador (tarda ~5 min en arrancar) | Igual | VPN con `.ovpn` |
| Red | DMZ más red interna a la que se pivota | DMZ más red interna, **pivot por un host con doble interfaz** | Varias redes con *routing* |
| Material inicial | Letter of Engagement y Lab Guidelines | — | `.pcap`, lista de usuarios, lista de contraseñas y `.ovpn` |

**Pesos por dominio en la v2** (le0pard y nmmorette):

| Dominio | Peso |
|---|---|
| Assessment Methodologies | 25 % |
| Host & Network Auditing | 25 % |
| **Host & Network Penetration Testing** | **35 %** |
| Web Application Penetration Testing | 15 % |

Khush M (2026) publica sus notas por dominio: Assessment Methodologies 94 %, Host & Network Pentesting 90 %, Web App 85 % y Auditing 80 %. Los cuatro dominios se mantienen en 2026.

**Detalles prácticos que no estaban en la nota en español:**
- **No te dan las IP.** Tienes que descubrir los hosts tú mismo (navnee1h).
- **Algunas respuestas son dinámicas** y cambian si reinicias la máquina. Respóndelas en cuanto las tengas (x3m1sec).
- **No puedes cambiar una respuesta** una vez enviada. Comprueba bien la ruta de cada flag (vgnshwar).
- **No dejes parada una máquina**, porque pierdes lo que hayas hecho en ella (vgnshwar).
- **Te pueden quitar puntos si no demuestras el pivoting**, aunque ninguna pregunta lo pida directamente (vgnshwar).
- Unas 5–6 máquinas. Vigneshwar comprometió 4 de 6 y aun así respondió todo.
- No hay IDS ni SIEM (le0pard).
- Revisa la distribución de teclado en las Lab Guidelines (xhuntr3ss).
- 🆕 Las preguntas de la DMZ y de la red interna aparecen mezcladas. Salta las que todavía no puedes responder y vuelve a ellas después de pivotar (Khush).

---

## 3. Herramientas: en cuáles centrarte ⭐

La columna "Fuentes" cuenta en cuántas de las 22 reseñas leídas aparece cada herramienta.

### 3.1 Imprescindibles

| Herramienta | Fuentes | Comentarios de los autores |
|---|---|---|
| **Metasploit** (`msfconsole`, `msfvenom`, `route`, `portfwd`, `portproxy`) | **11/22** | x3m1sec: "es esencial". xhuntr3ss pivota con `route`, `portfwd` y `portproxy`. Vigneshwar escanea por TCP a través del pivot con un módulo de Metasploit. le0pard recomienda usarlo "si hace falta" |
| **Nmap** (incluidos los scripts NSE) | **9/22** | le0pard recomienda los scripts *intrusive*. xhuntr3ss: **escanea TODOS los puertos** |

### 3.2 Muy recomendadas

| Herramienta | Fuentes | Para qué |
|---|---|---|
| **Hydra** | 4 | Fuerza bruta contra SMB y SSH (Soflaky). Vigneshwar sacó la contraseña de Administrator por SMB |
| **John the Ripper / Hashcat** | 4 / 3 | Crackear hashes |
| **Burp Suite** | 4 | Web |
| **SQLmap** | 3 | Inyección SQL |
| **Dirb / Gobuster** | 3 | Fuzzing de directorios |
| **WPScan** | 2 (+1 en práctica) | WordPress |
| **enum4linux / smbclient** | 2 | Enumerar SMB |
| **msfvenom** | 2 | Generar payloads |

### 3.3 Complementarias
- **xfreerdp**: RDP a Windows (Soflaky, 2026).
- **Wireshark**: análisis de `.pcap`. Pesaba mucho en la v1 (HackCommander, Roderos, Moetez).
- **Nikto**: Moetez.
- **Netcat** y **curl / cliente FTP**: reverse shells y transferencia de ficheros.
- **OWASP ZAP, Nessus, fping**: en la v1 (0x3n0).
- **sublist3r** y Google dorking: reconocimiento (x3m1sec).
- **Proxychains**: pivoting (HackCommander).

### 3.4 Diccionarios que se citan (xhuntr3ss)
`rockyou.txt`, `common_users.txt`, `unix_users.txt`, `unix_passwords.txt` y `directory-list-2.3-small/medium.txt`.

> [!tip] Truco de Vigneshwar
> Si una pregunta tipo test pide una contraseña, copia las 4 opciones en un fichero y úsalo como diccionario con Hydra.

### 3.5 Lo que NO necesitas ❌
- **Programar** en C++ o Python. El módulo de programación del curso no entra (HackCommander y navisk13).
- **Herramientas de fuera.** Las de la Kali del examen bastan (xhuntr3ss).
- **Port forwarding complejo** en la máquina pivot. A Vigneshwar le bastó Metasploit.
- **Cheatsheets con respuestas o walkthroughs** (navnee1h).
- Muchas herramientas. "Tools are not the most important things": entiende lo que haces (iabdullah).

> [!tip] Prioridad de estudio (coincide con la nota en español)
> 1. **Metasploit**: explotación, Meterpreter, `route` / `autoroute`, `portfwd` y `msfvenom`.
> 2. **Nmap** a todos los puertos, con detección de versiones y scripts NSE.
> 3. **Hydra + John / Hashcat** con los diccionarios de Kali.
> 4. **Web**: Dirb / Gobuster, WPScan, SQLmap y Burp.
> 5. **SMB**: enum4linux, smbclient y fuerza bruta contra Administrator.

---

## 4. Servicios y puertos ⭐

> [!important]
> Ninguna reseña da números de puerto. "Explícito" significa que el autor nombra el servicio. "Temario" significa que viene del temario del curso PTSv2 que lista x3m1sec. "Inferido" significa que se deduce de la herramienta.

| Servicio / tecnología | Puerto estándar | Quién lo menciona | Tipo |
|---|---|---|---|
| **SMB** (fuerza bruta, EternalBlue, PsExec) | 139, 445 | 🆕 Soflaky, Vigneshwar, x3m1sec, HackCommander, 0x3n0 | Explícito |
| **HTTP / web** | 80, 443, 8080 | Casi todas | Explícito |
| **WordPress** | 80/443 | 🆕 Soflaky, ishamzaoui (WPScan), nmmorette (práctica) | Explícito |
| **Otros CMS** | 80/443 | 🆕 Soflaky ("CMS"), HackCommander (V-CMS, v1) | Explícito |
| **SSH** | 22 | 🆕 Soflaky (Hydra), x3m1sec | Explícito / temario |
| **FTP** | 21 | 🆕 Soflaky, x3m1sec | Explícito / temario |
| **RDP** | 3389 | 🆕 Soflaky (xfreerdp) | Inferido |
| **WinRM** | 5985/5986 | x3m1sec | Temario |
| **WebDAV** (IIS) | 80/443 | x3m1sec (explotación con Metasploit) | Temario |
| **SQL / MySQL** | 3306 | x3m1sec ("SQL") | Temario |
| **Werkzeug** (RCE) | 5000 habitual | HackCommander (v1) | Explícito |
| **DNS, ARP** | 53 | HackCommander (v1) | Explícito |
| **Drupal** | 80/443 | Reseña de InfoSec Write-ups 2025 (solo por el resumen del buscador) | No verificado |

**Qué sacar de aquí:** las dos reseñas de 2026 confirman **WordPress y CMS, SMB, SSH, FTP y RDP**, con **escalada en Linux y en Windows**. Cuadra con la nota en español. Lo nuevo en inglés es **WinRM y WebDAV** (temario), **EternalBlue y PsExec** sobre SMB, y **Werkzeug** en la v1.

---

## 5. Temas clave

1. **Enumeración**: la mencionan todas. Escanea todos los puertos y busca ficheros ocultos.
2. **Pivoting**: fue lo más difícil para S4MY9 y xhuntr3ss lo considera crítico. 🆕 En 2026 es obligatorio a través de un host con doble interfaz. Si no lo demuestras, pierdes puntos.
3. **Fuerza bruta y crackeo de hashes**: SMB, SSH y logins web.
4. **Escalada de privilegios en Linux y Windows**: SUID y "busca lo sencillo" (Vigneshwar).
5. 🆕 **Recolección de credenciales y transferencia de ficheros** (Soflaky).
6. **Web**: SQLi, XSS y ataques a formularios de login.
7. **Análisis de `.pcap`**: importante en la v1, ahora mucho menos.

---

## 6. Recursos de preparación

### Cursos y rutas
- **INE – Penetration Testing Student (PTS)**: todas las reseñas lo usan. Haz los **labs black box** aunque te saltes lecciones. iabdullah recomienda dedicar al menos 20 h a los dos labs críticos de Host & Network PT antes de mirar la solución.
- **TryHackMe – Jr Penetration Tester** (le0pard y HackCommander).
- **Lab "Find the Secret Server"** de INE, para el routing (navisk13 y HackCommander).
- Vídeos: TheCyberMentor y John Hammond (iabdullah, Lily Clark). Simulaciones de examen de **xerosec**, Cryproot y Zunder (xhuntr3ss, l4nk0n3).

### Máquinas de práctica

| Plataforma | Máquinas citadas |
|---|---|
| **TryHackMe** | Blue, Ice, Blaster, Ignite, Blog, Startup, RootMe, Chill Hack, Bolt, VulnNet Internal, ColddBox Easy, Pentesting Fundamentals, Erit Securus I, Vulnversity, Basic Pentesting, Brooklyn Nine Nine, Anonymous, Easy Peasy, GoldenEye, HA Joker CTF, Source, Poster, WordPress CVE-2021-29447 |
| **Hack The Box** | Union, Validation, Return, Goodgames |
| **VulnHub** | DarkHole 1 y 2, Symfonos 1, Election 1 |
| **DockerLabs** | [dockerlabs.es](https://dockerlabs.es/) (xhuntr3ss) |

**Las más repetidas entre las dos notas:** Blue, Ignite, Blog, Startup, RootMe, Chill Hack, VulnNet Internal, DarkHole 1 y Symfonos 1.

### Apuntes y cheatsheets citados
SysElement, cocomelonc/ejpt, n0y4n/eJPT, 0xv3r4x cheatsheet, PakCyberbot/eJPTv2-Notes, methodological-notes (GitBook) y la lista de máquinas de J4ckie0x17 (YouTube).

---

## 7. Consejos para el día del examen

- [ ] **Lee todas las preguntas primero.** Contienen pistas (navnee1h, blueh0rse, navisk13 y otros).
- [ ] **Escanea todos los puertos de todos los hosts** al principio.
- [ ] **Responde en cuanto tengas una respuesta**, porque algunas cambian al reiniciar la máquina.
- [ ] **Comprueba antes de enviar.** No se puede cambiar la respuesta.
- [ ] **No dejes paradas las máquinas.**
- [ ] **Demuestra el pivoting** aunque ninguna pregunta lo pida.
- [ ] **Salta las preguntas** de la red interna hasta que hayas pivotado (Khush).
- [ ] **Organiza las notas en Recon, Targets (una por máquina) y Questions** (l4nk0n3).
- [ ] **Anota de dónde sale cada dato** y prueba lo obvio aunque parezca demasiado fácil (0x3n0).
- [ ] **Piensa como pentester, no como en un CTF.** Si un lab falla, resetéalo.
- [ ] **Reserva 3 días libres** y haz pausas.

---

## 8. Resumen de cada fuente leída

- 🆕 **Soflaky (2026, 91 %, 4,5 h, 45 preguntas)**: la más útil para la versión actual. Nmap, Metasploit, WPScan, Hydra (SMB y SSH), John / Hashcat, enum4linux, FTP / curl y xfreerdp. Pivoting por un host con doble interfaz y escalada en Linux y Windows.
- 🆕 **Khush M (2026, 88 %, ~45 preguntas)**: DMZ y red interna. Explica cómo saltar preguntas hasta pivotar. Da notas por dominio. Sus consejos: haz los labs y úsala como primera certificación, no como destino final.
- **x3m1sec (v2, 98 %)**: Metasploit es esencial. Avisa de las respuestas dinámicas. Temario de servicios: SMB, FTP, SSH, HTTP, SQL, WinRM y WebDAV. Larga lista de máquinas.
- **xhuntr3ss (v2)**: pivoting con `route`, `portfwd` y `portproxy`. Escanear todos los puertos. Lista de diccionarios.
- **Vigneshwar (2024, 94 %)**: fuerza bruta SMB contra Administrator, SUID y pivoting con Metasploit. Penalización por no pivotar. Truco de las 4 opciones como diccionario.
- **le0pard (2024)**: pesos por dominio, mínimos por dominio, sin IDS. Scripts *intrusive* de Nmap. Máquinas de THM.
- **nmmorette (2023)**: pesos por dominio y lista larga de rooms de THM.
- **ishamzaoui (2025)**: Metasploit, Burp, Nmap, Netcat, John, Hashcat, WPScan, Dirb e Hydra.
- **Moetez (2024)**: nmap, Wireshark, Burp, Nikto e Hydra.
- **navnee1h (2025)**: no te dan las IP. Hay escalada y crackeo. No leas walkthroughs.
- **iabdullah (2025)**: las herramientas no son lo más importante. Estudia al menos 60 min al día.
- **S4MY9 (2023)**: el pivoting fue lo más difícil.
- **l4nk0n3**: estructura de notas y máquinas Blue, Vulnversity, DarkHole 1 y Symfonos 1.
- **blueh0rse y alomairah**: aportan poco. Hacer una chuleta de comandos y leer las preguntas varias veces.
- **pwnaisec**: solo metadatos (88 %, rooms Ice, Blue y Blaster). El artículo completo está en otro dominio que no se leyó.
- **HackCommander (v1, 20/20)**: Nmap, Burp, Dirb, Sqlmap, Metasploit y John. No hace falta programar. Lab "Find the Secret Server".
- **0x3n0 (v1, 18/20)**: fping, nmap, gobuster, hydra, smbclient, enum4linux, nessus, zap, msfconsole, sqlmap y john.
- **Lily Clark, Roderos, navisk13 y mstreet (v1)**: sin herramientas concretas. Insisten en la enumeración, el networking y el análisis de pcap.

---

## 9. Enlaces que no se pudieron leer (33)

**Bloqueados (HTTP 403):**
- InfoSec Write-ups (13): Review 2025 "Showing Its Age", CertSec eJPT v2 Review, Mastering the eJPTv2, Conquering the eJPTv2, My eJPTv2 Journey 82 %, Cracked in 3 Hours 85 %, Cleared in 11 Hours, Cracking the eJPT, Journey with a Pentester's Mindset, eJPT Journey, My Journey of eJPT, Finally Got Certified, Ultimate Guide (Mayur Parmar).
- Medium (10): rastogi2198, oxja, alisalive, navnee1h (versión Medium), polygonben, RejuKole, cydtseng, Women in Technology, sys41x4, arnavtripathy98.
- Dispareo Security (alojado en Medium).

**No existen (404) o no cargan:** al3grus, delorian (GitBook), 4xloff, alrikrr, 0zzy (GitBook), robscharf, dev.to (lucky_lonerusher) y DragKob (Notion se genera con JavaScript y no se pudo leer).

> [!note] Datos que solo vienen del buscador (sin verificar)
> - **Review 2025 "Showing Its Age"**: el entorno tenía un WordPress, un Drupal, una máquina Windows y una Linux. El laboratorio era estable. Critica que el contenido está anticuado (sin cloud ni APIs).
> - **al3grus**: 97 % el 21/11/2025, tras un bootcamp de 6 meses y un mes de estudio. Pivoting con `route add` / `autoroute` y `portfwd`.
> - **delorian**: 91/100 el 27/07/2025.
> - **Cracked in 3 Hours**: lema "Enumeration is the key, Pivoting is the fun, msfconsole is the home".
>
> Si quieres estas reseñas completas, ábrelas en el navegador y pégame el texto. Las añado a la nota.
