# Momento-3
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Tablero PTAFI 3.0 – Cierre del Momento III</title>
<script src="https://jsdelivr.net"></script>
<script src="https://jsdelivr.net"></script>
<script src="https://jsdelivr.net"></script>
<script src="https://jsdelivr.net"></script>
<style>
:root{
  --azul:#0B3C6B; --azul2:#14568F; --azul3:#2E86C1; --azul4:#5DADE2;
  --acento:#F2A104; --ok:#1E8449; --warn:#D68910; --bad:#C0392B;
  --bg:#F4F7FB; --card:#FFFFFF; --line:#DCE4EE; --txt:#1B2733; --muted:#5C6B7A;
  --sombra:0 2px 10px rgba(11,60,107,.08);
}
*{box-sizing:border-box}
html,body{margin:0;padding:0}
body{
  font-family:'Segoe UI',system-ui,-apple-system,Roboto,Arial,sans-serif;
  background:var(--bg); color:var(--txt); font-size:14px; line-height:1.45;
}
.app{display:flex; min-height:100vh}
#sidebar{
  width:262px; flex:0 0 262px; background:var(--azul); color:#fff;
  display:flex; flex-direction:column; position:fixed; top:0; bottom:0; left:0; z-index:60;
  overflow-y:auto;
}
#sidebar .brand{padding:18px 16px 12px; border-bottom:1px solid rgba(255,255,255,.15)}
#sidebar .brand h2{font-size:13px; margin:0 0 6px; letter-spacing:.4px; line-height:1.3; text-transform:uppercase}
#sidebar .brand p{font-size:11px; margin:0; color:#BFD6EA; line-height:1.35}
#nav{padding:10px 8px; flex:1}
#nav button{
  display:block; width:100%; text-align:left; background:transparent; border:0; color:#D7E6F3;
  padding:9px 12px; border-radius:8px; font-size:13px; cursor:pointer; margin-bottom:2px;
  font-family:inherit;
}
#nav button:hover{background:rgba(255,255,255,.10); color:#fff}
#nav button.active{background:#fff; color:var(--azul); font-weight:600}
#nav .grp{font-size:10px; letter-spacing:1px; color:#8FB4D0; padding:12px 12px 4px; text-transform:uppercase}
#sidebar .foot{padding:10px 14px; font-size:10.5px; color:#9DBED8; border-top:1px solid rgba(255,255,255,.15)}
.main{flex:1; margin-left:262px; min-width:0}
.topbar{
  background:var(--card); border-bottom:1px solid var(--line); padding:12px 20px;
  position:sticky; top:0; z-index:40; box-shadow:0 1px 4px rgba(11,60,107,.05);
}
.topbar .ttl{display:flex; align-items:center; gap:12px; flex-wrap:wrap}
.topbar h1{font-size:15px; margin:0; color:var(--azul); letter-spacing:.2px}
.topbar .sub{font-size:11.5px; color:var(--muted); margin:2px 0 0}
#menuBtn{display:none; background:var(--azul); color:#fff; border:0; border-radius:8px; padding:8px 11px; font-size:16px; cursor:pointer}
.filters{display:flex; gap:8px; flex-wrap:wrap; margin-top:10px; align-items:center}
.filters select, .filters input[type=text]{
  font-family:inherit; font-size:12.5px; padding:6px 8px; border:1px solid var(--line);
  border-radius:7px; background:#fff; color:var(--txt); max-width:230px;
}
.filters label.chk{display:flex; align-items:center; gap:5px; font-size:12px; color:var(--muted)}
.content{padding:20px}
.card{background:var(--card); border:1px solid var(--line); border-radius:12px; padding:16px; box-shadow:var(--sombra); margin-bottom:16px}
.card h3{margin:0 0 12px; font-size:14px; color:var(--azul); display:flex; align-items:center; gap:8px}
.card h3 .tag{font-size:10px; background:#EAF2FA; color:var(--azul2); padding:2px 7px; border-radius:20px; font-weight:600}
.grid{display:grid; gap:14px}
.g2{grid-template-columns:repeat(auto-fit,minmax(320px,1fr))}
.g3{grid-template-columns:repeat(auto-fit,minmax(230px,1fr))}
.g4{grid-template-columns:repeat(auto-fit,minmax(180px,1fr))}
.kpi{background:var(--card); border:1px solid var(--line); border-left:4px solid var(--azul3); border-radius:10px; padding:13px 15px; box-shadow:var(--sombra)}
.kpi .n{font-size:26px; font-weight:700; color:var(--azul); line-height:1.1}
.kpi .l{font-size:11.5px; color:var(--muted); margin-top:3px; text-transform:uppercase; letter-spacing:.3px}
table.t{width:100%; border-collapse:collapse; font-size:12.5px}
table.t th{background:#EDF3FA; color:var(--azul); text-align:left; padding:8px 9px; font-weight:600; border-bottom:2px solid var(--line); position:sticky; top:0}
table.t td{padding:7px 9px; border-bottom:1px solid #EDF1F6; vertical-align:top}
table.t tr:hover td{background:#F7FAFD}
table.t td.num{text-align:right; font-variant-numeric:tabular-nums}
.scroll{overflow:auto; max-height:460px; border:1px solid var(--line); border-radius:9px}
.btn{
  font-family:inherit; font-size:12.5px; padding:7px 13px; border-radius:8px; border:1px solid var(--azul2);
  background:var(--azul2); color:#fff; cursor:pointer; font-weight:600;
}
.btn:hover{background:var(--azul)}
.btn.sec{background:#fff; color:var(--azul2)}
.btn.sec:hover{background:#EAF2FA}
.btn.warn{background:var(--bad); border-color:var(--bad)}
.btn.sm{padding:4px 9px; font-size:11.5px}
.btn:disabled{opacity:.45; cursor:not-allowed}
.empty{padding:34px 20px; text-align:center; color:var(--muted); background:#fff; border:1px dashed var(--line); border-radius:12px; font-size:13px}
.empty b{color:var(--azul)}
.chartbox{position:relative; height:280px}
.chartbox.tall{height:340px}
.badge{display:inline-block; font-size:10.5px; padding:2px 8px; border-radius:20px; font-weight:600}
.b-ok{background:#E6F4EA; color:var(--ok)} .b-warn{background:#FDF2E0; color:var(--warn)}
.b-bad{background:#FBEAE8; color:var(--bad)} .b-info{background:#EAF2FA; color:var(--azul2)}
.b-gray{background:#EEF1F5; color:var(--muted)}
.hint{font-size:11.5px; color:var(--muted); margin:6px 0 0}
.qa{border-left:3px solid var(--azul3); padding:8px 12px; background:#F8FBFE; border-radius:0 8px 8px 0; margin-bottom:8px; font-size:12.5px}
.qa .who{font-size:11px; color:var(--muted); margin-top:4px}
.bar{height:8px; background:#E9EFF6; border-radius:6px; overflow:hidden; min-width:80px}
.bar>i{display:block; height:100%; background:linear-gradient(90deg,var(--azul3),var(--azul4))}
.row{display:flex; gap:10px; flex-wrap:wrap; align-items:center}
.dimtag{font-size:10.5px; color:#fff; background:var(--azul3); padding:2px 8px; border-radius:20px}
.load-more-container{text-align:center; padding:15px; background:#fff;}
@media(max-width:900px){
  #sidebar{transform:translateX(-100%); transition:transform .22s}
  #sidebar.open{transform:translateX(0)}
  .main{margin-left:0}
  #menuBtn{display:block}
  .content{padding:12px}
  .topbar{padding:10px 12px}
}
@media print{
  #sidebar,.topbar,.noprint{display:none!important}
  .main{margin-left:0}
  .card{box-shadow:none; border:1px solid #ccc; break-inside:avoid}
  body{background:#fff}
}
</style>
</head>
<body>
<div class="app">
  <aside id="sidebar">
    <div class="brand">
      <h2>Tablero de Seguimiento y Sistematización de Resultados</h2>
      <p>PTAFI 3.0 · Encuesta de Acompañamiento Ruta – Cierre del Momento III</p>
    </div>
    <nav id="nav"></nav>
    <div class="foot">Versión local optimizada para alto volumen de respuestas.</div>
  </aside>
  <div class="main">
    <header class="topbar">
      <div class="ttl">
        <button id="menuBtn">☰</button>
        <div>
          <h1>TABLERO DE SEGUIMIENTO Y SISTEMATIZACIÓN DE RESULTADOS – PTAFI 3.0</h1>
          <p class="sub">Encuesta de Acompañamiento Ruta PTAFI 3.0 – Cierre del Momento III</p>
        </div>
      </div>
      <div class="filters" id="filtersBar"></div>
    </header>
    <main class="content" id="content"></main>
  </div>
</div>

<script>
/* =========================================================================
   0. UTILIDADES OPTIMIZADAS
   ========================================================================= */
const $  = (s, r = document) => r.querySelector(s);
const $$ = (s, r = document) => Array.from(r.querySelectorAll(s));
const esc = s => String(s ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const normTxt = s => String(s ?? '').toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'').replace(/[^a-z0-9%]+/g,' ').trim();
const pct = (a, b) => b ? Math.round((a / b) * 1000) / 10 : 0;
const fmt = n => new Intl.NumberFormat('es-CO').format(n);
const slug = s => normTxt(s).replace(/\s+/g,'_').slice(0,60) || 'informe';
const stamp = () => new Date().toISOString().slice(0,10);
const hoyLargo = () => new Date().toLocaleString('es-CO',{dateStyle:'long', timeStyle:'short'});
const uniq = a => Array.from(new Set(a.filter(v => v !== '' && v !== null && v !== undefined)));

function countBy(arr, fn){
  const m = new Map();
  for (let i = 0; i < arr.length; i++) {
    const k = fn(arr[i]);
    if(k === '' || k === null || k === undefined) continue;
    m.set(k, (m.get(k) || 0) + 1);
  }
  return Array.from(m.entries()).sort((a,b)=> b[1]-a[1] || String(a[0]).localeCompare(String(b[0])));
}

/* =========================================================================
   1. ESQUEMA TERRITORIAL Y DE PREGUNTAS
   ========================================================================= */
const DEPARTAMENTOS = ['AMAZONAS','ANTIOQUIA','ARAUCA','ATLÁNTICO','BOLÍVAR','BOYACÁ','CALDAS','CAQUETÁ','CASANARE','CAUCA','CESAR','CHOCÓ','CÓRDOBA','CUNDINAMARCA','GUAINÍA','GUAVIARE','HUILA','LA GUAJIRA','MAGDALENA','META','NARIÑO','NORTE DE SANTANDER','PUTUMAYO','QUINDÍO','RISARALDA','SAN ANDRÉS Y PROVIDENCIA','SANTANDER','SUCRE','TOLIMA','VALLE DEL CAUCA','VAUPÉS','VICHADA'];

const MICRORREGIONES = [
  {n:'ATLÁNTICO', d:'ATLÁNTICO'}, {n:'BOLÍVAR - SAN ANDRÉS', d:'BOLÍVAR / SAN ANDRÉS Y PROVIDENCIA'},
  {n:'CESAR', d:'CESAR'}, {n:'MAGDALENA', d:'MAGDALENA'}, {n:'LA GUAJIRA', d:'LA GUAJIRA'},
  {n:'ANTIOQUIA', d:'ANTIOQUIA'}, {n:'CÓRDOBA', d:'CÓRDOBA'}, {n:'MEDELLÍN', d:''},
  {n:'SUCRE', d:'SUCRE'}, {n:'EJE CAFETERO', d:''}, {n:'SANTANDER', d:'SANTANDER'},
