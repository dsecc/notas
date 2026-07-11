# Basics
Es la tracuccion de IPs a nombres, dominios, es decir scierto pedazo de algo conectado a internet que tiene nombre, esta hecho en sencillas maneras simplemente para que un humano pueda recordar las palabras y no los numeros de un sitio web.

Cuando estás en tu computadora (`192.168.1.10`) y ponés en el navegador `google.com`, pasa lo siguiente:

1. **La Pregunta Local (Caché):** Tu computadora lo primero que hace es fijarse si ya conoce esa dirección de antes. Revisa su propia memoria interna (caché). Si nunca entraste o no se acuerda, sale de la LAN a preguntar afuera.
    
2. **El Servidor Resolutor (Tu ISP):** El paquete viaja a través del router hacia un servidor especial, generalmente provisto por tu empresa de Internet o uno público (como el `8.8.8.8` de Google). Este servidor se llama **DNS Resolvers**. Es como el cadete al que le das la tarea de buscar la dirección.
    
3. **La Búsqueda Escalonada:** Si el resolutor tampoco tiene la IP guardada en su memoria, empieza a preguntar hacia arriba en una jerarquía de servidores en Internet:
    
    - Primero le pregunta a los **Servidores Raíz (Root Servers)**, que le dicen: _"Yo no sé la IP exacta, pero sé quién maneja los `.com`, preguntale a ellos"_.
        
    - Después va a los **Servidores TLD (Top-Level Domain)** de los `.com`, que le dicen: _"Yo no tengo la IP de la página, pero sé cuál es el servidor DNS específico de Google, buscala ahí"_.
        
    - Finalmente, llega al **Servidor Autoritativo** de Google, que es el que tiene la palabra oficial y le responde: _"Sí, la IP de `google.com` es `67.23.210.4`"_.
        
4. **La Respuesta y el Guardado:** El cadete (el servidor resolutor) vuelve corriendo con el dato, te lo entrega a vos a través del router, y además **se lo anota en su memoria** para que la próxima vez que alguien pregunte por la misma página, la respuesta sea instantánea.
    
5. **La Conexión Final:** Ahora que tu computadora ya sabe que `google.com` es en realidad `67.23.210.4`, recién ahí inicia el proceso de NAT que explicamos antes para armar el paquete e ir a buscar la web.

DNS globales

|**Proveedor**|**DNS Primario**|**DNS Secundario**|**Fuerte**|
|---|---|---|---|
|**Cloudflare**|`1.1.1.1`|`1.0.0.1`|Velocidad y Privacidad|
|**Google**|`8.8.8.8`|`8.8.4.4`|Estabilidad total|
|**Quad9**|`9.9.9.9`|`149.112.112.112`|Seguridad (Antimalware)|
|**OpenDNS**|`208.67.222.222`|`208.67.220.220`|Control parental / Filtros|


DNS de isp argentina

| **Proveedor (ISP Argentina)** | **DNS Primario** | **DNS Secundario** |
| ----------------------------- | ---------------- | ------------------ |
| **Personal Flow (Telecom)**   | `200.51.211.7`   | `200.51.212.7`     |
| **Movistar (Telefónica)**     | `200.45.191.10`  | `200.45.191.11`    |
| **Claro**                     | `170.51.238.22`  | `170.51.238.23`    |
| **iPlan**                     | `200.69.193.111` | `200.69.193.112`   |
Al conectar a un wifi de ISP por defecto se suele poner el de nuestra operadora.
![[Pasted image 20260701022109.png]]

# DNS cifrado DoT & DoH
## DNS over TLS
Establece una conexion TCP en el puerto 853 entre con el servidor DNS cifrada con protocolo TLS de esta forma va a ser una conexion in-interceptable y estaria tunelizada de forma cifrada. (el mismo protocolo de seguridad que usa HTTPS)

- **Ventaja:** Al tener su propio puerto, es muy eficiente y los administradores de red pueden gestionarlo o priorizarlo fácilmente.
- **Desventaja:** Como usa un puerto único (853), es sumamente fácil de bloquear por un firewall o un gobierno que quiera censurar el tráfico.


## DNS over HTTPS
En lugar de usar un puerto propio, esconde las consultas DNS dentro del tráfico web común y corriente (HTTP/2 o HTTP/3). Claramente usa el puerto 443

