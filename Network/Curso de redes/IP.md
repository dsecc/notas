# IPV4
IP publica es basciamente un numero dentro del `0.0.0.0` a `255.255.255.255`, lo que da almenos `4 mil millones` de posibles convinaciones. y son las direcciones que usan las computadoras para saber a donde conectarse.

# WAN Wide Area Network - IP Publica
Es la conexion globall entre redes ip externas. es decir, donde todas chocan. en este caso podria ser `la calle / el mundo`

# LAN Local Area Network - IP Privada
Es la conexion local o interna por detras de un router. suele estar a partir del rango `192.168.0.1` el cual es el router siempre y luego el resto de equipos variando en el ultimo octeto las cuales son llamadas IPs privadas

![[Pasted image 20260701013733.png]]

# NAT Network Address Translation
Es en simples palabras el proceso de traduccion que emplea el router en el momento de recibir un paquete d euna ip LAN, y enviarselo a una ip publica con nuestra propia ip publica como remitente para luego al recibir, hacer el camino inverso y enviarle lo que llego desde afuera hacia el dispositivo de adentro que lo haya pedido.
![[Pasted image 20260701015226.png]]
# El Viaje de un Paquete
Nosotros estamos operando dentro de nuestra propia red local, es decir, nuestra **LAN**. En este entorno privado, la puerta de enlace es el router, que tiene asignada la IP privada `192.168.1.1`. Conectados a él, tenemos otros dispositivos de la red: la computadora, identificada con la IP `192.168.1.10`, y el celular, con la `192.168.1.11`.

El proceso de comunicación hacia el exterior funciona de la siguiente manera:

1. **La Petición Original:** Cuando desde la computadora (`192.168.1.10`) queremos consultar algo en Google, la máquina genera un paquete de datos. Este paquete viaja con destino a una IP externa y pública (por ejemplo, la de Google: `67.23.210.4`).
    
2. **El Salto por el Router (NAT):** Para que ese paquete pueda viajar por el Internet público, primero tiene que pasar por el router. Como las IPs privadas no son enrutables en internet, el router hace la magia: **reemplaza la IP privada de la computadora por su propia IP pública** (la que le da el proveedor de internet) y despacha el paquete hacia Google.
    
3. **El Registro en la Tabla:** Al hacer este cambio, el router no lo hace a ciegas. Guarda una anotación interna en su tabla de traducciones (tabla NAT), donde registra que la petición a esa IP externa fue iniciada originalmente por la computadora (`192.168.1.10`) a través de un puerto específico.
    
4. **La Respuesta de Google:** Google recibe el paquete, procesa la consulta y genera una respuesta orientada de vuelta hacia la IP pública de nuestro router.
    
5. **El Retorno a la LAN:** Cuando el paquete de respuesta golpea la interfaz externa del router, este revisa su "anotador" interno. Al consultar la tabla, el router identifica inmediatamente que esa respuesta de Google corresponde a la solicitud que había hecho la computadora. Acto seguido, cambia el destino final a la IP `192.168.1.10` y le entrega el paquete a la máquina que originó todo.

# GATEWAY
La puerta de enlaze es basicamente el dispositivo que permite el acceso a la **WAN** mediante la ip publica, es quien posee dicha IP publica, por eso al momento de conectar una computadora con su puerta de enlaze, se pone una IP privada que suele ser  `192.168.0.1` pero podria ser otra si el dispositivo tiene efectivamente otra.
![[Pasted image 20260701015533.png]]

# IPV6
Se crearon por las limitaciones de las IPV4 en cuestion de sus 4 mil millones, por lo que ahora son extremadamente muchas que ya no volveremos a tener problemas. Basicamente hay tantas que ya no es necesario hacer **NAT** y todos pasarian por el router solamente para legar a la wan con su propia ip publica
