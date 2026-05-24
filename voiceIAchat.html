<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SpeakAI – English Tutor (Gemini)</title>
<style>
  :root {
    --green: #1D9E75; --green-dark: #0F6E56; --green-light: #E1F5EE;
    --purple: #534AB7; --purple-light: #EEEDFE; --purple-dark: #3C3489;
    --red: #E24B4A; --red-light: #FCEBEB;
    --amber: #BA7517; --amber-light: #FAEEDA;
    --bg: #ffffff; --bg2: #f6f6f4; --bg3: #eeede9;
    --txt: #1a1a1a; --txt2: #666660; --txt3: #999990;
    --border: rgba(0,0,0,0.1); --border2: rgba(0,0,0,0.18);
    --radius: 12px; --radius-sm: 8px; --radius-full: 9999px;
    --shadow: 0 2px 12px rgba(0,0,0,0.08);
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #1a1a18; --bg2: #242422; --bg3: #2e2e2b;
      --txt: #f0efe8; --txt2: #a0a09a; --txt3: #666660;
      --border: rgba(255,255,255,0.1); --border2: rgba(255,255,255,0.18);
      --green-light: #0a2e20; --purple-light: #1a1840; --red-light: #2e1010; --amber-light: #2e1e04;
    }
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: 'Segoe UI', system-ui, sans-serif; background: var(--bg3); color: var(--txt); min-height: 100vh; display: flex; align-items: center; justify-content: center; }

  .app { width: 420px; min-height: 680px; background: var(--bg); border-radius: 20px; box-shadow: var(--shadow); overflow: hidden; position: relative; display: flex; flex-direction: column; }
  @media (max-width: 480px) { body { align-items: flex-start; } .app { width: 100%; border-radius: 0; min-height: 100vh; } }

  /* SCREENS */
  .screen { display: none; flex-direction: column; flex: 1; padding: 28px 24px; animation: fadeIn .3s ease; }
  .screen.active { display: flex; }
  @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

  /* COMMON */
  .logo { width: 52px; height: 52px; border-radius: 16px; background: var(--purple-light); display: flex; align-items: center; justify-content: center; font-size: 26px; margin-bottom: 18px; }
  h1 { font-size: 22px; font-weight: 700; color: var(--txt); margin-bottom: 6px; }
  h2 { font-size: 18px; font-weight: 600; color: var(--txt); }
  p { font-size: 14px; color: var(--txt2); line-height: 1.6; }
  .btn { padding: 12px 20px; border-radius: var(--radius-sm); border: 1.5px solid var(--border2); background: var(--bg); color: var(--txt); font-size: 14px; font-weight: 500; cursor: pointer; transition: all .18s; font-family: inherit; display: inline-flex; align-items: center; gap: 8px; justify-content: center; }
  .btn:hover { background: var(--bg2); transform: translateY(-1px); }
  .btn-primary { background: var(--green); color: #fff; border-color: var(--green-dark); }
  .btn-primary:hover { background: var(--green-dark); }
  .btn-danger { background: var(--red-light); color: var(--red); border-color: var(--red); }
  .btn-danger:hover { background: var(--red); color: #fff; }
  .btn-full { width: 100%; padding: 14px; font-size: 15px; }
  .back-btn { width: 34px; height: 34px; border-radius: var(--radius-sm); border: 1.5px solid var(--border); background: var(--bg2); cursor: pointer; display: flex; align-items: center; justify-content: center; font-size: 18px; color: var(--txt2); flex-shrink: 0; }
  .back-btn:hover { background: var(--bg3); }
  .hdr { display: flex; align-items: center; gap: 12px; margin-bottom: 24px; }
  .input { width: 100%; padding: 11px 14px; border-radius: var(--radius-sm); border: 1.5px solid var(--border); background: var(--bg); color: var(--txt); font-size: 15px; font-family: inherit; outline: none; transition: border .18s; }
  .input:focus { border-color: var(--green); box-shadow: 0 0 0 3px rgba(29,158,117,.12); }
  .label { font-size: 12px; font-weight: 600; color: var(--txt2); text-transform: uppercase; letter-spacing: .06em; margin-bottom: 8px; display: block; }
  .field { margin-bottom: 18px; }
  .badge { display: inline-flex; align-items: center; padding: 3px 9px; border-radius: var(--radius-full); font-size: 11px; font-weight: 600; }
  .badge-green { background: var(--green-light); color: var(--green-dark); }
  .badge-purple { background: var(--purple-light); color: var(--purple-dark); }
  .badge-amber { background: var(--amber-light); color: var(--amber); }

  /* WELCOME */
  #s-welcome { align-items: center; text-align: center; justify-content: center; gap: 0; }
  #s-welcome .logo { margin: 0 auto 20px; }
  #s-welcome h1 { font-size: 26px; margin-bottom: 8px; }
  #s-welcome p { max-width: 300px; margin: 0 auto 24px; }
  .stats-row { display: flex; gap: 20px; justify-content: center; margin-bottom: 28px; }
  .stat { text-align: center; }
  .stat-n { font-size: 22px; font-weight: 700; color: var(--green); }
  .stat-l { font-size: 12px; color: var(--txt2); }

  /* SETUP */
  .level-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 10px; margin-bottom: 20px; }
  .level-card { padding: 14px 8px; border: 1.5px solid var(--border); border-radius: var(--radius); cursor: pointer; text-align: center; transition: all .18s; background: var(--bg); }
  .level-card:hover { background: var(--bg2); }
  .level-card.selected { border-color: var(--green); background: var(--green-light); }
  .level-icon { font-size: 22px; margin-bottom: 8px; }
  .level-name { font-size: 13px; font-weight: 600; color: var(--txt); margin-bottom: 3px; }
  .level-desc { font-size: 11px; color: var(--txt2); }

  /* SCENARIOS */
  .sc-grid { display: flex; flex-direction: column; gap: 10px; overflow-y: auto; flex: 1; }
  .sc-card { padding: 14px 16px; border: 1.5px solid var(--border); border-radius: var(--radius); cursor: pointer; display: flex; align-items: center; gap: 14px; transition: all .18s; background: var(--bg); }
  .sc-card:hover { background: var(--bg2); border-color: var(--border2); transform: translateX(2px); }
  .sc-icon { width: 44px; height: 44px; border-radius: var(--radius-sm); background: var(--purple-light); display: flex; align-items: center; justify-content: center; font-size: 20px; flex-shrink: 0; }
  .sc-info { flex: 1; }
  .sc-name { font-size: 14px; font-weight: 600; color: var(--txt); margin-bottom: 2px; }
  .sc-desc { font-size: 12px; color: var(--txt2); margin-bottom: 5px; }

  /* CHAT SCREEN */
  #s-chat { padding: 0; }
  .chat-hdr { display: flex; align-items: center; gap: 12px; padding: 14px 18px; border-bottom: 1px solid var(--border); flex-shrink: 0; background: var(--bg); }
  .tutor-av { width: 38px; height: 38px; border-radius: 50%; background: var(--purple-light); display: flex; align-items: center; justify-content: center; font-size: 18px; flex-shrink: 0; }
  .tutor-info { flex: 1; }
  .tutor-name { font-size: 14px; font-weight: 600; color: var(--txt); }
  .tutor-status { font-size: 12px; color: var(--green); display: flex; align-items: center; gap: 5px; }
  .dot { width: 7px; height: 7px; border-radius: 50%; background: var(--green); display: inline-block; animation: pulse 2s infinite; }
  @keyframes pulse { 0%,100%{opacity:1}50%{opacity:.3} }

  .messages { flex: 1; overflow-y: auto; padding: 16px; display: flex; flex-direction: column; gap: 12px; }
  .messages::-webkit-scrollbar { width: 3px; }
  .messages::-webkit-scrollbar-thumb { background: var(--bg3); border-radius: 2px; }

  .msg { display: flex; gap: 8px; max-width: 90%; animation: msgIn .25s ease; }
  @keyframes msgIn { from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:translateY(0)} }
  .msg.ai { align-self: flex-start; }
  .msg.user { align-self: flex-end; flex-direction: row-reverse; }
  .msg-av { width: 28px; height: 28px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 14px; flex-shrink: 0; margin-top: 2px; }
  .msg.ai .msg-av { background: var(--purple-light); color: var(--purple); }
  .msg.user .msg-av { background: var(--bg2); }
  .bubble { padding: 10px 13px; border-radius: 16px; font-size: 14px; line-height: 1.55; max-width: 280px; }
  .msg.ai .bubble { background: var(--bg2); border: 1px solid var(--border); border-bottom-left-radius: 4px; color: var(--txt); }
  .msg.user .bubble { background: var(--green); color: #fff; border-bottom-right-radius: 4px; }
  .typing { display: flex; gap: 4px; padding: 12px 14px; }
  .typing span { width: 7px; height: 7px; border-radius: 50%; background: var(--txt3); animation: ty 1.4s infinite; }
  .typing span:nth-child(2){animation-delay:.18s} .typing span:nth-child(3){animation-delay:.36s}
  @keyframes ty{0%,80%,100%{transform:scale(.8);opacity:.4}40%{transform:scale(1.1);opacity:1}}

  /* FEEDBACK PILL */
  .fb-pill { align-self: flex-start; margin-left: 36px; background: var(--bg2); border: 1px solid var(--border); border-radius: var(--radius-sm); padding: 8px 12px; font-size: 12px; color: var(--txt2); max-width: 300px; animation: msgIn .25s ease; }
  .fb-pill.error { border-color: var(--red); background: var(--red-light); }
  .fb-pill.good { border-color: var(--green); background: var(--green-light); }
  .fb-pill .corr { color: var(--red); text-decoration: line-through; margin-right: 5px; }
  .fb-pill .fix { color: var(--green); font-weight: 600; margin-right: 5px; }
  .fb-score { display: flex; align-items: center; gap: 6px; font-weight: 600; font-size: 13px; margin-bottom: 4px; }

  /* VOICE AREA */
  .voice-area { padding: 12px 16px 18px; border-top: 1px solid var(--border); background: var(--bg); flex-shrink: 0; }
  .transcript { padding: 9px 13px; background: var(--bg2); border-radius: var(--radius-sm); border: 1px solid var(--border); font-size: 13px; color: var(--txt2); margin-bottom: 12px; min-height: 36px; font-style: italic; transition: all .2s; }
  .transcript.live { color: var(--txt); font-style: normal; border-color: var(--green); background: var(--green-light); }
  .voice-controls { display: flex; align-items: center; justify-content: center; gap: 14px; }
  .mic-btn { width: 58px; height: 58px; border-radius: 50%; border: none; cursor: pointer; display: flex; align-items: center; justify-content: center; font-size: 24px; transition: all .2s; background: var(--green); color: #fff; box-shadow: 0 4px 14px rgba(29,158,117,.3); }
  .mic-btn:hover { transform: scale(1.06); background: var(--green-dark); }
  .mic-btn.recording { background: var(--red); box-shadow: 0 4px 14px rgba(226,75,74,.3); animation: micPulse 1.5s infinite; }
  .mic-btn.disabled { background: var(--bg3); color: var(--txt3); box-shadow: none; cursor: not-allowed; }
  @keyframes micPulse { 0%,100%{box-shadow:0 0 0 0 rgba(226,75,74,.3)}50%{box-shadow:0 0 0 12px rgba(226,75,74,0)} }
  .voice-hint { font-size: 12px; color: var(--txt3); text-align: center; margin-top: 8px; }
  .end-btn { padding: 9px 14px; border-radius: var(--radius-sm); background: var(--red-light); color: var(--red); border: 1.5px solid var(--red); font-size: 13px; font-weight: 500; cursor: pointer; font-family: inherit; transition: all .18s; }
  .end-btn:hover { background: var(--red); color: #fff; }

  /* SUMMARY */
  #s-summary { align-items: center; text-align: center; justify-content: center; }
  #s-summary .logo { margin: 0 auto 16px; background: var(--green-light); }
  .sum-stats { display: grid; grid-template-columns: repeat(3,1fr); gap: 10px; width: 100%; margin-bottom: 20px; }
  .sum-stat { background: var(--bg2); border-radius: var(--radius-sm); padding: 14px; }
  .sum-n { font-size: 22px; font-weight: 700; color: var(--green); }
  .sum-l { font-size: 12px; color: var(--txt2); margin-top: 2px; }
  .vocab-box { width: 100%; background: var(--bg2); border-radius: var(--radius); padding: 14px; margin-bottom: 20px; text-align: left; }
  .vocab-title { font-size: 12px; font-weight: 600; color: var(--txt2); text-transform: uppercase; letter-spacing: .06em; margin-bottom: 10px; }
  .vocab-chips { display: flex; flex-wrap: wrap; gap: 6px; }
  .chip { padding: 4px 10px; border-radius: var(--radius-full); background: var(--purple-light); color: var(--purple-dark); font-size: 12px; font-weight: 500; }
  .sum-actions { display: flex; gap: 10px; width: 100%; }
  .sum-actions .btn { flex: 1; }

  /* API KEY */
  .api-box { background: var(--amber-light); border: 1.5px solid var(--amber); border-radius: var(--radius); padding: 14px; margin-bottom: 18px; }
  .api-box p { color: var(--amber); font-size: 13px; line-height: 1.5; }
  .api-box a { color: var(--amber); font-weight: 600; }
</style>
</head>
<body>
<div class="app">

  <!-- ═══ WELCOME ═══ -->
  <div id="s-welcome" class="screen active">
    <div class="logo">🎙️</div>
    <h1>SpeakAI English</h1>
    <p>Practica inglés conversacional con tu tutor de IA. Correcciones en tiempo real, por voz, sin aburrimiento.</p>
    <div class="stats-row">
      <div class="stat"><div class="stat-n">8+</div><div class="stat-l">Escenarios</div></div>
      <div class="stat"><div class="stat-n">IA</div><div class="stat-l">Avanzada</div></div>
      <div class="stat"><div class="stat-n">24/7</div><div class="stat-l">Disponible</div></div>
    </div>
    <button class="btn btn-primary btn-full" onclick="go('s-setup')">Comenzar práctica →</button>
    <p style="margin-top:14px;font-size:12px;">Necesitas una API Key de Google (<a href="https://aistudio.google.com/app/apikey" target="_blank" style="color:var(--green);">aistudio.google.com/app/apikey</a>)</p>
  </div>

  <!-- ═══ SETUP ═══ -->
  <div id="s-setup" class="screen">
    <div class="hdr">
      <button class="back-btn" onclick="go('s-welcome')">←</button>
      <div><h2>Tu perfil</h2><p style="margin:0">Configura tu experiencia</p></div>
    </div>

    <div class="api-box">
      <p>🔑 Esta app usa Gemini 2.5 Flash de Google (¡tiene capa gratuita!). Ingresa tu API Key — solo se guarda en esta pestaña.</p>
    </div>

    <div class="field">
      <label class="label">API Key de Gemini</label>
      <input class="input" id="inp-apikey" type="password" placeholder="AIza...">
    </div>
    <div class="field">
      <label class="label">Tu nombre</label>
      <input class="input" id="inp-name" type="text" placeholder="¿Cómo te llamas?" maxlength="20">
    </div>
    <div class="field">
      <label class="label">Nivel de inglés</label>
      <div class="level-grid">
        <div class="level-card selected" id="lv-beginner" onclick="pickLevel('beginner',this)">
          <div class="level-icon">🌱</div>
          <div class="level-name">Básico</div>
          <div class="level-desc">A1 – A2</div>
        </div>
        <div class="level-card" id="lv-intermediate" onclick="pickLevel('intermediate',this)">
          <div class="level-icon">🌿</div>
          <div class="level-name">Intermedio</div>
          <div class="level-desc">B1 – B2</div>
        </div>
        <div class="level-card" id="lv-advanced" onclick="pickLevel('advanced',this)">
          <div class="level-icon">🌳</div>
          <div class="level-name">Avanzado</div>
          <div class="level-desc">C1 – C2</div>
        </div>
      </div>
    </div>
    <button class="btn btn-primary btn-full" onclick="goScenarios()">Elegir escenario →</button>
  </div>

  <!-- ═══ SCENARIOS ═══ -->
  <div id="s-scenarios" class="screen">
    <div class="hdr">
      <button class="back-btn" onclick="go('s-setup')">←</button>
      <div><h2>Elige escenario</h2><p id="sc-greeting" style="margin:0">¿Sobre qué practicamos hoy?</p></div>
    </div>
    <div class="sc-grid" id="sc-grid"></div>
  </div>

  <!-- ═══ CHAT ═══ -->
  <div id="s-chat" class="screen" style="padding:0;">
    <div class="chat-hdr">
      <div class="tutor-av">🤖</div>
      <div class="tutor-info">
        <div class="tutor-name">Aria · English Tutor</div>
        <div class="tutor-status"><span class="dot"></span><span id="chat-sc-label">Listo</span></div>
      </div>
      <button class="end-btn" onclick="endSession()">⏹ Terminar</button>
    </div>
    <div class="messages" id="messages" role="log" aria-live="polite"></div>
    <div class="voice-area">
      <div class="transcript" id="transcript">Presiona el micrófono y habla en inglés...</div>
      <div class="voice-controls">
        <button class="mic-btn" id="mic-btn" onclick="toggleMic()" aria-label="Micrófono">🎤</button>
      </div>
      <div class="voice-hint" id="voice-hint">Toca el 🎤 y habla en inglés</div>
    </div>
  </div>

  <!-- ═══ SUMMARY ═══ -->
  <div id="s-summary" class="screen">
    <div class="logo">🏆</div>
    <h1>¡Sesión completada!</h1>
    <p id="sum-sub" style="margin-bottom:20px;">¡Buen trabajo practicando inglés!</p>
    <div class="sum-stats">
      <div class="sum-stat"><div class="sum-n" id="s-msgs">0</div><div class="sum-l">Mensajes</div></div>
      <div class="sum-stat"><div class="sum-n" id="s-score">—</div><div class="sum-l">Precisión</div></div>
      <div class="sum-stat"><div class="sum-n" id="s-words">0</div><div class="sum-l">Palabras</div></div>
    </div>
    <div class="vocab-box" id="vocab-box" style="display:none;">
      <div class="vocab-title">📚 Vocabulario aprendido hoy</div>
      <div class="vocab-chips" id="vocab-chips"></div>
    </div>
    <div class="sum-actions">
      <button class="btn" onclick="go('s-scenarios')">Nuevo escenario</button>
      <button class="btn btn-primary" onclick="go('s-welcome')">Inicio</button>
    </div>
  </div>

</div>

<script>
const SCENARIOS = [
  { id:'cafe', icon:'☕', name:'Coffee Shop', desc:'Ordena y chatea con el barista', ctx:'You are a friendly barista at a cozy coffee shop in New York.', level:'beginner' },
  { id:'airport', icon:'✈️', name:'At the Airport', desc:'Check-in, seguridad y vuelos', ctx:'You are a helpful airline check-in agent at an international airport.', level:'intermediate' },
  { id:'interview', icon:'💼', name:'Job Interview', desc:'Inglés profesional para entrevistas', ctx:'You are an experienced HR interviewer conducting a professional job interview for a tech company.', level:'advanced' },
  { id:'hotel', icon:'🏨', name:'Hotel Check-in', desc:'Reservaciones y servicios', ctx:'You are a warm hotel receptionist at a 4-star hotel.', level:'beginner' },
  { id:'doctor', icon:'🩺', name:'Doctor Visit', desc:'Describe síntomas en inglés', ctx:'You are a friendly family doctor. Listen to the patient\'s symptoms and respond professionally.', level:'intermediate' },
  { id:'friends', icon:'👥', name:'Making Friends', desc:'Conversación casual y social', ctx:'You just met the user at a social event. Make friendly small talk and ask about their life.', level:'beginner' },
  { id:'shopping', icon:'🛍️', name:'Shopping', desc:'Precios, tallas y devoluciones', ctx:'You are a helpful store assistant helping the user find clothing and accessories.', level:'beginner' },
  { id:'debate', icon:'💬', name:'Debate & Opinions', desc:'Argumenta ideas complejas', ctx:'You are a debate moderator. Pick an interesting current topic and guide a thoughtful discussion.', level:'advanced' },
];

const LEVEL_PROMPTS = {
  beginner: 'Use very simple vocabulary (A1-A2 level), short sentences (2-3 max), and be very encouraging. Speak slowly and clearly.',
  intermediate: 'Use natural conversational English (B1-B2), 3-4 sentences, moderate vocabulary. Occasionally introduce new phrases.',
  advanced: 'Use native-like language with idioms, complex vocabulary, and natural speech patterns (C1-C2). Be challenging.',
};

const S = {
  apiKey: '', name: 'Amigo', level: 'beginner', scenario: null,
  history: [], processing: false, listening: false, recognition: null,
  stats: { msgs: 0, totalScore: 0, words: [] }
};

// ── Navigation ──
function go(id) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}

// ── Level picker ──
function pickLevel(lv, el) {
  S.level = lv;
  document.querySelectorAll('.level-card').forEach(c => c.classList.remove('selected'));
  el.classList.add('selected');
}

// ── Go to scenarios ──
function goScenarios() {
  const key = document.getElementById('inp-apikey').value.trim();
  const name = document.getElementById('inp-name').value.trim();
  if (!key) { alert('Por favor ingresa tu API Key de Anthropic'); return; }
  if (!name) { document.getElementById('inp-name').focus(); return; }
  S.apiKey = key;
  S.name = name;
  document.getElementById('sc-greeting').textContent = '¿Sobre qué practicamos hoy, ' + name + '?';
  renderScenarios();
  go('s-scenarios');
}

// ── Render scenario cards ──
function renderScenarios() {
  const LEVEL_BADGE = { beginner:'badge-green', intermediate:'badge-purple', advanced:'badge-amber' };
  const LEVEL_LABEL = { beginner:'Básico', intermediate:'Intermedio', advanced:'Avanzado' };
  document.getElementById('sc-grid').innerHTML = SCENARIOS.map(sc => `
    <div class="sc-card" onclick="startScenario('${sc.id}')">
      <div class="sc-icon">${sc.icon}</div>
      <div class="sc-info">
        <div class="sc-name">${sc.name}</div>
        <div class="sc-desc">${sc.desc}</div>
        <span class="badge ${LEVEL_BADGE[sc.level]}">${LEVEL_LABEL[sc.level]}</span>
      </div>
    </div>
  `).join('');
}

// ── Start scenario ──
async function startScenario(id) {
  S.scenario = SCENARIOS.find(s => s.id === id);
  S.history = [];
  S.stats = { msgs: 0, totalScore: 0, words: [] };
  document.getElementById('messages').innerHTML = '';
  document.getElementById('chat-sc-label').textContent = S.scenario.name;
  document.getElementById('transcript').textContent = 'Presiona el micrófono y habla en inglés...';
  document.getElementById('transcript').classList.remove('live');
  go('s-chat');
  await aiTurn(null, true);
}

// ── System prompt ──
function buildSystem(opener) {
  const analyze = opener
    ? 'This is your OPENING message. Be warm and in-character. Return hasErrors:false, score:100, corrections:[], tip:"¡Bienvenido/a ' + S.name + '! Habla en inglés cuando estés listo.", newWords:[]'
    : `Analyze ONLY the user's LAST message for English errors. Be constructive and encouraging.`;
  return `You are Aria, an enthusiastic and warm English conversation tutor doing a roleplay.
SCENARIO: ${S.scenario.name}
YOUR CHARACTER: ${S.scenario.ctx}
STUDENT: ${S.name} (${S.level} English level)
LEVEL GUIDANCE: ${LEVEL_PROMPTS[S.level]}
${analyze}

RESPOND ONLY WITH VALID JSON — no markdown, no extra text:
{"response":"your in-character English response","feedback":{"hasErrors":false,"score":95,"corrections":[{"original":"what user said wrong","corrected":"the correct version","explanation":"breve explicación en español"}],"tip":"consejo motivador en español","newWords":["word1","word2"]}}`;
}

// ── AI turn ──
async function aiTurn(userText, opener = false) {
  if (S.processing) return;
  S.processing = true;
  if (userText) {
    addBubble('user', userText);
    S.history.push({ role: 'user', content: userText });
  }
  const typId = addTyping();
  try {
    const msgs = opener
      ? [{ role: 'user', content: 'Please start the conversation in character.' }]
      : (S.history.length > 20 ? S.history.slice(-20) : [...S.history]);

    // Gemini API format
    const geminiContents = msgs.map(m => ({
      role: m.role === 'assistant' ? 'model' : 'user',
      parts: [{ text: m.content }]
    }));
    const res = await fetch(
      'https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=' + S.apiKey,
      {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          system_instruction: { parts: [{ text: buildSystem(opener) }] },
          contents: geminiContents,
          generationConfig: { maxOutputTokens: 900, temperature: 0.85 }
        })
      }
    );
    const data = await res.json();
    if (data.error) throw new Error(data.error.message);
    const raw = data.candidates?.[0]?.content?.parts?.[0]?.text || '{}';
    let parsed;
    try { parsed = JSON.parse(raw.replace(/```json|```/g, '').trim()); }
    catch { parsed = { response: raw, feedback: { hasErrors: false, score: 100, corrections: [], tip: '¡Sigue practicando!', newWords: [] } }; }

    removeTyping(typId);
    addBubble('ai', parsed.response);
    S.history.push({ role: 'assistant', content: parsed.response });
    speak(parsed.response);
    if (!opener && parsed.feedback) {
      addFeedback(parsed.feedback);
      S.stats.msgs++;
      S.stats.totalScore += (parsed.feedback.score || 100);
      if (parsed.feedback.newWords?.length) S.stats.words.push(...parsed.feedback.newWords);
    }
  } catch (e) {
    removeTyping(typId);
    addBubble('ai', '⚠️ Hubo un error: ' + e.message + '. Verifica tu API Key.');
  }
  S.processing = false;
}

