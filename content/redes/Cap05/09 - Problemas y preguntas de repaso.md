---
title: "Problemas y preguntas de repaso"
source: "Computer Networking: A Top-Down Approach (8th Edition)"
chapter: 5
section: "5.9"
tags:
  - redes
  - kurose-ross
  - capitulo-5
---

# Problemas y preguntas de repaso

[← 5.8 Resumen](08%20-%205.8%20-%20Resumen.md) | [Índice Cap. 5](00%20-%20Cap%C3%ADtulo%205%20-%20Capa%20de%20red%20plano%20de%20control.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Laboratorios y entrevista →](10%20-%20Laboratorios%20y%20entrevista.md)

## Preguntas de repaso del Capítulo 5

### Sección 5.1

**R1.** ¿Qué se entiende por un *control plane* (plano de control) basado en control por *router* (*per-router control*)? En tales casos, cuando decimos que el *control plane* y el *data plane* de la red se implementan de forma «monolítica», ¿a qué nos referimos?

**R2.** ¿Qué se entiende por un *control plane* basado en control lógicamente centralizado (*logically centralized control*)? En tales casos, ¿el *data plane* y el *control plane* se implementan dentro del mismo dispositivo o en dispositivos separados? Explique.

### Sección 5.2

**R3.** Compare y contraste las propiedades de un algoritmo de *routing* centralizado y uno distribuido. Dé un ejemplo de un protocolo de *routing* que adopte un enfoque centralizado y otro que adopte un enfoque descentralizado.

**R4.** Compare y contraste los algoritmos de *routing* por estado de enlace (*link-state*) y por vector de distancia (*distance-vector*).

**R5.** ¿En qué consiste el problema de la «cuenta al infinito» (*count-to-infinity*) en el *routing* por vector de distancia?

**R6.** ¿Es necesario que todos los sistemas autónomos (*autonomous systems*) utilicen el mismo algoritmo de *routing* intra-AS? ¿Por qué sí o por qué no?

### Secciones 5.3–5.4

**R7.** ¿Por qué se utilizan protocolos inter-AS e intra-AS diferentes en Internet?

**R8.** Verdadero o falso: cuando un *router* OSPF envía su información de estado de enlace, esta se envía únicamente a los nodos que son sus vecinos directamente conectados. Explique.

**R9.** ¿Qué se entiende por un *área* (*area*) en un sistema autónomo OSPF? ¿Por qué se introdujo el concepto de área?

**R10.** Defina y contraste los siguientes términos: *subred* (*subnet*), *prefijo* (*prefix*) y *ruta BGP* (*BGP route*).

**R11.** ¿Cómo utiliza BGP el atributo `NEXT-HOP`? ¿Cómo utiliza el atributo `AS-PATH`?

**R12.** Describa cómo puede un administrador de red de un ISP de nivel superior (*upper-tier ISP*) implementar políticas al configurar BGP.

**R13.** Verdadero o falso: cuando un *router* BGP recibe una ruta anunciada por un vecino, debe añadir su propia identidad a la ruta recibida y luego reenviar esa nueva ruta a todos sus vecinos. Explique.

### Sección 5.5

**R14.** Describa la función principal de la capa de comunicación (*communication layer*), la capa de gestión de estado a nivel de toda la red (*network-wide state-management layer*) y la capa de aplicaciones de control de red (*network-control application layer*) en un controlador SDN.

**R15.** Suponga que desea implementar un nuevo protocolo de *routing* en el *control plane* de SDN. ¿En qué capa implementaría ese protocolo? Explique.

**R16.** ¿Qué tipos de mensajes fluyen a través de las API *northbound* y *southbound* de un controlador SDN? ¿Quién es el destinatario de los mensajes enviados desde el controlador a través de la interfaz *southbound* y quién envía mensajes al controlador a través de la interfaz *northbound*?

**R17.** Describa el propósito de dos tipos de mensajes OpenFlow (de su elección) que se envían desde un dispositivo controlado hacia el controlador. Describa el propósito de dos tipos de mensajes OpenFlow (de su elección) que se envían desde el controlador hacia un dispositivo controlado.

**R18.** ¿Cuál es el propósito de la capa de abstracción de servicios (*Service Abstraction Layer*, SAL) en el controlador SDN OpenDaylight?

