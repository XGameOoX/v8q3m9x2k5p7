# Resumen técnico — Capítulo 1: Fundamentos de Nmap

[Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 1 completo](../01%20-%20Cap%C3%ADtulo%201%20-%20Fundamentos%20de%20Nmap.md) | [Cap. 2 →](02%20-%20Resumen%20-%20Cap%C3%ADtulo%202%20-%20Familiariz%C3%A1ndose%20con%20la%20familia%20de%20Nmap.md)

---

## 1. Ecosistema oficial de Nmap

| Herramienta | Función técnica                                                                                                                     |
| :---------- | :---------------------------------------------------------------------------------------------------------------------------------- |
| **Nmap**    | Descubrimiento de *hosts*, escaneo de puertos, detección de servicios/versiones y *fingerprinting* de SO mediante *raw IP packets*. |
| **Nping**   | Generación personalizada de paquetes (*packet crafting*) para diagnóstico y pruebas de red.                                         |
| **Ncrack**  | Auditoría y craqueo de autenticación de red multiprotocolo.                                                                         |
| **Ncat**    | Reemplazo avanzado de Netcat con cifrado nativo y extensibilidad mediante scripts Lua.                                              |
| **Zenmap**  | Interfaz gráfica (GUI) multiplataforma para Nmap.                                                                                   |
| **NSE**     | *Nmap Scripting Engine*: motor en Lua integrado para automatizar reconocimiento, detección avanzada y auditoría/explotación.        |

## 3. Descubrimiento de *hosts* en línea (`-sn`)

La opción `-sn` deshabilita el escaneo de puertos y ejecuta únicamente la fase de descubrimiento (*ping scan* / *ping sweep*).

```bash
nmap -sn <target>
nmap -sn 192.168.0.1/24
```

### Mecánica por defecto según privilegios

| Modo de ejecución | Sondas enviadas por defecto | Capacidades adicionales |
| :--- | :--- | :--- |
| **Privilegiado (`root` / *raw packets*)** | `-PS443` (TCP SYN puerto 443), `-PA80` (TCP ACK puerto 80), `-PE` (ICMP echo), `-PP` (ICMP timestamp) | Activa **ARP / Neighbor Discovery** en redes Ethernet locales (identifica dirección MAC y fabricante). |
| **Sin privilegios** | TCP `SYN` a puertos `80` y `443` vía llamada al sistema `connect()` | Sin *raw packets* ni resolución ARP/MAC. |

### Extensiones en descubrimiento de *hosts*

```bash
# Trazar ruta hacia los objetivos durante el ping scan
$ nmap -sn --traceroute google.com microsoft.com

# Ejecutar scripts NSE (con hostrule) sin escanear puertos
$ nmap -sn --script dns-brute websec.mx
$ nmap -sn --script broadcast-ping 192.168.0.1/24
# Con --script-args=newtargets se añaden los hosts descubiertos como nuevos objetivos
```

### Técnicas adicionales de descubrimiento

| Flag | Técnica |
| :--- | :--- |
| `-PS [portlist]` | TCP SYN ping |
| `-PA [portlist]` | TCP ACK ping |
| `-PU [portlist]` | UDP ping |
| `-PY [portlist]` | SCTP INIT ping |
| `-PE` / `-PP` / `-PM` | ICMP *echo*, *timestamp* y *netmask request* |
| `-PO [protocol list]` | *Ping* de protocolo IP |

---

## 4. Especificación y exclusión de objetivos

Cualquier argumento que no sea una opción se interpreta como objetivo; pueden combinarse varios en un mismo comando.

| Formato | Ejemplo | Alcance |
| :--- | :--- | :--- |
| Múltiples *hosts* | `nmap 192.168.1.1 192.168.1.2 192.168.1.3` | IPs o nombres de *host* individuales |
| Rango de octetos | `nmap 192.168.1.1-3` | `.1`, `.2` y `.3` |
| Comodines | `nmap 192.168.1.*` | `.0` a `.255` |
| Notación CIDR | `nmap 192.168.1.0/24` | Subred por número de bits de red (`0`–`32`) |
| Lista desde archivo | `nmap -iL targets.txt` | Separados por salto de línea, espacio o tabulación; admite comentarios con `#` |

### Equivalencias CIDR habituales

| Sufijo CIDR | Máscara de red |
| :--- | :--- |
| `/8` | `255.0.0.0` |
| `/16` | `255.255.0.0` |
| `/24` | `255.255.255.0` |
| `/32` | `255.255.255.255` (1 IP) |

