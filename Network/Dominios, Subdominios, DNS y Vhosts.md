
## Basics
Internet, IP y DNS

Internet es una red global basada en IP. Los equipos se comunican directamente usando direcciones IP. Ningún mecanismo de nombres es estrictamente necesario para que exista comunicación; si conocés la IP de un servicio y el firewall lo permite, el acceso es posible.

DNS no es Internet ni forma parte del transporte de red. DNS es un sistema distribuido de resolución de nombres que traduce nombres simbólicos (dominios) a datos, principalmente direcciones IP, pero también otros tipos de información (correo, verificaciones, claves, etc.).

Un dominio no es un servidor ni un servicio. Es únicamente un nombre dentro del espacio de nombres DNS. Por sí solo no hace nada. Solo cobra significado cuando algún servidor DNS declara autoridad sobre él.

---

Por qué existen dominios registrados y por qué se pagan

Cualquiera puede levantar un servidor DNS y crear los nombres que quiera. El problema no es técnico, sino de confianza.

El DNS global funciona como una jerarquía. En la raíz del sistema DNS existen servidores raíz que delegan autoridad a los TLD (.com, .org, .net, etc.). Cuando pagás un dominio, lo que estás comprando no es el nombre en sí, sino la delegación oficial desde la jerarquía DNS global hacia los servidores DNS que vos designes.

Si un dominio no está registrado, no existe para el DNS público. No porque sea inválido, sino porque ningún servidor raíz ni TLD sabe a qué DNS preguntar. Aun así, ese dominio puede existir perfectamente dentro de una red privada o laboratorio.

---

Dominios no registrados y uso interno

Un dominio no registrado (por ejemplo, algo terminado en .local, .test o .htb) funciona siempre que el cliente consulte a un DNS que tenga autoridad sobre ese dominio.

Esto es exactamente lo que ocurre en laboratorios, redes corporativas internas y entornos de testing. El dominio no es visible para el DNS público, pero es completamente funcional dentro del contexto donde se usa.

Esto explica por qué podés acceder a servicios internos usando nombres de dominio que no existen en Internet, siempre que estés usando el DNS correcto.

- Podés crear:
`santino.hacker empresa.local lab.test`

- Funcionan **perfecto**
    
- **Solo para quien use tu DNS**
    
- No existen para:
    
    - 8.8.8.8
        
    - 1.1.1.1
        
    - DNS del ISP
Frase clave:
> **Un dominio no registrado es invisible, no inexistente.**

---

Qué es una zona DNS

Un dominio es un nombre dentro del espacio DNS.
Una zona es una porción del espacio DNS sobre la cual un servidor DNS tiene autoridad administrativa.

En la práctica, una zona suele coincidir con un dominio completo, pero no es obligatorio. Puede ser un subdominio o una delegación parcial.

Cuando decimos que existe la zona inlanefreight.htb, estamos diciendo que hay uno o más servidores DNS que son autoritativos para ese nombre y para todos los subdominios que no estén delegados a otra zona.

La zona es donde viven los registros DNS. El dominio es el nombre. La autoridad define quién puede responder con datos confiables sobre ese nombre.

---

Contra qué se hacen las consultas DNS

Todas las consultas DNS se hacen contra servidores DNS, nunca contra dominios.

Un dominio no es un endpoint de red. No tiene IP ni puerto. No escucha consultas. El dominio es solo una etiqueta.

Cuando usás dig, siempre estás preguntándole algo a un servidor DNS específico. Si no lo indicás, usás el DNS configurado en tu sistema. Si lo indicás con @IP, estás eligiendo explícitamente a qué servidor consultar.

Ejemplo:

dig any inlanefreight.htb @10.129.14.128

Esto significa: preguntarle al servidor DNS en la IP 10.129.14.128 qué información tiene sobre el nombre inlanefreight.htb.

Esa IP corresponde a un servidor DNS.


Los subdominios son como su nombre lo dice, extensiones de los dominios reales de una empresa en internet. por ejemplo `jotum.com` y su web mail estaria en `mail.jotum.com` y su blog estaria en `blog.jotum.com` 

Los subdominios suelen tener informacion o recursos valiosos raramente enlazados al sitio web principal.
- Las empresas suelen usar subdominios para probar funciones o actualizaciones, esto puede ser vulnerable.
- Encontrar portales de login escondidos
- Encontrar aplicaciones antiguas
- Informacion sensible

### Subdomain Enum
Una forma general de enumerar subdominios seria encontrar un nombre de dominio y mediante una DNS zone transfer, donde un servidor mal configurado podria filtrar una lista completa o parcial de subdominios pero esto es muy extrano.

