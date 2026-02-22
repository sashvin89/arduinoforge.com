
<!DOCTYPE html><html lang="en" data-theme="dark"><head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>ArduinoForge – Build Mechanical Projects with Arduino Uno</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
<style>
/* ===== VARIABLES ===== */
:root {
  --bg: #050b18;
  --bg2: #0a1628;
  --bg3: #0d1f3c;
  --card: rgba(10,22,40,0.85);
  --glass: rgba(0,200,255,0.05);
  --border: rgba(0,200,255,0.15);
  --neon: #00c8ff;
  --neon2: #00ff9d;
  --neon3: #7c3aed;
  --text: #e8f4ff;
  --text2: #7a9ab5;
  --text3: #4a6a85;
  --grad: linear-gradient(135deg,#00c8ff,#00ff9d);
  --grad2: linear-gradient(135deg,#0a1628,#0d2040);
  --shadow: 0 0 30px rgba(0,200,255,0.15);
  --radius: 18px;
  --radius-sm: 10px;
}
[data-theme="light"] {
  --bg: #f0f7ff;
  --bg2: #e4eeff;
  --bg3: #dce8ff;
  --card: rgba(255,255,255,0.9);
  --glass: rgba(0,100,200,0.05);
  --border: rgba(0,100,200,0.18);
  --text: #0a1628;
  --text2: #2a4a6a;
  --text3: #5a7a9a;
  --grad2: linear-gradient(135deg,#e4eeff,#dce8ff);
  --shadow: 0 4px 30px rgba(0,100,200,0.12);
}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0;}
html{scroll-behavior:smooth;}
body{font-family:'Poppins',sans-serif;background:var(--bg);color:var(--text);overflow-x:hidden;line-height:1.6;transition:background .4s,color .4s;}
::-webkit-scrollbar{width:5px;}
::-webkit-scrollbar-track{background:var(--bg);}
::-webkit-scrollbar-thumb{background:var(--neon);border-radius:3px;}
a{text-decoration:none;color:inherit;}
button{cursor:pointer;font-family:'Poppins',sans-serif;border:none;}
img{max-width:100%;display:block;}

/* ===== NAV ===== */
nav{position:fixed;top:0;left:0;right:0;z-index:1000;padding:0 40px;height:70px;display:flex;align-items:center;justify-content:space-between;background:rgba(5,11,24,0.85);backdrop-filter:blur(20px);border-bottom:1px solid var(--border);transition:background .4s;}
[data-theme="light"] nav{background:rgba(240,247,255,0.88);}
.nav-logo{display:flex;align-items:center;gap:10px;font-size:1.25rem;font-weight:800;background:var(--grad);-webkit-background-clip:text;-webkit-text-fill-color:transparent;}
.nav-logo svg{width:32px;height:32px;}
.nav-links{display:flex;gap:28px;align-items:center;}
.nav-links a{font-size:.88rem;font-weight:500;color:var(--text2);transition:color .2s;}
.nav-links a:hover{color:var(--neon);}
.nav-right{display:flex;align-items:center;gap:14px;}
.search-wrap{position:relative;display:flex;align-items:center;}
.search-wrap input{background:var(--glass);border:1px solid var(--border);border-radius:50px;padding:7px 16px 7px 36px;font-size:.83rem;color:var(--text);font-family:'Poppins',sans-serif;width:180px;outline:none;transition:width .3s,border-color .3s;}
.search-wrap input:focus{width:240px;border-color:var(--neon);}
.search-wrap input::placeholder{color:var(--text3);}
.search-icon{position:absolute;left:11px;color:var(--text3);font-size:.85rem;}
.theme-btn{width:42px;height:24px;border-radius:12px;background:var(--bg3);border:1px solid var(--border);position:relative;cursor:pointer;transition:.3s;}
.theme-btn::after{content:'';position:absolute;top:3px;left:3px;width:18px;height:18px;border-radius:50%;background:var(--grad);transition:transform .3s;}
[data-theme="light"] .theme-btn::after{transform:translateX(18px);}
.nav-cta{padding:8px 20px;border-radius:50px;background:var(--grad);color:#000;font-size:.83rem;font-weight:700;transition:transform .2s,box-shadow .2s;}
.nav-cta:hover{transform:translateY(-2px);box-shadow:0 6px 20px rgba(0,200,255,.35);}
.hamburger{display:none;flex-direction:column;gap:5px;cursor:pointer;}
.hamburger span{width:24px;height:2px;background:var(--text);border-radius:2px;transition:.3s;}

/* ===== MOBILE MENU ===== */
.mobile-nav{display:none;position:fixed;top:70px;left:0;right:0;background:var(--bg2);border-bottom:1px solid var(--border);z-index:999;flex-direction:column;gap:0;padding:12px 0;}
.mobile-nav.open{display:flex;}
.mobile-nav a{padding:12px 28px;font-size:.95rem;color:var(--text2);border-bottom:1px solid var(--border);}

/* ===== HERO ===== */
.hero{min-height:100vh;display:flex;align-items:center;justify-content:center;text-align:center;padding:100px 24px 60px;position:relative;overflow:hidden;}
.hero-bg{position:absolute;inset:0;z-index:0;}
.hero-bg canvas{position:absolute;inset:0;width:100%;height:100%;}
.hero-glow{position:absolute;width:600px;height:600px;border-radius:50%;background:radial-gradient(circle,rgba(0,200,255,.12) 0%,transparent 70%);top:50%;left:50%;transform:translate(-50%,-50%);pointer-events:none;}
.hero-content{position:relative;z-index:1;max-width:820px;}
.hero-badge{display:inline-flex;align-items:center;gap:8px;padding:6px 18px;border-radius:50px;background:var(--glass);border:1px solid var(--border);font-size:.78rem;font-weight:600;color:var(--neon);margin-bottom:26px;backdrop-filter:blur(10px);}
.hero-badge::before{content:'';width:8px;height:8px;border-radius:50%;background:var(--neon2);animation:blink 2s infinite;}
@keyframes blink{0%,100%{opacity:1}50%{opacity:.3}}
.hero h1{font-size:clamp(2.2rem,6vw,4.2rem);font-weight:900;line-height:1.1;margin-bottom:22px;letter-spacing:-.02em;}
.hero h1 .hl{background:var(--grad);-webkit-background-clip:text;-webkit-text-fill-color:transparent;}
.hero p{font-size:clamp(.95rem,2vw,1.15rem);color:var(--text2);max-width:580px;margin:0 auto 40px;}
.hero-btns{display:flex;gap:16px;justify-content:center;flex-wrap:wrap;}
.btn-neon{padding:14px 34px;border-radius:50px;background:var(--grad);color:#000;font-weight:700;font-size:1rem;position:relative;overflow:hidden;transition:transform .25s,box-shadow .25s;}
.btn-neon::after{content:'';position:absolute;inset:0;background:rgba(255,255,255,.15);opacity:0;transition:opacity .25s;}
.btn-neon:hover{transform:translateY(-3px);box-shadow:0 10px 35px rgba(0,200,255,.4);}
.btn-neon:hover::after{opacity:1;}
.btn-outline{padding:13px 32px;border-radius:50px;border:1.5px solid var(--neon);color:var(--neon);background:transparent;font-weight:600;font-size:1rem;transition:all .25s;}
.btn-outline:hover{background:rgba(0,200,255,.1);box-shadow:0 0 20px rgba(0,200,255,.2);}
.hero-stats{display:flex;gap:40px;justify-content:center;margin-top:56px;flex-wrap:wrap;}
.hero-stat{}
.stat-num{font-size:1.9rem;font-weight:900;background:var(--grad);-webkit-background-clip:text;-webkit-text-fill-color:transparent;}
.stat-lbl{font-size:.8rem;color:var(--text3);font-weight:500;}

/* ===== SECTIONS ===== */
section{position:relative;z-index:1;}
.sec-inner{max-width:1200px;margin:0 auto;padding:0 24px;}
.sec-hdr{text-align:center;margin-bottom:56px;}
.sec-tag{display:inline-block;padding:5px 16px;border-radius:20px;font-size:.75rem;font-weight:700;letter-spacing:.08em;background:rgba(0,200,255,.1);color:var(--neon);border:1px solid rgba(0,200,255,.2);margin-bottom:16px;text-transform:uppercase;}
.sec-hdr h2{font-size:clamp(1.7rem,3.5vw,2.8rem);font-weight:800;line-height:1.2;margin-bottom:14px;}
.sec-hdr h2 .hl{background:var(--grad);-webkit-background-clip:text;-webkit-text-fill-color:transparent;}
.sec-hdr p{color:var(--text2);max-width:500px;margin:0 auto;font-size:.95rem;}

/* ===== FILTERS ===== */
.projects{padding:90px 0;}
.filter-bar{display:flex;gap:10px;justify-content:center;flex-wrap:wrap;margin-bottom:42px;}
.filter-btn{padding:8px 22px;border-radius:50px;border:1.5px solid var(--border);background:transparent;color:var(--text2);font-size:.83rem;font-weight:600;transition:all .2s;cursor:pointer;}
.filter-btn.active,.filter-btn:hover{border-color:var(--neon);color:var(--neon);background:rgba(0,200,255,.08);}

/* ===== PROJECT GRID ===== */
.projects-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(320px,1fr));gap:24px;}
.proj-card{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);overflow:hidden;transition:transform .3s,box-shadow .3s,border-color .3s;cursor:pointer;position:relative;}
.proj-card:hover{transform:translateY(-8px);box-shadow:var(--shadow),0 0 0 1px rgba(0,200,255,.25);border-color:rgba(0,200,255,.3);}
.proj-card::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:var(--grad);opacity:0;transition:opacity .3s;}
.proj-card:hover::before{opacity:1;}
.proj-img{width:100%;height:190px;object-fit:cover;position:relative;overflow:hidden;display:flex;align-items:center;justify-content:center;}
.proj-img-bg{width:100%;height:190px;display:flex;align-items:center;justify-content:center;font-size:5rem;background:var(--bg3);position:relative;overflow:hidden;}
.proj-img-bg::after{content:'';position:absolute;inset:0;background:linear-gradient(135deg,rgba(0,200,255,.08),rgba(0,255,157,.05));}
.proj-body{padding:20px 22px 24px;}
.proj-badges{display:flex;gap:8px;margin-bottom:10px;flex-wrap:wrap;}
.badge{padding:3px 12px;border-radius:20px;font-size:.7rem;font-weight:700;}
.badge-beginner{background:rgba(0,255,157,.12);color:#00ff9d;border:1px solid rgba(0,255,157,.25);}
.badge-intermediate{background:rgba(0,200,255,.12);color:#00c8ff;border:1px solid rgba(0,200,255,.25);}
.badge-advanced{background:rgba(124,58,237,.15);color:#a78bfa;border:1px solid rgba(124,58,237,.3);}
.badge-cat{background:rgba(255,255,255,.06);color:var(--text2);border:1px solid var(--border);}
.proj-body h3{font-size:1.05rem;font-weight:700;margin-bottom:8px;}
.proj-body p{font-size:.85rem;color:var(--text2);line-height:1.6;margin-bottom:16px;}
.proj-footer{display:flex;align-items:center;justify-content:space-between;}
.proj-stars{color:#fbbf24;font-size:.85rem;}
.view-btn{padding:8px 20px;border-radius:50px;background:var(--grad);color:#000;font-size:.8rem;font-weight:700;transition:transform .2s,box-shadow .2s;}
.view-btn:hover{transform:scale(1.05);box-shadow:0 4px 16px rgba(0,200,255,.3);}

/* ===== HOW IT WORKS ===== */
.how{padding:90px 0;background:var(--grad2);}
.steps{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:32px;position:relative;}
.steps::before{content:'';position:absolute;top:50px;left:calc(16.6% + 28px);right:calc(16.6% + 28px);height:1px;background:linear-gradient(90deg,transparent,var(--neon),transparent);pointer-events:none;}
.step{text-align:center;padding:36px 28px;background:var(--card);border:1px solid var(--border);border-radius:var(--radius);transition:transform .3s,box-shadow .3s;}
.step:hover{transform:translateY(-6px);box-shadow:var(--shadow);}
.step-icon{width:70px;height:70px;border-radius:50%;margin:0 auto 20px;display:flex;align-items:center;justify-content:center;font-size:2rem;background:var(--grad);position:relative;}
.step-icon .step-num{position:absolute;top:-4px;right:-4px;width:22px;height:22px;border-radius:50%;background:var(--bg);border:2px solid var(--neon);font-size:.7rem;font-weight:800;display:flex;align-items:center;justify-content:center;color:var(--neon);}
.step h3{font-size:1.05rem;font-weight:700;margin-bottom:10px;}
.step p{font-size:.88rem;color:var(--text2);}

/* ===== WHY ===== */
.why{padding:90px 0;}
.why-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:24px;}
.why-card{padding:34px 28px;background:var(--card);border:1px solid var(--border);border-radius:var(--radius);transition:all .3s;text-align:center;}
.why-card:hover{border-color:rgba(0,200,255,.3);box-shadow:var(--shadow);transform:translateY(-5px);}
.why-icon{font-size:2.5rem;margin-bottom:18px;}
.why-card h3{font-size:1rem;font-weight:700;margin-bottom:10px;}
.why-card p{font-size:.86rem;color:var(--text2);line-height:1.65;}

/* ===== CTA ===== */
.cta-sec{padding:90px 24px;text-align:center;}
.cta-box{max-width:680px;margin:0 auto;padding:64px 48px;background:var(--card);border:1px solid rgba(0,200,255,.2);border-radius:24px;position:relative;overflow:hidden;}
.cta-box::before{content:'';position:absolute;inset:0;background:radial-gradient(ellipse 80% 50% at 50% 0%,rgba(0,200,255,.1),transparent);pointer-events:none;}
.cta-box h2{font-size:clamp(1.8rem,4vw,2.8rem);font-weight:900;margin-bottom:16px;}
.cta-box p{color:var(--text2);margin-bottom:34px;font-size:.95rem;}

/* ===== AI ASSISTANT ===== */
.ai-sec{padding:90px 0;background:var(--grad2);}
.ai-container{display:grid;grid-template-columns:1fr 1fr;gap:48px;align-items:center;}
.ai-chat{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);overflow:hidden;}
.ai-header{padding:16px 20px;background:rgba(0,200,255,.06);border-bottom:1px solid var(--border);display:flex;align-items:center;gap:10px;}
.ai-dot{width:10px;height:10px;border-radius:50%;background:var(--neon2);animation:blink 1.5s infinite;}
.ai-title{font-size:.9rem;font-weight:700;color:var(--neon);}
.ai-messages{padding:20px;display:flex;flex-direction:column;gap:14px;height:280px;overflow-y:auto;}
.msg{max-width:82%;padding:10px 14px;border-radius:12px;font-size:.84rem;line-height:1.55;}
.msg-bot{background:rgba(0,200,255,.08);border:1px solid rgba(0,200,255,.15);color:var(--text);align-self:flex-start;}
.msg-user{background:var(--grad);color:#000;align-self:flex-end;font-weight:500;}
.ai-input-wrap{padding:14px 16px;border-top:1px solid var(--border);display:flex;gap:10px;}
.ai-input{flex:1;background:var(--bg3);border:1px solid var(--border);border-radius:50px;padding:9px 18px;color:var(--text);font-family:'Poppins',sans-serif;font-size:.84rem;outline:none;}
.ai-input:focus{border-color:var(--neon);}
.ai-send{padding:9px 20px;border-radius:50px;background:var(--grad);color:#000;font-size:.83rem;font-weight:700;transition:transform .2s;}
.ai-send:hover{transform:scale(1.05);}
.ai-text h2{font-size:clamp(1.6rem,3.5vw,2.4rem);font-weight:800;margin-bottom:16px;}
.ai-text p{color:var(--text2);margin-bottom:14px;font-size:.92rem;line-height:1.7;}
.ai-features{list-style:none;display:flex;flex-direction:column;gap:12px;margin-top:20px;}
.ai-features li{display:flex;align-items:flex-start;gap:12px;font-size:.9rem;color:var(--text2);}
.ai-check{width:22px;height:22px;border-radius:50%;background:rgba(0,255,157,.12);color:var(--neon2);display:flex;align-items:center;justify-content:center;font-size:.7rem;flex-shrink:0;margin-top:1px;}

/* ===== PROJECT MODAL ===== */
.modal-overlay{position:fixed;inset:0;background:rgba(0,0,0,.85);z-index:2000;display:none;align-items:flex-start;justify-content:center;padding:24px;overflow-y:auto;backdrop-filter:blur(8px);}
.modal-overlay.open{display:flex;}
.modal{background:var(--bg2);border:1px solid var(--border);border-radius:24px;max-width:860px;width:100%;margin:auto;position:relative;animation:modal-in .35s cubic-bezier(.22,1,.36,1);}
@keyframes modal-in{from{opacity:0;transform:scale(.95) translateY(20px)}to{opacity:1;transform:scale(1) translateY(0)}}
.modal-close{position:absolute;top:16px;right:16px;width:36px;height:36px;border-radius:50%;background:var(--bg3);border:1px solid var(--border);color:var(--text);font-size:1.1rem;display:flex;align-items:center;justify-content:center;cursor:pointer;transition:background .2s;z-index:10;}
.modal-close:hover{background:rgba(0,200,255,.15);color:var(--neon);}
.modal-hero{width:100%;height:220px;display:flex;align-items:center;justify-content:center;font-size:7rem;background:var(--bg3);border-radius:20px 20px 0 0;position:relative;overflow:hidden;}
.modal-hero::after{content:'';position:absolute;inset:0;background:linear-gradient(to bottom,transparent 50%,var(--bg2));}
.modal-body{padding:28px 32px 36px;}
.modal-badges{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:12px;}
.modal h2{font-size:1.6rem;font-weight:800;margin-bottom:8px;}
.modal-desc{color:var(--text2);font-size:.9rem;margin-bottom:28px;line-height:1.7;}
.modal-sec{margin-bottom:28px;}
.modal-sec-title{font-size:.8rem;font-weight:700;text-transform:uppercase;letter-spacing:.08em;color:var(--neon);margin-bottom:12px;display:flex;align-items:center;gap:8px;}
.modal-sec-title::after{content:'';flex:1;height:1px;background:var(--border);}
.components-list{display:flex;flex-wrap:wrap;gap:10px;}
.comp-item{padding:6px 14px;border-radius:50px;background:var(--glass);border:1px solid var(--border);font-size:.82rem;color:var(--text2);display:flex;align-items:center;gap:6px;}
.comp-item::before{content:'⬡';color:var(--neon);font-size:.7rem;}
.circuit-box{background:var(--bg3);border:1px solid var(--border);border-radius:12px;padding:24px;text-align:center;}
.circuit-diagram{font-size:4rem;margin-bottom:12px;}
.circuit-box p{font-size:.85rem;color:var(--text2);line-height:1.65;}
.code-block{background:#0a1020;border:1px solid rgba(0,200,255,.2);border-radius:12px;overflow:hidden;}
.code-header{display:flex;align-items:center;justify-content:space-between;padding:10px 16px;background:rgba(0,200,255,.05);border-bottom:1px solid rgba(0,200,255,.1);}
.code-lang{font-size:.75rem;font-weight:700;color:var(--neon);text-transform:uppercase;}
.copy-btn{padding:5px 14px;border-radius:20px;background:rgba(0,200,255,.12);border:1px solid rgba(0,200,255,.25);color:var(--neon);font-size:.75rem;font-weight:600;cursor:pointer;transition:background .2s;}
.copy-btn:hover{background:rgba(0,200,255,.22);}
.code-content{padding:18px 20px;font-family:'Courier New',monospace;font-size:.82rem;color:#7dd3fc;line-height:1.7;overflow-x:auto;max-height:280px;overflow-y:auto;}
.code-content .kw{color:#c084fc;}
.code-content .fn{color:#34d399;}
.code-content .cm{color:#64748b;font-style:italic;}
.code-content .num{color:#fbbf24;}
.steps-list{display:flex;flex-direction:column;gap:12px;}
.step-item{display:flex;gap:14px;padding:14px 16px;background:var(--bg3);border:1px solid var(--border);border-radius:12px;}
.step-n{width:30px;height:30px;border-radius:50%;background:var(--grad);color:#000;font-size:.82rem;font-weight:800;display:flex;align-items:center;justify-content:center;flex-shrink:0;}
.step-item p{font-size:.87rem;color:var(--text2);line-height:1.6;}
.rating-section{display:flex;align-items:center;gap:16px;flex-wrap:wrap;}
.star-rating{display:flex;gap:4px;}
.star-rating .star{font-size:1.5rem;cursor:pointer;transition:transform .2s;color:var(--text3);}
.star-rating .star.active,.star-rating .star:hover{color:#fbbf24;transform:scale(1.2);}
.comment-area{width:100%;background:var(--bg3);border:1px solid var(--border);border-radius:12px;padding:12px 16px;color:var(--text);font-family:'Poppins',sans-serif;font-size:.85rem;resize:vertical;min-height:80px;outline:none;margin-top:14px;}
.comment-area:focus{border-color:var(--neon);}
.modal-actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:18px;}
.mark-btn{padding:10px 24px;border-radius:50px;background:rgba(0,255,157,.12);border:1px solid rgba(0,255,157,.3);color:var(--neon2);font-size:.85rem;font-weight:600;cursor:pointer;transition:all .2s;}
.mark-btn:hover,.mark-btn.done{background:rgba(0,255,157,.25);}
.submit-btn{padding:10px 24px;border-radius:50px;background:var(--grad);color:#000;font-size:.85rem;font-weight:700;cursor:pointer;transition:transform .2s,box-shadow .2s;}
.submit-btn:hover{transform:scale(1.05);box-shadow:0 4px 16px rgba(0,200,255,.3);}

/* ===== FOOTER ===== */
footer{padding:56px 0 28px;border-top:1px solid var(--border);background:var(--bg2);}
.footer-inner{max-width:1200px;margin:0 auto;padding:0 24px;}
.footer-top{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:48px;margin-bottom:44px;}
.footer-brand p{font-size:.86rem;color:var(--text2);margin-top:12px;max-width:260px;line-height:1.7;}
.footer-col h4{font-size:.88rem;font-weight:700;margin-bottom:16px;color:var(--text);}
.footer-col ul{list-style:none;display:flex;flex-direction:column;gap:10px;}
.footer-col ul li a{font-size:.84rem;color:var(--text3);transition:color .2s;}
.footer-col ul li a:hover{color:var(--neon);}
.footer-bottom{display:flex;align-items:center;justify-content:space-between;padding-top:24px;border-top:1px solid var(--border);flex-wrap:wrap;gap:12px;}
.footer-bottom p{font-size:.82rem;color:var(--text3);}
.social-row{display:flex;gap:12px;}
.soc-btn{width:36px;height:36px;border-radius:10px;background:var(--glass);border:1px solid var(--border);display:flex;align-items:center;justify-content:center;font-size:.9rem;cursor:pointer;transition:all .2s;}
.soc-btn:hover{border-color:var(--neon);color:var(--neon);background:rgba(0,200,255,.08);}

/* ===== TOAST ===== */
.toast{position:fixed;bottom:28px;right:28px;z-index:5000;padding:13px 22px;border-radius:12px;background:var(--bg2);border:1px solid var(--neon);color:var(--text);font-size:.86rem;font-weight:500;box-shadow:var(--shadow);transform:translateY(100px);opacity:0;transition:all .4s cubic-bezier(.34,1.56,.64,1);}
.toast.show{transform:translateY(0);opacity:1;}

/* ===== ANIM ===== */
.anim{opacity:0;transform:translateY(28px);transition:all .7s cubic-bezier(.22,1,.36,1);}
.anim.vis{opacity:1;transform:none;}
.delay-1{transition-delay:.1s;}.delay-2{transition-delay:.2s;}.delay-3{transition-delay:.3s;}.delay-4{transition-delay:.4s;}.delay-5{transition-delay:.5s;}.delay-6{transition-delay:.6s;}
.hidden{display:none!important;}

/* ===== RESPONSIVE ===== */
@media(max-width:960px){.ai-container{grid-template-columns:1fr;}.footer-top{grid-template-columns:1fr 1fr;gap:32px;}.steps::before{display:none;}.modal-body{padding:20px 20px 28px;}}
@media(max-width:720px){.nav-links,.nav-cta,.search-wrap{display:none;}.hamburger{display:flex;}.footer-top{grid-template-columns:1fr;}.hero h1{font-size:2.2rem;}.hero-stats{gap:24px;}.modal-hero{height:160px;font-size:5rem;}.cta-box{padding:40px 24px;}}
@media(max-width:480px){.projects-grid{grid-template-columns:1fr;}.why-grid{grid-template-columns:1fr;}.hero-btns{flex-direction:column;}.hero-btns .btn-neon,.hero-btns .btn-outline{width:100%;text-align:center;}}
</style>
</head>
<body>

<!-- TOAST -->
<div class="toast" id="toast">Action completed!</div>

<!-- MODAL -->
<div class="modal-overlay" id="modal">
  <div class="modal" id="modalContent">
    <button class="modal-close" id="modalClose">✕</button>
    <div class="modal-hero" id="modalHero">🤖</div>
    <div class="modal-body">
      <div class="modal-badges" id="modalBadges"></div>
      <h2 id="modalTitle">Project Title</h2>
      <p class="modal-desc" id="modalDesc">Description here.</p>

      <!-- COMPONENTS -->
      <div class="modal-sec">
        <div class="modal-sec-title">Components Required</div>
        <div class="components-list" id="modalComponents"></div>
      </div>

      <!-- CIRCUIT -->
      <div class="modal-sec">
        <div class="modal-sec-title">Circuit Diagram</div>
        <div class="circuit-box">
          <div class="circuit-diagram" id="modalCircuitIcon">🔌</div>
          <p id="modalCircuit">Connect the components as shown. Refer to the wiring labels carefully to avoid short circuits.</p>
        </div>
      </div>

      <!-- CODE -->
      <div class="modal-sec">
        <div class="modal-sec-title">Arduino Code</div>
        <div class="code-block">
          <div class="code-header">
            <span class="code-lang">Arduino C++</span>
            <button class="copy-btn" id="copyCodeBtn">Copy Code</button>
          </div>
          <div class="code-content" id="modalCode"></div>
        </div>
      </div>

      <!-- STEPS -->
      <div class="modal-sec">
        <div class="modal-sec-title">Step-by-Step Instructions</div>
        <div class="steps-list" id="modalSteps"></div>
      </div>

      <!-- INTERACTION -->
      <div class="modal-sec">
        <div class="modal-sec-title">Rate This Project</div>
        <div class="rating-section">
          <div class="star-rating" id="starRating">
            <span class="star" data-v="1">★</span>
            <span class="star" data-v="2">★</span>
            <span class="star" data-v="3">★</span>
            <span class="star" data-v="4">★</span>
            <span class="star" data-v="5">★</span>
          </div>
          <span id="ratingLabel" style="color:var(--text2);font-size:.85rem">Click to rate</span>
        </div>
        <textarea class="comment-area" id="commentArea" placeholder="Leave a comment about this project..."></textarea>
        <div class="modal-actions">
          <button class="mark-btn" id="markDoneBtn">✓ Mark as Completed</button>
          <button class="submit-btn" onclick="submitComment()">Submit Comment</button>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- NAV -->
<nav>
  <div class="nav-logo">
    <svg viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
      <rect x="6" y="6" width="20" height="20" rx="4" stroke="url(#ng)" stroke-width="2"></rect>
      <circle cx="16" cy="16" r="4" fill="url(#ng)"></circle>
      <line x1="2" y1="16" x2="6" y2="16" stroke="url(#ng)" stroke-width="2" stroke-linecap="round"></line>
      <line x1="26" y1="16" x2="30" y2="16" stroke="url(#ng)" stroke-width="2" stroke-linecap="round"></line>
      <line x1="16" y1="2" x2="16" y2="6" stroke="url(#ng)" stroke-width="2" stroke-linecap="round"></line>
      <line x1="16" y1="26" x2="16" y2="30" stroke="url(#ng)" stroke-width="2" stroke-linecap="round"></line>
      <defs><linearGradient id="ng" x1="0" y1="0" x2="32" y2="32" gradientUnits="userSpaceOnUse"><stop stop-color="#00c8ff"></stop><stop offset="1" stop-color="#00ff9d"></stop></linearGradient></defs>
    </svg>
    ArduinoForge
  </div>
  <div class="nav-links">
    <a href="#projects">Projects</a>
    <a href="#how">How It Works</a>
    <a href="#why">Why Us</a>
    <a href="#ai">AI Helper</a>
  </div>
  <div class="nav-right">
    <div class="search-wrap">
      <span class="search-icon">🔍</span>
      <input type="text" id="searchInput" placeholder="Search projects...">
    </div>
    <div class="theme-btn" id="themeBtn" title="Toggle theme"></div>
    <a href="#projects" class="nav-cta">Start Building</a>
  </div>
  <div class="hamburger" id="hamburger"><span></span><span></span><span></span></div>
</nav>

<!-- MOBILE MENU -->
<div class="mobile-nav" id="mobileNav">
  <a href="#projects">Projects</a>
  <a href="#how">How It Works</a>
  <a href="#why">Why Us</a>
  <a href="#ai">AI Helper</a>
</div>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-bg">
    <canvas id="heroCanvas"></canvas>
    <div class="hero-glow"></div>
  </div>
  <div class="hero-content">
    <div class="hero-badge">🔴 Live: 7 New Projects This Week</div>
    <h1>Build Amazing <span class="hl">Mechanical Projects</span><br>with Arduino Uno</h1>
    <p>Step-by-step guides, circuit diagrams, high-quality images, and ready-to-upload Arduino code. Free for everyone.</p>
    <div class="hero-btns">
      <a href="#projects" class="btn-neon">⚡ Explore Projects</a>
      <a href="#how" class="btn-outline">How It Works</a>
    </div>
    <div class="hero-stats">
      <div class="hero-stat"><div class="stat-num" data-t="7">0</div><div class="stat-lbl">Projects</div></div>
      <div class="hero-stat"><div class="stat-num" data-t="12000">0</div><div class="stat-lbl">Builders</div></div>
      <div class="hero-stat"><div class="stat-num" data-t="98">0</div><div class="stat-lbl">% Success Rate</div></div>
      <div class="hero-stat"><div class="stat-num" data-t="100">0</div><div class="stat-lbl">% Free</div></div>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section class="projects" id="projects">
  <div class="sec-inner">
    <div class="sec-hdr anim">
      <span class="sec-tag">Featured Projects</span>
      <h2>Choose Your Next <span class="hl">Arduino Build</span></h2>
      <p>From beginner-friendly robots to advanced automation systems — all with complete guides.</p>
    </div>
    <div class="filter-bar anim">
      <button class="filter-btn active" data-f="all">All</button>
      <button class="filter-btn" data-f="beginner">Beginner</button>
      <button class="filter-btn" data-f="intermediate">Intermediate</button>
      <button class="filter-btn" data-f="advanced">Advanced</button>
      <button class="filter-btn" data-f="robotics">Robotics</button>
      <button class="filter-btn" data-f="automation">Automation</button>
      <button class="filter-btn" data-f="motor">Motor Projects</button>
    </div>
    <div class="projects-grid" id="projectsGrid"></div>
  </div>
</section>

<!-- HOW IT WORKS -->
<section class="how" id="how">
  <div class="sec-inner">
    <div class="sec-hdr anim">
      <span class="sec-tag">How It Works</span>
      <h2>From Zero to <span class="hl">Working Build</span></h2>
      <p>Three simple steps to complete any Arduino mechanical project.</p>
    </div>
    <div class="steps">
      <div class="step anim">
        <div class="step-icon">🎯<span class="step-num">1</span></div>
        <h3>Choose a Project</h3>
        <p>Browse our library of Arduino projects. Filter by difficulty, category, or search by name. Find the perfect project for your skill level.</p>
      </div>
      <div class="step anim delay-2">
        <div class="step-icon">🔌<span class="step-num">2</span></div>
        <h3>Follow Wiring & Instructions</h3>
        <p>Each project includes detailed circuit diagrams, component lists, and step-by-step assembly instructions with reference images.</p>
      </div>
      <div class="step anim delay-4">
        <div class="step-icon">💻<span class="step-num">3</span></div>
        <h3>Upload Code & Build</h3>
        <p>Copy the ready-to-upload Arduino code, flash it to your board using the Arduino IDE, and watch your project come to life instantly.</p>
      </div>
    </div>
  </div>
</section>

<!-- WHY -->
<section class="why" id="why">
  <div class="sec-inner">
    <div class="sec-hdr anim">
      <span class="sec-tag">Why ArduinoForge</span>
      <h2>Everything You Need to <span class="hl">Succeed</span></h2>
      <p>We remove the guesswork so you can focus on building.</p>
    </div>
    <div class="why-grid">
      <div class="why-card anim">
        <div class="why-icon">📐</div>
        <h3>Clear Circuit Diagrams</h3>
        <p>Every project includes professionally drawn circuit diagrams with labeled pins, voltages, and connection paths. No confusion.</p>
      </div>
      <div class="why-card anim delay-1">
        <div class="why-icon">💾</div>
        <h3>Ready-to-Upload Code</h3>
        <p>Copy-paste Arduino sketches that work out of the box. Fully commented so you understand every line of the code.</p>
      </div>
      <div class="why-card anim delay-2">
        <div class="why-icon">📷</div>
        <h3>High Quality Images</h3>
        <p>Real build photos from multiple angles so you can see exactly how finished projects look and verify your assembly.</p>
      </div>
      <div class="why-card anim delay-3">
        <div class="why-icon">🎓</div>
        <h3>Beginner Friendly</h3>
        <p>Plain-English instructions for every level. No assumed knowledge — we explain every component and connection from scratch.</p>
      </div>
    </div>
  </div>
</section>

<!-- AI HELPER -->
<section class="ai-sec" id="ai">
  <div class="sec-inner">
    <div class="sec-hdr anim">
      <span class="sec-tag">AI Assistant</span>
      <h2>Ask the <span class="hl">Arduino Helper</span></h2>
      <p>Get instant answers to your Arduino and electronics questions.</p>
    </div>
    <div class="ai-container">
      <div class="ai-chat anim">
        <div class="ai-header">
          <div class="ai-dot"></div>
          <span class="ai-title">Arduino Helper AI</span>
          <span style="margin-left:auto;font-size:.72rem;color:var(--text3)">Online • GPT-powered</span>
        </div>
        <div class="ai-messages" id="aiMessages">
          <div class="msg msg-bot">👋 Hi! I'm your Arduino Helper. Ask me anything about your projects — wiring, code, components, or debugging!</div>
          <div class="msg msg-bot">⚡ Try asking: <em>"How do I wire an ultrasonic sensor to Arduino Uno?"</em></div>
        </div>
        <div class="ai-input-wrap">
          <input class="ai-input" id="aiInput" placeholder="Ask about Arduino, sensors, motors...">
          <button class="ai-send" id="aiSend">Send</button>
        </div>
      </div>
      <div class="ai-text anim delay-2">
        <span class="sec-tag">Smart & Instant</span>
        <h2>Your Personal <span class="hl">Circuit Expert</span></h2>
        <p>Stuck on a wiring problem? Confused about which motor driver to use? The Arduino Helper AI gives you expert answers in seconds.</p>
        <ul class="ai-features">
          <li><span class="ai-check">✓</span>Circuit wiring guidance for all sensors & modules</li>
          <li><span class="ai-check">✓</span>Code debugging and error explanations</li>
          <li><span class="ai-check">✓</span>Component selection recommendations</li>
          <li><span class="ai-check">✓</span>Step-by-step troubleshooting support</li>
          <li><span class="ai-check">✓</span>Project ideas based on your skill level</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- CTA -->
<section class="cta-sec">
  <div class="cta-box anim">
    <span class="sec-tag">Free Forever</span>
    <h2>Start Building <span class="hl">Today</span></h2>
    <p>Join 12,000+ makers who build Arduino mechanical projects with ArduinoForge every week.</p>
    <a href="#projects" class="btn-neon">🚀 Browse All Projects</a>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-inner">
    <div class="footer-top">
      <div class="footer-brand">
        <div class="nav-logo">
          <svg viewBox="0 0 32 32" fill="none" width="28"><rect x="6" y="6" width="20" height="20" rx="4" stroke="url(#ng2)" stroke-width="2"></rect><circle cx="16" cy="16" r="4" fill="url(#ng2)"></circle><line x1="2" y1="16" x2="6" y2="16" stroke="url(#ng2)" stroke-width="2" stroke-linecap="round"></line><line x1="26" y1="16" x2="30" y2="16" stroke="url(#ng2)" stroke-width="2" stroke-linecap="round"></line><line x1="16" y1="2" x2="16" y2="6" stroke="url(#ng2)" stroke-width="2" stroke-linecap="round"></line><line x1="16" y1="26" x2="16" y2="30" stroke="url(#ng2)" stroke-width="2" stroke-linecap="round"></line><defs><linearGradient id="ng2" x1="0" y1="0" x2="32" y2="32" gradientUnits="userSpaceOnUse"><stop stop-color="#00c8ff"></stop><stop offset="1" stop-color="#00ff9d"></stop></linearGradient></defs></svg>
          ArduinoForge
        </div>
        <p>The ultimate platform for building mechanical projects with Arduino Uno. Free, open, and community-powered.</p>
      </div>
      <div class="footer-col">
        <h4>Projects</h4>
        <ul>
          <li><a href="#">Robotics</a></li>
          <li><a href="#">Automation</a></li>
          <li><a href="#">Motor Projects</a></li>
          <li><a href="#">Sensors</a></li>
          <li><a href="#">Submit a Project</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Resources</h4>
        <ul>
          <li><a href="#">Documentation</a></li>
          <li><a href="#">Arduino IDE Setup</a></li>
          <li><a href="#">Component Guide</a></li>
          <li><a href="#">Community Forum</a></li>
          <li><a href="#">Blog</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>About</h4>
        <ul>
          <li><a href="#">About Us</a></li>
          <li><a href="#">Contact</a></li>
          <li><a href="#">GitHub</a></li>
          <li><a href="#">Privacy Policy</a></li>
          <li><a href="#">Terms</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <p>© 2025 ArduinoForge. Made with ⚡ for the maker community.</p>
      <div class="social-row">
        <div class="soc-btn" title="GitHub">⌥</div>
        <div class="soc-btn" title="YouTube">▶</div>
        <div class="soc-btn" title="Twitter">𝕏</div>
        <div class="soc-btn" title="Discord">◈</div>
        <div class="soc-btn" title="Instagram">◉</div>
      </div>
    </div>
  </div>
</footer>

<script>
/* ===== PROJECT DATA ===== */
const PROJECTS = [
  {
    id:1, emoji:'🤖', title:'Obstacle Avoiding Robot',
    desc:'An autonomous robot that detects and avoids obstacles using an ultrasonic sensor and servo motor.',
    difficulty:'intermediate', tags:['robotics','motor'],
    stars:4.8, reviews:342,
    components:['Arduino Uno','HC-SR04 Ultrasonic Sensor','L298N Motor Driver','2× DC Motors','SG90 Servo Motor','9V Battery Pack','Jumper Wires','Chassis Kit'],
    circuitIcon:'🔌',
    circuit:'Connect HC-SR04 Trig to pin 9, Echo to pin 10. L298N ENA→3, IN1→4, IN2→5, IN3→6, IN4→7, ENB→8. Servo signal to pin 11. Power L298N from battery; 5V to Arduino.',
    code:`<span class="cm">// Obstacle Avoiding Robot - ArduinoForge</span>
<span class="kw">#include</span> <Servo.h>

<span class="kw">const int</span> trigPin = <span class="num">9</span>;
<span class="kw">const int</span> echoPin = <span class="num">10</span>;
<span class="kw">const int</span> servoPin = <span class="num">11</span>;
<span class="kw">const int</span> ENA = <span class="num">3</span>, IN1 = <span class="num">4</span>, IN2 = <span class="num">5</span>;
<span class="kw">const int</span> IN3 = <span class="num">6</span>, IN4 = <span class="num">7</span>, ENB = <span class="num">8</span>;

Servo myServo;
<span class="kw">long</span> duration; <span class="kw">int</span> distance;

<span class="kw">void</span> <span class="fn">setup</span>() {
  pinMode(trigPin, OUTPUT); pinMode(echoPin, INPUT);
  pinMode(ENA,OUTPUT); pinMode(IN1,OUTPUT); pinMode(IN2,OUTPUT);
  pinMode(ENB,OUTPUT); pinMode(IN3,OUTPUT); pinMode(IN4,OUTPUT);
  myServo.attach(servoPin);
  myServo.write(<span class="num">90</span>); delay(<span class="num">1000</span>);
}

<span class="kw">int</span> <span class="fn">measureDistance</span>() {
  digitalWrite(trigPin, LOW); delayMicroseconds(<span class="num">2</span>);
  digitalWrite(trigPin, HIGH); delayMicroseconds(<span class="num">10</span>);
  digitalWrite(trigPin, LOW);
  duration = pulseIn(echoPin, HIGH);
  <span class="kw">return</span> duration * <span class="num">0.034</span> / <span class="num">2</span>;
}

<span class="kw">void</span> <span class="fn">moveForward</span>() { analogWrite(ENA,<span class="num">200</span>); analogWrite(ENB,<span class="num">200</span>); digitalWrite(IN1,HIGH); digitalWrite(IN2,LOW); digitalWrite(IN3,HIGH); digitalWrite(IN4,LOW); }
<span class="kw">void</span> <span class="fn">turnRight</span>()   { analogWrite(ENA,<span class="num">180</span>); analogWrite(ENB,<span class="num">180</span>); digitalWrite(IN1,HIGH); digitalWrite(IN2,LOW); digitalWrite(IN3,LOW); digitalWrite(IN4,HIGH); delay(<span class="num">500</span>); }
<span class="kw">void</span> <span class="fn">stopMotors</span>()  { analogWrite(ENA,<span class="num">0</span>); analogWrite(ENB,<span class="num">0</span>); }

<span class="kw">void</span> <span class="fn">loop</span>() {
  distance = measureDistance();
  <span class="kw">if</span> (distance < <span class="num">20</span>) {
    stopMotors(); delay(<span class="num">300</span>);
    myServo.write(<span class="num">30</span>); delay(<span class="num">500</span>);
    myServo.write(<span class="num">150</span>); delay(<span class="num">500</span>);
    myServo.write(<span class="num">90</span>); delay(<span class="num">300</span>);
    turnRight();
  } <span class="kw">else</span> { moveForward(); }
}`,
    steps:['Assemble the robot chassis and mount both DC motors to the motor holders.','Connect the L298N motor driver to the Arduino using pins 3–8 as shown in the circuit diagram.','Mount the HC-SR04 sensor on the servo motor horn and attach to the front of the chassis.','Connect the servo signal wire to Arduino pin 11 and power from the 5V rail.','Wire the battery pack to the L298N 12V input and connect the 5V output to Arduino VIN.','Upload the code using Arduino IDE (select Board: Arduino Uno, correct COM port).','Place the robot on a flat surface and switch on the battery. Watch it navigate autonomously!']
  },
  {
    id:2, emoji:'〰', title:'Line Following Robot',
    desc:'A robot that follows a black line on a white surface using IR sensors and precise motor control.',
    difficulty:'beginner', tags:['robotics','motor'],
    stars:4.9, reviews:518,
    components:['Arduino Uno','2× IR Sensor Modules','L298N Motor Driver','2× DC Motors','7.4V LiPo Battery','Jumper Wires','Robot Chassis'],
    circuitIcon:'〰',
    circuit:'Left IR sensor OUT → pin 2, Right IR sensor OUT → pin 3. L298N: ENA→9, IN1→4, IN2→5, IN3→6, IN4→7, ENB→10. Power from battery through L298N.',
    code:`<span class="cm">// Line Following Robot - ArduinoForge</span>
<span class="kw">const int</span> leftIR = <span class="num">2</span>, rightIR = <span class="num">3</span>;
<span class="kw">const int</span> ENA=<span class="num">9</span>,IN1=<span class="num">4</span>,IN2=<span class="num">5</span>,IN3=<span class="num">6</span>,IN4=<span class="num">7</span>,ENB=<span class="num">10</span>;

<span class="kw">void</span> <span class="fn">setup</span>() {
  pinMode(leftIR,INPUT); pinMode(rightIR,INPUT);
  pinMode(ENA,OUTPUT);pinMode(ENB,OUTPUT);
  pinMode(IN1,OUTPUT);pinMode(IN2,OUTPUT);
  pinMode(IN3,OUTPUT);pinMode(IN4,OUTPUT);
}

<span class="kw">void</span> <span class="fn">loop</span>() {
  <span class="kw">int</span> L = digitalRead(leftIR);
  <span class="kw">int</span> R = digitalRead(rightIR);
  <span class="kw">if</span> (!L && !R) { <span class="cm">// on line - go forward</span>
    analogWrite(ENA,<span class="num">180</span>); analogWrite(ENB,<span class="num">180</span>);
    digitalWrite(IN1,HIGH);digitalWrite(IN2,LOW);
    digitalWrite(IN3,HIGH);digitalWrite(IN4,LOW);
  } <span class="kw">else if</span> (!L && R) { <span class="cm">// stray left - turn right</span>
    analogWrite(ENA,<span class="num">200</span>); analogWrite(ENB,<span class="num">80</span>);
  } <span class="kw">else if</span> (L && !R) { <span class="cm">// stray right - turn left</span>
    analogWrite(ENA,<span class="num">80</span>); analogWrite(ENB,<span class="num">200</span>);
  } <span class="kw">else</span> { <span class="cm">// lost line - stop</span>
    analogWrite(ENA,<span class="num">0</span>); analogWrite(ENB,<span class="num">0</span>);
  }
}`,
    steps:['Build your chassis and mount the two DC motors in the rear wheel positions.','Attach IR sensors to the front underside of the chassis, 1–2 cm above the ground.','Wire L298N motor driver to Arduino using the pin assignments above.','Connect IR sensor power (VCC/GND) to Arduino 5V and GND. Signal wires to pins 2 and 3.','Make a 5 cm wide black track on white paper or tape on the floor.','Upload the code to Arduino Uno and set the robot on the track.','Adjust the IR sensor sensitivity trimmers until both LEDs activate on white surface only.']
  },
  {
    id:3, emoji:'🦾', title:'Robotic Arm',
    desc:'A 4-DOF servo-powered robotic arm controllable via serial commands or a joystick.',
    difficulty:'advanced', tags:['robotics'],
    stars:4.7, reviews:201,
    components:['Arduino Uno','4× SG90 Servo Motors','Joystick Module (optional)','5V 3A Power Supply','Jumper Wires','3D Printed / Wood Arm Frame'],
    circuitIcon:'🦾',
    circuit:'Servo 1 (base) → pin 3, Servo 2 (shoulder) → pin 5, Servo 3 (elbow) → pin 6, Servo 4 (gripper) → pin 9. Servo power from external 5V 3A supply. Share GND with Arduino.',
    code:`<span class="cm">// Robotic Arm - ArduinoForge</span>
<span class="kw">#include</span> <Servo.h>

Servo base, shoulder, elbow, gripper;

<span class="kw">void</span> <span class="fn">setup</span>() {
  Serial.begin(<span class="num">9600</span>);
  base.attach(<span class="num">3</span>); shoulder.attach(<span class="num">5</span>);
  elbow.attach(<span class="num">6</span>); gripper.attach(<span class="num">9</span>);
  <span class="cm">// Move to home position</span>
  base.write(<span class="num">90</span>); shoulder.write(<span class="num">90</span>);
  elbow.write(<span class="num">90</span>); gripper.write(<span class="num">30</span>);
  delay(<span class="num">1000</span>);
}

<span class="kw">void</span> <span class="fn">loop</span>() {
  <span class="kw">if</span> (Serial.available()) {
    String cmd = Serial.readStringUntil(<span class="num">'\n'</span>);
    <span class="cm">// Format: B90 S45 E120 G60</span>
    <span class="kw">if</span> (cmd[<span class="num">0</span>]=='B') base.write(cmd.substring(<span class="num">1</span>).toInt());
    <span class="kw">if</span> (cmd[<span class="num">0</span>]=='S') shoulder.write(cmd.substring(<span class="num">1</span>).toInt());
    <span class="kw">if</span> (cmd[<span class="num">0</span>]=='E') elbow.write(cmd.substring(<span class="num">1</span>).toInt());
    <span class="kw">if</span> (cmd[<span class="num">0</span>]=='G') gripper.write(cmd.substring(<span class="num">1</span>).toInt());
  }
}`,
    steps:['Assemble the arm frame — attach servo 1 at the base for rotation.','Mount servo 2 at the shoulder joint and servo 3 at the elbow joint.','Attach servo 4 at the end-effector (gripper) position.','Wire all servos to the assigned Arduino pins (3, 5, 6, 9).','Connect servo power (VCC) to an external 5V 3A supply — NOT Arduino 5V pin.','Share a common GND between Arduino and the external power supply.','Upload the code, open Serial Monitor at 9600 baud, and send commands like: B90 to move base to 90°.']
  },
  {
    id:4, emoji:'🚗', title:'Smart Car',
    desc:'A Bluetooth-controlled smart car with speed control and horn via a smartphone app.',
    difficulty:'intermediate', tags:['robotics','motor'],
    stars:4.6, reviews:389,
    components:['Arduino Uno','HC-05 Bluetooth Module','L298N Motor Driver','4× DC Motors','9V Battery','Jumper Wires','Smart Car Chassis'],
    circuitIcon:'📱',
    circuit:'HC-05 TX → Arduino RX (pin 0), RX → TX (pin 1) via voltage divider. L298N: ENA→5, IN1→4, IN2→3, IN3→8, IN4→7, ENB→6. Battery to L298N, 5V to Arduino.',
    code:`<span class="cm">// Smart Car (Bluetooth) - ArduinoForge</span>
<span class="kw">const int</span> ENA=<span class="num">5</span>,IN1=<span class="num">4</span>,IN2=<span class="num">3</span>;
<span class="kw">const int</span> IN3=<span class="num">8</span>,IN4=<span class="num">7</span>,ENB=<span class="num">6</span>;
<span class="kw">int</span> spd = <span class="num">200</span>;

<span class="kw">void</span> <span class="fn">setup</span>() {
  Serial.begin(<span class="num">9600</span>);
  pinMode(ENA,OUTPUT);pinMode(ENB,OUTPUT);
  pinMode(IN1,OUTPUT);pinMode(IN2,OUTPUT);
  pinMode(IN3,OUTPUT);pinMode(IN4,OUTPUT);
}

<span class="kw">void</span> <span class="fn">loop</span>() {
  <span class="kw">if</span> (Serial.available()) {
    <span class="kw">char</span> c = Serial.read();
    <span class="kw">if</span>(c=='F'){go(<span class="num">1</span>,<span class="num">0</span>,<span class="num">1</span>,<span class="num">0</span>);}
    <span class="kw">else if</span>(c=='B'){go(<span class="num">0</span>,<span class="num">1</span>,<span class="num">0</span>,<span class="num">1</span>);}
    <span class="kw">else if</span>(c=='L'){go(<span class="num">0</span>,<span class="num">1</span>,<span class="num">1</span>,<span class="num">0</span>);}
    <span class="kw">else if</span>(c=='R'){go(<span class="num">1</span>,<span class="num">0</span>,<span class="num">0</span>,<span class="num">1</span>);}
    <span class="kw">else if</span>(c=='S'){analogWrite(ENA,<span class="num">0</span>);analogWrite(ENB,<span class="num">0</span>);}
  }
}

<span class="kw">void</span> <span class="fn">go</span>(<span class="kw">int</span> a,<span class="kw">int</span> b,<span class="kw">int</span> c,<span class="kw">int</span> d){
  analogWrite(ENA,spd);analogWrite(ENB,spd);
  digitalWrite(IN1,a);digitalWrite(IN2,b);
  digitalWrite(IN3,c);digitalWrite(IN4,d);
}`,
    steps:['Assemble the 4-wheel smart car chassis and install all four DC motors.','Wire the L298N motor driver to Arduino using pins 3–8 as specified.','Connect HC-05 Bluetooth module: power to 3.3V, TX to Arduino RX, RX to Arduino TX (use 1kΩ/2kΩ voltage divider on HC-05 RX).','Power the L298N from the 9V battery. Connect Arduino VIN to L298N 5V out.','Upload the code to Arduino Uno using the Arduino IDE.','Pair HC-05 with your phone via Bluetooth. Use an Arduino Bluetooth Controller app.','Send F (forward), B (back), L (left), R (right), S (stop) from the app.']
  },
  {
    id:5, emoji:'🚪', title:'Automatic Door System',
    desc:'A PIR-triggered automatic door opener using a servo motor and status LED indicators.',
    difficulty:'beginner', tags:['automation'],
    stars:4.5, reviews:156,
    components:['Arduino Uno','PIR Motion Sensor','SG90 Servo Motor','Red LED','Green LED','2× 220Ω Resistors','Jumper Wires'],
    circuitIcon:'🚪',
    circuit:'PIR OUT → pin 7. Servo signal → pin 9. Green LED (with 220Ω) → pin 4. Red LED (with 220Ω) → pin 5. All GND to Arduino GND.',
    code:`<span class="cm">// Automatic Door System - ArduinoForge</span>
<span class="kw">#include</span> <Servo.h>

<span class="kw">const int</span> PIR=<span class="num">7</span>, greenLED=<span class="num">4</span>, redLED=<span class="num">5</span>;
Servo door;
<span class="kw">bool</span> isOpen = <span class="num">false</span>;
<span class="kw">unsigned long</span> openTime = <span class="num">0</span>;

<span class="kw">void</span> <span class="fn">setup</span>() {
  pinMode(PIR,INPUT);
  pinMode(greenLED,OUTPUT);
  pinMode(redLED,OUTPUT);
  door.attach(<span class="num">9</span>);
  door.write(<span class="num">0</span>); <span class="cm">// closed</span>
  digitalWrite(redLED,HIGH);
}

<span class="kw">void</span> <span class="fn">loop</span>() {
  <span class="kw">if</span> (digitalRead(PIR)==HIGH && !isOpen) {
    door.write(<span class="num">90</span>); <span class="cm">// open</span>
    digitalWrite(greenLED,HIGH);
    digitalWrite(redLED,LOW);
    isOpen = <span class="num">true</span>;
    openTime = millis();
  }
  <span class="kw">if</span> (isOpen && millis()-openTime > <span class="num">3000</span>) {
    door.write(<span class="num">0</span>); <span class="cm">// close after 3s</span>
    digitalWrite(greenLED,LOW);
    digitalWrite(redLED,HIGH);
    isOpen = <span class="num">false</span>;
  }
}`,
    steps:['Mount the SG90 servo motor at the door pivot point with a lever arm attached to the door.','Place the PIR motion sensor at door-level facing the entry area.','Wire all components per the circuit diagram. Ensure LEDs have 220Ω resistors in series.','Connect everything to Arduino and power from USB or battery.','Upload the code using Arduino IDE.','Test by walking in front of the PIR sensor — door should open for 3 seconds then close.','Adjust the 3000 ms delay in the code to change how long the door stays open.']
  },
  {
    id:6, emoji:'⚙', title:'Conveyor Belt Model',
    desc:'A mini conveyor belt model with variable speed control and an IR-based object counter.',
    difficulty:'intermediate', tags:['automation','motor'],
    stars:4.4, reviews:98,
    components:['Arduino Uno','DC Motor','L298N Motor Driver','IR Sensor','Potentiometer','LCD 16×2 Display','I2C Module','Jumper Wires'],
    circuitIcon:'⚙',
    circuit:'L298N ENA→3 (PWM), IN1→4, IN2→5. IR sensor OUT→pin 7. Potentiometer middle pin → A0. LCD I2C: SDA→A4, SCL→A5.',
    code:`<span class="cm">// Conveyor Belt - ArduinoForge</span>
<span class="kw">#include</span> <Wire.h>
<span class="kw">#include</span> <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(<span class="num">0x27</span>,<span class="num">16</span>,<span class="num">2</span>);
<span class="kw">const int</span> ENA=<span class="num">3</span>,IN1=<span class="num">4</span>,IN2=<span class="num">5</span>;
<span class="kw">const int</span> IR=<span class="num">7</span>, potPin=A<span class="num">0</span>;
<span class="kw">int</span> count=<span class="num">0</span>; <span class="kw">bool</span> lastState=<span class="num">false</span>;

<span class="kw">void</span> <span class="fn">setup</span>() {
  pinMode(ENA,OUTPUT);pinMode(IN1,OUTPUT);pinMode(IN2,OUTPUT);
  pinMode(IR,INPUT);
  lcd.init(); lcd.backlight();
}

<span class="kw">void</span> <span class="fn">loop</span>() {
  <span class="kw">int</span> spd = map(analogRead(potPin),<span class="num">0</span>,<span class="num">1023</span>,<span class="num">0</span>,<span class="num">255</span>);
  analogWrite(ENA,spd);
  digitalWrite(IN1,HIGH); digitalWrite(IN2,LOW);
  <span class="kw">bool</span> curr = !digitalRead(IR);
  <span class="kw">if</span>(curr && !lastState) count++;
  lastState = curr;
  lcd.setCursor(<span class="num">0</span>,<span class="num">0</span>); lcd.print(<span class="num">"Speed:"</span>); lcd.print(map(spd,<span class="num">0</span>,<span class="num">255</span>,<span class="num">0</span>,<span class="num">100</span>)); lcd.print(<span class="num">"%   "</span>);
  lcd.setCursor(<span class="num">0</span>,<span class="num">1</span>); lcd.print(<span class="num">"Objects: "</span>); lcd.print(count); lcd.print(<span class="num">"    "</span>);
}`,
    steps:['Build the conveyor belt frame from cardboard or MDF and mount the DC motor to drive the belt roller.','Wrap a rubber band or fabric strip around two cylindrical rollers to form the belt.','Wire the L298N driver to Arduino with ENA on pin 3 for PWM speed control.','Connect the potentiometer output to A0 for real-time speed adjustment.','Mount the IR sensor on the side of the belt to detect passing objects.','Connect the 16×2 LCD via I2C module (SDA→A4, SCL→A5).','Upload the code, turn the potentiometer to control belt speed, and watch the object counter increment!']
  },
  {
    id:7, emoji:'✏', title:'CNC Mini Plotter',
    desc:'A 2-axis mini CNC plotter that draws patterns on paper using stepper motors and G-code commands.',
    difficulty:'advanced', tags:['automation','motor'],
    stars:4.9, reviews:174,
    components:['Arduino Uno','GRBL Shield','2× NEMA 17 Stepper Motors','A4988 Stepper Drivers','SG90 Servo (pen lift)','12V 2A Power Supply','Linear Rails / Rods','Jumper Wires'],
    circuitIcon:'✏',
    circuit:'Install GRBL shield on Arduino Uno. Connect X-axis stepper to X terminals, Y-axis to Y terminals. Servo for Z-axis (pen lift) to Z-servo output. Power from 12V supply to shield.',
    code:`<span class="cm">// CNC Mini Plotter uses GRBL firmware</span>
<span class="cm">// Flash GRBL to Arduino Uno first via Arduino IDE</span>
<span class="cm">// Then send G-code via Serial / Universal G-Code Sender</span>

<span class="cm">// Sample G-Code to draw a square:</span>
<span class="cm">// G21        ; Set units to mm</span>
<span class="cm">// G90        ; Absolute positioning</span>
<span class="cm">// M3 S1000   ; Pen down</span>
<span class="cm">// G0 X0 Y0   ; Move to origin</span>
<span class="cm">// G1 X50 Y0 F500  ; Draw right</span>
<span class="cm">// G1 X50 Y50 F500 ; Draw up</span>
<span class="cm">// G1 X0 Y50 F500  ; Draw left</span>
<span class="cm">// G1 X0 Y0 F500   ; Draw down</span>
<span class="cm">// M5         ; Pen up</span>

<span class="cm">// For custom images:</span>
<span class="cm">// Convert SVG → G-code using Inkscape + plugin</span>
<span class="cm">// Then stream G-code via UGS (Universal G-Code Sender)</span>

<span class="kw">void</span> <span class="fn">setup</span>() {
  <span class="cm">// GRBL handles everything — no custom sketch needed</span>
  <span class="cm">// Just flash GRBL hex via XLoader or Arduino IDE</span>
}
<span class="kw">void</span> <span class="fn">loop</span>() {}`,
    steps:['Download and flash GRBL firmware to Arduino Uno using the Arduino IDE (search "GRBL" in Library Manager).','Assemble the 2-axis linear rail/rod frame with stepper motors on each axis.','Install the GRBL shield on top of Arduino Uno and insert A4988 driver modules.','Wire NEMA 17 steppers to X and Y terminals on the shield. Mount servo for pen lift.','Set the micro-stepping and current limiting on each A4988 driver (refer to A4988 datasheet).','Connect 12V power supply to the shield power input.','Download Universal G-Code Sender, connect to Arduino, and send G-code to start drawing!']
  }
];

/* ===== RENDER PROJECTS ===== */
function renderProjects(filter='all', search='') {
  const grid = document.getElementById('projectsGrid');
  const filtered = PROJECTS.filter(p => {
    const matchFilter = filter==='all' || p.difficulty===filter || p.tags.includes(filter==='motor'?'motor':filter);
    const matchSearch = !search || p.title.toLowerCase().includes(search.toLowerCase()) || p.desc.toLowerCase().includes(search.toLowerCase());
    return matchFilter && matchSearch;
  });
  grid.innerHTML = filtered.length ? filtered.map(p => `
    <div class="proj-card anim" onclick="openProject(${p.id})">
      <div class="proj-img-bg">${p.emoji}</div>
      <div class="proj-body">
        <div class="proj-badges">
          <span class="badge badge-${p.difficulty}">${p.difficulty.charAt(0).toUpperCase()+p.difficulty.slice(1)}</span>
          ${p.tags.map(t=>`<span class="badge badge-cat">${t}</span>`).join('')}
        </div>
        <h3>${p.title}</h3>
        <p>${p.desc}</p>
        <div class="proj-footer">
          <div class="proj-stars">★ ${p.stars} <span style="color:var(--text3)">(${p.reviews})</span></div>
          <button class="view-btn">View Project</button>
        </div>
      </div>
    </div>
  `).join('') : '<p style="color:var(--text2);text-align:center;grid-column:1/-1;padding:40px">No projects found. Try a different filter or search term.</p>';
  // Re-observe animations
  document.querySelectorAll('.anim:not(.vis)').forEach(el => observer.observe(el));
}

/* ===== FILTER BUTTONS ===== */
let activeFilter = 'all';
document.querySelectorAll('.filter-btn').forEach(btn => {
  btn.addEventListener('click', () => {
    document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    activeFilter = btn.dataset.f;
    renderProjects(activeFilter, document.getElementById('searchInput').value);
  });
});

/* ===== SEARCH ===== */
document.getElementById('searchInput').addEventListener('input', e => {
  renderProjects(activeFilter, e.target.value);
});

/* ===== OPEN PROJECT MODAL ===== */
function openProject(id) {
  const p = PROJECTS.find(x => x.id===id);
  if (!p) return;
  document.getElementById('modalHero').textContent = p.emoji;
  document.getElementById('modalTitle').textContent = p.title;
  document.getElementById('modalDesc').textContent = p.desc;
  document.getElementById('modalBadges').innerHTML = `
    <span class="badge badge-${p.difficulty}">${p.difficulty.charAt(0).toUpperCase()+p.difficulty.slice(1)}</span>
    ${p.tags.map(t=>`<span class="badge badge-cat">${t}</span>`).join('')}`;
  document.getElementById('modalComponents').innerHTML = p.components.map(c=>`<div class="comp-item">${c}</div>`).join('');
  document.getElementById('modalCircuitIcon').textContent = p.circuitIcon;
  document.getElementById('modalCircuit').textContent = p.circuit;
  document.getElementById('modalCode').innerHTML = p.code;
  document.getElementById('modalSteps').innerHTML = p.steps.map((s,i)=>`
    <div class="step-item"><div class="step-n">${i+1}</div><p>${s}</p></div>`).join('');
  // Reset interactions
  document.querySelectorAll('.star').forEach(s => s.classList.remove('active'));
  document.getElementById('ratingLabel').textContent = 'Click to rate';
  document.getElementById('commentArea').value = '';
  document.getElementById('markDoneBtn').classList.remove('done');
  document.getElementById('markDoneBtn').textContent = '✓ Mark as Completed';
  document.getElementById('modal').classList.add('open');
  document.body.style.overflow = 'hidden';
}

document.getElementById('modalClose').addEventListener('click', () => {
  document.getElementById('modal').classList.remove('open');
  document.body.style.overflow = '';
});
document.getElementById('modal').addEventListener('click', e => {
  if (e.target === document.getElementById('modal')) {
    document.getElementById('modal').classList.remove('open');
    document.body.style.overflow = '';
  }
});

/* ===== STARS ===== */
document.querySelectorAll('.star').forEach(star => {
  star.addEventListener('click', () => {
    const v = parseInt(star.dataset.v);
    document.querySelectorAll('.star').forEach((s,i) => {
      s.classList.toggle('active', i<v);
    });
    document.getElementById('ratingLabel').textContent = ['','Disappointing','Needs Work','Decent','Great!','Excellent!'][v];
    showToast(`⭐ Rated ${v} star${v>1?'s':''}!`);
  });
});

/* ===== MARK DONE ===== */
document.getElementById('markDoneBtn').addEventListener('click', function() {
  this.classList.toggle('done');
  this.textContent = this.classList.contains('done') ? '✅ Completed!' : '✓ Mark as Completed';
  if (this.classList.contains('done')) showToast('🎉 Project marked as completed!');
});

/* ===== COPY CODE ===== */
document.getElementById('copyCodeBtn').addEventListener('click', () => {
  const code = document.getElementById('modalCode').innerText;
  navigator.clipboard.writeText(code).then(() => showToast('📋 Code copied to clipboard!')).catch(() => showToast('Code copied!'));
});

/* ===== SUBMIT COMMENT ===== */
function submitComment() {
  const c = document.getElementById('commentArea').value.trim();
  if (!c) { showToast('Please write a comment first.'); return; }
  showToast('💬 Comment submitted! Thank you.');
  document.getElementById('commentArea').value = '';
}

/* ===== TOAST ===== */
function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  clearTimeout(t._timer);
  t._timer = setTimeout(() => t.classList.remove('show'), 3000);
}

/* ===== THEME ===== */
document.getElementById('themeBtn').addEventListener('click', () => {
  const html = document.documentElement;
  html.setAttribute('data-theme', html.getAttribute('data-theme')==='dark' ? 'light' : 'dark');
});

/* ===== HAMBURGER ===== */
document.getElementById('hamburger').addEventListener('click', () => {
  document.getElementById('mobileNav').classList.toggle('open');
});
document.querySelectorAll('.mobile-nav a').forEach(a => a.addEventListener('click', () => {
  document.getElementById('mobileNav').classList.remove('open');
}));

/* ===== HERO CANVAS ===== */
const hCanvas = document.getElementById('heroCanvas');
const hCtx = hCanvas.getContext('2d');
let W, H, nodes = [], frame = 0;
function resize() {
  W = hCanvas.width = hCanvas.offsetWidth;
  H = hCanvas.height = hCanvas.offsetHeight;
}
function createNodes() {
  nodes = Array.from({length:60}, () => ({
    x: Math.random()*W, y: Math.random()*H,
    vx: (Math.random()-.5)*.5, vy: (Math.random()-.5)*.5,
    r: Math.random()*2+.5, type: Math.random()>.7?'gear':'dot'
  }));
}
function drawNodes() {
  hCtx.clearRect(0,0,W,H);
  frame++;
  nodes.forEach(n => {
    n.x += n.vx; n.y += n.vy;
    if(n.x<0||n.x>W) n.vx*=-1;
    if(n.y<0||n.y>H) n.vy*=-1;
    // Draw node
    hCtx.beginPath();
    hCtx.arc(n.x,n.y,n.r,0,Math.PI*2);
    hCtx.fillStyle = Math.random()>.5?'rgba(0,200,255,.6)':'rgba(0,255,157,.4)';
    hCtx.fill();
  });
  // Draw lines
  for(let i=0;i<nodes.length;i++) {
    for(let j=i+1;j<nodes.length;j++) {
      const dx=nodes[i].x-nodes[j].x, dy=nodes[i].y-nodes[j].y;
      const dist=Math.sqrt(dx*dx+dy*dy);
      if(dist<130) {
        hCtx.beginPath();
        hCtx.moveTo(nodes[i].x,nodes[i].y);
        hCtx.lineTo(nodes[j].x,nodes[j].y);
        hCtx.strokeStyle=`rgba(0,200,255,${.12*(1-dist/130)})`;
        hCtx.lineWidth=.7;
        hCtx.stroke();
      }
    }
  }
  // Draw gear outlines (decorative)
  if(frame%120===0) {
    const gx=Math.random()*W, gy=Math.random()*H, gr=20+Math.random()*30;
    hCtx.beginPath();
    hCtx.arc(gx,gy,gr,0,Math.PI*2);
    hCtx.strokeStyle='rgba(0,200,255,.06)';
    hCtx.lineWidth=8; hCtx.stroke();
  }
  requestAnimationFrame(drawNodes);
}
window.addEventListener('resize', () => { resize(); createNodes(); });
resize(); createNodes(); drawNodes();

/* ===== SCROLL ANIMATIONS ===== */
const observer = new IntersectionObserver(entries => {
  entries.forEach(e => { if(e.isIntersecting) e.target.classList.add('vis'); });
}, {threshold:.1});
document.querySelectorAll('.anim').forEach(el => observer.observe(el));

/* ===== STAT COUNTERS ===== */
const statObserver = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if(e.isIntersecting && !e.target.dataset.counted) {
      e.target.dataset.counted='1';
      const target=parseInt(e.target.dataset.t);
      const suffix = e.target.dataset.t==='98'?'%':e.target.dataset.t==='100'?'%':e.target.dataset.t==='7'?'':'+';
      let cur=0; const step=target/60;
      const t=setInterval(()=>{
        cur+=step; if(cur>=target){cur=target;clearInterval(t);}
        e.target.textContent=Math.floor(cur).toLocaleString()+suffix;
      },16);
    }
  });
},{threshold:.5});
document.querySelectorAll('.stat-num[data-t]').forEach(el => statObserver.observe(el));

/* ===== AI CHAT ===== */
const aiResponses = {
  ultrasonic:["To wire the HC-SR04 ultrasonic sensor:\n• VCC → Arduino 5V\n• GND → Arduino GND\n• Trig → any digital pin (e.g. pin 9)\n• Echo → another digital pin (e.g. pin 10)\n\nUse `pulseIn(echoPin, HIGH)` to read distance!"],
  servo:["Wiring a servo to Arduino:\n• Red wire → 5V\n• Brown/Black wire → GND\n• Orange/Yellow wire → PWM pin (e.g. pin 9)\n\nUse the Servo library: `myServo.write(90)` to move to 90°."],
  motor:["To control a DC motor with L298N:\n• ENA → PWM pin (speed control)\n• IN1, IN2 → direction control\n• Motor A → L298N output terminals\n• Power: 12V to L298N, 5V output to Arduino\n\nUse `analogWrite(ENA, 200)` for speed!"],
  ir:["IR sensor wiring:\n• VCC → 5V\n• GND → GND\n• OUT → Digital pin\n\nDigitalRead returns LOW when object detected (most modules). Adjust sensitivity with the onboard potentiometer."],
  bluetooth:["HC-05 Bluetooth wiring:\n• VCC → 5V, GND → GND\n• TX → Arduino RX (pin 0)\n• RX → Arduino TX (pin 1) via voltage divider (1kΩ + 2kΩ)\n\nPair from phone (PIN: 1234) and use Serial.read() to receive commands."],
  default:["Great question! For specific wiring help, try searching: 'ultrasonic', 'servo', 'motor', 'IR sensor', or 'bluetooth'. I'm here to guide your Arduino journey! ⚡","I can help you with circuit wiring, code issues, component selection, and troubleshooting. What's your specific question about your Arduino project?","Check the project pages for detailed circuit diagrams and complete code! Each project has step-by-step instructions. Which project are you building?"]
};
let defIdx = 0;
function sendAI() {
  const input = document.getElementById('aiInput');
  const msg = input.value.trim();
  if(!msg) return;
  const msgs = document.getElementById('aiMessages');
  msgs.innerHTML += `<div class="msg msg-user">${msg}</div>`;
  input.value = '';
  msgs.scrollTop = msgs.scrollHeight;
  setTimeout(() => {
    const lower = msg.toLowerCase();
    let response;
    if(lower.includes('ultrasonic')||lower.includes('hc-sr04')||lower.includes('distance')) response=aiResponses.ultrasonic[0];
    else if(lower.includes('servo')) response=aiResponses.servo[0];
    else if(lower.includes('motor')||lower.includes('l298n')||lower.includes('dc motor')) response=aiResponses.motor[0];
    else if(lower.includes('ir sensor')||lower.includes('infrared')) response=aiResponses.ir[0];
    else if(lower.includes('bluetooth')||lower.includes('hc-05')) response=aiResponses.bluetooth[0];
    else { response=aiResponses.default[defIdx%aiResponses.default.length]; defIdx++; }
    msgs.innerHTML += `<div class="msg msg-bot">${response.replace(/\n/g,'<br>')}</div>`;
    msgs.scrollTop = msgs.scrollHeight;
  }, 800);
}
document.getElementById('aiSend').addEventListener('click', sendAI);
document.getElementById('aiInput').addEventListener('keydown', e => { if(e.key==='Enter') sendAI(); });

/* ===== INIT ===== */
renderProjects();
</script>


</body></html>
