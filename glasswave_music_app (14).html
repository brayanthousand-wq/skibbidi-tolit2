<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#0b0b17" />
  <meta name="description" content="Discover music with audio-first similarity matching, 30-second previews, and sound-reactive visuals." />
  <meta name="color-scheme" content="dark" />
  <meta name="referrer" content="strict-origin-when-cross-origin" />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link rel="preconnect" href="https://esm.sh" crossorigin />
  <link rel="preconnect" href="https://cdn.jsdelivr.net" crossorigin />
  <title>Glasswave — Music Discovery</title>
<style>
    @import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Space+Grotesk:wght@400;500;600;700&display=swap');

    :root {
      color-scheme: dark;
      --bg: #090914;
      --panel: rgba(255,255,255,.075);
      --panel-strong: rgba(255,255,255,.11);
      --line: rgba(255,255,255,.12);
      --muted: #9b9bb3;
      --text: #f7f6ff;
      --purple: #a78bfa;
      --pink: #f0abfc;
      --cyan: #67e8f9;
      --green: #9df5cf;
      --shadow: 0 24px 80px rgba(0,0,0,.34);
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      color: var(--text);
      font-family: 'DM Sans', sans-serif;
      background:
        radial-gradient(ellipse at 14% 8%, rgba(115,78,210,.26), transparent 32%),
        radial-gradient(ellipse at 90% 17%, rgba(32,171,190,.19), transparent 30%),
        radial-gradient(ellipse at 65% 95%, rgba(202,83,190,.15), transparent 36%),
        var(--bg);
      overflow-x: hidden;
    }

    body::before, body::after {
      content: '';
      position: fixed;
      width: 310px; height: 310px;
      border-radius: 50%;
      filter: blur(95px);
      opacity: .22;
      pointer-events: none;
      z-index: -1;
    }
    body::before { background: #7c3aed; top: 23%; left: -180px; }
    body::after { background: #06b6d4; bottom: -180px; right: -100px; }

    button, input { font: inherit; }
    button { color: inherit; }
    button:focus-visible, input:focus-visible { outline: 2px solid var(--cyan); outline-offset: 3px; }

    .app-shell {
      width: min(1440px, 100%);
      min-height: 100vh;
      margin: 0 auto;
      padding: 24px;
      display: grid;
      grid-template-columns: 224px minmax(0, 1fr);
      gap: 22px;
    }

    .glass {
      background: linear-gradient(145deg, rgba(255,255,255,.105), rgba(255,255,255,.045));
      border: 1px solid var(--line);
      box-shadow: var(--shadow);
      -webkit-backdrop-filter: blur(24px);
      backdrop-filter: blur(24px);
    }

    .sidebar {
      position: sticky;
      top: 24px;
      height: calc(100vh - 48px);
      min-height: 640px;
      border-radius: 25px;
      padding: 25px 17px 18px;
      display: flex;
      flex-direction: column;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 11px;
      padding: 4px 8px 32px;
      font-family: 'Space Grotesk', sans-serif;
      font-size: 20px;
      font-weight: 700;
      letter-spacing: -.8px;
    }
    .brand-mark {
      width: 34px; height: 34px;
      display: grid; place-items: center;
      border-radius: 12px;
      color: #100d1d;
      background: linear-gradient(135deg, #c4b5fd, #67e8f9);
      box-shadow: 0 5px 25px rgba(103,232,249,.24);
    }
    .eyebrow {
      padding: 0 10px;
      margin: 8px 0 11px;
      color: #77778f;
      font-size: 10px;
      font-weight: 800;
      letter-spacing: 1.6px;
      text-transform: uppercase;
    }
    .nav-list { display: grid; gap: 7px; }
    .nav-btn {
      display: flex; align-items: center; gap: 12px;
      width: 100%; padding: 12px 12px;
      border: 1px solid transparent;
      border-radius: 13px;
      color: #aaa9bf;
      background: transparent;
      cursor: pointer;
      text-align: left;
      font-size: 13px;
      transition: .2s ease;
    }
    .nav-btn:hover { color: white; background: rgba(255,255,255,.06); }
    .nav-btn.active {
      color: #fff;
      border-color: rgba(194,175,255,.19);
      background: linear-gradient(100deg, rgba(167,139,250,.22), rgba(103,232,249,.07));
    }
    .nav-icon { width: 18px; height: 18px; display: inline-grid; place-items: center; opacity: .9; }
    .nav-spacer { flex: 1; }
    .sidebar-note {
      padding: 15px;
      border: 1px solid rgba(255,255,255,.09);
      border-radius: 17px;
      background: rgba(255,255,255,.045);
    }
    .sidebar-note strong { display:block; font-size: 12px; margin-bottom: 6px; }
    .sidebar-note p { margin:0; color:var(--muted); font-size:11px; line-height:1.55; }
    .side-footer { padding: 17px 8px 0; color:#66667e; font-size:10px; }

    .main { min-width: 0; padding-bottom: 112px; }
    .topbar {
      display: flex; align-items: center; justify-content: space-between;
      gap: 16px; margin-bottom: 24px;
    }
    .welcome h1 {
      margin: 0 0 5px;
      font-family: 'Space Grotesk', sans-serif;
      font-size: clamp(24px, 3vw, 34px);
      line-height: 1.1;
      letter-spacing: -1.5px;
    }
    .welcome p { margin:0; color:var(--muted); font-size:12px; }
    .profile-pill {
      display:flex; align-items:center; gap:10px;
      padding: 7px 12px 7px 7px;
      border:1px solid var(--line); border-radius:99px;
      background:rgba(255,255,255,.07);
      color:#d8d6e8; font-size:11px;
    }
    .avatar {
      width:29px; height:29px; border-radius:50%; display:grid; place-items:center;
      color:#171126; font-weight:800;
      background:linear-gradient(135deg,#f0abfc,#a5f3fc);
    }

    .hero {
      position: relative;
      min-height: 235px;
      overflow: hidden;
      border-radius: 25px;
      padding: 29px 32px;
      margin-bottom: 25px;
      background: linear-gradient(110deg, rgba(94,65,163,.78), rgba(40,109,131,.56) 58%, rgba(39,49,92,.56));
    }
    .hero::before {
      content:''; position:absolute; width:260px; height:260px; right:13%; top:-110px;
      border:1px solid rgba(255,255,255,.19); border-radius:50%;
      box-shadow: 0 0 0 24px rgba(255,255,255,.025), 0 0 0 52px rgba(255,255,255,.025), 0 0 90px rgba(176,160,255,.22);
    }
    .hero::after {
      content:'♫'; position:absolute; right:12%; bottom:-58px;
      font-family:Georgia,serif; font-size:260px; line-height:1;
      color:rgba(255,255,255,.08); transform:rotate(-12deg);
    }
    .hero-content { position:relative; z-index:1; max-width:470px; }
    .hero-tag {
      display:inline-flex; align-items:center; gap:7px;
      padding:6px 10px; border-radius:99px;
      border:1px solid rgba(255,255,255,.21); background:rgba(255,255,255,.09);
      color:#e8e1ff; font-size:9px; font-weight:800; letter-spacing:1.3px; text-transform:uppercase;
    }
    .hero h2 {
      max-width:430px; margin:15px 0 8px;
      font-family:'Space Grotesk',sans-serif; font-size:clamp(27px,4vw,42px);
      line-height:1.03; letter-spacing:-1.8px;
    }
    .hero p { margin:0 0 19px; color:#e1ddf4; font-size:12px; line-height:1.6; }
    .hero-cta {
      display:inline-flex; align-items:center; gap:9px; border:0; border-radius:99px;
      padding:10px 16px; color:#171126; font-size:11px; font-weight:800;
      background:linear-gradient(100deg,#f1eaff,#b9f4f8); cursor:pointer;
      box-shadow:0 8px 26px rgba(0,0,0,.17); transition:transform .2s;
    }
    .hero-cta:hover { transform:translateY(-2px); }

    .search-panel {
      display:flex; align-items:center; gap:12px; margin-bottom:20px;
    }
    .reference-search-panel {
      display:grid; grid-template-columns:minmax(0,1.08fr) minmax(0,1fr) auto;
      align-items:stretch; gap:12px; margin-bottom:9px;
    }
    .reference-field {
      min-width:0; display:grid; align-content:center; gap:5px; padding:9px 14px 10px;
      min-height:62px; border:1px solid var(--line); border-radius:15px;
      background:rgba(255,255,255,.065); -webkit-backdrop-filter:blur(18px); backdrop-filter:blur(18px);
      transition:border-color .2s,background .2s,box-shadow .2s;
    }
    .reference-field:focus-within { border-color:rgba(167,139,250,.58); background:rgba(255,255,255,.09); box-shadow:0 0 0 3px rgba(167,139,250,.09); }
    .reference-field span { color:#aaa6c3; font-size:8px; font-weight:800; letter-spacing:1.3px; }
    .reference-field input { min-width:0; width:100%; border:0; outline:0; color:white; background:transparent; font-size:12px; }
    .reference-field input::placeholder { color:#85849d; }
    .reference-search-panel .search-btn { height:auto; min-height:62px; white-space:nowrap; }
    .reference-guidance { margin:0 0 18px 2px; color:#89869f; font-size:10px; line-height:1.55; }
    .reference-pipeline-note { display:flex; align-items:center; flex-wrap:wrap; gap:9px; margin:0 0 23px; color:#88859f; font-size:9px; }
    .pipeline-step { display:inline-flex; align-items:center; gap:6px; }
    .pipeline-step b { color:#c7b7ff; font-size:9px; letter-spacing:.4px; }
    .pipeline-divider { color:#5f5c75; }
    .reference-guess { margin-top:7px; color:#c8c2e0; font-size:9px; line-height:1.4; }
    .reference-guess strong { color:#e9e4ff; }
    .search-wrap {
      flex:1; min-width:0; display:flex; align-items:center; gap:11px;
      padding:0 15px; min-height:49px; border:1px solid var(--line); border-radius:15px;
      background:rgba(255,255,255,.065); -webkit-backdrop-filter:blur(18px); backdrop-filter:blur(18px);
    }
    .search-wrap svg { color:#aaa6c3; flex:none; }
    .search-wrap input { min-width:0; width:100%; border:0; outline:0; color:white; background:transparent; font-size:12px; }
    .search-wrap input::placeholder { color:#85849d; }
    .search-btn {
      height:49px; padding:0 19px; border:1px solid rgba(191,169,255,.28); border-radius:15px;
      color:white; background:linear-gradient(135deg,rgba(150,119,230,.72),rgba(69,166,181,.55));
      font-size:12px; font-weight:700; cursor:pointer; transition:.2s;
    }
    .search-btn:hover { filter:brightness(1.12); transform:translateY(-1px); }

    .toolbar {
      display:flex; align-items:center; justify-content:space-between;
      gap:14px; margin:0 0 19px; flex-wrap:wrap;
    }
    .section-title { margin:0; font-family:'Space Grotesk',sans-serif; font-size:17px; letter-spacing:-.4px; }
    .section-sub { color:var(--muted); font-size:10px; margin-top:4px; }
    .source-tabs { display:flex; gap:5px; padding:4px; border:1px solid var(--line); border-radius:13px; background:rgba(0,0,0,.13); }
    .source-tab {
      border:0; border-radius:9px; padding:8px 12px; color:#aaa9bf; background:transparent;
      font-size:10px; font-weight:700; cursor:pointer; transition:.2s;
    }
    .source-tab.active { color:#fff; background:rgba(255,255,255,.13); box-shadow:inset 0 0 0 1px rgba(255,255,255,.09); }

    .chips { display:flex; flex-wrap:wrap; gap:8px; margin-bottom:19px; }
    .chip {
      padding:8px 12px; border:1px solid rgba(255,255,255,.1); border-radius:99px;
      color:#aaa9bf; background:rgba(255,255,255,.04); font-size:10px; cursor:pointer; transition:.18s;
    }
    .chip:hover, .chip.selected { color:#fff; border-color:rgba(180,160,255,.36); background:rgba(167,139,250,.15); }

    .results-head { display:flex; align-items:end; justify-content:space-between; gap:12px; margin: 2px 0 13px; }
    .result-count { color:#84839b; font-size:10px; }
    .track-grid { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:12px; }
    .track-card {
      min-width:0; display:grid; grid-template-columns:76px minmax(0,1fr) 34px;
      align-items:center; gap:13px; padding:11px;
      border:1px solid rgba(255,255,255,.105); border-radius:17px;
      background:linear-gradient(130deg,rgba(255,255,255,.09),rgba(255,255,255,.035));
      -webkit-backdrop-filter:blur(16px); backdrop-filter:blur(16px);
      transition:transform .2s,border-color .2s,background .2s;
    }
    .track-card:hover { transform:translateY(-2px); border-color:rgba(196,181,253,.28); background:rgba(255,255,255,.095); }
    .cover-wrap { width:76px; height:76px; position:relative; overflow:hidden; border-radius:12px; background:linear-gradient(135deg,#524178,#1c6875); }
    .cover-wrap img { width:100%; height:100%; object-fit:cover; display:block; }
    .cover-fallback { width:100%; height:100%; display:grid; place-items:center; color:rgba(255,255,255,.7); font-size:25px; }
    .track-info { min-width:0; }
    .track-title { overflow:hidden; text-overflow:ellipsis; white-space:nowrap; font-size:12px; font-weight:800; margin-bottom:5px; }
    .track-artist { overflow:hidden; text-overflow:ellipsis; white-space:nowrap; color:#aaa9bf; font-size:10px; margin-bottom:7px; }
    .track-meta { display:flex; align-items:center; flex-wrap:wrap; gap:6px; }
    .source-badge { padding:4px 6px; border-radius:5px; color:#cfc5ff; background:rgba(167,139,250,.13); font-size:8px; font-weight:800; letter-spacing:.3px; }
    .album-name { max-width:125px; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; color:#77768f; font-size:8px; }
    .provider-link { display:inline-block; margin-top:5px; color:#b9dff3; font-size:8px; font-weight:700; text-decoration:none; opacity:.86; }
    .provider-link:hover { color:#fff; text-decoration:underline; }
    .similar-btn {
      display:inline-flex; align-items:center; gap:6px; margin-top:7px; padding:6px 9px;
      border:1px solid rgba(167,139,250,.27); border-radius:8px; color:#e4dcff;
      background:rgba(167,139,250,.11); font-size:9px; font-weight:800; cursor:pointer;
      transition:.18s;
    }
    .similar-btn:hover { background:rgba(167,139,250,.2); border-color:rgba(167,139,250,.5); }
    .similarity-line { margin-top:7px; color:#aeeef0; font-size:9px; line-height:1.35; }
    .match-badge { display:inline-block; margin-right:5px; padding:3px 6px; border-radius:6px; color:#d8faff; background:rgba(103,232,249,.12); font-size:8px; font-weight:800; letter-spacing:.2px; }
    .card-actions { display:grid; justify-items:center; gap:9px; }
    .icon-btn {
      width:31px; height:31px; display:grid; place-items:center; border:1px solid transparent; border-radius:50%;
      color:#b5b2ca; background:rgba(255,255,255,.055); cursor:pointer; transition:.18s;
    }
    .icon-btn:hover { color:white; border-color:rgba(255,255,255,.18); background:rgba(255,255,255,.13); }
    .icon-btn.play { color:#19152a; border:0; background:linear-gradient(135deg,#d9c8ff,#91eaf1); box-shadow:0 3px 15px rgba(103,232,249,.16); }
    .icon-btn.play:hover { transform:scale(1.06); }
    .icon-btn:disabled { cursor:not-allowed; opacity:.32; }
    .heart-btn.saved { color:#ff9ed7; }
    .empty-state, .loading-state, .error-state {
      grid-column:1/-1; min-height:180px; display:grid; place-items:center; text-align:center;
      padding:30px; border:1px dashed rgba(255,255,255,.14); border-radius:18px; color:#9694ad;
      background:rgba(255,255,255,.025);
    }
    .empty-state strong, .loading-state strong, .error-state strong { display:block; color:#e9e6f8; font-size:13px; margin:8px 0 5px; }
    .empty-state span, .loading-state span, .error-state span { display:block; font-size:10px; line-height:1.6; max-width:400px; }
    .loader { width:22px; height:22px; border:2px solid rgba(255,255,255,.18); border-top-color:#c4b5fd; border-radius:50%; animation:spin .75s linear infinite; }
    @keyframes spin { to { transform:rotate(360deg); } }

    .player-dock {
      position:fixed; z-index:10; bottom:17px; left:50%; transform:translateX(-50%);
      width:min(930px, calc(100% - 32px)); min-height:78px;
      display:grid; grid-template-columns:minmax(170px,1fr) minmax(180px,1.2fr) minmax(130px,.65fr);
      align-items:center; gap:18px; padding:11px 17px;
      border:1px solid rgba(255,255,255,.17); border-radius:20px;
      background:rgba(20,18,37,.78); box-shadow:0 20px 65px rgba(0,0,0,.48);
      -webkit-backdrop-filter:blur(28px); backdrop-filter:blur(28px);
    }
    .now-playing { min-width:0; display:flex; align-items:center; gap:10px; }
    .now-cover { width:48px; height:48px; flex:none; overflow:hidden; border-radius:10px; background:linear-gradient(135deg,#524178,#1c6875); }
    .now-cover img { width:100%; height:100%; object-fit:cover; }
    .now-text { min-width:0; }
    .now-title { color:#f5f3ff; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; font-size:11px; font-weight:800; }
    .now-artist { color:#9290a8; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; font-size:9px; margin-top:4px; }
    .player-center { min-width:0; display:grid; gap:6px; }
    .player-controls { display:flex; align-items:center; justify-content:center; gap:16px; }
    .control-btn { border:0; padding:2px; color:#c4c0d8; background:transparent; cursor:pointer; }
    .control-btn.main-play { width:31px; height:31px; display:grid; place-items:center; border-radius:50%; color:#181429; background:linear-gradient(135deg,#e2d6ff,#9beaf0); }
    .timeline { display:flex; align-items:center; gap:8px; color:#8c89a4; font-size:8px; font-variant-numeric:tabular-nums; }
    .progress { width:100%; height:4px; border-radius:9px; appearance:none; background:rgba(255,255,255,.14); cursor:pointer; }
    .progress::-webkit-slider-thumb { appearance:none; width:9px; height:9px; border-radius:50%; background:#d7c8ff; box-shadow:0 0 0 3px rgba(215,200,255,.12); }
    .progress::-moz-range-thumb { width:9px; height:9px; border:0; border-radius:50%; background:#d7c8ff; }
    .dock-right { display:flex; align-items:center; justify-content:flex-end; gap:8px; color:#8c89a4; font-size:9px; }
    .preview-label { padding:6px 8px; border:1px solid rgba(255,255,255,.1); border-radius:8px; background:rgba(255,255,255,.045); white-space:nowrap; }
    .volume-icon { color:#aaa5c3; }


    /* Beat-reactive screen + player visualizers. Motion is rendered on canvases
       so the app remains clickable and readable while the surrounding light moves. */
    #screenVisualizer {
      position:fixed; inset:0; width:100vw; height:100vh; z-index:1;
      pointer-events:none; opacity:0; mix-blend-mode:screen;
      transition:opacity .32s ease;
    }
    body.visualizing #screenVisualizer { opacity:.92; }
    .app-shell { position:relative; z-index:2; }
    .topbar-actions { display:flex; align-items:center; gap:10px; }
    .visualizer-toggle {
      display:inline-flex; align-items:center; gap:7px; padding:9px 12px;
      border:1px solid rgba(255,255,255,.13); border-radius:999px;
      color:#aaa7c1; background:rgba(255,255,255,.045); cursor:pointer;
      font-size:10px; font-weight:800; letter-spacing:.15px; white-space:nowrap;
      transition:background .2s,border-color .2s,color .2s;
    }
    .visualizer-toggle span { color:#8b8aa2; font-size:14px; }
    .visualizer-toggle.active { color:#eee9ff; border-color:rgba(167,139,250,.4); background:linear-gradient(100deg,rgba(167,139,250,.16),rgba(103,232,249,.09)); }
    .visualizer-toggle.active span { color:#b9f3f5; }
    .player-dock {
      overflow:hidden; isolation:isolate;
      transform:translateX(-50%) scaleX(var(--dock-scale-x,1)) scaleY(var(--dock-scale-y,1)) rotate(var(--dock-rotation,0deg));
      border-color:rgba(255,255,255,.17);
      box-shadow:0 20px 65px rgba(0,0,0,.48),0 0 30px rgba(167,139,250,var(--dock-glow,0));
      transition:border-color .18s ease, box-shadow .18s ease, transform .08s linear;
      z-index:12;
    }
    #dockVisualizer {
      position:absolute; inset:0; width:100%; height:100%; z-index:0;
      pointer-events:none; opacity:0; mix-blend-mode:screen;
      transition:opacity .28s ease;
    }
    .player-dock.visualizer-active #dockVisualizer { opacity:1; }
    .player-dock > :not(#dockVisualizer) { position:relative; z-index:1; }
    .visualizer-mode {
      max-width:180px; overflow:hidden; text-overflow:ellipsis; white-space:nowrap;
      color:#b8b1d5; font-size:8px; font-weight:800; letter-spacing:.7px;
    }
    .player-dock.visualizer-active .now-cover {
      box-shadow:0 0 0 1px rgba(255,255,255,.14),0 0 22px rgba(167,139,250,.22);
    }
    .player-dock.visualizer-active .main-play {
      box-shadow:0 0 0 4px rgba(167,139,250,.08),0 0 20px rgba(103,232,249,.24);
    }
    @media (max-width: 650px) {
      .reference-search-panel { grid-template-columns:minmax(0,1fr); gap:9px; }
      .reference-search-panel .search-btn { min-height:48px; }
      .reference-field { min-height:57px; }
      .reference-pipeline-note { gap:6px; font-size:8px; }
      .reference-guidance { font-size:9px; }
      .topbar-actions { gap:6px; }
      .visualizer-toggle { padding:8px 9px; font-size:9px; }
      .profile-pill { display:none; }
      .player-dock { transform:translateX(-50%) scaleX(var(--dock-scale-x,1)) scaleY(var(--dock-scale-y,1)) rotate(var(--dock-rotation,0deg)); }
    }
    @media (prefers-reduced-motion: reduce) {
      #screenVisualizer { opacity:.45; transition:none; }
      .player-dock { transition:none; }
    }



    /* CINEMATIC VISUALIZER PASS: the visuals now sit over the interface as a live image treatment. */
    #screenVisualizer {
      position:fixed; inset:0; width:100vw; height:100vh; height:100dvh;
      z-index:4; pointer-events:none; opacity:0; mix-blend-mode:screen;
      filter:saturate(1.32) contrast(1.08); transition:opacity .25s ease;
    }
    body.visualizing #screenVisualizer { opacity:.98; }
    .app-shell {
      transform:translate3d(var(--ui-x,0px),var(--ui-y,0px),0)
        scale(var(--ui-scale-x,1),var(--ui-scale-y,1)) rotate(var(--ui-rotate,0deg));
      transform-origin:50% 50%; filter:saturate(var(--ui-saturate,1)) contrast(var(--ui-contrast,1));
      will-change:transform,filter;
    }
    .app-shell .glass, .app-shell .track-card {
      box-shadow:var(--shadow), 0 0 0 1px rgba(185,165,255,var(--ui-flare,0));
    }
    .app-shell .nav-btn, .app-shell .search-btn, .app-shell .hero-cta,
    .app-shell .chip, .app-shell .source-tab, .app-shell .icon-btn,
    .app-shell .track-card, .app-shell .search-wrap {
      translate:0 var(--beat-lift,0px);
      will-change:translate,filter;
    }
    .app-shell .hero, .app-shell .track-card, .app-shell .search-wrap,
    .app-shell .sidebar, .app-shell .source-tabs {
      filter:saturate(var(--panel-saturate,1)) brightness(var(--panel-brightness,1));
    }
    .player-dock {
      transform:translateX(-50%) translateY(var(--dock-lift,0px))
        scaleX(var(--dock-scale-x,1)) scaleY(var(--dock-scale-y,1)) rotate(var(--dock-rotation,0deg));
      transition:border-color .1s linear, box-shadow .1s linear;
      will-change:transform,box-shadow;
      background:linear-gradient(115deg,rgba(18,15,35,.89),rgba(16,26,43,.82) 55%,rgba(34,17,43,.84));
    }
    .player-dock::before {
      content:''; position:absolute; inset:0; z-index:0; pointer-events:none;
      border-radius:inherit; opacity:var(--dock-film-alpha,0);
      background:linear-gradient(110deg,rgba(193,125,255,.18),rgba(65,230,242,.12),rgba(255,102,173,.16));
      mix-blend-mode:screen;
    }
    #dockVisualizer { opacity:0; mix-blend-mode:screen; filter:saturate(1.5) contrast(1.12); }
    .player-dock.visualizer-active #dockVisualizer { opacity:.96; }
    .player-dock > :not(#dockVisualizer) { z-index:2; }
    .player-dock .control-btn { translate:0 var(--control-hop,0px); will-change:translate,scale; }
    .player-dock .main-play { scale:var(--play-pop,1); }
    .player-dock .now-cover { rotate:var(--cover-spin,0deg); transition:box-shadow .12s linear; }
    .player-dock.visualizer-active {
      box-shadow:0 24px 80px rgba(0,0,0,.54),0 0 34px rgba(151,112,255,var(--dock-glow,.18)),0 0 74px rgba(59,218,232,.12);
    }
    @media (max-width:650px) {
      .player-dock {
        transform:translateX(-50%) translateY(var(--dock-lift,0px))
          scaleX(var(--dock-scale-x,1)) scaleY(var(--dock-scale-y,1)) rotate(var(--dock-rotation,0deg));
      }
    }
    @media (prefers-reduced-motion:reduce) {
      #screenVisualizer { opacity:.48; }
      .app-shell { transform:none !important; filter:none !important; }
      .app-shell .nav-btn, .app-shell .search-btn, .app-shell .hero-cta,
      .app-shell .chip, .app-shell .source-tab, .app-shell .icon-btn,
      .app-shell .track-card, .app-shell .search-wrap,
      .player-dock .control-btn { translate:none !important; }
    }


    /* Album artwork becomes a live, blurred color field behind the glass UI. */
    .visualizer-backdrop {
      position:fixed; inset:-7%; z-index:1; overflow:hidden; pointer-events:none;
      opacity:0; transform:translate3d(var(--art-x,0px),var(--art-y,0px),0)
        scale(var(--art-scale,1.1)) rotate(var(--art-rotation,0deg));
      transition:opacity .55s ease; mix-blend-mode:screen; will-change:transform,opacity;
      background:
        radial-gradient(ellipse at 26% 28%,rgba(157,86,255,.3),transparent 48%),
        radial-gradient(ellipse at 77% 66%,rgba(42,210,224,.24),transparent 45%);
    }
    .visualizer-backdrop img {
      position:absolute; inset:-8%; width:116%; height:116%; object-fit:cover;
      opacity:.68; filter:blur(54px) saturate(1.75) brightness(.58) contrast(1.12);
      transform:scale(1.16); transform-origin:center;
    }
    .visualizer-backdrop::after {
      content:''; position:absolute; inset:0;
      background:linear-gradient(118deg,rgba(5,5,17,.34),rgba(8,7,23,.08) 48%,rgba(5,8,21,.38)),
        radial-gradient(ellipse at center,transparent 25%,rgba(3,4,14,.42) 100%);
    }
    body.visualizing .visualizer-backdrop { opacity:.46; }
    body.visualizing .visualizer-backdrop:not(.has-art) { opacity:.24; }
    #screenVisualizer { mix-blend-mode:screen; opacity:0; }
    body.visualizing #screenVisualizer { opacity:.94; }
    @media (max-width:650px) {
      .visualizer-backdrop { inset:-12%; }
      .visualizer-backdrop img { filter:blur(42px) saturate(1.6) brightness(.55) contrast(1.1); }
    }

    .toast {
      position:fixed; z-index:20; left:50%; bottom:110px; transform:translate(-50%,12px);
      padding:10px 14px; border:1px solid rgba(255,255,255,.16); border-radius:12px;
      color:#f3f0ff; background:rgba(24,21,42,.92); box-shadow:0 12px 40px rgba(0,0,0,.35);
      font-size:11px; opacity:0; pointer-events:none; transition:.25s;
    }
    .toast.show { opacity:1; transform:translate(-50%,0); }
    .sr-only { position:absolute; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip:rect(0,0,0,0); white-space:nowrap; border:0; }

    @media (max-width: 980px) {
      .app-shell { grid-template-columns:190px minmax(0,1fr); padding:16px; gap:15px; }
      .sidebar { top:16px; height:calc(100vh - 32px); padding:20px 12px; }
      .track-grid { grid-template-columns:1fr; }
      .hero { padding:25px; }
      .player-dock { grid-template-columns:minmax(140px,1fr) minmax(160px,1.2fr); }
      .dock-right { display:none; }
    }
    @media (max-width: 650px) {
      .app-shell { display:block; padding:14px 13px 120px; }
      .sidebar { position:static; height:auto; min-height:0; padding:10px 12px; margin-bottom:17px; border-radius:17px; }
      .brand { padding:2px 4px 9px; font-size:17px; }
      .brand-mark { width:29px; height:29px; border-radius:10px; }
      .sidebar .eyebrow, .sidebar .nav-spacer, .sidebar-note, .side-footer { display:none; }
      .nav-list { display:flex; gap:5px; overflow-x:auto; }
      .nav-btn { width:auto; flex:none; padding:9px 11px; font-size:10px; gap:7px; }
      .nav-icon svg { width:15px; height:15px; }
      .main { padding-bottom:0; }
      .topbar { margin-bottom:16px; }
      .welcome h1 { font-size:25px; }
      .welcome p { font-size:10px; }
      .profile-pill { padding:5px; font-size:0; }
      .profile-pill .avatar { width:28px; height:28px; }
      .hero { min-height:205px; padding:22px 20px; border-radius:19px; margin-bottom:17px; }
      .hero::after { right:-4%; font-size:200px; }
      .hero h2 { font-size:30px; max-width:280px; }
      .hero p { max-width:260px; font-size:10px; }
      .search-panel { gap:7px; }
      .search-wrap { min-height:45px; padding:0 11px; }
      .search-wrap input { font-size:11px; }
      .search-btn { height:45px; padding:0 13px; font-size:10px; }
      .toolbar { align-items:flex-start; flex-direction:column; }
      .source-tabs { width:100%; }
      .source-tab { flex:1; }
      .track-grid { gap:9px; }
      .track-card { grid-template-columns:61px minmax(0,1fr) 32px; gap:10px; padding:9px; }
      .cover-wrap { width:61px; height:61px; }
      .track-title { font-size:11px; }
      .player-dock { bottom:9px; width:calc(100% - 18px); min-height:72px; padding:9px 11px; gap:10px; grid-template-columns:minmax(0,1fr) minmax(110px,.9fr); border-radius:17px; transform:translateX(-50%) scaleX(var(--dock-scale-x,1)) scaleY(var(--dock-scale-y,1)) rotate(var(--dock-rotation,0deg)); }
      .now-cover { width:40px; height:40px; }
      .now-title { font-size:10px; }
      .player-controls { gap:11px; }
      .player-controls .control-btn:first-child { display:none; }
      .timeline { gap:5px; }
      .toast { bottom:91px; max-width:calc(100vw - 30px); text-align:center; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { animation-duration:.01ms !important; transition-duration:.01ms !important; scroll-behavior:auto !important; }
    }
    @media (max-width:650px) {
      .player-dock {
        transform:translateX(-50%) translateY(var(--dock-lift,0px))
          scaleX(var(--dock-scale-x,1)) scaleY(var(--dock-scale-y,1)) rotate(var(--dock-rotation,0deg));
      }
    }
  

    /* LIVE PERFORMANCE PASS: the interface itself now reacts in distinct layers. */
    .visualizer-film {
      position:fixed; inset:0; z-index:6; pointer-events:none; overflow:hidden;
      opacity:0; isolation:isolate; mix-blend-mode:screen;
      background:
        radial-gradient(ellipse at var(--film-hot-x,50%) var(--film-hot-y,48%), hsla(var(--film-hue,270),100%,70%,var(--film-hot-alpha,.12)), transparent 43%),
        linear-gradient(var(--film-angle,125deg), hsla(var(--film-hue,270),90%,65%,.035), transparent 36%, hsla(var(--film-hue2,190),90%,65%,.055));
      -webkit-backdrop-filter:saturate(var(--film-saturation,1.08)) contrast(var(--film-contrast,1.03));
      backdrop-filter:saturate(var(--film-saturation,1.08)) contrast(var(--film-contrast,1.03));
      transition:opacity .28s ease;
      will-change:opacity,background;
    }
    body.visualizing .visualizer-film { opacity:var(--film-opacity,.58); }
    .visualizer-film::before {
      content:''; position:absolute; inset:-18%;
      background:
        radial-gradient(ellipse at 18% 22%, hsla(var(--film-hue,270),100%,67%,.22), transparent 28%),
        radial-gradient(ellipse at 82% 66%, hsla(var(--film-hue2,190),100%,68%,.18), transparent 32%),
        radial-gradient(ellipse at 54% 92%, hsla(var(--film-hue3,320),95%,65%,.13), transparent 34%);
      filter:blur(28px) saturate(1.65);
      transform:translate3d(var(--film-pan-x,0px),var(--film-pan-y,0px),0) scale(var(--film-zoom,1.04)) rotate(var(--film-rotate,0deg));
      mix-blend-mode:screen;
    }
    .visualizer-film, .visualizer-film::before, .visualizer-film::after { display:none !important; content:none !important; background:none !important; }
/* Large pieces move independently; the motion is deliberately more physical than decorative. */
    .app-shell .sidebar {
      translate:var(--sidebar-x,0px) var(--sidebar-y,0px);
      rotate:var(--sidebar-rotate,0deg);
      scale:var(--sidebar-scale,1);
      transform-origin:50% 45%;
      will-change:translate,rotate,scale,filter;
    }
    .app-shell .topbar {
      translate:var(--topbar-x,0px) var(--topbar-y,0px);
      rotate:var(--topbar-rotate,0deg);
      scale:var(--topbar-scale,1);
      transform-origin:50% 50%;
      will-change:translate,rotate,scale;
    }
    .app-shell .hero {
      translate:var(--hero-x,0px) var(--hero-y,0px);
      rotate:var(--hero-rotate,0deg);
      scale:var(--hero-scale-x,1) var(--hero-scale-y,1);
      transform-origin:68% 55%;
      box-shadow:0 22px 65px rgba(0,0,0,.27),0 0 calc(20px + var(--hero-glow,0px)) hsla(var(--live-hue,270),95%,68%,.25);
      will-change:translate,rotate,scale,box-shadow,filter;
    }
    .app-shell .hero::before {
      rotate:var(--hero-orbit,0deg);
      scale:var(--hero-orbit-scale,1);
      transition:none;
    }
    .app-shell .hero::after {
      translate:var(--hero-note-x,0px) var(--hero-note-y,0px);
      scale:var(--hero-note-scale,1);
      will-change:translate,scale;
    }
    .app-shell .search-panel {
      translate:var(--search-x,0px) var(--search-y,0px);
      rotate:var(--search-rotate,0deg);
      scale:var(--search-scale-x,1) var(--search-scale-y,1);
      transform-origin:50% 50%;
      will-change:translate,rotate,scale;
    }
    .app-shell .search-wrap {
      box-shadow:0 0 calc(12px + var(--search-glow,0px)) hsla(var(--live-hue2,190),95%,68%,.28), inset 0 1px rgba(255,255,255,.05);
      border-color:hsla(var(--live-hue,270),65%,80%,var(--search-edge,.12));
      will-change:box-shadow,border-color;
    }
    .app-shell .toolbar {
      translate:var(--toolbar-x,0px) var(--toolbar-y,0px);
      rotate:var(--toolbar-rotate,0deg);
      will-change:translate,rotate;
    }
    .app-shell .chips {
      translate:var(--chips-x,0px) var(--chips-y,0px);
      rotate:var(--chips-rotate,0deg);
      will-change:translate,rotate;
    }
    .app-shell .results-head {
      translate:var(--results-x,0px) var(--results-y,0px);
      will-change:translate;
    }
    .app-shell .track-card {
      translate:var(--card-x,0px) var(--card-y,0px);
      rotate:var(--card-rotate,0deg);
      scale:var(--card-scale-x,1) var(--card-scale-y,1);
      transform-origin:50% 50%;
      border-color:hsla(var(--live-hue,270),70%,85%,var(--card-edge,.12));
      box-shadow:0 14px 36px rgba(0,0,0,.20),0 0 var(--card-glow,0px) hsla(var(--live-hue2,190),95%,67%,.25);
      transition:border-color .12s linear,background .12s linear,translate .12s linear,rotate .12s linear,scale .12s linear,box-shadow .12s linear;
      will-change:translate,rotate,scale,box-shadow,filter;
    }
    .app-shell .track-card .cover-wrap {
      transform:scale(var(--cover-scale,1)) rotate(var(--cover-tilt,0deg));
      transform-origin:center;
      box-shadow:0 0 var(--cover-glow,0px) hsla(var(--live-hue,270),100%,72%,.42);
      will-change:transform,box-shadow;
    }
    .app-shell .track-card .cover-wrap img {
      filter:saturate(var(--cover-saturation,1)) contrast(1.04);
      transform:scale(var(--cover-image-zoom,1));
      transition:filter .12s linear,transform .12s linear;
    }
    .app-shell .nav-btn, .app-shell .source-tab, .app-shell .chip,
    .app-shell .search-btn, .app-shell .hero-cta, .app-shell .icon-btn {
      translate:var(--button-x,0px) var(--button-y,var(--beat-lift,0px));
      rotate:var(--button-rotate,0deg);
      scale:var(--button-scale,1);
      transform-origin:center;
      will-change:translate,rotate,scale,filter;
    }
    .app-shell .nav-btn.active, .app-shell .source-tab.active {
      box-shadow:0 0 calc(8px + var(--active-glow,0px)) hsla(var(--live-hue,270),95%,70%,.3), inset 0 0 18px rgba(255,255,255,.035);
    }
    .player-dock.visualizer-active {
      border-color:hsla(var(--live-hue,270),88%,83%,.58);
      background:
        linear-gradient(110deg,rgba(18,15,35,.88),rgba(12,25,43,.78) 48%,rgba(34,17,43,.88)),
        linear-gradient(110deg,hsla(var(--live-hue,270),95%,72%,.17),hsla(var(--live-hue2,190),95%,70%,.13));
      box-shadow:0 24px 80px rgba(0,0,0,.56),0 0 32px hsla(var(--live-hue,270),95%,68%,var(--dock-glow,.28)),0 0 84px hsla(var(--live-hue2,190),95%,68%,.19);
    }
    .player-dock.visualizer-active .now-cover {
      transform:scale(var(--cover-pop,1)) rotate(var(--cover-spin,0deg));
      box-shadow:0 0 0 1px rgba(255,255,255,.2),0 0 24px hsla(var(--live-hue,270),95%,72%,.5);
    }
    .player-dock.visualizer-active .main-play {
      box-shadow:0 0 0 calc(3px + var(--play-ring,0px)) hsla(var(--live-hue,270),100%,80%,.16),0 0 28px hsla(var(--live-hue2,190),95%,68%,.52);
      filter:saturate(1.25) brightness(1.12);
    }
    .player-dock .control-btn:not(.main-play) {
      rotate:var(--control-rotate,0deg);
      scale:var(--control-scale,1);
      transition:filter .1s linear;
    }
    .player-dock::before {
      background:linear-gradient(105deg,hsla(var(--live-hue,270),95%,75%,.24),hsla(var(--live-hue2,190),95%,72%,.16),hsla(var(--live-hue3,320),95%,72%,.23));
      filter:saturate(1.5);
    }
    @media (max-width:650px) {
      .app-shell .sidebar { rotate:0deg; }
      .app-shell .hero { transform-origin:50% 50%; }
      .app-shell .track-card { transition:translate .1s linear,rotate .1s linear,scale .1s linear; }
      .visualizer-film::after { opacity:.14; }
    }
    @media (prefers-reduced-motion:reduce) {
      .visualizer-film { display:none; }
      .app-shell .sidebar,.app-shell .topbar,.app-shell .hero,.app-shell .search-panel,
      .app-shell .toolbar,.app-shell .chips,.app-shell .results-head,.app-shell .track-card,
      .app-shell .track-card .cover-wrap,.app-shell .nav-btn,.app-shell .source-tab,
      .app-shell .chip,.app-shell .search-btn,.app-shell .hero-cta,.app-shell .icon-btn {
        translate:none !important; rotate:none !important; scale:none !important;
      }
    }

  

    /* ARTWORK COLOR STAGE: no particle canvases or decorative geometric overlays. */
    #screenVisualizer, #dockVisualizer { display:none !important; }
    .visualizer-backdrop {
      inset:-3%; z-index:1; opacity:0; transform:none !important;
      mix-blend-mode:normal; transition:opacity .45s ease;
      will-change:opacity; background:#090914;
    }
    .visualizer-backdrop img {
      filter:blur(27px) saturate(1.38) brightness(.34) contrast(1.12) !important;
      opacity:.58; transform:scale(1.12) !important;
    }
    body.visualizing .visualizer-backdrop { opacity:.34; }
    body.visualizing .visualizer-backdrop:not(.has-art) { opacity:0; }

    .visualizer-film {
      position:fixed; inset:0; z-index:6; pointer-events:none; overflow:hidden;
      opacity:0; mix-blend-mode:screen; isolation:isolate;
      filter:none !important; backdrop-filter:none !important; -webkit-backdrop-filter:none !important; will-change:opacity;
      background:
        radial-gradient(ellipse at 12% 8%, hsla(var(--fx-hue-a,270),100%,64%,calc(var(--fx-wash,.2)*.48)), transparent 54%),
        radial-gradient(ellipse at 88% 76%, hsla(var(--fx-hue-b,190),100%,62%,calc(var(--fx-wash,.2)*.42)), transparent 58%),
        linear-gradient(118deg, hsla(var(--fx-hue-c,320),90%,60%,.045), transparent 48%, hsla(var(--fx-hue-a,270),95%,58%,.055));
      transition:opacity .12s linear;
    }
    body.visualizing .visualizer-film { opacity:.86; backdrop-filter:none !important; -webkit-backdrop-filter:none !important; }
    .visualizer-film::before {
      content:''; position:absolute; inset:0; pointer-events:none;
      background:
        radial-gradient(ellipse at 50% 48%, transparent 36%, rgba(2,3,12,.30) 100%),
        linear-gradient(90deg, hsla(var(--fx-hue-a,270),100%,62%,.07), transparent 18%, transparent 82%, hsla(var(--fx-hue-b,190),100%,62%,.07));
      opacity:.9; mix-blend-mode:screen; filter:none !important;
    }
    .visualizer-film::after {
      content:''; position:absolute; inset:0; pointer-events:none;
      background-image:
        repeating-linear-gradient(0deg, rgba(255,255,255,.042) 0 1px, transparent 1px 4px),
        repeating-linear-gradient(90deg, rgba(255,255,255,.012) 0 1px, transparent 1px 5px);
      opacity:calc(var(--fx-grain,.12) + var(--fx-hit,0)*.08); mix-blend-mode:soft-light; filter:none !important;
    }
    body[data-fx-style~="chromatic"] .visualizer-film {
      background:
        linear-gradient(90deg, hsla(var(--fx-hue-a,270),100%,58%,.14), transparent 22%, transparent 78%, hsla(var(--fx-hue-b,190),100%,58%,.14)),
        radial-gradient(ellipse at 50% 50%, hsla(var(--fx-hue-c,320),100%,58%,.16), transparent 72%);
    }
    body[data-fx-style~="chromatic"] .visualizer-film::after { opacity:var(--fx-scan,.2); }
    body[data-fx-style~="impact"] .visualizer-film::before {
      background:
        radial-gradient(ellipse at center, transparent 32%, rgba(255,255,255,calc(var(--fx-hit,0)*.12)) 72%, transparent 100%),
        radial-gradient(ellipse at 50% 100%, hsla(var(--fx-hue-a,270),100%,65%,calc(var(--fx-hit,0)*.24)), transparent 58%);
    }
    body[data-fx-style~="warm"] .visualizer-film {
      background:
        radial-gradient(ellipse at 20% 20%, rgba(255,158,88,calc(var(--fx-wash,.2)*.52)), transparent 58%),
        radial-gradient(ellipse at 80% 80%, hsla(var(--fx-hue-b,30),100%,60%,calc(var(--fx-wash,.2)*.34)), transparent 60%);
    }
    body[data-fx-style~="haze"] .visualizer-film {
      background:
        radial-gradient(ellipse at 50% 40%, hsla(var(--fx-hue-a,194),100%,70%,calc(var(--fx-wash,.2)*.55)), transparent 66%),
        linear-gradient(145deg, hsla(var(--fx-hue-b,270),90%,65%,.07), transparent 70%);
    }
    body[data-fx-style~="vivid"] .visualizer-film::before {
      background:
        linear-gradient(120deg, hsla(var(--fx-hue-a,320),100%,66%,.12), transparent 42%, hsla(var(--fx-hue-b,190),100%,65%,.12)),
        radial-gradient(ellipse at center, transparent 35%, rgba(0,0,0,.16) 100%);
    }
    body[data-fx-style~="vintage"] .visualizer-film::after {
      background-image:
        repeating-linear-gradient(0deg, rgba(255,219,165,.05) 0 1px, transparent 1px 5px),
        linear-gradient(90deg, rgba(255,176,96,.055), transparent 24%, transparent 76%, rgba(255,176,96,.05));
      opacity:calc(var(--fx-grain,.12) + .07); mix-blend-mode:soft-light;
    }

    /* Keep the UI still; only the glass treatment and player edge respond to audio. */
    .app-shell { transform:none !important; filter:none !important; will-change:auto !important; }
    .app-shell .sidebar, .app-shell .topbar, .app-shell .hero, .app-shell .search-panel,
    .app-shell .toolbar, .app-shell .chips, .app-shell .results-head, .app-shell .track-card,
    .app-shell .nav-btn, .app-shell .source-tab, .app-shell .chip, .app-shell .search-btn,
    .app-shell .hero-cta, .app-shell .icon-btn, .app-shell .cover-wrap,
    .app-shell .cover-wrap img {
      translate:none !important; rotate:none !important; scale:none !important;
      transform:none !important; will-change:auto !important;
    }
    .app-shell .hero, .app-shell .track-card, .app-shell .search-wrap,
    .app-shell .sidebar, .app-shell .source-tabs { filter:none !important; }
    .app-shell .track-card { transition:border-color .18s ease,background .18s ease,box-shadow .18s ease !important; }
    .player-dock, .player-dock.visualizer-active {
      transform:translateX(-50%) !important; will-change:auto !important;
      transition:border-color .12s linear,box-shadow .12s linear,background .12s linear !important;
      border-color:hsla(var(--fx-hue-a,270),75%,82%,var(--dock-edge,.18));
      box-shadow:0 20px 65px rgba(0,0,0,.48), 0 0 30px hsla(var(--fx-hue-a,270),100%,68%,calc(.08 + var(--dock-glow,0)*.24));
      background:
        linear-gradient(112deg,rgba(20,18,37,.90),rgba(13,24,40,.88) 55%,rgba(34,17,43,.90)),
        linear-gradient(110deg,hsla(var(--fx-hue-a,270),95%,66%,var(--dock-tint,0)),hsla(var(--fx-hue-b,190),95%,66%,var(--dock-tint,0)));
    }
    .player-dock::before {
      opacity:var(--dock-tint,0); mix-blend-mode:screen; filter:none;
      background:linear-gradient(105deg,hsla(var(--fx-hue-a,270),95%,72%,.32),hsla(var(--fx-hue-b,190),95%,70%,.28),hsla(var(--fx-hue-c,320),95%,70%,.28));
    }
    .player-dock.visualizer-active .now-cover {
      transform:none !important; rotate:none !important;
      box-shadow:0 0 0 1px rgba(255,255,255,.2),0 0 calc(12px + var(--dock-glow,0)*22px) hsla(var(--fx-hue-a,270),95%,72%,.38);
    }
    .player-dock.visualizer-active .main-play {
      box-shadow:0 0 0 3px hsla(var(--fx-hue-a,270),100%,80%,.10),0 0 calc(13px + var(--dock-glow,0)*22px) hsla(var(--fx-hue-b,190),95%,68%,.34);
      filter:saturate(1.12) brightness(1.08);
    }
    .player-dock .control-btn { translate:none !important; rotate:none !important; scale:none !important; }
    @media (prefers-reduced-motion:reduce) {
      .visualizer-film { display:block !important; transition:none !important; }
      .visualizer-backdrop { transition:none !important; }
      .player-dock, .player-dock.visualizer-active { transition:none !important; }
    }
/* The Pixi image treatment does the heavy lifting; keep the CSS grade restrained. */
    body.visualizing .visualizer-film { opacity:.24 !important; }
    body.visualizing .visualizer-backdrop { opacity:.30 !important; }
    .player-dock.visualizer-active {
      border-color:hsla(var(--fx-hue-a,270),88%,82%,calc(.24 + var(--fx-hit,0)*.36));
      box-shadow:
        0 22px 70px rgba(0,0,0,.50),
        0 0 26px hsla(var(--fx-hue-a,270),100%,66%,calc(.12 + var(--fx-energy,0)*.22)),
        0 0 58px hsla(var(--fx-hue-b,190),100%,66%,calc(.08 + var(--fx-hit,0)*.22));
      backdrop-filter:blur(25px) saturate(calc(1.18 + var(--fx-energy,0)*.55));
      -webkit-backdrop-filter:blur(25px) saturate(calc(1.18 + var(--fx-energy,0)*.55));
    }
    .player-dock.visualizer-active .now-cover img {
      filter:saturate(calc(1.15 + var(--fx-energy,0)*.8)) contrast(1.12) hue-rotate(calc(var(--fx-bass,0)*18deg));
    }
    .player-dock.visualizer-active .main-play {
      box-shadow:0 0 0 3px hsla(var(--fx-hue-a,270),100%,80%,.12),
        0 0 calc(16px + var(--fx-hit,0)*30px) hsla(var(--fx-hue-b,190),100%,70%,.5);
    }
    @media (max-width:650px) {
}
    @media (prefers-reduced-motion:reduce) {
}



    /* Final full-bleed composition and player-only listening mode. */
    .visualizer-backdrop {
      position:fixed !important; inset:0 !important; width:100vw; height:100vh; height:100dvh;
      z-index:1; overflow:hidden; pointer-events:none; transform:none !important;
      background:#080812; background-size:cover; background-position:center;
      transition:opacity .35s ease;
    }
    .visualizer-backdrop img {
      position:absolute !important; inset:0 !important; width:100% !important; height:100% !important;
      object-fit:cover !important; object-position:center center !important;
      opacity:.82; transform:scale(1.12) !important;
      filter:blur(34px) saturate(1.85) brightness(.56) contrast(1.12) !important;
    }
    body.visualizing .visualizer-backdrop { opacity:.74 !important; }
    body.visualizing.player-focus .visualizer-backdrop { opacity:.95 !important; }
body.player-focus { overflow:hidden; }
    body.player-focus .app-shell {
      opacity:0 !important; visibility:hidden !important; pointer-events:none !important;
      transform:scale(.992) !important; filter:blur(2px) !important;
      transition:opacity .24s ease,visibility .24s ease,transform .24s ease,filter .24s ease;
    }
    body.visualizing.player-focus .visualizer-backdrop { opacity:1 !important; }
    body.visualizing.player-focus .visualizer-film { opacity:.66 !important; }
body.player-focus .player-dock {
      width:min(980px,calc(100% - 36px)); min-height:90px; bottom:22px;
      border-color:rgba(255,255,255,.25);
      background:linear-gradient(110deg,rgba(12,10,26,.88),rgba(12,23,38,.83) 56%,rgba(31,12,34,.87));
      box-shadow:0 24px 90px rgba(0,0,0,.58),0 0 56px hsla(var(--fx-hue-a,270),100%,68%,.25);
      -webkit-backdrop-filter:blur(30px) saturate(1.55);
      backdrop-filter:blur(30px) saturate(1.55);
    }
    #playerDock > #showAppBtn {
      display:none; position:absolute; top:8px; right:10px; z-index:8;
      align-items:center; gap:5px; padding:5px 9px; border:1px solid rgba(255,255,255,.18);
      border-radius:999px; color:#eeeaff; background:rgba(255,255,255,.10);
      font-size:9px; font-weight:800; cursor:pointer; backdrop-filter:blur(14px);
    }
    body.player-focus #playerDock > #showAppBtn { display:inline-flex; }
    #playerDock > #showAppBtn:hover { background:rgba(255,255,255,.2); }
    @media (max-width:980px) {
      body.player-focus .player-dock { width:calc(100% - 28px); bottom:14px; }
    }
    @media (max-width:650px) {
      body.player-focus .player-dock {
        width:calc(100% - 18px); min-height:82px; bottom:9px; padding:12px 10px;
        grid-template-columns:minmax(0,1fr) minmax(115px,.9fr); gap:8px;
      }
      body.player-focus .now-playing { max-width:100%; padding-right:20px; }
      body.player-focus .player-center { padding-top:8px; }
      body.player-focus #playerDock > #showAppBtn { top:5px; right:7px; padding:3px 7px; font-size:8px; }
      body.player-focus #playerDock > #showAppBtn span { display:none; }
      body.player-focus .dock-right { display:none !important; }
      body.player-focus .visualizer-backdrop img { filter:blur(30px) saturate(1.55) brightness(.46) !important; }
    }
    @media (prefers-reduced-motion:reduce) {
      body.player-focus .app-shell { transition:none !important; }
    }

    .instrument-readout {
      display:flex; align-items:center; gap:4px; min-width:0; min-height:11px;
      margin-top:3px; overflow:hidden; white-space:nowrap;
      color:rgba(220,218,240,.66); font-size:7px; line-height:1;
      letter-spacing:.5px; text-overflow:ellipsis;
    }
    .instrument-status { display:inline-flex; align-items:center; gap:5px; flex:none; opacity:.8; }
    .instrument-status i {
      width:5px; height:5px; display:inline-block; border-radius:50%;
      background:#8d8aa7; box-shadow:0 0 7px currentColor;
    }
    .instrument-readout.ready .instrument-status i { background:#8df0d1; color:#8df0d1; }
    .instrument-readout.loading .instrument-status i { background:#f3c77d; color:#f3c77d; }
    .instrument-tags { display:inline-flex; align-items:center; gap:4px; min-width:0; overflow:hidden; }
    .instrument-tag {
      display:inline-flex; align-items:center; gap:3px; padding:2px 5px;
      border:1px solid rgba(255,255,255,.13); border-radius:999px;
      color:rgba(245,242,255,.88); background:rgba(255,255,255,.065);
      letter-spacing:.1px; font-size:7px; flex:none;
    }
    .instrument-tag b { width:4px; height:4px; border-radius:50%; background:var(--tag-color,#b9a0ff); box-shadow:0 0 6px var(--tag-color,#b9a0ff); }
    .player-dock .now-text { max-width:100%; }

    @media (max-width:650px) {
      .instrument-readout { max-width:calc(100vw - 115px); font-size:6px; }
      .instrument-tag { font-size:6px; padding:2px 4px; }
    }
    @media (prefers-reduced-motion:reduce) {
}



    /* FINAL ARTWORK FOCUS + TRUE BEAT-DRIVEN MOTION -------------------------------- */
    .visualizer-backdrop {
      inset:0 !important; width:100vw !important; height:100vh !important; height:100dvh !important;
      overflow:hidden !important; background:#080812 !important; transform:none !important;
    }
    .visualizer-backdrop .backdrop-glow {
      position:absolute !important; inset:-7% !important; width:114% !important; height:114% !important;
      object-fit:cover !important; object-position:center !important; transform:none !important;
      opacity:var(--glow-opacity,.40) !important;
      filter:blur(var(--glow-blur,25px)) saturate(1.65) brightness(.42) contrast(1.08) !important;
      transition:opacity .6s ease !important;
    }
    .visualizer-backdrop .backdrop-art {
      position:absolute !important; inset:0 !important; width:100% !important; height:100% !important;
      max-width:100% !important; max-height:100% !important; object-fit:contain !important;
      object-position:center center !important; transform:none !important; mix-blend-mode:normal !important;
      opacity:var(--art-opacity,.97) !important;
      filter:blur(var(--art-blur,0px)) saturate(1.2) brightness(.80) contrast(1.04) !important;
      transition:opacity .25s linear !important;
    }
    body.visualizing .visualizer-backdrop { opacity:1 !important; }
    body.visualizing.player-focus .visualizer-backdrop { opacity:1 !important; }
.player-dock { z-index:12 !important; }
    body.player-focus .app-shell { opacity:0 !important; visibility:hidden !important; pointer-events:none !important; }
    @media (max-width:650px) {
      .visualizer-backdrop .backdrop-art { object-fit:contain !important; }
      body.visualizing .player-dock {
        transform:translateX(-50%) translateY(calc(var(--dock-lift,0px) + var(--ui-impact-y,0px)*.7))
          scaleX(var(--dock-scale-x,1)) scaleY(calc(var(--dock-scale-y,1)*var(--ui-impact-scale-y,1))) !important;
      }
    }
    @media (prefers-reduced-motion:reduce) {
            body.visualizing .player-dock { transition:none !important; }
      .visualizer-backdrop .backdrop-art { filter:none !important; }
    }

    /* RELEASE HARDENING: clearer states, keyboard focus, and compact screens. */
    :root { scrollbar-color:rgba(190,178,230,.35) rgba(255,255,255,.035); }
    html { scroll-behavior:smooth; }
    button, a, input { -webkit-tap-highlight-color:transparent; }
    button:focus-visible, a:focus-visible, input:focus-visible {
      outline:2px solid #91eaf1 !important; outline-offset:3px !important;
    }
    button:disabled, input:disabled { cursor:not-allowed !important; opacity:.46; }
    .track-card { min-width:0; }
    .provider-link, .track-title, .track-artist, .album-name { overflow-wrap:anywhere; }
    .player-dock { padding-bottom:max(11px,env(safe-area-inset-bottom)); }
    .toast { z-index:30; max-width:min(520px,calc(100vw - 28px)); line-height:1.45; }
    .search-btn, .source-tab, .chip, .nav-btn, .similar-btn, .icon-btn, .control-btn, .show-app-btn {
      touch-action:manipulation;
    }
    .track-grid[aria-busy="true"] { pointer-events:none; }
    .progress { min-width:60px; accent-color:#c7b7ff; }
    .progress:disabled { opacity:.3; }
    @media (max-width:650px) {
      .app-shell { padding-left:max(12px,env(safe-area-inset-left)); padding-right:max(12px,env(safe-area-inset-right)); }
      .player-dock { bottom:max(9px,env(safe-area-inset-bottom)); }
      body.player-focus .player-dock { bottom:max(9px,env(safe-area-inset-bottom)); }
      .instrument-readout { max-width:calc(100vw - 132px); }
      .now-playing { min-width:0; }
      .player-center { min-width:0; }
      .timeline { min-width:0; }
    }
    @media (max-width:360px) {
      .track-card { grid-template-columns:54px minmax(0,1fr) 30px; gap:7px; padding:8px; }
      .cover-wrap { width:54px; height:54px; }
      .track-meta { gap:4px; }
      .album-name { max-width:88px; }
      body.player-focus .player-dock { grid-template-columns:minmax(0,1fr) minmax(104px,.85fr); }
      .now-artist { max-width:130px; }
    }
    @media (prefers-reduced-motion:reduce) {
      html { scroll-behavior:auto; }
body.visualizing .visualizer-film { opacity:.12 !important; }
    }
  
    .apple-promo { display:flex; flex-direction:column; align-items:flex-start; gap:3px; margin-top:8px; }
    .apple-promo a { display:inline-flex; align-items:center; min-height:30px; }
    .apple-promo img { display:block; width:116px; height:auto; max-width:100%; }
    .apple-promo span { font-size:9px; line-height:1.35; color:rgba(230,226,245,.62); }
    .now-artist { overflow-wrap:anywhere; }

    .now-provider-badge { display:flex; align-items:center; gap:6px; margin-top:3px; min-height:0; }
    .now-provider-badge:empty { display:none; }
    .now-provider-badge a { display:inline-flex; align-items:center; }
    .now-provider-badge img { display:block; width:86px; height:auto; max-height:26px; object-fit:contain; }
    .now-provider-badge span { color:rgba(230,226,245,.56); font-size:8px; line-height:1.2; }
    @media (max-width:600px) { .now-provider-badge { gap:4px; } .now-provider-badge img { width:72px; } .now-provider-badge span { font-size:7px; } }

    /* BEAT-LOCKED WHOLE-INTERFACE SHAKE -----------------------------------
       The screen itself moves on detected audio onsets. Decorative particle,
       line and instrument-shape canvases have been removed. */
    body.visualizing:not(.player-focus) #appShell {
      translate:var(--screen-shake-x,0px) var(--screen-shake-y,0px) !important;
      rotate:var(--screen-shake-rotation,0deg) !important;
      transition:none !important;
      will-change:translate,rotate;
    }
    body.visualizing .visualizer-backdrop,
body.visualizing .player-dock {
      transform:translateX(calc(-50% + var(--screen-shake-x,0px)))
        translateY(calc(var(--dock-lift,0px) + var(--screen-shake-y,0px)))
        scaleX(var(--dock-scale-x,1)) scaleY(var(--dock-scale-y,1))
        rotate(var(--screen-shake-rotation,0deg)) !important;
      transition:transform 34ms linear,border-color .08s linear,box-shadow .08s linear !important;
      will-change:transform;
    }
    @media (prefers-reduced-motion:reduce) {
      body.visualizing:not(.player-focus) #appShell { translate:0 0 !important; rotate:0deg !important; }
      body.visualizing .visualizer-backdrop,
body.visualizing .player-dock {
        transform:translateX(-50%) translateY(var(--dock-lift,0px))
          scaleX(var(--dock-scale-x,1)) scaleY(var(--dock-scale-y,1)) !important;
      }
    }


    /* AUDIO-LOCKED MOTION: the interface and player receive physical impulses.
       Decorative lines, particles, rings and shape layers are disabled. */
    .visualizer-film, .visualizer-film::before, .visualizer-film::after { display:none !important; content:none !important; background:none !important; }
    .app-shell .sidebar, .app-shell .topbar, .app-shell .hero, .app-shell .search-panel,
    .app-shell .toolbar, .app-shell .chips, .app-shell .results-head, .app-shell .track-card,
    .app-shell .nav-btn, .app-shell .source-tab, .app-shell .chip, .app-shell .search-btn,
    .app-shell .hero-cta, .app-shell .icon-btn, .app-shell .cover-wrap,
    .app-shell .cover-wrap img, .player-dock .control-btn, .player-dock .now-cover {
      translate:none !important; rotate:none !important; scale:none !important;
      animation:none !important;
    }
    body.visualizing:not(.player-focus) #appShell {
      translate:var(--screen-shake-x,0px) var(--screen-shake-y,0px) !important;
      rotate:var(--screen-shake-rotation,0deg) !important;
      transition:none !important;
      will-change:translate,rotate;
    }
    body.visualizing .visualizer-backdrop {
      translate:calc(var(--screen-shake-bg-x,0px)*1.35) calc(var(--screen-shake-bg-y,0px)*1.35) !important;
      transition:none !important;
      will-change:translate;
    }
    body.visualizing .player-dock {
      transform:translateX(-50%)
        translate(var(--screen-shake-x,0px),var(--screen-shake-y,0px))
        rotate(var(--screen-shake-rotation,0deg)) !important;
      transition:transform 32ms linear,border-color .08s linear,box-shadow .08s linear !important;
      will-change:transform;
    }
    @media (prefers-reduced-motion:reduce) {
      body.visualizing:not(.player-focus) #appShell { translate:0 0 !important; rotate:0deg !important; }
      body.visualizing .visualizer-backdrop { translate:0 0 !important; }
      body.visualizing .player-dock { transform:translateX(-50%) !important; transition:none !important; }
    }

</style>
</head>
<body>
  <div class="visualizer-backdrop" id="visualizerBackdrop" aria-hidden="true">
    <img id="visualizerBackdropGlow" class="backdrop-glow" alt="">
    <img id="visualizerBackdropImage" class="backdrop-art" alt="">
  </div>
<div class="app-shell" id="appShell">
    <aside class="sidebar glass" aria-label="Main navigation">
      <div class="brand">
        <span class="brand-mark" aria-hidden="true">
          <svg width="19" height="19" viewBox="0 0 24 24" fill="none"><path d="M9 18V5l11-2v13" stroke="currentColor" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round"/><circle cx="6" cy="18" r="3" fill="currentColor"/><circle cx="17" cy="16" r="3" fill="currentColor"/></svg>
        </span>
        GLASSWAVE
      </div>
      <div class="eyebrow">Workspace</div>
      <nav class="nav-list">
        <button class="nav-btn active" data-view="discover" type="button"><span class="nav-icon"><svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="m3 10 9-7 9 7v10a1 1 0 0 1-1 1h-6v-7h-4v7H4a1 1 0 0 1-1-1V10Z" stroke="currentColor" stroke-width="1.7" stroke-linejoin="round"/></svg></span>Discover</button>
        <button class="nav-btn" data-view="favorites" type="button"><span class="nav-icon"><svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M20.8 8.8c0 5.1-8.8 11-8.8 11s-8.8-5.9-8.8-11A4.8 4.8 0 0 1 12 6.1a4.8 4.8 0 0 1 8.8 2.7Z" stroke="currentColor" stroke-width="1.7" stroke-linejoin="round"/></svg></span>Favorites <span id="favoriteCount" style="margin-left:auto;color:#8d8aa5;font-size:10px">0</span></button>
      </nav>
      <div class="eyebrow" style="margin-top:29px">Your sources</div>
      <nav class="nav-list">
        <button class="nav-btn" data-source="apple" type="button"><span class="nav-icon">◉</span>Apple Music</button>
        <button class="nav-btn" data-source="deezer" type="button"><span class="nav-icon">◈</span>Deezer</button>
      </nav>
      <div class="nav-spacer"></div>
      <div class="sidebar-note">
        <strong>Listen before you dive in</strong>
        <p>Search terms go to Apple or Deezer. Deezer catalog requests pass through the third-party cors.dev relay. Preview analysis runs in this browser; favorites are stored locally. No account is required.</p>
      </div>
      <div class="side-footer">A little space for your next favorite.<br>Independent demo · Not affiliated with Apple or Deezer.</div>
    </aside>

    <main class="main">
      <header class="topbar">
        <div class="welcome">
          <h1>Find your frequency.</h1>
          <p>A calmer place to discover what sounds good.</p>
        </div>
        <div class="topbar-actions">
          <button class="visualizer-toggle active" id="visualizerToggle" type="button" aria-pressed="true" title="Toggle the full-screen music visualizers"><span aria-hidden="true">✦</span> Visuals on</button>
          <div class="profile-pill"><span class="avatar">G</span> Guest listener</div>
        </div>
      </header>

      <section class="hero glass" aria-label="Featured discovery">
        <div class="hero-content">
          <span class="hero-tag"><span>✦</span> Genre + arrangement matching</span>
          <h2>Find the same<br>kind of sound.</h2>
          <p>Choose a reference preview. Glasswave ranks candidates by their sound: rhythm, timbre, harmonic profile and arrangement movement.</p>
          <button class="hero-cta" id="exploreBtn" type="button">Explore tracks <span aria-hidden="true">↗</span></button>
        </div>
      </section>

      <form class="search-panel reference-search-panel" id="searchForm" role="search" aria-label="Identify a reference song">
        <label class="reference-field" for="searchSongInput">
          <span>SONG TITLE</span>
          <input id="searchSongInput" type="search" maxlength="160" required placeholder="Enter the song name" autocomplete="off" />
        </label>
        <label class="reference-field" for="searchArtistInput">
          <span>ARTIST</span>
          <input id="searchArtistInput" type="search" maxlength="160" required placeholder="Enter the artist name" autocomplete="off" />
        </label>
        <button class="search-btn" type="submit">Find reference <span aria-hidden="true">↗</span></button>
      </form>
      <p class="reference-guidance">Glasswave first guesses the correct recording from your entries. Once it locks onto a preview, song title and artist are excluded from similarity scoring: only the audio composition is compared.</p>

      <div class="toolbar">
        <div>
          <h2 class="section-title" id="sectionTitle">Explore music</h2>
          <div class="section-sub" id="sectionSubtitle">A few directions to get you started.</div>
        </div>
        <div class="source-tabs" role="group" aria-label="Music source">
          <button class="source-tab active" data-provider="all" type="button">All sources</button>
          <button class="source-tab" data-provider="apple" type="button">Apple</button>
          <button class="source-tab" data-provider="deezer" type="button">Deezer</button>
        </div>
      </div>

      <div class="reference-pipeline-note" aria-label="How matching works">
        <span class="pipeline-step"><b>01</b> Identify recording</span>
        <span class="pipeline-divider" aria-hidden="true">→</span>
        <span class="pipeline-step"><b>02</b> Lock preview audio</span>
        <span class="pipeline-divider" aria-hidden="true">→</span>
        <span class="pipeline-step"><b>03</b> Compare composition</span>
      </div>

      <div class="results-head">
        <div>
          <h3 class="section-title" style="font-size:15px" id="resultsTitle">Ready when you are</h3>
        </div>
        <span class="result-count" id="resultCount">Enter song + artist</span>
      </div>
      <section class="track-grid" id="trackGrid" tabindex="-1" aria-live="polite">
        <div class="empty-state">
          <div>
            <div style="font-size:25px;color:#c8b8ff">♫</div>
            <strong>Your next favorite is somewhere out there.</strong>
            <span>Enter a song title and artist. Glasswave identifies the likely recording, locks its preview, then compares the audio composition only.</span>
          </div>
        </div>
      </section>
    </main>
  </div>

  <section class="player-dock" id="playerDock" aria-label="Preview player">
    <div class="now-playing">
      <div class="now-cover" id="nowCover"><div class="cover-fallback">♫</div></div>
      <div class="now-text">
        <div class="now-title" id="nowTitle">Nothing playing</div>
        <div class="now-artist" id="nowArtist">Choose a track preview</div>
        <div class="now-provider-badge" id="nowProviderBadge"></div>
        <div class="instrument-readout" id="instrumentReadout" aria-live="polite"><span class="instrument-status"><i></i> INSTRUMENT AI STANDBY</span></div>
      </div>
    </div>
    <button class="show-app-btn" id="showAppBtn" type="button" aria-label="Show the music app" aria-controls="appShell" aria-expanded="false" title="Show the music app">↗ <span>Browse</span></button>
    <div class="player-center">
      <div class="player-controls">
        <button class="control-btn" id="stopBtn" type="button" aria-label="Stop preview" title="Stop">■</button>
        <button class="control-btn main-play" id="mainPlayBtn" type="button" aria-label="Play preview" title="Play">▶</button>
        <button class="control-btn" id="restartBtn" type="button" aria-label="Restart preview" title="Restart">↺</button>
      </div>
      <div class="timeline">
        <span id="currentTime">0:00</span>
        <input class="progress" id="progress" type="range" min="0" max="30" value="0" step="0.1" aria-label="Preview position" />
        <span>0:30</span>
      </div>
    </div>
    <div class="dock-right"><span class="visualizer-mode" id="visualizerMode">SOUND VISUALIZER</span><span class="preview-label">30 SEC PREVIEW</span></div>
  </section>
  <div class="toast" id="toast" role="status" aria-live="polite"></div>
  <audio id="audio" preload="none" playsinline></audio>

  <script>
    (() => {
      'use strict';

      const APPLE_ENDPOINT = 'https://itunes.apple.com/search';
      // Deezer's public catalog endpoint needs a CORS relay from a browser page.
      const DEEZER_PROXY = 'https://proxy.cors.dev/https://api.deezer.com';
      const PREVIEW_SECONDS = 30;
      const $ = (id) => document.getElementById(id);
      const audio = $('audio');
      const deezerAlbumCache = new Map();
      const state = {
        provider: 'all', view: 'discover', query: '', searchSong: '', searchArtist: '', tracks: [], favorites: loadFavorites(),
        currentTrack: null, isPlaying: false, searchToken: 0, timer: null, toastTimer: null,
        similarSeed: null, referenceTrack: null, referencePicker: false, referenceConfidence: 0,
        visualsEnabled: !(window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches),
        playerFocus: false,
        requestController: null
      };
      let focusReturnElement = null;

      // The visual system is driven by decoded preview audio: the full app and
      // player receive physical spring impulses on detected musical transients.
      const VISUAL_GENRES = [
        {name:'Pop',mode:'balloon',hue:318,secondary:188,aliases:['pop']},
        {name:'Rock',mode:'cracks',hue:8,secondary:32,aliases:['rock']},
        {name:'Hip Hop',mode:'vortex',hue:274,secondary:190,aliases:['hip hop','hip-hop','rap']},
        {name:'R&B',mode:'wax',hue:330,secondary:28,aliases:['r&b','rnb','rhythm and blues','soul r&b']},
        {name:'Jazz',mode:'echoes',hue:42,secondary:206,aliases:['jazz']},
        {name:'Blues',mode:'ink',hue:216,secondary:184,aliases:['blues']},
        {name:'Country',mode:'pendulum',hue:35,secondary:18,aliases:['country']},
        {name:'Folk',mode:'paper',hue:103,secondary:42,aliases:['folk']},
        {name:'Classical',mode:'planet',hue:48,secondary:206,aliases:['classical','orchestral']},
        {name:'Electronic',mode:'rgb',hue:186,secondary:310,aliases:['electronic','electronica']},
        {name:'Reggae',mode:'float',hue:105,secondary:46,aliases:['reggae']},
        {name:'Latin',mode:'spin',hue:12,secondary:48,aliases:['latin']},
        {name:'Metal',mode:'shards',hue:194,secondary:0,aliases:['metal']},
        {name:'Salsa',mode:'footwork',hue:4,secondary:48,aliases:['salsa']},
        {name:'Funk',mode:'elastic',hue:284,secondary:55,aliases:['funk']},
        {name:'Soul',mode:'heart',hue:338,secondary:22,aliases:['soul']},
        {name:'Gospel',mode:'ascend',hue:46,secondary:190,aliases:['gospel']},
        {name:'Punk Rock',mode:'torn',hue:355,secondary:54,aliases:['punk rock','punk']},
        {name:'Alternative Rock',mode:'tilt',hue:262,secondary:188,aliases:['alternative rock','alt rock','alternative']},
        {name:'Indie Rock',mode:'jitter',hue:286,secondary:178,aliases:['indie rock']},
        {name:'Hard Rock',mode:'press',hue:18,secondary:0,aliases:['hard rock']},
        {name:'Soft Rock',mode:'pillow',hue:196,secondary:278,aliases:['soft rock']},
        {name:'Pop Rock',mode:'pinball',hue:320,secondary:192,aliases:['pop rock']},
        {name:'Dance',mode:'tiles',hue:300,secondary:178,aliases:['dance']},
        {name:'House',mode:'kaleido',hue:184,secondary:284,aliases:['house']},
        {name:'Techno',mode:'gear',hue:172,secondary:218,aliases:['techno']},
        {name:'Trance',mode:'tunnel',hue:266,secondary:188,aliases:['trance']},
        {name:'Ambient',mode:'mist',hue:198,secondary:260,aliases:['ambient']},
        {name:'New Age',mode:'cube',hue:168,secondary:270,aliases:['new age','new-age']},
        {name:'World Music',mode:'ripple',hue:36,secondary:182,aliases:['world music','world']},
        {name:'Flamenco',mode:'freeze',hue:6,secondary:348,aliases:['flamenco']},
        {name:'Blues Rock',mode:'amp',hue:208,secondary:24,aliases:['blues rock']},
        {name:'Country Rock',mode:'road',hue:32,secondary:198,aliases:['country rock']},
        {name:'Southern Rock',mode:'mud',hue:92,secondary:34,aliases:['southern rock']},
        {name:'Bluegrass',mode:'ricochet',hue:86,secondary:45,aliases:['bluegrass']},
        {name:'Zydeco',mode:'accordion',hue:22,secondary:190,aliases:['zydeco']},
        {name:'Tejano',mode:'piñata',hue:48,secondary:330,aliases:['tejano']},
        {name:'Sertanejo',mode:'duet',hue:40,secondary:204,aliases:['sertanejo']},
        {name:'Reggaeton',mode:'pneumatic',hue:304,secondary:28,aliases:['reggaeton','reggaetón']},
        {name:'Corridos Bélicos',mode:'recoil',hue:8,secondary:192,aliases:['corridos belicos','corridos bélicos','corrido belico','corrido bélico']},
        {name:'Krautrock',mode:'conveyor',hue:186,secondary:52,aliases:['krautrock']},
        {name:'Progressive Rock',mode:'tesseract',hue:260,secondary:184,aliases:['progressive rock','prog rock']},
        {name:'Psychedelic Rock',mode:'liquid',hue:292,secondary:52,aliases:['psychedelic rock','psych rock','psychedelic']},
        {name:'Indie Folk',mode:'thread',hue:112,secondary:40,aliases:['indie folk']},
        {name:'Americana',mode:'film',hue:32,secondary:198,aliases:['americana']},
        {name:'Blue Yodeling',mode:'slingshot',hue:206,secondary:42,aliases:['blue yodeling','blue yodel']},
        {name:'Honky Tonk',mode:'piano',hue:44,secondary:24,aliases:['honky tonk','honky-tonk']},
        {name:'Disco',mode:'mirrorball',hue:320,secondary:48,aliases:['disco']},
        {name:'Synthwave',mode:'vhs',hue:296,secondary:184,aliases:['synthwave','synth wave']},
        {name:'Lo-Fi',mode:'tape',hue:34,secondary:204,aliases:['lo-fi','lofi','low fidelity']}
      ];
      // Resolve provider genre tags into the 50 visual presets. This mapper is
      // intentionally tolerant of punctuation/case differences in Apple/Deezer tags.
      function normalizeVisualGenre(value) {
        return String(value || '').normalize('NFD').replace(/[\u0300-\u036f]/g, '')
          .toLowerCase().replace(/&/g, ' and ').replace(/[^a-z0-9]+/g, ' ').trim().replace(/\s+/g, ' ');
      }
      const VISUAL_GENRE_LOOKUP = (() => {
        const lookup = new Map();
        for (const profile of VISUAL_GENRES) {
          lookup.set(normalizeVisualGenre(profile.name), profile);
          for (const alias of profile.aliases || []) lookup.set(normalizeVisualGenre(alias), profile);
        }
        return lookup;
      })();
      function getVisualizerGenres(track) {
        if (!track) return [];
        const sourceTags = [
          ...(Array.isArray(track.genres) ? track.genres : []),
          track.genre || ''
        ].filter(value => typeof value === 'string' && value.trim());
        const matches = [];
        const add = profile => {
          if (profile && !matches.some(item => item.name === profile.name)) matches.push(profile);
        };
        for (const tag of sourceTags) {
          // First honor the full tag (e.g. "Pop Rock") so a compound genre gets
          // its own authored treatment instead of being reduced to two broad tags.
          const normalized = normalizeVisualGenre(tag);
          add(VISUAL_GENRE_LOOKUP.get(normalized));
          if (matches.length >= 4) break;
          // Some catalogs combine tags in one field, such as "Pop, Electronic".
          if (!VISUAL_GENRE_LOOKUP.has(normalized)) {
            const pieces = String(tag).split(/[,;|/]+/).map(part => part.trim()).filter(Boolean);
            for (const piece of pieces) add(VISUAL_GENRE_LOOKUP.get(normalizeVisualGenre(piece)));
          }
          if (matches.length >= 4) break;
        }
        return matches.slice(0, 4);
      }

      const visualizerBackdrop = $('visualizerBackdrop');
      const visualizerBackdropImage = $('visualizerBackdropImage');
      const visualizerBackdropGlow = $('visualizerBackdropGlow');
      let visualFocusStartedAt = 0;
      let visualFetchController = null;
      let visualContext = null, visualAnalyser = null, visualSilentGain = null;
      let visualBuffer = null, visualSource = null, visualTimer = 0, visualToken = 0;
      let visualFrequency = null, visualSpectrumPrevious = null, visualTimeData = null, visualGenres = [], visualAudioReady = false;
      let visualLastBeat = 0, visualPrevEnergy = 0, visualLastFrame = 0;
      const visualMetrics = {bass:0,mid:0,treble:0,energy:0,hit:0};
      let visualPrevBassRaw = 0, visualPrevMidRaw = 0, visualPrevTrebleRaw = 0, visualPrevWaveRms = 0, visualFluxFloor = 0, visualLastMetricsAt = 0;
      const screenShake = {x:0,y:0,rotation:0,vx:0,vy:0,vr:0,lastAt:0,beat:0};
      // YAMNet runs locally in the browser and recognizes likely instrument
      // classes in short preview windows. It does not isolate stems/sources.
      let instrumentClassifier = null, instrumentModelPromise = null;
      let instrumentScanBusy = false, instrumentLastScanAt = 0, instrumentStatus = 'standby';
      let instrumentScores = {}, instrumentTargets = {}, instrumentLiveScores = {}, instrumentSignature = '';
      const instrumentReadout = $('instrumentReadout');
      const INSTRUMENT_FAMILIES = [
        {key:'drums',label:'Drums',symbol:'✳',color:'#ff8a92',classes:['drum kit','drum machine','drum','snare drum','rimshot','drum roll','bass drum','timpani','tabla','cymbal','hi-hat','wood block','tambourine','rattle (instrument)','maraca','gong','percussion','mallet percussion','marimba, xylophone','glockenspiel','vibraphone','steelpan']},
        {key:'bass',label:'Bass',symbol:'∿',color:'#64d7ee',classes:['bass guitar','double bass']},
        {key:'guitar',label:'Guitar',symbol:'⌁',color:'#ff82c8',classes:['guitar','electric guitar','acoustic guitar','steel guitar, slide guitar','plucked string instrument','tapping (guitar technique)','strum','banjo','sitar','mandolin','zither','ukulele']},
        {key:'keys',label:'Keys',symbol:'▥',color:'#ffe18b',classes:['keyboard (musical)','piano','electric piano','organ','electronic organ','hammond organ','harpsichord']},
        {key:'strings',label:'Strings',symbol:'〰',color:'#bca4ff',classes:['bowed string instrument','string section','violin, fiddle','pizzicato','cello','harp']},
        {key:'brass',label:'Brass',symbol:'✺',color:'#ffad65',classes:['brass instrument','french horn','trumpet','trombone']},
        {key:'winds',label:'Winds',symbol:'≈',color:'#80e7c4',classes:['wind instrument, woodwind instrument','flute','saxophone','clarinet','harmonica','accordion','bagpipes','didgeridoo','shofar']},
        {key:'vocals',label:'Vocals',symbol:'◌',color:'#f3a4e8',classes:['singing','choir','yodeling','chant','humming','rapping','vocal music','a capella','synthetic singing','beatboxing']},
        {key:'synth',label:'Synth',symbol:'⌘',color:'#83a8ff',classes:['synthesizer','sampler','theremin','speech synthesizer']}
      ];
      const instrumentFamilyByClass = new Map();
      for (const family of INSTRUMENT_FAMILIES) for (const name of family.classes) {
        // Prefer specific instrument families when a label appears in more than one group.
        if (!instrumentFamilyByClass.has(name)) instrumentFamilyByClass.set(name, family.key);
      }

      // Fifty individually authored visual treatments. The album image is the
      // canvas; these recipes post-process it rather than animating decorative shapes.
      // Multi-genre tracks stack their own surface treatments and merge their filters.
      function applyGenreProfile() {
        const genres = visualGenres.length ? visualGenres : [{name:'Sound reactive',mode:'mist',hue:194,secondary:270}];
        const displayGenres = genres.slice(0,4);
        const hues = displayGenres.map(g => g.hue).filter(Number.isFinite);
        const secondary = displayGenres.map(g => g.secondary).filter(Number.isFinite);
        const hueA = hues[0] ?? 194;
        const hueB = hues[1] ?? secondary[0] ?? 270;
        const hueC = hues[2] ?? secondary[1] ?? (hueA + 115) % 360;
        const root = document.documentElement;
        root.style.setProperty('--fx-hue-a', hueA);
        root.style.setProperty('--fx-hue-b', hueB);
        root.style.setProperty('--fx-hue-c', hueC);
        document.body.dataset.fxStyle = displayGenres.map(g=>g.mode).join(' ');
      }
      function setInstrumentStatus(status) {
        instrumentStatus = status;
        if (!instrumentReadout) return;
        instrumentReadout.classList.toggle('loading', status === 'loading');
        instrumentReadout.classList.toggle('ready', status === 'ready');
        const labels = {
          standby:'INSTRUMENT AI STANDBY',
          loading:'LOADING ON-DEVICE INSTRUMENT AI',
          ready:'LIKELY SOURCES',
          unavailable:'INSTRUMENT SCAN UNAVAILABLE',
          waiting:'LISTENING FOR INSTRUMENTS'
        };
        const statusMarkup = `<span class="instrument-status"><i></i>${labels[status] || labels.waiting}</span>`;
        instrumentReadout.innerHTML = statusMarkup;
      }
      function renderInstrumentReadout() {
        if (!instrumentReadout) return;
        instrumentReadout.title = 'On-device audio AI estimates likely sound sources in the full mix; it does not isolate individual instrument stems.';
        const ranked = INSTRUMENT_FAMILIES
          .map(family => ({...family,score:Number(instrumentScores[family.key] || 0)}))
          .filter(family => family.score >= .045)
          .sort((a,b) => b.score-a.score)
          .slice(0,4);
        const signature = `${instrumentStatus}|${ranked.map(item => `${item.key}:${Math.round(item.score*100)}`).join('|')}`;
        if (signature === instrumentSignature) return;
        instrumentSignature = signature;
        instrumentReadout.classList.toggle('ready', instrumentStatus === 'ready');
        instrumentReadout.classList.toggle('loading', instrumentStatus === 'loading');
        const statusText = instrumentStatus === 'loading' ? 'AI LOADING' :
          instrumentStatus === 'unavailable' ? 'AI SCAN UNAVAILABLE' :
          instrumentStatus === 'ready' ? (ranked.length ? 'LIKELY SOURCES' : 'LISTENING') : 'INSTRUMENT AI';
        const tags = ranked.map(item => `<span class="instrument-tag" title="Model score ${(item.score*100).toFixed(0)}%"><b style="--tag-color:${item.color}"></b>${item.symbol} ${item.label}</span>`).join('');
        instrumentReadout.innerHTML = `<span class="instrument-status"><i></i>${statusText}</span>${tags ? `<span class="instrument-tags">${tags}</span>` : ''}`;
      }
      async function ensureInstrumentClassifier() {
        if (instrumentClassifier) return instrumentClassifier;
        if (instrumentModelPromise) return instrumentModelPromise;
        setInstrumentStatus('loading');
        instrumentModelPromise = (async () => {
          // Imported only when a preview is playing, so idle discovery has no ML cost.
          const moduleUrl = 'https://cdn.jsdelivr.net/npm/@mediapipe/tasks-audio@1.2.3/+esm';
          const wasmRoot = 'https://cdn.jsdelivr.net/npm/@mediapipe/tasks-audio@1.2.3/wasm';
          const modelUrl = 'https://huggingface.co/litert-community/MediaPipe-AudioClassifier-YAMNet/resolve/main/yamnet.tflite';
          const mediaPipe = await import(moduleUrl);
          const fileset = await mediaPipe.FilesetResolver.forAudioTasks(wasmRoot);
          const options = {
            baseOptions:{modelAssetPath:modelUrl},
            runningMode:'AUDIO_CLIPS',
            maxResults:521,
            scoreThreshold:.012
          };
          let classifier;
          if (typeof mediaPipe.AudioClassifier.createFromOptions === 'function') {
            classifier = await mediaPipe.AudioClassifier.createFromOptions(fileset,options);
          } else if (typeof mediaPipe.AudioClassifier.createFromModelPath === 'function') {
            classifier = await mediaPipe.AudioClassifier.createFromModelPath(fileset,modelUrl);
          } else {
            throw new Error('The installed audio-classifier API is not compatible.');
          }
          instrumentClassifier = classifier;
          setInstrumentStatus('ready');
          renderInstrumentReadout();
          return classifier;
        })().catch(error => {
          console.warn('Instrument AI could not initialize; genre visualizers remain available.',error);
          instrumentModelPromise = null;
          setInstrumentStatus('unavailable');
          renderInstrumentReadout();
          throw error;
        });
        return instrumentModelPromise;
      }
      function extractMonoInstrumentWindow(buffer,startSeconds,durationSeconds) {
        const rate = buffer.sampleRate;
        const start = Math.max(0,Math.min(buffer.length-1,Math.floor(startSeconds*rate)));
        const end = Math.max(start+1,Math.min(buffer.length,Math.floor((startSeconds+durationSeconds)*rate)));
        const length = end-start;
        const mono = new Float32Array(length);
        const left = buffer.getChannelData(0);
        if (buffer.numberOfChannels === 1) {
          mono.set(left.subarray(start,end));
        } else {
          const right = buffer.getChannelData(1);
          for (let i=0;i<length;i++) mono[i] = (left[start+i]+right[start+i])*.5;
        }
        return mono;
      }
      function aggregateInstrumentPredictions(result) {
        const scores = Object.fromEntries(INSTRUMENT_FAMILIES.map(family=>[family.key,0]));
        const windows = Array.isArray(result) ? result :
          (Array.isArray(result?.classificationResults) ? result.classificationResults : [result]);
        for (const windowResult of windows) {
          const sets = Array.isArray(windowResult?.classifications) ? windowResult.classifications :
            (Array.isArray(windowResult?.classificationResults) ? windowResult.classificationResults : []);
          for (const set of sets) for (const category of (set?.categories || [])) {
            const name = String(category?.categoryName || category?.displayName || category?.label || '').toLowerCase().trim();
            const familyKey = instrumentFamilyByClass.get(name);
            const score = Number(category?.score || 0);
            if (familyKey && Number.isFinite(score)) scores[familyKey] = Math.max(scores[familyKey],score);
          }
        }
        return scores;
      }
      function scanInstrumentWindow(now) {
        if (!instrumentClassifier || !visualBuffer || !visualAudioReady || !state.isPlaying || !state.visualsEnabled || instrumentScanBusy) return;
        if (now-instrumentLastScanAt < 1850) return;
        instrumentLastScanAt = now;
        instrumentScanBusy = true;
        try {
          const current = Math.max(0,Number(audio.currentTime || 0));
          const windowDuration = 1.92;
          const start = Math.max(0,Math.min(Math.max(0,visualBuffer.duration-windowDuration),current-.68));
          const samples = extractMonoInstrumentWindow(visualBuffer,start,windowDuration);
          // YAMNet needs roughly one second of mono audio; a ~2 s window yields
          // several overlapping predictions without running heavy inference per frame.
          const result = instrumentClassifier.classify(samples,visualBuffer.sampleRate);
          instrumentScores = aggregateInstrumentPredictions(result);
          for (const family of INSTRUMENT_FAMILIES) {
            instrumentTargets[family.key] = instrumentScores[family.key] || 0;
          }
          setInstrumentStatus('ready');
          renderInstrumentReadout();
        } catch (error) {
          console.warn('Instrument analysis window failed.',error);
        } finally {
          instrumentScanBusy = false;
        }
      }
      function updateInstrumentFx() {
        // Instrument recognition now influences the physical screen response only.
        // No instrument-specific lines, particles, rings or geometric overlays are drawn.
        for (const family of INSTRUMENT_FAMILIES) {
          const target = Number(instrumentTargets[family.key] || 0);
          const current = Number(instrumentLiveScores[family.key] || 0);
          instrumentLiveScores[family.key] = current + (target-current)*.22;
        }
      }
      function updateVisualizerLabel() {
        const label = $('visualizerMode');
        if (!label) return;
        const names = visualGenres.map(item => item.name.toUpperCase());
        label.textContent = `${names.length ? names.join(' + ') : 'SOUND REACTIVE'}${visualAudioReady ? '' : ' · AMBIENT FALLBACK'}`;
        label.title = visualAudioReady
          ? `Effect palette: ${names.join(', ') || 'general audio-reactive'}`
          : 'The preview could not be decoded for beat analysis; beat-synchronized shaking is paused until audio analysis is available.';
      }
      function clearVisualizerLayers() {
        document.body.classList.remove('visualizing');
        $('playerDock').classList.remove('visualizer-active');
      }
      async function ensureVisualContext() {
        if (!visualContext) {
          const AudioContextClass = window.AudioContext || window.webkitAudioContext;
          if (!AudioContextClass) throw new Error('Web Audio is not supported in this browser.');
          visualContext = new AudioContextClass();
          visualAnalyser = visualContext.createAnalyser();
          visualAnalyser.fftSize = 2048;
          visualAnalyser.smoothingTimeConstant = 0.16;
          visualAnalyser.minDecibels = -96;
          visualAnalyser.maxDecibels = -18;
          visualSilentGain = visualContext.createGain();
          visualSilentGain.gain.value = 0;
          visualAnalyser.connect(visualSilentGain);
          visualSilentGain.connect(visualContext.destination);
          visualFrequency = new Uint8Array(visualAnalyser.frequencyBinCount);
          visualSpectrumPrevious = new Uint8Array(visualAnalyser.frequencyBinCount);
          visualTimeData = new Float32Array(visualAnalyser.fftSize);
        }
        if (visualContext.state === 'suspended') await visualContext.resume();
      }
      async function loadVisualizerBuffer(track, signal) {
        const url = safeHttpsUrl(track?.preview || '');
        if (!url) throw new Error('No preview audio URL.');
        // Stream the preview for analysis without retaining raw audio in an app cache.
        const bytes = await fetchBodyWithTimeout(url, {
          mode:'cors', credentials:'omit', cache:'no-store', signal
        }, 18000, 'arrayBuffer', 'Preview analysis');
        if (signal?.aborted) throw new DOMException('Preview analysis cancelled','AbortError');
        if (!visualContext) throw new Error('Audio analysis is unavailable in this browser.');
        return await visualContext.decodeAudioData(bytes.slice(0));
      }
      function stopVisualSource() {
        if (!visualSource) return;
        try { visualSource.onended = null; visualSource.stop(0); } catch (_) {}
        try { visualSource.disconnect(); } catch (_) {}
        visualSource = null;
      }
      function startVisualSource(offset = 0) {
        if (!visualBuffer || !visualContext || !visualAnalyser || !state.isPlaying || !state.visualsEnabled) return;
        stopVisualSource();
        const safeOffset = Math.max(0,Math.min(offset,Math.max(0,visualBuffer.duration - 0.04)));
        const source = visualContext.createBufferSource();
        source.buffer = visualBuffer;
        source.connect(visualAnalyser);
        source.onended = () => { if (visualSource === source) visualSource = null; };
        try { source.start(0,safeOffset); visualSource = source; } catch (_) { visualSource = null; }
      }
      function resetVisualMetrics() {
        visualMetrics.bass = visualMetrics.mid = visualMetrics.treble = visualMetrics.energy = visualMetrics.hit = 0;
        visualLastBeat = 0; visualPrevEnergy = 0; visualLastFrame = 0; visualLastMetricsAt = 0;
        visualPrevBassRaw = visualPrevMidRaw = visualPrevTrebleRaw = visualPrevWaveRms = visualFluxFloor = 0;
        if (visualSpectrumPrevious) visualSpectrumPrevious.fill(0);
        resetScreenShake();
        instrumentScores = {};
        instrumentLiveScores = {};
        instrumentTargets = Object.fromEntries(INSTRUMENT_FAMILIES.map(family=>[family.key,0]));
        instrumentSignature = '';
        instrumentLastScanAt = 0;
        instrumentScanBusy = false;
        setInstrumentStatus('standby');
      }
      function beginVisualizer(track, offset = 0) {
        if (visualFetchController) visualFetchController.abort();
        visualFetchController = new AbortController();
        const fetchSignal = visualFetchController.signal;
        const token = ++visualToken;
        visualGenres = getVisualizerGenres(track);
        visualAudioReady = false;
        visualBuffer = null;
        visualFocusStartedAt = performance.now();
        document.documentElement.style.setProperty('--art-focus','0');
        resetVisualMetrics();
        if (track?.cover) {
          visualizerBackdropImage.crossOrigin = 'anonymous';
          visualizerBackdropGlow.crossOrigin = 'anonymous';
          visualizerBackdropImage.src = track.cover;
          visualizerBackdropGlow.src = track.cover;
          visualizerBackdrop.classList.add('has-art');
        } else {
          visualizerBackdropImage.removeAttribute('src');
          visualizerBackdropGlow.removeAttribute('src');
          visualizerBackdrop.classList.remove('has-art');
        }
        applyGenreProfile();
        updateVisualizerLabel();
        if (!state.visualsEnabled) return Promise.resolve();
        document.body.classList.add('visualizing');
        $('playerDock').classList.add('visualizer-active');
        const genreTask = (async () => {
          if (track.source === 'deezer' && (!Array.isArray(track.genres) || !track.genres.length)) {
            track.genres = await getDeezerAlbumGenres(track.albumId);
          }
          if (!track.genre && Array.isArray(track.genres) && track.genres.length) track.genre = track.genres[0];
          if (token === visualToken && state.visualsEnabled) {
            visualGenres = getVisualizerGenres(track);
            applyGenreProfile();
            updateVisualizerLabel();
          }
        })().catch(() => {});
        const audioTask = (async () => {
          try {
            await ensureVisualContext();
            const buffer = await loadVisualizerBuffer(track,fetchSignal);
            if (token !== visualToken || !state.visualsEnabled) return;
            visualBuffer = buffer;
            visualAudioReady = true;
            updateVisualizerLabel();
            setInstrumentStatus('loading');
            ensureInstrumentClassifier().then(() => {
              if (token !== visualToken || !state.isPlaying || !state.visualsEnabled) return;
              instrumentLastScanAt = 0;
              scanInstrumentWindow(performance.now());
            }).catch(() => {});
            if (state.isPlaying) startVisualSource(offset || audio.currentTime || 0);
          } catch (_) {
            if (token !== visualToken || !state.visualsEnabled) return;
            visualAudioReady = false;
            setInstrumentStatus('unavailable');
            updateVisualizerLabel();
          }
        })();
        startVisualizerLoop();
        return Promise.all([genreTask,audioTask]);
      }
      function pauseVisualizer() {
        if (visualFetchController && !visualBuffer) { visualFetchController.abort(); visualFetchController = null; }
        stopVisualSource();
        if (visualTimer) clearTimeout(visualTimer);
        visualTimer = 0;
        document.body.classList.remove('visualizing');
        $('playerDock').classList.remove('visualizer-active');
        document.documentElement.style.setProperty('--fx-hit','0');
        document.documentElement.style.setProperty('--fx-energy','0');
        resetScreenShake();
      }
      function clampVisual(value, min=0, max=1) { return Math.max(min,Math.min(max,value)); }
      function triggerScreenShake(intensity, bassLevel) {
        const power = clampVisual(intensity,0,1);
        const bass = clampVisual(bassLevel,0,1);
        const drums = clampVisual(Number(instrumentLiveScores.drums || 0),0,1);
        const direction = (++screenShake.beat % 2) ? 1 : -1;
        const weight = 1 + drums*.22;
        // One physical impulse per detected musical transient. Bass makes it
        // heavier; drum confidence sharpens the hit without creating particles.
        screenShake.vx += direction*(108 + power*250 + bass*105)*weight;
        screenShake.vy -= (92 + power*220 + bass*132)*weight;
        screenShake.vr += direction*(7 + power*17 + bass*7)*weight;
      }
      function updateScreenShake(now) {
        const dt = screenShake.lastAt ? clampVisual((now-screenShake.lastAt)/1000,0,.055) : .034;
        screenShake.lastAt = now;
        const stiffness = 180, damping = 12;
        screenShake.vx += (-stiffness*screenShake.x - damping*screenShake.vx)*dt;
        screenShake.vy += (-stiffness*screenShake.y - damping*screenShake.vy)*dt;
        screenShake.vr += (-stiffness*screenShake.rotation - damping*screenShake.vr)*dt;
        screenShake.x += screenShake.vx*dt;
        screenShake.y += screenShake.vy*dt;
        screenShake.rotation += screenShake.vr*dt;
        screenShake.x = clampVisual(screenShake.x,-22,22);
        screenShake.y = clampVisual(screenShake.y,-24,24);
        screenShake.rotation = clampVisual(screenShake.rotation,-1.65,1.65);
        const reduced = window.matchMedia?.('(prefers-reduced-motion: reduce)').matches ? .28 : 1;
        const root = document.documentElement;
        root.style.setProperty('--screen-shake-x',`${(screenShake.x*reduced).toFixed(2)}px`);
        root.style.setProperty('--screen-shake-y',`${(screenShake.y*reduced).toFixed(2)}px`);
        root.style.setProperty('--screen-shake-rotation',`${(screenShake.rotation*reduced).toFixed(3)}deg`);
        root.style.setProperty('--screen-shake-bg-x',`${(screenShake.x*.42*reduced).toFixed(2)}px`);
        root.style.setProperty('--screen-shake-bg-y',`${(screenShake.y*.42*reduced).toFixed(2)}px`);
      }
      function resetScreenShake() {
        screenShake.x=screenShake.y=screenShake.rotation=0;
        screenShake.vx=screenShake.vy=screenShake.vr=0;
        screenShake.lastAt=0;
        const root = document.documentElement;
        for (const [key,value] of Object.entries({
          '--screen-shake-x':'0px','--screen-shake-y':'0px','--screen-shake-rotation':'0deg',
          '--screen-shake-bg-x':'0px','--screen-shake-bg-y':'0px'
        })) root.style.setProperty(key,value);
      }
      function readVisualizerMetrics(now) {
        const elapsed = visualLastMetricsAt ? clampVisual((now-visualLastMetricsAt)/1000,0,.08) : .034;
        visualLastMetricsAt = now;
        if (visualAnalyser && visualSource && visualAudioReady && state.isPlaying && visualFrequency && visualTimeData) {
          visualAnalyser.getByteFrequencyData(visualFrequency);
          visualAnalyser.getFloatTimeDomainData(visualTimeData);
          const binHz = visualContext.sampleRate / visualAnalyser.fftSize;
          const bandRms = (lowHz,highHz) => {
            const from = Math.max(1,Math.floor(lowHz/binHz));
            const to = Math.min(visualFrequency.length,Math.max(from+1,Math.ceil(highHz/binHz)));
            let total = 0, count = 0;
            for (let i=from;i<to;i++) {
              const value = visualFrequency[i] / 255;
              total += value*value;
              count++;
            }
            return count ? Math.sqrt(total/count) : 0;
          };
          // Separate low-end, body and high percussion ranges instead of using
          // arbitrary FFT-bin numbers that change with sample rate.
          const bassRaw = bandRms(35,160);
          const midRaw = bandRms(160,2600);
          const trebleRaw = bandRms(2600,10500);
          visualMetrics.bass += (bassRaw - visualMetrics.bass) * .48;
          visualMetrics.mid += (midRaw - visualMetrics.mid) * .38;
          visualMetrics.treble += (trebleRaw - visualMetrics.treble) * .42;

          // Spectral flux catches new energy entering the spectrum (kick/snare
          // attacks), while waveform RMS catches broad transient impacts.
          let flux = 0, fluxBins = 0;
          const upperBin = Math.min(visualFrequency.length,Math.floor(10500/binHz));
          for (let i=2;i<upperBin;i++) {
            const current = visualFrequency[i];
            const previous = visualSpectrumPrevious[i] || 0;
            if (current > previous) flux += current-previous;
            visualSpectrumPrevious[i] = current;
            fluxBins++;
          }
          const spectralFlux = fluxBins ? (flux/fluxBins)/255 : 0;
          let waveEnergy = 0;
          for (let i=0;i<visualTimeData.length;i++) waveEnergy += visualTimeData[i]*visualTimeData[i];
          const waveRms = Math.sqrt(waveEnergy/visualTimeData.length);
          const waveRise = Math.max(0,waveRms-visualPrevWaveRms);
          const bassRise = Math.max(0,bassRaw-visualPrevBassRaw);
          const midRise = Math.max(0,midRaw-visualPrevMidRaw);
          const trebleRise = Math.max(0,trebleRaw-visualPrevTrebleRaw);

          const envelope = Math.max(bassRaw*.95,midRaw*.82,trebleRaw*.64,waveRms*1.6);
          visualFluxFloor += (spectralFlux-visualFluxFloor)*.045;
          const onset = Math.max(
            bassRise*1.7,
            midRise*1.12,
            trebleRise*.72,
            spectralFlux*1.9,
            waveRise*2.4
          );
          const threshold = Math.max(.0065,visualFluxFloor*1.28+.0025);
          const activeSignal = Math.max(envelope,bassRaw,midRaw*.82,trebleRaw*.64);
          const kickDetected = bassRaw>.075 && bassRise>.010;
          const transientDetected = activeSignal>.045 && onset>threshold;
          if ((kickDetected || transientDetected) && now-visualLastBeat>88) {
            const peak = clampVisual(.22 + onset*8.2 + activeSignal*.34,.22,1);
            visualMetrics.hit = Math.max(visualMetrics.hit,peak);
            visualLastBeat = now;
            triggerScreenShake(peak,bassRaw);
          }

          visualPrevBassRaw = bassRaw;
          visualPrevMidRaw = midRaw;
          visualPrevTrebleRaw = trebleRaw;
          visualPrevWaveRms = waveRms;
          visualPrevEnergy += (envelope-visualPrevEnergy)*.13;
        } else {
          // No fabricated beat clock: if preview decoding is blocked, the
          // interface settles instead of pretending to follow the music.
          visualMetrics.bass *= .78;
          visualMetrics.mid *= .78;
          visualMetrics.treble *= .78;
          visualPrevEnergy *= .82;
          visualPrevBassRaw *= .72;
          visualPrevMidRaw *= .72;
          visualPrevTrebleRaw *= .72;
          visualPrevWaveRms *= .72;
          visualFluxFloor *= .82;
          if (visualSpectrumPrevious) visualSpectrumPrevious.fill(0);
        }
        visualMetrics.hit *= Math.exp(-elapsed/.16);
        visualMetrics.energy = Math.min(1,(visualMetrics.bass + visualMetrics.mid + visualMetrics.treble) / 3);
      }
      function renderVisualizerFrame() {
        visualTimer = 0;
        if (!state.isPlaying || !state.visualsEnabled) return;
        const now = performance.now();
        if (now - visualLastFrame < 33) {
          visualTimer = setTimeout(renderVisualizerFrame,33);
          return;
        }
        visualLastFrame = now;
        readVisualizerMetrics(now);
        scanInstrumentWindow(now);
        updateInstrumentFx();
        updateScreenShake(now);

        const root = document.documentElement;
        const energy = visualMetrics.energy;
        const hit = visualMetrics.hit;
        const bass = visualMetrics.bass;
        const treble = visualMetrics.treble;

        // Keep the full cover focus transition independent of screen movement.
        const focusProgress = Math.max(0,Math.min(1,(now-visualFocusStartedAt)/8500));
        const artFocus = 1-Math.pow(1-focusProgress,2.15);
        root.style.setProperty('--art-focus',artFocus.toFixed(3));
        root.style.setProperty('--art-blur',`${(18*(1-artFocus)).toFixed(2)}px`);
        root.style.setProperty('--art-opacity',(.48 + artFocus*.49).toFixed(3));
        root.style.setProperty('--glow-blur',`${(38-artFocus*13).toFixed(2)}px`);
        root.style.setProperty('--glow-opacity',(.30 + artFocus*.10).toFixed(3));

        root.style.setProperty('--fx-energy',energy.toFixed(3));
        root.style.setProperty('--fx-bass',bass.toFixed(3));
        root.style.setProperty('--fx-treble',treble.toFixed(3));
        root.style.setProperty('--fx-hit',hit.toFixed(3));
        root.style.setProperty('--dock-glow',(0.12 + energy*.28 + hit*.44).toFixed(3));
        root.style.setProperty('--dock-edge',(0.20 + energy*.22 + hit*.36).toFixed(3));
        root.style.setProperty('--dock-tint',(0.10 + bass*.12 + hit*.22).toFixed(3));
        // Audio features and the screen spring update together at ~30 FPS.
        visualTimer = setTimeout(renderVisualizerFrame,33);
      }
      function startVisualizerLoop() {
        if (!visualTimer && state.isPlaying && state.visualsEnabled) visualTimer = setTimeout(renderVisualizerFrame,0);
      }
      function stopVisualizerEngine(clear = true) {
        if (visualFetchController) { visualFetchController.abort(); visualFetchController = null; }
        stopVisualSource();
        if (visualTimer) clearTimeout(visualTimer);
        visualTimer = 0;
        if (clear) clearVisualizerLayers();
        document.body.removeAttribute('data-fx-style');
        document.documentElement.style.setProperty('--fx-energy','0');
        document.documentElement.style.setProperty('--fx-bass','0');
        document.documentElement.style.setProperty('--fx-treble','0');
        document.documentElement.style.setProperty('--fx-hit','0');
        document.documentElement.style.setProperty('--fx-wash','.0');
        document.documentElement.style.setProperty('--fx-grain','.1');
        document.documentElement.style.setProperty('--fx-scan','.08');
        document.documentElement.style.setProperty('--dock-glow','0');
        document.documentElement.style.setProperty('--dock-edge','.18');
        document.documentElement.style.setProperty('--dock-tint','0');
        resetScreenShake();
        document.documentElement.style.setProperty('--dock-lift','0px');
        document.documentElement.style.setProperty('--dock-scale-x','1');
        document.documentElement.style.setProperty('--dock-scale-y','1');
        document.documentElement.style.setProperty('--control-hop','0px');
        document.documentElement.style.setProperty('--cover-pop','1');
        document.documentElement.style.setProperty('--cover-spin','0deg');
        document.documentElement.style.setProperty('--play-ring','0');
        document.documentElement.style.setProperty('--fx-hue-a','270');
        document.documentElement.style.setProperty('--fx-hue-b','190');
        document.documentElement.style.setProperty('--fx-hue-c','320');
        visualGenres = [];
        visualAudioReady = false;
        visualBuffer = null;
        resetVisualMetrics();
        visualizerBackdropImage.removeAttribute('src');
        visualizerBackdropGlow.removeAttribute('src');
        visualizerBackdrop.classList.remove('has-art');
        document.documentElement.style.setProperty('--art-focus','1');
        setInstrumentStatus('standby');
        if (instrumentReadout) instrumentReadout.innerHTML = '<span class="instrument-status"><i></i> INSTRUMENT AI STANDBY</span>';
      }
      $('visualizerToggle').addEventListener('click', () => {
        state.visualsEnabled = !state.visualsEnabled;
        const button = $('visualizerToggle');
        button.setAttribute('aria-pressed',String(state.visualsEnabled));
        button.classList.toggle('active',state.visualsEnabled);
        button.innerHTML = `<span aria-hidden="true">✦</span> Visuals ${state.visualsEnabled?'on':'off'}`;
        if (!state.visualsEnabled) { visualToken++; stopVisualizerEngine(true); }
        else if (state.isPlaying && state.currentTrack) {
          beginVisualizer(state.currentTrack,audio.currentTime || 0);
          startVisualizerLoop();
        }
      });
            

      function loadFavorites() {
        try {
          const saved = JSON.parse(localStorage.getItem('glasswave-favorites') || '[]');
          if (!Array.isArray(saved)) return [];
          return saved.filter(track => track && track.id != null && ['apple','deezer'].includes(track.source))
            .slice(0,100).map(track => ({
              id:String(track.id).slice(0,80), source:track.source,
              title:String(track.title || 'Untitled').slice(0,240),
              artist:String(track.artist || 'Unknown artist').slice(0,200),
              album:String(track.album || 'Single').slice(0,240),
              cover:safeHttpsUrl(track.cover || ''),
              preview:safeHttpsUrl(track.preview || ''),
              link:safeHttpsUrl(track.link || '',track.source === 'apple' ? 'https://music.apple.com/' : 'https://www.deezer.com/'),
              duration:Math.max(0,Math.min(86400,Number(track.duration)||0)),
              genre:String(track.genre || '').slice(0,100),
              genres:Array.isArray(track.genres) ? track.genres.slice(0,8).map(x=>String(x).slice(0,80)) : [],
              albumId:track.albumId == null ? null : String(track.albumId).slice(0,80),
              ...(Number.isFinite(Number(track.similarityScore)) ? {similarityScore:Math.max(0,Math.min(100,Number(track.similarityScore)))} : {}),
              ...(Array.isArray(track.matchReasons) ? {matchReasons:track.matchReasons.slice(0,4).map(x=>String(x).slice(0,80))} : {})
            }));
        } catch (_) { return []; }
      }
      function saveFavorites() {
        try { localStorage.setItem('glasswave-favorites', JSON.stringify(state.favorites.slice(0,100))); }
        catch (_) { showToast('Favorites could not be saved in this browser.'); }
        $('favoriteCount').textContent = String(state.favorites.length);
      }
      function escapeHTML(value) {
        return String(value ?? '').replace(/[&<>"']/g, ch => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[ch]));
      }
      function trackKey(track) { return `${track.source}:${track.id}`; }
      function isFavorite(track) { return state.favorites.some(saved => trackKey(saved) === trackKey(track)); }
      function formatTime(seconds) {
        const safe = Math.max(0, Math.floor(Number(seconds) || 0));
        return `${Math.floor(safe / 60)}:${String(safe % 60).padStart(2, '0')}`;
      }
      function showToast(message) {
        const toast = $('toast'); toast.textContent = message; toast.classList.add('show');
        clearTimeout(state.toastTimer);
        state.toastTimer = setTimeout(() => toast.classList.remove('show'), 3400);
      }
      function safeHttpsUrl(value, fallback='') {
        if (typeof value !== 'string' || !value.trim()) return fallback;
        try {
          const url = new URL(value.trim());
          if (url.protocol === 'http:') url.protocol = 'https:';
          return url.protocol === 'https:' ? url.href : fallback;
        } catch (_) { return fallback; }
      }
      async function fetchBodyWithTimeout(url, options={}, timeoutMs=14000, bodyType='json', requestLabel='Request') {
        const controller = new AbortController();
        const upstream = options.signal;
        let timedOut = false;
        if (upstream?.aborted) throw new DOMException('Request cancelled', 'AbortError');
        const abortFromUpstream = () => controller.abort();
        upstream?.addEventListener('abort', abortFromUpstream, {once:true});
        const timeout = setTimeout(() => { timedOut = true; controller.abort(); }, timeoutMs);
        try {
          const response = await fetch(url, {...options, signal:controller.signal});
          if (!response.ok) throw new Error(`${requestLabel} returned ${response.status}`);
          const reader = bodyType === 'arrayBuffer' ? 'arrayBuffer' : 'json';
          return await response[reader]();
        } catch (error) {
          if (timedOut && !upstream?.aborted) throw new Error(`${requestLabel} timed out. Check your connection and try again.`);
          if (upstream?.aborted) throw new DOMException('Request cancelled', 'AbortError');
          throw error;
        } finally {
          clearTimeout(timeout);
          upstream?.removeEventListener('abort', abortFromUpstream);
        }
      }
      function beginRequest() {
        if (state.requestController) state.requestController.abort();
        const controller = new AbortController();
        state.requestController = controller;
        return {controller, token:++state.searchToken};
      }
      function isCurrentRequest(token, controller) {
        return token === state.searchToken && !controller.signal.aborted;
      }
      function finishRequest(controller) {
        if (state.requestController === controller) state.requestController = null;
      }
      function rememberCache(map, key, value, maxEntries=48) {
        if (map.has(key)) map.delete(key);
        map.set(key, value);
        while (map.size > maxEntries) map.delete(map.keys().next().value);
      }
      function setLoading(message='Searching catalogs…', detail='') {
        $('trackGrid').setAttribute('aria-busy','true');
        $('trackGrid').setAttribute('aria-label','Music search results loading');
        $('trackGrid').innerHTML = `<div class="loading-state"><div><div class="loader" style="margin:0 auto 12px"></div><strong>${escapeHTML(message)}</strong><span>${escapeHTML(detail)}</span></div></div>`;
        $('resultCount').textContent = 'Working…';
      }
      function normalizeApple(item) {
        const artwork = safeHttpsUrl(item.artworkUrl100 || '');
        const upgradedArtwork = artwork.replace(/100x100bb\.(jpg|png)/i, '600x600bb.$1');
        return {
          id: String(item.trackId), source: 'apple', title: item.trackName || 'Untitled',
          artist: item.artistName || 'Unknown artist', album: item.collectionName || 'Single',
          cover: safeHttpsUrl(upgradedArtwork || artwork),
          preview: safeHttpsUrl(item.previewUrl || ''),
          link: safeHttpsUrl(item.trackViewUrl || item.collectionViewUrl || '', 'https://music.apple.com/'),
          duration: Number(item.trackTimeMillis || 0) / 1000,
          genre: item.primaryGenreName || '', genres: (Array.isArray(item.genres) ? item.genres : [item.primaryGenreName]).filter(Boolean), albumId: item.collectionId || null
        };
      }
      function normalizeDeezer(item) {
        return {
          id: String(item.id), source: 'deezer', title: item.title || 'Untitled',
          artist: item.artist?.name || 'Unknown artist', album: item.album?.title || 'Single',
          cover: safeHttpsUrl(item.album?.cover_xl || item.album?.cover_big || item.album?.cover_medium || ''),
          preview: safeHttpsUrl(item.preview || ''),
          link: safeHttpsUrl(item.link || '', 'https://www.deezer.com/'),
          duration: Number(item.duration || 0), genre: '', genres: [], albumId: item.album?.id || null
        };
      }
      async function searchApple(query, limit=18, signal, attribute='') {
        const safeLimit = Math.max(1,Math.min(200,Number(limit)||18));
        const params={term:query,entity:'song',limit:String(safeLimit),country:'us'};
        if (attribute) params.attribute=attribute;
        const url = `${APPLE_ENDPOINT}?${new URLSearchParams(params)}`;
        const data = await fetchBodyWithTimeout(url, {signal,credentials:'omit'}, 14000, 'json', 'Apple search');
        return (data.results || []).filter(item => item.trackId).map(normalizeApple);
      }
      async function deezerRequest(path, signal) {
        const data = await fetchBodyWithTimeout(`${DEEZER_PROXY}${path}`, {credentials:'omit',signal,cache:'no-store'}, 14000, 'json', 'Deezer request');
        if (data.error) throw new Error(data.error.message || 'Deezer returned an API error');
        return data;
      }
      async function searchDeezer(query, limit=18, signal) {
        const safeLimit = Math.max(1,Math.min(100,Number(limit)||18));
        const data = await deezerRequest(`/search?${new URLSearchParams({q:query,limit:String(safeLimit)})}`,signal);
        return (data.data || []).map(normalizeDeezer);
      }
      async function getDeezerAlbumGenres(albumId, signal) {
        if (!albumId) return [];
        const key=String(albumId);
        if (deezerAlbumCache.has(key)) return deezerAlbumCache.get(key);
        try {
          const album = await deezerRequest(`/album/${encodeURIComponent(key)}`, signal);
          const genres = (album.genres?.data || []).map(item => item?.name).filter(Boolean);
          if (!genres.length && album.genre?.name) genres.push(album.genre.name);
          const unique=[...new Set(genres)];
          // Only cache completed metadata; never leave an aborted request in the cache.
          rememberCache(deezerAlbumCache,key,unique,80);
          return unique;
        } catch (error) {
          if (signal?.aborted) throw error;
          return [];
        }
      }
      async function getTrackGenre(track, signal) {
        if (track.genre) return track.genre;
        if (Array.isArray(track.genres) && track.genres.length) {
          track.genre = track.genres[0];
          return track.genre;
        }
        if (track.source === 'deezer') {
          track.genres = await getDeezerAlbumGenres(track.albumId, signal);
          track.genre = track.genres[0] || '';
        }
        return track.genre || '';
      }
      function genreKey(value) {
        const s = String(value || '').normalize('NFD').replace(/[\u0300-\u036f]/g,'').toLowerCase();
        const compact = s.replace(/[^a-z0-9]+/g,'');
        const aliases = {
          'rnb':'randsoul','rb':'randsoul','randsoul':'randsoul',
          'hiphoprap':'hiphop','raphiphop':'hiphop','hiphop':'hiphop',
          'electronica':'electronic','dance':'danceelectronic'
        };
        return aliases[compact] || compact;
      }
      function normalizeIdentityText(value) {
        return String(value || '').normalize('NFKD').replace(/[\u0300-\u036f]/g,'')
          .toLowerCase().replace(/&/g,' and ')
          .replace(/\b(?:feat|featuring|ft)\b\.?\s+.*$/,' ')
          .replace(/[^a-z0-9]+/g,' ').trim().replace(/\s+/g,' ');
      }
      function editSimilarity(a,b) {
        if (a===b) return 1;
        if (!a || !b) return 0;
        const left=[...a], right=[...b];
        if (Math.max(left.length,right.length)>96) return 0;
        let previous=Array.from({length:right.length+1},(_,i)=>i);
        for (let i=1;i<=left.length;i++) {
          const current=[i];
          for (let j=1;j<=right.length;j++) {
            const cost=left[i-1]===right[j-1]?0:1;
            current[j]=Math.min(current[j-1]+1,previous[j]+1,previous[j-1]+cost);
          }
          previous=current;
        }
        return clamp01(1-previous[right.length]/Math.max(left.length,right.length));
      }
      function tokenIdentitySimilarity(query, candidate) {
        const q=normalizeIdentityText(query).split(' ').filter(Boolean);
        const c=normalizeIdentityText(candidate).split(' ').filter(Boolean);
        if (!q.length || !c.length) return 0;
        if (q.join(' ') === c.join(' ')) return 1;
        const available=[...c];
        let matched=0;
        for (const token of q) {
          let best=-1,bestScore=0;
          for (let i=0;i<available.length;i++) {
            const other=available[i];
            const score=editSimilarity(token,other);
            if (score>bestScore) { bestScore=score; best=i; }
          }
          const threshold=token.length<=3?1:.76;
          if (best>=0 && bestScore>=threshold) { matched+=bestScore; available.splice(best,1); }
        }
        const coverage=matched/q.length;
        const precision=matched/c.length;
        const f1=(coverage+precision)>0?2*coverage*precision/(coverage+precision):0;
        return clamp01(.68*f1+.32*coverage);
      }
      function artistIdentitySimilarity(query, candidate) {
        const parts=String(candidate||'').split(/\s+(?:feat(?:uring)?\.?|ft\.?)\s+|\s*&\s*|\s*,\s*/i).filter(Boolean);
        return Math.max(tokenIdentitySimilarity(query,candidate),...parts.map(part=>tokenIdentitySimilarity(query,part)),0);
      }
      function getIdentityMatch(track, songTitle, artistName) {
        const titleScore=tokenIdentitySimilarity(songTitle,track.title);
        const artistScore=artistIdentitySimilarity(artistName,track.artist);
        const queryTitle=normalizeIdentityText(songTitle);
        const candidateTitle=normalizeIdentityText(track.title);
        const versionTags=['live','acoustic','remix','instrumental','karaoke','demo','sped up','slowed','nightcore','radio edit','extended mix','cover version'];
        let versionPenalty=0;
        for (const tag of versionTags) {
          const hasTag=(` ${candidateTitle} `).includes(` ${tag} `), queryHasTag=(` ${queryTitle} `).includes(` ${tag} `);
          if (hasTag&&!queryHasTag) versionPenalty=Math.max(versionPenalty,(tag==='live'||tag==='remix'||tag==='acoustic')?.12:.07);
        }
        // Reference identity is determined only by the entered title and artist.
        // Preview availability must never make a weaker remix or release win.
        const score=Math.round(clamp01(.64*titleScore+.36*artistScore-versionPenalty)*100);
        return {score,titleScore,artistScore,versionPenalty};
      }
      function isSameReferenceRecording(candidate, seed) {
        // Metadata is used only to keep the selected recording (or another provider's
        // copy of that same recording) out of the recommendation list. It is never
        // used as a similarity feature or ranking signal.
        const sameTitle=normalizeIdentityText(candidate.title)===normalizeIdentityText(seed.title);
        const sameArtist=normalizeIdentityText(candidate.artist)===normalizeIdentityText(seed.artist);
        const similarDuration=!candidate.duration||!seed.duration||Math.abs(candidate.duration-seed.duration)<=8;
        return sameTitle&&sameArtist&&similarDuration;
      }
      function collapseReferenceDuplicates(items) {
        const unique=[];
        for (const track of items) {
          const title=normalizeIdentityText(track.title), artist=normalizeIdentityText(track.artist);
          const duplicate=unique.find(saved=>normalizeIdentityText(saved.title)===title && normalizeIdentityText(saved.artist)===artist &&
            (!saved.duration || !track.duration || Math.abs(saved.duration-track.duration)<=5));
          if (!duplicate) unique.push(track);
          else if ((!!track.preview&&!duplicate.preview) ||
            (!!track.preview===!!duplicate.preview && track.referenceMatchScore>duplicate.referenceMatchScore)) {
            // For cross-catalog duplicates, preserve a playable copy when one exists.
            unique[unique.indexOf(duplicate)]=track;
          }
        }
        return unique;
      }
      function setReferencePicker(tracks, songTitle, artistName) {
        state.referencePicker=true;
        state.referenceTrack=null;
        state.referenceConfidence=0;
        state.tracks=tracks;
        $('sectionTitle').textContent='Confirm the reference recording';
        $('resultsTitle').textContent='Glasswave’s best guesses';
        $('sectionSubtitle').textContent=`Your entry: “${songTitle}” by ${artistName}. Choose the correct version if the automatic guess is uncertain. Only the selected preview’s audio is used for similarity.`;
        $('resultCount').textContent=`${tracks.length} possible recordings`;
        renderTracks();
        $('trackGrid').focus?.({preventScroll:true});
      }
      async function search(songTitle, artistName) {
        const cleanSong=String(songTitle||'').trim().slice(0,160);
        const cleanArtist=String(artistName||'').trim().slice(0,160);
        if (!cleanSong) { showToast('Enter the song title first.'); $('searchSongInput').focus(); return; }
        if (!cleanArtist) { showToast('Enter the artist name first.'); $('searchArtistInput').focus(); return; }
        state.searchSong=cleanSong;
        state.searchArtist=cleanArtist;
        state.view='discover'; state.similarSeed=null; state.referenceTrack=null; state.referencePicker=false;
        document.querySelectorAll('[data-view]').forEach(item=>{
          item.classList.toggle('active',item.dataset.view==='discover');
          if (item.dataset.view==='discover') item.setAttribute('aria-current','page'); else item.removeAttribute('aria-current');
        });
        const {controller,token}=beginRequest();
        const signal=controller.signal;
        setLoading('Identifying your reference track…',`Looking for “${cleanSong}” by ${cleanArtist} in ${state.provider==='all'?'Apple and Deezer':state.provider==='apple'?'Apple':'Deezer'}.`);
        $('sectionTitle').textContent='Identifying reference recording';
        $('sectionSubtitle').textContent='Song and artist are used only to identify the recording. They are not used to rank similar songs.';
        $('resultsTitle').textContent='Finding the right recording';
        const jobs=[];
        // Apple supports a songTerm attribute, which searches the title field rather than
        // relying on a free-text title+artist match. Artist matching is resolved locally.
        if (state.provider==='all'||state.provider==='apple') jobs.push(searchApple(cleanSong,80,signal,'songTerm').then(data=>({source:'apple',data})).catch(error=>({source:'apple',error})));
        if (state.provider==='all'||state.provider==='deezer') jobs.push(searchDeezer(`${cleanArtist} ${cleanSong}`,60,signal).then(data=>({source:'deezer',data})).catch(error=>({source:'deezer',error})));
        try {
          const responses=await Promise.all(jobs);
          if (!isCurrentRequest(token,controller)) return;
          const successful=responses.filter(item=>item.data);
          const errors=responses.filter(item=>item.error && item.error.name!=='AbortError');
          // Resolve identity before checking whether a provider offers a preview.
          // Otherwise a wrong but playable version could outrank the exact recording.
          const rawCandidates=successful.flatMap(item=>item.data)
            .filter(track=>track.id && track.title && track.artist && track.title!=='Untitled' && track.artist!=='Unknown artist');
          const ranked=rawCandidates.map(track=>({...track,referenceMatch:getIdentityMatch(track,cleanSong,cleanArtist)}))
            .filter(track=>track.referenceMatch.titleScore>=.38 && track.referenceMatch.artistScore>=.35)
            .sort((a,b)=>b.referenceMatch.score-a.referenceMatch.score)
            .map(track=>({...track,referenceMatchScore:track.referenceMatch.score}));
          const candidates=collapseReferenceDuplicates(ranked).slice(0,8);
          finishRequest(controller);
          if (!successful.length) {
            $('trackGrid').setAttribute('aria-busy','false');
            const message=errors.map(item=>`${item.source==='apple'?'Apple':'Deezer'}: ${item.error.message}`).join(' · ');
            $('trackGrid').innerHTML=`<div class="error-state"><div><strong>Could not search the catalogs</strong><span>${escapeHTML(message||'Check your connection and try again.')}</span></div></div>`;
            $('resultCount').textContent='Search unavailable'; return;
          }
          if (!candidates.length) {
            $('trackGrid').setAttribute('aria-busy','false');
            $('trackGrid').innerHTML=`<div class="empty-state"><div><strong>No confident reference found.</strong><span>Check the spelling of the song and artist, switch catalogs, or try the original release title. Only recordings with a usable preview can be analyzed.</span></div></div>`;
            $('resultCount').textContent='No reference match';
            if (errors.length) showToast(`${errors.length} catalog source${errors.length===1?'':'s'} could not be reached.`);
            return;
          }
          const best=candidates[0];
          const runnerUp=candidates[1];
          const margin=runnerUp ? best.referenceMatchScore-runnerUp.referenceMatchScore : 100;
          const confident=!!best.preview && best.referenceMatchScore>=86 && best.referenceMatch.titleScore>=.82 && best.referenceMatch.artistScore>=.78 && margin>=4;
          if (confident) {
            state.referenceConfidence=best.referenceMatchScore;
            state.referenceTrack=best;
            state.referencePicker=false;
            showToast(`Reference locked: ${best.title} — ${best.artist}. Comparing the preview audio now.`);
            await findSimilar(best,{referenceConfidence:best.referenceMatchScore});
            return;
          }
          setReferencePicker(candidates.slice(0,6),cleanSong,cleanArtist);
          if (!best.preview) showToast('The closest recording was identified, but this catalog has no preview for it. Choose another available version or switch sources.');
          else if (errors.length) showToast(`${errors.map(item=>item.source==='apple'?'Apple':'Deezer').join(' and ')} could not be reached; showing available guesses.`);
        } catch (error) {
          if (!isCurrentRequest(token,controller)) return;
          finishRequest(controller);
          $('trackGrid').setAttribute('aria-busy','false');
          $('trackGrid').innerHTML=`<div class="error-state"><div><strong>Reference search failed</strong><span>${escapeHTML(error.message||'Check your connection and try again.')}</span></div></div>`;
          $('resultCount').textContent='Search failed';
        }
      }

      // Decode each public 30-second preview in-browser; no audio is uploaded to a server.
      async function analyzePreview(track, signal) {
        const url = safeHttpsUrl(track?.preview || '');
        if (!url) throw new Error('No preview is available for audio analysis.');
        // Fetch and analyze in memory only. No preview bytes or reusable preview
        // fingerprint are persisted in app storage or an application cache.
        const bytes = await fetchBodyWithTimeout(url, {
          mode:'cors', credentials:'omit', cache:'no-store', signal
        }, 18000, 'arrayBuffer', 'Preview audio');
        if (signal?.aborted) throw new DOMException('Audio analysis cancelled','AbortError');
        const AudioContextClass = window.AudioContext || window.webkitAudioContext;
        if (!AudioContextClass) throw new Error('This browser does not support local audio analysis.');
        const context = new AudioContextClass();
        try {
          const buffer = await context.decodeAudioData(bytes.slice(0));
          if (signal?.aborted) throw new DOMException('Audio analysis cancelled','AbortError');
          return extractArrangementFeatures(buffer);
        } finally {
          try { await context.close(); } catch (_) {}
        }
      }
      function fft(real, imag) {
        const n = real.length;
        for (let i=1, j=0; i<n; i++) {
          let bit=n>>1;
          for (; j & bit; bit>>=1) j ^= bit;
          j ^= bit;
          if (i<j) { [real[i],real[j]]=[real[j],real[i]]; [imag[i],imag[j]]=[imag[j],imag[i]]; }
        }
        for (let len=2; len<=n; len<<=1) {
          const angle=-2*Math.PI/len, wr0=Math.cos(angle), wi0=Math.sin(angle);
          for (let i=0; i<n; i+=len) {
            let wr=1, wi=0;
            for (let j=0; j<len/2; j++) {
              const u=i+j, v=u+len/2;
              const tr=wr*real[v]-wi*imag[v], ti=wr*imag[v]+wi*real[v];
              real[v]=real[u]-tr; imag[v]=imag[u]-ti; real[u]+=tr; imag[u]+=ti;
              const nextWr=wr*wr0-wi*wi0; wi=wr*wi0+wi*wr0; wr=nextWr;
            }
          }
        }
      }
      function average(values) { return values.length ? values.reduce((a,b)=>a+b,0)/values.length : 0; }
      function percentile(values, p) {
        if (!values.length) return 0;
        const sorted=[...values].sort((a,b)=>a-b);
        return sorted[Math.min(sorted.length-1,Math.floor((sorted.length-1)*p))];
      }
      function extractArrangementFeatures(buffer) {
        // Audio-only fingerprint. Track title, artist, album, artwork and popularity
        // are deliberately not passed into this function or the comparison stage.
        // The fingerprint is loudness-normalized and describes spectrum, pulse,
        // pitch-class balance and how those features evolve through the preview.
        const sourceRate=buffer.sampleRate;
        const factor=Math.max(1,Math.floor(sourceRate/22050));
        const length=Math.floor(buffer.length/factor), mono=new Float32Array(length);
        for(let c=0;c<buffer.numberOfChannels;c++){
          const channel=buffer.getChannelData(c);
          for(let i=0,j=0;i<length;i++,j+=factor) mono[i]+=channel[j]/buffer.numberOfChannels;
        }
        const sampleRate=sourceRate/factor, size=2048, hop=512, bins=size/2;
        const window=new Float32Array(size);
        for(let i=0;i<size;i++) window[i]=.5-.5*Math.cos(2*Math.PI*i/(size-1));
        const hzToMel=hz=>2595*Math.log10(1+hz/700);
        const melToHz=mel=>700*(Math.pow(10,mel/2595)-1);
        const melCount=32, lowMel=hzToMel(45), highMel=hzToMel(Math.min(11000,sampleRate/2));
        const melPoints=Array.from({length:melCount+2},(_,i)=>melToHz(lowMel+(highMel-lowMel)*i/(melCount+1)));
        const melFilters=Array.from({length:melCount},(_,m)=>{
          const left=melPoints[m],center=melPoints[m+1],right=melPoints[m+2],weights=[];
          for(let k=1;k<bins;k++){
            const hz=k*sampleRate/size;
            const w=hz<center?(hz-left)/(center-left):(right-hz)/(right-center);
            if(w>0) weights.push([k,w]);
          }
          return weights;
        });
        const bandRanges=[[35,90],[90,180],[180,350],[350,800],[800,1800],[1800,4000],[4000,10000]];
        const previous=new Float64Array(bins), frames=[], chromaTotal=new Array(12).fill(0), onset=[];
        let previousRms=0;
        for(let offset=0;offset+size<mono.length;offset+=hop){
          const re=new Float64Array(size),im=new Float64Array(size);
          let square=0;
          for(let i=0;i<size;i++){const v=mono[offset+i];re[i]=v*window[i];square+=v*v;}
          fft(re,im);
          const powers=new Float64Array(bins),bands=new Array(bandRanges.length).fill(0),chroma=new Array(12).fill(0);
          let totalMagnitude=0,weightedFrequency=0,flux=0;
          for(let k=1;k<bins;k++){
            const mag=Math.hypot(re[k],im[k]),power=mag*mag,hz=k*sampleRate/size;
            powers[k]=power;totalMagnitude+=mag;weightedFrequency+=hz*mag;
            flux+=Math.max(0,mag-previous[k]);previous[k]=mag;
            for(let b=0;b<bandRanges.length;b++) if(hz>=bandRanges[b][0]&&hz<bandRanges[b][1]) bands[b]+=power;
            if(hz>=65&&hz<=2200){
              const midi=69+12*Math.log2(hz/440),pc=((Math.round(midi)%12)+12)%12;
              chroma[pc]+=power;
            }
          }
          const mel=melFilters.map(filter=>{
            let energy=0;for(const [k,w] of filter)energy+=powers[k]*w;
            return energy;
          });
          const melSum=mel.reduce((a,b)=>a+b,0)||1;
          const melShape=mel.map(v=>v/melSum);
          const bandSum=bands.reduce((a,b)=>a+b,0)||1;
          const bandShape=bands.map(v=>v/bandSum);
          const chromaSum=chroma.reduce((a,b)=>a+b,0)||1;
          const frameChroma=chroma.map(value=>value/chromaSum);
          for(let i=0;i<12;i++) chromaTotal[i]+=chroma[i];
          const rms=Math.sqrt(square/size);
          const centroid=totalMagnitude?weightedFrequency/totalMagnitude/(sampleRate/2):0;
          // Blend spectral flux with positive energy rise; this is more stable for
          // percussion-led music than relying on spectral changes alone.
          const rmsRise=previousRms?Math.max(0,rms-previousRms)/(previousRms+1e-4):0;
          previousRms=rms;
          const spectralRise=Math.min(2,flux/(totalMagnitude+1e-9));
          const frameOnset=.72*spectralRise+.28*Math.min(2,rmsRise);
          onset.push(frameOnset);
          frames.push({rms,centroid,onset:frameOnset,mel:melShape,bands:bandShape,chroma:frameChroma});
        }
        if(frames.length<35) throw new Error('The preview was too short to fingerprint.');
        const meanVector=matrix=>Array.from({length:matrix[0].length},(_,j)=>average(matrix.map(row=>row[j])));
        const stdVector=matrix=>Array.from({length:matrix[0].length},(_,j)=>{
          const mean=average(matrix.map(row=>row[j]));
          return Math.sqrt(average(matrix.map(row=>(row[j]-mean)**2)));
        });
        const melProfile=meanVector(frames.map(f=>f.mel));
        const melVariation=stdVector(frames.map(f=>f.mel));
        const bandProfile=meanVector(frames.map(f=>f.bands));
        const meanOnset=average(onset),rmsValues=frames.map(f=>f.rms),rmsMedian=percentile(rmsValues,.5);
        const hopSeconds=hop/sampleRate;
        let bestLag=0,bestCorr=0;
        const rhythmProfile=[];
        for(let bpm=60;bpm<=180;bpm+=2){
          const lag=Math.max(2,Math.round(60/(bpm*hopSeconds)));
          let corr=0,left=0,right=0;
          for(let i=0;i<onset.length-lag;i++){
            const a=onset[i]-meanOnset,b=onset[i+lag]-meanOnset;
            corr+=a*b;left+=a*a;right+=b*b;
          }
          const normalized=(left&&right)?corr/Math.sqrt(left*right):0;
          rhythmProfile.push(Math.max(0,normalized));
          if(normalized>bestCorr){bestCorr=normalized;bestLag=lag;}
        }
        let tempo=bestLag?60/(bestLag*hopSeconds):0;
        while(tempo>180) tempo/=2;
        while(tempo>0&&tempo<60) tempo*=2;
        const rhythmSum=rhythmProfile.reduce((a,b)=>a+b,0)||1;
        const normalizedRhythm=rhythmProfile.map(v=>v/rhythmSum);
        const beatPattern=new Array(16).fill(0);
        if(bestLag){
          for(let i=0;i<onset.length;i++){
            const phase=Math.min(15,Math.floor((i%bestLag)/bestLag*16));
            beatPattern[phase]+=Math.max(0,onset[i]-meanOnset);
          }
        }
        const beatSum=beatPattern.reduce((a,b)=>a+b,0)||1;
        const beatNorm=beatPattern.map(v=>v/beatSum);
        const chromaSum=chromaTotal.reduce((a,b)=>a+b,0)||1;
        const chroma=chromaTotal.map(v=>v/chromaSum);
        const segmentVectors=[];
        const segmentCount=12;
        const onsetScale=meanOnset||1e-6;
        for(let segment=0;segment<segmentCount;segment++){
          const a=Math.floor(frames.length*segment/segmentCount),b=Math.floor(frames.length*(segment+1)/segmentCount);
          const part=frames.slice(a,b);
          const groupedMel=new Array(8).fill(0),groupedChroma=new Array(12).fill(0);
          for(const frame of part){
            for(let j=0;j<melCount;j++) groupedMel[Math.min(7,Math.floor(j*8/melCount))]+=frame.mel[j]/Math.max(1,part.length);
            for(let j=0;j<12;j++) groupedChroma[j]+=frame.chroma[j]/Math.max(1,part.length);
          }
          const melTotal=groupedMel.reduce((x,y)=>x+y,0)||1;
          const segmentChromaTotal=groupedChroma.reduce((x,y)=>x+y,0)||1;
          segmentVectors.push({
            mel:groupedMel.map(v=>v/melTotal),
            chroma:groupedChroma.map(v=>v/segmentChromaTotal),
            onset:average(part.map(f=>f.onset))/onsetScale,
            rms:rmsMedian?average(part.map(f=>f.rms))/rmsMedian:1,
            centroid:average(part.map(f=>f.centroid))
          });
        }
        const meanCentroid=average(frames.map(f=>f.centroid));
        const onsetDensity=onset.filter(v=>v>meanOnset*1.45).length/onset.length;
        return {
          tempo,pulse:Math.max(0,bestCorr),rhythmProfile:normalizedRhythm,beatPattern:beatNorm,
          melProfile,melVariation,bandProfile,chroma,segmentVectors,
          centroid:meanCentroid,onsetDensity,
          dynamics:rmsMedian?(percentile(rmsValues,.9)-percentile(rmsValues,.1))/rmsMedian:0
        };
      }
      function clamp01(value){return Math.max(0,Math.min(1,value));}
      function distributionSimilarity(a,b){
        if(!a?.length||a.length!==b?.length)return 0;
        const sumA=a.reduce((total,value)=>total+Math.max(0,value),0);
        const sumB=b.reduce((total,value)=>total+Math.max(0,value),0);
        // Empty feature vectors contain no evidence: neutral if both are empty,
        // and a mismatch if only one side has a measurable signal.
        if(sumA<1e-9&&sumB<1e-9)return .5;
        if(sumA<1e-9||sumB<1e-9)return 0;
        const aa=a.map(value=>Math.max(0,value)/sumA);
        const bb=b.map(value=>Math.max(0,value)/sumB);
        return clamp01(1-.5*aa.reduce((sum,v,i)=>sum+Math.abs(v-bb[i]),0));
      }
      function relativeSimilarity(a,b,tolerance){
        const rawA=Math.abs(Number(a)||0),rawB=Math.abs(Number(b)||0);
        // Two absent measurements are unknown, not evidence of a perfect match.
        if(rawA<1e-6&&rawB<1e-6)return .5;
        if(rawA<1e-6||rawB<1e-6)return 0;
        return clamp01(1-Math.abs(Math.log(rawA/rawB))/Math.log(1+tolerance));
      }
      function chromaSimilarity(a,b){
        if(!a?.length||a.length!==12||b?.length!==12)return 0;
        let best=0;
        // Compare interval shape while allowing the same musical palette in another key.
        for(let shift=0;shift<12;shift++){
          const rotated=b.map((_,i)=>b[(i+shift)%12]);
          best=Math.max(best,distributionSimilarity(a,rotated));
        }
        return best;
      }
      function sequenceSimilarity(a,b){
        if(!a?.length||!b?.length)return 0;
        const n=a.length,m=b.length,band=3;
        const cost=Array.from({length:n+1},()=>new Array(m+1).fill(Infinity));
        const steps=Array.from({length:n+1},()=>new Array(m+1).fill(0));
        cost[0][0]=0;
        for(let i=1;i<=n;i++){
          const minJ=Math.max(1,i-band),maxJ=Math.min(m,i+band);
          for(let j=minJ;j<=maxJ;j++){
            const x=a[i-1],y=b[j-1];
            const melDistance=1-distributionSimilarity(x.mel,y.mel);
            const onsetDistance=clamp01(Math.abs(Math.log((x.onset+.25)/(y.onset+.25)))/Math.log(4));
            const rmsDistance=clamp01(Math.abs(Math.log((x.rms+.25)/(y.rms+.25)))/Math.log(3));
            const centroidDistance=clamp01(Math.abs(x.centroid-y.centroid)*2.4);
            const harmonicDistance=1-chromaSimilarity(x.chroma,y.chroma);
            const local=.49*melDistance+.14*harmonicDistance+.15*onsetDistance+.12*rmsDistance+.10*centroidDistance;
            const options=[
              {v:cost[i-1][j-1],s:steps[i-1][j-1],p:0},
              {v:cost[i-1][j],s:steps[i-1][j],p:.025},
              {v:cost[i][j-1],s:steps[i][j-1],p:.025}
            ].filter(o=>Number.isFinite(o.v));
            if(!options.length)continue;
            options.sort((u,v)=>(u.v+u.p)-(v.v+v.p));
            const chosen=options[0];cost[i][j]=chosen.v+local+chosen.p;steps[i][j]=chosen.s+1;
          }
        }
        const count=steps[n][m];
        return count?clamp01(1-(cost[n][m]/count)*1.08):0;
      }
      function compareArrangement(seed,candidate){
        // This function receives audio fingerprints only. It never receives title,
        // artist, album, cover, label, popularity, lyrics or listening-history fields.
        let tempoSimilarity=0;
        const rhythmEvidence=seed.pulse>.02&&candidate.pulse>.02;
        const tempoAvailable=seed.tempo>0&&candidate.tempo>0&&rhythmEvidence;
        if(tempoAvailable){
          const ratios=[candidate.tempo/seed.tempo,(candidate.tempo*2)/seed.tempo,(candidate.tempo/2)/seed.tempo];
          const distance=Math.min(...ratios.map(r=>Math.abs(Math.log2(r))));
          tempoSimilarity=clamp01(1-distance/Math.log2(1.16));
        }
        const melShape=distributionSimilarity(seed.melProfile,candidate.melProfile);
        const melMovement=distributionSimilarity(seed.melVariation,candidate.melVariation);
        const bandShape=distributionSimilarity(seed.bandProfile,candidate.bandProfile);
        const timbre=.55*melShape+.25*bandShape+.20*melMovement;
        const pulseShape=rhythmEvidence?distributionSimilarity(seed.beatPattern,candidate.beatPattern):0;
        const grooveCurve=rhythmEvidence?distributionSimilarity(seed.rhythmProfile,candidate.rhythmProfile):0;
        const pulseStrength=relativeSimilarity(seed.pulse,candidate.pulse,.85);
        const onsetSimilarity=relativeSimilarity(seed.onsetDensity,candidate.onsetDensity,.8);
        const nonTempoRhythm=.27*grooveCurve+.18*pulseShape+.07*pulseStrength+.05*onsetSimilarity;
        // With no reliable pulse, rhythm is unknown rather than automatically
        // matching. Keep a neutral contribution so free-time/ambient music can
        // still rank on timbre, harmony and arrangement movement.
        const rhythm=tempoAvailable ? (.43*tempoSimilarity+nonTempoRhythm) : (rhythmEvidence ? nonTempoRhythm/.57 : .5);
        const tonal=chromaSimilarity(seed.chroma,candidate.chroma);
        const sequence=sequenceSimilarity(seed.segmentVectors,candidate.segmentVectors);
        const dynamics=relativeSimilarity(seed.dynamics,candidate.dynamics,1.2);
        const section=.86*sequence+.14*dynamics;
        const score=Math.round(100*(.38*timbre+.32*rhythm+.12*tonal+.18*section));
        const reasons=[];
        if(tempoSimilarity>=.82)reasons.push('very close tempo');
        if(grooveCurve>=.78&&pulseShape>=.7)reasons.push('similar rhythmic pulse');
        if(timbre>=.78)reasons.push('similar tonal texture');
        if(tonal>=.78)reasons.push('similar harmonic profile');
        if(section>=.76)reasons.push('similar arrangement movement');
        if(sequence>=.78)reasons.push('similar harmonic progression');
        return {score,reasons,timbre,rhythm,tempoSimilarity,tempoAvailable,tonal,section,sequence,dynamics,melShape,grooveCurve};
      }
      async function mapLimit(items, limit, worker) {
        const output=new Array(items.length); let next=0;
        const runners=Array.from({length:Math.min(limit,items.length)},async()=>{
          while (true) { const index=next++; if (index>=items.length) return; try { output[index]=await worker(items[index],index); } catch (_) { output[index]=null; } }
        });
        await Promise.all(runners); return output;
      }
      async function findSimilar(seed, options={}) {
        if (!seed) return;
        state.referencePicker=false;
        state.referenceTrack=seed;
        if (Number.isFinite(options.referenceConfidence)) state.referenceConfidence=options.referenceConfidence;
        const {controller,token} = beginRequest();
        const signal = controller.signal;
        state.view='discover'; state.similarSeed=seed;
        document.querySelectorAll('[data-view]').forEach(item=>{
          item.classList.toggle('active',item.dataset.view==='discover');
          if (item.dataset.view==='discover') item.setAttribute('aria-current','page'); else item.removeAttribute('aria-current');
        });
        $('sectionTitle').textContent='Audio composition matches';
        $('resultsTitle').textContent='Closest audio-profile matches';
        $('sectionSubtitle').textContent=`Reference locked: “${seed.title}” by ${seed.artist}. The title and artist are excluded from candidate ranking; only preview audio is compared.`;
        setLoading('Analyzing the reference audio…','Measuring its 30-second audio fingerprint. Audio stays in this browser.');
        try {
          if (!seed.preview) throw new Error('This recording has no 30-second preview, so its composition cannot be analyzed. Choose another catalog version.');
          const genre=await getTrackGenre(seed,signal);
          if (!isCurrentRequest(token,controller)) return;
          $('sectionSubtitle').textContent=genre
            ? `Reference locked: “${seed.title}” by ${seed.artist}. ${genre} is only a catalog discovery hint; candidate ranking uses audio fingerprints only.`
            : `Reference locked: “${seed.title}” by ${seed.artist}. No genre tag was available, so a broad candidate pool will be compared by audio only.`;
          const seedFeatures=await analyzePreview(seed,signal);
          if (!isCurrentRequest(token,controller)) return;
          const genreHints=[...new Set((Array.isArray(seed.genres)?seed.genres:[]).concat(genre||[]).map(value=>String(value||'').trim()).filter(Boolean))].slice(0,2);
          const candidateQueries=genreHints.length?genreHints:['music'];
          setLoading('Building a candidate pool…',genreHints.length
            ? `Using ${genreHints.join(' + ')} only as catalog search hints. Audio alone determines similarity.`
            : 'No genre tag was provided. Building a broad pool and comparing decoded preview audio only.');
          const jobs=[];
          for (const candidateQuery of candidateQueries) {
            if (state.provider==='all'||state.provider==='apple') jobs.push(searchApple(candidateQuery,160,signal).then(data=>({source:'apple',data,query:candidateQuery})).catch(error=>({source:'apple',error,query:candidateQuery})));
            if (state.provider==='all'||state.provider==='deezer') jobs.push(searchDeezer(candidateQuery,100,signal).then(data=>({source:'deezer',data,query:candidateQuery})).catch(error=>({source:'deezer',error,query:candidateQuery})));
          }
          if (!jobs.length) throw new Error('Select at least one music catalog.');
          const catalogResults=await Promise.all(jobs);
          if (!isCurrentRequest(token,controller)) return;
          const candidates=[];
          for (const result of catalogResults) if (result.data) candidates.push(...result.data);
          const seenPreviews=new Set();
          const filtered=candidates.filter(track=>{
            if(!track.preview||trackKey(track)===trackKey(seed)||isSameReferenceRecording(track,seed))return false;
            const previewKey=track.preview.split('?')[0];
            if(seenPreviews.has(previewKey))return false;
            seenPreviews.add(previewKey);
            return true;
          });
          if (!filtered.length) throw new Error(`No preview candidates were returned for ${genreHints.length?genreHints.join(' / '):'the broad catalog'} search.`);
          // A smaller, even spread through the catalogs keeps the browser responsive.
          const analysisLimit=32;
          const sample=filtered.length<=analysisLimit?filtered:Array.from({length:analysisLimit},(_,i)=>filtered[Math.round(i*(filtered.length-1)/(analysisLimit-1))]);
          setLoading('Comparing musical arrangement…',`Analyzing up to ${sample.length} preview recordings. Unavailable audio is skipped; titles and artists do not contribute to ranking.`);
          let analyzedCount = 0;
          const ranked=await mapLimit(sample,3,async track=>{
            if(signal.aborted) return null;
            const features=await analyzePreview(track,signal);
            if(signal.aborted) return null;
            const match=compareArrangement(seedFeatures,features);
            analyzedCount++;
            if (analyzedCount % 3 === 0 && isCurrentRequest(token,controller)) {
              setLoading('Comparing musical arrangement…',`Decoded ${analyzedCount} of ${sample.length} previews. Failed previews are skipped.`);
            }
            return {...track, similarityScore:match.score, matchReasons:match.reasons, matchBreakdown:match};
          });
          if (!isCurrentRequest(token,controller)) return;
          finishRequest(controller);
          const analyzed=ranked.filter(Boolean);
          const failedCount=ranked.length-analyzed.length;
          state.tracks=analyzed.filter(item=>item.similarityScore>=78&&item.matchBreakdown.timbre>=.70&&item.matchBreakdown.rhythm>=.66&&(!item.matchBreakdown.tempoAvailable||item.matchBreakdown.tempoSimilarity>=.52)&&item.matchBreakdown.section>=.60)
            .sort((a,b)=>b.similarityScore-a.similarityScore).slice(0,8);
          $('resultsTitle').textContent='Closest audio-profile matches';
          $('sectionTitle').textContent='Audio matches for selected preview';
          $('sectionSubtitle').textContent=`Reference locked: “${seed.title}” by ${seed.artist}. ${genreHints.length ? `Catalog hints: ${genreHints.join(' + ')}.` : 'Broad candidate pool.'} Similarity ranking uses decoded audio only—not titles, artists, albums, labels or popularity.`;
          if (!state.tracks.length) {
            $('trackGrid').setAttribute('aria-busy','false');
            $('trackGrid').innerHTML=`<div class="empty-state"><div><strong>No strong audio matches found.</strong><span>${analyzed.length ? 'The analyzed previews did not meet the strict arrangement threshold.' : 'The available previews could not be decoded for comparison.'} Try another reference or music source.</span></div></div>`;
            $('resultCount').textContent=analyzed.length ? 'No strong matches' : 'No previews analyzed';
            if (failedCount) showToast(`${failedCount} preview${failedCount===1?' was':'s were'} unavailable for analysis.`);
            return;
          }
          renderTracks();
          $('resultCount').textContent=`${state.tracks.length} matches · ${analyzed.length} analyzed`;
          if (failedCount) showToast(`${failedCount} preview${failedCount===1?' was':'s were'} skipped because audio analysis was unavailable.`);
          else if (state.tracks.length<5) showToast('Only a few tracks passed the strict audio-similarity checks.');
        } catch (error) {
          if (!isCurrentRequest(token,controller)) return;
          finishRequest(controller);
          state.tracks=[];
          $('trackGrid').setAttribute('aria-busy','false');
          $('trackGrid').innerHTML=`<div class="error-state"><div><div style="font-size:24px">⌁</div><strong>Could not build an arrangement match</strong><span>${escapeHTML(error.message)} Glasswave will not substitute artist similarity or popularity-based picks.</span></div></div>`;
          $('resultCount').textContent='No verified matches';
        }
      }

      function renderTracks() {
        $('trackGrid').setAttribute('aria-busy','false');
        $('trackGrid').setAttribute('aria-label',state.view==='favorites'?'Saved favorite tracks':'Music search results');
        const visible=state.view==='favorites'?state.favorites:state.tracks;
        if (!visible.length) {
          const message=state.view==='favorites'?'Save tracks with the heart button and they will show up here.':'Enter a song title and artist. Glasswave will identify the recording, then compare its composition.';
          $('trackGrid').innerHTML=`<div class="empty-state"><div><div style="font-size:25px;color:#c8b8ff">♫</div><strong>${state.view==='favorites'?'Your favorites live here.':'No tracks to display.'}</strong><span>${message}</span></div></div>`;
          return;
        }
        $('trackGrid').innerHTML=visible.map((track,index)=>{
          const favorite=isFavorite(track);
          const playing=state.currentTrack&&trackKey(state.currentTrack)===trackKey(track)&&state.isPlaying;
          const sourceName=track.source==='apple'?'APPLE':'DEEZER';
          const cover=track.cover
            ? `<img src="${escapeHTML(track.cover)}" alt="Album artwork for ${escapeHTML(track.album)}" loading="lazy" onerror="this.style.display='none';this.nextElementSibling.style.display='grid'"> <div class="cover-fallback" style="display:none">♫</div>`
            : `<div class="cover-fallback">♫</div>`;
          const matchLine=state.referencePicker
            ? `<div class="similarity-line"><span class="match-badge">IDENTITY SCORE ${track.referenceMatchScore ?? 0}/100</span>Title and artist identification only</div>`
            : Number.isFinite(track.similarityScore)
              ? `<div class="similarity-line"><span class="match-badge">AUDIO INDEX ${track.similarityScore}</span>${escapeHTML((track.matchReasons||[]).slice(0,3).join(' · ')||'arrangement profile')}</div>`
              : '';
          const primaryAction=state.referencePicker
            ? (track.preview
              ? `<button class="similar-btn" type="button" data-action="reference">Use this recording as reference</button>`
              : `<button class="similar-btn" type="button" disabled title="No preview is available for audio comparison">No preview available</button>`)
            : (track.preview
              ? `<button class="similar-btn" type="button" data-action="similar">♫ Find similar</button>`
              : `<button class="similar-btn" type="button" disabled title="No preview is available for audio comparison">No preview to compare</button>`);
          return `<article class="track-card" data-key="${escapeHTML(trackKey(track))}" style="--card-index:${index}">
            <div class="cover-wrap">${cover}</div>
            <div class="track-info">
              <div class="track-title" title="${escapeHTML(track.title)}">${escapeHTML(track.title)}</div>
              <div class="track-artist" title="${escapeHTML(track.artist)}">${escapeHTML(track.artist)}</div>
              <div class="track-meta"><span class="source-badge">${sourceName}</span><span class="album-name" title="${escapeHTML(track.album)}">${escapeHTML(track.album)}</span></div>
              ${matchLine}
              ${track.source==='apple' && track.preview
                ? `<div class="apple-promo"><a href="${escapeHTML(track.link)}" target="_blank" rel="noopener noreferrer" aria-label="Open this track in iTunes Store"><img src="https://marketing.services.apple/api/storage/images/64e3de01fe821600071349d4/en-us-large@1x.png" alt="Get it on iTunes Store" loading="lazy"></a><span>Preview provided courtesy of iTunes</span></div>`
                : track.source==='apple'
                  ? `<a class="provider-link" href="${escapeHTML(track.link)}" target="_blank" rel="noopener noreferrer">Open in Apple Music ↗</a>`
                  : `<a class="provider-link" href="${escapeHTML(track.link)}" target="_blank" rel="noopener noreferrer">View on Deezer ↗</a>`}
              ${primaryAction}
            </div>
            <div class="card-actions">
              <button class="icon-btn play" type="button" data-action="play" aria-pressed="${playing}" aria-label="${playing?'Pause preview':track.preview?'Play 30-second preview':'No preview available'}" title="${track.preview?'Play 30-second preview':'No preview available'}" ${track.preview?'':'disabled'}>${playing?'Ⅱ':'▶'}</button>
              <button class="icon-btn heart-btn ${favorite?'saved':''}" type="button" data-action="favorite" aria-pressed="${favorite}" aria-label="${favorite?'Remove from favorites':'Add to favorites'}" title="${favorite?'Remove from favorites':'Add to favorites'}">${favorite?'♥':'♡'}</button>
              <a class="icon-btn" href="${escapeHTML(track.link)}" target="_blank" rel="noopener noreferrer" aria-label="Open in ${sourceName==='APPLE'?'Apple Music':'Deezer'}" title="Open in ${sourceName==='APPLE'?'Apple Music':'Deezer'}" style="text-decoration:none;font-size:12px">↗</a>
            </div>
          </article>`;
        }).join('');
      }
      function findTrackFromElement(element) {
        const card=element.closest('.track-card');
        return card ? state.tracks.find(track=>trackKey(track)===card.dataset.key) || state.favorites.find(track=>trackKey(track)===card.dataset.key) || null : null;
      }
      function setPlayerFocus(enabled) {
        const next = !!enabled;
        if (next === state.playerFocus) return;
        if (next) {
          focusReturnElement = document.activeElement instanceof HTMLElement ? document.activeElement : null;
          state.playerFocus = true;
          $('appShell').inert = true;
          $('appShell').setAttribute('aria-hidden','true');
          document.body.classList.add('player-focus');
          $('showAppBtn').setAttribute('aria-expanded','false');
          $('showAppBtn').setAttribute('aria-label','Show the music app');
          $('showAppBtn').title = 'Show the music app';
          requestAnimationFrame(() => $('mainPlayBtn').focus({preventScroll:true}));
        } else {
          state.playerFocus = false;
          $('appShell').inert = false;
          $('appShell').removeAttribute('aria-hidden');
          document.body.classList.remove('player-focus');
          $('showAppBtn').setAttribute('aria-expanded','true');
          $('showAppBtn').setAttribute('aria-label','Show the music app');
          $('showAppBtn').title = 'Show the music app';
          requestAnimationFrame(() => {
            if (focusReturnElement?.isConnected && !focusReturnElement.closest('[inert]')) focusReturnElement.focus({preventScroll:true});
            else $('searchSongInput').focus({preventScroll:true});
            focusReturnElement = null;
          });
        }
      }
      function updatePlayerUI() {
        const track=state.currentTrack;
        $('mainPlayBtn').textContent=state.isPlaying?'Ⅱ':'▶';
        $('mainPlayBtn').setAttribute('aria-label',state.isPlaying?'Pause preview':'Play preview');
        $('mainPlayBtn').setAttribute('aria-pressed',String(state.isPlaying));
        const position=Math.min(audio.currentTime||0,PREVIEW_SECONDS);
        $('currentTime').textContent=formatTime(position);
        $('progress').value=position;
        $('progress').disabled=!track || !track.preview;
        $('progress').setAttribute('aria-valuetext',`${formatTime(position)} of 0:30`);
        if (!track) { $('nowProviderBadge').replaceChildren(); return; }
        $('nowTitle').textContent=track.title;
        $('nowArtist').textContent=track.source==='apple' ? `${track.artist} · Apple` : `${track.artist} · Deezer`;
        $('nowProviderBadge').innerHTML=track.source==='apple'
          ? `<a href="${escapeHTML(track.link)}" target="_blank" rel="noopener noreferrer" aria-label="Open this track in iTunes Store"><img src="https://marketing.services.apple/api/storage/images/64e3de01fe821600071349d4/en-us-large@1x.png" alt="Get it on iTunes Store" loading="eager"></a><span>Preview provided courtesy of iTunes</span>`
          : '';
        $('nowCover').innerHTML=track.cover?`<img src="${escapeHTML(track.cover)}" alt="Album artwork" loading="eager" onerror="this.remove();this.parentElement.innerHTML='<div class=\'cover-fallback\'>♫</div>'">`:'<div class="cover-fallback">♫</div>';
      }
      function clearPreviewTimer() { if(state.timer)clearTimeout(state.timer); state.timer=null; }
      function armPreviewTimer() {
        clearPreviewTimer();
        const remaining=Math.max(0,PREVIEW_SECONDS-(Number(audio.currentTime)||0));
        state.timer=setTimeout(()=>finishPreview(true),Math.ceil(remaining*1000)+100);
      }
      function finishPreview(notify=false) {
        if (!state.currentTrack) return;
        state.isPlaying=false;
        setPlayerFocus(false);
        clearPreviewTimer();
        audio.pause();
        try {
          const end=Math.min(PREVIEW_SECONDS,Number.isFinite(audio.duration)?audio.duration:PREVIEW_SECONDS);
          if (audio.currentTime < end-.08) audio.currentTime=end;
        } catch (_) {}
        pauseVisualizer();
        visualBuffer = null; visualAudioReady = false;
        updatePlayerUI();
        renderTracks();
        if (notify) showToast('30-second preview complete. Open the provider to continue listening.');
      }
      function pausePlayback() {
        if (!state.currentTrack || audio.paused) return;
        state.isPlaying=false;
        setPlayerFocus(false);
        audio.pause();
        clearPreviewTimer();
        pauseVisualizer();
        updatePlayerUI(); renderTracks();
      }
      function stopPlayback() {
        state.isPlaying=false;
        setPlayerFocus(false);
        audio.pause();
        try { audio.currentTime=0; } catch (_) {}
        clearPreviewTimer();
        visualToken++;
        visualBuffer=null; visualAudioReady=false;
        stopVisualizerEngine(true);
        updateVisualizerLabel(); updatePlayerUI(); renderTracks();
      }
      function launchVisualizerSafely(track, offset=0) {
        if (!state.visualsEnabled) return;
        try {
          const task = beginVisualizer(track, offset);
          if (task && typeof task.catch === 'function') {
            task.catch(error => {
              console.warn('Visualizer setup failed; audio playback will continue.', error);
              if (state.currentTrack === track) {
                visualAudioReady = false;
                setInstrumentStatus('unavailable');
                updateVisualizerLabel();
              }
            });
          }
        } catch (error) {
          // Visual effects are optional. A visualizer error must never block Play.
          console.warn('Visualizer setup failed; audio playback will continue.', error);
          visualAudioReady = false;
          setInstrumentStatus('unavailable');
          updateVisualizerLabel();
        }
      }
      async function resumeCurrentTrack() {
        const track=state.currentTrack;
        if (!track?.preview) { showToast('A preview is not available for this track.'); return; }
        let offset=Number(audio.currentTime)||0;
        if (audio.ended || offset>=PREVIEW_SECONDS-.05) {
          offset=0;
          try { audio.currentTime=0; } catch (_) {}
          visualToken++;
          visualBuffer=null;
          visualAudioReady=false;
        }
        try {
          // Resume the actual audio first. Optional analysis is started afterwards.
          await audio.play();
          state.isPlaying=true;
          setPlayerFocus(true);
          armPreviewTimer();
          if (state.visualsEnabled) {
            document.body.classList.add('visualizing');
            $('playerDock').classList.add('visualizer-active');
            if (!visualBuffer) launchVisualizerSafely(track, offset);
            else startVisualSource(offset);
            startVisualizerLoop();
          }
          updatePlayerUI(); renderTracks();
        } catch (error) {
          state.isPlaying=false;
          setPlayerFocus(false);
          clearPreviewTimer();
          updatePlayerUI();
          const detail = audio.error ? ` (media error ${audio.error.code})` : '';
          showToast(`Playback could not resume${detail}. Try restarting the preview or choosing another source.`);
        }
      }
      async function playTrack(track, forceRestart=false) {
        if(!track?.preview){showToast('A preview is not available for this track.');return;}
        const previewUrl = safeHttpsUrl(track.preview);
        if (!previewUrl) { showToast('This track has no valid preview link.'); return; }
        const sameTrack=!!state.currentTrack && trackKey(state.currentTrack)===trackKey(track);
        if(!forceRestart && sameTrack && !audio.paused){pausePlayback();return;}
        if(!forceRestart && sameTrack && audio.paused && !audio.ended && Number(audio.currentTime||0)<PREVIEW_SECONDS-.05) {
          await resumeCurrentTrack();
          return;
        }
        clearPreviewTimer();
        state.isPlaying=false;
        audio.pause();
        stopVisualSource();
        state.currentTrack=track;
        audio.src=previewUrl;
        try { audio.currentTime=0; } catch (_) {}
        try {
          // Do not let optional Web Audio/model setup run ahead of the media
          // element's play() call; this preserves the user's click activation.
          await audio.play();
          state.isPlaying=true;
          setPlayerFocus(true);
          armPreviewTimer();
          if (state.visualsEnabled) {
            document.body.classList.add('visualizing');
            $('playerDock').classList.add('visualizer-active');
            launchVisualizerSafely(track,0);
            if (visualBuffer) startVisualSource(0);
            startVisualizerLoop();
          }
          updatePlayerUI(); renderTracks();
        } catch (error) {
          state.isPlaying=false;
          setPlayerFocus(false);
          clearPreviewTimer();
          visualToken++;
          stopVisualizerEngine(true);
          updatePlayerUI();
          const mediaCode = audio.error?.code;
          const reasons = {
            1:'Playback was cancelled.',
            2:'A network error prevented the preview from loading.',
            3:'The preview audio could not be decoded.',
            4:'The preview format or URL is not supported.'
          };
          showToast(reasons[mediaCode] || 'Playback was blocked or the preview link has expired. Try another result or source.');
          console.warn('Preview playback failed.', error, audio.error || 'No media error reported');
        }
      }
      function toggleFavorite(track) {
        const key=trackKey(track);
        if (isFavorite(track)) {
          state.favorites=state.favorites.filter(saved=>trackKey(saved)!==key);
        } else {
          if (state.favorites.length >= 100) { showToast('Favorites are full. Remove one before saving another.'); return; }
          const {id,source,title,artist,album,cover,preview,link,duration,genre,genres,albumId,similarityScore,matchReasons}=track;
          state.favorites=[...state.favorites,{id,source,title,artist,album,cover,preview,link,duration,genre,genres,albumId,similarityScore,matchReasons}];
        }
        saveFavorites();renderTracks();
      }

      $('searchForm').addEventListener('submit',event=>{event.preventDefault();search($('searchSongInput').value,$('searchArtistInput').value);});
      $('trackGrid').addEventListener('click',event=>{
        const button=event.target.closest('button[data-action]'); if(!button)return;
        const track=findTrackFromElement(button); if(!track)return;
        if(button.dataset.action==='play')playTrack(track);
        if(button.dataset.action==='favorite')toggleFavorite(track);
        if(button.dataset.action==='similar')findSimilar(track);
        if(button.dataset.action==='reference')findSimilar(track,{referenceConfidence:track.referenceMatchScore||0});
      });
      document.querySelectorAll('.source-tab').forEach(button=>button.addEventListener('click',()=>{
        state.provider=button.dataset.provider;
        document.querySelectorAll('.source-tab').forEach(tab=>{
          const active=tab===button; tab.classList.toggle('active',active); tab.setAttribute('aria-pressed',String(active));
        });
        document.querySelectorAll('[data-source]').forEach(tab=>{
          const active=tab.dataset.source===state.provider; tab.classList.toggle('active',active); tab.setAttribute('aria-pressed',String(active));
        });
        if(state.searchSong && state.searchArtist) search(state.searchSong,state.searchArtist); else showToast('Source changed. Enter a song title and artist to identify a reference.');
      }));
      document.querySelectorAll('[data-source]').forEach(button=>button.addEventListener('click',()=>{
        state.provider=button.dataset.source;
        document.querySelectorAll('.source-tab').forEach(tab=>{
          const active=tab.dataset.provider===state.provider; tab.classList.toggle('active',active); tab.setAttribute('aria-pressed',String(active));
        });
        document.querySelectorAll('[data-source]').forEach(tab=>{
          const active=tab===button; tab.classList.toggle('active',active); tab.setAttribute('aria-pressed',String(active));
        });
        if(state.searchSong && state.searchArtist) search(state.searchSong,state.searchArtist); else showToast('Source changed. Enter a song title and artist to identify a reference.');
      }));
      document.querySelectorAll('[data-view]').forEach(button=>button.addEventListener('click',()=>{
        if (state.requestController) { state.requestController.abort(); state.requestController=null; state.searchToken++; }
        state.view=button.dataset.view;state.similarSeed=null;state.referencePicker=false;
        document.querySelectorAll('[data-view]').forEach(item=>item.classList.toggle('active',item===button));
        $('sectionTitle').textContent=state.view==='favorites'?'Your favorites':'Explore music';
        $('sectionSubtitle').textContent=state.view==='favorites'?'Your saved tracks.':'Enter a song title and artist to identify a reference recording.';
        $('resultsTitle').textContent=state.view==='favorites'?'Saved tracks':'Search results';
        if(state.view==='favorites'){state.tracks=state.favorites;renderTracks();$('resultCount').textContent=`${state.favorites.length} saved`;}
        else {renderTracks();$('resultCount').textContent=`${state.tracks.length} tracks`;}
      }));
      $('exploreBtn').addEventListener('click',()=>{$('searchSongInput').focus();$('searchSongInput').scrollIntoView({behavior:'smooth',block:'center'});});
      $('mainPlayBtn').addEventListener('click',()=>{if(!state.currentTrack){showToast('Choose a track to start a preview.');return;}if(audio.paused)playTrack(state.currentTrack);else pausePlayback();});
      $('stopBtn').addEventListener('click',stopPlayback);
      $('showAppBtn').addEventListener('click',()=>setPlayerFocus(false));
      document.addEventListener('keydown',event=>{if(event.key==='Escape'&&state.playerFocus)setPlayerFocus(false);});
      $('restartBtn').addEventListener('click',()=>{if(state.currentTrack)playTrack(state.currentTrack,true);else showToast('Choose a track to start a preview.');});
      $('progress').addEventListener('input',()=>{
        if(!state.currentTrack)return;
        const wasPlaying=!audio.paused;
        try { audio.currentTime=Math.min(Number($('progress').value),PREVIEW_SECONDS); } catch (_) {}
        $('currentTime').textContent=formatTime(audio.currentTime);
        $('progress').setAttribute('aria-valuetext',`${formatTime(audio.currentTime)} of 0:30`);
        if(wasPlaying){
          if (visualBuffer) startVisualSource(audio.currentTime);
          armPreviewTimer();
        }
      });
      audio.addEventListener('timeupdate',()=>{
        if(audio.currentTime>=PREVIEW_SECONDS-.03) finishPreview(true);
        else updatePlayerUI();
      });
      audio.addEventListener('ended',()=>finishPreview(false));
      audio.addEventListener('pause',()=>{
        if(state.isPlaying && audio.currentTime<PREVIEW_SECONDS-.03) pausePlayback();
      });
      audio.addEventListener('error',()=>{
        if (state.currentTrack && audio.currentSrc) {
          state.isPlaying=false;
          setPlayerFocus(false);
          clearPreviewTimer();
          pauseVisualizer();
          updatePlayerUI();
          const reasons = {
            1:'Preview playback was cancelled.',
            2:'A network error prevented the preview from loading.',
            3:'The preview audio could not be decoded.',
            4:'This preview format or URL is not supported.'
          };
          showToast(reasons[audio.error?.code] || 'This preview is unavailable. Try another result or source.');
        }
      });
      document.addEventListener('visibilitychange',()=>{
        if (document.hidden) {
          if (visualTimer) clearTimeout(visualTimer);
          visualTimer=0;
          stopVisualSource();
        } else if (state.isPlaying && state.visualsEnabled) {
          document.body.classList.add('visualizing');
          $('playerDock').classList.add('visualizer-active');
          ensureVisualContext().then(()=>startVisualSource(audio.currentTime||0)).catch(()=>{});
          startVisualizerLoop();
        }
      });
      window.addEventListener('pagehide',()=>{
        clearPreviewTimer();
        if (state.requestController) state.requestController.abort();
        audio.pause();
        stopVisualSource();
        visualBuffer = null; visualAudioReady = false;
        if (visualFetchController) visualFetchController.abort();
        if (visualContext && visualContext.state!=='closed') visualContext.close().catch(()=>{});
      });
      $('favoriteCount').textContent=String(state.favorites.length);
      document.querySelectorAll('.source-tab').forEach(tab=>tab.setAttribute('aria-pressed',String(tab.dataset.provider===state.provider)));
      document.querySelectorAll('[data-source]').forEach(tab=>tab.setAttribute('aria-pressed',String(tab.dataset.source===state.provider)));
      document.querySelectorAll('[data-view]').forEach(tab=>(tab.dataset.view===state.view ? tab.setAttribute('aria-current','page') : tab.removeAttribute('aria-current')));
      $('visualizerToggle').setAttribute('aria-pressed',String(state.visualsEnabled));
      $('visualizerToggle').classList.toggle('active',state.visualsEnabled);
      $('visualizerToggle').innerHTML=`<span aria-hidden="true">✦</span> Visuals ${state.visualsEnabled?'on':'off'}`;
      updatePlayerUI();
    })();
  </script>
</body>
</html>
