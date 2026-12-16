---
title: "Uso de scripts y categorías en Nmap para aplicar reconocimiento"
source_video: "15 - Uso de scripts y categorías en nmap para aplicar reconocimiento.mp4"
duration: "00:19:20"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - reconocimiento
  - nmap
  - nse
  - hack4u
---

# Uso de scripts y categorías en Nmap para aplicar reconocimiento

Nmap incluye cientos de scripts escritos en **Lua**: los scripts del **NSE** (*Nmap Scripting Engine*). Amplían el reconocimiento con usuarios anónimos de FTP, `robots.txt`, *fuzzing* de directorios, detección de vulnerabilidades, etc. En esta lección se ve cómo localizarlos, cómo lanzar los básicos (`-sC`), cómo filtrar por categorías y cómo usar un script concreto (`http-enum`). Para ver qué hace un script por dentro, se analiza su tráfico con `tcpdump` y `tshark`.

## Objetivos de aprendizaje

- Localizar los scripts `.nse` del sistema.
- Lanzar los scripts básicos de reconocimiento con `-sC` (o `-sCV` junto con `-sV`).
- Listar las 14 categorías de scripts y combinarlas con `and` / `or`.
- Ejecutar un script concreto con `--script`.
- Analizar con `tshark` las peticiones que hace `http-enum`.

## Dónde están los scripts (⏱️ 00:00:06)

```bash
locate .nse
# /usr/share/nmap/scripts/...

locate .nse | wc -l
# 606
```

Son **606 scripts** en Lua (en la versión del instructor), dentro de `/usr/share/nmap/scripts/`.

## Scripts básicos: `-sC` (⏱️ 00:00:57)

```bash
nmap -p22 -sC -sV 192.168.111.1
nmap -p22 -sCV 192.168.111.1     # Equivalente compacto
```

`-sC` **no lanza los 606 scripts**, lo que sería eterno y muy agresivo. Lanza un conjunto de los más populares, con mucha probabilidad de dar información útil (⏱️ 00:01:24). En el router no aporta nada nuevo, pero en otros servicios sí.

| Script | Qué detecta |
|---|---|
| `ftp-anon.nse` | Si el FTP permite el usuario **Anonymous**: entrar como invitado sin contraseña, a veces con permiso para subir archivos. |
| `http-robots.txt.nse` | Si existe `robots.txt` y qué rutas lista, sin necesidad de fuerza bruta. |

### Estructura de un script (⏱️ 00:03:44)

Con `cat` se puede leer cualquier script. El de `http-robots.txt` incluye un ejemplo de salida (`156 disallowed entries`, `/index.html`, `/nwshp`, `/search`…). Un script suele tener tres partes: **description**, **rule** (reglas) y **action** (acción). En la clase siguiente se crea uno.

## Categorías (⏱️ 00:04:53)

Cada script pertenece a una o varias categorías. Para listarlas:

```bash
locate .nse | xargs grep "categories" | grep -oP '".*?"' | sort -u
```

```text
"auth"
"broadcast"
"brute"
"default"
"discovery"
"dos"
"exploit"
"external"
"fuzzer"
"intrusive"
"malware"
"safe"
"version"
"vuln"
```

```bash
locate .nse | xargs grep "categories" | grep -oP '".*?"' | sort -u | wc -l
# 14
```

- `xargs` aplica el `grep` a cada script.
- `grep -oP '".*?"'` extrae lo que va entre comillas dobles. `.*?` es una coincidencia no codiciosa (⏱️ 00:05:53).
- `sort -u` ordena y elimina repetidos (⏱️ 00:06:10).

Ejemplo: `targets-asn.nse` tiene las categorías `discovery`, `external` y `safe` (⏱️ 00:05:39).

### Combinar categorías (⏱️ 00:06:38)

> [!warning]
> Lanzar solo `vuln` puede ser **muy intrusivo**: pierdes el control de qué se intenta explotar, y en producción "la cosa se puede tensar".

Para usarlos como *checkers* poco intrusivos se combinan `vuln` **y** `safe`:

```bash
nmap -p22 192.168.111.1 --script "vuln and safe"
```

- `"vuln and safe"`: scripts que tienen **las dos** categorías.
- `"vuln or safe"`: scripts que tienen **cualquiera** de las dos (⏱️ 00:07:47).

> [!note]
> En el router no encuentra nada. Contra una máquina vulnerable a **EternalBlue (MS17-010)** en el puerto 445, esta combinación lo detectaría (⏱️ 00:08:11).

## Script concreto: `http-enum` (⏱️ 00:08:37)

### Laboratorio: un servidor web local

```bash
mkdir admin
python3 -m http.server 80
```

Comprueba quién ocupa el puerto 80 y desde qué ruta sirve (⏱️ 00:09:02):

```bash
lsof -i:80          # Muestra python3 y su PID
pwdx <PID>          # Directorio de trabajo del proceso
```

En `http://localhost` aparece el directorio `admin/`.

### *Fuzzing* con Nmap (⏱️ 00:10:10)

```bash
nmap -p80 192.168.111.42 --script http-enum
```

`http-enum` actúa como **fuzzer**. Prueba por **fuerza bruta** un diccionario interno de unas mil rutas (`/admin`, `/test`, `/login`…) con peticiones `GET`, y reporta las rutas según el **código de estado** de la respuesta (⏱️ 00:10:32 – 00:11:19):

