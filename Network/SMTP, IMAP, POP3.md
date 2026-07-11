## SMTP
Simple Mail Transfer Protocol es un protocolo de la capa de aplicacion utilizado para la transferencia de correos electronicos, lo que hace es transportar los mensajes, no almacernalos, su almacen esta dentro del servidor.
Puertos:
|25|SMTP clásico (server-to-server)
|587|Submission (cliente autenticado)
|465|SMTPS (SMTP sobre TLS implícito, legacy pero usado)

Comandos basicos:
`ehlo` Iniciar session en smtp
`mail from:<lala>` define el remitente
`rcpt to:<lalala>` define el destinatario
`data` cuerpo del mensaje
`vrfy` verifica si un usuario existe
`expn` expande listas de correo
`rset` resetea la transaccion
`quit` quitea la session

## Uso en pentesting
SMTP es muy interesante para reconnaissance porque:

- Expone banners (`Postfix`, `Exim`, `Exchange`)
- Permite enumerar usuarios si está mal configurado
- Puede revelar:
    - dominios internos
        
    - naming conventions
        
    - usuarios reales
- Puede permitir:
    - spoofing (si no hay SPF/DKIM/DMARC)
        
    - relay abierto (misconfiguración grave)

Ejemplo fuerza bruta de usuarios:
```bash
smtp-user-enum -t <IP> -w 15 -U footprinting-wordlist.txt -v
```
  
## IMAP
El Protocolo de Acceso a Mensajes de Internet (IMAP) permite acceder y gestionar correos electrónicos directamente en el servidor remoto. A diferencia de otros protocolos, IMAP soporta estructuras de carpetas y permite la gestión en línea, actuando como un sistema de archivos de red para correos. Esto facilita la sincronización entre varios clientes independientes y permite que múltiples usuarios accedan al servidor simultáneamente. Los correos permanecen en el servidor hasta que son eliminados explícitamente.

Lista de Puertos IMAP

- Puerto 143: Es el puerto predeterminado para IMAP. Utiliza comandos de texto en formato ASCII y, por defecto, transmite la información sin encriptar.
- Puerto 993: Es el puerto utilizado para conexiones seguras mediante SSL/TLS, protegiendo el tráfico de correo y la autenticación.

Lista de Comandos IMAP

- LOGIN username password: Se utiliza para autenticar al usuario en el servidor con su nombre y contraseña.
- LIST "" * : Muestra una lista de los buzones o carpetas disponibles en el servidor.
- CREATE "INBOX": Crea un nuevo buzón o carpeta con el nombre especificado.
- DELETE "INBOX": Elimina un buzón o carpeta existente.
- RENAME "ToRead" "Important": Cambia el nombre de un buzón existente a uno nuevo.
- SELECT "INBOX": Selecciona un buzón específico para realizar acciones sobre los correos que contiene.
- UNSELECT: Deselecciona el buzón que está actualmente activo.
- FETCH ID all: Recupera información de los correos. Siguiendo tu corrección técnica, este comando permite solicitar partes específicas, donde ciertos argumentos traen metadatos y otros el cuerpo del mensaje.
- CLOSE: Cierra la selección actual y elimina definitivamente los mensajes que estaban marcados con la etiqueta de borrado.
- LOGOUT: Cierra la sesión y desconecta al cliente del servidor.

## POP3
El Protocolo de Oficina de Correo (POP3) es más simple que IMAP y se centra en listar, recuperar y eliminar correos del servidor. No soporta la gestión de carpetas jerárquicas en el servidor ni el acceso simultáneo avanzado de múltiples clientes de la misma forma que IMAP. Su función principal es descargar los correos al cliente local, aunque algunos clientes permiten un modo desconectado con copias locales.

Lista de Puertos POP3

- Puerto 110: Es el puerto predeterminado para la conexión POP3 estándar no encriptada.
- Puerto 995: Es el puerto utilizado para conexiones POP3 seguras mediante encriptación SSL/TLS.

Lista de Comandos POP3

