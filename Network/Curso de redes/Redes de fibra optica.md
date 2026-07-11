# Cobre o filamento de vidrio

La diferencia fundamental entre un cable de fibra óptica y uno de cobre radica en cómo transmiten la información. Mientras que el cable de cobre utiliza impulsos de electricidad para enviar datos, la fibra óptica utiliza haces de luz o rayos láser. En informática, todo se reduce a ceros y unos, por lo que la fibra simplemente emite un pulso de luz o no lo emite para transmitir estos datos.

Un gran problema del cobre es que es muy sensible a las interferencias electromagnéticas. Cualquier campo magnético cercano, como el de un tubo fluorescente al encenderse, puede alterar los impulsos eléctricos y hacer que se pierdan datos. La fibra óptica, por el contrario, es dieléctrica, lo que significa que es totalmente inmune a estas interferencias magnéticas externas.

Esta diferencia técnica explica por qué el cobre tiene un límite práctico. Aunque puede manejar bien velocidades de hasta 10 gigabits por segundo, ir más allá resulta muy difícil debido a la pérdida de señal y los errores constantes en la transmisión. La fibra óptica sufre muchas menos pérdidas, permitiendo cubrir distancias de varios kilómetros con un solo cable y alcanzar velocidades altísimas en centros de 
datos, como 40, 100 o incluso 400 gigabits por segundo.

Además, la fibra tiene una ventaja increíble llamada multiplexación. Mientras que un cable de cobre solo puede llevar una señal eléctrica a la vez, un cable de fibra óptica puede enviar diferentes colores o señales de luz de forma simultánea a través del mismo hilo, multiplicando enormemente su capacidad de transmisión.

# Multimodo o Monomodo
## Monomodo
En cuanto a los tipos de cableado óptico, existen dos principales. El primero es el monomodo, que tiene un núcleo muy fino por donde la luz viaja de manera guiada y directa. Al no rebotar casi, tiene muy poca pérdida de señal y puede cubrir largas distancias. Este es el cable que las operadoras instalan para llevar internet desde la central hasta tu casa.
![[Pasted image 20260706180638.png]]

## Multimodo
El segundo tipo es el multimodo, que tiene un núcleo ligeramente más grueso. Aquí, la luz viaja rebotando por las paredes interiores del cable, zigzagueando. Esto genera mayor pérdida de señal y reduce la distancia máxima que puede cubrir, pero a cambio permite meter muchos más haces de luz simultáneos. Se suele usar mucho de forma interna para conectar equipos dentro de los centros de datos.
![[Pasted image 20260706180748.png]]


Finalmente, como los ordenadores y routers electrónicos no entienden de luz sino de electricidad, necesitamos unos aparatos llamados transceptores. Estos dispositivos se encargan de traducir la señal eléctrica del equipo en luz para que viaje por la fibra, y de volver a convertir la luz en electricidad cuando llega a su destino. También se menciona que existen diferentes tipos de conectores físicos en los extremos de los cables, como los llamados LC o SC.

## Multiplexacion
![[Pasted image 20260706182013.png]]
![[Pasted image 20260706182031.png]]
maginate que dos personas se comunican a la distancia encendiendo y apagando una linterna, como si fuera código morse. Esa sería una comunicación tradicional donde solo viaja un mensaje a la vez.

Ahora imaginate que en lugar de una sola persona, hay varias juntas enviando mensajes al mismo tiempo, pero cada una usa una linterna de un color distinto: una verde, una azul, una roja y una blanca. Del otro lado, hay varias personas mirando, pero cada una tiene la instrucción de prestarle atención únicamente a un color específico. De esta forma, podés enviar muchísimos mensajes en simultáneo sin que se crucen ni se mezclen.

En las redes de fibra óptica pasa exactamente lo mismo, pero en lugar de colores de linternas, se utilizan diferentes longitudes de onda de luz, a las que técnicamente se les llama "lambdas".

Para lograr esto de forma física, el proceso utiliza un componente que funciona como un prisma. Todas esas señales de luz de distintos "colores" entran a este prisma, el cual se encarga de fusionarlas en un solo haz de luz integrado, como si formaran una sola luz blanca.

Ese único rayo de luz combinado es el que viaja a lo largo del cable de fibra óptica.

Cuando la luz llega a su destino final, choca contra otro prisma que hace exactamente el trabajo inverso: agarra esa luz combinada y la vuelve a separar en sus colores originales. Gracias a esto, el equipo que recibe la información puede leer cada flujo de datos de forma totalmente independiente.

La gran ventaja de la multiplexación es que nos evita tener que instalar un cable físico distinto por cada comunicación. Con un solo hilo de fibra, los equipos pueden meter decenas o cientos de canales a la vez, multiplicando la capacidad de enviar información sin cambiar el cableado.

## Tranceptores
los equipos electrónicos como tu router o los switches de las empresas funcionan con electricidad, no entienden de luz. Por lo tanto, necesitamos un traductor en el medio, y ese es exactamente el trabajo del transceptor.