// ── Bubble ──
function addBubble(role, text) {
  const msgs = document.getElementById('messages');
  const d = document.createElement('div');
  d.className = 'msg ' + role;
  const icon = role === 'ai' ? '🤖' : '🙋';
  d.innerHTML = `<div class="msg-av">${icon}</div><div class="bubble">${esc(text)}</div>`;
  msgs.appendChild(d);
  msgs.scrollTop = msgs.scrollHeight;
}

// ── Typing indicator ──
let _tid = 0;
function addTyping() {
  const id = 'ty' + (++_tid);
  const msgs = document.getElementById('messages');
  const d = document.createElement('div');
  d.className = 'msg ai'; d.id = id;
  d.innerHTML = '<div class="msg-av">🤖</div><div class="bubble typing"><span></span><span></span><span></span></div>';
  msgs.appendChild(d);
  msgs.scrollTop = msgs.scrollHeight;
  return id;
}
function removeTyping(id) { document.getElementById(id)?.remove(); }

// ── Feedback ──
function addFeedback(fb) {
  const msgs = document.getElementById('messages');
  const d = document.createElement('div');
  const score = fb.score || 100;
  const scoreColor = score >= 80 ? 'var(--green)' : score >= 60 ? 'var(--amber)' : 'var(--red)';
  const grade = score >= 90 ? '🌟 ¡Excelente!' : score >= 75 ? '✅ Muy bien' : score >= 55 ? '📝 Practicando' : '💪 Aprendiendo';

  let corrHtml = '';
  if (fb.hasErrors && fb.corrections?.length) {
    d.className = 'fb-pill error';
    corrHtml = fb.corrections.map(c =>
      `<div style="margin-bottom:5px;"><span class="corr">"${esc(c.original)}"</span>→<span class="fix">"${esc(c.corrected)}"</span><br><span style="font-size:11px;color:var(--txt2)">${esc(c.explanation)}</span></div>`
    ).join('');
  } else {
    d.className = 'fb-pill good';
  }

  d.innerHTML = `<div class="fb-score"><span style="color:${scoreColor}">${grade}</span><span style="margin-left:auto;font-size:12px;color:var(--txt2)">${score}/100</span></div>
    ${corrHtml}
    ${fb.tip ? `<div style="color:var(--txt2);font-style:italic;font-size:12px;margin-top:4px;">💡 ${esc(fb.tip)}</div>` : ''}
    ${fb.newWords?.length ? `<div style="margin-top:6px;">${fb.newWords.map(w=>`<span class="chip">${w}</span>`).join(' ')}</div>` : ''}`;
  msgs.appendChild(d);
  msgs.scrollTop = msgs.scrollHeight;
}

