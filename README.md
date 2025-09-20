<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>DSA Premium — Studio Ultime (Optimisé)</title>
<meta name="description" content="DSA Premium — Plateforme prototype : modules hiérarchiques, abonnement, téléchargements sécurisés, Tidio, animations pro." />

<!-- Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Lato:wght@400;700&family=Poppins:wght@600;800&display=swap" rel="stylesheet">
<!-- Lucide icons -->
<script src="https://unpkg.com/lucide/dist/lucide.min.js" defer></script>

<style>
  :root{
    --bg-1:#071827; --bg-2:#0e2b26;
    --glass: rgba(255,255,255,0.04);
    --muted:#9fb7ae;
    --accent1:#21f5b9; --accent2:#4be1ff; --neon:#ff3ec5;
    --radius:14px; --shadow-lg: 0 18px 40px rgba(2,6,23,0.6);
    --maxw:1200px;
    --ease: cubic-bezier(.16,.84,.3,1);
  }
  *{box-sizing:border-box}
  html,body{height:100%}
  body{
    margin:0;font-family:"Lato",system-ui,-apple-system,"Segoe UI",Roboto,Arial;
    background: linear-gradient(135deg,var(--bg-1),var(--bg-2));
    color:#e9f6f1;-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale;
    transition: background .45s var(--ease), color .35s var(--ease);
    font-size:16px;
  }

  /* page grid */
  .wrap{max-width:var(--maxw);margin:20px auto;padding:14px;display:grid;grid-template-columns:300px 1fr 360px;gap:18px}
  @media(max-width:1100px){ .wrap{grid-template-columns:1fr;padding:12px} .left,.right{position:relative;height:auto} }

  /* header */
  header{
    grid-column:1/-1; position:sticky; top:12px; z-index:60; display:flex;justify-content:space-between;align-items:center;
    padding:12px;border-radius:12px;background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
    box-shadow:var(--shadow-lg);backdrop-filter: blur(6px);
  }
  .brand{display:flex;gap:12px;align-items:center}
  .logo{width:54px;height:54px;border-radius:12px;background:linear-gradient(135deg,var(--accent1),var(--accent2));display:flex;align-items:center;justify-content:center;font-weight:900;font-family:"Poppins";color:#021615;box-shadow:0 8px 30px rgba(2,6,23,0.5)}
  nav a{color:#e8fbf2;text-decoration:none;padding:8px 12px;border-radius:10px;font-weight:700}
  nav a:hover{background:rgba(255,255,255,0.02);transform:translateY(-2px)}

  /* left panel (modules) */
  .left{
    background:linear-gradient(180deg, rgba(255,255,255,0.015), rgba(255,255,255,0.007));
    border-radius:var(--radius); padding:14px; box-shadow:var(--shadow-lg); height:calc(100vh - 110px); overflow:auto; position:sticky; top:80px;
    transition: transform .36s var(--ease);
  }
  .left h3{margin:0 0 10px;font-family:"Poppins"}
  .controls{display:flex;gap:8px;margin-bottom:8px}
  .btn{padding:10px 14px;border-radius:12px;border:none;cursor:pointer;font-weight:800;color:#021615;background:linear-gradient(90deg,var(--accent1),var(--accent2));box-shadow:0 10px 30px rgba(1,20,18,0.12);transition:transform .16s}
  .btn.secondary{background:transparent;color:var(--muted);border:1px solid rgba(255,255,255,0.04)}
  .small{padding:6px 8px;font-weight:700}

  .search-row{display:flex;gap:8px;margin:10px 0}
  .search-row input{flex:1;padding:10px;border-radius:10px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit}

  .module-card{padding:10px;border-radius:10px;background:rgba(255,255,255,0.01);margin-bottom:10px;display:flex;flex-direction:column;gap:8px;transition:transform .18s;cursor:pointer;overflow:hidden}
  .module-card:hover{transform:translateX(8px);box-shadow:0 10px 30px rgba(0,0,0,0.4)}
  .module-head{display:flex;align-items:center;gap:10px}
  .module-title{font-weight:900;font-family:"Poppins"}
  .module-sublist{display:flex;flex-direction:column;gap:6px;margin-top:6px;padding-left:26px}

  .sub-item{display:flex;align-items:center;justify-content:space-between;padding:8px;border-radius:8px;background:rgba(255,255,255,0.01)}
  .sub-left{display:flex;gap:8px;align-items:center}

  /* main area */
  .main{
    background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.005));
    border-radius:var(--radius); padding:16px; box-shadow:var(--shadow-lg); min-height:72vh; overflow:auto; position:relative;
    transition: transform .36s var(--ease);
  }
  .hero{display:flex;justify-content:space-between;align-items:center;gap:12px}
  .hero h1{font-family:"Poppins";margin:0}
  .muted{color:var(--muted)}

  /* panels and transitions */
  .panel{background:rgba(0,0,0,0.12);padding:14px;border-radius:12px;margin-top:12px;border:1px solid rgba(255,255,255,0.02);opacity:0;transform:translateY(10px);transition:opacity .42s var(--ease), transform .42s var(--ease)}
  .panel.show{opacity:1;transform:translateY(0)}
  .editor{background:rgba(0,0,0,0.16);padding:12px;border-radius:10px;min-height:160px;color:#eafbf5;outline:none}
  .field{margin-top:8px;display:flex;flex-direction:column;gap:6px}

  /* right panel params */
  .right{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));border-radius:var(--radius);padding:14px;box-shadow:var(--shadow-lg);height:calc(100vh - 110px);overflow:auto;position:sticky;top:80px}
  label{display:block;font-weight:800;color:var(--muted);margin-bottom:6px}
  select,input[type=text],input[type=color],textarea{width:100%;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit}

  /* helpers & toasts */
  .helpers{position:fixed;right:18px;bottom:18px;display:flex;flex-direction:column;gap:10px;z-index:90}
  .circle{width:56px;height:56px;border-radius:12px;background:linear-gradient(90deg,var(--accent2),var(--accent1));display:flex;align-items:center;justify-content:center;color:#021615;cursor:pointer;font-weight:900}
  .toast-wrap{position:fixed;left:50%;transform:translateX(-50%);top:24px;z-index:120;pointer-events:none}
  .toast{display:inline-block;background:linear-gradient(90deg,var(--accent1),var(--accent2));padding:10px 14px;border-radius:10px;color:#021615;font-weight:800;margin-top:8px;box-shadow:0 10px 30px rgba(0,0,0,0.4);pointer-events:auto;animation:toastIn .36s var(--ease}
  @keyframes toastIn{from{opacity:0;transform:translateY(-6px)}to{opacity:1;transform:translateY(0)}}

  /* modal */
  .modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:rgba(0,0,0,0.6);z-index:200;padding:18px}
  .modal .card{background:#021615;padding:16px;border-radius:12px;max-width:960px;width:100%;max-height:86vh;overflow:auto;color:#eafff6;box-shadow:0 30px 80px rgba(2,6,23,0.75)}

  /* neon theme */
  .neon{background:linear-gradient(135deg,#0b0018,#15001d);color:#ffe8ff}
  .neon .logo{background:linear-gradient(135deg,#ff3ec5,#7a3eff)}
  .neon .btn{box-shadow:0 14px 40px rgba(255,62,197,0.08)}

  /* small screens */
  @media(max-width:1100px){ .wrap{grid-template-columns:1fr;gap:12px} .left,.right{height:auto;position:relative} }
</style>
</head>
<body>

<div class="toast-wrap" id="toastWrap" aria-live="polite"></div>

<header>
  <div class="brand">
    <div class="logo" aria-hidden="true">DSA</div>
    <div>
      <div style="font-weight:900">DSA Premium Studio</div>
      <div class="muted" style="font-size:13px">Prototype — animations pro • Tidio intégré</div>
    </div>
  </div>

  <nav>
    <a href="#" id="navModules">Modules</a>
    <a href="#" id="navFAQ">FAQ</a>
    <a href="#" id="navContact">Contact</a>
    <a href="#" id="navPremium">Premium</a>
  </nav>
</header>

<div class="wrap" id="app">

  <!-- LEFT -->
  <aside class="left" id="leftPanel" aria-label="Modules">
    <h3>Modules DSA</h3>
    <div class="controls">
      <button class="btn small" id="addModuleBtn"><span data-feather="plus-circle"></span> Nouveau</button>
      <button class="btn secondary small" id="fillAllBtn">Remplissage</button>
    </div>

    <div class="search-row">
      <input id="moduleSearch" placeholder="Rechercher module..." />
      <button class="btn secondary small" id="moduleSearchBtn">Valider</button>
    </div>

    <div id="treeRoot" aria-live="polite"></div>
    <div style="margin-top:12px;color:var(--muted);font-size:13px">Astuce : chaque bouton ouvre l'interface; si c'est vide, génère du contenu.</div>
  </aside>

  <!-- MAIN -->
  <main class="main" id="main" role="main">
    <div class="hero">
      <div>
        <h1>Studio de création — DSA Premium</h1>
        <p class="muted">Interface interactive, animations pro, toutes les actions validées.</p>
      </div>
      <div style="display:flex;gap:8px;align-items:center">
        <div class="muted" id="userBadge">Non connecté</div>
        <button class="btn secondary small" id="loginBtn">Connexion</button>
      </div>
    </div>

    <!-- workspace panels -->
    <section class="panel show" id="welcomePanel" role="region" aria-label="Bienvenue">
      <h3>Bienvenue</h3>
      <p class="muted">Sélectionne un module à gauche ou crée-en un nouveau. Les transitions entre sections sont fluides.</p>
      <div style="display:flex;gap:8px;margin-top:10px">
        <button class="btn" id="demoModuleBtn">Module démo</button>
        <button class="btn secondary" id="openFAQBtn">FAQ</button>
      </div>
    </section>

    <section class="panel hidden" id="faqPanel" role="region" aria-label="FAQ">
      <h3>FAQ</h3>
      <div class="search-row">
        <input id="faqSearch" placeholder="Rechercher dans la FAQ..." />
        <button class="btn secondary small" id="faqSearchBtn">Valider</button>
      </div>
      <div id="faqList"></div>
    </section>

    <section class="panel hidden" id="premiumPanel" role="region" aria-label="Premium">
      <h3>Accès Premium</h3>
      <p class="muted">Active l'abonnement pour débloquer téléchargements et features.</p>
      <div style="display:flex;gap:8px;margin-top:10px">
        <button class="btn" id="buyBtn">Acheter (Simulé)</button>
        <button class="btn secondary" id="restoreBtn">Restaurer achat</button>
      </div>
    </section>

    <section class="panel hidden" id="contactPanel" role="region" aria-label="Contact">
      <h3>Contact & Support</h3>
      <form id="contactForm">
        <div class="field">
          <label>Nom</label>
          <input type="text" id="contactName" required />
        </div>
        <div class="field">
          <label>Email</label>
          <input type="text" id="contactEmail" required />
        </div>
        <div class="field">
          <label>Message</label>
          <textarea id="contactMessage" rows="5" required></textarea>
        </div>
        <div style="display:flex;gap:8px;margin-top:8px">
          <button class="btn" id="contactSendBtn">Envoyer</button>
          <button class="btn secondary" id="contactResetBtn" type="button">Réinitialiser</button>
        </div>
        <div class="muted" style="margin-top:8px">Pour envoi réel : remplace l'endpoint Formspree dans le script (commenté).</div>
      </form>
    </section>
  </main>

  <!-- RIGHT -->
  <aside class="right" id="rightPanel" aria-label="Paramètres">
    <div style="display:flex;justify-content:space-between;align-items:center">
      <div style="font-weight:900">Paramètres</div>
      <div class="muted" id="saveStatus">prêt</div>
    </div>

    <div class="field">
      <label>Thème</label>
      <select id="themeSelect">
        <option value="dark">Sombre</option>
        <option value="light">Clair</option>
        <option value="neon">Néon</option>
      </select>
    </div>

    <div class="field">
      <label>Langue</label>
      <select id="langSelect"><option value="fr">Français</option><option value="en">English</option><option value="es">Español</option></select>
    </div>

    <div class="field">
      <label>Zoom texte</label>
      <div style="display:flex;gap:8px;align-items:center">
        <button class="btn secondary small" id="zoomOut">−</button>
        <div style="flex:1;text-align:center" id="zoomLabel">100%</div>
        <button class="btn small" id="zoomIn">+</button>
      </div>
    </div>

    <div class="field">
      <label>Lecture vocale</label>
      <div style="display:flex;gap:8px">
        <button class="btn secondary" id="ttsPlay">Lire</button>
        <button class="btn secondary" id="ttsStop">Stop</button>
      </div>
    </div>

    <div class="field">
      <label>Mode Focus</label>
      <div style="display:flex;gap:8px">
        <button class="btn" id="enterFocus">Activer</button>
        <button class="btn secondary" id="exitFocus">Désactiver</button>
      </div>
    </div>

    <div class="field">
      <label>Import / Export</label>
      <div style="display:flex;gap:8px">
        <button class="btn secondary" id="importBtn">Importer</button>
        <button class="btn" id="exportBtn">Exporter</button>
      </div>
    </div>

    <div class="field">
      <label>Sauvegarde cloud (Simulé)</label>
      <div style="display:flex;gap:8px">
        <button class="btn" id="cloudSaveBtn">Sauvegarder</button>
        <button class="btn secondary" id="cloudRestoreBtn">Restaurer</button>
      </div>
    </div>
  </aside>
</div>

<!-- helpers -->
<div class="helpers" aria-hidden="false">
  <div class="circle" id="helperTop" title="Haut">▲</div>
  <div class="circle" id="helperModules" title="Modules">≡</div>
  <div class="circle" id="helperChat" title="Chatbot">💬</div>
</div>

<!-- modal -->
<div class="modal" id="modal" aria-hidden="true"><div class="card" id="modalCard"></div></div>

<!-- TIDIO placeholder: replace YOUR_TIDIO_KEY_HERE with your tidio public key -->
<!-- Example (uncomment and replace): 
<script src="//code.tidio.co/YOUR_TIDIO_KEY_HERE.js" async></script>
-->
<!-- If Tidio key provided, the script below will attempt to load it automatically when you set window.TIDIO_PUBLIC_KEY -->
<script>
  // Utility to dynamically load Tidio if key is set in runtime
  function loadTidioIfKey(key){
    if(!key) return;
    if(window.tidioLoaded) return;
    const s = document.createElement('script');
    s.src = "//code.tidio.co/" + key + ".js";
    s.async = true;
    s.onload = ()=> { window.tidioLoaded = true; showToast('Tidio chargé'); document.getElementById('helperChat').textContent = '💬'; };
    s.onerror = ()=> { showToast('Erreur chargement Tidio'); };
    document.body.appendChild(s);
  }
  // For security: you'll set window.TIDIO_PUBLIC_KEY = '...'; in console or edit file.
  // Example: window.TIDIO_PUBLIC_KEY = 'XXXXX'; loadTidioIfKey(window.TIDIO_PUBLIC_KEY);
</script>

<script>
/* ------------------------------
   App JS — interactions & animations
   ------------------------------ */

const STORAGE_KEY = 'dsa_premium_latest_v1';
let state = { user: null, modules: [], lang:'fr', theme:'dark', zoom:100 };
const uid = p => (p||'id') + '_' + Math.random().toString(36).slice(2,9);

/* --------- Helpers: UI & Toasts ---------- */
function showToast(msg, ttl=1800){
  const wrap = document.getElementById('toastWrap');
  const t = document.createElement('div'); t.className='toast'; t.textContent = msg;
  wrap.appendChild(t);
  setTimeout(()=>{ t.style.transition='opacity .36s, transform .36s'; t.style.opacity=0; t.style.transform='translateY(-6px)'; setTimeout(()=>t.remove(),420); }, ttl);
}

function saveState(){ localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); document.getElementById('saveStatus').textContent='sauvegardé'; setTimeout(()=>document.getElementById('saveStatus').textContent='prêt',900); }
function loadState(){ const raw = localStorage.getItem(STORAGE_KEY); if(raw) try{ state = JSON.parse(raw);}catch(e){console.warn(e);} }

/* ---------- Seed default modules ---------- */
function seed(){
  if(state.modules && state.modules.length) return;
  state.modules = [
    {id:uid('m'), title:'E-commerce & Business Digital', color:'#21f5b9', locked:false, subs:[
      {id:uid('s'), title:'Produit digital — Idée', content:''},
      {id:uid('s'), title:'Création boutique', content:''},
      {id:uid('s'), title:'Paiements & Tunnel', content:''}
    ]},
    {id:uid('m'), title:'IA & ChatGPT', color:'#4be1ff', locked:false, subs:[
      {id:uid('s'), title:'Prompts & VSL', content:''},
      {id:uid('s'), title:'Chatbot avancé', content:''}
    ]},
    {id:uid('m'), title:'Réseaux & Viralité', color:'#f6c85f', locked:true, subs:[
      {id:uid('s'), title:'TikTok Growth', content:''},
      {id:uid('s'), title:'YouTube VSL', content:''}
    ]}
  ];
  saveState();
}

/* ---------- Render tree ---------- */
const treeRoot = document.getElementById('treeRoot');
function renderTree(filter=''){
  treeRoot.innerHTML='';
  state.modules.forEach(m=>{
    if(filter){
      const condensed = (m.title + ' ' + m.subs.map(s=>s.title).join(' ')).toLowerCase();
      if(!condensed.includes(filter.toLowerCase())) return;
    }
    const card = document.createElement('div'); card.className='module-card';
    const head = document.createElement('div'); head.className='module-head';
    head.innerHTML = `<div style="width:8px;height:44px;border-radius:8px;background:${m.color}"></div>
      <div>
        <div class="module-title">${escape(m.title)} ${m.locked && !(state.user && state.user.subscribed) ? '🔒':''}</div>
        <div class="muted" style="font-size:13px">${m.subs.length} sous-modules</div>
      </div>`;
    card.appendChild(head);

    const sublist = document.createElement('div'); sublist.className='module-sublist';
    m.subs.forEach(s=>{
      const si = document.createElement('div'); si.className='sub-item';
      const lockedMark = m.locked && !(state.user && state.user.subscribed) ? ' 🔒' : '';
      si.innerHTML = `<div class="sub-left"><svg style="width:18px;height:18px;opacity:0.9" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none"><path d="M3 7h18M3 12h18M3 17h18" stroke="currentColor" stroke-width="1.6"/></svg><div style="margin-left:8px"><strong>${escape(s.title)}</strong><div class="muted" style="font-size:12px">${s.content? '✔ contenu':'vide'}${lockedMark}</div></div></div>
        <div style="display:flex;gap:6px">
          <button class="btn secondary small" data-action="openSub" data-mid="${m.id}" data-sid="${s.id}">Ouvrir</button>
          <button class="btn small" data-action="genSub" data-mid="${m.id}" data-sid="${s.id}">Générer</button>
          <button class="btn secondary small" data-action="download" data-mid="${m.id}" data-sid="${s.id}">Télécharger</button>
        </div>`;
      sublist.appendChild(si);
    });
    card.appendChild(sublist);

    // card-level actions
    const foot = document.createElement('div'); foot.style.display='flex'; foot.style.gap='8px'; foot.style.marginTop='8px';
    foot.innerHTML = `<button class="btn secondary small" data-action="open" data-id="${m.id}">Ouvrir</button>
                      <button class="btn small" data-action="addSub" data-id="${m.id}">+Sous-module</button>`;
    card.appendChild(foot);

    treeRoot.appendChild(card);
  });

  treeRoot.querySelectorAll('[data-action]').forEach(btn=>{
    btn.addEventListener('click', (e)=>{
      const a = btn.dataset.action;
      if(a==='open') openModule(btn.dataset.id);
      if(a==='addSub') addSubPrompt(btn.dataset.id);
      if(a==='openSub') openSub(btn.dataset.mid, btn.dataset.sid);
      if(a==='genSub') quickGen(btn.dataset.mid, btn.dataset.sid);
      if(a==='download') downloadSub(btn.dataset.mid, btn.dataset.sid);
    });
  });
}

/* ---------- Escape helper ---------- */
function escape(str){ return String(str).replace(/[&<>"']/g, s=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[s])); }

/* ---------- Workspace actions ---------- */
const main = document.getElementById('main');
const workspace = document.getElementById('main');

function hideAllPanels(){ document.querySelectorAll('.panel').forEach(p=>p.classList.add('hidden')); }
function showPanel(id){
  document.querySelectorAll('.panel').forEach(p=>p.classList.remove('show'));
  const el = document.getElementB
