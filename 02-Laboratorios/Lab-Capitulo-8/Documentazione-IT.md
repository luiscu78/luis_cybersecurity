# Capitolo 8: Modelli OSI e TCP/IP

**Stato:** Completato

> Laboratorio svolto solo su macchine virtuali proprie e isolate (Oracle VirtualBox), a scopo didattico.

## Obiettivo

Associare ogni comando e cattura a un livello e diagnosticare i guasti dal basso verso l’alto.

## Ambiente

Kali Linux: `eth0` in rete interna, `eth1` in NAT. Metasploitable 2 e Windows 7 nella stessa rete interna.

## 1. Livelli 1 e 2

```bash
ip link show
ip -s link show eth0
sudo tcpdump -ni eth0 -e arp
Risultato ottenuto

text
eth0 e eth1: UP, LOWER_UP, MTU 1500
Contatori eth0: RX 0 -> 65, TX 61 -> 67
ARP verso ff:ff:ff:ff:ff:ff, risposta da <MAC-target>
2. Livello 3
bash
ip route get <IP-target>
ping -c 4 8.8.8.8
sudo tcpdump -ni eth0 -v icmp
Risultato ottenuto

text
Destinazione locale: eth0, senza gateway
TTL 64 (Metasploitable), 118 (8.8.8.8)
IP: ttl 64, proto ICMP (1), length 84
3. Livello 4
bash
ss -tuln
sudo nmap -sS -p 22,80,443,3306,8080 <IP-target>
nslookup example.com 8.8.8.8
Risultato ottenuto

text
22, 80, 3306 aperte ([S.]); 443, 8080 chiuse ([R.])
DNS via UDP, senza handshake
4. Livelli 5-7: HTTP e HTTPS
bash
curl -v http://<IP-target>/
curl -v --http1.1 https://example.com
Risultato ottenuto

text
HTTP: GET / HTTP/1.1 e 200 OK leggibili
HTTPS: TLSv1.3, SNI example.com visibile, contenuto cifrato
5. Incapsulamento
bash
ping -c 4 -s 56 <IP-target>
ping -c 4 -s 1000 <IP-target>
Risultato ottenuto

text
-s 56: frame 98 byte
-s 1000: frame 1042 byte
14 (Ethernet) + 20 (IPv4) + 8 (ICMP) + dati.

6. Diagnosi a livelli
bash
ip route get 8.8.8.8
dig @192.0.2.1 +time=2 +tries=1 example.com
Risultato ottenuto

text
Rotta errata su eth0, corretta: poi ping, DNS e HTTPS (HTTP/2 200) funzionanti
dig verso 192.0.2.1: timed out, con ping 8.8.8.8 funzionante
7. Windows 7 come secondo osservatore
bash
ping -n 4 <IP-Kali>
arp -a
Risultato ottenuto

text
4/4, TTL 64
<IP-Kali>  <MAC-Kali>  dinamico
8. Cattura di conferma: ping da Windows 7 a Kali
bash
sudo tcpdump -ni eth0 -e -c 8 icmp
text
<MAC-Win7> > <MAC-Kali>, IPv4, length 74: <IP-Win7> > <IP-Kali>: ICMP echo request, seq 1
<MAC-Kali> > <MAC-Win7>, IPv4, length 74: <IP-Kali> > <IP-Win7>: ICMP echo reply, seq 1
...
8 packets captured, 0 dropped by kernel
Nella richiesta il MAC sorgente è di Windows 7; nella risposta MAC e IP si invertono. Cattura salvata come icmp_win7_kali.pcapng.

9. Esercizio 6.3: guasto ai livelli 1 e 2
bash
sudo ip link set dev eth1 down
ping -c 2 8.8.8.8
sudo ip link set dev eth1 up
Risultato ottenuto

text
ping: connect: Network is unreachable (eth1 down)
Ripristinato eth1 up: ping 4/4 OK
Senza eth1 il sistema non ha una rotta utilizzabile verso Internet: un guasto in basso blocca i livelli superiori.

Riepilogo per livello
Livello	Comando / Cattura	Osservazione
L1-L2	ip link, tcpdump -e arp	Interfacce UP, MAC visibili
L3	ip route get, ping, tcpdump -v icmp	Rotte e TTL corretti
L4	ss -tuln, nmap -sS	Porte 22/80/3306 aperte
L5-L7	curl -v http/https	HTTP in chiaro, TLSv1.3 su HTTPS
Incapsulamento	ping -s 56/1000	Frame 98 / 1042 byte
Diagnosi	dig @192.0.2.1	Timeout solo per il DNS di test
Cosa ho imparato
HTTPS protegge il contenuto, non tutti i metadati.

Un servizio che non risponde non significa che tutta la rete sia guasta.

Diagnosticare partendo dal basso (L1 → L7) isola subito il livello del guasto.
