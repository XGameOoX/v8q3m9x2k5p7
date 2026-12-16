# Resumen técnico — Capítulo 2: Familiarizándose con la familia de Nmap

[← Cap. 1](01%20-%20Resumen%20-%20Cap%C3%ADtulo%201%20-%20Fundamentos%20de%20Nmap.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 2 completo](../02%20-%20Cap%C3%ADtulo%202%20-%20Familiariz%C3%A1ndose%20con%20la%20familia%20de%20Nmap.md) | [Cap. 3 →](03%20-%20Resumen%20-%20Cap%C3%ADtulo%203%20-%20Escaneo%20de%20redes.md)

---

## 1. Monitorización remota con Nmap, Ndiff, Bash y `cron`

**Ndiff** compara informes XML de Nmap ignorando campos dinámicos (como *timestamps*) para evitar falsos positivos del `diff` tradicional.

### Flujo de implementación

1. Generar la línea base XML en `/usr/local/share/nmap-mon/`:
   ```bash
   nmap -oX /usr/local/share/nmap-mon/base.xml -sV -n <target>
   ```
2. Crear el script `nmap-mon.sh` (ejecutable con `chmod +x`):
   ```bash
   #!/bin/bash
   NETWORK="YOURTARGET"
   ADMIN="YOUR@EMAIL.COM"
   NMAP_FLAGS="-sV -n -p-"
   BASE_PATH="/usr/local/share/nmap-mon/"
   BIN_PATH="/usr/local/bin/"
   BASE_RESULTS="${BASE_PATH}base.xml"
   NEW_RESULTS="${BASE_PATH}newscanresults.xml"
   NDIFF_RESULTS="${BASE_PATH}ndiff.log"

   if [ -f "$BASE_RESULTS" ]; then
     ${BIN_PATH}nmap -oX "$NEW_RESULTS" $NMAP_FLAGS "$NETWORK"
     ${BIN_PATH}ndiff "$BASE_RESULTS" "$NEW_RESULTS" > "$NDIFF_RESULTS"
     if [ "$(wc -l < "$NDIFF_RESULTS")" -gt 0 ]; then
       mail -s "Network changes detected in $NETWORK" "$ADMIN" < "$NDIFF_RESULTS"
     fi
   fi
   ```
3. Programar en `crontab -e`:
   ```text
   0 * * * * /usr/local/share/nmap-mon/nmap-mon.sh
   ```

- **Ejemplo de monitorización web específica:** `NMAP_FLAGS="-sV --script http-google-safe -Pn -p80,443"` (verifica estado en *Google Safe Browsing*).
- Al modificar los parámetros del escaneo base, actualizar también `NMAP_FLAGS` en `nmap-mon.sh`.

---

## 2. Generación personalizada de paquetes con Nping

**Nping** permite construir paquetes TCP, UDP, ARP e ICMP con control granular de cabeceras (requiere privilegios para *raw packets*). También dispone de modo `echo` para diagnóstico de *firewalls* y enrutamiento.

```bash
# Construir un ICMP echo reply manual
# nping --icmp -c 1 --icmp-type 0 --icmp-code 0 \
  --source-ip 192.168.0.5 --dest-ip 192.168.0.10 \
  --icmp-id 520 --icmp-seq 0 --data-string 'ping'
```

| Flag Nping | Función |
| :--- | :--- |
| `--icmp` | Selecciona protocolo ICMP |
| `-c 1` | Envía 1 paquete |
| `--icmp-type 0 --icmp-code 0` | Tipo `0` / código `0` (*Echo Reply*) |
| `--source-ip` / `--dest-ip` | Direcciones IP de origen y destino |
| `--icmp-id` / `--icmp-seq` | Identificador y número de secuencia ICMP |
| `--data-string '...'` | Carga útil de datos en texto |

---

## 3. Perfiles de escaneo en Zenmap

- **Crear perfil:** `Profile` → `New Profile` (`Ctrl+P`).
- **Editar / eliminar perfil:** seleccionar en el desplegable → `Profile` → `Edit Selected Profile` (`Ctrl+E`).

### Perfiles predefinidos de Zenmap

