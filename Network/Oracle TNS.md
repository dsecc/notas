## Introduccion
Oracle TNS es la capa que permite a los clientes conectarse a bases de datos Oracle sin tener que conocer ni fijar todos los detalles internos del servidor. No se conecta directamente a “una base”, sino a un **servicio**, que Oracle puede mover, balancear o cambiar internamente sin que el cliente lo note.

El archivo `tnsnames.ora` es un archivo del lado del cliente que funciona como una agenda. En un solo archivo se pueden definir muchos servicios distintos, cada uno con un nombre amigable que apunta a un host, un puerto y un servicio o SID concreto.

Cada entrada del archivo es un alias, no una base de datos ni un archivo independiente. Cuando el cliente se conecta usando ese nombre, TNS lee la entrada, negocia la conexión y dirige al cliente al servicio correcto.

Aunque el usuario sepa exactamente a qué base quiere ir, Oracle usa TNS para traducir ese nombre lógico a una instancia real, negociar parámetros de red y mantener flexibilidad, seguridad y alta disponibilidad.

En resumen: hay **un solo archivo**, con **muchos servicios definidos**, y Oracle TNS actúa como el intermediario que decide cómo y a dónde se establece la conexión real.

``` bash
HR_DB =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = 10.0.0.10)(PORT = 1521))
    (CONNECT_DATA =
      (SERVICE_NAME = hr)
    )
  )

FIN_DB =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = 10.0.0.20)(PORT = 1521))
    (CONNECT_DATA =
      (SERVICE_NAME = finance)
    )
  )

LEGACY_DB =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = 10.0.0.30)(PORT = 1521))
    (CONNECT_DATA =
      (SID = ORCL)
    )
  )

```
ejemplo de archivo tnsnames.ora con varios "contactos"

## Oracle Database Attacking Tool ODAT
ODAT, Oracle Database Attacking Tool, es una herramienta orientada a la evaluación de seguridad de bases de datos Oracle en contextos de pentesting autorizado. Está escrita en Python y funciona como un framework modular que centraliza distintas técnicas de auditoría específicas del ecosistema Oracle. Su propósito no es explotar vulnerabilidades cero-día, sino identificar debilidades derivadas de configuraciones incorrectas, malas prácticas administrativas y exposición innecesaria de servicios.

La herramienta interactúa principalmente con el listener de Oracle, generalmente accesible por el puerto TCP 1521, y a partir de allí intenta obtener información sobre la instancia. Esto incluye la identificación de versiones, servicios, SIDs y otros elementos que suelen estar expuestos cuando el endurecimiento del sistema es deficiente. En muchos entornos reales, esta información ya representa un riesgo en sí misma, porque reduce significativamente el esfuerzo necesario para un ataque posterior.

Una parte central de ODAT es la enumeración de usuarios, roles y privilegios. Oracle es un sistema complejo y altamente granular en cuanto a permisos, lo que hace frecuente la existencia de cuentas con más privilegios de los necesarios. ODAT permite evaluar si existen usuarios por defecto, cuentas heredadas o configuraciones que violan el principio de mínimo privilegio, algo muy común en bases antiguas o mantenidas de forma irregular.

En el ámbito de la autenticación, la herramienta se utiliza para comprobar si la base de datos acepta credenciales débiles o si existen escenarios de acceso indebido debido a configuraciones inseguras. El foco no está en ataques masivos o ruidosos, sino en validar si las políticas de seguridad implementadas realmente cumplen su función. En auditorías, esto sirve para demostrar fallos concretos y medibles en la gestión de identidades.

ODAT también es relevante para analizar el impacto que tendría la toma de control de una cuenta válida. Una vez autenticado, el framework permite evaluar qué acciones están disponibles para ese usuario y si dichas acciones superan lo que sería razonable para su rol. De esta manera, se pone en evidencia cómo un compromiso aparentemente menor puede escalar a un problema crítico debido a una mala asignación de privilegios.

Otro aspecto importante es la detección de funciones y características potencialmente peligrosas que suelen quedar habilitadas por defecto o por comodidad operativa. En Oracle, ciertos componentes amplían considerablemente la superficie de ataque si no se controlan adecuadamente. ODAT ayuda a señalar estos puntos para que puedan ser deshabilitados o restringidos con argumentos técnicos claros.

En la práctica, ODAT se usa como una herramienta de diagnóstico profundo más que como un arma ofensiva. Su valor principal está en traducir errores humanos y decisiones administrativas deficientes en riesgos concretos y demostrables. Por eso es especialmente efectiva en entornos corporativos grandes, legacy o con múltiples administradores, donde la complejidad del sistema termina jugando en contra de la seguridad.

En síntesis, ODAT no “rompe” Oracle, sino que expone de forma sistemática aquello que Oracle deja vulnerable cuando no se administra con rigor. Es una herramienta incómoda para el administrador descuidado y muy útil para el auditor que necesita justificar, con evidencia técnica, por qué una base de datos Oracle no está tan segura como se asume.

## SQLPLUS
SQLPlus es una herramienta cliente de línea de comandos incluida con Oracle Database. Su función es permitir la conexión, administración y ejecución de sentencias SQL y PL/SQL contra una base de datos Oracle. No es una herramienta de ataque; es un cliente oficial pensado para administración y operación diaria.

Es una de las herramientas más antiguas y fundamentales del ecosistema Oracle, y sigue siendo ampliamente usada en entornos productivos, laboratorios y auditorías.

Permite conectarse a una base de datos Oracle usando distintos métodos de autenticación, tanto local como remotamente, siempre que se disponga de credenciales válidas y acceso de red. Desde SQLPlus se pueden ejecutar consultas SQL, crear o modificar objetos de base de datos, ejecutar procedimientos almacenados y realizar tareas administrativas, dependiendo de los privilegios del usuario conectado.