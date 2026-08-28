<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SmartIT – Solutions IT, Cybersécurité et Formations Réseau, Cloud & Cyber</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --bg: #0D1117;
    --panel: #161B22;
    --panel-2: #1C2330;
    --border: #26303F;
    --text: #E6EDF3;
    --muted: #8B949E;
    --teal: #4FD1C5;
    --teal-dim: #2E5C57;
    --amber: #F2B84B;
    --purple: #B392F0;
    --green: #7EC699;
    --font-display: 'Space Grotesk', sans-serif;
    --font-body: 'Inter', sans-serif;
    --font-mono: 'JetBrains Mono', monospace;
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--bg);
    color:var(--text);
    font-family:var(--font-body);
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
  }
  a{color:inherit;text-decoration:none;}
  img{max-width:100%;display:block;}
  .wrap{max-width:1180px;margin:0 auto;padding:0 32px;}
  .eyebrow{
    font-family:var(--font-mono);
    font-size:12.5px;
    letter-spacing:.08em;
    text-transform:uppercase;
    color:var(--teal);
    display:flex;
    align-items:center;
    gap:8px;
  }
  .eyebrow::before{content:"//";color:var(--muted);}
  h1,h2,h3{font-family:var(--font-display);font-weight:600;letter-spacing:-0.01em;}
  :focus-visible{outline:2px solid var(--teal);outline-offset:3px;}

  /* ---------- NAV ---------- */
  header{
    position:sticky;top:0;z-index:50;
    background:rgba(13,17,23,0.85);
    backdrop-filter:blur(10px);
    border-bottom:1px solid var(--border);
  }
  nav{
    display:flex;align-items:center;justify-content:space-between;
    padding:18px 32px;max-width:1180px;margin:0 auto;
  }
  .logo{
    font-family:var(--font-mono);font-weight:600;font-size:18px;
    display:flex;align-items:center;gap:10px;
  }
  .logo .dot{width:8px;height:8px;border-radius:50%;background:var(--teal);box-shadow:0 0 10px var(--teal);}
  .logo span.br{color:var(--teal);}
  .nav-links{display:flex;gap:32px;font-size:14.5px;color:var(--muted);}
  .nav-links a:hover{color:var(--text);}
  .nav-cta{
    font-family:var(--font-mono);font-size:13.5px;
    background:var(--teal);color:#04211D;
    padding:9px 18px;border-radius:6px;font-weight:600;
    transition:transform .15s ease, box-shadow .15s ease;
  }
  .nav-cta:hover{transform:translateY(-1px);box-shadow:0 6px 18px rgba(79,209,197,.25);}
  .burger{display:none;background:none;border:none;color:var(--text);font-size:22px;cursor:pointer;}

  /* ---------- HERO ---------- */
  .hero{
    padding:88px 0 64px;
    position:relative;
    overflow:hidden;
  }
  .hero::before{
    content:"";position:absolute;top:-200px;right:-160px;width:560px;height:560px;
    background:radial-gradient(circle, rgba(79,209,197,.14) 0%, transparent 70%);
    pointer-events:none;
  }
  .hero-grid{
    display:grid;grid-template-columns:1.05fr 1fr;gap:56px;align-items:center;
    position:relative;
  }
  .hero h1{
    font-size:clamp(34px,4.4vw,52px);line-height:1.08;margin-bottom:22px;
  }
  .hero h1 .accent{color:var(--teal);}
  .hero p.lead{
    color:var(--muted);font-size:17px;max-width:480px;margin-bottom:32px;
  }
  .hero-ctas{display:flex;gap:14px;flex-wrap:wrap;margin-bottom:40px;}
  .btn-primary{
    font-family:var(--font-mono);font-weight:600;font-size:14px;
    background:var(--teal);color:#04211D;padding:14px 24px;border-radius:7px;
    border:none;cursor:pointer;transition:transform .15s ease, box-shadow .15s ease;
  }
  .btn-primary:hover{transform:translateY(-2px);box-shadow:0 10px 24px rgba(79,209,197,.25);}
  .btn-secondary{
    font-family:var(--font-mono);font-weight:500;font-size:14px;
    background:transparent;color:var(--text);padding:14px 24px;border-radius:7px;
    border:1px solid var(--border);transition:border-color .15s ease, color .15s ease;
  }
  .btn-secondary:hover{border-color:var(--teal);color:var(--teal);}
  .hero-stats{display:flex;gap:36px;}
  .hero-stats div{}
  .hero-stats strong{
    font-family:var(--font-display);font-size:26px;display:block;color:var(--text);
  }
  .hero-stats span{font-size:12.5px;color:var(--muted);}

  /* code editor mock */
  .editor{
    background:var(--panel);border:1px solid var(--border);border-radius:12px;
    overflow:hidden;box-shadow:0 30px 60px -20px rgba(0,0,0,.6);
  }
  .editor-tabs{
    display:flex;background:var(--panel-2);border-bottom:1px solid var(--border);
  }
  .editor-tab{
    font-family:var(--font-mono);font-size:12.5px;color:var(--muted);
    padding:12px 18px;cursor:pointer;border-right:1px solid var(--border);
    display:flex;align-items:center;gap:8px;background:transparent;border-top:none;border-left:none;border-bottom:none;
    transition:color .15s ease, background .15s ease;
  }
  .editor-tab.active{color:var(--text);background:var(--panel);}
  .editor-tab .tab-dot{width:6px;height:6px;border-radius:50%;background:var(--purple);}
  .editor-tab[data-tab="formation"] .tab-dot{background:var(--amber);}
  .editor-body{padding:24px 22px;font-family:var(--font-mono);font-size:13.5px;min-height:280px;}
  .editor-body .line{display:flex;gap:16px;margin-bottom:7px;white-space:pre-wrap;}
  .editor-body .ln{color:#3E4757;user-select:none;width:16px;text-align:right;flex-shrink:0;}
  .kw{color:var(--purple);} .str{color:var(--green);} .fn{color:var(--teal);} .cm{color:var(--muted);} .num{color:var(--amber);}
  .cursor{display:inline-block;width:7px;height:15px;background:var(--teal);vertical-align:middle;animation:blink 1s step-end infinite;}
  @keyframes blink{50%{opacity:0;}}
  .tab-pane{display:none;}
  .tab-pane.active{display:block;}

  /* ---------- SECTIONS ---------- */
  section{padding:96px 0;}
  .section-head{max-width:620px;margin-bottom:56px;}
  .section-head h2{font-size:clamp(26px,3vw,36px);margin:14px 0;}
  .section-head p{color:var(--muted);font-size:16px;}

  /* services - bridge layout */
  .bridge{
    display:grid;grid-template-columns:1fr 90px 1fr;gap:0;align-items:stretch;
  }
  .bridge-col{
    background:var(--panel);border:1px solid var(--border);border-radius:14px;padding:36px 32px;
    display:flex;flex-direction:column;gap:18px;
  }
  .bridge-link{
    display:flex;flex-direction:column;align-items:center;justify-content:center;position:relative;
  }
  .bridge-link .line{width:2px;flex:1;background:repeating-linear-gradient(to bottom, var(--teal) 0 6px, transparent 6px 12px);}
  .bridge-link .node{
    width:14px;height:14px;border-radius:50%;background:var(--bg);border:2px solid var(--teal);
    box-shadow:0 0 12px rgba(79,209,197,.5);
  }
  .service-icon{
    width:42px;height:42px;border-radius:9px;display:flex;align-items:center;justify-content:center;
    font-family:var(--font-mono);font-weight:700;font-size:15px;
  }
  .bridge-col:nth-child(1) .service-icon{background:rgba(179,146,240,.15);color:var(--purple);}
  .bridge-col:nth-child(3) .service-icon{background:rgba(242,184,75,.15);color:var(--amber);}
  .bridge-col h3{font-size:21px;margin-bottom:4px;}
  .bridge-col p{color:var(--muted);font-size:14.5px;}
  .bridge-col ul{list-style:none;margin-top:8px;display:flex;flex-direction:column;gap:9px;}
  .bridge-col li{font-size:14px;color:var(--text);display:flex;gap:10px;align-items:flex-start;}
  .bridge-col li::before{content:"→";color:var(--teal);flex-shrink:0;font-family:var(--font-mono);}
  .bridge-col .mini-cta{
    margin-top:12px;font-family:var(--font-mono);font-size:13px;color:var(--teal);
    display:inline-flex;gap:6px;align-items:center;
  }

  /* services grid (6 cards) */
  .svc-grid{
    display:grid;grid-template-columns:repeat(3,1fr);gap:22px;
  }
  .svc-card{
    background:var(--panel);border:1px solid var(--border);border-radius:14px;
    padding:28px 26px;display:flex;flex-direction:column;gap:14px;
    transition:border-color .15s ease, transform .15s ease;
  }
  .svc-card:hover{border-color:var(--teal-dim);transform:translateY(-3px);}
  .svc-card .service-icon{
    width:42px;height:42px;border-radius:9px;display:flex;align-items:center;justify-content:center;
    font-family:var(--font-mono);font-weight:700;font-size:15px;
  }
  .svc-card:nth-child(6n+1) .service-icon{background:rgba(79,209,197,.15);color:var(--teal);}
  .svc-card:nth-child(6n+2) .service-icon{background:rgba(179,146,240,.15);color:var(--purple);}
  .svc-card:nth-child(6n+3) .service-icon{background:rgba(242,184,75,.15);color:var(--amber);}
  .svc-card:nth-child(6n+4) .service-icon{background:rgba(126,198,153,.15);color:var(--green);}
  .svc-card:nth-child(6n+5) .service-icon{background:rgba(79,209,197,.15);color:var(--teal);}
  .svc-card:nth-child(6n+6) .service-icon{background:rgba(179,146,240,.15);color:var(--purple);}
  .svc-card h3{font-size:18.5px;}
  .svc-card > p{color:var(--muted);font-size:14px;}
  .svc-card ul{list-style:none;display:flex;flex-direction:column;gap:8px;}
  .svc-card li{font-size:13.5px;color:var(--text);display:flex;gap:9px;align-items:flex-start;}
  .svc-card li::before{content:"→";color:var(--teal);flex-shrink:0;font-family:var(--font-mono);}
  .svc-card .mini-cta{
    margin-top:auto;padding-top:6px;font-family:var(--font-mono);font-size:13px;color:var(--teal);
    display:inline-flex;gap:6px;align-items:center;
  }

  /* why us */
  .why-grid{
    display:grid;grid-template-columns:repeat(3,1fr);gap:24px;
  }
  .why-card{
    background:var(--panel);border:1px solid var(--border);border-radius:12px;padding:28px;
    transition:border-color .15s ease, transform .15s ease;
  }
  .why-card:hover{border-color:var(--teal-dim);transform:translateY(-3px);}
  .why-card .num{font-family:var(--font-mono);color:var(--teal);font-size:13px;margin-bottom:14px;}
  .why-card h3{font-size:18px;margin-bottom:10px;}
  .why-card p{color:var(--muted);font-size:14.5px;}

  /* formations catalogue */
  .catalog{
    display:grid;grid-template-columns:repeat(4,1fr);gap:1px;background:var(--border);
    border:1px solid var(--border);border-radius:12px;overflow:hidden;
  }
  .catalog-item{
    background:var(--panel);padding:26px 22px;
  }
  .catalog-item .tag{
    font-family:var(--font-mono);font-size:11px;color:var(--amber);text-transform:uppercase;letter-spacing:.06em;
  }
  .catalog-item .tag.lvl-debutant{color:var(--green);}
  .catalog-item .tag.lvl-intermediaire{color:var(--teal);}
  .catalog-item .tag.lvl-avance{color:var(--purple);}
  .catalog-item .tag.lvl-certifiant{color:var(--amber);}
  .catalog-item h4{font-size:16px;margin:10px 0 8px;font-family:var(--font-display);font-weight:600;}
  .catalog-item p{color:var(--muted);font-size:13.5px;}

  .formation-group{margin-bottom:44px;}
  .formation-group:last-child{margin-bottom:0;}
  .formation-group-head{
    display:flex;align-items:baseline;justify-content:space-between;gap:16px;
    margin-bottom:16px;padding-bottom:12px;border-bottom:1px solid var(--border);
    flex-wrap:wrap;
  }
  .formation-group-head h3{
    font-size:19px;display:flex;align-items:center;gap:10px;
  }
  .formation-group-head h3 .idx{
    font-family:var(--font-mono);font-size:12.5px;color:var(--teal);font-weight:500;
  }
  .formation-group-head span.note{font-size:13px;color:var(--muted);font-family:var(--font-mono);}

  /* search box */
  .cat-search{
    display:flex;align-items:center;gap:10px;
    background:var(--panel);border:1px solid var(--border);border-radius:9px;
    padding:12px 16px;margin-bottom:28px;max-width:480px;
  }
  .cat-search svg{flex-shrink:0;opacity:.6;}
  .cat-search input{
    background:transparent;border:none;padding:0;font-size:14px;color:var(--text);
  }
  .cat-search input:focus{outline:none;}
  .cat-empty{display:none;color:var(--muted);font-size:14px;font-family:var(--font-mono);padding:20px 0;}

  /* accordion */
  .cat-acc{
    background:var(--panel);border:1px solid var(--border);border-radius:12px;
    margin-bottom:12px;overflow:hidden;
  }
  .cat-acc summary{
    list-style:none;cursor:pointer;padding:18px 22px;
    display:flex;align-items:center;justify-content:space-between;gap:16px;
    font-family:var(--font-display);font-weight:600;font-size:16.5px;
  }
  .cat-acc summary::-webkit-details-marker{display:none;}
  .cat-acc summary .s-left{display:flex;align-items:center;gap:14px;}
  .cat-acc summary .s-idx{
    font-family:var(--font-mono);font-weight:500;font-size:12.5px;color:var(--teal);
  }
  .cat-acc summary .s-count{
    font-family:var(--font-mono);font-weight:400;font-size:12px;color:var(--muted);
    border:1px solid var(--border);border-radius:20px;padding:3px 10px;
  }
  .cat-acc summary .chevron{
    font-family:var(--font-mono);color:var(--muted);transition:transform .2s ease;flex-shrink:0;
  }
  .cat-acc[open] summary .chevron{transform:rotate(180deg);}
  .cat-acc[open] summary{border-bottom:1px solid var(--border);}
  .cat-body{padding:20px 22px 24px;}
  .lvl-row{margin-bottom:16px;}
  .lvl-row:last-child{margin-bottom:0;}
  .lvl-label{
    font-family:var(--font-mono);font-size:11.5px;text-transform:uppercase;letter-spacing:.06em;
    display:block;margin-bottom:10px;
  }
  .lvl-c1{color:var(--green);} .lvl-c2{color:var(--teal);} .lvl-c3{color:var(--purple);} .lvl-c4{color:var(--amber);}
  .chips{display:flex;flex-wrap:wrap;gap:8px;}
  .chip{
    font-size:13px;color:var(--text);background:var(--panel-2);border:1px solid var(--border);
    border-radius:7px;padding:7px 12px;transition:border-color .15s ease, opacity .15s ease;
  }
  .chip.hidden{display:none;}
  .cat-acc.hidden{display:none;}
  .lvl-row.hidden{display:none;}

  .subcat{margin-bottom:24px;}
  .subcat:last-child{margin-bottom:0;}
  .subcat-title{
    font-family:var(--font-mono);font-size:13px;font-weight:500;color:var(--text);
    margin-bottom:12px;padding-bottom:8px;border-bottom:1px solid var(--border);
    display:flex;align-items:center;gap:8px;
  }
  .subcat-title::before{content:"◆";color:var(--teal);font-size:8px;}

  /* learning paths */
  .paths-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:22px;margin-top:44px;}
  .path-card{
    background:var(--panel);border:1px solid var(--border);border-radius:14px;padding:28px 26px;
    border-top:3px solid var(--teal);position:relative;
    display:flex;flex-direction:column;
    transition:transform .15s ease, border-color .15s ease;
  }
  .path-card:hover{transform:translateY(-3px);}
  .path-card:nth-child(3n+2){border-top-color:var(--purple);}
  .path-card:nth-child(3n+3){border-top-color:var(--amber);}
  .path-card-head{display:flex;align-items:flex-start;justify-content:space-between;gap:10px;margin-bottom:16px;}
  .path-role-icon{
    width:44px;height:44px;border-radius:10px;display:flex;align-items:center;justify-content:center;
    font-family:var(--font-mono);font-weight:700;font-size:15px;background:rgba(79,209,197,.15);color:var(--teal);
  }
  .path-card:nth-child(3n+2) .path-role-icon{background:rgba(179,146,240,.15);color:var(--purple);}
  .path-card:nth-child(3n+3) .path-role-icon{background:rgba(242,184,75,.15);color:var(--amber);}
  .path-badge{
    font-family:var(--font-mono);font-size:10px;text-transform:uppercase;letter-spacing:.05em;
    padding:4px 10px;border-radius:20px;border:1px solid var(--border);color:var(--muted);white-space:nowrap;
  }
  .path-badge.popular{color:#04211D;background:var(--amber);border-color:var(--amber);font-weight:600;}
  .path-card h4{font-size:19px;margin-bottom:6px;}
  .path-outcome{font-size:13px;color:var(--muted);margin-bottom:18px;line-height:1.5;}
  .path-outcome strong{color:var(--text);font-weight:500;}
  .funding-tag{
    display:inline-flex;align-items:center;gap:6px;font-family:var(--font-mono);font-size:11px;color:var(--teal);
    border:1px solid var(--teal-dim);border-radius:20px;padding:4px 10px;margin-bottom:16px;width:fit-content;
  }
  .funding-tag::before{content:"✓";font-weight:700;}
  .path-card:nth-child(3n+2) .funding-tag{color:var(--purple);border-color:rgba(179,146,240,.35);}
  .path-card:nth-child(3n+3) .funding-tag{color:var(--amber);border-color:rgba(242,184,75,.35);}
  .path-prereq{font-size:13px;color:var(--muted);margin-bottom:16px;line-height:1.5;}
  .path-prereq .k{font-family:var(--font-mono);font-size:11px;color:var(--text);text-transform:uppercase;letter-spacing:.04em;display:block;margin-bottom:4px;}
  .path-meta{
    display:flex;gap:20px;margin-bottom:20px;padding:14px 0;flex-wrap:wrap;
    border-top:1px solid var(--border);border-bottom:1px solid var(--border);
  }
  .path-meta-item{display:flex;flex-direction:column;gap:3px;}
  .path-meta-item .v{font-family:var(--font-display);font-weight:600;font-size:15px;color:var(--text);}
  .path-meta-item .k{font-family:var(--font-mono);font-size:10px;color:var(--muted);text-transform:uppercase;letter-spacing:.04em;}
  .path-certs{margin-bottom:20px;}
  .path-certs-label{
    font-family:var(--font-mono);font-size:11px;color:var(--muted);text-transform:uppercase;
    letter-spacing:.05em;margin-bottom:10px;display:block;
  }
  .cert-badges{display:flex;flex-wrap:wrap;gap:8px;}
  .cert-badge{
    font-family:var(--font-mono);font-size:12px;font-weight:600;color:var(--text);
    background:var(--panel-2);border:1px solid var(--border);border-radius:6px;padding:6px 11px;
    display:inline-flex;align-items:center;gap:6px;
  }
  .cert-badge::before{content:"✓";color:var(--teal);font-weight:700;}
  .path-card:nth-child(3n+2) .cert-badge::before{color:var(--purple);}
  .path-card:nth-child(3n+3) .cert-badge::before{color:var(--amber);}

  .path-steps-label{
    font-family:var(--font-mono);font-size:11px;color:var(--muted);text-transform:uppercase;
    letter-spacing:.05em;margin-bottom:14px;
  }
  .path-steps{list-style:none;counter-reset:step;}
  .path-steps li{
    counter-increment:step;position:relative;padding-left:30px;padding-bottom:12px;font-size:13.5px;color:var(--muted);
    border-left:2px solid var(--border);margin-left:5px;
  }
  .path-steps li:last-child{border-left-color:transparent;padding-bottom:0;}
  .path-steps li::before{
    content:counter(step);position:absolute;left:-11px;top:-1px;width:20px;height:20px;border-radius:50%;
    background:var(--bg);border:2px solid var(--teal);color:var(--teal);font-family:var(--font-mono);font-size:10.5px;
    display:flex;align-items:center;justify-content:center;
  }
  .path-card:nth-child(3n+2) .path-steps li::before{border-color:var(--purple);color:var(--purple);}
  .path-card:nth-child(3n+3) .path-steps li::before{border-color:var(--amber);color:var(--amber);}
  .path-cta{
    margin-top:22px;font-family:var(--font-mono);font-weight:600;font-size:13px;color:var(--teal);
    display:inline-flex;gap:6px;align-items:center;
  }
  .path-card:nth-child(3n+2) .path-cta{color:var(--purple);}
  .path-card:nth-child(3n+3) .path-cta{color:var(--amber);}

  /* experts / team */
  .experts-grid{
    display:grid;grid-template-columns:repeat(5,1fr);gap:20px;
  }
  .expert-card{
    background:var(--panel);border:1px solid var(--border);border-radius:14px;
    padding:26px 20px;text-align:center;
    transition:border-color .15s ease, transform .15s ease;
  }
  .expert-card:hover{border-color:var(--teal-dim);transform:translateY(-3px);}
  .expert-avatar{
    width:64px;height:64px;border-radius:50%;margin:0 auto 16px;
    display:flex;align-items:center;justify-content:center;
    font-family:var(--font-display);font-weight:700;font-size:19px;color:var(--bg);
  }
  .expert-card h4{font-size:16px;margin-bottom:6px;}
  .expert-card p{color:var(--muted);font-size:13px;line-height:1.5;}

  /* program detail modal */
  .chip{cursor:pointer;}
  .chip:hover{border-color:var(--teal);color:var(--teal);}
  .modal-overlay{
    position:fixed;inset:0;background:rgba(6,9,14,.72);backdrop-filter:blur(3px);
    display:none;align-items:center;justify-content:center;z-index:100;padding:24px;
  }
  .modal-overlay.open{display:flex;}
  .modal-panel{
    background:var(--panel);border:1px solid var(--border);border-radius:16px;
    max-width:540px;width:100%;max-height:85vh;overflow-y:auto;
    padding:32px;position:relative;
    box-shadow:0 40px 80px -20px rgba(0,0,0,.6);
  }
  .modal-close{
    position:absolute;top:18px;right:18px;background:var(--panel-2);border:1px solid var(--border);
    color:var(--muted);width:32px;height:32px;border-radius:50%;cursor:pointer;font-size:16px;
    display:flex;align-items:center;justify-content:center;transition:color .15s ease, border-color .15s ease;
  }
  .modal-close:hover{color:var(--text);border-color:var(--teal);}
  .modal-breadcrumb{
    font-family:var(--font-mono);font-size:12px;color:var(--muted);margin-bottom:10px;
    text-transform:uppercase;letter-spacing:.05em;
  }
  .modal-breadcrumb span{color:var(--teal);}
  .modal-panel h3{font-size:24px;margin-bottom:18px;padding-right:30px;}
  .modal-section{margin-bottom:18px;}
  .modal-section:last-child{margin-bottom:0;}
  .modal-section .m-label{
    font-family:var(--font-mono);font-size:11.5px;color:var(--amber);text-transform:uppercase;
    letter-spacing:.06em;display:block;margin-bottom:6px;
  }
  .modal-section p{font-size:14.5px;color:var(--text);line-height:1.6;}
  .pm-chapters{list-style:none;display:flex;flex-direction:column;gap:8px;}
  .pm-chapters li{
    font-size:14px;color:var(--text);line-height:1.5;padding-left:18px;position:relative;
  }
  .pm-chapters li::before{
    content:"→";position:absolute;left:0;color:var(--teal);font-family:var(--font-mono);
  }
  .modal-note{
    margin-top:22px;padding-top:16px;border-top:1px solid var(--border);
    font-size:12.5px;color:var(--muted);
  }
  .modal-cta{
    margin-top:20px;display:inline-flex;font-family:var(--font-mono);font-weight:600;font-size:13.5px;
    background:var(--teal);color:#04211D;padding:11px 20px;border-radius:7px;
  }

  /* process timeline for staffing */
  .process{
    display:flex;flex-direction:column;border-left:2px solid var(--border);margin-left:10px;
  }
  .process-step{
    position:relative;padding:0 0 40px 32px;
  }
  .process-step:last-child{padding-bottom:0;}
  .process-step::before{
    content:"";position:absolute;left:-7px;top:2px;width:12px;height:12px;border-radius:50%;
    background:var(--bg);border:2px solid var(--teal);
  }
  .process-step h4{font-size:16.5px;margin-bottom:6px;}
  .process-step p{color:var(--muted);font-size:14.5px;max-width:520px;}
  .process-step .ptag{font-family:var(--font-mono);font-size:11.5px;color:var(--muted);}

  /* trust logos */
  .trust{border-top:1px solid var(--border);border-bottom:1px solid var(--border);padding:40px 0;}
  .trust .wrap{display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:24px;}
  .trust-label{font-family:var(--font-mono);font-size:12.5px;color:var(--muted);white-space:nowrap;}
  .trust-logos{display:flex;gap:40px;flex-wrap:wrap;color:var(--muted);font-family:var(--font-display);font-weight:600;font-size:17px;opacity:.7;}

  /* contact */
  .contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:56px;align-items:start;}
  .contact-info h2{font-size:clamp(26px,3vw,36px);margin:14px 0 18px;}
  .contact-info p{color:var(--muted);font-size:16px;margin-bottom:28px;max-width:420px;}
  .contact-detail{display:flex;gap:12px;margin-bottom:16px;font-size:14.5px;}
  .contact-detail .k{font-family:var(--font-mono);color:var(--teal);width:90px;flex-shrink:0;}
  form{background:var(--panel);border:1px solid var(--border);border-radius:14px;padding:32px;}
  .form-row{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-bottom:14px;}
  label{font-size:12.5px;color:var(--muted);font-family:var(--font-mono);display:block;margin-bottom:6px;}
  input, select, textarea{
    width:100%;background:var(--panel-2);border:1px solid var(--border);border-radius:7px;
    padding:11px 12px;color:var(--text);font-family:var(--font-body);font-size:14px;
  }
  input:focus, select:focus, textarea:focus{border-color:var(--teal);outline:none;}
  .field{margin-bottom:14px;}
  textarea{resize:vertical;min-height:90px;}
  .form-submit{
    width:100%;margin-top:6px;font-family:var(--font-mono);font-weight:600;font-size:14px;
    background:var(--teal);color:#04211D;padding:13px;border-radius:7px;border:none;cursor:pointer;
    transition:transform .15s ease;
  }
  .form-submit:hover{transform:translateY(-2px);}
  .form-note{font-size:12px;color:var(--muted);margin-top:10px;text-align:center;}

  footer{border-top:1px solid var(--border);padding:36px 0;}
  footer .wrap{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px;}
  footer p{color:var(--muted);font-size:13px;}
  .footer-links{display:flex;gap:22px;font-size:13px;color:var(--muted);}
  .footer-links a:hover{color:var(--text);}

  .catalog.cols-3{grid-template-columns:repeat(3,1fr);}
  @media (max-width:920px){
    .hero-grid{grid-template-columns:1fr;}
    .bridge{grid-template-columns:1fr;}
    .svc-grid{grid-template-columns:1fr 1fr;}
    .bridge-link{flex-direction:row;padding:14px 0;}
    .bridge-link .line{width:auto;flex:1;height:2px;background:repeating-linear-gradient(to right, var(--teal) 0 6px, transparent 6px 12px);}
    .why-grid{grid-template-columns:1fr;}
    .paths-grid{grid-template-columns:1fr;}
    .experts-grid{grid-template-columns:repeat(2,1fr);}
    .catalog{grid-template-columns:1fr 1fr;}
    .catalog.cols-3{grid-template-columns:1fr 1fr;}
    .contact-grid{grid-template-columns:1fr;}
    .nav-links{display:none;}
    .burger{display:block;}
  }
  @media (max-width:560px){
    .catalog{grid-template-columns:1fr;}
    .form-row{grid-template-columns:1fr;}
    .hero-stats{flex-wrap:wrap;gap:22px;}
    .experts-grid{grid-template-columns:1fr;}
    .svc-grid{grid-template-columns:1fr;}
  }
  @media (prefers-reduced-motion: reduce){
    *{animation:none !important;transition:none !important;}
    html{scroll-behavior:auto;}
  }

    .path-target{margin:10px 0 12px;font-size:13px;line-height:1.5;opacity:.92}
    .path-target .k{display:block;font-weight:700;margin-bottom:3px}

