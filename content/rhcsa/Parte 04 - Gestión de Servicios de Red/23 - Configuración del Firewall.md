---
title: "Capítulo 23: Configuración del Firewall"
book: "Red Hat RHCSA 10 Cert Guide: EX200"
author: "Sander van Vugt"
part: "Parte 04 - Gestión de Servicios de Red"
chapter: 23
type: "chapter"
tags:
  - rhcsa
  - rhel10
  - firewall
  - firewalld
---

# Capítulo 23: Configuración del Firewall

[← Cap. 22](22%20-%20Gesti%C3%B3n%20de%20SELinux.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 24 →](24%20-%20Acceso%20a%20Almacenamiento%20en%20Red.md)

En este capítulo se tratan los siguientes temas:

- Comprensión del firewalling en Linux
- Trabajo con Firewalld

En este capítulo se cubre el siguiente objetivo del examen RHCSA:

- Configurar los ajustes del firewall usando `firewall-cmd`/`firewalld`

Si un servidor está conectado a Internet, debe protegerse contra accesos no autorizados. SELinux es una parte de esta protección, como se analizó en el [Capítulo 22](22%20-%20Gesti%C3%B3n%20de%20SELinux.md), «[Gestión de SELinux](22%20-%20Gesti%C3%B3n%20de%20SELinux.md)», y el firewall es la segunda parte. Cuando un usuario se conecta a un servicio en un servidor, el firewall debe tener una regla que permita el acceso. Sin dicha regla, no hay acceso en absoluto y el resto de la configuración no importa.

Una vez concedido el acceso a través del firewall, el usuario necesita utilizar los recursos específicos proporcionados por el servicio concreto al que se dirigió. Los permisos del sistema de archivos son la primera parte requerida. Sin los permisos adecuados del sistema de archivos, se denegará el acceso. Dado que los permisos del sistema de archivos suelen ser demasiado permisivos, el paso final del proceso de seguridad lo implementa SELinux, que utiliza etiquetas de contexto para definir si la actividad iniciada por el proceso origen hacia un destino específico está permitida o no.

El kernel de Linux implementa el firewalling mediante el framework netfilter. Para configurar qué paquetes están permitidos y cuáles no, Firewalld es la solución predeterminada en RHEL 10. En este capítulo aprenderás cómo se crea una configuración básica de Firewalld en un entorno RHEL 10.

## Cuestionario «¿Ya sé esto?»

El cuestionario «¿Ya sé esto?» te permite evaluar si debes leer todo este capítulo en detalle o pasar directamente a la sección «Tareas de preparación para el examen». Si tienes dudas sobre tus respuestas a estas preguntas o sobre tu propia evaluación de conocimientos de los temas, lee el capítulo completo. La Tabla 23-1 enumera los apartados principales de este capítulo y sus correspondientes preguntas del cuestionario «¿Ya sé esto?». Puedes encontrar las respuestas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md), «[Respuestas a los cuestionarios «¿Ya sé esto?» y preguntas de repaso](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md)».

**Tabla 23-1** Correspondencia entre secciones y preguntas del cuestionario «¿Ya sé esto?»

| Sección de Temas fundamentales | Preguntas |
| --- | --- |
| Comprensión del firewalling en Linux | 1–3, 7 |
| Trabajo con Firewalld | 4–6, 8–10 |

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que1)**. ¿Cuál de las siguientes opciones no es una zona estándar de Firewalld? ^ch23que1a

- **a**. untrusted
- **b**. trusted
- **c**. external
- **d**. internal

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que2)**. ¿Cuál de los siguientes es el nombre del servicio de firewalling tal como se implementa en el kernel de Linux? ^ch23que2a

- **a**. iptables
- **b**. firewalld
- **c**. netfilter
- **d**. firewall-mod

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que3)**. ¿Cuál de las siguientes *no* es una ventaja de Firewalld? ^ch23que3a