### Secciones 5.6–5.7

**R19.** Nombre cuatro tipos diferentes de mensajes ICMP.

**R20.** ¿Qué dos tipos de mensajes ICMP recibe el *host* emisor que ejecuta el programa *Traceroute*?

**R21.** Defina los siguientes términos en el contexto de SNMP: *servidor de gestión* (*managing server*), *dispositivo gestionado* (*managed device*), *agente de gestión de red* (*network management agent*) y *MIB*.

**R22.** ¿Cuál es el propósito de los mensajes SNMP `GetRequest` y `SetRequest`?

**R23.** ¿Cuál es el propósito del mensaje *trap* de SNMP?

## Problemas

**P1.** Observando la Figura 5.3, enumere todas las rutas desde $y$ hasta $u$ que no contengan ningún bucle.

**P2.** Repita el Problema P1 para las rutas desde $x$ hasta $z$, desde $z$ hasta $u$ y desde $z$ hasta $w$.

**P3.** Considere la siguiente red. Con los costes de enlace indicados, utilice el algoritmo de ruta más corta de Dijkstra para calcular la ruta más corta desde $x$ hasta todos los nodos de la red. Muestre cómo funciona el algoritmo elaborando una tabla similar a la Tabla 5.1.

> [!info] VideoNote: Algoritmo de Dijkstra: análisis y ejemplo
> *VideoNote: Dijkstra's algorithm: discussion and example.*

```text
          [z]
         /   \
       8/     \12
       /       \      7
      |        [y]---------[t]
      |       /   \       / |
      |     6/     \8   4/  |2
      |     /       \   /   |
     [x]-------3-----[v]    |
       \             / \    |
       6\          4/   \3  |
         \         /     \  |
          \      [w]---3--[u]
           \_____/
```

| Enlace | Coste | Enlace | Coste | Enlace | Coste |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $(z, x)$ | $8$ | $(y, t)$ | $7$ | $(v, u)$ | $3$ |
| $(z, y)$ | $12$ | $(x, v)$ | $3$ | $(v, w)$ | $4$ |
| $(y, x)$ | $6$ | $(x, w)$ | $6$ | $(t, u)$ | $2$ |
| $(y, v)$ | $8$ | $(v, t)$ | $4$ | $(w, u)$ | $3$ |

**P4.** Considere la red mostrada en el Problema P3. Utilizando el algoritmo de Dijkstra y mostrando su procedimiento mediante una tabla similar a la Tabla 5.1, realice lo siguiente:

- **a.** Calcule la ruta más corta desde $t$ hasta todos los nodos de la red.
- **b.** Calcule la ruta más corta desde $u$ hasta todos los nodos de la red.
- **c.** Calcule la ruta más corta desde $v$ hasta todos los nodos de la red.
- **d.** Calcule la ruta más corta desde $w$ hasta todos los nodos de la red.
- **e.** Calcule la ruta más corta desde $y$ hasta todos los nodos de la red.
- **f.** Calcule la ruta más corta desde $z$ hasta todos los nodos de la red.

**P5.** Considere la red que se muestra a continuación y suponga que cada nodo conoce inicialmente los costes hacia cada uno de sus vecinos. Considere el algoritmo de vector de distancia (*distance-vector*) y muestre las entradas de la tabla de distancias en el nodo $z$.

```text
[u] ------ 1 ------ [v]
 |                   | \
 |                   |  \ 6
 2                   3   \
 |                   |    [z]
 |                   |   /
 |                   |  / 2
[y] ------ 3 ------ [x]/
```

| Enlace | Coste | Enlace | Coste |
| :---: | :---: | :---: | :---: |
| $(u, v)$ | $1$ | $(v, x)$ | $3$ |
| $(u, y)$ | $2$ | $(v, z)$ | $6$ |
| $(y, x)$ | $3$ | $(x, z)$ | $2$ |

**P6.** Considere una topología general (es decir, no la red específica mostrada anteriormente) y una versión síncrona del algoritmo de vector de distancia. Suponga que en cada iteración un nodo intercambia sus vectores de distancia con sus vecinos y recibe los vectores de distancia de estos. Suponiendo que el algoritmo comienza con cada nodo conociendo únicamente los costes hacia sus vecinos inmediatos, ¿cuál es el número máximo de iteraciones necesarias antes de que el algoritmo distribuido converja? Justifique su respuesta.

