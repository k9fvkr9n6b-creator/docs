---<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>شفرة فالكونز | تحدي صناع المحتوى</title>
  <style>
    :root {
      --bg: #07110d;
      --card: #0e1f18;
      --card-2: #142c22;
      --accent: #19d47c;
      --gold: #e5b84b;
      --text: #f3f8f5;
      --muted: #9eb7ab;
      --danger: #ff5c6c;
      --ok: #25e08a;
      --border: rgba(229, 184, 75, 0.25);
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
      background: radial-gradient(circle at top, #123325 0%, var(--bg) 65%);
      color: var(--text);
      min-height: 100vh;
      padding: 20px;
    }
    .app { max-width: 880px; margin: 0 auto; }
    .header {
      display: flex; align-items: center; justify-content: space-between; gap: 12px;
      background: var(--card); border: 1px solid var(--border); border-radius: 18px;
      padding: 14px 18px; margin-bottom: 18px;
    }
    .brand { display: flex; align-items: center; gap: 12px; }
    .brand h1 { margin: 0; font-size: 1.25rem; color: var(--gold); }
    .brand small { color: var(--muted); }
    .panel {
      background: var(--card); border: 1px solid var(--border); border-radius: 20px;
      padding: 22px; margin-bottom: 18px;
    }
    .hidden { display: none !important; }
    label { display: block; margin-bottom: 6px; color: var(--muted); font-size: 0.95rem; }
    input, select {
      width: 100%; padding: 12px 14px; border-radius: 12px; border: 1px solid #284b3c;
      background: var(--card-2); color: var(--text); font-size: 1rem; margin-bottom: 14px;
    }
    .row { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    @media (max-width: 640px) { .row { grid-template-columns: 1fr; } }
    button {
      cursor: pointer; border: none; border-radius: 12px; padding: 12px 18px;
      font-weight: 700; font-size: 0.98rem; transition: transform 0.12s ease, opacity 0.15s;
    }
    button:active { transform: scale(0.98); }
    .btn-primary { background: linear-gradient(135deg, var(--accent), #0fa860); color: #05140d; }
    .btn-gold { background: linear-gradient(135deg, var(--gold), #c29225); color: #191202; }
    .btn-ghost { background: var(--card-2); color: var(--text); border: 1px solid #2c5242; }
    .timer-bar { height: 10px; background: #08150f; border-radius: 999px; overflow: hidden; margin: 10px 0 18px; }
    .timer-fill { height: 100%; width: 100%; background: linear-gradient(90deg, var(--accent), var(--gold)); transition: width 0.25s linear; }
    .clues { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-bottom: 16px; }
    .clue-box {
      background: var(--card-2); border: 1px solid rgba(255,255,255,0.08); border-radius: 16px;
      padding: 10px; min-height: 210px; display: flex; align-items: center; justify-content: center;
      position: relative; overflow: hidden;
    }
    .clue-box img { max-width: 100%; max-height: 240px; border-radius: 12px; object-fit: contain; }
    .feedback {
      padding: 14px 16px; border-radius: 14px; margin-top: 12px; font-weight: 700;
    }
    .feedback.ok { background: rgba(37, 224, 138, 0.14); border: 1px solid var(--ok); color: #9effd1; }
    .feedback.bad { background: rgba(255, 92, 108, 0.14); border: 1px solid var(--danger); color: #ffb3ba; }
    table { width: 100%; border-collapse: collapse; margin-top: 10px; }
    th, td { padding: 10px 12px; text-align: right; border-bottom: 1px solid rgba(255,255,255,0.07); }
    th { color: var(--gold); }
    .me { background: rgba(25, 212, 124, 0.12); }
    .credits { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 10px; }
    .chip { background: var(--card-2); border: 1px solid var(--border); padding: 6px 12px; border-radius: 999px; font-size: 0.9rem; }
    .actions { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 14px; }
    canvas#resultCanvas { width: 100%; max-width: 720px; border-radius: 16px; border: 1px solid var(--border); display: block; margin-top: 14px; }
  </style>
</head>
<body>
  <div class="app">
    <header class="header">
      <div class="brand">
        <svg width="42" height="42" viewBox="0 0 64 64" fill="none" aria-label="شعار الصقر">
          <path d="M8 38C20 34 28 22 36 10C39 20 45 25 58 24C49 33 44 41 44 54C35 47 23 46 8 38Z" fill="#e5b84b"/>
          <path d="M22 38L37 25L33 41L46 37L31 50L22 38Z" fill="#07110d"/>
        </svg>
        <div>
          <h1>شفرة فالكونز</h1>
          <small>تحدي تخمين صناع المحتوى</small>
        </div>
      </div>
      <button class="btn-ghost" type="button" onclick="toggleLeaderboard()">لوحة الصدارة</button>
    </header>

    <!-- شاشة البداية -->
    <section id="startScreen" class="panel">
      <h2>سجّل دخولك وابدأ التحدي</h2>
      <div class="row">
        <div>
          <label for="playerHandle">الاسم أو يوزر تويتر (X)</label>
          <input id="playerHandle" type="text" placeholder="@username أو اسمك" />
        </div>
        <div>
          <label for="timerSelect">مدة العداد لكل جولة</label>
          <select id="timerSelect">
            <option value="15" selected>15 ثانية</option>
            <option value="10">10 ثوانٍ</option>
          </select>
        </div>
      </div>
      <div class="actions">
        <button class="btn-primary" type="button" onclick="startGame()">ابدأ التحدي (3 جولات)</button>
        <label class="btn-ghost" style="display:inline-flex;align-items:center;gap:8px;margin:0;cursor:pointer;">
          رفع صور التلميح محلياً
          <input id="localImagesInput" type="file" accept="image/*" multiple class="hidden" onchange="handleLocalImages(event)" />
        </label>
      </div>
      <div style="margin-top:20px;">
        <small style="color:var(--muted);">فريق العمل:</small>
        <div class="credits">
          <span class="chip">@_ALJAZiii1</span>
          <span class="chip">@spaceforevervqd</span>
          <span class="chip">@xnurse0</span>
        </div>
      </div>
    </section>

    <!-- شاشة اللعب -->
    <section id="gameScreen" class="panel hidden">
      <div style="display:flex;justify-content:space-between;align-items:center;gap:10px;">
        <strong id="roundLabel">الجولة 1 من 3</strong>
        <strong id="timerText" style="color:var(--gold);">15s</strong>
      </div>
      <div class="timer-bar"><div id="timerFill" class="timer-fill"></div></div>

      <div class="clues">
        <div class="clue-box"><img id="clue1" alt="تلميح 1" /></div>
        <div class="clue-box"><img id="clue2" alt="تلميح 2" /></div>
      </div>

      <div class="row">
        <input id="guessInput" type="text" placeholder="اكتب اسم صانع المحتوى..." onkeydown="if(event.key==='Enter') submitGuess()" style="margin-bottom:0;" />
        <button class="btn-primary" type="button" onclick="submitGuess()">تأكيد الإجابة</button>
      </div>

      <div id="feedbackBox" class="feedback hidden"></div>
      <div id="revealCard" class="hidden" style="margin-top:12px;display:flex;align-items:center;gap:12px;">
        <img id="revealImg" alt="صورة الشخصية" style="width:72px;height:72px;border-radius:12px;object-fit:cover;" />
        <div>
          <div style="color:var(--muted);font-size:0.85rem;">الاسم الصحيح</div>
          <strong id="revealName" style="font-size:1.15rem;"></strong>
        </div>
        <button class="btn-gold" type="button" style="margin-right:auto;" onclick="nextRound()">الجولة التالية</button>
      </div>
    </section>

    <!-- شاشة النتائج -->
    <section id="resultScreen" class="panel hidden">
      <h2>نتيجتك في شفرة فالكونز</h2>
      <p id="summaryText" style="color:var(--gold);font-size:1.15rem;"></p>
      <div class="actions">
        <button class="btn-gold" type="button" onclick="downloadResultImage()">حفظ النتيجة كصورة</button>
        <button class="btn-primary" type="button" onclick="shareOnX()">مشاركة على تويتر (X)</button>
        <button class="btn-ghost" type="button" onclick="resetToStart()">لعب مرة أخرى</button>
      </div>
      <canvas id="resultCanvas" width="1080" height="620"></canvas>
    </section>

    <!-- لوحة الصدارة -->
    <section id="leaderboardScreen" class="panel hidden">
      <div style="display:flex;justify-content:space-between;align-items:center;">
        <h2 style="margin:0;">لوحة الصدارة</h2>
        <button class="btn-ghost" type="button" onclick="toggleLeaderboard()">إغلاق</button>
      </div>
      <table>
        <thead>
          <tr><th>المركز</th><th>المشارك</th><th>النقاط</th><th>الصحيحة</th></tr>
        </thead>
        <tbody id="leaderboardBody"></tbody>
      </table>
    </section>
  </div>

  <script>
    const CHARACTERS = [
      { name: "عثمان العنزي", aliases: ["عثمان", "عثمان العنزي"], portrait: "images/uthman_face.jpg", clues: ["images/uthman_1.jpg", "images/uthman_2.jpg"] },
      { name: "للي", aliases: ["للي", "ليلي"], portrait: "images/lilli_face.jpg", clues: ["images/lilli_1.jpg", "images/lilli_2.jpg"] },
      { name: "عادل الروقي", aliases: ["عادل", "عادل الروقي"], portrait: "images/adel_face.jpg", clues: ["images/adel_1.jpg", "images/adel_2.jpg"] },
      { name: "رايد الشمري", aliases: ["رايد", "رايد الشمري"], portrait: "images/rayed_face.jpg", clues: ["images/rayed_1.jpg", "images/rayed_2.jpg"] },
      { name: "محمد المكسيكي", aliases: ["المكسيكي", "محمد المكسيكي"], portrait: "images/mexican_face.jpg", clues: ["images/mexican_1.jpg", "images/mexican_2.jpg"] },
      { name: "كعيب", aliases: ["كعيب"], portrait: "images/kuaib_face.jpg", clues: ["images/kuaib_1.jpg", "images/kuaib_2.jpg"] },
      { name: "أبو السعد", aliases: ["ابو السعد", "أبو السعد"], portrait: "images/abualsaad_face.jpg", clues: ["images/abualsaad_1.jpg", "images/abualsaad_2.jpg"] },
      { name: "فواز", aliases: ["فواز"], portrait: "images/fawaz_face.jpg", clues: ["images/fawaz_1.jpg", "images/fawaz_2.jpg"] },
      { name: "الريس مساعد الدوسري", aliases: ["مساعد", "الريس", "مساعد الدوسري"], portrait: "images/musaed_face.jpg", clues: ["images/musaed_1.jpg", "images/musaed_2.jpg"] },
      { name: "عبادي", aliases: ["عبادي"], portrait: "images/abbadi_face.jpg", clues: ["images/abbadi_1.jpg", "images/abbadi_2.jpg"] },
      { name: "بندريتا", aliases: ["بندريتا", "بندر"], portrait: "images/badr_face.jpg", clues: ["images/badr_1.jpg", "images/badr_2.jpg"] },
      { name: "دربحه", aliases: ["دربحه"], portrait: "images/darbha_face.jpg", clues: ["images/darbha_1.jpg", "images/darbha_2.jpg"] },
      { name: "محمد أودين", aliases: ["اودين", "أودين", "محمد اودين"], portrait: "images/odin_face.jpg", clues: ["images/odin_1.jpg", "images/odin_2.jpg"] },
      { name: "عامر الشمري", aliases: ["عامر", "عامر الشمري"], portrait: "images/amer_face.jpg", clues: ["images/amer_1.jpg", "images/amer_2.jpg"] },
      { name: "أبو عمر", aliases: ["ابو عمر", "أبو عمر"], portrait: "images/abuomar_face.jpg", clues: ["images/abuomar_1.jpg", "images/abuomar_2.jpg"] },
      { name: "عزيز", aliases: ["عزيز"], portrait: "images/aziz_face.jpg", clues: ["images/aziz_1.jpg", "images/aziz_2.jpg"] },
      { name: "أبو عبير", aliases: ["ابو عبير", "أبو عبير"], portrait: "images/abuabeer_face.jpg", clues: ["images/abuabeer_1.jpg", "images/abuabeer_2.jpg"] },
      { name: "حمادة", aliases: ["حمادة", "حماده"], portrait: "images/hamada_face.jpg", clues: ["images/hamada_1.jpg", "images/hamada_2.jpg"] },
      { name: "صليح", aliases: ["صليح"], portrait: "images/sulayh_face.jpg", clues: ["images/sulayh_1.jpg", "images/sulayh_2.jpg"] },
      { name: "صالح أوبلز", aliases: ["صالح", "اوبلز", "أوبلز", "صالح اوبلز"], portrait: "images/oblez_face.jpg", clues: ["images/oblez_1.jpg", "images/oblez_2.jpg"] }
    ];

    const STORAGE_KEY = "falcons_cipher_leaderboard_v1";
    const uploadedMap = {};
    let currentPlayer = "";
    let duration = 15;
    let deck = [];
    let roundIndex = 0;
    let score = 0;
    let correctCount = 0;
    let timerId = null;
    let timeLeft = 15;
    let answered = false;

    const normalizeAr = (s) => (s || "")
      .toLowerCase()
      .replace(/[أإآ]/g, "ا")
      .replace(/ة/g, "ه")
      .replace(/ى/g, "ي")
      .replace(/[^\u0621-\u064Aa-z0-9\s]/g, "")
      .replace(/\s+/g, " ")
      .trim();

    function handleLocalImages(e) {
      for (const file of e.target.files) {
        uploadedMap[file.name.toLowerCase()] = URL.createObjectURL(file);
      }
      alert(`تم تحميل ${e.target.files.length} صورة محلياً.`);
    }

    function resolveSrc(path) {
      const base = path.split("/").pop().toLowerCase();
      return uploadedMap[base] || path;
    }

    function startGame() {
      const handle = document.getElementById("playerHandle").value.trim();
      if (!handle) {
        alert("اكتب اسمك أو يوزر تويتر أولاً.");
        return;
      }
      currentPlayer = handle;
      duration = Number(document.getElementById("timerSelect").value) || 15;
      deck = [...CHARACTERS].sort(() => Math.random() - 0.5).slice(0, 3);
      roundIndex = 0;
      score = 0;
      correctCount = 0;

      document.getElementById("startScreen").classList.add("hidden");
      document.getElementById("resultScreen").classList.add("hidden");
      document.getElementById("gameScreen").classList.remove("hidden");
      loadRound();
    }

    function loadRound() {
      answered = false;
      const item = deck[roundIndex];
      document.getElementById("roundLabel").textContent = `الجولة ${roundIndex + 1} من 3`;
      document.getElementById("clue1").src = resolveSrc(item.clues[0]);
      document.getElementById("clue2").src = resolveSrc(item.clues[1]);
      document.getElementById("guessInput").value = "";
      document.getElementById("guessInput").disabled = false;
      document.getElementById("feedbackBox").classList.add("hidden");
      document.getElementById("revealCard").classList.add("hidden");

      clearInterval(timerId);
      timeLeft = duration;
      updateTimerUI();
      timerId = setInterval(() => {
        timeLeft -= 0.25;
        if (timeLeft <= 0) {
          timeLeft = 0;
          clearInterval(timerId);
          finishRound(false, "انتهى الوقت! غلط عليكم، راجع الفلكناويتك.");
        }
        updateTimerUI();
      }, 250);
    }

    function updateTimerUI() {
      document.getElementById("timerText").textContent = `${Math.ceil(timeLeft)}s`;
      document.getElementById("timerFill").style.width = `${(timeLeft / duration) * 100}%`;
    }

    function submitGuess() {
      if (answered) return;
      const val = normalizeAr(document.getElementById("guessInput").value);
      if (!val) return;
      const item = deck[roundIndex];
      const targets = [item.name, ...(item.aliases || [])].map(normalizeAr);
      const isCorrect = targets.some(t => t === val || (val.length >= 3 && t.includes(val)));
      clearInterval(timerId);

      if (isCorrect) {
        score += 100 + Math.round(timeLeft * 5);
        correctCount += 1;
        finishRound(true, "صح عليكم! تخمين ممتاز.");
      } else {
        finishRound(false, "غلط عليكم! راجع الفلكناويتك.");
      }
    }

    function finishRound(isCorrect, msg) {
      answered = true;
      document.getElementById("guessInput").disabled = true;
      const fb = document.getElementById("feedbackBox");
      fb.textContent = msg;
      fb.className = `feedback ${isCorrect ? "ok" : "bad"}`;
      fb.classList.remove("hidden");

      const item = deck[roundIndex];
      document.getElementById("revealImg").src = resolveSrc(item.portrait);
      document.getElementById("revealName").textContent = item.name;
      document.getElementById("revealCard").classList.remove("hidden");
    }

    function nextRound() {
      roundIndex += 1;
      if (roundIndex < deck.length) {
        loadRound();
      } else {
        showResults();
      }
    }

    function showResults() {
      document.getElementById("gameScreen").classList.add("hidden");
      document.getElementById("resultScreen").classList.remove("hidden");
      document.getElementById("summaryText").textContent =
        `${currentPlayer} — النقاط: ${score} | الإجابات الصحيحة: ${correctCount} / 3`;
      saveLeaderboardEntry();
      drawResultCanvas();
    }

    function getLeaderboard() {
      try { return JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]"); }
      catch { return []; }
    }

    function saveLeaderboardEntry() {
      const list = getLeaderboard();
      list.push({ handle: currentPlayer, score, correct: correctCount, at: Date.now() });
      list.sort((a, b) => b.score - a.score || b.correct - a.correct);
      localStorage.setItem(STORAGE_KEY, JSON.stringify(list.slice(0, 30)));
      renderLeaderboard();
    }

    function renderLeaderboard() {
      const list = getLeaderboard();
      const body = document.getElementById("leaderboardBody");
      body.innerHTML = list.map((row, i) => `
        <tr class="${row.handle === currentPlayer ? "me" : ""}">
          <td>${i + 1}</td>
          <td>${escapeHtml(row.handle)}</td>
          <td>${row.score}</td>
          <td>${row.correct} / 3</td>
        </tr>
      `).join("") || `<tr><td colspan="4" style="color:var(--muted);">لا توجد نتائج مسجلة بعد.</td></tr>`;
    }

    function toggleLeaderboard() {
      renderLeaderboard();
      document.getElementById("leaderboardScreen").classList.toggle("hidden");
    }

    function drawResultCanvas() {
      const canvas = document.getElementById("resultCanvas");
      const ctx = canvas.getContext("2d");
      ctx.fillStyle = "#07110d";
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      ctx.strokeStyle = "#e5b84b";
      ctx.lineWidth = 6;
      ctx.strokeRect(24, 24, canvas.width - 48, canvas.height - 48);

      ctx.fillStyle = "#e5b84b";
      ctx.font = "bold 56px Tahoma, sans-serif";
      ctx.textAlign = "right";
      ctx.fillText("شفرة فالكونز", canvas.width - 70, 120);

      ctx.fillStyle = "#f3f8f5";
      ctx.font = "bold 44px Tahoma, sans-serif";
      ctx.fillText(`المشارك: ${currentPlayer}`, canvas.width - 70, 225);
      ctx.fillText(`النقاط: ${score}  |  الصحيحة: ${correctCount} / 3`, canvas.width - 70, 305);

      ctx.fillStyle = "#9eb7ab";
      ctx.font = "28px Tahoma, sans-serif";
      ctx.fillText("فريق العمل: @_ALJAZiii1  •  @spaceforevervqd  •  @xnurse0", canvas.width - 70, 535);
    }

    function downloadResultImage() {
      const link = document.createElement("a");
      link.download = "falcons-cipher-result.png";
      link.href = document.getElementById("resultCanvas").toDataURL("image/png");
      link.click();
    }

    function shareOnX() {
      const text = encodeURIComponent(
        `نتيجتي في لعبة شفرة فالكونز: ${score} نقطة (${correctCount}/3) 🦅\nفريق العمل: @_ALJAZiii1 @spaceforevervqd @xnurse0`
      );
      window.open(`https://twitter.com/intent/tweet?text=${text}`, "_blank", "noopener");
    }

    function resetToStart() {
      document.getElementById("resultScreen").classList.add("hidden");
      document.getElementById("startScreen").classList.remove("hidden");
    }

    function escapeHtml(str) {
      return String(str).replace(/[&<>"']/g, m => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[m]));
    }
  </script>
</body>
</html><img width="1526" height="2048" alt="IMG_8132" src="https://github.com/user-attachments/assets/02bf54ce-8905-4d4e-b3cd-90ec1cd10289" />
<img width="1982" height="2048" alt="IMG_8133" src="https://github.com/user-attachments/assets/dd06d3a0-4143-423c-8a7b-4f94bc45a734" />
<img width="1152" height="2048" alt="IMG_8128" src="https://github.com/user-attachments/assets/e11ec4dc-b286-4ba6-a8e4-da1a8204dc3b" />
<img width="834" height="649" alt="IMG_8134" src="https://github.com/user-attachments/assets/d9a8a588-b6b7-44e8-b71f-12d76a59fb88" />
<img width="2048" height="2046" alt="IMG_8131" src="https://github.com/user-attachments/assets/f1091a6f-c9d5-45b2-a6c3-5a0fce30c160" />
<img width="2048" height="1404" alt="IMG_8129" src="https://github.com/user-attachments/assets/7d3376c0-b3a5-4b35-b2a8-732f4612725a" />
<img width="2048" height="2048" alt="IMG_8127" src="https://github.com/user-attachments/assets/16f812d2-cf21-4185-937e-66167d9b84c0" />
<img width="2048" height="1823" alt="IMG_8130" src="https://github.com/user-attachments/assets/2dffbe7f-f665-4d92-9065-064121ca327d" />
<img width="1552" height="2048" alt="IMG_8123" src="https://github.com/user-attachments/assets/28fddee9-5bd6-4555-beba-7302aabdbe76" />
<img width="864" height="1152" alt="IMG_8115" src="https://github.com/user-attachments/assets/61efa431-9a44-44e0-b19c-1428624d7675" />
<img width="1213" height="2048" alt="IMG_8122" src="https://github.com/user-attachments/assets/32a8b57d-94f7-43b5-847b-17e9f6fb7af8" />
<img width="1152" height="2048" alt="IMG_8118" src="https://github.com/user-attachments/assets/e5505fcb-325b-4a35-9600-cd1e94df3f31" />
<img width="1561" height="2048" alt="IMG_8124" src="https://github.com/user-attachments/assets/baf191c4-0a8c-4237-aa38-0bc4ed159c51" />
<img width="1636" height="2048" alt="IMG_8117" src="https://github.com/user-attachments/assets/98948e36-1564-4d75-8fb2-bb40562e84f9" />
<img width="987" height="1227" alt="IMG_8121" src="https://github.com/user-attachments/assets/e0cc9036-4b2b-4028-b11e-b6ec5e1e0656" />
<img width="1320" height="1421" alt="IMG_2776" src="https://github.com/user-attachments/assets/25895e58-ebcd-49b8-a71b-cd4d04d04e24" />
<img width="1024" height="965" alt="IMG_2802" src="https://github.com/user-attachments/assets/b07a972b-506c-44d1-861c-4bf70a26d04d" />
<img width="2048" height="1794" alt="IMG_8116" src="https://github.com/user-attachments/assets/4d72bca2-f907-463e-9638-e66f27cba103" />
<img width="2048" height="2048" alt="IMG_8113" src="https://github.com/user-attachments/assets/acb0d65e-5c69-410d-8334-a486349b9347" />
<img width="2048" height="1753" alt="IMG_8114" src="https://github.com/user-attachments/assets/0584e77e-e583-4926-a90c-a2afe73c4871" />
<img width="512" height="512" alt="IMG_8112" src="https://github.com/user-attachments/assets/7b679c37-bb78-407e-aac9-3f01481f9fbd" />
<img width="1217" height="1305" alt="IMG_2788" src="https://github.com/user-attachments/assets/ad9ef546-511d-4544-ad34-babafc847d21" />
<img width="1024" height="1024" alt="IMG_8119" src="https://github.com/user-attachments/assets/d6de84f8-3835-43a8-b361-2fcb211c631e" />
<img width="1320" height="1182" alt="IMG_2801" src="https://github.com/user-attachments/assets/db6e4219-8ad3-46b0-8596-9a3a29ed3ef8" />
<img width="423" height="942" alt="IMG_2772" src="https://github.com/user-attachments/assets/6ac33036-46ce-4d63-885f-8f4354a84c68" />
<img width="1024" height="1024" alt="IMG_2794" src="https://github.com/user-attachments/assets/fd279a0d-102c-4ed3-b9f9-182d0b09d025" />
<img width="771" height="1371" alt="IMG_2766" src="https://github.com/user-attachments/assets/6f8319c2-e9b1-4d95-9fe2-cbaefc986125" />
<img width="751" height="718" alt="IMG_2754" src="https://github.com/user-attachments/assets/9e58cc8c-8c59-498e-825b-f5f282ab397e" />
<img width="1320" height="1604" alt="IMG_2771" src="https://github.com/user-attachments/assets/fa1be63f-16ff-446f-84d9-de84ad15fcef" />
<img width="918" height="1072" alt="IMG_2753" src="https://github.com/user-attachments/assets/bc878ba0-8c0a-4204-a617-9143249d9c86" />
<img width="945" height="1811" alt="IMG_2764" src="https://github.com/user-attachments/assets/22f339d4-bd82-4251-b44f-772c73007487" />
<img width="1320" height="2255" alt="IMG_2768" src="https://github.com/user-attachments/assets/20aaa7d9-971d-40fe-b3a2-6dccd025df6e" />
<img width="1491" height="1055" alt="IMG_2752" src="https://github.com/user-attachments/assets/e9f29568-71bf-4225-80c6-9994c77a18b5" />
<img width="2048" height="2048" alt="IMG_2666" src="https://github.com/user-attachments/assets/571d8790-5a9a-4464-bd68-f87604ff5a2a" />
<img width="1320" height="1276" alt="IMG_2762" src="https://github.com/user-attachments/assets/d31166de-7de7-40f9-acef-e1e2f46a628f" />
<img width="777" height="556" alt="IMG_2743" src="https://github.com/user-attachments/assets/875fab72-a5c9-4a44-8e68-dc72dd8257f6" />
<img width="1320" height="1123" alt="IMG_2736" src="https://github.com/user-attachments/assets/06b6f7bf-04ea-46f4-9d98-678471ea3971" />
<img width="2048" height="2036" alt="IMG_2663" src="https://github.com/user-attachments/assets/4a6226cf-0953-4f53-acde-8b305357e3af" />
<img width="1229" height="2048" alt="IMG_2665" src="https://github.com/user-attachments/assets/b7c19ed1-2129-423a-ad49-0e2b8055e4b7" />
<img width="2048" height="2048" alt="IMG_2660" src="https://github.com/user-attachments/assets/b9bd3ea8-302b-4c83-9320-d1a3bb5c3b8c" />
<img width="1280" height="2048" alt="IMG_2652" src="https://github.com/user-attachments/assets/73241eee-33ca-46ec-824d-3986a7df1a58" />
<img width="1402" height="1122" alt="IMG_2650" src="https://github.com/user-attachments/assets/cfddc345-cc33-4a17-b50b-c0d0e0df19d7" />
<img width="1802" height="2048" alt="IMG_2661" src="https://github.com/user-attachments/assets/9e506a34-fb8a-4fc7-b66c-1f8a2d5c915c" />
<img width="1365" height="2048" alt="IMG_2664" src="https://github.com/user-attachments/assets/95fd7d24-f58a-4de4-8451-79a719d31808" />
<img width="2048" height="2048" alt="IMG_2662" src="https://github.com/user-attachments/assets/369f2880-fff0-476a-954a-bb594ec4b2c9" />
<img width="1365" height="2048" alt="IMG_2654" src="https://github.com/user-attachments/assets/1e0163f4-a114-4707-a77e-17ef69fb2a1d" />
<img width="1152" height="864" alt="6AD851FF-B1CE-498F-8A6F-DA57DE3C9F74" src="https://github.com/user-attachments/assets/97f95e81-04da-4567-b682-f009465de7b5" />
<img width="1152" height="864" alt="B762C85A-BB9D-463E-8EE4-C46861A6B041" src="https://github.com/user-attachments/assets/061c48d0-751c-4cbf-8223-bd2c0fc33820" />
<img width="2048" height="2048" alt="IMG_2651" src="https://github.com/user-attachments/assets/cc76634b-78d6-4c90-9c71-767b6fbc53d9" />
<img width="1024" height="1024" alt="4B4FDFEE-0E54-4E1B-B920-99BB8FA03A5E" src="https://github.com/user-attachments/assets/12c23aaf-5b62-4a09-a869-b31fee331465" />
<img width="1182" height="832" alt="EDE13A6D-5094-45D1-BBC3-9267852BE4A8" src="https://github.com/user-attachments/assets/86f6a8db-1791-4be7-8bd1-03612356aef7" />
<img width="1477" height="672" alt="40F16489-6FCA-4675-A7E4-C54F2D45C3CF" src="https://github.com/user-attachments/assets/c8e5f761-903b-427e-a0be-767750ad8803" />
<img width="1536" height="2048" alt="IMG_2653" src="https://github.com/user-attachments/assets/c6c11688-b279-485b-a8be-f3c0a88bb5f0" />
<img width="864" height="1151" alt="D31D494E-9E60-422C-ABC5-1EF9B210C1D6" src="https://github.com/user-attachments/assets/c79bd0c5-f32e-4e1d-ab22-12f451c71d74" />
<img width="1152" height="864" alt="31C9660F-F2A2-4791-ACBE-A4E8D57C2F14" src="https://github.com/user-attachments/assets/02b427af-50c1-48e5-82cd-5ee5558cb1fd" />
<img width="1024" height="1024" alt="FA7B2120-9344-4E46-A9C0-21E684E9ACCA" src="https://github.com/user-attachments/assets/97ce564d-3f80-4990-9128-3a95a6d9e660" />
<img width="1152" height="2048" alt="IMG_2646" src="https://github.com/user-attachments/assets/d8e4888f-402f-4678-8518-e15a850d30b4" />
<img width="2048" height="2048" alt="IMG_2647" src="https://github.com/user-attachments/assets/d999ce70-b69c-4321-9625-43fc6757bffa" />
<img width="1402" height="1122" alt="IMG_2649" src="https://github.com/user-attachments/assets/8941c308-e0fb-4b55-9723-5869eba39f1d" />

title: Creating a GitHub Pages site
intro: 'You can create a {% data variables.product.prodname_pages %} site in a new or existing repository.'
redirect_from:
  - /articles/creating-pages-manually
  - /articles/creating-project-pages-manually
  - /articles/creating-project-pages-from-the-command-line
  - /articles/creating-project-pages-using-the-command-line
  - /articles/creating-a-github-pages-site
  - /github/working-with-github-pages/creating-a-github-pages-site
product: '{% data reusables.gated-features.pages %}'
versions:
  fpt: '*'
  ghes: '*'
  ghec: '*'
shortTitle: Create a GitHub Pages site
category:
  - Set up a GitHub Pages site
---



## Creating a repository for your site

{% data reusables.pages.new-or-existing-repo %}

{% data reusables.repositories.create_new %}
{% data reusables.repositories.owner-drop-down %}
{% indented_data_reference reusables.pages.emu-org-only spaces=3 %}
{% data reusables.pages.create-repo-name %}
{% data reusables.repositories.choose-repo-visibility %}
{% data reusables.repositories.initialize-with-readme %}
{% data reusables.repositories.create-repo %}

## Creating your site

{% data reusables.pages.must-have-repo-first %}
{% data reusables.pages.private_pages_are_public_warning %}
{% data reusables.pages.navigate-site-repo %}
1. Decide which publishing source you want to use. See [AUTOTITLE](/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
1. Create the entry file for your site. {% data variables.product.prodname_pages %} will look for an `index.html`, `index.md`, or `README.md` file as the entry file for your site.

   If your publishing source is a branch and folder, the entry file must be at the top level of the source folder on the source branch. For example, if your publishing source is the `/docs` folder on the `main` branch, your entry file must be located in the `/docs` folder on a branch called `main`.

   If your publishing source is a {% data variables.product.prodname_actions %} workflow, the artifact that you deploy must include the entry file at the top level of the artifact. Instead of adding the entry file to your repository, you may choose to have your {% data variables.product.prodname_actions %} workflow generate your entry file when the workflow runs.
1. Configure your publishing source. See [AUTOTITLE](/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
{% data reusables.pages.check-workflow-run %}

## Viewing your published site

{% data reusables.repositories.sidebar-settings %}
{% data reusables.pages.sidebar-pages %}
{%- ifversion ghec %}
1. Optionally, if you're publishing a project site from a private or internal repository, choose the visibility for your site. Under "{% data variables.product.prodname_pages %}," select the visibility dropdown menu, then select public or private.
   ![Screenshot of Pages settings for a repository. The visibility dropdown, currently set to "Private," is outlined in dark orange.](/assets/images/help/pages/public-or-private-visibility.png)
   {% indented_data_reference reusables.pages.privately-publish-ghec-only spaces=3 %}
{%- endif %}
1. To see your published site, under "{% data variables.product.prodname_pages %}," click **{% octicon "link-external" aria-hidden="true" aria-label="link-external" %} Visit site**.

{% data reusables.pages.twenty-minutes-to-publish %}
{% data reusables.pages.admin-must-push %}

## Static site generators

{% data variables.product.prodname_pages %} publishes any static files that you push to your repository. You can create your own static files or use a static site generator to build your site for you. You can also customize your own build process locally or on another server.

If you use a custom build process or a static site generator other than Jekyll, you can write a {% data variables.product.prodname_actions %} workflow to build and publish your site. {% data variables.product.github %} provides workflow templates for several static site generators. For more information, see [AUTOTITLE](/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

If you publish your site from a source branch, {% data variables.product.prodname_pages %} will use Jekyll to build your site by default. If you want to use a static site generator other than Jekyll, we recommend that you write a {% data variables.product.prodname_actions %} to build and publish your site instead. Otherwise, disable the Jekyll build process by creating an empty file called `.nojekyll` in the root of your publishing source, then follow your static site generator's instructions to build your site locally.

>[!NOTE] {% data variables.product.prodname_pages %} does not support server-side languages such as PHP, Ruby, or Python.

## MIME types on {% data variables.product.prodname_pages %}

A MIME type is a header that a server sends to a browser, providing information about the nature and format of the files the browser requested. {% data variables.product.prodname_pages %} supports more than 750 MIME types across thousands of file extensions. The list of supported MIME types is generated from the [mime-db project](https://github.com/jshttp/mime-db).

While you can't specify custom MIME types on a per-file or per-repository basis, you can add or modify MIME types for use on {% data variables.product.prodname_pages %}. For more information, see [the mime-db contributing guidelines](https://github.com/jshttp/mime-db#adding-custom-media-types).

## Next steps

You can add more pages to your site by creating more new files. Each file will be available on your site in the same directory structure as your publishing source. For example, if the publishing source for your project site is the `gh-pages` branch, and you create a new file called `/about/contact-us.md` on the `gh-pages` branch, the file will be available at {% ifversion fpt or ghec %}`https://<user>.github.io/<repository>/{% else %}`http(s)://<hostname>/pages/<username>/<repository>/{% endif %}about/contact-us.html`.

You can also add a theme to customize your site’s look and feel. For more information, see [AUTOTITLE](/pages/setting-up-a-github-pages-site-with-jekyll/adding-a-theme-to-your-github-pages-site-using-jekyll).

## Further reading

* [AUTOTITLE](/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll).
* [AUTOTITLE](/pages/setting-up-a-github-pages-site-with-jekyll/troubleshooting-jekyll-build-errors-for-github-pages-sites)
* [AUTOTITLE](/pull-requests/how-tos/commit-changes/managing-branches-within-your-repository)
* [AUTOTITLE](/repositories/working-with-files/managing-files/creating-new-files)
* [AUTOTITLE](/pages/getting-started-with-github-pages/troubleshooting-404-errors-for-github-pages-sites)
