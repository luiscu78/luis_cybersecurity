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