- USER username: Identifica el nombre de usuario que intenta iniciar sesión.
- PASS password: Envía la contraseña para autenticar al usuario identificado previamente.
- STAT: Solicita al servidor el estado del buzón, devolviendo el número total de mensajes y su tamaño total en bytes.
- LIST: Muestra un listado de los mensajes disponibles en el servidor, usualmente con su ID y tamaño.
- RETR id: Recupera el contenido completo de un mensaje específico identificado por su ID.
- DELE id: Marca un mensaje específico para ser eliminado del servidor.
- CAPA: Solicita al servidor que liste sus capacidades y extensiones soportadas.
- RSET: Restablece la sesión, desmarcando cualquier mensaje que hubiera sido marcado para eliminación antes de cerrar.
- QUIT: Termina la sesión; es en este momento cuando el servidor elimina físicamente los mensajes marcados y cierra la conexión.

## Actividades
Se realizó una enumeración de servicios de correo electrónico en el servidor 10.129.108.205 para extraer información organizacional y flags de seguridad.

El primer paso fue realizar un escaneo inicial de puertos:

````bash
sudo nmap 10.129.108.205
```
```
PORT     STATE SERVICE
22/tcp   open  ssh
25/tcp   open  smtp
53/tcp   open  domain
110/tcp  open  pop3
143/tcp  open  imap
993/tcp  open  imaps
995/tcp  open  pop3s
3306/tcp open  mysql
````

Este escaneo reveló que los puertos relacionados con correo electrónico estaban abiertos: 110 para POP3, 143 para IMAP, 993 para IMAPS seguro y 995 para POP3S seguro.

Luego se realizó un escaneo detallado específicamente en los puertos de correo:

````bash
sudo nmap 10.129.108.205 -sV -p110,143,993,995 -sC
```
```
PORT    STATE SERVICE  VERSION
110/tcp open  pop3     Dovecot pop3d
143/tcp open  imap     Dovecot imapd
993/tcp open  ssl/imap Dovecot imapd
995/tcp open  ssl/pop3 Dovecot pop3d

ssl-cert: Subject: commonName=dev.inlanefreight.htb/organizationName=InlaneFreight Ltd/
stateOrProvinceName=London/countryName=UK
emailAddress=cto.dev@dev.inlanefreight.htb
````

Este comando reveló información crítica en el certificado SSL: la organización es InlaneFreight Ltd, el dominio completo es dev.inlanefreight.htb y hay un email [cto.dev@dev.inlanefreight.htb](mailto:cto.dev@dev.inlanefreight.htb). Esto responde las primeras dos preguntas del laboratorio sobre el nombre de la organización y el FQDN del servidor.

Para inspeccionar el banner del servidor IMAP se estableció una conexión SSL:

````bash
openssl s_client -connect 10.129.108.205:imaps
```
```
* OK [CAPABILITY IMAP4rev1 SASL-IR LOGIN-REFERRALS ID ENABLE IDLE LITERAL+ AUTH=PLAIN] HTB{roncfbw7iszerd7shni7jr2343zhrj}
````

Al conectar, el servidor mostró su mensaje de bienvenida que incluía la primera flag embebida directamente en el banner: HTB{roncfbw7iszerd7shni7jr2343zhrj}. Esta es la respuesta a la tercera pregunta.

De manera similar se conectó al servidor POP3 seguro:

````bash
openssl s_client -connect 10.129.108.205:pop3s
```
```
+OK InFreight POP3 v9.188
````

El banner mostró una versión personalizada del servidor: InFreight POP3 v9.188, respondiendo a la cuarta pregunta.

Para listar los buzones disponibles se utilizó curl con autenticación:

````bash
curl -k 'imaps://10.129.108.205' --user robin:robin
```
```
* LIST (\Noselect \HasChildren) "." DEV
* LIST (\Noselect \HasChildren) "." DEV.DEPARTMENT
* LIST (\HasNoChildren) "." DEV.DEPARTMENT.INT
* LIST (\HasNoChildren) "." INBOX
````

