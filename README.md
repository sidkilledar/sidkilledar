<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>sidkilledar — GitHub</title>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:ital,wght@0,300;0,400;0,500;0,700;1,300&family=Instrument+Serif:ital@0;1&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}

:root{
  --bg:#0d1117;
  --bg2:#161b22;
  --bg3:#21262d;
  --border:#30363d;
  --border2:#3d444d;
  --text:#e6edf3;
  --muted:#7d8590;
  --green:#3fb950;
  --green2:#238636;
  --green-dim:#1a3a28;
  --green-glow:rgba(63,185,80,0.12);
  --teal:#58a6ff;
  --orange:#d29922;
  --red:#f85149;
  --purple:#bc8cff;
}

html{scroll-behavior:smooth}
body{
  background:var(--bg);
  color:var(--text);
  font-family:'JetBrains Mono',monospace;
  font-weight:300;
  overflow-x:hidden;
  min-height:100vh;
}

/* ── SCANLINE OVERLAY ── */
body::before{
  content:'';
  position:fixed;inset:0;
  background:repeating-linear-gradient(0deg,transparent,transparent 2px,rgba(0,0,0,.03) 2px,rgba(0,0,0,.03) 4px);
  pointer-events:none;z-index:9998;
}

/* ── GITHUB HEADER BAR ── */
.gh-header{
  background:var(--bg2);
  border-bottom:1px solid var(--border);
  padding:.75rem 2rem;
  display:flex;align-items:center;gap:1.5rem;
  position:sticky;top:0;z-index:100;
}
.gh-logo{display:flex;align-items:center;gap:.5rem;text-decoration:none;color:var(--text)}
.gh-logo svg{width:32px;height:32px;fill:var(--text)}
.gh-search{
  flex:1;max-width:280px;
  background:var(--bg);
  border:1px solid var(--border);
  border-radius:6px;
  padding:.38rem .75rem;
  font-family:'JetBrains Mono',monospace;
  font-size:12px;color:var(--muted);
  outline:none;
  transition:border-color .2s,box-shadow .2s;
}
.gh-search:focus{border-color:var(--teal);box-shadow:0 0 0 3px rgba(88,166,255,.1)}
.gh-nav{display:flex;gap:1.2rem;margin-left:auto}
.gh-nav a{font-size:13px;color:var(--text);text-decoration:none;opacity:.7;transition:opacity .2s}
.gh-nav a:hover{opacity:1}
.gh-avatar-sm{
  width:32px;height:32px;border-radius:50%;
  background:linear-gradient(135deg,var(--green-dim),var(--green2));
  display:flex;align-items:center;justify-content:center;
  font-size:13px;font-weight:700;color:var(--green);
  border:2px solid var(--border2);
  flex-shrink:0;
}

/* ── MAIN LAYOUT ── */
.layout{
  max-width:1280px;margin:0 auto;
  display:grid;
  grid-template-columns:296px 1fr;
  gap:1.5rem;
  padding:1.5rem 2rem 4rem;
  align-items:start;
}

/* ── SIDEBAR ── */
.sidebar{}

.profile-avatar{
  width:260px;height:260px;
  border-radius:50%;
  background:var(--bg3);
  border:1px solid var(--border);
  display:flex;align-items:center;justify-content:center;
  margin-bottom:1rem;
  position:relative;
  overflow:hidden;
}
.profile-avatar::after{
  content:'';
  position:absolute;inset:0;border-radius:50%;
  background:conic-gradient(from 0deg,transparent 60%,rgba(63,185,80,.4) 100%,transparent);
  animation:spin 6s linear infinite;
}
@keyframes spin{to{transform:rotate(360deg)}}
.avatar-initials{
  font-family:'Instrument Serif',serif;
  font-size:5rem;font-style:italic;
  color:var(--green);
  z-index:1;
  text-shadow:0 0 40px rgba(63,185,80,.4);
}

.profile-name{
  font-family:'Instrument Serif',serif;
  font-size:1.5rem;font-style:normal;
  font-weight:400;
  color:var(--text);
  line-height:1.2;
  margin-bottom:.2rem;
}
.profile-handle{
  font-size:1.1rem;color:var(--muted);
  margin-bottom:1rem;
}
.profile-bio{
  font-size:13px;line-height:1.7;
  color:var(--text);opacity:.85;
  margin-bottom:1.2rem;
}

.follow-btn{
  width:100%;padding:.45rem .75rem;
  background:var(--bg3);
  border:1px solid var(--border2);
  border-radius:6px;
  color:var(--text);
  font-family:'JetBrains Mono',monospace;
  font-size:13px;
  cursor:pointer;
  transition:background .2s,border-color .2s;
  margin-bottom:1.2rem;
}
.follow-btn:hover{background:var(--border);border-color:var(--border2)}

.profile-stats{
  display:flex;gap:.4rem;
  font-size:13px;
  margin-bottom:1.2rem;
  flex-wrap:wrap;
}
.stat-item{color:var(--muted)}
.stat-item strong{color:var(--text);font-weight:500}
.stat-dot{color:var(--border2)}

.profile-meta{
  display:flex;flex-direction:column;gap:.5rem;
  font-size:13px;color:var(--muted);
  margin-bottom:1.5rem;
}
.meta-row{display:flex;align-items:center;gap:.5rem}
.meta-row svg{width:14px;height:14px;flex-shrink:0;opacity:.6}
.meta-row a{color:var(--teal);text-decoration:none}
.meta-row a:hover{text-decoration:underline}

.sidebar-section-head{
  font-size:13px;font-weight:500;
  color:var(--text);
  margin-bottom:.75rem;
  padding-bottom:.5rem;
  border-bottom:1px solid var(--border);
}

.lang-bar{
  display:flex;border-radius:6px;overflow:hidden;
  height:8px;margin-bottom:.8rem;
  gap:2px;
}
.lang-seg{height:100%;transition:opacity .2s}
.lang-seg:hover{opacity:.8}

