# Capitolo 11: Firewall e ACL con iptables

**Stato:** Completato

> Laboratorio svolto solo su macchine virtuali proprie e isolate (Oracle VirtualBox), a scopo didattico.

## Obiettivo

Permettere e bloccare connessioni con il firewall di Kali e verificarne l’effetto.

## Ambiente

Kali Linux: `eth0 192.168.50.100/24` (rete interna), `eth1 10.0.3.15/24` (NAT). Metasploitable 2: `192.168.50.102`. Windows 7: `192.168.50.104`.

## 1. Stato iniziale

```bash
sudo iptables -L -n -v --line-numbers
sudo nft list ruleset
Risultato ottenuto

text
INPUT, FORWARD, OUTPUT: policy ACCEPT, nessuna regola
nft: nessuna regola
2. Backup
bash
sudo iptables-save | sudo tee /root/firewall-cap11-backup.rules > /dev/null
Risultato ottenuto

text
File creato, 0 byte
Il file è vuoto: non va considerato un backup ripristinabile.

3. Servizio di prova
bash
python3 -m http.server 8080 --bind 192.168.50.100
Risultato ottenuto

text
La pagina si apre da Windows 7
4. Blocco di Windows 7
bash
sudo iptables -I INPUT 1 -p tcp -s 192.168.50.104 --dport 8080 -j DROP
sudo iptables -L INPUT -n -v --line-numbers
Risultato ottenuto

text
Prima: 0 pacchetti
Dopo: 5 pacchetti, 256 byte (DROP)
Windows 7 non visualizza più la pagina
5. DROP contro REJECT
bash
sudo iptables -R INPUT 1 -p tcp -s 192.168.50.104 --dport 8080 -j REJECT --reject-with tcp-reset
sudo tcpdump -ni eth0 'host 192.168.50.104 and port 8080'
Risultato ottenuto

text
Con DROP: nessuna risposta (timeout)
Con REJECT: il client riceve subito RST (connection refused)
6. Ordine delle regole
bash
sudo iptables -I INPUT 1 -p tcp --dport 8080 -j ACCEPT
sudo iptables -I INPUT 1 -p tcp -s 192.168.50.104 --dport 8080 -j DROP
Risultato ottenuto

text
La regola ACCEPT (posizione 1) vince sulla DROP (posizione 2): iptables applica la prima regola che corrisponde.
7. Regole per sottorete, multiport e LOG
bash
sudo iptables -A INPUT -p tcp -s 192.168.50.0/24 --dport 22 -j ACCEPT
sudo iptables -A INPUT -p tcp -m multiport --dports 80,443 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 8080 -j LOG --log-prefix "PORT8080: "
Risultato ottenuto

text
Sottorete 192.168.50.0/24 autorizzata su SSH
Porte 80 e 443 accettate con una sola regola
I pacchetti verso 8080 vengono registrati nei log
8. Firewall con stato e politica DROP
bash
sudo iptables -P INPUT DROP
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT
Risultato ottenuto

text
Solo le connessioni già stabilite e il loopback sono accettati; il resto viene scartato.
9. Filtro in uscita
bash
sudo iptables -A OUTPUT -p tcp --dport 25 -j DROP
Risultato ottenuto

text
Il traffico SMTP in uscita viene bloccato.
10. Kali come firewall di rete (FORWARD e NAT)
bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -A FORWARD -i eth0 -o eth1 -j ACCEPT
sudo iptables -t nat -A POSTROUTING -o eth1 -j MASQUERADE
Risultato ottenuto

text
I pacchetti dalla rete interna vengono inoltrati e tradotti verso Internet.
11. Ripristino finale
bash
sudo iptables -F
sudo iptables -P INPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -P OUTPUT ACCEPT
Risultato ottenuto

text
Firewall riportato allo stato iniziale (policy ACCEPT, nessuna regola).
Risultati ottenuti
Regola	Comando	Effetto
Blocco Windows 7	-s 192.168.50.104 --dport 8080 -j DROP	5 pacchetti scartati
DROP vs REJECT	-j REJECT --reject-with tcp-reset	RST immediato al client
Ordine	-I INPUT 1 ... ACCEPT	La prima regola vince
Sottorete	-s 192.168.50.0/24 --dport 22	SSH consentito
Multiport	-m multiport --dports 80,443	Due porte in una regola
LOG	-j LOG --log-prefix	Traffico registrato
Stato	-m conntrack --ctstate ESTABLISHED,RELATED	Solo connessioni attive
NAT	-t nat -A POSTROUTING -j MASQUERADE	Inoltro e traduzione
Ripristino	iptables -F	Stato iniziale
Conclusioni
DROP scarta in silenzio; i contatori provano che la regola agisce.

L'ordine delle regole è decisivo: iptables applica la prima che corrisponde.

Un firewall con stato e policy DROP è la base per una configurazione sicura.

Il ripristino finale è essenziale per non lasciare il sistema bloccato.