</style>
</head>
<body>

<header>
  <nav>
    <div class="logo"><span class="dot"></span>Smart<span class="br">IT</span></div>
    <div class="nav-links">
      <a href="#services">Services</a>
      <a href="#experts">Experts</a>
      <a href="#formations">Formations</a>
      <a href="#process">Méthode</a>
      <a href="#contact">Contact</a>
    </div>
    <a href="#contact" class="nav-cta">Discutons de votre besoin</a>
  </nav>
</header>

<section class="hero">
  <div class="wrap hero-grid">
    <div>
      <p class="eyebrow">Solutions IT & Cybersécurité</p>
      <h1>Des <span class="accent">solutions IT sécurisées</span> pour l'entreprise, des <span class="accent">équipes</span> qui montent en compétences.</h1>
      <p class="lead">SmartIT conçoit et déploie des solutions IT sécurisées et performantes pour les entreprises, et accompagne les équipes techniques grâce à des formations spécialisées en réseaux, cybersécurité et cloud computing.</p>
      <div class="hero-ctas">
        <button class="btn-primary" onclick="document.getElementById('services').scrollIntoView()">Voir nos services</button>
        <a href="#contact" class="btn-secondary">Demander un devis</a>
      </div>
      <div class="hero-stats">
        <div><strong>150+</strong><span>infrastructures sécurisées</span></div>
        <div><strong>40+</strong><span>entreprises accompagnées</span></div>
        <div><strong>900h</strong><span>de formation dispensées / an</span></div>
      </div>
    </div>

    <div class="editor">
      <div class="editor-tabs">
        <button class="editor-tab active" data-tab="intermediation" onclick="switchTab('intermediation')">
          <span class="tab-dot"></span>solutions-it.sh
        </button>
        <button class="editor-tab" data-tab="formation" onclick="switchTab('formation')">
          <span class="tab-dot"></span>formation.js
        </button>
      </div>
      <div class="editor-body">
        <div class="tab-pane active" id="pane-intermediation">
          <div class="line"><span class="ln">1</span><span><span class="cm">#!/bin/smartit</span></span></div>
          <div class="line"><span class="ln">2</span><span><span class="fn">audit_reseau</span> --client <span class="str">"votre-entreprise"</span></span></div>
          <div class="line"><span class="ln">3</span><span><span class="cm"># 4 failles critiques détectées</span></span></div>
          <div class="line"><span class="ln">4</span><span><span class="fn">deployer_pare_feu</span> --niveau <span class="str">avance</span></span></div>
          <div class="line"><span class="ln">5</span><span><span class="fn">migrer_cloud</span> --provider <span class="str">azure</span> --secure <span class="kw">true</span></span></div>
          <div class="line"><span class="ln">6</span><span><span class="cm"># supervision 24/7 activée</span><span class="cursor"></span></span></div>
        </div>
        <div class="tab-pane" id="pane-formation">
          <div class="line"><span class="ln">1</span><span><span class="kw">const</span> equipe = <span class="str">"5 techniciens réseau"</span>;</span></div>
          <div class="line"><span class="ln">2</span><span><span class="kw">const</span> parcours = smartit.<span class="fn">construire</span>(equipe, {</span></div>
          <div class="line"><span class="ln">3</span><span>&nbsp;&nbsp;theme: <span class="str">"Réseau, Cloud & Cyber"</span>, duree: <span class="num">35</span></span></div>
          <div class="line"><span class="ln">4</span><span>});</span></div>
          <div class="line"><span class="ln">5</span><span>parcours.<span class="fn">certifier</span>(); <span class="cm">// éligible OPCO</span></span></div>
          <div class="line"><span class="ln">6</span><span><span class="cm">// intra, inter, ou hybride</span><span class="cursor"></span></span></div>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="trust">
  <div class="wrap">
    <span class="trust-label">ILS NOUS FONT CONFIANCE</span>
    <div class="trust-logos">
      <span>NOVALINK</span><span>ORBIT&nbsp;FINANCE</span><span>GRANITE&nbsp;RETAIL</span><span>ALTIMA</span><span>PIXEL&nbsp;WORKS</span>
    </div>
  </div>