- **a**. Las reglas se pueden modificar a través de DBus.
- **b**. Tiene una interfaz de línea de comandos fácil de usar.
- **c**. Tiene una interfaz gráfica fácil de usar.
- **d**. Se puede utilizar para gestionar el servicio iptables.

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que4)**. ¿Qué comando te permite listar todos los servicios de Firewalld disponibles? ^ch23que4a

- **a**. **`firewall-cmd --list-services`**
- **b**. **`firewall-cmd --list-all`**
- **c**. **`firewall-cmd --get-services`**
- **d**. **`firewall-cmd --show-services`**

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que5)**. ¿Cuál es el nombre de la herramienta GUI que te permite gestionar fácilmente las configuraciones de Firewalld? ^ch23que5a

- **a**. **`system-config-firewall`**
- **b**. **`firewall-gtk`**
- **c**. **`firewall-config`**
- **d**. `firewall-gui`

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que6)**. ¿Cuál de las siguientes opciones muestra la sintaxis correcta para añadir un puerto de forma persistente a la configuración actual de Firewalld? ^ch23que6a

- **a**. **`firewall-cmd --addport=2022/tcp --permanent`**
- **b**. **`firewall-cmd --add-port=2022/tcp --permanent`**
- **c**. **`firewall-cmd --addport=2022/tcp --persistent`**
- **d**. **`firewall-cmd --add port=2022/tcp --persistent`**

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que7)**. ¿Qué zona debes usar para una interfaz que está en una red donde necesitas una protección mínima de firewall porque todos los demás equipos en esa misma red son de confianza? ^ch23que7a

- **a**. trusted
- **b**. home
- **c**. work
- **d**. private

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que8)**. ¿Cuál de las siguientes afirmaciones es verdadera sobre la opción de línea de comandos **`--permanent`** cuando se usa con **`firewall-cmd`**? ^ch23que8a

- **a**. La configuración que se añade usando **`--permanent`** se activa de inmediato y se activará automáticamente después de (re)iniciar Firewalld.
- **b**. La configuración que se añade usando **`--permanent`** se activa de inmediato.
- **c**. La configuración que se añade usando **`--permanent`** no se activa de inmediato y solo puede activarse usando **`systemctl restart firewalld`**.
- **d**. Para activar una configuración que se ha añadido con la opción **`--permanent`**, debes recargar la configuración del firewall usando **`firewall-cmd --reload`**.

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que9)**. ¿Qué comando te permite obtener una vista general de todas las configuraciones actuales del firewall para todas las zonas? ^ch23que9a

- **a**. **`firewall-cmd --show-current`**
- **b**. **`firewall-cmd --list-all`**
- **c**. **`firewall-cmd --list-current`**
- **d**. **`firewall-cmd --show-all`**

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que10)**. ¿Cómo puedes escribir fácilmente la configuración actual en tiempo de ejecución (*runtime*) en la configuración permanente? ^ch23que10a

- **a**. Al usar **`firewall-cmd`**, añadir la opción **`--permanent`** a todos los comandos.
- **b**. Escribir solo la configuración permanente y usar **`systemctl restart firewalld`** para activar la configuración permanente también en tiempo de ejecución.
- **c**. Editar manualmente el archivo de zona de Firewalld.
- **d**. Escribir todas las opciones en la configuración en tiempo de ejecución y luego usar el comando **`firewall-cmd --runtime-to-permanent`** para añadir estas opciones a la configuración persistente.

---

## Temas fundamentales

## Comprensión del firewalling en Linux

Puedes usar un `*[firewall](../Ap%C3%A9ndices/Glosario.md#^gloss081)*` para limitar el tráfico que entra a un servidor o que sale del servidor. El firewalling se implementa en el kernel de Linux mediante el subsistema netfilter. `*[Netfilter](../Ap%C3%A9ndices/Glosario.md#^gloss146)*` permite a los módulos del kernel inspeccionar cada paquete entrante, saliente o reenviado (*forwarded*) y actuar sobre dicho paquete permitiéndolo o bloqueándolo. Así, el firewall del kernel permite inspeccionar paquetes entrantes, paquetes salientes y paquetes que atraviesan de una interfaz a otra si el servidor RHEL proporciona funcionalidad de enrutamiento.

