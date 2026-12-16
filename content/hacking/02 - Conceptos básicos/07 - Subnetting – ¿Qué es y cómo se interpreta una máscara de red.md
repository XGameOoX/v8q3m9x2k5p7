---
title: "Subnetting: qué es y cómo se interpreta una máscara de red"
source_video: "07 - Subnetting – ¿Qué es y cómo se interpreta una máscara de red.mp4"
duration: "00:10:13"
language: es
engine: agent
status: ready
tags:
  - curso
  - ti
  - redes
  - subnetting
  - hack4u
---

# Subnetting: qué es y cómo se interpreta una máscara de red

La máscara de red que muestra `ifconfig` (`255.255.255.0`) le dice al atacante cómo está estructurada la red y cómo plantear un escaneo para encontrar equipos. En esta lección se construye una hoja de cálculo en Google Sheets que muestra de dónde sale cada valor de la máscara (bit a bit) y cómo se obtiene el prefijo **CIDR**.

## Objetivos de aprendizaje

- Definir qué es el subnetting.
- Entender una máscara de red como 32 bits agrupados en 4 octetos.
- Calcular el valor decimal de un octeto con los pesos `128 64 32 16 8 4 2 1`.
- Obtener el prefijo CIDR contando los bits a `1`.
- Montar la hoja **Bits** del Excel de subnetting.

## La máscara de red desde el punto de vista del atacante (⏱️ 00:00:06)

```text
ens33: ...
        inet 192.168.111.42  netmask 255.255.255.0  broadcast 192.168.111.255
```

Con solo ver la máscara, el instructor ya saca conclusiones sobre cómo escanear la red para encontrar equipos conectados. Según la máscara, además, hay distintas **clases** de red.

## ¿Qué es el subnetting? (⏱️ 00:01:15)

> [!important] Definición
> El **subnetting** consiste en **dividir una red grande en varias subredes más pequeñas**. Debe hacerse con cuidado y planificación para **no desaprovechar direcciones IPv4**.

## Montar la hoja de cálculo (⏱️ 00:00:31)

El instructor crea en Google Drive una hoja de cálculo de Google llamada **Subnetting**, con una pestaña llamada **Bits**.

### Pesos de cada bit de un octeto (⏱️ 00:01:41)

En la fila 1 escribe los pesos de los 8 bits de un octeto: se empieza en 128 y se divide entre 2.

| A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|
| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

En la fila 2 pone un `1` debajo de cada peso. Un `1` significa que ese bit está **activo (ON)**. Un `0`, que no cuenta (⏱️ 00:02:12).

### Fórmula del valor decimal del octeto (⏱️ 00:02:38)

En la fila 3 se multiplica cada peso por su bit y se suman los resultados:

```text
=(A1*A2)+(B1*B2)+(C1*C2)+(D1*D2)+(E1*E2)+(F1*F2)+(G1*G2)+(H1*H2)
```

Con todos los bits a `1`:

128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = **255** (⏱️ 00:03:37)

Si un bit está a `0`, su producto es 0 y su peso no se suma.

### Repetir para los 4 octetos (⏱️ 00:04:13)

El bloque de 8 columnas se copia **tres veces más**, una por octeto. Al pegarlo, Google Sheets ajusta la fórmula a las columnas nuevas (`J1*J2`, `K1*K2`…). Para que quepa el cuarto bloque, se insertan 9 columnas a la derecha (⏱️ 00:05:30).

Consejos de formato que da el instructor:

- Seleccionar las columnas → clic derecho → **Cambiar tamaño de las columnas** → **Ajustar a los datos**.
- Combinar las celdas del resultado, añadir bordes y resaltar los resultados en negrita (`Ctrl+B`) y con un color de relleno.

### Cómo cambia el valor al apagar bits (⏱️ 00:05:58)

Si pones a `0` los bits de un octeto **de derecha a izquierda**, su valor baja:

| Bits | Valor |
|---|---|
| `11111111` | 255 |
| `11111110` | 254 |
| `11111100` | 252 |
| `11111000` | 248 |
| `11110000` | 240 |
| `11100000` | 224 |
| `11000000` | 192 |
| `10000000` | 128 |
| `00000000` | 0 |

Con el último octeto todo a `0` se obtiene la máscara **`255.255.255.0`** (⏱️ 00:06:33).

## Columnas CIDR y Total Hosts (⏱️ 00:06:33)

Se añaden dos columnas más:

- **CIDR**: estándar de red para interpretar direcciones IP. Se escribe como un prefijo: `/4`, `/5`, `/24`…
- **Total Hosts**: cuántos hosts se pueden repartir en la red o subred según la máscara. Se calcula en la clase siguiente.

### Fórmula del CIDR (⏱️ 00:08:14 – 00:09:38)

El CIDR es el **número de bits a `1`** de la máscara. La fórmula concatena una barra con el recuento de unos en todo el rango de bits (`A2:AI2`):

```text
=CONCATENAR("/"; CONTAR.SI(A2:AI2; 1))
```

Con la máscara `255.255.255.0` el resultado es **`/24`**, el típico de las redes de **clase C**, que se ven más adelante.

![Hoja "Bits" del Excel de subnetting: cuatro bloques de bits con pesos 128-1; los tres primeros octetos a 1 (255) y el último a 0, con CIDR /24 calculado](assets/07_subnetting_que_es_y_como_se_interpreta_una_mascara_de_red/07_subnetting_que_es_y_como_se_interpreta_una_mascara_de_red_10m12s.png)

> [!tip]
> Haz la hoja a la vez que el instructor. Se reutiliza en las siguientes clases de subnetting y en los cuestionarios.

## Práctica Guiada (Manos a la Obra)

1. Crea una hoja de cálculo de Google llamada `Subnetting` con una pestaña `Bits`.
2. Escribe los pesos `128 64 32 16 8 4 2 1` en la fila 1 y unos en la fila 2, cuatro veces (32 columnas de bits).
3. Escribe la fórmula `=(A1*A2)+…+(H1*H2)` para el primer octeto y cópiala a los otros tres.
4. Añade la columna CIDR con `=CONCATENAR("/"; CONTAR.SI(A2:AI2; 1))`. Ajusta el rango a tus columnas.
5. Comprueba estos valores cambiando bits:
   - `255.255.255.0` → `/24`
   - `255.255.0.0` → `/16`
   - `255.255.255.192` → `/26`
6. Contrasta en Linux con `ipcalc` (si no lo tienes, instálalo):
   ```bash
   ipcalc 192.168.111.42/24
   ```

- [ ] Hoja `Bits` creada con las fórmulas de octeto.
- [ ] Columna CIDR funcionando.
- [ ] Al menos tres máscaras comprobadas.

## Preguntas de Repaso

> [!question]- ¿Qué es el subnetting y por qué hay que planificarlo?
> Es dividir una red grande en subredes más pequeñas. Hay que planificarlo para no desaprovechar direcciones IPv4.

> [!question]- ¿De dónde sale el 255 de una máscara de red?
> De sumar los pesos de los 8 bits de un octeto con todos a 1: 128+64+32+16+8+4+2+1 = 255.

> [!question]- ¿Qué valor tiene un octeto `11100000`?
> 128 + 64 + 32 = **224**.

> [!question]- ¿Cómo se calcula el prefijo CIDR de una máscara?
> Contando los bits a 1 de los 32 bits. `255.255.255.0` tiene 24 unos, así que es `/24`.

> [!question]- ¿Qué CIDR corresponde a `255.255.255.192`?
> 24 + 2 bits (128 + 64) = **`/26`**.
