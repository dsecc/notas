**¿Por qué existe?** Porque los datos digitales de software (unos y ceros abstractos) necesitan transformarse en impulsos físicos (electricidad, luz o radiofrecuencia) para poder viajar por el mundo real.

**Su propósito fundamental:** Gobernar el enlace físico local. No le interesa internet ni el resto del mundo; su único trabajo es agarrar un dato y meterlo de forma segura en el cable o en el aire hacia el dispositivo que tiene **al lado** (en la misma red LAN).

# Address Resolution Protocol ARP
Tenemos un equipo que quiere enviar un paquete a otro que esta dentro de la misma red privada, es decir, no debe pasar por el router.

El protocolo ARP nos va a permitir saber la direccion mac de destino de un dispositivo del cual solamente sabemos su IP, es el protocolo que mapea las direcciones de capa 3 (ip) con su direccion de capa 2 (mac)

El pc que quiere enviar va a enviar dentro de su cabecera, la direccion mac de broadcast la cual es **fff.ffff.ffff** y de esta forma la trama le va a llegar a todas las pcs de la red.

Esta trama ARP tiene la pregunta de: **Quien tiene la direccion mac de la ip x.x.x.x?** cuando los equipos la reciban y vean que la ip no es la suya la van a descartar, exepto por el pc que si tenga dicha ip, el cual contestara por unicast, su mac a quien envio la pregunta, es decir, el pc que envia la trama ARP y va a aprender su mac para anotarla dentro de la **Tabla de asociaciones ARP** de su propio pc

![[Pasted image 20260711012835.png]]

Por ejemplo, al enviar un ping, veriamos que primero se envia una peticion de tipo ARP para descubrir la mac que le pertenece a tal IP y luego se envia dicho ping.

![[Pasted image 20260711015305.png]]

## Trama ARP peticion

- MAC de origen: la mac del pc que envia
- MAC de destino: mac broadcast (ffff.ffff.ffff)
- Tipo: **0x0806** el cual indica que la trama es ARP

``` artifact
height=250
<div id="frame-panel" style="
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
  ">Trama Ethernet &middot; ARP Request &middot; tocá un campo</div>
  <div style="font-size: 11.5px; color: #4a5262; margin-bottom: 14px;">Volvé a tocar el mismo campo para cerrar el detalle.</div>

  <svg id="frame-svg" viewBox="0 0 1200 300" xmlns="http://www.w3.org/2000/svg" style="width:100%; height:auto; display:block;">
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

  <!-- Collapsible detail panel: hidden until a field is clicked -->
  <div id="frame-detail" style="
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
    <div id="frame-detail-title" style="
      font-family: 'JetBrains Mono', monospace;
      font-size: 13px;
      font-weight: 600;
      color: #e8a33d;
      margin-top: 14px;
      margin-bottom: 4px;
    ">Sin selección</div>
    <div id="frame-detail-body" style="font-size: 13px; color: #b8bec9; line-height: 1.5; padding-bottom: 14px;">
    </div>
  </div>

  <style>
    #frame-panel .ff:hover { filter: brightness(1.08); }
    #frame-panel .ff.active { stroke: #e6e8eb; stroke-width: 2.5; }

    #frame-panel .arp-field {
      background: #e8a33d;
      color: #12151a;
      font-family: 'JetBrains Mono', monospace;
      font-weight: 600;
      font-size: 12.5px;
      text-align: center;
      padding: 16px 6px;
      border-radius: 4px;
      cursor: pointer;
      user-select: none;
      border: 2px solid transparent;
      transition: filter 0.12s ease, border-color 0.12s ease;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      line-height: 1.3;
      gap: 2px;
    }
    #frame-panel .arp-field .arp-val {
      font-size: 10.5px;
      font-weight: 500;
      opacity: 0.75;
    }
    #frame-panel .arp-field:hover { filter: brightness(1.08); }
    #frame-panel .arp-field.active { border-color: #e6e8eb; }
    #frame-panel .arp-sender { background: #4fb8ae; color: #0c1a18; }
    #frame-panel .arp-target { background: #3f7fc4; color: #eef4fb; }
    #frame-panel .arp-callout { outline: 2px dashed #e05a3f; outline-offset: -4px; }
  </style>
</div>

<script>
(function() {
  // Ejemplo concreto: ARP Request. MAC origen AA:BB:CC:DD:EE:FF pidiendo
  // la MAC de 192.168.1.1 (spa 192.168.1.10). Broadcast en Destino y Target Hardware Address en ceros.
  var frameData = {
    header: { title: "Header", body: "Agrupa preámbulo, SFD, direcciones MAC de destino/origen y el campo Tipo. Todo lo necesario antes del payload." },
    trailer: { title: "Trailer", body: "Agrupa el FCS, al final de la trama, usado para verificar que no hubo errores en la transmisión." },
    "datos-top": { title: "Datos", body: "Payload de la trama. En este ejemplo viaja encapsulado un paquete ARP Request. Tocá el bloque azul de abajo para ver el detalle campo por campo." },
    preambulo: { title: "Preámbulo — 10101010 (×7)", body: "7 bytes, patrón fijo 10101010 repetido. No cambia según el protocolo: siempre sirve para que el receptor sincronice su reloj antes de leer la trama." },
    sfd: { title: "SFD — 10101011", body: "1 byte, valor fijo 10101011. Marca el punto exacto donde termina la sincronización y arranca la trama real." },
    destino: { title: "Destino — FF:FF:FF:FF:FF:FF", body: "Una ARP Request se manda por broadcast, porque el emisor todavía no sabe qué MAC tiene el destinatario (es justo lo que está preguntando). Por eso el campo Destino va en la MAC de broadcast." },
    origen: { title: "Origen — AA:BB:CC:DD:EE:FF", body: "MAC del equipo que envía la petición ARP. En este ejemplo, la interfaz que pregunta \"¿quién tiene la IP 192.168.1.1?\"." },
    tipo: { title: "Tipo — 0x0806", body: "EtherType 0x0806 indica que el payload es un paquete ARP. (Para comparar: 0x0800 sería IPv4, 0x86DD sería IPv6.)" },
    fcs: { title: "FCS — calculado (CRC-32)", body: "4 bytes. No es un valor fijo: la placa de red calcula un checksum CRC-32 sobre toda la trama para que el receptor detecte si algo se corrompió en el camino." },
    datos: { title: "Datos → ARP Request", body: null, nested: "arp" }
  };

  var arpData = {
    htype: { title: "Hardware Type — 1", body: "1 = Ethernet. Indica la tecnología de capa de enlace usada." },
    ptype: { title: "Protocol Type — 0x0800", body: "0x0800 = IPv4. Protocolo de capa de red que se está resolviendo." },
    hlen: { title: "Hardware Address Length — 6", body: "6 bytes: largo de una dirección MAC Ethernet." },
    plen: { title: "Protocol Address Length — 4", body: "4 bytes: largo de una dirección IPv4." },
    opcode: { title: "Operation Code — 1 (Request)", body: "1 = ARP Request. (2 sería ARP Reply, que no es el caso acá.)" },
    sha: { title: "Sender Hardware Address — AA:BB:CC:DD:EE:FF", body: "MAC del equipo que pregunta. Coincide con el campo Origen de la trama Ethernet." },
    spa: { title: "Sender Protocol Address — 192.168.1.10", body: "IP del equipo que envía la petición ARP." },
    tha: { title: "Target Hardware Address — 00:00:00:00:00:00", body: "Va en ceros porque es justo el dato que se está pidiendo: todavía no se sabe qué MAC tiene el destinatario." },
    tpa: { title: "Target Protocol Address — 192.168.1.1", body: "IP de la que se quiere averiguar la MAC. \"¿Quién tiene 192.168.1.1?\"" }
  };

  var svgFields = document.querySelectorAll('#frame-svg .ff');
  var titleEl = document.getElementById('frame-detail-title');
  var bodyEl = document.getElementById('frame-detail-body');
  var detailEl = document.getElementById('frame-detail');
  var currentKey = null;

  function openDetail() {
    detailEl.style.maxHeight = '900px';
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

  function renderArp() {
    bodyEl.innerHTML =
      '<div id="arp-grid" style="display:grid; grid-template-columns: repeat(4, 1fr); gap:4px; margin-bottom:12px;">' +
        '<div class="arp-field" data-key="htype" style="grid-column: span 2;"><span>HARDWARE TYPE</span><span class="arp-val">1</span></div>' +
        '<div class="arp-field" data-key="ptype" style="grid-column: span 2;"><span>PROTOCOL TYPE</span><span class="arp-val">0x0800</span></div>' +
        '<div class="arp-field arp-callout" data-key="hlen" style="grid-column: span 1; font-size:10.5px;"><span>HARDWARE ADDRESS LENGTH</span><span class="arp-val">6</span></div>' +
        '<div class="arp-field arp-callout" data-key="plen" style="grid-column: span 1; font-size:10.5px;"><span>PROTOCOL ADDRESS LENGTH</span><span class="arp-val">4</span></div>' +
        '<div class="arp-field" data-key="opcode" style="grid-column: span 2;"><span>OPERATION CODE</span><span class="arp-val">1 (Request)</span></div>' +
        '<div class="arp-field arp-sender" data-key="sha" style="grid-column: span 4;"><span>SENDER HARDWARE ADDRESS</span><span class="arp-val">AA:BB:CC:DD:EE:FF</span></div>' +
        '<div class="arp-field arp-sender" data-key="spa" style="grid-column: span 4;"><span>SENDER PROTOCOL ADDRESS</span><span class="arp-val">192.168.1.10</span></div>' +
        '<div class="arp-field arp-target" data-key="tha" style="grid-column: span 4;"><span>TARGET HARDWARE ADDRESS</span><span class="arp-val">00:00:00:00:00:00</span></div>' +
        '<div class="arp-field arp-target" data-key="tpa" style="grid-column: span 4;"><span>TARGET PROTOCOL ADDRESS</span><span class="arp-val">192.168.1.1</span></div>' +
      '</div>' +
      '<div id="arp-sub-detail" style="font-size:13px; color:#6b7280; line-height:1.5; padding-top:10px; border-top:1px solid #262d38;">Tocá un campo de la trama ARP para ver el detalle.</div>';

    var arpFields = detailEl.querySelectorAll('.arp-field');
    var subDetail = document.getElementById('arp-sub-detail');
    var currentArpKey = null;
    arpFields.forEach(function(el) {
      el.addEventListener('click', function(ev) {
        ev.stopPropagation();
        var key = el.getAttribute('data-key');
        if (currentArpKey === key) {
          arpFields.forEach(function(f) { f.classList.remove('active'); });
          subDetail.innerHTML = 'Tocá un campo de la trama ARP para ver el detalle.';
          subDetail.style.color = '#6b7280';
          currentArpKey = null;
          return;
        }
        arpFields.forEach(function(f) { f.classList.remove('active'); });
        el.classList.add('active');
        var info = arpData[key];
        subDetail.innerHTML = '<strong style="color:#e8a33d;">' + info.title + '</strong> — ' + info.body;
        subDetail.style.color = '#b8bec9';
        currentArpKey = key;
      });
    });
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
      if (info.nested === 'arp') {
        renderArp();
      } else {
        bodyEl.textContent = info.body;
      }
      openDetail();
    });
  });
})();
</script>
```

