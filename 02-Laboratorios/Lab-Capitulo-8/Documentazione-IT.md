# Capitolo 8: Modelli OSI e TCP/IP

**Stato:** Completato

> Laboratorio svolto solo su macchine virtuali proprie e isolate (Oracle VirtualBox), a scopo didattico.

## Obiettivo

Associare ogni comando e cattura a un livello e diagnosticare i guasti dal basso verso l’alto.

## Ambiente

Kali Linux: `eth0 192.168.50.100/24` (rete interna), `eth1 10.0.3.15/24` (NAT). Metasploitable 2: `192.168.50.102`. Windows 7: `192.168.50.104`.

## Livelli 1 e 2

```bash
ip link show
ip -s link show eth0
sudo tcpdump -ni eth0 -e arp
Risultato ottenuto

text
eth0 e eth1: UP, LOWER_UP, MTU 1500
Contatori eth0: RX 0 -> 65, TX 61 -> 67
ARP verso ff:ff:ff:ff:ff:ff, risposta da 08:00:27:fa:99:65
Livello 3
bash
ip route get 192.168.50.102
ping -c 4 8.8.8.8
sudo tcpdump -ni eth0 -v icmp
Risultato ottenuto

text
Destinazione locale: eth0, senza gateway
TTL 64 (Metasploitable), 118 (8.8.8.8)
IP: ttl 64, proto ICMP (1), length 84
Livello 4
bash
ss -tuln
sudo nmap -sS -p 22,80,443,3306,8080 192.168.50.102
nslookup example.com 8.8.8.8
Risultato ottenuto

text
22, 80, 3306 aperte ([S.]); 443, 8080 chiuse ([R.])
DNS via UDP, senza handshake
Livelli 5-7: HTTP e HTTPS
bash
curl -v http://192.168.50.102/
curl -v --http1.1 https://example.com
Risultato ottenuto

text
HTTP: GET / HTTP/1.1 e 200 OK leggibili
HTTPS: TLSv1.3, SNI example.com visibile, contenuto cifrato
Incapsulamento
bash
ping -c 4 -s 56 192.168.50.102
ping -c 4 -s 1000 192.168.50.102
Risultato ottenuto

text
-s 56: frame 98 byte
-s 1000: frame 1042 byte
14 (Ethernet) + 20 (IPv4) + 8 (ICMP) + dati.

Diagnosi a livelli
bash
ip route get 8.8.8.8
dig @192.0.2.1 +time=2 +tries=1 example.com
Risultato ottenuto

text
Rotta errata su eth0, corretta: poi ping, DNS e HTTPS (HTTP/2 200) funzionanti
dig verso 192.0.2.1: timed out, con ping 8.8.8.8 funzionante
Windows 7 come secondo osservatore
bash
ping -n 4 192.168.50.100
arp -a
Risultato ottenuto

text
4/4, TTL 64
192.168.50.100  08-00-27-29-fe-e5  dinamico
6.3 Interruzione di eth1 (test opzionale)
bash
sudo ip link set dev eth1 down
ping -c 2 8.8.8.8
sudo ip link set dev eth1 up
Risultato ottenuto

text
ping: connect: Network is unreachable (eth1 down)
Ripristinato eth1 up: ping 4/4 OK
Cattura Wireshark ICMP (Windows 7 ↔ Kali)
Filtro Wireshark: icmp

4 Echo Request da 192.168.50.104 a 192.168.50.100

4 Echo Reply da 192.168.50.100 a 192.168.50.104

File salvato: icmp_win7_kali.pcapng

Risultati ottenuti
Livello	Comando/Cattura	Osservazione
L1-L2	ip link, tcpdump -e arp	Interfacce UP, MAC visibili
L3	ip route get, ping, tcpdump -v icmp	Rotte e TTL corretti
L4	ss -tuln, nmap -sS	Porte 22/80/3306 aperte
L5-L7	curl -v http/https	HTTP in chiaro, TLSv1.3 su HTTPS
Incapsulamento	ping -s 56/1000	Frame 98 / 1042 byte
Diagnosi	dig @192.0.2.1	Timeout solo per il DNS di test
Conclusioni
HTTPS protegge il contenuto, non tutti i metadati.

Un servizio che non risponde non significa che tutta la rete sia guasta.

Diagnosticare partendo dal basso (L1 → L7) isola subito il livello del guasto.
