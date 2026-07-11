## Introduccion
RDP es un protocolo de Microsoft para **acceso remoto a sistemas Windows mediante GUI**, transmitiendo pantalla y control de forma cifrada. Opera en la **capa de aplicación**, usa normalmente **TCP 3389** y opcionalmente **UDP 3389**.

Para que funcione, firewalls y NAT deben permitir el acceso: el cliente necesita la **IP pública** del servidor y **port forwarding** si hay NAT.

Desde Windows Vista, RDP soporta **TLS/SSL**, protegiendo los datos y el login. El problema es que muchos sistemas aceptan **cifrado débil** y usan **certificados autofirmados**, lo que impide verificar la identidad real del servidor y facilita ataques tipo MITM (advertencias ignoradas por usuarios).

El servicio RDP viene **instalado por defecto en Windows Server**, se habilita desde Server Manager y, por defecto, solo permite conexiones con **Network Level Authentication (NLA)**, que añade una capa previa de autenticación.

Idea clave: RDP es potente y común, pero mal configurado o expuesto directamente a Internet es un vector clásico de ataque.

### Nmap
```shell-session
nmap -sV -sC 10.129.201.248 -p3389 --script rdp*
```


### Protocolos RDP para linux

xfreerdp
```
xfreerdp /v:<target-IP> /u:<username> /p:<password>
```

remmina
es una aplicación de escritorio con GUI, útil para uso cotidiano o si querés guardar perfiles de conexión.


