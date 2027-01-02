Capítulo 8: Modelos OSI y TCP/IP
Estado: Completado

Laboratorio realizado solo en máquinas virtuales propias y aisladas (Oracle VirtualBox), con fines didácticos.

Objetivo
Asociar cada comando y captura a un nivel y diagnosticar fallos de abajo hacia arriba.

Entorno
Kali Linux: eth0 en red interna, eth1 en NAT. Máquinas objetivo: Metasploitable 2 y Windows 7 en la misma red interna.

Niveles 1 y 2
bash
ip link show
ip -s link show eth0
sudo tcpdump -ni eth0 -e arp
Resultado obtenido

text
eth0 y eth1: UP, LOWER_UP, MTU 1500
Contadores eth0: RX 0 -> 65, TX 61 -> 67
ARP hacia ff:ff:ff:ff:ff:ff, respuesta desde <MAC-target>
Nivel 3
bash
ip route get <IP-target>
ping -c 4 8.8.8.8
sudo tcpdump -ni eth0 -v icmp
Resultado obtenido

text
Destino local: eth0, sin gateway
TTL 64 (Metasploitable), 118 (8.8.8.8)
IP: ttl 64, proto ICMP (1), length 84
Nivel 4
bash
ss -tuln
sudo nmap -sS -p 22,80,443,3306,8080 <IP-target>
nslookup example.com 8.8.8.8
Resultado obtenido

text
22, 80, 3306 abiertas ([S.]); 443, 8080 cerradas ([R.])
DNS vía UDP, sin handshake
Niveles 5-7: HTTP y HTTPS
bash
curl -v http://<IP-target>/
curl -v --http1.1 https://example.com
Resultado obtenido

text
HTTP: GET / HTTP/1.1 y 200 OK legibles
HTTPS: TLSv1.3, SNI example.com visible, contenido cifrado
Encapsulamiento
bash
ping -c 4 -s 56 <IP-target>
ping -c 4 -s 1000 <IP-target>
Resultado obtenido

text
-s 56: frame 98 bytes
-s 1000: frame 1042 bytes
14 (Ethernet) + 20 (IPv4) + 8 (ICMP) + datos.

Diagnóstico por niveles
bash
ip route get 8.8.8.8
dig @192.0.2.1 +time=2 +tries=1 example.com
Resultado obtenido

text
Ruta errónea por eth0, corregida: luego ping, DNS y HTTPS (HTTP/2 200) funcionando
dig hacia 192.0.2.1: timed out, con ping 8.8.8.8 funcionando
Windows 7 como segundo observador
bash
ping -n 4 <IP-Kali>
arp -a
Resultado obtenido

text
4/4, TTL 64
<IP-Kali>  <MAC-Kali>  dinámico
Captura de confirmación: ping de Windows 7 a Kali
bash
sudo tcpdump -ni eth0 -e -c 8 icmp
text
<MAC-Win7> > <MAC-Kali>, IPv4, length 74: <IP-Win7> > <IP-Kali>: ICMP echo request, seq 1
<MAC-Kali> > <MAC-Win7>, IPv4, length 74: <IP-Kali> > <IP-Win7>: ICMP echo reply, seq 1
...
8 packets captured, 0 dropped by kernel
En la petición el MAC origen es de Windows 7; en la respuesta MAC e IP se invierten.

Ejercicio 6.3: fallo en los niveles 1 y 2
bash
sudo ip link set eth1 down
ping -c 2 8.8.8.8
ip route get 8.8.8.8
sudo ip link set eth1 up
text
From <IP-Kali> Destination Host Unreachable (100% packet loss)
8.8.8.8 via <gateway-red-interna> dev eth0 src <IP-Kali>
Sin eth1 el sistema usa la otra ruta predeterminada, que no lleva a Internet: un fallo abajo bloquea los niveles superiores.

Restablecimiento. Reactivada eth1, la ruta de eth0 (métrica 100) seguía siendo la preferida. Eliminada con sudo ip route del default via <gateway-red-interna> dev eth0, el ping a 8.8.8.8 recibió 2 respuestas de 2.

Lo que he aprendido
HTTPS protege el contenido, no todos los metadatos.

Un servicio que no responde no significa que toda la red esté averiada.
