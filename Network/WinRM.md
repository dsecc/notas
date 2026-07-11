## Introduccion
WinRM es el **protocolo de administración remota por línea de comandos de Windows**, integrado en el sistema y basado en **SOAP**. Debe **habilitarse y configurarse explícitamente** (en clientes desde Windows 10).

Funciona sobre **TCP 5985 (HTTP)** y **5986 (HTTPS)**, reemplazando el uso antiguo de los puertos 80/443 por motivos de seguridad.

WinRM usa **WinRS (Windows Remote Shell)** para **ejecutar comandos arbitrarios** en sistemas remotos. WinRS viene incluido por defecto desde Windows 7.

Funciones clave de Windows modernas —como **PowerShell Remoting** y la **recolección centralizada de eventos**— dependen de WinRM.  
Está **habilitado por defecto desde Windows Server 2012**, pero en versiones anteriores requiere configuración manual y reglas de firewall.

## Nmap
```shell-session
nmap -sV -sC 10.129.201.248 -p5985,5986 --disable-arp-ping -n
```

## Evil-winrm
```shell-session
evil-winrm -i 10.129.201.248 -u Cry0l1t3 -p P455w0rD!
```
