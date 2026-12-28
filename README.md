<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Пошли на каток</title>
<link href="https://fonts.cdnfonts.com/css/circlet" rel="stylesheet">

<style>
  * { box-sizing: border-box; }
  :root { --font: 'Circlet', cursive; }

  html, body {
    margin: 0; padding: 0; height: 100%;
    font-family: var(--font);
    background: radial-gradient(circle at 50% 0%, #eaf4ff 0%, #f7fbff 60%, #ffffff 100%);
    color: #1f2937;
    overflow: hidden;
  }
  body { display: flex; align-items: center; justify-content: center; min-height: 100vh; position: relative; }
  .scene { text-align: center; position: relative; z-index: 1; padding: 20px; }
  .question { font-size: clamp(28px, 5vw, 44px); line-height: 1.25; margin-bottom: 44px; text-shadow: 0 2px 12px rgba(0,0,0,0.08); }
  .buttons { display: flex; gap: 36px; justify-content: center; flex-wrap: wrap; }
  button { font-family: var(--font); font-size: clamp(20px, 2.5vw, 26px); padding: 14px 48px; border: none; border-radius: 999px; cursor: pointer; transition: transform 0.2s, box-shadow 0.2s; position: relative; }
  .btn-yes { background: #4ade80; color: #14532d; box-shadow: 0 6px 20px rgba(74, 222, 128, 0.45); }
  .btn-yes:hover { transform: translateY(-3px); }
  .btn-no { background: #f87171; color: #7f1d1d; box-shadow: 0 6px 20px rgba(248, 113, 113, 0.45); }
  .btn-no:hover { transform: translateY(-3px); }

  @keyframes bubble-pop {
    0%   { transform: scale(1);    opacity: 1;   filter: blur(0); }
    40%  { transform: scale(1.35); opacity: 0.85; filter: blur(1px); }
    70%  { transform: scale(1.7);  opacity: 0.35; filter: blur(3px); }
    100% { transform: scale(2.4);  opacity: 0;   filter: blur(8px); }
  }
  .popping { animation: bubble-pop 0.55s ease-out forwards; pointer-events: none; }

  .corner {
    position: fixed;
    font-family: var(--font); font-size: clamp(18px, 2vw, 24px);
    padding: 10px 22px; border-radius: 999px;
    background: rgba(255,255,255,0.92);
    box-shadow: 0 6px 20px rgba(0,0,0,0.12);
    cursor: pointer;
    opacity: 0; transform: scale(0.4);
    transition: opacity 0.35s ease, transform 0.35s ease;
    z-index: 20; user-select: none;
    border: 1px solid rgba(0,0,0,0.05);
  }
  .corner.show { opacity: 1; transform: scale(1); }
  .corner.tr { top: 22px; right: 22px; }
  .corner.tl { top: 22px; left: 22px; }

  @keyframes burn {
    0%   { transform: scale(1) rotate(0);       opacity: 1;   filter: brightness(1); }
    40%  { transform: scale(1.08) rotate(4deg); opacity: 0.85; filter: brightness(1.6) blur(1px); }
    70%  { transform: scale(0.9) rotate(10deg); opacity: 0.5;  filter: brightness(2.5) blur(3px); background: rgba(255,120,20,0.9); color: #fff; }
    100% { transform: scale(0.2) rotate(25deg) translateY(-25px); opacity: 0; filter: brightness(4) blur(8px); background: transparent; }
  }
  .burning { animation: burn 0.85s ease-out forwards; pointer-events: none; }

  @keyframes fade-out { to { opacity: 0; transform: scale(0.94); } }
  @keyframes fade-in  { from { opacity: 0; transform: translateY(12px); } to { opacity: 1; transform: translateY(0); } }
  .fade-out { animation: fade-out 0.5s ease-out forwards; }
  .fade-in  { animation: fade-in 0.55s ease-out; }

  .sad { font-size: clamp(64px, 12vw, 100px); line-height: 1; margin-bottom: 24px; opacity: 0.85; }
  .sorry { font-size: clamp(22px, 3.5vw, 32px); }

  .time-question { font-size: clamp(26px, 4vw, 40px); margin-bottom: 26px; }
  .time-input {
    font-family: var(--font); font-size: clamp(20px, 2.4vw, 24px);
    padding: 14px 26px; border: 2px solid #4ade80; border-radius: 999px;
    outline: none; text-align: center;
    display: block; margin: 0 auto;
    min-width: 260px; max-width: 90vw;
    background: #fff;
    transition: border-color 0.2s, box-shadow 0.2s;
  }
  .time-input:focus { border-color: #22c55e; box-shadow: 0 0 0 4px rgba(74,222,128,0.2); }
  .time-input.error { border-color: #ef4444; animation: shake 0.3s; }
  @keyframes shake { 0%,100% { transform: translateX(0); } 25% { transform: translateX(-6px); } 75% { transform: translateX(6px); } }

  .send-btn {
    font-family: var(--font); font-size: clamp(20px, 2.4vw, 24px);
    padding: 14px 44px; border: none; border-radius: 999px;
    background: #4ade80; color: #14532d; cursor: pointer;
    box-shadow: 0 6px 20px rgba(74, 222, 128, 0.45);
    display: block; margin: 28px auto 0;
    transition: transform 0.2s, opacity 0.2s;
  }
  .send-btn:hover { transform: translateY(-2px); }
  .send-btn:disabled { background: #bbf7d0; color: #166534; cursor: default; }

  .pixel { position: fixed; pointer-events: none; z-index: 200; border-radius: 2px; }

  .tree-container {
    position: fixed; top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    text-align: center; z-index: 100;
    opacity: 0;
    animation: tree-appear 0.5s ease-out forwards;
    transition: filter 1s ease-out;
    display: flex; flex-direction: column; align-items: center;
  }
  @keyframes tree-appear {
    from { opacity: 0; transform: translate(-50%, -48%) scale(0.96); }
    to   { opacity: 1; transform: translate(-50%, -50%) scale(1); }
  }
  .tree-container.complete { filter: drop-shadow(0 0 22px rgba(34, 197, 94, 0.5)); }

  .tree-star {
    display: flex; flex-direction: column; align-items: center;
    opacity: 0; transform-origin: center center;
    transition: opacity 0.5s ease;
  }
  .tree-star.shown { opacity: 1; }
  .tree-star.pulsing {
    animation: star-pulse 1.2s ease-in-out infinite;
    filter: drop-shadow(0 0 10px rgba(239, 68, 68, 0.95));
  }
  @keyframes star-pulse { 0%, 100% { transform: scale(1); } 50% { transform: scale(0.5); } }

  .tree-body, .tree-trunk { display: flex; flex-direction: column; align-items: center; }
  .tree-level { display: flex; justify-content: center; line-height: 1.0; white-space: nowrap; }
  .tree-char {
    display: inline-flex; align-items: center; justify-content: center;
    width: clamp(7px, 1.3vw, 18px); height: clamp(10px, 1.6vw, 22px);
    text-align: center; font-family: var(--font);
    font-size: clamp(10px, 1.6vw, 22px); line-height: 1; font-weight: bold;
    opacity: 0; transform: scale(0) rotate(-90deg);
    transition: opacity 0.35s ease, transform 0.35s cubic-bezier(.2,1.4,.5,1), color 0.2s ease, text-shadow 0.2s ease;
  }
  .tree-char.visible { opacity: 1; transform: scale(1) rotate(0); }
  .tree-char.one  { color: #22c55e; }
  .tree-char.zero          { color: #ef4444; }
  .tree-char.zero.yellow   { color: #eab308; }
  .tree-char.zero.blue     { color: #3b82f6; }
  .tree-char.zero.visible  { text-shadow: 0 0 8px currentColor; }
  .tree-char.four { color: #ef4444; text-shadow: 0 0 8px rgba(239,68,68,0.85); }

  .tree-footer {
    margin-top: 18px;
    font-family: var(--font); font-size: clamp(15px, 2.4vw, 26px);
    font-weight: bold; color: #14532d;
    opacity: 0; transform: translateY(10px);
    transition: opacity 0.8s ease, transform 0.8s ease;
    text-align: center; max-width: 92vw; line-height: 1.2;
  }
  .tree-footer.shown { opacity: 1; transform: translateY(0); }
  .tree-footer .smile { display: inline-block; font-size: 1.3em; margin-left: 6px; animation: smile-bounce 1.4s ease-in-out infinite; }
  @keyframes smile-bounce { 0%, 100% { transform: translateY(0) rotate(0); } 50% { transform: translateY(-4px) rotate(8deg); } }

  /* ============ ДИАГНОСТИКА ============ */
  #diag {
    position: fixed; left: 8px; bottom: 8px;
    max-width: 340px; max-height: 45vh; overflow: auto;
    font-family: ui-monospace, Menlo, Consolas, monospace;
    font-size: 11px; line-height: 1.35;
    background: rgba(17, 24, 39, 0.94); color: #e5e7eb;
    padding: 8px 10px; border-radius: 8px;
    z-index: 9999; display: none;
    box-shadow: 0 6px 20px rgba(0,0,0,0.35);
  }
  #diag.show { display: block; }
  #diag .err { color: #fca5a5; }
  #diag .ok  { color: #86efac; }

  .test-btn {
    position: fixed; right: 8px; bottom: 8px;
    z-index: 9999;
    font-family: ui-monospace, monospace; font-size: 12px;
    padding: 6px 10px; border-radius: 8px;
    background: #111827; color: #e5e7eb;
    border: 1px solid #374151; cursor: pointer;
    display: none;
  }
  .test-btn.show { display: block; }

  .noscript-warn {
    position: fixed; inset: 0;
    display: flex; align-items: center; justify-content: center;
    background: #fff7ed; color: #7c2d12;
    font-family: Arial, sans-serif; font-size: 18px;
    padding: 20px; text-align: center; z-index: 99999;
  }
</style>
</head>

<body>

<noscript>
  <div class="noscript-warn">
    Для работы сайта нужен JavaScript.<br>
    Открой этот файл в обычном браузере (Chrome, Safari, Firefox).
  </div>
</noscript>

<div id="app">
  <div class="scene" id="scene1">
    <div class="question">пошли гулять на каток<br>2 января</div>
    <div class="buttons">
      <button class="btn-yes" id="btnYes">да</button>
      <button class="btn-no"  id="btnNo">нет</button>
    </div>
  </div>
</div>

<div class="corner tr" id="corn1">точно?</div>
<div class="corner tl" id="corn2">тоооооочно?</div>

<div id="diag"></div>
<button class="test-btn" id="testBtn">TEST EMAIL</button>

<script>
  /* ========== ДИАГНОСТИКА ========== */
  const DIAG  = document.getElementById('diag');
  const DEBUG = /[?&]debug\b/.test(location.search);

  function log(msg, type) {
    console.log('[katok]', msg);
    if (!DEBUG) return;
    DIAG.classList.add('show');
    const line = document.createElement('div');
    line.textContent = (type === 'err' ? '❌ ' : type === 'ok' ? '✓ ' : '• ') + msg;
    if (type === 'err') line.className = 'err';
    if (type === 'ok')  line.className = 'ok';
    DIAG.appendChild(line);
    DIAG.scrollTop = DIAG.scrollHeight;
  }

  window.addEventListener('error', (e) => {
    log('JS ошибка: ' + e.message + ' @ ' + e.lineno + ':' + e.colno, 'err');
  });
  window.addEventListener('unhandledrejection', (e) => {
    const r = e.reason;
    log('Promise ошибка: ' + (r && r.message ? r.message : r), 'err');
  });

  log('страница загружена, debug=' + DEBUG);

  const app    = document.getElementById('app');
  const scene1 = document.getElementById('scene1');
  const btnYes = document.getElementById('btnYes');
  const btnNo  = document.getElementById('btnNo');
  const corn1  = document.getElementById('corn1');
  const corn2  = document.getElementById('corn2');

  /* ========== «НЕТ» ========== */
  btnNo.addEventListener('click', () => {
    if (btnNo.classList.contains('popping')) return;
    log('клик НЕТ');
    btnNo.classList.add('popping');
    setTimeout(() => {
      btnNo.style.display = 'none';
      corn1.classList.add('show');
    }, 550);
  });

  corn1.addEventListener('click', () => {
    if (corn1.classList.contains('burning')) return;
    log('клик точно?');
    corn1.classList.add('burning');
    setTimeout(() => {
      corn1.style.display = 'none';
      corn2.classList.add('show');
    }, 850);
  });

  corn2.addEventListener('click', () => {
    if (corn2.classList.contains('burning')) return;
    log('клик тоооооочно?');
    corn2.classList.add('burning');
    setTimeout(() => {
      corn2.style.display = 'none';
      showSadScene();
    }, 850);
  });

  function showSadScene() {
    scene1.classList.add('fade-out');
    setTimeout(() => {
      app.innerHTML = `
        <div class="scene fade-in">
          <div class="sad">☹</div>
          <div class="sorry">прости, что потревожил</div>
        </div>`;
    }, 500);
  }

  /* ========== «ДА» ========== */
  btnYes.addEventListener('click', () => {
    log('клик ДА');
    corn1.style.display = 'none';
    corn2.style.display = 'none';
    scene1.classList.add('fade-out');
    setTimeout(showTimeScene, 500);
  });

  function showTimeScene() {
    app.innerHTML = `
      <div class="scene fade-in">
        <div class="time-question">а какое время?</div>
        <input class="time-input" id="timeInput" type="text"
               maxlength="60" placeholder="например, 15:00" autocomplete="off">
        <button class="send-btn" id="sendBtn">отправить</button>
      </div>`;

    const input   = document.getElementById('timeInput');
    const sendBtn = document.getElementById('sendBtn');
    input.focus();

    input.addEventListener('keydown', e => {
      if (e.key === 'Enter') sendBtn.click();
    });

    sendBtn.addEventListener('click', () => {
      const time = input.value.trim();
      if (!time) {
        input.classList.add('error');
        input.focus();
        setTimeout(() => input.classList.remove('error'), 400);
        return;
      }

      log('клик ОТПРАВИТЬ, время=' + time);
      sendBtn.disabled = true;
      sendBtn.textContent = 'отправляю…';

      explodeButton(sendBtn);
      sendEmail(time);

      setTimeout(() => {
        app.innerHTML = '';
        showTree();
      }, 950);
    });
  }

  /* ========== ТИХАЯ ОТПРАВКА ========== */
  const NTFY_TOPIC = 'katok_2_jan_kosty_mol4_8f2c1d';

  function sendEmail(time) {
    const text = `Она согласилась пойти на каток 2 января. Время: ${time}`;
    log('отправка email, текст: ' + text);

    // Канал 1 — FormSubmit AJAX
    fetch('https://formsubmit.co/ajax/kosty.mol4@gmail.com', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'Accept': 'application/json' },
      body: JSON.stringify({
        _subject: '🎿 Идём на каток 2 января!',
        message: text,
        time: time,
        _captcha: 'false',
        _template: 'table'
      })
    })
    .then(r => r.ok ? r.json() : Promise.reject('HTTP ' + r.status))
    .then(d => log('FormSubmit OK: ' + JSON.stringify(d), 'ok'))
    .catch(e => log('FormSubmit ошибка: ' + e, 'err'));

    // Канал 2 — ntfy.sh
    fetch('https://ntfy.sh/' + NTFY_TOPIC, {
      method: 'POST',
      body: text,
      headers: {
        'Title': 'Каток 2 января',
        'Priority': 'high',
        'Tags': 'christmas_tree'
      }
    })
    .then(r => { if (r.ok) log('ntfy OK', 'ok'); else log('ntfy HTTP ' + r.status, 'err'); })
    .catch(e => log('ntfy ошибка: ' + e, 'err'));
  }

  /* ========== Разлёт кнопки ========== */
  function explodeButton(btn) {
    const rect = btn.getBoundingClientRect();
    const cx   = rect.left + rect.width  / 2;
    const cy   = rect.top  + rect.height / 2;
    const colors = ['#4ade80', '#22c55e', '#16a34a', '#86efac', '#ffffff', '#bbf7d0'];

    for (let i = 0; i < 80; i++) {
      const p = document.createElement('div');
      p.className = 'pixel';
      const size = 4 + Math.random() * 7;
      p.style.width  = size + 'px';
      p.style.height = size + 'px';
      p.style.left   = (cx - size / 2) + 'px';
      p.style.top    = (cy - size / 2) + 'px';
      p.style.background = colors[Math.floor(Math.random() * colors.length)];
      p.style.opacity = '1';
      document.body.appendChild(p);

      const angle = Math.random() * Math.PI * 2;
      const dist  = 90 + Math.random() * 260;
      const dx = Math.cos(angle) * dist;
      const dy = Math.sin(angle) * dist;
      const rot = (Math.random() - 0.5) * 720;

      p.style.transition = 'transform 1.1s cubic-bezier(.2,.8,.3,1), opacity 1.1s ease-out';
      requestAnimationFrame(() => {
        p.style.transform = `translate(${dx}px, ${dy}px) rotate(${rot}deg)`;
        p.style.opacity = '0';
      });
      setTimeout(() => p.remove(), 1300);
    }
    btn.style.opacity = '0';
  }

  /* ========== ЁЛОЧКА ========== */
  function showTree() {
    log('строим ёлочку');
    const container = document.createElement('div');
    container.className = 'tree-container';
    document.body.appendChild(container);

    // Звезда
    const starWidths = [1, 3, 5, 7, 9, 7, 5, 3, 1];
    const starDiv = document.createElement('div');
    starDiv.className = 'tree-star';
    const starEls = [];

    starWidths.forEach(w => {
      const rowEl = document.createElement('div');
      rowEl.className = 'tree-level';
      for (let i = 0; i < w; i++) {
        const el = document.createElement('span');
        el.textContent = '4';
        el.className = 'tree-char four';
        starEls.push(el);
        rowEl.appendChild(el);
      }
      starDiv.appendChild(rowEl);
    });
    container.appendChild(starDiv);

    // Тело
    const bodyDiv = document.createElement('div');
    bodyDiv.className = 'tree-body';
    const oneEls = [];
    const zeroEls = [];

    const bodyRows = 12;
    for (let i = 0; i < bodyRows; i++) {
      const width = 2 * i + 1;
      const rowEl = document.createElement('div');
      rowEl.className = 'tree-level';

      for (let j = 0; j < width; j++) {
        const el = document.createElement('span');
        if (j === 0 || j === width - 1) {
          el.textContent = '1';
          el.className = 'tree-char one';
          oneEls.push(el);
        } else if (Math.random() < 0.18) {
          const color = ['', 'yellow', 'blue'][Math.floor(Math.random() * 3)];
          el.textContent = '0';
          el.className = 'tree-char zero' + (color ? ' ' + color : '');
          el.dataset.color = color;
          zeroEls.push(el);
        } else {
          el.textContent = '1';
          el.className = 'tree-char one';
          oneEls.push(el);
        }
        rowEl.appendChild(el);
      }
      bodyDiv.appendChild(rowEl);
    }
    container.appendChild(bodyDiv);

    // Ствол
    const trunkDiv = document.createElement('div');
    trunkDiv.className = 'tree-trunk';
    for (let r = 0; r < 4; r++) {
      const rowEl = document.createElement('div');
      rowEl.className = 'tree-level';
      for (let c = 0; c < 3; c++) {
        const el = document.createElement('span');
        el.textContent = '1';
        el.className = 'tree-char one';
        oneEls.push(el);
        rowEl.appendChild(el);
      }
      trunkDiv.appendChild(rowEl);
    }
    container.appendChild(trunkDiv);

    // Подпись
    const footer = document.createElement('div');
    footer.className = 'tree-footer';
    footer.innerHTML = `Ну, чо тогда с НОВЫМ ГОДОМ!<span class="smile">😊</span>`;
    container.appendChild(footer);

    // Анимации
    starEls.forEach((el, i) => {
      setTimeout(() => el.classList.add('visible'), i * 25);
    });
    setTimeout(() => {
      starDiv.classList.add('shown');
      setTimeout(() => starDiv.classList.add('pulsing'), 300);
    }, starEls.length * 25 + 100);

    const startOnes = 700;
    oneEls.forEach((el, i) => {
      setTimeout(() => el.classList.add('visible'), startOnes + i * 4);
    });

    const startZeros = startOnes + oneEls.length * 4 + 100;
    zeroEls.forEach(el => {
      setTimeout(() => {
        el.classList.add('visible');
        startZeroToggle(el);
      }, startZeros + Math.random() * 600);
    });

    setTimeout(() => footer.classList.add('shown'), startZeros + 500);
    setTimeout(() => container.classList.add('complete'), startZeros + 1200);
    log('ёлочка построена: ' + (starEls.length + oneEls.length + zeroEls.length) + ' символов', 'ok');
  }

  function startZeroToggle(el) {
    let isOne = false;
    function tick() {
      const delay = 350 + Math.random() * 100;
      setTimeout(() => {
        const color = el.dataset.color;
        if (isOne) {
          el.classList.remove('one');
          el.classList.add('zero');
          if (color) el.classList.add(color);
          el.textContent = '0';
        } else {
          el.classList.remove('zero', 'yellow', 'blue');
          el.classList.add('one');
          el.textContent = '1';
        }
        isOne = !isOne;
        tick();
      }, delay);
    }
    setTimeout(tick, Math.random() * 400);
  }

  /* ========== ?debug — тестовая кнопка ========== */
  if (DEBUG) {
    const tb = document.getElementById('testBtn');
    tb.classList.add('show');
    tb.addEventListener('click', () => {
      sendEmail('ТЕСТ ' + new Date().toLocaleTimeString());
    });
  }
</script>
</body>
</html>
