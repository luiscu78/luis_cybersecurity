# Capítulo 2: direcciones IP y direcciones MAC

**Redes para Ciberseguridad — Documentación del laboratorio**  
Autor: Luis Enrique Creach Destrade

## Objetivo

Reconocer las dos identidades de un equipo en la red: la MAC y la IP.

## Conocimientos adquiridos

- La MAC identifica la tarjeta de red y se usa en el tramo local (capa 2).
- La IP ubica al equipo en una red (capa 3).
- Con `/24` los tres primeros bloques son la red y el último el host.
- La IP privada no es la que ve Internet: se traduce con NAT.
- La MAC puede cambiarse por software.

## Explicación del laboratorio

**Entorno:** Oracle VirtualBox con Kali Linux. Todas las pruebas se hicieron en la propia máquina virtual.

### Ejercicio 1: la MAC

Los tres primeros pares (`08:00:27`) corresponden a VirtualBox.

```text
link/ether 08:00:27:29:fe:e5 brd ff:ff:ff:ff:ff:ff
Ejercicio 2: la IP y su red
Red 192.168.50.0, parte de red 192.168.50, parte de host 100.

text
inet 192.168.50.100/24 brd 192.168.50.255 scope global noprefixroute eth0
Ejercicio 3: el gateway
El gateway 10.0.3.2 está en la misma red que eth1 (10.0.3.15).

text
default via 10.0.3.2 dev eth1 proto dhcp src 10.0.3.15 metric 101
10.0.3.0/24 dev eth1 proto kernel scope link src 10.0.3.15 metric 101
192.168.50.0/24 dev eth0 proto kernel scope link src 192.168.50.100 metric 100
Ejercicio 4: IP privada y pública
La IP pública obtenida es distinta de 10.0.3.15. No se publica por privacidad.

Ejercicio 5: cambiar la MAC
Se puso una MAC de prueba y después se restauró la original:

text
link/ether 02:11:22:33:44:55 brd ff:ff:ff:ff:ff:ff permaddr 08:00:27:29:fe:e5
...
link/ether 08:00:27:29:fe:e5 brd ff:ff:ff:ff:ff:ff
Comandos utilizados
bash
ip link show eth0
ip -4 addr show eth0
ip route
curl -s ifconfig.me ; echo
sudo ip link set dev eth0 down
sudo ip link set dev eth0 address 02:11:22:33:44:55
sudo ip link set dev eth0 up
ip link show eth0
sudo ip link set dev eth0 address 08:00:27:29:fe:e5
Resultados obtenidos
Campo	Resultado
MAC de Kali	08:00:27:29:fe:e5
Fabricante	VirtualBox (08:00:27)
IP privada / prefijo	192.168.50.100 / 24
Gateway	10.0.3.2 (eth1)
IP pública	Distinta de la privada (no se publica)
Cambio de MAC	02:11:22:33:44:55, restaurada
Conclusiones
La MAC sirve para la entrega local y la IP para orientar el camino.

La diferencia entre IP privada y pública muestra que hay traducción (NAT).

Filtrar por MAC es una defensa débil: debe combinarse con autenticación y cifrado.