**P7.** Considere el fragmento de red mostrado a continuación. $x$ tiene únicamente dos vecinos conectados, $w$ e $y$. $w$ tiene una ruta de coste mínimo hacia el destino $u$ (no mostrado) de coste $5$, e $y$ tiene una ruta de coste mínimo hacia $u$ de coste $6$. Las rutas completas desde $w$ e $y$ hacia $u$ (y entre $w$ e $y$) no se muestran. Todos los costes de enlace en la red tienen valores enteros estrictamente positivos.

```text
          [w] -- (hacia el resto de la red / u)
         /   \
       2/     \2
       /       \
     [x]---5---[y] -- (hacia el resto de la red / u)
```

> [!info] Costes del fragmento de red en P7
> - Enlaces incidentes mostrados: $c(x, w) = 2$, $c(w, y) = 2$ y $c(x, y) = 5$.
> - Rutas conocidas hacia el destino $u$ (externo): $D_w(u) = 5$ y $D_y(u) = 6$.

- **a.** Proporcione el vector de distancia de $x$ para los destinos $w$, $y$ y $u$.
- **b.** Indique un cambio de coste de enlace, ya sea para $c(x, w)$ o para $c(x, y)$, tal que $x$ informe a sus vecinos de una nueva ruta de coste mínimo hacia $u$ como resultado de ejecutar el algoritmo de vector de distancia.
- **c.** Indique un cambio de coste de enlace, ya sea para $c(x, w)$ o para $c(x, y)$, tal que $x$ *no* informe a sus vecinos de una nueva ruta de coste mínimo hacia $u$ como resultado de ejecutar el algoritmo de vector de distancia.

**P8.** Considere la topología de tres nodos mostrada en la Figura 5.6. En lugar de los costes de enlace mostrados en la Figura 5.6, los costes de enlace son $c(x, y) = 3$, $c(y, z) = 6$ y $c(z, x) = 4$. Calcule las tablas de distancias después del paso de inicialización y después de cada iteración de una versión síncrona del algoritmo de vector de distancia (tal como hicimos en nuestro análisis anterior de la Figura 5.6).

**P9.** Considere el problema de la cuenta al infinito (*count-to-infinity*) en el *routing* por vector de distancia. ¿Ocurrirá el problema de la cuenta al infinito si disminuimos el coste de un enlace? ¿Por qué? ¿Qué sucede si conectamos dos nodos que no tienen un enlace entre sí?

**P10.** Argumente que, para el algoritmo de vector de distancia de la Figura 5.6, cada valor del vector de distancia $D(x)$ es no creciente y acabará estabilizándose en un número finito de pasos.

**P11.** Considere la Figura 5.7. Suponga que existe otro *router* $w$, conectado a los *routers* $y$ y $z$. Los costes de todos los enlaces vienen dados por: $c(x, y) = 4$, $c(x, z) = 50$, $c(y, w) = 1$, $c(z, w) = 1$ y $c(y, z) = 3$. Suponga que se utiliza *poisoned reverse* (reversa envenenada) en el algoritmo de *routing* por vector de distancia.

- **a.** Cuando el *routing* por vector de distancia se haya estabilizado, los *routers* $w$, $y$ y $z$ se informan mutuamente de sus distancias hacia $x$. ¿Qué valores de distancia se comunican entre sí?
- **b.** Suponga ahora que el coste del enlace entre $x$ e $y$ aumenta a $60$. ¿Habrá un problema de cuenta al infinito incluso si se utiliza *poisoned reverse*? ¿Por qué sí o por qué no? Si hay un problema de cuenta al infinito, ¿cuántas iteraciones se necesitan para que el *routing* por vector de distancia vuelva a alcanzar un estado estable? Justifique su respuesta.
- **c.** ¿Cómo modificaría $c(y, z)$ de modo que no exista ningún problema de cuenta al infinito en absoluto si $c(y, x)$ cambia de $4$ a $60$?

**P12.** Describa cómo pueden detectarse bucles en las rutas en BGP.

