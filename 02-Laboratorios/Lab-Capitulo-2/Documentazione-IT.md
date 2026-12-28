 Capitolo 2: indirizzi IP e indirizzi MAC

**Reti per la Cybersecurity — Documentazione del laboratorio**  
Autore: Luis Enrique Creach Destrade

## Obiettivo

Riconoscere le due identità di un dispositivo in rete: MAC e IP.

## Competenze acquisite

- Il MAC identifica la scheda di rete e si usa nel collegamento locale (livello 2).
- L'IP colloca il dispositivo in una rete (livello 3).
- Con `/24` i primi tre blocchi sono la rete e l'ultimo l'host.
- L'IP privato non è quello visto da Internet: viene tradotto con il NAT.
- Il MAC può essere modificato via software.

## Descrizione del laboratorio

**Ambiente:** Oracle VirtualBox con Kali Linux. Tutti i test sono stati eseguiti sulla propria macchina virtuale.

### Esercizio 1: il MAC

Le prime tre coppie (`08:00:27`) corrispondono a VirtualBox.

```text
link/ether 08:00:27:29:fe:e5 brd ff:ff:ff:ff:ff:ff
Esercizio 2: l'IP e la sua rete
Rete 192.168.50.0, parte di rete 192.168.50, parte host 100.

text
inet 192.168.50.100/24 brd 192.168.50.255 scope global noprefixroute eth0
Esercizio 3: il gateway
Il gateway 10.0.3.2 è nella stessa rete di eth1 (10.0.3.15).

text
default via 10.0.3.2 dev eth1 proto dhcp src 10.0.3.15 metric 101
10.0.3.0/24 dev eth1 proto kernel scope link src 10.0.3.15 metric 101
192.168.50.0/24 dev eth0 proto kernel scope link src 192.168.50.100 metric 100
Esercizio 4: IP privato e pubblico
L'IP pubblico ottenuto è diverso da 10.0.3.15. Non viene pubblicato per privacy.

Esercizio 5: modificare il MAC
È stato impostato un MAC di prova e poi ripristinato l'originale:

text
link/ether 02:11:22:33:44:55 brd ff:ff:ff:ff:ff:ff permaddr 08:00:27:29:fe:e5
...
link/ether 08:00:27:29:fe:e5 brd ff:ff:ff:ff:ff:ff
Comandi utilizzati
bash
ip link show eth0
ip -4 addr show eth0
ip route
curl -s ifconfig.me ; echo
sudo ip link set dev eth0 down
sudo ip link set dev eth0 address 02:11:22:33:44:55
sudo ip link set dev eth0 up
ip link show eth0
sudo ip link set dev eth0 address 08:00:27:29:fe:e5
Risultati ottenuti
Campo	Risultato
MAC di Kali	08:00:27:29:fe:e5
Produttore	VirtualBox (08:00:27)
IP privato / prefisso	192.168.50.100 / 24
Gateway	10.0.3.2 (eth1)
IP pubblico	Diverso da quello privato (non pubblicato)
Modifica del MAC	02:11:22:33:44:55, ripristinato
Conclusioni
Il MAC serve per la consegna locale, l'IP per orientare il percorso.

La differenza tra IP privato e pubblico mostra che c'è una traduzione (NAT).

Il filtro MAC è una difesa debole: va unito ad autenticazione e cifratura.