### Exclusión de objetivos

```bash
$ nmap 192.168.1.1-255 --exclude 192.168.1.1,192.168.1.2
$ nmap --exclude-file dontscan.txt 192.168.1.1-255
```

> [!important] Restricción de `-iL`
> Las opciones `--exclude` y `--exclude-file` se **ignoran** cuando los objetivos se cargan mediante `-iL`.

---

## 5. Escaneo de puertos y flujo interno

### Flujo por defecto de `nmap <target>`

1. **Resolución DNS** del nombre de *host* a IP (modificable con `--dns-servers <s1,s2>` u omitible con `-n`).
2. **Descubrimiento de *hosts*** para validar si el objetivo está en línea (omitible con `-Pn`).
3. **Resolución *reverse DNS*** (omitible con `-n`).
4. **Escaneo de puertos** (1000 puertos más comunes por defecto).

```bash
$ nmap --dns-servers 8.8.8.8,8.8.4.4 scanme.nmap.org
$ nmap -Pn -n scanme.nmap.org
# nmap -e eth2 scanme.nmap.org   # Forzar interfaz de red específica
```

### Técnica por defecto según privilegios

- **Usuario privilegiado:** **SYN stealth scan** (*half-open*) usando *raw packets*; más rápido y no completa el *handshake* TCP.
- **Usuario sin privilegios:** **TCP connect scan** vía `connect()`; completa cada conexión TCP y es más lento.

### Estados de puertos en Nmap

