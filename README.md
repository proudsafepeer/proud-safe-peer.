<!DOCTYPE html>
<html lang="nl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Peer Bekent Kleur - Proud & Safe Peer</title>
    <style>
        :root {
            --bg: #f8f9fa; --card: #ffffff; --text: #2d3436; --primary: #3498db; --secondary: #2ecc71; --header: #2c3e50; --accent: #e67e22; --pride: #8e44ad;
        }
        .dark-mode {
            --bg: #121212; --card: #1e1e1e; --text: #dfe6e9; --header: #000;
        }
        body { font-family: 'Segoe UI', sans-serif; margin: 0; background: var(--bg); color: var(--text); transition: 0.3s; line-height: 1.6; }
        header { background: var(--header); color: white; padding: 50px 20px; text-align: center; border-bottom: 8px solid var(--pride); position: relative; }
        .container { max-width: 500px; margin: -40px auto 30px; padding: 15px; }
        
        .logo-container { width: 110px; height: 110px; margin: 0 auto 15px; background: white; border-radius: 50%; padding: 5px; border: 4px solid white; box-shadow: 0 4px 10px rgba(0,0,0,0.2); overflow: hidden; display: flex; align-items: center; justify-content: center; }
        .logo-container img { width: 100%; height: auto; }

        .card { background: var(--card); padding: 25px; border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.1); margin-bottom: 25px; border-left: 5px solid var(--primary); }
        .card-pride { border-left-color: var(--pride); background: linear-gradient(135deg, var(--card) 0%, #fdfaff 100%); }
        
        h1 { margin: 0; font-size: 1.5rem; letter-spacing: 1px; text-transform: uppercase; }
        .slogan { font-style: italic; font-size: 0.85rem; opacity: 0.9; margin-top: 8px; display: block; }
        
        .btn { display: block; padding: 16px; text-align: center; text-decoration: none; border-radius: 12px; font-weight: bold; margin: 10px 0; color: white; transition: 0.3s; border: none; cursor: pointer; }
        .btn-pride { background: var(--pride); }
        .btn-blue { background: var(--primary); }
        .btn-green { background: var(--secondary); }
        .btn-orange { background: var(--accent); }

        .dark-toggle { position: absolute; top: 15px; right: 15px; background: rgba(255,255,255,0.2); border: none; color: white; padding: 6px 12px; border-radius: 20px; cursor: pointer; font-size: 0.7rem; }
        .contact-box { background: #f0f2f5; padding: 15px; border-radius: 12px; font-size: 0.85rem; margin-top: 15px; color: #333; text-align: left; }
        .dark-mode .contact-box { background: #333; color: #eee; }
    </style>
</head>
<body>

<header>
    <button class="dark-toggle" onclick="toggleDark()">🌓 Modus</button>
    <div class="logo-container">
        <img src="https://i.ibb.co/7dhjZFC7/logo.png" alt="Proud & Safe Peer Logo" onerror="this.src='https://via.placeholder.com/110?text=PSP'">
    </div>
    <h1>Peer Bekent Kleur</h1>
    <span class="slogan">"Zichtbaarheid redt levens. Jouw steun maakt het verschil."</span>
</header>

<div class="container">

    <div class="card card-pride">
        <h2>Limburg Pride Hasselt</h2>
        <p>Schrijf je in om als één sterke groep uit Peer mee te wandelen in Hasselt!</p>
        <a href="https://docs.google.com/forms/d/1BuP6cGaiezVtX88oLx3AmJrxzkjXsMu9yJqoYfkzOPM/viewform" class="btn btn-pride">🌈 Inschrijven Pride Hasselt</a>
    </div>

    <div class="card">
        <h2>Onze Missie</h2>
        <p>Wij maken Peer veilig en inclusief door zichtbaarheid in elke straat en acceptatie in elke vereniging.</p>
    </div>

    <div class="card" style="border-left-color: var(--secondary);">
        <h2>Toolkit voor Verenigingen</h2>
        <p>Maak jouw club gastvrij: gebruik 'X' bij inschrijvingen, genderneutrale taal en onze welkomststicker.</p>
        <a href="mailto:lhbtiqsafespace@gmail.com?subject=Toolkit Aanvraag" class="btn btn-green">Vraag Toolkit aan</a>
    </div>

    <div class="card">
        <h2>Hulp & Contact</h2>
        <p>Wij zijn jouw <strong>veilige tussenstop</strong>. Begeleiding naar instanties of een luisterend oor.</p>
        <div class="contact-box">
            📧 lhbtiqsafespace@gmail.com<br>
            📍 Peer, Limburg<br>
            📞 TIP: 0800 990 33 | Lumi: 0800 99 530
        </div>
        <a href="mailto:lhbtiqsafespace@gmail.com" class="btn btn-blue">Stuur een bericht</a>
    </div>

    <div style="text-align: center; margin-top: 20px;">
        <a href="https://steunactie.be/nl/-63465" class="btn btn-orange">❤️ Steun onze werking</a>
    </div>

</div>

<footer style="text-align: center; padding: 20px; font-size: 0.8rem; color: #888;">
    &copy; 2026 Proud & Safe Peer | Jess Heijlen
</footer>

<script>
    function toggleDark() {
        document.body.classList.toggle('dark-mode');
    }
</script>

</body>
</html>
    <div class="card" style="border-left-color: var(--pride);">
        <h2>Beleid & Samenwerking</h2>
        <p>Wij werken aan een structureel veilig Peer. Download hier onze officiële visieteksten en samenwerkingsvoorstellen.</p>
        
        <a href="LINK_NAAR_MASTERDOSSIER_PDF" target="_blank" class="btn btn-pride" style="margin-bottom: 8px;">
            📄 Masterdossier: Een Stad voor Iedereen
        </a>
        <small style="display: block; margin-bottom: 15px; font-size: 0.8rem; color: #666;">
            <i>Ons strategisch plan voor een inclusief en veilig Peer (2026).</i>
        </small>

        <a href="LINK_NAAR_PARTNERDOSSIER_PDF" target="_blank" class="btn btn-green" style="margin-bottom: 8px;">
            🤝 Partnerdossier: Samen Sterk
        </a>
        <small style="display: block; margin-bottom: 15px; font-size: 0.8rem; color: #666;">
            <i>Voor verenigingen die werk willen maken van gastvrijheid.</i>
        </small>

        <a href="LINK_NAAR_MANIFEST_PDF" target="_blank" class="btn btn-orange" style="margin-bottom: 8px;">
            📢 Manifest: Het Recht op Bestaan
        </a>
        <small style="display: block; font-size: 0.8rem; color: #666;">
            <i>Onze directe aanklacht en strijd voor veiligheid en rechtvaardigheid.</i>
        </small>
    </div>
    <div class="card card-pride">
        <h2 style="color: var(--pride);">🏛️ Beleid & Politieke Impact</h2>
        <p>Proud & Safe Peer is een erkende stem in het debat over veiligheid. Wij brengen de realiteit van de straat naar het parlement.</p>
        
        <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 20px;">
            <a href="LINK_NAAR_515_1_PDF" target="_blank" class="btn btn-pride" style="font-size: 0.8rem; padding: 10px;">Verslag Vl. Parlement</a>
            <a href="LINK_NAAR_MANIFEST_PDF" target="_blank" class="btn btn-orange" style="font-size: 0.8rem; padding: 10px;">Het Manifest</a>
        </div>

        <hr style="border: 0; border-top: 1px solid #eee; margin: 20px 0;">

        <h3>🤝 Voor Verenigingen: De Zelfscan</h3>
        <p>Is jouw club echt toegankelijk voor iedereen? Doe de korte check:</p>
        
        <div style="text-align: left; background: rgba(0,0,0,0.03); padding: 15px; border-radius: 10px; font-size: 0.9rem; margin-bottom: 15px;">
            <label style="display: block; margin-bottom: 8px;">✅ <strong>Zichtbaarheid:</strong> Is onze communicatie uitnodigend voor iedereen?</label>
            <label style="display: block; margin-bottom: 8px;">✅ <strong>Veiligheid:</strong> Is er een aanspreekpunt bij pesterijen?</label>
            <label style="display: block; margin-bottom: 8px;">✅ <strong>Taal:</strong> Gebruiken we inclusieve formulieren (bijv. X bij geslacht)?</label>
        </div>
        
        <p><em>Meer weten? Download de volledige dossiers:</em></p>
        
        <a href="LINK_NAAR_MASTERDOSSIER_PDF" class="btn btn-blue">📄 Masterdossier: Stad voor Iedereen</a>
        <a href="LINK_NAAR_PARTNERDOSSIER_PDF" class="btn btn-green">🤝 Partnerdossier & Toolkit</a>
        <a href="LINK_NAAR_POSTER_PDF" class="btn btn-blue" style="background-color: #5d6d7e;">🖼️ Download Campagneposter</a>
    </div>
