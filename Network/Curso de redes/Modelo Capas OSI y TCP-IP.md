# Modelo OSI "Ideal Teorico"
El modelo de capas osi se utiliza para entender de cierta forma el modo de entrega de los recursos dentro de las conexiones inalambricas. la idea principal es la abstraccion completa de un servicio en 7 capas diferentes donde cada una NO se preocupa de lo que sucedio antes o lo que sucedera despues mas alla de su propio trabajo.
- **La filosofía:** _"Diseñemos el sistema perfecto en papel y luego que la industria construya la tecnología adaptándose a él"._
- **Diferenciación conceptual clave:** Es un modelo **prescriptivo** y con una separación de funciones extremadamente estricta. Define de forma muy clara la diferencia entre tres conceptos: **Servicio** (qué hace la capa), **Interfaz** (cómo se comunica con la capa contigua) y **Protocolo** (cómo se comunican capas homólogas entre distintas máquinas).
- **Por qué tiene Capas de Sesión y Presentación:** OSI se pensó para redes abstractas donde el formateo de datos (Presentación) y el control de los diálogos/sincronización entre aplicaciones (Sesión) debían ser servicios independientes de la red. La realidad demostró que esto era burocrático y que las aplicaciones modernas prefieren manejar esto internamente.

![[Pasted image 20260703155039.png]]

1. **FISICA** es el hardware, nos va a decir los tipos de conectores, sus medidad, diametro, como debe ser, sus longitudes de ondas en cada cable, su potencia, entre otros en si, COMO ES SU COMUNICACION DENTRO DEL HARDWARE. LES VA A DECIR A LOS FABRICANTES COMO ES EL ESTANDAR DE CONEXIONES en hardware.
2. **ENLACE DE DATOS** asegura que los datos que van de un lugar a otro, lleguen bien. 
3. **RED** Topologia de la red, se sabe donde hay que enviar los datos, un agente de trafico que sabe donde enviar las cosas, ejemplo un router
4. **TRANSPORTE** Es cuando se establece la conexion entre el punto inicial y el punto final de un packete.
5. **SESION** ponerse de acuerdo como van a establecer la conexion ejemplo: como se llama una parte, la otra, el lenguaje que van a utilizar, por donde sera, como es decir, preparar la comunicacion.
6. **PRESENTACION** la forma en la que los datos se presentan, idioma, forma, lenguaje.
7. **APLICACION** es el software que utiliza el humano, la bandeja de entrada, la webapp donde dichos datos pasan hacia el ser que decide.

# Modelo TCP-IP "El enfoque practico"

![[Pasted image 20260703160520.png]]

- **La filosofía:** _"Construyamos algo que funcione ya, que sea resiliente (capaz de sobrevivir a fallos de nodos), y luego documentamos cómo funciona"._
- **Diferenciación conceptual clave:** Es un modelo **descriptivo**. No le importa la pureza teórica de las capas, sino la **eficiencia del software**. Por eso, fusiona las capas superiores (Aplicación, Presentación y Sesión) en una sola capa de Aplicación. Para TCP/IP, si una aplicación necesita encriptar datos (Presentación) o mantener una sesión, es problema del código de la aplicación, no de la pila de red.
- **La "Capa de Internet" como centro de gravedad:** En TCP/IP, la capa de Internet es intocable y simple (IP). El diseño sigue el **Principio de Extremo a Extremo (End-to-End)**: la inteligencia se deja en los extremos (las computadoras que corren TCP/Aplicación), mientras que el núcleo de la red (los routers) solo se encarga de mover paquetes de forma rápida y "tonta" (IP).

# Modelo Hibrido ''La realista''

![[Pasted image 20260703160645.png]]
- **La filosofía:** _"TCP/IP es lo que se usa en el mundo real, pero su capa inferior (Acceso a la Red) es un desastre conceptual porque mezcla hardware y software"._
- **Diferenciación conceptual clave:** En el TCP/IP original, la capa de _Acceso a la Red_ (o _Host-to-Network_) mete en la misma bolsa el direccionamiento físico (MAC), el entramado de datos (Data Link) y los cables, voltajes y ondas de radio (Física). El modelo híbrido **separa el software de red del hardware**.
- Conserva la simplicidad del modelo TCP/IP en la parte superior (dejando todo lo que es software de usuario en una sola capa de Aplicación), pero adopta la rigurosidad de OSI en la base para que un ingeniero pueda estudiar y diferenciar claramente un problema de software de enlace (como una colisión de tramas Ethernet) de un problema puramente físico (como la atenuación de un cable de fibra óptica).