| Estado | Significado técnico |
| :--- | :--- |
| `open` | Hay un servicio escuchando conexiones en el puerto. |
| `closed` | El puerto recibió las sondas pero no hay servicio escuchando. |
| `filtered` | No hubo respuesta concluyente; un filtro/*firewall* descarta las sondas. |
| `unfiltered` | El puerto es accesible, pero Nmap no pudo determinar si está abierto o cerrado. |
| `open\|filtered` | No es posible distinguir si está abierto o filtrado. |
| `closed\|filtered` | No es posible distinguir si está cerrado o filtrado. |

### Selección de puertos (`-p`)

| Sintaxis | Efecto |
| :--- | :--- |
| `-p80,443` | Lista de puertos separados por comas |
| `-p1-100` | Rango de puertos |
| `-p-` | Todos los puertos (`1` al `65535`) |
| `-pT:25,U:53` | Puertos específicos por protocolo (TCP / UDP) |
| `-p smtp` | Por nombre de servicio |
| `-p smtp*` | Por nombre de servicio con comodín |
| `-p[1-65535]` | Solo puertos registrados en la base de datos de servicios de Nmap |

---

## 6. *Fingerprinting* de servicios y sistemas operativos (`-sV`, `-O`, `-A`)

### Detección de versiones (`-sV`)

- Envía sondas definidas en `nmap-service-probes` a los puertos abiertos según probabilidad por número de puerto y rareza del servicio.
- Usa nomenclatura **CPE** (*Common Platform Enumeration*) para identificar plataformas y software.

```bash
$ nmap -sV <target>
$ nmap -sV --version-intensity 9 <target>   # Intensidad 0–9 (útil en puertos no estándar o servicios raros)
```

### Detección de sistema operativo (`-O`)

- Envía sondas TCP, UDP e ICMP contra puertos abiertos y cerrados.
- **Requiere privilegios (`root`)** porque utiliza *raw packets*.

```bash
# nmap -O <target>
# nmap -O --osscan-guess <target>   # Fuerza estimaciones cuando no hay coincidencia exacta
# nmap -O --osscan-limit <target>   # Solo ejecuta detección de SO en condiciones ideales
# nmap -O -v <target>               # Muestra TCP Sequence Prediction e IP ID Sequence Generation
```

- Con `-O -v`, el campo **`IP ID Sequence Generation: Incremental`** indica que el objetivo puede ser apto como *zombie* o susceptible en técnicas como **idle scan**.

### Modo agresivo (`-A`)

```bash
# nmap -A <target>
```

Equivale a habilitar simultáneamente: `-O` + `-sV` + `-sC` + `--traceroute` (mayor ruido y probabilidad de detección).

---

## 7. Nmap Scripting Engine (NSE)

Los scripts NSE se ejecutan según sus reglas `hostrule` o `portrule` y **solo imprimen salida cuando obtienen resultados**.

```bash
$ nmap -sC <target>   # Ejecuta la categoría 'default' (seguros y no intrusivos)
```

### Categorías NSE

| Categoría | Propósito |
| :--- | :--- |
| `auth` | Autenticación de usuarios y credenciales. |
| `broadcast` | Recopilación de información mediante peticiones *broadcast*. |
| `brute` | Auditoría de contraseñas por fuerza bruta. |
| `default` | Scripts estándar ejecutados con `-sC` (seguros, no intrusivos). |
| `discovery` | Descubrimiento de *hosts* y servicios. |
| `dos` | Pruebas de denegación de servicio (*DoS*). |
| `exploit` | Explotación de vulnerabilidades. |
| `external` | Dependen de servicios de terceros. |
| `fuzzer` | Pruebas de *fuzzing*. |
| `intrusive` | Alto ruido o riesgo de provocar caídas. |
| `malware` | Detección de *malware* / puertas traseras. |
| `safe` | Seguros en cualquier entorno. |
| `version` | Detección avanzada de versiones de servicios. |
| `vuln` | Detección de vulnerabilidades conocidas. |

### Selección, argumentos, depuración y scripts externos

```bash
# Selección por nombre, lista, categoría, comodines y expresiones booleanas (and, or, not)
$ nmap --script dns-brute <target>
$ nmap --script http-headers,http-title <target>
$ nmap -sV --script vuln <target>
$ nmap -sV --script="version,discovery" <target>
$ nmap -sV --script "not exploit" <target>
$ nmap -sV --script "(http-*) and not(http-slowloris or http-brute)" <target>

# Argumentos de script y alias abreviados
$ nmap --script http-title --script-args http.useragent="Mozilla 4.20" <target>
$ nmap -p80 --script http-trace --script-args path <target>   # Alias de http-trace.path

# Depuración de tráfico y ejecución NSE
$ nmap -sC --script-trace <target>
$ nmap --script http-headers --script-trace -d1 <target>      # Niveles -d1 a -d9

# Incorporar o ejecutar scripts no oficiales
# nmap --script-updatedb                                      # Tras copiar el .nse al directorio de scripts
# nmap --script /root/loot/non-official.nse <target>          # Ejecución directa por ruta
```

---

## 8. Escaneo aleatorio (`-iR`) y recolección masiva de firmas web

### Generación de objetivos aleatorios

```bash
$ nmap -iR 100                  # Genera 100 IPs externas aleatorias
$ nmap -sn -iR 3                # Ping scan contra 3 IPs aleatorias
$ nmap -p2049 --open -iR 0      # Escaneo indefinido (-iR 0) mostrando solo puertos abiertos (--open)
```

### Recolección masiva de cabeceras HTTP y certificados SSL

```bash
$ nmap -p80,443 -Pn -T4 --open \
  --script http-headers,http-title,ssl-cert \
  --script-args http.useragent="A friendly web crawler (http://calderonpale.com)",http-headers.useget \
  -oX random-webservers.xml -iR 0
```

| Opción / Argumento | Función en la receta |
| :--- | :--- |
| `-p80,443` | Limita el escaneo a puertos HTTP y HTTPS. |
| `-Pn` | Omite el descubrimiento de *hosts*. |
| `-T4` | Plantilla de temporización agresiva para alto volumen. |
| `--open` | Reporta únicamente puertos abiertos. |
| `--script http-headers,http-title,ssl-cert` | Extrae cabeceras HTTP, título HTML y certificado SSL/TLS. |
| `http.useragent="..."` | Define el *User-Agent* de las peticiones HTTP. |
| `http-headers.useget` | Usa peticiones `GET` en lugar de `HEAD` para obtener cabeceras. |
| `-oX random-webservers.xml` | Exporta resultados en formato XML. |
| `-iR 0` | Genera objetivos aleatorios de forma indefinida. |

### Control de caché HTTP en escaneos masivos

La librería HTTP de NSE almacena una caché temporal que crece con cada petición y degrada el rendimiento en escaneos extensos. Se deshabilita con:

```bash
$ nmap -p80 --script http-headers --script-args http-max-cache-size=0 -iR 0
```

---

[Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 1 completo](../01%20-%20Cap%C3%ADtulo%201%20-%20Fundamentos%20de%20Nmap.md) | [Cap. 2 →](02%20-%20Resumen%20-%20Cap%C3%ADtulo%202%20-%20Familiariz%C3%A1ndose%20con%20la%20familia%20de%20Nmap.md)
