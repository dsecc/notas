
## Conceptos

SMB (Server Message Block) es un protocolo cliente-servidor que regula el acceso a archivos, directorios y otros recursos de red como impresoras. Permite que los clientes se comuniquen con otros participantes en la misma red para acceder a servicios compartidos. En redes IP, utiliza TCP para establecer una conexion mediante un apreton de manos de tres vias antes de transferir datos.

Samba es una implementacion alternativa del servidor SMB desarrollada para sistemas operativos basados en Unix. Permite la comunicacion multiplataforma entre Linux y Windows. Utiliza dos demonios principales: smbd para los servicios de archivos e impresion, y nmbd para implementar servicios de mensajes NetBIOS.

CIFS (Common Internet File System) es un dialecto de SMB, una implementacion especifica creada por Microsoft. Se considera una version antigua que se alinea principalmente con SMB 1.0. Mientras que CIFS opera exclusivamente sobre el puerto TCP 445, las conexiones SMB que pasan por Samba hacia servicios NetBIOS antiguos utilizan los puertos TCP 137, 138 y 139.

NetBIOS (Network Basic Input/Output System) es una API desarrollada por IBM para conectar y compartir datos entre computadoras. En este entorno, cada maquina necesita registrar un nombre unico para ser identificada en la red.

RPC (Remote Procedure Call) es un concepto central para realizar estructuras operativas compartidas en arquitecturas cliente-servidor. Permite ejecutar funciones en un servidor remoto pasando parametros y recibiendo valores de retorno

En una auditoria o uso cotidiano, estos protocolos trabajan juntos: NetBIOS identifica el nombre del host, SMB transporta los archivos y RPC permite la administracion remota del servidor.

Para enumerar el servicio y obtener el banner de version del servidor: ``nmap -v -sV -p139,445 <IP>


## Comandos y Sintaxys

SMB / SAMBA
`smbclient -L //<IP> -N`
Lista los recursos compartidos (shares) SMB disponibles sin autenticación.
`smbclient //<IP>/<share> -N`
Se conecta a un recurso compartido SMB específico sin credenciales.
`smbclient //<IP>/<share> -U <user>`
Accede a un share SMB autenticándose con un usuario.

rpcclient
`rpcclient -U "" <IP>`
Conecta al servicio RPC sin autenticación (null session).
`enumdomusers`
Enumera los usuarios del dominio.
`enumdomgroups`
Enumera los grupos del dominio.
`queryuser <RID>`
Obtiene información detallada de un usuario específico.
`querygroup <RID>`
Obtiene información detallada de un grupo.
`getdompwinfo`
Devuelve la política de contraseñas del dominio.

nmap (SMB)
`nmap -p 445 <IP>`
Detecta si el puerto SMB está abierto.
`nmap -p 445 --script smb-protocols <IP>`
Enumera las versiones de SMB soportadas
`nmap -p 445 --script smb-security-mode <IP>`
Muestra el modo de seguridad SMB (firma, autenticación).
`nmap -p 445 --script smb-enum-shares <IP>`
Enumera los recursos compartidos SMB.
`nmap -p 445 --script smb-enum-users <IP>`
Enumera usuarios vía SMB.

crackmapexec (SMB)
`crackmapexec smb <IP>`
Detecta el sistema operativo, dominio y configuración SMB.
`crackmapexec smb <IP> -u '' -p ''`
Prueba acceso SMB con null session.
`crackmapexec smb <IP> -u <user> -p <pass>`
Valida credenciales contra SMB.
`crackmapexec smb <IP> --shares`
Enumera shares SMB accesibles.
`crackmapexec smb <IP> --users`
Enumera usuarios del dominio.

smbmap
 `smbmap -H <IP>`
Enumera shares SMB y permisos asociados.
`smbmap -H <IP> -u <user> -p <pass>`
Enumera shares autenticándose con credenciales.
`smbmap -H <IP> -r <share>`
Lista recursivamente el contenido de un share.
`smbmap -H <IP> --download <ruta>`
Descarga un archivo desde un share SMB.

enum4linux-ng
`enum4linux-ng <IP>`
Ejecuta enumeración completa SMB (usuarios, grupos, shares, políticas).
`enum4linux-ng -A <IP>`
Realiza enumeración agresiva (todas las pruebas disponibles).
`enum4linux-ng -u <user> -p <pass> <IP>`
Enumera SMB usando credenciales válidas.