</div>

<section id="services">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">Nos services</p>
      <h2>De la conception à l'exploitation, tout ce dont vous avez besoin</h2>
      <p>Déploiement d'infrastructures, intégration d'outils de sécurité, installation d'équipements réseau, audit, formation ou renfort d'équipe : nos ingénieurs interviennent à chaque étape.</p>
    </div>

    <div class="svc-grid">
      <div class="svc-card">
        <div class="service-icon">01</div>
        <h3>Déploiement de projets IT</h3>
        <p>Conception, mise en œuvre et migration de vos infrastructures IT de bout en bout.</p>
        <ul>
          <li>Étude d'architecture et cahier des charges</li>
          <li>Déploiement de serveurs, réseaux et environnements virtualisés</li>
          <li>Migration et bascule en production</li>
          <li>Documentation et transfert de compétences</li>
        </ul>
        <a href="#contact" class="mini-cta">Exprimer un besoin →</a>
      </div>

      <div class="svc-card">
        <div class="service-icon">02</div>
        <h3>Intégration SOC & outils de sécurité</h3>
        <p>Mise en place et intégration de vos outils de supervision et de détection.</p>
        <ul>
          <li>Déploiement de SIEM (Splunk, Wazuh, QRadar, Sentinel)</li>
          <li>Installation et configuration des agents de supervision</li>
          <li>Intégration et corrélation entre les outils</li>
          <li>Mise en place de tableaux de bord et d'alerting</li>
        </ul>
        <a href="#contact" class="mini-cta">Exprimer un besoin →</a>
      </div>

      <div class="svc-card">
        <div class="service-icon">03</div>
        <h3>Réseau & sécurité périmétrique</h3>
        <p>Installation et configuration de vos équipements réseau et de sécurité.</p>
        <ul>
          <li>Configuration de routeurs et switches</li>
          <li>Déploiement de pare-feu et systèmes IDS/IPS</li>
          <li>Journalisation centralisée (syslog)</li>
          <li>Haute disponibilité réseau (switch, routeur)</li>
        </ul>
        <a href="#contact" class="mini-cta">Exprimer un besoin →</a>
      </div>

      <div class="svc-card">
        <div class="service-icon">04</div>
        <h3>Cybersécurité & audit</h3>
        <p>Audit, durcissement et mise en conformité de vos systèmes d'information.</p>
        <ul>
          <li>Audit de sécurité et analyse de vulnérabilités</li>
          <li>Durcissement des systèmes et des accès</li>
          <li>Accompagnement ISO 27001 / conformité RGPD</li>
          <li>Tests d'intrusion (pentest)</li>
        </ul>
        <a href="#contact" class="mini-cta">Exprimer un besoin →</a>
      </div>

      <div class="svc-card">
        <div class="service-icon">05</div>
        <h3>Formations Réseau, Cloud & Cyber</h3>
        <p>Des parcours conçus par nos consultants terrain, pour vos équipes techniques.</p>
        <ul>
          <li>Programmes intra-entreprise sur mesure</li>
          <li>Sessions inter-entreprises et formats hybrides</li>
          <li>Réseaux, cybersécurité, cloud computing</li>
          <li>Formations éligibles au financement OPCO</li>
        </ul>
        <a href="#formations" class="mini-cta">Voir le catalogue →</a>
      </div>

      <div class="svc-card">
        <div class="service-icon">06</div>
        <h3>Intermédiation IT — Freelance & CDI</h3>
        <p>Mise à disposition de nos ingénieurs pour renforcer vos équipes.</p>
        <ul>
          <li>Consultants réseau, sécurité, cloud, système</li>
          <li>Missions courtes ou longues en régie (freelance)</li>
          <li>Recrutement et placement en CDI</li>
          <li>Un référent technique dédié tout au long de la mission</li>
        </ul>
        <a href="#contact" class="mini-cta">Exprimer un besoin →</a>
      </div>
    </div>
  </div>
</section>

<section id="pourquoi">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">Pourquoi SmartIT</p>
      <h2>Ce qui change quand la sécurité et la formation viennent du même endroit</h2>
    </div>
    <div class="why-grid">
      <div class="why-card">
        <div class="num">01</div>
        <h3>Des formateurs qui déploient aussi</h3>
        <p>Nos formateurs interviennent d'abord sur le terrain, en mission. Le contenu pédagogique reste collé aux pratiques réelles des réseaux et infrastructures.</p>
      </div>
      <div class="why-card">
        <div class="num">02</div>
        <h3>Une seule interface</h3>
        <p>Un même référent peut piloter la sécurisation de votre infrastructure et la montée en compétences de l'équipe qui la maintiendra ensuite.</p>
      </div>
      <div class="why-card">
        <div class="num">03</div>
        <h3>Une veille continue</h3>
        <p>Les menaces et technologies évoluent vite : nos parcours de formation et nos solutions déployées sont mis à jour au même rythme.</p>
      </div>
    </div>
  </div>
</section>