Estos aparatitos se enchufan directamente en los puertos de los equipos informáticos. Su tarea es agarrar la señal eléctrica del aparato y convertirla en un pulso de luz para que viaje por el cable de fibra óptica. Del otro lado, cuando les llega luz, la vuelven a transformar en electricidad para que el procesador pueda leer los datos. Vienen en distintos modelos según la velocidad que manejen, por ejemplo, los llamados SFP normales para 1 gigabit, o los SFP Plus para 10 gigabits.

## Conectores
Por otro lado están los conectores, que son básicamente las fichas de plástico que están en las puntas de los cables. A diferencia de los cables de red normales de cobre, que casi siempre usan la misma ficha estándar (el famoso RJ45), en el mundo de la fibra óptica hay un montón de formatos diferentes físicos.

Dos de los conectores más utilizados son el LC, que es un conector flaquito y pequeño que suele encajar en los transceptores y el SC, que es un poco más cuadradito y gordito. Este último es el típico conector que la compañía de internet te deja enchufado en el router de tu casa.

Finalmente, hay un detalle técnico muy importante en los conectores que es el tipo de pulido. El hilo de fibra que va por dentro es tan fino como un cabello humano, y la punta de ese cristal puede estar cortada de forma recta, redondeada o inclinada.

Para que la luz pase de un equipo a otro sin perder potencia ni rebotar hacia atrás, las dos puntas que se conectan tienen que tener exactamente el mismo tipo de corte. Para hacernos la vida más fácil y no tener que adivinar, los fabricantes usan códigos de colores en los plásticos de los conectores (generalmente verde o azul) para que sepamos de un vistazo qué tipo de pulido tienen y nos aseguremos de encajar siempre los correctos.

## Pulidos
Imaginá que cortás el cable a la mitad. Adentro de todas las fundas de plástico, en el centro exacto, hay un pelito de vidrio súper fino. Cuando en la fábrica le ponen el enchufe de plástico (el conector) en la punta, hacen que un milímetro de ese pelito de vidrio asome hacia afuera. El "pulido" es, pura y exclusivamente, la cara de ese pelito de vidrio que queda expuesta en la punta absoluta del cable. Es la superficie que tocás si pasaras el dedo por la punta del enchufe.

**¿Para qué sirve?** Sirve para solucionar el problema del "efecto espejo" y controlar hacia dónde rebota la luz. Para entenderlo, imaginá que estás a oscuras frente a una ventana de vidrio y prendés una linterna. Si te ponés bien de frente a la ventana y apuntás derecho (esto sería el pulido recto o azul), la luz choca contra el vidrio y te rebota directamente a los ojos, encandilándote.
**¿Cuándo entra en acción?** El pulido entra en juego única y exclusivamente en el momento en que enchufás el cable. Para que la internet pase de tu cable al router, la puntita de vidrio de tu cable y la puntita de vidrio de adentro del router tienen que pegarse físicamente, como si se dieran un beso. Si las dos caras son planas, se pegan perfecto. Si las dos caras están en diagonal, encajan perfecto. Pero si tratás de pegar una cara plana contra una en diagonal, queda un hueco de aire en el medio, la luz se escapa y te quedás sin internet.
![[Pasted image 20260706182629.png]]
**Entonces, ¿para qué sirve el cable de dos colores?** Sirve exactamente para hacer de puente seguro entre dos equipos que tienen puertos diferentes.

Imaginate esta situación muy común: el cable de fibra óptica que viene de la calle y entra a tu casa termina en una roseta con puerto verde (las operadoras aman el verde porque ese corte inclinado evita que la luz rebote hacia la calle y ensucie su red general). Pero resulta que vos te compraste un router de fibra muy sofisticado que tiene un puerto de entrada azul.

## Conversor de medios
![[Pasted image 20260706184604.png]]
un conversor de medios hace exactamente lo que su nombre indica, convierte el medio por el cual viaja la información. En este caso específico, se encarga de transformar una señal óptica de luz que viene por la fibra en una señal eléctrica para un cable de cobre tradicional, y viceversa.

Físicamente es una cajita pequeña e independiente que necesita estar enchufada a la corriente eléctrica para funcionar. De un lado tiene una ranura donde conectas el transceptor de fibra óptica, y del otro lado tiene el clásico puerto de red para enchufar un cable de red normal.

La principal ventaja de usar este conversor es que te soluciona el problema de los equipos. Si no tuvieras esta cajita, estarías obligado a comprar un switch grande y costoso con puertos de fibra integrados en ambos extremos solo para hacer esa conexión. Gracias al conversor, simplemente recibes la luz después de ese kilómetro de viaje, la cajita la traduce a electricidad en el acto, y de ahí sacas un cable normal de red hasta tu dispositivo final, uniendo ambos mundos de forma fácil.

# Preguntas
### 1. ¿Por qué existen tantos CONECTORES diferentes? (El formato físico)

