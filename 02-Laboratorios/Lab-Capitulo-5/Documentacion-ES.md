# Capítulo 5: DNS

**Estado:** Completado

> Laboratorio realizado solo en máquinas virtuales propias y aisladas (Oracle VirtualBox), con fines didácticos.

## Objetivo

Entender cómo un nombre de dominio se convierte en una dirección IP y observar una consulta DNS real.

## Entorno

Kali Linux: `eth0 192.168.50.100/24` (red interna), `eth1 10.0.3.15/24` (NAT). Metasploitable 2: `192.168.50.102`. Windows 7: `192.168.50.104`.

## 1. Servidor DNS y rutas

```bash
cat /etc/resolv.conf
ip route
Resultado obtenido

text
nameserver 8.8.8.8 (y otros resolvers)
default via 192.168.50.1 dev eth0 metric 100
default via 10.0.3.2 dev eth1 metric 101
El servidor DNS no coincide con el gateway: tienen funciones distintas.

2. Diagnóstico: DNS inalcanzable
bash
dig example.com
ip route get 8.8.8.8
Resultado obtenido

text
communications error to 8.8.8.8#53: host unreachable
8.8.8.8 via 192.168.50.1 dev eth0 src 192.168.50.100
La ruta preferida salía por la red interna, sin acceso a Internet.

3. Corrección temporal
bash
sudo ip route del default via 192.168.50.1 dev eth0
ping -c 3 8.8.8.8
dig example.com
Resultado obtenido

text
3 packets transmitted, 3 received, 0% packet loss
example.com. 300 IN A 172.66.147.243
example.com. 300 IN A 104.20.23.154
4. Comparación entre resolvers
bash
dig @8.8.8.8 example.com
dig @1.1.1.1 example.com
Resultado obtenido

text
8.8.8.8: mismas dos IP, TTL 300
1.1.1.1: mismas dos IP, TTL 292
5. La consulta en el cable
bash
sudo tcpdump -ni eth1 udp port 53
Resultado obtenido

text
10.0.3.15.39048 > 8.8.8.8.53: A? example.com.
8.8.8.8.53 > 10.0.3.15.39048: 2/0/1 A 104.20.23.154, A 172.66.147.243
DNS usa UDP, puerto 53, con un puerto origen temporal.

6. Registros MX, NS y PTR
bash
dig example.com MX
dig example.com NS
dig -x 8.8.8.8
Resultado obtenido

text
MX: 0 .  (el dominio no recibe correo)
NS: elliott.ns.cloudflare.com, hera.ns.cloudflare.com
PTR: dns.google.
Resultados obtenidos
Campo	Resultado
Resolvers configurados	8.8.8.8 y otros
Problema inicial	8.8.8.8 inalcanzable vía eth0
Corrección	Ruta por defecto eliminada de eth0, salida por eth1
Resolución de example.com	172.66.147.243, 104.20.23.154
TTL	300 / 292 segundos
Registros observados	A, MX, NS, PTR
Protocolo DNS	UDP puerto 53
Conclusiones
DNS y enrutamiento son cosas distintas pero dependientes.

A, MX, NS y PTR responden a preguntas diferentes.
