Mac significa **Media Access Control**
Es una direccion que viene ne cada targeta de red
Es una direccion unica por targeta de red en el mundo. Es como su DNI su ID

Mac es un codigo formado por 48 bits, formado de 6 parejas sexagesimales.

Cada fabricante tiene un OUI que es basicamente los 3 primeros pares del MAC.

![[Pasted image 20260704031427.png]]

Podria pasar que Samsung usa en sus computadoras una targeta de red de otra compania, entonces el OUI seria de esa compania fabricante de la targeta
En la web podemos saber solo poniendo la mac, de que fabricante es, mas bien no su dispositivo.
https://www.wireshark.org/tools/#oui-lookup

1. **Tres primeros pares** fabricante de la targeta de red
2. **Tres segundos pares** identificador del dispositivo dentro del fabricante.

![[Pasted image 20260704032048.png]]
Dentro de la capa dos, en la trama, van las dos MAC

1. MAC de la computadora que envia
2. MAC del primer nodo por el que debe pasar el packete
3. cuando pasa al primer nodo se anota la MAC de ese nodo y se envia con la MAC del nodo siguiente, y asi hasta que llegue a la computadora que debe recibirlo

# Switches y Flooding (Inundación)

![[Pasted image 20260704033224.png]]

Tenemos un switch A y un switch B conectados entre sí. Al switch A están conectadas directamente cuatro computadoras que son la MAC A la MAC B la MAC C y la MAC D. Por otro lado al switch B están conectadas las computadoras MAC E y la MAC F.

Cuando recién se enciende toda esta red ningún switch sabe absolutamente nada de quién está conectado en qué puerto. Están totalmente en blanco.

Si la computadora MAC A quiere enviarle un mensaje por primera vez a la computadora MAC F pasa lo siguiente. La MAC A manda el paquete hacia el switch A. Como el switch A no tiene idea de dónde queda la MAC F lo que hace es agarrar ese mensaje y mandárselo a todo el mundo es decir hace una inundación por todos sus puertos. Le llega a la MAC B a la MAC C a la MAC D y también viaja por el cable hacia el switch B.

La MAC B la MAC C y la MAC D reciben el mensaje pero como ven que no es para ellas lo descartan y no contestan nada. Mientras tanto el mensaje llega al switch B. El switch B revisa su propia tabla y como tampoco sabe dónde está la MAC F repite la misma historia del switch A agarra el mensaje y lo inunda por todos sus puertos mandándoselo a la MAC E y a la MAC F.

La MAC E lo descarta porque no es para ella pero la MAC F dice este mensaje sí es para mí y responde. En el momento exacto en que la MAC F responde el switch B aprende algo clave ve por qué cable entró esa respuesta y dice perfecto la MAC F está en mi puerto dos. Al mismo tiempo el switch B manda la respuesta de vuelta hacia el switch A y cuando el switch A la recibe dice genial la MAC F se alcanza saliendo por mi puerto uno que es donde tengo colgado al switch B.

Ahora la red ya aprendió un par de cosas. Si en ese momento la computadora MAC E quiere enviarle un mensaje a la MAC B pasa un proceso similar pero al revés. La MAC E manda el mensaje al switch B. Como el switch B todavía no sabe dónde está la MAC B lo inunda lo manda a la MAC F y se lo manda al switch A. El switch A como tampoco tiene en su tabla todavía a la MAC B hace lo mismo lo inunda a la MAC B a la MAC C y a la MAC D. En cuanto la MAC B responda el switch A va a anotar en su tabla que la MAC B está en su puerto correspondiente y el switch B va a anotar que para llegar a la MAC B tiene que mandar las cosas a través del switch A.

1. Tenemos que tener en cuenta que los switches solamente pueden completar su tabla con peticiones de origen es decir cuando una MAC le envia algo, no cuando el switch se lo envia a la MAC.
2. La tabla MAC del switch es **dinamica**, los registros CADUCAN

## Ventajas del switch contra el HUB

1. Swithces pro tienen PORT MIRRORING que es para poder de cierta forma sniffear lo que pasa entre una conexion de dos MACs, teniendo una tercera
2. El hub envia a todos los puertos, no elije y tampoco tiene tabla de MACs