> [!important] Tema clave

### Comprensión de soluciones anteriores de firewalling

Se pueden usar diferentes soluciones para interactuar con netfilter. Hasta la versión 6 de Red Hat Enterprise Linux, `*[iptables](../Ap%C3%A9ndices/Glosario.md#^gloss112)*` era la solución predeterminada para configurar el filtrado de paquetes de netfilter. Esta solución funcionaba con la utilidad de línea de comandos **`iptables`**, que ofrecía una forma sofisticada y detallada de definir reglas de firewall, pero que también resultaba difícil de usar para el administrador ocasional debido a la sintaxis complicada de los comandos de **`iptables`** y porque el orden de las reglas podía volverse relativamente complejo.

El servicio `iptables` ya no se ofrece en RHEL. Ha sido reemplazado por `*[nftables](../Ap%C3%A9ndices/Glosario.md#^gloss153)*`, una solución más moderna con opciones más avanzadas que las que ofrecía `iptables`. La herramienta de línea de comandos **`nft`** ofrece una interfaz avanzada para escribir reglas directamente en `nftables`, y Firewalld se añade para facilitar el trabajo con `nftables`.

### Comprensión de Firewalld

`*[Firewalld](../Ap%C3%A9ndices/Glosario.md#^gloss082)*` es un servicio del sistema que puede configurar reglas de firewall utilizando distintas interfaces. Los administradores pueden gestionar reglas en un entorno Firewalld, pero aún más importante es que las aplicaciones pueden solicitar la apertura de puertos mediante el sistema de mensajería DBus, lo que significa que las reglas pueden añadirse o eliminarse sin ninguna acción directa requerida por el administrador del sistema, permitiendo que las aplicaciones interactúen con el firewall desde el espacio de usuario (*user space*).

Firewalld se desarrolló como una solución completamente nueva para gestionar firewalls en Linux. Utiliza el servicio Firewalld para gestionar la configuración del firewall de netfilter y la utilidad de línea de comandos **`firewall-cmd`**.

### Comprensión de las zonas de Firewalld

Firewalld facilita la gestión del firewall trabajando con zonas. Una `*[zona](../Ap%C3%A9ndices/Glosario.md#^gloss298)*` es una colección de reglas que se aplica a los paquetes entrantes que coinciden con una dirección origen o una interfaz de red específica. De forma predeterminada, Firewalld se aplica únicamente a los paquetes entrantes y no realiza ningún filtrado sobre los paquetes salientes.

> [!important] Tema clave

El uso de zonas es especialmente importante en servidores que tienen múltiples interfaces. En estos servidores, las zonas permiten a los administradores asignar fácilmente un conjunto específico de reglas. En servidores que tienen una sola interfaz de red, es muy probable que solo necesites una zona, que es la zona predeterminada (*default zone*). Cada paquete que llega a un sistema se analiza por su dirección origen y, con base en esa dirección origen, Firewalld determina si el paquete pertenece o no a una zona específica. Si no es así, se utiliza la zona correspondiente a la interfaz de red entrante. Si no hay ninguna zona específica disponible, el paquete se gestiona según la configuración de la zona predeterminada.

Firewalld trabaja con algunas zonas predeterminadas. La Tabla 23-2 describe estas zonas predeterminadas.

> [!important] Tema clave

**Tabla 23-2** Zonas predeterminadas de Firewalld

