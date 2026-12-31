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
python3 -m http.server 8080 --bind 127.0.0.1
curl -I http://127.0.0.1:8080
curl -I https://example.com
Risultato ottenuto

text
HTTP/1.0 200 OK (server locale)
HTTP/2 200 (example.com via HTTPS)
5. SSH sulla porta 22
bash
sudo systemctl start ssh
ss -tln | grep :22
ssh -o BatchMode=yes user@127.0.0.1
Risultato ottenuto

text
LISTEN 0.0.0.0:22
Permission denied (publickey,password) -> servizio attivo e raggiungibile
6. Identificazione dei servizi con nmap
bash
nmap -sV -p 21,22,23,80 192.168.50.102
Risultato ottenuto

text
21/tcp open  ftp      vsftpd 2.3.4
22/tcp open  ssh      OpenSSH 4.7p1
23/tcp open  telnet   Linux telnetd
80/tcp open  http     Apache httpd 2.2.8
Risultati ottenuti
Protocollo	Comando principale	Risultato osservato
ICMP	ping -c 4	4 Echo Request / 4 Echo Reply
ARP	ip neigh flush + ping	Who-has (broadcast) / is-at (unicast)
DNS	nslookup + tcpdump	Query A e AAAA su UDP 53
HTTP/HTTPS	curl -I	200 OK locale / HTTPS remoto
SSH	ss -tln + ssh	Porta 22 in ascolto
nmap	nmap -sV	FTP, SSH, Telnet, HTTP con versione
Conclusioni
ICMP e ARP non usano porte.

Si cattura sull’interfaccia da cui esce davvero il traffico.

I protocolli non cifrati (FTP, Telnet, HTTP) espongono i dati in chiaro; SSH e HTTPS li proteggono.
