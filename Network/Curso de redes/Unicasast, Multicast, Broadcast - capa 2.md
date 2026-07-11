# Unicast
Al enviar un paquete, tiene un unico destinatario, ejemplo, enviamos desde el pc1 de nuestra red al pc2 de nuestra red y su flow es asi: PC1 --> switch --> PC2 

**Ventajas:**

- Es el método más seguro y privado, ya que la comunicación es exclusiva entre el origen y el destino.
- Permite conexiones altamente confiables, soportando confirmación de recepción y corrección de errores (ideal para TCP).
- No genera "ruido" en la red; los equipos ajenos a la comunicación no gastan recursos procesando paquetes que no son para ellos.

**Desventajas:**

- Es extremadamente ineficiente para transmisiones masivas. Si tenés que enviar el mismo archivo a 500 equipos, el servidor tiene que crear y enviar 500 flujos de datos idénticos por separado.
- Colapsa rápidamente los recursos del emisor (CPU y ancho de banda) a medida que aumentan los destinatarios simultáneos.
# Broadcast
Al enviar un paquete, todos los dipositivos que esten en la red van a recibir ese paquete por inundacion, el switch replica la informacion hacia todos los equipos

Ejemplo DHCP: un PC se prende en la nueva red local, no sabe su ip por lo que la pregunta en broadcast, envia el paquete al switch y el switch envia ese paquete por inundacion a todos los dispositivos.

Basicamente el pc pregunta a quien le hago caso, quien el servidor dhcp, quien soy, que datos me pongo.
Todos los dispositivos reciben pero al no ser servidor DHCP lo desechann, todos excepto el router y el router responde especificamente a ese PC por que el ya sabe donde esta ubicado ya que al enviar el paquete, dice quien es que lo envia por lo que se lo envia mediante unicast a ese mismo pc que pregunto para configurarse con puerta de enlace, ip, etc.

**Ventajas:**

- Es fundamental y rapidísimo para tareas de descubrimiento en la red (como DHCP o ARP), ya que permite encontrar servicios sin necesidad de saber quién los provee ni qué IP tienen.
- Garantiza que la información alcance a absolutamente todos los nodos vivos de ese segmento de red sin necesidad de administrar listas de destinatarios.

**Desventajas:**

- Es terriblemente ruidoso. Obliga a las tarjetas de red y a los procesadores de todos los dispositivos a interrumpir lo que están haciendo para leer el paquete, gastando energía y recursos inútilmente.
- Representa un riesgo de seguridad de capa 2, ya que cualquier equipo conectado al switch puede "escuchar" la solicitud.
- No escala. Si la red es muy grande, genera congestión masiva (tormentas de broadcast). Por esto, los routers bloquean este tráfico y obligan a segmentar con VLANs.
# Multicast
Dispositivos "subscritos" a una especie de lista de difuncion o de inundacion. los dispositivos elijen si subscribirse o no.

**Ventajas:**

- Optimiza al máximo el ancho de banda para comunicaciones de uno a muchos (como IPTV o streaming corporativo). El emisor lanza un solo flujo de datos y son los switches/routers los que lo duplican.
- Es mucho más eficiente y limpio que el broadcast, ya que la información solo llega a los equipos que se suscribieron explícitamente al grupo, dejando tranquilos a los demás.
- Reduce drásticamente la carga de procesamiento en el servidor emisor.

**Desventajas:**

- Es complejo de implementar y administrar. Requiere que la electrónica de red (switches y routers) soporte y tenga bien configurados protocolos específicos como IGMP.
- No funciona de forma nativa a través de la internet pública, limitando su uso principalmente a redes locales corporativas, de proveedores de internet o entornos controlados.
- Al usarse generalmente sobre UDP, carece de mecanismos integrados para confirmar que los paquetes llegaron correctamente, lo que puede resultar en pérdida de datos si la red está saturada.

# Lan divida en broadcast VLAN

Broadcast comun
![[Pasted image 20260706191612.png]]

Broadcast LAN dividida fisica
![[Pasted image 20260706191521.png]]

Broadcast divida VLAN
![[Pasted image 20260706191703.png]]


# Analisis de una captura wireshark
![[Pasted image 20260706191201.png]]
Linea 181

**Qué es ese "Source" (Synology_15:43:fa)** Ese texto no es el modelo del equipo, sino una traducción inteligente que hace Wireshark de su **Dirección MAC** (la dirección física y única de fábrica de su tarjeta de red).

Las direcciones MAC son largas (tienen el formato 00:11:22:33:44:55), pero la primera mitad de esa dirección siempre identifica al fabricante a nivel mundial. Wireshark agarra esa primera mitad, busca en su base de datos, ve que pertenece a la empresa Synology, y te pone el nombre directamente para que te sea más fácil identificar al equipo. El pedacito `15:43:fa` es simplemente el final de la dirección MAC, la parte que identifica a ese equipo en particular.

**Por qué muestra la MAC y no la IP en el origen** Aquí entra en juego cómo funciona el protocolo **ARP** (lo que ves en la columna _Protocol_). El trabajo de ARP es conectar el mundo físico (las direcciones MAC) con el mundo lógico (las direcciones IP).

Cuando el Synology quiere hablar con la IP `.51`, se encuentra con un problema: en una red local, la información viaja de una tarjeta de red a otra usando las direcciones MAC, no las IPs. Como el Synology no conoce cuál es la MAC del equipo `.51`, manda este paquete que viaja exclusivamente a nivel físico.

Por eso, el remitente (Source) es su tarjeta de red física (la MAC del Synology) y el destino es la dirección de Broadcast (un grito a todas las tarjetas de red de tu casa). Las direcciones IP no son las protagonistas del envío, sino que van escritas "adentro" del mensaje.

**Qué está preguntando exactamente** Si leemos la columna _Info_, el mensaje se traduce literalmente así:

_"¡Hola a todos! Necesito hablar con la IP 192.168.100.51 pero no sé cuál es su dirección física (MAC). Quien sea que tenga esa IP, por favor respóndame dándome su MAC. Atentamente, yo, que tengo la IP 192.168.100.62"._

El proceso completo, paso a paso, funciona como una conversación fluida:

1. **El grito (Broadcast):** El Synology pregunta a todos: _"¿Quién tiene la IP .51?"_.
2. **La respuesta (Unicast):** El equipo dueño de esa IP escucha el grito y le responde directamente (en privado) al Synology: _"Yo soy la IP .51, y mi dirección MAC física es esta"_.
3. **La memoria (Tabla ARP):** El Synology anota ese dato en una pequeña libreta interna llamada **Tabla ARP** (o Caché ARP). Así, no tiene que volver a gritar a cada rato; ya sabe dónde vive exactamente ese equipo.
4. **La transmisión real (Unicast):** ¡Acá empieza la magia! Ahora que el Synology ya tiene la dirección física exacta, comienza a enviarle los datos reales (archivos, videos, lo que sea) de forma **Unicast**, es decir, una transmisión directa y privada entre ellos dos, sin molestar con ruido al resto de los dispositivos de tu casa.