## Trama ARP respuesta

``` artifact
height=250
<div id="frame-panel-reply" style="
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
  ">Trama Ethernet &middot; ARP Reply &middot; tocá un campo</div>
  <div style="font-size: 11.5px; color: #4a5262; margin-bottom: 14px;">Volvé a tocar el mismo campo para cerrar el detalle.</div>

  <svg id="frame-svg-reply" viewBox="0 0 1200 300" xmlns="http://www.w3.org/2000/svg" style="width:100%; height:auto; display:block;">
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

  <div id="frame-detail-reply" style="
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
    <div id="frame-detail-title-reply" style="
      font-family: 'JetBrains Mono', monospace;
      font-size: 13px;
      font-weight: 600;
      color: #e8a33d;
      margin-top: 14px;
      margin-bottom: 4px;
    ">Sin selección</div>
    <div id="frame-detail-body-reply" style="font-size: 13px; color: #b8bec9; line-height: 1.5; padding-bottom: 14px;">
    </div>
  </div>

  <style>
    #frame-panel-reply .ff:hover { filter: brightness(1.08); }
    #frame-panel-reply .ff.active { stroke: #e6e8eb; stroke-width: 2.5; }

    #frame-panel-reply .arp-field {
      background: #e8a33d;
      color: #12151a;
      font-family: 'JetBrains Mono', monospace;
      font-weight: 600;
      font-size: 12.5px;
      text-align: center;
      padding: 16px 6px;
      border-radius: 4px;
      cursor: pointer;
      user-select: none;
      border: 2px solid transparent;
      transition: filter 0.12s ease, border-color 0.12s ease;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      line-height: 1.3;
      gap: 2px;
    }
    #frame-panel-reply .arp-field .arp-val {
      font-size: 10.5px;
      font-weight: 500;
      opacity: 0.75;
    }
    #frame-panel-reply .arp-field:hover { filter: brightness(1.08); }
    #frame-panel-reply .arp-field.active { border-color: #e6e8eb; }
    #frame-panel-reply .arp-sender { background: #4fb8ae; color: #0c1a18; }
    #frame-panel-reply .arp-target { background: #3f7fc4; color: #eef4fb; }
    #frame-panel-reply .arp-callout { outline: 2px dashed #e05a3f; outline-offset: -4px; }
  </style>
</div>

<script>
(function() {
  // Ejemplo: ARP Reply. Responde a la request anterior (¿quién tiene 192.168.1.1?).
  // Ahora el dueño de 192.168.1.1 (MAC 11:22:33:44:55:66) contesta directo
  // (unicast) al equipo que preguntó (AA:BB:CC:DD:EE:FF / 192.168.1.10).
  var frameData = {
    header: { title: "Header", body: "Agrupa preámbulo, SFD, direcciones MAC de destino/origen y el campo Tipo. Todo lo necesario antes del payload." },
    trailer: { title: "Trailer", body: "Agrupa el FCS, al final de la trama, usado para verificar que no hubo errores en la transmisión." },
    "datos-top": { title: "Datos", body: "Payload de la trama. En este ejemplo viaja encapsulado un paquete ARP Reply. Tocá el bloque azul de abajo para ver el detalle campo por campo." },
    preambulo: { title: "Preámbulo — 10101010 (×7)", body: "7 bytes, patrón fijo 10101010 repetido. No cambia según el protocolo ni según si es request o reply: siempre sirve para sincronizar el reloj antes de leer la trama." },
    sfd: { title: "SFD — 10101011", body: "1 byte, valor fijo 10101011. Marca el punto exacto donde termina la sincronización y arranca la trama real." },
    destino: { title: "Destino — AA:BB:CC:DD:EE:FF", body: "A diferencia de la Request (que iba a broadcast), la Reply se manda directo (unicast) a quien preguntó, porque ahora sí se conoce su MAC." },
    origen: { title: "Origen — 11:22:33:44:55:66", body: "MAC del equipo que responde: el dueño real de la IP 192.168.1.1, que ahora confirma su dirección." },
    tipo: { title: "Tipo — 0x0806", body: "EtherType 0x0806: el payload sigue siendo un paquete ARP, ahora del tipo Reply." },
    fcs: { title: "FCS — calculado (CRC-32)", body: "4 bytes. Checksum CRC-32 calculado sobre toda esta trama (distinto al de la Request), para detectar errores de transmisión." },
    datos: { title: "Datos → ARP Reply", body: null, nested: "arp" }
  };

  var arpData = {
    htype: { title: "Hardware Type — 1", body: "1 = Ethernet. Igual que en la Request: mismo tipo de tecnología de enlace." },
    ptype: { title: "Protocol Type — 0x0800", body: "0x0800 = IPv4. El protocolo resuelto sigue siendo IPv4." },
    hlen: { title: "Hardware Address Length — 6", body: "6 bytes: largo de una dirección MAC Ethernet." },
    plen: { title: "Protocol Address Length — 4", body: "4 bytes: largo de una dirección IPv4." },
    opcode: { title: "Operation Code — 2 (Reply)", body: "2 = ARP Reply. Acá cambia respecto a la Request, que llevaba 1." },
    sha: { title: "Sender Hardware Address — 11:22:33:44:55:66", body: "MAC de quien responde: el dueño de la IP que se estaba buscando. Coincide con el campo Origen de esta trama." },
    spa: { title: "Sender Protocol Address — 192.168.1.1", body: "IP de quien responde. Es la misma IP que en la Request aparecía como Target Protocol Address, sin resolver." },
    tha: { title: "Target Hardware Address — AA:BB:CC:DD:EE:FF", body: "Ahora ya no va en ceros: es la MAC de quien hizo la pregunta originalmente, y ahora se le contesta directo a él." },
    tpa: { title: "Target Protocol Address — 192.168.1.10", body: "IP de quien había preguntado. Es la misma IP que figuraba como Sender Protocol Address en la Request." }
  };

  var svgFields = document.querySelectorAll('#frame-svg-reply .ff');
  var titleEl = document.getElementById('frame-detail-title-reply');
  var bodyEl = document.getElementById('frame-detail-body-reply');
  var detailEl = document.getElementById('frame-detail-reply');
  var currentKey = null;

  function openDetail() {
    detailEl.style.maxHeight = '900px';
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

  function renderArp() {
    bodyEl.innerHTML =
      '<div id="arp-grid-reply" style="display:grid; grid-template-columns: repeat(4, 1fr); gap:4px; margin-bottom:12px;">' +
        '<div class="arp-field" data-key="htype" style="grid-column: span 2;"><span>HARDWARE TYPE</span><span class="arp-val">1</span></div>' +
        '<div class="arp-field" data-key="ptype" style="grid-column: span 2;"><span>PROTOCOL TYPE</span><span class="arp-val">0x0800</span></div>' +
        '<div class="arp-field arp-callout" data-key="hlen" style="grid-column: span 1; font-size:10.5px;"><span>HARDWARE ADDRESS LENGTH</span><span class="arp-val">6</span></div>' +
        '<div class="arp-field arp-callout" data-key="plen" style="grid-column: span 1; font-size:10.5px;"><span>PROTOCOL ADDRESS LENGTH</span><span class="arp-val">4</span></div>' +
        '<div class="arp-field" data-key="opcode" style="grid-column: span 2;"><span>OPERATION CODE</span><span class="arp-val">2 (Reply)</span></div>' +
        '<div class="arp-field arp-sender" data-key="sha" style="grid-column: span 4;"><span>SENDER HARDWARE ADDRESS</span><span class="arp-val">11:22:33:44:55:66</span></div>' +
        '<div class="arp-field arp-sender" data-key="spa" style="grid-column: span 4;"><span>SENDER PROTOCOL ADDRESS</span><span class="arp-val">192.168.1.1</span></div>' +
        '<div class="arp-field arp-target" data-key="tha" style="grid-column: span 4;"><span>TARGET HARDWARE ADDRESS</span><span class="arp-val">AA:BB:CC:DD:EE:FF</span></div>' +
        '<div class="arp-field arp-target" data-key="tpa" style="grid-column: span 4;"><span>TARGET PROTOCOL ADDRESS</span><span class="arp-val">192.168.1.10</span></div>' +
      '</div>' +
      '<div id="arp-sub-detail-reply" style="font-size:13px; color:#6b7280; line-height:1.5; padding-top:10px; border-top:1px solid #262d38;">Tocá un campo de la trama ARP para ver el detalle.</div>';

    var arpFields = detailEl.querySelectorAll('.arp-field');
    var subDetail = document.getElementById('arp-sub-detail-reply');
    var currentArpKey = null;
    arpFields.forEach(function(el) {
      el.addEventListener('click', function(ev) {
        ev.stopPropagation();
        var key = el.getAttribute('data-key');
        if (currentArpKey === key) {
          arpFields.forEach(function(f) { f.classList.remove('active'); });
          subDetail.innerHTML = 'Tocá un campo de la trama ARP para ver el detalle.';
          subDetail.style.color = '#6b7280';
          currentArpKey = null;
          return;
        }
        arpFields.forEach(function(f) { f.classList.remove('active'); });
        el.classList.add('active');
        var info = arpData[key];
        subDetail.innerHTML = '<strong style="color:#e8a33d;">' + info.title + '</strong> — ' + info.body;
        subDetail.style.color = '#b8bec9';
        currentArpKey = key;
      });
    });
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
      if (info.nested === 'arp') {
        renderArp();
      } else {
        bodyEl.textContent = info.body;
      }
      openDetail();
    });
  });
})();
</script>
```