| Perfil | Comando equivalente |
| :--- | :--- |
| **Intense scan** | `nmap -T4 -A -v` |
| **Intense scan plus UDP** | `nmap -sS -sU -T4 -A -v` |
| **Intense scan, all TCP ports** | `nmap -p 1-65535 -T4 -A -v` |
| **Intense scan, no ping** | `nmap -T4 -A -v -Pn` |
| **Ping scan** | `nmap -sn` |
| **Quick scan** | `nmap -T4 -F` |
| **Quick scan plus** | `nmap -sV -T4 -O -F --version-light` |
| **Quick traceroute** | `nmap -sn --traceroute` |
| **Regular scan** | `nmap` |
| **Slow comprehensive scan** | `nmap -sS -sU -T4 -A -v -PE -PP -PS80,443 -PA3389 -PU40125 -PY -g 53 --script "default or discovery and safe"` |

---

## 4. Ncat: ejecución de scripts Lua, diagnóstico y túneles SSL

### Ejecución de programas externos y scripts Lua

| Flag Ncat | Comportamiento |
| :--- | :--- |
| `--exec` | Ejecuta un comando directamente sin intérprete de *shell*. |
| `--sh-exec` | Pasa la cadena de comando al *shell* del sistema. |
| `--lua-exec` | Ejecuta un script Lua sobre el *socket* usando el intérprete integrado (multiplataforma). |

```bash
# Levantar servidor HTTP de ejemplo en Lua en el puerto 8080
$ ncat --lua-exec /path/to/httpd.lua --listen 8080 --keep-open
```

### Diagnóstico de clientes de red y túneles cifrados

```bash
# Listener que acepta múltiples conexiones (-k) y vuelca tráfico binario/no imprimible en hexadecimal
$ ncat -l -k 5555 --hex-dump client.txt

# Probar qué sondas envía Nmap -sV contra el listener local
$ nmap -sV -p 5555 localhost

# Tunelizar un servicio en texto plano (puerto local 143) hacia un servidor remoto por SSL (993)
$ ncat -l localhost 143 --sh-exec "ncat --ssl imap.packtpub.com 993"
```

---

## 5. Auditoría de contraseñas de red con Ncrack

Admite FTP, SSH, Telnet, HTTP(S), POP3(S), SMB, RDP, VNC, SIP, Redis, PostgreSQL y MySQL.

### Compilación desde código fuente

```bash
$ wget https://nmap.org/ncrack/dist/ncrack-0.7.tar.gz
$ tar -zxf ncrack-0.7.tar.gz && cd ncrack-0.7
$ ./configure && make
# make install
```

### Sintaxis y opciones clave

Formato de objetivo: `<service-name>://<target>:<port-number>` o `<target>:<port>` (autodetección por puerto).

```bash
# Uso básico con diccionarios por defecto (/lists)
$ ncrack ssh://<target>:<port>
$ ncrack 192.168.1.2:22

# Diccionarios personalizados (-U / -P) o credenciales individuales (--user / --pass)
$ ncrack -U users.txt -P pass.txt ssh://<target>:22
$ ncrack --user admin ssh://<target>:22
$ ncrack --pass secret ssh://<target>:22

# Guardar y reanudar sesiones
$ ncrack --save cracking-session ssh://<target>:22
$ ncrack --resume cracking-session ssh://<target>:22
```

---

## 6. Defensa activa contra escaneos de detección de servicios (`-sV`) y *crawlers*

### Respuesta HTTP infinita (*tarpit* con Ncat)

```bash
$ ncat -l 127.0.0.1 8080 -c "echo 'HTTP/1.1 200 OK\r\n\r\n'; cat /dev/urandom" -k
```

- **Mecánica:** envía una cabecera HTTP válida seguida de un flujo infinito desde `/dev/urandom`.
- **Efecto en Nmap:** mantiene abierto el *socket* de lectura durante `-sV`, impidiendo que finalice el *host*. Como Nmap imprime los resultados por grupos de *hosts* al concluir el grupo, bloquea la salida del bloque afectado.
- **Defensa contra *web crawlers*:** bucles de enlaces, árboles de enlaces de gran profundidad y generación dinámica de contenido para agotar o desorientar el motor de rastreo.

---

[← Cap. 1](01%20-%20Resumen%20-%20Cap%C3%ADtulo%201%20-%20Fundamentos%20de%20Nmap.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 2 completo](../02%20-%20Cap%C3%ADtulo%202%20-%20Familiariz%C3%A1ndose%20con%20la%20familia%20de%20Nmap.md) | [Cap. 3 →](03%20-%20Resumen%20-%20Cap%C3%ADtulo%203%20-%20Escaneo%20de%20redes.md)