<section id="experts">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">L'équipe</p>
      <h2>Nos experts</h2>
      <p>Des consultants qui interviennent en mission et forment aussi — le contenu de nos programmes vient directement de leur pratique terrain.</p>
    </div>
    <div class="experts-grid">
      <div class="expert-card">
        <div class="expert-avatar" style="background:var(--purple);">MN</div>
        <h4>Mohamed Naceur</h4>
        <p>Expert en Cybersécurité</p>
      </div>
      <div class="expert-card">
        <div class="expert-avatar" style="background:var(--teal);">FC</div>
        <h4>Farouk Chaabani</h4>
        <p>Expert en Réseaux & Sécurité</p>
      </div>
      <div class="expert-card">
        <div class="expert-avatar" style="background:var(--amber);">TJ</div>
        <h4>Tarek J.</h4>
        <p>Expert en Systèmes, Réseaux, Sécurité & Cyber</p>
      </div>
      <div class="expert-card">
        <div class="expert-avatar" style="background:var(--green);">I</div>
        <h4>Imen</h4>
        <p>Expert en Développement</p>
      </div>
      <div class="expert-card">
        <div class="expert-avatar" style="background:var(--purple);">W</div>
        <h4>Wael</h4>
        <p>Expert Cloud</p>
      </div>
    </div>
  </div>
</section>

<section id="formations">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">Catalogue formation</p>
      <h2>3 grands domaines, du débutant à la certification</h2>
      <p>Réseau, Cloud, et Sécurité & Cyber : chaque domaine regroupe plusieurs sous-catégories, avec un point d'entrée débutant et des préparations aux certifications reconnues.</p>
    </div>

    <div class="cat-search">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="7"></circle><line x1="21" y1="21" x2="16.65" y2="16.65"></line></svg>
      <input type="text" id="catSearch" placeholder="Rechercher une formation, une certification…">
    </div>
    <p class="cat-empty" id="catEmpty">Aucune formation ne correspond à cette recherche.</p>

    <div id="catAccordions">

      <details class="cat-acc" data-domain="reseau" open>
        <summary><span class="s-left"><span class="s-idx">01</span><span class="s-name">Réseau</span><span class="s-count">32</span></span><span class="chevron">▾</span></summary>
        <div class="cat-body">
          <div class="subcat">
            <h4 class="subcat-title">Réseau & Infrastructure</h4>
            <div class="lvl-row"><span class="lvl-label lvl-c1">Débutant</span><div class="chips">
            <span class="chip">Fondamentaux Réseau</span><span class="chip">TCP/IP, OSI, VLAN, DNS, DHCP</span><span class="chip">Introduction au Switching & Routing</span><span class="chip">Initiation aux réseaux Wi-Fi</span>
          </div></div>
          <div class="lvl-row"><span class="lvl-label lvl-c2">Intermédiaire</span><div class="chips">
            <span class="chip">CCNA</span><span class="chip">Administration Cisco</span><span class="chip">Switching & Routing avancé</span><span class="chip">Troubleshooting Réseau</span>
          </div></div>
          <div class="lvl-row"><span class="lvl-label lvl-c3">Avancé</span><div class="chips">
            <span class="chip">CCNP Enterprise</span><span class="chip">Design Réseau d'Entreprise</span><span class="chip">SD-WAN</span><span class="chip">Automatisation Réseau</span>
          </div></div>
          </div>
          <div class="subcat">
            <h4 class="subcat-title">Fortinet</h4>
            <div class="lvl-row"><span class="lvl-label lvl-c1">Niveau 1</span><div class="chips">
            <span class="chip">FortiGate Administration</span><span class="chip">FortiGate Security</span><span class="chip">VPN SSL/IPSec</span>
          </div></div>
          <div class="lvl-row"><span class="lvl-label lvl-c2">Niveau 2</span><div class="chips">
            <span class="chip">FortiManager</span><span class="chip">FortiAnalyzer</span><span class="chip">FortiAuthenticator</span><span class="chip">FortiClient EMS</span>
          </div></div>
          <div class="lvl-row"><span class="lvl-label lvl-c3">Niveau 3</span><div class="chips">
            <span class="chip">FortiSIEM</span><span class="chip">FortiWeb</span><span class="chip">FortiMail</span><span class="chip">Secure SD-WAN</span><span class="chip">Zero Trust Network Access (ZTNA)</span>
          </div></div>
          </div>
          <div class="subcat">
            <h4 class="subcat-title">Linux & Systèmes</h4>
            <div class="lvl-row"><div class="chips">
            <span class="chip">Linux Administration</span><span class="chip">Linux Security</span><span class="chip">Windows Server Administration</span><span class="chip">Active Directory</span><span class="chip">Group Policy</span><span class="chip">PowerShell</span><span class="chip">Virtualisation VMware</span><span class="chip">Hyper-V</span>
          </div></div>
          </div>
        </div>
      </details>

      <details class="cat-acc" data-domain="cloud">
        <summary><span class="s-left"><span class="s-idx">02</span><span class="s-name">Cloud</span><span class="s-count">28</span></span><span class="chevron">▾</span></summary>
        <div class="cat-body">
          <div class="subcat">
            <h4 class="subcat-title">Cloud Computing</h4>
            <div class="lvl-row"><span class="lvl-label lvl-c1">Fondamentaux</span><div class="chips">
            <span class="chip">Introduction au Cloud</span><span class="chip">Cloud Fundamentals</span><span class="chip">Cloud Security Fundamentals</span>
          </div></div>
          <div class="lvl-row"><span class="lvl-label lvl-c2">Microsoft Azure</span><div class="chips">
            <span class="chip">AZ-900</span><span class="chip">AZ-104</span><span class="chip">AZ-500</span><span class="chip">Azure Security Engineer</span><span class="chip">Microsoft Defender</span><span class="chip">Microsoft Sentinel</span>
          </div></div>
          <div class="lvl-row"><span class="lvl-label lvl-c3">AWS</span><div class="chips">
            <span class="chip">AWS Cloud Practitioner</span><span class="chip">AWS Solutions Architect</span><span class="chip">AWS Security Specialty</span>
          </div></div>
          <div class="lvl-row"><span class="lvl-label lvl-c4">Google Cloud</span><div class="chips">
            <span class="chip">Google Cloud Fundamentals</span><span class="chip">Google Cloud Security</span>
          </div></div>
          </div>
          <div class="subcat">
            <h4 class="subcat-title">Microsoft Security</h4>
            <div class="lvl-row"><div class="chips">
            <span class="chip">Microsoft 365 Security</span><span class="chip">Entra ID (Azure AD)</span><span class="chip">Microsoft Defender XDR</span><span class="chip">Microsoft Sentinel SIEM</span><span class="chip">Intune</span><span class="chip">Purview</span><span class="chip">Data Loss Prevention (DLP)</span>
          </div></div>
          </div>
          <div class="subcat">
            <h4 class="subcat-title">DevSecOps</h4>
            <div class="lvl-row"><div class="chips">
            <span class="chip">DevSecOps Fundamentals</span><span class="chip">Docker Security</span><span class="chip">Kubernetes Security</span><span class="chip">GitLab Security</span><span class="chip">CI/CD Security</span><span class="chip">Infrastructure as Code Security</span><span class="chip">Container Security</span>
          </div></div>
          </div>
        </div>
      </details>

      <details class="cat-acc" data-domain="cyber">
        <summary><span class="s-left"><span class="s-idx">03</span><span class="s-name">Sécurité & Cyber</span><span class="s-count">76</span></span><span class="chevron">▾</span></summary>
        <div class="cat-body">
          <div class="subcat">
            <h4 class="subcat-title">Cybersécurité</h4>
            <div class="lvl-row"><span class="lvl-label lvl-c1">Débutant</span><div class="chips">
            <span class="chip">Sensibilisation à la cybersécurité</span><span class="chip">Hygiène numérique</span><span class="chip">Introduction à la sécurité informatique</span><span class="chip">Gestion des mots de passe</span><span class="chip">Sécurité des emails</span>
          </div></div>
          <div class="lvl-row"><span class="lvl-label lvl-c2">Technique</span><div class="chips">
            <span class="chip">Security+</span><span class="chip">Cybersécurité opérationnelle</span><span class="chip">Gestion des vulnérabilités</span><span class="chip">Analyse de risques</span><span class="chip">Sécurité des infrastructures</span>
          </div></div>
          <div class="lvl-row"><span class="lvl-label lvl-c3">Avancé</span><div class="chips">
            <span class="chip">CEH</span><span class="chip">CISSP</span><span class="chip">CISM</span><span class="chip">CASP+</span><span class="chip">Architecture de sécurité</span><span class="chip">SOC Analyst</span><span class="chip">Threat Intelligence</span><span class="chip">Incident Response</span><span class="chip">Digital Forensics</span>
          </div></div>
          </div>
          <div class="subcat">
            <h4 class="subcat-title">SOC & Blue Team</h4>
            <div class="lvl-row"><div class="chips">
            <span class="chip">SOC Analyst Level 1</span><span class="chip">SOC Analyst Level 2</span><span class="chip">SIEM Fundamentals</span><span class="chip">QRadar</span><span class="chip">Splunk</span><span class="chip">Microsoft Sentinel</span><span class="chip">Threat Hunting</span><span class="chip">Incident Response</span><span class="chip">Malware Analysis Fundamentals</span>
          </div></div>
          </div>
          <div class="subcat">
            <h4 class="subcat-title">Gouvernance, Risques & Conformité (GRC)</h4>
            <div class="lvl-row"><div class="chips">
            <span class="chip">ISO 27001 Foundation</span><span class="chip">ISO 27001 Lead Implementer</span><span class="chip">ISO 27001 Lead Auditor</span><span class="chip">ISO 27005 Risk Management</span><span class="chip">ISO 22301</span><span class="chip">ISO 31000</span><span class="chip">NIST Cybersecurity Framework</span><span class="chip">NIST Risk Management Framework</span><span class="chip">PCI-DSS</span><span class="chip">RGPD / GDPR</span><span class="chip">Audit de sécurité</span>
          </div></div>
          </div>
          <div class="subcat">
            <h4 class="subcat-title">Management de la Sécurité</h4>
            <div class="lvl-row"><div class="chips">
            <span class="chip">RSSI / CISO Foundation</span><span class="chip">CISO Executive Program</span><span class="chip">Gestion des risques cyber</span><span class="chip">Gouvernance de la cybersécurité</span><span class="chip">Tableaux de bord cyber</span><span class="chip">Gestion des fournisseurs tiers</span><span class="chip">Cyber Crisis Management</span><span class="chip">Business Continuity Management</span>
          </div></div>
          </div>
          <div class="subcat">
            <h4 class="subcat-title">Pentest & Red Team</h4>
            <div class="lvl-row"><div class="chips">
            <span class="chip">Ethical Hacking Fundamentals</span><span class="chip">CEH</span><span class="chip">Pentest Web</span><span class="chip">Pentest Active Directory</span><span class="chip">Pentest Interne</span><span class="chip">OWASP Top 10</span><span class="chip">Burp Suite</span><span class="chip">Kali Linux</span><span class="chip">Metasploit Fundamentals</span>
          </div></div>
          </div>
          <div class="subcat">
            <h4 class="subcat-title">Intelligence Artificielle & IT Moderne</h4>
            <div class="lvl-row"><div class="chips">
            <span class="chip">IA pour les professionnels IT</span><span class="chip">IA pour RSSI et Managers</span><span class="chip">ChatGPT pour les entreprises</span><span class="chip">IA et cybersécurité</span><span class="chip">Prompt Engineering</span><span class="chip">Automatisation avec IA</span>
          </div></div>
          </div>
          <div class="subcat">
            <h4 class="subcat-title">Gestion de Projet IT</h4>
            <div class="lvl-row"><div class="chips">
            <span class="chip">ITIL Foundation</span><span class="chip">ITIL 4</span><span class="chip">COBIT</span><span class="chip">PMP Preparation</span><span class="chip">Prince2 Foundation</span><span class="chip">Agile Scrum</span><span class="chip">Scrum Master</span><span class="chip">Product Owner</span>
          </div></div>
          </div>
          <div class="subcat">
            <h4 class="subcat-title">Formations Métiers Entreprise</h4>
            <div class="lvl-row"><div class="chips">
            <span class="chip">Sensibilisation cybersécurité pour employés</span><span class="chip">Sécurité pour RH</span><span class="chip">Sécurité pour Finance</span><span class="chip">Sécurité pour Direction Générale</span><span class="chip">Sécurité pour Développeurs</span><span class="chip">Protection des données personnelles</span>
          </div></div>
          </div>
        </div>
      </details>

    </div>

    <div class="catalog-item" style="margin-top:8px;border:1px dashed var(--border);border-radius:12px;">
      <span class="tag">Sur mesure</span>
      <h4>Un domaine que vous ne trouvez pas ici ?</h4>
      <p>Nous construisons avec vous un parcours dédié, quel que soit le niveau de départ de votre équipe.</p>
    </div>

    <div class="section-head" style="margin-top:56px;">
  <p class="eyebrow">Parcours métiers</p>
  <h2>Six parcours conseillés, très demandés</h2>
  <p>Des parcours professionnels construits autour des compétences les plus recherchées, du Réseau au Cloud et à la Cybersécurité.</p>
</div>