# Ethernet
Ya esta explicado en el doc de **Tramas ethernet**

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

# Neighbor Discovery Protocol NDP (ipv6)
Si ARP era "el tipo que entra a una fiesta gritando para ver quién conoce a Juan", **NDP es el vecino educado que sabe dónde viven todos y qué están haciendo.**

ARP funciona muy bien, pero es **ruidoso**. Envía mensajes de _Broadcast_ a toda la red, lo que significa que **todas** las tarjetas de red de la sala tienen que procesar ese mensaje, incluso las que no tienen nada que ver. En IPv6, los diseñadores dijeron: _"Basta de gritarle a todo el mundo"_. NDP hace lo mismo que ARP, pero usando **Multicast**, que es como enviarle un mensaje privado solo a los dispositivos que podrían tener la respuesta.

| **Acción**                 | **Mensaje** | **¿Qué se dice?**                         |
| -------------------------- | ----------- | ----------------------------------------- |
| **Buscando a un vecino**   | **NS**      | "¿Quién tiene esta IP?"                   |
| **Respondiendo quién soy** | **NA**      | "Yo soy esa IP, acá está mi MAC"          |
| **Buscando la salida**     | **RS**      | "¿Hay algún router acá?"                  |
| **Configurándose la red**  | **RA**      | "Hola, soy el router, configurate así..." |
No es que todos los dispositivos estén escuchando el mismo grupo; es que el **Switch** (el aparato físico al que conectas los cables) se volvió inteligente.

**Concepto:** No hay un proceso de "unirse" o "crear" el grupo.
1. **Pre-sintonía:** Cada dispositivo, al tener una IP, "sintoniza" automáticamente una dirección de Multicast llamada _Solicited-Node_.
2. **Determinismo:** El emisor, al querer contactar a una IP, calcula cuál es la dirección de Multicast de destino basándose solo en la IP que conoce. No necesita preguntar nada antes.
3. **Eficiencia:** El tráfico solo llega a los dispositivos que están escuchando esa dirección específica (o sea, a muy pocos, generalmente solo al dueño de la IP).

# Layer 2 Tunneling Protocol L2TP
L2TP está acá para un solo fin: **hacer que dos computadoras que están en la otra punta del mundo crean que están conectadas por el mismo cable.**

**¿Por qué "Capa 2"?** Porque L2TP toma tramas de nivel de enlace (Capa 2, usualmente PPP - _Point-to-Point Protocol_) y las mete completas dentro de un paquete IP. Básicamente, "engaña" a la computadora de destino haciéndole creer que está recibiendo una conexión directa por cable.

**¿Qué es el "Túnel"?** Es un proceso de **encapsulación**. L2TP agarra el paquete original (el sobre con tu mensaje), lo mete adentro de un nuevo paquete (el túnel) y se lo manda al otro extremo. El otro extremo recibe el paquete "caja", lo abre, saca el paquete original y lo procesa.

Este es el punto más importante para tus notas de ciberseguridad:

