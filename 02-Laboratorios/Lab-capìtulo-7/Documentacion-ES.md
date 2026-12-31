# Capítulo 7: Protocolos fundamentales

**Estado:** Completado

> Laboratorio realizado solo en máquinas virtuales propias y aisladas (Oracle VirtualBox), con fines didácticos.

## Objetivo

Reconocer en el tráfico real el protocolo y el problema que resuelve.

## Entorno

Kali Linux: `eth0 192.168.50.100/24` (red interna), `eth1 10.0.3.15/24` (NAT). Metasploitable 2: `192.168.50.102`. Windows 7: `192.168.50.104`.

## 1. ICMP con Wireshark

```bash
ping -c 4 192.168.50.102
Resultado obtenido

text
4 Echo Request y 4 Echo Reply, 98 bytes, TTL 64
Frame 58: Type 8, Code 0, checksum correcto, id 0x0006, seq 1
2. ARP con Wireshark
bash
sudo ip neigh flush 192.168.50.102 dev eth0
ping -c 4 192.168.50.102
Resultado obtenido

text
Who has 192.168.50.102? Tell 192.168.50.100
192.168.50.102 is at 08:00:27:fa:99:65
Petición en broadcast, respuesta en unicast.

3. DNS
bash
nslookup example.com
sudo tcpdump -ni eth1 'udp port 53'
Resultado obtenido

text
10.0.3.15.33150 > 8.8.8.8.53: A? example.com.
10.0.3.15.35111 > 8.8.8.8.53: AAAA? example.com.
A: 104.20.23.154, 172.66.147.243
Antes fue necesario corregir la ruta por defecto.

4. HTTP y HTTPS
bash
curl -I http://127.0.0.1:8080
curl -I https://example.com
text
HTTP/1.0 200 OK   Server: SimpleHTTP/0.6 Python/3.13.7
HTTP/2 200        server: cloudflare   cf-cache-status: HIT
Problema resuelto durante la prueba HTTPS
El primer intento dio curl: (6) Could not resolve host: example.com. ip route get 8.8.8.8 mostraba la salida por eth0 hacia 192.168.50.1. Después de sudo ip route del default via 192.168.50.1 dev eth0 el tráfico salió por eth1 (10.0.3.2) y HTTPS funcionó.

5. SSH e identificación de servicios
bash
sudo systemctl start ssh
ss -tln | grep :22
ssh -V
nmap -sV -p 22,8080 127.0.0.1
sudo systemctl stop ssh
text
OpenSSH_10.0p2 Debian-8
22/tcp   open  ssh   OpenSSH 10.0p2 Debian 8 (protocol 2.0)
8080/tcp open  http  SimpleHTTPServer 0.6 (Python 3.13.7)
6. La exploración vista desde el servidor
En el log del servidor Python, durante nmap -sV:

text
"POST /sdk HTTP/1.1" 501
"GET /nmaplowercheck1798703872 HTTP/1.1" 404
"GET /HNAP1 HTTP/1.1" 404
"GET /evox/about HTTP/1.1" 404
La detección de versiones deja huellas reconocibles en los logs. Además, la cabecera Server revela programa y versión.

Resultados obtenidos
Protocolo	Comando principal	Resultado observado
ICMP	ping -c 4	4 Echo Request / 4 Echo Reply
ARP	ip neigh flush + ping	Who-has (broadcast) / is-at (unicast)
DNS	nslookup + tcpdump	Consultas A y AAAA en UDP 53
HTTP/HTTPS	curl -I	200 OK local / HTTP/2 Cloudflare
SSH	ss -tln + ssh -V	OpenSSH 10.0p2 en puerto 22
nmap	nmap -sV	Detección de versiones con huellas en logs
Conclusiones
ICMP y ARP no usan puertos.

Se captura en la interfaz por la que sale realmente el tráfico.

El escaneo de servicios deja huellas reconocibles: fundamental para la detección.