- **Ventaja:** Es casi imposible de bloquear sin tirar abajo todo el internet de la red en la que estás. Saltarse la censura con DoH es un juego de niños.
- **Desventaja:** Tiene un pelín más de "sobrecarga" de datos (es una milésima más lento, imperceptible en el día a día) y a los administradores de redes de empresas no les gusta porque les cuesta más monitorear virus o malware.
- **Desventaja:** al sniffear podremos ver que logicamente todo el trqafico esta cifrado entonces al ser todo el trafico ilegible es imposible leer o saber que peticion https es de DNS o no ni tampoco a donde lleva ese trafico.

|**Característica**|**DoT (DNS over TLS)**|**DoH (DNS over HTTPS)**|
|---|---|---|
|**Puerto que usa**|Puerto 853 (Dedicado)|Puerto 443 (Compartido con la web)|
|**Privacidad ante la red**|Saben que haces DNS, pero no qué buscas.|No saben si estás haciendo DNS o navegando.|
|**Resistencia a bloqueos**|Fácil de bloquear.|Muy difícil de bloquear.|
|**¿Quién lo suele activar?**|El sistema operativo (Android, Windows, etc.)|El navegador web (Chrome, Firefox, Edge).|

# Los dos giles
## DPI Deep Packet Inspection 
La **Inspección Profunda de Paquetes** (DPI, por sus siglas en inglés) es una técnica avanzada de análisis de tráfico de red. A diferencia de los cortafuegos tradicionales que solo miran las cabeceras de los datos, la DPI abre los paquetes para examinar su contenido real (_payload_), identificando, clasificando o bloqueando información en tiempo real.

Cuando el ISP intercepta ese paquete, lo único que ve es una conexión HTTPS estándar. No puede ver los bytes de adentro porque no tiene tu clave privada de cifrado. Para los ojos del DPI, ese paquete de DoH se ve **exactamente igual** que si estuvieras bajando un archivo de texto, cargando un feed de una app o mirando una foto.

## SNI Server Name Indication
Cuando usás DoH, el ISP no sabe qué página estás pidiendo. Pero una vez que el servidor DoH te responde la IP y tu computadora intenta conectarse a esa página web (ej. `facebook.com`), se inicia un nuevo saludo TLS con esa página. En el protocolo TLS tradicional, el nombre del dominio al que te querés conectar viaja en texto plano en un campo llamado **SNI**.

- **Con DNS clásico:** Te vigilan en el paso 1 (DNS).
- **Con DoH:** No te ven en el paso 1, pero el DPI te puede ver en el paso 2 (el SNI de la conexión web final). El ISP dice: _"No sé qué le preguntó a Cloudflare, pero ahora está intentando abrir `paginaprohibida.com`"_, y te corta ahí.

## Cuándo sí te gana el ISP?

El DPI o las técnicas del ISP te pueden ganar en dos escenarios:

1. **Bloqueo por IP:** Si el gobierno o el ISP directamente bloquea la dirección IP de la página a la que querés entrar, no importa cuánto cifres el DNS o el SNI; el paquete nunca va a llegar a destino.
2. **Análisis de tráfico (Side-Channel Attacks):** Si un ISP se pone muy obsesivo, mediante patrones de tráfico (el tamaño de los paquetes que bajes y los tiempos de respuesta) podría llegar a _deducir_ qué servicio estás usando (por ejemplo, si estás viendo Netflix o usando Tor), pero requiere un esfuerzo analítico bestial y no es efectivo para saber qué texto exacto estás navegando.

## ECH Encrypted Client Hello
ECH hace algo muy inteligente: **divide el saludo inicial en dos partes**, una pública (externa) y una privada (interna), y cifra la interna.
El proceso funciona así a grandes rasgos:

1. **El "Client Hello" Externo (Público):** Tu navegador genera un saludo que es completamente genérico. En el SNI pone un dominio público y "común" que sirve de fachada (por ejemplo, `cloudflare.com` o `defaulthost.com`).
2. **El "Client Hello" Interno (Cifrado):** Dentro de ese paquete, metido en una cápsula cifrada con una clave pública que el navegador obtuvo previamente de forma segura (a través de registros DNS especiales tipo `HTTPS` o `SVCB`), va el **verdadero SNI** (ej. `pagina-secreta.com`).
3. **La inspección del ISP:** Tu ISP intercepta el paquete con su DPI. Lo abre y lee: _"Este usuario se está conectando a Cloudflare"_. Como Cloudflare aloja millones de sitios legítimos, el ISP no puede bloquearlo por completo sin romper medio internet. Así que deja pasar el paquete.
4. **El desempaque en destino:** El servidor de destino recibe el paquete, usa su clave privada para descifrar la cápsula interna, ve que realmente querías ir a `pagina-secreta.com` y te sirve la página de forma totalmente segura.

