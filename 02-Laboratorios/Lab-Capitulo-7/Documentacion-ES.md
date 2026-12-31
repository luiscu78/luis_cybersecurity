# Capítulo 8: Modelos OSI y TCP/IP

**Estado:** Completado

> Laboratorio realizado solo en máquinas virtuales propias y aisladas (Oracle VirtualBox), con fines didácticos.

## Objetivo

Asociar cada comando y captura a un nivel y diagnosticar fallos desde abajo hacia arriba.

## Entorno

Kali Linux: `eth0 192.168.50.100/24` (red interna), `eth1 10.0.3.15/24` (NAT). Metasploitable 2: `192.168.50.102`. Windows 7: `192.168.50.104`.

## Niveles 1 y 2

```bash
ip link show
ip -s link show eth0
sudo tcpdump -ni eth0 -e arp
Resultado obtenido

text
eth0 y eth1: UP, LOWER_UP, MTU 1500
Contadores eth0: RX 0 -> 65, TX 61 -> 67
ARP hacia ff:ff:ff:ff:ff:ff, respuesta desde 08:00:27:fa:99:65
Nivel 3
bash
ip route get 192.168.50.102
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
sudo nmap -sS -p 22,80,443,3306,8080 192.168.50.102
nslookup example.com 8.8.8.8
Resultado obtenido

text
22, 80, 3306 abiertas ([S.]); 443, 8080 cerradas ([R.])
DNS vía UDP, sin handshake
Niveles 5-7: HTTP y HTTPS
bash
curl -v http://192.168.50.102/
curl -v --http1.1 https://example.com
Resultado obtenido

text
HTTP: GET / HTTP/1.1 y 200 OK legibles
HTTPS: TLSv1.3, SNI example.com visible, contenido cifrado
Encapsulamiento
bash
ping -c 4 -s 56 192.168.50.102
ping -c 4 -s 1000 192.168.50.102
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
Ruta errónea por eth0, corregida: después ping, DNS y HTTPS (HTTP/2 200) funcionando
dig hacia 192.0.2.1: timed out, con ping 8.8.8.8 funcionando
Windows 7 como segundo observador
bash
ping -n 4 192.168.50.100
arp -a
Resultado obtenido

text
4/4, TTL 64
192.168.50.100  08-00-27-29-fe-e5  dinámico
6.3 Interrupción de eth1 (test opcional)
bash
sudo ip link set dev eth1 down
ping -c 2 8.8.8.8
sudo ip link set dev eth1 up
Resultado obtenido

text
ping: connect: Network is unreachable (eth1 down)
Restaurado eth1 up: ping 4/4 OK
Captura Wireshark ICMP (Windows 7 ↔ Kali)
Filtro Wireshark: icmp

4 Echo Request de 192.168.50.104 a 192.168.50.100

4 Echo Reply de 192.168.50.100 a 192.168.50.104

Archivo guardado: icmp_win7_kali.pcapng

Resultados obtenidos
Nivel	Comando/Captura	Observación
L1-L2	ip link, tcpdump -e arp	Interfaces UP, MAC visibles
L3	ip route get, ping, tcpdump -v icmp	Rutas y TTL correctos
L4	ss -tuln, nmap -sS	Puertos 22/80/3306 abiertos
L5-L7	curl -v http/https	HTTP en claro, TLSv1.3 en HTTPS
Encapsulamiento	ping -s 56/1000	Frame 98 / 1042 bytes
Diagnóstico	dig @192.0.2.1	Timeout solo por el DNS de prueba
Conclusiones
HTTPS protege el contenido, no todos los metadatos.

Un servicio que no responde no significa que toda la red esté caída.

Diagnosticar empezando desde abajo (L1 → L7) aísla de inmediato el nivel del fallo.
