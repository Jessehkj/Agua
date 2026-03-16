<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover"/>
  <meta name="theme-color" content="#0ea5e9"/>
  <meta name="apple-mobile-web-app-capable" content="yes"/>
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent"/>
  <meta name="apple-mobile-web-app-title" content="Água"/>
  <title>Água — Hidratação Diária</title>
  <link rel="manifest" href="manifest.json"/>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Syne:wght@700;800&family=Karla:wght@300;400;500&display=swap');

    /* ── fallback fonts se offline ── */
    :root {
      --blue:   #0ea5e9;
      --light:  #38bdf8;
      --pale:   #7dd3fc;
      --bg:     #050e18;
      --card:   rgba(14,30,50,.75);
      --border: rgba(56,189,248,.13);
      --text:   #e2f4fd;
      --muted:  #1e4a6b;
      --ff-head: 'Syne', 'Georgia', serif;
      --ff-body: 'Karla', 'Helvetica Neue', sans-serif;
    }

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    html { -webkit-tap-highlight-color: transparent; }

    body {
      background: var(--bg);
      font-family: var(--ff-body);
      min-height: 100dvh;
      overflow-x: hidden;
      padding: env(safe-area-inset-top, 0) 0 0;
    }

    /* scrollbar */
    ::-webkit-scrollbar { width: 3px; }
    ::-webkit-scrollbar-thumb { background: #1e3a52; border-radius: 2px; }

    /* ── Animations ── */
    @keyframes fadeUp   { from{opacity:0;transform:translateY(16px)} to{opacity:1;transform:translateY(0)} }
    @keyframes waveA    { 0%,100%{d:path("M0,18 C80,4 160,32 240,18 C320,4 400,32 480,18 L480,60 L0,60Z")} 50%{d:path("M0,28 C80,44 160,12 240,28 C320,44 400,12 480,28 L480,60 L0,60Z")} }
    @keyframes waveB    { 0%,100%{d:path("M0,28 C80,12 160,44 240,28 C320,12 400,44 480,28 L480,60 L0,60Z")} 50%{d:path("M0,18 C80,34 160,4 240,18 C320,34 400,4 480,18 L480,60 L0,60Z")} }
    @keyframes glow     { 0%,100%{box-shadow:0 0 18px rgba(14,165,233,.3)} 50%{box-shadow:0 0 40px rgba(14,165,233,.7)} }
    @keyframes dropIn   { from{opacity:0;transform:scale(0) translateY(-6px)} to{opacity:1;transform:scale(1) translateY(0)} }
    @keyframes toastIn  { 0%{opacity:0;transform:translateX(-50%) translateY(-10px) scale(.9)} 20%{opacity:1;transform:translateX(-50%) translateY(0) scale(1)} 80%{opacity:1} 100%{opacity:0;transform:translateX(-50%) translateY(-14px)} }
    @keyframes ripple   { to{transform:scale(4);opacity:0} }
    @keyframes bounce   { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-6px)} }

    /* ── Layout ── */
    #app {
      display: flex;
      justify-content: center;
      padding: 36px 16px 100px;
      position: relative;
      z-index: 1;
    }

    .wrap { width: 100%; max-width: 420px; }

    /* blobs */
    .blob {
      position: fixed; border-radius: 50%; pointer-events: none; z-index: 0;
    }
    #b1 { top:-15%;left:-10%;width:460px;height:460px;background:radial-gradient(circle,rgba(14,165,233,.07) 0%,transparent 70%); }
    #b2 { bottom:-10%;right:-10%;width:340px;height:340px;background:radial-gradient(circle,rgba(56,189,248,.05) 0%,transparent 70%); }

    /* ── Toast ── */
    #toast {
      position: fixed; top: 22px; left: 50%;
      background: rgba(5,25,50,.96);
      border: 1px solid rgba(56,189,248,.4);
      border-radius: 14px; padding: 11px 20px;
      display: flex; align-items: center; gap: 10;
      z-index: 999; white-space: nowrap;
      backdrop-filter: blur(12px);
      box-shadow: 0 8px 24px rgba(14,165,233,.3);
      animation: toastIn 3s ease forwards;
      font-family: var(--ff-head); font-weight: 700; font-size: 14px; color: var(--pale);
      pointer-events: none;
    }
    #toast.hidden { display: none; }

    /* ── Header ── */
    .header { animation: fadeUp .5s ease both; text-align: center; margin-bottom: 26px; }
    .eyebrow { font-size: 10px; letter-spacing: .18em; color: var(--muted); text-transform: uppercase; margin-bottom: 4px; }
    h1 { font-family: var(--ff-head); font-weight: 800; font-size: clamp(42px,10vw,52px); color: var(--text); line-height: 1; letter-spacing: -2px; }
    h1 span { color: var(--light); }
    .sub { font-size: 12px; color: var(--muted); margin-top: 5px; }

    /* ── Glass ── */
    .glass-wrap { position: relative; width: 145px; margin: 0 auto 26px; animation: fadeUp .5s .07s ease both; }
    .glass {
      width: 145px; height: 200px;
      background: var(--card);
      border: 1.5px solid var(--border);
      border-radius: 10px 10px 22px 22px;
      position: relative; overflow: hidden;
      display: flex; align-items: center; justify-content: center;
      backdrop-filter: blur(10px);
    }
    .water-fill {
      position: absolute; bottom: 0; left: 0; right: 0;
      background: linear-gradient(to top,rgba(14,165,233,.65),rgba(56,189,248,.28));
      overflow: hidden;
      transition: height .85s cubic-bezier(.34,1.56,.64,1);
    }
    .wave-svg { position: absolute; top: -2px; left: 0; width: 100%; height: 26px; }
    .wave-a { animation: waveA 3s ease-in-out infinite; }
    .wave-b { animation: waveB 3s .9s ease-in-out infinite; }
    .glass-info {
      position: relative; z-index: 2;
      display: flex; flex-direction: column; align-items: center;
      pointer-events: none;
    }
    .big-num { font-family: var(--ff-head); font-weight: 800; font-size: 32px; color: var(--text); line-height: 1; text-shadow: 0 2px 10px rgba(0,0,0,.5); }
    .unit    { font-size: 12px; color: var(--pale); font-weight: 500; margin-top: 2px; }
    .of-goal { font-size: 10px; color: var(--muted); margin-top: 3px; }
    .pct-badge {
      position: absolute; top: -9px; right: -9px;
      background: linear-gradient(135deg,var(--blue),var(--light));
      color: #fff; border-radius: 99px; width: 36px; height: 36px;
      display: flex; align-items: center; justify-content: center;
      box-shadow: 0 4px 12px rgba(14,165,233,.4);
      font-family: var(--ff-head); font-weight: 800; font-size: 11px;
    }

    /* ── Drops ── */
    .drops-section { animation: fadeUp .5s .13s ease both; margin-bottom: 20px; }
    .section-label { font-size: 10px; letter-spacing: .16em; color: var(--muted); text-transform: uppercase; margin-bottom: 9px; text-align: center; }
    .drops-grid { display: flex; flex-wrap: wrap; justify-content: center; gap: 1px; }
    .drop-btn {
      background: none; border: none; cursor: pointer; padding: 3px;
      transition: transform .15s;
      -webkit-touch-callout: none;
    }
    .drop-btn:hover  { transform: scale(1.2) translateY(-3px); }
    .drop-btn:active { transform: scale(.9); }
    .drop-svg path   { transition: all .3s ease; }

    /* ── Action buttons ── */
    .actions { animation: fadeUp .5s .17s ease both; display: flex; gap: 8px; justify-content: center; margin-bottom: 20px; flex-wrap: wrap; }

    .btn-add {
      background: linear-gradient(135deg,var(--blue),var(--light));
      border: none; border-radius: 13px; padding: 13px 22px;
      color: #fff; font-family: var(--ff-head); font-weight: 700; font-size: 14px;
      display: flex; align-items: center; gap: 8px;
      box-shadow: 0 6px 18px rgba(14,165,233,.34);
      cursor: pointer; transition: all .2s;
      position: relative; overflow: hidden;
    }
    .btn-add:hover  { transform: scale(1.04) translateY(-2px); filter: brightness(1.1); }
    .btn-add:active { transform: scale(.96); }
    .btn-add.glowing { animation: glow 2s ease infinite; }
    .btn-add:disabled { opacity: .4; cursor: not-allowed; transform: none; }

    .btn-undo {
      background: rgba(56,189,248,.07); border: 1px solid rgba(56,189,248,.18);
      border-radius: 13px; padding: 13px 16px;
      color: var(--pale); font-family: var(--ff-body); font-size: 13px;
      cursor: pointer; transition: all .2s;
    }
    .btn-undo:hover { background: rgba(56,189,248,.14); }

    .btn-reset {
      background: rgba(239,68,68,.07); border: 1px solid rgba(239,68,68,.15);
      border-radius: 13px; padding: 13px 14px;
      color: #f87171; font-family: var(--ff-body); font-size: 14px;
      cursor: pointer; transition: all .2s;
    }
    .btn-reset:hover { background: rgba(239,68,68,.14); }

    /* ── Timer card ── */
    .timer-card {
      animation: fadeUp .5s .2s ease both;
      background: var(--card); border: 1px solid var(--border);
      border-radius: 13px; padding: 13px 16px;
      display: flex; align-items: center; justify-content: space-between; gap: 12px;
      backdrop-filter: blur(10px);
      margin-bottom: 10px;
    }
    .timer-left { flex: 1; }
    .timer-status { display: flex; align-items: center; gap: 7px; margin-bottom: 3px; }
    .status-dot {
      width: 7px; height: 7px; border-radius: 50%;
      background: #1e2d3d; transition: all .3s;
    }
    .status-dot.on { background: #22c55e; box-shadow: 0 0 8px #22c55e; }
    .status-label {
      font-family: var(--ff-head); font-weight: 700; font-size: 11px;
      letter-spacing: .08em; color: #334155;
    }
    .status-label.on { color: #86efac; }
    .timer-sub { font-size: 12px; color: #1e2d3d; }
    .timer-sub .cd { color: var(--light); font-weight: 600; }

    .btn-toggle {
      border-radius: 9px; padding: 7px 15px;
      font-family: var(--ff-head); font-weight: 700; font-size: 12px;
      cursor: pointer; flex-shrink: 0; transition: all .2s;
      background: rgba(56,189,248,.13); color: var(--light);
      border: 1px solid rgba(56,189,248,.25);
    }
    .btn-toggle.on { background: rgba(239,68,68,.13); color: #f87171; border-color: rgba(239,68,68,.25); }
    .btn-toggle:hover { filter: brightness(1.12); transform: translateY(-1px); }

    .notif-warn { font-size: 11px; color: #f87171; text-align: center; margin-bottom: 12px; display: none; }
    .notif-warn.show { display: block; }

    /* ── Save note ── */
    .save-note {
      animation: fadeUp .5s .23s ease both;
      background: rgba(14,165,233,.04); border: 1px solid rgba(14,165,233,.09);
      border-radius: 11px; padding: 9px 13px;
      display: flex; align-items: center; gap: 9;
      margin-bottom: 14px;
      font-size: 11px; color: #1e5c7a;
    }

    /* ── Install guide ── */
    .install-card {
      animation: fadeUp .5s .26s ease both;
      background: var(--card); border: 1px solid var(--border);
      border-radius: 13px; padding: 13px 16px;
      margin-bottom: 16px;
    }
    .install-summary {
      display: flex; align-items: center; gap: 9px;
      cursor: pointer; user-select: none; list-style: none;
    }
    .install-summary::-webkit-details-marker { display: none; }
    .install-title { font-family: var(--ff-head); font-weight: 700; font-size: 12px; color: var(--light); }
    .install-toggle { margin-left: auto; font-size: 12px; color: var(--muted); }
    .install-steps { padding: 14px 0 4px; display: flex; flex-direction: column; gap: 10px; }
    .install-step {
      background: rgba(14,165,233,.06); border: 1px solid rgba(56,189,248,.1);
      border-radius: 10px; padding: 11px 14px;
    }
    .step-os { font-family: var(--ff-head); font-weight: 700; font-size: 11px; color: var(--light); letter-spacing: .08em; display: block; margin-bottom: 6px; }
    .step-text { font-size: 12px; color: #475569; line-height: 1.75; }
    .step-text strong { color: var(--pale); }

    /* ── Log ── */
    .log-section { animation: fadeUp .5s .29s ease both; }
    .log-box { background: rgba(14,30,50,.5); border: 1px solid rgba(56,189,248,.07); border-radius: 11px; overflow: hidden; }
    .log-row { display: flex; align-items: center; gap: 8px; padding: 8px 13px; border-bottom: 1px solid rgba(56,189,248,.05); animation: fadeUp .3s ease both; }
    .log-row:last-child { border-bottom: none; }
    .log-dot { width: 5px; height: 5px; border-radius: 50%; background: var(--blue); flex-shrink: 0; }
    .log-time { font-size: 12px; color: #64748b; }
    .log-ml { font-size: 12px; color: var(--light); margin-left: auto; font-weight: 500; }

    /* ── Goal banner ── */
    #goal-banner {
      margin-top: 16px; text-align: center;
      background: linear-gradient(135deg,rgba(34,197,94,.14),rgba(56,189,248,.09));
      border: 1px solid rgba(34,197,94,.28);
      border-radius: 13px; padding: 13px 18px;
      font-family: var(--ff-head); font-weight: 600; font-size: 14px; color: #86efac;
      display: none; animation: bounce 1s ease 3;
    }
    #goal-banner.show { display: block; }

    /* ripple */
    .ripple { position: absolute; border-radius: 50%; background: rgba(255,255,255,.25); transform: scale(0); animation: ripple .5s linear; pointer-events: none; }

    /* offline banner */
    #offline-badge {
      position: fixed; bottom: 16px; left: 50%; transform: translateX(-50%);
      background: rgba(30,10,5,.95); border: 1px solid rgba(239,100,60,.3);
      border-radius: 10px; padding: 8px 16px;
      font-size: 11px; color: #fca; z-index: 888;
      display: none;
    }
    #offline-badge.show { display: block; }
  </style>
</head>
<body>
  <div class="blob" id="b1"></div>
  <div class="blob" id="b2"></div>

  <div id="toast" class="hidden">💧 Hora de beber água!</div>
  <div id="offline-badge">📵 Modo offline — tudo funcionando normalmente</div>

  <div id="app">
    <div class="wrap">

      <!-- Header -->
      <div class="header">
        <p class="eyebrow">— hidratação diária</p>
        <h1>Água<span>.</span></h1>
        <p class="sub">Meta: 3 litros · 190ml por copo</p>
      </div>

      <!-- Glass -->
      <div class="glass-wrap">
        <div class="glass">
          <div class="water-fill" id="water-fill">
            <svg class="wave-svg" viewBox="0 0 480 60" preserveAspectRatio="none">
              <path class="wave-a" d="M0,18 C80,4 160,32 240,18 C320,4 400,32 480,18 L480,60 L0,60Z" fill="rgba(56,189,248,.35)"/>
              <path class="wave-b" d="M0,28 C80,12 160,44 240,28 C320,12 400,44 480,28 L480,60 L0,60Z" fill="rgba(14,165,233,.48)"/>
            </svg>
          </div>
          <div class="glass-info">
            <span class="big-num" id="ml-num">0</span>
            <span class="unit">ml</span>
            <span class="of-goal">de 3000ml</span>
          </div>
        </div>
        <div class="pct-badge" id="pct-badge">0%</div>
      </div>

      <!-- Drops -->
      <div class="drops-section">
        <p class="section-label">COPOS — toque para registrar ou desfazer</p>
        <div class="drops-grid" id="drops-grid"></div>
      </div>

      <!-- Actions -->
      <div class="actions">
        <button class="btn-add" id="btn-add" onclick="addCup()">
          <svg width="15" height="15" fill="none" stroke="white" stroke-width="2.5" stroke-linecap="round">
            <path d="M7.5 1.5C7.5 1.5 1.5 7.5 1.5 11.5A6 6 0 0 0 13.5 11.5C13.5 7.5 7.5 1.5 7.5 1.5Z"/>
          </svg>
          Bebi 190ml
        </button>
        <button class="btn-undo" id="btn-undo" onclick="removeLast()" style="display:none">↩ Desfazer</button>
        <button class="btn-reset" onclick="resetDay()">🗑</button>
      </div>

      <!-- Timer -->
      <div class="timer-card">
        <div class="timer-left">
          <div class="timer-status">
            <div class="status-dot" id="status-dot"></div>
            <span class="status-label" id="status-label">LEMBRETES PAUSADOS</span>
          </div>
          <p class="timer-sub" id="timer-sub">Ative para alertas a cada 1 hora</p>
        </div>
        <button class="btn-toggle" id="btn-toggle" onclick="toggleReminder()">Ativar</button>
      </div>

      <p class="notif-warn" id="notif-warn">⚠️ Notificações bloqueadas — habilite nas configurações do navegador.</p>

      <!-- Save note -->
      <div class="save-note">
        <span>💾</span>
        <span>Progresso salvo automaticamente · Funciona offline</span>
      </div>

      <!-- Install guide -->
      <details class="install-card">
        <summary class="install-summary">
          <span>📲</span>
          <span class="install-title">Como instalar como app no celular</span>
          <span class="install-toggle">ver ▸</span>
        </summary>
        <div class="install-steps">
          <div class="install-step">
            <span class="step-os">iPhone / Safari</span>
            <p class="step-text">
              1. Abra este arquivo no Safari<br>
              2. Toque no ícone <strong>⬆ Compartilhar</strong><br>
              3. Role e toque em <strong>"Adicionar à Tela de Início"</strong><br>
              4. Toque em <strong>"Adicionar"</strong> — pronto! 🎉
            </p>
          </div>
          <div class="install-step">
            <span class="step-os">Android / Chrome</span>
            <p class="step-text">
              1. Abra este arquivo no Chrome<br>
              2. Toque nos <strong>3 pontinhos ⋮</strong> no canto superior<br>
              3. Toque em <strong>"Instalar app"</strong> ou <strong>"Adicionar à tela inicial"</strong><br>
              4. Confirme — aparece como app! 🎉
            </p>
          </div>
          <div class="install-step">
            <span class="step-os">⚡ Funciona 100% offline</span>
            <p class="step-text">
              Depois de instalado, o app abre e funciona <strong>sem internet</strong>. Seus dados ficam salvos no dispositivo e o progresso não se perde.
            </p>
          </div>
        </div>
      </details>

      <!-- Log -->
      <div class="log-section" id="log-section" style="display:none">
        <p class="section-label" style="margin-top:4px">HISTÓRICO DE HOJE</p>
        <div class="log-box" id="log-box"></div>
      </div>

      <!-- Goal banner -->
      <div id="goal-banner">🎉 Meta de 3 litros atingida! Incrível!</div>

    </div>
  </div>

  <script>
    // ── Constants ──────────────────────────────────────────────────
    const GOAL_ML    = 3000;
    const PORTION    = 190;
    const MAX_CUPS   = Math.ceil(GOAL_ML / PORTION); // 16
    const INTERVAL   = 60 * 60 * 1000;
    const KEY        = 'agua_pwa_v2';

    // ── State ──────────────────────────────────────────────────────
    let cups   = 0;
    let log    = [];
    let active = false;
    let timerId    = null;
    let countdownId = null;
    let nextReminder = null;

    // ── Persistence ────────────────────────────────────────────────
    function today() { return new Date().toISOString().split('T')[0]; }

    function load() {
      try {
        const d = JSON.parse(localStorage.getItem(KEY));
        if (d && d.date === today()) { cups = d.cups || 0; log = d.log || []; }
      } catch {}
    }

    function save() {
      try { localStorage.setItem(KEY, JSON.stringify({ date: today(), cups, log })); } catch {}
    }

    // ── Render ─────────────────────────────────────────────────────
    function render() {
      const totalMl = cups * PORTION;
      const pct     = Math.min(Math.round(totalMl / GOAL_ML * 100), 100);

      // glass fill
      document.getElementById('water-fill').style.height = pct + '%';
      document.getElementById('ml-num').textContent = totalMl;
      document.getElementById('pct-badge').textContent = pct + '%';

      // drops
      const grid = document.getElementById('drops-grid');
      grid.innerHTML = '';
      for (let i = 0; i < MAX_CUPS; i++) {
        const filled = i < cups;
        const btn = document.createElement('button');
        btn.className = 'drop-btn';
        btn.style.animationDelay = (i * 0.025) + 's';
        btn.innerHTML = `
          <svg width="30" height="38" viewBox="0 0 36 44" fill="none">
            <path d="M18 2 C18 2 4 18 4 28 C4 36.837 10.268 43 18 43 C25.732 43 32 36.837 32 28 C32 18 18 2 18 2Z"
              fill="${filled ? 'url(#dg)' : 'rgba(100,180,220,.1)'}"
              stroke="${filled ? 'rgba(100,200,255,.6)' : 'rgba(100,180,220,.22)'}"
              stroke-width="1.5"/>
            ${filled ? '<path d="M12 32 C12 32 10 27 14 24" stroke="rgba(255,255,255,.4)" stroke-width="2" stroke-linecap="round"/>' : ''}
            <defs>
              <linearGradient id="dg" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#7dd3fc"/>
                <stop offset="100%" stop-color="#0ea5e9"/>
              </linearGradient>
            </defs>
          </svg>`;
        const idx = i;
        btn.onclick = () => idx < cups ? removeLast() : addCup();
        grid.appendChild(btn);
      }

      // undo button
      document.getElementById('btn-undo').style.display = cups > 0 ? 'block' : 'none';

      // add button disabled
      const addBtn = document.getElementById('btn-add');
      addBtn.disabled = cups >= MAX_CUPS;

      // log
      const logSec = document.getElementById('log-section');
      const logBox = document.getElementById('log-box');
      if (log.length > 0) {
        logSec.style.display = 'block';
        logBox.innerHTML = log.map(e =>
          `<div class="log-row">
            <span class="log-dot"></span>
            <span class="log-time">${e.time}</span>
            <span class="log-ml">+${e.ml}ml</span>
          </div>`
        ).join('');
      } else {
        logSec.style.display = 'none';
      }

      // goal banner
      document.getElementById('goal-banner').classList.toggle('show', pct >= 100);
    }

    // ── Actions ────────────────────────────────────────────────────
    function addCup() {
      if (cups >= MAX_CUPS) return;
      cups++;
      const now = new Date();
      const time = now.toLocaleTimeString('pt-BR', { hour: '2-digit', minute: '2-digit' });
      log.unshift({ time, ml: PORTION });
      if (log.length > 20) log.pop();
      save(); render();
    }

    function removeLast() {
      if (cups === 0) return;
      cups--;
      log.shift();
      save(); render();
    }

    function resetDay() {
      if (!confirm('Resetar o progresso de hoje?')) return;
      cups = 0; log = [];
      save(); render();
    }

    // ── Reminder ───────────────────────────────────────────────────
    function showToast() {
      const t = document.getElementById('toast');
      t.classList.remove('hidden');
      t.style.animation = 'none';
      void t.offsetWidth; // reflow
      t.style.animation = 'toastIn 3s ease forwards';
      setTimeout(() => t.classList.add('hidden'), 3100);
    }

    function fireReminder() {
      showToast();
      if (Notification.permission === 'granted') {
        new Notification('💧 Hora de beber água!', {
          body: `Beba 190ml agora. Você tomou ${cups * PORTION}ml de ${GOAL_ML}ml hoje.`,
          icon: 'data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 192 192"><rect width="192" height="192" rx="40" fill="%23050e18"/><path d="M96 20C96 20 30 90 30 130C30 163 60 182 96 182C132 182 162 163 162 130C162 90 96 20 96 20Z" fill="%230ea5e9"/></svg>'
        });
      }
      nextReminder = Date.now() + INTERVAL;
      updateTimerUI();
    }

    function startReminder() {
      clearInterval(timerId); clearInterval(countdownId);
      nextReminder = Date.now() + INTERVAL;
      timerId = setInterval(fireReminder, INTERVAL);
      countdownId = setInterval(updateCountdown, 1000);
      updateTimerUI();
    }

    function stopReminder() {
      clearInterval(timerId); clearInterval(countdownId);
      timerId = null; nextReminder = null;
      updateTimerUI();
    }

    function updateCountdown() {
      if (!nextReminder) return;
      const diff = nextReminder - Date.now();
      if (diff <= 0) { document.querySelector('.cd') && (document.querySelector('.cd').textContent = '00:00'); return; }
      const m = String(Math.floor(diff / 60000)).padStart(2,'0');
      const s = String(Math.floor(diff % 60000 / 1000)).padStart(2,'0');
      const el = document.querySelector('.cd');
      if (el) el.textContent = m + ':' + s;
    }

    function updateTimerUI() {
      const dot    = document.getElementById('status-dot');
      const label  = document.getElementById('status-label');
      const sub    = document.getElementById('timer-sub');
      const toggle = document.getElementById('btn-toggle');

      dot.className    = 'status-dot' + (active ? ' on' : '');
      label.className  = 'status-label' + (active ? ' on' : '');
      label.textContent = active ? 'LEMBRETES ATIVOS' : 'LEMBRETES PAUSADOS';
      toggle.className = 'btn-toggle' + (active ? ' on' : '');
      toggle.textContent = active ? 'Pausar' : 'Ativar';
      document.getElementById('btn-add').classList.toggle('glowing', active);

      if (active && nextReminder) {
        const diff = Math.max(0, nextReminder - Date.now());
        const m = String(Math.floor(diff / 60000)).padStart(2,'0');
        const s = String(Math.floor(diff % 60000 / 1000)).padStart(2,'0');
        sub.innerHTML = `Próximo em <span class="cd">${m}:${s}</span>`;
      } else {
        sub.innerHTML = 'Ative para alertas a cada 1 hora';
      }
    }

    async function toggleReminder() {
      if (active) {
        active = false; stopReminder(); return;
      }
      if ('Notification' in window && Notification.permission === 'default') {
        const p = await Notification.requestPermission();
        if (p === 'denied') {
          document.getElementById('notif-warn').classList.add('show');
          return;
        }
      }
      if ('Notification' in window && Notification.permission === 'denied') {
        document.getElementById('notif-warn').classList.add('show');
      }
      active = true; startReminder();
    }

    // ── Offline detection ──────────────────────────────────────────
    function updateOffline() {
      document.getElementById('offline-badge').classList.toggle('show', !navigator.onLine);
    }
    window.addEventListener('online',  updateOffline);
    window.addEventListener('offline', updateOffline);

    // ── Service Worker ─────────────────────────────────────────────
    if ('serviceWorker' in navigator) {
      navigator.serviceWorker.register('sw.js').catch(() => {});
    }

    // ── Init ───────────────────────────────────────────────────────
    load();
    render();
    updateOffline();
  </script>
</body>
</html>