<div class="paths-grid">

  <!-- 01 — NETWORK ENGINEER -->
  <div class="path-card">
    <div class="path-card-head">
      <div class="path-role-icon">NE</div>
      <span class="path-badge popular">Très demandé</span>
    </div>
    <h4>Network Engineer</h4>
    <p class="path-outcome">Débouché : <strong>Security Engineer / Security Architect / Consultant cybersécurité</strong>, capable de concevoir et sécuriser des architectures IT modernes.</p>
    <p class="path-target"><span class="k">Métiers visés</span>Administrateur réseau, ingénieur réseau, ingénieur réseau & sécurité</p>
        <span class="funding-tag">Éligible financement OPCO</span>
    <p class="path-prereq"><span class="k">Prérequis</span>Expérience en réseau, systèmes ou cybersécurité recommandée.</p>
    <div class="path-meta">
      <div class="path-meta-item"><div class="v">7</div><div class="k">Modules</div></div>
      <div class="path-meta-item"><div class="v">10-12 sem.</div><div class="k">Durée indicative</div></div>
      <div class="path-meta-item"><div class="v">Débutant</div><div class="k">Niveau de départ</div></div>
    </div>
    <div class="path-certs">
      <span class="path-certs-label">Certifications visées</span>
      <div class="cert-badges"><span class="cert-badge">Security+</span><span class="cert-badge">CEH</span><span class="cert-badge">CISSP</span></div>
    </div>
    <p class="path-steps-label">Ordre du parcours</p>
    <ol class="path-steps">
          <li>Cybersécurité opérationnelle</li>
          <li>Network Security</li>
          <li>Security Architecture</li>
          <li>Gestion des vulnérabilités</li>
          <li>Zero Trust Architecture</li>
          <li>IAM & PAM</li>
          <li>Cloud Security Architecture</li>
          <li>Audit & Security Assessment</li>
        </ol>
    <a href="#contact" class="path-cta">Démarrer ce parcours →</a>
  </div>

  <!-- 02 — CLOUD ENGINEER -->
  <div class="path-card">
    <div class="path-card-head">
      <div class="path-role-icon">CE</div>
      <span class="path-badge popular">Très demandé</span>
    </div>
    <h4>Cloud Engineer</h4>
    <p class="path-outcome">Débouché : <strong>Cloud Engineer / Cloud Administrator</strong>, capable de déployer, administrer et superviser des infrastructures Cloud modernes.</p>
    <span class="funding-tag">Éligible financement OPCO</span>
    <p class="path-prereq"><span class="k">Prérequis</span>Notions de réseaux et de systèmes recommandées.</p>
    <div class="path-meta">
      <div class="path-meta-item"><div class="v">7</div><div class="k">Modules</div></div>
      <div class="path-meta-item"><div class="v">12-14 sem.</div><div class="k">Durée indicative</div></div>
      <div class="path-meta-item"><div class="v">Intermédiaire</div><div class="k">Niveau de départ</div></div>
    </div>
    <div class="path-certs">
      <span class="path-certs-label">Certifications visées</span>
      <div class="cert-badges"><span class="cert-badge">AZ-900</span><span class="cert-badge">AZ-104</span><span class="cert-badge">AWS</span></div>
    </div>
    <p class="path-steps-label">Ordre du parcours</p>
    <ol class="path-steps">
      <li>Cloud Fundamentals</li>
      <li>Microsoft Azure AZ-900</li>
      <li>Azure Administration AZ-104</li>
      <li>AWS Fundamentals</li>
      <li>Cloud Networking</li>
      <li>Docker & Containers</li>
      <li>Cloud Architecture & Operations</li>
    </ol>
    <a href="#contact" class="path-cta">Démarrer ce parcours →</a>
  </div>

  <!-- 03 — SOC ANALYST -->
  <div class="path-card">
    <div class="path-card-head">
      <div class="path-role-icon">SOC</div>
      <span class="path-badge popular">Le plus demandé</span>
    </div>
    <h4>SOC Analyst / Blue Team</h4>
    <p class="path-outcome">Débouché : <strong>analyste SOC L1/L2 / Cybersecurity Analyst</strong>, capable de détecter, analyser et répondre aux incidents de sécurité.</p>
    <span class="funding-tag">Éligible financement OPCO</span>
    <p class="path-prereq"><span class="k">Prérequis</span>Bases en réseaux ou première expérience IT recommandée.</p>
    <div class="path-meta">
      <div class="path-meta-item"><div class="v">8</div><div class="k">Modules</div></div>
      <div class="path-meta-item"><div class="v">12-16 sem.</div><div class="k">Durée indicative</div></div>
      <div class="path-meta-item"><div class="v">Intermédiaire</div><div class="k">Niveau de départ</div></div>
    </div>
    <div class="path-certs">
      <span class="path-certs-label">Certifications visées</span>
      <div class="cert-badges"><span class="cert-badge">Security+</span><span class="cert-badge">Splunk</span><span class="cert-badge">Microsoft Sentinel</span></div>
    </div>
    <p class="path-steps-label">Ordre du parcours</p>
    <ol class="path-steps">
      <li>Security Fundamentals</li>
      <li>Network Security</li>
      <li>SIEM Fundamentals</li>
      <li>Splunk / Wazuh / Sentinel</li>
      <li>Threat Intelligence</li>
      <li>MITRE ATT&CK</li>
      <li>Incident Response</li>
      <li>Threat Hunting</li>
    </ol>
    <a href="#contact" class="path-cta">Démarrer ce parcours →</a>
  </div>

  <!-- 04 — CLOUD SECURITY -->
  <div class="path-card">
    <div class="path-card-head">
      <div class="path-role-icon">CS</div>
      <span class="path-badge">Très demandé</span>
    </div>
    <h4>Cloud Security Engineer</h4>
    <p class="path-outcome">Débouché : <strong>Cloud Security Engineer / Cloud Security Analyst</strong>, capable de sécuriser des environnements Azure et Cloud hybrides.</p>
    <span class="funding-tag">Éligible financement OPCO</span>
    <p class="path-prereq"><span class="k">Prérequis</span>Bases en réseaux, systèmes et Cloud recommandées.</p>
    <div class="path-meta">
      <div class="path-meta-item"><div class="v">8</div><div class="k">Modules</div></div>
      <div class="path-meta-item"><div class="v">12-16 sem.</div><div class="k">Durée indicative</div></div>
      <div class="path-meta-item"><div class="v">Intermédiaire</div><div class="k">Niveau de départ</div></div>
    </div>
    <div class="path-certs">
      <span class="path-certs-label">Certifications visées</span>
      <div class="cert-badges"><span class="cert-badge">AZ-900</span><span class="cert-badge">AZ-500</span><span class="cert-badge">Security+</span></div>
    </div>
    <p class="path-steps-label">Ordre du parcours</p>
    <ol class="path-steps">
      <li>Cloud Security Fundamentals</li>
      <li>Azure AZ-900</li>
      <li>Azure Security AZ-500</li>
      <li>Entra ID & IAM</li>
      <li>Microsoft Defender for Cloud</li>
      <li>Microsoft Sentinel</li>
      <li>Zero Trust</li>
      <li>Cloud Security Architecture</li>
    </ol>
    <a href="#contact" class="path-cta">Démarrer ce parcours →</a>
  </div>

  <!-- 05 — GRC -->
  <div class="path-card">
    <div class="path-card-head">
      <div class="path-role-icon" style="font-size:12px;">GRC</div>
      <span class="path-badge">Parcours expert</span>
    </div>
    <h4>Consultant GRC & ISO 27001</h4>
    <p class="path-outcome">Débouché : <strong>consultant GRC / Risk & Compliance / ISO 27001</strong>, capable d'accompagner les organisations dans leur gouvernance, leurs risques et leur conformité.</p>
    <span class="funding-tag">Éligible financement OPCO</span>
    <p class="path-prereq"><span class="k">Prérequis</span>Aucun prérequis technique — appétence pour la gouvernance et la conformité.</p>
    <div class="path-meta">
      <div class="path-meta-item"><div class="v">8</div><div class="k">Modules</div></div>
      <div class="path-meta-item"><div class="v">12-16 sem.</div><div class="k">Durée indicative</div></div>
      <div class="path-meta-item"><div class="v">Débutant</div><div class="k">Niveau de départ</div></div>
    </div>
    <div class="path-certs">
      <span class="path-certs-label">Certifications visées</span>
      <div class="cert-badges"><span class="cert-badge">ISO 27001 Foundation</span><span class="cert-badge">ISO 27001 Lead Implementer</span><span class="cert-badge">ISO 27005</span></div>
    </div>
    <p class="path-steps-label">Ordre du parcours</p>
    <ol class="path-steps">
      <li>Introduction à la Gouvernance Sécurité</li>
      <li>Analyse et Gestion des Risques</li>
      <li>ISO 27001 Foundation</li>
      <li>ISO 27001 Lead Implementer</li>
      <li>ISO 27005 Risk Management</li>
      <li>RGPD / GDPR</li>
      <li>NIS2 & DORA</li>
      <li>Audit de sécurité</li>
    </ol>
    <a href="#contact" class="path-cta">Démarrer ce parcours →</a>
  </div>

  <!-- 06 — SECURITY ENGINEER / ARCHITECT -->
  <div class="path-card">
    <div class="path-card-head">
      <div class="path-role-icon">SE</div>
      <span class="path-badge">Parcours expert</span>
    </div>
    <h4>Security Engineer / Architect</h4>
    <p class="path-outcome">Débouché : <strong>Security Engineer / Security Architect / Consultant cybersécurité</strong>, capable de concevoir et sécuriser des architectures IT modernes.</p>
    <span class="funding-tag">Éligible financement OPCO</span>
    <p class="path-prereq"><span class="k">Prérequis</span>Expérience en réseau, systèmes ou cybersécurité recommandée.</p>
    <div class="path-meta">
      <div class="path-meta-item"><div class="v">8</div><div class="k">Modules</div></div>
      <div class="path-meta-item"><div class="v">14-18 sem.</div><div class="k">Durée indicative</div></div>
      <div class="path-meta-item"><div class="v">Avancé</div><div class="k">Niveau de départ</div></div>
    </div>
    <div class="path-certs">
      <span class="path-certs-label">Certifications visées</span>
      <div class="cert-badges"><span class="cert-badge">Security+</span><span class="cert-badge">CEH</span><span class="cert-badge">CISSP</span></div>
    </div>
    <p class="path-steps-label">Ordre du parcours</p>
    <ol class="path-steps">
      <li>Cybersécurité opérationnelle</li>
      <li>Network Security</li>
      <li>Security Architecture</li>
      <li>Gestion des vulnérabilités</li>
      <li>Zero Trust Architecture</li>
      <li>IAM & PAM</li>
      <li>Cloud Security Architecture</li>
      <li>Audit & Security Assessment</li>
    </ol>
    <a href="#contact" class="path-cta">Démarrer ce parcours →</a>
  </div>

</div>
</div>
</section>

<section id="process">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">Notre méthode</p>
      <h2>Comment démarre une mission ou une formation</h2>
    </div>
    <div class="process">
      <div class="process-step">
        <p class="ptag">Étape 1</p>
        <h4>Cadrage du besoin</h4>
        <p>Poste, stack technique, contexte projet ou compétences à couvrir — un échange de 30 minutes suffit à cadrer l'essentiel.</p>
      </div>
      <div class="process-step">
        <p class="ptag">Étape 2</p>
        <h4>Proposition</h4>
        <p>Profils de consultants ou plan de formation détaillé, avec délais et modalités (régie, forfait, intra, inter).</p>
      </div>
      <div class="process-step">
        <p class="ptag">Étape 3</p>
        <h4>Démarrage</h4>
        <p>Mise en place de la mission ou première session de formation, avec un point de suivi dès la première semaine.</p>
      </div>
      <div class="process-step">
        <p class="ptag">Étape 4</p>
        <h4>Suivi continu</h4>
        <p>Points réguliers, ajustement si besoin, et bilan de compétences en fin de formation ou de mission.</p>
      </div>
    </div>
  </div>
</section>

