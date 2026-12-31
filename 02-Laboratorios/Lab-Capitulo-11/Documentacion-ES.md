# Capítulo 11: Firewall y ACL con iptables

**Estado:** Completado

> Laboratorio realizado solo en máquinas virtuales propias y aisladas (Oracle VirtualBox), con fines didácticos.

## Objetivo

Permitir y bloquear conexiones con el firewall de Kali y verificar su efecto.

## Entorno

Kali Linux: `eth0 192.168.50.100/24` (red interna), `eth1 10.0.3.15/24` (NAT). Metasploitable 2: `192.168.50.102`. Windows 7: `192.168.50.104`.

## 1. Estado inicial

```bash
sudo iptables -L -n -v --line-numbers
sudo nft list ruleset
Resultado obtenido

text
INPUT, FORWARD, OUTPUT: policy ACCEPT, sin reglas
nft: sin reglas
2. Copia de seguridad
bash
sudo iptables-save | sudo tee /root/firewall-cap11-backup.rules > /dev/null
Resultado obtenido

text
Archivo creado, 0 bytes
El archivo está vacío: no debe considerarse una copia restaurable.

3. Servicio de prueba
bash
python3 -m http.server 8080 --bind 192.168.50.100
Resultado obtenido

text
La página se abre desde Windows 7
4. Bloqueo de Windows 7
bash
sudo iptables -I INPUT 1 -p tcp -s 192.168.50.104 --dport 8080 -j DROP
sudo iptables -L INPUT -n -v --line-numbers
Resultado obtenido

text
Antes: 0 paquetes
Después: 5 paquetes, 256 bytes (DROP)
Windows 7 ya no muestra la página
5. DROP frente a REJECT
bash
sudo iptables -R INPUT 1 -p tcp -s 192.168.50.104 --dport 8080 -j REJECT --reject-with tcp-reset
sudo tcpdump -ni eth0 'host 192.168.50.104 and port 8080'
Resultado obtenido

text
Con DROP: sin respuesta (timeout)
Con REJECT: el cliente recibe RST inmediato (connection refused)
6. Orden de las reglas
bash
sudo iptables -I INPUT 1 -p tcp --dport 8080 -j ACCEPT
sudo iptables -I INPUT 1 -p tcp -s 192.168.50.104 --dport 8080 -j DROP
Resultado obtenido

text
La regla ACCEPT (posición 1) gana a la DROP (posición 2): iptables aplica la primera que coincide.
7. Reglas por subred, multiport y LOG
bash
sudo iptables -A INPUT -p tcp -s 192.168.50.0/24 --dport 22 -j ACCEPT
sudo iptables -A INPUT -p tcp -m multiport --dports 80,443 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 8080 -j LOG --log-prefix "PORT8080: "
Resultado obtenido

text
Subred 192.168.50.0/24 autorizada en SSH
Puertos 80 y 443 aceptados con una sola regla
Los paquetes hacia 8080 se registran en los logs
8. Firewall con estado y política DROP
bash
sudo iptables -P INPUT DROP
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT
Resultado obtenido

text
Solo se aceptan las conexiones ya establecidas y el loopback; el resto se descarta.
9. Filtro de salida
bash
sudo iptables -A OUTPUT -p tcp --dport 25 -j DROP
Resultado obtenido

text
El tráfico SMTP saliente queda bloqueado.
10. Kali como firewall de red (FORWARD y NAT)
bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -A FORWARD -i eth0 -o eth1 -j ACCEPT
sudo iptables -t nat -A POSTROUTING -o eth1 -j MASQUERADE
Resultado obtenido

text
Los paquetes de la red interna se reenvían y traducen hacia Internet.
11. Restauración final
bash
sudo iptables -F
sudo iptables -P INPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -P OUTPUT ACCEPT
Resultado obtenido

text
Firewall devuelto al estado inicial (policy ACCEPT, sin reglas).
Resultados obtenidos
Regla	Comando	Efecto
Bloqueo Windows 7	-s 192.168.50.104 --dport 8080 -j DROP	5 paquetes descartados
DROP vs REJECT	-j REJECT --reject-with tcp-reset	RST inmediato al cliente
Orden	-I INPUT 1 ... ACCEPT	Gana la primera regla
Subred	-s 192.168.50.0/24 --dport 22	SSH permitido
Multiport	-m multiport --dports 80,443	Dos puertos en una regla
LOG	-j LOG --log-prefix	Tráfico registrado
Estado	-m conntrack --ctstate ESTABLISHED,RELATED	Solo conexiones activas
NAT	-t nat -A POSTROUTING -j MASQUERADE	Reenvío y traducción
Restauración	iptables -F	Estado inicial
Conclusiones
DROP descarta en silencio; los contadores demuestran que la regla actúa.

El orden de las reglas es decisivo: iptables aplica la primera que coincide.

Un firewall con estado y política DROP es la base de una configuración segura.

La restauración final es esencial para no dejar el sistema bloqueado.
