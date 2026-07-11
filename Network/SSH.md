## Introduccion
La administración remota en Linux es esencial porque permite gestionar servidores sin acceso físico, manteniendo el mismo entorno de trabajo. Estos servicios están presentes en casi todos los servidores públicos y, por eso mismo, son objetivos prioritarios en pentesting: una mala configuración puede dar acceso rápido al sistema.

SSH es el estándar para esto. Proporciona una conexión cifrada sobre TCP 22 y evita la interceptación de datos. Es multiplataforma y su implementación más común es OpenSSH. Existen dos versiones del protocolo: SSH-1 (obsoleto e inseguro, vulnerable a MITM) y SSH-2, que es el estándar actual por mejoras en cifrado, estabilidad y seguridad.

SSH no solo sirve para acceder a una shell: permite ejecutar comandos remotos, transferir archivos y hacer port forwarding. Para ello requiere autenticación. OpenSSH soporta varios métodos, pero el más relevante es la autenticación por clave pública.

En la autenticación por clave pública, primero el cliente verifica la identidad del servidor mediante su host key. El único momento crítico es la primera conexión (trust on first use). Luego, el cliente se autentica usando un par de claves: la privada queda solo en el equipo local y está protegida por una passphrase; la pública se almacena en el servidor. El servidor lanza un desafío criptográfico que solo puede resolverse con la clave privada correcta. Esto elimina la necesidad de enviar contraseñas y reduce drásticamente el riesgo de fuerza bruta. Además, una vez cargada la clave, se puede acceder a múltiples servidores en la misma sesión.

La configuración por defecto de OpenSSH es mínima, pero no inocua. Por ejemplo, X11Forwarding viene habilitado y en el pasado tuvo vulnerabilidades graves. Muchas opciones críticas están comentadas y dependen de configuración manual.

Configuraciones peligrosas comunes incluyen:

- PasswordAuthentication enabled → permite ataques de fuerza bruta.
- PermitEmptyPasswords → trivialmente explotable.
- PermitRootLogin → acceso directo al objetivo más valioso.
- Protocol 1 → criptografía rota.
- X11Forwarding, AllowTcpForwarding, tunneling → amplían la superficie de ataque.
- DebianBanner → filtrado de información.

Permitir autenticación por contraseña es especialmente riesgoso porque los usuarios reutilizan patrones débiles y predecibles. Los ataques modernos no prueban al azar: mutan contraseñas basándose en comportamiento humano.

Conclusión implícita: SSH es seguro por diseño, pero inseguro por mala configuración. Desde un enfoque ofensivo, es un vector atractivo. Desde un enfoque defensivo, claves públicas, deshabilitar contraseñas y reducir funcionalidades son obligatorios.

## ssh-audit
Comprueba la configuración del lado del cliente y del servidor, y muestra información general, así como qué algoritmos de cifrado siguen utilizando el cliente y el servidor.

```shell-session
git clone https://github.com/jtesta/ssh-audit.git && cd ssh-audit

./ssh-audit.py 10.129.14.132
```

## Rsync

