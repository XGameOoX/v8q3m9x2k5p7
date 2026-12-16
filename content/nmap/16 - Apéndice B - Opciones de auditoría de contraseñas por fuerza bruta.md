# Apéndice B: Opciones de auditoría de contraseñas por fuerza bruta

[← Apéndice A](15%20-%20Ap%C3%A9ndice%20A%20-%20Opciones%20de%20HTTP%2C%20HTTP%20pipelining%20y%20web%20crawling.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Apéndice C →](17%20-%20Ap%C3%A9ndice%20C%20-%20Depuraci%C3%B3n%20de%20NSE.md)

Este apéndice cubre las opciones de auditoría de contraseñas por fuerza bruta que admite NSE. Estas opciones de configuración a veces vienen definidas dentro de los propios *scripts*, por lo que es posible que no necesites ajustarlas para encontrar credenciales débiles. Sin embargo, para pruebas más exhaustivas, al menos necesitaremos trabajar con diccionarios personalizados, como se mostrará más adelante.

Al utilizar *scripts* de auditoría de contraseñas por fuerza bruta, para emplear listas diferentes de nombres de usuario y contraseñas, establece los argumentos `userdb` y `passdb`:

```bash
$ nmap --script <brute force script> --script-args userdb=/var/usernames.txt,passdb=/var/passwords.txt <target>
```

Para detener la ejecución tras encontrar una cuenta válida, utiliza el argumento `brute.firstOnly`:

```bash
$ nmap--script <brute force script> --script-args brute.firstOnly <target>
```

Por defecto, el motor de fuerza bruta (`unpwdb`) utiliza la plantilla de temporización (*timing template*) de Nmap para establecer los siguientes límites de tiempo de espera (*timeout*):

- **-T3, T2, T1**: 10 minutos
- **-T4**: 5 minutos
- **-T5**: 3 minutos

Para definir un límite de tiempo de espera diferente, usa el argumento `unpwdb.timelimit`. Para ejecutarlo de forma indefinida, establécelo en `0`:

```bash
$ nmap --script <brute force script> --script-args unpwdb.timelimit=0
<target>
$ nmap --script <brute force script> --script-args unpwdb.timelimit=60m
<target>
```

## Modos de fuerza bruta

La biblioteca `brute` admite distintos modos que modifican las combinaciones utilizadas en el ataque. Los modos disponibles son los siguientes:

- `user`: en este modo, para cada usuario listado en `userdb` se probarán todas las contraseñas de `passdb`, como se muestra a continuación:

  ```bash
  $ nmap --script <brute force script> --script-args brute.mode=user
  <target>
  ```
- `pass`: en este modo, para cada contraseña listada en `passdb` se probarán todos los usuarios de `userdb`, como se muestra a continuación:

  ```bash
  $ nmap --script <brute force script> --script-args brute.mode=pass
  <target>
  ```
- `creds`: este modo requiere el argumento adicional `brute.credfile`, como se muestra a continuación:

  ```bash
  $ nmap--script <brute force script> --script-args brute.mode=creds,brute.credfile=./creds.txt <target>
  ```

Para asegurarte de probar cada contraseña solo una vez, utiliza el argumento `brute.unique`. Viene activado por defecto. Establécelo en `false` para deshabilitarlo:

```bash
$ nmap --script <brute force script> --script-args brute.unique=false
<target>
```

Para configurar el número de reintentos en caso de que falle un intento, utiliza el argumento `brute.retries`. El valor predeterminado es `3`:

```bash
$ nmap --script <brute force script> --script-args brute.retries=1 <target>
```

Para intentar usar el nombre de usuario como contraseña, emplea el argumento `brute.useraspass`. El valor predeterminado es `true`. Veamos el siguiente comando:

```bash
$ nmap --script <brute force script> --script-args brute.useraspass=false
<target>
```

Para intentar probar contraseñas vacías, utiliza el argumento `brute.emptypass`. El valor predeterminado es `false`, por lo que podrías pasar por alto contraseñas vacías:

```bash
$ nmap --script <brute force script> --script-args brute.emptypass=true
<target>
```

Para establecer el tiempo de espera entre intentos de inicio de sesión, utiliza el argumento `brute.delay`. El valor predeterminado es `0`:

```bash
$ nmap --script <brute force script> --script-args brute.delay=1s <target>
```

Al trabajar con servicios que solo requieren una contraseña, como Redis, utiliza el argumento `brute.passonly`. El valor predeterminado es `false`:

```bash
$ nmap --script <brute force script> --script-args brute.passonly=true
<target>
```

---

[← Apéndice A](15%20-%20Ap%C3%A9ndice%20A%20-%20Opciones%20de%20HTTP%2C%20HTTP%20pipelining%20y%20web%20crawling.md) | [Índice general](00%20-%20%C3%8Dndice%20general.md) | [Apéndice C →](17%20-%20Ap%C3%A9ndice%20C%20-%20Depuraci%C3%B3n%20de%20NSE.md)
