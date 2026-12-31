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
python3 -m http.server 8080 --bind 127.0.0.1
curl -I http://127.0.0.1:8080
curl -I https://example.com
Resultado obtenido

text
HTTP/1.0 200 OK (servidor local)
HTTP/2 200 (example.com vía HTTPS)
5. SSH en el puerto 22
bash
sudo systemctl start ssh
ss -tln | grep :22
ssh -o BatchMode=yes user@127.0.0.1
Resultado obtenido

text
LISTEN 0.0.0.0:22
Permission denied (publickey,password) -> servicio activo y accesible
6. Identificación de servicios con nmap
bash
nmap -sV -p 21,22,23,80 192.168.50.102
Resultado obtenido

text
21/tcp open  ftp      vsftpd 2.3.4
22/tcp open  ssh      OpenSSH 4.7p1
23/tcp open  telnet   Linux telnetd
80/tcp open  http     Apache httpd 2.2.8
Resultados obtenidos
Protocolo	Comando principal	Resultado observado
ICMP	ping -c 4	4 Echo Request / 4 Echo Reply
ARP	ip neigh flush + ping	Who-has (broadcast) / is-at (unicast)
DNS	nslookup + tcpdump	Consultas A y AAAA en UDP 53
HTTP/HTTPS	curl -I	200 OK local / HTTPS remoto
SSH	ss -tln + ssh	Puerto 22 escuchando
nmap	nmap -sV	FTP, SSH, Telnet, HTTP con versión
Conclusiones
ICMP y ARP no usan puertos.

Se captura en la interfaz por la que sale realmente el tráfico.

Los protocolos sin cifrar (FTP, Telnet, HTTP) exponen los datos en claro; SSH y HTTPS los protegen.
