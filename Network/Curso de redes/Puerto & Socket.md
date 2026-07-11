# Puerto desde 0-65000
Un numero que le damos a un servicio que corre dentro de una computadora.

Imaginemos que toda nuestra red local (**LAN**) es un gran **edificio de departamentos**.

- **El Edificio (El Router / La IP Pública):** El edificio entero tiene una única dirección postal hacia el mundo exterior (la IP pública). Desde afuera, el cartero solo ve esa dirección general.
    
- **Los Departamentos (Los Dispositivos / Las IPs Privadas):** Adentro del edificio hay distintos departamentos. El departamento `10` es la computadora y el departamento `11` es el celular.
    
- **Los Casilleros o Habitaciones (Los Puertos):** Dentro de cada departamento, hay "casilleros" o ventanillas específicas para cada tipo de trámite o tarea. Estos son los **puertos**.


Cuando llega un paquete desde el exterior, el proceso es milimétrico:

1. **La Entrega en la Puerta:** El cartero (Internet) llega a la entrada del edificio (el Router) con un paquete. El paquete no solo dice la dirección del edificio, sino que viene con una indicación específica: _"Entregar en el Departamento 10, Casillero 80"_.
    
2. **El Filtro del Conserje:** El router, que actúa como el conserje del edificio, recibe el paquete en la entrada. Revisa su planilla (la tabla NAT/enrutamiento) y dice: _"Perfecto, esto va para la computadora (Depto. 10)"_.
    
3. **El Destino Final (El Puerto):** El router le lleva el paquete a la computadora. Una vez que entra a la computadora, esta mira el casillero: **el casillero 80**. Como el casillero 80 es la ventanilla exclusiva que atiende el **servidor web**, el paquete se le entrega directamente al humano que está trabajando en esa tarea. Si el paquete hubiera venido para el casillero `443`, iría a la ventanilla web segura; y si fuera para el `22`, iría a la ventanilla de acceso remoto.

# Puertos de Origen vs. Puertos de Destino

- **El Puerto 80 (Destino - El Servidor):** El puerto 80 es la ventanilla oficial de Google, de un blog o de cualquier servidor web en Internet que use HTTP básico. Ese puerto es fijo y público. Todo el mundo sabe que para pedir una web, hay que golpear la puerta 80 del servidor.
    
- **El Puerto 6520 (Origen - Tu Computadora / Firefox):** Cuando vos abrís Firefox y querés entrar a una página, tu computadora no puede usar el puerto 80 local, porque el puerto 80 en tu máquina está libre (o reservado por si vos quisieras armar un servidor en tu casa). Entonces, Firefox le pide al sistema operativo: _"Che, dame cualquier puerto que esté libre y que no use nadie para que yo pueda recibir la respuesta"_. El sistema va y le asigna uno al azar, en este caso, el `6520`.

### ¿Por qué se hace así?

Porque si Firefox usara el puerto 80 de tu computadora para salir a internet, **solo podrías tener una sola pestaña abierta a la vez**.

Como el sistema te asigna un puerto de origen aleatorio (llamado puerto efímero o dinámico), si abrís otra pestaña para entrar a otra página, Firefox va a pedir otro puerto libre (por ejemplo, el `6521`). Así, tu computadora sabe exactamente qué respuesta de Internet va a cada pestaña de tu navegador.

Firefox (y cualquier otro navegador o programa que salga a Internet) no tiene un puerto fijo asignado, sino que va pidiendo puertos prestados a un **rango dinámico** que le maneja el sistema operativo.

A estos puertos se los conoce técnicamente como **puertos efímeros** o dinámicos, y el sistema operativo (sea Windows, Linux o macOS) los va asignando y liberando constantemente a medida que abrís y cerrás pestañas o conexiones.

# Socket
El socket es basicamente la union de ip y puerto por ejemplo:
`180.556.224.532:80` los dos puntos es lo que avisa que puerto de tal ip visitamos.
![[Pasted image 20260701024244.png]]

# Tipos de puertos
### Well known 0-1023
Son los mas conociodos y mas estandarizados, van desde el 0-1023
![[Pasted image 20260701030310.png]]
### Registrados 1024-49151
Van desde el 1024-49151 asignados por IANA, puertos que son asignados a aplicaciones comunes, no criticas. juegos, apps, etc. 

### Efimeros o dinamicos 49152-65535
Van desde el 49152-65535 estos puertos asigna el sistema operativo a cada aplicaciones y son en cierta forma descartables, cuando abrimos una pestana, la misma ocupa un puerto a parte del puerto de la plicacionde dicha pestana, y al cerrarla ese puerto vuelve a estar libre, es rotativo, descartable y sencillo.

![[Pasted image 20260701033701.png]]

### Dos servicios iguales en la misma red
 Si tenés dos servidores NAS en tu casa (`192.168.1.10` y `192.168.1.11`) y ambos están escuchando internamente en el puerto `21`, cuando alguien desde afuera pegue contra tu IP pública al puerto `21`, **el router se va a marear y la conexión va a fallar**

### Opción 1: (Port Forwarding / PAT)
Esta es la solución más limpia y la que se usa siempre. Consiste en dejar que los NAS sigan laburando internamente en el puerto `21`, pero **cambiar el puerto de entrada en el router** para el segundo servidor.

En la configuración de tu router armás dos reglas de reenvío de puertos (_Port Forwarding_):
- **Regla para el NAS 1:** Todo lo que llegue desde afuera al puerto **`21`**, redirigilo a la IP `192.168.1.10` al puerto **`21`**.
- **Regla para el NAS 2:** Todo lo que llegue desde afuera al puerto **`2121`** (por ejemplo), redirigilo a la IP `192.168.1.11` al puerto **`21`**.

### Opción 2: Cambiar el puerto interno de uno de los NAS
La otra opción es ir directamente a la interfaz de configuración del segundo NAS y decirle que su servicio FTP ya no corra en el puerto `21`, sino en el `2222` (o el que quieras).

Ahí mapeás en el router:
- Puerto externo `21` ➡️ NAS 1 (`192.168.1.10`) puerto `21`.
- Puerto externo `2222` ➡️ NAS 2 (`192.168.1.11`) puerto `2222`.

# Abrir un puerto

Si nosotros tenemos una web alojada en nuestra casa, ya sabemos que mediante un DDNS podriamos acceder a nuestro router desde afuera como sabemos. Ahora bien, esta web estaria siendo servida desde el puerto que queramos, pero como probablemente sea http, por defecto caeria en el `80` ahora bien, como se le indica al router que dicho ordenador tiene dicho servicio en dicho puerto? bueno, abriendo un puerto.

![[Pasted image 20260701040954.png]]
Se le explica al router que cuando alguien viene buscando tal puerto de un porgrama ejemplo una web http, debe ir al 80. al 80 de donde? bueno, de una ip x privada (la computadora que sirve esa web en el 80) 

De esta forma cuando desde afuera se quiera consulta el puerto 21 de la ip publica y se le pida dicho puerto al router, el router sabra que dicho puerto esta en tal ordenador con tal ip privada.

