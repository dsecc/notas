## ¿Qué es SNMP?

**SNMP (Simple Network Management Protocol)** es un protocolo de **monitoreo y gestión de dispositivos de red**.

Se usa principalmente en **entornos empresariales** para:

- Supervisar el estado de routers, switches, servidores, impresoras de red, firewalls y algunos dispositivos IoT industriales.
    
- Obtener métricas como tráfico, uso de CPU, memoria, errores de red, temperatura, estado de interfaces, etc.
    
- Recibir alertas automáticas (traps) cuando ocurre un evento importante.
    

SNMP **no está pensado para el usuario final**, sino para administradores de red.

---

## ¿Qué dispositivos usan SNMP y por qué?

- **Routers y switches**: para ver tráfico, puertos activos, errores, caídas.
    
- **Servidores**: para monitorear recursos (CPU, RAM, discos).
    
- **Dispositivos IoT industriales** (cámaras IP profesionales, sensores, UPS, PLCs): para monitoreo centralizado.
    

En redes grandes, usar SNMP es más eficiente que usar una app distinta por cada dispositivo.

---

## ¿Cómo se usa SNMP en la práctica?

- El **dispositivo** (router, switch, etc.) tiene un **agente SNMP** activo.
    
- Una **máquina de monitoreo** (Windows o Linux) ejecuta un **manager SNMP** (Zabbix, PRTG, Nagios, etc.).
    
- El manager consulta al dispositivo por **UDP 161**.
    
- El dispositivo puede enviar alertas espontáneas (traps) por **UDP 162**.
    

Normalmente todo esto ocurre **dentro de la red interna**.  
No debería exponerse a Internet; si se accede remoto, se hace por **VPN**.

---

## ¿Por qué a veces SNMP aparece abierto?

Porque:

- Es necesario para **monitoreo centralizado interno**.
    
- Muchos dispositivos lo traen habilitado por defecto.
    
- Hay mala configuración o infraestructura antigua.
    
- El acceso externo no está bien filtrado.
    

Desde seguridad, un SNMP expuesto suele indicar **mala práctica**.

---

## ¿Qué es una MIB?

**MIB (Management Information Base)** es un **archivo descriptivo**, no una base de datos real.

- Define **qué información expone un dispositivo por SNMP**.
    
- Describe los objetos disponibles, su tipo de dato y permisos.
    
- Está escrita en **ASN.1** (formato estándar).
    

La MIB explica _qué se puede consultar_, pero **no contiene los datos en sí**.

---

## ¿Qué es un OID?

Un **OID (Object Identifier)** es la **dirección única** de un dato dentro del dispositivo.

- Es una cadena numérica jerárquica (ej: `1.3.6.1.2.1.1.1.0`)
    
- Cada OID apunta a un valor concreto (hostname, uptime, tráfico, etc.)
    
- Cuanto más largo el OID, más específico el dato.
    

**OID = la “ruta” al dato**  
**MIB = el “mapa” que explica esas rutas**

---

## Diferencias entre SNMP v1, v2 y v3

### SNMPv1

- Sin autenticación real
    
- Sin cifrado
    
- Datos en texto plano
    
- Muy inseguro
    
- Aún presente en redes viejas
    

### SNMPv2c

- Usa **community strings** (como contraseñas)
    
- Sin cifrado
    
- Más funciones que v1
    
- Muy usado pero inseguro
    
- Fácil de enumerar
    

### SNMPv3

- Autenticación con usuario y contraseña
    
- Cifrado de datos
    
- Mucho más seguro
    
- Más complejo de configurar
    
- Estándar recomendado hoy