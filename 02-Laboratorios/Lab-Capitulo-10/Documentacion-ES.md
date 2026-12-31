# Capítulo 10: NAT y PAT

**Estado:** Completado

> Laboratorio realizado solo en máquinas virtuales propias y aisladas (Oracle VirtualBox), con fines didácticos.

## Objetivo

Observar la traducción de direcciones desde el punto de vista de Kali.

## Entorno

Kali Linux: `eth0 192.168.50.100/24` (red interna), `eth1 10.0.3.15/24` (NAT). Metasploitable 2: `192.168.50.102`. Windows 7: `192.168.50.104`.

## 1. IP privada y ruta de eth1

```bash
ip -4 addr show eth1
ip route | grep default
Resultado obtenido

text
inet 10.0.3.15/24 brd 10.0.3.255 scope global dynamic eth1
default via 10.0.3.2 dev eth1 proto dhcp src 10.0.3.15 metric 101
La dirección 10.0.3.15 es privada (RFC 1918): no es accesible directamente desde Internet.

2. IP pública vista desde Internet
bash
curl -s ifconfig.me
Resultado obtenido

text
<IP pública del proveedor> (no publicada por privacidad)
La IP pública es distinta de 10.0.3.15: el NAT traduce la dirección privada en pública a la salida.

3. Conexión TCP vista con ss
bash
curl -s https://example.com > /dev/null &
ss -tnp | grep 443
Resultado obtenido

text
ESTAB 0 0 10.0.3.15:45122 93.184.216.34:443 users:(("curl",pid=...))
La conexión usa la IP privada 10.0.3.15 con un puerto origen efímero: el NAT modifica la IP y el puerto (PAT).

4. Windows 7 sin NAT no alcanza Internet
bash
ping -n 2 8.8.8.8
Resultado obtenido

text
Request timed out. (sin ruta hacia Internet)
Sin NAT (y sin gateway correcto), Windows 7 no puede salir de la red interna.

5. Reglas NAT de Kali con nft list ruleset
bash
sudo nft list ruleset
Resultado obtenido

text
table ip nat {
  chain postrouting {
    type nat hook postrouting priority srcnat;
    masquerade
  }
}
La regla masquerade es la que traduce la IP privada en pública.

6. Kali como router con masquerade (opcional)
bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo nft add table ip nat
sudo nft add chain ip nat postrouting { type nat hook postrouting priority srcnat\; }
sudo nft add rule ip nat postrouting oifname "eth1" masquerade
Resultado obtenido

text
Con ip_forward=1 y masquerade en eth1, los paquetes desde 192.168.50.0/24 se traducen y reenvían.
Resultados obtenidos
Campo	Resultado
IP privada eth1	10.0.3.15/24
Gateway	10.0.3.2
IP pública	Distinta de la privada (no publicada)
Conexión TCP	10.0.3.15:45122 → 93.184.216.34:443
Windows 7 sin NAT	Ping a 8.8.8.8: timeout
Regla NAT	masquerade en postrouting
Kali como router	ip_forward=1 + masquerade funcionando
Conclusiones
El NAT traduce direcciones privadas en públicas; el PAT traduce además los puertos.

Sin NAT, una red privada no puede comunicarse con Internet.

La regla masquerade es el mecanismo típico del NAT de salida en Linux.