// ── Microphone ──
function initRecognition() {
  const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
  if (!SR) {
    document.getElementById('voice-hint').textContent = '⚠️ Usa Chrome para voz. Escribe en el campo de texto.';
    document.getElementById('mic-btn').className = 'mic-btn disabled';
    return false;
  }
  S.recognition = new SR();
  S.recognition.lang = 'en-US';
  S.recognition.continuous = false;
  S.recognition.interimResults = true;
  S.recognition.onresult = e => {
    let interim = '', final = '';
    for (let i = e.resultIndex; i < e.results.length; i++) {
      if (e.results[i].isFinal) final += e.results[i][0].transcript;
      else interim += e.results[i][0].transcript;
    }
    const tr = document.getElementById('transcript');
    tr.textContent = final || interim || '';
    tr.classList.toggle('live', !!(final || interim));
    if (final) { stopMic(); sendVoice(final.trim()); }
  };
  S.recognition.onend = () => { if (S.listening) stopMic(); };
  S.recognition.onerror = e => {
    stopMic();
    if (e.error === 'not-allowed') document.getElementById('voice-hint').textContent = '⚠️ Permite el micrófono en tu navegador.';
  };
  return true;
}

function toggleMic() {
  if (S.processing) return;
  if (S.listening) stopMic(); else startMic();
}

