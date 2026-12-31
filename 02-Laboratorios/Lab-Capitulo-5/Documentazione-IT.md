# Capitolo 5: DNS

**Stato:** Completato

> Laboratorio svolto solo su macchine virtuali proprie e isolate (Oracle VirtualBox), a scopo didattico.

## Obiettivo

Capire come un nome di dominio diventa un indirizzo IP e osservare una query DNS reale.

## Ambiente

Kali Linux: `eth0 192.168.50.100/24` (rete interna), `eth1 10.0.3.15/24` (NAT). Metasploitable 2: `192.168.50.102`. Windows 7: `192.168.50.104`.

## 1. Server DNS e rotte

```bash
cat /etc/resolv.conf
ip route
Risultato ottenuto

text
nameserver 8.8.8.8 (e altri resolver)
default via 192.168.50.1 dev eth0 metric 100
default via 10.0.3.2 dev eth1 metric 101
Il server DNS non coincide con il gateway: hanno funzioni diverse.

2. Diagnosi: DNS irraggiungibile
bash
dig example.com
ip route get 8.8.8.8
Risultato ottenuto

text
communications error to 8.8.8.8#53: host unreachable
8.8.8.8 via 192.168.50.1 dev eth0 src 192.168.50.100
La rotta preferita usciva dalla rete interna, senza accesso a Internet.

3. Correzione temporanea
bash
sudo ip route del default via 192.168.50.1 dev eth0
ping -c 3 8.8.8.8
dig example.com
Risultato ottenuto

text
3 packets transmitted, 3 received, 0% packet loss
example.com. 300 IN A 172.66.147.243
example.com. 300 IN A 104.20.23.154
4. Confronto tra resolver
bash
dig @8.8.8.8 example.com
dig @1.1.1.1 example.com
Risultato ottenuto

text
8.8.8.8: stessi due IP, TTL 300
1.1.1.1: stessi due IP, TTL 292
5. La query sul cavo
bash
sudo tcpdump -ni eth1 udp port 53
Risultato ottenuto

text
10.0.3.15.39048 > 8.8.8.8.53: A? example.com.
8.8.8.8.53 > 10.0.3.15.39048: 2/0/1 A 104.20.23.154, A 172.66.147.243
DNS usa UDP, porta 53, con una porta sorgente temporanea.

6. Record MX, NS e PTR
bash
dig example.com MX
dig example.com NS
dig -x 8.8.8.8
Risultato ottenuto

text
MX: 0 .  (il dominio non riceve posta)
NS: elliott.ns.cloudflare.com, hera.ns.cloudflare.com
PTR: dns.google.
Risultati ottenuti
Campo	Risultato
Resolver configurati	8.8.8.8 e altri
Problema iniziale	8.8.8.8 non raggiungibile via eth0
Correzione	Rotta default rimossa da eth0, uscita via eth1
Risoluzione example.com	172.66.147.243, 104.20.23.154
TTL	300 / 292 secondi
Record osservati	A, MX, NS, PTR
Protocollo DNS	UDP porta 53
Conclusioni
DNS e routing sono cose diverse ma dipendenti.

A, MX, NS e PTR rispondono a domande diverse.
