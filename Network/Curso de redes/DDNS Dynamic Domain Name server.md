Servicio que muchos equipos traen de serie por ejemplo los NAS o los Routers de gama media.
Como tu IP pública cambia cada vez que el router se reinicia o cada cierta cantidad de días, sería imposible conectarte a tu casa desde afuera de forma fija. Ahí es donde entra **No-IP, DynDNS o DuckDNS**.

El sistema opera en un bucle cerrado de tres pasos:

1. **El Reporte del Router (El Informante):** Vos configurás tu cuenta de DynDNS adentro de la página de administración de tu propio router. A partir de ese momento, el router se convierte en un "informante". Cada vez que tu proveedor de internet (sea Personal, Movistar, etc.) te cambia la IP pública, el router lo detecta al toque, se conecta a los servidores de DynDNS y les dice: _"Che, mi nueva IP pública ahora es la `181.xx.xx.xx`"_.
2. **La Actualización del Registro:** El servidor de DynDNS recibe el aviso y actualiza al instante su "agenda" (su registro DNS). A partir de ese milisegundo, asocia el nombre `micasapoint.ddns.net` con tu nueva IP.
3. **La Consulta desde el Exterior:** Cuando vos estás en la calle con el celular (en la red de datos 4G/5G) y querés entrar a tu servidor FTP o a tus archivos, ponés en la aplicación: `micasapoint.ddns.net`. Tu celular le pregunta al DNS global, este resuelve que ese dominio apunta a tu IP pública actual, y el paquete viaja directo a la puerta de tu router.

# Los mas conocidos


Estos proveedores son tan conocidos que **vienen preconfigurados de fábrica en el 99% de los routers** (TP-Link, ASUS, Cisco, etc.). No necesitás instalar scripts raros; ponés usuario y contraseña en el router y sale andando.

- **No-IP:** El rey indiscutido del mercado residencial.
    
    - _Plan Gratis:_ Te deja crear hasta 3 hostnames (ej: `tu-casa.ddns.net`).
        
    - _La contra:_ En el plan gratuito te obligan a hacer clic en un mail de confirmación cada 30 días para mantener el dominio activo.
        
- **Dynu:** De las mejores alternativas a No-IP. Su plataforma es súper robusta.
    
    - _Plan Gratis:_ Te da hasta 4 dominios propios de ellos, pero lo mejor es que **te permite usar un dominio propio tuyo (`.com`, `.net`) gratis** con DDNS. Los hostnames no vencen nunca.
        

### 2. Los Técnicos (Ideales para Scripts, Docker o Linux)

Si te gusta automatizar todo vía terminal, usar una Raspberry Pi, contenedores de Docker o setups personalizados, estos son los más limpios y sin vueltas:

- **Duck DNS:** Un proyecto mantenido por la comunidad que corre sobre la infraestructura de Amazon AWS.
    
    - _Plan Gratis:_ 100% gratuito. Te deja crear hasta 5 subdominios bajo `duckdns.org`.
        
    - _Cómo se actualiza:_ Te da un "token" y se actualiza con una simple línea de comando (`curl`) o un contenedor de Docker básico. Cero publicidad, cero vencimientos.
        
- **FreeDNS (Afraid.org):** Uno de los servicios más viejos y respetados de internet. Su interfaz parece de los años 90, pero es un misil.
    
    - _Plan Gratis:_ Te permite elegir subdominios entre miles de dominios que otros usuarios comparten (tienen una lista gigante). No requiere confirmaciones molestas.
        

### 3. La opción "Power User" (Registradores con API)

Si ya compraste un dominio propio en algún registrador, no necesitás un servicio de DDNS externo de terceros. Podés usar la API de la misma plataforma para que tu router (o un script) actualice el registro `A` directamente.

- **Cloudflare:** No es un servicio de DDNS tradicional, pero al ser un gestor de DNS tan potente, tiene una API gratuita. Podés configurar un contenedor de Docker o script (como `cloudflare-ddns`) en tu red para que actualice la IP de tu dominio propio al instante. Es ultra seguro y cuenta con protección contra ataques DDoS.
    
- **Namecheap / CloudNS:** Ambos registradores ofrecen soporte nativo y gratuito de Dynamic DNS para los dominios que tengas comprados con ellos.

# 