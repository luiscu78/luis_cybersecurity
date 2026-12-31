# Capítulo 6: DHCP

**Estado:** Completado

> Laboratorio realizado solo en máquinas virtuales propias y aisladas (Oracle VirtualBox), con fines didácticos.

## Objetivo

Configurar Kali como servidor DHCP y observar cómo un cliente obtiene la dirección.

## Entorno

Red interna `RedInterna 192.168.50.0/24`: Kali (servidor, `.100`), Windows 7 (cliente), Metasploitable 2 (estático, `.102`).

## 1. Instalación

```bash
sudo apt update
sudo apt install isc-dhcp-server
El primer intento falló (404 en dos dependencias); se resolvió con apt update.

2. Configuración /etc/dhcp/dhcpd.conf
text
authoritative;
default-lease-time 600;
max-lease-time 7200;
subnet 192.168.50.0 netmask 255.255.255.0 {
  range 192.168.50.110 192.168.50.150;
  option subnet-mask 255.255.255.0;
}
En /etc/default/isc-dhcp-server: INTERFACESv4="eth0". Sin gateway: no se demostró que 192.168.50.1 exista.

3. Verificación y arranque
bash
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
sudo systemctl start isc-dhcp-server
sudo ss -lunp | grep ':67'
Resultado obtenido

text
Active: active (running)
dhcpd escuchando en UDP 67
4. El cliente Windows 7
bash
ipconfig /release
ipconfig /renew
Resultado obtenido

text
IPv4 192.168.50.110, máscara 255.255.255.0, gateway vacío
5. Tráfico y concesión (lease)
bash
sudo tcpdump -ni eth0 'udp port 67 or udp port 68'
sudo cat /var/lib/dhcp/dhcpd.leases
ping -c 4 192.168.50.110
Resultado obtenido

text
0.0.0.0.68 > 255.255.255.255.67 Request
192.168.50.100.67 > 192.168.50.110.68 Reply
lease 192.168.50.110: active, MAC 08:00:27:67:e3:e8
4/4 recibidos, rtt medio 1.250 ms
Sin -v, tcpdump no indica el tipo de mensaje (Discover, Offer, Request, ACK).

Resultados obtenidos
Campo	Resultado
Servidor DHCP	Kali (192.168.50.100)
Interfaz del servidor	eth0
Rango DHCP	192.168.50.110 – 192.168.50.150
Tiempo de concesión	600 s (por defecto), 7200 s (máx.)
Cliente	Windows 7 → 192.168.50.110
Gateway asignado	Ninguno
Verificación de tráfico	UDP 67 (servidor) / UDP 68 (cliente)
Conclusiones
El cliente usa UDP 68 y el servidor UDP 67.

«DHCP habilitado» no significa que la tarjeta lo use: Windows tenía una IP manual.
