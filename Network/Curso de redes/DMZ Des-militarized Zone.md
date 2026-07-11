Es decirle al router, cuando te llegue un paquete y no sepas a quien darselo, envialo a esta IP privada.

Esto lo podemos hacer para no tener que abrir los puertos, el router SIEMPRE envia todo hacia el DMZ 

El problema de esto es que es como tener abierto de par en par una puerta, deja pasar todo el router y TODO el trafico termina en el equipo designado como desmilitarizado.

# Usos interesantes
### 1. El Laboratorio de Ciberseguridad (Malware & Pentesting)

Si te gusta armar laboratorios privados para probar exploits, analizar malware, levantar máquinas vulnerables (tipo Hack The Box locales) o configurar herramientas de ataque, **una DMZ es obligatoria**.

- **Cómo funciona:** Metés tus entornos de prueba (máquinas virtuales con Windows vulnerables, Kali Linux, etc.) dentro de la DMZ.
    
- **Por qué es interesante:** Si un exploit se te va de las manos, el malware intenta propagarse por la red (movimiento lateral), o si un atacante real toma control de tu laboratorio desde el exterior, **queda atrapado en la DMZ**. Las reglas de firewall aíslan esa zona por completo, impidiendo que infecten los dispositivos de tu red doméstica o laboral (`LAN`).

### 2. Aislamiento de IoT (Domótica y Casas Inteligentes)

Los dispositivos inteligentes (cámaras de seguridad de marcas dudosas, lámparas Wi-Fi, aspiradoras, electrodomésticos) son famosos por tener vulnerabilidades críticas de firmware y nula seguridad.

- **Cómo funciona:** Creás una DMZ interna (o una VLAN segmentada con comportamiento de DMZ) exclusiva para el ecosistema IoT.
    
- **Por qué es interesante:** Las cámaras necesitan salir a Internet para que las veas desde el celular, pero **no necesitan hablar con tu computadora o tu NAS** donde guardás tus archivos personales. Si alguien hackea una cámara de seguridad aprovechando un fallo de fábrica, el atacante se queda estancado en la DMZ de IoT, sin poder saltar a tus equipos principales.


### 3. Honeypots (Señuelos para Atacantes)

Un _honeypot_ es un servidor trampa configurado deliberadamente con vulnerabilidades para atraer a hackers o bots automáticos que escanean Internet.

- **Cómo funciona:** Levantás servicios deliberadamente desactualizados (como un SSH débil o un panel web viejo) en un equipo dentro de la DMZ y abrís los puertos hacia afuera.
    
- **Por qué es interesante:** Te permite estudiar en tiempo real qué ataques están de moda, registrar las IPs de los atacantes, analizar sus payloads y aprender cómo operan los scripts automatizados (los _scanners_ que buscan el puerto `80` o `22`), todo de manera 100% segura porque el servidor señuelo no tiene acceso a nada valioso.

### 4. Servidores de Gaming Dedicados

Si armás servidores caseros para jugar con amigos (Minecraft, Ark, Palworld, Assetto Corsa, etc.), abrirlos al público siempre implica un riesgo.

- **Cómo funciona:** El servidor del juego se aloja en la DMZ.
    
- **Por qué es interesante:** Los servidores de juegos son un blanco fácil para ataques DDoS o exploits dirigidos a las aplicaciones del propio juego. Al meter el servidor en la DMZ, tus amigos (y los desconocidos que entren a jugar) golpean únicamente esa zona aislada. Si el servidor de Minecraft es comprometido, tu red personal sigue blindada.

# La analogía: El Lobby del Edificio

Imaginá que tu router es el **conserje de seguridad** en la entrada de un edificio blindado.

- **La LAN (Tu casa):** Son los departamentos privados del edificio. Ahí adentro está tu familia, tus archivos, tu computadora personal. El conserje tiene la orden estricta de **no dejar pasar a ningún desconocido** ahí adentro.
    
- **La DMZ (La Zona Desmilitarizada):** Es el **Lobby o la Mesa de Entradas** del edificio. Es un lugar que está _adentro_ del edificio, pero al que cualquiera desde la calle puede entrar a dejar un paquete o hacer una pregunta.

### 1. ¿Quién procesa el paquete de verdad?

Cuando vos ponés una notebook en la DMZ como Reverse Proxy, esa notebook **no le pasa los paquetes crudos al NAS**. No es un cable.

La notebook lee el paquete, lo desarma, interpreta lo que pide, y **ella misma genera un paquete nuevo** para pedirle el dato al NAS.

- **El atacante manda un exploit:** El atacante mete código malicioso adentro del paquete HTTP (por ejemplo, en las cabeceras o en la URL).
    
- **El paquete golpea la notebook:** Quien ejecuta, lee y procesa ese código malicioso es el software de la notebook (Nginx, Caddy, etc.).
    
- **El hackeo ocurre en la notebook:** Si el exploit funciona, el atacante toma el control del sistema operativo **de la notebook**. El NAS ni se enteró, porque el paquete malicioso nunca llegó a tocar su sistema operativo. El ataque "murió" en la aduana (la DMZ).

# El Flujo de Ida (Paso a Paso)

