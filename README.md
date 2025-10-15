# olympique-pavillais-1920
<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Tournoi Pascal Acard 2026 — Olympique Pavillais</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    :root{--red:#c8102e;--white:#ffffff;--dark:#111;--muted:#666}
    body{font-family:Poppins,system-ui,-apple-system,Segoe UI,Roboto,Arial;color:var(--dark);margin:0;background:#fff}
    header{background:linear-gradient(0deg,rgba(200,16,46,0.08),rgba(200,16,46,0.02)),#fff;border-bottom:4px solid var(--red);padding:18px}
    .container{max-width:1100px;margin:0 auto;padding:18px}
    .brand{display:flex;align-items:center;gap:14px}
    .logo{width:68px;height:68px;border-radius:10px;background:var(--red);display:flex;align-items:center;justify-content:center;color:var(--white);font-weight:700;font-size:20px}
    nav{margin-left:auto}
    nav a{margin-left:12px;text-decoration:none;color:var(--dark);font-weight:600}
    .hero{display:grid;grid-template-columns:1fr 380px;gap:20px;align-items:center;padding:28px 0}
    .hero h1{font-size:28px;margin:0;color:var(--red)}
    .countdown{background:#fff;border:2px dashed var(--red);padding:12px;border-radius:10px;text-align:center}
    .btn{display:inline-block;background:var(--red);color:var(--white);padding:10px 14px;border-radius:8px;text-decoration:none;font-weight:700}
    section{padding:22px 0;border-top:1px solid #f2f2f2}
    .grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
    .card{background:#fff;padding:12px;border-radius:10px;box-shadow:0 6px 14px rgba(0,0,0,0.04)}
    table{width:100%;border-collapse:collapse}
    th,td{padding:8px;border-bottom:1px solid #eee;text-align:left}
    th{background:#fff;font-weight:700}
    .score{font-weight:800;color:var(--red)}
    .standings table th, .standings table td{text-align:center}
    footer{padding:18px;text-align:center;color:var(--muted)}
    @media (max-width:900px){.hero{grid-template-columns:1fr;}.grid-3{grid-template-columns:1fr}}
  </style>
</head>
<body>
  <header>
    <div class="container" style="display:flex;align-items:center">
      <div class="brand">
        <div class="logo">OP</div>
        <div>
          <div style="font-size:14px;color:var(--muted)">Tournoi</div>
          <div style="font-weight:700">Tournoi Pascal Acard 2026</div>
          <div style="font-size:13px;color:var(--muted)">Olympique Pavillais — 14 mai 2026</div>
        </div>
      </div>
      <nav>
        <a href="#home">Accueil</a>
        <a href="#results">Résultats</a>
        <a href="#teams">Équipes</a>
        <a href="#info">Infos</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <section id="home" class="hero">
      <div>
        <h1>Tournoi Pascal Acard — 14 mai 2026</h1>
        <p style="margin-top:8px;color:var(--muted)">Stade Lucien Lecuyer - Pavilly, 76570</p>
        <div style="margin-top:14px;display:flex;gap:12px;align-items:center">
          <div class="countdown" id="countdown">Chargement du compte à rebours...</div>
          <a class="btn" href="#results">Voir les résultats</a>
        </div>
        <p style="margin-top:16px;color:var(--muted)">Contact : <a href="mailto:500223@lfnfoot.com">500223@lfnfoot.com</a> · 06 07 84 92 78 (Grégory Meunier)</p>
      </div>
      <div>
        <div class="card">
          <h3 style="margin:6px 0">Infos rapides</h3>
          <ul style="padding-left:18px;margin:8px 0;color:var(--muted)">
            <li>Début : 09:00</li>
            <li>Format : poules + phases finales</li>
            <li>Restauration sur place</li>
          </ul>
        </div>
        <div class="card" style="margin-top:12px">
          <h4 style="margin:6px 0">Lieu</h4>
          <p style="margin:6px 0;color:var(--muted)">Stade Lucien Lecuyer - Pavilly, 76570</p>
          <a class="btn" href="https://www.google.com/maps/search/?api=1&query=Stade+Lucien+Lecuyer+Pavilly" target="_blank">Voir sur Google Maps</a>
        </div>
      </div>
    </section>

    <section id="results">
      <h2>Résultats & Classements</h2>
      <div class="grid-3" style="margin-top:12px">
        <div class="card" style="grid-column:span 2">
          <h3>Matchs</h3>
          <div id="matchesTable">Chargement des matchs…</div>
        </div>
        <div class="card standings">
          <h3>Classement général</h3>
          <div id="standings">Chargement du classement…</div>
        </div>
      </div>
    </section>

    <section id="teams">
      <h2>Équipes & Planning</h2>
      <div style="display:flex;gap:12px;flex-wrap:wrap;margin-top:12px">
        <div style="flex:1;min-width:260px" class="card">
          <h3>Équipes</h3>
          <div id="teamsList">Chargement des équipes…</div>
        </div>
        <div style="flex:1;min-width:300px" class="card">
          <h3>Planning</h3>
          <div id="upcoming">Chargement du planning…</div>
        </div>
      </div>
    </section>

    <section id="info">
      <h2>Infos pratiques</h2>
      <div class="card" style="margin-top:12px">
        <p><strong>Adresse :</strong> Stade Lucien Lecuyer - Pavilly, 76570</p>
        <p><strong>Contact :</strong> <a href="mailto:500223@lfnfoot.com">500223@lfnfoot.com</a> · 06 07 84 92 78 (Grégory Meunier)</p>
        <p><strong>Restauration :</strong> Buvette et food-trucks (sur place)</p>
        <p><strong>Parking :</strong> Parkings du stade et zones alentours</p>
      </div>
    </section>

  </main>

  <footer>
    <div class="container">© Olympique Pavillais — Tournoi Pascal Acard 2026</div>
  </footer>

  <script>
    const SHEET_MATCHES_CSV = https://docs.google.com/spreadsheets/d/e/2PACX-1vS8f5uWN5TxCSKIS2-2EQWCk6-7780rJae8bPJxsDot1Ny-IqPp4WfYp_cyEzZJU89494I-BzPe5UXD/pub?gid=0&single=true&output=csv;
    const SHEET_TEAMS_CSV = https://docs.google.com/spreadsheets/d/e/2PACX-1vS8f5uWN5TxCSKIS2-2EQWCk6-7780rJae8bPJxsDot1Ny-IqPp4WfYp_cyEzZJU89494I-BzPe5UXD/pub?gid=386755218&single=true&output=csv;

    function csvToObjects(csvText){const lines=csvText.trim().split('\n').map(l=>l.trim());const headers=lines.shift().split(',').map(h=>h.trim());return lines.filter(l=>l).map(line=>{const cols=line.split(',');const obj={};headers.forEach((h,i)=>obj[h]=(cols[i]||"").trim());return obj;});}
    async function fetchCSV(url){const res=await fetch(url);const txt=await res.text();return csvToObjects(txt);}
    function compute
