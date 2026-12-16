---
tags: [ejpt, certificaciones, pentesting, preparacion]
fecha: 2026-12-07
fuentes: 13 enlaces de reseñas en español (12 leídas, 1 inaccesible)
---

# eJPT: resumen de reseñas en español

Esta nota resume 12 reseñas y guías en español sobre la eJPT (INE Security). Se centra en dos cosas: **qué herramientas dominar** y **qué servicios y puertos aparecen**.

> [!warning] Antes de leer
> - El examen está bajo NDA. Las reseñas hablan de formato, herramientas y consejos, nunca de soluciones.
> - INE actualizó la eJPT el **26/03/2026**. Algunas guías de terceros hablan ahora de **45 preguntas** y de más contenido web (Nikto, Gobuster, CMS, WordPress). Todas las reseñas de esta nota son **anteriores** a ese cambio.
> - **Ninguna reseña da números de puerto.** Los puertos de la tabla de servicios son los estándar de cada servicio. Las reseñas nombran el servicio o la herramienta, no el puerto.

---

## 1. Fuentes analizadas

| # | Autor | Fecha | Versión | Nota | Tiempo | Enlace |
|---|---|---|---|---|---|---|
| 1 | Juan Belinchón | 15/04/2025 | eJPT (sin especificar) | 91 % | 7 h | [juanbelin](https://juanbelin.github.io/research/review-ejpt/) |
| 2 | Juan Rivas (r1vs3c) | 17/05/2024 | v2 | 100 % | ~4 h | [r1vs3c](https://r1vs3c.github.io/posts/review-ejpt/) |
| 3 | Héctor Civantos (Hegociv) | 17/10/2024 | v2 | — | 9 h | [h3g0c1v](https://h3g0c1v.github.io/posts/experiencia-ejpt/) |
| 4 | grafis (GrafiSec) | 19/08/2023 | v2 | — | ~6 h | [grafisec](https://grafisec.github.io/posts/Experiencia_ejpt/) |
| 5 | 4LV4R0T | 18/06/2024 | sin especificar | 94 % | 2 días | [4lv4r0t](https://4lv4r0t.github.io/blog/2024/eJPT%20Rese%C3%B1a.html) |
| 6 | Johnny Chafla (Hack Notes) | 27/06/2021 | v1 | aprobado | — | [hacknotes](https://hacknotes.github.io/certificaciones/eJPTReview/) |
| 7 | Bast1ant1c | 30/03/2022 | v1 | — | — | [bast1ant1c](https://bast1ant1c.github.io/ejpt/) |
| 8 | by3ncrypt | — | v2 | 88 % | 3 h 45 min | [by3ncrypt](https://by3ncrypt.gitbook.io/by3ncrypt/articles/ejptv2-review) |
| 9 | Slayer | 27/12/2022 | comparativa v1/v2 | — | — | [slayer0x](https://slayer0x.github.io/ejptv2) |
| 10 | 0xShroudri | 26/12/2021 | v1 | aprobado | — | [shroudri](https://shroudri.github.io/reviews/eJPT-exam-review) |
| 11 | Javier Alonso (jprime) | 29/06/2026 | v2 | aprobado | — | [ejpt.hashnode.dev](https://ejpt.hashnode.dev/asi-aprobe-el-ejptv2-a-los-14) |
| 12 | R3dF0x1 | — | serie de práctica | — | — | [Road to eJPTv2](https://r3df0x1-c.github.io/f0x1-blog/en/walkthroughs/road-to-ejpt/) |
| 13 | CiberForja | — | guía | — | — | [ciberforja](https://ciberforja.com/blog/ejpt-primera-certificacion-pentesting) ⚠️ no se pudo leer (HTTP 402) |

> [!note]
> Las fuentes 10 y 12 están escritas en inglés aunque aparecían entre los resultados en español. CiberForja bloqueó la descarga. Por el resumen del buscador, recomienda unas **6 semanas de 1–2 h diarias** y avisa de que los labs del curso PTS son **más guiados que el examen**.

---

## 2. Formato del examen (eJPTv2, antes de 2026)

| Aspecto | Lo que coinciden las reseñas |
|---|---|
| Duración | **48 horas** (la v1 tenía 72 h) |
| Preguntas | **35** (la v1 tenía 20). Hay preguntas tipo test y algunas de flag |
| Aprobado | **70 %** |
| Entorno | **Kali en el navegador** de INE, sin Internet dentro del lab. Puedes usar el navegador de tu equipo para buscar (es *open book*) |
| Red | Empiezas en una **DMZ** en modo *black box*. Una máquina tiene una **segunda interfaz** hacia una **red interna** a la que hay que **pivotar** |
| Máquinas | **Windows y Linux**. Unas 4–5 explotables. Juan Belinchón cuenta 2 máquinas de relleno en la DMZ y 3 señuelos en la red interna |
| Restricciones | **No puedes subir scripts propios** (GrafiSec cita LinPEAS y chisel como ejemplos de lo que no puedes usar) |
| Informe | No hay que entregar informe |
| Reintento | Un segundo intento gratis |
| Precio | Voucher de ~249 $, a menudo con descuento (Hegociv pagó 150 $). Incluye 3 meses del curso PTS y 6 meses para presentarte |
| Documentos | Lee la **Letter of Engagement** y las **Lab Guidelines**. La carta trae un ejemplo de la DMZ |

**Problemas que se repiten:** cortes de conexión del lab (GrafiSec tuvo 5 o 6) y escaneos lentos. Hacen falta una buena conexión, mejor por cable, y paciencia.

---

## 3. Herramientas: en cuáles centrarte ⭐

La columna "Fuentes" cuenta en cuántas de las 12 reseñas leídas aparece cada herramienta.

### 3.1 Imprescindibles (casi todas las reseñas las nombran)

| Herramienta | Fuentes | Para qué | Comentarios de los autores |
|---|---|---|---|
| **Metasploit** (`msfconsole`, `msfvenom`, `autoroute`, `portfwd`) | **9/12** | Explotación, sesiones Meterpreter y **pivoting** | Es la **herramienta más importante**. by3ncrypt: el examen "parece diseñado para aplicar Metasploit". GrafiSec: "manejar metasploit perfectamente". Slayer: con Metasploit bien dominado no hace falta la explotación web manual. Todos pivotan con Metasploit |
| **Nmap** (incluidos los scripts NSE) | **9/12** | Descubrir hosts, puertos, versiones y enumerar | Haz un **escaneo global de toda la DMZ**, no host a host (r1vs3c) |
| **Hydra** | **8/12** | Fuerza bruta contra SSH, FTP, SMB, RDP y formularios web o de CMS | Slayer: "Hydra is enough". Usa los diccionarios de Kali y las pistas de las preguntas. GrafiSec: no la uses como primera opción |

### 3.2 Muy recomendadas (varias reseñas)

| Herramienta | Fuentes | Para qué |
|---|---|---|
| **Dirb** (o Gobuster o wfuzz) | 4–5 | Fuzzing de directorios web |
| **CrackMapExec** | 4 | Enumerar y validar credenciales en **SMB** y Windows |
| **Searchsploit** | 4 | Buscar exploits públicos sin conexión |
| **John the Ripper** (más `ssh2john` y `unshadow`) | 4 | Crackear hashes y claves SSH. Slayer lo marca como **"Important"** |
| **WPScan** | 3 | Enumerar **WordPress** y hacerle fuerza bruta |
| **smbmap** / smbclient / enum4linux | 3 | Enumerar recursos compartidos SMB |
| **SQLmap** | 3 | Inyección SQL |
| **Nikto** | 2 | Escaneo de vulnerabilidades web. Con la actualización de 2026 cobra más peso |

### 3.3 Complementarias (una o dos reseñas)

- **xfreerdp**: entrar por **RDP** a Windows (r1vs3c la pone entre las imprescindibles).
- **arp-scan**: descubrir hosts en la red local (r1vs3c).
- **Wireshark**: analizar capturas `.pcap` y ARP (Slayer, Shroudri, R3dF0x1). Shroudri cuenta que en la v1 te daban un `.pcap`.
- **Burp Suite / OWASP ZAP**: web. La versión Community de Burp limita el Intruder. Shroudri usa el *Automated Scan* de ZAP.
- **hashcat**: alternativa a John.
- **netcat, whatweb, cliente `ftp`, `ssh`**: utilidades básicas.

### 3.4 Lo que NO necesitas ❌

- **Scripts o herramientas externas**: no se pueden subir (LinPEAS, chisel). Tres autores repiten que el lab ya trae todo lo necesario.
- **Explotación web manual compleja** si dominas Metasploit (Slayer).
- **OSINT**: está en el temario de la v2, pero Slayer cree que no hará falta en el examen.
- **Diccionarios enormes**: usa los de Kali y las pistas de las propias preguntas.
- **Active Directory**: ninguna reseña en español lo menciona en el examen.

> [!tip] Prioridad de estudio
> 1. **Metasploit a fondo**: búsqueda de módulos, `sessions`, `autoroute` / `route add`, `portfwd`, `post/multi/manage/shell_to_meterpreter` y payloads con `msfvenom`. Haz una cheatsheet propia de módulos, como recomiendan r1vs3c y by3ncrypt.
> 2. **Nmap**: escaneo de red completa, detección de versiones y scripts NSE.
> 3. **Hydra + John**: el ciclo "crackeo → añado al diccionario → vuelvo a hacer fuerza bruta". Shroudri lo resume en "Always be cracking (or bruteforcing)".
> 4. **Enumeración web**: Dirb, WPScan y Nikto.
> 5. **SMB**: CrackMapExec y smbmap.

---

## 4. Servicios y puertos ⭐

> [!important]
> Ninguna reseña da números de puerto. La tabla usa los puertos estándar. "Explícito" significa que el autor nombra el servicio. "Inferido" significa que solo se deduce de la herramienta que recomienda.

| Servicio / tecnología | Puerto estándar | Quién lo menciona | Tipo |
|---|---|---|---|
| **HTTP / HTTPS** (webs, directorios, subida de ficheros) | 80, 443, 8080 | Todas | Explícito |
| **WordPress** | 80/443 | r1vs3c, Hegociv, GrafiSec (WPScan), R3dF0x1 (Mr. Robot) | Explícito / inferido |
| **Otros CMS** (fuerza bruta al login, exploits públicos) | 80/443 | r1vs3c ("CMS"), Belinchón (Strapi como ejemplo de pregunta), R3dF0x1 (Fuel CMS, CMS Made Simple) | Explícito |
| **SMB** | 139, 445 | r1vs3c ("explotación de servicios SMB"), by3ncrypt, Shroudri, GrafiSec, R3dF0x1 | Explícito |
| **RDP** | 3389 | r1vs3c (xfreerdp, "escritorios remotos RDP") | Explícito |
| **SSH** | 22 | R3dF0x1 (fuerza bruta, claves), Hydra en general | Explícito en práctica |
| **FTP** (anónimo, con escritura) | 21 | GrafiSec (cliente ftp), R3dF0x1 | Explícito en práctica |
| **MySQL** | 3306 | R3dF0x1 (backup expuesto) | Solo en práctica |
| **Tomcat Manager** | 8080 | R3dF0x1 (ToolsRus, con Metasploit) | Solo en práctica |
| **ARP / tráfico de red** | — | Slayer (Wireshark) | Explícito |
| **WinRM** | 5985 | Nadie | — |

**Qué sacar de aquí:** domina primero **web (con WordPress y CMS), SMB, RDP, SSH y FTP**, en **Windows y en Linux**. Belinchón insiste: "Practica Windows… Windows sí que entra".

> [!note] Fuera de las fuentes en español
> Una reseña en inglés de 2025 (InfoSec Write-ups) describe el entorno así: **un WordPress, un Drupal, una máquina Windows y una Linux**. Encaja con lo anterior, así que añade **Drupal** a la lista de CMS que practicar.

---

## 5. Temas clave

1. **Enumeración**: es lo que más pesa según casi todos. No dejes ningún puerto ni directorio sin revisar y mira el código fuente.
2. **Pivoting y routing con Metasploit**: aparece en todas las reseñas de la v2. Basta con entenderlo y practicar con un par de vídeos (Javier Alonso).
3. **Fuerza bruta y crackeo**: con Hydra y John, sobre servicios y CMS.
4. **Explotación con Metasploit** y exploits públicos con Searchsploit.
5. **Escalada de privilegios básica**: sudo, SUID, GTFOBins y cron. No hace falta escalar en todas las máquinas.
6. **Web básica**: SQLi, XSS, subida de ficheros y OWASP Top 10.
7. **Transferir ficheros** entre tu Kali y la víctima (Slayer).

---

## 6. Recursos de preparación recomendados

### Cursos
- **INE – Penetration Testing Student (PTS)**: el curso oficial. by3ncrypt dice que cubre ~95 % del examen. Haz todos sus labs.
- **Hack4u – Introducción al Hacking (S4vitar)**: GrafiSec recomienda hacerlo antes que el de INE. [hack4u.io](https://hack4u.io/cursos/introduccion-al-hacking/)
- **El Pingüino de Mario – Preparación eJPTv2**: [elrincondelhacker.es](https://elrincondelhacker.es/courses/preparacion-certificacion-ejptv2/)
- **TryHackMe – ruta Jr Penetration Tester**: [tryhackme.com](https://tryhackme.com/path/outline/jrpenetrationtester)

### Vídeos (los repiten varias reseñas)
- Simulación del lab eJPTv2 (Xerosec): [youtu.be/v20IsEd5nUU](https://youtu.be/v20IsEd5nUU)
- Simulación de examen eJPTv2: [youtu.be/l6tHH2qQmQ8](https://youtu.be/l6tHH2qQmQ8)
- Pivoting con Metasploit en Windows: [youtu.be/WM8lHCHblDU](https://youtu.be/WM8lHCHblDU)
- Pivoting con Metasploit en Linux: [youtu.be/RotyKByc8Jc](https://youtu.be/RotyKByc8Jc)
- Tips y consejos eJPT: [youtu.be/Fb3G5swFD_Q](https://youtu.be/Fb3G5swFD_Q)

### Máquinas de práctica

| Plataforma | Máquinas citadas |
|---|---|
| **TryHackMe** | Blue, Ignite, Blog, Startup, Chill Hack, Root Me, Basic Pentesting, Vulnet: Internal, Pickle Rick, Simple CTF, Bounty Hacker, Lazy Admin, Skynet, ToolsRus, Wgel CTF, Brooklyn Nine Nine, Gaming Server, Mr. Robot, Wreath (pivoting) |
| **TryHackMe (rooms de herramientas, de Slayer)** | metasploitintro, meterpreter, metasploitexploitation, hydra, wiresharkthebasics, h4cked, sqlinjectionlm, sqlmap, johntheripper0 |
| **Hack The Box** | Blue, Lame, Devel, Jerry, Armageddon |
| **DockerLabs** | Todas las muy fáciles y fáciles, y algunas medias. [dockerlabs.es](https://dockerlabs.es/) |
| **VulnHub** | Dark Hole 1, Symfonos |
| **HackMyVM** | Friendly |

### Listas y roadmaps
- Máquinas para la eJPTv2 (beafn28): [gitbook](https://beafn28.gitbook.io/beafn28/preparar-ejptv2/maquinas)
- Listado de máquinas (rinku.tech): [rinku.tech/experiencia-ejptv2](https://rinku.tech/experiencia-ejptv2/)
- eJPT Roadmap: [github.com/nyxragon/ejpt-roadmap](https://github.com/nyxragon/ejpt-roadmap)
- Buscador de máquinas filtrando por "ejpt": [infosecmachines.io](https://infosecmachines.io/)

---

## 7. Consejos para el día del examen

- [ ] **Lee todas las preguntas al principio.** Están desordenadas y dan pistas sobre los hosts.
- [ ] **Escanea toda la DMZ de una vez** y dibuja un **mapa de red** (Excalidraw, draw.io u Obsidian).
- [ ] **Una carpeta por host** con subcarpetas `nmap/`, `content/` y `exploits/`. Apunta usuarios, contraseñas, hashes y puertos.
- [ ] **Responde todo lo de un host** antes de pasar al siguiente.
- [ ] **No te compliques.** Usa solo lo que trae el lab. "Si la explotación no va por ahí, es que no va por ahí" (Belinchón). Si llevas más de una hora atascado, vas por mal camino (by3ncrypt).
- [ ] **No es un CTF.** Responde lo que te preguntan. No hace falta comprometer todas las máquinas ni ser root en todas.
- [ ] **Cuidado con los servicios:** no los satures o pueden bloquearse (GrafiSec).
- [ ] **Usa las respuestas de unas preguntas para resolver otras.**
- [ ] **Descansa.** Tienes 48 horas. "No es una carrera".
- [ ] Haz el examen pronto, mientras tienes acceso al curso de INE (3 meses).

---

## 8. Resumen de cada fuente

- **Juan Belinchón (2025, 91 %)**: no da lista de herramientas. Dice que las de INE bastan. Unas 40 máquinas de práctica (DockerLabs y HTB VIP). Insiste en practicar Windows y en el pivoting por una segunda interfaz.
- **r1vs3c (2024, 100 %)**: la reseña más completa. Imprescindibles: `dirb`, `arp-scan`, `nmap`, `wpscan`, `crackmapexec`, `msfconsole`, `searchsploit`, `hydra`, `xfreerdp`. Servicios SMB, RDP y CMS.
- **Hegociv (2024)**: `Nmap`, `Dirb`, `Nikto`, `WPScan`, `CrackMapExec`, `Metasploit`, `Searchsploit`, `Hydra`. Explica cómo organizar las carpetas por host.
- **GrafiSec (2023)**: nmap, metasploit, dirb, wfuzz, crackmapexec, ftp, wpscan, hydra, msfvenom, john, searchsploit, smbmap. Avisa de que no se pueden subir scripts y de los cortes del lab.
- **4LV4R0T (2024, 94 %)**: Nmap y Metasploit son las herramientas clave. 4 máquinas y una red interna.
- **Hack Notes (2021, v1)**: no nombra herramientas. Recomienda TryHackMe y YouTube (S4vitar, IppSec).
- **Bast1ant1c (2022, v1)**: centrada en temario. Routing/pivoting, TCP/IP, SQLi y XSS. Recomienda la máquina Blue.
- **by3ncrypt (v2, 88 %)**: cinco herramientas esenciales: **Metasploit (la más importante), Dirb, Hydra, Smbmap y Nmap**.
- **Slayer (2022)**: Metasploit y Hydra bastan. Considera importante el crackeo de hashes. Da una lista de rooms de THM por herramienta.
- **Shroudri (2021, v1)**: Smbmap, smbclient, enum4linux, crackmapexec, Hydra, John, Hashcat, Nmap, Sqlmap, Burp, ZAP y `ip route add`. Su lema: "Always be cracking".
- **Javier Alonso (2026, v2)**: Nmap, Metasploit, Burp Suite, Hydra y SQLmap. Unas 120 máquinas de THM. Room Wreath para pivoting.
- **R3dF0x1**: 15 máquinas de THM, todas Linux y web: FTP, SSH, SMB, HTTP, CMS y WordPress. No cubre Windows.