**L2TP no es seguro por sí mismo:** Mucha gente cree que L2TP es un protocolo de cifrado. **ERROR.** L2TP solo crea el túnel. Si mandás algo por un túnel L2TP puro, cualquier persona que intercepte el tráfico en el medio lo puede leer como si fuera un libro abierto.

**El combo L2TP/IPsec:** Por eso siempre lo vas a ver mencionado como **L2TP/IPsec**.
- **L2TP:** Crea el túnel (conecta las puntas).
- **IPsec:** Se encarga de ponerle el candado, cifrar el contenido y asegurar que nadie lo haya modificado. _Sin IPsec, L2TP es solo una carretera, no un banco blindado._

Si tuvieras que resumir cómo viajan los datos en un túnel L2TP/IPsec, sería esta "matrioshka" de paquetes:
- **El Mensaje original:** (Lo que querés mandar).
- **Encapsulado en PPP:** (El formato de Capa 2).
- **Encapsulado en L2TP:** (El túnel).
- **Encapsulado en UDP:** (El transporte para que llegue rápido).
- **Encapsulado en IPsec:** (El cifrado de seguridad).
- **Encapsulado en IP:** (El paquete que viaja por internet).

La gran diferencia no es solo la seguridad, sino la arquitectura:

1. **L2TP/IPsec (El pesado):** Cuando usás L2TP, el tráfico se encapsula dos veces. Primero L2TP hace el túnel, y después IPsec lo cifra. Esto genera una "sobrecarga" (overhead) gigante en la CPU. Además, L2TP se lleva muy mal con los routers domésticos (por el tema de NAT/Firewalls), por lo que siempre necesita configuración extra para que el túnel no se rompa.
2. **Tailscale (WireGuard):** Tailscale usa **WireGuard**, que es un protocolo moderno, ultra ligero y que vive directamente en el _kernel_ del sistema operativo (es decir, a nivel muy bajo y optimizado). No hace "túneles" tradicionales; hace conexiones directas de punto a punto (Mesh VPN) que saltan los firewalls automáticamente sin que vos tengas que tocar nada.



