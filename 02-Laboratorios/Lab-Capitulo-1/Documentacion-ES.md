# Laboratorio Capítulo 1: ¿Qué es una red y cómo se conectan las cosas?

**Redes para Ciberseguridad — Documentación del laboratorio**  
Autor: Luis Enrique Creach Destrade

## Objetivo

Comprender qué es una red y observar en un laboratorio real el emisor, el receptor, el medio y el protocolo.

## Conocimientos adquiridos

- Una red permite que dos o más dispositivos intercambien información.
- Toda comunicación necesita emisor, receptor, medio y protocolo.
- Los datos se dividen en paquetes con cabecera y carga útil.
- Según su alcance se distinguen LAN, WAN e Internet.
- La tríada CIA: confidencialidad, integridad y disponibilidad.

## Explicación del laboratorio

**Entorno:** Oracle VirtualBox con Kali Linux. Red del laboratorio `192.168.50.0/24` (eth0) y red NAT `10.0.3.0/24` (eth1). No se atacó ningún sistema: solo se observó.

### Ejercicio 1: el medio

Con `ip link show` se identificaron `lo` y `eth0` (MAC `08:00:27:29:fe:e5`). En esa primera salida `eth1` no aparecía; después `ip -br addr` mostró `eth0` y `eth1` en estado UP.

### Ejercicio 2: emisor y receptor

La IP de Kali es `10.0.3.15` en eth1 y `192.168.50.100` en eth0. Había dos rutas por defecto; como receptor de prueba se usó el gateway NAT `10.0.3.2`.

```text
default via 192.168.50.1 dev eth0 proto static metric 100
default via 10.0.3.2 dev eth1 proto dhcp src 10.0.3.15 metric 101
