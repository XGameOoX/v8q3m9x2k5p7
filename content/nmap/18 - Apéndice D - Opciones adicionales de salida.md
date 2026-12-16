# Apéndice D: Opciones adicionales de salida

[← Apéndice C](17%20-%20Ap%C3%A9ndice%20C%20-%20Depuraci%C3%B3n%20de%20NSE.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Apéndice E →](19%20-%20Ap%C3%A9ndice%20E%20-%20Introducci%C3%B3n%20a%20Lua.md)

Este apéndice cubre las opciones de formato de salida que admite Nmap.

## Guardar la salida en todos los formatos

Nmap admite la opción alias `-oA <basename>`, que guarda los resultados del escaneo en todos los formatos disponibles: normal, XML y *grepable*. Los archivos se generan con las extensiones `.nmap`, `.xml` y `.grep`:

```bash
$ nmap -oA scanme scanme.nmap.org
```

Ejecutar el comando anterior equivale a ejecutar el siguiente comando:

```bash
$ nmap -oX scanme.xml -oNscanme.nmap -oG scanme.grep scanme.nmap.org
```

## Anexar registros de salida de Nmap

Por defecto, Nmap sobrescribe los archivos de registro (*logfiles*) cuando se utiliza cualquiera de las opciones de salida (`-oN`, `-oX`, `-oG` y `-oS`). Para anexar los resultados en lugar de sobrescribirlos, usa la directiva `--append-output`, como se muestra en el siguiente comando:

```bash
$ nmap --append-output -oN existing.log scanme.nmap.org
```

> [!important] Nota importante
> En los archivos XML, Nmap no reconstruirá la estructura en árbol. Si planeas realizar *parsing* o procesar los resultados, te recomiendo no utilizar esta opción a menos que estés dispuesto a corregir o dividir los archivos manualmente.

## Incluir información de depuración en los registros de salida

Nmap no incluye información de depuración, como advertencias y errores, al guardar la salida en modo normal (`-oN`) y *grepable* (`-oG`). Para hacer que Nmap incluya esta información, utiliza la directiva `--log-errors`, como se muestra en el siguiente comando:

```bash
$ nmap -A -T4 -oN output.txt --log-errors scanme.nmap.org
```

## Incluir el motivo del estado de un puerto o host

Para hacer que Nmap incluya el motivo por el cual un puerto se marca como abierto o cerrado y por qué el *host* se marca como activo, utiliza la opción `--reason`, como se muestra en el siguiente comando:

```bash
$ nmap --reason <target>
```

La opción `--reason` hará que Nmap incluya el tipo de paquete que determinó el estado del puerto y del *host*. Veamos el siguiente ejemplo:

```bash
$ nmap --reason scanme.nmap.org
Nmap scan report for scanme.nmap.org (74.207.244.221) Host is up, received echo-reply (0.12s latency).
Not shown: 96 closed ports Reason: 96 resets
PORT  STATE     SERVICE REASON
22/tcp    open   sshsyn-ack
25/tcp   filtered smtp    no-response 80/tcp    open  http    syn-ack 646/tcp filtered ldp    no-response
Nmap done: 1 IP address (1 host up) scanned in 3.60 seconds
```

## Detección de sistema operativo en modo detallado

Usa la detección de sistema operativo en modo detallado (*verbose*) para ver información adicional del *host*, como el número de secuencia IP ID utilizado para el escaneo inactivo (*idle scan*), mediante el siguiente comando:

```bash
# nmap -O -v <target>
```

---

[← Apéndice C](17%20-%20Ap%C3%A9ndice%20C%20-%20Depuraci%C3%B3n%20de%20NSE.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Apéndice E →](19%20-%20Ap%C3%A9ndice%20E%20-%20Introducci%C3%B3n%20a%20Lua.md)