El desarrollo de los conectores tiene que ver con la evolución de la tecnología, el espacio disponible y dónde se van a instalar:

- **Conector SC (Subscriber Connector):** Es más antiguo, cuadrado y un poco más grande. Se hizo muy popular porque es barato, robusto y fácil de enchufar ("push-pull"). Por su tamaño y resistencia, es el favorito de las operadoras de internet para instalar en las casas (en las rosetas de la pared).
- **Conector LC (Lucent Connector):** Es la evolución moderna. Es la mitad de grande que un SC y tiene una pestañita como los cables de red de las computadoras. ¿Por qué se inventó? Porque en los centros de datos gigantes, el espacio vale oro. Al ser más pequeño, permite enchufar el doble de cables de fibra en el mismo switch o servidor.
- **Conector FC (Ferrule Connector):** En lugar de encajar a presión, tiene una rosca (como los cables de antena de la tele). Se usa en entornos industriales o zonas con muchas vibraciones (como fábricas o trenes) para asegurarse de que el cable no se suelte jamás.

### 2. ¿Por qué existen distintos PULIDOS? (El rendimiento de la luz)

El pulido tiene que ver pura y exclusivamente con el rebote de la luz, un fenómeno que en redes se llama **Pérdida de Retorno**. Cuando la luz pasa de un conector a otro, una pequeña parte siempre choca y rebota hacia atrás, como si te miraras en un vidrio. Si mucha luz rebota hacia el equipo que la emitió, puede arruinar la señal o dañar el láser.

- **Pulido UPC (Azul - Corte Recto):** El corte es plano (con una curvatura microscópica). Es excelente y muy barato de fabricar. Se usa en la gran mayoría de las redes de datos normales. El problema es que, al ser recto, la luz que rebota vuelve directamente hacia atrás, justo al origen.
- **Pulido APC (Verde - Corte Inclinado a 8 grados):** Se inventó para solucionar el problema del rebote. Como el cristal está cortado en diagonal, cuando la luz choca y rebota, no vuelve hacia atrás por el centro del cable, sino que rebota "hacia los costados" y se pierde en el revestimiento del cable.

**¿Por qué las empresas de internet usan el Verde (APC) para tu casa?** Las conexiones de internet modernas que llegan a las casas (tecnología GPON) envían la señal de cientos de clientes por el mismo cable desde la central. Además, a veces mandan señales de video de televisión por cable a través de la misma fibra. Esas señales son increíblemente sensibles a los rebotes de luz. Si usaran conectores azules (UPC) en las casas de los clientes, la luz rebotaría desde miles de routers hacia la central de la operadora y colapsaría la red. El corte inclinado verde (APC) asegura que cualquier luz que rebote muera ahí mismo sin molestar al resto de la red.

### 3.  Por que no usan todos planos si son mas baratos y mejores
El problema es que el conector plano tiene un **defecto fatal** para un tipo específico de redes: el "efecto espejo" (el rebote de la luz hacia atrás).

Para entender por qué no podemos usar el plano en todos lados, imaginate este escenario:

**El problema de la calle (La red de tu barrio)** La empresa que te da internet (Movistar, Claro, Personal, etc.) no tira un cable único desde su central hasta tu casa. Ellos tiran un solo cable principal muy potente por tu cuadra y lo van "dividiendo" para repartirlo a tu casa, a la de tu vecino y a la de todo el barrio.

Si la operadora te instalara en tu casa un conector plano (azul):

1. El láser ultra potente de la central llega a tu router.
2. Como el corte es plano, una pequeña parte de esa luz potente choca de frente y rebota directo hacia atrás, regresando por el cable hacia la calle.
3. Ahora multiplicá esto por las 500 casas de tu barrio.

De repente, la central de la empresa de internet está recibiendo una avalancha de miles de pequeños rebotes de luz que vuelven todos por el mismo tubo. Ese rebote masivo hace dos cosas: "enceguece" a los equipos de la central (mezclando los datos y provocando microcortes) y, en el peor de los casos, el láser de la central se calienta tanto por recibir su propia luz rebotada que **se quema y se rompe**.

**La solución obligatoria** Para evitar que se caiga el internet de todo un barrio y se quemen equipos carísimos, las operadoras de internet están **obligadas** a usar el conector inclinado (verde) en las calles y en las casas. Al estar en diagonal, la luz que rebota en tu router se va hacia los costados y "muere" ahí mismo, sin regresar jamás a la central.

**En resumen:**

- **¿Se usan los planos (azules) la mayor parte del tiempo?** Sí. En el 90% de las conexiones internas de las empresas, oficinas, y centros de datos se usa el azul porque, como bien decís, es más barato y mejor para pasar la luz.
- **¿Por qué no se usan para todo?** Porque de la calle para afuera, si no usaran el inclinado (verde), los rebotes de luz de todas las casas se sumarían y destruirían la red de internet de la ciudad entera.