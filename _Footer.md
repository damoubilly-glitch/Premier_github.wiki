<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Billy — Petite page</title>
  <style>
    :root{
      --bg:#f6f7fb;
      --card:#ffffff;
      --accent:#6c63ff;
      --muted:#555;
    }
    body{
      margin:0;
      font-family: Inter, system-ui, -apple-system, "Helvetica Neue", Arial;
      background: linear-gradient(180deg, var(--bg), #eef2ff);
      color:#222;
      display:flex;
      align-items:center;
      justify-content:center;
      min-height:100vh;
      padding:24px;
    }
    .card{
      background:var(--card);
      width:100%;
      max-width:820px;
      border-radius:16px;
      box-shadow:0 10px 30px rgba(20,20,50,0.08);
      padding:28px;
      display:grid;
      grid-template-columns: 220px 1fr;
      gap:20px;
      align-items:start;
    }
    .avatar{
      width:200px;
      height:200px;
      border-radius:12px;
      background:linear-gradient(135deg,var(--accent),#9ea7ff);
      display:flex;
      align-items:center;
      justify-content:center;
      color:white;
      font-size:36px;
      font-weight:700;
      box-shadow:0 6px 18px rgba(108,99,255,0.18);
    }
    h1{ margin:0 0 6px 0; font-size:28px;}
    p.lead{ margin:0 0 10px 0; color:var(--muted); }
    ul.facts{
      padding-left:18px;
      margin:8px 0 14px 0;
    }
    .controls{
      display:flex;
      gap:10px;
      margin-top:8px;
    }
    button{
      background:var(--accent);
      color:white;
      border:0;
      padding:10px 14px;
      border-radius:10px;
      cursor:pointer;
      font-weight:600;
      box-shadow:0 6px 14px rgba(108,99,255,0.18);
    }
    button.secondary{
      background:transparent;
      color:var(--accent);
      border:2px solid rgba(108,99,255,0.14);
      box-shadow:none;
      font-weight:700;
    }
    .fun{
      margin-top:12px;
      padding:12px;
      border-radius:10px;
      background:#fbfbff;
      color:#2b2b2b;
      border:1px dashed rgba(108,99,255,0.06);
      display:none;
    }
    footer{
      grid-column:1/-1;
      margin-top:14px;
      color:#777;
      font-size:13px;
    }

    /* responsive */
    @media (max-width:640px){
      .card{ grid-template-columns: 1fr; }
      .avatar{ margin:0 auto; }
    }
  </style>
</head>
<body>
  <article class="card" aria-labelledby="title-billy">
    <div>
      <div class="avatar" aria-hidden="true">B</div>
      <p style="margin-top:12px; color:var(--muted); font-size:14px;">
        Photo de Billy (placeholder) — remplace par une image réelle si tu veux.
      </p>
    </div>

    <div>
      <h1 id="title-billy">Billy</h1>
      <p class="lead">Billy est un personnage sympathique : curieux, drôle et toujours prêt à aider ses amis.</p>

      <h3 style="margin-bottom:6px;">Quelques faits sur Billy</h3>
      <ul class="facts">
        <li>Âge : indéterminé — il garde un esprit jeune.</li>
        <li>Passion : explorer les nouvelles idées et bricoler des inventions.</li>
        <li>Animal préféré : les renards (ils sont malins comme Billy).</li>
      </ul>

      <div class="controls">
        <button id="showFactBtn" type="button">Afficher un fait rigolo</button>
        <button id="changeNameBtn" class="secondary" type="button">Changer le nom</button>
      </div>

      <div id="funFact" class="fun" role="status" aria-live="polite">
        <!-- contenu injecté par JS -->
      </div>

      <footer>
        Page créée rapidement — tu peux modifier le texte, les couleurs et l'avatar.
      </footer>
    </div>
  </article>

  <script>
    const facts = [
      "Billy a construit un robot qui sait danser la salsa.",
      "Billy collectionne des cartes postales d'endroits qu'il rêve de visiter.",
      "Billy parle trois langues : français, humour et sarcasme léger.",
      "Billy adore cuisiner des cookies à minuit (toujours pour les partager)."
    ];

    const showFactBtn = document.getElementById('showFactBtn');
    const funFact = document.getElementById('funFact');
    const changeNameBtn = document.getElementById('changeNameBtn');
    const title = document.getElementById('title-billy');

    showFactBtn.addEventListener('click', () => {
      const rand = facts[Math.floor(Math.random()*facts.length)];
      funFact.textContent = rand;
      funFact.style.display = 'block';
    });

    changeNameBtn.addEventListener('click', () => {
      const newName = prompt("Quel nouveau nom veux-tu donner à Billy ? (laisser vide pour annuler)");
      if(newName && newName.trim()){
        title.textContent = newName.trim();
        funFact.textContent = `Billy s'appelle maintenant ${newName.trim()} !`;
        funFact.style.display = 'block';
      }
    });
  </script>
</body>
</html>
