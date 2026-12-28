# Capitolo 1: che cos'è una rete e come si collegano i dispositivi

**Reti per la Cybersecurity — Documentazione del laboratorio**  
Autore: Luis Enrique Creach Destrade

## Obiettivo

Capire che cos'è una rete e osservare in un laboratorio reale mittente, destinatario, mezzo e protocollo.

## Competenze acquisite

- Una rete permette a due o più dispositivi di scambiarsi informazioni.
- Ogni comunicazione richiede mittente, destinatario, mezzo e protocollo.
- I dati vengono divisi in pacchetti con intestazione e payload.
- In base all'estensione si distinguono LAN, WAN e Internet.
- La triade CIA: riservatezza, integrità e disponibilità.

## Descrizione del laboratorio

**Ambiente:** Oracle VirtualBox con Kali Linux. Rete di laboratorio `192.168.50.0/24` (eth0) e rete NAT `10.0.3.0/24` (eth1). Nessun sistema è stato attaccato: solo osservazione.

### Esercizio 1: il mezzo

Con `ip link show` sono state identificate `lo` ed `eth0` (MAC `08:00:27:29:fe:e5`). In quel primo output `eth1` non compariva; in seguito `ip -br addr` ha mostrato `eth0` ed `eth1` in stato UP.

### Esercizio 2: mittente e destinatario

L'IP di Kali è `10.0.3.15` su eth1 e `192.168.50.100` su eth0. C'erano due rotte predefinite; come destinatario di prova è stato usato il gateway NAT `10.0.3.2`.

```text
default via 192.168.50.1 dev eth0 proto static metric 100
default via 10.0.3.2 dev eth1 proto dhcp src 10.0.3.15 metric 101

Esercizio 3: inviare pacchetti
Il ping verso 10.0.3.2 ha ricevuto 4 risposte su 4: comunicazione in entrambe le direzioni.

Esercizio 4: osservare i pacchetti
tcpdump ha catturato 4 richieste (echo request) e 4 risposte (echo reply), 0 pacchetti scartati dal kernel. Si riferisce a una seconda esecuzione del ping. Prime righe:

text
12:20:40.741719 IP 10.0.3.15 > 10.0.3.2: ICMP echo request, id 2, seq 1, length 64
12:20:40.742328 IP 10.0.3.2 > 10.0.3.15: ICMP echo reply, id 2, seq 1, length 64
Esercizio 5: confrontare le destinazioni
La rotta preferita (metric 100) usciva da eth0 verso 192.168.50.1, un gateway che non aveva risposto nel laboratorio del capitolo 6. La rotta è stata rimossa temporaneamente e 8.8.8.8 è uscito da eth1:

text
8.8.8.8 via 10.0.3.2 dev eth1 src 10.0.3.15
Comandi utilizzati
bash
ip link show
ip -br addr
ip route | grep default
ping -c 4 10.0.3.2
sudo tcpdump -i eth1 -n -c 8 icmp
sudo ip route del default via 192.168.50.1 dev eth0
ip route get 8.8.8.8
ping -c 4 8.8.8.8
Risultati ottenuti
Campo	Risultato
Interfacce attive	eth0 ed eth1 (test su eth1)
IP di Kali (mittente)	10.0.3.15 (eth1); 192.168.50.100 (eth0)
Gateway (destinatario)	10.0.3.2
Ping al gateway (inv/ric/persi)	4 / 4 / 0
Tempo medio verso il gateway	0,757 ms
Ping a 8.8.8.8 (inv/ric/persi)	4 / 4 / 0
Tempo medio verso 8.8.8.8	35,384 ms
Osservato in tcpdump	4 echo request e 4 echo reply
Attività aggiuntiva
È stata verificata la cache ARP: 192.168.50.104 dev eth0 lladdr 08:00:27:67:e3:e8 REACHABLE (Windows 7). ARP viene approfondito nel capitolo 3.

Conclusioni
Il ping ha dimostrato la presenza di mittente, destinatario, mezzo e un protocollo comune (ICMP).

Una rotta configurata non dimostra che il gateway esista.

La risposta del gateway non prova l'accesso a Internet; è stato verificato con 8.8.8.8.

Sapere quali dispositivi esistono e quali conversazioni hanno è il punto di partenza per rilevare intercettazioni, alterazioni o blocchi.

Verifica
Perché 8.8.8.8 impiega molto più tempo del gateway?
Perché il pacchetto esce dal computer e attraversa il router e altre reti, all'andata e al ritorno. Il gateway è virtuale ed è all'interno del computer stesso.