| Nombre de zona | Configuración predeterminada |
| --- | --- |
| `block` | Las conexiones de red entrantes se rechazan con un mensaje «icmp-host-prohibited». Solo se permiten las conexiones de red iniciadas en este sistema. |
| `dmz` | Para su uso en equipos de la zona desmilitarizada. Solo se aceptan conexiones entrantes seleccionadas y se permite un acceso limitado a la red interna. |
| `drop` | Se descarta cualquier paquete entrante y no hay respuesta. |
| `external` | Para su uso en redes externas con enmascaramiento (Network Address Translation [NAT]) habilitado, usado especialmente en routers. Solo se aceptan conexiones entrantes seleccionadas. |
| `home` | Para su uso en redes domésticas. La mayoría de los equipos de la misma red son de confianza y solo se aceptan conexiones entrantes seleccionadas. |
| `internal` | Para su uso en redes internas. La mayoría de los equipos de la misma red son de confianza y solo se aceptan conexiones entrantes seleccionadas. |
| `public` | Para su uso en áreas públicas. Los demás equipos de la misma red no son de confianza y se aceptan conexiones limitadas. Esta es la zona predeterminada para todas las interfaces de red recién creadas. |
| `trusted` | Se aceptan todas las conexiones de red. |
| `work` | Para su uso en áreas de trabajo. La mayoría de los equipos de la misma red son de confianza y solo se aceptan conexiones entrantes seleccionadas. |

### Comprensión de los servicios de Firewalld

> [!important] Tema clave

El segundo elemento clave al trabajar con Firewalld es el servicio. Ten en cuenta que un servicio en Firewalld *no* es lo mismo que un servicio en Systemd; un `*[servicio](../Ap%C3%A9ndices/Glosario.md#^gloss228)*` de Firewalld especifica exactamente qué debe aceptarse como tráfico entrante y saliente en el firewall. Por lo general incluye puertos que deben abrirse, así como módulos del kernel de soporte que deben cargarse. Detrás de todos los servicios hay archivos XML que definen el servicio; estos archivos se encuentran en el directorio `/usr/lib/firewalld/services` para los servicios predeterminados instalados desde paquetes RPM, así como en `/etc/firewall/services` para los servicios personalizados que se hayan añadido.

En Firewalld hay muchos servicios predeterminados definidos, de modo que los administradores pueden permitir o denegar fácilmente el acceso a puertos específicos en un servidor. Detrás de cada servicio hay un archivo de configuración que explica qué puertos UDP o TCP están involucrados y, si es necesario, qué módulos del kernel deben cargarse. Para obtener una lista de todos los servicios disponibles en tu equipo, puedes usar el comando **`firewall-cmd --get-services`** (consulta el Ejemplo 23-1).

**Ejemplo 23-1** Uso de **`firewall-cmd --get-services`** para listar todos los servicios disponibles