``` artifact
height=600
<div id="frame-panel-l2tpipsec" style="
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
  ">L2TP sobre IPsec &middot; encapsulado dentro de Ethernet &middot; tocá un campo</div>
  <div style="font-size: 11.5px; color: #4a5262; margin-bottom: 14px;">Cada fila muestra qué hay adentro del campo Datos de la fila de arriba. Volvé a tocar el mismo campo para cerrar el detalle.</div>

  <svg id="frame-svg-l2tpipsec" viewBox="0 0 1290 1000" xmlns="http://www.w3.org/2000/svg" style="width:100%; height:auto; display:block;">

    <line x1="1240" y1="915" x2="1240" y2="42" stroke="#e6e8eb" stroke-width="2"/>
    <path d="M 1240 25 L 1231 42 L 1249 42 Z" fill="#e6e8eb"/>
    <text x="1240" y="935" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" fill="#7a8290" style="pointer-events:none;">empieza acá</text>
    <text x="1240" y="18" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" fill="#7a8290" style="pointer-events:none;">termina acá</text>
    <text x="1268" y="475" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12" font-weight="600" fill="#e6e8eb" transform="rotate(-90 1268 475)" style="pointer-events:none;">ORDEN DE ARMADO ↑ (de adentro hacia afuera)</text>

    <rect class="ff" data-key="eth-preambulo" x="0" y="30" width="160" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="80" y="81" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="14" font-weight="600" fill="#12151a" style="pointer-events:none;">PREÁMBULO</text>

    <rect class="ff" data-key="eth-sfd" x="160" y="30" width="50" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="185" y="66" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12" font-weight="600" fill="#12151a" style="pointer-events:none;">S</text>
    <text x="185" y="82" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12" font-weight="600" fill="#12151a" style="pointer-events:none;">F</text>
    <text x="185" y="98" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12" font-weight="600" fill="#12151a" style="pointer-events:none;">D</text>

    <rect class="ff" data-key="eth-destino" x="210" y="30" width="155" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="287.5" y="81" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="14" font-weight="600" fill="#12151a" style="pointer-events:none;">DESTINO</text>

    <rect class="ff" data-key="eth-origen" x="365" y="30" width="155" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="442.5" y="81" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="14" font-weight="600" fill="#12151a" style="pointer-events:none;">ORIGEN</text>

    <rect class="ff" data-key="eth-tipo" x="520" y="30" width="95" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="567.5" y="81" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="14" font-weight="600" fill="#12151a" style="pointer-events:none;">TIPO</text>

    <rect class="ff" data-key="eth-datos" x="615" y="30" width="430" height="90" rx="6" fill="#3f7fc4" style="cursor:pointer;"/>
    <text x="830" y="75" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="16" font-weight="600" fill="#eef4fb" style="pointer-events:none;">DATOS</text>
    <text x="830" y="94" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" fill="#cfe0f4" style="pointer-events:none;">→ paquete IP</text>

    <rect class="ff" data-key="eth-fcs" x="1045" y="30" width="155" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="1122.5" y="81" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="14" font-weight="600" fill="#12151a" style="pointer-events:none;">FCS</text>

    <text x="80" y="148" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">7 B</text>
    <text x="185" y="148" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">1 B</text>
    <text x="287.5" y="148" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">6 B</text>
    <text x="442.5" y="148" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">6 B</text>
    <text x="567.5" y="148" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">2 B</text>
    <text x="830" y="148" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">variable</text>
    <text x="1122.5" y="148" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">4 B</text>

    <line x1="615" y1="120" x2="40" y2="190" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>
    <line x1="1045" y1="120" x2="1160" y2="190" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>

    <rect class="ff" data-key="ip-header" x="40" y="190" width="160" height="90" rx="6" fill="#4fb0a8" style="cursor:pointer;"/>
    <text x="120" y="230" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="13" font-weight="600" fill="#0c2321" style="pointer-events:none;">IP</text>
    <text x="120" y="248" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" font-weight="600" fill="#0c2321" style="pointer-events:none;">HEADER</text>

    <rect class="ff" data-key="ip-datos" x="200" y="190" width="960" height="90" rx="6" fill="#3f7fc4" style="cursor:pointer;"/>
    <text x="680" y="235" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="15" font-weight="600" fill="#eef4fb" style="pointer-events:none;">DATOS IP</text>
    <text x="680" y="254" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" fill="#cfe0f4" style="pointer-events:none;">→ paquete ESP (IPsec)</text>

    <text x="120" y="308" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">20 B</text>
    <text x="680" y="308" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">variable</text>

    <line x1="200" y1="280" x2="80" y2="350" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>
    <line x1="1160" y1="280" x2="1120" y2="350" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>

    <rect x="212" y="342" width="716" height="106" rx="10" fill="#d4607f" fill-opacity="0.07" stroke="#d4607f" stroke-width="1" stroke-dasharray="5 4"/>
    <text x="225" y="336" font-family="JetBrains Mono, monospace" font-size="10.5" fill="#d4607f" style="pointer-events:none;">cifrado por IPsec ESP ↓</text>

    <rect class="ff" data-key="esp-header" x="80" y="350" width="140" height="90" rx="6" fill="#a8697a" style="cursor:pointer;"/>
    <text x="150" y="390" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12" font-weight="600" fill="#2b1218" style="pointer-events:none;">ESP</text>
    <text x="150" y="408" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" font-weight="600" fill="#2b1218" style="pointer-events:none;">HEADER</text>

    <rect class="ff" data-key="esp-payload" x="220" y="350" width="560" height="90" rx="6" fill="#d4607f" style="cursor:pointer;"/>
    <text x="500" y="391" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="14" font-weight="600" fill="#3a0f18" style="pointer-events:none;">CARGA CIFRADA</text>
    <text x="500" y="409" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" fill="#3a0f18" style="pointer-events:none;">→ UDP + L2TP + PPP + datos</text>

    <rect class="ff" data-key="esp-trailer" x="780" y="350" width="140" height="90" rx="6" fill="#d4607f" style="cursor:pointer;"/>
    <text x="850" y="390" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12" font-weight="600" fill="#3a0f18" style="pointer-events:none;">ESP</text>
    <text x="850" y="408" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" font-weight="600" fill="#3a0f18" style="pointer-events:none;">TRAILER</text>

    <rect class="ff" data-key="esp-auth" x="920" y="350" width="200" height="90" rx="6" fill="#a8697a" style="cursor:pointer;"/>
    <text x="1020" y="390" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12" font-weight="600" fill="#2b1218" style="pointer-events:none;">ICV /</text>
    <text x="1020" y="408" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" font-weight="600" fill="#2b1218" style="pointer-events:none;">AUTENTICACIÓN</text>

    <text x="150" y="468" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">8 B</text>
    <text x="500" y="468" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">variable</text>
    <text x="850" y="468" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">2+ B</text>
    <text x="1020" y="468" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">12–16 B</text>

    <line x1="220" y1="440" x2="120" y2="510" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>
    <line x1="780" y1="440" x2="1080" y2="510" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>

    <rect x="112" y="502" width="976" height="106" rx="10" fill="#d4607f" fill-opacity="0.05" stroke="#d4607f" stroke-width="1" stroke-dasharray="5 4"/>

    <rect class="ff" data-key="udp-header" x="120" y="510" width="150" height="90" rx="6" fill="#8b7fd4" style="cursor:pointer;"/>
    <text x="195" y="550" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="13" font-weight="600" fill="#161233" style="pointer-events:none;">UDP</text>
    <text x="195" y="568" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" font-weight="600" fill="#161233" style="pointer-events:none;">HEADER</text>

    <rect class="ff" data-key="udp-datos" x="270" y="510" width="810" height="90" rx="6" fill="#3f7fc4" style="cursor:pointer;"/>
    <text x="675" y="555" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="15" font-weight="600" fill="#eef4fb" style="pointer-events:none;">DATOS UDP</text>
    <text x="675" y="574" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" fill="#cfe0f4" style="pointer-events:none;">→ paquete L2TP</text>

    <text x="195" y="628" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">8 B</text>
    <text x="675" y="628" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">variable</text>

    <line x1="270" y1="600" x2="160" y2="670" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>
    <line x1="1080" y1="600" x2="1040" y2="670" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>

    <rect x="152" y="662" width="896" height="106" rx="10" fill="#d4607f" fill-opacity="0.05" stroke="#d4607f" stroke-width="1" stroke-dasharray="5 4"/>

    <rect class="ff" data-key="l2tp-header" x="160" y="670" width="170" height="90" rx="6" fill="#6bbf6b" style="cursor:pointer;"/>
    <text x="245" y="710" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12.5" font-weight="600" fill="#0f2610" style="pointer-events:none;">L2TP</text>
    <text x="245" y="728" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" font-weight="600" fill="#0f2610" style="pointer-events:none;">HEADER</text>

    <rect class="ff" data-key="l2tp-datos" x="330" y="670" width="710" height="90" rx="6" fill="#3f7fc4" style="cursor:pointer;"/>
    <text x="685" y="715" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="15" font-weight="600" fill="#eef4fb" style="pointer-events:none;">DATOS L2TP</text>
    <text x="685" y="734" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" fill="#cfe0f4" style="pointer-events:none;">→ trama PPP</text>

    <text x="245" y="788" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">6–12 B</text>
    <text x="685" y="788" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">variable</text>

    <line x1="330" y1="760" x2="200" y2="830" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>
    <line x1="1040" y1="760" x2="1000" y2="830" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>

    <rect x="192" y="822" width="816" height="106" rx="10" fill="#d4607f" fill-opacity="0.05" stroke="#d4607f" stroke-width="1" stroke-dasharray="5 4"/>

    <rect class="ff" data-key="ppp-header" x="200" y="830" width="160" height="90" rx="6" fill="#c9a63c" style="cursor:pointer;"/>
    <text x="280" y="870" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12.5" font-weight="600" fill="#2b2005" style="pointer-events:none;">PPP</text>
    <text x="280" y="888" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" font-weight="600" fill="#2b2005" style="pointer-events:none;">HEADER</text>

    <rect class="ff" data-key="payload-final" x="360" y="830" width="640" height="90" rx="6" fill="#3f7fc4" style="cursor:pointer;"/>
    <text x="680" y="875" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="16" font-weight="600" fill="#eef4fb" style="pointer-events:none;">DATOS REALES</text>
    <text x="680" y="894" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" fill="#cfe0f4" style="pointer-events:none;">paquete IP original del usuario</text>

    <text x="280" y="948" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">2 B</text>
    <text x="680" y="948" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">variable</text>
  </svg>

  <div style="display:flex; flex-wrap:wrap; gap:14px; margin-top:16px; padding-top:12px; border-top:1px solid #262d38; font-family:'JetBrains Mono', monospace; font-size:10.5px; color:#9aa1ac;">
    <span><span style="display:inline-block;width:9px;height:9px;border-radius:2px;background:#e8a33d;margin-right:5px;"></span>Ethernet</span>
    <span><span style="display:inline-block;width:9px;height:9px;border-radius:2px;background:#4fb0a8;margin-right:5px;"></span>IP</span>
    <span><span style="display:inline-block;width:9px;height:9px;border-radius:2px;background:#d4607f;margin-right:5px;"></span>ESP (IPsec)</span>
    <span><span style="display:inline-block;width:9px;height:9px;border-radius:2px;background:#8b7fd4;margin-right:5px;"></span>UDP</span>
    <span><span style="display:inline-block;width:9px;height:9px;border-radius:2px;background:#6bbf6b;margin-right:5px;"></span>L2TP</span>
    <span><span style="display:inline-block;width:9px;height:9px;border-radius:2px;background:#c9a63c;margin-right:5px;"></span>PPP</span>
    <span><span style="display:inline-block;width:9px;height:9px;border-radius:2px;background:#3f7fc4;margin-right:5px;"></span>Datos / payload</span>
    <span style="color:#d4607f;">┄ borde punteado = viaja cifrado</span>
  </div>

  <div id="frame-detail-l2tpipsec" style="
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
    <div id="frame-detail-title-l2tpipsec" style="
      font-family: 'JetBrains Mono', monospace;
      font-size: 13px;
      font-weight: 600;
      color: #e8a33d;
      margin-top: 14px;
      margin-bottom: 4px;
    ">Sin selección</div>
    <div id="frame-detail-body-l2tpipsec" style="font-size: 13px; color: #b8bec9; line-height: 1.5; padding-bottom: 14px;">
    </div>
  </div>

  <style>
    #frame-panel-l2tpipsec .ff:hover { filter: brightness(1.08); }
    #frame-panel-l2tpipsec .ff.active { stroke: #e6e8eb; stroke-width: 2.5; }
  </style>
</div>

<script>
(function() {
  var frameData = {
    "eth-preambulo": { title: "Preámbulo — 7 bytes", body: "Secuencia de sincronización de reloj entre transmisor y receptor. Igual en toda trama Ethernet, sin importar qué viaje adentro — en este caso, un túnel L2TP/IPsec completo." },
    "eth-sfd": { title: "SFD — 1 byte", body: "Start Frame Delimiter: marca el fin del preámbulo y el inicio real de los campos de control de la trama." },
    "eth-destino": { title: "MAC Destino — 6 bytes", body: "Dirección física del próximo salto en la red local (por ejemplo, el router de salida) — no confundir con las direcciones IP del túnel VPN, que van varias capas más adentro." },
    "eth-origen": { title: "MAC Origen — 6 bytes", body: "Dirección física del dispositivo que transmite esta trama en el tramo local." },
    "eth-tipo": { title: "Tipo (EtherType) — 2 bytes", body: "En este stack vale 0x0800 (IPv4), porque lo que sigue dentro de Datos es un paquete IP normal — el que efectivamente transporta todo el túnel L2TP/IPsec." },
    "eth-fcs": { title: "FCS — 4 bytes", body: "CRC de verificación de errores de toda la trama Ethernet. Protege el transporte local; no tiene nada que ver con el cifrado del túnel, que se verifica más adentro con el ICV de ESP." },
    "eth-datos": { title: "Datos (Ethernet) — contiene un paquete IP", body: "En este stack, acá viaja directamente un paquete IP normal: el que transporta el túnel completo. Tocá el bloque de abajo para ver el siguiente nivel." },
    "ip-header": { title: "Encabezado IP — 20 bytes (mínimo)", body: "Trae las IP públicas de los dos extremos del túnel VPN (por ejemplo, el gateway del cliente y el de la empresa) — no las IP reales de los hosts que se están comunicando, esas viajan escondidas más adentro. Sirve para que este paquete se rutee por Internet como cualquier otro, sin que los routers del medio sepan que adentro hay un túnel." },
    "ip-datos": { title: "Datos IP — variable", body: "Acá viaja el datagrama IPsec completo: el paquete ESP. Para cualquier router en el medio, esto es indistinguible de tráfico cifrado cualquiera — no puede ver ni L2TP ni, mucho menos, los datos reales de adentro." },
    "esp-header": { title: "Encabezado ESP — 8 bytes", body: "SPI (4 bytes): le dice al receptor qué asociación de seguridad usar, es decir, qué clave y qué algoritmo aplicar para descifrar. Número de secuencia (4 bytes): evita ataques de repetición, rechazando paquetes viejos reenviados por un atacante. Viaja sin cifrar — hace falta leerlo primero para saber cómo descifrar el resto." },
    "esp-payload": { title: "Carga cifrada ESP — variable", body: "Todo lo que sigue — UDP, L2TP, PPP y los datos reales — viaja cifrado con la clave de la asociación de seguridad. Ningún equipo intermedio puede leer el contenido: sólo los dos extremos del túnel IPsec tienen la clave. Tocá los bloques de abajo para ver qué hay adentro." },
    "esp-trailer": { title: "Trailer ESP — 2+ bytes", body: "Relleno de largo variable, más 2 campos de 1 byte: longitud del relleno y 'próximo encabezado' (indica qué protocolo sigue después de descifrar — en este caso, UDP). También viaja cifrado, como parte de la carga protegida." },
    "esp-auth": { title: "ICV / Autenticación — 12–16 bytes", body: "Código de integridad (HMAC) calculado sobre todo el paquete ESP. A diferencia de la carga, esto NO va cifrado — pero sí autenticado: el receptor lo verifica primero, antes de gastar tiempo descifrando, para descartar de una cualquier paquete alterado o falso." },
    "udp-header": { title: "Encabezado UDP — 8 bytes", body: "Puerto origen y destino 1701, reservado para L2TP. UDP no confirma entrega ni ordena paquetes — es liviano y rápido, y deja que L2TP y las capas de arriba manejen cualquier control adicional si hace falta." },
    "udp-datos": { title: "Datos UDP — variable", body: "Adentro viaja el paquete L2TP completo." },
    "l2tp-header": { title: "Encabezado L2TP — 6–12 bytes (variable)", body: "Identifica el Tunnel ID (a qué túnel L2TP pertenece) y el Session ID (a qué sesión PPP dentro de ese túnel), además de flags que indican si es un paquete de datos o de control. Es el que realmente arma y sostiene el túnel virtual entre los dos extremos, como si tendieran un cable punto a punto sobre toda la infraestructura anterior." },
    "l2tp-datos": { title: "Datos L2TP — variable", body: "Adentro viaja la trama PPP completa." },
    "ppp-header": { title: "Encabezado PPP — 2 bytes (típico)", body: "Campo Protocolo: indica qué lleva adentro (normalmente 0x0021 = IP). En la práctica, los campos clásicos de Address y Control casi siempre se omiten por compresión (ACFC), así que en general esto es lo único que viaja. Le da a los dos extremos la sensación de estar conectados por un enlace punto a punto directo, aunque en realidad atraviesan Internet entero por dentro de todas las capas anteriores." },
    "payload-final": { title: "Datos reales — variable", body: "El paquete IP original del usuario, de punta a punta: acá sí aparecen las direcciones IP verdaderas del origen y el destino reales de la comunicación. Es el mismo dato que, en la trama Ethernet de arriba, quedaba escondido en el campo Datos — sólo que ahora se ve todo el camino: PPP lo empaquetó, L2TP le abrió un túnel, IPsec ESP lo cifró y firmó, un paquete IP lo ruteó por Internet, y finalmente viajó dentro de una trama Ethernet común, como cualquier otra." }
  };

  var svgFields = document.querySelectorAll('#frame-svg-l2tpipsec .ff');
  var titleEl = document.getElementById('frame-detail-title-l2tpipsec');
  var bodyEl = document.getElementById('frame-detail-body-l2tpipsec');
  var detailEl = document.getElementById('frame-detail-l2tpipsec');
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


# Spanning Tree Protocol
STP **no es hardware** y **no es una trama** en sí misma. STP es **software (lógica/algoritmo)** que corre dentro de la CPU de tu Switch.

Imaginá al switch como una computadora. El procesador del switch tiene un "programa" que siempre está ejecutándose. Ese programa es el protocolo STP. Su trabajo es **tomar decisiones** sobre qué puertos están abiertos y cuáles cerrados para evitar bucles.

Como el Switch no puede adivinar qué hay en el otro extremo del cable, necesita enviarle mensajes a los otros switches. Para eso utiliza un formato de mensaje muy específico llamado **BPDU (Bridge Protocol Data Unit)**.

Acá está la clave: **La BPDU es la "trama" que transporta el protocolo STP.**
- **El Protocolo (STP):** Es el cerebro que dice: _"Si recibo esta información, debo bloquear este puerto"_.
- **La Trama (BPDU):** Es el sobre que envía el Switch por el cable con información como: _"Hola, soy el Switch A, mi prioridad es X, mi costo para llegar al raíz es Y"_.

- **Encendido:** Cuando prendés el switch, el "software" (STP) se inicia.
- **Comunicación:** El switch empieza a enviar **BPDUs** por todos sus puertos hacia afuera. Es como si gritara: _"¡Hola! ¿Hay alguien ahí? ¿Quién tiene la prioridad más alta (el número más bajo) para ser el Jefe (Root Bridge)?"_.
- **Votación:** Todos los switches de la red se comparan sus BPDUs. El que tenga la "prioridad" más baja gana y se vuelve el **Root Bridge** (el jefe de la red).
- **Cálculo:** Todos los demás switches, ahora que saben quién es el Jefe, calculan cuál es el camino más corto para llegar a él.
- **Acción (Blocking):** Si el switch detecta que tiene dos cables que llegan al mismo lugar, el software (STP) dice: _"Ok, el camino A es más rápido. Voy a mantener el camino A abierto (Forwarding) y voy a bloquear el camino B (Blocking)"_.

``` artifact
height=350
<div id="frame-panel-bpdu" style="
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
  ">Trama con BPDU (STP) &middot; tocá un campo</div>
  <div style="font-size: 11.5px; color: #4a5262; margin-bottom: 14px;">Cada fila muestra qué hay adentro del campo de arriba. Volvé a tocar el mismo campo para cerrar el detalle.</div>

  <svg id="frame-svg-bpdu" viewBox="0 0 1200 520" xmlns="http://www.w3.org/2000/svg" style="width:100%; height:auto; display:block;">

    <rect class="ff" data-key="eth-preambulo" x="0" y="30" width="160" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="80" y="81" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="14" font-weight="600" fill="#12151a" style="pointer-events:none;">PREÁMBULO</text>

    <rect class="ff" data-key="eth-sfd" x="160" y="30" width="50" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="185" y="66" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12" font-weight="600" fill="#12151a" style="pointer-events:none;">S</text>
    <text x="185" y="82" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12" font-weight="600" fill="#12151a" style="pointer-events:none;">F</text>
    <text x="185" y="98" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="12" font-weight="600" fill="#12151a" style="pointer-events:none;">D</text>

    <rect class="ff" data-key="eth-destino" x="210" y="30" width="155" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="287.5" y="76" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="13" font-weight="600" fill="#12151a" style="pointer-events:none;">DESTINO</text>
    <text x="287.5" y="94" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="9.5" fill="#4a3410" style="pointer-events:none;">01:80:C2:00:00:00</text>

    <rect class="ff" data-key="eth-origen" x="365" y="30" width="155" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="442.5" y="81" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="14" font-weight="600" fill="#12151a" style="pointer-events:none;">ORIGEN</text>

    <rect class="ff" data-key="eth-tipo" x="520" y="30" width="95" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="567.5" y="76" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="13" font-weight="600" fill="#12151a" style="pointer-events:none;">LONG.</text>
    <text x="567.5" y="94" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="9.5" fill="#4a3410" style="pointer-events:none;">no EtherType</text>

    <rect class="ff" data-key="eth-datos" x="615" y="30" width="430" height="90" rx="6" fill="#3f7fc4" style="cursor:pointer;"/>
    <text x="830" y="75" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="16" font-weight="600" fill="#eef4fb" style="pointer-events:none;">DATOS</text>
    <text x="830" y="94" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" fill="#cfe0f4" style="pointer-events:none;">→ LLC + BPDU</text>

    <rect class="ff" data-key="eth-fcs" x="1045" y="30" width="155" height="90" rx="6" fill="#e8a33d" style="cursor:pointer;"/>
    <text x="1122.5" y="81" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="14" font-weight="600" fill="#12151a" style="pointer-events:none;">FCS</text>

    <text x="80" y="148" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">7 B</text>
    <text x="185" y="148" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">1 B</text>
    <text x="287.5" y="148" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">6 B</text>
    <text x="442.5" y="148" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">6 B</text>
    <text x="567.5" y="148" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">2 B</text>
    <text x="830" y="148" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">variable</text>
    <text x="1122.5" y="148" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">4 B</text>

    <line x1="615" y1="120" x2="40" y2="190" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>
    <line x1="1045" y1="120" x2="1160" y2="190" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>

    <rect class="ff" data-key="llc-header" x="40" y="190" width="150" height="90" rx="6" fill="#4fb0a8" style="cursor:pointer;"/>
    <text x="115" y="230" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="13" font-weight="600" fill="#0c2321" style="pointer-events:none;">LLC</text>
    <text x="115" y="248" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" font-weight="600" fill="#0c2321" style="pointer-events:none;">(sub-sobre)</text>

    <rect class="ff" data-key="bpdu-body" x="190" y="190" width="970" height="90" rx="6" fill="#3f7fc4" style="cursor:pointer;"/>
    <text x="675" y="235" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="15" font-weight="600" fill="#eef4fb" style="pointer-events:none;">BPDU</text>
    <text x="675" y="254" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" fill="#cfe0f4" style="pointer-events:none;">Configuration BPDU — cuerpo del mensaje STP</text>

    <text x="115" y="308" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">3 B</text>
    <text x="675" y="308" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" fill="#7a8290">35 B</text>

    <line x1="190" y1="280" x2="0" y2="350" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>
    <line x1="1160" y1="280" x2="1200" y2="350" stroke="#414a58" stroke-width="1.5" stroke-dasharray="4 4"/>

    <rect class="ff" data-key="protocol-id" x="0" y="350" width="110" height="90" rx="6" fill="#8b7fd4" style="cursor:pointer;"/>
    <text x="55" y="391" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" font-weight="600" fill="#161233" style="pointer-events:none;">PROTOCOL</text>
    <text x="55" y="406" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" font-weight="600" fill="#161233" style="pointer-events:none;">ID</text>

    <rect class="ff" data-key="version" x="110" y="350" width="50" height="90" rx="6" fill="#8b7fd4" style="cursor:pointer;"/>
    <text x="135" y="399" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" font-weight="600" fill="#161233" style="pointer-events:none;">VER</text>

    <rect class="ff" data-key="bpdu-type" x="160" y="350" width="60" height="90" rx="6" fill="#8b7fd4" style="cursor:pointer;"/>
    <text x="190" y="399" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" font-weight="600" fill="#161233" style="pointer-events:none;">TYPE</text>

    <rect class="ff" data-key="flags" x="220" y="350" width="65" height="90" rx="6" fill="#8b7fd4" style="cursor:pointer;"/>
    <text x="252.5" y="399" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" font-weight="600" fill="#161233" style="pointer-events:none;">FLAGS</text>

    <rect class="ff" data-key="root-id" x="285" y="350" width="130" height="90" rx="6" fill="#8b7fd4" style="cursor:pointer;"/>
    <text x="350" y="399" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" font-weight="600" fill="#161233" style="pointer-events:none;">ROOT ID</text>

    <rect class="ff" data-key="root-path-cost" x="415" y="350" width="110" height="90" rx="6" fill="#8b7fd4" style="cursor:pointer;"/>
    <text x="470" y="391" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" font-weight="600" fill="#161233" style="pointer-events:none;">ROOT PATH</text>
    <text x="470" y="406" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" font-weight="600" fill="#161233" style="pointer-events:none;">COST</text>

    <rect class="ff" data-key="bridge-id" x="525" y="350" width="130" height="90" rx="6" fill="#8b7fd4" style="cursor:pointer;"/>
    <text x="590" y="399" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" font-weight="600" fill="#161233" style="pointer-events:none;">BRIDGE ID</text>

    <rect class="ff" data-key="port-id" x="655" y="350" width="90" height="90" rx="6" fill="#8b7fd4" style="cursor:pointer;"/>
    <text x="700" y="399" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10.5" font-weight="600" fill="#161233" style="pointer-events:none;">PORT ID</text>

    <rect class="ff" data-key="message-age" x="745" y="350" width="90" height="90" rx="6" fill="#8b7fd4" style="cursor:pointer;"/>
    <text x="790" y="391" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" font-weight="600" fill="#161233" style="pointer-events:none;">MSG</text>
    <text x="790" y="406" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" font-weight="600" fill="#161233" style="pointer-events:none;">AGE</text>

    <rect class="ff" data-key="max-age" x="835" y="350" width="90" height="90" rx="6" fill="#8b7fd4" style="cursor:pointer;"/>
    <text x="880" y="391" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" font-weight="600" fill="#161233" style="pointer-events:none;">MAX</text>
    <text x="880" y="406" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" font-weight="600" fill="#161233" style="pointer-events:none;">AGE</text>

    <rect class="ff" data-key="hello-time" x="925" y="350" width="80" height="90" rx="6" fill="#8b7fd4" style="cursor:pointer;"/>
    <text x="965" y="391" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" font-weight="600" fill="#161233" style="pointer-events:none;">HELLO</text>
    <text x="965" y="406" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" font-weight="600" fill="#161233" style="pointer-events:none;">TIME</text>

    <rect class="ff" data-key="forward-delay" x="1005" y="350" width="195" height="90" rx="6" fill="#8b7fd4" style="cursor:pointer;"/>
    <text x="1102.5" y="391" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" font-weight="600" fill="#161233" style="pointer-events:none;">FORWARD</text>
    <text x="1102.5" y="406" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="11" font-weight="600" fill="#161233" style="pointer-events:none;">DELAY</text>

    <text x="55" y="458" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" fill="#7a8290">2 B</text>
    <text x="135" y="458" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" fill="#7a8290">1 B</text>
    <text x="190" y="458" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" fill="#7a8290">1 B</text>
    <text x="252.5" y="458" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" fill="#7a8290">1 B</text>
    <text x="350" y="458" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" fill="#7a8290">8 B</text>
    <text x="470" y="458" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" fill="#7a8290">4 B</text>
    <text x="590" y="458" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" fill="#7a8290">8 B</text>
    <text x="700" y="458" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" fill="#7a8290">2 B</text>
    <text x="790" y="458" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" fill="#7a8290">2 B</text>
    <text x="880" y="458" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" fill="#7a8290">2 B</text>
    <text x="965" y="458" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" fill="#7a8290">2 B</text>
    <text x="1102.5" y="458" text-anchor="middle" font-family="JetBrains Mono, monospace" font-size="10" fill="#7a8290">2 B</text>
  </svg>

  <div style="display:flex; flex-wrap:wrap; gap:14px; margin-top:16px; padding-top:12px; border-top:1px solid #262d38; font-family:'JetBrains Mono', monospace; font-size:10.5px; color:#9aa1ac;">
    <span><span style="display:inline-block;width:9px;height:9px;border-radius:2px;background:#e8a33d;margin-right:5px;"></span>Ethernet</span>
    <span><span style="display:inline-block;width:9px;height:9px;border-radius:2px;background:#4fb0a8;margin-right:5px;"></span>LLC</span>
    <span><span style="display:inline-block;width:9px;height:9px;border-radius:2px;background:#3f7fc4;margin-right:5px;"></span>Contenido / se abre abajo</span>
    <span><span style="display:inline-block;width:9px;height:9px;border-radius:2px;background:#8b7fd4;margin-right:5px;"></span>Campos de la BPDU</span>
  </div>

  <div id="frame-detail-bpdu" style="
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
    <div id="frame-detail-title-bpdu" style="
      font-family: 'JetBrains Mono', monospace;
      font-size: 13px;
      font-weight: 600;
      color: #e8a33d;
      margin-top: 14px;
      margin-bottom: 4px;
    ">Sin selección</div>
    <div id="frame-detail-body-bpdu" style="font-size: 13px; color: #b8bec9; line-height: 1.5; padding-bottom: 14px;">
    </div>
  </div>

  <style>
    #frame-panel-bpdu .ff:hover { filter: brightness(1.08); }
    #frame-panel-bpdu .ff.active { stroke: #e6e8eb; stroke-width: 2.5; }
  </style>
