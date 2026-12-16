---
title: "Fuzzing y enumeración de archivos en un servidor web (1/2)"
source_video: "25 - Fuzzing y enumeración de archivos en un servidor web (1-2).mp4"
duration: "00:18:12"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - reconocimiento
  - fuzzing
  - gobuster
  - wfuzz
  - hack4u
---

# Fuzzing y enumeración de archivos en un servidor web (1/2)

Una web no es solo su página principal. Hay directorios y archivos (`/admin`, `/login`, `index.html`…) que no siempre están enlazados y que pueden ser vectores de ataque. Esta fase es clave para el resto del curso. En esta primera parte se aplica **fuerza bruta de rutas** sobre `miwifi.com` (scope de Xiaomi en HackerOne) con **gobuster** y **wfuzz**, y se aprende a filtrar por código de estado y a probar extensiones.

## Objetivos de aprendizaje

- Diferenciar directorios de archivos en las rutas de una web.
- Usar `gobuster dir` con diccionario, hilos, extensiones y listas de códigos.
- Entender los códigos 200, 301, 403 y 404.
- Usar `wfuzz` con `FUZZ`, `--hc` y `-L`, y entender el efecto de la barra final.

## Rutas: directorios y archivos (⏱️ 00:00:59)

Si pasas el ratón por encima de los enlaces de la web, verás rutas como:

- `miwifi.com/miwifi_open.html` → un **archivo**.
- `xiaomi.cn/board/<id>` → un **directorio** (`board`) con un identificador dentro.

El objetivo es descubrir los que **no** están enlazados.

## gobuster dir (⏱️ 00:01:52)

### Instalación y reducción del binario (⏱️ 00:02:25)

Si no lo tienes, clona el repositorio en `/opt` y compila. El binario pesa unos 11 MB. Se puede reducir:

```bash
go build -ldflags "-s -w" .   # Sin símbolos de depuración: unos 7,5 MB
upx gobuster                  # Comprimido con UPX: unos 2,9 MB, misma funcionalidad
```

### Primer escaneo (⏱️ 00:03:18)

```bash
gobuster dir -u https://miwifi.com -w /usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt -t 200
```

- `dir`: modo de enumeración de directorios y archivos.
- Diccionario `directory-list-2.3-medium.txt`: unas 220 000 rutas.
- `-t 200`: 200 hilos. Es **fuerza bruta**.

### Códigos de estado (⏱️ 00:04:22)

| Código | Significado |
|---|---|
| **200** | OK: el recurso existe. |
| **301** | Redirección. Por ejemplo, `/help` → `/help/` (añade la barra final). |
| **403** | *Forbidden*: el servidor recibe la petición pero deniega el acceso. |
| **404** | *Not Found*: el recurso no existe. |

- `--add-slash` añade la barra final a cada ruta para ver el código "real" de los directorios (⏱️ 00:04:51).
- Puedes ver el código de estado en el navegador: `Ctrl+Shift+C` → **Network** → columna *Status* (⏱️ 00:06:25).

> [!tip] Fuga de información (⏱️ 00:06:58)
> La página 404 de `miwifi.com` muestra "Powered by Tengine" y un nombre de servidor interno. Es otra forma de identificar la tecnología, y algo que podría ir en el informe.

### Lista negra de códigos: `-b` (⏱️ 00:05:33)

```bash
gobuster dir -u https://miwifi.com -w /usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt -t 200 --add-slash -b 403,404
```

Por defecto, `-b` contiene el 404. Si lo sobrescribes solo con `403`, gobuster avisa de que hay respuestas 404 y pide excluirlas. Por eso hay que poner **`-b 403,404`**. Rutas encontradas: `faq`, `help`, `tw`, `hk`…

> [!warning] Es ruidoso (⏱️ 00:07:58)
> Cada petición queda registrada en los logs del servidor (Nginx). No se puede evitar: así funciona HTTP. Por eso es imprescindible tener autorización, en este caso la del programa de HackerOne.

### Extensiones: `-x` (⏱️ 00:09:20)

Para cada palabra del diccionario, prueba también las extensiones indicadas:

```bash
gobuster dir -u https://miwifi.com -w /usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt -t 50 -b 403,404 -x html,php,txt
```

> [!warning]
> - Con 200 hilos aparece `context deadline exceeded`. Baja a unos 50 (⏱️ 00:10:11).
> - **No combines `-x` con `--add-slash`**: gobuster probaría `index.html/`, que no tiene sentido (⏱️ 00:10:57).