```bash
[root@server1 ~]# firewall-cmd --get-services
0-AD RH-Satellite-6 RH-Satellite-6-capsule afp alvr amanda-client
amanda-k5-client amqp amqps anno-1602 anno-1800 apcupsd aseqnet audit
ausweisapp2 bacula bacula-client bareos-director bareos-filedaemon
bareos-storage bb bgp bitcoin bitcoin-rpc bitcoin-
testnet bitcoin-testnet-rpc bittorrent-lsd ceph ceph-exporter ceph-mon cfengine
checkmk-agent civilization-iv civilization-v cockpit collectd condor-
collector cratedb ctdb dds dds-multicast dds-unicast dhcp dhcpv6
dhcpv6-client distcc dns dns-over-quic dns-over-tls docker-registry
docker-swarm dropbox-lansync elasticsearch etcd-client etcd-server
factorio finger foreman foreman-proxy freeipa-4 freeipa-
ldap freeipa-ldaps freeipa-replication freeipa-trust ftp galera ganglia-client
ganglia-master git gpsd grafana gre high-availability http http3 https
ident imap imaps iperf2 iperf3 ipfs ipp ipp-client ipsec irc ircs
iscsi-target isns jenkins kadmin kdeconnect kerberos kibana klogin
kpasswd kprop kshell kube-api kube-apiserver kube-control-plane kube-
control-plane-secure kube-controller-manager kube-controller-manager-
secure kube-nodeport-services kube-scheduler kube-scheduler-secure
kube-worker kubelet kubelet-readonly kubelet-worker ldap ldaps libvirt
libvirt-tls lightning-network llmnr llmnr-client llmnr-tcp llmnr-udp
managesieve matrix mdns memcache minecraft minidlna mndp mongodb mosh
mountd mpd mqtt mqtt-tls ms-wbt mssql murmur mysql nbd nebula need-
for-speed-most-wanted netbios-ns netdata-dashboard nfs nfs3 nmea-0183
nrpe ntp nut opentelemetry openvpn ovirt-imageio ovirt-storageconsole
ovirt-vmconsole plex pmcd pmproxy pmwebapi pmwebapis pop3 pop3s
postgresql privoxy prometheus prometheus-node-exporter proxy-dhcp
ps2link ps3netsrv ptp pulseaudio puppetmaster quassel radius radsec
rdp redis redis-sentinel rootd rpc-bind rquotad rsh rsyncd rtsp salt-
master samba samba-client samba-dc sane settlers-history-collection
sip sips slimevr slp smtp smtp-submission smtps snmp snmptls snmptls-
trap snmptrap spideroak-lansync spotify-sync squid ssdp ssh statsrv
steam-lan-transfer steam-streaming stellaris stronghold-crusader
stun stuns submission supertuxkart svdrp svn syncthing syncthing-
gui syncthing-relay synergy syscomlan syslog syslog-tls telnet
tentacle terraria tftp tile38 tinc tor-socks transmission-client turn
turns upnp-client vdsm vnc-server vrrp warpinator wbem-http wbem-
https wireguard ws-discovery ws-discovery-client ws-discovery-host
ws-discovery-tcp ws-discovery-udp wsdd wsdd-http wsman wsmans xdmcp
xmpp-bosh xmpp-client xmpp-local xmpp-server zabbix-agent zabbix-
java-gateway zabbix-server zabbix-trapper zabbix-web-service zero-k
zerotier
```

En esencia, cuando trabajas con Firewalld, debes añadir los servicios adecuados a las zonas adecuadas. En casos especiales, puedes ampliar la configuración con ajustes más específicos. En la siguiente sección aprenderás qué herramientas puedes usar para ese propósito.

Para añadir tus propios servicios, puedes agregar archivos XML de servicio personalizados al directorio `/etc/firewalld/services`, y se cargarán automáticamente después de reiniciar el servicio Firewalld.

El Ejemplo 23-2 muestra qué aspecto tiene el contenido de un archivo de servicio.

**Ejemplo 23-2** Contenido del archivo de servicio `ftp.xml`

```bash
root@server2:/# cat /usr/lib/firewalld/services/ftp.xml
<?xml version="1.0" encoding="utf-8"?>
<service>
  <short>FTP</short>
  <description>FTP is a protocol used for remote file transfer. If
you plan to make your FTP server publicly available, enable this
option. You need the vsftpd package installed for this option to be
useful.</description>
  <port protocol="tcp" port="21"/>
  <helper name="ftp"/>
</service>
```

## Trabajo con Firewalld

En esta sección aprenderás a configurar un firewall con la herramienta de interfaz de línea de comandos de Firewalld, **`firewall-cmd`**. El servicio Firewalld también ofrece una versión GUI de esta herramienta, **`firewall-config`** (que debe instalarse por separado), pero los objetivos del examen RHCSA solo incluyen **`firewall-cmd`**, por lo que esta sección se centra en el trabajo desde la línea de comandos.

Al trabajar con cualquiera de estas herramientas, ten presente dónde se realizan exactamente las modificaciones. Ambas herramientas trabajan con un estado en memoria de la configuración, además de un estado en disco (estado permanente) de la configuración. Al usar cualquiera de estas herramientas, asegúrate de guardar los cambios en disco antes de continuar.

La herramienta **`firewall-cmd`** es una herramienta muy accesible que permite a los administradores cambiar la configuración en tiempo de ejecución (*runtime*) del firewall y escribir esta configuración en disco. Antes de conocer todas las opciones disponibles con este versátil comando, en el Ejercicio 23-1 trabajarás con algunas de las opciones más importantes que ofrece **`firewall-cmd`**.