<section id="contact">
  <div class="wrap contact-grid">
    <div class="contact-info">
      <p class="eyebrow">Contact</p>
      <h2>Parlons de votre besoin</h2>
      <p>Que ce soit un besoin de staffing urgent ou un projet de formation à construire, dites-nous où vous en êtes.</p>
      <div class="contact-detail"><span class="k">Email</span><span>contact@smartit.fr</span></div>
      <div class="contact-detail"><span class="k">Téléphone</span><span>+33 1 23 45 67 89</span></div>
      <div class="contact-detail"><span class="k">Adresse</span><span>12 rue des Développeurs, 75011 Paris</span></div>
      <div class="contact-detail"><span class="k">Horaires</span><span>Lun–Ven, 9h–18h</span></div>
    </div>

    <form onsubmit="handleSubmit(event)">
      <div class="form-row">
        <div class="field">
          <label for="name">Nom</label>
          <input id="name" type="text" required placeholder="Votre nom">
        </div>
        <div class="field">
          <label for="company">Entreprise</label>
          <input id="company" type="text" placeholder="Nom de votre entreprise">
        </div>
      </div>
      <div class="form-row">
        <div class="field">
          <label for="email">Email</label>
          <input id="email" type="email" required placeholder="vous@entreprise.fr">
        </div>
        <div class="field">
          <label for="need">Type de besoin</label>
          <select id="need">
            <option>Déploiement de projet IT</option>
            <option>Intégration SOC / outils de sécurité</option>
            <option>Réseau & sécurité périmétrique (routeur, firewall, IDS/IPS)</option>
            <option>Cybersécurité & audit</option>
            <option>Formation Réseau, Cloud ou Cyber</option>
            <option>Intermédiation IT (freelance / CDI)</option>
            <option>Autre</option>
          </select>
        </div>
      </div>
      <div class="field">
        <label for="message">Message</label>
        <textarea id="message" placeholder="Décrivez votre besoin en quelques lignes"></textarea>
      </div>
      <button class="form-submit" type="submit">Envoyer la demande</button>
      <p class="form-note">Réponse sous 24h ouvrées.</p>
    </form>
  </div>
</section>

<footer>
  <div class="wrap">
    <p>© 2026 SmartIT — Solutions IT, Cybersécurité et Formations Réseau, Cloud & Cyber.</p>
    <div class="footer-links">
      <a href="#services">Services</a>
      <a href="#formations">Formations</a>
      <a href="#contact">Contact</a>
      <a href="#">Mentions légales</a>
    </div>
  </div>
</footer>

