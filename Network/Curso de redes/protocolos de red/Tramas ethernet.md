

``` artifact
height=250
<div id="frame-panel-generica" style="
  background: #12151a;
  border: 1px solid #262d38;
  border-radius: 10px;
  padding: 28px 24px 20px;
  max-width: 900px;
  margin: 0 auto;
  font-family: 'IBM Plex Sans', 'Segoe UI', sans-serif;
  color: #e6e8eb;
">
  <div style="
    font-family: 'JetBrains Mono', monospace;
    font-size: 12.5px;
    color: #7a8290;
    letter-spacing: 0.5px;
    text-transform: uppercase;
    margin-bottom: 4px;
  ">Trama Ethernet &middot; estructura general &middot; tocá un campo</div>
  <div style="font-size: 11.5px; color: #4a5262; margin-bottom: 14px;">Volvé a tocar el mismo campo para cerrar el detalle.</div>

  <svg id="frame-svg-generica" viewBox="0 0 1200 300" xmlns="http://www.w3.org/2000/svg" style="width:100%; height:auto; display:block;">
    <rect class="ff" data-key="header" x="157.5" y="20" width="300" height="55" rx="8" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="307.5" y="53" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="19" font-weight="600" fill="#12151a" style="pointer-events:none;">HEADER</text>

    <rect class="ff" data-key="datos-top" x="615" y="20" width="430" height="55" rx="8" fill="#3f7fc4" style="cursor:pointer;"/>
    <text x="830" y="53" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="19" font-weight="600" fill="#eef4fb" style="pointer-events:none;">DATOS</text>

    <rect class="ff" data-key="trailer" x="1052.5" y="20" width="140" height="55" rx="8" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="1122.5" y="53" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="19" font-weight="600" fill="#12151a" style="pointer-events:none;">TRAILER</text>

    <line x1="157.5" y1="75" x2="0" y2="160" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>
    <line x1="457.5" y1="75" x2="615" y2="160" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>
    <line x1="1052.5" y1="75" x2="1045" y2="160" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>
    <line x1="1192.5" y1="75" x2="1200" y2="160" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>

    <rect class="ff" data-key="preambulo" x="0" y="160" width="160" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="80" y="211" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="14" font-weight="600" fill="#12151a" style="pointer-events:none;">PREÁMBULO</text>

    <rect class="ff" data-key="sfd" x="160" y="160" width="50" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="185" y="196" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12" font-weight="600" fill="#12151a" style="pointer-events:none;">S</text>
    <text x="185" y="212" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12" font-weight="600" fill="#12151a" style="pointer-events:none;">F</text>
    <text x="185" y="228" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12" font-weight="600" fill="#12151a" style="pointer-events:none;">D</text>

    <rect class="ff" data-key="destino" x="210" y="160" width="155" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="287.5" y="211" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="14" font-weight="600" fill="#12151a" style="pointer-events:none;">DESTINO</text>

    <rect class="ff" data-key="origen" x="365" y="160" width="155" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="442.5" y="211" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="14" font-weight="600" fill="#12151a" style="pointer-events:none;">ORIGEN</text>

    <rect class="ff" data-key="tipo" x="520" y="160" width="95" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="567.5" y="211" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="14" font-weight="600" fill="#12151a" style="pointer-events:none;">TIPO</text>

    <rect class="ff" data-key="datos" x="615" y="160" width="430" height="90" rx="6" fill="#3f7fc4" style="cursor:pointer;"/>
    <text x="830" y="211" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="16" font-weight="600" fill="#eef4fb" style="pointer-events:none;">DATOS</text>

    <rect class="ff" data-key="fcs" x="1045" y="160" width="155" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="1122.5" y="211" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="14" font-weight="600" fill="#12151a" style="pointer-events:none;">FCS</text>

    <text x="80" y="278" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">7 B</text>
    <text x="185" y="278" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">1 B</text>
    <text x="287.5" y="278" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">6 B</text>
    <text x="442.5" y="278" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">6 B</text>
    <text x="567.5" y="278" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">2 B</text>
    <text x="830" y="278" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">46–1500 B</text>
    <text x="1122.5" y="278" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">4 B</text>
  </svg>

  <div id="frame-detail-generica" style="
    margin-top: 0px;
    max-height: 0px;
    overflow: hidden;
    padding: 0px 18px;
    background: #1a1f27;
    border: 1px solid #262d38;
    border-radius: 8px;
    opacity: 0;
    transition: max-height 0.18s ease, opacity 0.18s ease, padding 0.18s ease, margin-top 0.18s ease;
  ">
    <div id="frame-detail-title-generica" style="
      font-family: 'JetBrains Mono', monospace;
      font-size: 13px;
      font-weight: 600;
      color: #e8a33d;
      margin-top: 14px;
      margin-bottom: 4px;
    ">Sin selección</div>
    <div id="frame-detail-body-generica" style="font-size: 13px; color: #b8bec9; line-height: 1.5; padding-bottom: 14px;">
    </div>
  </div>

  <style>
    #frame-panel-generica .ff:hover { filter: brightness(1.08); }
    #frame-panel-generica .ff.active { stroke: #e6e8eb; stroke-width: 2.5; }
  </style>
</div>

<script>
(function() {
  // Trama Ethernet genérica: sin protocolo encapsulado, sin valores de ejemplo.
  // Explica la estructura por sí sola.
  var frameData = {
    header: { title: "Header (Cabecera)", body: "El envoltorio y las instrucciones: agrupa preámbulo, SFD, direcciones MAC de destino y origen, y el campo Tipo. Prepara al receptor para leer la trama antes de que llegue el contenido real." },
    trailer: { title: "Trailer (Cola)", body: "El sello de garantía de la trama: agrupa el FCS, al final, usado para verificar que no hubo errores en la transmisión." },
    "datos-top": { title: "Datos (Payload)", body: "Es el contenido real de la trama: acá va encapsulado lo que sea que viaje en la capa superior (un paquete ARP, un paquete IP, etc.), según indique el campo Tipo. Tocá el bloque azul de abajo para el detalle completo." },
    preambulo: { title: "Preámbulo — 7 bytes", body: "Secuencia de 7 bytes (patrón 10101010 repetido) usada para sincronizar el reloj entre transmisor y receptor, para que este último se \"alinee\" con el ritmo de bits que llegan por el cable. Es como carraspear antes de hablar: avisa \"atención, que ahí va información\". Igual en toda trama Ethernet, sin importar qué protocolo viaje adentro." },
    sfd: { title: "SFD — 1 byte", body: "Start Frame Delimiter: el último byte del preámbulo (valor 10101011), que marca el inicio real de la trama y da la señal de que los campos de control arrancan a continuación. Es el \"pitido de salida\": después de carraspear, este byte dice \"¡ahora sí, empezá a leer!\"." },
    destino: { title: "MAC Destino — 6 bytes (48 bits)", body: "Identificador único de hardware del dispositivo receptor. Es el \"a quién se lo entrego\": si esta MAC no coincide con la del dispositivo que la recibe, ese dispositivo simplemente dice \"esto no es para mí\" y la ignora." },
    origen: { title: "MAC Origen — 6 bytes (48 bits)", body: "Identificador único de hardware del dispositivo transmisor. Es el \"quién envía\", para que el receptor sepa a quién responderle después." },
    tipo: { title: "Tipo / Longitud (EtherType) — 2 bytes", body: "Campo con doble función según su valor: si es mayor a 1500, indica el protocolo de capa superior que viaja en Datos (ej. 0x0800 = IPv4, 0x0806 = ARP); si es menor o igual a 1500, indica directamente la longitud del campo de datos. Es la etiqueta del sobre: le avisa a la máquina qué hay adentro — \"lo que sigue es un paquete IP\" o \"es una petición ARP\" — o, si el número es bajo, simplemente cuántos bytes de datos trae." },
    fcs: { title: "FCS (Frame Check Sequence) — 4 bytes", body: "Contiene un código de redundancia cíclica (CRC) calculado por el transmisor sobre toda la trama. El receptor repite el mismo cálculo al recibirla: si coincide, la trama llegó bien; si no coincide, se considera corrupta y se descarta sin piedad. Es el sello de lacre de seguridad: garantiza que lo que llegó es exactamente lo que se mandó." },
    datos: { title: "Datos + Relleno (Padding)", body: "Contiene la información real. Regla de tamaño: la trama debe tener un mínimo de 46 bytes de datos — si la información real es más corta, se completa con relleno (padding) de ceros hasta llegar a ese mínimo, para garantizar que el sistema detecte bien las colisiones eléctricas en el cable. Es una regla de convivencia de la red. El máximo permitido (MTU) es de 1500 bytes. Acá se encapsula el protocolo que indique el campo Tipo (ARP, IP, etc.), y es el campo que vamos a ir abriendo según cada protocolo." }
  };

  var svgFields = document.querySelectorAll('#frame-svg-generica .ff');
  var titleEl = document.getElementById('frame-detail-title-generica');
  var bodyEl = document.getElementById('frame-detail-body-generica');
  var detailEl = document.getElementById('frame-detail-generica');
  var currentKey = null;

  function openDetail() {
    detailEl.style.maxHeight = '400px';
    detailEl.style.opacity = '1';
    detailEl.style.marginTop = '16px';
    detailEl.style.padding = '0px 18px';
  }

  function closeDetail() {
    detailEl.style.maxHeight = '0px';
    detailEl.style.opacity = '0';
    detailEl.style.marginTop = '0px';
    detailEl.style.padding = '0px 18px';
    svgFields.forEach(function(f) { f.classList.remove('active'); });
    currentKey = null;
  }

  svgFields.forEach(function(el) {
    el.addEventListener('click', function() {
      var key = el.getAttribute('data-key');
      if (currentKey === key) {
        closeDetail();
        return;
      }
      svgFields.forEach(function(f) { f.classList.remove('active'); });
      el.classList.add('active');
      currentKey = key;
      var info = frameData[key];
      titleEl.textContent = info.title;
      bodyEl.textContent = info.body;
      openDetail();
    });
  });
})();
</script>
```


