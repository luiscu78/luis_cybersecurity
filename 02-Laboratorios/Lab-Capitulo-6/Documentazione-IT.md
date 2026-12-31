# Capitolo 6: DHCP

**Stato:** Completato

> Laboratorio svolto solo su macchine virtuali proprie e isolate (Oracle VirtualBox), a scopo didattico.

## Obiettivo

Configurare Kali come server DHCP e osservare come un client ottiene l’indirizzo.

## Ambiente

Rete interna `RedInterna 192.168.50.0/24`: Kali (server, `.100`), Windows 7 (client), Metasploitable 2 (statico, `.102`).

## 1. Installazione

```bash
sudo apt update
sudo apt install isc-dhcp-server
Il primo tentativo è fallito (404 su due dipendenze); risolto con apt update.

2. Configurazione /etc/dhcp/dhcpd.conf
text
authoritative;
default-lease-time 600;
max-lease-time 7200;
subnet 192.168.50.0 netmask 255.255.255.0 {
  range 192.168.50.110 192.168.50.150;
  option subnet-mask 255.255.255.0;
}
In /etc/default/isc-dhcp-server: INTERFACESv4="eth0". Nessun gateway: non è stato dimostrato che 192.168.50.1 esista.

3. Verifica e avvio
bash
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
sudo systemctl start isc-dhcp-server
sudo ss -lunp | grep ':67'
Risultato ottenuto

text
Active: active (running)
dhcpd in ascolto su UDP 67
4. Il client Windows 7
bash
ipconfig /release
ipconfig /renew
Risultato ottenuto

text
IPv4 192.168.50.110, maschera 255.255.255.0, gateway vuoto
5. Traffico e lease
bash
sudo tcpdump -ni eth0 'udp port 67 or udp port 68'
sudo cat /var/lib/dhcp/dhcpd.leases
ping -c 4 192.168.50.110
Risultato ottenuto

text
0.0.0.0.68 > 255.255.255.255.67 Request
192.168.50.100.67 > 192.168.50.110.68 Reply
lease 192.168.50.110: active, MAC 08:00:27:67:e3:e8
4/4 ricevuti, rtt medio 1.250 ms
Senza -v, tcpdump non indica il tipo di messaggio (Discover, Offer, Request, ACK).

Risultati ottenuti
Campo	Risultato
Server DHCP	Kali (192.168.50.100)
Interfaccia server	eth0
Range DHCP	192.168.50.110 – 192.168.50.150
Lease time	600 s (default), 7200 s (max)
Client	Windows 7 → 192.168.50.110
Gateway assegnato	Nessuno
Verifica traffico	UDP 67 (server) / UDP 68 (client)
Conclusioni
Il client usa UDP 68 e il server UDP 67.

«DHCP abilitato» non significa che la scheda lo usi: Windows aveva un IP manuale.
