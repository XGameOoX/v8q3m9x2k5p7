# Resumen técnico — Capítulo 11: Optimización de escaneos

[← Cap. 10](10%20-%20Resumen%20-%20Cap%C3%ADtulo%2010%20-%20Escaneo%20de%20mainframes.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 11 completo](../11%20-%20Cap%C3%ADtulo%2011%20-%20Optimizaci%C3%B3n%20de%20escaneos.md) | [Cap. 12 →](12%20-%20Resumen%20-%20Cap%C3%ADtulo%2012%20-%20Generaci%C3%B3n%20de%20informes%20de%20escaneo.md)

## 1. Omisión de fases de escaneo y optimización DNS

Nmap divide cada ejecución en fases secuenciales. Algunas se ejecutan por defecto (descubrimiento de hosts, resolución DNS inversa, escaneo de puertos) y pueden omitirse cuando la información ya se conoce o no se requiere.

### Fases y flags de control

| Fase | Comportamiento por defecto | Flag de control / optimización | Efecto |
| :--- | :--- | :--- | :--- |
| Enumeración de objetivos | Analiza la lista de objetivos y resuelve nombres de dominio. | Usar direcciones IP directamente | No puede omitirse la fase, pero evita consultas DNS directas. |
| Descubrimiento de hosts | Envía *ICMP Echo Request* (tipo 8/código 0), TCP SYN al puerto 443, TCP ACK al puerto 80 e *ICMP Timestamp Request* (tipo 13/código 0). | `-Pn` | Omite la fase de descubrimiento y trata los objetivos como en línea. |
| Resolución DNS inversa | Realiza consultas PTR (`in-addr.arpa`) vía UDP/53 para cada IP. | `-n` | Omite la resolución DNS inversa. |
| Resolución DNS inversa (forzada) | Solo resuelve hosts activos si no se usa `-n`. | `-R` | Fuerza la resolución DNS inversa. |
| Servidores DNS | Usa los servidores DNS configurados en el sistema. | `--dns-servers <ip1,ip2>` | Especifica servidores DNS alternativos para reducir latencia. |
| Escaneo de puertos | Escaneo SYN o *TCP connect* según privilegios del usuario. | `-sn` | Omite el escaneo de puertos (útil para descubrimiento o solo DNS inverso). |
| Diagnóstico de tráfico | Oculto. | `--packet-trace` | Muestra cada sonda enviada/recibida para verificar fases omitidas. |

### Comandos de referencia

```bash
# Escaneo completo de puertos en modo agresivo omitiendo ping y DNS inverso
nmap -T4 -n -Pn -p- <target>

# Verificar con packet-trace la omisión de descubrimiento y DNS inverso
nmap -Pn -p80 -n --packet-trace scanme.nmap.org

# Solo descubrimiento de hosts y resolución DNS inversa (sin escanear puertos)
nmap -sn -R --packet-trace 74.207.244.221

# Usar servidores DNS específicos (ej. Google DNS)
nmap -R --dns-servers 8.8.8.8,8.8.4.4 -O scanme.nmap.org

# Medir velocidad del servidor DNS ejecutando únicamente resolución inversa
nmap -R -Pn -sn 74.207.244.221
```

---

## 2. Plantillas de temporización (`-T0` a `-T5`)

La opción `-T<0-5>` aplica conjuntos predefinidos de parámetros de temporización y rendimiento adaptados a las condiciones de la red y al perfil de detección requerido.

### Comparativa de valores iniciales (`Timing report` con `-d`)

En todas las plantillas, `hostgroups` parte de `min 1, max 100000` y `min-rate: 0, max-rate: 0`.

| Plantilla | Flag | `rtt-timeouts` (init / min / max ms) | `max-scan-delay` (TCP / UDP / SCTP ms) | `parallelism` (min / max) | `max-retries` | `host-timeout` (ms) | Perfil de uso |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Paranoid** | `-T0` | 300000 / 100 / 300000 | 1000 / 1000 / 1000 | 0 / 1 | 10 | 0 | Evasión de IDS por intervalo; 1 puerto a la vez, 5 min entre sondas. |
| **Sneaky** | `-T1` | 15000 / 100 / 15000 | 1000 / 1000 / 1000 | 0 / 1 | 10 | 0 | Evasión de IDS; sigue siendo muy lenta. |
| **Polite** | `-T2` | 1000 / 100 / 10000 | 1000 / 1000 / 1000 | 0 / 1 | 10 | 0 | Muy conservadora; minimiza interferencia sobre el objetivo. |
| **Normal** | `-T3` | 1000 / 100 / 10000 | 1000 / 1000 / 1000 | 0 / 0 | 10 | 0 | Plantilla predeterminada cuando no se especifica `-T`. |
| **Aggressive** | `-T4` | 500 / 100 / 1250 | 10 / 1000 / 10 | 0 / 0 | 6 | 0 | Recomendada para conexiones de banda ancha y Ethernet. |
| **Insane** | `-T5` | 250 / 50 / 300 | 5 / 1000 / 5 | 0 / 0 | 2 | 900000 | Máxima velocidad sacrificando precisión. |

