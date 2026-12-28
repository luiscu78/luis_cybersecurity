Capítulo 3: switches, routers y el protocolo ARP

**Redes para Ciberseguridad — Documentación del laboratorio**  
Autor: Luis Enrique Creach Destrade

Objetivo

Entender cómo se relaciona cada IP de la red local con una MAC mediante ARP.

Conocimientos adquiridos

- El hub repite a todos, el switch entrega por MAC y el router une redes por IP.
- ARP pregunta por broadcast y la respuesta llega por unicast.
- La tabla ARP guarda temporalmente las asociaciones IP–MAC.
- ARP no tiene autenticación y puede suplantarse (ARP poisoning).

Explicación del laboratorio

**Entorno:** Oracle VirtualBox con Kali Linux. Solo se observó; no se realizó ningún ataque.

Ejercicio 1: leer la tabla ARP

Solo aparecía Windows 7:

```text
192.168.50.104 dev eth0 lladdr 08:00:27:67:e3:e8 REACHABLE
Ejercicio 2: identificar el gateway
Había dos rutas por defecto y ningún gateway figuraba en la tabla ARP del ejercicio 1:

text
default via 192.168.50.1 dev eth0 proto static metric 102
default via 10.0.3.2 dev eth1 proto dhcp src 10.0.3.15 metric 103
Ejercicio 3: capturar ARP
Se hizo en eth1 con el gateway 10.0.3.2 (el libro indica eth0), porque ese gateway responde. Captura y tabla resultante:

text
ARP, Request who-has 10.0.3.2 tell 10.0.3.15, length 28
ARP, Reply 10.0.3.2 is-at 52:54:00:12:35:02, length 46
10.0.3.2 dev eth1 lladdr 52:54:00:12:35:02 REACHABLE
192.168.50.104 dev eth0 lladdr 08:00:27:67:e3:e8 STALE
Ejercicio 4: tabla sospechosa (ejemplo didáctico, no es una salida real)
El router y el equipo .66 comparten MAC: posible ARP poisoning, en el que la víctima anota la MAC del atacante junto a la IP del router. Es un indicio que hay que investigar, no una prueba.

text
192.168.1.1 02:aa:bb:cc:dd:ee
192.168.1.50 00:11:22:33:44:55
192.168.1.66 02:aa:bb:cc:dd:ee
Comandos utilizados
bash
ip neigh show
ip route | grep default
sudo tcpdump -i eth1 -n arp
sudo ip neigh flush dev eth1
ping -c 1 10.0.3.2
ip neigh show
Resultados obtenidos
Campo	Resultado
Entradas iniciales	192.168.50.104 (08:00:27:67:e3:e8)
IP y MAC del gateway	10.0.3.2 / 52:54:00:12:35:02
Mensaje who-has	who-has 10.0.3.2 tell 10.0.3.15 (broadcast)
Mensaje is-at	10.0.3.2 is-at 52:54:00:12:35:02 (unicast)
Ejercicio 4	MAC repetida entre el router y .66
Conclusiones
ARP es el puente entre las direcciones IP y las MAC dentro de la red local.

Vigilar la tabla ARP ayuda a detectar suplantaciones.
