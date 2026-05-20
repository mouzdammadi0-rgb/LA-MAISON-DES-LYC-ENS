<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>Lycée Dembéni</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@2.44.0/tabler-icons.min.css"/>
<style>
*{margin:0;padding:0;box-sizing:border-box;}
:root{
  --g:#1D9E75;--gd:#085041;--gl:#E1F5EE;--gm:#5DCAA5;
  --bg:#f5f7f5;--white:#fff;--text:#1a1a1a;--muted:#666;--border:#e4e4e4;
}
body{font-family:'Segoe UI',sans-serif;background:var(--bg);color:var(--text);max-width:420px;margin:0 auto;min-height:100vh;position:relative;overflow-x:hidden;}

/* HEADER */
.hdr{background:var(--gd);color:#fff;padding:14px 16px 12px;display:flex;align-items:center;justify-content:space-between;}
.hdr-left .school{font-size:11px;opacity:.7;letter-spacing:.4px;}
.hdr-left .title{font-size:17px;font-weight:600;}
.hdr-right{display:flex;gap:10px;}
.icon-btn{width:36px;height:36px;border-radius:50%;background:rgba(255,255,255,.15);display:flex;align-items:center;justify-content:center;cursor:pointer;border:none;color:#fff;font-size:18px;}

/* PAGES */
.page{display:none;padding:0 0 80px;}
.page.active{display:block;}

/* BOTTOM NAV */
.nav{position:fixed;bottom:0;left:50%;transform:translateX(-50%);width:100%;max-width:420px;background:var(--white);border-top:1px solid var(--border);display:flex;z-index:100;}
.nav-item{flex:1;display:flex;flex-direction:column;align-items:center;padding:8px 4px 6px;cursor:pointer;border:none;background:none;color:var(--muted);font-size:10px;gap:3px;transition:color .2s;}
.nav-item i{font-size:22px;}
.nav-item.active{color:var(--g);}

/* CARDS */
.card{background:var(--white);border-radius:12px;border:1px solid var(--border);padding:14px 16px;margin:0 12px 10px;}
.section-label{font-size:12px;font-weight:600;color:var(--muted);text-transform:uppercase;letter-spacing:.8px;margin:16px 16px 8px;}

/* DASHBOARD */
.dash-hero{background:var(--gd);color:#fff;padding:20px 16px 24px;margin-bottom:-16px;}
.dash-hero .greeting{font-size:13px;opacity:.75;}
.dash-hero .name{font-size:22px;font-weight:600;margin:2px 0 6px;}
.dash-hero .sub{font-size:13px;opacity:.75;}
.stats-row{display:flex;gap:10px;padding:0 12px;margin-bottom:12px;}
.stat-card{flex:1;background:var(--white);border-radius:12px;padding:12px;text-align:center;border:1px solid var(--border);}
.stat-card .n{font-size:22px;font-weight:600;color:var(--g);}
.stat-card .l{font-size:11px;color:var(--muted);margin-top:2px;}
.quick-event{display:flex;align-items:center;gap:12px;}
.qe-date{background:var(--gl);border-radius:8px;padding:8px;text-align:center;min-width:44px;}
.qe-date .d{font-size:18px;font-weight:600;color:var(--gd);line-height:1;}
.qe-date .m{font-size:10px;color:var(--g);text-transform:uppercase;}
.qe-info h4{font-size:14px;font-weight:600;margin-bottom:2px;}
.qe-info p{font-size:12px;color:var(--muted);}
.badge{display:inline-block;font-size:11px;padding:2px 10px;border-radius:20px;}
.badge-green{background:var(--gl);color:var(--gd);}
.badge-blue{background:#E6F1FB;color:#0C447C;}
.badge-orange{background:#FAEEDA;color:#633806;}

/* EVENTS */
.ev-card{display:flex;gap:12px;align-items:flex-start;}
.ev-img{width:64px;height:64px;border-radius:10px;background:var(--gl);display:flex;align-items:center;justify-content:center;flex-shrink:0;}
.ev-img i{font-size:28px;color:var(--g);}
.ev-info h4{font-size:14px;font-weight:600;margin-bottom:3px;}
.ev-info p{font-size:12px;color:var(--muted);margin-bottom:6px;}
.ev-meta{display:flex;gap:8px;align-items:center;flex-wrap:wrap;}
.ev-meta span{font-size:11px;color:var(--muted);display:flex;align-items:center;gap:3px;}
.ev-meta span i{font-size:13px;}
.btn-sm{padding:6px 14px;border-radius:8px;font-size:12px;font-weight:500;cursor:pointer;border:none;background:var(--g);color:#fff;transition:opacity .2s;}
.btn-sm:hover{opacity:.85;}
.btn-sm.outline{background:transparent;border:1px solid var(--g);color:var(--g);}

/* SONDAGES */
.poll-card{}
.poll-q{font-size:15px;font-weight:600;margin-bottom:12px;}
.poll-opt{margin-bottom:8px;}
.poll-opt label{display:flex;align-items:center;gap:10px;cursor:pointer;font-size:14px;}
.poll-bar-wrap{flex:1;background:var(--bg);border-radius:20px;height:8px;overflow:hidden;}
.poll-bar{height:8px;background:var(--g);border-radius:20px;transition:width .4s;}
.poll-pct{font-size:12px;color:var(--muted);min-width:30px;text-align:right;}
.poll-voted .poll-opt label{cursor:default;}
.vote-btn{margin-top:12px;background:var(--gd);color:#fff;border:none;border-radius:8px;padding:9px 20px;font-size:13px;font-weight:500;cursor:pointer;width:100%;}
.vote-btn:hover{opacity:.85;}

/* FORUM */
.thread{display:flex;gap:10px;align-items:flex-start;}
.avatar{width:36px;height:36px;border-radius:50%;background:var(--gl);display:flex;align-items:center;justify-content:center;font-size:13px;font-weight:600;color:var(--gd);flex-shrink:0;}
.thread-body{flex:1;}
.thread-body .author{font-size:13px;font-weight:600;margin-bottom:2px;}
.thread-body .msg{font-size:13px;color:var(--muted);line-height:1.5;}
.thread-body .meta{font-size:11px;color:#aaa;margin-top:4px;display:flex;gap:10px;}
.forum-input{position:fixed;bottom:60px;left:50%;transform:translateX(-50%);width:100%;max-width:420px;background:var(--white);border-top:1px solid var(--border);padding:10px 12px;display:none;gap:8px;}
.forum-input.active{display:flex;}
.forum-input input{flex:1;border:1px solid var(--border);border-radius:20px;padding:8px 14px;font-size:13px;outline:none;font-family:inherit;}
.forum-input input:focus{border-color:var(--g);}
.send-btn{width:36px;height:36px;border-radius:50%;background:var(--g);border:none;color:#fff;display:flex;align-items:center;justify-content:center;cursor:pointer;font-size:18px;}

/* ANNONCES */
.annonce{border-left:3px solid var(--g);padding-left:12px;}
.annonce h4{font-size:14px;font-weight:600;margin-bottom:4px;}
.annonce p{font-size:13px;color:var(--muted);line-height:1.6;}
.annonce .date{font-size:11px;color:#aaa;margin-top:5px;}

/* PROFIL */
.profil-hero{background:var(--gd);padding:28px 16px 32px;text-align:center;color:#fff;}
.profil-avatar{width:72px;height:72px;border-radius:50%;background:var(--gm);display:flex;align-items:center;justify-content:center;font-size:26px;font-weight:600;color:var(--gd);margin:0 auto 10px;}
.profil-name{font-size:20px;font-weight:600;}
.profil-class{font-size:13px;opacity:.75;margin-top:2px;}
.profil-badges{display:flex;gap:8px;justify-content:center;margin-top:10px;}
.profil-stat-row{display:flex;gap:10px;padding:0 12px;margin:16px 0 4px;}
.profil-stat{flex:1;background:var(--white);border-radius:12px;border:1px solid var(--border);padding:12px;text-align:center;}
.profil-stat .n{font-size:20px;font-weight:600;color:var(--g);}
.profil-stat .l{font-size:11px;color:var(--muted);margin-top:2px;}
.menu-item{display:flex;align-items:center;gap:12px;padding:14px 16px;border-bottom:1px solid var(--border);cursor:pointer;background:var(--white);}
.menu-item:first-child{border-radius:12px 12px 0 0;}
.menu-item:last-child{border-radius:0 0 12px 12px;border-bottom:none;}
.menu-item i.lead{font-size:20px;color:var(--g);}
.menu-item span{flex:1;font-size:14px;}
.menu-item i.arr{font-size:16px;color:#ccc;}
</style>
</head>
<body>

<div class="hdr">
  <div class="hdr-left">
    <div class="school">MDL & CVL</div>
    <div class="title">Lycée de Dembéni</div>
  </div>
  <div class="hdr-right">
    <button class="icon-btn"><i class="ti ti-bell"></i></button>
    <button class="icon-btn" onclick="showPage('profil')"><i class="ti ti-user"></i></button>
  </div>
</div>

<!-- DASHBOARD -->
<div class="page active" id="page-home">
  <div class="dash-hero">
    <div class="greeting">Bonjour 👋</div>
    <div class="name">Bienvenue !</div>
    <div class="sub">Lycée de Dembéni — Mayotte</div>
  </div>
  <div style="height:24px;"></div>
  <div class="stats-row">
    <div class="stat-card"><div class="n">3</div><div class="l">Événements</div></div>
    <div class="stat-card"><div class="n">2</div><div class="l">Sondages</div></div>
    <div class="stat-card"><div class="n">12</div><div class="l">Messages</div></div>
  </div>
  <div class="section-label">Prochain événement</div>
  <div class="card">
    <div class="quick-event">
      <div class="qe-date"><div class="d">21</div><div class="m">Juin</div></div>
      <div class="qe-info">
        <div class="badge badge-green" style="margin-bottom:5px;">Événement</div>
        <h4>Journée portes ouvertes</h4>
        <p>Organisée par la MDL — Terrain du lycée</p>
      </div>
    </div>
  </div>
  <div class="section-label">Sondage en cours</div>
  <div class="card">
    <div style="font-size:14px;font-weight:600;margin-bottom:6px;">Quelle activité pour la fête de fin d'année ?</div>
    <div style="font-size:13px;color:var(--muted);">Vote avant le 25 mai · 48 votes</div>
    <button class="btn-sm" style="margin-top:10px;" onclick="showPage('sondages')">Voter maintenant</button>
  </div>
  <div class="section-label">Dernière annonce</div>
  <div class="card">
    <div class="annonce">
      <h4>Élections CVL 2025 — Résultats</h4>
      <p>Le nouveau bureau a été élu. Félicitations aux représentants élus par leurs camarades !</p>
      <div class="date">14 mai 2025</div>
    </div>
  </div>
</div>

<!-- ÉVÉNEMENTS -->
<div class="page" id="page-events">
  <div style="padding:16px 16px 8px;font-size:18px;font-weight:600;">Événements</div>
  <div class="section-label">À venir</div>
  <div class="card">
    <div class="ev-card">
      <div class="ev-img"><i class="ti ti-door-enter"></i></div>
      <div class="ev-info">
        <div class="badge badge-green" style="margin-bottom:5px;">MDL</div>
        <h4>Journée portes ouvertes</h4>
        <p>Accueil des futurs lycéens de seconde avec stands et visites guidées.</p>
        <div class="ev-meta">
          <span><i class="ti ti-calendar"></i> 21 juin 2025</span>
          <span><i class="ti ti-map-pin"></i> Lycée</span>
        </div>
        <button class="btn-sm" style="margin-top:8px;" onclick="registerEvent(this)">S'inscrire</button>
      </div>
    </div>
  </div>
  <div class="card">
    <div class="ev-card">
      <div class="ev-img"><i class="ti ti-ball-football"></i></div>
      <div class="ev-info">
        <div class="badge badge-orange" style="margin-bottom:5px;">Sport</div>
        <h4>Tournoi inter-classes</h4>
        <p>Football, basketball et volleyball. Inscriptions par équipes de 5.</p>
        <div class="ev-meta">
          <span><i class="ti ti-calendar"></i> 10 juin 2025</span>
          <span><i class="ti ti-users"></i> 14 équipes</span>
        </div>
        <button class="btn-sm" style="margin-top:8px;" onclick="registerEvent(this)">S'inscrire</button>
      </div>
    </div>
  </div>
  <div class="card">
    <div class="ev-card">
      <div class="ev-img"><i class="ti ti-music"></i></div>
      <div class="ev-info">
        <div class="badge badge-blue" style="margin-bottom:5px;">Culture</div>
        <h4>Fête de fin d'année</h4>
        <p>Spectacles, musique live et remise des prix de fin d'année scolaire.</p>
        <div class="ev-meta">
          <span><i class="ti ti-calendar"></i> 28 juin 2025</span>
          <span><i class="ti ti-map-pin"></i> Amphi</span>
        </div>
        <button class="btn-sm" style="margin-top:8px;" onclick="registerEvent(this)">S'inscrire</button>
      </div>
    </div>
  </div>
  <div class="section-label">Passés</div>
  <div class="card">
    <div class="ev-card">
      <div class="ev-img"><i class="ti ti-friends"></i></div>
      <div class="ev-info">
        <div class="badge" style="background:#f0f0f0;color:#888;margin-bottom:5px;">Terminé</div>
        <h4>Tournoi ping-pong</h4>
        <p>16 participants, finale remportée par la Terminale A.</p>
        <div class="ev-meta"><span><i class="ti ti-calendar"></i> 2 avril 2025</span></div>
      </div>
    </div>
  </div>
</div>

<!-- SONDAGES -->
<div class="page" id="page-sondages">
  <div style="padding:16px 16px 8px;font-size:18px;font-weight:600;">Sondages & votes</div>
  <div class="section-label">En cours</div>
  <div class="card" id="poll1">
    <div class="badge badge-green" style="margin-bottom:10px;">Ouvert · 48 votes</div>
    <div class="poll-q">Quelle activité pour la fête de fin d'année ?</div>
    <div class="poll-opt"><label><input type="radio" name="p1" value="0"> Concert live</label></div>
    <div class="poll-opt"><label><input type="radio" name="p1" value="1"> Spectacle de danse</label></div>
    <div class="poll-opt"><label><input type="radio" name="p1" value="2"> Tournoi sportif</label></div>
    <div class="poll-opt"><label><input type="radio" name="p1" value="3"> Soirée cinéma</label></div>
    <button class="vote-btn" onclick="vote('poll1',[52,24,14,10])">Voter</button>
  </div>
  <div class="card" id="poll2">
    <div class="badge badge-blue" style="margin-bottom:10px;">Ouvert · 31 votes</div>
    <div class="poll-q">Êtes-vous satisfait de la vie au lycée cette année ?</div>
    <div class="poll-opt"><label><input type="radio" name="p2" value="0"> Très satisfait</label></div>
    <div class="poll-opt"><label><input type="radio" name="p2" value="1"> Satisfait</label></div>
    <div class="poll-opt"><label><input type="radio" name="p2" value="2"> Peu satisfait</label></div>
    <div class="poll-opt"><label><input type="radio" name="p2" value="3"> Pas satisfait</label></div>
    <button class="vote-btn" onclick="vote('poll2',[45,35,13,7])">Voter</button>
  </div>
  <div class="section-label">Terminés</div>
  <div class="card">
    <div class="badge" style="background:#f0f0f0;color:#888;margin-bottom:10px;">Terminé · 67 votes</div>
    <div class="poll-q">Quelle amélioration prioritaire pour le lycée ?</div>
    <div style="margin-top:6px;">
      <div style="margin-bottom:8px;font-size:13px;">Wifi plus rapide <span style="float:right;color:var(--g);font-weight:600;">58%</span></div>
      <div style="background:var(--bg);border-radius:20px;height:8px;margin-bottom:10px;"><div style="width:58%;height:8px;background:var(--g);border-radius:20px;"></div></div>
      <div style="margin-bottom:8px;font-size:13px;">Plus de clubs <span style="float:right;color:var(--muted);">24%</span></div>
      <div style="background:var(--bg);border-radius:20px;height:8px;margin-bottom:10px;"><div style="width:24%;height:8px;background:#ccc;border-radius:20px;"></div></div>
      <div style="margin-bottom:8px;font-size:13px;">Cantine améliorée <span style="float:right;color:var(--muted);">18%</span></div>
      <div style="background:var(--bg);border-radius:20px;height:8px;"><div style="width:18%;height:8px;background:#ccc;border-radius:20px;"></div></div>
    </div>
  </div>
</div>

<!-- FORUM -->
<div class="page" id="page-forum">
  <div style="padding:16px 16px 8px;font-size:18px;font-weight:600;">Forum</div>
  <div class="section-label">Discussions récentes</div>
  <div class="card"><div class="thread">
    <div class="avatar">FA</div>
    <div class="thread-body">
      <div class="author">Fatima A. <span style="font-size:11px;color:#aaa;font-weight:400;">· Terminale B</span></div>
      <div class="msg">Est-ce que quelqu'un sait si les inscriptions pour le tournoi sont encore ouvertes ? Je voudrais faire une équipe avec ma classe !</div>
      <div class="meta"><span><i class="ti ti-heart"></i> 5</span><span><i class="ti ti-message"></i> 3 réponses</span><span>Il y a 2h</span></div>
    </div>
  </div></div>
  <div class="card"><div class="thread">
    <div class="avatar" style="background:#E6F1FB;color:#0C447C;">MO</div>
    <div class="thread-body">
      <div class="author">Mohamed O. <span style="font-size:11px;color:#aaa;font-weight:400;">· Première S</span></div>
      <div class="msg">Super initiative pour la fête de fin d'année ! J'espère qu'il y aura de la musique comorienne 🎵</div>
      <div class="meta"><span><i class="ti ti-heart"></i> 12</span><span><i class="ti ti-message"></i> 7 réponses</span><span>Il y a 5h</span></div>
    </div>
  </div></div>
  <div class="card"><div class="thread">
    <div class="avatar" style="background:#FAEEDA;color:#633806;">ZI</div>
    <div class="thread-body">
      <div class="author">Zaïnab I. <span style="font-size:11px;color:#aaa;font-weight:400;">· Seconde 3</span></div>
      <div class="msg">Idée : organiser un atelier cuisine avec des recettes traditionnelles de Mayotte pour la fête ?</div>
      <div class="meta"><span><i class="ti ti-heart"></i> 18</span><span><i class="ti ti-message"></i> 4 réponses</span><span>Il y a 1j</span></div>
    </div>
  </div></div>
  <div class="card"><div class="thread">
    <div class="avatar" style="background:#FCEBEB;color:#A32D2D;">YB</div>
    <div class="thread-body">
      <div class="author">Youssouf B. <span style="font-size:11px;color:#aaa;font-weight:400;">· Terminale A</span></div>
      <div class="msg">Félicitations aux nouveaux élus du CVL ! Bon courage à vous tous pour cette année.</div>
      <div class="meta"><span><i class="ti ti-heart"></i> 24</span><span><i class="ti ti-message"></i> 2 réponses</span><span>Il y a 2j</span></div>
    </div>
  </div></div>
  <div class="forum-input active" id="forum-input">
    <input type="text" id="forum-msg" placeholder="Écrire un message..." onkeydown="if(event.key==='Enter')postMsg()"/>
    <button class="send-btn" onclick="postMsg()"><i class="ti ti-send"></i></button>
  </div>
</div>

<!-- ANNONCES -->
<div class="page" id="page-annonces">
  <div style="padding:16px 16px 8px;font-size:18px;font-weight:600;">Annonces</div>
  <div class="section-label">MDL & CVL</div>
  <div class="card">
    <div class="badge badge-green" style="margin-bottom:8px;">MDL</div>
    <div class="annonce">
      <h4>Inscriptions tournoi inter-classes ouvertes</h4>
      <p>Les inscriptions pour le grand tournoi sportif sont ouvertes jusqu'au 5 juin. Formez vos équipes de 5 et rendez-vous à la MDL.</p>
      <div class="date">19 mai 2025</div>
    </div>
  </div>
  <div class="card">
    <div class="badge badge-blue" style="margin-bottom:8px;">CVL</div>
    <div class="annonce">
      <h4>Résultats des élections CVL 2025</h4>
      <p>Suite aux élections du 14 mai, le nouveau bureau du CVL est constitué. Merci à tous les élèves pour leur participation au vote.</p>
      <div class="date">14 mai 2025</div>
    </div>
  </div>
  <div class="card">
    <div class="badge badge-green" style="margin-bottom:8px;">MDL</div>
    <div class="annonce">
      <h4>Projet fête de fin d'année</h4>
      <p>La MDL prépare la fête de fin d'année prévue le 28 juin. Des bénévoles sont recherchés pour aider à l'organisation. Contactez-nous !</p>
      <div class="date">10 mai 2025</div>
    </div>
  </div>
  <div class="card">
    <div class="badge badge-orange" style="margin-bottom:8px;">Info</div>
    <div class="annonce">
      <h4>Réunion du bureau — compte rendu</h4>
      <p>La réunion mensuelle du bureau MDL/CVL s'est tenue le 5 mai. Ordre du jour : bilan tournoi, préparation fête, budget prévisionnel.</p>
      <div class="date">5 mai 2025</div>
    </div>
  </div>
  <div class="card">
    <div class="badge badge-blue" style="margin-bottom:8px;">CVL</div>
    <div class="annonce">
      <h4>Consultation sur le règlement intérieur</h4>
      <p>Le CVL a été consulté sur les modifications du règlement intérieur. Les propositions des élèves ont été transmises à la direction.</p>
      <div class="date">28 avril 2025</div>
    </div>
  </div>
</div>

<!-- PROFIL -->
<div class="page" id="page-profil">
  <div class="profil-hero">
    <div class="profil-avatar">ÉL</div>
    <div class="profil-name">Élève Lycéen</div>
    <div class="profil-class">Seconde · Lycée de Dembéni</div>
    <div class="profil-badges">
      <span class="badge badge-green">Membre MDL</span>
    </div>
  </div>
  <div class="profil-stat-row">
    <div class="profil-stat"><div class="n">5</div><div class="l">Votes</div></div>
    <div class="profil-stat"><div class="n">3</div><div class="l">Événements</div></div>
    <div class="profil-stat"><div class="n">8</div><div class="l">Messages</div></div>
  </div>
  <div class="section-label">Mon compte</div>
  <div style="margin:0 12px;border:1px solid var(--border);border-radius:12px;overflow:hidden;background:var(--white);">
    <div class="menu-item"><i class="ti ti-user lead"></i><span>Mon profil</span><i class="ti ti-chevron-right arr"></i></div>
    <div class="menu-item"><i class="ti ti-school lead"></i><span>Ma classe</span><i class="ti ti-chevron-right arr"></i></div>
    <div class="menu-item"><i class="ti ti-bell lead"></i><span>Notifications</span><i class="ti ti-chevron-right arr"></i></div>
    <div class="menu-item"><i class="ti ti-shield lead"></i><span>Confidentialité</span><i class="ti ti-chevron-right arr"></i></div>
    <div class="menu-item" style="color:#E24B4A;"><i class="ti ti-logout" style="font-size:20px;color:#E24B4A;"></i><span>Se déconnecter</span><i class="ti ti-chevron-right arr"></i></div>
  </div>
  <div style="height:16px;"></div>
</div>

<!-- BOTTOM NAV -->
<nav class="nav">
  <button class="nav-item active" onclick="showPage('home')"><i class="ti ti-home"></i>Accueil</button>
  <button class="nav-item" onclick="showPage('events')"><i class="ti ti-calendar-event"></i>Événements</button>
  <button class="nav-item" onclick="showPage('sondages')"><i class="ti ti-chart-bar"></i>Sondages</button>
  <button class="nav-item" onclick="showPage('forum')"><i class="ti ti-messages"></i>Forum</button>
  <button class="nav-item" onclick="showPage('annonces')"><i class="ti ti-speakerphone"></i>Annonces</button>
</nav>

<script>
function showPage(id){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n=>n.classList.remove('active'));
  document.getElementById('page-'+id).classList.add('active');
  const idx={home:0,events:1,sondages:2,forum:3,annonces:4,profil:-1};
  const items=document.querySelectorAll('.nav-item');
  if(idx[id]>=0) items[idx[id]].classList.add('active');
  const fi=document.getElementById('forum-input');
  fi.style.display=id==='forum'?'flex':'none';
  window.scrollTo(0,0);
}

function registerEvent(btn){
  if(btn.classList.contains('outline')){btn.classList.remove('outline');btn.textContent='S\'inscrire';}
  else{btn.classList.add('outline');btn.textContent='Inscrit ✓';}
}

function vote(pollId, pcts){
  const card=document.getElementById(pollId);
  const sel=card.querySelector('input[type=radio]:checked');
  if(!sel){alert('Choisis une option avant de voter !');return;}
  const opts=card.querySelectorAll('.poll-opt label');
  const labels=['Concert live','Spectacle de danse','Tournoi sportif','Soirée cinéma','Très satisfait','Satisfait','Peu satisfait','Pas satisfait'];
  let html='';
  opts.forEach((o,i)=>{
    const txt=o.textContent.trim();
    const p=pcts[i]||0;
    const bold=i===parseInt(sel.value)?'font-weight:600;':'';
    html+=`<div style="margin-bottom:10px;">
      <div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:4px;${bold}">
        <span>${txt}</span><span style="color:var(--g)">${p}%</span>
      </div>
      <div style="background:var(--bg);border-radius:20px;height:8px;">
        <div style="width:${p}%;height:8px;background:${i===parseInt(sel.value)?'var(--g)':'#ccc'};border-radius:20px;transition:width .5s;"></div>
      </div>
    </div>`;
  });
  card.querySelector('.poll-q').insertAdjacentHTML('afterend','<div>'+html+'</div>');
  card.querySelector('.poll-opt').closest('.card') || card;
  card.querySelectorAll('.poll-opt').forEach(o=>o.remove());
  card.querySelector('.vote-btn').remove();
  const badge=card.querySelector('.badge');
  badge.textContent='Voté ✓';badge.style.background='var(--gl)';badge.style.color='var(--gd)';
}

const threads=[
  {init:'FA',name:'Fatima A.',classe:'Terminale B',bg:'var(--gl)',col:'var(--gd)'},
  {init:'MO',name:'Mohamed O.',classe:'Première S',bg:'#E6F1FB',col:'#0C447C'},
  {init:'ZI',name:'Zaïnab I.',classe:'Seconde 3',bg:'#FAEEDA',col:'#633806'},
];
function postMsg(){
  const inp=document.getElementById('forum-msg');
  const txt=inp.value.trim();
  if(!txt)return;
  const t=threads[Math.floor(Math.random()*threads.length)];
  const card=document.createElement('div');
  card.className='card';
  card.innerHTML=`<div class="thread">
    <div class="avatar" style="background:${t.bg};color:${t.col};">${t.init}</div>
    <div class="thread-body">
      <div class="author">${t.name} <span style="font-size:11px;color:#aaa;font-weight:400;">· ${t.classe}</span></div>
      <div class="msg">${txt}</div>
      <div class="meta"><span><i class="ti ti-heart"></i> 0</span><span><i class="ti ti-message"></i> 0 réponse</span><span>À l'instant</span></div>
    </div>
  </div>`;
  const forum=document.getElementById('page-forum');
  const label=forum.querySelectorAll('.section-label')[0];
  label.after(card);
  inp.value='';
}
</script>
</body>
</html>