### Inspección de parámetros activos

```bash
# Mostrar el Timing report antes de iniciar el escaneo
nmap -T4 -d 192.168.4.20
nmap -d <target>
```

- El modo interactivo de Nmap permite modificar en tiempo de ejecución el nivel de detalle (*verbose*), la depuración y la traza de paquetes, pero no incluye soporte nativo para cambiar opciones de temporización o rendimiento en caliente (el capítulo referencia un parche no oficial de junio de 2012 en `https://seclists.org/nmap-dev/2012/q2/883` para ajustar `--min-rate` y `--max-rate` dinámicamente).

---

## 3. Parámetros de temporización y estimación de RTT con `nping`

Aunque Nmap calcula dinámicamente el *Round Trip Time* (RTT), los *timeouts* y los retardos entre sondas, estos valores pueden ajustarse manualmente para combinarlos con una plantilla `-T`.

### Flags de temporización

| Parámetro | Función |
| :--- | :--- |
| `--initial-rtt-timeout <tiempo>` | Define el tiempo de espera inicial de ida y vuelta para las sondas. |
| `--max-rtt-timeout <tiempo>` | Define el tiempo máximo de espera de ida y vuelta antes de reintentar o marcar sin respuesta. |
| `--scan-delay <tiempo>` | Establece un retardo mínimo entre sondas enviadas al mismo host. |
| `--max-scan-delay <tiempo>` | Limita el retardo máximo que Nmap aplicará entre sondas. |
| `--host-timeout <tiempo>` | Abandona el escaneo de un host si supera el límite especificado (ej. `5m`, `15m`). |

```bash
# Combinar plantilla -T4 con ajustes manuales de retardo, RTT inicial y límite por host
nmap -T4 --scan-delay 1s --initial-rtt-timeout 150ms --host-timeout 15m -d scanme.nmap.org

# Desistir de un host si supera 5 minutos en un escaneo intensivo
nmap -sV -A -p- --host-timeout 5m <target>
```

> [!warning] Riesgo de pérdida de resultados
> Establecer `--max-scan-delay` demasiado bajo puede provocar que Nmap pase por alto puertos abiertos.

### Estimación previa de RTT con `nping`

```bash
# Enviar 30 paquetes ICMP Echo Request para medir Min, Avg y Max RTT
nping -c30 <target>
```

- **Regla de dimensionamiento (documentación oficial):**
  - `--initial-rtt-timeout`: **2×** el valor máximo de RTT medido.
  - `--max-rtt-timeout`: hasta **4×** el valor máximo de RTT medido.

---

## 4. Parámetros de rendimiento, paralelismo y grupos de escaneo

Estos argumentos controlan el número de reintentos, la tasa de envío de paquetes, el paralelismo de sondas y el tamaño de los lotes de hosts procesados simultáneamente.

### Flags de rendimiento y concurrencia

| Parámetro | Función | Consideración técnica |
| :--- | :--- | :--- |
| `--max-retries <n>` | Número máximo de reintentos de sonda por puerto sin respuesta. | Aumentarlo mejora la precisión ante pérdida de paquetes, pero reduce la velocidad. |
| `--min-rate <n>` / `--max-rate <n>` | Límite inferior/superior de paquetes enviados por segundo. | Automáticos por defecto; fijarlos de forma inadecuada degrada rendimiento o precisión. |
| `--min-parallelism <n>` / `--max-parallelism <n>` | Controla el número de sondas paralelas para un grupo de hosts. | Al definirlos manualmente, Nmap desactiva el ajuste dinámico de paralelismo. |
| `--min-hostgroup <n>` / `--max-hostgroup <n>` | Tamaño mínimo/máximo de hosts escaneados de forma concurrente por grupo. | Controla también la frecuencia de emisión de resultados. |
| `--resume <archivo>` | Reanuda un escaneo interrumpido a partir de un archivo de salida normal. | Los hosts incompletos del grupo activo al detenerse deben volver a escanearse. |

### Mecánica de los grupos de escaneo (*scan groups*)

- Nmap procesa múltiples objetivos en bloques (grupos de escaneo). Un nuevo grupo **no comienza** hasta que finalizan todos los hosts del grupo en curso.
- Si un host queda lento o bloqueado en un *script*, retrasa la salida y el avance de todos los demás hosts del mismo grupo.
- **Grupos pequeños (`--max-hostgroup 5`):** muestran resultados en pantalla más rápido, permiten aislar hosts problemáticos que parecen bloquear el escaneo y facilitan el uso de `--resume` sin repetir trabajo masivo, a costa de menor paralelismo.
- **Grupos grandes (`--min-hostgroup 2048`):** incrementan drásticamente la velocidad cuando los hosts tienen pocos puertos abiertos; en redes lentas resultan preferibles grupos más reducidos.