1. **Entrada al Router (Paso 1):** El paquete llega desde Internet con destino a tu IP pública. El router lo recibe, ve que viene para el servicio expuesto y lo desvía hacia la **Notebook en la DMZ**.
    
2. **Procesamiento en la DMZ:** La Notebook recibe el paquete, lo abre, lo **desarma** y valida que sea una petición HTTP/HTTPS legítima. Si ve código raro o ataques directos al servidor web, los frena ahí. Si todo está en orden, la Notebook **arma un paquete nuevo** (limpio) donde el remitente ahora es ella misma y el destino es la IP del NAS en la LAN.
    
3. **El Segundo Filtro del Router (Paso 2):** Para que ese paquete nuevo de la Notebook llegue al NAS, tiene que salir de la zona DMZ y entrar a la zona LAN. Por lo tanto, **vuelve a pasar por el router**. El router recibe el paquete de la notebook, chequea su lista de reglas de firewall y dice: _"A ver... la Notebook me está pidiendo hablar con el NAS por el puerto autorizado. Está todo en regla, podés pasar"_.
    
4. **Destino Final en el NAS:** El router le entrega el paquete limpio al **NAS en la LAN**. El NAS procesa la solicitud (por ejemplo, buscar una foto o un archivo) y el camino de vuelta se hace exactamente a la inversa, pasando otra vez por la notebook para salir encriptado hacia tu celular en la calle.
# Honeypots (posible lab?)
### 1. Honeypots de Alta Interacción Total (Sistemas Reales)

A diferencia de los que simulan comandos, estos te levantan un sistema operativo real, pero "cableado" por dentro para registrar cada click del atacante sin que él lo sepa.

- **¿Qué usan hoy?** **Hihat (High-Interaction Honeypot Assignment Tool)** o setups personalizados usando **pfsense + VMs clonadas**.
    
- **¿Qué tienen por dentro?** * Una máquina virtual real (por ejemplo, un Windows 11 o un Ubuntu Server) con configuraciones ligeramente débiles.
    
    - **Keyloggers a nivel de Kernel:** Herramientas que graban cada tecla que presiona el atacante, incluso si usa canales seguros o SSH.
        
    - **Sistemas de VM Rollback automático:** Cada vez que el atacante logra meter un virus, comprometer el sistema o tirar un ransomware, el sistema detecta que la sesión terminó, destruye la máquina virtual infectada y la clona de nuevo desde un estado limpio en segundos.
        

### 2. Honeypots de Aplicaciones Web y APIs (Los más atacados)

Hoy la gran mayoría de los ataques en internet entran buscando fallos en servidores web, inyecciones SQL o paneles de administración de nubes. Estos honeypots imitan a la perfección esos entornos.

- **¿Qué usan hoy?** **Snare y Tanner** (una combinación monstruosa) o **Glastopf**.
    
- **¿Qué tienen por dentro?**
    
    - **Tanner (El cerebro):** Es un analizador remoto. Cuando el atacante escanea o ataca la notebook, Tanner decide qué respuesta "vulnerable" darle para mantenerlo entretenido (si ve que le tiran un ataque de SQL, simula que la base de datos se rompió y le escupe datos falsos).
        
    - **Snare (La fachada):** Clona páginas web reales. Podés apuntar Snare a cualquier página web corporativa o panel de login real, copiarlo idéntico, y dejarlo ahí como carnada. Cuando el hacker intenta meter exploits web (como _Log4j_ o _RCEs_), el honeypot registra el payload exacto que usó.
        

### 3. Honeypots de Infraestructura y Enterprise (SCADA / Redes Industriales)

Los atacantes sofisticados buscan infraestructuras críticas, sistemas de control industrial (PLC) o redes de servicios. Simular estos entornos atrae a actores de amenazas muy particulares.

- **¿Qué usan hoy?** **Conpot**.
    
- **¿Qué tiene por dentro?**
    
    - Simula protocolos industriales reales como **Modbus, S7comm o BACnet** (los que manejan fábricas, plantas de energía o sistemas de ventilación de edificios inteligentes).
        
    - Para un hacker o un bot que escanea internet, esa notebook de tu casa va a figurar en sus pantallas como si fuera **el panel de control de un tanque de agua o una estación eléctrica real**. Espectacular para ver cómo automatizan ataques contra infraestructura.
        

### 4. Honeypots de Base de Datos Avanzados

Ya no solo te dejan intentar loguearte; te dejan entrar a la base de datos para ver qué comandos usan para robar información.

- **¿Qué usan hoy?** **ElasticPot** (para servidores Elasticsearch) o simuladores avanzados de **MongoDB / MySQL**.
    
- **¿Qué tienen por dentro?**
    
    - Tablas, usuarios y contraseñas **falsas pero con nombres jugosos** (tablas llamadas `users_passwords`, `credit_cards_2026`, etc.).
        
    - Cuando el bot o el atacante ejecuta un comando de extracción (`SELECT * FROM...`), el honeypot le entrega gigabytes de datos basura generados por inteligencia artificial para hacerle perder tiempo y ancho de banda al atacante mientras vos registrás su IP y su comportamiento.

