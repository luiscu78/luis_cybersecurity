Capitolo 3: switch, router e protocollo ARP

**Reti per la Cybersecurity — Documentazione del laboratorio**  
Autore: Luis Enrique Creach Destrade

Obiettivo

Capire come ogni IP della rete locale viene associato a un MAC tramite ARP.

Competenze acquisite

- L'hub ripete a tutti, lo switch consegna in base al MAC e il router collega le reti tramite IP.
- La richiesta ARP è in broadcast e la risposta in unicast.
- La tabella ARP conserva temporaneamente le associazioni IP–MAC.
- ARP non ha autenticazione e può essere falsificato (ARP poisoning).

Descrizione del laboratorio

**Ambiente:** Oracle VirtualBox con Kali Linux. Solo osservazione; nessun attacco eseguito.

Esercizio 1: leggere la tabella ARP

Compariva solo Windows 7:


192.168.50.104 dev eth0 lladdr 08:00:27:67:e3:e8 REACHABLE
Esercizio 2: identificare il gateway
C'erano due rotte predefinite e nessun gateway compariva nella tabella ARP dell'esercizio 1:

text
default via 192.168.50.1 dev eth0 proto static metric 102
default via 10.0.3.2 dev eth1 proto dhcp src 10.0.3.15 metric 103
Esercizio 3: catturare ARP
Eseguito su eth1 con il gateway 10.0.3.2 (il libro indica eth0), perché quel gateway risponde. Cattura e tabella risultante:


ARP, Request who-has 10.0.3.2 tell 10.0.3.15, length 28
ARP, Reply 10.0.3.2 is-at 52:54:00:12:35:02, length 46
10.0.3.2 dev eth1 lladdr 52:54:00:12:35:02 REACHABLE
192.168.50.104 dev eth0 lladdr 08:00:27:67:e3:e8 STALE
Esercizio 4: tabella sospetta (esempio didattico, non è un output reale)
Il router e il dispositivo .66 hanno lo stesso MAC: possibile ARP poisoning, in cui la vittima associa il MAC dell'attaccante all'IP del router. È un indizio da verificare, non una prova.


192.168.1.1 02:aa:bb:cc:dd:ee
192.168.1.50 00:11:22:33:44:55
192.168.1.66 02:aa:bb:cc:dd:ee
Comandi utilizzati
bash
ip neigh show
ip route | grep default
sudo tcpdump -i eth1 -n arp
sudo ip neigh flush dev eth1
ping -c 1 10.0.3.2
ip neigh show
Risultati ottenuti
Campo	Risultato
Voci iniziali	192.168.50.104 (08:00:27:67:e3:e8)
IP e MAC del gateway	10.0.3.2 / 52:54:00:12:35:02
Messaggio who-has	who-has 10.0.3.2 tell 10.0.3.15 (broadcast)
Messaggio is-at	10.0.3.2 is-at 52:54:00:12:35:02 (unicast)
Esercizio 4	MAC ripetuto tra il router e .66
Conclusioni
ARP è il ponte tra indirizzi IP e MAC nella rete locale.

Controllare la tabella ARP aiuta a rilevare lo spoofing.