| Código | Significado |
|---|---|
| `200` | OK: el recurso existe. |
| `301` / `302` | Redirección. |
| `401` | No autorizado. |
| `404` | No encontrado. |
| `500` | Error interno del servidor. |

En los logs del servidor Python se ven todas las rutas probadas. Al final, Nmap reporta `/admin/` como posible directorio (⏱️ 00:11:48).

## Ver qué hace un script por dentro (⏱️ 00:12:14)

1. Captura el tráfico. Como el escaneo es **contra tu propio equipo**, la interfaz es la **loopback** (`lo`), no `ens33` (⏱️ 00:13:28):
   ```bash
   tcpdump -i lo -w Captura.cap -v
   ```
2. Con el servidor Python levantado, lanza `http-enum` y para la captura.
3. Analízala desde la consola con **`tshark`**, la versión de terminal de Wireshark (⏱️ 00:13:02):
   ```bash
   tshark -r Captura.cap 2>/dev/null
   tshark -r Captura.cap -Y "http" 2>/dev/null     # -Y: filtro de visualización
   ```
4. Representa los paquetes en JSON para ver sus campos (⏱️ 00:15:44):
   ```bash
   tshark -r Captura.cap -Y "http" -T json 2>/dev/null
   ```
5. Extrae el campo `tcp.payload` (está en hexadecimal) y conviértelo a texto con `xxd` (⏱️ 00:16:12 – 00:16:39):
   ```bash
   tshark -r Captura.cap -Y "http" -Tfields -e tcp.payload 2>/dev/null | xxd -ps -r
   ```
6. Quédate con las rutas de las peticiones `GET` y cuéntalas (⏱️ 00:17:31 – 00:18:21):
   ```bash
   tshark -r Captura.cap -Y "http" -Tfields -e tcp.payload 2>/dev/null | xxd -ps -r | grep "GET" | awk '{print $2}' | sort -u | wc -l
   # 1089
   ```

Así se ve que `http-enum` prueba **1089 rutas únicas** (por ejemplo, `/webshare/`, `/www/`, `/xml/`, `/zipfiles/`, `/sitecore/login/default.aspx`…).

> [!note] Métodos HTTP (⏱️ 00:14:22)
> **GET** se usa al acceder a una ruta en la URL. **POST** se usa normalmente al enviar formularios, como los de autenticación. Los datos enviados por POST se ven con **Burp Suite** o con la consola del navegador. Se verá más adelante.

> [!tip]
> Conocer los scripts más útiles y saber cuándo usarlos depende de investigar cada uno. Con `tcpdump` + `tshark` puedes entender cualquier script (⏱️ 00:18:44).

## Práctica Guiada (Manos a la Obra)

1. Cuenta los scripts NSE de tu sistema y lista las categorías:
   ```bash
   locate .nse | wc -l
   locate .nse | xargs grep "categories" | grep -oP '".*?"' | sort -u
   ```
2. Lee el script `ftp-anon.nse` e identifica description, categories y action:
   ```bash
   cat /usr/share/nmap/scripts/ftp-anon.nse | less
   ```
3. Monta el servidor de prueba y lanza `http-enum`:
   ```bash
   mkdir -p /tmp/web/admin && cd /tmp/web && sudo python3 -m http.server 80
   nmap -p80 127.0.0.1 --script http-enum
   ```
4. Captura el tráfico por `lo` y cuenta las rutas probadas con `tshark`, como en el paso 6 de arriba.
5. Prueba `--script "vuln and safe"` contra tu router.

- [ ] Categorías listadas.
- [ ] `http-enum` encuentra `/admin/`.
- [ ] Número de rutas del diccionario calculado con `tshark`.

## Preguntas de Repaso

> [!question]- ¿Qué hace `-sC` y lanza todos los scripts?
> Lanza un conjunto de scripts básicos y populares de reconocimiento (categoría `default`). No los lanza todos.

> [!question]- ¿Qué detectan `ftp-anon` y `http-robots.txt`?
> `ftp-anon`, si el FTP permite el usuario Anonymous. `http-robots.txt`, si existe `robots.txt` y qué rutas contiene.

> [!question]- ¿Qué diferencia hay entre `--script "vuln and safe"` y `--script "vuln or safe"`?
> `and` lanza solo los scripts que tienen ambas categorías. `or` lanza los que tienen cualquiera de las dos.

> [!question]- ¿Por qué no conviene lanzar solo la categoría `vuln` en producción?
> Porque puede ser muy intrusiva e intentar explotar vulnerabilidades sin control, con riesgo para el servicio.

> [!question]- ¿Qué hace `http-enum` y cómo decide si una ruta existe?
> Hace fuerza bruta de rutas con un diccionario interno mediante peticiones GET. Reporta las rutas según el código de estado (200, 301/302, 401…).

> [!question]- ¿Por qué hubo que capturar por `lo` y no por `ens33`?
> Porque el escaneo iba contra el propio equipo, y ese tráfico pasa por la interfaz loopback.

> [!question]- ¿Cómo se convierte a texto el `tcp.payload` que extrae `tshark`?
> Con `xxd -ps -r`, que convierte el hexadecimal plano a binario o texto.