</div>

<script>
(function() {
  var frameData = {
    "eth-preambulo": { title: "Preámbulo — 7 bytes", body: "Secuencia de sincronización de reloj entre transmisor y receptor. Igual en cualquier trama Ethernet, sin importar qué viaje adentro." },
    "eth-sfd": { title: "SFD — 1 byte", body: "Start Frame Delimiter: marca el fin del preámbulo y el inicio real de los campos de control de la trama." },
    "eth-destino": { title: "MAC Destino — 6 bytes", body: "Para las BPDUs siempre vale 01:80:C2:00:00:00, una dirección de Multicast especial reservada solo para STP. Cualquier switch que ve esa dirección sabe: 'ojo, esto es una BPDU, no la reenvíes, procesala vos mismo'." },
    "eth-origen": { title: "MAC Origen — 6 bytes", body: "La MAC del puerto del switch que está enviando este mensaje — la de esa interfaz puntual, no una MAC genérica del equipo." },
    "eth-tipo": { title: "Longitud — 2 bytes (no es EtherType)", body: "Como la BPDU no es un protocolo de capa superior como IP o ARP, este campo no funciona como EtherType acá. Su valor es ≤ 1500, así que se interpreta como Longitud: indica cuántos bytes ocupan juntos LLC + BPDU. Es la otra cara del mismo campo que, según el valor, puede significar 'tipo' o 'longitud'." },
    "eth-fcs": { title: "FCS — 4 bytes", body: "CRC de verificación de errores de toda la trama, calculado por el switch que envía y comprobado por el que recibe." },
    "eth-datos": { title: "Datos — contiene LLC + BPDU", body: "Acá no viaja un paquete IP: viaja el encabezado LLC seguido del cuerpo de la BPDU, la información real de gestión de STP. Tocá el bloque de abajo para el detalle." },
    "llc-header": { title: "LLC (Logical Link Control) — 3 bytes", body: "Es el 'sub-sobre': un sello que le avisa al receptor 'no busques un paquete IP acá adentro, esto es tráfico de gestión de capa 2'. Trae 3 campos de 1 byte cada uno — DSAP y SSAP (ambos valen 0x42, el código reservado para STP) y Control (vale 0x03, indica un frame no numerado, sin confirmación de entrega)." },
    "bpdu-body": { title: "BPDU — 35 bytes (Configuration BPDU)", body: "Acá está la inteligencia del protocolo: toda la información que STP necesita para elegir el switch raíz (Root Bridge), calcular caminos y decidir qué puertos bloquear. Tocá los bloques de abajo para el detalle de cada campo." },
    "protocol-id": { title: "Protocol ID — 2 bytes", body: "Identificador del protocolo. Siempre vale 0 — es el código reservado para STP, no cambia nunca." },
    "version": { title: "Version — 1 byte", body: "Indica qué versión de STP se está usando: 0 para el STP original (802.1D clásico), 2 para RSTP (Rapid STP), 3 para MSTP (Multiple STP)." },
    "bpdu-type": { title: "Type (Tipo de BPDU) — 1 byte", body: "Hay dos tipos principales: Configuration BPDU (0x00), la que se usa para votar y mantener la topología normalmente; y TCN — Topology Change Notification (0x80), un mensaje de urgencia que avisa 'se cayó un enlace, recalculemos todo'." },
    "flags": { title: "Flags — 1 byte", body: "Byte de banderas que indica si hubo un cambio de topología (Topology Change). En RSTP, este mismo byte también codifica el rol y el estado del puerto que envía la BPDU." },
    "root-id": { title: "Root ID — 8 bytes", body: "El 'DNI' del switch que todos consideran el Jefe (Root Bridge): 2 bytes de prioridad + 6 bytes de dirección MAC. Todos los switches del dominio STP deberían coincidir en este valor una vez que la red converge." },
    "root-path-cost": { title: "Root Path Cost — 4 bytes", body: "Cuánto le cuesta a este switch llegar hasta el Root Bridge, sumando el costo de cada enlace en el camino. Si el switch que envía la BPDU ES el Root Bridge, este valor es 0." },
    "bridge-id": { title: "Bridge ID — 8 bytes", body: "El 'DNI' del switch que efectivamente está enviando este mensaje: 2 bytes de prioridad + 6 bytes de MAC. Se compara contra el Root ID para saber si este switch se cree a sí mismo el Jefe o no." },
    "port-id": { title: "Port ID — 2 bytes", body: "Identifica el puerto específico del switch por el que se envió esta BPDU: 1 byte de prioridad de puerto + 1 byte de número de puerto. Sirve para desempatar cuando dos puertos del mismo switch podrían usarse para el mismo camino." },
    "message-age": { title: "Message Age — 2 bytes", body: "Cuántos segundos pasaron desde que el Root Bridge generó originalmente la información de esta BPDU. Se va incrementando en cada switch que la retransmite, para detectar información vieja." },
    "max-age": { title: "Max Age — 2 bytes", body: "Si pasan más segundos que este valor sin recibir una BPDU nueva por un puerto, el switch asume que ese camino se rompió y empieza a recalcular la topología. Valor típico: 20 segundos." },
    "hello-time": { title: "Hello Time — 2 bytes", body: "Cada cuánto tiempo se manda una BPDU nueva. Es el 'latido del corazón' de STP: normalmente cada 2 segundos." },
    "forward-delay": { title: "Forward Delay — 2 bytes", body: "Cuánto tiempo espera un puerto en cada estado de transición (bloqueado → escuchando → aprendiendo → enviando) antes de pasar al siguiente. Valor típico: 15 segundos, así que pasar de bloqueado a enviando datos tarda unos 30 segundos en total." }
  };

  var svgFields = document.querySelectorAll('#frame-svg-bpdu .ff');
  var titleEl = document.getElementById('frame-detail-title-bpdu');
  var bodyEl = document.getElementById('frame-detail-body-bpdu');
  var detailEl = document.getElementById('frame-detail-bpdu');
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