Resultado: `index.html`, `jobs.html`, `hr.html`…

### Lista blanca de códigos: `-s` (⏱️ 00:11:48)

Para mostrar solo los 200 hay que **vaciar la lista negra por defecto**. Si no, da el error *status code blacklist is set by default…* (⏱️ 00:12:26):

```bash
gobuster dir -u https://miwifi.com -w /usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt -t 50 -x html -s 200 -b ''
```

> [!note]
> Como el scope incluye `*.miwifi.com`, también se podrían enumerar subdominios con `gobuster vhost` (⏱️ 00:12:57).

## wfuzz (⏱️ 00:13:22)

Existen muchas herramientas: dirbuster, dirb, dirsearch, wfuzz, ffuf… **wfuzz** es una de las preferidas del instructor por la cantidad de filtros que tiene.

```bash
wfuzz -c -t 200 -w /usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt https://miwifi.com/FUZZ
```

- `-c`: colores. `-t`: hilos.
- `FUZZ`: dónde se sustituye cada palabra del diccionario (⏱️ 00:14:16).

> [!tip] Cancelar limpiamente (⏱️ 00:14:42)
> wfuzz está escrito en Python. Con `Ctrl+C` a veces hay que pulsar tres veces y muestra errores. Es más limpio `Ctrl+Z` y luego `kill %` para matar el trabajo en segundo plano.

### Ocultar códigos: `--hc` (⏱️ 00:15:14)

```bash
wfuzz -c -t 200 --hc=404,403 -w /usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt https://miwifi.com/FUZZ
```

Aparecen `privacy`, `help`, `report`, `faq`, `app`, `connect`… muchos con 301 (⏱️ 00:16:22).

### Redirecciones: `-L` frente a la barra final (⏱️ 00:16:49)

- `-L` sigue las redirecciones para mostrar el código final, pero en esta prueba dejó de mostrar resultados.
- Alternativa: quitar `-L` y poner `FUZZ/` con barra final, como con `--add-slash` en gobuster (⏱️ 00:17:11):

```bash
wfuzz -c -t 200 --hc=404,403 -w /usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt https://miwifi.com/FUZZ/
```

Ahora salen `faq` y `help` con 200, pero otras rutas como `connect` desaparecen. Se investiga en la segunda parte.

## Práctica Guiada (Manos a la Obra)

> [!warning]
> Solo contra dominios del scope o laboratorios propios, como un contenedor con Apache o Nginx local.

1. Lanza un escaneo básico de directorios:
   ```bash
   gobuster dir -u http://<objetivo> -w /usr/share/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt -t 50 -b 403,404
   ```
2. Repite con extensiones (sin `--add-slash`):
   ```bash
   gobuster dir -u http://<objetivo> -w <diccionario> -t 50 -b 403,404 -x html,php,txt
   ```
3. Muestra solo los 200:
   ```bash
   gobuster dir -u http://<objetivo> -w <diccionario> -t 50 -s 200 -b ''
   ```
4. Haz lo mismo con wfuzz:
   ```bash
   wfuzz -c -t 50 --hc=404,403 -w <diccionario> http://<objetivo>/FUZZ
   ```
5. Compara los resultados con `FUZZ` y con `FUZZ/`.

- [ ] Escaneo de directorios con gobuster.
- [ ] Extensiones probadas.
- [ ] Lista blanca (`-s 200 -b ''`) funcionando.
- [ ] wfuzz con `--hc` funcionando.

## Preguntas de Repaso

> [!question]- ¿Qué indica un 301 al pedir `/help`?
> Que el servidor redirige a otra URL, normalmente `/help/` con la barra final, porque es un directorio.

> [!question]- ¿Por qué `-b 403` da error en gobuster?
> Porque sobrescribe la lista negra por defecto (404) y gobuster empieza a recibir 404 que ya no filtra. Hay que poner `-b 403,404`.

> [!question]- ¿Cómo se muestran solo los códigos 200 en gobuster?
> Con `-s 200 -b ''`: lista blanca 200 y lista negra vacía.

> [!question]- ¿Por qué no se debe combinar `-x` con `--add-slash`?
> Porque añadiría la barra a los archivos (`index.html/`) y no los encontraría.

> [!question]- ¿Qué hace `--hc=404,403` en wfuzz?
> Oculta las respuestas con los códigos 404 y 403.

> [!question]- ¿Se puede evitar que el fuzzing deje huella?
> No. Cada petición queda en los logs del servidor web. Por eso solo se hace con autorización.
