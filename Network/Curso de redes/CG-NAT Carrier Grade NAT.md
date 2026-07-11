El verdadero router no es el nuestro, es el que tiene la operadora, por eso no podemos abrir puertos.

La idea del cgnat es una idea de los ISP para poder tener muchas ips nuevas dentros de IPs externas reales.
# Sin CG-NAT
![[Pasted image 20260703012226.png]]

# Con CG-NAT
![[Pasted image 20260703012335.png]] 
La ip publica se comparte con otros clientes de la operadora ISP que tenemos.

![[Pasted image 20260703011903.png]]
se puede ver como con traceroute, al intentar llega desde un dispositivo en el cgnat hacia nuestra ip publica (la wab) da 3 saltos
1. nuestro propio router
2. el router real, el gateway.
3. la ip publica, destino.
# Cuestiones del CG-NAT
1. La ip del gateway NO es la del router.
2. Suelen decir NAT desactivado por que el que tiene la capacidad es el router real de la compania, el que tiene el gateway
3. Los DNS personalizados se cambian a default cuando reinician el router.
4. Podriamos abrir puertos pero no van a funcionar, lo mismo con una DMZ
5. Da mas saltos entre nodos para llegar a otros lados.
