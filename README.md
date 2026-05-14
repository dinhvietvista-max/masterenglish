<!DOCTYPE html>
<html lang="vi" data-theme="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Guru Grammar Pro - Vista Learning Hub</title>
  <style>
    :root {
      --orange: #f97316;
      --orange-2: #fb923c;
      --orange-dark: #ea580c;
      --blue: #0f172a;
      --text: #1e293b;
      --muted: #64748b;
      --bg: #f8fafc;
      --card: rgba(255,255,255,.94);
      --soft: #f8fafc;
      --border: #e2e8f0;
      --green: #16a34a;
      --green-soft: #dcfce7;
      --red: #dc2626;
      --red-soft: #fee2e2;
      --yellow: #f59e0b;
      --shadow: 0 20px 55px rgba(15, 23, 42, 0.10);
      --radius-xl: 28px;
      --radius-lg: 22px;
      --radius-md: 16px;
    }

    [data-theme="dark"] {
      --blue: #f8fafc;
      --text: #e2e8f0;
      --muted: #94a3b8;
      --bg: #020617;
      --card: rgba(15,23,42,.94);
      --soft: #111827;
      --border: #334155;
      --shadow: 0 20px 55px rgba(0, 0, 0, 0.28);
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }

    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      color: var(--text);
      min-height: 100vh;
      background:
        radial-gradient(circle at top left, rgba(249,115,22,.14), transparent 32%),
        radial-gradient(circle at 90% 10%, rgba(59,130,246,.10), transparent 28%),
        linear-gradient(135deg, #fff7ed 0%, #ffffff 42%, #eff6ff 100%);
    }

    [data-theme="dark"] body {
      background:
        radial-gradient(circle at top left, rgba(249,115,22,.15), transparent 32%),
        radial-gradient(circle at 90% 10%, rgba(59,130,246,.12), transparent 28%),
        linear-gradient(135deg, #020617 0%, #0f172a 56%, #111827 100%);
    }

    header {
      padding: 14px 18px;
      border-bottom: 1px solid var(--border);
      background: var(--card);
      backdrop-filter: blur(14px);
      position: relative;
      z-index: 10;
    }

    .header-inner {
      max-width: 1240px;
      margin: auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    .brand { display: flex; align-items: center; gap: 12px; min-width: 0; }

    .logo {
      width: 46px;
      height: 46px;
      border-radius: 17px;
      display: grid;
      place-items: center;
      background: linear-gradient(135deg, var(--orange), var(--orange-2));
      color: white;
      font-weight: 900;
      font-size: 22px;
      box-shadow: 0 12px 26px rgba(249,115,22,.26);
      flex: none;
    }

    h1 { margin: 0; font-size: clamp(22px, 3vw, 34px); line-height: 1.1; letter-spacing: -0.7px; color: var(--blue); }
    .brand small { display: block; margin-top: 4px; color: var(--muted); line-height: 1.4; }

    button, select, input { font-family: inherit; }
    button {
      border: 0;
      cursor: pointer;
      border-radius: 999px;
      padding: 11px 15px;
      font-weight: 900;
      font-size: 14px;
      transition: .18s ease;
      user-select: none;
    }
    button:active { transform: scale(.98); }
    button:disabled { cursor: not-allowed; opacity: .76; }

    .header-actions { display: flex; gap: 8px; flex-wrap: wrap; justify-content: flex-end; }
    .primary { color: white; background: linear-gradient(135deg, var(--orange), var(--orange-2)); box-shadow: 0 12px 26px rgba(249,115,22,.23); }
    .primary:hover { filter: brightness(.98); transform: translateY(-1px); }
    .secondary { color: var(--text); background: var(--soft); border: 1px solid var(--border); }
    .secondary:hover { filter: brightness(.97); transform: translateY(-1px); }
    .danger { color: #991b1b; background: #fee2e2; border: 1px solid #fecaca; }
    .ghost { color: var(--muted); background: transparent; border: 1px dashed var(--border); }

    main { max-width: 1240px; margin: 18px auto 56px; padding: 0 18px; }

    .hero-stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; margin-bottom: 14px; }
    .stat-card { background: var(--card); border: 1px solid var(--border); border-radius: 22px; padding: 14px; box-shadow: 0 10px 28px rgba(15,23,42,.06); }
    .stat-card b { display: block; color: var(--orange-dark); font-size: 24px; line-height: 1; margin-bottom: 5px; }
    .stat-card span { color: var(--muted); font-size: 13px; }

    .nav-tabs { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 14px; }
    .tab-btn { background: var(--card); color: var(--text); border: 1px solid var(--border); box-shadow: 0 8px 20px rgba(15,23,42,.05); }
    .tab-btn.active { background: var(--orange); color: white; border-color: var(--orange); }

    .layout { display: grid; grid-template-columns: 320px 1fr; gap: 16px; align-items: start; }
    .panel, .card { background: var(--card); border: 1px solid var(--border); border-radius: var(--radius-xl); box-shadow: var(--shadow); }
    .panel { padding: 16px; position: sticky; top: 16px; }
    .panel h2, .card h2 { margin: 0 0 14px; color: var(--blue); font-size: 20px; }

    .field-label { display: block; font-weight: 900; font-size: 13px; color: var(--blue); margin: 13px 0 7px; }
    select, input { width: 100%; border: 1px solid var(--border); background: var(--soft); color: var(--text); border-radius: 15px; padding: 11px 12px; outline: none; font-size: 14px; }
    select:focus, input:focus { border-color: #fdba74; box-shadow: 0 0 0 4px rgba(249,115,22,.14); }

    .btn-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 9px; margin-top: 13px; }
    .score-box { margin-top: 14px; display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; }
    .score-item { border: 1px solid var(--border); background: var(--soft); border-radius: 16px; padding: 10px 6px; text-align: center; }
    .score-item b { display: block; font-size: 20px; color: var(--orange-dark); }
    .score-item span { font-size: 12px; color: var(--muted); }
    .progress-wrap { margin-top: 12px; height: 12px; border-radius: 999px; background: var(--soft); border: 1px solid var(--border); overflow: hidden; }
    .progress-bar { height: 100%; width: 0%; background: linear-gradient(90deg, var(--orange), var(--orange-2)); transition: width .25s ease; }
    .mini-note { margin: 12px 0 0; color: var(--muted); font-size: 13px; line-height: 1.5; }

    .view { display: none; }
    .view.active { display: block; animation: fadeIn .22s ease; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }

    .quiz-card { padding: 20px; min-height: 510px; }
    .top-row { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; margin-bottom: 14px; }
    .badges { display: flex; gap: 7px; flex-wrap: wrap; }
    .badge { display: inline-flex; align-items: center; border-radius: 999px; padding: 7px 10px; font-size: 12px; font-weight: 900; background: var(--soft); color: var(--muted); border: 1px solid var(--border); }
    .badge.orange { background: #fff7ed; color: #c2410c; border-color: #fed7aa; }
    .badge.green { background: #dcfce7; color: #166534; border-color: #86efac; }
    .question-number { color: var(--muted); font-weight: 900; font-size: 13px; }

    .question-box { background: linear-gradient(135deg, #fff7ed, #ffffff); border: 1px solid #fed7aa; border-radius: 24px; padding: 18px; margin-bottom: 14px; position: relative; overflow: hidden; }
    [data-theme="dark"] .question-box { background: linear-gradient(135deg, rgba(249,115,22,.14), rgba(15,23,42,.7)); }
    .question-type { color: var(--orange-dark); font-weight: 900; font-size: 13px; margin-bottom: 8px; }
    .question-text { white-space: pre-line; font-size: clamp(19px, 2.35vw, 28px); line-height: 1.36; font-weight: 900; color: var(--blue); }
    .prompt-vi { color: var(--muted); margin-top: 10px; line-height: 1.5; font-size: 14px; }

    .options { display: grid; grid-template-columns: repeat(2, 1fr); gap: 11px; margin: 14px 0; }
    .option-btn { background: var(--soft); color: var(--text); border: 1px solid var(--border); border-radius: 18px; text-align: left; line-height: 1.45; font-weight: 800; padding: 15px; min-height: 72px; }
    .option-btn:hover:not(:disabled) { background: #fff7ed; border-color: #fdba74; transform: translateY(-1px); }
    .option-btn.correct { background: var(--green-soft); color: #166534; border-color: #86efac; }
    .option-btn.wrong { background: var(--red-soft); color: #991b1b; border-color: #fecaca; }

    .answer-box { display: none; margin-top: 14px; border: 1px solid #bbf7d0; background: #f0fdf4; border-radius: 22px; padding: 16px; line-height: 1.58; color: #166534; }
    .answer-box.show { display: block; animation: fadeIn .2s ease; }
    .answer-main { font-size: 17px; color: #0f172a; font-weight: 900; margin-bottom: 6px; }
    .action-row { display: flex; gap: 9px; flex-wrap: wrap; margin-top: 14px; }

    .section-card { padding: 18px; }
    .theory-grid, .vocab-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 14px; }
    .theory-card, .vocab-card { padding: 17px; background: var(--card); border: 1px solid var(--border); border-radius: 22px; box-shadow: 0 10px 25px rgba(15,23,42,.06); }
    .theory-card h3, .vocab-card h3 { margin: 0 0 8px; color: var(--orange-dark); font-size: 18px; }
    .theory-card p, .theory-card li, .vocab-card p { color: var(--muted); line-height: 1.5; font-size: 14px; }
    .rule { background: var(--soft); border: 1px solid var(--border); border-radius: 15px; padding: 10px; margin: 10px 0; font-weight: 800; color: var(--text); }
    .tag-list { display: flex; gap: 7px; flex-wrap: wrap; margin-top: 9px; }
    .tag { border-radius: 999px; background: var(--soft); border: 1px solid var(--border); color: var(--muted); padding: 5px 8px; font-size: 12px; font-weight: 800; }

    .flash-card { padding: 24px; text-align: center; min-height: 390px; display: grid; place-items: center; }
    .flash-inner { max-width: 780px; width: 100%; border: 1px solid #fed7aa; background: linear-gradient(135deg, #fff7ed, #ffffff); border-radius: 30px; padding: 30px; }
    [data-theme="dark"] .flash-inner { background: linear-gradient(135deg, rgba(249,115,22,.14), rgba(15,23,42,.7)); }
    .flash-topic { display: inline-block; background: var(--orange); color: white; padding: 7px 12px; border-radius: 999px; font-weight: 900; font-size: 12px; margin-bottom: 12px; }
    .flash-question { font-size: clamp(24px, 4vw, 40px); line-height: 1.25; font-weight: 900; color: var(--blue); }
    .flash-answer { display: none; margin-top: 18px; color: var(--green); font-weight: 900; font-size: 19px; line-height: 1.5; }
    .flash-answer.show { display: block; }

    .exam-grid { display: grid; gap: 12px; }
    .exam-item { background: var(--card); border: 1px solid var(--border); border-radius: 20px; padding: 15px; }
    .exam-item h3 { margin: 0 0 10px; color: var(--blue); font-size: 16px; line-height: 1.45; }
    .exam-options { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; }
    .exam-options button { border-radius: 14px; padding: 10px; background: var(--soft); color: var(--text); border: 1px solid var(--border); text-align: left; }
    .exam-options button.selected { background: var(--orange); color: white; border-color: var(--orange); }
    .exam-options button.correct { background: var(--green-soft); color: #166534; border-color: #86efac; }
    .exam-options button.wrong { background: var(--red-soft); color: #991b1b; border-color: #fecaca; }
    .exam-result { display: none; margin-bottom: 14px; padding: 14px; border-radius: 18px; background: #f0fdf4; border: 1px solid #bbf7d0; color: #166534; font-weight: 800; line-height: 1.55; }
    .exam-result.show { display: block; }
    .timer-badge { display: inline-flex; align-items: center; gap: 6px; padding: 8px 12px; border-radius: 999px; background: var(--blue); color: white; font-weight: 900; font-size: 13px; }

    .history-list { display: grid; gap: 9px; max-height: 320px; overflow: auto; padding-right: 3px; }
    .history-item { border: 1px solid var(--border); background: var(--soft); border-radius: 16px; padding: 11px; line-height: 1.45; font-size: 13px; }
    .history-item b { color: var(--orange-dark); }
    .empty { color: var(--muted); text-align: center; padding: 16px; background: var(--soft); border: 1px dashed var(--border); border-radius: 16px; }
    .progress-panel { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 12px; }
    .big-metric { padding: 18px; border-radius: 22px; background: var(--soft); border: 1px solid var(--border); }
    .big-metric b { display: block; font-size: 30px; color: var(--orange-dark); margin-bottom: 4px; }
    .big-metric span { color: var(--muted); }

    .toast { position: fixed; right: 18px; bottom: 18px; background: var(--blue); color: white; padding: 12px 14px; border-radius: 16px; box-shadow: var(--shadow); opacity: 0; transform: translateY(8px); pointer-events: none; transition: .25s ease; z-index: 99; max-width: 320px; font-weight: 800; line-height: 1.45; }
    .toast.show { opacity: 1; transform: translateY(0); }
    .footer-note { color: var(--muted); text-align: center; font-size: 13px; margin-top: 20px; }

    @media (max-width: 960px) {
      .header-inner, .layout { display: grid; grid-template-columns: 1fr; }
      .header-actions { justify-content: flex-start; }
      .panel { position: static; }
      .brand small { display: none; }
      .hero-stats { grid-template-columns: repeat(2, 1fr); }
    }

    @media (max-width: 640px) {
      header { padding: 12px 14px; }
      main { padding: 0 12px; margin-top: 12px; }
      .btn-grid, .score-box, .options, .exam-options, .hero-stats { grid-template-columns: 1fr; }
      .quiz-card, .flash-card { padding: 16px; }
      .flash-inner { padding: 22px; }
      .brand { align-items: flex-start; }
      .logo { width: 38px; height: 38px; border-radius: 13px; font-size: 19px; }
      .header-actions button { width: 100%; }
      .tab-btn { flex: 1 1 auto; }
    }
  </style>
</head>
<body>
  <header>
    <div class="header-inner">
      <div class="brand">
        <div class="logo">V</div>
        <div>
          <h1>Guru Grammar <span style="color:var(--orange)">Pro</span></h1>
          <small>Vista Learning Hub · Ôn thi vào 10 THPT · Ngữ pháp, từ vựng, mini test, flashcard và tiến độ học tập</small>
        </div>
      </div>
      <div class="header-actions">
        <button class="secondary" onclick="toggleTheme()">🌓 Sáng/Tối</button>
        <button class="secondary" onclick="speakQuestion()">🔊 Đọc câu</button>
        <button class="primary" onclick="showView('quiz')">Học ngay</button>
      </div>
    </div>
  </header>

  <main>
    <div class="hero-stats">
      <div class="stat-card"><b id="statTotal">0</b><span>Tổng câu hỏi có thể luyện</span></div>
      <div class="stat-card"><b>12</b><span>Chuyên đề ngữ pháp trọng tâm</span></div>
      <div class="stat-card"><b id="statVocab">0</b><span>Từ vựng/cụm từ trọng điểm</span></div>
      <div class="stat-card"><b id="statAccuracyTop">0%</b><span>Tỉ lệ chính xác</span></div>
    </div>

    <div class="nav-tabs">
      <button class="tab-btn active" data-view="quiz" onclick="showView('quiz')">🧠 Luyện tập</button>
      <button class="tab-btn" data-view="theory" onclick="showView('theory')">📘 Lý thuyết</button>
      <button class="tab-btn" data-view="vocab" onclick="showView('vocab')">📚 Từ vựng</button>
      <button class="tab-btn" data-view="flash" onclick="showView('flash')">⚡ Flashcard</button>
      <button class="tab-btn" data-view="exam" onclick="showView('exam')">📝 Mini Test</button>
      <button class="tab-btn" data-view="progress" onclick="showView('progress')">📊 Tiến độ</button>
    </div>

    <div class="layout">
      <aside class="panel">
        <h2>⚙️ Bộ lọc</h2>

        <label class="field-label" for="modeSelect">Ngân hàng</label>
        <select id="modeSelect" onchange="refreshAfterFilter()">
          <option value="all">Tất cả</option>
          <option value="grammar">Ngữ pháp</option>
          <option value="vocab">Từ vựng</option>
        </select>

        <label class="field-label" for="topicSelect">Chuyên đề</label>
        <select id="topicSelect" onchange="refreshAfterFilter()">
          <option value="all">Tất cả chuyên đề</option>
        </select>

        <label class="field-label" for="levelSelect">Mức độ</label>
        <select id="levelSelect" onchange="refreshAfterFilter()">
          <option value="all">Tất cả</option>
          <option value="Nhận biết">Nhận biết</option>
          <option value="Thông hiểu">Thông hiểu</option>
          <option value="Vận dụng">Vận dụng</option>
          <option value="Từ vựng">Từ vựng</option>
        </select>

        <label class="field-label" for="searchInput">Tìm kiếm</label>
        <input id="searchInput" placeholder="VD: wish, passive, since, pollution..." oninput="refreshSearch()" />

        <label class="field-label" for="examSize">Số câu mini test</label>
        <select id="examSize">
          <option value="10">10 câu</option>
          <option value="20" selected>20 câu</option>
          <option value="40">40 câu</option>
        </select>

        <div class="btn-grid">
          <button class="primary" onclick="nextQuestion()">🎲 Random</button>
          <button class="secondary" onclick="showAnswer()">👀 Đáp án</button>
          <button class="secondary" onclick="newFlashcard()">⚡ Thẻ mới</button>
          <button class="danger" onclick="resetProgress()">↺ Xóa điểm</button>
        </div>

        <div class="score-box">
          <div class="score-item"><b id="correctCount">0</b><span>Đúng</span></div>
          <div class="score-item"><b id="wrongCount">0</b><span>Sai</span></div>
          <div class="score-item"><b id="accuracy">0%</b><span>Tỉ lệ</span></div>
        </div>
        <div class="progress-wrap"><div id="progressBar" class="progress-bar"></div></div>
        <p class="mini-note">Phím tắt: 1-4 chọn A-D, Enter sang câu mới, H xem đáp án. Điểm được lưu trên trình duyệt.</p>
      </aside>

      <section>
        <div id="quizView" class="view active">
          <div class="card quiz-card">
            <div class="top-row">
              <div class="badges">
                <span class="badge orange" id="topicBadge">Chủ đề</span>
                <span class="badge" id="levelBadge">Mức độ</span>
                <span class="badge green" id="modeBadge">A/B/C/D</span>
              </div>
              <div class="question-number" id="questionNumber">Câu #1</div>
            </div>

            <div class="question-box">
              <div class="question-type" id="questionType">Mark the letter A, B, C or D to indicate the correct answer.</div>
              <div class="question-text" id="questionText">Đang tải câu hỏi...</div>
              <div class="prompt-vi" id="promptVi">Chọn đáp án đúng nhất. App tự chấm và hiện giải thích.</div>
            </div>

            <div id="optionsBox" class="options"></div>

            <div id="answerBox" class="answer-box">
              <div class="answer-main" id="answerMain"></div>
              <div id="explainText"></div>
            </div>

            <div class="action-row">
              <button class="primary" onclick="nextQuestion()">Câu tiếp theo</button>
              <button class="secondary" onclick="speakQuestion()">Đọc câu hỏi</button>
              <button class="secondary" onclick="showAnswer()">Xem đáp án</button>
              <button class="ghost" onclick="bookmarkQuestion()">☆ Lưu câu</button>
            </div>
          </div>

          <div class="card section-card" style="margin-top:14px">
            <h2>📌 Lịch sử làm bài</h2>
            <div id="historyList" class="history-list"><div class="empty">Chưa có câu hỏi nào.</div></div>
          </div>
        </div>

        <div id="theoryView" class="view">
          <div class="card section-card">
            <h2>📘 Guru Grammar Theory Map</h2>
            <div id="theoryGrid" class="theory-grid"></div>
          </div>
        </div>

        <div id="vocabView" class="view">
          <div class="card section-card">
            <div class="top-row">
              <h2 style="margin:0">📚 Vocabulary Bank - Vào 10</h2>
              <button class="primary" onclick="startVocabQuiz()">Luyện từ vựng</button>
            </div>
            <div id="vocabGrid" class="vocab-grid"></div>
          </div>
        </div>

        <div id="flashView" class="view">
          <div class="card flash-card">
            <div class="flash-inner">
              <div class="flash-topic" id="flashTopic">Chủ đề</div>
              <div class="flash-question" id="flashQuestion">Bấm “Thẻ mới” để luyện phản xạ.</div>
              <div class="flash-answer" id="flashAnswer">Đáp án</div>
              <div class="action-row" style="justify-content:center">
                <button class="primary" onclick="newFlashcard()">Thẻ mới</button>
                <button class="secondary" onclick="toggleFlashAnswer()">Lật thẻ</button>
                <button class="secondary" onclick="speakFlash()">Đọc thẻ</button>
              </div>
            </div>
          </div>
        </div>

        <div id="examView" class="view">
          <div class="card section-card">
            <div class="top-row">
              <h2 style="margin:0">📝 Mini Test Generator</h2>
              <span class="timer-badge" id="examTimer">⏱ Chưa bắt đầu</span>
              <div class="action-row" style="margin:0">
                <button class="primary" onclick="createExam(true)">Tạo đề mới</button>
                <button class="secondary" onclick="submitExam()">Nộp bài</button>
              </div>
            </div>
            <div id="examResult" class="exam-result"></div>
            <div id="examGrid" class="exam-grid"></div>
          </div>
        </div>

        <div id="progressView" class="view">
          <div class="card section-card">
            <h2>📊 Bảng tiến độ học tập</h2>
            <div class="progress-panel">
              <div class="big-metric"><b id="progressDone">0</b><span>Tổng câu đã làm</span></div>
              <div class="big-metric"><b id="progressAccuracy">0%</b><span>Tỉ lệ đúng</span></div>
              <div class="big-metric"><b id="progressStreak">0</b><span>Chuỗi đúng hiện tại</span></div>
              <div class="big-metric"><b id="progressBest">0</b><span>Chuỗi đúng cao nhất</span></div>
            </div>
            <div style="margin-top:14px">
              <h2>Câu đã lưu</h2>
              <div id="bookmarkList" class="history-list"><div class="empty">Chưa lưu câu nào.</div></div>
            </div>
          </div>
        </div>

        <div class="footer-note">© Vista Learning Hub · Guru Grammar Pro · Bản deploy chính thức · HTML/CSS/JavaScript thuần.</div>
      </section>
    </div>
  </main>

  <div id="toast" class="toast"></div>

  <script>
    const topics = [
      { id:'Tenses', name:'Thì động từ', rule:'Xác định thì dựa vào dấu hiệu thời gian, bản chất hành động và quan hệ trước - sau giữa các hành động.', formula:['Present simple: S + V(s/es)', 'Present continuous: S + am/is/are + V-ing', 'Present perfect: S + have/has + V3/ed', 'Past perfect: S + had + V3/ed'], examples:['She usually goes to school by bike.', 'Look! They are playing football.', 'I have learned English since 2020.'], errors:['Since + mốc thời gian, for + khoảng thời gian.', 'Không dùng hiện tại tiếp diễn với every day.', 'Hành động xảy ra trước trong quá khứ thường dùng past perfect.'] },
      { id:'Passive', name:'Câu bị động', rule:'Đưa tân ngữ của câu chủ động lên làm chủ ngữ, dùng be theo thì và động từ chính ở V3/ed.', formula:['Active: S + V + O', 'Passive: O + be + V3/ed + by S', 'Modal passive: S + modal + be + V3/ed'], examples:['Rice is grown in Vietnam.', 'This school was built in 2010.', 'The room must be cleaned.'], errors:['Không dùng by people khi chủ thể quá chung.', 'Bị động tiếp diễn: be + being + V3/ed.', 'Have/get something done là cấu trúc sai khiến bị động.'] },
      { id:'Reported Speech', name:'Câu tường thuật', rule:'Khi chuyển sang gián tiếp cần đổi đại từ, lùi thì, đổi trạng từ thời gian/nơi chốn và chuyển câu hỏi về trật tự câu kể.', formula:['said that + clause', 'asked + O + wh-word + S + V', 'told + O + (not) to V'], examples:['He said that he was tired.', 'She asked me where I lived.', 'The teacher told us not to make noise.'], errors:['Câu hỏi gián tiếp không đảo did/does/is lên trước chủ ngữ.', 'Will → would, can → could, am/is → was.', 'Tomorrow → the next day.'] },
      { id:'Conditional & Wish', name:'Điều kiện & câu ước', rule:'Điều kiện loại 1 nói khả năng thật; loại 2 nói hiện tại trái thực tế; loại 3 nói quá khứ trái thực tế; wish diễn tả điều ước/trái thực tế.', formula:['Type 1: If + S + V(s/es), S + will + V', 'Type 2: If + S + V2/ed, S + would/could + V', 'Wish present: S + wish + S + V2/ed/were', 'Wish past: S + wish + S + had + V3/ed'], examples:['If it rains, we will stay home.', 'If I were you, I would study harder.', 'I wish I could speak English fluently.'], errors:['Không dùng will trong mệnh đề if loại 1.', 'If I were you là mẫu chuẩn.', 'Wish quá khứ dùng had + V3/ed.'] },
      { id:'Relative Clauses', name:'Mệnh đề quan hệ', rule:'Dùng đại từ quan hệ để bổ nghĩa danh từ đứng trước: who cho người, which cho vật, where cho nơi chốn, when cho thời gian, whose chỉ sở hữu.', formula:['N + who/which/that + V', 'N + whom/which/that + S + V', 'N + where/when + S + V'], examples:['The man who lives next door is kind.', 'This is the book which I bought.', 'The city where I was born is beautiful.'], errors:['Sau where/when thường là mệnh đề đủ chủ vị.', 'Đại từ quan hệ làm tân ngữ có thể lược bỏ.', 'Rút gọn chủ động dùng V-ing, bị động dùng V3/ed.'] },
      { id:'Comparison', name:'So sánh', rule:'So sánh hơn dùng -er/more; so sánh nhất dùng the -est/the most; có các cấu trúc tương đương hay gặp trong viết lại câu.', formula:['Short adj: adj-er than', 'Long adj: more + adj + than', 'Superlative: the + adj-est/the most + adj', 'The + comparative, the + comparative'], examples:['She is taller than me.', 'This book is more interesting.', 'Nam is the tallest in my class.'], errors:['Không dùng more taller.', 'Good → better → the best.', 'No one ... than X → X is the superlative.'] },
      { id:'Conjunctions', name:'Liên từ & mệnh đề trạng ngữ', rule:'Liên từ nối ý nghĩa giữa hai mệnh đề: nguyên nhân, kết quả, tương phản, mục đích, điều kiện.', formula:['because + clause', 'because of + noun/V-ing', 'although + clause', 'despite/in spite of + noun/V-ing', 'so that + S + can/could + V'], examples:['Although it rained, we went out.', 'Because of the rain, we stayed home.', 'She studies hard so that she can pass.'], errors:['Không dùng Because..., so... cùng lúc.', 'Despite không đi trực tiếp với clause.', 'So + adj + that ↔ such + a/an + adj + noun + that.'] },
      { id:'Prepositions', name:'Giới từ', rule:'Giới từ thường học theo cụm cố định và ngữ cảnh: thời gian, nơi chốn, tính từ + giới từ, động từ + giới từ.', formula:['in + tháng/năm/mùa', 'on + ngày/buổi cụ thể', 'at + giờ/địa điểm nhỏ', 'look forward to + V-ing'], examples:['on Monday morning', 'in July', 'at 7 o’clock', 'interested in learning English'], errors:['In the morning nhưng on Monday morning.', 'Good at, bad at, fond of, proud of.', 'Look forward to seeing, không phải to see.'] },
      { id:'Verb Forms', name:'Dạng động từ', rule:'Sau mỗi động từ/cấu trúc có dạng động từ đi kèm khác nhau: V-ing, to V, V nguyên thể, V3/ed.', formula:['enjoy/avoid/finish/mind + V-ing', 'want/decide/hope/plan + to V', 'make/let + O + V', 'have + O + V / have + O + V3'], examples:['She enjoys reading books.', 'My parents want me to study harder.', 'Would you mind opening the door?'], errors:['Would you mind + V-ing.', 'Stop V-ing khác stop to V.', 'Sau modal verbs dùng V nguyên thể.'] },
      { id:'Modal Verbs', name:'Động từ khuyết thiếu', rule:'Modal verbs diễn tả khả năng, lời khuyên, sự bắt buộc, cấm đoán, suy luận. Sau modal luôn dùng V nguyên thể.', formula:['can/could + V', 'must/have to + V', 'mustn’t + V', 'should/ought to + V', 'modal + be + V3/ed'], examples:['You must wear a helmet.', 'You mustn’t smoke here.', 'This exercise can be done easily.'], errors:['Mustn’t = không được phép; don’t have to = không cần.', 'Can plays là sai, phải là can play.', 'Should to study là sai.'] },
      { id:'Word Forms', name:'Từ loại', rule:'Chọn từ loại dựa vào vị trí trong câu: danh từ, động từ, tính từ, trạng từ.', formula:['Adj + noun', 'Verb + adverb', 'Article + noun', 'Be + adjective/noun'], examples:['an interesting book', 'She sings beautifully.', 'We should protect the environment.'], errors:['Success là danh từ, successful là tính từ.', 'Sau very thường là tính từ/trạng từ.', 'Sau a/an/the thường cần danh từ hoặc cụm danh từ.'] },
      { id:'Rewrite', name:'Viết lại câu', rule:'Nhận diện cặp cấu trúc tương đương, giữ nguyên nghĩa và chuyển đổi ngữ pháp chính xác.', formula:['too + adj + to V ↔ not + opposite adj + enough + to V', 'because + clause ↔ because of + noun/V-ing', 'although + clause ↔ despite/in spite of + noun/V-ing', 'The last time... ↔ S + haven’t/hasn’t + V3 + for/since'], examples:['He isn’t old enough to drive.', 'Because of the bad weather, we stayed home.', 'I haven’t seen him for two years.'], errors:['Giữ đúng thì sau khi viết lại.', 'Không đổi nghĩa gốc.', 'Chú ý danh từ đếm được cần a/an.'] }
    ];

    const grammarQuestions = [
      {topic:'Tenses', level:'Nhận biết', q:'She usually ______ to school by bike.', options:['go','goes','is going','went'], answer:'B', explain:'Usually là dấu hiệu hiện tại đơn. She là chủ ngữ số ít nên dùng goes.'},
      {topic:'Tenses', level:'Nhận biết', q:'Look! The boys ______ football in the yard.', options:['play','plays','are playing','played'], answer:'C', explain:'Look! diễn tả hành động đang xảy ra tại thời điểm nói: are playing.'},
      {topic:'Tenses', level:'Nhận biết', q:'My father ______ TV every evening.', options:['watch','watches','is watching','watched'], answer:'B', explain:'Every evening dùng hiện tại đơn. My father là số ít nên dùng watches.'},
      {topic:'Tenses', level:'Thông hiểu', q:'I ______ my homework before I watched TV last night.', options:['finish','finished','had finished','have finished'], answer:'C', explain:'Hành động hoàn thành trước một hành động khác trong quá khứ dùng had + V3/ed.'},
      {topic:'Tenses', level:'Thông hiểu', q:'When I came home, my mother ______ dinner.', options:['cooks','cooked','was cooking','has cooked'], answer:'C', explain:'Một hành động đang diễn ra trong quá khứ thì hành động khác xen vào: was cooking.'},
      {topic:'Tenses', level:'Thông hiểu', q:'We ______ English for five years.', options:['learn','learned','have learned','are learning'], answer:'C', explain:'For five years dùng với hiện tại hoàn thành: have learned.'},
      {topic:'Tenses', level:'Vận dụng', q:'The last time I met him was two years ago.', options:['I met him for two years.','I have met him for two years.','I haven’t met him for two years.','I didn’t meet him since two years.'], answer:'C', explain:'The last time + S + V2 + was + time ago → S + haven’t/hasn’t + V3 + for + time.'},
      {topic:'Tenses', level:'Vận dụng', q:'This is the first time I ______ such a difficult test.', options:['take','took','have taken','am taking'], answer:'C', explain:'This is the first time + S + have/has + V3/ed.'},
      {topic:'Passive', level:'Nhận biết', q:'English ______ all over the world.', options:['speaks','is spoken','spoke','is speaking'], answer:'B', explain:'Bị động hiện tại đơn: am/is/are + V3/ed.'},
      {topic:'Passive', level:'Nhận biết', q:'This school ______ ten years ago.', options:['built','was built','is built','has built'], answer:'B', explain:'Ago là quá khứ đơn. Bị động quá khứ đơn: was/were + V3/ed.'},
      {topic:'Passive', level:'Thông hiểu', q:'People grow rice in many Asian countries.', options:['Rice grows in many Asian countries.','Rice is grown in many Asian countries.','Rice was grown in many Asian countries.','Rice has grown in many Asian countries.'], answer:'B', explain:'Hiện tại đơn bị động: Rice is grown.'},
      {topic:'Passive', level:'Thông hiểu', q:'They are building a new bridge now.', options:['A new bridge is built now.','A new bridge was built now.','A new bridge is being built now.','A new bridge has been built now.'], answer:'C', explain:'Hiện tại tiếp diễn bị động: am/is/are + being + V3/ed.'},
      {topic:'Passive', level:'Vận dụng', q:'My father has someone repair his car.', options:['My father has his car repair.','My father has his car repaired.','My father has repaired his car.','My father is repaired his car.'], answer:'B', explain:'Cấu trúc sai khiến bị động: have + something + V3/ed.'},
      {topic:'Passive', level:'Vận dụng', q:'This room needs cleaning.', options:['This room needs to clean.','This room needs to be cleaned.','This room needs cleaned.','This room needs be cleaned.'], answer:'B', explain:'Need + V-ing = need + to be + V3/ed mang nghĩa bị động.'},
      {topic:'Reported Speech', level:'Nhận biết', q:'He said, “I am tired.”', options:['He said that I am tired.','He said that he is tired.','He said that he was tired.','He said that he tired.'], answer:'C', explain:'I → he; am → was khi chuyển sang gián tiếp.'},
      {topic:'Reported Speech', level:'Nhận biết', q:'She said, “I will call you.”', options:['She said she will call me.','She said she would call me.','She said she called me.','She said she calls me.'], answer:'B', explain:'Will → would trong câu tường thuật.'},
      {topic:'Reported Speech', level:'Thông hiểu', q:'“Where do you live?” he asked me.', options:['He asked me where I lived.','He asked me where did I live.','He asked me where do I live.','He asked me where I live?'], answer:'A', explain:'Câu hỏi gián tiếp dùng trật tự câu kể: where + S + V.'},
      {topic:'Reported Speech', level:'Thông hiểu', q:'“Don’t make noise,” the teacher said to us.', options:['The teacher told us don’t make noise.','The teacher told us not to make noise.','The teacher said us not make noise.','The teacher told us not making noise.'], answer:'B', explain:'Mệnh lệnh phủ định: told + O + not to V.'},
      {topic:'Reported Speech', level:'Vận dụng', q:'She asked me what was my name.', options:['Correct sentence','what my name was','what is my name','what my name is?'], answer:'B', explain:'Câu hỏi gián tiếp không đảo động từ: what my name was.'},
      {topic:'Conditional & Wish', level:'Nhận biết', q:'If it rains tomorrow, we ______ at home.', options:['stay','will stay','stayed','would stay'], answer:'B', explain:'Điều kiện loại 1: If + hiện tại đơn, S + will + V.'},
      {topic:'Conditional & Wish', level:'Nhận biết', q:'If I ______ you, I would study harder.', options:['am','was','were','will be'], answer:'C', explain:'Mẫu cố định: If I were you, ...'},
      {topic:'Conditional & Wish', level:'Thông hiểu', q:'I don’t have enough money, so I can’t buy this bike.', options:['If I have enough money, I can buy this bike.','If I had enough money, I could buy this bike.','If I had enough money, I can buy this bike.','If I had had enough money, I could buy this bike.'], answer:'B', explain:'Hiện tại trái thực tế dùng điều kiện loại 2: If + V2/ed, S + could/would + V.'},
      {topic:'Conditional & Wish', level:'Thông hiểu', q:'Unless you study harder, you will fail the exam.', options:['If you study harder, you will fail the exam.','If you don’t study harder, you will fail the exam.','If you studied harder, you would fail the exam.','If you didn’t study harder, you won’t fail.'], answer:'B', explain:'Unless = if not.'},
      {topic:'Conditional & Wish', level:'Vận dụng', q:'I didn’t go to the party last night.', options:['I wish I went to the party last night.','I wish I had gone to the party last night.','I wish I have gone to the party last night.','I wish I would go to the party last night.'], answer:'B', explain:'Wish quá khứ: S + wish + S + had + V3/ed.'},
      {topic:'Relative Clauses', level:'Nhận biết', q:'The man ______ is standing over there is my uncle.', options:['who','which','where','when'], answer:'A', explain:'Who thay cho người và làm chủ ngữ trong mệnh đề quan hệ.'},
      {topic:'Relative Clauses', level:'Nhận biết', q:'This is the book ______ I bought yesterday.', options:['who','which','where','when'], answer:'B', explain:'Which thay cho vật. Trong câu này which làm tân ngữ.'},
      {topic:'Relative Clauses', level:'Thông hiểu', q:'I met a boy. His father is a famous doctor.', options:['I met a boy who father is a famous doctor.','I met a boy whose father is a famous doctor.','I met a boy whom father is a famous doctor.','I met a boy which father is a famous doctor.'], answer:'B', explain:'Whose chỉ sở hữu.'},
      {topic:'Relative Clauses', level:'Vận dụng', q:'The book which was written by this author is very popular.', options:['The book writing by this author is very popular.','The book written by this author is very popular.','The book to write by this author is very popular.','The book wrote by this author is very popular.'], answer:'B', explain:'Mệnh đề quan hệ bị động rút gọn bằng V3/ed.'},
      {topic:'Comparison', level:'Nhận biết', q:'This exercise is ______ than that one.', options:['difficult','more difficult','most difficult','the most difficult'], answer:'B', explain:'Difficult là tính từ dài nên dùng more + adj + than.'},
      {topic:'Comparison', level:'Nhận biết', q:'Nam is ______ student in my class.', options:['tall','taller','the tallest','most tall'], answer:'C', explain:'So sánh nhất: the + adj-est.'},
      {topic:'Comparison', level:'Thông hiểu', q:'The more you practice, ______ you become.', options:['the good','the better','better','best'], answer:'B', explain:'Cấu trúc so sánh kép: The + comparative, the + comparative.'},
      {topic:'Comparison', level:'Vận dụng', q:'He is more taller than his brother.', options:['Correct sentence','more taller → taller','than → as','brother → brothers'], answer:'B', explain:'Không dùng đồng thời more và -er.'},
      {topic:'Conjunctions', level:'Nhận biết', q:'He was tired, ______ he finished his homework.', options:['so','but','because','and'], answer:'B', explain:'But diễn tả sự tương phản: mệt nhưng vẫn hoàn thành.'},
      {topic:'Conjunctions', level:'Thông hiểu', q:'Although it rained heavily, we went to school.', options:['Despite it rained heavily, we went to school.','In spite of the heavy rain, we went to school.','Because of the heavy rain, we went to school.','Although the heavy rain, we went to school.'], answer:'B', explain:'Although + clause → In spite of/Despite + noun phrase/V-ing.'},
      {topic:'Conjunctions', level:'Vận dụng', q:'Because he was ill, so he stayed at home.', options:['Correct sentence','Bỏ Because','Bỏ so','Bỏ stayed'], answer:'C', explain:'Không dùng đồng thời because và so trong cùng một câu phức.'},
      {topic:'Prepositions', level:'Nhận biết', q:'We have English class ______ Monday morning.', options:['in','on','at','by'], answer:'B', explain:'On dùng với ngày và buổi của một ngày cụ thể: on Monday morning.'},
      {topic:'Prepositions', level:'Thông hiểu', q:'She is interested ______ learning English.', options:['in','on','at','for'], answer:'A', explain:'Interested in + N/V-ing.'},
      {topic:'Prepositions', level:'Vận dụng', q:'I am looking forward to see you soon.', options:['Correct sentence','to see → seeing','to see → to seeing','looking → look'], answer:'C', explain:'Look forward to + V-ing. To trong cụm này là giới từ.'},
      {topic:'Verb Forms', level:'Nhận biết', q:'She enjoys ______ books in her free time.', options:['read','to read','reading','reads'], answer:'C', explain:'Enjoy + V-ing.'},
      {topic:'Verb Forms', level:'Thông hiểu', q:'Would you mind ______ the window?', options:['open','to open','opening','opened'], answer:'C', explain:'Would you mind + V-ing?'},
      {topic:'Verb Forms', level:'Vận dụng', q:'I remember ______ him at the party, but I can’t remember his name.', options:['meet','to meet','meeting','met'], answer:'C', explain:'Remember V-ing = nhớ đã làm gì trong quá khứ.'},
      {topic:'Modal Verbs', level:'Nhận biết', q:'You ______ wear a helmet when riding a motorbike.', options:['can','may','must','might'], answer:'C', explain:'Must diễn tả sự bắt buộc mạnh.'},
      {topic:'Modal Verbs', level:'Thông hiểu', q:'It isn’t necessary for you to finish it today.', options:['You mustn’t finish it today.','You don’t have to finish it today.','You can’t finish it today.','You shouldn’t finish it today.'], answer:'B', explain:'It isn’t necessary → don’t/doesn’t have to.'},
      {topic:'Modal Verbs', level:'Vận dụng', q:'He can plays the guitar very well.', options:['Correct sentence','plays → play','can → cans','guitar → guitars'], answer:'B', explain:'Sau modal verbs dùng V nguyên thể không to.'},
      {topic:'Word Forms', level:'Nhận biết', q:'English is an ______ language.', options:['interest','interested','interesting','interestingly'], answer:'C', explain:'Trước danh từ cần tính từ. Interesting = thú vị.'},
      {topic:'Word Forms', level:'Thông hiểu', q:'We should protect the ______.', options:['environment','environmental','environmentally','environmentalist'], answer:'A', explain:'Protect + noun. The environment = môi trường.'},
      {topic:'Word Forms', level:'Vận dụng', q:'The children played ______ in the park.', options:['happy','happiness','happily','unhappy'], answer:'C', explain:'Played là động từ nên cần trạng từ happily.'},
      {topic:'Rewrite', level:'Thông hiểu', q:'He is too young to drive a car.', options:['He is young enough to drive a car.','He isn’t old enough to drive a car.','He is so old that he can drive a car.','He isn’t too old to drive a car.'], answer:'B', explain:'Too + adj + to V → not + opposite adj + enough + to V.'},
      {topic:'Rewrite', level:'Vận dụng', q:'“Why don’t we go camping this weekend?” he said.', options:['He suggested to go camping that weekend.','He suggested going camping that weekend.','He suggested that going camping that weekend.','He suggested go camping this weekend.'], answer:'B', explain:'Suggest + V-ing. This weekend → that weekend trong câu tường thuật.'}
    ];

    const vocabBank = [
      {word:'community', meaning:'cộng đồng', type:'noun', example:'Local community activities help people connect.', synonym:'neighbourhood', antonym:'individual', collocations:['local community','community service']},
      {word:'facility', meaning:'cơ sở vật chất / tiện ích', type:'noun', example:'The school has modern facilities.', synonym:'amenity', antonym:'shortage', collocations:['public facility','sports facilities']},
      {word:'preserve', meaning:'bảo tồn', type:'verb', example:'We should preserve traditional crafts.', synonym:'protect', antonym:'destroy', collocations:['preserve culture','preserve heritage']},
      {word:'heritage', meaning:'di sản', type:'noun', example:'Hoi An is famous for its cultural heritage.', synonym:'legacy', antonym:'modernity', collocations:['cultural heritage','world heritage']},
      {word:'artisan', meaning:'nghệ nhân', type:'noun', example:'The artisan made a beautiful vase.', synonym:'craftsperson', antonym:'amateur', collocations:['skilled artisan','local artisan']},
      {word:'suburb', meaning:'vùng ngoại ô', type:'noun', example:'They live in a quiet suburb.', synonym:'outskirts', antonym:'city centre', collocations:['live in the suburbs','suburban area']},
      {word:'pressure', meaning:'áp lực', type:'noun', example:'Students often face exam pressure.', synonym:'stress', antonym:'relaxation', collocations:['peer pressure','exam pressure']},
      {word:'affordable', meaning:'có giá phải chăng', type:'adjective', example:'The restaurant serves affordable meals.', synonym:'reasonable', antonym:'expensive', collocations:['affordable price','affordable housing']},
      {word:'reliable', meaning:'đáng tin cậy', type:'adjective', example:'He is a reliable friend.', synonym:'dependable', antonym:'unreliable', collocations:['reliable source','reliable person']},
      {word:'pollution', meaning:'sự ô nhiễm', type:'noun', example:'Air pollution is a serious problem.', synonym:'contamination', antonym:'cleanliness', collocations:['air pollution','noise pollution']},
      {word:'deforestation', meaning:'nạn phá rừng', type:'noun', example:'Deforestation causes environmental problems.', synonym:'forest clearance', antonym:'reforestation', collocations:['prevent deforestation','illegal deforestation']},
      {word:'emergency', meaning:'tình huống khẩn cấp', type:'noun', example:'Call this number in an emergency.', synonym:'crisis', antonym:'normality', collocations:['emergency service','emergency exit']},
      {word:'concentrate', meaning:'tập trung', type:'verb', example:'You should concentrate on your lesson.', synonym:'focus', antonym:'distract', collocations:['concentrate on','concentrate fully']},
      {word:'fluency', meaning:'sự trôi chảy', type:'noun', example:'Speaking practice improves fluency.', synonym:'smoothness', antonym:'hesitation', collocations:['speaking fluency','fluency in English']},
      {word:'accuracy', meaning:'độ chính xác', type:'noun', example:'Grammar accuracy is important in writing.', synonym:'correctness', antonym:'inaccuracy', collocations:['grammar accuracy','high accuracy']},
      {word:'destination', meaning:'điểm đến', type:'noun', example:'Da Nang is a popular tourist destination.', synonym:'place', antonym:'departure point', collocations:['tourist destination','dream destination']},
      {word:'accommodation', meaning:'chỗ ở', type:'noun', example:'We booked our accommodation online.', synonym:'lodging', antonym:'homelessness', collocations:['cheap accommodation','book accommodation']},
      {word:'custom', meaning:'phong tục', type:'noun', example:'Giving lucky money is a Vietnamese custom.', synonym:'tradition', antonym:'innovation', collocations:['local custom','traditional custom']},
      {word:'bilingual', meaning:'song ngữ', type:'adjective', example:'She is bilingual in Vietnamese and English.', synonym:'using two languages', antonym:'monolingual', collocations:['bilingual education','bilingual dictionary']},
      {word:'invention', meaning:'phát minh', type:'noun', example:'The Internet is a great invention.', synonym:'innovation', antonym:'copy', collocations:['modern invention','important invention']},
      {word:'benefit', meaning:'lợi ích', type:'noun/verb', example:'Online learning has many benefits.', synonym:'advantage', antonym:'drawback', collocations:['bring benefits','health benefits']},
      {word:'drawback', meaning:'hạn chế / nhược điểm', type:'noun', example:'The main drawback is the high cost.', synonym:'disadvantage', antonym:'benefit', collocations:['major drawback','main drawback']},
      {word:'convenient', meaning:'thuận tiện', type:'adjective', example:'Online shopping is very convenient.', synonym:'handy', antonym:'inconvenient', collocations:['convenient location','convenient way']},
      {word:'opportunity', meaning:'cơ hội', type:'noun', example:'Education gives students more opportunities.', synonym:'chance', antonym:'obstacle', collocations:['golden opportunity','job opportunity']},
      {word:'look after', meaning:'chăm sóc', type:'phrasal verb', example:'She looks after her younger brother.', synonym:'take care of', antonym:'neglect', collocations:['look after children','look after pets']},
      {word:'give up', meaning:'từ bỏ', type:'phrasal verb', example:'Never give up your dream.', synonym:'quit', antonym:'continue', collocations:['give up smoking','give up hope']},
      {word:'find out', meaning:'tìm ra / phát hiện', type:'phrasal verb', example:'I need to find out the answer.', synonym:'discover', antonym:'hide', collocations:['find out the truth','find out information']},
      {word:'take part in', meaning:'tham gia', type:'phrase', example:'Many students take part in the contest.', synonym:'participate in', antonym:'avoid', collocations:['take part in activities','take part in a competition']},
      {word:'look forward to', meaning:'mong chờ', type:'phrase', example:'I look forward to seeing you.', synonym:'anticipate', antonym:'dread', collocations:['look forward to V-ing','look forward to the trip']},
      {word:'deal with', meaning:'giải quyết / xử lý', type:'phrasal verb', example:'We must deal with this problem.', synonym:'handle', antonym:'ignore', collocations:['deal with stress','deal with problems']}
    ];

    function shuffle(arr) { return [...arr].sort(() => Math.random() - 0.5); }
    function letterToIndex(letter) { return letter.charCodeAt(0) - 65; }
    function optionLetter(index) { return String.fromCharCode(65 + index); }
    function topicName(id) { const t = topics.find(x => x.id === id); return t ? t.name : id; }
    function escapeHtml(text) { return String(text).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;').replace(/'/g,'&#039;'); }

    function createMCQ({topic, level, skill, q, correct, distractors, explain}) {
      const options = shuffle([correct, ...shuffle(distractors).slice(0, 3)]);
      const answer = optionLetter(options.indexOf(correct));
      return { topic, level, skill, q, options, answer, explain, source:'vocab' };
    }

    function buildVocabQuestions() {
      const meanings = vocabBank.map(v => v.meaning);
      const words = vocabBank.map(v => v.word);
      const synonyms = vocabBank.map(v => v.synonym).filter(Boolean);
      const questions = [];
      vocabBank.forEach(item => {
        questions.push(createMCQ({ topic:'Vocab', level:'Từ vựng', skill:'Meaning', q:`What does “${item.word}” mean in Vietnamese?`, correct:item.meaning, distractors:meanings.filter(x => x !== item.meaning), explain:`${item.word} (${item.type}) = ${item.meaning}. Example: ${item.example}` }));
        questions.push(createMCQ({ topic:'Vocab', level:'Từ vựng', skill:'Vietnamese to English', q:`Choose the English word/phrase for: “${item.meaning}”.`, correct:item.word, distractors:words.filter(x => x !== item.word), explain:`“${item.meaning}” trong tiếng Anh là “${item.word}”. Cụm hay gặp: ${item.collocations.join(', ')}.` }));
        questions.push(createMCQ({ topic:'Vocab', level:'Từ vựng', skill:'Synonym', q:`Choose the closest synonym of “${item.word}”.`, correct:item.synonym, distractors:synonyms.filter(x => x !== item.synonym), explain:`Synonym of “${item.word}” is “${item.synonym}”. Meaning: ${item.meaning}.` }));
      });
      return questions;
    }

    const vocabQuestions = buildVocabQuestions();
    const allQuestions = grammarQuestions.map(q => ({...q, skill:q.skill || 'Grammar', source:'grammar'})).concat(vocabQuestions);

    const app = {
      current:null,
      answered:false,
      questionIndex:0,
      history:[],
      bookmarks:loadJSON('guruGrammarBookmarksOfficial', []),
      examQuestions:[],
      examAnswers:{},
      examSubmitted:false,
      timer:null,
      secondsLeft:0,
      score:loadJSON('guruGrammarScoreOfficial', { correct:0, wrong:0, streak:0, best:0 })
    };

    const els = {};
    function cacheElements() {
      ['modeSelect','topicSelect','levelSelect','searchInput','examSize','statTotal','statVocab','statAccuracyTop','correctCount','wrongCount','accuracy','progressBar','topicBadge','levelBadge','modeBadge','questionNumber','questionText','promptVi','questionType','optionsBox','answerBox','answerMain','explainText','historyList','theoryGrid','vocabGrid','flashTopic','flashQuestion','flashAnswer','examResult','examGrid','examTimer','progressDone','progressAccuracy','progressStreak','progressBest','bookmarkList','toast'].forEach(id => els[id] = document.getElementById(id));
    }

    function init() {
      cacheElements();
      document.documentElement.dataset.theme = localStorage.getItem('guruGrammarThemeOfficial') || 'light';
      populateTopics();
      els.statTotal.textContent = allQuestions.length;
      els.statVocab.textContent = vocabBank.length;
      renderTheory();
      renderVocab();
      updateScore();
      renderHistory();
      renderBookmarks();
      nextQuestion();
      newFlashcard();
      createExam(false);
      setupKeyboard();
      showToast('Guru Grammar Pro đã sẵn sàng luyện tập.');
    }

    function populateTopics() {
      topics.forEach(t => {
        const option = document.createElement('option');
        option.value = t.id;
        option.textContent = t.name;
        els.topicSelect.appendChild(option);
      });
      const vocabOption = document.createElement('option');
      vocabOption.value = 'Vocab';
      vocabOption.textContent = 'Từ vựng & cụm từ';
      els.topicSelect.appendChild(vocabOption);
    }

    function showView(view) {
      document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
      const target = document.getElementById(view + 'View');
      if (target) target.classList.add('active');
      document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.toggle('active', btn.dataset.view === view));
      localStorage.setItem('guruGrammarLastViewOfficial', view);
      if (view === 'theory') renderTheory();
      if (view === 'vocab') renderVocab();
      if (view === 'flash') newFlashcard();
      if (view === 'exam' && !app.examQuestions.length) createExam(false);
      if (view === 'progress') renderProgress();
    }

    function refreshAfterFilter() {
      nextQuestion();
      renderTheory();
      renderVocab();
      newFlashcard();
      createExam(false);
    }

    function refreshSearch() {
      nextQuestion();
      renderVocab();
      newFlashcard();
    }

    function filteredQuestions() {
      const mode = els.modeSelect.value;
      const topic = els.topicSelect.value;
      const level = els.levelSelect.value;
      const keyword = els.searchInput.value.trim().toLowerCase();
      return allQuestions.filter(item => {
        const modeOk = mode === 'all' || item.source === mode;
        const topicOk = topic === 'all' || item.topic === topic;
        const levelOk = level === 'all' || item.level === level;
        const text = `${item.q} ${item.options.join(' ')} ${item.explain} ${item.topic} ${item.skill}`.toLowerCase();
        const keywordOk = !keyword || text.includes(keyword);
        return modeOk && topicOk && levelOk && keywordOk;
      });
    }

    function nextQuestion() {
      const bank = filteredQuestions();
      app.answered = false;
      els.answerBox.classList.remove('show');
      if (!bank.length) {
        app.current = null;
        els.topicBadge.textContent = 'Không có dữ liệu';
        els.levelBadge.textContent = 'Đổi bộ lọc';
        els.modeBadge.textContent = 'A/B/C/D';
        els.questionText.textContent = 'Không có câu hỏi phù hợp với bộ lọc hiện tại.';
        els.promptVi.textContent = 'Hãy xóa từ khóa tìm kiếm hoặc chọn lại chuyên đề/mức độ.';
        els.optionsBox.innerHTML = '';
        return;
      }
      app.current = bank[Math.floor(Math.random() * bank.length)];
      app.questionIndex++;
      els.topicBadge.textContent = topicName(app.current.topic);
      els.levelBadge.textContent = app.current.level;
      els.modeBadge.textContent = app.current.source === 'grammar' ? 'Ngữ pháp' : 'Từ vựng';
      els.questionNumber.textContent = `Câu #${app.questionIndex}`;
      els.questionType.textContent = app.current.source === 'grammar' ? 'Mark the letter A, B, C or D to indicate the correct answer.' : 'Vocabulary - Choose the best answer.';
      els.questionText.textContent = app.current.q;
      els.promptVi.textContent = app.current.source === 'grammar' ? 'Chọn đáp án đúng nhất. App sẽ tự chấm và giải thích.' : 'Luyện nhanh nghĩa từ, đồng nghĩa, cụm từ và cách dùng.';
      els.answerMain.textContent = `Đáp án đúng: ${app.current.answer}. ${app.current.options[letterToIndex(app.current.answer)]}`;
      els.explainText.textContent = app.current.explain;
      renderOptions();
    }

    function renderOptions() {
      els.optionsBox.innerHTML = '';
      app.current.options.forEach((option, index) => {
        const letter = optionLetter(index);
        const btn = document.createElement('button');
        btn.className = 'option-btn';
        btn.textContent = `${letter}. ${option}`;
        btn.onclick = () => chooseAnswer(letter);
        els.optionsBox.appendChild(btn);
      });
    }

    function chooseAnswer(letter) {
      if (!app.current || app.answered) return;
      app.answered = true;
      const isCorrect = letter === app.current.answer;
      if (isCorrect) {
        app.score.correct++;
        app.score.streak++;
        app.score.best = Math.max(app.score.best, app.score.streak);
        showToast('Chính xác! +1 điểm');
      } else {
        app.score.wrong++;
        app.score.streak = 0;
        showToast('Chưa đúng. Hãy đọc giải thích nhé.');
      }
      document.querySelectorAll('.option-btn').forEach((btn, index) => {
        const btnLetter = optionLetter(index);
        btn.disabled = true;
        if (btnLetter === app.current.answer) btn.classList.add('correct');
        if (btnLetter === letter && !isCorrect) btn.classList.add('wrong');
      });
      showAnswer();
      addHistory(app.current, letter, isCorrect);
      saveJSON('guruGrammarScoreOfficial', app.score);
      updateScore();
    }

    function showAnswer() {
      if (!app.current) return;
      els.answerBox.classList.add('show');
    }

    function updateScore() {
      const total = app.score.correct + app.score.wrong;
      const accuracy = total ? Math.round(app.score.correct / total * 100) : 0;
      els.correctCount.textContent = app.score.correct;
      els.wrongCount.textContent = app.score.wrong;
      els.accuracy.textContent = `${accuracy}%`;
      els.statAccuracyTop.textContent = `${accuracy}%`;
      els.progressBar.style.width = `${accuracy}%`;
      renderProgress();
    }

    function resetProgress() {
      if (!confirm('Bạn có chắc muốn xóa toàn bộ điểm và câu đã lưu trên trình duyệt này không?')) return;
      app.score = { correct:0, wrong:0, streak:0, best:0 };
      app.history = [];
      app.bookmarks = [];
      saveJSON('guruGrammarScoreOfficial', app.score);
      saveJSON('guruGrammarBookmarksOfficial', app.bookmarks);
      updateScore();
      renderHistory();
      renderBookmarks();
      showToast('Đã xóa điểm và lịch sử.');
    }

    function addHistory(item, selected, isCorrect) {
      app.history.unshift({ topic:topicName(item.topic), q:item.q, selected, correct:item.answer, status:isCorrect ? 'Đúng' : 'Sai' });
      app.history = app.history.slice(0, 14);
      renderHistory();
    }

    function renderHistory() {
      if (!app.history.length) {
        els.historyList.innerHTML = '<div class="empty">Chưa có câu hỏi nào.</div>';
        return;
      }
      els.historyList.innerHTML = app.history.map((h, i) => `
        <div class="history-item">
          <b>${i + 1}. ${escapeHtml(h.topic)} - ${h.status}</b><br>
          ${escapeHtml(h.q)}<br>
          <span style="color:var(--muted)">Bạn chọn: ${h.selected} · Đáp án: ${h.correct}</span>
        </div>
      `).join('');
    }

    function bookmarkQuestion() {
      if (!app.current) return;
      app.bookmarks.unshift({ q:app.current.q, answer:app.current.answer, option:app.current.options[letterToIndex(app.current.answer)], explain:app.current.explain, topic:topicName(app.current.topic) });
      app.bookmarks = app.bookmarks.slice(0, 30);
      saveJSON('guruGrammarBookmarksOfficial', app.bookmarks);
      renderBookmarks();
      showToast('Đã lưu câu hỏi vào mục Tiến độ.');
    }

    function renderBookmarks() {
      if (!els.bookmarkList) return;
      if (!app.bookmarks.length) {
        els.bookmarkList.innerHTML = '<div class="empty">Chưa lưu câu nào.</div>';
        return;
      }
      els.bookmarkList.innerHTML = app.bookmarks.map((b, i) => `
        <div class="history-item">
          <b>${i + 1}. ${escapeHtml(b.topic)}</b><br>
          ${escapeHtml(b.q)}<br>
          <span style="color:var(--muted)">Đáp án: ${b.answer}. ${escapeHtml(b.option)}</span>
        </div>
      `).join('');
    }

    function renderTheory() {
      const selected = els.topicSelect.value;
      const selectedTopics = selected === 'all' || selected === 'Vocab' ? topics : topics.filter(t => t.id === selected);
      els.theoryGrid.innerHTML = selectedTopics.map(t => `
        <article class="theory-card">
          <h3>${escapeHtml(t.name)}</h3>
          <div class="rule">${escapeHtml(t.rule)}</div>
          <p><b>Công thức trọng tâm:</b></p>
          <ul>${t.formula.map(f => `<li>${escapeHtml(f)}</li>`).join('')}</ul>
          <p><b>Ví dụ:</b></p>
          <ul>${t.examples.map(e => `<li>${escapeHtml(e)}</li>`).join('')}</ul>
          <p><b>Lỗi hay gặp:</b></p>
          <ul>${t.errors.map(e => `<li>${escapeHtml(e)}</li>`).join('')}</ul>
          <button class="secondary" onclick="setTopicAndQuiz('${t.id}')">Luyện chuyên đề này</button>
        </article>
      `).join('');
    }

    function setTopicAndQuiz(topicId) {
      els.topicSelect.value = topicId;
      els.modeSelect.value = 'grammar';
      showView('quiz');
      nextQuestion();
    }

    function renderVocab() {
      const keyword = els.searchInput.value.trim().toLowerCase();
      const filtered = vocabBank.filter(v => {
        const text = `${v.word} ${v.meaning} ${v.type} ${v.example} ${v.synonym} ${v.antonym} ${v.collocations.join(' ')}`.toLowerCase();
        return !keyword || text.includes(keyword);
      });
      els.vocabGrid.innerHTML = filtered.map(v => `
        <article class="vocab-card">
          <h3>${escapeHtml(v.word)}</h3>
          <p><b>Nghĩa:</b> ${escapeHtml(v.meaning)}</p>
          <p><b>Từ loại:</b> ${escapeHtml(v.type)}</p>
          <p><b>Ví dụ:</b> ${escapeHtml(v.example)}</p>
          <p><b>Đồng nghĩa:</b> ${escapeHtml(v.synonym)} · <b>Trái nghĩa:</b> ${escapeHtml(v.antonym)}</p>
          <div class="tag-list">${v.collocations.map(c => `<span class="tag">${escapeHtml(c)}</span>`).join('')}</div>
        </article>
      `).join('') || '<div class="empty">Không tìm thấy từ phù hợp.</div>';
    }

    function startVocabQuiz() {
      els.modeSelect.value = 'vocab';
      els.topicSelect.value = 'Vocab';
      els.levelSelect.value = 'all';
      showView('quiz');
      nextQuestion();
    }

    function newFlashcard() {
      const bank = filteredQuestions().length ? filteredQuestions() : allQuestions;
      const item = bank[Math.floor(Math.random() * bank.length)];
      els.flashTopic.textContent = topicName(item.topic);
      els.flashQuestion.textContent = item.q;
      els.flashAnswer.textContent = `${item.answer}. ${item.options[letterToIndex(item.answer)]} — ${item.explain}`;
      els.flashAnswer.classList.remove('show');
    }

    function toggleFlashAnswer() { els.flashAnswer.classList.toggle('show'); }
    function speakFlash() { speakText(`${els.flashQuestion.textContent}. ${els.flashAnswer.textContent}`); }

    function createExam(showMessage = true) {
      stopTimer();
      app.examAnswers = {};
      app.examSubmitted = false;
      const size = Number(els.examSize.value || 20);
      const bank = shuffle(filteredQuestions());
      app.examQuestions = bank.slice(0, Math.min(size, bank.length));
      els.examResult.classList.remove('show');
      if (!app.examQuestions.length) {
        els.examGrid.innerHTML = '<div class="empty">Không có câu hỏi phù hợp để tạo đề. Hãy đổi bộ lọc.</div>';
        els.examTimer.textContent = '⏱ Chưa bắt đầu';
        return;
      }
      els.examGrid.innerHTML = app.examQuestions.map((q, i) => `
        <div class="exam-item">
          <h3>${i + 1}. ${escapeHtml(q.q)}</h3>
          <div class="exam-options">
            ${q.options.map((opt, idx) => {
              const letter = optionLetter(idx);
              return `<button id="exam-${i}-${letter}" onclick="chooseExamAnswer(${i}, '${letter}')">${letter}. ${escapeHtml(opt)}</button>`;
            }).join('')}
          </div>
        </div>
      `).join('');
      startTimer(app.examQuestions.length);
      if (showMessage) showToast(`Đã tạo mini test ${app.examQuestions.length} câu.`);
    }

    function chooseExamAnswer(index, letter) {
      if (app.examSubmitted) return;
      app.examAnswers[index] = letter;
      ['A','B','C','D'].forEach(l => {
        const btn = document.getElementById(`exam-${index}-${l}`);
        if (btn) btn.classList.toggle('selected', l === letter);
      });
    }

    function submitExam() {
      if (!app.examQuestions.length || app.examSubmitted) return;
      app.examSubmitted = true;
      stopTimer();
      let correct = 0;
      app.examQuestions.forEach((q, i) => {
        if (app.examAnswers[i] === q.answer) correct++;
        ['A','B','C','D'].forEach(l => {
          const btn = document.getElementById(`exam-${i}-${l}`);
          if (!btn) return;
          btn.disabled = true;
          if (l === q.answer) btn.classList.add('correct');
          if (app.examAnswers[i] === l && l !== q.answer) btn.classList.add('wrong');
        });
      });
      const percent = Math.round(correct / app.examQuestions.length * 100);
      els.examResult.innerHTML = `Kết quả: ${correct}/${app.examQuestions.length} câu đúng (${percent}%). ${percent >= 85 ? 'Rất tốt! Có thể tăng độ khó hoặc làm đề tổng hợp.' : percent >= 65 ? 'Khá ổn. Nên xem lại các câu sai và luyện thêm chuyên đề yếu.' : 'Cần ôn lại lý thuyết trước khi làm lại mini test.'}`;
      els.examResult.classList.add('show');
      showToast('Đã chấm xong mini test.');
    }

    function startTimer(questionCount) {
      stopTimer();
      app.secondsLeft = Math.max(300, questionCount * 45);
      updateTimerText();
      app.timer = setInterval(() => {
        app.secondsLeft--;
        updateTimerText();
        if (app.secondsLeft <= 0) {
          stopTimer();
          showToast('Hết giờ. App tự động nộp bài.');
          submitExam();
        }
      }, 1000);
    }

    function stopTimer() {
      if (app.timer) clearInterval(app.timer);
      app.timer = null;
    }

    function updateTimerText() {
      const m = Math.floor(app.secondsLeft / 60).toString().padStart(2, '0');
      const s = (app.secondsLeft % 60).toString().padStart(2, '0');
      els.examTimer.textContent = `⏱ ${m}:${s}`;
    }

    function renderProgress() {
      if (!els.progressDone) return;
      const total = app.score.correct + app.score.wrong;
      const accuracy = total ? Math.round(app.score.correct / total * 100) : 0;
      els.progressDone.textContent = total;
      els.progressAccuracy.textContent = `${accuracy}%`;
      els.progressStreak.textContent = app.score.streak;
      els.progressBest.textContent = app.score.best;
      renderBookmarks();
    }

    function speakQuestion() {
      if (!app.current) return;
      const optionText = app.current.options.map((o, i) => `${optionLetter(i)}. ${o}`).join('. ');
      speakText(`${app.current.q}. ${optionText}`.replace(/______/g, 'blank'));
    }

    function speakText(text) {
      if (!('speechSynthesis' in window)) {
        alert('Trình duyệt chưa hỗ trợ đọc tự động.');
        return;
      }
      speechSynthesis.cancel();
      const utterance = new SpeechSynthesisUtterance(text);
      utterance.lang = 'en-US';
      utterance.rate = 0.82;
      utterance.pitch = 1;
      speechSynthesis.speak(utterance);
    }

    function toggleTheme() {
      const html = document.documentElement;
      html.dataset.theme = html.dataset.theme === 'dark' ? 'light' : 'dark';
      localStorage.setItem('guruGrammarThemeOfficial', html.dataset.theme);
    }

    function showToast(message) {
      els.toast.textContent = message;
      els.toast.classList.add('show');
      clearTimeout(showToast.timer);
      showToast.timer = setTimeout(() => els.toast.classList.remove('show'), 2200);
    }

    function saveJSON(key, value) {
      try { localStorage.setItem(key, JSON.stringify(value)); } catch(e) {}
    }

    function loadJSON(key, fallback) {
      try { return JSON.parse(localStorage.getItem(key)) || fallback; } catch(e) { return fallback; }
    }

    function setupKeyboard() {
      document.addEventListener('keydown', (e) => {
        const tag = document.activeElement.tagName.toLowerCase();
        if (tag === 'input' || tag === 'select') return;
        if (['1','2','3','4'].includes(e.key)) chooseAnswer(optionLetter(Number(e.key) - 1));
        if (e.key === 'Enter') nextQuestion();
        if (e.key.toLowerCase() === 'h') showAnswer();
      });
    }

    init();
  </script>
</body>
</html>
