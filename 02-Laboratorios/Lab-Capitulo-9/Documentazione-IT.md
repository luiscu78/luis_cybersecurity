# Capitolo 9: Indirizzamento IPv4 e subnetting

**Stato:** Completato

> Laboratorio svolto solo su macchine virtuali proprie e isolate (Oracle VirtualBox), a scopo didattico.

## Obiettivo

Calcolare le sottoreti e verificarle con gli strumenti di Kali.

## Ambiente

Kali Linux: `eth0 192.168.50.100/24` (rete interna), `eth1 10.0.3.15/24` (NAT). Metasploitable 2: `192.168.50.102`. Windows 7: `192.168.50.104`.

## 1. Configurazione reale

```bash
ip -4 addr
ip route
Risultato ottenuto

text
lo 127.0.0.1/8
eth0 192.168.50.100/24 (statico)
eth1 10.0.3.15/24 (dynamic)
In una seconda verifica: due rotte predefinite (metriche 100 e 101)
Un gateway valido per la subnet può comunque non esistere.

2. ipcalc
bash
ipcalc 192.168.50.100/24
ipcalc 192.168.50.100/25
ipcalc 192.168.50.100/26
ipcalc 192.168.50.100/27
Risultato ottenuto

text
/24  rete .0   host .1-.254   broadcast .255  254 host
/25  rete .0   host .1-.126   broadcast .127  126 host
/26  rete .64  host .65-.126  broadcast .127  62 host
/27  rete .96  host .97-.126  broadcast .127  30 host
3. Stessa sottorete?
bash
ipcalc 192.168.50.100/25
ipcalc 192.168.50.200/25
Risultato ottenuto

text
.100 -> 192.168.50.0/25
.200 -> 192.168.50.128/25
Sottoreti diverse: servirebbe un router.

4. Esercizi di subnetting
4.1 ipcalc 192.168.50.130/26
text
Network:   192.168.50.128/26
Hosts:     192.168.50.129 - 192.168.50.190
Broadcast: 192.168.50.191
Hosts net: 62
4.2 ipcalc 192.168.50.0/24 /26
text
Sottoreti /26:
192.168.50.0/26    (.1 - .62)
192.168.50.64/26   (.65 - .126)
192.168.50.128/26  (.129 - .190)
192.168.50.192/26  (.193 - .254)
4.3 nmap -sL -n 192.168.50.96/27
text
Nmap scan report for 192.168.50.96
Nmap scan report for 192.168.50.97
...
Nmap scan report for 192.168.50.126
(30 indirizzi totali nella lista)
4.4 ip route get 172.16.5.10
text
172.16.5.10 via 10.0.3.2 dev eth1 src 10.0.3.15
La rotta predefinita con metrica minore (eth0) è stata usata per il calcolo.

4.5 ipconfig su Windows 7 (opzionale)
text
IPv4: 192.168.50.104
Subnet: 255.255.255.0
Gateway: (vuoto)
Risultati ottenuti
Caso	Comando	Risultato
Rete /24	ipcalc 192.168.50.100/24	254 host
Rete /25	ipcalc ... /25	126 host, rete .0
Rete /26	ipcalc ... /26	62 host, rete .64
Rete /27	ipcalc ... /27	30 host, rete .96
Confronto /25	.100 vs .200	Sottoreti diverse
Esercizio 4.1	ipcalc 192.168.50.130/26	Rete .128/26
Esercizio 4.2	/24 diviso in /26	4 sottoreti
Esercizio 4.3	nmap -sL -n	30 IP
Esercizio 4.4	ip route get	Uscita via eth1
Conclusioni
La maschera determina la rete: non bastano sempre i primi tre blocchi.

La divisione in sottoreti riduce i broadcast e migliora la gestione della rete.
