NFS (Network File System) es un sistema que permite que una máquina exponga directorios para que otras los usen como si fueran parte de su propio sistema de archivos. En lugar de copiar archivos, el cliente los monta remotamente y el kernel se encarga de leerlos y escribirlos a través de la red. En configuraciones antiguas o mal aseguradas, el control de acceso se basa solo en la IP del cliente, lo que lo vuelve muy peligroso desde el punto de vista de seguridad.

Cuando NFS se expone usando RPC, aparece el servicio rpcbind escuchando en el puerto 111. Ese puerto no sirve archivos ni monta nada, solo actúa como un registro: los clientes le preguntan qué puertos está usando cada servicio RPC. Por eso, al enumerar con nmap y rpcinfo, debajo del 111 aparecen muchos otros puertos asociados a distintos programas RPC que forman el ecosistema de NFS.

El grupo de puertos del programa 100000 corresponde a rpcbind mismo. Escucha en 111 usando TCP y UDP, tanto en IPv4 como en IPv6. Su única función es responder consultas del tipo “el programa X versión Y está escuchando en tal puerto”. Una vez que el cliente obtiene esa información, rpcbind deja de intervenir.

El grupo del programa 100003 corresponde a NFS propiamente dicho. Normalmente usa el puerto 2049 y es donde ocurre el tráfico real de archivos: lectura, escritura, listados de directorios y transferencias de datos. Es el puerto crítico, porque si está mal configurado permite acceder directamente al contenido exportado.

El grupo del programa 100005 corresponde a mountd. Este servicio decide qué directorios están exportados y qué clientes pueden montarlos. Usa puertos dinámicos que cambian en cada arranque, por eso rpcbind es necesario para descubrirlos. Herramientas como showmount hablan con mountd para listar los exports disponibles. En NFSv3, sin mountd no se puede montar un recurso.

El grupo del programa 100021 corresponde a nlockmgr, el gestor de bloqueos de archivos. Se usa cuando varios clientes acceden al mismo archivo para evitar escrituras simultáneas. Funciona de manera transparente para el usuario y suele usar puertos dinámicos. No suele ser el objetivo directo de un ataque, pero confirma que el servicio NFS está completo.

El grupo del programa 100227 corresponde a nfs_acl. Este servicio maneja listas de control de acceso extendidas (ACLs) y se comunica por el mismo puerto 2049 que NFS. No transfiere archivos, solo valida permisos más finos cuando el sistema los utiliza.

Al enumerar con nmap usando scripts y detección de versiones, por ejemplo:

`sudo nmap 10.129.14.128 -p111,2049 -sV -sC`

se detecta rpcbind en 111 y, gracias al script rpcinfo, se listan todos los programas RPC registrados y los puertos reales donde escuchan. Esto permite descubrir servicios que no aparecen en un escaneo básico de puertos.

```bash
sudo nmap --script nfs* 10.129.14.128 -sV -p111,2049

Starting Nmap 7.80 ( https://nmap.org ) at 2021-09-19 17:37 CEST
Nmap scan report for 10.129.14.128
Host is up (0.00021s latency).

PORT     STATE SERVICE VERSION
111/tcp  open  rpcbind 2-4 (RPC #100000)
| nfs-ls: Volume /mnt/nfs
|   access: Read Lookup NoModify NoExtend NoDelete NoExecute
| PERMISSION  UID    GID    SIZE  TIME                 FILENAME
| rwxrwxrwx   65534  65534  4096  2021-09-19T15:28:17  .
| ??????????  ?      ?      ?     ?                    ..
| rw-r--r--   0      0      1872  2021-09-19T15:27:42  id_rsa
| rw-r--r--   0      0      348   2021-09-19T15:28:17  id_rsa.pub
| rw-r--r--   0      0      0     2021-09-19T15:22:30  nfs.share
|_
| nfs-showmount: 
|_  /mnt/nfs 10.129.14.0/24
| nfs-statfs: 
|   Filesystem  1K-blocks   Used       Available   Use%  Maxfilesize  Maxlink
|_  /mnt/nfs    30313412.0  8074868.0  20675664.0  29%   16.0T        32000
| rpcinfo: 
|   program version    port/proto  service
|   100000  2,3,4        111/tcp   rpcbind
|   100000  2,3,4        111/udp   rpcbind
|   100000  3,4          111/tcp6  rpcbind
|   100000  3,4          111/udp6  rpcbind
|   100003  3           2049/udp   nfs
|   100003  3           2049/udp6  nfs
|   100003  3,4         2049/tcp   nfs
|   100003  3,4         2049/tcp6  nfs
|   100005  1,2,3      41982/udp6  mountd
|   100005  1,2,3      45837/tcp   mountd
|   100005  1,2,3      47217/tcp6  mountd
|   100005  1,2,3      58830/udp   mountd
|   100021  1,3,4      39542/udp   nlockmgr
|   100021  1,3,4      44629/tcp   nlockmgr
|   100021  1,3,4      45273/tcp6  nlockmgr
|   100021  1,3,4      47524/udp6  nlockmgr
|   100227  3           2049/tcp   nfs_acl
|   100227  3           2049/tcp6  nfs_acl
|   100227  3           2049/udp   nfs_acl
|_  100227  3           2049/udp6  nfs_acl
2049/tcp open  nfs_acl 3 (RPC #100227)
MAC Address: 00:00:00:00:00:00 (VMware)

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 0.45 seconds
```

Después, al usar:

`showmount -e 10.129.14.128`

el cliente consulta primero a rpcbind para saber dónde está mountd y luego se conecta a mountd para pedir la lista de directorios exportados. La salida muestra qué rutas se comparten y qué rangos de IP están autorizados a montarlas. En este caso, el acceso estaba permitido para toda la red 10.129.14.0/24, sin autenticación adicional.

Con esa información, se puede montar el recurso NFS desde el cliente:

`mkdir target-NFS sudo mount -t nfs 10.129.14.128:/ ./target-NFS/ -o nolock`

El montaje hace que el sistema remoto aparezca como un directorio local. La opción nolock evita interactuar con nlockmgr, lo que simplifica el montaje y evita errores en entornos de laboratorio o CTF. A partir de ese momento, el tráfico real ocurre por el puerto 2049 y rpcbind o mountd ya no participan.

Una vez montado, al listar el contenido:

`tree .`

se accede directamente a los archivos expuestos por el servidor NFS. En este caso aparecieron claves SSH dentro del share, lo que demuestra el impacto real de una mala configuración: NFS permitió acceder a material sensible sin credenciales, solo por pertenecer al rango de IP autorizado.

En conjunto, todo el flujo es: rpcbind en 111 sirve para descubrir servicios, mountd autoriza y enumera los exports, NFS en 2049 entrega los archivos, y servicios auxiliares como nlockmgr y nfs_acl se encargan de coordinación y permisos. En un entorno inseguro, esta cadena permite pasar de una simple enumeración de puertos a acceso directo a archivos críticos del sistema.