<script>
  function switchTab(tab){
    document.querySelectorAll('.editor-tab').forEach(function(el){
      el.classList.toggle('active', el.dataset.tab === tab);
    });
    document.querySelectorAll('.tab-pane').forEach(function(el){
      el.classList.remove('active');
    });
    document.getElementById('pane-' + tab).classList.add('active');
  }

  // auto-cycle the editor tabs once, gently, to hint interactivity
  var autoCycled = false;
  setTimeout(function(){
    if(!autoCycled && !window.matchMedia('(prefers-reduced-motion: reduce)').matches){
      switchTab('formation');
      autoCycled = true;
    }
  }, 3800);

  // catalogue live search across the 3 domain accordions
  function applyCatalogFilters() {
    var q = (document.getElementById('catSearch') || {}).value || '';
    q = q.trim().toLowerCase();
    var accs = document.querySelectorAll('.cat-acc');
    var anyVisible = false;

    accs.forEach(function (acc) {
      var accMatches = false;
      var rows = acc.querySelectorAll('.lvl-row');
      rows.forEach(function (row) {
        var chips = row.querySelectorAll('.chip');
        var rowHasMatch = false;
        chips.forEach(function (chip) {
          var match = q === '' || chip.textContent.toLowerCase().indexOf(q) !== -1;
          chip.classList.toggle('hidden', !match);
          if (match) rowHasMatch = true;
        });
        row.classList.toggle('hidden', !rowHasMatch);
        if (rowHasMatch) accMatches = true;
      });

      acc.classList.toggle('hidden', !accMatches);
      if (q !== '') acc.open = accMatches;
      if (accMatches) anyVisible = true;
    });

    var emptyEl = document.getElementById('catEmpty');
    if (emptyEl) emptyEl.style.display = anyVisible ? 'none' : 'block';
  }

  var catSearch = document.getElementById('catSearch');
  if (catSearch) {
    catSearch.addEventListener('input', applyCatalogFilters);
  }

  function handleSubmit(e){
    e.preventDefault();
    var btn = e.target.querySelector('.form-submit');
    var original = btn.textContent;
    btn.textContent = 'Demande envoyée ✓';
    btn.style.opacity = '0.85';
    setTimeout(function(){
      btn.textContent = original;
      btn.style.opacity = '1';
      e.target.reset();
    }, 2200);
  }

  // ---- program detail modal ----
  var programChapters = {
    "Fondamentaux Réseau": [
      "Introduction aux réseaux informatiques",
      "Types de réseaux (LAN, WAN, MAN)",
      "Équipements réseau : switch, routeur, hub",
      "Notions de câblage et de transmission",
      "Introduction aux protocoles réseau"
    ],
    "TCP/IP, OSI, VLAN, DNS, DHCP": [
      "Le modèle OSI en détail",
      "La suite de protocoles TCP/IP",
      "Adressage IP et sous-réseaux (subnetting)",
      "VLAN : segmentation et configuration",
      "DNS : résolution de noms",
      "DHCP : attribution dynamique d'adresses"
    ],
    "Introduction au Switching & Routing": [
      "Principes de la commutation (switching)",
      "Spanning Tree Protocol (STP)",
      "Principes du routage",
      "Routage statique vs routage dynamique",
      "Configuration de base d'un routeur Cisco"
    ],
    "Initiation aux réseaux Wi-Fi": [
      "Normes et standards Wi-Fi (802.11)",
      "Architecture d'un réseau sans fil",
      "Sécurisation d'un point d'accès",
      "Dépannage des problèmes de connexion Wi-Fi"
    ],
    "CCNA": [
      "Fondamentaux des réseaux et modèle OSI",
      "Configuration des switches Cisco (VLAN, trunking, STP)",
      "Configuration des routeurs (routage statique, OSPF)",
      "Listes de contrôle d'accès (ACL)",
      "Services réseau (NAT, DHCP, DNS)",
      "Sécurité de base des équipements Cisco",
      "Introduction au dépannage et à l'automatisation"
    ],
    "Administration Cisco": [
      "Prise en main de l'IOS Cisco",
      "Gestion des configurations et des sauvegardes",
      "Supervision des équipements (SNMP, Syslog)",
      "Mise à jour et gestion des licences",
      "Bonnes pratiques d'administration"
    ],
    "Switching & Routing avancé": [
      "VLAN avancé et inter-VLAN routing",
      "Protocoles de routage dynamique (OSPF, EIGRP)",
      "Redondance de passerelle (HSRP, VRRP)",
      "QoS et gestion de la bande passante",
      "Sécurisation des ports et du plan de contrôle"
    ],
    "Troubleshooting Réseau": [
      "Méthodologie de diagnostic réseau",
      "Outils de capture et d'analyse (ping, traceroute, Wireshark)",
      "Résolution des problèmes de connectivité",
      "Analyse des journaux et des alertes",
      "Étude de cas : pannes courantes"
    ],
    "CCNP Enterprise": [
      "Architecture réseau d'entreprise avancée",
      "Routage avancé (OSPF multi-aires, BGP)",
      "Infrastructure sans fil d'entreprise",
      "Sécurité de l'infrastructure réseau",
      "Automatisation et programmabilité réseau"
    ],
    "Design Réseau d'Entreprise": [
      "Méthodologie de conception réseau (modèle hiérarchique)",
      "Dimensionnement et redondance",
      "Conception de la sécurité réseau",
      "Intégration des succursales et du cloud",
      "Étude de cas : conception complète"
    ],
    "SD-WAN": [
      "Principes et architecture du SD-WAN",
      "SD-WAN vs WAN traditionnel",
      "Déploiement et configuration",
      "Sécurité et supervision du SD-WAN",
      "Cas d'usage multi-sites"
    ],
    "Automatisation Réseau": [
      "Introduction à l'automatisation réseau",
      "Notions de scripting Python pour le réseau",
      "APIs et NETCONF/RESTCONF",
      "Outils d'automatisation (Ansible)",
      "Cas pratique : déploiement automatisé de configurations"
    ],
    "Sensibilisation à la cybersécurité": [
      "Panorama des menaces actuelles",
      "Ingénierie sociale et phishing",
      "Bonnes pratiques au quotidien",
      "Que faire en cas d'incident"
    ],
    "Hygiène numérique": [
      "Gestion des mots de passe et de l'authentification",
      "Mises à jour et protection des appareils",
      "Navigation sécurisée",
      "Protection des données personnelles"
    ],
    "Introduction à la sécurité informatique": [
      "Les piliers de la sécurité (confidentialité, intégrité, disponibilité)",
      "Typologie des attaques",
      "Notions de pare-feu et d'antivirus",
      "Vocabulaire essentiel de la cybersécurité"
    ],
    "Gestion des mots de passe": [
      "Politique de mots de passe robustes",
      "Gestionnaires de mots de passe",
      "Authentification multifacteur (MFA)",
      "Erreurs courantes à éviter"
    ],
    "Sécurité des emails": [
      "Reconnaître le phishing et le spoofing",
      "Chiffrement et signature des emails",
      "Notions de SPF, DKIM, DMARC",
      "Bonnes pratiques de messagerie professionnelle"
    ],
    "Security+": [
      "Concepts fondamentaux de la sécurité (CIA)",
      "Cryptographie appliquée",
      "Sécurité des réseaux et des architectures",
      "Gestion des identités et des accès",
      "Réponse aux incidents et gestion des risques"
    ],
    "Cybersécurité opérationnelle": [
      "Surveillance continue des systèmes",
      "Gestion des journaux (logs)",
      "Détection et remédiation",
      "Coordination avec les équipes SOC"
    ],
    "Gestion des vulnérabilités": [
      "Cycle de gestion des vulnérabilités",
      "Outils de scan (Nessus, OpenVAS)",
      "Priorisation et scoring (CVSS)",
      "Suivi de la remédiation"
    ],
    "Analyse de risques": [
      "Méthodologies d'analyse de risques (EBIOS, ISO 27005)",
      "Identification des actifs et des menaces",
      "Évaluation de la probabilité et de l'impact",
      "Plan de traitement des risques"
    ],
    "Sécurité des infrastructures": [
      "Sécurisation des serveurs",
      "Sécurisation des équipements réseau",
      "Segmentation et cloisonnement",
      "Durcissement (hardening) des systèmes"
    ],
    "CEH": [
      "Méthodologie du hacking éthique",
      "Reconnaissance et scan de vulnérabilités",
      "Exploitation système et réseau",
      "Sécurité des applications web",
      "Rédaction de rapports de test d'intrusion"
    ],
    "CISSP": [
      "Sécurité et gestion des risques",
      "Sécurité des actifs et architecture",
      "Sécurité des réseaux et des communications",
      "Gestion des identités et des accès",
      "Sécurité des opérations et du développement"
    ],
    "CISM": [
      "Gouvernance de la sécurité de l'information",
      "Gestion des risques",
      "Développement du programme de sécurité",
      "Gestion des incidents de sécurité"
    ],
    "CASP+": [
      "Architecture de sécurité d'entreprise",
      "Ingénierie de la sécurité",
      "Gestion des risques avancée",
      "Intégration de la sécurité dans les projets"
    ],
    "Architecture de sécurité": [
      "Principes de sécurité par conception (security by design)",
      "Zones de confiance et segmentation",
      "Défense en profondeur",
      "Étude de cas d'architecture sécurisée"
    ],
    "SOC Analyst": [
      "Rôle et missions d'un analyste SOC",
      "Utilisation d'un SIEM au quotidien",
      "Triage et qualification des alertes",
      "Escalade et documentation des incidents"
    ],
    "Threat Intelligence": [
      "Sources et types de renseignement sur la menace",
      "Plateformes de threat intelligence",
      "Indicateurs de compromission (IOC)",
      "Intégration dans la stratégie de défense"
    ],
    "Incident Response": [
      "Cycle de gestion des incidents (préparation, détection, confinement)",
      "Collecte de preuves",
      "Communication de crise",
      "Retour d'expérience post-incident"
    ],
    "Digital Forensics": [
      "Principes de la criminalistique numérique",
      "Acquisition et intégrité des preuves",
      "Analyse de disques et de mémoire",
      "Chaîne de custody et rapport d'expertise"
    ],
    "FortiGate Administration": [
      "Prise en main de l'interface FortiGate",
      "Configuration des interfaces et des zones",
      "Politiques de sécurité (policies)",
      "Routage de base sur FortiGate",
      "Journalisation et rapports"
    ],
    "FortiGate Security": [
      "Profils de sécurité (antivirus, IPS, filtrage web)",
      "Application Control",
      "Inspection SSL",
      "Bonnes pratiques de durcissement"
    ],
    "VPN SSL/IPSec": [
      "Principes des réseaux privés virtuels",
      "Configuration VPN SSL (accès distant)",
      "Configuration VPN IPSec (site à site)",
      "Dépannage des tunnels VPN"
    ],
    "FortiManager": [
      "Architecture de gestion centralisée",
      "Gestion des politiques multi-sites",
      "Déploiement de configurations en masse",
      "Gestion des révisions et audit"
    ],
    "FortiAnalyzer": [
      "Centralisation des journaux Fortinet",
      "Création de rapports personnalisés",
      "Corrélation d'événements",
      "Rétention et archivage des logs"
    ],
    "FortiAuthenticator": [
      "Gestion centralisée des identités",
      "Authentification multifacteur (MFA)",
      "Intégration avec Active Directory",
      "Portails captifs et SSO"
    ],
    "FortiClient EMS": [
      "Déploiement des agents FortiClient",
      "Gestion centralisée des postes",
      "Politiques de conformité des endpoints",
      "Intégration avec FortiGate (ZTNA)"
    ],
    "FortiSIEM": [
      "Architecture et déploiement de FortiSIEM",
      "Collecte et normalisation des logs",
      "Règles de corrélation et alerting",
      "Tableaux de bord et reporting"
    ],
    "FortiWeb": [
      "Protection des applications web (WAF)",
      "Règles de sécurité OWASP",
      "Protection contre le bot et le DDoS applicatif",
      "Configuration en mode reverse proxy"
    ],
    "FortiMail": [
      "Filtrage anti-spam et anti-phishing",
      "Politiques de sécurité de messagerie",
      "Chiffrement des emails",
      "Quarantaine et gestion des faux positifs"
    ],
    "Secure SD-WAN": [
      "Architecture Secure SD-WAN Fortinet",
      "Règles de routage applicatif",
      "Intégration de la sécurité dans le SD-WAN",
      "Supervision multi-sites"
    ],
    "Zero Trust Network Access (ZTNA)": [
      "Principes du modèle Zero Trust",
      "Mise en œuvre du ZTNA avec Fortinet",
      "Contrôle d'accès basé sur l'identité et le contexte",
      "Migration depuis un VPN traditionnel"
    ],
    "Introduction au Cloud": [
      "Modèles de service (IaaS, PaaS, SaaS)",
      "Modèles de déploiement (public, privé, hybride)",
      "Avantages et enjeux du cloud",
      "Panorama des principaux fournisseurs"
    ],
    "Cloud Fundamentals": [
      "Virtualisation et conteneurisation",
      "Élasticité et scalabilité",
      "Notions de facturation cloud",
      "Modèle de responsabilité partagée"
    ],
    "Cloud Security Fundamentals": [
      "Modèle de responsabilité partagée en sécurité",
      "Gestion des identités dans le cloud",
      "Chiffrement des données",
      "Bonnes pratiques de sécurisation"
    ],
    "AZ-900": [
      "Concepts fondamentaux du cloud Azure",
      "Services de calcul, réseau et stockage",
      "Sécurité, conformité et confidentialité",
      "Tarification et support Azure"
    ],
    "AZ-104": [
      "Gestion des identités et des accès Azure",
      "Gestion du stockage",
      "Déploiement de ressources de calcul",
      "Configuration des réseaux virtuels",
      "Supervision et sauvegarde des ressources"
    ],
    "AZ-500": [
      "Gestion des identités et des accès (Azure AD)",
      "Sécurité de la plateforme (réseaux, hôtes)",
      "Sécurité des données et des applications",
      "Gestion de la sécurité et des opérations"
    ],
    "Azure Security Engineer": [
      "Architecture de sécurité Azure",
      "Microsoft Defender for Cloud",
      "Gestion de la posture de sécurité",
      "Réponse aux incidents dans Azure"
    ],
    "Microsoft Defender": [
      "Vue d'ensemble de Microsoft Defender XDR",
      "Protection des endpoints",
      "Protection des identités",
      "Corrélation des alertes multi-domaines"
    ],
    "Microsoft Sentinel": [
      "Architecture SIEM/SOAR de Sentinel",
      "Connecteurs de données",
      "Règles de détection et playbooks",
      "Investigation et threat hunting"
    ],
    "AWS Cloud Practitioner": [
      "Concepts fondamentaux d'AWS",
      "Services de calcul et de stockage",
      "Sécurité et conformité sur AWS",
      "Facturation et modèles de coûts"
    ],
    "AWS Solutions Architect": [
      "Conception d'architectures résilientes",
      "Choix des services de calcul et de stockage",
      "Haute disponibilité et reprise après sinistre",
      "Optimisation des coûts"
    ],
    "AWS Security Specialty": [
      "Gestion des identités et des accès (IAM)",
      "Sécurité des données au repos et en transit",
      "Détection et réponse aux incidents",
      "Conformité et gouvernance sur AWS"
    ],
    "Google Cloud Fundamentals": [
      "Concepts fondamentaux de Google Cloud",
      "Services de calcul, réseau et stockage",
      "Gestion des ressources et des projets",
      "Tarification et facturation"
    ],
    "Google Cloud Security": [
      "Gestion des identités (Cloud IAM)",
      "Sécurité réseau sur GCP",
      "Chiffrement et protection des données",
      "Supervision et détection des menaces"
    ],
    "Microsoft 365 Security": [
      "Vue d'ensemble de la sécurité Microsoft 365",
      "Protection contre les menaces (Defender for Office 365)",
      "Gestion des accès conditionnels",
      "Conformité et gouvernance M365"
    ],
    "Entra ID (Azure AD)": [
      "Gestion des identités et des utilisateurs",
      "Authentification multifacteur",
      "Accès conditionnel",
      "Gestion des applications d'entreprise"
    ],
    "Microsoft Defender XDR": [
      "Architecture XDR de Microsoft",
      "Corrélation des signaux (endpoint, identité, cloud)",
      "Investigation automatisée",
      "Réponse aux incidents"
    ],
    "Microsoft Sentinel SIEM": [
      "Ingestion et normalisation des données",
      "Création de règles de détection",
      "Automatisation avec les playbooks",
      "Chasse aux menaces (threat hunting)"
    ],
    "Intune": [
      "Gestion des appareils mobiles (MDM)",
      "Gestion des applications mobiles (MAM)",
      "Politiques de conformité des appareils",
      "Déploiement de configurations"
    ],
    "Purview": [
      "Classification et protection des données",
      "Prévention de la perte de données (DLP)",
      "Gestion des risques internes",
      "Conformité réglementaire"
    ],
    "Data Loss Prevention (DLP)": [
      "Principes de la prévention de perte de données",
      "Création de politiques DLP",
      "Surveillance des données sensibles",
      "Gestion des faux positifs"
    ],
    "SOC Analyst Level 1": [
      "Rôle et organisation d'un SOC",
      "Prise en main d'un SIEM",
      "Triage des alertes de premier niveau",
      "Procédures d'escalade"
    ],
    "SOC Analyst Level 2": [
      "Investigation approfondie des incidents",
      "Analyse de logs avancée",
      "Corrélation multi-sources",
      "Rédaction de rapports d'incident"
    ],
    "SIEM Fundamentals": [
      "Architecture d'un SIEM et rôle dans la sécurité",
      "Découverte des outils : Splunk, Snort, Wazuh",
      "Détection d'intrusion avec Snort (IDS/IPS)",
      "Supervision et alerting avec Wazuh (XDR open source)",
      "Recherche et corrélation avec Splunk",
      "Intégration et corrélation entre Splunk, Snort et Wazuh",
      "Tableaux de bord et cas d'usage réels"
    ],
    "QRadar": [
      "Architecture et déploiement de QRadar",
      "Sources de logs et DSMs",
      "Règles de détection personnalisées",
      "Investigation et reporting QRadar"
    ],
    "Splunk": [
      "Architecture Splunk (indexeurs, forwarders)",
      "Langage de recherche SPL",
      "Création de dashboards et d'alertes",
      "Applications et cas d'usage sécurité"
    ],
    "Threat Hunting": [
      "Méthodologie de chasse aux menaces",
      "Hypothèses et indicateurs de compromission",
      "Utilisation du framework MITRE ATT&CK",
      "Documentation des découvertes"
    ],
    "Malware Analysis Fundamentals": [
      "Notions de base sur les malwares",
      "Analyse statique de fichiers suspects",
      "Analyse dynamique en environnement isolé (sandbox)",
      "Rédaction de rapports d'analyse"
    ],
    "ISO 27001 Foundation": [
      "Introduction à la norme ISO 27001",
      "Concepts clés du SMSI",
      "Structure de la norme et annexe A",
      "Processus de certification"
    ],
    "ISO 27001 Lead Implementer": [
      "Mise en place d'un SMSI",
      "Analyse de risques et traitement",
      "Documentation et politiques requises",
      "Pilotage de l'amélioration continue"
    ],
    "ISO 27001 Lead Auditor": [
      "Principes de l'audit selon ISO 19011",
      "Préparation et planification d'audit",
      "Conduite d'entretiens et collecte de preuves",
      "Rédaction de rapports d'audit"
    ],
    "ISO 27005 Risk Management": [
      "Méthodologie de gestion des risques ISO 27005",
      "Identification des actifs et des menaces",
      "Évaluation et traitement des risques",
      "Suivi et réexamen des risques"
    ],
    "ISO 22301": [
      "Principes de la continuité d'activité",
      "Analyse d'impact sur l'activité (BIA)",
      "Élaboration du plan de continuité",
      "Tests et exercices de continuité"
    ],
    "ISO 31000": [
      "Cadre de gestion des risques ISO 31000",
      "Principes et lignes directrices",
      "Intégration dans la gouvernance d'entreprise",
      "Communication sur les risques"
    ],
    "NIST Cybersecurity Framework": [
      "Structure du framework (Identify, Protect, Detect, Respond, Recover)",
      "Évaluation de la maturité cyber",
      "Élaboration d'un profil cible",
      "Plan d'action et priorisation"
    ],
    "NIST Risk Management Framework": [
      "Étapes du RMF (catégorisation, sélection, mise en œuvre)",
      "Évaluation et autorisation des systèmes",
      "Surveillance continue",
      "Intégration avec d'autres référentiels"
    ],
    "PCI-DSS": [
      "Exigences de la norme PCI-DSS",
      "Sécurisation des données de cartes bancaires",
      "Contrôles techniques et organisationnels",
      "Préparation à l'audit de conformité"
    ],
    "RGPD / GDPR": [
      "Principes fondamentaux du RGPD",
      "Droits des personnes concernées",
      "Analyse d'impact (PIA/AIPD)",
      "Gestion des violations de données"
    ],
    "Audit de sécurité": [
      "Méthodologie d'audit de sécurité",
      "Types d'audits (organisationnel, technique)",
      "Outils et techniques d'évaluation",
      "Restitution et plan de remédiation"
    ],
    "RSSI / CISO Foundation": [
      "Rôle et responsabilités du RSSI",
      "Positionnement dans l'organisation",
      "Fondamentaux de la gouvernance sécurité",
      "Communication avec les parties prenantes"
    ],
    "CISO Executive Program": [
      "Stratégie de sécurité alignée sur le business",
      "Pilotage budgétaire de la sécurité",
      "Relation avec le conseil d'administration",
      "Gestion de la performance sécurité"
    ],
    "Gestion des risques cyber": [
      "Identification des risques cyber majeurs",
      "Quantification et priorisation",
      "Stratégies de traitement (éviter, réduire, transférer)",
      "Reporting des risques à la direction"
    ],
    "Gouvernance de la cybersécurité": [
      "Cadres de gouvernance (COBIT, ISO 27014)",
      "Rôles et responsabilités (RACI sécurité)",
      "Politiques et procédures de sécurité",
      "Pilotage de la conformité"
    ],
    "Tableaux de bord cyber": [
      "Choix des indicateurs clés (KPI/KRI)",
      "Construction de tableaux de bord sécurité",
      "Communication visuelle des risques",
      "Reporting périodique à la direction"
    ],
    "Gestion des fournisseurs tiers": [
      "Évaluation du risque tiers",
      "Clauses de sécurité contractuelles",
      "Audit et suivi des prestataires",
      "Gestion des incidents impliquant des tiers"
    ],
    "Cyber Crisis Management": [
      "Organisation de la gestion de crise cyber",
      "Cellule de crise et répartition des rôles",
      "Communication de crise (interne/externe)",
      "Exercices de simulation de crise"
    ],
    "Business Continuity Management": [
      "Analyse d'impact sur l'activité (BIA)",
      "Élaboration du plan de continuité (PCA)",
      "Plan de reprise d'activité (PRA)",
      "Tests et amélioration continue"
    ],
    "Ethical Hacking Fundamentals": [
      "Cadre légal et éthique du hacking",
      "Méthodologie de test d'intrusion",
      "Notions de reconnaissance et de scan",
      "Introduction aux outils de base"
    ],
    "Pentest Web": [
      "Cartographie d'une application web",
      "Exploitation des failles OWASP Top 10",
      "Tests d'authentification et de session",
      "Rédaction de rapport de pentest web"
    ],
    "Pentest Active Directory": [
      "Reconnaissance d'un environnement Active Directory",
      "Attaques sur les comptes et les privilèges",
      "Mouvement latéral et élévation de privilèges",
      "Sécurisation et remédiation d'AD"
    ],
    "Pentest Interne": [
      "Méthodologie de test interne",
      "Scan et énumération du réseau interne",
      "Exploitation de services vulnérables",
      "Pivoting et post-exploitation"
    ],
    "OWASP Top 10": [
      "Présentation des 10 vulnérabilités majeures",
      "Injections et failles applicatives",
      "Contrôles d'accès défaillants",
      "Bonnes pratiques de remédiation"
    ],
    "Burp Suite": [
      "Prise en main de Burp Suite",
      "Interception et modification de requêtes",
      "Scanner et Intruder",
      "Automatisation des tests avec Burp"
    ],
    "Kali Linux": [
      "Découverte de la distribution Kali Linux",
      "Organisation des outils par catégorie",
      "Prise en main des outils de reconnaissance",
      "Environnement de test d'intrusion"
    ],
    "Metasploit Fundamentals": [
      "Architecture du framework Metasploit",
      "Recherche et utilisation d'exploits",
      "Génération de payloads",
      "Post-exploitation avec Metasploit"
    ],
    "DevSecOps Fundamentals": [
      "Principes du DevSecOps",
      "Intégration de la sécurité dans le cycle DevOps",
      "Shift-left security",
      "Culture et collaboration Dev/Sec/Ops"
    ],
    "Docker Security": [
      "Sécurisation des images Docker",
      "Isolation et gestion des privilèges",
      "Scan de vulnérabilités des conteneurs",
      "Bonnes pratiques de configuration"
    ],
    "Kubernetes Security": [
      "Modèle de sécurité de Kubernetes",
      "Gestion des rôles et permissions (RBAC)",
      "Sécurisation des pods et des réseaux",
      "Politiques de sécurité (Network Policies)"
    ],
    "GitLab Security": [
      "Fonctionnalités de sécurité de GitLab",
      "Scan de code et de dépendances (SAST/DAST)",
      "Gestion des secrets",
      "Intégration de la sécurité dans les pipelines"
    ],
    "CI/CD Security": [
      "Risques de sécurité dans les pipelines CI/CD",
      "Sécurisation des environnements de build",
      "Gestion des secrets et des identifiants",
      "Contrôles de sécurité automatisés"
    ],
    "Infrastructure as Code Security": [
      "Principes de l'Infrastructure as Code",
      "Scan de sécurité de templates (Terraform, etc.)",
      "Gestion des configurations sécurisées",
      "Détection de dérives de configuration"
    ],
    "Container Security": [
      "Cycle de vie sécurisé des conteneurs",
      "Scan d'images et de registries",
      "Surveillance en runtime",
      "Réponse aux incidents sur conteneurs"
    ],
    "Linux Administration": [
      "Prise en main du système Linux",
      "Gestion des utilisateurs et des permissions",
      "Gestion des services et des processus",
      "Administration du stockage et des paquets"
    ],
    "Linux Security": [
      "Durcissement (hardening) d'un serveur Linux",
      "Gestion des pare-feux (iptables/nftables)",
      "Audit et journalisation",
      "Détection d'intrusions sur Linux"
    ],
    "Windows Server Administration": [
      "Installation et rôles Windows Server",
      "Gestion des utilisateurs et des groupes",
      "Gestion du stockage et des services réseau",
      "Supervision et maintenance"
    ],
    "Active Directory": [
      "Architecture d'Active Directory",
      "Gestion des objets (utilisateurs, groupes, OU)",
      "Réplication et sites AD",
      "Sécurisation d'Active Directory"
    ],
    "Group Policy": [
      "Principes des stratégies de groupe (GPO)",
      "Création et application de GPO",
      "Gestion de la sécurité via les GPO",
      "Dépannage des stratégies de groupe"
    ],
    "PowerShell": [
      "Fondamentaux du scripting PowerShell",
      "Gestion des objets et des cmdlets",
      "Automatisation des tâches d'administration",
      "Introduction à PowerShell pour la sécurité"
    ],
    "Virtualisation VMware": [
      "Architecture de virtualisation VMware",
      "Gestion des machines virtuelles",
      "Réseaux virtuels et stockage",
      "Haute disponibilité et sauvegarde"
    ],
    "Hyper-V": [
      "Installation et configuration d'Hyper-V",
      "Gestion des machines virtuelles",
      "Mise en réseau virtuelle",
      "Réplication et reprise après sinistre"
    ],
    "IA pour les professionnels IT": [
      "Panorama des technologies d'IA générative",
      "Cas d'usage IT concrets",
      "Outils d'IA pour l'administration système",
      "Limites et bonnes pratiques"
    ],
    "IA pour RSSI et Managers": [
      "Enjeux stratégiques de l'IA pour la sécurité",
      "Risques liés à l'IA (biais, fuite de données)",
      "Gouvernance de l'usage de l'IA",
      "L'IA comme outil d'aide à la décision"
    ],
    "ChatGPT pour les entreprises": [
      "Prise en main de ChatGPT en contexte professionnel",
      "Cas d'usage par métier",
      "Bonnes pratiques et confidentialité",
      "Intégration dans les outils existants"
    ],
    "IA et cybersécurité": [
      "IA pour la détection de menaces",
      "IA offensive : risques et attaques assistées par IA",
      "Outils de sécurité intégrant l'IA",
      "Limites et biais des modèles"
    ],
    "Prompt Engineering": [
      "Principes de la rédaction de prompts efficaces",
      "Techniques avancées (few-shot, chain-of-thought)",
      "Prompts pour cas d'usage IT et sécurité",
      "Évaluation et itération des prompts"
    ],
    "Automatisation avec IA": [
      "Panorama des outils d'automatisation IA",
      "Cas d'usage en administration IT",
      "Intégration de l'IA dans les workflows existants",
      "Limites et supervision humaine"
    ],
    "ITIL Foundation": [
      "Introduction au framework ITIL",
      "Le cycle de vie des services",
      "Processus clés (incident, changement, problème)",
      "Vocabulaire et certification ITIL"
    ],
    "ITIL 4": [
      "Le système de valeur des services (SVS)",
      "Les pratiques ITIL 4",
      "Principes directeurs",
      "Amélioration continue"
    ],
    "COBIT": [
      "Cadre de gouvernance COBIT",
      "Objectifs de gouvernance et de gestion",
      "Alignement IT et stratégie d'entreprise",
      "Évaluation de la maturité des processus"
    ],
    "PMP Preparation": [
      "Cadre de gestion de projet (PMBOK)",
      "Cycle de vie et processus projet",
      "Gestion des coûts, des délais et des risques",
      "Préparation à l'examen PMP"
    ],
    "Prince2 Foundation": [
      "Principes de la méthode Prince2",
      "Thèmes et processus Prince2",
      "Rôles et responsabilités projet",
      "Adaptation de la méthode au contexte"
    ],
    "Agile Scrum": [
      "Valeurs et principes agiles",
      "Rôles Scrum (Product Owner, Scrum Master, équipe)",
      "Cérémonies Scrum (sprint, daily, revue, rétrospective)",
      "Artefacts Scrum (backlog, sprint backlog)"
    ],
    "Scrum Master": [
      "Rôle et posture du Scrum Master",
      "Facilitation des cérémonies Scrum",
      "Résolution des obstacles de l'équipe",
      "Coaching agile de l'organisation"
    ],
    "Product Owner": [
      "Rôle et responsabilités du Product Owner",
      "Gestion et priorisation du backlog",
      "Rédaction de user stories",
      "Collaboration avec les parties prenantes"
    ],
    "Sensibilisation cybersécurité pour employés": [
      "Comprendre les risques cyber au quotidien",
      "Reconnaître le phishing et l'ingénierie sociale",
      "Bonnes pratiques de mot de passe",
      "Réflexes en cas d'incident"
    ],
    "Sécurité pour RH": [
      "Protection des données des collaborateurs",
      "Sensibilisation aux arnaques ciblant les RH",
      "Gestion sécurisée des documents sensibles",
      "Conformité RGPD dans les processus RH"
    ],
    "Sécurité pour Finance": [
      "Fraude au président et arnaques au virement",
      "Sécurisation des processus de paiement",
      "Vérification et double contrôle",
      "Réflexes face à une demande suspecte"
    ],
    "Sécurité pour Direction Générale": [
      "Enjeux stratégiques de la cybersécurité",
      "Responsabilité juridique et gouvernance",
      "Communication de crise",
      "Priorisation des investissements sécurité"
    ],
    "Sécurité pour Développeurs": [
      "Principes du développement sécurisé (secure coding)",
      "OWASP Top 10 pour développeurs",
      "Gestion sécurisée des dépendances",
      "Revue de code orientée sécurité"
    ],
    "Protection des données personnelles": [
      "Principes du RGPD pour les non-juristes",
      "Cycle de vie des données personnelles",
      "Bonnes pratiques de traitement",
      "Gestion des demandes des personnes concernées"
    ]
  };

  function levelInfo(level) {
    var l = (level || '').toLowerCase();
    if (l.indexOf('débutant') !== -1 || l.indexOf('fondamentaux') !== -1) {
      return {
        public: "Toute personne souhaitant découvrir ce domaine, sans prérequis technique particulier.",
        duree: "2 à 3 jours"
      };
    }
    if (l.indexOf('avancé') !== -1 || l.indexOf('certifiant') !== -1 || l.indexOf('niveau 3') !== -1) {
      return {
        public: "Professionnels IT expérimentés souhaitant se spécialiser ou préparer une certification.",
        duree: "4 à 5 jours"
      };
    }
    return {
      public: "Techniciens et administrateurs ayant déjà une première expérience dans ce domaine.",
      duree: "3 à 4 jours"
    };
  }

  document.addEventListener('click', function (e) {
    if (!e.target.classList.contains('chip')) return;
    var chip = e.target;
    var title = chip.textContent.trim();

    var lvlRow = chip.closest('.lvl-row');
    var lvlLabelEl = lvlRow ? lvlRow.querySelector('.lvl-label') : null;
    var level = lvlLabelEl ? lvlLabelEl.textContent.trim() : '';

    var acc = chip.closest('.cat-acc');
    var nameEl = acc ? acc.querySelector('.s-name') : null;
    var domain = nameEl ? nameEl.textContent.trim() : '';

    var subcatEl = chip.closest('.subcat');
    var subcatTitleEl = subcatEl ? subcatEl.querySelector('.subcat-title') : null;
    var subcat = subcatTitleEl ? subcatTitleEl.textContent.trim() : '';

    var info = levelInfo(level);

    var crumbParts = [];
    if (domain) crumbParts.push(domain);
    if (subcat && subcat !== domain) crumbParts.push(subcat);
    if (level) crumbParts.push(level);
    document.getElementById('pm-breadcrumb').innerHTML =
      crumbParts.length ? crumbParts.map(function (p, i) {
        return i === 0 ? p : ' <span>→ ' + p + '</span>';
      }).join('') : 'Formation';
    document.getElementById('pm-title').textContent = title;

    var chaptersList = document.getElementById('pm-chapters');
    chaptersList.innerHTML = '';
    var chapters = programChapters[title];
    if (!chapters || !chapters.length) {
      chapters = ["Acquérir les compétences clés du module « " + title + " » et savoir les appliquer dans un contexte professionnel réel."];
    }
    chapters.forEach(function (c) {
      var li = document.createElement('li');
      li.textContent = c;
      chaptersList.appendChild(li);
    });

    document.getElementById('pm-public').textContent = info.public;
    document.getElementById('pm-duree').textContent = info.duree;

    document.getElementById('programModal').classList.add('open');
  });

  function closeProgram() {
    document.getElementById('programModal').classList.remove('open');
  }

  document.addEventListener('keydown', function (e) {
    if (e.key === 'Escape') closeProgram();
  });
</script>

<div class="modal-overlay" id="programModal" onclick="if(event.target===this) closeProgram()">
  <div class="modal-panel">
    <button class="modal-close" onclick="closeProgram()" aria-label="Fermer">✕</button>
    <p class="modal-breadcrumb" id="pm-breadcrumb"></p>
    <h3 id="pm-title"></h3>
    <div class="modal-section">
      <span class="m-label">Programme (chapitres)</span>
      <ul class="pm-chapters" id="pm-chapters"></ul>
    </div>
    <div class="modal-section">
      <span class="m-label">Public visé</span>
      <p id="pm-public"></p>
    </div>
    <div class="modal-section">
      <span class="m-label">Durée indicative</span>
      <p id="pm-duree"></p>
    </div>
    <div class="modal-section">
      <span class="m-label">Format</span>
      <p>Intra-entreprise, inter-entreprises ou à distance, selon vos contraintes.</p>
    </div>
    <a href="#contact" class="modal-cta" onclick="closeProgram()">Demander le programme détaillé</a>
    <p class="modal-note">Contenu indicatif — le programme complet (syllabus, prérequis exacts, planning) vous est communiqué sur demande.</p>
  </div>
</div>

</body>
</html>