> [!example] Ejercicio 23-1: Gestión del firewall con firewall-cmd
> 1. Abre una shell de root. Escribe **`firewall-cmd --get-default-zone`**. Esto muestra la zona predeterminada actual, que está establecida en `public`.
> 2. Para ver qué zonas están disponibles, escribe **`firewall-cmd --get-zones`**.
> 3. Muestra los servicios que están disponibles en tu servidor escribiendo **`firewall-cmd --get-services`**. Observa que las opciones **`firewall-cmd --get`** muestran lo que está disponible en tu servidor, por lo que básicamente puedes usar **`firewall-cmd --get-<item>`** para solicitar información sobre un elemento específico.
> 4. Para ver qué servicios están disponibles en la zona actual, escribe **`firewall-cmd --list-services`**. Verás entonces una lista corta que contiene un cliente Dynamic Host Configuration Protocol (DHCP), así como Secure Shell (SSH) y la interfaz de gestión web Cockpit. En la zona `public`, solo un número limitado de servicios está habilitado de forma predeterminada.
> 5. Escribe **`firewall-cmd --list-all`**. Observa la salida y compárala con el resultado de **`firewall-cmd --list-all --zone=public`**. Ambos comandos muestran una vista general completa de la configuración actual del firewall, como se muestra en el Ejemplo 23-3. La razón es que toda la configuración de Firewalld está escrita en la zona `public`. Observa que ves mucho más que solo la zona y los servicios configurados en esa zona; también ves información sobre las interfaces, los puertos y elementos más avanzados.
>   **Ejemplo 23-3** Mostrar la configuración actual del firewall
>   ```bash
>   [root@server1 ~]# firewall-cmd --list-all
>   public (active)
>     target: default
>     icmp-block-inversion: no
>     interfaces: ens160
>     sources:
>     services: cockpit dhcpv6-client ssh
>     ports:
>     protocols:
>     masquerade: no
>     forward-ports:
>     source-ports:
>     icmp-blocks:
>     rich rules:
>   ```
> 6. Escribe **`firewall-cmd --add-service=ftp`** para abrir el acceso al servidor FTP en el firewall. Verifica usando **`firewall-cmd --list-all`**.
> 7. Escribe **`systemctl restart firewalld`** y repite **`firewall-cmd --list-all`**. Observa que el servicio `ftp` ya no aparece en la lista; la razón es que el comando anterior añadió el servicio a la configuración en tiempo de ejecución, pero no a la configuración persistente.
> 8. Añade de nuevo el servicio `ftp`, pero hazlo permanente esta vez, usando **`firewall-cmd --add-service ftp --permanent`**.
> 9. Escribe **`firewall-cmd --list-all`** de nuevo para verificar. Verás que el servicio `ftp` no aparece listado. Los servicios que se han añadido a la configuración en disco no se añaden automáticamente a la configuración en tiempo de ejecución. Escribe **`firewall-cmd --reload`** para recargar la configuración en disco en la configuración en tiempo de ejecución.
> 10. Escribe **`firewall-cmd --add-port=2020/tcp --permanent`**, seguido de **`firewall-cmd --reload`**. Verifica usando **`firewall-cmd --list-all`**. Verás entonces que se ha añadido un puerto a la configuración de Firewalld.

> [!tip] Consejo
> En el examen, trabaja con servicios todo lo posible. Usa puertos específicos únicamente si ningún servicio contiene los puertos que quieres abrir.

En el ejercicio anterior trabajaste con zonas y servicios, y aprendiste a añadir servicios y puertos a la zona predeterminada. Debes trabajar con servicios todo lo posible; añadir puertos individuales no es una práctica recomendada. También comprobaste que trabajar con la configuración en tiempo de ejecución y la configuración permanente por separado puede resultar ineficiente. Existe un enfoque alternativo: escribe toda tu configuración en tiempo de ejecución y, a continuación, usa **`firewall-cmd --runtime-to-permanent`** para hacer permanente la configuración en tiempo de ejecución.