### Comandos de referencia

```bash
# Agrupar entre 100 y 500 hosts en paralelo y limitar a 2 reintentos por puerto
nmap --min-hostgroup 100 --max-hostgroup 500 --max-retries 2 <target>

# Aumentar precisión incrementando reintentos
nmap --max-retries 10 <target>

# Escaneo completo con rango de grupos de hosts
nmap -A -p- --min-hostgroup 100 --max-hostgroup 500 <target>

# Controlar tasa de paquetes por segundo
nmap -A -p- --min-rate 50 --max-rate 100 <target>

# Fijar paralelismo de sondas (desactiva ajuste dinámico)
nmap -A --max-parallelism 1 <target>
nmap -A --min-parallelism 10 --max-parallelism 250 <target>

# Lotes pequeños desde lista para salida rápida, diagnóstico y reanudación
nmap -iL list.txt --max-hostgroup 5
nmap --resume <nmap resume file>

# Grupos grandes para acelerar escaneos de hosts con pocos puertos abiertos
nmap -iL list.txt --min-hostgroup 2048
```

---

## 5. Escaneo distribuido con `dnmap`

**dnmap** es un conjunto de *scripts* en Python 2 (publicado por *Sebastian García*) que distribuye comandos de Nmap entre múltiples nodos mediante una arquitectura cliente-servidor, sumando CPU y ancho de banda y manteniendo disponible el Nmap Scripting Engine (NSE).

### Prerrequisitos e instalación

- Descarga desde SourceForge: `https://sourceforge.net/projects/dnmap/files/`.
- Dependencia principal: biblioteca `twisted` de Python.
- Nmap **no** viene incluido en `dnmap`; debe instalarse por separado en cada cliente.

```bash
# Instalación de dependencias en sistemas basados en Debian
apt-get install libssl-dev python-twisted
```

### Arquitectura y flujo de ejecución

```text
[cmds.txt (comandos Nmap)] ---> [dnmap_server.py] ---> [dnmap_client.py #1] -> Red
                                                  ---> [dnmap_client.py #2] -> Red
                                                  ---> [dnmap_client.py #N] -> Red
```

1. Crear el archivo de tareas (`cmds.txt`) con un comando de Nmap por línea:

```bash
# Ejemplo de contenido de cmds.txt
nmap -sU -p1-10000 -sV scanme.nmap.org
nmap -sU -p10000-20000 -sV scanme.nmap.org
nmap -sU -p20000-30000 -sV scanme.nmap.org
nmap -sU -p40000-50000 -sV scanme.nmap.org
nmap -sU -p50001-60000 -sV scanme.nmap.org
```

2. Iniciar el servidor (`-f` archivo de comandos; `-d[1-5]` nivel de depuración opcional):

```bash
python dnmap_server.py -f cmds.txt
python dnmap_server.py -f cmds.txt -d 5
```

3. Conectar cada cliente especificando identificador (`-a`) e IP del servidor (`-s`):

```bash
python dnmap_client.py -a <handle> -s <server ip>
python dnmap_client.py -a bot_1 -s 192.168.1.100
```

### Comportamiento interno, tolerancia a fallos y estadísticas

- **Ejecución por cliente:** cada cliente procesa un único comando de Nmap a la vez.
- **Seguimiento de progreso:** `dnmap` crea el archivo `.dnmap-trace` para registrar el estado de avance.
- **Gestión de desconexiones:** si un cliente se desconecta, el servidor reinserta el comando pendiente al final del archivo; si el servidor cae, los clientes reintentan reconectarse indefinidamente hasta que vuelva a estar en línea.
- **Estadísticas mostradas por el servidor:**
  - Número de comandos ejecutados.
  - Última vez en línea.
  - Versión y tiempo de actividad (*uptime*).
  - Comandos por minuto y promedio.
  - Permisos de usuario.
  - Estado del cliente.

---

[← Cap. 10](10%20-%20Resumen%20-%20Cap%C3%ADtulo%2010%20-%20Escaneo%20de%20mainframes.md) | [Índice de resúmenes](00%20-%20%C3%8Dndice%20de%20res%C3%BAmenes.md) | [Capítulo 11 completo](../11%20-%20Cap%C3%ADtulo%2011%20-%20Optimizaci%C3%B3n%20de%20escaneos.md) | [Cap. 12 →](12%20-%20Resumen%20-%20Cap%C3%ADtulo%2012%20-%20Generaci%C3%B3n%20de%20informes%20de%20escaneo.md)
