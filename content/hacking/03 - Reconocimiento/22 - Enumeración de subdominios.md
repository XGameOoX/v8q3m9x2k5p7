---
title: "Enumeración de subdominios"
source_video: "22 - Enumeración de subdominios.mp4"
duration: "00:21:14"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - reconocimiento
  - subdominios
  - gobuster
  - wfuzz
  - hack4u
---

# Enumeración de subdominios

El programa de Tinder en HackerOne incluye **`*.tinder.com`**, así que cada subdominio descubierto es superficie de ataque válida. A veces aparecen entornos de **pruebas o preproducción** (`staging`, `dev`…) con información que no debería estar expuesta. En esta lección se combinan técnicas **pasivas** (sin tocar el objetivo, con información indexada o pública) y **activas** (fuerza bruta contra el servidor).

## Objetivos de aprendizaje

- Distinguir entre enumeración pasiva y activa.
- Enumerar subdominios de forma pasiva con **phonebook.cz**, **ctfr** (transparencia de certificados) y **Sublist3r**.
- Enumerar de forma activa con **gobuster vhost** y **wfuzz** con la cabecera `Host`.
- Usar los diccionarios de **SecLists** y filtrar por código de estado.

## Pasiva: phonebook.cz (⏱️ 00:00:06)

Además de correos, phonebook.cz tiene las pestañas **Domains** y **URLs**:

- **Domains** con `tinder.com`: `help`, `go`, `appmail`, `invite`, `policies`, `pulse`, `updates`, `tech`, `staging`…
- **URLs**: rutas indexadas bajo el dominio (⏱️ 00:01:01).

> [!note]
> Es **pasivo**: recoge información indexada en buscadores y no lanza fuerza bruta. A veces te ahorra el ataque activo (⏱️ 00:01:29).

## Pasiva: ctfr y la transparencia de certificados SSL (⏱️ 00:02:51)

**ctfr** consulta los registros de *Certificate Transparency* de **crt.sh** y muestra en consola los subdominios que aparecen en los certificados emitidos.

```bash
cd /opt
git clone https://github.com/UnaPibaGeek/ctfr
cd ctfr
pip3 install -r requirements.txt
python3 ctfr.py -d tinder.com
```

Resultados: `pulse`, `policies`, `matchmaker`, `lite`, `link`, `go`, `emoji`… Casi cualquier dominio devuelve subdominios con este método (⏱️ 00:04:33).

## Activa: gobuster vhost (⏱️ 00:04:57)

**gobuster** está escrito en **Go**, un lenguaje muy eficiente con sockets y conexiones. Suele venir instalado en Kali y Parrot. Si no:

```bash
go install github.com/OJ/gobuster/v3@latest
```

### Diccionarios: SecLists (⏱️ 00:06:48)

Repositorio de Daniel Miessler con diccionarios de todo tipo: usuarios, contraseñas, rutas, CMS… Clónalo en `/usr/share`:

```bash
cd /usr/share
git clone https://github.com/danielmiessler/SecLists
```

Para subdominios: `Discovery/DNS/subdomains-top1million-5000.txt` (5000 entradas) o `subdomains-top1million-110000.txt` (110 000).

### Ejecución (⏱️ 00:06:22)

```bash
gobuster vhost -u https://tinder.com -w /usr/share/SecLists/Discovery/DNS/subdomains-top1million-5000.txt -t 20 | grep -v "403"
```

| Parámetro | Función |
|---|---|
| `vhost` | Modo de enumeración de *virtual hosts* (fuerza bruta: **activo**). |
| `-u` | URL objetivo. |
| `-w` | Diccionario. |
| `-t 20` | 20 hilos en paralelo. |

La mayoría de las respuestas son **403 Forbidden**, así que se filtran con `grep -v "403"` (⏱️ 00:09:06 – 00:09:34). Con el diccionario de 110 000 no aparecieron subdominios nuevos. Algunos subdominios existentes no están en ningún diccionario (⏱️ 00:10:52).

> [!note]
> En versiones recientes de gobuster (3.2+), el modo `vhost` necesita `--append-domain` para formar `palabra.tinder.com`.

## Activa: wfuzz con la cabecera `Host` (⏱️ 00:11:21)

**wfuzz** es una herramienta de *fuzzing* muy flexible: rutas, parámetros GET/POST, extensiones, varios campos a la vez… Para el instructor es más cómoda que gobuster a la hora de filtrar.

- La palabra clave **`FUZZ`** marca dónde se sustituye cada entrada (*payload*) del diccionario (⏱️ 00:12:38).
- Para descubrir rutas se usaría `https://dominio/FUZZ` con `Discovery/Web-Content/directory-list-2.3-medium.txt` (unas 220 000 rutas).
- Para subdominios se coloca `FUZZ` en la cabecera **`Host`** (⏱️ 00:13:09):

