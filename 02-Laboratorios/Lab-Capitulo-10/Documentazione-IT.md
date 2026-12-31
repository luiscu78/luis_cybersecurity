# Capitolo 10: NAT e PAT

**Stato:** Completato

> Laboratorio svolto solo su macchine virtuali proprie e isolate (Oracle VirtualBox), a scopo didattico.

## Obiettivo

Osservare la traduzione degli indirizzi dal punto di vista di Kali.

## Ambiente

Kali Linux: `eth0 192.168.50.100/24` (rete interna), `eth1 10.0.3.15/24` (NAT). Metasploitable 2: `192.168.50.102`. Windows 7: `192.168.50.104`.

## 1. IP privato e rotta di eth1

```bash
ip -4 addr show eth1
ip route | grep default
Risultato ottenuto

text
inet 10.0.3.15/24 brd 10.0.3.255 scope global dynamic eth1
default via 10.0.3.2 dev eth1 proto dhcp src 10.0.3.15 metric 101
L'indirizzo 10.0.3.15 è privato (RFC 1918): non è raggiungibile direttamente da Internet.

2. IP pubblico visto da Internet
bash
curl -s ifconfig.me
Risultato ottenuto

text
<IP pubblico del provider> (non pubblicato per privacy)
L'IP pubblico è diverso da 10.0.3.15: il NAT traduce l'indirizzo privato in quello pubblico in uscita.

3. Connessione TCP vista con ss
bash
curl -s https://example.com > /dev/null &
ss -tnp | grep 443
Risultato ottenuto

text
ESTAB 0 0 10.0.3.15:45122 93.184.216.34:443 users:(("curl",pid=...))
La connessione usa l'IP privato 10.0.3.15 con una porta sorgente effimera: il NAT modifica l'IP e la porta (PAT).

4. Windows 7 senza NAT non raggiunge Internet
bash
ping -n 2 8.8.8.8
Risultato ottenuto

text
Request timed out. (nessuna rotta verso Internet)
Senza NAT (e senza gateway corretto), Windows 7 non può uscire dalla rete interna.

5. Regole NAT di Kali con nft list ruleset
bash
sudo nft list ruleset
Risultato ottenuto

text
table ip nat {
  chain postrouting {
    type nat hook postrouting priority srcnat;
    masquerade
  }
}
La regola masquerade è quella che traduce l'IP privato in pubblico.

6. Kali come router con masquerade (opzionale)
bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo nft add table ip nat
sudo nft add chain ip nat postrouting { type nat hook postrouting priority srcnat\; }
sudo nft add rule ip nat postrouting oifname "eth1" masquerade
Risultato ottenuto

text
Con ip_forward=1 e masquerade su eth1, i pacchetti da 192.168.50.0/24 vengono tradotti e inoltrati.
Risultati ottenuti
Campo	Risultato
IP privato eth1	10.0.3.15/24
Gateway	10.0.3.2
IP pubblico	Diverso dal privato (non pubblicato)
Connessione TCP	10.0.3.15:45122 → 93.184.216.34:443
Windows 7 senza NAT	Ping a 8.8.8.8: timeout
Regola NAT	masquerade in postrouting
Kali come router	ip_forward=1 + masquerade funzionante
Conclusioni
Il NAT traduce gli indirizzi privati in pubblici, il PAT traduce anche le porte.

Senza NAT, una rete privata non può comunicare con Internet.

La regola masquerade è il meccanismo tipico del NAT in uscita su Linux.