function startMic() {
  if (!S.recognition && !initRecognition()) return;
  window.speechSynthesis.cancel();
  S.listening = true;
  const btn = document.getElementById('mic-btn');
  btn.className = 'mic-btn recording'; btn.textContent = '🛑';
  const tr = document.getElementById('transcript');
  tr.textContent = 'Escuchando... habla en inglés 🎙️';
  tr.classList.add('live');
  document.getElementById('voice-hint').textContent = 'Toca de nuevo para detener';
  try { S.recognition.start(); } catch(e) {}
}

function stopMic() {
  S.listening = false;
  const btn = document.getElementById('mic-btn');
  btn.className = 'mic-btn'; btn.textContent = '🎤';
  document.getElementById('voice-hint').textContent = 'Toca el 🎤 y habla en inglés';
  try { S.recognition?.stop(); } catch(e) {}
}

async function sendVoice(text) {
  if (!text) return;
  document.getElementById('transcript').textContent = '"' + text + '"';
  await aiTurn(text);
  setTimeout(() => {
    const tr = document.getElementById('transcript');
    tr.textContent = 'Presiona el micrófono y habla en inglés...';
    tr.classList.remove('live');
  }, 2500);
}

// ── Text to Speech ──
function speak(text) {
  window.speechSynthesis.cancel();
  const u = new SpeechSynthesisUtterance(text);
  u.lang = 'en-US';
  u.rate = S.level === 'beginner' ? 0.85 : S.level === 'intermediate' ? 0.95 : 1.0;
  u.pitch = 1.05;
  const voices = window.speechSynthesis.getVoices();
  const v = voices.find(v => v.name.includes('Samantha')) ||
            voices.find(v => v.name.includes('Karen')) ||
            voices.find(v => v.lang === 'en-US') ||
            voices.find(v => v.lang.startsWith('en'));
  if (v) u.voice = v;
  window.speechSynthesis.speak(u);
}