![[Pasted image 20260711015924.png]]


### Estructura de la Trama Ethernet

La **trama** es el formato estructural que organiza los datos dentro de un paquete. Su función principal es permitir que el transmisor envíe la información de manera ordenada, garantizando que el receptor pueda recibirla e interpretarla correctamente.

#### 1. Cabecera (Header)
- **Preámbulo:** Secuencia de 7 bytes utilizada para la sincronización de relojes entre el transmisor y el receptor. Permite al dispositivo receptor "alinearse" con el ritmo de bits que llegan por el cable.
    
- **SFD (Start Frame Delimiter):** El último byte del preámbulo, que marca el inicio real de la trama. Da la señal de que los campos de control comienzan a continuación.
    
- **Dirección MAC de Destino:** Identificador único de hardware (48 bits) del dispositivo receptor.
    
- **Dirección MAC de Origen:** Identificador único de hardware (48 bits) del dispositivo transmisor.
    
- **Tipo / Longitud (EtherType):** Este campo tiene doble función:
    
    - Si el valor es **> 1500**, indica el protocolo de capa superior (por ejemplo, 0x0800 para IPv4 o 0x0806 para ARP).
        
    - Si es **≤ 1500**, indica la longitud del campo de datos.
#### 2. Datos (Payload)
- **Datos + Relleno (Padding):** Contiene la información efectiva.
    
    - **Regla de tamaño:** La trama debe tener un mínimo de 46 bytes de datos. Si la información real es menor, se añade **relleno (padding)** con bits de valor cero hasta alcanzar el mínimo obligatorio de 46 bytes, garantizando así la detección correcta de colisiones. El máximo permitido (MTU) es de 1500 bytes.
        
