# Nmap: manual práctico de exploración de redes y auditoría de seguridad (3.ª edición)

![Portada del libro Nmap Network Exploration and Security Auditing Cookbook, Third Edition](assets/cover.png)

**Autor:** Paulino Calderon · **Editorial:** Packt Publishing (2021) · **Idioma:** Español técnico

Guía práctica en formato *cookbook* para descubrir *hosts*, auditar servicios, optimizar escaneos, generar informes y desarrollar o aprovechar scripts del **Nmap Scripting Engine (NSE)** junto con el resto de la familia de herramientas de Nmap (*Ncat*, *Ncrack*, *Ndiff*, *Nping* y *Zenmap*).

## Capítulos

1. [Capítulo 1: Fundamentos de Nmap](01%20-%20Cap%C3%ADtulo%201%20-%20Fundamentos%20de%20Nmap.md) — Compilación desde código fuente, descubrimiento de *hosts*, puertos abiertos, *fingerprinting* de sistemas operativos/servicios, uso de NSE y Rainmap Lite.
2. [Capítulo 2: Familiarizándose con la familia de Nmap](02%20-%20Cap%C3%ADtulo%202%20-%20Familiariz%C3%A1ndose%20con%20la%20familia%20de%20Nmap.md) — Monitorización con Ndiff, generación de paquetes con Nping, transferencia y túneles con Ncat, auditoría de credenciales con Ncrack y uso de Zenmap.
3. [Capítulo 3: Escaneo de redes](03%20-%20Cap%C3%ADtulo%203%20-%20Escaneo%20de%20redes.md) — Técnicas de descubrimiento TCP SYN/ACK, UDP, ICMP, ARP, IPv6, evasión básica de *firewalls* y escaneo de redes locales y remotas.
4. [Capítulo 4: Tareas de reconocimiento](04%20-%20Cap%C3%ADtulo%204%20-%20Tareas%20de%20reconocimiento.md) — Geolocalización IP, consultas WHOIS, búsqueda de *hosts* compartidos, enumeración DNS, *traceroute* y recolección pasiva/activa de información.
5. [Capítulo 5: Escaneo de servidores web](05%20-%20Cap%C3%ADtulo%205%20-%20Escaneo%20de%20servidores%20web.md) — Métodos HTTP, descubrimiento de archivos y directorios, auditoría SSL/TLS, detección de WAF, vulnerabilidades web (*SQL injection*, *XSS*, *CSRF*) y CMS.
6. [Capítulo 6: Escaneo de bases de datos](06%20-%20Cap%C3%ADtulo%206%20-%20Escaneo%20de%20bases%20de%20datos.md) — Auditoría y enumeración de MySQL, Microsoft SQL Server, Oracle, PostgreSQL, MongoDB, CouchDB, Redis y Cassandra.
7. [Capítulo 7: Escaneo de servidores de correo](07%20-%20Cap%C3%ADtulo%207%20-%20Escaneo%20de%20servidores%20de%20correo.md) — Detección de *open relays* SMTP, fuerza bruta de credenciales, enumeración de usuarios SMTP y pruebas de seguridad en IMAP y POP3.
8. [Capítulo 8: Escaneo de sistemas Windows](08%20-%20Cap%C3%ADtulo%208%20-%20Escaneo%20de%20sistemas%20Windows.md) — Enumeración SMB, *SMB signing*, recursos compartidos, usuarios, vulnerabilidades críticas (MS08-067, MS17-010) y servicios Windows/NetBIOS.
9. [Capítulo 9: Escaneo de sistemas ICS-SCADA](09%20-%20Cap%C3%ADtulo%209%20-%20Escaneo%20de%20sistemas%20ICS-SCADA.md) — Puertos habituales en entornos industriales, detección de sistemas HMI, Modbus, Siemens S7, BACnet, Ethernet/IP y protocolos SCADA.
10. [Capítulo 10: Escaneo de mainframes](10%20-%20Cap%C3%ADtulo%2010%20-%20Escaneo%20de%20mainframes.md) — Identificación de sistemas IBM z/OS, enumeración de transacciones y usuarios CICS, TN3270 y pruebas de seguridad en *mainframes*.
11. [Capítulo 11: Optimización de escaneos](11%20-%20Cap%C3%ADtulo%2011%20-%20Optimización%20de%20escaneos.md) — Omisión de fases, *timing templates*, paralelismo, tiempos de espera, evasión de IDS/IPS y escaneos distribuidos con `dnmap`.
12. [Capítulo 12: Generación de informes de escaneo](12%20-%20Cap%C3%ADtulo%2012%20-%20Generación%20de%20informes%20de%20escaneo.md) — Formatos normal, XML, *grepable*, conversión a HTML, integración con bases de datos, comparación de escaneos y visualización con IVRE.
13. [Capítulo 13: Escribiendo tus propios scripts NSE](13%20-%20Cap%C3%ADtulo%2013%20-%20Escribiendo%20tus%20propios%20scripts%20NSE.md) — Arquitectura de NSE, peticiones HTTP, *sockets* UDP/TCP, librerías estándar, paralelismo y desarrollo paso a paso de scripts en Lua.
14. [Capítulo 14: Explotación de vulnerabilidades con NSE](14%20-%20Cap%C3%ADtulo%2014%20-%20Explotación%20de%20vulnerabilidades%20con%20NSE.md) — Reporte estructurado con la librería `vulns`, scripts de fuerza bruta con `brute`, *exploits* y flujos completos de validación.

---

## Apéndices

- [Apéndice A: Opciones de HTTP, HTTP pipelining y web crawling](15%20-%20Ap%C3%A9ndice%20A%20-%20Opciones%20de%20HTTP%2C%20HTTP%20pipelining%20y%20web%20crawling.md)
- [Apéndice B: Opciones de auditoría de contraseñas por fuerza bruta](16%20-%20Ap%C3%A9ndice%20B%20-%20Opciones%20de%20auditor%C3%ADa%20de%20contrase%C3%B1as%20por%20fuerza%20bruta.md)
- [Apéndice C: Depuración de NSE](17%20-%20Ap%C3%A9ndice%20C%20-%20Depuraci%C3%B3n%20de%20NSE.md)
- [Apéndice D: Opciones adicionales de salida](18%20-%20Ap%C3%A9ndice%20D%20-%20Opciones%20adicionales%20de%20salida.md)
- [Apéndice E: Introducción a Lua](19%20-%20Ap%C3%A9ndice%20E%20-%20Introducci%C3%B3n%20a%20Lua.md)
- [Apéndice F: Referencias y lecturas adicionales](20%20-%20Ap%C3%A9ndice%20F%20-%20Referencias%20y%20lecturas%20adicionales.md)
