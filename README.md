<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta http-equiv="X-Content-Type-Options" content="nosniff">
<meta http-equiv="X-Frame-Options" content="DENY">
<meta http-equiv="Referrer-Policy" content="no-referrer">
<meta http-equiv="Permissions-Policy" content="geolocation=(), microphone=(), camera=()">
<meta name="description" content="USV6 — Discord 頂尖防炸群機器人">
<title>usv7byuS.com — USV6 Discord 防炸群機器人</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet">
<style>
:root {
  --bg:      #060608;
  --bg2:     #0d0d10;
  --bg3:     #141418;
  --border:  rgba(255,255,255,0.07);
  --text:    #eeeef2;
  --muted:   #5a5a6a;
  --accent:  #7c6dfa;
  --accent2: #4fceff;
  --red:     #ff3547;
  --glow:    rgba(124,109,250,0.15);
}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0;}
html{scroll-behavior:smooth;}
body{background:var(--bg);color:var(--text);font-family:'DM Sans',sans-serif;font-size:16px;line-height:1.6;overflow-x:hidden;cursor:none;}

/* ══ 載入畫面 ══ */
#loader{position:fixed;inset:0;background:#020204;z-index:10000;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:32px;transition:opacity 0.9s ease,visibility 0.9s ease;}
#loader.done{opacity:0;visibility:hidden;}
.loader-logo{font-family:'Syne',sans-serif;font-size:3rem;font-weight:800;background:linear-gradient(135deg,var(--accent),var(--accent2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;letter-spacing:-0.03em;animation:logoPulse 1.6s ease-in-out infinite;}
@keyframes logoPulse{0%,100%{opacity:0.6}50%{opacity:1}}
.loader-bar-wrap{width:280px;height:2px;background:rgba(255,255,255,0.05);border-radius:2px;overflow:hidden;}
.loader-bar{height:100%;width:0%;background:linear-gradient(90deg,var(--accent),var(--accent2));border-radius:2px;transition:width 0.35s ease;box-shadow:0 0 14px var(--accent);}
.loader-text{color:var(--muted);font-size:0.75rem;letter-spacing:0.1em;text-transform:uppercase;}

/* ══ 宇宙星雲背景 ══ */
#nebula{position:fixed;inset:0;z-index:-1;overflow:hidden;}
.nl{position:absolute;inset:-20%;width:140%;height:140%;}
#nebula::before{content:'';position:absolute;inset:0;background:radial-gradient(ellipse 120% 80% at 30% 40%,rgba(12,4,35,0.98) 0%,rgba(3,3,12,1) 55%);}
.n1{background:radial-gradient(ellipse 55% 38% at 22% 28%,rgba(70,30,170,0.38) 0%,transparent 70%),radial-gradient(ellipse 45% 55% at 68% 18%,rgba(15,50,155,0.32) 0%,transparent 70%),radial-gradient(ellipse 65% 45% at 48% 72%,rgba(8,25,95,0.42) 0%,transparent 60%);animation:drift1 22s ease-in-out infinite alternate;}
.n2{background:radial-gradient(ellipse 38% 48% at 62% 44%,rgba(170,55,18,0.22) 0%,transparent 70%),radial-gradient(ellipse 28% 38% at 28% 62%,rgba(110,28,8,0.16) 0%,transparent 60%);animation:drift2 28s ease-in-out infinite alternate;}
.n3{background-image:radial-gradient(1px 1px at 12% 18%,rgba(255,255,255,0.9) 0%,transparent 100%),radial-gradient(1px 1px at 24% 53%,rgba(255,255,255,0.65) 0%,transparent 100%),radial-gradient(1.5px 1.5px at 38% 8%,rgba(255,255,255,0.95) 0%,transparent 100%),radial-gradient(1px 1px at 52% 33%,rgba(200,210,255,0.75) 0%,transparent 100%),radial-gradient(1px 1px at 68% 58%,rgba(255,255,255,0.55) 0%,transparent 100%),radial-gradient(1.5px 1.5px at 78% 12%,rgba(255,220,195,0.85) 0%,transparent 100%),radial-gradient(1px 1px at 88% 42%,rgba(255,255,255,0.65) 0%,transparent 100%),radial-gradient(2px 2px at 8% 73%,rgba(195,225,255,0.9) 0%,transparent 100%),radial-gradient(1px 1px at 46% 80%,rgba(255,255,255,0.75) 0%,transparent 100%),radial-gradient(1px 1px at 60% 88%,rgba(255,235,195,0.65) 0%,transparent 100%),radial-gradient(1.5px 1.5px at 31% 38%,rgba(255,255,255,0.55) 0%,transparent 100%),radial-gradient(1px 1px at 75% 76%,rgba(255,255,255,0.85) 0%,transparent 100%),radial-gradient(2px 2px at 4% 48%,rgba(175,200,255,0.75) 0%,transparent 100%),radial-gradient(1px 1px at 93% 22%,rgba(255,255,255,0.95) 0%,transparent 100%),radial-gradient(1px 1px at 18% 88%,rgba(255,255,255,0.65) 0%,transparent 100%),radial-gradient(1px 1px at 56% 5%,rgba(255,255,255,0.8) 0%,transparent 100%),radial-gradient(1.5px 1.5px at 84% 92%,rgba(220,200,255,0.7) 0%,transparent 100%);animation:twinkle 9s ease-in-out infinite alternate;}
.n4{background:linear-gradient(176deg,rgba(55,95,195,0.09) 0%,transparent 42%),linear-gradient(184deg,rgba(75,45,155,0.11) 18%,transparent 62%),linear-gradient(179deg,rgba(35,65,145,0.07) 8%,transparent 52%);filter:blur(1.5px);}
.n5{background:radial-gradient(ellipse 18% 78% at 34% 50%,rgba(4,2,14,0.65) 0%,transparent 100%),radial-gradient(ellipse 14% 88% at 49% 38%,rgba(2,1,9,0.55) 0%,transparent 100%),radial-gradient(ellipse 16% 68% at 60% 53%,rgba(3,2,11,0.45) 0%,transparent 100%);}
@keyframes drift1{from{transform:translate(0,0) scale(1)}to{transform:translate(2%,1%) scale(1.04)}}
@keyframes drift2{from{transform:translate(0,0) rotate(0deg)}to{transform:translate(-1%,2%) rotate(1.2deg)}}
@keyframes twinkle{from{opacity:0.55}to{opacity:1}}
#nebula::after{content:'';position:absolute;inset:0;background:linear-gradient(to bottom,rgba(6,6,8,0.5) 0%,rgba(6,6,8,0.18) 40%,rgba(6,6,8,0.65) 100%);}

/* ══ 游標 ══ */
.cursor{position:fixed;width:8px;height:8px;background:var(--accent);border-radius:50%;pointer-events:none;z-index:9999;transform:translate(-50%,-50%);mix-blend-mode:screen;transition:width .15s,height .15s;}
.cursor-ring{position:fixed;width:32px;height:32px;border:1px solid rgba(124,109,250,0.35);border-radius:50%;pointer-events:none;z-index:9998;transform:translate(-50%,-50%);}

/* ══ 進度條 ══ */
#progress{position:fixed;top:0;left:0;height:2px;background:linear-gradient(90deg,var(--accent),var(--accent2));z-index:200;transition:width .1s linear;box-shadow:0 0 10px var(--accent);}

/* ══ 音樂播放器 ══ */
#music-player{position:fixed;right:24px;bottom:24px;z-index:500;background:rgba(9,9,13,0.88);backdrop-filter:blur(22px);border:1px solid rgba(124,109,250,0.22);border-radius:16px;padding:14px 18px;display:flex;align-items:center;gap:14px;box-shadow:0 8px 40px rgba(0,0,0,0.55),0 0 18px rgba(124,109,250,0.08);min-width:215px;}
.mp-disc{width:34px;height:34px;border-radius:50%;background:conic-gradient(var(--accent),var(--accent2),var(--accent));display:flex;align-items:center;justify-content:center;flex-shrink:0;animation:spin 4s linear infinite paused;}
.mp-disc.playing{animation-play-state:running;}
.mp-disc::after{content:'';width:11px;height:11px;background:var(--bg2);border-radius:50%;}
@keyframes spin{to{transform:rotate(360deg)}}
.mp-info{flex:1;overflow:hidden;}
.mp-title{font-size:0.76rem;font-weight:500;color:var(--text);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;margin-bottom:7px;}
.mp-vol-wrap{display:flex;align-items:center;gap:7px;}
.mp-vol-icon{color:var(--muted);font-size:0.68rem;}
.mp-vol{-webkit-appearance:none;appearance:none;width:88px;height:3px;background:rgba(255,255,255,0.1);border-radius:3px;cursor:none;outline:none;}
.mp-vol::-webkit-slider-thumb{-webkit-appearance:none;width:12px;height:12px;border-radius:50%;background:var(--accent);cursor:none;box-shadow:0 0 6px var(--accent);}
.mp-toggle{width:34px;height:34px;border-radius:50%;background:var(--accent);border:none;cursor:none;display:flex;align-items:center;justify-content:center;flex-shrink:0;transition:all .2s;box-shadow:0 0 12px rgba(124,109,250,0.4);}
.mp-toggle:hover{background:#6a5ce8;transform:scale(1.1);}
.mp-toggle svg{width:13px;height:13px;fill:#fff;}

/* ══ 導航 ══ */
nav{position:fixed;top:0;left:0;right:0;z-index:100;padding:18px 60px;display:flex;align-items:center;justify-content:space-between;background:rgba(6,6,8,0.82);backdrop-filter:blur(24px);border-bottom:1px solid var(--border);}
.nav-logo{font-family:'Syne',sans-serif;font-weight:800;font-size:1.35rem;letter-spacing:-0.02em;background:linear-gradient(135deg,var(--accent),var(--accent2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;text-decoration:none;}
.nav-links{display:flex;gap:36px;list-style:none;}
.nav-links a{color:var(--muted);text-decoration:none;font-size:0.84rem;font-weight:500;letter-spacing:0.05em;text-transform:uppercase;transition:color .2s;}
.nav-links a:hover{color:var(--text);}

/* ══ Hero ══ */
.hero{min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:120px 24px 80px;position:relative;}
.hero-badge{display:inline-flex;align-items:center;gap:8px;background:rgba(124,109,250,0.1);border:1px solid rgba(124,109,250,0.22);border-radius:100px;padding:6px 18px;font-size:0.75rem;font-weight:600;letter-spacing:0.1em;text-transform:uppercase;color:var(--accent);margin-bottom:40px;animation:fadeUp 0.8s ease both;}
.badge-dot{width:6px;height:6px;background:var(--accent);border-radius:50%;animation:blink 1.5s infinite;}
@keyframes blink{0%,100%{opacity:1}50%{opacity:0.15}}
h1{font-family:'Syne',sans-serif;font-size:clamp(3.2rem,9vw,7rem);font-weight:800;line-height:1.0;letter-spacing:-0.03em;margin-bottom:28px;animation:fadeUp 0.9s 0.1s ease both;}
h1 .accent{background:linear-gradient(135deg,var(--accent),var(--accent2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;}
h1 .red{color:var(--red);-webkit-text-fill-color:var(--red);}
.hero-desc{max-width:500px;color:var(--muted);font-size:1rem;font-weight:300;line-height:1.9;margin-bottom:52px;animation:fadeUp 1s 0.2s ease both;}
.hero-cta{display:flex;gap:14px;flex-wrap:wrap;justify-content:center;animation:fadeUp 1.1s 0.3s ease both;}
.btn{display:inline-flex;align-items:center;gap:9px;padding:13px 30px;border-radius:6px;font-family:'DM Sans',sans-serif;font-size:0.92rem;font-weight:500;text-decoration:none;cursor:none;transition:all .25s;border:none;letter-spacing:0.01em;}
.btn-primary{background:var(--accent);color:#fff;box-shadow:0 0 28px rgba(124,109,250,0.3);}
.btn-primary:hover{background:#6a5ce8;box-shadow:0 0 48px rgba(124,109,250,0.5);transform:translateY(-2px);}
.btn-ghost{background:transparent;color:var(--muted);border:1px solid var(--border);}
.btn-ghost:hover{border-color:rgba(255,255,255,0.18);color:var(--text);transform:translateY(-2px);}
@keyframes fadeUp{from{opacity:0;transform:translateY(22px)}to{opacity:1;transform:translateY(0)}}

.divider{height:1px;background:linear-gradient(90deg,transparent,var(--border),transparent);margin:0 60px;}

/* ══ Section ══ */
section{padding:100px 60px;position:relative;}
.section-label{font-size:0.72rem;font-weight:600;letter-spacing:0.14em;text-transform:uppercase;color:var(--accent);margin-bottom:14px;}
.section-title{font-family:'Syne',sans-serif;font-size:clamp(1.9rem,4vw,2.9rem);font-weight:700;letter-spacing:-0.02em;line-height:1.15;margin-bottom:14px;}
.section-sub{color:var(--muted);font-size:0.95rem;font-weight:300;max-width:460px;line-height:1.85;}

/* ══ 功能卡片 ══ */
.features-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(290px,1fr));gap:1px;background:var(--border);border:1px solid var(--border);border-radius:16px;overflow:hidden;margin-top:60px;}
.feature-card{background:rgba(13,13,16,0.9);padding:38px 34px;transition:background .3s;position:relative;overflow:hidden;backdrop-filter:blur(8px);}
.feature-card::before{content:'';position:absolute;inset:0;background:radial-gradient(circle at 0% 0%,var(--glow),transparent 60%);opacity:0;transition:opacity .4s;}
.feature-card:hover{background:rgba(20,20,24,0.95);}
.feature-card:hover::before{opacity:1;}
.feature-icon{width:42px;height:42px;background:rgba(124,109,250,0.1);border:1px solid rgba(124,109,250,0.18);border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:1.1rem;margin-bottom:22px;transition:all .3s;}
.feature-card:hover .feature-icon{background:rgba(124,109,250,0.2);border-color:rgba(124,109,250,0.4);box-shadow:0 0 18px rgba(124,109,250,0.2);}
.feature-title{font-family:'Syne',sans-serif;font-size:1rem;font-weight:600;margin-bottom:10px;letter-spacing:-0.01em;}
.feature-desc{color:var(--muted);font-size:0.88rem;line-height:1.75;font-weight:300;}

/* ══ 防護 ══ */
.threat-section{background:rgba(10,10,14,0.7);backdrop-filter:blur(8px);}
.threat-grid{display:grid;grid-template-columns:1fr 1fr;gap:48px;margin-top:60px;align-items:start;}
.threat-list{display:flex;flex-direction:column;gap:12px;}
.threat-item{display:flex;align-items:center;gap:14px;padding:14px 18px;background:rgba(13,13,16,0.8);border:1px solid var(--border);border-radius:10px;transition:all .3s;position:relative;overflow:hidden;backdrop-filter:blur(4px);}
.threat-item::after{content:'';position:absolute;left:0;top:0;bottom:0;width:3px;background:var(--accent);transform:scaleY(0);transition:transform .3s;transform-origin:bottom;}
.threat-item:hover::after{transform:scaleY(1);}
.threat-item:hover{border-color:rgba(124,109,250,0.3);transform:translateX(4px);}
.threat-dot{width:7px;height:7px;border-radius:50%;flex-shrink:0;}
.dot-green{background:#2ed573;box-shadow:0 0 8px #2ed573;}
.threat-name{font-size:0.88rem;font-weight:400;flex:1;}
.threat-status{font-size:0.7rem;font-weight:600;letter-spacing:0.07em;text-transform:uppercase;color:#2ed573;}
.terminal{background:rgba(8,8,10,0.9);border:1px solid var(--border);border-radius:12px;overflow:hidden;backdrop-filter:blur(8px);}
.terminal-bar{padding:11px 16px;background:rgba(14,14,18,0.9);display:flex;align-items:center;gap:7px;border-bottom:1px solid var(--border);}
.t-dot{width:10px;height:10px;border-radius:50%;}
.terminal-body{padding:20px;font-family:'SF Mono','Fira Code',monospace;font-size:0.77rem;line-height:1.9;max-height:320px;overflow-y:auto;}
.terminal-body::-webkit-scrollbar{width:4px;}
.terminal-body::-webkit-scrollbar-thumb{background:var(--border);border-radius:4px;}
.t-line{display:flex;gap:10px;}
.t-time{color:#2a2a3a;flex-shrink:0;}
.t-ok{color:#2ed573;}.t-warn{color:#ffa502;}.t-err{color:#ff4757;}.t-info{color:var(--accent);}
.t-text{color:#606070;}
.t-cursor{display:inline-block;width:7px;height:13px;background:var(--accent);animation:blink 1s infinite;vertical-align:middle;}

/* ══ 指令 ══ */
.commands-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:10px;margin-top:52px;}
.cmd-item{background:rgba(13,13,16,0.8);border:1px solid var(--border);border-radius:10px;padding:18px 20px;transition:all .25s;backdrop-filter:blur(4px);}
.cmd-item:hover{border-color:rgba(124,109,250,0.3);background:rgba(20,20,24,0.9);transform:translateY(-2px);}
.cmd-name{font-family:'SF Mono','Fira Code',monospace;font-size:0.8rem;color:var(--accent2);background:rgba(79,206,255,0.07);display:inline-block;padding:3px 10px;border-radius:4px;margin-bottom:9px;}
.cmd-desc{color:var(--muted);font-size:0.84rem;line-height:1.65;}

/* ══ Footer ══ */
footer{padding:56px 60px;border-top:1px solid var(--border);display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:20px;background:rgba(6,6,8,0.82);backdrop-filter:blur(12px);}
.footer-logo{font-family:'Syne',sans-serif;font-weight:800;font-size:1.15rem;background:linear-gradient(135deg,var(--accent),var(--accent2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;}
.footer-copy{color:var(--muted);font-size:0.8rem;}
.footer-domain{font-family:'SF Mono',monospace;font-size:0.78rem;color:rgba(124,109,250,0.45);}

/* ══ 淡入 ══ */
.reveal{opacity:0;transform:translateY(28px);transition:opacity 0.7s ease,transform 0.7s ease;}
.reveal.visible{opacity:1;transform:translateY(0);}

/* ══ RWD ══ */
@media(max-width:900px){
  nav{padding:14px 20px;}
  .nav-links{display:none;}
  section{padding:70px 20px;}
  .divider{margin:0 20px;}
  .threat-grid{grid-template-columns:1fr;}
  footer{padding:36px 20px;}
  #music-player{right:14px;bottom:14px;min-width:185px;}
}
</style>
</head>
<body>

<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>
<div id="progress"></div>

<!-- 載入畫面 -->
<div id="loader">
  <div class="loader-logo">USV6</div>
  <div class="loader-bar-wrap"><div class="loader-bar" id="loaderBar"></div></div>
  <div class="loader-text" id="loaderText">初始化防護系統...</div>
</div>

<!-- 星雲背景 -->
<div id="nebula">
  <div class="nl n1"></div>
  <div class="nl n2"></div>
  <div class="nl n3"></div>
  <div class="nl n4"></div>
  <div class="nl n5"></div>
</div>

<!-- 音樂播放器 -->
<div id="music-player">
  <div class="mp-disc" id="mpDisc"></div>
  <div class="mp-info">
    <div class="mp-title">Stellar Drift — Ambient</div>
    <div class="mp-vol-wrap">
      <span class="mp-vol-icon">🔈</span>
      <input type="range" class="mp-vol" id="mpVol" min="0" max="1" step="0.01" value="0.45">
    </div>
  </div>
  <button class="mp-toggle" id="mpBtn">
    <svg id="mpIcon" viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>
  </button>
</div>

<!-- 免費 CC0 音樂（Pixabay） -->
<audio id="bgMusic" loop>
  <source src="https://cdn.pixabay.com/download/audio/2022/01/18/audio_d0c6ff1bab.mp3" type="audio/mpeg">
  <source src="https://cdn.pixabay.com/download/audio/2022/03/10/audio_c8c8a73467.mp3" type="audio/mpeg">
</audio>

<!-- 導航 -->
<nav>
  <a class="nav-logo" href="#">USV6</a>
  <ul class="nav-links">
    <li><a href="#features">功能</a></li>
    <li><a href="#protection">防護</a></li>
    <li><a href="#commands">指令</a></li>
  </ul>
</nav>

<!-- Hero -->
<section class="hero">
  <div class="hero-badge"><span class="badge-dot"></span>Discord 防護機器人</div>
  <h1>
    終結<br>
    <span class="accent">炸群</span>
    <span class="red">威脅</span>
  </h1>
  <p class="hero-desc">
    USV6 是一套為 Discord 伺服器設計的頂尖防護系統。<br>
    即時偵測、自動處置，讓你的伺服器固若金湯。
  </p>
  <div class="hero-cta">
    <a href="#features" class="btn btn-primary">
      <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
      查看功能
    </a>
    <a href="#commands" class="btn btn-ghost">指令列表 →</a>
  </div>
</section>

<div class="divider"></div>

<!-- 功能 -->
<section id="features">
  <div class="section-label">核心功能</div>
  <h2 class="section-title">全方位防護<br>一個機器人搞定</h2>
  <p class="section-sub">從訊息偵測到伺服器還原，USV6 提供完整的防炸群解決方案。</p>
  <div class="features-grid reveal">
    <div class="feature-card"><div class="feature-icon">🧠</div><div class="feature-title">行為評分系統</div><div class="feature-desc">累積違規分數，自動升級處置。從警告、禁言到封禁，智慧判斷威脅等級。</div></div>
    <div class="feature-card"><div class="feature-icon">⚡</div><div class="feature-title">即時 Spam 偵測</div><div class="feature-desc">3 秒內超過 4 則訊息自動觸發。極速炸群時自動封鎖頻道 10 秒，先阻後處。</div></div>
    <div class="feature-card"><div class="feature-icon">🔒</div><div class="feature-title">智慧封鎖模式</div><div class="feature-desc">Raid 或 Nuke 攻擊時，自動封鎖所有頻道發言並提升驗證等級。</div></div>
    <div class="feature-card"><div class="feature-icon">💾</div><div class="feature-title">備份與還原</div><div class="feature-desc">一鍵備份頻道與身份組，遭受攻擊後快速還原，自動清除多出的頻道。</div></div>
    <div class="feature-card"><div class="feature-icon">🔗</div><div class="feature-title">Webhook 保護</div><div class="feature-desc">未授權建立 Webhook 立即刪除並踢出。支援白名單讓授權成員正常使用。</div></div>
    <div class="feature-card"><div class="feature-icon">🚨</div><div class="feature-title">防大量踢封</div><div class="feature-desc">短時間大量踢出或封禁，立刻封禁惡意管理員，防內鬼攻擊。</div></div>
    <div class="feature-card"><div class="feature-icon">🔑</div><div class="feature-title">防權限竄改</div><div class="feature-desc">偵測危險權限被加入身份組，毫秒內自動撤銷竄改並踢出執行者。</div></div>
    <div class="feature-card"><div class="feature-icon">👁</div><div class="feature-title">帳號隔離系統</div><div class="feature-desc">新帳號自動進入隔離待驗證，防止一次性帳號發動炸群攻擊。</div></div>
    <div class="feature-card"><div class="feature-icon">📩</div><div class="feature-title">私訊違規通知</div><div class="feature-desc">每次處置前私訊當事人，說明違規原因與處置方式，公平透明。</div></div>
  </div>
</section>

<div class="divider"></div>

<!-- 防護 -->
<section class="threat-section" id="protection">
  <div class="section-label">防護系統</div>
  <h2 class="section-title">即時監控<br>全面防護</h2>
  <div class="threat-grid reveal">
    <div class="threat-list">
      <div class="threat-item"><div class="threat-dot dot-green"></div><span class="threat-name">防 Spam / 刷屏偵測</span><span class="threat-status">防護中</span></div>
      <div class="threat-item"><div class="threat-dot dot-green"></div><span class="threat-name">防 Raid 大量加入</span><span class="threat-status">防護中</span></div>
      <div class="threat-item"><div class="threat-dot dot-green"></div><span class="threat-name">防頻道 / 身份組炸群</span><span class="threat-status">防護中</span></div>
      <div class="threat-item"><div class="threat-dot dot-green"></div><span class="threat-name">防惡意連結 / 釣魚</span><span class="threat-status">防護中</span></div>
      <div class="threat-item"><div class="threat-dot dot-green"></div><span class="threat-name">防未授權 Webhook</span><span class="threat-status">防護中</span></div>
      <div class="threat-item"><div class="threat-dot dot-green"></div><span class="threat-name">防權限竄改攻擊</span><span class="threat-status">防護中</span></div>
      <div class="threat-item"><div class="threat-dot dot-green"></div><span class="threat-name">防炸群機器人指令</span><span class="threat-status">防護中</span></div>
    </div>
    <div class="terminal">
      <div class="terminal-bar">
        <div class="t-dot" style="background:#ff5f57"></div>
        <div class="t-dot" style="background:#febc2e"></div>
        <div class="t-dot" style="background:#28c840"></div>
        <span style="color:#3a3a4a;font-size:0.72rem;margin-left:8px;font-family:'SF Mono',monospace">usv6 — 防護日誌</span>
      </div>
      <div class="terminal-body" id="terminalBody">
        <div class="t-line"><span class="t-time">17:42:01</span><span class="t-ok">[防護]</span><span class="t-text">機器人已上線，監控啟動</span></div>
        <div class="t-line"><span class="t-time">17:42:15</span><span class="t-info">[系統]</span><span class="t-text">行為評分系統已載入</span></div>
        <div class="t-line"><span class="t-time">17:43:02</span><span class="t-warn">[警告]</span><span class="t-text">User#4521 短時間內發送 5 則</span></div>
        <div class="t-line"><span class="t-time">17:43:02</span><span class="t-err">[處置]</span><span class="t-text">User#4521 已禁言 10 分鐘</span></div>
        <div class="t-line"><span class="t-time">17:44:18</span><span class="t-ok">[備份]</span><span class="t-text">備份載入完成，頻道 12 個</span></div>
        <div class="t-line"><span class="t-time">17:45:31</span><span class="t-warn">[Raid]</span><span class="t-text">偵測到 9 人在 10s 內加入</span></div>
        <div class="t-line"><span class="t-time">17:45:31</span><span class="t-err">[封鎖]</span><span class="t-text">驗證等級已提升至最高<span class="t-cursor"></span></span></div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- 指令 -->
<section id="commands">
  <div class="section-label">指令列表</div>
  <h2 class="section-title">簡單好用<br>中文指令</h2>
  <p class="section-sub">所有管理功能都有對應指令，搭配 Slash 指令更直覺。</p>
  <div class="commands-grid reveal">
    <div class="cmd-item"><div class="cmd-name">!功能</div><div class="cmd-desc">開啟功能面板，即時切換各項防護</div></div>
    <div class="cmd-item"><div class="cmd-name">!備份</div><div class="cmd-desc">備份伺服器頻道與身份組結構</div></div>
    <div class="cmd-item"><div class="cmd-name">!還原</div><div class="cmd-desc">還原備份，自動清除多餘頻道</div></div>
    <div class="cmd-item"><div class="cmd-name">!警告 @成員</div><div class="cmd-desc">給予警告，累積達門檻自動處置</div></div>
    <div class="cmd-item"><div class="cmd-name">!禁言 @成員</div><div class="cmd-desc">手動禁言並私訊通知原因</div></div>
    <div class="cmd-item"><div class="cmd-name">!踢出 @成員</div><div class="cmd-desc">踢出成員並傳送私訊說明</div></div>
    <div class="cmd-item"><div class="cmd-name">!封禁 @成員</div><div class="cmd-desc">封禁成員並刪除近期訊息</div></div>
    <div class="cmd-item"><div class="cmd-name">!解除封鎖</div><div class="cmd-desc">解除智慧封鎖與驗證等級限制</div></div>
    <div class="cmd-item"><div class="cmd-name">!評分查詢</div><div class="cmd-desc">查看成員行為評分與違規記錄</div></div>
    <div class="cmd-item"><div class="cmd-name">!解除隔離</div><div class="cmd-desc">解除可疑帳號的隔離狀態</div></div>
    <div class="cmd-item"><div class="cmd-name">/說話</div><div class="cmd-desc">讓機器人代發言，指令不公開顯示</div></div>
    <div class="cmd-item"><div class="cmd-name">/webhook白名單</div><div class="cmd-desc">管理授權建立 Webhook 的成員</div></div>
  </div>
</section>

<!-- Footer -->
<footer>
  <div class="footer-logo">USV6</div>
  <div class="footer-copy">© 2026 USV6 · Discord 防炸群機器人</div>
  <div class="footer-domain">usv7byuS.com</div>
</footer>

<script>
/* ── 防駭 ── */
document.addEventListener('contextmenu',e=>e.preventDefault());
document.addEventListener('keydown',e=>{
  if(e.key==='F12'){e.preventDefault();return false;}
  if(e.ctrlKey&&e.shiftKey&&['I','J','C'].includes(e.key.toUpperCase())){e.preventDefault();return false;}
  if(e.ctrlKey&&['u','U','s','S'].includes(e.key)){e.preventDefault();return false;}
});
(function devDetect(){
  setInterval(()=>{
    if(window.outerWidth-window.innerWidth>160||window.outerHeight-window.innerHeight>160){
      document.body.innerHTML='<div style="display:flex;align-items:center;justify-content:center;height:100vh;background:#060608;color:#3a3a4a;font-family:monospace;font-size:0.9rem;">⚠ 請關閉開發者工具後重新整理</div>';
    }
  },800);
})();
document.addEventListener('selectstart',e=>e.preventDefault());
document.addEventListener('dragstart',e=>e.preventDefault());

/* ── 載入畫面 ── */
const loaderBar=document.getElementById('loaderBar');
const loaderText=document.getElementById('loaderText');
const loader=document.getElementById('loader');
const steps=[
  [12,'載入介面資源...'],
  [28,'連接防護模組...'],
  [48,'初始化行為評分...'],
  [68,'載入備份系統...'],
  [85,'套用安全設定...'],
  [96,'同步防護規則...'],
];
let si=0;
function nextStep(){
  if(si>=steps.length)return;
  const[pct,txt]=steps[si++];
  loaderBar.style.width=pct+'%';
  loaderText.textContent=txt;
  if(si<steps.length)setTimeout(nextStep,380+Math.random()*280);
}
nextStep();

// 等所有資源（含音頻）載入完畢
let fontsReady=false, pageLoaded=false;
function tryFinish(){
  if(!fontsReady||!pageLoaded)return;
  loaderBar.style.width='100%';
  loaderText.textContent='防護系統就緒 ✓';
  setTimeout(()=>loader.classList.add('done'),700);
}
document.fonts.ready.then(()=>{fontsReady=true;tryFinish();});
window.addEventListener('load',()=>{pageLoaded=true;tryFinish();});

/* ── 游標 ── */
const cursor=document.getElementById('cursor');
const ring=document.getElementById('cursorRing');
let mx=0,my=0,rx=0,ry=0;
document.addEventListener('mousemove',e=>{
  mx=e.clientX;my=e.clientY;
  cursor.style.left=mx+'px';cursor.style.top=my+'px';
});
(function animRing(){
  rx+=(mx-rx)*0.12;ry+=(my-ry)*0.12;
  ring.style.left=rx+'px';ring.style.top=ry+'px';
  requestAnimationFrame(animRing);
})();
document.querySelectorAll('a,button,input').forEach(el=>{
  el.addEventListener('mouseenter',()=>{ring.style.width='48px';ring.style.height='48px';ring.style.borderColor='rgba(79,206,255,0.6)';});
  el.addEventListener('mouseleave',()=>{ring.style.width='32px';ring.style.height='32px';ring.style.borderColor='rgba(124,109,250,0.35)';});
});

/* ── 進度條 ── */
window.addEventListener('scroll',()=>{
  const pct=window.scrollY/(document.body.scrollHeight-window.innerHeight)*100;
  document.getElementById('progress').style.width=pct+'%';
});

/* ── 滾動淡入 ── */
const obs=new IntersectionObserver(entries=>{
  entries.forEach(e=>{if(e.isIntersecting)e.target.classList.add('visible');});
},{threshold:0.08});
document.querySelectorAll('.reveal').forEach(el=>obs.observe(el));

/* ── 音樂播放器 ── */
const audio=document.getElementById('bgMusic');
const mpBtn=document.getElementById('mpBtn');
const mpIcon=document.getElementById('mpIcon');
const mpDisc=document.getElementById('mpDisc');
const mpVol=document.getElementById('mpVol');
let playing=false;
const playPath='<path d="M8 5v14l11-7z"/>';
const pausePath='<path d="M6 19h4V5H6v14zm8-14v14h4V5h-4z"/>';
audio.volume=0.45;

mpBtn.addEventListener('click',()=>{
  if(playing){
    audio.pause();
    mpIcon.innerHTML=playPath;
    mpDisc.classList.remove('playing');
    playing=false;
  } else {
    audio.play().catch(()=>{});
    mpIcon.innerHTML=pausePath;
    mpDisc.classList.add('playing');
    playing=true;
  }
});
mpVol.addEventListener('input',()=>{audio.volume=parseFloat(mpVol.value);});

/* ── 終端機動態 ── */
const logs=[
  ['17:47:12','ok','[防護]','身份組權限竄改 → 已撤銷並踢出'],
  ['17:47:45','warn','[偵測]','Webhook 未授權建立 → 已刪除'],
  ['17:48:03','err','[Nuke]','10s 內刪除 4 個頻道 → 封禁執行者'],
  ['17:48:30','info','[備份]','自動備份完成：頻道 12，身份組 8'],
  ['17:49:01','ok','[評分]','User#2049 行為分數已重置（24h衰減）'],
  ['17:49:22','warn','[隔離]','新帳號 (3天) 已加入隔離身份組'],
  ['17:49:50','err','[炸群]','偵測到 !nuke 指令 → 已踢出'],
  ['17:50:11','ok','[Raid]','驗證等級已恢復正常'],
  ['17:50:33','info','[系統]','Slash 指令已同步：6 個'],
];
let li=0;
const tb=document.getElementById('terminalBody');
const cmap={ok:'t-ok',warn:'t-warn',err:'t-err',info:'t-info'};
setInterval(()=>{
  if(li>=logs.length)li=0;
  const[time,type,tag,text]=logs[li++];
  const d=document.createElement('div');
  d.className='t-line';d.style.opacity='0';d.style.transition='opacity 0.5s';
  d.innerHTML=`<span class="t-time">${time}</span><span class="${cmap[type]}">${tag}</span><span class="t-text">${text}<span class="t-cursor"></span></span>`;
  tb.appendChild(d);
  requestAnimationFrame(()=>{d.style.opacity='1';});
  if(tb.children.length>14)tb.removeChild(tb.firstChild);
  tb.scrollTop=tb.scrollHeight;
},3000);
</script>
</body>
</html>