Enumeracion activa
Una tecnica mas comun es la brute-force de subdominios, utilizamos dnsenum, ffuf y gobuster para automatizar este sistema.

Enumeracion pasiva
se basa en obtener la informacion mediante OSINT, consultar servers dns del objetivo, por ejemplo los CT (certificado de trasparencia)

Otra forma tambien es usar google dorking.

Herramientas de Enumeracion:
![[Pasted image 20260212221943.png]]


### Metodo de Enum

1. Se enumera mediante alguna de las herramientas, con una o varias wordlists.
2. DNSlookup realiza consultas para cada subdominio potencial para probar que realmente resuelva a una IP
3. Se filtra y se valida si un subdominio resuelve correctamente, se anade a una lista de validados.

## hosts.txt
Archivo de texto simple que se utiliza para asignar nombres a direcciones ip, es un metodo manual de reconocimiento, este permite anulaciones directas o resolucion de sitios web.

El `hosts`archivo se encuentra en `C:\Windows\System32\drivers\etc\hosts`Windows, `/etc/hosts`Linux y macOS. Cada línea del archivo sigue el formato:

```txt
<IP Address>    <Hostname> [<Alias> ...]
```
Ejemplo
```txt
127.0.0.1       localhost
192.168.1.10    devserver.local
```

## Dig

