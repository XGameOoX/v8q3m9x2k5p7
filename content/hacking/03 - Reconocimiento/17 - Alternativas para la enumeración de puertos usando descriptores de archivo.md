---
title: "Alternativas para la enumeración de puertos usando descriptores de archivo"
source_video: "17 - Alternativas para la enumeración de puertos usando descriptores de archivo.mp4"
duration: "00:14:30"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - reconocimiento
  - bash
  - hack4u
---

# Alternativas para la enumeración de puertos usando descriptores de archivo

Conviene tener varias formas de hacer lo mismo. En algunas máquinas, un script en Bash es **más rápido que Nmap**. En esta lección se construye `portScan.sh`, un escáner de puertos que usa `/dev/tcp`, descriptores de archivo, un array de puertos e hilos en segundo plano.

## Objetivos de aprendizaje

- Detectar un puerto abierto con `/dev/tcp/<IP>/<puerto>` y el código de estado `$?`.
- Abrir y cerrar descriptores de archivo con `exec 3<>` / `exec 3<&-` / `exec 3>&-`.
- Capturar `Ctrl+C` con `trap` y una función.
- Recorrer un array de puertos lanzando las comprobaciones en segundo plano (`&` + `wait`).
- Ocultar y recuperar el cursor con `tput civis` / `tput cnorm`.

## Principio: `/dev/tcp` y códigos de estado (⏱️ 00:04:04)

```bash
echo '' > /dev/tcp/192.168.111.1/22
echo $?
# 0  -> puerto abierto (código de estado exitoso)

echo '' > /dev/tcp/192.168.111.1/29 2>/dev/null
echo $?
# 1  -> puerto cerrado (no exitoso)
```

Combinado con operadores lógicos (⏱️ 00:04:59):

```bash
# && solo se ejecuta si lo anterior tuvo éxito
(echo '' > /dev/tcp/192.168.111.1/80) 2>/dev/null && echo "[+] El puerto está abierto"

# || solo se ejecuta si lo anterior falló
(echo '' > /dev/tcp/192.168.111.1/29) 2>/dev/null || echo "[-] El puerto está cerrado"
```

### Con descriptores de archivo (⏱️ 00:05:51)

```bash
exec 3<> /dev/tcp/192.168.111.1/443   # Abre el descriptor 3 (lectura y escritura)
echo $?                                # 0 -> abierto

exec 3<&-   # Cierra la lectura del descriptor 3
exec 3>&-   # Cierra la escritura del descriptor 3
```

Contra el 444, el resultado es `Connection refused`. **Hay que cerrar siempre el descriptor** después de usarlo (⏱️ 00:06:38).

## El script `portScan.sh` (⏱️ 00:00:33)

```bash
#!/bin/bash

function ctrl_c(){
  echo -e "\n\n[!] Saliendo...\n"
  tput cnorm; exit 1
}

# Ctrl+C
trap ctrl_c SIGINT

declare -a ports=( $(seq 1 65535) )

function checkPort(){

  (exec 3<> /dev/tcp/$1/$2) 2>/dev/null

  if [ $? -eq 0 ]; then
    echo "[+] Host $1 - Port $2 (OPEN)"
  fi

  exec 3<&-
  exec 3>&-
}

tput civis # Ocultar el cursor

if [ $1 ]; then
  for port in ${ports[@]}; do
    checkPort $1 $port &
  done
else
  echo -e "\n[!] Uso: $0 <ip-address>\n"
fi

wait

tput cnorm
```

### Cómo funciona