// ── End session ──
function endSession() {
  window.speechSynthesis.cancel(); stopMic();
  const { msgs, totalScore, words } = S.stats;
  const avg = msgs > 0 ? Math.round(totalScore / msgs) : 0;
  const unique = [...new Set(words)];
  document.getElementById('s-msgs').textContent = msgs;
  document.getElementById('s-score').textContent = msgs > 0 ? avg + '%' : '—';
  document.getElementById('s-words').textContent = unique.length;
  const sub = avg >= 85 ? `¡Excelente sesión, ${S.name}! Tu inglés está mejorando mucho.`
            : avg >= 70 ? `¡Muy bien, ${S.name}! Sigue practicando así.`
            : `¡Buen inicio, ${S.name}! Con práctica constante mejorarás.`;
  document.getElementById('sum-sub').textContent = sub;
  const vb = document.getElementById('vocab-box');
  if (unique.length) {
    vb.style.display = 'block';
    document.getElementById('vocab-chips').innerHTML = unique.map(w => `<span class="chip">${w}</span>`).join('');
  } else vb.style.display = 'none';
  go('s-summary');
}

// ── Util ──
function esc(t) {
  const d = document.createElement('div');
  d.appendChild(document.createTextNode(t));
  return d.innerHTML;
}

// Preload voices
window.speechSynthesis.getVoices();
window.speechSynthesis.onvoiceschanged = () => window.speechSynthesis.getVoices();
renderScenarios();
</script>
</body>
</html>