| `dig domain.com`                | Realiza una búsqueda de registro A predeterminada para el dominio.                                                                                                                                                             |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `dig domain.com A`              | Recupera la dirección IPv4 (registro A) asociada con el dominio.                                                                                                                                                               |
| `dig domain.com AAAA`           | Recupera la dirección IPv6 (registro AAAA) asociada con el dominio.                                                                                                                                                            |
| `dig domain.com MX`             | Encuentra los servidores de correo (registros MX) responsables del dominio.                                                                                                                                                    |
| `dig domain.com NS`             | Identifica los servidores de nombres autorizados para el dominio.                                                                                                                                                              |
| `dig domain.com TXT`            | Recupera cualquier registro TXT asociado con el dominio.                                                                                                                                                                       |
| `dig domain.com CNAME`          | Recupera el registro de nombre canónico (CNAME) del dominio.                                                                                                                                                                   |
| `dig domain.com SOA`            | Recupera el registro de inicio de autoridad (SOA) para el dominio.                                                                                                                                                             |
| `dig @1.1.1.1 domain.com`       | Especifica un servidor de nombres específico para consultar; en este caso 1.1.1.1                                                                                                                                              |
| `dig +trace domain.com`         | Muestra la ruta completa de resolución DNS.                                                                                                                                                                                    |
| `dig -x 192.168.1.1`            | Realiza una búsqueda inversa en la dirección IP 192.168.1.1 para encontrar el nombre de host asociado. Es posible que deba especificar un servidor de nombres.                                                                 |
| `dig +short domain.com`         | Proporciona una respuesta breve y concisa a la consulta.                                                                                                                                                                       |
| `dig +noall +answer domain.com` | Muestra solo la sección de respuesta de la salida de la consulta.                                                                                                                                                              |
| `dig domain.com ANY`            | Recupera todos los registros DNS disponibles para el dominio (Nota: muchos servidores DNS ignoran `ANY`las consultas para reducir la carga y evitar abusos, según [RFC 8482](https://datatracker.ietf.org/doc/html/rfc8482) ). |
`dig ns inlanefreight.htb @10.129.14.128`
Traducción al español:  
Preguntarle al servidor DNS en la IP 10.129.14.128 cuáles son los servidores de nombres (NS) autoritativos para el dominio (zona) inlanefreight.htb.
Qué hace realmente:  
Este comando consulta al DNS especificado para saber **quién tiene autoridad** sobre esa zona. Sirve para identificar qué servidores DNS son responsables de responder de forma oficial por ese dominio. Es un paso básico de enumeración DNS y confirma que la zona existe y está definida.

`dig CH TXT version.bind @10.129.120.85`
Traducción al español:  
Preguntarle al servidor DNS en la IP 10.129.120.85 qué versión del software DNS (BIND) está ejecutando.
Qué hace realmente:  
Consulta un registro especial del tipo TXT en la clase CHAOS (CH). Si el servidor está mal configurado, responde con la versión exacta de BIND y, a veces, el sistema operativo. Esto se usa para **fingerprinting del servicio DNS** y puede revelar información sensible para ataques dirigidos.

`dig any inlanefreight.htb @10.129.14.128`
Traducción al español:  
Pedirle al servidor DNS en la IP 10.129.14.128 que devuelva todos los registros que tenga disponibles para el dominio inlanefreight.htb.
Qué hace realmente:  
Solicita múltiples tipos de registros (NS, SOA, TXT, A, etc.) en una sola consulta. No garantiza que devuelva todo, solo lo que el servidor esté dispuesto a responder. Es útil para obtener una **visión general rápida** de la configuración DNS del dominio.

`dig axfr inlanefreight.htb @10.129.14.128`
Traducción al español:  
Solicitar al servidor DNS en la IP 10.129.14.128 una transferencia completa de la zona DNS inlanefreight.htb.
Qué hace realmente:  
Pide una **copia completa de la base de datos DNS de la zona**. Si el servidor no restringe AXFR, devuelve todos los registros: subdominios, IPs internas, servidores de correo, hosts internos, etc. Es una operación legítima entre DNS primario y secundario, pero cuando está abierta es una **fuga crítica de información**.

`dig any inlanefreight.htb`
Traducción al español:  
Consultar al DNS configurado por defecto en el sistema para obtener todos los registros posibles del dominio inlanefreight.htb.
Qué hace realmente:  
Es igual a la consulta ANY anterior, pero en lugar de especificar un servidor DNS concreto, se utiliza el resolver configurado localmente (por ejemplo, el del sistema o de la red). Esto suele fallar con dominios internos si el DNS local no tiene autoridad ni conoce la zona.

---
![[Pasted image 20260203163206.png]]

---

## Conceptos avanzados de DNS 

![[Pasted image 20260212004656.png]]
![Diagrama de flujo con dos secciones principales: Base de datos de usuarios y Recopilación de datos. Incluye pasos como "Verificar usuario", "Enviar a la base de datos de origen", "Almacenar datos" y "Enviar al sistema de interfaz de usuario".](https://mermaid.ink/svg/pako:eNptkk1uwjAQha8y8rpcIItWkAAtUNQmlSrksDDxlEQQT-QfJIS4ex2nNG1arzx-n5-ex3NhBUlkEdtr0ZSwSnMFfhm36w425DTEVDfOou60do15XGJxMBCLosQtjEb3MLk8vcCMnJIP156ceA3WFIiYZ6ikgWSdwatDfQZLkKKh4wn1dnBngyZceuQxKYWFNS39jjtTWfyCvdsgb2t9c-wN4-CU_A7dy8mPjFOeYuG0qU4IK6KDa4bgLdjck9ZpZcC_20e7dWmYbRroGU-JLKxFjZCh7h88C_KCv62Sf9RFUJd87GxJurLCtsH-cssuUlfMu8blit2xGnUtKul_-NKKObMl1pizyG-l0Iec5erqOeEsZWdVsMhqh3dMk9uXLPoQR-Mr10hhMamE73L9fYqysqSfuwEKc3T9BOe0sj4)
Chrome → pregunta a tu DNS local (ej: 1.1.1.1)
↓
1.1.1.1 pregunta a los root servers
↓
root → “pregunta al TLD .com”
↓
TLD .com → “los nameservers de jotum.com son ns1.dns-parking.com”
↓
1.1.1.1 pregunta a Hostinger (ns1.dns-parking.com)
↓
Hostinger responde → IP del servidor web
↓
Chrome conecta a esa IP


## Transferencias de zona DNS
Una zone transfer es basicamente una copia completa de todo el registro DNS de una zona, es decir, un dominio y sus subdominios desde un DNS a otro servidor, si no se protege correctamente, terceros puede descargar la zona completa revelando una lista completa de dominios, subdominios, ips y otros datos.

![[Pasted image 20260213000040.png]]  

1.  `Zone Transfer Request (AXFR)`El servidor DNS secundario inicia el proceso enviando una solicitud de transferencia de zona al servidor principal. Esta solicitud suele ser del tipo AXFR (Transferencia de Zona Completa).
2. `SOA Record Transfer`Tras recibir la solicitud (y posiblemente autenticar el servidor secundario), el servidor principal responde enviando su registro de inicio de autoridad (SOA). Este registro contiene información vital sobre la zona, incluido su número de serie, lo que ayuda al servidor secundario a determinar si los datos de su zona están actualizados.
3. `DNS Records Transmission`El servidor principal transfiere todos los registros DNS de la zona al servidor secundario, uno por uno. Esto incluye registros como A, AAAA, MX, CNAME, NS y otros que definen los subdominios, servidores de correo, servidores de nombres y otras configuraciones del dominio.
4. `Zone Transfer Complete`Una vez transmitidos todos los registros, el servidor principal señala el final de la transferencia de zona. Esta notificación informa al servidor secundario que ha recibido una copia completa de los datos de zona.
5. `Acknowledgement (ACK)`El servidor secundario envía un mensaje de confirmación al servidor principal, confirmando la recepción y el procesamiento correctos de los datos de zona. Esto completa el proceso de transferencia de zona.


## Virtual Hosts
Los hosts virtuales refieren a la posibilidad de alkbergar varios sitios webs con diferentes subdominios o dominios bajo una misma maquina y su peticion web desde el cliente hacia la maquina multifaceita seria asi:
![[Pasted image 20260213002111.png]]
1. `Browser Requests a Website`:Cuando ingresa un nombre de dominio (por ejemplo, `www.inlanefreight.com`) en su navegador, se inicia una solicitud HTTP al servidor web asociado con la dirección IP de ese dominio.
2. `Host Header Reveals the Domain`:El navegador incluye el nombre de dominio en el `Host`encabezado de la solicitud, que actúa como una etiqueta para informar al servidor web qué sitio web se está solicitando.
3. `Web Server Determines the Virtual Host`:El servidor web recibe la solicitud, examina el `Host`encabezado y consulta su configuración de host virtual para encontrar una entrada coincidente para el nombre de dominio solicitado.
4. `Serving the Right Content`:Al identificar la configuración correcta del host virtual, el servidor web recupera los archivos y recursos correspondientes asociados con ese sitio web desde su raíz de documento y los envía de vuelta al navegador como respuesta HTTP.

### Tipos de Vhosts
Hay tres tipos:

Basados en nombre: se especifica en el http host header a cual sitio web se quiere ir.

Basados en nombre: se asigna una ip distinta a cada sitio web en la misma maquina, y se especifica la ip a la que se envio la solicitud para saber a donde resivirla.

Basados en puertos: diferentes sitios web en una misma ip pero en diferentes puertos.

Si necesito agregar vhosts a mi archivo hosts, estando todos en la misma ip es tan simple como:
``10.129.5.230 inlanefreight.local
``10.129.5.230 app.inlanefreight.local
``10.129.5.230 dev.inlanefreight.local


## Fuzzeo de Vhosts
Asi como hay herramientas para la reversion de DNS y el analisis manual de los headers, hay herramientas especializadas en el descubrimiento de los vhosts.

![[Pasted image 20260213164516.png]]

Gobuster
```shell-session
ARTEMJOYEROUCRANIANO@htb[/htb]$ gobuster vhost -u http://<target_IP_address> -w <wordlist_file> --append-domain
```
`-u` Especifica la URL en este caso es una IP por que buscamos vhosts
`-w` Especifica la wordlist
`-append-domain` Especifica agregar el dominio base a cada palabra de la wordlist



## Registros de certificados CT y busqueda con crt.sh
Los registros de certificados ofrecen una ventaja unica en la enumeracion de subdominios en comparacion con otros metodos, ya que la fuerza bruta intenta adivinar, en cambio, cada subdominio que haya necesitado o utilize actualmente un certificado, quedo expuesto en su entidad de certificados, ejemplo `crt.sh` 

Los CT logs:
- Son registros públicos de certificados TLS emitidos
- Revelan subdominios reales (históricos y actuales)
- Descubren infraestructura difícil de adivinar
- Permiten recon pasivo sin fuerza bruta
- Exponen sistemas legacy potencialmente vulnerables
- Complementan (no reemplazan) brute force y DNS enum

Ejemplo de busqueda
```shell-session
ARTEMJOYEROUCRANIANO@htb[/htb]$ curl -s "https://crt.sh/?q=facebook.com&output=json" | jq -r '.[]
 | select(.name_value | contains("dev")) | .name_value' | sort -u
 
*.dev.facebook.com
*.newdev.facebook.com
*.secure.dev.facebook.com
dev.facebook.com
```

- `curl -s "https://crt.sh/?q=facebook.com&output=json"`:Este comando obtiene la salida JSON de crt.sh para los certificados que coinciden con el dominio `facebook.com`.
- `jq -r '.[] | select(.name_value | contains("dev")) | .name_value'`Esta sección filtra los resultados JSON, seleccionando solo las entradas cuyo `name_value`campo (que contiene el dominio o subdominio) incluya la cadena " `dev`". La `-r`bandera indica `jq`que se deben generar cadenas sin formato.
- `sort -u`:Esto ordena los resultados alfabéticamente y elimina los duplicados.