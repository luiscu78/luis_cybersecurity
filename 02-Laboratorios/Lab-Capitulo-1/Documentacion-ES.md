Laboratorio Capítulo 1: ¿Qué es una red y cómo se conectan las cosas?

**Redes para Ciberseguridad — Documentación del laboratorio**  
Autor: Luis Enrique Creach Destrade

Objetivo

Comprender qué es una red y observar en un laboratorio real el emisor, el receptor, el medio y el protocolo.

Conocimientos adquiridos

- Una red permite que dos o más dispositivos intercambien información.
- Toda comunicación necesita emisor, receptor, medio y protocolo.
- Los datos se dividen en paquetes con cabecera y carga útil.
- Según su alcance se distinguen LAN, WAN e Internet.
- La tríada CIA: confidencialidad, integridad y disponibilidad.

Explicación del laboratorio

**Entorno:** Oracle VirtualBox con Kali Linux. Red del laboratorio `192.168.50.0/24` (eth0) y red NAT `10.0.3.0/24` (eth1). No se atacó ningún sistema: solo se observó.

Ejercicio 1: el medio

Con `ip link show` se identificaron `lo` y `eth0` (MAC `08:00:27:29:fe:e5`). En esa primera salida `eth1` no aparecía; después `ip -br addr` mostró `eth0` y `eth1` en estado UP.

Ejercicio 2: emisor y receptor

La IP de Kali es `10.0.3.15` en eth1 y `192.168.50.100` en eth0. Había dos rutas por defecto; como receptor de prueba se usó el gateway NAT `10.0.3.2`.

```text
default via 192.168.50.1 dev eth0 proto static metric 100
default via 10.0.3.2 dev eth1 proto dhcp src 10.0.3.15 metric 101
Ejercicio 3: enviar paquetes
El ping a 10.0.3.2 recibió 4 de 4 respuestas: hubo comunicación de ida y vuelta.

Ejercicio 4: ver los paquetes
tcpdump capturó 4 peticiones (echo request) y 4 respuestas (echo reply), 0 descartados por el kernel. Corresponde a una segunda ejecución del ping. Primeras líneas:

12:20:40.741719 IP 10.0.3.15 > 10.0.3.2: ICMP echo request, id 2, seq 1, length 64
12:20:40.742328 IP 10.0.3.2 > 10.0.3.15: ICMP echo reply, id 2, seq 1, length 64

Ejercicio 5: comparar destinos
La ruta preferida (métrica 100) salía por eth0 hacia 192.168.50.1, un gateway que no respondió en el laboratorio del capítulo 6. Se quitó esa ruta de forma temporal y 8.8.8.8 salió por eth1:
8.8.8.8 via 10.0.3.2 dev eth1 src 10.0.3.15

Comandos utilizados
bash
ip link show
ip -br addr
ip route | grep default
ping -c 4 10.0.3.2
sudo tcpdump -i eth1 -n -c 8 icmp
sudo ip route del default via 192.168.50.1 dev eth0
ip route get 8.8.8.8
ping -c 4 8.8.8.8

Resultados obtenidos
Campo	Resultado
Interfaces activas	eth0 y eth1 (pruebas por eth1)
IP de Kali (emisor)	10.0.3.15 (eth1); 192.168.50.100 (eth0)
Gateway (receptor)	10.0.3.2
Ping al gateway (env/rec/perd)	4 / 4 / 0
Tiempo medio al gateway	0,757 ms
Ping a 8.8.8.8 (env/rec/perd)	4 / 4 / 0
Tiempo medio a 8.8.8.8	35,384 ms
Observado en tcpdump	4 echo request y 4 echo reply
Práctica complementaria
Se comprobó la caché ARP: 192.168.50.104 dev eth0 lladdr 08:00:27:67:e3:e8 REACHABLE (Windows 7). ARP se estudia a fondo en el capítulo 3.

Conclusiones
El ping demostró que existen emisor, receptor, medio y un protocolo común (ICMP).

Una ruta configurada no demuestra que el gateway exista.

Que responda el gateway no prueba que haya Internet; eso se comprobó con 8.8.8.8.

Saber qué dispositivos hay y qué conversaciones mantienen es el punto de partida para detectar interceptación, alteración o bloqueo.

Comprobación
¿Por qué 8.8.8.8 tarda mucho más que el gateway?
Porque el paquete sale del ordenador y recorre el router y otras redes, de ida y de vuelta. El gateway es virtual y está dentro del propio equipo.

