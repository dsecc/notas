# Basics
Virtual Local Area Network es el equivalente a la separacion de redes fisica pero de forma logica, por lo tanto virtual.

Red fisica:
![[Pasted image 20260707181951.png]]

Red Logica
![[Pasted image 20260707182032.png]]

## Ventajas

1. Seguridad mejorada: Al segmentar la red, los dispositivos de una VLAN no pueden comunicarse directamente con los de otra, aunque compartan el mismo switch físico. Esto permite aislar datos confidenciales de departamentos sensibles (como Finanzas o Recursos Humanos) del tráfico general o de usuarios invitados.
2. Reducción del tráfico de Broadcast: En una red convencional, los paquetes de broadcast se envían a todos los dispositivos conectados, lo que degrada el rendimiento a medida que la red crece. Las VLANs limitan este tráfico solo a los miembros de esa red virtual específica, optimizando el ancho de banda.
3. Flexibilidad y facilidad de administración: Permiten agrupar a los usuarios por función o departamento en lugar de por su ubicación física. Si un empleado cambia de oficina o de piso, su reasignación de red se realiza mediante software en el switch, sin necesidad de cambiar cables físicos.
4. Reducción de costos: Se pueden crear múltiples redes independientes utilizando la misma infraestructura de hardware (switches y cableado), lo que evita tener que comprar equipos físicos adicionales para cada grupo de trabajo.
5. Calidad de Servicio (QoS): Es más sencillo priorizar el tráfico crítico. Por ejemplo, se puede asignar una VLAN exclusiva para la telefonía IP (VoIP), asegurando que las llamadas tengan prioridad y no sufran cortes por el tráfico de datos común.

## Desventajas

1. Complejidad en la configuración: Diseñar y mantener una red con múltiples VLANs requiere personal técnico calificado. Un error en el etiquetado de los puertos o en la configuración de los enlaces troncales (Trunks) puede dejar a sectores enteros incomunicados o crear brechas de seguridad.
2. Dependencia de enrutamiento Inter-VLAN: Debido a que las VLANs aíslan el tráfico en la Capa 2, si dos dispositivos en redes virtuales distintas necesitan comunicarse, el tráfico debe viajar obligatoriamente a un dispositivo de Capa 3 (un router o switch Layer 3) para ser enrutado. Esto puede generar cuellos de botella si el router no tiene la capacidad suficiente.
3. Punto único de falla: Aunque las redes estén divididas de forma lógica, siguen dependiendo del mismo hardware real. Si el switch físico principal falla, todas las VLANs configuradas en él dejarán de funcionar al mismo tiempo.
4. Riesgos de seguridad específicos: Si la infraestructura no está correctamente protegida, las VLANs son vulnerables a ataques específicos como el VLAN Hopping (salto de VLAN), donde un atacante logra enviar paquetes modificados para saltar de una red a otra saltándose las restricciones del router.
5. Requisito de hardware compatible: Para implementar VLANs es obligatorio utilizar switches administrables que soporten el estándar correspondiente (IEEE 802.1Q). Los switches económicos o domésticos no entienden estas etiquetas y descartan el tráfico, lo que incrementa el costo inicial de la red.

# Puertos

## Tagged
Un puerto **Tagged** es aquel que **mantiene, respeta y exige la etiqueta de la VLAN** en las tramas que pasan a través de él.
1. Se conectan a dispositivos inteligentes que saben lo que es una VLAN como otro switch, un router o un firewall.
2. El dispositivo envia mediante un puerto una trama etiquetada, por el otro lado la recibe otro dispositivo inteligente que lee la etiqueta y sabe a que VLAN pertenece dicha trama y la distribuye adecuadamente.
3. Un puerto Tagged puede transportar el tráfico de **múltiples VLANs simultáneamente** a través de un único cable físico, manteniendo la separación lógica entre ellas.
## Untagged
Un puerto **Untagged** es aquel donde el tráfico sale y entra **sin ninguna etiqueta de VLAN**. Es el puerto estándar que se conecta a los dispositivos finales.

1. Se conecta a dispositivos finales que no entienden de VLANs
2. Al ser el switch quien divide la vlan, una vez que decide a donde la va a enviar, le quita la etiqueta de VLAN y se la envia a ese dispositivo final
3. Cuando la computadora envia datos sin etiqueta al switch y este recibe en un puerto que segun su configuracion interna sabe que pertenece a una VLAN o a otra y le asigna la etiqueta de la misma.

## Trunk
![[Pasted image 20260707200152.png]]
Un **Trunk** (o enlace troncal) es, básicamente, el nombre técnico que se le da a la **conexión física y lógica que está configurada para transportar el tráfico de múltiples VLANs simultáneamente** entre dos dispositivos de red.

1. **Etiquetado (Tagging):** El protocolo estándar que se usa casi de forma universal para el trunking es el **IEEE 802.1Q** (a veces llamado simplemente _Dot1q_).
2. **El viaje de los datos:** Cuando una PC de la VLAN 10 en el Piso 1 envía un paquete a una PC de la VLAN 10 en el Piso 2, el switch del Piso 1 recibe el paquete, le agrega el "Tag" que dice _VLAN 10_, y lo manda por el enlace Trunk.
3. **La recepción:** El switch del Piso 2 recibe el paquete a través de su propio puerto Trunk, lee la etiqueta, ve que pertenece a la VLAN 10, le remueve la etiqueta (porque va hacia un puerto _Untagged_ de destino) y se lo entrega a la PC correspondiente.

## La VLAN Nativa (Native VLAN)
Por defecto, todo el tráfico que viaja por un Trunk tiene que estar etiquetado (Tagged). Sin embargo, si por alguna razón llega al Trunk una trama de datos que **no tiene ninguna etiqueta**, el switch no la descarta; en su lugar, asume que pertenece a la "VLAN Nativa".

1. Por defecto en la mayoría de los equipos (como Cisco), la VLAN Nativa es la **VLAN 1**.
2.  **Buenas prácticas de seguridad:** En entornos profesionales, se recomienda cambiar la VLAN Nativa por una VLAN que no se use para datos de usuarios (por ejemplo, una VLAN 999 sin acceso a nada) para mitigar vulnerabilidades y ataques como el _VLAN Hopping_.

![[Pasted image 20260707201034.png]]
## Red mas compleja

![[Pasted image 20260707201102.png]]

# VLAN Wifi
