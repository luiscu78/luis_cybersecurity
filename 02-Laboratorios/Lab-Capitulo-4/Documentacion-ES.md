# Capítulo 4: TCP, UDP y puertos

**Redes para Ciberseguridad — Documentación del laboratorio**  
Autor: Luis Enrique Creach Destrade

## Objetivo

Ver a qué programa llegan los datos, cómo se establece una conexión TCP y qué servicios ofrece un equipo.

## Conocimientos adquiridos

- La IP identifica el equipo y el puerto identifica el programa.
- TCP establece la conexión con SYN, SYN-ACK y ACK; UDP no usa saludo.
- Un puerto está abierto cuando un programa escucha en él; abierto no significa vulnerable.
- 127.0.0.1 solo admite conexiones locales; 0.0.0.0 o * escuchan en todas las tarjetas.

## Explicación del laboratorio

**Entorno propio y aislado:** Oracle VirtualBox con Kali Linux y Metasploitable 2 (`192.168.50.102`).

### Ejercicio 1: estado inicial

Dos puertos TCP en escucha (3306 solo local y 80); ningún UDP.

```text
tcp LISTEN 127.0.0.1:3306
tcp LISTEN *:80
Ejercicio 2: abrir un servicio
El servidor escucha en 127.0.0.1, puerto 8080.

text
LISTEN 0 5 127.0.0.1:8080 0.0.0.0:*
Ejercicio 3: saludo TCP
Conexión completa: saludo, petición, respuesta y cierre.

text
127.0.0.1.40010 > 127.0.0.1.8080: Flags [S]
127.0.0.1.8080 > 127.0.0.1.40010: Flags [S.]
127.0.0.1.40010 > 127.0.0.1.8080: Flags [.]
... Flags [P.] HTTP: GET / HTTP/1.1
... Flags [P.] HTTP: HTTP/1.0 200 OK
... Flags [F.] / [F.] / [.]
Ejercicio 4: escanear la propia máquina
El 8080 pasa de abierto a cerrado al detener el servidor. El escaneo provocó un ConnectionResetError en el servidor: puede dejar huella.

text
servidor activo: 22 closed, 80 open, 8080 open
servidor parado: 22 closed, 80 open, 8080 closed
Ejercicio 5: puerto 22
El puerto 22 aparece y desaparece con el servicio SSH.

text
SSH activo: 0.0.0.0:22 y [::]:22 LISTEN
SSH parado: (ninguna línea)
Ejercicio 6: escanear Metasploitable 2
FTP, Telnet y HTTP no cifran los datos; SSH sí. Los nombres de servicio los asigna nmap según el número de puerto.

text
21/tcp open ftp
22/tcp open ssh
23/tcp open telnet
80/tcp open http
MAC Address: 08:00:27:FA:99:65
Comandos utilizados
bash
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
Resultados obtenidos
Campo	Resultado
Puertos en escucha antes	TCP 3306 (local) y 80
Con el servidor	se añade 127.0.0.1:8080
Banderas del saludo	[S], [S.], [.]
22 / 80 / 8080	closed / open / open
Abiertos en Metasploitable	21, 22, 23, 80
Sin cifrar	FTP, Telnet, HTTP
Conclusiones
Saber qué puertos están abiertos es el primer paso para medir la superficie de ataque.

Conviene apagar los servicios que no se usan y sustituir los no cifrados por alternativas seguras.