**P13.** ¿Elegirá un *router* BGP siempre la ruta libre de bucles con la longitud más corta de `AS-PATH`? Justifique su respuesta.

**P14.** Considere la red mostrada a continuación. Suponga que AS3 y AS2 ejecutan OSPF como su protocolo de *routing* intra-AS. Suponga que AS1 y AS4 ejecutan RIP como su protocolo de *routing* intra-AS. Suponga que se utilizan eBGP e iBGP como protocolo de *routing* inter-AS. Inicialmente suponga que *no* existe ningún enlace físico entre AS2 y AS4.

- **a.** ¿De qué protocolo de *routing* aprende el *router* `3c` sobre el prefijo $x$: OSPF, RIP, eBGP o iBGP?
- **b.** ¿De qué protocolo de *routing* aprende el *router* `3a` sobre $x$?
- **c.** ¿De qué protocolo de *routing* aprende el *router* `1c` sobre $x$?
- **d.** ¿De qué protocolo de *routing* aprende el *router* `1d` sobre $x$?

```text
                       +----------- AS4 -----------+
                       |         [4b]              |
                       |        /    \             |
                       |     [4c]    [4a] --- x    |
                       +------/--------\-----------+
                             /          \ (enlace discontinuo,
      +---- AS3 ----+       /            \  ausente inicialmente)
      |    [3c]------------+              \
      |    /        |                      \     +----- AS2 -----+
      | [3b]---[3a] |                       +-----[2c]           |
      +---------\---+                            |  / \          |
                 \     +-------- AS1 --------+   | [2a]---[2b]   |
                  +-----[1c]                 |   +--/------------+
                       |  /                  |     /
                       |[1a]-------------[1b]-----+
                       |   \             /   |
                       |  I1\           /I2  |
                       |     \         /     |
                       |      +--[1d]-+      |
                       +---------------------+
```

> [!info] Topología detallada de los problemas P14 y P15
> - **AS4** (RIP): *routers* `4c`, `4b`, `4a`. Enlaces intra-AS: `4c—4b` y `4b—4a`. El prefijo $x$ está conectado directamente al *router* `4a`.
> - **AS3** (OSPF): *routers* `3c`, `3b`, `3a`. Enlaces intra-AS: `3c—3b` y `3b—3a`.
> - **AS1** (RIP): *routers* `1c`, `1a`, `1b`, `1d`. Enlaces intra-AS: `1c—1a`, `1a—1b`, `1a—1d` (a través de la interfaz $I_1$ de `1d`) y `1b—1d` (a través de la interfaz $I_2$ de `1d`).
> - **AS2** (OSPF): *routers* `2a`, `2b`, `2c`. Enlaces intra-AS: `2a—2c`, `2a—2b` y `2c—2b`.
> - **Enlaces inter-AS (línea continua):** `4c` (AS4) — `3c` (AS3); `3a` (AS3) — `1c` (AS1); `1b` (AS1) — `2a` (AS2).
> - **Enlace inter-AS discontinuo (usado a partir de P15b):** `4a` (AS4) `- - -` `2c` (AS2).

**P15.** Refiriéndose al problema anterior, una vez que el *router* `1d` aprende sobre $x$, colocará una entrada $(x, I)$ en su tabla de reenvío (*forwarding table*).

- **a.** ¿Será $I$ igual a $I_1$ o a $I_2$ para esta entrada? Explique por qué en una frase.
- **b.** Suponga ahora que existe un enlace físico entre AS2 y AS4, mostrado mediante la línea discontinua. Suponga que el *router* `1d` aprende que $x$ es accesible a través de AS2 así como a través de AS3. ¿Se establecerá $I$ en $I_1$ o en $I_2$? Explique por qué en una frase.
- **c.** Suponga ahora que existe otro AS, llamado AS5, que se encuentra en la ruta entre AS2 y AS4 (no mostrado en el diagrama). Suponga que el *router* `1d` aprende que $x$ es accesible a través de `AS2 AS5 AS4` así como a través de `AS3 AS4`. ¿Se establecerá $I$ en $I_1$ o en $I_2$? Explique por qué en una frase.