La interfaz **`firewall-cmd`** ofrece muchas más opciones. La Tabla 23-3 describe algunas de las opciones de línea de comandos más importantes.

> [!important] Tema clave

**Tabla 23-3** Opciones comunes de **`firewall-cmd`**

| Opción de firewall-cmd | Explicación |
| --- | --- |
| **`--get-zones`** | Lista todas las zonas disponibles |
| **`--get-default-zone`** | Muestra la zona establecida actualmente como zona predeterminada |
| `--set-default-zone*=<ZONE>*` | Cambia la zona predeterminada |
| **`--get-services`** | Muestra todos los servicios disponibles |
| **`--list-services`** | Muestra los servicios actualmente en uso |
| `--add-service=*<service-name>* [--zone=*<ZONE>*]` | Añade un servicio a la zona predeterminada actual o a la zona que se especifique |
| `--remove-service=*<service-name>*` | Elimina un servicio de la configuración |
| **`--list-all-zones`** | Muestra la configuración de todas las zonas |
| `--add-port=<port/protocol> [--zone=<*ZONE>*]` | Añade un puerto y un protocolo |
| `--remove-port=<port/protocol> [--zone=<*ZONE>*]` | Elimina un puerto de la configuración |
| `--add-interface=<*INTERFACE>* [--zone=<*ZONE>*]` | Añade una interfaz a la zona predeterminada o a una zona específica indicada |
| `--remove-interface=<*INTERFACE>* [--zone=<*ZONE>*]` | Elimina una interfaz de una zona específica |
| `--add-source=<*ipaddress/netmask>* [--zone=<*ZONE>*]` | Añade una dirección IP específica |
| `--remove-source=<*ipaddress/netmask>* [--zone=<*ZONE>*]` | Elimina una dirección IP de la configuración |
| **`--permanent`** | Escribe la configuración en disco y no en tiempo de ejecución |
| **`--runtime-to-permanent`** | Añade la configuración actual en tiempo de ejecución a la configuración permanente |
| **`--reload`** | Recarga la configuración en disco |

## Resumen

En este capítulo aprendiste a configurar un entorno básico de firewall, en el que se añaden servicios de Firewalld a zonas de Firewalld para permitir el acceso a servicios específicos en tu equipo. También aprendiste a configurar un firewall básico usando la herramienta de línea de comandos **`firewall-cmd`**.

---

## Tareas de preparación para el examen

Como se menciona en la sección «Cómo usar este libro» de la Introducción, dispones de varias opciones para preparar el examen: los laboratorios de fin de capítulo; las tablas de memoria del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md); el [Capítulo 26](26%20-%20Preparaci%C3%B3n%20Final.md), «[Preparación final](26%20-%20Preparaci%C3%B3n%20Final.md)»; y los exámenes de práctica.

## Repaso de todos los temas clave

Repasa los temas más importantes del capítulo, señalados con el icono de Tema clave en el margen de la página. La Tabla 23-4 recoge una referencia de estos temas clave y el número de página en que se encuentra cada uno.

> [!important] Tema clave

**Tabla 23-4** Temas clave del Capítulo 23

| Elemento de Tema clave | Descripción |
| --- | --- |
| Párrafo | Introduce el firewalling en el kernel de Linux; presenta netfilter frente a otras herramientas de firewalling |
| Párrafo | Introduce cómo se utilizan las zonas de Firewalld |
| Tabla 23-2 | Zonas predeterminadas de Firewalld |
| Sección | Comprensión de los servicios de Firewalld |
| Tabla 23-3 | Opciones comunes de **`firewall-cmd`** |

## Completar tablas y listas de memoria