# Ejemplo realista rapido
![[Pasted image 20260703162433.png]]

#### **Capa 7: Aplicación (Donde todo comienza)**

- **¿Qué pasa aquí?:** Es la interfaz directa con el usuario (el navegador web, el cliente de correo, la terminal). El usuario interactúa con una interfaz y genera **Datos puros** (por ejemplo, el texto de un mensaje o una petición HTTP `GET /index.html`).

- **Unidad de Medida (PDU):** Datos.
#### **Capa 6: Presentación (El traductor y cifrador)**

- **¿Qué pasa aquí?:** Como bien dices, aquí los datos se preparan para que el humano no tenga que ver código binario ni formatos extraños, y viceversa. Se encarga de la **sintaxis y semántica**. Si el dato se transmite de forma segura (por ejemplo, usando HTTPS), aquí es donde se aplica el **cifrado y descifrado** (TLS/SSL). También maneja la compresión y los formatos (indica si es un JPEG, un JSON, un MP3, etc.).

- **Unidad de Medida (PDU):** Datos.
#### **Capa 5: Sesión (El coordinador del diálogo) — _Con ejemplo_**

- **¿Qué pasa aquí?:** Esta capa abre, mantiene, coordina y cierra las conversaciones (sesiones) entre tu máquina y el servidor. Se asegura de que si hay varias pestañas o servicios abiertos, los datos de uno no se mezclen con los del otro.
    
- **El Ejemplo Prometido:** Imagina que estás descargando un archivo gigantesco de 10 GB de un servidor. Vas por el gigabyte 5 y, de repente, el Wi-Fi se corta por 30 segundos.
    
    - _Sin Capa de Sesión:_ La conexión se muere por completo y tendrías que volver a descargar los 10 GB desde cero.
        
    - _Con Capa de Sesión:_ Esta capa coloca "puntos de control" (checkpoints) cada 1 MB. Cuando el Wi-Fi vuelve, la Capa 5 habla con el servidor y le dice: _"Che, nos quedamos en el punto de control del GB 5, retomemos la conversación desde ahí"_. No pierdes lo que ya descargaste. Controla el diálogo y la sincronización.
        
- **Unidad de Medida (PDU):** Datos.
#### **Capa 4: Transporte (La segmentación y el direccionamiento lógico interno)**

- **¿Qué pasa aquí?:** Los datos de las capas superiores son demasiado grandes para enviarse de un solo golpe. Esta capa los **segmenta** (los corta en pedazos más chicos). A cada pedazo se le pega una cabecera (header) donde se inyectan los **Puertos de Origen y Destino** (por ejemplo, Puerto de origen aleatorio 54321 y Puerto de destino 443 para HTTPS). Esto permite saber a qué aplicación exacta dentro de la computadora va dirigido el flujo.
    
- **Unidad de Medida (PDU):** **Segmento** (si usas TCP) o **Datagrama** (si usas UDP).
#### **Capa 3: Red (El direccionamiento global y enrutamiento)**

- **¿Qué pasa aquí?:** El segmento baja a esta capa y se le adosa una nueva cabecera. Aquí es donde se le agregan las **Direcciones IP de Origen y de Destino**. Esta capa es la encargada de que el paquete sepa cómo viajar a través de internet pasando de router en router hasta llegar a la red de destino.
    
- **Unidad de Medida (PDU):** **Paquete**.
#### **Capa 2: Enlace de Datos (El direccionamiento local y control de errores)**

- **¿Qué pasa aquí?:** El paquete baja y se "empaqueta" dentro de una **Trama**. Aquí se le agregan las direcciones físicas: la **MAC de origen y la MAC de destino**.
    
    - _Detalle clave:_ A diferencia de la IP (que no cambia en todo el viaje por internet), las direcciones MAC cambian en cada salto (de tu PC al router, del router al proveedor, etc.). Además, al final de la trama se le agrega un campo de verificación (FCS) para asegurarse de que los datos no se corrompan en el cable.
        
- **Unidad de Medida (PDU):** **Trama** (Frame).
#### **Capa 1: Física (La transmisión real)**

- **¿Qué pasa aquí?:** La trama se descompone por completo en su expresión más pura: **BITS (0s y 1s)**. Esta capa se encarga de convertir esos bits en señales eléctricas (voltaje por cable de cobre), impulsos de luz (fibra óptica) o frecuencias electromagnéticas/hercios (Wi-Fi/Radio). El medio físico transporta estas señales hasta el próximo dispositivo.

- **Unidad de Medida (PDU):** **Bits**.

