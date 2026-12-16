---
title: "Creación de tus propios scripts en Lua para Nmap"
source_video: "16 - Creación de tus propios scripts en Lua para nmap.mp4"
duration: "00:04:51"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - reconocimiento
  - nmap
  - nse
  - lua
  - hack4u
---

# Creación de tus propios scripts en Lua para Nmap

Además de usar los scripts NSE que trae Nmap, puedes escribir los tuyos en **Lua**. En esta lección se crea un script mínimo que reporta los puertos TCP abiertos. Sirve para entender la estructura básica de un script: **head**, **rule** y **action**.

## Objetivos de aprendizaje

- Conocer las secciones de un script NSE: `description`, `portrule` y `action`.
- Escribir un `portrule` que filtre por protocolo y estado.
- Ejecutar un script propio con `--script <ruta>`.

## Estructura del script `example.nse` (⏱️ 00:00:06)

```lua
-- HEAD --

description = [[
Script de ejemplo que enumera y reporta puertos abiertos por TCP
]]

-- RULE --

portrule = function(host, port)
  return port.protocol == "tcp"
    and port.state == "open"
end

-- ACTION --

action = function(host, port)
  return "This port is open!"
end
```

### Sección HEAD (⏱️ 00:00:28)

Contiene la `description` del script, escrita entre `[[ ]]`.

### Sección RULE (⏱️ 00:00:57)

El `portrule` es una función que recibe el **host** y el **puerto**. Devuelve `true` cuando se cumple la condición:

- `port.protocol == "tcp"`: el protocolo es TCP.
- `and port.state == "open"`: el puerto está abierto.

Los puertos llegan desde el parámetro `-p` de Nmap (⏱️ 00:01:59).

### Sección ACTION (⏱️ 00:01:59)

Si el `portrule` se cumple, se ejecuta `action`, que devuelve el texto que se muestra en la consola.

> [!warning]
> Cada `function` debe cerrarse con `end`. Si no, da error de sintaxis (⏱️ 00:02:20).

## Ejecución (⏱️ 00:02:45)

Indica la **ruta absoluta** del script:

```bash
nmap --script /home/s4vitar/Desktop/s4vitar/Academia/example.nse -p22,80 192.168.111.1
```

```text
PORT   STATE SERVICE
22/tcp open  ssh
|_example: This port is open!
80/tcp open  http
|_example: This port is open!
MAC Address: F4:69:42:F4:A7:D0 (Askey Computer)

Nmap done: 1 IP address (1 host up) scanned in 0.51 seconds
```

> [!note]
> El autocompletado de rutas que se ve en el vídeo viene del entorno configurado en el curso *Personalización de Linux* de la academia.

## Scripts reales (⏱️ 00:03:27)

Los scripts oficiales, como `ftp-anon.nse`, son más complejos. Además de `description`, incluyen campos como `author`, `license` y `categories`, importan librerías y usan bucles y condicionales en `portrule` y `action`. No es un curso de Lua: la idea es saber que los scripts son totalmente personalizables.

## Práctica Guiada (Manos a la Obra)

1. Crea `example.nse` con el contenido de arriba.
2. Ejecútalo contra tu router o tu propio equipo:
   ```bash
   nmap --script "$(pwd)/example.nse" -p22,80,443 <IP>
   ```
3. Modifica el `portrule` para que reporte solo los puertos abiertos **mayores de 1024**:
   ```lua
   portrule = function(host, port)
     return port.protocol == "tcp" and port.state == "open" and port.number > 1024
   end
   ```
4. Haz que `action` devuelva también el número de puerto:
   ```lua
   action = function(host, port)
     return "Port " .. port.number .. " is open!"
   end
   ```
5. Lee la estructura de un script oficial:
   ```bash
   head -60 /usr/share/nmap/scripts/ftp-anon.nse
   ```

- [ ] Script `example.nse` funcionando.
- [ ] `portrule` modificado con una condición extra.
- [ ] Estructura de `ftp-anon.nse` revisada.

## Preguntas de Repaso

> [!question]- ¿Qué tres secciones básicas tiene un script NSE?
> HEAD (con `description` y metadatos), RULE (`portrule`, que decide cuándo actuar) y ACTION (`action`, lo que se ejecuta y se muestra).

> [!question]- ¿Qué parámetros recibe `portrule` y qué debe devolver?
> Recibe `host` y `port`. Devuelve un booleano que indica si se ejecuta `action` para ese puerto.

> [!question]- ¿Cómo se filtra por puertos TCP abiertos en el `portrule`?
> Con `port.protocol == "tcp" and port.state == "open"`.

> [!question]- ¿Cómo se ejecuta un script NSE propio?
> Con `nmap --script /ruta/absoluta/script.nse -p<puertos> <IP>`.

> [!question]- ¿Qué error típico hay al escribir las funciones en Lua?
> Olvidar el `end` que cierra cada `function`, lo que provoca un error de sintaxis.