Imprime una copia del [Apéndice C](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md), «[Tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20C%20-%20Tablas%20de%20Memoria.md)» (disponible en el sitio web complementario), o al menos la sección correspondiente a este capítulo, y completa las tablas y listas de memoria. El [Apéndice D](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md), «[Clave de respuestas de las tablas de memoria](../Ap%C3%A9ndices/Ap%C3%A9ndice%20D%20-%20Clave%20de%20Respuestas%20de%20Tablas%20de%20Memoria.md)», incluye las tablas y listas completas para comprobar tu trabajo.

## Definición de términos clave

Define los siguientes términos clave de este capítulo y comprueba tus respuestas en el glosario:

[firewall](../Ap%C3%A9ndices/Glosario.md#^gloss081)

[netfilter](../Ap%C3%A9ndices/Glosario.md#^gloss146)

[iptables](../Ap%C3%A9ndices/Glosario.md#^gloss112)

[nftables](../Ap%C3%A9ndices/Glosario.md#^gloss153)

[Firewalld](../Ap%C3%A9ndices/Glosario.md#^gloss082)

[zona](../Ap%C3%A9ndices/Glosario.md#^gloss298)

[servicio](../Ap%C3%A9ndices/Glosario.md#^gloss228)

## Preguntas de repaso

Las siguientes preguntas están pensadas para ayudarte a comprobar tu conocimiento de conceptos, terminología y la amplitud de tus conocimientos. Puedes encontrar las respuestas a estas preguntas en el [Apéndice A](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md).

**[1](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que-R1)**. ¿Qué servicio debe estar en ejecución antes de intentar crear una configuración de firewall con **`firewall-config`**? ^ch23que-R1a

**[2](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que-R2)**. ¿Qué comando añade el puerto UDP 2345 a la configuración del firewall en la zona predeterminada? ^ch23que-R2a

**[3](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que-R3)**. ¿Qué comando te permite listar todas las configuraciones de firewall en todas las zonas? ^ch23que-R3a

**[4](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que-R4)**. ¿Qué comando te permite eliminar el servicio `vnc-server` de la configuración actual del firewall? ^ch23que-R4a

**[5](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que-R5)**. ¿Qué comando **`firewall-cmd`** te permite activar una nueva configuración que se ha añadido con la opción **`--permanent`**? ^ch23que-R5a

**[6](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que-R6)**. ¿Qué opción de **`firewall-cmd`** te permite verificar que una nueva configuración se ha añadido a la zona actual y ahora está activa? ^ch23que-R6a

**[7](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que-R7)**. ¿Qué comando te permite añadir la interfaz `eno1` a la zona `public`? ^ch23que-R7a

**[8](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que-R8)**. Si añades una nueva interfaz a la configuración del firewall sin especificar ninguna zona, ¿a qué zona se añadirá? ^ch23que-R8a

**[9](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que-R9)**. ¿Qué comando te permite añadir la dirección IP origen `192.168.0.0/24` a la zona predeterminada? ^ch23que-R9a

**[10](../Ap%C3%A9ndices/Ap%C3%A9ndice%20A%20-%20Respuestas%20a%20Cuestionarios%20y%20Preguntas%20de%20Repaso.md#^ch23que-R10)**. ¿Qué comando te permite listar todos los servicios que están actualmente disponibles en Firewalld? ^ch23que-R10a

---

## Laboratorio de fin de capítulo

Ahora ya has aprendido a trabajar con Firewalld en un servidor Red Hat Enterprise Linux 10. Asegúrate de dominar estas habilidades realizando este laboratorio de fin de capítulo.

## Laboratorio 23.1

1. Crea una configuración de firewall que permita el acceso a los siguientes servicios que puedan estar ejecutándose en tu servidor:
   - web
   - FTP
   - SSH
2. Asegúrate de que la configuración sea persistente y se active después de reiniciar el servidor.

---

[← Cap. 22](22%20-%20Gesti%C3%B3n%20de%20SELinux.md) | [Índice General](../00%20-%20%C3%8Dndice%20General.md) | [Cap. 24 →](24%20-%20Acceso%20a%20Almacenamiento%20en%20Red.md)