| Bloque | Explicación |
|---|---|
| `trap ctrl_c SIGINT` | Al pulsar `Ctrl+C` (señal `SIGINT`), el flujo salta a la función `ctrl_c`. Esta muestra "Saliendo", recupera el cursor y sale con código **no exitoso** (`exit 1`) (⏱️ 00:01:23 – 00:02:12). |
| `declare -a ports=( $(seq 1 65535) )` | Array con todos los puertos generado con `seq` (⏱️ 00:02:46 – 00:03:10). |
| `for port in ${ports[@]}` | Recorre todos los elementos del array (⏱️ 00:03:34). |
| `if [ $1 ]` | Comprueba que se ha pasado la IP como primer argumento. Si no, muestra el uso con `$0`, que es el nombre del script (⏱️ 00:07:08 – 00:07:42). |
| `checkPort $1 $port &` | Lanza cada comprobación **en segundo plano** (hilos), lo que lo hace muy rápido (⏱️ 00:08:14 – 00:08:43). |
| Dentro de `checkPort` | `$1` es la IP y `$2` el puerto, porque son los argumentos de **la función**, no del script (⏱️ 00:09:10 – 00:09:40). |
| `2>/dev/null` | Oculta los errores de los puertos cerrados (⏱️ 00:10:06). |
| `if [ $? -eq 0 ]` | Si el código de estado es 0, el puerto está abierto (⏱️ 00:10:30). |
| `exec 3<&-` / `exec 3>&-` | Cierra el descriptor para que no haya conflictos (⏱️ 00:11:02). |
| `wait` | Espera a que terminen todos los hilos (⏱️ 00:11:30). |
| `tput civis` / `tput cnorm` | Oculta el cursor durante el escaneo y lo recupera al terminar o con `Ctrl+C` (⏱️ 00:12:50 – 00:13:38). |

## Ejecución (⏱️ 00:11:54)

```bash
chmod +x portScan.sh
./portScan.sh
# [!] Uso: ./portScan.sh <ip-address>

./portScan.sh 192.168.111.1
# [+] Host 192.168.111.1 - Port 22 (OPEN)
# [+] Host 192.168.111.1 - Port 80 (OPEN)
# [+] Host 192.168.111.1 - Port 443 (OPEN)
# [+] Host 192.168.111.1 - Port 16667 (OPEN)
```

> [!tip] Adáptate a la máquina (⏱️ 00:12:21)
> Unas veces Nmap es más rápido. Otras, aunque lances un escaneo rápido, Nmap no va bien y un script de Bash como este va más rápido. Hay que saber adaptar el escaneo a cada situación.

> [!note]
> El script usa conceptos de Bash (descriptores de archivo, códigos de estado, `trap`, arrays) del curso *Introducción a Linux* de la academia.

## Práctica Guiada (Manos a la Obra)

1. Comprueba a mano un puerto abierto y otro cerrado de tu router:
   ```bash
   (echo '' > /dev/tcp/<IP_ROUTER>/80) 2>/dev/null && echo "abierto" || echo "cerrado"
   ```
2. Escribe `portScan.sh`, dale permisos y ejecútalo:
   ```bash
   chmod +x portScan.sh
   ./portScan.sh <IP_ROUTER>
   ```
3. Compara el tiempo con Nmap:
   ```bash
   time ./portScan.sh <IP_ROUTER>
   time sudo nmap -p- --open -sS --min-rate 5000 -n -Pn <IP_ROUTER>
   ```
4. Pulsa `Ctrl+C` a mitad del escaneo y comprueba que sale "Saliendo" y que recuperas el cursor.

- [ ] Detección manual con `/dev/tcp` hecha.
- [ ] `portScan.sh` funcionando.
- [ ] Tiempo comparado con Nmap.

## Preguntas de Repaso

> [!question]- ¿Cómo indica Bash si un puerto TCP está abierto al usar `/dev/tcp`?
> Con el código de estado `$?`: 0 si la conexión tuvo éxito (abierto) y distinto de 0 si falló (cerrado).

> [!question]- ¿Qué hacen `exec 3<> /dev/tcp/IP/PUERTO`, `exec 3<&-` y `exec 3>&-`?
> El primero abre el descriptor 3 en lectura y escritura hacia el puerto. Los otros dos cierran la lectura y la escritura de ese descriptor.

> [!question]- ¿Para qué sirve `trap ctrl_c SIGINT`?
> Para que al pulsar Ctrl+C se ejecute la función `ctrl_c`, que limpia (recupera el cursor) y sale de forma controlada.

> [!question]- ¿Por qué el script es rápido?
> Porque lanza cada comprobación en segundo plano (`&`), en paralelo, y espera a todas con `wait`.

> [!question]- Dentro de `checkPort`, ¿a qué se refieren `$1` y `$2`?
> A los argumentos de la función: `$1` es la IP y `$2` el puerto que se le pasan al llamarla.
