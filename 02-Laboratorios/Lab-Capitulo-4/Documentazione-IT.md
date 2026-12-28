Capitolo 4: TCP, UDP e porte

Reti per la Cybersecurity. Documentazione del laboratorio. Autore: Luis Enrique Creach Destrade.

Obiettivo

Capire a quale programma arrivano i dati, come si stabilisce una connessione TCP e quali servizi offre un sistema.

Competenze acquisite

- L’IP identifica il dispositivo e la porta identifica il programma.
- TCP stabilisce la connessione con SYN, SYN-ACK e ACK; UDP non usa l’handshake.
- Una porta è aperta quando un programma è in ascolto; aperta non significa vulnerabile.
- 127.0.0.1 accetta solo connessioni locali; 0.0.0.0 o * ascoltano su tutte le interfacce.

Laboratorio

Ambiente proprio e isolato: Oracle VirtualBox con Kali Linux e Metasploitable 2 (192.168.50.102).

> Tutti i test sono stati eseguiti esclusivamente su macchine virtuali proprie, a scopo didattico.

Esercizio 1: stato iniziale

Due porte TCP in ascolto (3306 solo locale e 80); nessuna UDP.


tcp LISTEN 127.0.0.1:3306
tcp LISTEN *:80
```

Esercizio 2: avviare un servizio

Il server è in ascolto su 127.0.0.1, porta 8080.


LISTEN 0 5 127.0.0.1:8080 0.0.0.0:*


Esercizio 3: handshake TCP

Connessione completa: handshake, richiesta, risposta e chiusura.

```
127.0.0.1.40010 > 127.0.0.1.8080: Flags [S]
127.0.0.1.8080 > 127.0.0.1.40010: Flags [S.]
127.0.0.1.40010 > 127.0.0.1.8080: Flags [.]
... Flags [P.] HTTP: GET / HTTP/1.1
... Flags [P.] HTTP: HTTP/1.0 200 OK
... Flags [F.] / [F.] / [.]
```

### Esercizio 4: scansione della propria macchina

La porta 8080 passa da aperta a chiusa quando si ferma il server. La scansione ha causato un ConnectionResetError sul server: può lasciare tracce.

```text
server attivo:  22 closed, 80 open, 8080 open
server fermo:   22 closed, 80 open, 8080 closed
```

Esercizio 5: porta 22

La porta 22 compare e scompare con il servizio SSH.

```text
SSH attivo:   0.0.0.0:22 e [::]:22 LISTEN
SSH fermo:    (nessuna riga)
```

### Esercizio 6: scansione di Metasploitable 2

FTP, Telnet e HTTP non cifrano i dati; SSH sì. I nomi dei servizi sono assegnati da nmap in base al numero di porta.

```
21/tcp open ftp
22/tcp open ssh
23/tcp open telnet
80/tcp open http
MAC Address: 08:00:27:FA:99:65
```

## Comandi utilizzati

```bash
ss -tuln
python3 -m http.server 8080 --bind 127.0.0.1
ss -tln | grep 8080
sudo tcpdump -i lo -n 'tcp port 8080'
curl -s http://127.0.0.1:8080 > /dev/null
nmap -sT -p 22,80,8080 127.0.0.1
sudo systemctl start ssh
ss -tln | grep :22
sudo systemctl stop ssh
nmap -sT -p 21,22,23,80 192.168.50.102
```

## Risultati

| Campo | Risultato |
|---|---|
| Porte in ascolto prima | TCP 3306 (locale) e 80 |
| Con il server | si aggiunge 127.0.0.1:8080 |
| Flag dell’handshake | [S], [S.], [.] |
| 22 / 80 / 8080 | closed / open / open |
| Aperte su Metasploitable | 21, 22, 23, 80 |
| Senza cifratura | FTP, Telnet, HTTP |

## Conclusioni

- Sapere quali porte sono aperte è il primo passo per misurare la superficie di attacco.
- È bene spegnere i servizi inutilizzati e sostituire quelli non cifrati con alternative sicure.