**P16.** Considere la siguiente red. El ISP B proporciona servicio de *backbone* nacional al ISP regional A. El ISP C proporciona servicio de *backbone* nacional al ISP regional D. Cada ISP consiste en un único AS. B y C establecen *peering* entre sí en dos ubicaciones utilizando BGP. Considere el tráfico que va desde A hacia D. B preferiría entregar ese tráfico a C en la Costa Oeste (de modo que C tuviera que asumir el coste de transportar el tráfico a través del país), mientras que C preferiría recibir el tráfico a través de su punto de *peering* de la Costa Este con B (de modo que B hubiera transportado el tráfico a través del país). ¿Qué mecanismo de BGP podría utilizar C para que B entregue el tráfico de A hacia D en su punto de *peering* de la Costa Este? Para responder a esta pregunta, deberá profundizar en la especificación de BGP.

```text
          Costa Oeste (EE. UU.)                Costa Este (EE. UU.)

              ( ISP A )
               [router]
                  |
       +----------+-------------------------------------+
       |       [router]           ISP B        [router] |
       +----------+-------------------------------+-----+
                  | (peering Oeste)               | (peering Este)
       +----------+-------------------------------+-----+
       |       [router]           ISP C        [router] |
       +------------------------------------------+-----+
                                                  |
                                               [router]
                                              ( ISP D )
```

**P17.** En la Figura 5.13, considere la información de rutas que llega a las redes *stub* W, X e Y. Con base en la información disponible en W y en X, ¿cuáles son sus respectivas vistas de la topología de la red? Justifique su respuesta. La vista de la topología en Y se muestra a continuación.

```text
                                 [X]
                                /
  [W] --- [A]                  /
             \                /
              \              /    Vista de la topología
               +---- [C] ---+     desde la red stub Y
                             \
                              \
                               \
                                [Y]
```

> [!info] Vista de la topología desde la red *stub* Y
> Y observa los enlaces `W—A`, `A—C`, `C—X` y `C—Y` (el ISP B no aparece en su vista).

**P18.** Considere la Figura 5.13. B nunca reenviaría tráfico destinado a Y a través de X basándose en el *routing* BGP. Sin embargo, existen algunas aplicaciones muy populares para las cuales los paquetes de datos van primero a X y luego fluyen hacia Y. Identifique una de esas aplicaciones y describa cómo siguen los paquetes de datos una ruta no proporcionada por el *routing* BGP.

**P19.** En la Figura 5.13, suponga que existe otra red *stub* V que es cliente del ISP A. Suponga que B y C tienen una relación de *peering*, y que A es cliente tanto de B como de C. Suponga que A desearía que el tráfico destinado a W provenga únicamente de B, y que el tráfico destinado a V provenga ya sea de B o de C. ¿Cómo debería A anunciar sus rutas a B y a C? ¿Qué rutas de AS recibe C?

**P20.** Suponga que los AS X y Z no están conectados directamente, sino que están conectados mediante el AS Y. Suponga además que X tiene un acuerdo de *peering* con Y, y que Y tiene un acuerdo de *peering* con Z. Por último, suponga que Z desea cursar en tránsito todo el tráfico de Y pero no desea cursar en tránsito el tráfico de X. ¿Permite BGP a Z implementar esta política?

**P21.** Considere las dos formas en que tiene lugar la comunicación entre una entidad gestora (*managing entity*) y un dispositivo gestionado (*managed device*): el modo solicitud-respuesta (*request-response*) y el envío de *traps* (*trapping*). ¿Cuáles son las ventajas y desventajas de estos dos enfoques en términos de (1) *overhead*, (2) tiempo de notificación cuando ocurren eventos excepcionales y (3) robustez con respecto a mensajes perdidos entre la entidad gestora y el dispositivo?

**P22.** En la Sección 5.7 vimos que era preferible transportar los mensajes SNMP en datagramas UDP no fiables. ¿Por qué cree que los diseñadores de SNMP eligieron UDP en lugar de TCP como el protocolo de transporte predilecto para SNMP?

---

[← 5.8 Resumen](08%20-%205.8%20-%20Resumen.md) | [Índice Cap. 5](00%20-%20Cap%C3%ADtulo%205%20-%20Capa%20de%20red%20plano%20de%20control.md) | [Índice general](../00%20-%20%C3%8Dndice%20general.md) | [Laboratorios y entrevista →](10%20-%20Laboratorios%20y%20entrevista.md)