El comando se conectó usando las credenciales robin:robin y mostró la estructura de carpetas. La carpeta INBOX estaba vacía pero DEV.DEPARTMENT.INT contenía un mensaje.

Para acceder manualmente al contenido de los correos se realizó una sesión interactiva IMAP:


````bash
openssl s_client -connect 10.129.108.205:imaps
```

Dentro de la sesión se autenticó el usuario:
```
a LOGIN robin robin
```
```
a OK [CAPABILITY IMAP4rev1 SASL-IR LOGIN-REFERRALS ID ENABLE IDLE...] Logged in
```

La autenticación fue exitosa y el servidor confirmó el acceso.

Se listaron todas las carpetas disponibles:
```
a LIST "" *
```
```
* LIST (\Noselect \HasChildren) "." DEV
* LIST (\Noselect \HasChildren) "." DEV.DEPARTMENT
* LIST (\HasNoChildren) "." DEV.DEPARTMENT.INT
* LIST (\HasNoChildren) "." INBOX
a OK List completed
```

Se confirmó la estructura de carpetas donde DEV.DEPARTMENT.INT era la que contenía correos.

Se seleccionó la carpeta con el mensaje:
```
a SELECT DEV.DEPARTMENT.INT
```
```
* FLAGS (\Answered \Flagged \Deleted \Seen \Draft)
* 1 EXISTS
* 0 RECENT
a OK [READ-WRITE] Select completed
```

El servidor confirmó que había un mensaje en esta carpeta indicado por "1 EXISTS".

Para ver los metadatos del mensaje sin descargar su contenido:
```
a FETCH 1 ALL
```
```
* 1 FETCH (FLAGS (\Seen) INTERNALDATE "08-Nov-2021 23:51:24 +0000" RFC822.SIZE 167 
ENVELOPE ("Wed, 03 Nov 2021 16:13:27 +0200" "Flag" 
(("CTO" NIL "devadmin" "inlanefreight.htb")) 
(("CTO" NIL "devadmin" "inlanefreight.htb")) 
(("CTO" NIL "devadmin" "inlanefreight.htb")) 
(("Robin" NIL "robin" "inlanefreight.htb")) NIL NIL NIL NIL))
a OK Fetch completed
```

Este comando mostró información del sobre del correo. En el campo FROM apareció la dirección devadmin@inlanefreight.htb, que es la respuesta a la quinta pregunta sobre el email del administrador. El asunto del correo era "Flag" y estaba dirigido a Robin.

Finalmente se descargó el contenido completo del mensaje:
```
a FETCH 1 BODY[]
```
```
* 1 FETCH (BODY[] {167}
Subject: Flag
To: Robin
From: CTO
Date: Wed, 03 Nov 2021 16:13:27 +0200

HTB{983uzn8jmfgpd8jmof8c34n7zio}
)
a OK Fetch completed
````

Este comando descargó todo el correo incluyendo encabezados y cuerpo. El mensaje contenía la segunda flag: HTB{983uzn8jmfgpd8jmof8c34n7zio}, que responde a la sexta pregunta del laboratorio.

La diferencia clave entre los comandos FETCH es que FETCH ALL solo recupera metadatos como remitente, destinatario, fecha y tamaño, útil para escanear rápidamente los correos disponibles. Por otro lado, FETCH BODY[] descarga el mensaje completo incluyendo el cuerpo del correo, necesario para leer el contenido real.

Las respuestas obtenidas fueron: InlaneFreight Ltd como nombre de la organización, dev.inlanefreight.htb como FQDN del servidor, HTB{roncfbw7iszerd7shni7jr2343zhrj} como flag del banner IMAP, InFreight POP3 v9.188 como versión personalizada del servidor POP3, [devadmin@inlanefreight.htb](mailto:devadmin@inlanefreight.htb) como email del administrador, y HTB{983uzn8jmfgpd8jmof8c34n7zio} como flag dentro del mensaje de correo.