# Capítulo 9: Direccionamiento IPv4 y subnetting

**Estado:** Completado

> Laboratorio realizado solo en máquinas virtuales propias y aisladas (Oracle VirtualBox), con fines didácticos.

## Objetivo

Calcular subredes y verificarlas con las herramientas de Kali.

## Entorno

Kali Linux: `eth0 192.168.50.100/24` (red interna), `eth1 10.0.3.15/24` (NAT). Metasploitable 2: `192.168.50.102`. Windows 7: `192.168.50.104`.

## 1. Configuración real

```bash
ip -4 addr
ip route
Resultado obtenido

text
lo 127.0.0.1/8
eth0 192.168.50.100/24 (estático)
eth1 10.0.3.15/24 (dinámico)
En una segunda verificación: dos rutas por defecto (métricas 100 y 101)
Un gateway válido para la subred puede no existir.

2. ipcalc
bash
ipcalc 192.168.50.100/24
ipcalc 192.168.50.100/25
ipcalc 192.168.50.100/26
ipcalc 192.168.50.100/27
Resultado obtenido

text
/24  red .0    hosts .1-.254   broadcast .255  254 hosts
/25  red .0    hosts .1-.126   broadcast .127  126 hosts
/26  red .64   hosts .65-.126  broadcast .127  62 hosts
/27  red .96   hosts .97-.126  broadcast .127  30 hosts
3. ¿Misma subred?
bash
ipcalc 192.168.50.100/25
ipcalc 192.168.50.200/25
Resultado obtenido

text
.100 -> 192.168.50.0/25
.200 -> 192.168.50.128/25
Subredes distintas: haría falta un router.

4. Ejercicios de subnetting
4.1 ipcalc 192.168.50.130/26
text
Network:   192.168.50.128/26
Hosts:     192.168.50.129 - 192.168.50.190
Broadcast: 192.168.50.191
Hosts net: 62
4.2 ipcalc 192.168.50.0/24 /26
text
Subredes /26:
192.168.50.0/26    (.1 - .62)
192.168.50.64/26   (.65 - .126)
192.168.50.128/26  (.129 - .190)
192.168.50.192/26  (.193 - .254)
4.3 nmap -sL -n 192.168.50.96/27
text
Nmap scan report for 192.168.50.96
Nmap scan report for 192.168.50.97
...
Nmap scan report for 192.168.50.126
(30 direcciones en total en la lista)
4.4 ip route get 172.16.5.10
text
172.16.5.10 via 10.0.3.2 dev eth1 src 10.0.3.15
Se usó la ruta por defecto con métrica menor (eth0) para el cálculo.

4.5 ipconfig en Windows 7 (opcional)
text
IPv4: 192.168.50.104
Subnet: 255.255.255.0
Gateway: (vacío)
Resultados obtenidos
Caso	Comando	Resultado
Red /24	ipcalc 192.168.50.100/24	254 hosts
Red /25	ipcalc ... /25	126 hosts, red .0
Red /26	ipcalc ... /26	62 hosts, red .64
Red /27	ipcalc ... /27	30 hosts, red .96
Comparación /25	.100 vs .200	Subredes distintas
Ejercicio 4.1	ipcalc 192.168.50.130/26	Red .128/26
Ejercicio 4.2	/24 dividido en /26	4 subredes
Ejercicio 4.3	nmap -sL -n	30 IPs
Ejercicio 4.4	ip route get	Salida por eth1
Conclusiones
La máscara determina la red: no siempre bastan los tres primeros bloques.

La división en subredes reduce los broadcasts y mejora la gestión de la red.
