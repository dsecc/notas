## Address Resolution Protocol (ARP)

El ARP es un protocolo de red que traduce direcciones ip en direcciones mac.
Las redes NO se comunican por IP, se comunican por MAC
entonces la ARP traduci la IP a una MAC.

- Dirección IP: Identifica lógicamente un dispositivo en la red (ejemplo: 192.168.1.5)
- Dirección MAC: Identifica físicamente la tarjeta de red de un dispositivo (ejemplo: AA:BB:CC:DD:EE:FF)
- la computadora de origen guarda esta traduccion en una cache arp para no preguntar cada vez

| Propiedad           | ARP            |
| ------------------- | -------------- |
| Capa OSI            | 2 (Enlace)     |
| Usa IP              | ❌              |
| Usa MAC             | ✅              |
| Enrutable           | ❌              |
| Firewall lo bloquea | ❌ (casi nunca) |
| Scope               | LAN            |
Solo funciona en LAN

## Internet Control Message Protocol (ICMP)
Su funcion principal es monitorizar errores por ejemplo cuando un packete no llega a su destino y explica la razon: host unrecheable, closed port, time exceded. Ademas puede diagnosticar redes, conectividad y tiempo de respuesta entre dispositivos.

ICMP opera directamente sobre IP, no usa TCP ni UDP 
Ejemplo: cuando efectuas `ping google.com` la pc envia paquetes ICMP echo request y cuando google conteste con echo replay, vere que hay conectividad y el TTL (Time To Live)

|Propiedad|ICMP|
|---|---|
|Capa OSI|3 (Red)|
|Usa IP|✅|
|Usa MAC|❌|
|Enrutable|✅|
|Firewall lo bloquea|✅|
|Scope|LAN / WAN / Internet|

## SYN-ACK (three way handshake)

SYN: synchronize
ACK: Acknowledgment

Estos son el tipo de paquete o flags que se utiliza en las conexiones TCP para establecer una conexion entre dos dispositivos y su funcion es sincronizar los numeros de secuencia para que los datos lleguen en orden.

Three-way handshake
- **SYN:** El Cliente envía un paquete SYN.
    
    - _Mensaje:_ "Hola, ¿podemos hablar? Mi número de secuencia inicial es X".
    
- **SYN-ACK:** El Servidor responde con un paquete que combina ambas banderas.
    
    - _Mensaje:_ "Hola, recibí tu petición (ACK). Yo también estoy listo para hablar, mi número de secuencia es Y (SYN)".
    
- **ACK:** El Cliente responde por última vez.
    
    - _Mensaje:_ "Entendido, recibí tu número Y. ¡Empecemos a transferir datos!".

```bash
Cliente                Servidor
   | ---- SYN -------->  |
   | <--- SYN-ACK -----  |
   | ---- ACK -------->  |
   |  CONEXIÓN OK        |
```
