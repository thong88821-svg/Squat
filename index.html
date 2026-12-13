<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Real Time Exercise</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet" />
  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js" crossorigin="anonymous"></script>
  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/control_utils/control_utils.js" crossorigin="anonymous"></script>
  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/drawing_utils/drawing_utils.js" crossorigin="anonymous"></script>
  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/pose/pose.js" crossorigin="anonymous"></script>
  <style>
    :root {
      --ink: #14231f;
      --muted: #71807a;
      --line: #e7ede9;
      --paper: #f7faf8;
      --card: #ffffff;
      --mint: #baf2d4;
      --mint-strong: #35c784;
      --purple: #7565ef;
      --orange: #ff9b51;
      --red: #f06a68;
      --shadow: 0 18px 50px rgba(34, 62, 51, .08);
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      color: var(--ink);
      background: var(--paper);
      font-family: "DM Sans", sans-serif;
    }
    .app-shell { max-width: 1440px; margin: auto; padding: 24px 32px 32px; }
    header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 26px; }
    .brand { display: flex; align-items: center; gap: 12px; }
    .brand-mark {
      width: 42px; height: 42px; border-radius: 13px; display: grid; place-items: center;
      background: var(--mint); color: #15714a; font-size: 22px; font-weight: 700;
    }
    h1, h2, h3, p { margin: 0; }
    .brand-name { font: 700 21px "Space Grotesk", sans-serif; letter-spacing: -.6px; }
    .brand-sub { font-size: 11px; color: var(--muted); margin-top: 2px; letter-spacing: .8px; text-transform: uppercase; }
    .session-pill { background: #fff; border: 1px solid var(--line); border-radius: 30px; padding: 9px 15px; color: var(--muted); font-size: 13px; }
    .session-pill span { display: inline-block; width: 7px; height: 7px; border-radius: 50%; background: var(--mint-strong); margin-right: 7px; }
    .session-pill small { color: var(--muted); font-size: 10px; }
    .header-actions { display: flex; align-items: center; gap: 10px; }
    .account-wrap { position: relative; }
    .account-button {
      display: flex; align-items: center; gap: 8px; min-height: 40px; padding: 8px 12px;
      border: 1px solid var(--line); background: #fff; color: var(--ink); border-radius: 30px;
    }
    .account-avatar {
      width: 24px; height: 24px; display: grid; place-items: center; border-radius: 50%;
      background: var(--mint); color: #15714a; font-size: 11px; font-weight: 700;
    }
    .account-menu {
      position: absolute; right: 0; top: 48px; width: 220px; padding: 10px;
      background: #fff; border: 1px solid var(--line); border-radius: 16px; box-shadow: var(--shadow);
      z-index: 20; display: none;
    }
    .account-menu.open { display: block; }
    .account-profile { padding: 8px 8px 12px; border-bottom: 1px solid var(--line); margin-bottom: 6px; }
    .account-profile strong, .account-profile span { display: block; }
    .account-profile strong { font-size: 13px; }
    .account-profile span { color: var(--muted); font-size: 11px; margin-top: 3px; }
    .account-menu button {
      width: 100%; text-align: left; padding: 10px 8px; background: transparent; color: var(--ink); border-radius: 8px;
    }
    .account-menu button:hover { background: #f3f7f5; transform: none; }
    .auth-overlay {
      position: fixed; inset: 0; z-index: 100; display: none; place-items: center;
      padding: 20px; background: rgba(20, 35, 31, .55); backdrop-filter: blur(8px);
    }
    .auth-overlay.open { display: grid; }
    .auth-modal {
      width: min(420px, 100%); background: #fff; border-radius: 22px; padding: 22px;
      box-shadow: 0 24px 80px rgba(20, 35, 31, .22);
    }
    .auth-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 18px; }
    .auth-head h2 { font: 700 24px "Space Grotesk", sans-serif; }
    .auth-close { width: 34px; height: 34px; display: grid; place-items: center; background: #f2f5f3; color: var(--muted); }
    .auth-tabs { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; padding: 5px; background: #f2f5f3; border-radius: 12px; margin-bottom: 16px; }
    .auth-tabs button { padding: 9px; background: transparent; color: var(--muted); }
    .auth-tabs button.active { background: #fff; color: var(--ink); box-shadow: 0 3px 12px rgba(34, 62, 51, .08); }
    .auth-form { display: none; }
    .auth-form.active { display: grid; gap: 12px; }
    .auth-field { display: grid; gap: 7px; }
    .auth-field label { font-size: 12px; font-weight: 700; }
    .auth-field input {
      width: 100%; height: 44px; border: 1px solid var(--line); border-radius: 10px;
      padding: 0 12px; color: var(--ink); font: 500 14px "DM Sans", sans-serif; outline: none;
    }
    .auth-field input:focus { border-color: var(--mint-strong); box-shadow: 0 0 0 3px rgba(53, 199, 132, .10); }
    .auth-submit { width: 100%; height: 44px; background: var(--ink); color: #fff; margin-top: 4px; }
    .auth-message { min-height: 18px; color: var(--red); font-size: 12px; text-align: center; }
    .auth-demo-note { margin-top: 10px; padding: 10px 12px; background: #fff3e9; color: #9a622f; border-radius: 10px; font-size: 11px; line-height: 1.45; }
    .profile-overlay {
      position: fixed; inset: 0; z-index: 90; display: none; place-items: center;
      padding: 20px; background: rgba(20, 35, 31, .55); backdrop-filter: blur(8px);
    }
    .profile-overlay.open { display: grid; }
    .profile-modal {
      width: min(560px, 100%); background: #fff; border-radius: 22px; padding: 24px;
      max-height: calc(100vh - 32px); overflow-y: auto;
      overscroll-behavior: contain;
      scrollbar-gutter: stable;
      box-shadow: 0 24px 80px rgba(20, 35, 31, .22);
    }
    .profile-head { display: flex; justify-content: space-between; align-items: center; }
    .profile-head h2 { font: 700 24px "Space Grotesk", sans-serif; }
    .profile-head-actions { display: flex; align-items: center; gap: 8px; }
    .profile-edit-shortcut, .profile-reset-button {
      min-height: 34px; padding: 7px 10px; background: #effaf4; color: var(--ink); border: 1px solid var(--line);
    }
    .profile-reset-button { background: #fff3e9; color: #b45f32; }
    .profile-close {
      width: 34px; height: 34px; display: grid; place-items: center;
      background: #f2f5f3; color: var(--muted);
    }
    .profile-summary {
      display: grid; grid-template-columns: 64px 1fr; gap: 14px; align-items: center;
      margin-top: 20px; padding: 18px; border-radius: 16px; background: #f4faf6;
    }
    .profile-avatar-large {
      width: 64px; height: 64px; display: grid; place-items: center;
      border-radius: 18px; background: var(--mint); color: #15714a;
      font: 700 28px "Space Grotesk", sans-serif;
    }
    .profile-summary strong, .profile-summary span { display: block; }
    .profile-summary strong { font: 700 18px "Space Grotesk", sans-serif; }
    .profile-summary span { color: var(--muted); font-size: 12px; margin-top: 4px; }
    .profile-stats { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; margin-top: 14px; }
    .profile-stat {
      display: flex; justify-content: space-between; align-items: end;
      padding: 18px; border: 1px solid var(--line); border-radius: 16px;
    }
    .profile-stat span { color: var(--muted); font-size: 12px; }
    .profile-stat strong { font: 700 38px/1 "Space Grotesk", sans-serif; }
    .profile-stat.total-stat { grid-column: 1 / -1; }
    .profile-exercise-stats {
      grid-column: 1 / -1;
      display: grid; grid-template-columns: repeat(5, minmax(0, 1fr)); gap: 10px;
    }
    .profile-exercise {
      width: 100%; padding: 12px 8px; border: 1px solid var(--line); border-radius: 12px;
      background: #fff; color: var(--ink); text-align: center;
    }
    .profile-exercise strong, .profile-exercise span { display: block; }
    .profile-exercise strong { font: 700 22px "Space Grotesk", sans-serif; }
    .profile-exercise span { min-height: 30px; margin-top: 5px; color: var(--muted); font-size: 10px; }
    .profile-last-workout {
      grid-column: 1 / -1; display: flex; justify-content: space-between; align-items: center;
      margin-top: 2px; padding: 14px 16px; border: 1px solid var(--line); border-radius: 14px;
    }
    .profile-last-workout span { color: var(--muted); font-size: 11px; }
    .profile-last-workout strong { display: block; margin-top: 3px; font: 700 15px "Space Grotesk", sans-serif; }
    .profile-goals {
      grid-column: 1 / -1; padding: 14px 16px; border: 1px solid var(--line); border-radius: 14px;
    }
    .profile-goals-head { display: flex; justify-content: space-between; align-items: center; }
    .profile-goals-head span { color: var(--muted); font-size: 11px; }
    .profile-goals-head strong { font: 700 22px "Space Grotesk", sans-serif; }
    .profile-goal-list { display: grid; gap: 6px; margin-top: 10px; }
    .profile-goal-item { display: flex; justify-content: space-between; gap: 10px; color: var(--muted); font-size: 11px; }
    .profile-edit {
      grid-column: 1 / -1; display: grid; grid-template-columns: 1fr 120px auto; gap: 8px;
      padding: 14px 16px; border: 1px solid var(--line); border-radius: 14px;
    }
    .profile-edit label { color: var(--muted); font-size: 11px; }
    .profile-edit label[for="profileDefaultGoalInput"] { grid-column: 2; }
    .profile-edit input {
      min-width: 0; height: 40px; border: 1px solid var(--line); border-radius: 10px;
      padding: 0 11px; color: var(--ink); font: 500 13px "DM Sans", sans-serif;
    }
    .profile-edit button { height: 40px; padding: 0 14px; background: var(--ink); color: #fff; }
    .profile-edit-message { grid-column: 1 / -1; min-height: 14px; color: var(--red); font-size: 11px; }
    main { display: grid; grid-template-columns: minmax(0, 1.57fr) minmax(330px, .9fr); gap: 22px; }
    .card { background: var(--card); border: 1px solid var(--line); border-radius: 22px; box-shadow: var(--shadow); }
    .camera-card { padding: 12px; }
    .video-wrap {
      position: relative; aspect-ratio: 16 / 10; overflow: hidden; border-radius: 15px;
      background: #182522; min-height: 410px;
    }
    #video { display: none; }
    #output { width: 100%; height: 100%; display: block; object-fit: cover; transform: scaleX(-1); }
    .camera-top { position: absolute; top: 17px; left: 17px; right: 17px; display: flex; justify-content: space-between; z-index: 2; pointer-events: none; }
    .live-badge, .camera-label { background: rgba(20, 35, 31, .72); color: white; border-radius: 20px; padding: 8px 12px; font-size: 12px; backdrop-filter: blur(8px); }
    .live-badge i { display: inline-block; width: 7px; height: 7px; background: #ff6868; border-radius: 50%; margin-right: 7px; box-shadow: 0 0 0 4px rgba(255,104,104,.18); }
    .hint { position: absolute; bottom: 17px; left: 50%; transform: translateX(-50%); padding: 9px 15px; border-radius: 18px; background: rgba(255,255,255,.9); color: var(--ink); font-size: 12px; white-space: nowrap; }
    .camera-footer { display: flex; justify-content: space-between; align-items: center; padding: 15px 5px 3px; }
    .camera-footer p { font-size: 13px; color: var(--muted); }
    .toolbar { display: flex; align-items: center; justify-content: space-between; gap: 12px; padding-top: 12px; }
    .goal-box { display: flex; align-items: center; gap: 10px; padding: 8px 12px; border: 1px solid var(--line); border-radius: 12px; background: #f6faf7; }
    .goal-box label { font-size: 11px; color: var(--muted); letter-spacing: 0.08em; text-transform: uppercase; }
    .goal-box input {
      width: 70px; border: 0; background: transparent; color: var(--ink); font: 700 18px "Space Grotesk", sans-serif; outline: none;
    }
    .select-box {
      display: flex; align-items: center; gap: 10px; padding: 8px 12px; border: 1px solid var(--line); border-radius: 12px; background: white;
    }
    .select-box label { font-size: 11px; color: var(--muted); letter-spacing: 0.08em; text-transform: uppercase; }
    .select-box select {
      border: 0; background: transparent; color: var(--ink); font: 700 15px "DM Sans", sans-serif; outline: none; min-width: 110px;
    }
    button { border: 0; border-radius: 12px; font: 600 13px "DM Sans", sans-serif; cursor: pointer; transition: .2s ease; }
    button:hover { transform: translateY(-1px); filter: brightness(.98); }
    .primary { padding: 11px 18px; background: var(--ink); color: white; }
    .primary.active { background: var(--red); }
    .secondary { padding: 11px 16px; background: #effaf4; color: var(--ink); border: 1px solid var(--line); }
    .side { display: flex; flex-direction: column; gap: 14px; }
    .counter-card { padding: 22px 24px 20px; background: var(--ink); color: white; border: 0; }
    .eyebrow { font-size: 11px; color: #9ab0a7; letter-spacing: 1.4px; text-transform: uppercase; font-weight: 700; }
    .counter-row { display: flex; align-items: end; justify-content: space-between; margin-top: 9px; }
    .count { font: 700 86px/ .88 "Space Grotesk", sans-serif; letter-spacing: -5px; }
    .count-label { color: #a6b9b1; padding-bottom: 6px; font-size: 13px; }
    .progress { height: 5px; border-radius: 5px; background: #3a4b45; margin-top: 22px; overflow: hidden; }
    .progress i { display: block; height: 100%; background: var(--mint-strong); width: 0%; transition: width .35s; }
    .counter-foot { display: flex; justify-content: space-between; margin-top: 11px; font-size: 12px; color: #9ab0a7; }
    .feedback-card { padding: 19px 21px; }
    .section-title { font: 600 16px "Space Grotesk", sans-serif; }
    .feedback-box { display: flex; gap: 11px; align-items: center; margin-top: 15px; padding: 13px; border-radius: 14px; background: #effaf4; color: #257d52; }
    .feedback-box.warning { background: #fff3e9; color: #c46d2c; }
    .feedback-box.neutral { background: #f3f4fa; color: #696c9f; }
    .feedback-icon { font-size: 20px; width: 28px; text-align: center; }
    .feedback-text { font-size: 13px; font-weight: 600; }
    .angles-card { padding: 20px 21px; }
    .angle-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 9px; margin-top: 15px; }
    .angle { border: 1px solid var(--line); border-radius: 13px; padding: 12px 8px; text-align: center; }
    .angle strong { display: block; font: 700 23px "Space Grotesk", sans-serif; margin-bottom: 4px; }
    .angle span { display: block; color: var(--muted); font-size: 11px; }
    .angle small { display: block; margin-top: 7px; font-size: 10px; color: var(--mint-strong); font-weight: 700; }
    .tips-card { padding: 18px 21px; }
    .tips-card ul { padding: 0; list-style: none; display: grid; gap: 10px; margin: 15px 0 0; }
    .tips-card li { display: flex; gap: 9px; font-size: 12px; color: var(--muted); line-height: 1.4; }
    .tips-card li::before { content: "✓"; color: var(--mint-strong); font-weight: 700; }
    .info-stack { margin-top: 26px; display: grid; gap: 22px; }
    .section-header { display: flex; justify-content: space-between; align-items: end; gap: 18px; margin-bottom: 10px; }
    .section-header h2 { font: 700 32px/1.1 "Space Grotesk", sans-serif; letter-spacing: -.8px; }
    .section-sub { color: var(--muted); font-size: 14px; }
    .feature-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 18px; }
    .feature-card {
      background: var(--card); border: 1px solid var(--line); border-radius: 22px; padding: 22px 20px;
      box-shadow: var(--shadow); min-height: 190px;
    }
    .feature-icon {
      width: 46px; height: 46px; border-radius: 14px; background: rgba(53, 199, 132, .12); color: var(--ink);
      display: grid; place-items: center; font-size: 22px; margin-bottom: 18px;
    }
    .feature-card h3 { font: 700 20px "Space Grotesk", sans-serif; margin-bottom: 10px; }
    .feature-card p { font-size: 14px; line-height: 1.6; color: var(--muted); }
    .process-card {
      background: var(--card); border: 1px solid var(--line); border-radius: 26px; overflow: hidden;
      box-shadow: var(--shadow);
    }
    .process-inner { padding: 26px 26px 22px; }
    .process-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 16px; margin-top: 20px; }
    .step { padding: 18px 18px 16px; border: 1px solid var(--line); border-radius: 18px; background: #fbfdfb; }
    .step-no { display: inline-grid; place-items: center; width: 32px; height: 32px; border-radius: 10px; background: var(--mint); font: 700 13px "Space Grotesk", sans-serif; margin-bottom: 14px; }
    .step h3 { font: 700 20px "Space Grotesk", sans-serif; margin-bottom: 10px; }
    .step p { font-size: 14px; line-height: 1.6; color: var(--muted); }
    .cta-banner {
      display: flex; justify-content: space-between; align-items: center; gap: 18px;
      background: linear-gradient(135deg, #182522 0%, #23453b 100%); color: white;
      border-radius: 26px; padding: 28px 28px; box-shadow: var(--shadow);
    }
    .cta-banner h2 { font: 700 30px/1.2 "Space Grotesk", sans-serif; letter-spacing: -.8px; margin-bottom: 8px; }
    .cta-banner p { color: rgba(255,255,255,.78); max-width: 580px; line-height: 1.6; }
    .cta-actions { display: flex; gap: 12px; align-items: center; }
    .secondary {
      padding: 12px 18px; background: rgba(255,255,255,.08); color: white; border: 1px solid rgba(255,255,255,.18);
    }
    .footer {
      margin-top: 10px; display: flex; justify-content: space-between; align-items: center; gap: 18px;
      padding: 18px 8px 8px; color: var(--muted); font-size: 13px;
    }
    .footer-links { display: flex; gap: 18px; }
    .footer-links a { color: var(--muted); text-decoration: none; }
    .loading { position: absolute; inset: 0; display: grid; place-items: center; background: #182522; color: #cfddd7; font-size: 13px; z-index: 3; }
    .loading.hidden { display: none; }
    @media (max-width: 900px) {
      .app-shell { padding: 18px 16px 28px; }
      main { grid-template-columns: 1fr; }
      .video-wrap { min-height: unset; }
      .feature-grid, .process-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .section-header, .cta-banner, .footer { flex-direction: column; align-items: flex-start; }
      .profile-exercise-stats { grid-template-columns: repeat(3, minmax(0, 1fr)); }
    }
    @media (max-width: 500px) {
      header { align-items: flex-start; gap: 10px; }
      .session-pill { font-size: 11px; padding: 7px 9px; }
      .count { font-size: 70px; }
      .hint { font-size: 10px; }
      .profile-overlay { padding: 10px; }
      .profile-modal { max-height: calc(100vh - 20px); padding: 18px 14px; border-radius: 18px; }
      .profile-summary { grid-template-columns: 52px 1fr; gap: 12px; padding: 14px; }
      .profile-avatar-large { width: 52px; height: 52px; border-radius: 14px; font-size: 24px; }
      .profile-stats { gap: 10px; margin-top: 12px; }
      .profile-exercise-stats { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 8px; }
      .profile-exercise { padding: 10px 6px; }
      .profile-goals, .profile-last-workout, .profile-edit { padding: 12px; }
      .profile-head-actions { gap: 5px; }
      .profile-edit-shortcut, .profile-reset-button { max-width: 82px; font-size: 10px; }
      .profile-edit { grid-template-columns: 1fr 92px; }
      .profile-edit label[for="profileDefaultGoalInput"] { grid-column: 2; }
      .profile-edit button { grid-column: 1 / -1; }
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <header>
      <div class="brand">
        <div class="brand-mark">◒</div>
        <div><div class="brand-name">Real Time Exercise</div><div class="brand-sub">Squat Tracking</div></div>
      </div>
      <div class="header-actions">
        <div class="session-pill" id="syncPill" title="สถานะซิงก์ Google Sheets"><span></span><b id="statusText">พร้อมเริ่มเซสชัน</b><small id="syncStatus"> • Local</small></div>
        <div class="account-wrap">
          <button id="accountButton" class="account-button" type="button">
            <span class="account-avatar" id="accountAvatar">?</span>
            <span id="accountButtonText">เข้าสู่ระบบ</span>
          </button>
          <div id="accountMenu" class="account-menu">
            <div class="account-profile">
              <strong id="accountName">ผู้ใช้</strong>
              <span id="accountStats">0 ครั้งรวม</span>
            </div>
            <button id="profileButton" type="button">ดูโปรไฟล์</button>
            <button id="logoutButton" type="button">ออกจากระบบ</button>
          </div>
        </div>
      </div>
    </header>
    <main>
      <section id="cameraSection" class="card camera-card">
        <div class="video-wrap">
          <video id="video" playsinline></video>
          <canvas id="output"></canvas>
          <div class="loading" id="loading">กำลังเตรียมระบบตรวจจับ...</div>
          <div class="camera-top"><div class="live-badge"><i></i>LIVE ANALYSIS</div><div class="camera-label">MediaPipe Pose</div></div>
          <div class="hint" id="hint">กด “เปิดกล้อง” เพื่อเริ่มตรวจจับท่าทาง</div>
        </div>
        <div class="camera-footer">
          <p>ยืนให้เห็นทั้งตัว หันข้างเล็กน้อยเพื่อความแม่นยำ</p>
          <button id="cameraButton" class="primary">เปิดกล้อง</button>
        </div>
        <div class="toolbar">
          <div class="select-box">
            <label for="exerciseSelect">ท่า</label>
            <select id="exerciseSelect">
              <option value="squat">Squat</option>
              <option value="lunge">Lunge</option>
              <option value="pushup">Push Up</option>
              <option value="situp">Sit Up</option>
              <option value="jumpingjack">Jumping Jack</option>
            </select>
          </div>
          <div class="goal-box">
            <label for="goalInput">เป้าหมาย</label>
            <input id="goalInput" type="number" min="5" max="100" value="20" />
          </div>
          <button id="resetButton" class="secondary" type="button">รีเซ็ต</button>
        </div>
      </section>
      <aside class="side">
        <section class="card counter-card">
          <div class="eyebrow">Today's workout</div>
          <div class="counter-row"><div class="count" id="repCount">00</div><div class="count-label" id="repType">REPS<br />SQUATS</div></div>
          <div class="progress"><i id="progressBar"></i></div>
          <div class="counter-foot"><span>เป้าหมาย 20 ครั้ง</span><span id="percent">0%</span></div>
        </section>
        <section class="card feedback-card">
          <div class="section-title">โค้ชแบบเรียลไทม์</div>
          <div class="feedback-box neutral" id="feedbackBox"><div class="feedback-icon" id="feedbackIcon">◌</div><div class="feedback-text" id="feedbackText">รอการเชื่อมต่อกล้อง...</div></div>
        </section>
        <section class="card angles-card">
          <div class="section-title">มุมข้อต่อปัจจุบัน</div>
          <div class="angle-grid">
            <div class="angle"><strong id="kneeAngle">--°</strong><span>หัวเข่า</span><small id="kneeState">รอตรวจจับ</small></div>
            <div class="angle"><strong id="hipAngle">--°</strong><span>สะโพก</span><small id="hipState">รอตรวจจับ</small></div>
            <div class="angle"><strong id="ankleAngle">--°</strong><span>ข้อเท้า</span><small id="ankleState">รอตรวจจับ</small></div>
          </div>
        </section>
        <section class="card tips-card">
          <div class="section-title">ท่าที่ถูกต้อง</div>
          <ul id="tipsList">
            <li>เข่าอยู่ในแนวเดียวกับปลายเท้า</li>
            <li>หลังตรง อกเปิด และมองไปด้านหน้า</li>
            <li>ย่อตัวจนต้นขาขนานกับพื้น</li>
          </ul>
        </section>
      </aside>
    </main>

    <section class="info-stack">
      <div class="section-header">
        <div>
          <div class="eyebrow" style="color: var(--mint-strong);">Why it works</div>
          <h2>ระบบที่ช่วยให้ยกน้ำหนักและออกกำลังกายได้อย่างปลอดภัย</h2>
        </div>
        <div class="section-sub">ปรับให้เหมาะกับการฝึกแอคทีฟและการควบคุมท่าทางแบบเรียลไทม์</div>
      </div>

      <div class="feature-grid">
        <article class="feature-card">
          <div class="feature-icon">◎</div>
          <h3>วิเคราะห์แบบเรียลไทม์</h3>
          <p>ติดตามการเคลื่อนไหวของร่างกายแบบตรงเวลา เพื่อให้คุณทราบทันทีว่า ท่าของคุณอยู่ในช่วงที่เหมาะสมหรือไม่</p>
        </article>
        <article class="feature-card">
          <div class="feature-icon">▣</div>
          <h3>โฟกัสจุดสำคัญ</h3>
          <p>เน้นไปที่ตำแหน่งเข่า สะโพก และข้อเท้า เพื่อให้เห็นจุดที่มักก่อให้เกิดความผิดปกติขณะยกตัว</p>
        </article>
        <article class="feature-card">
          <div class="feature-icon">△</div>
          <h3>จุดยืนที่ถูกต้อง</h3>
          <p>ช่วยให้คนฝึกได้รู้ว่าควรตั้งศีรษะ ลำตัว และท่าทางให้ตรงกับแนวที่ควบคุมแรงกดของร่างกายอย่างถูกต้อง</p>
        </article>
        <article class="feature-card">
          <div class="feature-icon">✦</div>
          <h3>ติดตามความคืบหน้า</h3>
          <p>นับจำนวนครั้งและแสดงสถิติการออกกำลังกายแบบชัดเจนเพื่อเพิ่มแรงจูงใจในการฝึกทุกเซสชัน</p>
        </article>
      </div>
    </section>

    <section class="process-card">
      <div class="process-inner">
        <div class="section-header" style="margin-bottom: 0;">
          <div>
            <div class="eyebrow" style="color: var(--mint-strong);">How it works</div>
            <h2>เริ่มต้นง่าย ๆ ใน 3 ขั้นตอน</h2>
          </div>
        </div>

        <div class="process-grid">
          <div class="step">
            <div class="step-no">1</div>
            <h3>เปิดกล้อง</h3>
            <p>เริ่มระบบและให้กล้องจับภาพร่างกายของคุณให้เห็นทั้งตัวในมุมที่เหมาะสม</p>
          </div>
          <div class="step">
            <div class="step-no">2</div>
            <h3>ตรวจจับท่าทาง</h3>
            <p>ระบบประมวลผลมุมข้อต่อและวิเคราะห์ความถูกต้องของท่าทางแบบเรียลไทม์</p>
          </div>
          <div class="step">
            <div class="step-no">3</div>
            <h3>ปรับและฝึกต่อ</h3>
            <p>รับคำแนะนำทันที แล้วปรับตำแหน่งเพื่อให้การฝึกมีประสิทธิภาพและปลอดภัยยิ่งขึ้น</p>
          </div>
        </div>
      </div>
    </section>

    <section class="cta-banner">
      <div>
        <div class="eyebrow" style="color: rgba(186, 242, 212, 0.9);">Ready to train smarter?</div>
        <h2>เริ่มฝึกกับระบบที่ช่วยคุมท่าทางให้แม่นยำ</h2>
        <p>เหมาะสำหรับผู้เริ่มต้นและผู้ฝึกที่ต้องการควบคุมรูปแบบการวางเท้า, การย่อตัว, และการยืนให้เหมาะสมกับการเคลื่อนไหว</p>
      </div>
      <div class="cta-actions">
        <button class="primary">ทดลองใช้งาน</button>
        <button class="secondary">ดูข้อมูลเพิ่มเติม</button>
      </div>
    </section>

    <footer class="footer">
      <div>© 2026 Real Time Exercise</div>
      <div class="footer-links">
        <a href="#">Features</a>
        <a href="#">Pricing</a>
        <a href="#">Contact</a>
      </div>
    </footer>
  </div>
  <div id="authOverlay" class="auth-overlay" role="dialog" aria-modal="true" aria-labelledby="authTitle">
    <div class="auth-modal">
      <div class="auth-head">
        <h2 id="authTitle">บัญชีผู้ใช้</h2>
        <button id="authClose" class="auth-close" type="button" aria-label="ปิด">×</button>
      </div>
      <div class="auth-tabs">
        <button id="loginTab" class="active" type="button">เข้าสู่ระบบ</button>
        <button id="registerTab" type="button">สมัครสมาชิก</button>
      </div>
      <form id="loginForm" class="auth-form active">
        <div class="auth-field">
          <label for="loginName">ชื่อผู้ใช้</label>
          <input id="loginName" autocomplete="username" required />
        </div>
        <div class="auth-field">
          <label for="loginPassword">รหัสผ่าน</label>
          <input id="loginPassword" type="password" autocomplete="current-password" required />
        </div>
        <button class="auth-submit" type="submit">เข้าสู่ระบบ</button>
      </form>
      <form id="registerForm" class="auth-form">
        <div class="auth-field">
          <label for="registerName">ชื่อผู้ใช้</label>
          <input id="registerName" autocomplete="username" minlength="3" required />
        </div>
        <div class="auth-field">
          <label for="registerPassword">รหัสผ่าน</label>
          <input id="registerPassword" type="password" autocomplete="new-password" minlength="6" required />
        </div>
        <button class="auth-submit" type="submit">สร้างบัญชี</button>
      </form>
      <div id="authMessage" class="auth-message"></div>
      <div class="auth-demo-note">โหมดเดโม่: ข้อมูลบัญชีและสถิติถูกเก็บในเบราว์เซอร์อุปกรณ์นี้เท่านั้น ไม่ควรใช้รหัสผ่านจริง</div>
    </div>
  </div>
  <div id="profileOverlay" class="profile-overlay" role="dialog" aria-modal="true" aria-labelledby="profileTitle">
    <div class="profile-modal">
      <div class="profile-head">
        <h2 id="profileTitle">โปรไฟล์ของฉัน</h2>
        <div class="profile-head-actions">
          <button id="profileEditShortcut" class="profile-edit-shortcut" type="button">แก้ไขโปรไฟล์</button>
          <button id="profileResetButton" class="profile-reset-button" type="button">รีเซ็ตสถิติ</button>
          <button id="profileClose" class="profile-close" type="button" aria-label="ปิด">×</button>
        </div>
      </div>
      <div class="profile-summary">
        <div id="profileAvatar" class="profile-avatar-large">T</div>
        <div>
          <strong id="profileName">Tester</strong>
          <span>บัญชีผู้ใช้ Real Time Exercise</span>
        </div>
      </div>
      <div class="profile-stats">
        <div class="profile-stat total-stat">
          <span>จำนวนครั้งออกกำลังกายรวม</span>
          <strong id="profileTotalReps">0</strong>
        </div>
        <div id="profileExerciseStats" class="profile-exercise-stats"></div>
        <div class="profile-last-workout">
          <div>
            <span>การฝึกครั้งล่าสุด</span>
            <strong id="profileLastWorkout">ยังไม่มีข้อมูลการฝึก</strong>
          </div>
          <strong id="profileLastWorkoutTime"></strong>
        </div>
        <div class="profile-goals">
          <div class="profile-goals-head">
            <span>ประวัติการถึงเป้าหมาย</span>
            <strong id="profileGoalCount">0 ครั้ง</strong>
          </div>
          <div id="profileGoalList" class="profile-goal-list"></div>
        </div>
        <form id="profileEditForm" class="profile-edit">
          <label for="profileDisplayNameInput">ชื่อที่แสดง</label>
          <label for="profileDefaultGoalInput">เป้าหมายเริ่มต้น</label>
          <input id="profileDisplayNameInput" minlength="2" maxlength="30" required />
          <input id="profileDefaultGoalInput" type="number" min="5" max="100" required />
          <button type="submit">บันทึก</button>
          <div id="profileEditMessage" class="profile-edit-message"></div>
        </form>
      </div>
    </div>
  </div>
  <script>
    const video = document.getElementById("video");
    const canvas = document.getElementById("output");
    const ctx = canvas.getContext("2d");
    const cameraButton = document.getElementById("cameraButton");
    const resetButton = document.getElementById("resetButton");
    const goalInput = document.getElementById("goalInput");
    const exerciseSelect = document.getElementById("exerciseSelect");
    const loading = document.getElementById("loading");
    const hint = document.getElementById("hint");
    const statusText = document.getElementById("statusText");
    const syncStatus = document.getElementById("syncStatus");
    const feedbackBox = document.getElementById("feedbackBox");
    const feedbackText = document.getElementById("feedbackText");
    const feedbackIcon = document.getElementById("feedbackIcon");
    const repType = document.getElementById("repType");
    const accountButton = document.getElementById("accountButton");
    const accountMenu = document.getElementById("accountMenu");
    const accountName = document.getElementById("accountName");
    const accountStats = document.getElementById("accountStats");
    const accountAvatar = document.getElementById("accountAvatar");
    const accountButtonText = document.getElementById("accountButtonText");
    const authOverlay = document.getElementById("authOverlay");
    const profileOverlay = document.getElementById("profileOverlay");
    const profileName = document.getElementById("profileName");
    const profileAvatar = document.getElementById("profileAvatar");
    const profileTotalReps = document.getElementById("profileTotalReps");
    const profileExerciseStats = document.getElementById("profileExerciseStats");
    const profileLastWorkout = document.getElementById("profileLastWorkout");
    const profileLastWorkoutTime = document.getElementById("profileLastWorkoutTime");
    const profileGoalCount = document.getElementById("profileGoalCount");
    const profileGoalList = document.getElementById("profileGoalList");
    const profileEditForm = document.getElementById("profileEditForm");
    const profileDisplayNameInput = document.getElementById("profileDisplayNameInput");
    const profileDefaultGoalInput = document.getElementById("profileDefaultGoalInput");
    const profileEditMessage = document.getElementById("profileEditMessage");
    const authMessage = document.getElementById("authMessage");
    const loginForm = document.getElementById("loginForm");
    const registerForm = document.getElementById("registerForm");
    const loginTab = document.getElementById("loginTab");
    const registerTab = document.getElementById("registerTab");
    const ACCOUNTS_KEY = "rte_accounts_v1";
    const SESSION_KEY = "rte_session_v1";
    const PENDING_SYNC_KEY = "rte_pending_sync_v1";
    const GUEST_STATS_KEY = "rte_guest_stats_v1";
    const APPS_SCRIPT_URL = "https://script.google.com/macros/s/AKfycbzF5TJ5vKVQ85D-lcTJ7v7dnqfYYAFY7Jlqd3xJ3B2Imb5MoOiNEwP9FvtCbshjIH6p/exec";
    let camera;
    let running = false;
    let reps = 0;
    let savedReps = 0;
    let activeExercise = "squat";
    let phase = "up";
    let lastFeedback = "";
    let goalReached = false;
    const modeText = { squat: "ซควอท", lunge: "ลังก์", pushup: "พุชอัพ", situp: "ซิทอัพ", jumpingjack: "จัมพิงแจ็ก" };
    const modeNames = { squat: "SQUATS", lunge: "LUNGES", pushup: "PUSH UPS", situp: "SIT UPS", jumpingjack: "JUMPING JACKS" };
    const exerciseTips = {
      squat: [
        "เข่าอยู่ในแนวเดียวกับปลายเท้า",
        "หลังตรง อกเปิด และมองไปด้านหน้า",
        "ย่อตัวจนต้นขาขนานกับพื้น"
      ],
      lunge: [
        "วางเท้าแยกให้พอเหมาะและควบคุมการลง",
        "เข่าหน้าต้องอยู่เหนือเท้าด้านหน้า",
        "รักษาวางตัวให้ตรงและลำตัวตั้งตรง"
      ],
      pushup: [
        "มือและไหล่ชัดเจนและอยู่ในแนวเดียวกัน",
        "ลำตัวตรงจากศีรษะถึงเท้า",
        "ลดศอกลงจนระดับหน้าอกแล้วดันตัวขึ้น"
      ],
      situp: [
        "นอนราบให้เห็นศีรษะและสะโพกชัดเจน",
        "ยกตัวขึ้นจนไหล่ยกจากพื้นแล้วค่อยกลับลง",
        "รักษาเท้าและศีรษะให้อยู่ในแนวที่ควบคุม"
      ],
      jumpingjack: [
        "ยืนตรงและให้แขนเหยียดออกตามแนวร่างกาย",
        "ยกแขนและขาออกตามจังหวะแบบสม่ำเสมอ",
        "ลำตัวและเท้าควรคงมั่นขณะกระโดด"
      ]
    };

    const mp = {
      LEFT_SHOULDER: 11, RIGHT_SHOULDER: 12,
      LEFT_ELBOW: 13, RIGHT_ELBOW: 14,
      LEFT_WRIST: 15, RIGHT_WRIST: 16,
      LEFT_HIP: 23, RIGHT_HIP: 24,
      LEFT_KNEE: 25, RIGHT_KNEE: 26,
      LEFT_ANKLE: 27, RIGHT_ANKLE: 28,
      LEFT_FOOT: 31, RIGHT_FOOT: 32
    };
    function getAccounts() {
      try { return JSON.parse(localStorage.getItem(ACCOUNTS_KEY) || "{}"); }
      catch (_) { return {}; }
    }
    function saveAccounts(accounts) {
      localStorage.setItem(ACCOUNTS_KEY, JSON.stringify(accounts));
    }
    async function hashPassword(password) {
      const bytes = new TextEncoder().encode(password);
      const digest = await crypto.subtle.digest("SHA-256", bytes);
      return Array.from(new Uint8Array(digest)).map(byte => byte.toString(16).padStart(2, "0")).join("");
    }
    async function callAppsScript(payload) {
      syncStatus.textContent = " • กำลังซิงก์";
      try {
        const response = await fetch(APPS_SCRIPT_URL, {
          method: "POST",
          headers: { "Content-Type": "text/plain;charset=utf-8" },
          body: JSON.stringify(payload),
          redirect: "follow"
        });
        const text = await response.text();
        let result = {};
        try { result = text ? JSON.parse(text) : {}; }
        catch (_) {
          syncStatus.textContent = " • ค้าง Local";
          return { success: false, error: "Apps Script returned a non-JSON response" };
        }
        const success = result.success !== false;
        syncStatus.textContent = success ? " • Synced" : " • ค้าง Local";
        return success ? { ...result, success: true } : result;
      } catch (_) {
        syncStatus.textContent = " • ค้าง Local";
        return { success: false, error: "ไม่สามารถเชื่อม Google Sheets ได้" };
      }
    }
    function getPendingSync() {
      try { return JSON.parse(localStorage.getItem(PENDING_SYNC_KEY) || "[]"); }
      catch (_) { return []; }
    }
    function addPendingSync(payload) {
      const pending = getPendingSync();
      pending.push({ ...payload, queuedAt: new Date().toISOString() });
      localStorage.setItem(PENDING_SYNC_KEY, JSON.stringify(pending.slice(-100)));
      syncStatus.textContent = ` • ค้าง ${pending.length}`;
    }
    async function syncPendingActions() {
      const pending = getPendingSync();
      if (!pending.length) return;
      const remaining = [];
      for (const payload of pending) {
        const result = await callAppsScript(payload);
        if (!result.success) remaining.push(payload);
      }
      localStorage.setItem(PENDING_SYNC_KEY, JSON.stringify(remaining));
      syncStatus.textContent = remaining.length ? ` • ค้าง ${remaining.length}` : " • Synced";
    }
    function mergeGuestStatsIntoAccount(username) {
      let guest = {};
      try { guest = JSON.parse(localStorage.getItem(GUEST_STATS_KEY) || "{}"); }
      catch (_) { guest = {}; }
      if (!guest.totalReps && !Object.keys(guest.exerciseStats || {}).length) return;
      const accounts = getAccounts();
      const account = accounts[username];
      if (!account) return;
      account.totalReps = Number(account.totalReps || 0) + Number(guest.totalReps || 0);
      account.exerciseStats = account.exerciseStats || {};
      Object.entries(guest.exerciseStats || {}).forEach(([exercise, reps]) => {
        account.exerciseStats[exercise] = Number(account.exerciseStats[exercise] || 0) + Number(reps);
      });
      if (guest.lastWorkout) account.lastWorkout = guest.lastWorkout;
      saveAccounts(accounts);
      localStorage.removeItem(GUEST_STATS_KEY);
      refreshAccountUI();
      Object.entries(guest.exerciseStats || {}).forEach(([exercise, reps]) => {
        const payload = {
          action: "saveWorkout",
          username,
          passwordHash: account.passwordHash,
          exercise,
          reps: Number(reps),
          date: guest.lastWorkout?.date || new Date().toISOString()
        };
        callAppsScript(payload).then(result => {
          if (!result.success) addPendingSync(payload);
        });
      });
    }
    function getCurrentUser() {
      try { return JSON.parse(localStorage.getItem(SESSION_KEY) || "null"); }
      catch (_) { return null; }
    }
    function setCurrentUser(username) {
      if (username) localStorage.setItem(SESSION_KEY, JSON.stringify({ username }));
      else localStorage.removeItem(SESSION_KEY);
      refreshAccountUI();
    }
    function refreshAccountUI() {
      const current = getCurrentUser();
      if (!current) {
        let guest = {};
        try { guest = JSON.parse(localStorage.getItem(GUEST_STATS_KEY) || "{}"); }
        catch (_) { guest = {}; }
        accountButtonText.textContent = "เข้าสู่ระบบ";
        accountAvatar.textContent = "?";
        accountName.textContent = "ยังไม่ได้เข้าสู่ระบบ";
        accountStats.textContent = `${Number(guest.totalReps || 0)} ครั้งรวม`;
        accountMenu.classList.remove("open");
        return;
      }
      const accounts = getAccounts();
      const account = accounts[current.username];
      if (!account) {
        setCurrentUser(null);
        return;
      }
      const displayName = account.displayName || current.username;
      const initial = displayName.trim().charAt(0).toUpperCase();
      accountAvatar.textContent = initial || "U";
      accountButtonText.textContent = displayName;
      accountName.textContent = displayName;
      if (goalInput && account.defaultGoal) goalInput.value = Number(account.defaultGoal);
      const lastWorkout = account.lastWorkout;
      const exerciseLabel = lastWorkout ? (modeText[lastWorkout.exercise] || lastWorkout.exercise) : "ยังไม่เคยฝึก";
      accountStats.textContent = `${Number(account.totalReps || 0)} ครั้งรวม • ${exerciseLabel}`;
    }
    function openAuth(tab = "login") {
      authOverlay.classList.add("open");
      switchAuthTab(tab);
      authMessage.textContent = "";
      setTimeout(() => document.getElementById(tab === "login" ? "loginName" : "registerName").focus(), 50);
    }
    function closeAuth() {
      authOverlay.classList.remove("open");
      authMessage.textContent = "";
    }
    function mergeRemoteProfile(username, remote) {
      const profile = remote.profile || remote.data || remote;
      if (!profile || typeof profile !== "object") return;
      const accounts = getAccounts();
      const account = accounts[username];
      if (!account) return;
      if (profile.displayName) account.displayName = profile.displayName;
      if (profile.defaultGoal) account.defaultGoal = Number(profile.defaultGoal);
      if (profile.totalReps != null) account.totalReps = Number(profile.totalReps);
      if (profile.exerciseStats) account.exerciseStats = profile.exerciseStats;
      if (profile.lastWorkout) account.lastWorkout = profile.lastWorkout;
      if (Array.isArray(profile.goalHistory)) account.goalHistory = profile.goalHistory;
      if (Array.isArray(profile.workoutHistory)) account.workoutHistory = profile.workoutHistory;
      saveAccounts(accounts);
      refreshAccountUI();
    }
    async function openProfile(reloading = false) {
      const current = getCurrentUser();
      if (!current) return;
      const account = getAccounts()[current.username];
      if (!account) return;
      const displayName = account.displayName || current.username;
      const initial = displayName.trim().charAt(0).toUpperCase();
      profileName.textContent = displayName;
      profileAvatar.textContent = initial || "U";
      profileDisplayNameInput.value = displayName;
      profileDefaultGoalInput.value = Number(account.defaultGoal || 20);
      profileEditMessage.textContent = "";
      profileTotalReps.textContent = Number(account.totalReps || 0);
      const exerciseStats = account.exerciseStats || {};
      profileExerciseStats.innerHTML = Object.keys(modeText).map(mode => `
        <button class="profile-exercise" type="button" data-exercise="${mode}" title="เริ่มฝึก${modeText[mode]}">
          <strong>${Number(exerciseStats[mode] || 0)}</strong>
          <span>${modeText[mode]}</span>
        </button>
      `).join("");
      const lastWorkout = account.lastWorkout;
      if (lastWorkout) {
        profileLastWorkout.textContent = `${modeText[lastWorkout.exercise] || lastWorkout.exercise} • ${Number(lastWorkout.reps || 0)} ครั้ง`;
        const workoutDate = new Date(lastWorkout.date);
        profileLastWorkoutTime.textContent = Number.isNaN(workoutDate.getTime())
          ? ""
          : workoutDate.toLocaleString("th-TH", { dateStyle: "medium", timeStyle: "short" });
      } else {
        profileLastWorkout.textContent = "ยังไม่มีข้อมูลการฝึก";
        profileLastWorkoutTime.textContent = "";
      }
      const goalHistory = Array.isArray(account.goalHistory) ? account.goalHistory : [];
      profileGoalCount.textContent = `${goalHistory.length} ครั้ง`;
      profileGoalList.innerHTML = goalHistory.length
        ? goalHistory.slice(-3).reverse().map(item => {
          const date = new Date(item.date);
          const dateText = Number.isNaN(date.getTime())
            ? ""
            : date.toLocaleString("th-TH", { dateStyle: "medium", timeStyle: "short" });
          return `<div class="profile-goal-item"><span>${modeText[item.exercise] || item.exercise} • เป้าหมาย ${item.target} ครั้ง</span><span>${dateText}</span></div>`;
        }).join("")
        : `<div class="profile-goal-item"><span>ยังไม่มีประวัติการถึงเป้าหมาย</span></div>`;
      profileOverlay.classList.add("open");
      accountMenu.classList.remove("open");
      if (!reloading) {
        const authPayload = {
          action: "getProfile",
          username: current.username,
          passwordHash: account.passwordHash
        };
        callAppsScript(authPayload).then(result => {
          if (result.success) {
            mergeRemoteProfile(current.username, result.profile ? result : result);
            openProfile(true);
          }
        });
      }
    }
    function closeProfile() {
      profileOverlay.classList.remove("open");
    }
    function switchAuthTab(tab) {
      const loginActive = tab === "login";
      loginTab.classList.toggle("active", loginActive);
      registerTab.classList.toggle("active", !loginActive);
      loginForm.classList.toggle("active", loginActive);
      registerForm.classList.toggle("active", !loginActive);
      authMessage.textContent = "";
    }
    function saveWorkoutReps(repsToSave) {
      const current = getCurrentUser();
      if (!current) {
        let guest = {};
        try { guest = JSON.parse(localStorage.getItem(GUEST_STATS_KEY) || "{}"); }
        catch (_) { guest = {}; }
        guest.totalReps = Number(guest.totalReps || 0) + repsToSave;
        guest.exerciseStats = guest.exerciseStats || {};
        const exercise = exerciseSelect.value;
        guest.exerciseStats[exercise] = Number(guest.exerciseStats[exercise] || 0) + repsToSave;
        guest.lastWorkout = {
          exercise,
          reps: repsToSave,
          date: new Date().toISOString()
        };
        localStorage.setItem(GUEST_STATS_KEY, JSON.stringify(guest));
        return;
      }
      const accounts = getAccounts();
      const account = accounts[current.username];
      if (!account) return;
      account.totalReps = Number(account.totalReps || 0) + repsToSave;
      account.exerciseStats = account.exerciseStats || {};
      const exercise = exerciseSelect.value;
      account.exerciseStats[exercise] = Number(account.exerciseStats[exercise] || 0) + repsToSave;
      const previousWorkoutReps = Number(account.lastWorkout?.reps || 0);
      const sameSession = account.lastWorkout?.exercise === exercise &&
        repsToSave > 0 && Number(account.lastWorkout?.reps || 0) >= 0;
      account.lastWorkout = {
        exercise,
        reps: sameSession ? previousWorkoutReps + repsToSave : repsToSave,
        date: new Date().toISOString()
      };
      saveAccounts(accounts);
      refreshAccountUI();
      const workoutPayload = {
        action: "saveWorkout",
        username: current.username,
        passwordHash: account.passwordHash,
        exercise,
        reps: repsToSave,
        date: new Date().toISOString()
      };
      callAppsScript(workoutPayload).then(result => {
        if (!result.success) addPendingSync(workoutPayload);
      });
    }
    function finalizeCurrentWorkout(exercise = exerciseSelect.value) {
      const current = getCurrentUser();
      if (!current || savedReps < 1) return;
      const accounts = getAccounts();
      const account = accounts[current.username];
      if (!account) return;
      account.workoutHistory = Array.isArray(account.workoutHistory) ? account.workoutHistory : [];
      account.workoutHistory.push({
        exercise,
        reps: savedReps,
        date: new Date().toISOString()
      });
      if (account.workoutHistory.length > 50) account.workoutHistory.shift();
      saveAccounts(accounts);
      refreshAccountUI();
      callAppsScript({
        action: "saveWorkout",
        username: current.username,
        passwordHash: account.passwordHash,
        exercise,
        reps: savedReps,
        date: new Date().toISOString()
      }).then(result => {
        if (!result.success) addPendingSync({
          action: "saveWorkout",
          username: current.username,
          passwordHash: account.passwordHash,
          exercise,
          reps: savedReps,
          date: new Date().toISOString()
        });
      });
    }
    const angle = (a, b, c) => {
      const ab = { x: a.x - b.x, y: a.y - b.y }, cb = { x: c.x - b.x, y: c.y - b.y };
      const cosine = (ab.x * cb.x + ab.y * cb.y) / (Math.hypot(ab.x, ab.y) * Math.hypot(cb.x, cb.y));
      return Math.round(Math.acos(Math.min(1, Math.max(-1, cosine))) * 180 / Math.PI);
    };
    const point = (landmarks, index) => landmarks[index];
    const visible = (landmarks, ids) => ids.every(id => landmarks[id] && landmarks[id].visibility > .55);
    const average = (a, b) => Math.round((a + b) / 2);
    function setExerciseTips(mode) {
      const list = document.getElementById("tipsList");
      const items = (exerciseTips[mode] || exerciseTips.squat).map(tip => `<li>${tip}</li>`).join("");
      list.innerHTML = items;
    }
    function setFeedback(type, icon, text) {
      if (lastFeedback === text) return;
      lastFeedback = text;
      feedbackBox.className = "feedback-box " + type;
      feedbackIcon.textContent = icon;
      feedbackText.textContent = text;
    }
    function setAngle(id, stateId, value, state) {
      document.getElementById(id).textContent = value ? value + "°" : "--°";
      document.getElementById(stateId).textContent = state;
    }
    function updateWorkoutLabel() {
      const mode = exerciseSelect.value;
      const label = modeNames[mode] || "SQUATS";
      repType.innerHTML = "REPS<br />" + label;
    }
    function applyExerciseMode() {
      const mode = exerciseSelect.value;
      activeExercise = mode;
      const label = modeText[mode] || "ซควอท";
      phase = "up";
      reps = 0;
      savedReps = 0;
      goalReached = false;
      updateWorkoutLabel();
      setExerciseTips(mode);
      updateCounter();
      statusText.textContent = "พร้อมเริ่มเซสชัน";
      if (mode === "squat") {
        hint.textContent = "เริ่มทำซควอทแล้วค่อยลดตัวลง";
        setFeedback("neutral", "◌", "โหมด: " + label + " — ยืนให้เห็นทั้งตัว");
      } else if (mode === "lunge") {
        hint.textContent = "ยืนตรงแล้วเหยียดขาออกด้านข้าง";
        setFeedback("neutral", "◌", "โหมด: " + label + " — ให้เห็นขาทั้งสองข้าง");
      } else if (mode === "pushup") {
        hint.textContent = "เริ่มทำพุชอัพและคงลำตัวตรง";
        setFeedback("neutral", "◌", "โหมด: " + label + " — ให้เห็นมือและไหล่ชัดเจน");
      } else if (mode === "situp") {
        hint.textContent = "นอนราบแล้วยกตัวขึ้นอย่างช้า ๆ";
        setFeedback("neutral", "◌", "โหมด: " + label + " — ให้เห็นศีรษะและสะโพกชัดเจน");
      } else {
        hint.textContent = "กระโดดและเหยียดแขนออกตามจังหวะ";
        setFeedback("neutral", "◌", "โหมด: " + label + " — ให้เห็นทั้งตัวและแขนด้านข้าง");
      }
    }
    function onResults(results) {
      loading.classList.add("hidden");
      canvas.width = video.videoWidth || 640;
      canvas.height = video.videoHeight || 400;
      ctx.save();
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      ctx.scale(-1, 1);
      ctx.translate(-canvas.width, 0);
      ctx.drawImage(results.image, 0, 0, canvas.width, canvas.height);
      if (results.poseLandmarks) {
        drawConnectors(ctx, results.poseLandmarks, POSE_CONNECTIONS, { color: "#baf2d4", lineWidth: 3 });
        drawLandmarks(ctx, results.poseLandmarks, { color: "#ffffff", fillColor: "#35c784", lineWidth: 1, radius: 4 });
        analyze(results.poseLandmarks);
      } else {
        setFeedback("neutral", "◌", "ไม่พบร่างกาย — ลองถอยห่างจากกล้อง");
      }
      ctx.restore();
    }
    function analyzeSquat(l) {
      const leftIds = [mp.LEFT_SHOULDER, mp.LEFT_HIP, mp.LEFT_KNEE, mp.LEFT_ANKLE, mp.LEFT_FOOT];
      const rightIds = [mp.RIGHT_SHOULDER, mp.RIGHT_HIP, mp.RIGHT_KNEE, mp.RIGHT_ANKLE, mp.RIGHT_FOOT];
      if (!visible(l, leftIds) && !visible(l, rightIds)) {
        setFeedback("neutral", "◌", "ขยับให้เห็นร่างกายทั้งตัวในกล้อง");
        return;
      }
      const sides = [];
      if (visible(l, leftIds)) sides.push({ knee: angle(point(l, mp.LEFT_HIP), point(l, mp.LEFT_KNEE), point(l, mp.LEFT_ANKLE)), hip: angle(point(l, mp.LEFT_SHOULDER), point(l, mp.LEFT_HIP), point(l, mp.LEFT_KNEE)), ankle: angle(point(l, mp.LEFT_KNEE), point(l, mp.LEFT_ANKLE), point(l, mp.LEFT_FOOT)) });
      if (visible(l, rightIds)) sides.push({ knee: angle(point(l, mp.RIGHT_HIP), point(l, mp.RIGHT_KNEE), point(l, mp.RIGHT_ANKLE)), hip: angle(point(l, mp.RIGHT_SHOULDER), point(l, mp.RIGHT_HIP), point(l, mp.RIGHT_KNEE)), ankle: angle(point(l, mp.RIGHT_KNEE), point(l, mp.RIGHT_ANKLE), point(l, mp.RIGHT_FOOT)) });
      const knee = average(...sides.map(s => s.knee)), hip = average(...sides.map(s => s.hip)), ankle = average(...sides.map(s => s.ankle));
      setAngle("kneeAngle", "kneeState", knee, knee < 100 ? "ลงได้ดี" : "กำลังขึ้น");
      setAngle("hipAngle", "hipState", hip, hip < 80 ? "ลงได้ดี" : "กำลังขึ้น");
      setAngle("ankleAngle", "ankleState", ankle, ankle > 65 ? "มั่นคง" : "เช็กระยะ");
      const kneeInLine = sides.every(s => s.ankle > 55);
      if (!kneeInLine) setFeedback("warning", "!", "รักษาเข่าให้อยู่แนวเดียวกับปลายเท้า");
      else if (knee < 100 && hip < 110) {
        if (phase === "up") phase = "down";
        setFeedback("good", "✓", "ดีมาก! ค้างไว้เล็กน้อยแล้วดันตัวขึ้น");
      } else {
        if (phase === "down" && knee > 145) {
          reps++;
          phase = "up";
          updateCounter();
        }
        setFeedback("good", "✓", "ท่าดีมาก รักษาหลังให้ตรงไว้");
      }
    }
    function analyzeLunge(l) {
      const leftLeg = [mp.LEFT_HIP, mp.LEFT_KNEE, mp.LEFT_ANKLE];
      const rightLeg = [mp.RIGHT_HIP, mp.RIGHT_KNEE, mp.RIGHT_ANKLE];
      const leftVisible = visible(l, leftLeg);
      const rightVisible = visible(l, rightLeg);
      if (!leftVisible && !rightVisible) {
        setFeedback("neutral", "◌", "ยืนให้เห็นขาทั้งสองข้างในกล้อง");
        return;
      }
      const leftKnee = leftVisible ? angle(point(l, mp.LEFT_HIP), point(l, mp.LEFT_KNEE), point(l, mp.LEFT_ANKLE)) : 180;
      const rightKnee = rightVisible ? angle(point(l, mp.RIGHT_HIP), point(l, mp.RIGHT_KNEE), point(l, mp.RIGHT_ANKLE)) : 180;
      const kneeAvg = Math.round((leftKnee + rightKnee) / 2);
      const leftDown = leftVisible && leftKnee < 100;
      const rightDown = rightVisible && rightKnee < 100;
      setAngle("kneeAngle", "kneeState", kneeAvg, leftDown || rightDown ? "ลงได้ดี" : "กำลังขึ้น");
      setAngle("hipAngle", "hipState", kneeAvg, "ค้างไว้");
      setAngle("ankleAngle", "ankleState", kneeAvg, "รักษาเท้า");
      if ((leftDown || rightDown) && phase === "up") {
        phase = "down";
        setFeedback("good", "✓", "ดีมาก! ลดตัวลงให้ลึกขึ้น");
      } else if (phase === "down" && ((leftKnee > 150 && leftVisible) || (rightKnee > 150 && rightVisible))) {
        reps++;
        phase = "up";
        updateCounter();
        setFeedback("good", "✓", "ครบ 1 ครั้งแล้ว! ค่อยยกตัวกลับ");
      } else if (!leftDown && !rightDown) {
        setFeedback("warning", "!", "ลดลำตัวและขาลงให้เห็นมุมเข่าชัดเจน");
      }
    }
    function analyzePushUp(l) {
      const leftIds = [mp.LEFT_SHOULDER, mp.LEFT_ELBOW, mp.LEFT_WRIST];
      const rightIds = [mp.RIGHT_SHOULDER, mp.RIGHT_ELBOW, mp.RIGHT_WRIST];
      if (!visible(l, leftIds) && !visible(l, rightIds)) {
        setFeedback("neutral", "◌", "ยกมือและไหล่ให้เห็นชัดเจนในกล้อง");
        return;
      }
      const leftAngle = visible(l, leftIds) ? angle(point(l, mp.LEFT_SHOULDER), point(l, mp.LEFT_ELBOW), point(l, mp.LEFT_WRIST)) : 180;
      const rightAngle = visible(l, rightIds) ? angle(point(l, mp.RIGHT_SHOULDER), point(l, mp.RIGHT_ELBOW), point(l, mp.RIGHT_WRIST)) : 180;
      const lowerAngle = Math.min(leftAngle, rightAngle);
      const upperAngle = Math.max(leftAngle, rightAngle);
      setAngle("kneeAngle", "kneeState", Math.round(lowerAngle), lowerAngle < 100 ? "ลงได้ดี" : "กำลังขึ้น");
      setAngle("hipAngle", "hipState", Math.round(upperAngle), "ลำตัวตรง");
      setAngle("ankleAngle", "ankleState", Math.round((leftAngle + rightAngle) / 2), "มือตั้งตรง");
      if (phase === "up" && lowerAngle < 100) {
        phase = "down";
        setFeedback("good", "✓", "ดีมาก! ค่อยลดตัวลงให้ลึกขึ้น");
      } else if (phase === "down" && upperAngle > 150) {
        reps++;
        phase = "up";
        updateCounter();
        setFeedback("good", "✓", "ครบ 1 ครั้งแล้ว! ดันตัวขึ้นต่อ");
      } else {
        setFeedback("warning", "!", "รักษาลำตัวตรง และให้ข้อศอกยกตัวขึ้นเต็ม");
      }
    }
    function analyzeSitUp(l) {
      const shoulders = [mp.LEFT_SHOULDER, mp.RIGHT_SHOULDER];
      const hips = [mp.LEFT_HIP, mp.RIGHT_HIP];
      const knees = [mp.LEFT_KNEE, mp.RIGHT_KNEE];
      if (!visible(l, shoulders.concat(hips, knees))) {
        setFeedback("neutral", "◌", "นอนให้เห็นไหล่ สะโพก และเข่าให้ชัดเจน");
        return;
      }
      const shoulderY = average(point(l, mp.LEFT_SHOULDER).y, point(l, mp.RIGHT_SHOULDER).y);
      const hipY = average(point(l, mp.LEFT_HIP).y, point(l, mp.RIGHT_HIP).y);
      const kneeY = average(point(l, mp.LEFT_KNEE).y, point(l, mp.RIGHT_KNEE).y);
      const torsoLift = Math.abs(shoulderY - hipY);
      const kneeDistance = Math.abs(kneeY - hipY);
      setAngle("kneeAngle", "kneeState", Math.round(torsoLift * 4), torsoLift > 18 ? "ยกตัวดี" : "คว่ำตัว");
      setAngle("hipAngle", "hipState", Math.round(kneeDistance * 6), kneeDistance > 10 ? "ใช้งานได้" : "รอเริ่ม");
      setAngle("ankleAngle", "ankleState", Math.round((shoulderY + kneeY) / 2), "รักษาเท้าตรง");
      if (phase === "up" && torsoLift > 20) {
        phase = "down";
        setFeedback("good", "✓", "ดีมาก! ค่อยยกตัวขึ้นและคงศีรษะให้ตรง");
      } else if (phase === "down" && torsoLift < 12) {
        reps++;
        phase = "up";
        updateCounter();
        setFeedback("good", "✓", "ครบ 1 ครั้งแล้ว! กลับลงช้า ๆ ต่อ");
      } else {
        setFeedback("warning", "!", "ยกตัวช้าลงและรักษาภาพรวมของลำตัวให้ตรง");
      }
    }
    function analyzeJumpingJack(l) {
      const leftShoulder = point(l, mp.LEFT_SHOULDER);
      const rightShoulder = point(l, mp.RIGHT_SHOULDER);
      const leftHip = point(l, mp.LEFT_HIP);
      const rightHip = point(l, mp.RIGHT_HIP);
      if (!leftShoulder || !rightShoulder || !leftHip || !rightHip) {
        setFeedback("neutral", "◌", "ให้เห็นไหล่และสะโพกชัดเจนในกล้อง");
        return;
      }
      const shoulderSpread = Math.abs(leftShoulder.x - rightShoulder.x) * 100;
      const hipSpread = Math.abs(leftHip.x - rightHip.x) * 100;
      const spread = Math.max(shoulderSpread, hipSpread);
      setAngle("kneeAngle", "kneeState", Math.round(spread), spread > 30 ? "ขยายตัวดี" : "ปิดเท้า");
      setAngle("hipAngle", "hipState", Math.round(shoulderSpread), shoulderSpread > 20 ? "แขนกว้าง" : "แขนหุบ");
      setAngle("ankleAngle", "ankleState", Math.round(hipSpread), hipSpread > 18 ? "เท้ากว้าง" : "เท้ารวม");
      if (phase === "up" && spread > 35) {
        phase = "down";
        setFeedback("good", "✓", "ดีมาก! คงท่าดังกล้างแขนและขา");
      } else if (phase === "down" && spread < 20) {
        reps++;
        phase = "up";
        updateCounter();
        setFeedback("good", "✓", "ครบ 1 ครั้งแล้ว! กระโดดและเหยียดต่อ");
      } else {
        setFeedback("warning", "!", "เหยียดแขนและขาออกให้กว้างขึ้น");
      }
    }
    function analyze(l) {
      const mode = exerciseSelect.value;
      if (mode === "squat") analyzeSquat(l);
      else if (mode === "lunge") analyzeLunge(l);
      else if (mode === "pushup") analyzePushUp(l);
      else if (mode === "situp") analyzeSitUp(l);
      else analyzeJumpingJack(l);
    }
    function updateCounter() {
      const target = Math.max(1, Number(goalInput.value) || 20);
      if (reps > savedReps) {
        saveWorkoutReps(reps - savedReps);
        savedReps = reps;
      }
      document.getElementById("repCount").textContent = String(reps).padStart(2, "0");
      const percent = Math.min(100, Math.round(reps / target * 100));
      document.getElementById("progressBar").style.width = percent + "%";
      document.getElementById("percent").textContent = percent + "%";

      if (reps >= target && !goalReached) {
        goalReached = true;
        statusText.textContent = "ถึงเป้าหมายแล้ว";
        setFeedback("good", "★", "เยี่ยมมาก! คุณทำลุล่วงเป้าหมายแล้ว");
        const current = getCurrentUser();
        if (current) {
          const accounts = getAccounts();
          const account = accounts[current.username];
          if (account) {
            account.goalHistory = Array.isArray(account.goalHistory) ? account.goalHistory : [];
            account.goalHistory.push({
              exercise: exerciseSelect.value,
              target,
              date: new Date().toISOString()
            });
            saveAccounts(accounts);
            refreshAccountUI();
            callAppsScript({
              action: "saveGoal",
              username: current.username,
              passwordHash: account.passwordHash,
              exercise: exerciseSelect.value,
              target,
              date: new Date().toISOString()
            }).then(result => {
              if (!result.success) addPendingSync({
                action: "saveGoal",
                username: current.username,
                passwordHash: account.passwordHash,
                exercise: exerciseSelect.value,
                target,
                date: new Date().toISOString()
              });
            });
          }
        }
      } else if (reps < target) {
        goalReached = false;
      }
    }
    function resetSession() {
      reps = 0;
      savedReps = 0;
      phase = "up";
      goalReached = false;
      updateCounter();
      setFeedback("neutral", "◌", "เซสชันใหม่พร้อมใช้งาน");
      statusText.textContent = "พร้อมเริ่มเซสชัน";
      hint.textContent = exerciseSelect.value === "squat" ? "เริ่มทำซควอทใหม่อีกครั้ง" : exerciseSelect.value === "lunge" ? "เริ่มทำลังก์ใหม่อีกครั้ง" : "เริ่มทำพุชอัพใหม่อีกครั้ง";
    }
    async function startCamera() {
      if (running) {
        finalizeCurrentWorkout(activeExercise);
        camera.stop();
        video.srcObject?.getTracks().forEach(track => track.stop());
        running = false;
        cameraButton.textContent = "เปิดกล้อง";
        cameraButton.classList.remove("active");
        statusText.textContent = "พร้อมเริ่มเซสชัน";
        hint.textContent = "กด “เปิดกล้อง” เพื่อเริ่มตรวจจับท่าทาง";
        setFeedback("neutral", "◌", "รอการเชื่อมต่อกล้อง...");
        return;
      }
      try {
        loading.classList.remove("hidden");
        const pose = new Pose({ locateFile: file => `https://cdn.jsdelivr.net/npm/@mediapipe/pose/${file}` });
        pose.setOptions({ modelComplexity: 1, smoothLandmarks: true, enableSegmentation: false, minDetectionConfidence: .6, minTrackingConfidence: .6 });
        pose.onResults(onResults);
        camera = new Camera(video, { onFrame: async () => { await pose.send({ image: video }); }, width: 1280, height: 720 });
        await camera.start();
        running = true; cameraButton.textContent = "ปิดกล้อง"; cameraButton.classList.add("active"); statusText.textContent = "กำลังตรวจจับ"; hint.textContent = "ย่อตัวลงให้ต้นขาขนานกับพื้น";
        setFeedback("good", "✓", "พร้อมแล้ว! เริ่มทำ Squat ได้เลย");
      } catch (error) {
        loading.classList.add("hidden");
        setFeedback("warning", "!", "ไม่สามารถเปิดกล้องได้ — โปรดอนุญาตการเข้าถึงกล้อง");
        statusText.textContent = "ไม่พบกล้อง";
      }
    }
    cameraButton.addEventListener("click", startCamera);
    resetButton.addEventListener("click", () => {
      phase = "up";
      finalizeCurrentWorkout(activeExercise);
      resetSession();
    });
    accountButton.addEventListener("click", () => {
      if (getCurrentUser()) accountMenu.classList.toggle("open");
      else openAuth("login");
    });
    document.getElementById("profileButton").addEventListener("click", openProfile);
    document.getElementById("profileClose").addEventListener("click", closeProfile);
    profileOverlay.addEventListener("click", event => {
      if (event.target === profileOverlay) closeProfile();
    });
    document.getElementById("profileEditShortcut").addEventListener("click", () => {
      profileEditForm.scrollIntoView({ behavior: "smooth", block: "center" });
      profileDisplayNameInput.focus();
    });
    profileExerciseStats.addEventListener("click", event => {
      const card = event.target.closest("[data-exercise]");
      if (!card) return;
      exerciseSelect.value = card.dataset.exercise;
      exerciseSelect.dispatchEvent(new Event("change"));
      closeProfile();
      document.getElementById("cameraSection").scrollIntoView({ behavior: "smooth", block: "start" });
    });
    document.getElementById("profileResetButton").addEventListener("click", () => {
      if (!confirm("รีเซ็ตสถิติทั้งหมดของบัญชีนี้หรือไม่? ข้อมูลครั้งการฝึกและประวัติเครื่องหมายจะถูกลบ")) return;
      const current = getCurrentUser();
      if (!current) return;
      const accounts = getAccounts();
      const account = accounts[current.username];
      if (!account) return;
      account.totalReps = 0;
      account.exerciseStats = {};
      account.lastWorkout = null;
      account.goalHistory = [];
      account.workoutHistory = [];
      saveAccounts(accounts);
      refreshAccountUI();
      callAppsScript({
        action: "resetStats",
        username: current.username,
        passwordHash: account.passwordHash
      }).then(result => {
        if (!result.success) addPendingSync({
          action: "resetStats",
          username: current.username,
          passwordHash: account.passwordHash
        });
      });
      openProfile();
    });
    profileEditForm.addEventListener("submit", event => {
      event.preventDefault();
      const displayName = profileDisplayNameInput.value.trim();
      const defaultGoal = Math.max(5, Math.min(100, Number(profileDefaultGoalInput.value) || 20));
      if (displayName.length < 2) {
        profileEditMessage.textContent = "ชื่อที่แสดงต้องมีอย่างน้อย 2 ตัวอักษร";
        return;
      }
      const current = getCurrentUser();
      if (!current) return;
      const accounts = getAccounts();
      const account = accounts[current.username];
      if (!account) return;
      account.displayName = displayName;
      account.defaultGoal = defaultGoal;
      saveAccounts(accounts);
      refreshAccountUI();
      goalInput.value = defaultGoal;
      updateCounter();
      profileName.textContent = displayName;
      profileAvatar.textContent = displayName.charAt(0).toUpperCase();
      profileEditMessage.textContent = "บันทึกชื่อที่แสดงแล้ว";
      callAppsScript({
        action: "updateProfile",
        username: current.username,
        passwordHash: account.passwordHash,
        displayName,
        defaultGoal
      }).then(result => {
        if (!result.success) addPendingSync({
          action: "updateProfile",
          username: current.username,
          passwordHash: account.passwordHash,
          displayName,
          defaultGoal
        });
      });
    });
    document.getElementById("logoutButton").addEventListener("click", () => {
      finalizeCurrentWorkout(activeExercise);
      setCurrentUser(null);
      accountMenu.classList.remove("open");
    });
    loginTab.addEventListener("click", () => switchAuthTab("login"));
    registerTab.addEventListener("click", () => switchAuthTab("register"));
    document.getElementById("authClose").addEventListener("click", closeAuth);
    registerForm.addEventListener("submit", async event => {
      event.preventDefault();
      const username = document.getElementById("registerName").value.trim();
      const password = document.getElementById("registerPassword").value;

      if (username.length < 3) {
        authMessage.textContent = "ชื่อผู้ใช้ต้องมีอย่างน้อย 3 ตัวอักษร";
        return;
      }
      if (password.length < 6) {
        authMessage.textContent = "รหัสผ่านต้องมีอย่างน้อย 6 ตัวอักษร";
        return;
      }

      const accounts = getAccounts();
      if (Object.prototype.hasOwnProperty.call(accounts, username)) {
        authMessage.textContent = "ชื่อผู้ใช้นี้มีอยู่แล้ว";
        return;
      }

      try {
        const passwordHash = await hashPassword(password);
        const remote = await callAppsScript({
          action: "register",
          username,
          passwordHash,
          displayName: username,
          defaultGoal: 20
        });
        if (!remote.success) {
          if (remote.error && !/เชื่อม/.test(remote.error)) {
            authMessage.textContent = remote.error;
            return;
          }
          addPendingSync({
            action: "register",
            username,
            passwordHash,
            displayName: username,
            defaultGoal: 20
          });
        }
        accounts[username] = {
          ...(accounts[username] || {}),
          passwordHash,
          displayName: remote.profile?.displayName || username,
          defaultGoal: remote.profile?.defaultGoal || 20,
          totalReps: remote.profile?.totalReps ?? 0,
          createdAt: new Date().toISOString()
        };
        saveAccounts(accounts);
        setCurrentUser(username);
        mergeGuestStatsIntoAccount(username);
        registerForm.reset();
        closeAuth();
      } catch (_) {
        authMessage.textContent = "ไม่สามารถสร้างบัญชีได้ในเบราว์เซอร์นี้";
      }
    });
    loginForm.addEventListener("submit", async event => {
      event.preventDefault();
      const username = document.getElementById("loginName").value.trim();
      const password = document.getElementById("loginPassword").value;
      if (!username || !password) {
        authMessage.textContent = "กรุณากรอกชื่อผู้ใช้และรหัสผ่าน";
        return;
      }

      const accounts = getAccounts();
      const account = accounts[username];
      if (!account) {
        authMessage.textContent = "ไม่พบชื่อผู้ใช้นี้";
        return;
      }

      try {
        const passwordHash = await hashPassword(password);
        const remote = await callAppsScript({
          action: "login",
          username,
          passwordHash
        });
        if (remote.success) {
          mergeRemoteProfile(username, remote);
        } else if (!remote.error || /เชื่อม/.test(remote.error)) {
          if (passwordHash !== account.passwordHash) {
            authMessage.textContent = "รหัสผ่านไม่ถูกต้อง";
            return;
          }
        } else {
          authMessage.textContent = remote.error;
          return;
        }
        setCurrentUser(username);
        mergeGuestStatsIntoAccount(username);
        loginForm.reset();
        closeAuth();
      } catch (_) {
        authMessage.textContent = "ไม่สามารถเข้าสู่ระบบได้ในเบราว์เซอร์นี้";
      }
    });
    authOverlay.addEventListener("click", event => {
      if (event.target === authOverlay) closeAuth();
    });
    document.addEventListener("keydown", event => {
      if (event.key === "Escape") {
        closeAuth();
        closeProfile();
        accountMenu.classList.remove("open");
      }
    });
    document.addEventListener("click", event => {
      if (!event.target.closest(".account-wrap")) accountMenu.classList.remove("open");
    });
    exerciseSelect.addEventListener("change", () => {
      finalizeCurrentWorkout(activeExercise);
      savedReps = 0;
      activeExercise = exerciseSelect.value;
      applyExerciseMode();
    });
    goalInput.addEventListener("change", () => {
      const target = Math.max(1, Number(goalInput.value) || 20);
      goalInput.value = target;
      updateCounter();
    });
    refreshAccountUI();
    applyExerciseMode();
    syncPendingActions();
    window.addEventListener("online", syncPendingActions);
    document.addEventListener("visibilitychange", () => {
      if (!document.hidden) syncPendingActions();
    });
    window.addEventListener("beforeunload", () => {
      finalizeCurrentWorkout(activeExercise);
      if (camera) camera.stop();
    });
  </script>
</body>
</html>
</article>  manly for the forturn 