.lang-list{display:flex;flex-direction:column;gap:.4rem;margin-bottom:1.5rem}
.lang-item{display:flex;align-items:center;gap:.5rem;font-size:12px;color:var(--muted)}
.lang-dot{width:10px;height:10px;border-radius:50%;flex-shrink:0}

/* ── MAIN CONTENT ── */
.main{}

/* Tab bar */
.tab-bar{
  display:flex;
  border-bottom:1px solid var(--border);
  margin-bottom:1.5rem;
  gap:0;
}
.tab{
  padding:.75rem 1rem;
  font-size:13px;color:var(--muted);
  cursor:pointer;
  border-bottom:2px solid transparent;
  margin-bottom:-1px;
  transition:color .2s,border-color .2s;
  display:flex;align-items:center;gap:.4rem;
}
.tab:hover{color:var(--text)}
.tab.active{color:var(--text);border-bottom-color:var(--orange)}
.tab-count{
  background:var(--bg3);
  border:1px solid var(--border);
  border-radius:2em;
  padding:.08rem .45rem;
  font-size:11px;
  color:var(--muted);
}

/* Contribution grid */
.contrib-section{margin-bottom:2rem}
.contrib-header{
  font-size:13px;color:var(--text);
  margin-bottom:.75rem;
  display:flex;justify-content:space-between;align-items:center;
}
.contrib-header span{color:var(--muted);font-size:12px}
.contrib-grid-wrap{
  background:var(--bg2);
  border:1px solid var(--border);
  border-radius:6px;
  padding:1rem 1rem .75rem;
}
.contrib-grid{
  display:grid;
  grid-template-columns:repeat(52,1fr);
  gap:2px;
}
.contrib-week{display:flex;flex-direction:column;gap:2px}
.contrib-day{
  width:100%;padding-top:100%;
  border-radius:2px;
  background:var(--bg3);
  cursor:default;
  transition:opacity .15s;
}
.contrib-day:hover{opacity:.75}
.contrib-day.l1{background:#1a3a28}
.contrib-day.l2{background:#2ea043}
.contrib-day.l3{background:#3fb950}
.contrib-day.l4{background:#65d97a}

.contrib-months{
  display:flex;gap:0;
  font-size:10px;color:var(--muted);
  margin-top:.5rem;padding-left:0;
  justify-content:space-around;
}

/* README / profile section */
.readme-box{
  background:var(--bg2);
  border:1px solid var(--border);
  border-radius:6px;
  overflow:hidden;
  margin-bottom:1.5rem;
}
.readme-header{
  background:var(--bg3);
  border-bottom:1px solid var(--border);
  padding:.6rem 1rem;
  display:flex;align-items:center;gap:.5rem;
  font-size:12px;color:var(--muted);
}
.readme-header .file-icon{color:var(--green);font-size:14px}
.readme-body{padding:1.5rem 1.5rem 1rem}

/* README content styles */
.rm-h1{
  font-family:'Instrument Serif',serif;
  font-size:2rem;font-weight:400;
  color:var(--text);line-height:1.2;
  margin-bottom:.5rem;
  display:flex;align-items:center;gap:.75rem;flex-wrap:wrap;
}
.rm-wave{animation:wave 2.5s ease-in-out infinite;display:inline-block;transform-origin:70% 70%}
@keyframes wave{0%,100%{transform:rotate(0deg)}20%{transform:rotate(-10deg)}40%{transform:rotate(15deg)}60%{transform:rotate(-5deg)}80%{transform:rotate(10deg)}}

.rm-badge{
  display:inline-flex;align-items:center;gap:.3rem;
  font-family:'JetBrains Mono',monospace;
  font-size:11px;font-weight:400;
  padding:.25rem .6rem;
  border-radius:4px;
  vertical-align:middle;
}
.badge-green{background:var(--green-dim);color:var(--green);border:1px solid var(--green2)}
.badge-blue{background:rgba(88,166,255,.1);color:var(--teal);border:1px solid rgba(88,166,255,.3)}
.badge-orange{background:rgba(210,153,34,.1);color:var(--orange);border:1px solid rgba(210,153,34,.3)}
.badge-purple{background:rgba(188,140,255,.1);color:var(--purple);border:1px solid rgba(188,140,255,.3)}

.rm-p{font-size:14px;line-height:1.8;color:var(--text);opacity:.85;margin-bottom:1rem}
.rm-p strong{font-weight:500;color:var(--green)}

.rm-divider{border:none;border-top:1px solid var(--border);margin:1.25rem 0}

.rm-h2{
  font-size:14px;font-weight:500;
  color:var(--text);margin-bottom:.85rem;
  display:flex;align-items:center;gap:.5rem;
}
.rm-h2::before{content:'##';color:var(--green);margin-right:.3rem;opacity:.5}

.code-block{
  background:var(--bg);
  border:1px solid var(--border);
  border-radius:6px;
  padding:1rem 1.25rem;
  font-size:12.5px;
  line-height:1.9;
  margin-bottom:1.2rem;
  overflow-x:auto;
}
.c-key{color:var(--purple)}
.c-str{color:var(--green)}
.c-num{color:var(--teal)}
.c-comment{color:var(--muted);font-style:italic}
.c-fn{color:var(--orange)}
.c-bracket{color:var(--text);opacity:.5}

/* Skills grid */
.skills-grid{
  display:grid;
  grid-template-columns:repeat(auto-fill,minmax(100px,1fr));
  gap:.5rem;
  margin-bottom:1.2rem;
}
.skill-chip{
  background:var(--bg3);
  border:1px solid var(--border);
  border-radius:6px;
  padding:.4rem .6rem;
  font-size:11px;
  color:var(--muted);
  display:flex;align-items:center;gap:.4rem;
  transition:border-color .2s,color .2s;
  cursor:default;
}
.skill-chip:hover{border-color:var(--green);color:var(--text)}
.skill-chip .dot{width:6px;height:6px;border-radius:50%;flex-shrink:0}

/* Pinned repos */
.pinned-grid{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:.75rem;
  margin-bottom:1.5rem;
}
.repo-card{
  background:var(--bg2);
  border:1px solid var(--border);
  border-radius:6px;
  padding:1rem;
  display:flex;flex-direction:column;
  gap:.5rem;
  transition:border-color .2s,transform .2s;
  cursor:default;
  text-decoration:none;
  color:inherit;
}
.repo-card:hover{border-color:var(--green);transform:translateY(-2px)}
.repo-card-header{display:flex;align-items:center;gap:.4rem}
.repo-icon{color:var(--muted)}
.repo-icon svg{width:14px;height:14px}
.repo-name{font-size:13px;font-weight:500;color:var(--teal)}
.repo-card:hover .repo-name{color:var(--green)}
.repo-visibility{
  font-size:10px;color:var(--muted);
  border:1px solid var(--border2);
  border-radius:2em;padding:.06rem .45rem;
  margin-left:auto;
}
.repo-desc{font-size:12px;color:var(--muted);line-height:1.5;flex:1}
.repo-footer{display:flex;align-items:center;gap:1rem;font-size:11px;color:var(--muted)}
.repo-lang{display:flex;align-items:center;gap:.3rem}
.repo-lang-dot{width:10px;height:10px;border-radius:50%}
.repo-stars{display:flex;align-items:center;gap:.3rem}
.repo-stars svg{width:12px;height:12px;fill:var(--muted)}

/* Experience / activity feed */
.activity-list{display:flex;flex-direction:column;gap:.5rem}
.activity-item{
  display:flex;align-items:flex-start;gap:.75rem;
  padding:.85rem 1rem;
  background:var(--bg2);
  border:1px solid var(--border);
  border-radius:6px;
  font-size:12.5px;
  transition:border-color .2s;
  cursor:pointer;
}
.activity-item:hover{border-color:var(--green)}
.activity-dot{
  width:28px;height:28px;border-radius:50%;
  background:var(--green-dim);
  border:1px solid var(--green2);
  display:flex;align-items:center;justify-content:center;
  flex-shrink:0;margin-top:.1rem;
}
.activity-dot svg{width:13px;height:13px;fill:none;stroke:var(--green);stroke-width:2}
.activity-body{flex:1;min-width:0}
.activity-title{color:var(--text);font-weight:500;margin-bottom:.2rem;line-height:1.4}
.activity-title a{color:var(--teal);text-decoration:none}
.activity-title a:hover{text-decoration:underline}
.activity-sub{color:var(--muted);font-size:11.5px;line-height:1.5}
.activity-meta{color:var(--muted);font-size:11px;white-space:nowrap;margin-left:.5rem}
.activity-tags{display:flex;flex-wrap:wrap;gap:.3rem;margin-top:.4rem}
.activity-tag{
  font-size:10px;padding:.1rem .45rem;
  border:1px solid var(--border2);
  border-radius:2em;color:var(--muted);
  transition:border-color .15s,color .15s;
}
.activity-item:hover .activity-tag{border-color:var(--green);color:var(--green)}

/* Stat cards */
.stat-cards{
  display:grid;grid-template-columns:repeat(3,1fr);
  gap:.75rem;margin-bottom:1.5rem;
}
.stat-card{
  background:var(--bg2);
  border:1px solid var(--border);
  border-radius:6px;
  padding:.85rem 1rem;
  text-align:center;
}
.stat-card-num{font-size:1.6rem;font-weight:500;color:var(--green);line-height:1}
.stat-card-label{font-size:11px;color:var(--muted);margin-top:.3rem}

/* Footer */
.gh-footer{
  text-align:center;
  font-size:11px;color:var(--muted);
  padding:2rem;border-top:1px solid var(--border);
  margin-top:3rem;
}
.gh-footer a{color:var(--muted);text-decoration:none}
.gh-footer a:hover{color:var(--text)}

/* Scrollbar */
::-webkit-scrollbar{width:6px;height:6px}
::-webkit-scrollbar-track{background:var(--bg)}
::-webkit-scrollbar-thumb{background:var(--border2);border-radius:3px}
::-webkit-scrollbar-thumb:hover{background:var(--muted)}

/* Typing cursor */
.blink{animation:blink-cur .9s step-end infinite}
@keyframes blink-cur{0%,100%{opacity:1}50%{opacity:0}}

@media(max-width:900px){
  .layout{grid-template-columns:1fr;padding:1rem}
  .profile-avatar{width:180px;height:180px;margin:0 auto 1rem}
  .avatar-initials{font-size:3.5rem}
  .sidebar{display:flex;flex-direction:column;align-items:center;text-align:center}
  .profile-meta{align-items:center}
  .pinned-grid{grid-template-columns:1fr}
  .stat-cards{grid-template-columns:1fr 1fr}
  .gh-nav{display:none}
  .skills-grid{grid-template-columns:repeat(3,1fr)}
}
</style>
</head>
<body>

<!-- GITHUB HEADER -->
<header class="gh-header">
  <a href="#" class="gh-logo">
    <svg viewBox="0 0 16 16"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z"/></svg>
  </a>
  <input class="gh-search" type="text" placeholder="/ Search or jump to...">
  <nav class="gh-nav">
    <a href="#">Pull requests</a>
    <a href="#">Issues</a>
    <a href="#">Marketplace</a>
    <a href="#">Explore</a>
  </nav>
  <div class="gh-avatar-sm">SK</div>
</header>

<!-- MAIN -->
<div class="layout">

  <!-- SIDEBAR -->
  <aside class="sidebar">

    <div class="profile-avatar">
      <span class="avatar-initials">SK</span>
    </div>

    <div class="profile-name">Siddharth Killedar</div>
    <div class="profile-handle">sidkilledar</div>
    <div class="profile-bio">
      CS &amp; Statistics @ UC Davis · ML track<br>
      Building things that matter.
    </div>

    <button class="follow-btn">Follow</button>

    <div class="profile-stats">
      <span class="stat-item"><strong>847</strong> followers</span>
      <span class="stat-dot">·</span>
      <span class="stat-item"><strong>312</strong> following</span>
      <span class="stat-dot">·</span>
      <span class="stat-item"><strong>⭐ 94</strong></span>
    </div>

    <div class="profile-meta">
      <div class="meta-row">
        <svg viewBox="0 0 16 16" fill="currentColor"><path d="M8 1.5a6.5 6.5 0 100 13 6.5 6.5 0 000-13zM0 8a8 8 0 1116 0A8 8 0 010 8z"/><path d="M6.5 7.75A.75.75 0 017.25 7h1a.75.75 0 01.75.75v2.75h.25a.75.75 0 010 1.5h-2a.75.75 0 010-1.5h.25v-2h-.25a.75.75 0 01-.75-.75zM8 6a1 1 0 100-2 1 1 0 000 2z"/></svg>
        <span>Co-Founder @ Weedr · Founder @ BlendGo</span>
      </div>
      <div class="meta-row">
        <svg viewBox="0 0 16 16" fill="currentColor"><path d="M11.536 3.464a5 5 0 010 7.072L8 14.07l-3.536-3.535a5 5 0 117.072-7.072v.001zm1.06 8.132a6.5 6.5 0 10-9.192 0L8 16.5l4.596-4.904z"/></svg>
        <span>Davis, CA</span>
      </div>
      <div class="meta-row">
        <svg viewBox="0 0 16 16" fill="currentColor"><path d="M0 8a8 8 0 1116 0A8 8 0 010 8zm8-6.5a6.5 6.5 0 100 13 6.5 6.5 0 000-13z"/></svg>
        <a href="mailto:skilledar@ucdavis.edu">skilledar@ucdavis.edu</a>
      </div>
      <div class="meta-row">
        <svg viewBox="0 0 16 16" fill="currentColor"><path d="M0 8a8 8 0 1116 0A8 8 0 010 8zm8-6.5a6.5 6.5 0 100 13 6.5 6.5 0 000-13z"/></svg>
        <a href="https://linkedin.com/in/killedar" target="_blank">linkedin.com/in/killedar</a>
      </div>
      <div class="meta-row">
        <svg viewBox="0 0 16 16" fill="currentColor"><path d="M6 2.984V2h-.5a.5.5 0 000 1H6zm9-1h-.5v.984h.5a.5.5 0 000-1H15zM6 2h9v1H6V2zm-1.5.5A1.5 1.5 0 016 1h9a1.5 1.5 0 010 3H6a1.5 1.5 0 01-1.5-1.5z"/></svg>
        <span>UC Davis, graduating July 2026</span>
      </div>
    </div>

    <div class="sidebar-section-head">Top Languages</div>
    <div class="lang-bar">
      <div class="lang-seg" style="background:#3572A5;flex:35" title="Python 35%"></div>
      <div class="lang-seg" style="background:#f34b7d;flex:22" title="C/C++ 22%"></div>
      <div class="lang-seg" style="background:#00ADD8;flex:15" title="Go 15%"></div>
      <div class="lang-seg" style="background:#336791;flex:12" title="SQL 12%"></div>
      <div class="lang-seg" style="background:#e34c26;flex:8" title="HTML 8%"></div>
      <div class="lang-seg" style="background:#555;flex:8" title="Other 8%"></div>
    </div>
    <div class="lang-list">
      <div class="lang-item"><div class="lang-dot" style="background:#3572A5"></div>Python <span style="margin-left:auto">35%</span></div>
      <div class="lang-item"><div class="lang-dot" style="background:#f34b7d"></div>C / C++ <span style="margin-left:auto">22%</span></div>
      <div class="lang-item"><div class="lang-dot" style="background:#00ADD8"></div>Go <span style="margin-left:auto">15%</span></div>
      <div class="lang-item"><div class="lang-dot" style="background:#336791"></div>SQL <span style="margin-left:auto">12%</span></div>
      <div class="lang-item"><div class="lang-dot" style="background:#e34c26"></div>HTML / CSS <span style="margin-left:auto">8%</span></div>
    </div>

  </aside>

  <!-- MAIN CONTENT -->
  <main class="main">

    <!-- TABS -->
    <div class="tab-bar">
      <div class="tab active">Overview</div>
      <div class="tab">Repositories <span class="tab-count">14</span></div>
      <div class="tab">Projects <span class="tab-count">5</span></div>
      <div class="tab">Stars <span class="tab-count">94</span></div>
    </div>

    <!-- README -->
    <div class="readme-box">
      <div class="readme-header">
        <span class="file-icon">▶</span>
        sidkilledar<span style="color:var(--border2)">/</span>sidkilledar
        <span style="margin-left:.5rem">README.md</span>
      </div>
      <div class="readme-body">

        <div class="rm-h1">
          Hey, I'm Siddharth <span class="rm-wave">👋</span>
          <span class="rm-badge badge-green">● Open to opportunities</span>
        </div>

        <div style="display:flex;flex-wrap:wrap;gap:.4rem;margin:.75rem 0 1rem">
          <span class="rm-badge badge-blue">UC Davis '26</span>
          <span class="rm-badge badge-orange">CS + Statistics</span>
          <span class="rm-badge badge-purple">ML Track</span>
          <span class="rm-badge badge-green">Davis, CA</span>
        </div>

        <p class="rm-p">
          Fourth-year <strong>CS &amp; Statistics</strong> student building at the intersection of research and real-world impact.
          From AI platforms that catch illegal invasive plant sales to IoT vending systems — I ship things that matter.
          Currently deep in <strong>deep learning</strong>, <strong>computer vision</strong>, and <strong>startup building</strong>.
        </p>

        <hr class="rm-divider">

        <div class="rm-h2">whoami</div>
        <div class="code-block">
<span class="c-key">const</span> <span class="c-fn">siddharth</span> <span class="c-bracket">=</span> <span class="c-bracket">{</span>
  <span class="c-key">name</span><span class="c-bracket">:</span>       <span class="c-str">"Siddharth Killedar"</span><span class="c-bracket">,</span>
  <span class="c-key">university</span><span class="c-bracket">:</span> <span class="c-str">"UC Davis"</span><span class="c-bracket">,</span>
  <span class="c-key">degree</span><span class="c-bracket">:</span>    <span class="c-bracket">[</span><span class="c-str">"B.S. Computer Science"</span><span class="c-bracket">,</span> <span class="c-str">"B.S. Statistics (ML)"</span><span class="c-bracket">],</span>
  <span class="c-key">focus</span><span class="c-bracket">:</span>     <span class="c-bracket">[</span><span class="c-str">"Deep Learning"</span><span class="c-bracket">,</span> <span class="c-str">"Computer Vision"</span><span class="c-bracket">,</span> <span class="c-str">"NLP"</span><span class="c-bracket">],</span>
  <span class="c-key">building</span><span class="c-bracket">:</span>  <span class="c-bracket">[</span><span class="c-str">"Weedr"</span><span class="c-bracket">,</span> <span class="c-str">"BlendGo"</span><span class="c-bracket">],</span>
  <span class="c-key">email</span><span class="c-bracket">:</span>     <span class="c-str">"skilledar@ucdavis.edu"</span><span class="c-bracket">,</span>
  <span class="c-key">phone</span><span class="c-bracket">:</span>     <span class="c-str">"(279) 600-9753"</span><span class="c-bracket">,</span>
  <span class="c-key">grad</span><span class="c-bracket">:</span>      <span class="c-str">"July 2026"</span><span class="c-bracket">,</span>
  <span class="c-comment">// always open to ML/AI roles & research</span>
<span class="c-bracket">};</span>
        </div>

        <hr class="rm-divider">

        <div class="rm-h2">🔧 Tech Stack</div>
        <div class="skills-grid">
          <div class="skill-chip"><div class="dot" style="background:#3572A5"></div>Python</div>
          <div class="skill-chip"><div class="dot" style="background:#f34b7d"></div>C / C++</div>
          <div class="skill-chip"><div class="dot" style="background:#00ADD8"></div>Go</div>
          <div class="skill-chip"><div class="dot" style="background:#336791"></div>SQL</div>
          <div class="skill-chip"><div class="dot" style="background:#ee4c2c"></div>PyTorch</div>
          <div class="skill-chip"><div class="dot" style="background:#f7931e"></div>Scikit-learn</div>
          <div class="skill-chip"><div class="dot" style="background:#150458"></div>Pandas</div>
          <div class="skill-chip"><div class="dot" style="background:#ff9900"></div>HuggingFace</div>
          <div class="skill-chip"><div class="dot" style="background:#00b4d8"></div>LangChain</div>
          <div class="skill-chip"><div class="dot" style="background:#5c3ee8"></div>OpenCV</div>
          <div class="skill-chip"><div class="dot" style="background:#f05032"></div>Git</div>
          <div class="skill-chip"><div class="dot" style="background:#2496ed"></div>Docker</div>
          <div class="skill-chip"><div class="dot" style="background:#000"></div>Flask</div>
          <div class="skill-chip"><div class="dot" style="background:#43b02a"></div>Selenium</div>
          <div class="skill-chip"><div class="dot" style="background:#fcc624"></div>Linux</div>
          <div class="skill-chip"><div class="dot" style="background:#0194e2"></div>MLflow</div>
        </div>

        <hr class="rm-divider">

        <div class="rm-h2">🌱 Currently Building</div>
        <div class="code-block">
<span class="c-comment"># Weedr — Jan 2025 → Present</span>
<span class="c-comment"># Winner: Best Pitch (Climate Innovation) & Audience Choice — UC Davis PLASMA</span>
<span class="c-key">def</span> <span class="c-fn">detect_invasive_species</span><span class="c-bracket">(</span>marketplace_listings<span class="c-bracket">):</span>
    pipeline <span class="c-bracket">=</span> scrape_3_plus_marketplaces<span class="c-bracket">()</span>
    flagged  <span class="c-bracket">=</span> ai_classifier<span class="c-bracket">(</span>pipeline<span class="c-bracket">)</span>
    <span class="c-key">return</span> compliance_report<span class="c-bracket">(</span>flagged<span class="c-bracket">)</span>  <span class="c-comment"># real-time, automated</span>

<span class="c-comment"># BlendGo — Nov 2025 → Present</span>
<span class="c-key">class</span> <span class="c-fn">SmartVendingSystem</span><span class="c-bracket">:</span>
    features <span class="c-bracket">=</span> <span class="c-bracket">[</span><span class="c-str">"IoT sensors"</span><span class="c-bracket">,</span> <span class="c-str">"recipe customization"</span><span class="c-bracket">,</span>
               <span class="c-str">"inventory tracking"</span><span class="c-bracket">,</span> <span class="c-str">"automated order processing"</span><span class="c-bracket">]</span>
    product  <span class="c-bracket">=</span> <span class="c-str">"customizable protein shakes"</span>
        </div>

      </div>
    </div>

    <!-- STAT CARDS -->
    <div class="stat-cards">
      <div class="stat-card">
        <div class="stat-card-num">200K+</div>
        <div class="stat-card-label">Records processed</div>
      </div>
      <div class="stat-card">
        <div class="stat-card-num">94%</div>
        <div class="stat-card-label">Model accuracy</div>
      </div>
      <div class="stat-card">
        <div class="stat-card-num">3+</div>
        <div class="stat-card-label">Pitch awards won</div>
      </div>
    </div>

    <!-- PINNED REPOS -->
    <div style="font-size:13px;color:var(--text);margin-bottom:.75rem;font-weight:500">
      📌 Pinned repositories
    </div>
    <div class="pinned-grid">

      <a class="repo-card" href="#">
        <div class="repo-card-header">
          <span class="repo-icon"><svg viewBox="0 0 16 16" fill="currentColor"><path d="M2 2.5A2.5 2.5 0 014.5 0h8.75a.75.75 0 01.75.75v12.5a.75.75 0 01-.75.75h-2.5a.75.75 0 110-1.5h1.75v-2h-8a1 1 0 00-.714 1.7.75.75 0 01-1.072 1.05A2.495 2.495 0 012 11.5v-9zm10.5-1V9h-8c-.356 0-.694.074-1 .208V2.5a1 1 0 011-1h8z"/></svg></span>
          <span class="repo-name">weedr</span>
          <span class="repo-visibility">Public</span>
        </div>
        <div class="repo-desc">AI-driven platform detecting illegal invasive plant species across e-commerce marketplaces. Real-time scraping + compliance reports.</div>
        <div class="repo-footer">
          <span class="repo-lang"><span class="repo-lang-dot" style="background:#3572A5"></span>Python</span>
          <span class="repo-stars"><svg viewBox="0 0 16 16"><path d="M8 .25a.75.75 0 01.673.418l1.882 3.815 4.21.612a.75.75 0 01.416 1.279l-3.046 2.97.719 4.192a.75.75 0 01-1.088.791L8 12.347l-3.766 1.98a.75.75 0 01-1.088-.79l.72-4.194L.818 6.374a.75.75 0 01.416-1.28l4.21-.611L7.327.668A.75.75 0 018 .25z"/></svg>28</span>
          <span style="margin-left:auto;color:var(--muted)">Jan 2025</span>
        </div>
      </a>

      <a class="repo-card" href="#">
        <div class="repo-card-header">
          <span class="repo-icon"><svg viewBox="0 0 16 16" fill="currentColor"><path d="M2 2.5A2.5 2.5 0 014.5 0h8.75a.75.75 0 01.75.75v12.5a.75.75 0 01-.75.75h-2.5a.75.75 0 110-1.5h1.75v-2h-8a1 1 0 00-.714 1.7.75.75 0 01-1.072 1.05A2.495 2.495 0 012 11.5v-9zm10.5-1V9h-8c-.356 0-.694.074-1 .208V2.5a1 1 0 011-1h8z"/></svg></span>
          <span class="repo-name">brain-tumor-classifier</span>
          <span class="repo-visibility">Public</span>
        </div>
        <div class="repo-desc">CNN-based brain tumor classification on MRI data. 94% accuracy via data augmentation + hyperparameter tuning with PyTorch.</div>
        <div class="repo-footer">
          <span class="repo-lang"><span class="repo-lang-dot" style="background:#3572A5"></span>Python</span>
          <span class="repo-stars"><svg viewBox="0 0 16 16" fill="currentColor"><path d="M8 .25a.75.75 0 01.673.418l1.882 3.815 4.21.612a.75.75 0 01.416 1.279l-3.046 2.97.719 4.192a.75.75 0 01-1.088.791L8 12.347l-3.766 1.98a.75.75 0 01-1.088-.79l.72-4.194L.818 6.374a.75.75 0 01.416-1.28l4.21-.611L7.327.668A.75.75 0 018 .25z"/></svg>41</span>
        </div>
      </a>

      <a class="repo-card" href="#">
        <div class="repo-card-header">
          <span class="repo-icon"><svg viewBox="0 0 16 16" fill="currentColor"><path d="M2 2.5A2.5 2.5 0 014.5 0h8.75a.75.75 0 01.75.75v12.5a.75.75 0 01-.75.75h-2.5a.75.75 0 110-1.5h1.75v-2h-8a1 1 0 00-.714 1.7.75.75 0 01-1.072 1.05A2.495 2.495 0 012 11.5v-9zm10.5-1V9h-8c-.356 0-.694.074-1 .208V2.5a1 1 0 011-1h8z"/></svg></span>
          <span class="repo-name">unix-shell</span>
          <span class="repo-visibility">Public</span>
        </div>
        <div class="repo-desc">Custom Unix-like shell in C. Supports fork(), exec(), piping, I/O redirection, and background processes via low-level syscalls.</div>
        <div class="repo-footer">
          <span class="repo-lang"><span class="repo-lang-dot" style="background:#555555"></span>C</span>
          <span class="repo-stars"><svg viewBox="0 0 16 16" fill="currentColor"><path d="M8 .25a.75.75 0 01.673.418l1.882 3.815 4.21.612a.75.75 0 01.416 1.279l-3.046 2.97.719 4.192a.75.75 0 01-1.088.791L8 12.347l-3.766 1.98a.75.75 0 01-1.088-.79l.72-4.194L.818 6.374a.75.75 0 01.416-1.28l4.21-.611L7.327.668A.75.75 0 018 .25z"/></svg>17</span>
        </div>
      </a>

      <a class="repo-card" href="#">
        <div class="repo-card-header">
          <span class="repo-icon"><svg viewBox="0 0 16 16" fill="currentColor"><path d="M2 2.5A2.5 2.5 0 014.5 0h8.75a.75.75 0 01.75.75v12.5a.75.75 0 01-.75.75h-2.5a.75.75 0 110-1.5h1.75v-2h-8a1 1 0 00-.714 1.7.75.75 0 01-1.072 1.05A2.495 2.495 0 012 11.5v-9zm10.5-1V9h-8c-.356 0-.694.074-1 .208V2.5a1 1 0 011-1h8z"/></svg></span>
          <span class="repo-name">ai-risk-analysis</span>
          <span class="repo-visibility">Public</span>
        </div>
        <div class="repo-desc">Property hazard scoring model. Processed 200K+ records across 58 CA counties from FEMA + weather data. Used at HouseSnap AI.</div>
        <div class="repo-footer">
          <span class="repo-lang"><span class="repo-lang-dot" style="background:#3572A5"></span>Python</span>
          <span class="repo-stars"><svg viewBox="0 0 16 16" fill="currentColor"><path d="M8 .25a.75.75 0 01.673.418l1.882 3.815 4.21.612a.75.75 0 01.416 1.279l-3.046 2.97.719 4.192a.75.75 0 01-1.088.791L8 12.347l-3.766 1.98a.75.75 0 01-1.088-.79l.72-4.194L.818 6.374a.75.75 0 01.416-1.28l4.21-.611L7.327.668A.75.75 0 018 .25z"/></svg>23</span>
        </div>
      </a>

      <a class="repo-card" href="#">
        <div class="repo-card-header">
          <span class="repo-icon"><svg viewBox="0 0 16 16" fill="currentColor"><path d="M2 2.5A2.5 2.5 0 014.5 0h8.75a.75.75 0 01.75.75v12.5a.75.75 0 01-.75.75h-2.5a.75.75 0 110-1.5h1.75v-2h-8a1 1 0 00-.714 1.7.75.75 0 01-1.072 1.05A2.495 2.495 0 012 11.5v-9zm10.5-1V9h-8c-.356 0-.694.074-1 .208V2.5a1 1 0 011-1h8z"/></svg></span>
          <span class="repo-name">blendgo-backend</span>
          <span class="repo-visibility">Private</span>
        </div>
        <div class="repo-desc">IoT backend for BlendGo smart vending. Inventory tracking, recipe customization engine, automated order processing.</div>
        <div class="repo-footer">
          <span class="repo-lang"><span class="repo-lang-dot" style="background:#3572A5"></span>Python</span>
          <span class="repo-stars"><svg viewBox="0 0 16 16" fill="currentColor"><path d="M8 .25a.75.75 0 01.673.418l1.882 3.815 4.21.612a.75.75 0 01.416 1.279l-3.046 2.97.719 4.192a.75.75 0 01-1.088.791L8 12.347l-3.766 1.98a.75.75 0 01-1.088-.79l.72-4.194L.818 6.374a.75.75 0 01.416-1.28l4.21-.611L7.327.668A.75.75 0 018 .25z"/></svg>—</span>
        </div>
      </a>

      <a class="repo-card" href="#">
        <div class="repo-card-header">
          <span class="repo-icon"><svg viewBox="0 0 16 16" fill="currentColor"><path d="M2 2.5A2.5 2.5 0 014.5 0h8.75a.75.75 0 01.75.75v12.5a.75.75 0 01-.75.75h-2.5a.75.75 0 110-1.5h1.75v-2h-8a1 1 0 00-.714 1.7.75.75 0 01-1.072 1.05A2.495 2.495 0 012 11.5v-9zm10.5-1V9h-8c-.356 0-.694.074-1 .208V2.5a1 1 0 011-1h8z"/></svg></span>
          <span class="repo-name">weed-trait-identifier</span>
          <span class="repo-visibility">Public</span>
        </div>
        <div class="repo-desc">Trait-based plant identification tool. 1,400+ CA species, matching algorithm via 6–7 morphological traits. UC Davis research project.</div>
        <div class="repo-footer">
          <span class="repo-lang"><span class="repo-lang-dot" style="background:#3572A5"></span>Python</span>
          <span class="repo-stars"><svg viewBox="0 0 16 16" fill="currentColor"><path d="M8 .25a.75.75 0 01.673.418l1.882 3.815 4.21.612a.75.75 0 01.416 1.279l-3.046 2.97.719 4.192a.75.75 0 01-1.088.791L8 12.347l-3.766 1.98a.75.75 0 01-1.088-.79l.72-4.194L.818 6.374a.75.75 0 01.416-1.28l4.21-.611L7.327.668A.75.75 0 018 .25z"/></svg>9</span>
        </div>
      </a>

    </div>

    <!-- CONTRIBUTION GRAPH -->
    <div class="contrib-section">
      <div class="contrib-header">
        <span><strong>847</strong> contributions in the last year</span>
        <span>Contribution settings ▾</span>
      </div>
      <div class="contrib-grid-wrap">
        <div class="contrib-grid" id="contribGrid"></div>
        <div class="contrib-months">
          <span>Apr</span><span>May</span><span>Jun</span><span>Jul</span><span>Aug</span>
          <span>Sep</span><span>Oct</span><span>Nov</span><span>Dec</span><span>Jan</span>
          <span>Feb</span><span>Mar</span>
        </div>
      </div>
    </div>

    <!-- EXPERIENCE ACTIVITY FEED -->
    <div style="font-size:13px;color:var(--text);margin-bottom:.75rem;font-weight:500">
      💼 Experience &amp; Activity
    </div>
    <div class="activity-list">

      <div class="activity-item">
        <div class="activity-dot"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"/><path d="M12 1v4M12 19v4M4.22 4.22l2.83 2.83M16.95 16.95l2.83 2.83M1 12h4M19 12h4M4.22 19.78l2.83-2.83M16.95 7.05l2.83-2.83"/></svg></div>
        <div class="activity-body">
          <div class="activity-title">Co-Founder &amp; CEO — <a href="#">Weedr</a></div>
          <div class="activity-sub">Built AI platform detecting illegal invasive plant sales across 3+ marketplaces. Won Best Pitch &amp; Audience Choice at UC Davis PLASMA.</div>
          <div class="activity-tags">
            <span class="activity-tag">Python</span><span class="activity-tag">Web Scraping</span><span class="activity-tag">AI Detection</span><span class="activity-tag">Flask</span>
          </div>
        </div>
        <div class="activity-meta">Jan '25 →</div>
      </div>

      <div class="activity-item">
        <div class="activity-dot"><svg viewBox="0 0 24 24"><path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/></svg></div>
        <div class="activity-body">
          <div class="activity-title">Founder — <a href="#">BlendGo</a></div>
          <div class="activity-sub">IoT-enabled smart vending for customizable protein shakes. Designed hardware integration, inventory tracking, and order processing backend.</div>
          <div class="activity-tags">
            <span class="activity-tag">IoT</span><span class="activity-tag">Python</span><span class="activity-tag">Backend</span>
          </div>
        </div>
        <div class="activity-meta">Nov '25 →</div>
      </div>

      <div class="activity-item">
        <div class="activity-dot"><svg viewBox="0 0 24 24"><path d="M22 11.08V12a10 10 0 11-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg></div>
        <div class="activity-body">
          <div class="activity-title">Undergraduate Researcher — Weed Science · <a href="#">UC Davis</a></div>
          <div class="activity-sub">Trait-based weed identification tool across 1,400+ California species. Matching algorithm using 6–7 morphological traits.</div>
          <div class="activity-tags">
            <span class="activity-tag">Python</span><span class="activity-tag">Algorithms</span><span class="activity-tag">Data Science</span>
          </div>
        </div>
        <div class="activity-meta">Jan '26 →</div>
      </div>

      <div class="activity-item">
        <div class="activity-dot"><svg viewBox="0 0 24 24"><rect x="2" y="3" width="20" height="14" rx="2"/><line x1="8" y1="21" x2="16" y2="21"/><line x1="12" y1="17" x2="12" y2="21"/></svg></div>
        <div class="activity-body">
          <div class="activity-title">ML Engineering Intern — <a href="#">HouseSnap AI</a></div>
          <div class="activity-sub">Automated pipelines for 10yr FEMA + weather data across 58 CA counties. Engineered 200K+ records into county-level hazard scoring for real estate.</div>
          <div class="activity-tags">
            <span class="activity-tag">Python</span><span class="activity-tag">Pandas</span><span class="activity-tag">Feature Engineering</span><span class="activity-tag">MLflow</span>
          </div>
        </div>
        <div class="activity-meta">Apr–Aug '24</div>
      </div>

      <div class="activity-item">
        <div class="activity-dot"><svg viewBox="0 0 24 24"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87M16 3.13a4 4 0 010 7.75"/></svg></div>
        <div class="activity-body">
          <div class="activity-title">Financial Software Intern — <a href="#">AEW · Hyderabad</a></div>
          <div class="activity-sub">Built financial software with Python, Django, React — cut manual processing by 50%. CV pipeline for receipt data extraction + inventory integration.</div>
          <div class="activity-tags">
            <span class="activity-tag">Python</span><span class="activity-tag">Django</span><span class="activity-tag">React</span><span class="activity-tag">OpenCV</span>
          </div>
        </div>
        <div class="activity-meta">Jun–Sep '23</div>
      </div>

      <div class="activity-item">
        <div class="activity-dot"><svg viewBox="0 0 24 24"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg></div>
        <div class="activity-body">
          <div class="activity-title">Lead External Director — <a href="#">HackDavis</a></div>
          <div class="activity-sub">Partnerships &amp; sponsorships for 800+ participant hackathon. Collaborated with 35+ directors on UC Davis's flagship technical event.</div>
          <div class="activity-tags">
            <span class="activity-tag">Leadership</span><span class="activity-tag">Sponsorships</span>
          </div>
        </div>
        <div class="activity-meta">'23 →</div>
      </div>

      <div class="activity-item">
        <div class="activity-dot"><svg viewBox="0 0 24 24"><path d="M2 3h6a4 4 0 014 4v14a3 3 0 00-3-3H2z"/><path d="M22 3h-6a4 4 0 00-4 4v14a3 3 0 013-3h7z"/></svg></div>
        <div class="activity-body">
          <div class="activity-title">Teaching Intern — <a href="#">COSMOS Program · UC Davis</a></div>
          <div class="activity-sub">Mentored high school students in programming and robotics. Delivered lessons on C, Python, and computer simulations.</div>
          <div class="activity-tags">
            <span class="activity-tag">C</span><span class="activity-tag">Python</span><span class="activity-tag">Robotics</span>
          </div>
        </div>
        <div class="activity-meta">Jun–Aug '24</div>
      </div>

      <div class="activity-item">
        <div class="activity-dot"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg></div>
        <div class="activity-body">
          <div class="activity-title">Technical Lead — <a href="#">Google Developer Student Club · UC Davis</a></div>
          <div class="activity-sub">Led a team of 5. Quarterly presentations with flawless completion rate. Critical code fixes improving functionality and UX.</div>
          <div class="activity-tags">
            <span class="activity-tag">Leadership</span><span class="activity-tag">JavaScript</span><span class="activity-tag">Python</span>
          </div>
        </div>
        <div class="activity-meta">'22–'23</div>
      </div>

    </div>

  </main>
</div>

<footer class="gh-footer">
  <div>© 2025 Siddharth Killedar · <a href="mailto:skilledar@ucdavis.edu">skilledar@ucdavis.edu</a> · <a href="https://linkedin.com/in/killedar" target="_blank">LinkedIn</a> · UC Davis CS &amp; Statistics</div>
</footer>

<script>
// Generate contribution grid
const grid = document.getElementById('contribGrid');
const levels = [0,0,0,1,1,1,2,2,3,4];
const classMap = ['','l1','l2','l3','l4'];

// Create 52 weeks × 7 days
for(let w = 0; w < 52; w++){
  const week = document.createElement('div');
  week.className = 'contrib-week';
  for(let d = 0; d < 7; d++){
    const day = document.createElement('div');
    // Bias toward higher activity in recent months
    const recency = w / 52;
    const rand = Math.random();
    let lvl = 0;
    if(rand > 0.45) lvl = 1;
    if(rand > 0.65) lvl = 2;
    if(rand > 0.8 && recency > 0.3) lvl = 3;
    if(rand > 0.92 && recency > 0.5) lvl = 4;
    day.className = 'contrib-day' + (lvl ? ' ' + classMap[lvl] : '');
    week.appendChild(day);
  }
  grid.appendChild(week);
}

// Tab switching (visual only)
document.querySelectorAll('.tab').forEach(tab => {
  tab.addEventListener('click', () => {
    document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
    tab.classList.add('active');
  });
});
</script>
</body>
</html>
