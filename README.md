<!DOCTYPE html>
<html lang="pt-PT">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>A&amp;C — Relojoaria, Bolsa &amp; Rotina</title>
<meta name="theme-color" content="#0B1020">
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;-webkit-tap-highlight-color:transparent}
:root{
  --bg:#EEF2F6;--card:#FFFFFF;--txt:#0F172A;--mut:#64748B;--line:#E2E8F0;
  --surface:#F8FAFC;--accent:#B45309;--gold:#C9A227;
  --shadow:0 12px 30px -10px rgba(15,23,42,.12),0 2px 6px -1px rgba(15,23,42,.05)
}
body.dark{
  --bg:#060A12;--card:#0F172A;--txt:#F8FAFC;--mut:#94A3B8;--line:#1E293B;
  --surface:#162033;--accent:#FBBF24;
  --shadow:0 18px 40px -12px rgba(0,0,0,.7),inset 0 1px 0 0 rgba(255,255,255,.05)
}
body{background:var(--bg);color:var(--txt);transition:background .25s,color .25s;padding-bottom:32px;line-height:1.4}

.top{position:sticky;top:0;z-index:30;background:rgba(11,16,32,.94);backdrop-filter:blur(12px);color:#fff;padding:12px 16px;display:flex;align-items:center;gap:10px;border-bottom:1px solid rgba(255,255,255,.08)}
.top .logo{width:38px;height:38px;border-radius:11px;background:linear-gradient(145deg,#FDE68A,#C9A227,#785500);color:#090D16;display:flex;align-items:center;justify-content:center;font-weight:900;font-size:14px;flex-shrink:0}
.top-title{min-width:0;flex:1}
.top-title b{font-size:16px;display:block}.top-title b span{color:#FACC15}
.top-title small{display:block;color:#94A3B8;font-size:11px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.icon-btn{width:38px;height:38px;border-radius:11px;background:rgba(255,255,255,.08);color:#F8FAFC;border:1px solid rgba(255,255,255,.12);font-size:17px;font-weight:800;cursor:pointer;display:flex;align-items:center;justify-content:center;flex-shrink:0}
.icon-btn:active{transform:scale(.95)}

.wrap{max-width:540px;margin:0 auto;padding:14px}
.card{background:var(--card);border:1px solid var(--line);border-radius:20px;padding:16px;margin-bottom:14px;box-shadow:var(--shadow)}
.card-hd{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;gap:8px}
.card-hd h2,.card-hd h3{font-size:15px;font-weight:800}
.pill-live{background:rgba(22,163,74,.14);color:#16A34A;border:1px solid rgba(22,163,74,.28);padding:3px 9px;border-radius:999px;font-size:10px;font-weight:800;display:inline-flex;align-items:center;gap:5px}
.pill-live::before{content:"";width:6px;height:6px;border-radius:50%;background:#16A34A}
.pill-tag{background:var(--surface);border:1px solid var(--line);color:var(--mut);padding:3px 9px;border-radius:999px;font-size:11px;font-weight:700}

.subview-bar{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:12px}
.back-btn{background:var(--card);border:1px solid var(--line);color:var(--txt);padding:8px 12px;border-radius:11px;font-size:12px;font-weight:800;cursor:pointer}

.model-bar{display:flex;align-items:center;justify-content:space-between;gap:10px;background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:7px 9px;margin-bottom:14px}
.nav-arrow{width:34px;height:34px;border-radius:10px;border:1px solid var(--line);background:var(--card);color:var(--txt);font-size:18px;font-weight:800;cursor:pointer;display:flex;align-items:center;justify-content:center;flex-shrink:0}
.model-info{text-align:center;min-width:0;flex:1}
.model-cat{font-size:10px;font-weight:800;text-transform:uppercase;letter-spacing:1.2px;color:var(--accent)}
.model-name{font-size:14px;font-weight:800;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.model-count{font-size:11px;color:var(--mut);font-weight:600}

.stage{display:flex;flex-direction:column;align-items:center;padding:2px 0 6px}
.dial-wrap{width:268px;height:268px;display:flex;align-items:center;justify-content:center;position:relative;margin:4px 0 12px}
.clock{width:262px;height:262px;border-radius:50%;position:relative;flex-shrink:0}
.tick-ring{position:absolute;inset:12px;border-radius:50%;background:repeating-conic-gradient(from -1.5deg,currentColor 0deg 3deg,transparent 3deg 30deg);-webkit-mask:radial-gradient(farthest-side,transparent calc(100% - 7px),#000 calc(100% - 6px));mask:radial-gradient(farthest-side,transparent calc(100% - 7px),#000 calc(100% - 6px));opacity:.42}
.num{position:absolute;font-weight:800;font-size:13px;transform:translate(-50%,-50%);font-variant-numeric:tabular-nums}
.hand{position:absolute;left:50%;bottom:50%;transform-origin:50% 100%;border-radius:99px}
.h{width:6px;height:60px;margin-left:-3px;z-index:3}
.m{width:4.5px;height:88px;margin-left:-2.25px;z-index:4}
.s{width:2px;height:102px;margin-left:-1px;z-index:5}
.center{position:absolute;left:50%;top:50%;width:14px;height:14px;border-radius:50%;transform:translate(-50%,-50%);z-index:6}
.sub{position:absolute;width:50px;height:50px;border-radius:50%;display:flex;flex-direction:column;align-items:center;justify-content:center;font-size:9px;font-weight:800;text-align:center;line-height:1.15;font-variant-numeric:tabular-nums}
.brand{position:absolute;top:33%;left:50%;transform:translateX(-50%);text-align:center;z-index:2;line-height:1.1}
.brand b{font-size:15px;letter-spacing:2.5px;color:#C9A227}
.brand small{display:block;font-size:7px;letter-spacing:1.8px;color:#94A3B8;margin-top:2px}
.bezel-tag{position:absolute;bottom:18%;left:50%;transform:translateX(-50%);font-size:8px;font-weight:800;letter-spacing:1.5px;color:#94A3B8;white-space:nowrap;text-transform:uppercase}

.a-diver{background:radial-gradient(circle at 35% 30%,#1E3A8A,#090D16);box-shadow:0 16px 34px rgba(15,23,42,.35),inset 0 0 0 8px #0F172A,inset 0 0 0 11px #1D4ED8;color:#F1F5F9}
.a-diver .h,.a-diver .m{background:#F8FAFC}.a-diver .s{background:#F59E0B}.a-diver .center{background:#C9A227}.a-diver .sub{background:rgba(15,23,42,.85);border:1px solid rgba(147,197,253,.4);color:#E2E8F0}
.a-field{background:radial-gradient(circle,#18181B,#09090B);box-shadow:0 16px 34px rgba(0,0,0,.45),inset 0 0 0 7px #27272A,inset 0 0 0 9px #52525B;color:#F4F4F5}
.a-field .h,.a-field .m{background:#F4F4F5}.a-field .s{background:#EF4444}.a-field .center{background:#E4E4E7}.a-field .sub{background:#18181B;border:1px solid #3F3F46;color:#E4E4E7}
.a-pilot{background:radial-gradient(circle at 40% 35%,#FFFFFF,#E2E8F0);box-shadow:0 16px 34px rgba(15,23,42,.2),inset 0 0 0 7px #334155,inset 0 0 0 10px #94A3B8;color:#0F172A}
.a-pilot .h,.a-pilot .m{background:#0F172A}.a-pilot .s{background:#DC2626}.a-pilot .center{background:#0F172A}.a-pilot .sub{background:#F8FAFC;border:1px solid #CBD5E1;color:#0F172A}
.a-racing{background:radial-gradient(circle,#FFFBEB,#FEF3C7);box-shadow:0 16px 34px rgba(15,23,42,.24),inset 0 0 0 8px #18181B,inset 0 0 0 10px #D97706;color:#18181B}
.a-racing .h,.a-racing .m{background:#18181B}.a-racing .s{background:#EA580C}.a-racing .center{background:#DC2626}.a-racing .sub{background:#18181B;border:1px solid #52525B;color:#FEF3C7}
.a-dress{background:radial-gradient(circle,#1C1917,#0C0A09);box-shadow:0 18px 38px rgba(0,0,0,.55),inset 0 0 0 6px #292524,inset 0 0 0 8px #C9A227;color:#FDE68A}
.a-dress .h,.a-dress .m{background:#FDE68A}.a-dress .s{background:#C9A227}.a-dress .center{background:#C9A227}.a-dress .sub{background:#1C1917;border:1px solid rgba(201,162,39,.4);color:#FDE68A}
.a-gmt{background:radial-gradient(circle at 50% 45%,#172554,#090D16);box-shadow:0 18px 38px rgba(0,0,0,.55),inset 0 0 0 8px #7F1D1D,inset 0 0 0 11px #1E3A8A;color:#F8FAFC}
.a-gmt .h,.a-gmt .m{background:#F8FAFC}.a-gmt .s{background:#38BDF8}.a-gmt .center{background:#FACC15}.a-gmt .sub{background:#0F172A;border:1px solid #334155;color:#E2E8F0}

.lcd-box{width:268px;min-height:220px;border-radius:24px;padding:13px;display:none;flex-direction:column;justify-content:space-between;font-variant-numeric:tabular-nums}
.lcd-box.active{display:flex}
.lcd-top{display:flex;justify-content:space-between;align-items:center;font-size:10px;font-weight:800;letter-spacing:1px;opacity:.85}
.lcd-days{display:grid;grid-template-columns:repeat(7,1fr);gap:2px;text-align:center;font-size:10px;font-weight:800;padding:5px 4px;border-radius:8px;margin:6px 0}
.lcd-days span{padding:2px 0;border-radius:4px}
.lcd-days span.on{font-weight:900}
.lcd-main{display:flex;align-items:baseline;justify-content:center;gap:6px;padding:6px 0}
.lcd-time{font-size:44px;font-weight:900;letter-spacing:1.5px;line-height:1}
.lcd-ampm{font-size:12px;font-weight:800}
.lcd-bot{display:flex;justify-content:space-between;align-items:center;font-size:11px;font-weight:800;padding-top:8px;border-top:1px solid rgba(128,128,128,.25)}

.d-xwatch{background:linear-gradient(165deg,#27272A,#18181B);border:4px solid #3F3F46;box-shadow:0 16px 32px rgba(0,0,0,.4)}
.d-xwatch .lcd-screen{background:#9EB09A;color:#111827;border-radius:14px;padding:10px 12px}
.d-xwatch .lcd-days{background:rgba(17,24,39,.08)}.d-xwatch .lcd-days span.on{background:#111827;color:#9EB09A}
.d-sport{background:linear-gradient(165deg,#1E293B,#0F172A);border:4px solid #D97706}
.d-sport .lcd-screen{background:#CBD5E1;color:#0F172A;border-radius:14px;padding:10px 12px}
.d-sport .lcd-days{background:rgba(15,23,42,.08)}.d-sport .lcd-days span.on{background:#B45309;color:#FFFBEB}
.d-aqua{background:linear-gradient(165deg,#090D16,#0F172A);border:3px solid #38BDF8}
.d-aqua .lcd-screen{background:#020617;color:#FBBF24;border-radius:14px;padding:12px;border:1px solid rgba(56,189,248,.3)}
.d-aqua .lcd-days span.on{color:#38BDF8;text-decoration:underline}
.d-retro{background:linear-gradient(145deg,#E2E8F0,#94A3B8,#64748B);border:3px solid #475569;border-radius:20px}
.d-retro .lcd-screen{background:#DDE6DD;color:#0F172A;border-radius:8px;padding:10px 12px;border:2px solid #1E293B}
.d-retro .lcd-days span.on{background:#0F172A;color:#DDE6DD}

.dig-sub{font-size:13px;font-weight:700;color:var(--mut);font-variant-numeric:tabular-nums;text-align:center}
.date-txt{font-size:11px;font-weight:800;color:var(--mut);letter-spacing:.9px;margin:4px 0 2px;text-transform:uppercase;text-align:center}
.quote-txt{font-size:13px;color:var(--mut);text-align:center;margin:4px 0 12px}

.world-strip{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;width:100%;margin-top:4px;padding-top:12px;border-top:1px solid var(--line)}
.world-cell{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:8px;text-align:center;font-variant-numeric:tabular-nums}
.world-cell small{display:block;font-size:10px;font-weight:700;color:var(--mut);text-transform:uppercase}
.world-cell b{font-size:14px;font-weight:800}

.mkt-header{display:flex;justify-content:space-between;align-items:flex-end;gap:10px;margin-bottom:10px;flex-wrap:wrap}
.mkt-price{font-size:22px;font-weight:900;font-variant-numeric:tabular-nums}
.mkt-chg{font-size:12px;font-weight:800;padding:3px 8px;border-radius:8px;font-variant-numeric:tabular-nums}
.mkt-up{background:rgba(22,163,74,.15);color:#22C55E}
.mkt-dn{background:rgba(239,68,68,.15);color:#EF4444}
.mkt-canvas-wrap{background:#070C17;border:1px solid #1E293B;border-radius:14px;padding:8px}
canvas.candle-canvas{width:100%;height:210px;display:block}
.mkt-ticker-table{width:100%;border-collapse:collapse;margin-top:10px;font-size:12px;font-variant-numeric:tabular-nums}
.mkt-ticker-table th,.mkt-ticker-table td{padding:7px 6px;border-bottom:1px solid var(--line);text-align:left}
.mkt-ticker-table th{color:var(--mut);font-size:10px;text-transform:uppercase}
.mkt-ticker-row{cursor:pointer}
.mkt-ticker-row:hover{background:var(--surface)}

.prog-track{height:8px;background:var(--surface);border:1px solid var(--line);border-radius:999px;overflow:hidden;margin:8px 0 12px}
.prog-fill{height:100%;background:linear-gradient(90deg,#C9A227,#16A34A);width:0%;transition:width .25s ease}
.habit-row{display:flex;align-items:center;gap:10px;padding:9px 10px;border-radius:12px;background:var(--surface);border:1px solid var(--line);margin-bottom:8px;cursor:pointer}
.habit-row.done{opacity:.65}
.habit-box{width:22px;height:22px;border-radius:7px;border:2px solid var(--mut);display:flex;align-items:center;justify-content:center;font-size:12px;font-weight:900;flex-shrink:0}
.habit-row.done .habit-box{background:#16A34A;border-color:#16A34A;color:#fff}
.habit-txt{flex:1;font-size:13px;font-weight:700}
.habit-row.done .habit-txt{text-decoration:line-through}

.water-bar{display:flex;align-items:center;justify-content:space-between;gap:10px;background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:10px 12px;margin-top:10px}
.water-dots{font-size:16px;letter-spacing:1px}
.mini-act{border:1px solid var(--line);background:var(--card);color:var(--txt);border-radius:10px;padding:7px 11px;font-size:12px;font-weight:800;cursor:pointer}
.mini-act:active{transform:scale(.96)}

label{font-size:12px;font-weight:700;display:block;margin:10px 0 4px}
input,select,textarea{width:100%;padding:11px 12px;border:1.5px solid var(--line);border-radius:12px;font-size:14px;background:var(--surface);color:var(--txt)}
.btn{border:none;border-radius:12px;padding:12px 14px;font-weight:800;cursor:pointer;width:100%;font-size:13px;margin-bottom:8px}
.b-vd{background:#16A34A;color:#fff}.b-am{background:#FACC15;color:#0F172A}.b-az{background:#2563EB;color:#fff}.b-rx{background:#7C3AED;color:#fff}.b-rs{background:#DB2777;color:#fff}.b-cz{background:var(--surface);color:var(--txt);border:1px solid var(--line)}.b-vm{background:#DC2626;color:#fff}.b-gold{background:linear-gradient(135deg,#FDE68A,#C9A227);color:#0F172A}
.grid-2{display:grid;grid-template-columns:1fr 1fr;gap:8px}

.modal-backdrop{position:fixed;inset:0;background:rgba(6,10,18,.78);backdrop-filter:blur(6px);z-index:80;display:none;align-items:flex-end;justify-content:center;padding:12px}
.modal-backdrop.open{display:flex}
@media(min-width:560px){.modal-backdrop{align-items:center}}
.menu-sheet{background:var(--card);border:1px solid var(--line);border-radius:24px;width:100%;max-width:480px;max-height:86vh;overflow-y:auto;padding:18px}
.sheet-sec{font-size:11px;font-weight:800;text-transform:uppercase;letter-spacing:1.1px;color:var(--mut);margin:14px 0 8px}
.sheet-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
.sheet-tile{background:var(--surface);border:1px solid var(--line);color:var(--txt);border-radius:14px;padding:12px 8px;text-align:center;cursor:pointer;display:flex;flex-direction:column;align-items:center;gap:5px;font-size:12px;font-weight:700}
.sheet-tile span{font-size:20px}
.sheet-tile.active{border-color:var(--gold);background:rgba(201,162,39,.12)}

.item{display:flex;gap:10px;align-items:center;border-bottom:1px solid var(--line);padding:10px 0}.item:last-child{border-bottom:none}
.item .inf{flex:1;font-size:13px}
.badge{display:inline-block;padding:2px 8px;border-radius:999px;font-size:11px;font-weight:800}
.bg-vd{background:rgba(22,163,74,.15);color:#16A34A}.bg-am{background:rgba(245,158,11,.16);color:#D97706}
.calGrid{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;text-align:center;font-size:12px}
.calDia{padding:8px 2px;border-radius:10px;background:var(--surface);cursor:pointer}
.calDia.hoje{background:var(--gold);color:#0F172A;font-weight:900}
.calDia.tem{outline:1.5px solid var(--gold)}
.dot{width:6px;height:6px;border-radius:50%;display:inline-block;margin:1px}

.vitrine{position:fixed;inset:0;background:#050811;color:#fff;z-index:99;display:none;flex-direction:column;align-items:center;justify-content:center;padding:16px}
.vitrine.ab{display:flex}
.compass{width:148px;height:148px;border-radius:50%;border:3px solid var(--gold);position:relative;margin:12px auto;background:radial-gradient(circle,#1E293B,#020617)}
.compass #agulha{position:absolute;left:50%;top:50%;width:4px;height:106px;background:linear-gradient(to top,#2563EB 50%,#DC2626 50%);transform:translate(-50%,-50%);border-radius:10px;transition:transform .25s}
</style>
</head>
<body>

<header class="top">
  <div class="logo">A&amp;C</div>
  <div class="top-title">
    <b>A&amp;C <span>Relojoaria</span></b>
    <small>Mostrador • Bolsa • Rotina</small>
  </div>
  <button type="button" class="icon-btn" onclick="baixarCodigoHTML()" title="Baixar index.html">⬇</button>
  <button type="button" class="icon-btn" onclick="toggleTema()" id="btnTema" title="Alternar tema">🌙</button>
  <button type="button" class="icon-btn" onclick="abrirMenu()" title="Menu">⋮</button>
</header>

<main class="wrap">
  <div class="subview-bar" id="subviewBar" style="display:none">
    <button type="button" class="back-btn" onclick="mostrarAba('relogio')">← Voltar ao Relógio</button>
    <span class="pill-tag" id="subviewLabel">Bolsa</span>
  </div>

  <section id="abaRelogio">
    <div class="card">
      <div class="card-hd">
        <h2>Mostrador</h2>
        <span class="pill-live">AO VIVO</span>
      </div>

      <div class="model-bar">
        <button type="button" class="nav-arrow" onclick="passoModelo(-1)">‹</button>
        <div class="model-info">
          <div class="model-cat" id="modeloCat">ANALÓGICO • DIVER</div>
          <div class="model-name" id="modeloNome">Azul Abissal</div>
          <div class="model-count" id="modeloIdx">1 de 10</div>
        </div>
        <button type="button" class="nav-arrow" onclick="passoModelo(1)">›</button>
      </div>

      <div class="stage">
        <div class="dial-wrap">
          <div class="clock a-diver" id="clockEl">
            <div class="tick-ring"></div>
            <span class="num" style="top:11%;left:50%">12</span>
            <span class="num" style="top:50%;left:89%">3</span>
            <span class="num" style="top:89%;left:50%">6</span>
            <span class="num" style="top:50%;left:11%">9</span>
            <div class="brand"><b>A&amp;C</b><small id="analogSubTag">CALIBRE 05</small></div>
            <div class="sub" id="subDia" style="top:30%;left:17%">SÁB<br>28</div>
            <div class="sub" id="subAmpm" style="top:30%;right:17%">AM</div>
            <div class="sub" id="subSeg" style="top:56%;left:17%">SEG<br>00</div>
            <div class="sub" id="subData" style="top:56%;right:17%">28<br>NOV</div>
            <div class="hand h" id="hH"></div>
            <div class="hand m" id="hM"></div>
            <div class="hand s" id="hS"></div>
            <div class="center"></div>
            <div class="bezel-tag" id="bezelTag">200M • DIVER</div>
          </div>

          <div class="lcd-box d-xwatch" id="lcdEl">
            <div class="lcd-screen" style="height:100%;display:flex;flex-direction:column;justify-content:space-between">
              <div class="lcd-top">
                <span id="lcdBrand">A&amp;C X-SERIES</span>
                <span id="lcdFlags">ALM • CHM • 100M</span>
              </div>
              <div class="lcd-days" id="lcdDays">
                <span>D</span><span>S</span><span>T</span><span>Q</span><span>Q</span><span>S</span><span>S</span>
              </div>
              <div class="lcd-main">
                <span class="lcd-time" id="lcdHora">00:00</span>
                <span class="lcd-ampm" id="lcdAmpm">AM</span>
              </div>
              <div class="lcd-bot">
                <span id="lcdDate">01/01</span>
                <span id="lcdSec">SEG 00</span>
              </div>
            </div>
          </div>
        </div>

        <div class="dig-sub" id="digSubLinha">00:00:00 • 12:00:00 AM</div>
        <div class="date-txt" id="digData"></div>
        <p class="quote-txt" id="fraseDia"></p>

        <div class="world-strip">
          <div class="world-cell"><small>Lisboa</small><b id="tzLisboa">--:--</b></div>
          <div class="world-cell"><small>Nova York</small><b id="tzNy">--:--</b></div>
          <div class="world-cell"><small>Tóquio</small><b id="tzTokyo">--:--</b></div>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-hd">
        <h3>Rotina de hoje</h3>
        <span class="pill-tag" id="rotinaPct">0% concluído</span>
      </div>
      <div class="prog-track"><div class="prog-fill" id="rotinaBar"></div></div>
      <div id="listaHabitos"></div>
      <div style="display:flex;gap:6px;margin-top:8px">
        <input id="novoHabitoTxt" placeholder="Novo hábito diário">
        <button type="button" class="mini-act" onclick="addHabito()">+ Add</button>
      </div>
      <div class="water-bar">
        <div>
          <div style="font-size:11px;font-weight:800;color:var(--mut)">HIDRATAÇÃO (<span id="aguaNum">0</span>/8 COPOS)</div>
          <div class="water-dots" id="aguaDots">⚪⚪⚪⚪⚪⚪⚪⚪</div>
        </div>
        <div style="display:flex;gap:6px">
          <button type="button" class="mini-act" onclick="beberAgua()">+1 Copo</button>
          <button type="button" class="mini-act" onclick="zerarAgua()">Zerar</button>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-hd">
        <h3>Compromissos</h3>
        <button type="button" class="mini-act" onclick="mostrarAba('agenda')">+ Agendar</button>
      </div>
      <div id="resumoHoje"></div>
    </div>
  </section>

  <section id="abaBolsa" style="display:none">
    <div class="card">
      <div class="card-hd">
        <h3>Terminal Bolsa • Candlestick</h3>
        <span class="pill-live">FLUXO ATIVO</span>
      </div>
      <div style="display:flex;gap:8px;margin-bottom:10px;align-items:center">
        <select id="selAtivo" onchange="mudarAtivo(this.value)" style="flex:1">
          <option value="IBOV">IBOVESPA (PTS)</option>
          <option value="PETR4">PETR4 — Petrobras (R$)</option>
          <option value="VALE3">VALE3 — Vale (R$)</option>
          <option value="USDBRL">USD/BRL — Dólar (R$)</option>
          <option value="EURUSD">EUR/USD — Euro ($)</option>
          <option value="BTCUSD">BTC/USD — Bitcoin ($)</option>
        </select>
        <button type="button" class="mini-act" onclick="sincronizarCotacao()">↻ Sync</button>
      </div>
      <div class="mkt-header">
        <div>
          <div style="font-size:11px;font-weight:700;color:var(--mut)" id="mktAtivoSub">IBOVESPA • CANDLESTICK</div>
          <div class="mkt-price" id="mktPreco">--</div>
        </div>
        <div class="mkt-chg mkt-up" id="mktVar">+0,00%</div>
      </div>
      <div class="mkt-canvas-wrap">
        <canvas id="candleCanvas" class="candle-canvas" width="480" height="210"></canvas>
      </div>
      <table class="mkt-ticker-table">
        <thead><tr><th>Ativo</th><th>Último</th><th>Var %</th></tr></thead>
        <tbody id="mktTabelaBody"></tbody>
      </table>
    </div>
  </section>

  <section id="abaRotina" style="display:none">
    <div class="card">
      <div class="card-hd"><h3>Gastos rápidos do dia</h3><span class="pill-tag" id="gastoTotalHoje">Hoje: R$ 0,00</span></div>
      <div class="grid-2" style="grid-template-columns:2fr 1fr">
        <input id="gastoDesc" placeholder="Descrição">
        <input id="gastoValor" type="number" step="0.01" placeholder="0,00">
      </div>
      <button type="button" class="btn b-gold" style="margin-top:8px" onclick="addGasto()">Registrar gasto</button>
      <div id="listaGastos"></div>
    </div>
    <div class="card">
      <div class="card-hd"><h3>Bloco de notas rápido</h3></div>
      <div style="display:flex;gap:6px">
        <input id="notaRapidaTxt" placeholder="Nova nota...">
        <button type="button" class="mini-act" onclick="addNotaRapida()">Salvar</button>
      </div>
      <div id="listaNotas" style="margin-top:10px"></div>
    </div>
  </section>

  <section id="abaAgenda" style="display:none">
    <div class="card">
      <div class="card-hd">
        <h3>Calendário</h3>
        <div style="display:flex;gap:6px;align-items:center">
          <button type="button" class="nav-arrow" onclick="mudarMes(-1)">‹</button>
          <b id="tituloMes" style="font-size:13px"></b>
          <button type="button" class="nav-arrow" onclick="mudarMes(1)">›</button>
        </div>
      </div>
      <div class="calGrid" style="font-weight:800;color:var(--mut);margin-bottom:4px">
        <span>D</span><span>S</span><span>T</span><span>Q</span><span>Q</span><span>S</span><span>S</span>
      </div>
      <div class="calGrid" id="calGrid"></div>
    </div>
    <div class="card">
      <div class="card-hd"><h3>Nova tarefa</h3></div>
      <label for="agTipo">Tipo</label>
      <select id="agTipo" onchange="ajustarTipo()">
        <option value="Médico">🩺 Médico / Consulta</option>
        <option value="Remédio">💊 Remédio / Vitamina</option>
        <option value="Menstruação">🌸 Menstruação</option>
        <option value="Vacina">💉 Vacina</option>
        <option value="Reunião">💼 Reunião / Trabalho</option>
        <option value="Pessoal">⭐ Pessoal / Família</option>
        <option value="Estudo">📚 Estudo</option>
        <option value="Outro">📝 Outro</option>
      </select>
      <div class="grid-2">
        <div><label for="agData">Data</label><input id="agData" type="date"></div>
        <div><label for="agHora">Hora</label><input id="agHora" type="time" value="09:00"></div>
      </div>
      <label for="agTitulo">Título</label>
      <input id="agTitulo" placeholder="Título da tarefa">
      <label for="agNota">Detalhes</label>
      <textarea id="agNota" rows="2"></textarea>
      <label style="display:flex;gap:8px;align-items:center;font-weight:600"><input type="checkbox" id="agAlarme" checked style="width:auto"> Avisar no horário</label>
      <label style="display:flex;gap:8px;align-items:center;font-weight:600"><input type="checkbox" id="agRep" style="width:auto"> Repetir todo mês (3 meses)</label>
      <button type="button" class="btn b-gold" style="margin-top:10px" onclick="addTarefa()">Salvar na agenda</button>
    </div>
    <div class="card">
      <div class="card-hd"><h3>Minha agenda</h3></div>
      <div style="display:flex;gap:6px;flex-wrap:wrap;margin-bottom:8px">
        <button type="button" class="mini-act" onclick="filtroAgenda='hoje';renderAgenda()">Hoje</button>
        <button type="button" class="mini-act" onclick="filtroAgenda='todas';renderAgenda()">Todas</button>
        <button type="button" class="mini-act" onclick="filtroAgenda='saude';renderAgenda()">Saúde</button>
        <button type="button" class="mini-act" onclick="filtroAgenda='mens';renderAgenda()">Ciclo</button>
        <button type="button" class="mini-act" onclick="filtroAgenda='vacina';renderAgenda()">Vacinas</button>
      </div>
      <div id="listaAgenda"></div>
    </div>
  </section>

  <section id="abaAlarme" style="display:none">
    <div class="card">
      <div class="card-hd"><h3>Alarmes</h3></div>
      <div class="grid-2">
        <div><label for="alHora">Hora</label><input id="alHora" type="time" value="08:00"></div>
        <div><label for="alRep">Repetir</label><select id="alRep"><option value="uma">Só uma vez</option><option value="dia">Todo dia</option><option value="segsex">Seg a Sex</option></select></div>
      </div>
      <label for="alNome">Rótulo</label>
      <input id="alNome" placeholder="Ex: Tomar vitamina">
      <label for="alTipo">Categoria</label>
      <select id="alTipo"><option>💊 Remédio</option><option>🩺 Médico</option><option>🌸 Menstruação</option><option>💼 Reunião</option><option>📚 Estudo</option><option>⏰ Outro</option></select>
      <div class="grid-2" style="margin-top:10px">
        <button type="button" class="btn b-gold" style="margin:0" onclick="addAlarme()">Criar alarme</button>
        <button type="button" class="btn b-cz" style="margin:0" onclick="testarSom()">Testar som</button>
      </div>
    </div>
    <div class="card"><div class="card-hd"><h3>Meus alarmes</h3></div><div id="listaAlarme"></div></div>
    <div class="card">
      <div class="card-hd"><h3>Ciclo menstrual</h3></div>
      <label for="cicData">1.º dia da última menstruação</label><input id="cicData" type="date">
      <label for="cicDias">Duração média do ciclo (dias)</label><input id="cicDias" type="number" value="28">
      <button type="button" class="btn b-rs" style="margin-top:10px" onclick="calcCiclo()">Calcular previsão</button>
      <div id="cicRes" style="font-size:13px;line-height:1.7;margin-top:8px"></div>
    </div>
  </section>

  <section id="abaSaude" style="display:none">
    <div class="card">
      <div class="card-hd"><h3>Vacinas</h3></div>
      <label for="vaQuem">Pessoa</label><input id="vaQuem" placeholder="Ex: Eu">
      <label for="vaNome">Vacina</label>
      <select id="vaNome"><option>Gripe - Influenza</option><option>COVID-19 - Reforço</option><option>Tétano</option><option>Hepatite B</option><option>Febre Amarela</option><option>HPV</option><option>Outras</option></select>
      <div class="grid-2">
        <div><label for="vaData">Data</label><input id="vaData" type="date"></div>
        <div><label for="vaDose">Dose</label><select id="vaDose"><option>1.ª Dose</option><option>2.ª Dose</option><option>Reforço</option><option>Anual</option></select></div>
      </div>
      <button type="button" class="btn b-rx" style="margin-top:10px" onclick="addVacina()">Salvar vacina</button>
      <div id="listaVacina"></div>
    </div>
    <div class="card">
      <div class="card-hd"><h3>Medicamentos</h3></div>
      <label for="remNome">Nome</label><input id="remNome" placeholder="Ex: Vitamina D">
      <label for="remHora">Horário diário</label><input id="remHora" type="time" value="08:00">
      <button type="button" class="btn b-vd" style="margin-top:10px" onclick="addRemedio()">Adicionar medicamento</button>
      <div id="listaRemedio"></div>
    </div>
    <div class="card">
      <div class="card-hd"><h3>Pressão arterial &amp; batimentos</h3></div>
      <div class="grid-2">
        <div><label for="prSis">Sistólica (mmHg)</label><input id="prSis" type="number" placeholder="120"></div>
        <div><label for="prDia">Diastólica (mmHg)</label><input id="prDia" type="number" placeholder="80"></div>
      </div>
      <label for="prBat">Frequência cardíaca (bpm)</label><input id="prBat" type="number" placeholder="72">
      <button type="button" class="btn b-vm" style="margin-top:10px" onclick="addPressao()">Registrar medição</button>
      <div id="prRes" style="font-size:13px;line-height:1.6;margin-top:8px"></div>
      <div id="listaPressao"></div>
    </div>
  </section>

  <section id="abaFerramentas" style="display:none">
    <div class="card">
      <div class="card-hd"><h3>Timer &amp; Foco</h3></div>
      <div style="font-size:38px;font-weight:900;text-align:center;font-variant-numeric:tabular-nums;margin:4px 0 10px" id="timerTxt">25:00</div>
      <div style="display:flex;gap:6px;justify-content:center;margin-bottom:10px">
        <button type="button" class="mini-act" onclick="setTimerMin(5)">5 min</button>
        <button type="button" class="mini-act" onclick="setTimerMin(15)">15 min</button>
        <button type="button" class="mini-act" onclick="setTimerMin(25)">25 min</button>
        <button type="button" class="mini-act" onclick="setTimerMin(45)">45 min</button>
      </div>
      <div class="grid-2">
        <button type="button" class="btn b-vd" style="margin:0" onclick="timerStart()">Iniciar timer</button>
        <button type="button" class="btn b-cz" style="margin:0" onclick="timerStop()">Pausar</button>
      </div>
    </div>
    <div class="card">
      <div class="card-hd"><h3>Cronómetro</h3></div>
      <div style="font-size:38px;font-weight:900;text-align:center;font-variant-numeric:tabular-nums;margin:4px 0 12px" id="cronoTxt">00:00:00</div>
      <div class="grid-2">
        <button type="button" class="btn b-vd" onclick="cronoStart()">Iniciar</button>
        <button type="button" class="btn b-am" onclick="cronoPausa()">Pausar</button>
        <button type="button" class="btn b-cz" onclick="cronoVolta()">Volta</button>
        <button type="button" class="btn b-vm" onclick="cronoZerar()">Zerar</button>
      </div>
      <div id="cronoVoltas" style="font-size:13px;font-variant-numeric:tabular-nums"></div>
    </div>
    <div class="card">
      <div class="card-hd"><h3>Bússola</h3></div>
      <div class="compass"><div id="agulha"></div></div>
      <p style="text-align:center;font-weight:700;font-size:13px;margin-bottom:8px" id="bussolaTxt">Aguardando sensor...</p>
      <button type="button" class="btn b-cz" onclick="ativarBussola()">Ativar bússola</button>
    </div>
    <div class="card">
      <div class="card-hd"><h3>IMC &amp; Estimativa calórica</h3></div>
      <label for="nuSexo">Sexo biológico</label>
      <select id="nuSexo"><option value="F">Feminino</option><option value="M">Masculino</option></select>
      <div class="grid-2" style="grid-template-columns:repeat(3,1fr)">
        <div><label for="nuIdade">Idade</label><input id="nuIdade" type="number" value="30"></div>
        <div><label for="nuPeso">Peso (kg)</label><input id="nuPeso" type="number" value="70"></div>
        <div><label for="nuAlt">Altura (cm)</label><input id="nuAlt" type="number" value="170"></div>
      </div>
      <label for="nuAtiv">Nível de atividade</label>
      <select id="nuAtiv">
        <option value="1.2">Sedentário</option>
        <option value="1.375" selected>Leve</option>
        <option value="1.55">Moderado</option>
        <option value="1.725">Intenso</option>
      </select>
      <label for="nuObj">Objetivo</label>
      <select id="nuObj"><option value="manter">Manter peso</option><option value="perder">Reduzir peso</option><option value="ganhar">Ganhar massa</option></select>
      <button type="button" class="btn b-gold" style="margin-top:10px" onclick="calcSaudeGeral()">Calcular</button>
      <div id="nuRes" style="font-size:13px;line-height:1.7;margin-top:8px"></div>
    </div>
  </section>

  <section id="abaDownloads" style="display:none">
    <div class="card">
      <div class="card-hd"><h3>Downloads &amp; Backup</h3></div>
      <button type="button" class="btn b-gold" onclick="baixarCodigoHTML()">⬇ Baixar index.html</button>
      <button type="button" class="btn b-az" onclick="baixarBackupJSON()">📄 Baixar Backup (.json)</button>
    </div>
  </section>

  <section id="abaConfig" style="display:none">
    <div class="card">
      <div class="card-hd"><h3>Preferências</h3></div>
      <label for="cfgNome">Seu nome</label><input id="cfgNome">
      <label for="cfgFrase">Mensagem do dia</label><input id="cfgFrase">
      <button type="button" class="btn b-gold" style="margin-top:10px" onclick="salvarCfg()">Salvar preferências</button>
    </div>
    <div class="card">
      <div class="card-hd"><h3>Dados locais</h3></div>
      <div id="estatMes" style="font-size:13px;line-height:1.7;margin-bottom:12px"></div>
      <button type="button" class="btn b-vm" onclick="limparTudo()">Apagar todos os dados locais</button>
    </div>
  </section>
</main>

<div class="modal-backdrop" id="menuModal" onclick="if(event.target===this)fecharMenu()">
  <div class="menu-sheet">
    <div class="card-hd" style="margin-bottom:4px">
      <h3>Central de Funções</h3>
      <button type="button" class="mini-act" onclick="fecharMenu()">✕ Fechar</button>
    </div>
    <div class="sheet-sec">Navegação</div>
    <div class="sheet-grid">
      <button type="button" class="sheet-tile active" id="nav-relogio" onclick="navMenu('relogio')"><span>🕒</span>Relógio</button>
      <button type="button" class="sheet-tile" id="nav-bolsa" onclick="navMenu('bolsa')"><span>📈</span>Bolsa</button>
      <button type="button" class="sheet-tile" id="nav-rotina" onclick="navMenu('rotina')"><span>✅</span>Rotina</button>
      <button type="button" class="sheet-tile" id="nav-agenda" onclick="navMenu('agenda')"><span>📅</span>Agenda</button>
      <button type="button" class="sheet-tile" id="nav-alarme" onclick="navMenu('alarme')"><span>⏰</span>Alarmes</button>
      <button type="button" class="sheet-tile" id="nav-saude" onclick="navMenu('saude')"><span>🩺</span>Saúde</button>
      <button type="button" class="sheet-tile" id="nav-ferramentas" onclick="navMenu('ferramentas')"><span>⏱️</span>Tools</button>
      <button type="button" class="sheet-tile" id="nav-downloads" onclick="navMenu('downloads')"><span>⬇</span>Downloads</button>
      <button type="button" class="sheet-tile" id="nav-config" onclick="navMenu('config')"><span>⚙️</span>Ajustes</button>
    </div>
    <div class="sheet-sec">Atalhos rápidos</div>
    <div class="sheet-grid">
      <button type="button" class="sheet-tile" onclick="fecharMenu();abrirVitrine()"><span>🖥️</span>Vitrine</button>
      <button type="button" class="sheet-tile" onclick="fecharMenu();baixarCodigoHTML()"><span>💾</span>Baixar HTML</button>
      <button type="button" class="sheet-tile" onclick="fecharMenu();rapido('Médico')"><span>🩺</span>Consulta</button>
      <button type="button" class="sheet-tile" onclick="fecharMenu();rapido('Menstruação')"><span>🌸</span>Ciclo</button>
      <button type="button" class="sheet-tile" onclick="fecharMenu();rapido('Vacina')"><span>💉</span>Vacina</button>
      <button type="button" class="sheet-tile" onclick="fecharMenu();rapido('Reunião')"><span>💼</span>Reunião</button>
    </div>
  </div>
</div>

<div class="vitrine" id="vitrine">
  <div style="font-size:12px;letter-spacing:2.5px;color:#C9A227;font-weight:800;text-transform:uppercase" id="vitTitulo">A&amp;C • VITRINE</div>
  <div id="vitPalco" style="margin:18px 0;transform:scale(1.06)"></div>
  <div style="font-size:48px;font-weight:900;font-variant-numeric:tabular-nums" id="vitHora">00:00:00</div>
  <div style="letter-spacing:1.5px;color:#94A3B8;font-size:12px;text-transform:uppercase;margin-top:4px" id="vitData"></div>
  <div style="margin-top:14px;background:#FFFBEB;color:#0F172A;padding:10px 16px;border-radius:12px;font-weight:800;font-size:13px;text-align:center;max-width:360px" id="vitProx">Próximo: Nenhum compromisso</div>
  <button type="button" onclick="fecharVitrine()" style="margin-top:18px;background:#fff;color:#0F172A;border:none;padding:11px 18px;border-radius:999px;font-weight:800;cursor:pointer">Fechar vitrine</button>
</div>

<div id="modalAlarme" style="display:none;position:fixed;inset:0;background:rgba(0,0,0,.85);z-index:99;align-items:center;justify-content:center">
  <div style="background:#fff;color:#0F172A;border-radius:20px;padding:22px;text-align:center;max-width:320px;margin:16px">
    <div style="font-size:46px">⏰</div>
    <h2 id="alarmeTitulo" style="margin-top:6px">ALARME</h2>
    <p id="alarmeSub" style="color:#64748B;margin:8px 0 14px;font-size:13px"></p>
    <button type="button" class="btn b-vd" onclick="pararAlarme()">Entendi / Parar</button>
    <button type="button" class="btn b-cz" onclick="soneca()">Soneca (5 min)</button>
  </div>
</div>

<script>
(function(){
  var MODELOS = [
    {id:'a-diver', tipo:'analog', cat:'ANALÓGICO • DIVER', nome:'Azul Abissal', tag:'CALIBRE 05', bezel:'200M • DIVER'},
    {id:'a-field', tipo:'analog', cat:'ANALÓGICO • FIELD', nome:'Campo Tático', tag:'MIL-SPEC', bezel:'24H • FIELD'},
    {id:'a-pilot', tipo:'analog', cat:'ANALÓGICO • PILOT', nome:'Aviador Clássico', tag:'FLIGHT DIAL', bezel:'HIGH CONTRAST'},
    {id:'a-racing', tipo:'analog', cat:'ANALÓGICO • RACING', nome:'Crono Pista', tag:'TACHYMETER', bezel:'RACING EDITION'},
    {id:'a-dress', tipo:'analog', cat:'ANALÓGICO • DRESS', nome:'Noir & Ouro', tag:'DRESS LINE', bezel:'SAPPHIRE • 50M'},
    {id:'a-gmt', tipo:'analog', cat:'ANALÓGICO • GMT', nome:'GMT Meridiano', tag:'DUAL ZONE', bezel:'24H • GMT'},
    {id:'d-xwatch', tipo:'digital', cat:'DIGITAL • LCD ESPORTE', nome:'XW Verde Oliva', brand:'A&C X-SERIES', flags:'ALM • CHM • 100M'},
    {id:'d-sport', tipo:'digital', cat:'DIGITAL • LCD CRONO', nome:'XW Âmbar Sport', brand:'A&C CHRONO', flags:'1/100S • WR 100M'},
    {id:'d-aqua', tipo:'digital', cat:'DIGITAL • LED NOTURNO', nome:'Aqua Pulse', brand:'A&C PULSE', flags:'WATER RESIST • LED'},
    {id:'d-retro', tipo:'digital', cat:'DIGITAL • AÇO RETRÔ', nome:'Silver Chrono 80s', brand:'A&C ALARM CHRONO', flags:'LITHIUM • WR'}
  ];

  function hojeLocalStr(d){
    var dt = d || new Date();
    return dt.getFullYear() + '-' + String(dt.getMonth()+1).padStart(2,'0') + '-' + String(dt.getDate()).padStart(2,'0');
  }

  var DB = {};
  function save(){ localStorage.setItem('ac_v9', JSON.stringify(DB)); }
  function load(){
    try{ DB = JSON.parse(localStorage.getItem('ac_v9') || '{}'); }catch(e){ DB = {}; }
    if(!Array.isArray(DB.alarmes)) DB.alarmes = [];
    if(!Array.isArray(DB.tarefas)) DB.tarefas = [];
    if(!Array.isArray(DB.vacinas)) DB.vacinas = [];
    if(!Array.isArray(DB.remedios)) DB.remedios = [];
    if(!Array.isArray(DB.pressao)) DB.pressao = [];
    if(!Array.isArray(DB.gastos)) DB.gastos = [];
    if(!Array.isArray(DB.notas)) DB.notas = [];
    if(!Array.isArray(DB.habitos)) DB.habitos = [
      {txt:'Tomar vitaminas', feito:false},
      {txt:'Alongar 15 min', feito:false},
      {txt:'Rever compromissos', feito:false}
    ];
    if(!DB.cfg || typeof DB.cfg !== 'object') DB.cfg = {nome:'', frase:'Hoje vai ser um dia organizado!'};
    if(typeof DB.modeloIdx !== 'number' || DB.modeloIdx < 0 || DB.modeloIdx >= MODELOS.length) DB.modeloIdx = 0;
    if(typeof DB.agua !== 'number') DB.agua = 0;
    var hoje = hojeLocalStr();
    if(DB.ultimoDia !== hoje){
      DB.ultimoDia = hoje; DB.agua = 0;
      DB.habitos.forEach(function(h){ h.feito = false; });
      save();
    }
  }
  function esc(s){ return String(s||'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;'); }
  function fmtData(d){ if(!d) return ''; var p = d.split('-'); return p.length===3 ? (p[2]+'/'+p[1]+'/'+p[0]) : d; }

  window.baixarCodigoHTML = function(){
    var blob = new Blob(['<!DOCTYPE html>\n' + document.documentElement.outerHTML], {type:'text/html;charset=utf-8'});
    var url = URL.createObjectURL(blob);
    var a = document.createElement('a'); a.href = url; a.download = 'index.html';
    document.body.appendChild(a); a.click(); document.body.removeChild(a);
    setTimeout(function(){ URL.revokeObjectURL(url); }, 1000);
  };
  window.baixarBackupJSON = function(){
    var blob = new Blob([JSON.stringify(DB, null, 2)], {type:'application/json;charset=utf-8'});
    var url = URL.createObjectURL(blob);
    var a = document.createElement('a'); a.href = url; a.download = 'ac-backup-' + hojeLocalStr() + '.json';
    document.body.appendChild(a); a.click(); document.body.removeChild(a);
    setTimeout(function(){ URL.revokeObjectURL(url); }, 1000);
  };

  window.abrirMenu = function(){ document.getElementById('menuModal').classList.add('open'); };
  window.fecharMenu = function(){ document.getElementById('menuModal').classList.remove('open'); };
  window.navMenu = function(a){ fecharMenu(); mostrarAba(a); };

  var LABELS_ABA = {relogio:'Relógio',bolsa:'Bolsa',rotina:'Rotina',agenda:'Agenda',alarme:'Alarmes',saude:'Saúde',ferramentas:'Ferramentas',downloads:'Downloads',config:'Ajustes'};
  window.mostrarAba = function(a){
    ['relogio','bolsa','rotina','agenda','alarme','saude','ferramentas','downloads','config'].forEach(function(x){
      var el = document.getElementById('aba' + x.charAt(0).toUpperCase() + x.slice(1));
      if(el) el.style.display = (x === a) ? 'block' : 'none';
      var tile = document.getElementById('nav-' + x);
      if(tile) tile.classList.toggle('active', x === a);
    });
    document.getElementById('subviewBar').style.display = (a === 'relogio') ? 'none' : 'flex';
    document.getElementById('subviewLabel').textContent = LABELS_ABA[a] || '';
    if(a === 'bolsa'){ renderBolsaUI(); drawCandles(); }
    if(a === 'rotina'){ renderGastos(); renderNotas(); }
    if(a === 'agenda'){ renderAgenda(); renderCalendario(); }
    if(a === 'alarme') renderAlarmes();
    if(a === 'saude'){ renderVacinas(); renderRemedios(); renderPressao(); }
    if(a === 'config') renderCfg();
    window.scrollTo(0, 0);
  };

  function aplicarModelo(){
    var m = MODELOS[DB.modeloIdx] || MODELOS[0];
    document.getElementById('modeloCat').textContent = m.cat;
    document.getElementById('modeloNome').textContent = m.nome;
    document.getElementById('modeloIdx').textContent = (DB.modeloIdx + 1) + ' de ' + MODELOS.length;
    var clockEl = document.getElementById('clockEl'), lcdEl = document.getElementById('lcdEl');
    if(m.tipo === 'analog'){
      clockEl.style.display = 'block'; clockEl.className = 'clock ' + m.id; lcdEl.classList.remove('active');
      document.getElementById('analogSubTag').textContent = m.tag;
      document.getElementById('bezelTag').textContent = m.bezel;
    } else {
      clockEl.style.display = 'none'; lcdEl.className = 'lcd-box active ' + m.id;
      document.getElementById('lcdBrand').textContent = m.brand;
      document.getElementById('lcdFlags').textContent = m.flags;
    }
    save();
  }
  window.passoModelo = function(delta){ DB.modeloIdx = (DB.modeloIdx + delta + MODELOS.length) % MODELOS.length; aplicarModelo(); };

  window.toggleTema = function(){
    document.body.classList.toggle('dark');
    var dark = document.body.classList.contains('dark');
    document.getElementById('btnTema').textContent = dark ? '☀️' : '🌙';
    localStorage.setItem('ac_tema', dark ? 'dark' : 'light');
  };
  if(localStorage.getItem('ac_tema') === 'dark'){ document.body.classList.add('dark'); document.getElementById('btnTema').textContent = '☀️'; }

  function renderHabitos(){
    var d = document.getElementById('listaHabitos');
    var feitos = DB.habitos.filter(function(h){ return h.feito; }).length;
    var pct = DB.habitos.length ? Math.round((feitos / DB.habitos.length) * 100) : 0;
    document.getElementById('rotinaPct').textContent = pct + '% concluído';
    document.getElementById('rotinaBar').style.width = pct + '%';
    d.innerHTML = DB.habitos.map(function(h,i){
      return '<div class="habit-row ' + (h.feito?'done':'') + '" onclick="toggleHabito(' + i + ')">' +
        '<div class="habit-box">' + (h.feito?'✓':'') + '</div><div class="habit-txt">' + esc(h.txt) + '</div>' +
        '<button type="button" class="mini-act" style="padding:4px 8px" onclick="event.stopPropagation();delHabito(' + i + ')">✕</button></div>';
    }).join('');
  }
  window.toggleHabito = function(i){ DB.habitos[i].feito = !DB.habitos[i].feito; save(); renderHabitos(); };
  window.addHabito = function(){ var inp = document.getElementById('novoHabitoTxt'); if(!inp.value.trim()) return; DB.habitos.push({txt:inp.value.trim(),feito:false}); inp.value=''; save(); renderHabitos(); };
  window.delHabito = function(i){ DB.habitos.splice(i,1); save(); renderHabitos(); };

  window.addGasto = function(){
    var desc = document.getElementById('gastoDesc').value.trim(), val = parseFloat(document.getElementById('gastoValor').value);
    if(!desc || isNaN(val) || val <= 0) return;
    DB.gastos.unshift({desc:desc, val:val, data:hojeLocalStr()});
    document.getElementById('gastoDesc').value=''; document.getElementById('gastoValor').value='';
    save(); renderGastos();
  };
  function renderGastos(){
    var hoje = hojeLocalStr();
    var tot = DB.gastos.filter(function(g){ return g.data===hoje; }).reduce(function(a,b){ return a+b.val; }, 0);
    document.getElementById('gastoTotalHoje').textContent = 'Hoje: R$ ' + tot.toFixed(2).replace('.',',');
    document.getElementById('listaGastos').innerHTML = DB.gastos.slice(0,15).map(function(g,i){
      return '<div class="item"><div class="inf"><b>' + esc(g.desc) + '</b><br><small style="color:var(--mut)">' + fmtData(g.data) + '</small></div>' +
        '<b style="margin-right:8px">R$ ' + g.val.toFixed(2).replace('.',',') + '</b>' +
        '<button type="button" class="mini-act" onclick="delGasto(' + i + ')">✕</button></div>';
    }).join('');
  }
  window.delGasto = function(i){ DB.gastos.splice(i,1); save(); renderGastos(); };

  window.addNotaRapida = function(){ var inp = document.getElementById('notaRapidaTxt'); if(!inp.value.trim()) return; DB.notas.unshift({txt:inp.value.trim(),data:hojeLocalStr()}); inp.value=''; save(); renderNotas(); };
  function renderNotas(){
    document.getElementById('listaNotas').innerHTML = DB.notas.map(function(n,i){
      return '<div class="item"><div class="inf">' + esc(n.txt) + '</div><button type="button" class="mini-act" onclick="delNota(' + i + ')">✕</button></div>';
    }).join('');
  }
  window.delNota = function(i){ DB.notas.splice(i,1); save(); renderNotas(); };

  var ATIVOS = {
    IBOV:{nome:'IBOVESPA',unidade:'pts',base:128450,dec:0,step:140},
    PETR4:{nome:'PETR4',unidade:'R$',base:38.42,dec:2,step:0.08},
    VALE3:{nome:'VALE3',unidade:'R$',base:59.80,dec:2,step:0.12},
    USDBRL:{nome:'USD/BRL',unidade:'R$',base:5.82,dec:4,step:0.012},
    EURUSD:{nome:'EUR/USD',unidade:'$',base:1.0840,dec:4,step:0.0015},
    BTCUSD:{nome:'BTC/USD',unidade:'$',base:94250,dec:0,step:220}
  };
  var ativoAtual = 'IBOV', velasPorAtivo = {};
  Object.keys(ATIVOS).forEach(function(k){
    var cfg = ATIVOS[k], arr = [], cur = cfg.base;
    for(var i=0;i<36;i++){
      var o = cur, c = Math.max(0.01, o + (Math.random()-0.48)*cfg.step*2);
      arr.push({o:o, c:c, h:Math.max(o,c)+Math.random()*cfg.step, l:Math.min(o,c)-Math.random()*cfg.step});
      cur = c;
    }
    velasPorAtivo[k] = arr;
  });

  function fmtPreco(val, key){
    var cfg = ATIVOS[key];
    var s = Number(val).toLocaleString('pt-PT',{minimumFractionDigits:cfg.dec,maximumFractionDigits:cfg.dec});
    return cfg.unidade==='R$' ? 'R$ '+s : cfg.unidade==='$' ? '$ '+s : s+' pts';
  }
  window.mudarAtivo = function(k){ ativoAtual = k; renderBolsaUI(); drawCandles(); };
  function renderBolsaUI(){
    var cfg = ATIVOS[ativoAtual], list = velasPorAtivo[ativoAtual];
    var cur = list[list.length-1].c, pct = ((cur - list[0].o)/list[0].o)*100;
    document.getElementById('selAtivo').value = ativoAtual;
    document.getElementById('mktAtivoSub').textContent = cfg.nome + ' • CANDLESTICK';
    document.getElementById('mktPreco').textContent = fmtPreco(cur, ativoAtual);
    var chg = document.getElementById('mktVar');
    chg.textContent = (pct>=0?'+':'') + pct.toFixed(2).replace('.',',') + '%';
    chg.className = 'mkt-chg ' + (pct>=0?'mkt-up':'mkt-dn');
    document.getElementById('mktTabelaBody').innerHTML = Object.keys(ATIVOS).map(function(k){
      var cList = velasPorAtivo[k], cVal = cList[cList.length-1].c, cPct = ((cVal-cList[0].o)/cList[0].o)*100;
      return '<tr class="mkt-ticker-row" onclick="mudarAtivo(\'' + k + '\')"><td><b>' + ATIVOS[k].nome + '</b></td><td>' + fmtPreco(cVal,k) + '</td>' +
        '<td style="font-weight:800;color:' + (cPct>=0?'#22C55E':'#EF4444') + '">' + (cPct>=0?'+':'') + cPct.toFixed(2).replace('.',',') + '%</td></tr>';
    }).join('');
  }
  function drawCandles(){
    var canvas = document.getElementById('candleCanvas'); if(!canvas) return;
    var ctx = canvas.getContext('2d'), w = canvas.width, h = canvas.height;
    ctx.clearRect(0,0,w,h);
    ctx.strokeStyle='#162238'; ctx.lineWidth=1;
    for(var g=1;g<5;g++){ var gy=Math.round((h/5)*g); ctx.beginPath(); ctx.moveTo(0,gy); ctx.lineTo(w-64,gy); ctx.stroke(); }
    var list = velasPorAtivo[ativoAtual], minP=Infinity, maxP=-Infinity;
    list.forEach(function(v){ if(v.l<minP) minP=v.l; if(v.h>maxP) maxP=v.h; });
    if(maxP===minP) maxP+=1;
    var padTop=14, chartH=h-padTop-16, chartW=w-68, stepX=chartW/list.length, bodyW=Math.max(4,Math.floor(stepX*0.62));
    function yPos(p){ return padTop + ((maxP-p)/(maxP-minP))*chartH; }
    list.forEach(function(v,idx){
      var cx=Math.floor(idx*stepX+stepX/2), up=v.c>=v.o, col=up?'#22C55E':'#EF4444';
      ctx.strokeStyle=col; ctx.lineWidth=1.4; ctx.beginPath(); ctx.moveTo(cx,yPos(v.h)); ctx.lineTo(cx,yPos(v.l)); ctx.stroke();
      var yO=yPos(v.o), yC=yPos(v.c);
      ctx.fillStyle=col; ctx.fillRect(cx-Math.floor(bodyW/2), Math.min(yO,yC), bodyW, Math.max(2,Math.abs(yC-yO)));
    });
  }
  setInterval(function(){
    Object.keys(ATIVOS).forEach(function(k){
      var cfg=ATIVOS[k], list=velasPorAtivo[k], last=list[list.length-1];
      last.c = Math.max(0.01, last.c + (Math.random()-0.49)*cfg.step);
      last.h = Math.max(last.h, last.c); last.l = Math.min(last.l, last.c);
    });
    if(document.getElementById('abaBolsa').style.display !== 'none'){ renderBolsaUI(); drawCandles(); }
  }, 2000);
  window.sincronizarCotacao = function(){
    fetch('https://economia.awesomeapi.com.br/json/last/USD-BRL,EUR-USD,BTC-USD')
      .then(function(r){ return r.json(); })
      .then(function(data){
        ['USDBRL','EURUSD','BTCUSD'].forEach(function(k){
          var apiKey = k.slice(0,3)+'-'+k.slice(3);
          if(data[apiKey] && data[apiKey].bid){ var v=parseFloat(data[apiKey].bid), arr=velasPorAtivo[k]; arr[arr.length-1].c=v; }
        });
        renderBolsaUI(); drawCandles();
      }).catch(function(){ renderBolsaUI(); drawCandles(); });
  };

  var DIAS_SEM = ['DOMINGO','SEGUNDA-FEIRA','TERÇA-FEIRA','QUARTA-FEIRA','QUINTA-FEIRA','SEXTA-FEIRA','SÁBADO'];
  var MESES_PT = ['JANEIRO','FEVEREIRO','MARÇO','ABRIL','MAIO','JUNHO','JULHO','AGOSTO','SETEMBRO','OUTUBRO','NOVEMBRO','DEZEMBRO'];
  function fmtFuso(tz){ try{ return new Date().toLocaleTimeString('pt-PT',{timeZone:tz,hour:'2-digit',minute:'2-digit'}); }catch(e){ return '--:--'; } }

  function tick(){
    var n = new Date(), h = n.getHours(), m = n.getMinutes(), s = n.getSeconds();
    var rotH = 'rotate(' + ((h%12)*30 + m*0.5) + 'deg)';
    var rotM = 'rotate(' + (m*6 + s*0.1) + 'deg)';
    var rotS = 'rotate(' + (s*6) + 'deg)';

    document.getElementById('hH').style.transform = rotH;
    document.getElementById('hM').style.transform = rotM;
    document.getElementById('hS').style.transform = rotS;

    var ap = h>=12?'PM':'AM', hh12 = h%12||12;
    var txt12 = String(hh12).padStart(2,'0')+':'+String(m).padStart(2,'0')+':'+String(s).padStart(2,'0');
    var txt24 = String(h).padStart(2,'0')+':'+String(m).padStart(2,'0')+':'+String(s).padStart(2,'0');
    var hm24 = String(h).padStart(2,'0')+':'+String(m).padStart(2,'0');
    var secStr = String(s).padStart(2,'0');

    document.getElementById('lcdHora').textContent = hm24;
    document.getElementById('lcdAmpm').textContent = ap;
    document.getElementById('lcdSec').textContent = 'SEG ' + secStr;
    document.getElementById('lcdDate').textContent = String(n.getDate()).padStart(2,'0')+'/'+String(n.getMonth()+1).padStart(2,'0');
    document.querySelectorAll('#lcdDays span').forEach(function(sp,idx){ sp.classList.toggle('on', idx===n.getDay()); });

    document.getElementById('digSubLinha').textContent = txt24 + ' • ' + txt12 + ' ' + ap;
    document.getElementById('vitHora').textContent = txt24;
    var dtStr = DIAS_SEM[n.getDay()] + ', ' + n.getDate() + ' DE ' + MESES_PT[n.getMonth()] + ' DE ' + n.getFullYear();
    document.getElementById('digData').textContent = dtStr;
    document.getElementById('vitData').textContent = dtStr;

    document.getElementById('subDia').innerHTML = DIAS_SEM[n.getDay()].slice(0,3) + '<br>' + String(n.getDate()).padStart(2,'0');
    document.getElementById('subAmpm').textContent = ap;
    document.getElementById('subSeg').innerHTML = 'SEG<br>' + secStr;
    document.getElementById('subData').innerHTML = String(n.getDate()).padStart(2,'0') + '<br>' + MESES_PT[n.getMonth()].slice(0,3);

    if(document.getElementById('vitrine').classList.contains('ab')){
      var vp = document.getElementById('vitPalco');
      if(vp.querySelector('.h')) vp.querySelector('.h').style.transform = rotH;
      if(vp.querySelector('.m')) vp.querySelector('.m').style.transform = rotM;
      if(vp.querySelector('.s')) vp.querySelector('.s').style.transform = rotS;
      if(vp.querySelector('.lcd-time')) vp.querySelector('.lcd-time').textContent = hm24;
      if(vp.querySelector('#lcdSec')) vp.querySelector('#lcdSec').textContent = 'SEG ' + secStr;
    }

    document.getElementById('tzLisboa').textContent = fmtFuso('Europe/Lisbon');
    document.getElementById('tzNy').textContent = fmtFuso('America/New_York');
    document.getElementById('tzTokyo').textContent = fmtFuso('Asia/Tokyo');

    var saud = h<12?'Bom dia!':h<18?'Boa tarde!':'Boa noite!';
    document.getElementById('fraseDia').textContent = (DB.cfg.nome ? DB.cfg.nome+', '+saud.toLowerCase() : saud) + ' ' + (DB.cfg.frase||'');

    var hojeStr = hojeLocalStr(n);
    DB.alarmes.forEach(function(a){
      if(a.ativo && a.hora===hm24 && a.ultimo!==hojeStr+'-'+hm24){
        if(a.rep==='segsex' && (n.getDay()===0||n.getDay()===6)) return;
        a.ultimo = hojeStr+'-'+hm24;
        if(a.rep==='uma') a.ativo = false;
        save(); dispararAlarme(a.nome, 'Alarme das '+a.hora); renderAlarmes();
      }
    });
    DB.tarefas.forEach(function(t){
      if(!t.feita && t.data===hojeStr && t.hora===hm24 && !t.avisado && t.alarme){
        t.avisado = true; save(); dispararAlarme(t.titulo, 'Compromisso das '+t.hora); renderAgenda();
      }
    });

    renderResumoHoje(); renderAgua();
    var prox = DB.tarefas.filter(function(t){ return !t.feita && t.data>=hojeStr; }).sort(function(a,b){ return (a.data+a.hora).localeCompare(b.data+b.hora); })[0];
    document.getElementById('vitProx').textContent = prox ? ('Próximo: '+prox.titulo+' • '+fmtData(prox.data)+' às '+prox.hora) : 'Próximo: Nenhum compromisso';
  }

  window.beberAgua = function(){ if(DB.agua<8) DB.agua++; save(); renderAgua(); };
  window.zerarAgua = function(){ DB.agua=0; save(); renderAgua(); };
  function renderAgua(){
    document.getElementById('aguaNum').textContent = DB.agua;
    document.getElementById('aguaDots').textContent = '💧'.repeat(DB.agua) + '⚪'.repeat(8-DB.agua);
  }

  var ICONES = {Médico:'🩺',Remédio:'💊',Menstruação:'🌸',Vacina:'💉',Reunião:'💼',Pessoal:'⭐',Estudo:'📚',Outro:'📝'};
  function renderResumoHoje(){
    var hoje = hojeLocalStr();
    var lista = DB.tarefas.filter(function(t){ return !t.feita && t.data>=hoje; }).sort(function(a,b){ return (a.data+a.hora).localeCompare(b.data+b.hora); }).slice(0,4);
    document.getElementById('resumoHoje').innerHTML = lista.length ? lista.map(function(t){
      return '<div class="item"><div class="inf">' + (ICONES[t.tipo]||'📝') + ' <b>' + esc(t.titulo) + '</b><br><small style="color:var(--mut)">' + (t.data===hoje?'Hoje':fmtData(t.data)) + ' às ' + esc(t.hora) + '</small></div></div>';
    }).join('') : '<p style="font-size:13px;color:var(--mut)">Nenhum compromisso pendente.</p>';
  }

  var filtroAgenda = 'todas', mesAtual = new Date(); mesAtual.setDate(1);
  window.rapido = function(tipo){ document.getElementById('agTipo').value=tipo; document.getElementById('agData').value=hojeLocalStr(); mostrarAba('agenda'); };
  window.ajustarTipo = function(){ var t=document.getElementById('agTipo').value; if(t==='Menstruação') document.getElementById('agTitulo').value='Menstruação - Dia 1'; };
  window.mudarMes = function(d){ mesAtual.setMonth(mesAtual.getMonth()+d); renderCalendario(); };
  function renderCalendario(){
    var meses=['Janeiro','Fevereiro','Março','Abril','Maio','Junho','Julho','Agosto','Setembro','Outubro','Novembro','Dezembro'];
    document.getElementById('tituloMes').textContent = meses[mesAtual.getMonth()]+' '+mesAtual.getFullYear();
    var ano=mesAtual.getFullYear(), mes=mesAtual.getMonth(), pri=new Date(ano,mes,1).getDay(), dias=new Date(ano,mes+1,0).getDate(), hoje=new Date(), html='';
    for(var i=0;i<pri;i++) html+='<div></div>';
    for(var d=1;d<=dias;d++){
      var ds=ano+'-'+String(mes+1).padStart(2,'0')+'-'+String(d).padStart(2,'0');
      var tem=DB.tarefas.some(function(t){return t.data===ds;});
      var ehHoje=hoje.getFullYear()===ano && hoje.getMonth()===mes && hoje.getDate()===d;
      html+='<div class="calDia '+(ehHoje?'hoje':'')+' '+(tem?'tem':'')+'" onclick="verDia(\''+ds+'\')"><b>'+d+'</b></div>';
    }
    document.getElementById('calGrid').innerHTML = html;
  }
  window.verDia = function(ds){ document.getElementById('agData').value=ds; filtroAgenda='todas'; renderAgenda(); };
  window.addTarefa = function(){
    var tipo=document.getElementById('agTipo').value, data=document.getElementById('agData').value, hora=document.getElementById('agHora').value||'09:00', tit=document.getElementById('agTitulo').value.trim(), nota=document.getElementById('agNota').value.trim(), al=document.getElementById('agAlarme').checked;
    if(!data||!tit) return;
    DB.tarefas.push({tipo:tipo,data:data,hora:hora,titulo:tit,nota:nota,alarme:al,feita:false,avisado:false});
    document.getElementById('agTitulo').value=''; document.getElementById('agNota').value='';
    save(); renderAgenda(); renderCalendario(); renderResumoHoje();
  };
  function renderAgenda(){
    var hoje=hojeLocalStr(), lista=DB.tarefas.slice().sort(function(a,b){return (a.data+a.hora).localeCompare(b.data+b.hora);});
    if(filtroAgenda==='hoje') lista=lista.filter(function(t){return t.data===hoje;});
    if(filtroAgenda==='saude') lista=lista.filter(function(t){return t.tipo==='Médico'||t.tipo==='Remédio';});
    if(filtroAgenda==='mens') lista=lista.filter(function(t){return t.tipo==='Menstruação';});
    if(filtroAgenda==='vacina') lista=lista.filter(function(t){return t.tipo==='Vacina';});
    document.getElementById('listaAgenda').innerHTML = lista.length ? lista.map(function(t){
      var idx=DB.tarefas.indexOf(t);
      return '<div class="item"><div class="inf"><b>'+esc(t.titulo)+'</b><br><small style="color:var(--mut)">'+esc(t.tipo)+' • '+fmtData(t.data)+' às '+esc(t.hora)+'</small></div>'+
        '<button type="button" class="mini-act" onclick="concluirTarefa('+idx+')">✓</button>'+
        '<button type="button" class="mini-act" onclick="delTarefa('+idx+')">✕</button></div>';
    }).join('') : '<p style="font-size:13px;color:var(--mut)">Sem tarefas.</p>';
  }
  window.concluirTarefa = function(i){ DB.tarefas[i].feita=!DB.tarefas[i].feita; save(); renderAgenda(); renderResumoHoje(); };
  window.delTarefa = function(i){ DB.tarefas.splice(i,1); save(); renderAgenda(); renderCalendario(); renderResumoHoje(); };

  var audioCtx=null, oscInt=null, sonecaT=null;
  window.testarSom = function(){ tocarSom(); setTimeout(pararSom, 1500); };
  function tocarSom(){
    try{ pararSom(); var Ctx=window.AudioContext||window.webkitAudioContext; audioCtx=new Ctx(); var o=audioCtx.createOscillator(); o.connect(audioCtx.destination); o.frequency.value=880; o.start(); oscInt=setInterval(function(){ o.frequency.value=(o.frequency.value===880)?660:880; },350); }catch(e){}
  }
  function pararSom(){ if(oscInt){ clearInterval(oscInt); oscInt=null; } if(audioCtx){ try{ audioCtx.close(); }catch(e){} audioCtx=null; } }
  function dispararAlarme(t,s){ document.getElementById('alarmeTitulo').textContent=t; document.getElementById('alarmeSub').textContent=s; document.getElementById('modalAlarme').style.display='flex'; tocarSom(); }
  window.pararAlarme = function(){ pararSom(); document.getElementById('modalAlarme').style.display='none'; };
  window.soneca = function(){ pararSom(); document.getElementById('modalAlarme').style.display='none'; if(sonecaT) clearTimeout(sonecaT); sonecaT=setTimeout(function(){ dispararAlarme('Soneca','Lembrete adiado.'); },300000); };
  window.addAlarme = function(){ var h=document.getElementById('alHora').value, n=document.getElementById('alNome').value.trim()||'Alarme', r=document.getElementById('alRep').value; if(!h) return; DB.alarmes.push({hora:h,nome:n,rep:r,ativo:true,ultimo:''}); document.getElementById('alNome').value=''; save(); renderAlarmes(); };
  function renderAlarmes(){
    document.getElementById('listaAlarme').innerHTML = DB.alarmes.map(function(a,i){
      return '<div class="item"><div class="inf"><b>'+esc(a.nome)+'</b> • '+esc(a.hora)+' <span class="badge '+(a.ativo?'bg-vd':'bg-am')+'">'+(a.ativo?'ATIVO':'PAUSA')+'</span></div>'+
        '<button type="button" class="mini-act" onclick="toggleAlarme('+i+')">⏯</button>'+
        '<button type="button" class="mini-act" onclick="delAlarme('+i+')">✕</button></div>';
    }).join('');
  }
  window.toggleAlarme = function(i){ DB.alarmes[i].ativo=!DB.alarmes[i].ativo; save(); renderAlarmes(); };
  window.delAlarme = function(i){ DB.alarmes.splice(i,1); save(); renderAlarmes(); };

  window.calcCiclo = function(){
    var d=document.getElementById('cicData').value, dias=parseInt(document.getElementById('cicDias').value,10)||28; if(!d) return;
    var p=d.split('-').map(Number), prox=new Date(p[0],p[1]-1,p[2]+dias), ov=new Date(p[0],p[1]-1,p[2]+dias-14);
    document.getElementById('cicRes').innerHTML = '<b>Próxima:</b> '+fmtData(hojeLocalStr(prox))+'<br><b>Ovulação:</b> '+fmtData(hojeLocalStr(ov));
  };
  window.addVacina = function(){ var q=document.getElementById('vaQuem').value.trim()||'Eu', n=document.getElementById('vaNome').value, d=document.getElementById('vaData').value, ds=document.getElementById('vaDose').value; if(!d) return; DB.vacinas.push({quem:q,nome:n,data:d,dose:ds}); save(); renderVacinas(); };
  function renderVacinas(){ document.getElementById('listaVacina').innerHTML = DB.vacinas.map(function(v,i){ return '<div class="item"><div class="inf"><b>'+esc(v.nome)+'</b> — '+esc(v.quem)+' ('+fmtData(v.data)+')</div><button type="button" class="mini-act" onclick="delVacina('+i+')">✕</button></div>'; }).join(''); }
  window.delVacina = function(i){ DB.vacinas.splice(i,1); save(); renderVacinas(); };
  window.addRemedio = function(){ var n=document.getElementById('remNome').value.trim(), h=document.getElementById('remHora').value; if(!n||!h) return; DB.remedios.push({nome:n,hora:h}); DB.alarmes.push({hora:h,nome:'Tomar '+n,rep:'dia',ativo:true,ultimo:''}); document.getElementById('remNome').value=''; save(); renderRemedios(); renderAlarmes(); };
  function renderRemedios(){ document.getElementById('listaRemedio').innerHTML = DB.remedios.map(function(r,i){ return '<div class="item"><div class="inf"><b>'+esc(r.nome)+'</b> • '+esc(r.hora)+'</div><button type="button" class="mini-act" onclick="delRemedio('+i+')">✕</button></div>'; }).join(''); }
  window.delRemedio = function(i){ DB.remedios.splice(i,1); save(); renderRemedios(); };
  window.addPressao = function(){ var s=parseInt(document.getElementById('prSis').value,10), d=parseInt(document.getElementById('prDia').value,10), b=parseInt(document.getElementById('prBat').value,10)||0; if(!s||!d) return; DB.pressao.unshift({sis:s,dia:d,bat:b}); save(); renderPressao(); document.getElementById('prRes').textContent = s+'/'+d+' mmHg'+(b?' • '+b+' bpm':''); };
  function renderPressao(){ document.getElementById('listaPressao').innerHTML = DB.pressao.slice(0,5).map(function(p){ return '<div class="item"><div class="inf"><b>'+p.sis+'/'+p.dia+' mmHg</b>'+(p.bat?' • '+p.bat+' bpm':'')+'</div></div>'; }).join(''); }

  window.abrirVitrine = function(){
    var m = MODELOS[DB.modeloIdx] || MODELOS[0];
    document.getElementById('vitTitulo').textContent = 'A&C • ' + m.nome;
    document.getElementById('vitPalco').innerHTML = (m.tipo==='analog') ? document.getElementById('clockEl').outerHTML : document.getElementById('lcdEl').outerHTML;
    document.getElementById('vitrine').classList.add('ab');
    tick();
  };
  window.fecharVitrine = function(){ document.getElementById('vitrine').classList.remove('ab'); };

  var tSeg=1500, tInt=null;
  function fmtMS(s){ return String(Math.floor(s/60)).padStart(2,'0')+':'+String(s%60).padStart(2,'0'); }
  window.setTimerMin = function(m){ clearInterval(tInt); tInt=null; tSeg=m*60; document.getElementById('timerTxt').textContent=fmtMS(tSeg); };
  window.timerStart = function(){ if(tInt) return; tInt=setInterval(function(){ if(tSeg>0){ tSeg--; document.getElementById('timerTxt').textContent=fmtMS(tSeg); } else { clearInterval(tInt); tInt=null; dispararAlarme('Timer concluído','Tempo terminado.'); } },1000); };
  window.timerStop = function(){ clearInterval(tInt); tInt=null; };

  var cSeg=0, cInt=null, cVoltas=[];
  function fmtC(s){ return String(Math.floor(s/3600)).padStart(2,'0')+':'+String(Math.floor((s%3600)/60)).padStart(2,'0')+':'+String(s%60).padStart(2,'0'); }
  window.cronoStart = function(){ if(cInt) return; cInt=setInterval(function(){ cSeg++; document.getElementById('cronoTxt').textContent=fmtC(cSeg); },1000); };
  window.cronoPausa = function(){ clearInterval(cInt); cInt=null; };
  window.cronoVolta = function(){ cVoltas.push(fmtC(cSeg)); document.getElementById('cronoVoltas').innerHTML=cVoltas.map(function(v,i){return '<div>Volta '+(i+1)+': <b>'+v+'</b></div>';}).join(''); };
  window.cronoZerar = function(){ clearInterval(cInt); cInt=null; cSeg=0; cVoltas=[]; document.getElementById('cronoTxt').textContent='00:00:00'; document.getElementById('cronoVoltas').innerHTML=''; };

  window.calcSaudeGeral = function(){
    var sx=document.getElementById('nuSexo').value, id=parseFloat(document.getElementById('nuIdade').value)||30, pe=parseFloat(document.getElementById('nuPeso').value)||70, al=parseFloat(document.getElementById('nuAlt').value)||170, at=parseFloat(document.getElementById('nuAtiv').value)||1.375, ob=document.getElementById('nuObj').value;
    var imc=pe/((al/100)*(al/100)), tmb=sx==='F'?(10*pe+6.25*al-5*id-161):(10*pe+6.25*al-5*id+5), tot=tmb*at+(ob==='perder'?-400:ob==='ganhar'?300:0);
    document.getElementById('nuRes').innerHTML='<b>IMC:</b> '+imc.toFixed(1)+'<br><b>Estimativa:</b> '+Math.round(tot)+' kcal/dia';
  };
  window.ativarBussola = function(){
    if(window.DeviceOrientationEvent && typeof DeviceOrientationEvent.requestPermission==='function'){
      DeviceOrientationEvent.requestPermission().then(function(r){ if(r==='granted') window.addEventListener('deviceorientation',onBussola); });
    } else if('ondeviceorientation' in window){ window.addEventListener('deviceorientation',onBussola); }
  };
  function onBussola(e){ var a=e.alpha||0; document.getElementById('agulha').style.transform='translate(-50%,-50%) rotate('+a+'deg)'; document.getElementById('bussolaTxt').textContent=Math.round(a)+'°'; }

  window.salvarCfg = function(){ DB.cfg.nome=document.getElementById('cfgNome').value.trim(); DB.cfg.frase=document.getElementById('cfgFrase').value.trim()||'Hoje vai ser um dia organizado!'; save(); renderCfg(); tick(); };
  function renderCfg(){
    document.getElementById('cfgNome').value=DB.cfg.nome||'';
    document.getElementById('cfgFrase').value=DB.cfg.frase||'';
    document.getElementById('estatMes').innerHTML='Tarefas: <b>'+DB.tarefas.length+'</b> • Gastos: <b>'+DB.gastos.length+'</b> • Vacinas: <b>'+DB.vacinas.length+'</b>';
  }
  window.limparTudo = function(){ if(confirm('Apagar todos os dados locais?')){ localStorage.removeItem('ac_v9'); location.reload(); } };

  load();
  aplicarModelo();
  renderHabitos();
  tick();
  setInterval(tick, 1000);
  var hInit = hojeLocalStr();
  document.getElementById('agData').value = hInit;
  document.getElementById('vaData').value = hInit;
  document.getElementById('cicData').value = hInit;
})();
</script>
</body>
</html>