#### 3. Cola (Trailer)
- **FCS (Frame Check Sequence):** Campo de 4 bytes que marca el final de la trama. Contiene un código de redundancia cíclica (CRC) calculado por el transmisor. El receptor realiza el mismo cálculo; si los resultados no coinciden, la trama se considera corrupta y es descartada.

#### 1. La Cabecera (El envoltorio y las instrucciones)
- **Preámbulo:** Es como cuando alguien aclara la garganta antes de empezar a hablar en público. Son esos primeros bits que sirven para que el receptor se despierte y sincronice su "reloj" con el tuyo. Básicamente dice: _"Che, atención, que ahí te va una info"_.
- **SFD (Start Frame Delimiter):** Es el "pitido de salida". Después de la aclaración de garganta, este byte marca el inicio real: _"¡Ahora sí, empezá a leer!"_.
- **MAC Destino:** El "a quién se lo entrego". Es la dirección física de la placa de red de destino. Si no coincide con la del dispositivo que recibe, el dispositivo simplemente dice: _"Esto no es para mí"_ y lo ignora.
- **MAC Origen:** El "quién envía". Para que el receptor sepa a quién responderle después.
- **Tipo / Longitud:** Es la etiqueta del sobre. Le avisa a la computadora qué hay adentro: _"Lo que sigue es un paquete IP"_ (para el navegador) o _"Lo que sigue es una petición ARP"_ (para descubrir direcciones). Si es un número bajito, simplemente te cuenta cuántos bytes trae de datos.
#### 2. Los Datos (El contenido)
- **Datos + Relleno (Padding):** Acá va el mensaje real. Pero ojo, Ethernet es medio especial: tiene un tamaño mínimo obligatorio (46 bytes). Si tu mensaje es muy cortito (ej. 10 bytes), le agregan "relleno" (ceros) hasta llegar a 46. ¿Por qué? Porque si fuera más corto, el sistem
- a no detectaría bien las colisiones eléctricas en el cable. Es una regla de convivencia para que la red funcione.
#### 3. La Cola (El sello de garantía)
- **FCS (Frame Check Sequence):** Es el sello de lacre de seguridad. Antes de enviar, el emisor hace un cálculo matemático rápido con todos los bits de la trama y pega el resultado acá. Cuando el receptor recibe todo, vuelve a hacer el mismo cálculo: si el resultado es igual al que venía en el FCS, golazo, la info llegó perfecta. Si el resultado da distinto, significa que algo se corrompió en el camino (ruido, interferencia) y la trama se descarta sin piedad.