```bash
wfuzz -c -t 20 --hc=403 -w /usr/share/SecLists/Discovery/DNS/subdomains-top1million-5000.txt -H "Host: FUZZ.tinder.com" https://tinder.com
```

| Parámetro | Función |
|---|---|
| `-c` | Salida con colores. |
| `-t 20` | 20 hilos. |
| `-H "Host: FUZZ.tinder.com"` | Fuzzing de la cabecera `Host`. |
| `--hc=403` | **Oculta** las respuestas con código 403 (*hide code*). |
| `--sc=200,301` | Alternativa: **muestra** solo esos códigos (*show code*). |

Sin filtro, casi todo devuelve 403 con 915 caracteres, 110 palabras y 19 líneas. Las respuestas válidas destacan porque cambian de código y de tamaño (⏱️ 00:14:04 – 00:14:29):

```text
Target: http://tinder.com/
Total requests: 4989

ID           Response   Lines    Word       Chars       Payload
000000001:   301        7 L      11 W       167 Ch      "www"
000000067:   301        7 L      11 W       167 Ch      "staging"
000000401:   301        7 L      11 W       167 Ch      "tech"
000001681:   301        7 L      11 W       167 Ch      "lite"
```

> [!tip]
> Más adelante se verá cómo filtrar también por líneas, palabras y caracteres (`--hl`, `--hw`, `--hh`). Por ahora basta con ocultar el código que abunda.

## Pasiva: Sublist3r (⏱️ 00:16:28)

Aprovecha OSINT: consulta Baidu, Yahoo, Google, Bing, Ask, Netcraft, DNSdumpster, VirusTotal…

```bash
cd /opt
git clone https://github.com/aboul3la/Sublist3r
cd Sublist3r
python3 setup.py install
pip3 install -r requirements.txt
python3 sublist3r.py -d tinder.com
```

En `tinder.com` solo encontró `go`, `www.help` y `policies`. Con otros dominios, como `linkedin.com` (`about`, `business`, `developer`, `learning`…), devuelve más (⏱️ 00:17:49 – 00:19:16).

> [!important] Varios frentes (⏱️ 00:18:45 – 00:20:02)
> Ninguna herramienta es perfecta. Usa varias, junta los resultados y quita los duplicados con `sort -u`. Esa lista será la base de la auditoría:
> ```bash
> cat ctfr.txt gobuster.txt wfuzz.txt sublist3r.txt | sort -u > subdominios.txt
> ```

## Práctica Guiada (Manos a la Obra)

> [!warning]
> La fuerza bruta (gobuster, wfuzz) es **activa**. Úsala solo contra dominios propios o incluidos en el scope de un programa.

1. Clona SecLists en `/usr/share` si no lo tienes.
2. Enumera de forma pasiva con ctfr y Sublist3r y guarda cada resultado en un archivo.
3. Enumera de forma activa con gobuster y wfuzz usando el diccionario de 5000 subdominios.
4. Une los resultados con `sort -u` y cuenta cuántos subdominios únicos tienes:
   ```bash
   sort -u *.txt | wc -l
   ```

- [ ] SecLists disponible.
- [ ] Enumeración pasiva hecha (ctfr + Sublist3r).
- [ ] Enumeración activa hecha (gobuster + wfuzz) con filtro de código.
- [ ] Lista final unificada.

## Preguntas de Repaso

> [!question]- ¿Qué diferencia hay entre enumeración pasiva y activa?
> La pasiva usa fuentes públicas (buscadores, registros de certificados) sin interactuar con el objetivo. La activa envía peticiones al objetivo, por ejemplo con fuerza bruta de diccionario.

> [!question]- ¿En qué se basa ctfr?
> En la transparencia de certificados SSL (crt.sh): los certificados emitidos para un dominio revelan sus subdominios.

> [!question]- ¿Cómo se enumeran subdominios con wfuzz?
> Poniendo `FUZZ` en la cabecera `Host` (`-H "Host: FUZZ.dominio.com"`) y filtrando la respuesta por defecto, por ejemplo con `--hc=403`.

> [!question]- ¿Qué diferencia hay entre `--hc` y `--sc` en wfuzz?
> `--hc` oculta las respuestas con los códigos indicados. `--sc` muestra solo esas.

> [!question]- ¿Qué diccionario de SecLists se usa para subdominios?
> `Discovery/DNS/subdomains-top1million-5000.txt`, o la versión de 110 000 entradas para una búsqueda más exhaustiva.
