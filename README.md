[montas.html](https://github.com/user-attachments/files/30685562/montas.html)
# Montas-<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Montas - ARCADIA</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@500;600;700;800&family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#1D2420; --concrete:#E7E5DA; --paper:#F3F2EA; --steel:#45585A; --steel-dark:#283536;
    --line:#C9C6B4; --muted:#65706A; --tag:#DB9F1F; --tag-ink:#5C4109; --pasture:#3E6B45; --barn:#A5392A;
    --focus:#DB9F1F;
  }
  *{box-sizing:border-box;}
  body{margin:0;font-family:'IBM Plex Sans',-apple-system,Segoe UI,Arial,sans-serif;background:var(--concrete);color:var(--ink);}
  h1,h2,h3{font-family:'Barlow Condensed',sans-serif;}
  button:focus-visible,input:focus-visible,select:focus-visible{outline:2px solid var(--focus);outline-offset:1px;}

  header{background:var(--steel-dark);color:#F3F2EA;padding:12px 22px;display:flex;justify-content:space-between;align-items:center;border-bottom:3px solid var(--tag);}
  header h1{font-size:21px;margin:0;font-weight:700;letter-spacing:.06em;text-transform:uppercase;}
  header h1::before{content:'⛛ ';color:var(--tag);}
  .hamburger{background:transparent;border:1px solid rgba(255,255,255,.35);color:#fff;font-size:17px;cursor:pointer;padding:4px 10px;border-radius:3px;}

  .layout{display:flex;align-items:flex-start;}
  .sidebar{width:216px;flex-shrink:0;background:var(--steel);border-right:3px solid var(--steel-dark);min-height:calc(100vh - 54px);transition:margin-left .2s ease;}
  .sidebar.collapsed{margin-left:-216px;}
  .sidebar button{display:block;width:100%;min-height:44px;text-align:left;border:none;background:transparent;padding:14px 20px;font-family:'Barlow Condensed',sans-serif;font-size:15px;font-weight:600;letter-spacing:.03em;text-transform:uppercase;color:#DCE3E0;cursor:pointer;border-left:4px solid transparent;transition:background .15s ease, border-color .15s ease;}
  .sidebar button:hover{background:rgba(255,255,255,.06);}
  .sidebar button.active{color:var(--ink);background:var(--tag);border-left-color:var(--steel-dark);}
  .nav-parent{display:flex !important;justify-content:space-between;align-items:center;}
  .chevron{transition:transform .15s ease;font-size:11px;}
  .chevron.open{transform:rotate(90deg);}
  .submenu{display:none;background:var(--steel-dark);}
  .submenu.open{display:block;}
  .submenu button{padding-left:36px;font-size:13px;color:#B9C4C0;border-left:4px solid transparent;}
  .submenu button.active{color:var(--ink);background:var(--tag);}

  main{flex:1;padding:22px;max-width:1000px;margin:0 auto;min-width:0;}
  .filtros-fecha{display:flex;gap:10px;align-items:flex-end;flex-wrap:wrap;margin-bottom:16px;}
  .filtros-fecha div{flex:0 0 auto;}
  .view{display:none;} .view.active{display:block;}
  .registro-panel{display:none;}
  .registro-panel.active-sub{display:block;}

  .cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:12px;margin-bottom:20px;}
  .card{background:var(--paper);border:1px solid var(--line);border-left:4px solid var(--steel);border-radius:3px;padding:16px;}
  .card .num{font-family:'Barlow Condensed',sans-serif;font-size:32px;font-weight:700;line-height:1;}
  .card .lbl{font-size:11px;color:var(--muted);margin-top:6px;text-transform:uppercase;letter-spacing:.04em;}

  .panel{background:var(--paper);border:1px solid var(--line);border-radius:3px;padding:20px;margin-bottom:16px;position:relative;}
  .panel::before{content:'';position:absolute;top:14px;left:-1px;width:8px;height:8px;border-radius:50%;background:var(--concrete);border:1px solid var(--line);}
  .panel h2{font-size:19px;margin:0 0 14px;font-weight:700;letter-spacing:.01em;padding-bottom:10px;border-bottom:2px solid var(--ink);text-transform:uppercase;}

  .grid-form{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px;}
  label{font-size:11px;color:var(--muted);display:block;margin-bottom:4px;text-transform:uppercase;letter-spacing:.03em;font-weight:600;}
  input,select{width:100%;padding:11px 9px;min-height:44px;border:1px solid var(--line);border-radius:2px;font-size:14px;background:#fff;color:var(--ink);font-family:inherit;transition:border-color .15s ease;}
  .dosis-block{border:1px dashed var(--line);border-radius:2px;padding:10px;margin-top:10px;}
  .dosis-block h3{font-size:12px;margin:0 0 8px;color:var(--muted);text-transform:uppercase;letter-spacing:.04em;}

  .btn{background:var(--pasture);color:#fff;border:none;padding:12px 20px;min-height:44px;border-radius:2px;font-family:'Barlow Condensed',sans-serif;font-size:15px;font-weight:700;letter-spacing:.04em;text-transform:uppercase;cursor:pointer;transition:filter .15s ease, transform .1s ease;}
  .btn:active{transform:scale(0.98);}
  .btn:hover{filter:brightness(1.08);}
  .btn.secondary{background:#fff;color:var(--steel-dark);border:1px solid var(--steel);}
  .btn.danger{background:var(--barn);}

  table{width:100%;border-collapse:collapse;font-size:13px;}
  th,td{padding:9px 6px;border-bottom:1px solid var(--line);text-align:left;white-space:nowrap;}
  th{color:var(--muted);font-weight:600;font-size:10px;text-transform:uppercase;letter-spacing:.05em;}
  #tabla-activas td:first-child,#tabla-recientes td:first-child,#consulta-resultado td:first-child,#tabla-historial td:first-child,#tabla-rep-dosis1 td:first-child,#tabla-rep-dosis2 td:first-child,#tabla-rep-dosis3 td:first-child,#tabla-rep-repeticiones td:first-child,#tabla-rep-mortalidad td:first-child,#historial-consulta-resultado td:first-child,#tabla-rev-inseminadas td:first-child,#tabla-rev-repeticiones td:first-child,#tabla-rev-mortalidad td:first-child,#tabla-rev-novedades td:first-child,#tabla-rev-gestacion td:first-child{
    font-family:'IBM Plex Mono',monospace;font-weight:600;background:var(--tag);color:var(--tag-ink);
    border-radius:2px;padding:2px 7px;display:inline-block;position:relative;padding-left:14px;
  }
  #tabla-activas td:first-child::before,#tabla-recientes td:first-child::before,#consulta-resultado td:first-child::before,#tabla-historial td:first-child::before,#tabla-rep-dosis1 td:first-child::before,#tabla-rep-dosis2 td:first-child::before,#tabla-rep-dosis3 td:first-child::before,#tabla-rep-repeticiones td:first-child::before,#tabla-rep-mortalidad td:first-child::before,#historial-consulta-resultado td:first-child::before,#tabla-rev-inseminadas td:first-child::before,#tabla-rev-repeticiones td:first-child::before,#tabla-rev-mortalidad td:first-child::before,#tabla-rev-novedades td:first-child::before,#tabla-rev-gestacion td:first-child::before{
    content:'';position:absolute;left:5px;top:50%;transform:translateY(-50%);width:4px;height:4px;border-radius:50%;background:var(--tag-ink);opacity:.5;
  }

  .pill{padding:3px 9px;border-radius:2px;font-size:10px;font-weight:700;text-transform:uppercase;letter-spacing:.04em;}
  .pill.abierta{background:#fde3d3;color:var(--barn);}
  .pill.cerrada{background:#dce8dc;color:var(--pasture);}
  .pill.repite{background:#f6dfa8;color:var(--tag-ink);}
  .pill.alojada{background:#dde3e0;color:var(--steel-dark);}

  .cat-list{display:flex;flex-direction:column;gap:6px;margin-top:10px;}
  .cat-row{display:flex;align-items:center;gap:8px;padding:8px;border:1px solid var(--line);border-radius:2px;background:#fff;}
  .cat-row input{flex:1;}
  .cat-row .toggle{width:auto;flex:0;}

  .mapa-3d-wrapper{perspective:1500px;padding:10px 0 30px;overflow-x:auto;}
  .mapa-3d{transform:rotateX(38deg);transform-style:preserve-3d;transform-origin:50% 0%;min-width:760px;}
  .fila-jaulas{display:flex;gap:5px;margin-bottom:8px;align-items:stretch;}
  .fila-label{width:30px;display:flex;align-items:center;justify-content:center;font-family:'IBM Plex Mono',monospace;font-size:11px;color:var(--muted);font-weight:600;}
  .jaula-cell{flex:1;min-width:26px;height:46px;border-radius:2px;border:1px solid var(--steel);background:repeating-linear-gradient(90deg,#EFEDE2,#EFEDE2 3px,#E2DFCF 3px,#E2DFCF 4px);display:flex;flex-direction:column;align-items:center;justify-content:center;font-family:'IBM Plex Mono',monospace;font-size:8px;color:var(--muted);cursor:pointer;position:relative;transition:filter .15s ease, box-shadow .15s ease;}
  .jaula-cell.ocupada{background:#dde9dc;border-color:var(--pasture);color:var(--pasture);font-weight:700;}
  .jaula-cell.repite{background:#f3d9d1;border-color:var(--barn);color:var(--barn);font-weight:700;}
  .jaula-cell.celador{background:#f6e2ab;border-color:var(--tag);color:var(--tag-ink);}
  .jaula-cell.resaltada{box-shadow:0 0 0 3px var(--focus);z-index:2;}
  .jaula-cell .semana-repite{font-size:6px;opacity:.85;}
  .jaula-cell:hover{filter:brightness(0.95);}
  .jaula-cell svg{width:14px;height:14px;margin-bottom:1px;}
  .pasillo-central{width:16px;}

  .modal-overlay{position:absolute;inset:0;background:rgba(29,36,32,0.55);display:flex;align-items:center;justify-content:center;z-index:50;padding:20px;}
  .tarjeta{background:var(--paper);border-radius:3px;padding:22px;max-width:380px;width:100%;box-shadow:0 14px 34px rgba(0,0,0,0.28);border-top:5px solid var(--tag);}
  .tarjeta h3{margin:0 0 4px;font-size:22px;font-family:'IBM Plex Mono',monospace;}
  .tarjeta .fila-dato{display:flex;justify-content:space-between;padding:7px 0;border-bottom:1px solid var(--line);font-size:13px;}
  .tarjeta .fila-dato span:first-child{color:var(--muted);text-transform:uppercase;font-size:11px;letter-spacing:.03em;}
  .tarjeta-header{display:flex;align-items:center;gap:10px;margin-bottom:10px;}
  .tarjeta-header svg{width:36px;height:36px;}

  .actions{display:flex;gap:10px;margin-top:14px;}
  .small{font-size:12px;color:var(--muted);}
  .barchart{display:flex;flex-direction:column;gap:8px;}
  .barchart-row{display:flex;align-items:center;gap:10px;}
  .barchart-label{width:64px;font-family:'IBM Plex Mono',monospace;font-size:12px;font-weight:600;flex-shrink:0;}
  .barchart-track{flex:1;background:var(--concrete);border-radius:2px;height:20px;overflow:hidden;}
  .barchart-fill{height:100%;border-radius:2px;background:var(--steel);min-width:3%;}
  .barchart-value{width:26px;text-align:right;font-size:12px;font-weight:600;flex-shrink:0;}
  @media (prefers-reduced-motion: reduce){
    *{transition:none !important; animation:none !important;}
  }
</style>
</head>
<body>

<header>
  <div style="display:flex;align-items:center;gap:8px;">
    <button class="hamburger" onclick="toggleSidebar()" aria-label="Mostrar u ocultar menú">&#9776;</button>
    <h1>Montas · ARCADIA</h1>
  </div>
  <span class="small" id="fecha-hoy" style="color:#e5e7eb;"></span>
</header>

<div class="layout">
<div class="sidebar" id="sidebar">
  <button data-view="dashboard" class="active">Dashboard</button>
  <button class="nav-parent" onclick="toggleSubmenuRegistro()" aria-expanded="false" id="btn-registro-parent">Registro <span class="chevron" id="chevron-registro">&#9656;</span></button>
  <div class="submenu" id="submenu-registro">
    <button data-view="registro" data-sub="ingreso">Ingreso de cerdas</button>
    <button data-view="registro" data-sub="inseminacion">Registro de inseminación</button>
    <button data-view="registro" data-sub="estado">Estado de la cerda</button>
    <button data-view="registro" data-sub="repeticion">Repetición de celo</button>
    <button data-view="registro" data-sub="cambio">Cambio de corral</button>
    <button data-view="registro" data-sub="salida">Salida / limpieza de jaula</button>
    <button data-view="registro" data-sub="condicion">Condición corporal</button>
    <button data-view="registro" data-sub="novedad">Novedades</button>
  </div>
  <button data-view="reporte">Reporte diario</button>
  <button data-view="revision">Revisión</button>
  <button data-view="historial">Historial de Montas</button>
  <button data-view="consulta">Consulta por cerda</button>
  <button data-view="mapa">Mapa</button>
  <button data-view="catalogos">Catálogos</button>
</div>

<main>

  <!-- DASHBOARD -->
  <div class="view active" id="view-dashboard">
    <div class="filtros-fecha">
      <div><label>Desde</label><input type="date" id="df-desde"></div>
      <div><label>Hasta</label><input type="date" id="df-hasta"></div>
      <div><button class="btn secondary" onclick="renderDashboard()">Aplicar filtro</button></div>
      <div><button class="btn secondary" onclick="document.getElementById('df-desde').value='';document.getElementById('df-hasta').value='';renderDashboard()">Quitar filtro</button></div>
    </div>
    <div class="cards">
      <div class="card"><div class="num" id="d-abiertas">0</div><div class="lbl">Cerdas abiertas (en celo)</div></div>
      <div class="card"><div class="num" id="d-cerradas">0</div><div class="lbl">Cerdas cerradas</div></div>
      <div class="card"><div class="num" id="d-repiten">0</div><div class="lbl">Repitiendo celo</div></div>
      <div class="card"><div class="num" id="d-alojadas">0</div><div class="lbl">Alojadas (sin inseminar)</div></div>
    </div>
    <div class="panel">
      <h2>Jaulas usadas por tipo</h2>
      <div class="cards" style="margin-bottom:0;">
        <div class="card"><div class="num" id="d-jaulas-usadas">0 / 260</div><div class="lbl">Jaulas usadas (total)</div></div>
        <div class="card"><div class="num" id="d-jaulas-alojadas">0</div><div class="lbl">Solo alojamiento</div></div>
        <div class="card"><div class="num" id="d-jaulas-inseminadas">0</div><div class="lbl">Inseminadas</div></div>
        <div class="card"><div class="num" id="d-jaulas-repiten">0</div><div class="lbl">Repitiendo celo</div></div>
      </div>
    </div>
    <div class="panel">
      <h2>Por inseminador</h2>
      <div style="overflow-x:auto;"><table id="tabla-ranking"><thead>
        <tr><th>Inseminador</th><th>Inseminadas</th><th>Preñadas</th><th>Repiten</th><th>% cierre</th></tr>
      </thead><tbody></tbody></table></div>
    </div>
    <div class="panel">
      <h2>Machos con más hembras cubiertas (1ª dosis)</h2>
      <div id="chart-cobertura" class="barchart"></div>
    </div>
    <div class="panel">
      <h2>Machos con más hembras preñadas</h2>
      <div id="chart-preñadas" class="barchart"></div>
    </div>
    <div class="panel">
      <h2>Machos con más repeticiones de celo</h2>
      <div id="chart-repeticiones" class="barchart"></div>
    </div>
    <div class="panel">
      <h2>Últimos registros</h2>
      <div style="overflow-x:auto;"><table id="tabla-recientes"><thead>
        <tr><th>Chip</th><th>Jaula</th><th>Fecha IA 1</th><th>Estado</th><th>Inseminador</th></tr>
      </thead><tbody></tbody></table></div>
    </div>
  </div>

  <!-- REGISTRO -->
  <div class="view" id="view-registro">

    <div class="panel registro-panel" data-key="ingreso">
      <h2>Ingreso de la cerda al galpón</h2>
      <div class="grid-form">
        <div><label>Código (interno)</label><input id="ing-codigo" placeholder="Ej. 7687"></div>
        <div><label>Arete RFID / Chip (alimentación)</label><input id="ing-chip" placeholder="Ej. 657090"></div>
        <div><label>Categoría</label>
          <select id="ing-categoria"><option>Destete</option><option>Repetidora</option><option>Quedada</option><option>Reemplazo</option><option>Bisabuela</option></select>
        </div>
        <div><label>Línea</label>
          <select id="ing-linea"><option>TN70</option><option>Abuela</option></select>
        </div>
        <div><label>Jaula asignada</label><select id="ing-jaula"></select></div>
        <div><label>Condición corporal</label>
          <select id="ing-condicion"><option>Normal</option><option>Flaca</option><option>Gorda</option></select>
        </div>
        <div><label>Alimento sugerido (automático)</label><input id="ing-alimento" disabled></div>
        <div><label>Propósito</label>
          <select id="ing-proposito"><option value="inseminacion">Entra a inseminación</option><option value="alojada">Solo alojada (sin inseminar aún)</option></select>
        </div>
        <div><label>Fecha de ingreso</label><input id="ing-fecha" type="date"></div>
        <div><label>Semana (automática)</label><input id="ing-semana" disabled></div>
      </div>
      <div class="actions"><button class="btn" onclick="guardarIngreso()">Registrar ingreso</button></div>
      <p class="small">La semana se calcula automáticamente según la fecha de ingreso. Si tu calendario porcino cuenta las semanas distinto al estándar (semana ISO), dime desde qué fecha empieza tu semana 1 y lo ajusto.</p>
    </div>

    <div class="panel registro-panel" data-key="inseminacion">
      <h2>Registro de inseminación</h2>
      <div class="grid-form">
        <div><label>Cerda (abiertas o alojadas, sin repetidoras pendientes)</label><select id="ins-chip"></select></div>
        <div><label>Fecha</label><input id="ins-fecha" type="date"></div>
        <div><label>Macho</label><select id="ins-macho"></select></div>
        <div><label>Inseminador</label><select id="ins-inseminador"></select></div>
      </div>
      <div class="actions"><button class="btn" onclick="guardarInseminacion()">Agregar dosis</button></div>
      <p class="small">Cada dosis se suma al historial de la misma cerda; no crea un registro nuevo.</p>
    </div>

    <div class="panel registro-panel" data-key="estado">
      <h2>Estado de la cerda (abierta / cerrada)</h2>
      <div class="grid-form">
        <div><label>Cerda</label><select id="est-chip"></select></div>
        <div><label>Fecha</label><input id="est-fecha" type="date"></div>
        <div><label>Nuevo estado</label>
          <select id="est-valor"><option value="abierta">Abierta</option><option value="cerrada">Cerrada</option></select>
        </div>
      </div>
      <div class="actions"><button class="btn" onclick="guardarEstado()">Actualizar estado</button></div>
    </div>

    <div class="panel registro-panel" data-key="repeticion">
      <h2>Cerda que repite celo</h2>
      <div class="grid-form">
        <div><label>Cerda</label><select id="rep-chip"></select></div>
        <div><label>Fecha que repite</label><input id="rep-fecha" type="date"></div>
        <div><label>Semana (automática)</label><input id="rep-semana" disabled></div>
      </div>
      <div class="actions"><button class="btn danger" onclick="guardarRepeticion()">Marcar como repite</button></div>
      <p class="small">La cerda se marcará en rojo en el Mapa.</p>

      <h3 style="font-size:14px;margin:18px 0 6px;text-transform:uppercase;color:var(--muted);">Cerdas repitiendo actualmente</h3>
      <div id="lista-repetidoras" class="cat-list"></div>
    </div>

    <div class="panel registro-panel" data-key="cambio">
      <h2>Cambio de corral</h2>
      <div class="grid-form">
        <div><label>Cerda</label><select id="camb-chip"></select></div>
        <div><label>Nueva jaula</label><select id="camb-jaula"></select></div>
      </div>
      <div class="actions"><button class="btn" onclick="guardarCambioCorral()">Reasignar jaula</button></div>
    </div>

    <div class="panel registro-panel" data-key="salida">
      <h2>Salida / limpieza de jaula</h2>
      <p class="small">Úsalo cuando la cerda sale del galpón de montas (pasa a gestación o se descarta). Su jaula queda libre de inmediato.</p>
      <div class="grid-form">
        <div><label>Tipo de limpieza</label>
          <select id="sal-tipo" onchange="cambiarTipoSalida()"><option value="cerda">Por cerda</option><option value="rango">Por rango de jaulas</option></select>
        </div>
      </div>

      <div class="grid-form" id="sal-grupo-cerda" style="margin-top:10px;">
        <div><label>Cerda</label><select id="sal-chip"></select></div>
        <div><label>Motivo de salida</label>
          <select id="sal-motivo"><option value="gestacion">Pasa a gestación</option><option value="descarte">Descartada</option><option value="mortalidad">Mortalidad</option></select>
        </div>
        <div><label>Fecha de salida</label><input id="sal-fecha" type="date"></div>
      </div>

      <div class="grid-form" id="sal-grupo-rango" style="margin-top:10px;display:none;">
        <div><label>Jaula desde</label><input id="sal-jaula-desde" type="number" min="1" max="260" placeholder="Ej. 1"></div>
        <div><label>Jaula hasta</label><input id="sal-jaula-hasta" type="number" min="1" max="260" placeholder="Ej. 45"></div>
        <div><label>Motivo de salida</label>
          <select id="sal-motivo-rango"><option value="gestacion">Pasa a gestación</option><option value="descarte">Descartada</option><option value="mortalidad">Mortalidad</option></select>
        </div>
        <div><label>Fecha de salida</label><input id="sal-fecha-rango" type="date"></div>
        <div class="small" style="align-self:center;">Libera todas las jaulas ocupadas dentro de ese rango.</div>
      </div>

      <div class="actions"><button class="btn secondary" onclick="guardarSalida()">Registrar salida y liberar jaula(s)</button></div>
    </div>

    <div class="panel registro-panel" data-key="condicion">
      <h2>Registro periódico de condición corporal</h2>
      <p class="small">Cada medición se guarda en el historial de la cerda y actualiza su condición y alimento actual en la ficha.</p>
      <div class="grid-form">
        <div><label>Cerda</label><select id="cond-chip"></select></div>
        <div><label>Fecha</label><input id="cond-fecha" type="date"></div>
        <div><label>Condición corporal</label>
          <select id="cond-condicion" onchange="calcularAlimentoCond()"><option>Normal</option><option>Flaca</option><option>Gorda</option></select>
        </div>
        <div><label>Alimento sugerido (automático)</label><input id="cond-alimento" disabled></div>
      </div>
      <div class="actions"><button class="btn secondary" onclick="guardarCondicion()">Guardar medición</button></div>
    </div>

    <div class="panel registro-panel" data-key="novedad">
      <h2>Novedades</h2>
      <p class="small">Registra cualquier observación de la cerda (ej. descarga vulvar, cojera, etc). Se muestra en su ficha y al hacer clic en el mapa.</p>
      <div class="grid-form">
        <div><label>Cerda</label><select id="nov-chip"></select></div>
        <div><label>Fecha</label><input id="nov-fecha" type="date"></div>
        <div style="grid-column:1/-1;"><label>Novedad</label><input id="nov-texto" placeholder="Ej. Descarga vulvar"></div>
      </div>
      <div class="actions"><button class="btn secondary" onclick="guardarNovedad()">Guardar novedad</button></div>
    </div>

    <div class="panel">
      <h2>Cerdas activas en montas</h2>
      <div class="filtros-fecha">
        <div><label>Mostrar</label>
          <select id="activas-filtro" onchange="renderActivas()">
            <option value="abierta">Solo abiertas</option>
            <option value="todas">Todas (abiertas, cerradas, alojadas)</option>
          </select>
        </div>
      </div>
      <div style="overflow-x:auto;"><table id="tabla-activas"><thead>
        <tr><th>Código</th><th>Chip</th><th>Jaula</th><th>Semana</th><th>Condición</th><th>Estado</th><th>Dosis</th><th>Repite</th><th></th></tr>
      </thead><tbody></tbody></table></div>
    </div>
  </div>

  <!-- CONSULTA POR CERDA -->
  <div class="view" id="view-consulta">
    <div class="panel">
      <h2>Consulta por cerda</h2>
      <p class="small">Busca el chip de una cerda y obtén un reporte unificado: cuántas veces se ha inseminado, con qué machos, qué inseminadores, en qué fechas, a qué grupo/semana pertenece y en qué jaula está.</p>
      <div class="filtros-fecha">
        <div style="flex:1;min-width:200px;"><label>Código o chip de la cerda</label><input id="c-chip" placeholder="Ej. 7687 o 657090"></div>
        <div><button class="btn" onclick="renderConsulta()">Buscar</button></div>
      </div>
      <div id="consulta-resultado"></div>
    </div>
  </div>

  <!-- REPORTE DIARIO -->
  <div class="view" id="view-reporte">
    <div class="panel">
      <h2>Reporte diario</h2>
      <div class="filtros-fecha">
        <div><label>Fecha</label><input type="date" id="rep-dia-fecha"></div>
        <div><button class="btn secondary" onclick="renderReporteDiario()">Generar reporte</button></div>
        <div><button class="btn" onclick="descargarReporteDiario()">Descargar CSV</button></div>
      </div>
    </div>

    <div class="panel">
      <h2>Primera dosis</h2>
      <div style="overflow-x:auto;"><table id="tabla-rep-dosis1"><thead>
        <tr><th>Chip</th><th>Jaula</th><th>Macho</th><th>Inseminador</th></tr>
      </thead><tbody></tbody></table></div>
    </div>

    <div class="panel">
      <h2>Segunda dosis</h2>
      <div style="overflow-x:auto;"><table id="tabla-rep-dosis2"><thead>
        <tr><th>Chip</th><th>Jaula</th><th>Macho</th><th>Inseminador</th></tr>
      </thead><tbody></tbody></table></div>
    </div>

    <div class="panel">
      <h2>Tercera dosis o posteriores</h2>
      <div style="overflow-x:auto;"><table id="tabla-rep-dosis3"><thead>
        <tr><th>Chip</th><th>Jaula</th><th># Dosis</th><th>Macho</th><th>Inseminador</th></tr>
      </thead><tbody></tbody></table></div>
    </div>

    <div class="panel">
      <h2>Repeticiones de celo ese día</h2>
      <div style="overflow-x:auto;"><table id="tabla-rep-repeticiones"><thead>
        <tr><th>Chip</th><th>Jaula</th><th>Fecha que repite</th><th>Semana que repite</th></tr>
      </thead><tbody></tbody></table></div>
    </div>

    <div class="panel">
      <h2>Mortalidad ese día</h2>
      <div style="overflow-x:auto;"><table id="tabla-rep-mortalidad"><thead>
        <tr><th>Chip</th><th>Jaula</th><th>Semana</th></tr>
      </thead><tbody></tbody></table></div>
    </div>
  </div>

  <!-- REVISIÓN -->
  <div class="view" id="view-revision">
    <div class="panel">
      <h2>Revisión por rango de fechas</h2>
      <div class="filtros-fecha">
        <div><label>Desde</label><input type="date" id="rev-desde"></div>
        <div><label>Hasta</label><input type="date" id="rev-hasta"></div>
        <div><button class="btn" onclick="renderRevision()">Buscar</button></div>
      </div>
    </div>

    <div class="panel">
      <h2>Cerdas inseminadas en el rango</h2>
      <div style="overflow-x:auto;"><table id="tabla-rev-inseminadas"><thead>
        <tr><th>Chip</th><th>Jaula</th><th>Fecha</th><th># Dosis</th><th>Macho</th><th>Inseminador</th></tr>
      </thead><tbody></tbody></table></div>
    </div>

    <div class="panel">
      <h2>Repeticiones en el rango</h2>
      <div style="overflow-x:auto;"><table id="tabla-rev-repeticiones"><thead>
        <tr><th>Chip</th><th>Jaula</th><th>Fecha que repite</th><th>Semana</th></tr>
      </thead><tbody></tbody></table></div>
    </div>

    <div class="panel">
      <h2>Mortalidad en el rango</h2>
      <div style="overflow-x:auto;"><table id="tabla-rev-mortalidad"><thead>
        <tr><th>Chip</th><th>Jaula</th><th>Fecha</th></tr>
      </thead><tbody></tbody></table></div>
    </div>

    <div class="panel">
      <h2>Novedades en el rango</h2>
      <div style="overflow-x:auto;"><table id="tabla-rev-novedades"><thead>
        <tr><th>Chip</th><th>Fecha</th><th>Novedad</th></tr>
      </thead><tbody></tbody></table></div>
    </div>

    <div class="panel">
      <h2>Días de gestación (al "hasta" seleccionado, o a hoy)</h2>
      <div style="overflow-x:auto;"><table id="tabla-rev-gestacion"><thead>
        <tr><th>Chip</th><th>Entró a gestación</th><th>Días de gestación</th></tr>
      </thead><tbody></tbody></table></div>
    </div>
  </div>

  <!-- HISTORIAL -->
  <div class="view" id="view-historial">
    <div class="panel">
      <h2>Historial de Montas</h2>
      <p class="small">Cerdas que ya salieron del galpón (pasaron a gestación o fueron descartadas), con la información completa de su paso por Montas.</p>

      <div class="filtros-fecha">
        <div style="flex:1;min-width:200px;"><label>Buscar por código o chip</label><input id="hist-chip" placeholder="Ej. 7687 o 657090"></div>
        <div><button class="btn" onclick="renderConsulta('hist-chip','historial-consulta-resultado')">Buscar</button></div>
      </div>
      <div id="historial-consulta-resultado"></div>

      <h3 style="font-size:14px;color:var(--muted);text-transform:uppercase;letter-spacing:.04em;margin:18px 0 6px;">Listado completo de salidas</h3>
      <div class="filtros-fecha">
        <div><label>Salida desde</label><input type="date" id="hist-desde"></div>
        <div><label>Salida hasta</label><input type="date" id="hist-hasta"></div>
        <div><button class="btn secondary" onclick="renderHistorial()">Aplicar filtro</button></div>
      </div>
      <div style="overflow-x:auto;"><table id="tabla-historial"><thead>
        <tr><th>Código</th><th>Chip</th><th>Categoría</th><th>Última jaula</th><th>Grupo/Semana</th><th>Dosis totales</th><th>Condición</th><th>Repitió</th><th>Novedades</th><th>Motivo salida</th><th>Fecha salida</th></tr>
      </thead><tbody></tbody></table></div>
    </div>
  </div>

  <!-- MAPA -->
  <div class="view" id="view-mapa">
    <div class="panel" style="position:relative;">
      <h2>Mapa del galpón (260 jaulas + 6 celadores)</h2>
      <p class="small">Vista 3D del galpón. Clic en una jaula ocupada para ver la tarjeta de la cerda.</p>
      <div class="filtros-fecha">
        <div><label>Resaltar semana de inseminación</label><input type="number" id="map-semana" placeholder="Ej. 5"></div>
        <div><button class="btn secondary" onclick="resaltarPorSemana()">Resaltar semana</button></div>
        <div><label>...o fecha desde</label><input type="date" id="map-desde"></div>
        <div><label>hasta</label><input type="date" id="map-hasta"></div>
        <div><button class="btn secondary" onclick="resaltarPorFecha()">Resaltar rango</button></div>
        <div><button class="btn danger" onclick="quitarResaltado()">Quitar resaltado</button></div>
      </div>
      <div class="mapa-3d-wrapper">
        <div class="mapa-3d" id="mapa-contenedor"></div>
      </div>
      <div id="mapa-modal"></div>
    </div>
  </div>

  <!-- CATALOGOS -->
  <div class="view" id="view-catalogos">
    <div class="panel">
      <h2>Machos (sementales)</h2>
      <div class="cat-list" id="lista-machos"></div>
      <div class="actions"><button class="btn secondary" onclick="agregarMacho()">+ Agregar macho</button></div>
    </div>
    <div class="panel">
      <h2>Inseminadores</h2>
      <div class="cat-list" id="lista-inseminadores"></div>
      <div class="actions"><button class="btn secondary" onclick="agregarInseminador()">+ Agregar inseminador</button></div>
      <p class="small" style="margin-top:10px;">% de preñez calculado sobre registros cerrados con resultado confirmado.</p>
    </div>
    <div class="panel">
      <h2>Parámetros de caliper (editable)</h2>
      <div id="lista-caliper"></div>
      <div class="actions"><button class="btn secondary" onclick="agregarRangoCaliper()">+ Agregar rango</button></div>
    </div>
  </div>

</main>
</div>
<div id="modal-app"></div>

<script>
/* ---------- Almacenamiento local (placeholder mientras se conecta Firebase) ---------- */
const DB_KEY = 'montas_db_v1';
function cargarDB(){
  const raw = localStorage.getItem(DB_KEY);
  if(raw) return JSON.parse(raw);
  return {
    registros: [],
    machos: [
      {codigo:'538', linea:'Duroc', activo:true},
      {codigo:'540', linea:'Pietrain', activo:true},
      {codigo:'2489', linea:'Landrace', activo:true}
    ],
    inseminadores: [
      {nombre:'Nahomy', activo:true},
      {nombre:'Felix', activo:true}
    ],
    caliper: [
      {min:0, max:12, condicion:'Flaca', kg:2.9},
      {min:12, max:18, condicion:'Normal', kg:2.35},
      {min:19, max:22, condicion:'Ligeramente gorda', kg:1.9},
      {min:23, max:99, condicion:'Gorda', kg:1.65}
    ],
    condiciones: [],
    novedades: []
  };
}
let db = cargarDB();
function guardarDB(){ localStorage.setItem(DB_KEY, JSON.stringify(db)); }
if(!db.condiciones) db.condiciones = [];
if(!db.novedades) db.novedades = [];

const TOTAL_JAULAS = 260;
const TOTAL_CELADORES = 6;

/* ---------- Navegación (sidebar) ---------- */
document.querySelectorAll('#sidebar button[data-view]').forEach(b=>{
  b.addEventListener('click', ()=>{
    document.querySelectorAll('#sidebar button[data-view]').forEach(x=>x.classList.remove('active'));
    document.querySelectorAll('.view').forEach(x=>x.classList.remove('active'));
    b.classList.add('active');
    document.getElementById('view-'+b.dataset.view).classList.add('active');
    if(b.dataset.view==='mapa') renderMapa();
    if(b.dataset.view==='catalogos') renderCatalogos();
    if(b.dataset.view==='dashboard') renderDashboard();
    if(b.dataset.view==='registro') {
      renderSelects(); renderActivas();
      mostrarSubRegistro(b.dataset.sub || 'ingreso');
      document.getElementById('submenu-registro').classList.add('open');
      document.getElementById('chevron-registro').classList.add('open');
    }
    if(b.dataset.view==='consulta') { document.getElementById('consulta-resultado').innerHTML=''; }
    if(b.dataset.view==='historial') { renderHistorial(); }
    if(b.dataset.view==='revision') { renderRevision(); }
    if(b.dataset.view==='reporte') {
      if(!document.getElementById('rep-dia-fecha').value) document.getElementById('rep-dia-fecha').value = new Date().toISOString().slice(0,10);
      renderReporteDiario();
    }
  });
});
function toggleSidebar(){ document.getElementById('sidebar').classList.toggle('collapsed'); }
function toggleSubmenuRegistro(){
  const abierto = document.getElementById('submenu-registro').classList.toggle('open');
  document.getElementById('chevron-registro').classList.toggle('open');
  document.getElementById('btn-registro-parent').setAttribute('aria-expanded', abierto);
}
function mostrarSubRegistro(key){
  document.querySelectorAll('.registro-panel').forEach(p=>p.classList.toggle('active-sub', p.dataset.key===key));
  aplicarFechaHoyPorDefecto();
  if(key==='repeticion') renderListaRepetidoras();
}

document.getElementById('fecha-hoy').textContent = new Date().toLocaleDateString('es-EC', {weekday:'long', year:'numeric', month:'long', day:'numeric'});

/* ---------- Fecha de hoy por defecto (editable) en todos los campos de fecha puntuales ---------- */
function hoyISO(){ return new Date().toISOString().slice(0,10); }
function aplicarFechaHoyPorDefecto(){
  ['ing-fecha','ins-fecha','est-fecha','rep-fecha','sal-fecha','sal-fecha-rango','cond-fecha','nov-fecha','rep-dia-fecha'].forEach(id=>{
    const el = document.getElementById(id);
    if(el && !el.value) el.value = hoyISO();
  });
  if(document.getElementById('ing-semana') && !document.getElementById('ing-semana').value) document.getElementById('ing-semana').value = 'Semana '+getSemanaISO(document.getElementById('ing-fecha').value);
  if(document.getElementById('rep-semana') && !document.getElementById('rep-semana').value) document.getElementById('rep-semana').value = 'Semana '+getSemanaISO(document.getElementById('rep-fecha').value);
}
aplicarFechaHoyPorDefecto();

/* ---------- Cálculo de semana (ISO 8601 por defecto) ---------- */
function getSemanaISO(fechaStr){
  if(!fechaStr) return '';
  const d = new Date(fechaStr+'T00:00:00');
  d.setHours(0,0,0,0);
  d.setDate(d.getDate() + 3 - ((d.getDay()+6)%7));
  const semana1 = new Date(d.getFullYear(),0,4);
  return 1 + Math.round(((d-semana1)/86400000 - 3 + ((semana1.getDay()+6)%7))/7);
}
function ligarSemanaAFecha(fechaId, semanaId){
  const fechaEl = document.getElementById(fechaId);
  const actualizar = ()=>{
    const val = fechaEl.value;
    document.getElementById(semanaId).value = val ? 'Semana '+getSemanaISO(val) : '';
  };
  fechaEl.addEventListener('input', actualizar);
  fechaEl.addEventListener('change', actualizar);
  actualizar();
}
ligarSemanaAFecha('ing-fecha','ing-semana');
ligarSemanaAFecha('rep-fecha','rep-semana');
function calcularAlimentoPorCondicion(){
  const cond = document.getElementById('ing-condicion').value;
  const match = db.caliper.find(c=>c.condicion.trim().toLowerCase()===cond.trim().toLowerCase());
  document.getElementById('ing-alimento').value = match ? match.kg+' kg/día' : 'Configura este rango en Catálogos';
}
document.getElementById('ing-condicion').addEventListener('change', calcularAlimentoPorCondicion);

/* ---------- Selects dinámicos ---------- */
function renderSelects(){
  // Jaulas libres para el ingreso (las ocupadas no aparecen)
  const jaulaSel = document.getElementById('ing-jaula');
  jaulaSel.innerHTML = '';
  const ocupadas = new Set(db.registros.filter(r=>r.activo).map(r=>r.jaula));
  for(let i=1;i<=TOTAL_JAULAS;i++){
    if(ocupadas.has(String(i))) continue;
    const opt = document.createElement('option');
    opt.value = i; opt.textContent = 'Jaula '+i;
    jaulaSel.appendChild(opt);
  }
  // Cerdas abiertas o alojadas (para inseminación) — las repetidoras no aparecen hasta que se reincluyan
  const insSel = document.getElementById('ins-chip'); insSel.innerHTML='';
  db.registros.filter(r=>r.activo && r.repite!=='si' && (r.estado==='abierta' || r.estado==='alojada')).forEach(r=>{
    const o=document.createElement('option'); o.value=r.id; o.textContent=r.chip+' (jaula '+r.jaula+')'+(r.estado==='alojada'?' — alojada':''); insSel.appendChild(o);
  });
  // Todas las cerdas activas (para estado y repetición)
  ['est-chip','rep-chip','camb-chip','sal-chip','cond-chip','nov-chip'].forEach(id=>{
    const sel = document.getElementById(id); sel.innerHTML='';
    db.registros.filter(r=>r.activo).forEach(r=>{
      const o=document.createElement('option'); o.value=r.id; o.textContent=r.chip+' (jaula '+r.jaula+')'; sel.appendChild(o);
    });
  });
  // Jaulas libres para cambio de corral
  const cambSel = document.getElementById('camb-jaula'); cambSel.innerHTML='';
  for(let i=1;i<=TOTAL_JAULAS;i++){
    const libre = !ocupadas.has(String(i));
    if(!libre) continue;
    const opt = document.createElement('option'); opt.value=i; opt.textContent='Jaula '+i; cambSel.appendChild(opt);
  }
  // Machos e inseminadores
  const machoSel = document.getElementById('ins-macho'); machoSel.innerHTML='<option value="">—</option>';
  db.machos.filter(m=>m.activo).forEach(m=>{
    const o=document.createElement('option'); o.value=m.codigo; o.textContent=m.codigo+' ('+m.linea+')'; machoSel.appendChild(o);
  });
  const insInsem = document.getElementById('ins-inseminador'); insInsem.innerHTML='<option value="">—</option>';
  db.inseminadores.filter(i=>i.activo).forEach(i=>{
    const o=document.createElement('option'); o.value=i.nombre; o.textContent=i.nombre; insInsem.appendChild(o);
  });
}

/* ---------- 1. Ingreso ---------- */
function guardarIngreso(){
  const codigo = document.getElementById('ing-codigo').value.trim();
  const chip = document.getElementById('ing-chip').value.trim();
  const fecha = document.getElementById('ing-fecha').value;
  const jaula = document.getElementById('ing-jaula').value;
  const categoria = document.getElementById('ing-categoria').value;
  const linea = document.getElementById('ing-linea').value;
  const condicion = document.getElementById('ing-condicion').value;
  const proposito = document.getElementById('ing-proposito').value;

  const faltantes = [];
  if(!codigo) faltantes.push('Código');
  if(!chip) faltantes.push('Arete RFID / Chip');
  if(!jaula) faltantes.push('Jaula asignada');
  if(!categoria) faltantes.push('Categoría');
  if(!linea) faltantes.push('Línea');
  if(!condicion) faltantes.push('Condición corporal');
  if(!proposito) faltantes.push('Propósito');
  if(!fecha) faltantes.push('Fecha de ingreso');
  if(faltantes.length){
    alert('Completa estos datos antes de guardar el ingreso:\n- '+faltantes.join('\n- '));
    return;
  }
  if(!document.getElementById('ing-jaula').options.length){
    alert('No hay jaulas libres disponibles para asignar.');
    return;
  }

  const match = db.caliper.find(c=>c.condicion.trim().toLowerCase()===condicion.trim().toLowerCase());
  const registro = {
    id: Date.now(),
    codigo,
    chip,
    categoria,
    linea,
    jaula,
    condicion,
    alimentoSugerido: match ? match.kg : null,
    proposito,
    fechaIngreso: fecha,
    semana: getSemanaISO(fecha),
    grupo: fecha,
    estado: proposito==='inseminacion' ? 'abierta' : 'alojada',
    dosis: [],
    repite: 'no',
    semanaRepite: '',
    activo: true
  };
  db.registros.push(registro);
  guardarDB();
  document.getElementById('ing-codigo').value=''; document.getElementById('ing-chip').value=''; document.getElementById('ing-fecha').value=hoyISO(); document.getElementById('ing-semana').value='Semana '+getSemanaISO(hoyISO()); document.getElementById('ing-alimento').value='';
  renderSelects(); renderActivas(); renderDashboard();
}

/* ---------- 2. Inseminación (se suma al historial de la cerda) ---------- */
function guardarInseminacion(){
  const id = +document.getElementById('ins-chip').value;
  const registro = db.registros.find(r=>r.id===id);
  if(!registro){ alert('Selecciona una cerda abierta'); return; }
  const fecha = document.getElementById('ins-fecha').value;
  if(!fecha){ alert('Ingresa la fecha'); return; }
  registro.dosis.push({
    fecha,
    macho: document.getElementById('ins-macho').value,
    inseminador: document.getElementById('ins-inseminador').value
  });
  if(registro.estado==='alojada') registro.estado='abierta';
  guardarDB();
  document.getElementById('ins-fecha').value=hoyISO();
  renderSelects(); renderActivas(); renderDashboard();
}

/* ---------- 3. Estado ---------- */
function guardarEstado(){
  const id = +document.getElementById('est-chip').value;
  const registro = db.registros.find(r=>r.id===id);
  if(!registro){ alert('Selecciona una cerda'); return; }
  registro.estado = document.getElementById('est-valor').value;
  registro.fechaEstado = document.getElementById('est-fecha').value;
  guardarDB();
  renderSelects(); renderActivas(); renderDashboard();
}

/* ---------- 4. Repetición ---------- */
function guardarRepeticion(){
  const id = +document.getElementById('rep-chip').value;
  const registro = db.registros.find(r=>r.id===id);
  if(!registro){ alert('Selecciona una cerda'); return; }
  const fecha = document.getElementById('rep-fecha').value;
  if(!fecha){ alert('Ingresa la fecha que repite'); return; }
  registro.repite = 'si';
  registro.fechaRepite = fecha;
  registro.semanaRepite = getSemanaISO(fecha);
  registro.fueRepetidora = true;
  registro.semanaRepiteHistorica = registro.semanaRepite;
  guardarDB();
  document.getElementById('rep-fecha').value=hoyISO();
  document.getElementById('rep-semana').value='Semana '+getSemanaISO(hoyISO());
  renderSelects(); renderActivas(); renderDashboard(); renderListaRepetidoras();
  if(document.getElementById('view-mapa').classList.contains('active')) renderMapa();
}

function renderListaRepetidoras(){
  const cont = document.getElementById('lista-repetidoras');
  if(!cont) return;
  const repetidoras = db.registros.filter(r=>r.activo && r.repite==='si');
  cont.innerHTML = repetidoras.map(r=>`
    <div class="cat-row">
      <span style="flex:1;">${r.chip} · jaula ${r.jaula} · repite semana ${r.semanaRepite||'-'}</span>
      <button class="btn secondary" style="padding:6px 10px;font-size:12px;" onclick="reincluirRepetidora(${r.id})">Reincluir en nueva semana</button>
      <button class="btn danger" style="padding:6px 10px;font-size:12px;" onclick="descartarRepetidora(${r.id})">Descartar</button>
    </div>`).join('') || '<p class="small">No hay cerdas repitiendo actualmente.</p>';
}

function reincluirRepetidora(id){
  const registro = db.registros.find(r=>r.id===id);
  if(!registro) return;
  abrirModalFecha('Reingreso a la semana de inseminación — chip '+registro.chip, hoyISO(), fecha=>{
    registro.repite = 'no';
    registro.estado = 'abierta';
    registro.grupo = fecha;
    registro.semana = getSemanaISO(fecha);
    // Se conserva fueRepetidora y semanaRepiteHistorica para que su ficha siempre muestre que fue repetidora
    guardarDB();
    renderSelects(); renderActivas(); renderDashboard(); renderListaRepetidoras();
    if(document.getElementById('view-mapa').classList.contains('active')) renderMapa();
  });
}

function descartarRepetidora(id){
  const registro = db.registros.find(r=>r.id===id);
  if(!registro) return;
  abrirModalFecha('Fecha de descarte — chip '+registro.chip, hoyISO(), fecha=>{
    registro.activo = false;
    registro.motivoSalida = 'descarte';
    registro.fechaSalida = fecha;
    guardarDB();
    renderSelects(); renderActivas(); renderDashboard(); renderListaRepetidoras();
    if(document.getElementById('view-mapa').classList.contains('active')) renderMapa();
  });
}

/* ---------- 5. Cambio de corral ---------- */
function guardarCambioCorral(){
  const id = +document.getElementById('camb-chip').value;
  const registro = db.registros.find(r=>r.id===id);
  const nuevaJaula = document.getElementById('camb-jaula').value;
  if(!registro){ alert('Selecciona una cerda'); return; }
  if(!nuevaJaula){ alert('No hay jaulas libres disponibles'); return; }
  registro.jaula = nuevaJaula;
  guardarDB();
  renderSelects(); renderActivas(); renderDashboard();
  if(document.getElementById('view-mapa').classList.contains('active')) renderMapa();
}

/* ---------- 6. Salida / limpieza de jaula ---------- */
function cambiarTipoSalida(){
  const tipo = document.getElementById('sal-tipo').value;
  document.getElementById('sal-grupo-cerda').style.display = tipo==='cerda' ? 'grid' : 'none';
  document.getElementById('sal-grupo-rango').style.display = tipo==='rango' ? 'grid' : 'none';
}
function guardarSalida(){
  const tipo = document.getElementById('sal-tipo').value;

  if(tipo==='cerda'){
    const id = +document.getElementById('sal-chip').value;
    const registro = db.registros.find(r=>r.id===id);
    const fecha = document.getElementById('sal-fecha').value;
    if(!registro){ alert('Selecciona una cerda'); return; }
    if(!fecha){ alert('Ingresa la fecha de salida'); return; }
    registro.activo = false;
    registro.motivoSalida = document.getElementById('sal-motivo').value;
    registro.fechaSalida = fecha;
    guardarDB();
    document.getElementById('sal-fecha').value=hoyISO();
  } else {
    const desde = +document.getElementById('sal-jaula-desde').value;
    const hasta = +document.getElementById('sal-jaula-hasta').value;
    const fecha = document.getElementById('sal-fecha-rango').value;
    if(!desde || !hasta){ alert('Ingresa el rango de jaulas'); return; }
    if(!fecha){ alert('Ingresa la fecha de salida'); return; }
    const motivo = document.getElementById('sal-motivo-rango').value;
    const afectados = db.registros.filter(r=>r.activo && (+r.jaula)>=desde && (+r.jaula)<=hasta);
    if(!afectados.length){ alert('No hay cerdas activas en ese rango de jaulas'); return; }
    afectados.forEach(r=>{ r.activo=false; r.motivoSalida=motivo; r.fechaSalida=fecha; });
    guardarDB();
    document.getElementById('sal-jaula-desde').value=''; document.getElementById('sal-jaula-hasta').value='';
    alert(afectados.length+' jaula(s) liberada(s) del rango '+desde+' a '+hasta+'.');
  }

  renderSelects(); renderActivas(); renderDashboard();
  if(document.getElementById('view-mapa').classList.contains('active')) renderMapa();
}

/* ---------- 7. Condición corporal periódica ---------- */
function calcularAlimentoCond(){
  const cond = document.getElementById('cond-condicion').value;
  const match = db.caliper.find(c=>c.condicion.trim().toLowerCase()===cond.trim().toLowerCase());
  document.getElementById('cond-alimento').value = match ? match.kg+' kg/día' : 'Configura este rango en Catálogos';
}
function guardarCondicion(){
  const id = +document.getElementById('cond-chip').value;
  const registro = db.registros.find(r=>r.id===id);
  const fecha = document.getElementById('cond-fecha').value;
  if(!registro){ alert('Selecciona una cerda'); return; }
  if(!fecha){ alert('Ingresa la fecha'); return; }
  const condicion = document.getElementById('cond-condicion').value;
  const match = db.caliper.find(c=>c.condicion.trim().toLowerCase()===condicion.trim().toLowerCase());
  const alimento = match ? match.kg : null;
  db.condiciones.push({id:Date.now(), chip:registro.chip, fecha, condicion, alimento});
  registro.condicion = condicion;
  registro.alimentoSugerido = alimento;
  guardarDB();
  document.getElementById('cond-fecha').value=hoyISO();
  renderActivas();
}

/* ---------- 8. Novedades ---------- */
function guardarNovedad(){
  const id = +document.getElementById('nov-chip').value;
  const registro = db.registros.find(r=>r.id===id);
  const fecha = document.getElementById('nov-fecha').value;
  const texto = document.getElementById('nov-texto').value.trim();
  if(!registro){ alert('Selecciona una cerda'); return; }
  if(!fecha || !texto){ alert('Ingresa la fecha y la novedad'); return; }
  db.novedades.push({id:Date.now(), chip:registro.chip, fecha, texto});
  guardarDB();
  document.getElementById('nov-fecha').value=hoyISO(); document.getElementById('nov-texto').value='';
  if(document.getElementById('view-mapa').classList.contains('active')) renderMapa();
}

/* ---------- Historial (cerdas que ya salieron de Montas) ---------- */
function renderRevision(){
  const desde = document.getElementById('rev-desde').value;
  const hasta = document.getElementById('rev-hasta').value;
  const enRango = (fecha)=>{
    if(!fecha) return false;
    if(desde && fecha<desde) return false;
    if(hasta && fecha>hasta) return false;
    return true;
  };

  const inseminadas = [];
  db.registros.forEach(r=>{
    r.dosis.forEach((d,i)=>{
      if(enRango(d.fecha)) inseminadas.push({chip:r.chip, jaula:r.jaula, fecha:d.fecha, dosis:i+1, macho:d.macho, inseminador:d.inseminador});
    });
  });
  const tbI = document.querySelector('#tabla-rev-inseminadas tbody'); tbI.innerHTML='';
  inseminadas.forEach(x=>{ const tr=document.createElement('tr');
    tr.innerHTML = `<td>${x.chip}</td><td>${x.jaula}</td><td>${x.fecha}</td><td>${x.dosis}</td><td>${x.macho||'-'}</td><td>${x.inseminador||'-'}</td>`;
    tbI.appendChild(tr); });

  const repeticiones = db.registros.filter(r=>enRango(r.fechaRepite));
  const tbR = document.querySelector('#tabla-rev-repeticiones tbody'); tbR.innerHTML='';
  repeticiones.forEach(r=>{ const tr=document.createElement('tr');
    tr.innerHTML = `<td>${r.chip}</td><td>${r.jaula}</td><td>${r.fechaRepite}</td><td>${r.semanaRepite||'-'}</td>`;
    tbR.appendChild(tr); });

  const mortalidad = db.registros.filter(r=>r.motivoSalida==='mortalidad' && enRango(r.fechaSalida));
  const tbM = document.querySelector('#tabla-rev-mortalidad tbody'); tbM.innerHTML='';
  mortalidad.forEach(r=>{ const tr=document.createElement('tr');
    tr.innerHTML = `<td>${r.chip}</td><td>${r.jaula}</td><td>${r.fechaSalida}</td>`;
    tbM.appendChild(tr); });

  const novedades = db.novedades.filter(n=>enRango(n.fecha));
  const tbN = document.querySelector('#tabla-rev-novedades tbody'); tbN.innerHTML='';
  novedades.forEach(n=>{ const tr=document.createElement('tr');
    tr.innerHTML = `<td>${n.chip}</td><td>${n.fecha}</td><td>${n.texto}</td>`;
    tbN.appendChild(tr); });

  const refDia = hasta || new Date().toISOString().slice(0,10);
  const gestando = db.registros.filter(r=>r.motivoSalida==='gestacion' && r.fechaSalida && r.fechaSalida<=refDia);
  const tbG = document.querySelector('#tabla-rev-gestacion tbody'); tbG.innerHTML='';
  gestando.forEach(r=>{
    const dias = Math.round((new Date(refDia+'T00:00:00') - new Date(r.fechaSalida+'T00:00:00'))/86400000);
    const tr=document.createElement('tr');
    tr.innerHTML = `<td>${r.chip}</td><td>${r.fechaSalida}</td><td>${dias}</td>`;
    tbG.appendChild(tr);
  });
}

function etiquetaMotivo(m){
  if(m==='gestacion') return 'Pasa a gestación';
  if(m==='mortalidad') return 'Mortalidad';
  return 'Descartada';
}
function textoRepetidora(r){
  if(r.repite==='si') return 'Sí, repitiendo ahora (semana '+(r.semanaRepite||'-')+')';
  if(r.fueRepetidora) return 'Fue repetidora (semana '+(r.semanaRepiteHistorica||'-')+'), reincluida';
  return 'No';
}
function calcularAlertas(registro){
  const alertas = [];
  const numNovedades = db.novedades.filter(n=>n.chip===registro.chip).length;
  if(numNovedades>0) alertas.push('Tiene '+numNovedades+' novedad(es) registrada(s)');
  const dosisCount = registro.dosis.filter(d=>d.fecha).length;
  if(registro.estado==='cerrada' && dosisCount===0) alertas.push('Está cerrada pero no tiene ninguna dosis de inseminación registrada');
  return alertas;
}
function renderHistorial(){
  const desde = document.getElementById('hist-desde').value;
  const hasta = document.getElementById('hist-hasta').value;
  const salidas = db.registros.filter(r=>!r.activo && r.fechaSalida).filter(r=>{
    if(desde && r.fechaSalida < desde) return false;
    if(hasta && r.fechaSalida > hasta) return false;
    return true;
  });
  const tbody = document.querySelector('#tabla-historial tbody');
  tbody.innerHTML = '';
  salidas.slice().reverse().forEach(r=>{
    const totalDosis = r.dosis.filter(d=>d.fecha).length;
    const numNovedades = db.novedades.filter(n=>n.chip===r.chip).length;
    const repitio = textoRepetidora(r);
    const tr = document.createElement('tr');
    tr.innerHTML = `<td>${r.codigo||'-'}</td><td>${r.chip}</td><td>${r.categoria||'-'}</td><td>${r.jaula}</td><td>${r.semana?('Semana '+r.semana):'-'}</td>
      <td>${totalDosis}</td><td>${r.condicion||'-'}</td><td>${repitio}</td><td>${numNovedades}</td>
      <td>${etiquetaMotivo(r.motivoSalida)}</td><td>${r.fechaSalida}</td>`;
    tbody.appendChild(tr);
  });
}

function eliminarRegistro(id){
  db.registros = db.registros.filter(r=>r.id!==id);
  guardarDB(); renderSelects(); renderActivas(); renderDashboard();
}

/* ---------- Tablas ---------- */
function renderActivas(){
  const tbody = document.querySelector('#tabla-activas tbody');
  tbody.innerHTML='';
  const filtro = document.getElementById('activas-filtro') ? document.getElementById('activas-filtro').value : 'abierta';
  db.registros.filter(r=>r.activo && (filtro==='todas' || r.estado==='abierta')).forEach(r=>{
    const dosisCount = r.dosis.filter(d=>d.fecha).length;
    const tr = document.createElement('tr');
    tr.innerHTML = `<td>${r.codigo||'-'}</td><td>${r.chip}</td><td>${r.jaula}</td><td>${r.semana||'-'}</td><td>${r.condicion}</td>
      <td><span class="pill ${r.estado}">${r.estado}</span></td>
      <td>${dosisCount}</td>
      <td>${r.repite==='si'?'<span class="pill repite">repite</span>':'-'}</td>
      <td style="display:flex;gap:4px;">
        <button class="btn secondary" style="padding:5px 10px;font-size:12px;" onclick="editarChip(${r.id})">Editar chip</button>
        <button class="btn danger" style="padding:5px 10px;font-size:12px;" onclick="eliminarRegistro(${r.id})">Quitar</button>
      </td>`;
    tbody.appendChild(tr);
  });
}

/* ---------- Modal genérico (reemplaza prompt(), que puede bloquearse en algunas vistas previas) ---------- */
function cerrarModalApp(){ document.getElementById('modal-app').innerHTML=''; }
function abrirModalFecha(titulo, valorInicial, onGuardar){
  document.getElementById('modal-app').innerHTML = `
    <div class="modal-overlay" onclick="if(event.target===this) cerrarModalApp()">
      <div class="tarjeta">
        <h3 style="margin:0 0 12px;font-size:18px;">${titulo}</h3>
        <label>Fecha</label>
        <input type="date" id="modal-fecha-input" value="${valorInicial}" style="margin-bottom:14px;">
        <div class="actions">
          <button class="btn" id="modal-fecha-guardar">Confirmar</button>
          <button class="btn secondary" onclick="cerrarModalApp()">Cancelar</button>
        </div>
      </div>
    </div>`;
  document.getElementById('modal-fecha-guardar').onclick = ()=>{
    const val = document.getElementById('modal-fecha-input').value;
    if(!val){ alert('Selecciona una fecha'); return; }
    cerrarModalApp();
    onGuardar(val);
  };
}
function abrirModalTexto(titulo, valorInicial, onGuardar){
  document.getElementById('modal-app').innerHTML = `
    <div class="modal-overlay" onclick="if(event.target===this) cerrarModalApp()">
      <div class="tarjeta">
        <h3 style="margin:0 0 12px;font-size:18px;">${titulo}</h3>
        <label>Nuevo valor</label>
        <input id="modal-texto-input" value="${valorInicial}" style="margin-bottom:14px;">
        <div class="actions">
          <button class="btn" id="modal-texto-guardar">Confirmar</button>
          <button class="btn secondary" onclick="cerrarModalApp()">Cancelar</button>
        </div>
      </div>
    </div>`;
  document.getElementById('modal-texto-guardar').onclick = ()=>{
    const val = document.getElementById('modal-texto-input').value.trim();
    if(!val){ alert('Ingresa un valor'); return; }
    cerrarModalApp();
    onGuardar(val);
  };
}

function editarChip(id){
  const registro = db.registros.find(r=>r.id===id);
  if(!registro) return;
  abrirModalTexto('Corregir arete/chip (código '+(registro.codigo||'-')+')', registro.chip, nuevoChip=>{
    const chipAnterior = registro.chip;
    registro.chip = nuevoChip;
    db.condiciones.filter(c=>c.chip===chipAnterior).forEach(c=>c.chip=registro.chip);
    db.novedades.filter(n=>n.chip===chipAnterior).forEach(n=>n.chip=registro.chip);
    guardarDB();
    renderActivas(); renderSelects(); renderDashboard();
    if(document.getElementById('view-mapa').classList.contains('active')) renderMapa();
  });
}

function registroEnRango(r, desde, hasta){
  if(!desde && !hasta) return true;
  return r.dosis.some(d=>{
    if(!d.fecha) return false;
    if(desde && d.fecha < desde) return false;
    if(hasta && d.fecha > hasta) return false;
    return true;
  });
}

function renderDashboard(){
  const desde = document.getElementById('df-desde').value;
  const hasta = document.getElementById('df-hasta').value;
  const activos = db.registros.filter(r=>r.activo && registroEnRango(r, desde, hasta));
  document.getElementById('d-abiertas').textContent = activos.filter(r=>r.estado==='abierta').length;
  document.getElementById('d-cerradas').textContent = activos.filter(r=>r.estado==='cerrada').length;
  document.getElementById('d-repiten').textContent = activos.filter(r=>r.repite==='si').length;
  document.getElementById('d-alojadas').textContent = activos.filter(r=>r.estado==='alojada').length;

  const tbody = document.querySelector('#tabla-recientes tbody');
  tbody.innerHTML='';
  activos.slice(-6).reverse().forEach(r=>{
    const tr = document.createElement('tr');
    const primeraDosis = r.dosis.find(d=>d.fecha);
    tr.innerHTML = `<td>${r.chip}</td><td>${r.jaula}</td><td>${primeraDosis?primeraDosis.fecha:'-'}</td>
      <td><span class="pill ${r.estado}">${r.estado}</span></td>
      <td>${primeraDosis?primeraDosis.inseminador||'-':'-'}</td>`;
    tbody.appendChild(tr);
  });
  renderJaulasBreakdown();
  renderTablaRanking();
  renderGraficasMachos();
}

/* ---------- Consulta por cerda (reporte unificado) ---------- */
function renderConsulta(inputId, outputId){
  inputId = inputId || 'c-chip'; outputId = outputId || 'consulta-resultado';
  const valor = document.getElementById(inputId).value.trim();
  const cont = document.getElementById(outputId);
  if(!valor){ cont.innerHTML=''; return; }
  const registros = db.registros.filter(r=>r.chip===valor || r.codigo===valor);
  if(!registros.length){
    alert('Ese código/chip no existe en Montas: '+valor);
    cont.innerHTML = '<p class="small">No hay registros para "'+valor+'".</p>';
    return;
  }
  const chip = registros[0].chip;

  let totalDosis = 0;
  let filas = '';
  registros.forEach(r=>{
    r.dosis.forEach((d,i)=>{
      if(!d.fecha) return;
      totalDosis++;
      filas += `<tr><td>Dosis ${i+1}</td><td>${d.fecha}</td><td>${d.macho||'-'}</td><td>${d.inseminador||'-'}</td>
        <td>${r.grupo||'-'}</td><td>${r.jaula}</td><td><span class="pill ${r.estado==='abierta'?'abierta':'cerrada'}">${r.estado}</span></td></tr>`;
    });
  });

  const ultimo = registros[registros.length-1];
  const primerFecha = ultimo.dosis.find(d=>d.fecha)?.fecha;
  const diasInseminada = primerFecha ? Math.max(0, Math.round((new Date() - new Date(primerFecha))/86400000)) : '-';

  const historialCondicion = db.condiciones.filter(c=>c.chip===chip).slice().reverse().map(c=>
    `<div class="fila-dato"><span>${c.fecha}</span><span>${c.condicion}${c.alimento?' · '+c.alimento+' kg/día':''}</span></div>`
  ).join('') || '<p class="small">Sin mediciones de condición corporal registradas.</p>';

  const novedadesHTML = db.novedades.filter(n=>n.chip===chip).slice().reverse().map(n=>
    `<div class="fila-dato"><span>${n.fecha}</span><span>${n.texto}</span></div>`
  ).join('') || '<p class="small">Sin novedades registradas.</p>';

  cont.innerHTML = `
    <div class="cards" style="margin-top:14px;">
      <div class="card"><div class="num">${totalDosis}</div><div class="lbl">Veces inseminada (total)</div></div>
      <div class="card"><div class="num">${ultimo.jaula}</div><div class="lbl">Jaula actual</div></div>
      <div class="card"><div class="num">${ultimo.estado}</div><div class="lbl">Estado actual</div></div>
      <div class="card"><div class="num" style="font-size:16px;">${textoRepetidora(ultimo)}</div><div class="lbl">Repitiendo celo</div></div>
      <div class="card"><div class="num">${diasInseminada}</div><div class="lbl">Días desde 1ª inseminación</div></div>
      <div class="card"><div class="num">${ultimo.condicion||'-'}</div><div class="lbl">Condición corporal actual</div></div>
      <div class="card"><div class="num">${ultimo.alimentoSugerido?ultimo.alimentoSugerido+' kg':'-'}</div><div class="lbl">Alimento actual</div></div>
    </div>
    <div style="overflow-x:auto;"><table><thead>
      <tr><th>Dosis</th><th>Fecha</th><th>Macho</th><th>Inseminador</th><th>Grupo/Semana</th><th>Jaula</th><th>Estado</th></tr>
    </thead><tbody>${filas}</tbody></table></div>
    <h3 style="font-size:14px;margin:14px 0 4px;text-transform:uppercase;color:var(--muted);">Historial de condición corporal</h3>
    ${historialCondicion}
    <h3 style="font-size:14px;margin:14px 0 4px;text-transform:uppercase;color:var(--muted);">Novedades</h3>
    ${novedadesHTML}`;
}

/* ---------- Icono de cerdita (SVG propio, sin depender de fotos externas) ---------- */
function iconoCerdita(){
  return `<svg viewBox="0 0 32 32" xmlns="http://www.w3.org/2000/svg">
    <ellipse cx="16" cy="18" rx="12" ry="9" fill="#f4a7b9"/>
    <ellipse cx="7" cy="10" rx="4" ry="4" fill="#f4a7b9"/>
    <ellipse cx="25" cy="10" rx="4" ry="4" fill="#f4a7b9"/>
    <ellipse cx="16" cy="19" rx="5" ry="3.4" fill="#e8879d"/>
    <circle cx="13" cy="19" r="1" fill="#8a4a58"/>
    <circle cx="19" cy="19" r="1" fill="#8a4a58"/>
    <circle cx="10" cy="15" r="1.3" fill="#3d2027"/>
    <circle cx="22" cy="15" r="1.3" fill="#3d2027"/>
  </svg>`;
}

/* ---------- Reporte diario ---------- */
let ultimoReporteDiario = null;
function renderReporteDiario(){
  const fecha = document.getElementById('rep-dia-fecha').value;
  if(!fecha){ alert('Selecciona una fecha'); return; }

  const dosis1 = [], dosis2 = [], dosis3mas = [];
  db.registros.forEach(r=>{
    r.dosis.forEach((d,i)=>{
      if(d.fecha!==fecha) return;
      const item = {chip:r.chip, jaula:r.jaula, dosis:i+1, macho:d.macho, inseminador:d.inseminador};
      if(i===0) dosis1.push(item);
      else if(i===1) dosis2.push(item);
      else dosis3mas.push(item);
    });
  });
  const repeticiones = db.registros.filter(r=>r.fechaRepite===fecha);
  const mortalidad = db.registros.filter(r=>r.motivoSalida==='mortalidad' && r.fechaSalida===fecha);

  const pintar = (id, lista, conNumDosis)=>{
    const tb = document.querySelector('#'+id+' tbody'); tb.innerHTML='';
    lista.forEach(x=>{ const tr=document.createElement('tr');
      tr.innerHTML = `<td>${x.chip}</td><td>${x.jaula}</td>${conNumDosis?('<td>'+x.dosis+'</td>'):''}<td>${x.macho||'-'}</td><td>${x.inseminador||'-'}</td>`;
      tb.appendChild(tr); });
  };
  pintar('tabla-rep-dosis1', dosis1, false);
  pintar('tabla-rep-dosis2', dosis2, false);
  pintar('tabla-rep-dosis3', dosis3mas, true);

  const tbR = document.querySelector('#tabla-rep-repeticiones tbody'); tbR.innerHTML='';
  repeticiones.forEach(r=>{ const tr=document.createElement('tr');
    tr.innerHTML = `<td>${r.chip}</td><td>${r.jaula}</td><td>${r.fechaRepite||'-'}</td><td>${r.semanaRepite||'-'}</td>`;
    tbR.appendChild(tr); });

  const tbM = document.querySelector('#tabla-rep-mortalidad tbody'); tbM.innerHTML='';
  mortalidad.forEach(r=>{ const tr=document.createElement('tr');
    tr.innerHTML = `<td>${r.chip}</td><td>${r.jaula}</td><td>${r.semana||'-'}</td>`;
    tbM.appendChild(tr); });

  ultimoReporteDiario = {fecha, dosis1, dosis2, dosis3mas, repeticiones, mortalidad};
}

function descargarReporteDiario(){
  if(!ultimoReporteDiario){ renderReporteDiario(); }
  if(!ultimoReporteDiario) return;
  const {fecha, dosis1, dosis2, dosis3mas, repeticiones, mortalidad} = ultimoReporteDiario;
  let csv = 'Tipo,Chip,Jaula,Dosis,Macho,Inseminador,Semana,FechaRepite\n';
  dosis1.forEach(x=> csv += `Primera dosis,${x.chip},${x.jaula},${x.dosis},${x.macho||''},${x.inseminador||''},,\n`);
  dosis2.forEach(x=> csv += `Segunda dosis,${x.chip},${x.jaula},${x.dosis},${x.macho||''},${x.inseminador||''},,\n`);
  dosis3mas.forEach(x=> csv += `Tercera dosis o mas,${x.chip},${x.jaula},${x.dosis},${x.macho||''},${x.inseminador||''},,\n`);
  repeticiones.forEach(r=> csv += `Repeticion,${r.chip},${r.jaula},,,,${r.semanaRepite||''},${r.fechaRepite||''}\n`);
  mortalidad.forEach(r=> csv += `Mortalidad,${r.chip},${r.jaula},,,,${r.semana||''},\n`);
  const blob = new Blob([csv], {type:'text/csv;charset=utf-8;'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = 'reporte_montas_'+fecha+'.csv';
  document.body.appendChild(a); a.click(); document.body.removeChild(a);
  URL.revokeObjectURL(url);
}

/* ---------- % de preñez por inseminador (usado en Catálogos) ---------- */
function pctPreñez(nombre){
  const conDosis = db.registros.filter(r=>r.dosis.some(d=>d.inseminador===nombre));
  if(!conDosis.length) return null;
  const cerradas = conDosis.filter(r=>r.estado==='cerrada').length;
  return Math.round(cerradas/conDosis.length*100);
}

/* ---------- Jaulas por tipo ---------- */
function renderJaulasBreakdown(){
  const activos = db.registros.filter(r=>r.activo);
  document.getElementById('d-jaulas-usadas').textContent = activos.length+' / '+TOTAL_JAULAS;
  document.getElementById('d-jaulas-alojadas').textContent = activos.filter(r=>r.estado==='alojada').length;
  document.getElementById('d-jaulas-inseminadas').textContent = activos.filter(r=>r.dosis.some(d=>d.fecha)).length;
  document.getElementById('d-jaulas-repiten').textContent = activos.filter(r=>r.repite==='si').length;
}

/* ---------- Tabla por inseminador ---------- */
function renderTablaRanking(){
  const tbody = document.querySelector('#tabla-ranking tbody');
  if(!tbody) return;
  tbody.innerHTML = '';
  const filas = db.inseminadores.filter(i=>i.activo).map(ins=>{
    const suyas = db.registros.filter(r=>r.dosis.some(d=>d.inseminador===ins.nombre));
    const preñadas = suyas.filter(r=>r.estado==='cerrada').length;
    const repiten = suyas.filter(r=>r.repite==='si').length;
    const pct = suyas.length ? Math.round(preñadas/suyas.length*100) : null;
    return {nombre:ins.nombre, total:suyas.length, preñadas, repiten, pct};
  }).sort((a,b)=>(b.pct===null?-1:b.pct)-(a.pct===null?-1:a.pct));
  filas.forEach(f=>{
    const tr = document.createElement('tr');
    tr.innerHTML = `<td>${f.nombre}</td><td>${f.total}</td><td>${f.preñadas}</td><td>${f.repiten}</td><td>${f.pct!==null?f.pct+'%':'-'}</td>`;
    tbody.appendChild(tr);
  });
}

/* ---------- Gráfica de barras genérica ---------- */
function renderBarChart(containerId, data){
  const cont = document.getElementById(containerId);
  if(!cont) return;
  if(!data.length){ cont.innerHTML = '<p class="small">Todavía no hay datos suficientes.</p>'; return; }
  const max = Math.max(...data.map(d=>d.value), 1);
  cont.innerHTML = data.map(d=>`
    <div class="barchart-row">
      <span class="barchart-label">${d.label}</span>
      <div class="barchart-track"><div class="barchart-fill" style="width:${Math.round(d.value/max*100)}%;"></div></div>
      <span class="barchart-value">${d.value}</span>
    </div>`).join('');
}

/* ---------- Gráficas por macho ---------- */
function renderGraficasMachos(){
  const cobertura = {}, preñadas = {}, repeticiones = {};
  db.registros.forEach(r=>{
    const primeraDosis = r.dosis[0];
    if(!primeraDosis || !primeraDosis.macho) return;
    const m = primeraDosis.macho;
    cobertura[m] = (cobertura[m]||0)+1;
    if(r.estado==='cerrada') preñadas[m] = (preñadas[m]||0)+1;
    if(r.repite==='si') repeticiones[m] = (repeticiones[m]||0)+1;
  });
  const aOrdenado = obj => Object.entries(obj).map(([label,value])=>({label,value})).sort((a,b)=>b.value-a.value);
  renderBarChart('chart-cobertura', aOrdenado(cobertura));
  renderBarChart('chart-preñadas', aOrdenado(preñadas));
  renderBarChart('chart-repeticiones', aOrdenado(repeticiones));
}
function renderMapa(){
  const cont = document.getElementById('mapa-contenedor');
  cont.innerHTML = '';
  document.getElementById('mapa-modal').innerHTML = '';
  const ocupadas = {};
  db.registros.filter(r=>r.activo).forEach(r=>ocupadas[r.jaula]=r.chip);

  // Fila de celadores / enfermería
  const filaCel = document.createElement('div'); filaCel.className='fila-jaulas';
  filaCel.innerHTML = '<div class="fila-label">C</div>';
  for(let i=1;i<=TOTAL_CELADORES;i++){
    const c = document.createElement('div');
    c.className='jaula-cell celador'; c.textContent='C'+i;
    c.title='Celador/enfermería '+i;
    filaCel.appendChild(c);
  }
  cont.appendChild(filaCel);

  // 4 filas de 65 jaulas (45 hacia la puerta + 20 hacia extractores)
  let n = 1;
  for(let f=1; f<=4; f++){
    const fila = document.createElement('div'); fila.className='fila-jaulas';
    const label = document.createElement('div'); label.className='fila-label'; label.textContent='F'+f;
    fila.appendChild(label);
    for(let seg=0; seg<65; seg++){
      if(seg===45){
        const pas = document.createElement('div'); pas.className='pasillo-central';
        fila.appendChild(pas);
      }
      const num = n;
      const d = document.createElement('div');
      const chip = ocupadas[num];
      const registroCelda = chip ? db.registros.find(r=>r.activo && r.jaula===String(num)) : null;
      const repite = registroCelda && registroCelda.repite==='si';
      d.className = 'jaula-cell'+(chip?(repite?' repite':' ocupada'):'');
      d.innerHTML = chip ? iconoCerdita() : '';
      d.innerHTML += '<span>'+num+'</span>';
      if(repite) d.innerHTML += '<span class="semana-repite">S'+(registroCelda.semanaRepite||'?')+'</span>';
      if(registroCelda && calcularAlertas(registroCelda).length) d.innerHTML += '<span style="position:absolute;top:1px;right:2px;color:var(--barn);font-size:9px;">&#9888;</span>';
      d.dataset.num = String(num);
      d.title = chip ? 'Jaula '+num+' - Chip '+chip+(repite?' - Repite (semana '+(registroCelda.semanaRepite||'-')+')':'') : 'Jaula '+num+' - libre';
      d.onclick = ()=> chip ? abrirTarjeta(chip) : null;
      fila.appendChild(d);
      n++;
    }
    cont.appendChild(fila);
  }
}

/* ---------- Resaltado en el mapa (por semana o por rango de fechas) ---------- */
function quitarResaltado(){
  document.querySelectorAll('.jaula-cell').forEach(c=>c.classList.remove('resaltada'));
}
function resaltarPorSemana(){
  quitarResaltado();
  const semana = +document.getElementById('map-semana').value;
  if(!semana){ alert('Ingresa un número de semana'); return; }
  const jaulas = new Set(db.registros.filter(r=>r.activo && +r.semana===semana).map(r=>r.jaula));
  document.querySelectorAll('.jaula-cell[data-num]').forEach(c=>{
    if(jaulas.has(c.dataset.num)) c.classList.add('resaltada');
  });
}
function resaltarPorFecha(){
  quitarResaltado();
  const desde = document.getElementById('map-desde').value;
  const hasta = document.getElementById('map-hasta').value;
  if(!desde && !hasta){ alert('Ingresa al menos una fecha'); return; }
  const jaulas = new Set(db.registros.filter(r=>r.activo && registroEnRango(r, desde, hasta)).map(r=>r.jaula));
  document.querySelectorAll('.jaula-cell[data-num]').forEach(c=>{
    if(jaulas.has(c.dataset.num)) c.classList.add('resaltada');
  });
}

/* ---------- Tarjeta de la cerda (al hacer clic en el mapa) ---------- */
function abrirTarjeta(chip){
  const registros = db.registros.filter(r=>r.chip===chip);
  if(!registros.length) return;
  const ultimo = registros[registros.length-1];
  const dosisTexto = ultimo.dosis.filter(d=>d.fecha).map((d,i)=>
    `<div class="fila-dato"><span>Dosis ${i+1}</span><span>${d.fecha} · macho ${d.macho||'-'} · ${d.inseminador||'-'}</span></div>`
  ).join('');
  const primerFecha = ultimo.dosis.find(d=>d.fecha)?.fecha;
  const dias = primerFecha ? Math.max(0, Math.round((new Date() - new Date(primerFecha))/86400000)) : '-';
  const alertas = calcularAlertas(ultimo);
  const alertasHTML = alertas.length
    ? '<div style="background:#fde3d3;border-left:4px solid var(--barn);border-radius:3px;padding:10px 12px;margin-bottom:12px;">'
      + '<strong style="color:var(--barn);font-size:12px;text-transform:uppercase;">⚠ Por qué tiene alerta</strong>'
      + alertas.map(a=>`<div class="small" style="margin-top:4px;">• ${a}</div>`).join('')
      + '</div>'
    : '';

  const historialCondicion = db.condiciones.filter(c=>c.chip===chip).slice().reverse().map(c=>
    `<div class="fila-dato"><span>${c.fecha}</span><span>${c.condicion}${c.alimento?' · '+c.alimento+' kg/día':''}</span></div>`
  ).join('') || '<p class="small">Sin mediciones registradas.</p>';

  const novedades = db.novedades.filter(n=>n.chip===chip).slice().reverse().map(n=>
    `<div class="fila-dato"><span>${n.fecha}</span><span>${n.texto}</span></div>`
  ).join('') || '<p class="small">Sin novedades registradas.</p>';

  document.getElementById('mapa-modal').innerHTML = `
    <div class="modal-overlay" onclick="if(event.target===this) cerrarTarjeta()">
      <div class="tarjeta" style="max-height:88vh;overflow-y:auto;">
        <div class="tarjeta-header">${iconoCerdita()}<div><h3>Chip ${chip}</h3><span class="small">Jaula ${ultimo.jaula} · Grupo ${ultimo.grupo||'-'}</span></div></div>
        ${alertasHTML}
        <div class="fila-dato"><span>Condición corporal actual</span><span>${ultimo.condicion||'-'}</span></div>
        <div class="fila-dato"><span>Alimento actual</span><span>${ultimo.alimentoSugerido?ultimo.alimentoSugerido+' kg/día':'-'}</span></div>
        <div class="fila-dato"><span>Días desde la 1ª inseminación</span><span>${dias}</span></div>
        <div class="fila-dato"><span>Estado</span><span>${ultimo.estado}</span></div>
        <div class="fila-dato"><span>Repite celo</span><span>${textoRepetidora(ultimo)}</span></div>
        ${dosisTexto}
        <h3 style="font-size:14px;margin:14px 0 4px;text-transform:uppercase;color:var(--muted);">Historial de condición corporal</h3>
        ${historialCondicion}
        <h3 style="font-size:14px;margin:14px 0 4px;text-transform:uppercase;color:var(--muted);">Novedades</h3>
        ${novedades}
        <div class="actions"><button class="btn secondary" onclick="cerrarTarjeta()">Cerrar</button></div>
      </div>
    </div>`;
}
function cerrarTarjeta(){ document.getElementById('mapa-modal').innerHTML=''; }

/* ---------- Catálogos ---------- */
function renderCatalogos(){
  const lm = document.getElementById('lista-machos'); lm.innerHTML='';
  db.machos.forEach((m,idx)=>{
    const row = document.createElement('div'); row.className='cat-row';
    row.innerHTML = `<input value="${m.codigo}" onchange="db.machos[${idx}].codigo=this.value;guardarDB()">
      <input value="${m.linea}" onchange="db.machos[${idx}].linea=this.value;guardarDB()">
      <label class="small"><input type="checkbox" class="toggle" ${m.activo?'checked':''} onchange="db.machos[${idx}].activo=this.checked;guardarDB();renderSelects()"> Activo</label>`;
    lm.appendChild(row);
  });

  const li = document.getElementById('lista-inseminadores'); li.innerHTML='';
  db.inseminadores.forEach((ins,idx)=>{
    const pct = pctPreñez(ins.nombre);
    const row = document.createElement('div'); row.className='cat-row';
    row.innerHTML = `<input value="${ins.nombre}" onchange="db.inseminadores[${idx}].nombre=this.value;guardarDB()">
      <span class="small" style="width:90px;">${pct!==null?pct+'% cierre':'sin datos'}</span>
      <label class="small"><input type="checkbox" class="toggle" ${ins.activo?'checked':''} onchange="db.inseminadores[${idx}].activo=this.checked;guardarDB();renderSelects()"> Activo</label>`;
    li.appendChild(row);
  });

  const lc = document.getElementById('lista-caliper'); lc.innerHTML='';
  db.caliper.forEach((c,idx)=>{
    const row = document.createElement('div'); row.className='cat-row';
    row.innerHTML = `<input type="number" value="${c.min}" style="max-width:70px;" onchange="db.caliper[${idx}].min=+this.value;guardarDB()">
      <span class="small">a</span>
      <input type="number" value="${c.max}" style="max-width:70px;" onchange="db.caliper[${idx}].max=+this.value;guardarDB()">
      <input value="${c.condicion}" onchange="db.caliper[${idx}].condicion=this.value;guardarDB()">
      <input type="number" step="0.05" value="${c.kg}" style="max-width:80px;" onchange="db.caliper[${idx}].kg=+this.value;guardarDB()">
      <span class="small">kg/día</span>`;
    lc.appendChild(row);
  });
}

function agregarMacho(){ db.machos.push({codigo:'', linea:'', activo:true}); guardarDB(); renderCatalogos(); }
function agregarInseminador(){ db.inseminadores.push({nombre:'', activo:true}); guardarDB(); renderCatalogos(); }
function agregarRangoCaliper(){ db.caliper.push({min:0,max:0,condicion:'',kg:0}); guardarDB(); renderCatalogos(); }

/* ---------- Init ---------- */
renderSelects();
renderActivas();
renderDashboard();
calcularAlimentoPorCondicion();
</script>

</body>
</html>
