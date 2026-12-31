# Capitolo 7: Protocolli fondamentali

**Stato:** Completato

> Laboratorio svolto solo su macchine virtuali proprie e isolate (Oracle VirtualBox), a scopo didattico.

## Obiettivo

Riconoscere nel traffico reale il protocollo e il problema che risolve.

## Ambiente

Kali Linux: `eth0 192.168.50.100/24` (rete interna), `eth1 10.0.3.15/24` (NAT). Metasploitable 2: `192.168.50.102`. Windows 7: `192.168.50.104`.

## 1. ICMP con Wireshark

```bash
ping -c 4 192.168.50.102
Risultato ottenuto

text
4 Echo Request e 4 Echo Reply, 98 byte, TTL 64
Frame 58: Type 8, Code 0, checksum corretto, id 0x0006, seq 1
2. ARP con Wireshark
bash
sudo ip neigh flush 192.168.50.102 dev eth0
ping -c 4 192.168.50.102
Risultato ottenuto

text
Who has 192.168.50.102? Tell 192.168.50.100
192.168.50.102 is at 08:00:27:fa:99:65
Richiesta in broadcast, risposta in unicast.

3. DNS
bash
nslookup example.com
sudo tcpdump -ni eth1 'udp port 53'
Risultato ottenuto

text
10.0.3.15.33150 > 8.8.8.8.53: A? example.com.
10.0.3.15.35111 > 8.8.8.8.53: AAAA? example.com.
A: 104.20.23.154, 172.66.147.243
Prima è stato necessario correggere la rotta predefinita.

4. HTTP e HTTPS
bash
curl -I http://127.0.0.1:8080
curl -I https://example.com
text
HTTP/1.0 200 OK   Server: SimpleHTTP/0.6 Python/3.13.7
HTTP/2 200        server: cloudflare   cf-cache-status: HIT
Problema risolto durante il test HTTPS
Il primo tentativo ha dato curl: (6) Could not resolve host: example.com. ip route get 8.8.8.8 mostrava l’uscita da eth0 verso 192.168.50.1. Dopo sudo ip route del default via 192.168.50.1 dev eth0 il traffico è uscito da eth1 (10.0.3.2) e HTTPS ha funzionato.

5. SSH e identificazione dei servizi
bash
sudo systemctl start ssh
ss -tln | grep :22
ssh -V
nmap -sV -p 22,8080 127.0.0.1
sudo systemctl stop ssh
text
OpenSSH_10.0p2 Debian-8
22/tcp   open  ssh   OpenSSH 10.0p2 Debian 8 (protocol 2.0)
8080/tcp open  http  SimpleHTTPServer 0.6 (Python 3.13.7)
6. La scansione vista dal server
Nel log del server Python, durante nmap -sV:

text
"POST /sdk HTTP/1.1" 501
"GET /nmaplowercheck1798703872 HTTP/1.1" 404
"GET /HNAP1 HTTP/1.1" 404
"GET /evox/about HTTP/1.1" 404
Il rilevamento delle versioni lascia tracce riconoscibili nei log. Inoltre l’intestazione Server rivela programma e versione.

Risultati ottenuti
Protocollo	Comando principale	Risultato osservato
ICMP	ping -c 4	4 Echo Request / 4 Echo Reply
ARP	ip neigh flush + ping	Who-has (broadcast) / is-at (unicast)
DNS	nslookup + tcpdump	Query A e AAAA su UDP 53
HTTP/HTTPS	curl -I	200 OK locale / HTTP/2 Cloudflare
SSH	ss -tln + ssh -V	OpenSSH 10.0p2 su porta 22
nmap	nmap -sV	Rilevazione versioni con tracce nei log
Conclusioni
ICMP e ARP non usano porte.

Si cattura sull’interfaccia da cui esce davvero il traffico.

La scansione dei servizi lascia tracce riconoscibili: fondamentale per il rilevamento.
