# odeonmorges.github.io
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cinéma Odéon — Morges</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Mono:wght@300;400&family=Outfit:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --cream: #F5F0E8;
    --dark: #0E0C0A;
    --gold: #C9A84C;
    --gold-light: #E8D5A3;
    --red-curtain: #8B1A1A;
    --text-muted: #8A7E6E;
    --border: rgba(201,168,76,0.25);
  }

  html { scroll-behavior: smooth; }

  body {
    background: var(--dark);
    color: var(--cream);
    font-family: 'Outfit', sans-serif;
    font-weight: 300;
    overflow-x: hidden;
  }

  /* ─── GRAIN OVERLAY ─── */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
    opacity: 0.35;
    pointer-events: none;
    z-index: 999;
  }

  /* ─── NAV ─── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 1.5rem 3rem;
    background: linear-gradient(to bottom, rgba(14,12,10,0.95), transparent);
  }

  .nav-logo {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.5rem;
    font-weight: 300;
    letter-spacing: 0.15em;
    color: var(--gold);
    text-decoration: none;
  }

  .nav-logo span { font-style: italic; color: var(--cream); }

  nav ul {
    list-style: none;
    display: flex;
    gap: 2.5rem;
  }

  nav ul a {
    font-family: 'DM Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--cream);
    text-decoration: none;
    opacity: 0.7;
    transition: opacity 0.2s, color 0.2s;
  }

  nav ul a:hover { opacity: 1; color: var(--gold); }

  .nav-ticket {
    font-family: 'DM Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--dark);
    background: var(--gold);
    padding: 0.55rem 1.2rem;
    text-decoration: none;
    transition: background 0.2s;
  }

  .nav-ticket:hover { background: var(--gold-light); }

  /* ─── HERO ─── */
  .hero {
    min-height: 100vh;
    display: grid;
    place-items: center;
    text-align: center;
    position: relative;
    padding: 8rem 2rem 4rem;
    overflow: hidden;
  }

  .hero-bg {
    position: absolute;
    inset: 0;
    background:
      radial-gradient(ellipse 80% 60% at 50% 40%, rgba(139,26,26,0.12), transparent),
      radial-gradient(ellipse 60% 80% at 20% 80%, rgba(201,168,76,0.06), transparent),
      var(--dark);
  }

  .hero-filmstrip {
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 6px;
    background: repeating-linear-gradient(to right,
      var(--gold) 0, var(--gold) 14px,
      transparent 14px, transparent 20px
    );
    opacity: 0.4;
  }

  .hero-filmstrip-bottom {
    top: auto;
    bottom: 0;
  }

  .hero-content { position: relative; max-width: 800px; }

  .hero-eyebrow {
    font-family: 'DM Mono', monospace;
    font-size: 0.68rem;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 2rem;
    opacity: 0.9;
  }

  .hero-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(4rem, 10vw, 8rem);
    font-weight: 300;
    line-height: 0.95;
    letter-spacing: -0.01em;
    margin-bottom: 1.5rem;
  }

  .hero-title em {
    font-style: italic;
    color: var(--gold);
  }

  .hero-sub {
    font-size: 1rem;
    color: var(--text-muted);
    letter-spacing: 0.05em;
    margin-bottom: 3rem;
    font-weight: 300;
  }

  .hero-cta-group {
    display: flex;
    gap: 1rem;
    justify-content: center;
    flex-wrap: wrap;
  }

  .btn-primary {
    display: inline-block;
    font-family: 'DM Mono', monospace;
    font-size: 0.72rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    background: var(--gold);
    color: var(--dark);
    padding: 1rem 2.5rem;
    text-decoration: none;
    font-weight: 400;
    transition: all 0.2s;
    position: relative;
  }

  .btn-primary:hover { background: var(--gold-light); transform: translateY(-1px); }

  .btn-secondary {
    display: inline-block;
    font-family: 'DM Mono', monospace;
    font-size: 0.72rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    border: 1px solid rgba(201,168,76,0.4);
    color: var(--gold);
    padding: 1rem 2.5rem;
    text-decoration: none;
    font-weight: 400;
    transition: all 0.2s;
  }

  .btn-secondary:hover { border-color: var(--gold); background: rgba(201,168,76,0.05); }

  .hero-scroll {
    position: absolute;
    bottom: 2.5rem;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
  }

  .scroll-line {
    width: 1px;
    height: 50px;
    background: linear-gradient(to bottom, transparent, var(--gold));
    animation: scrollPulse 2s ease-in-out infinite;
  }

  @keyframes scrollPulse {
    0%, 100% { opacity: 0.3; }
    50% { opacity: 1; }
  }

  /* ─── AFFICHE SECTION ─── */
  .section { padding: 6rem 3rem; max-width: 1200px; margin: 0 auto; }

  .section-label {
    font-family: 'DM Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: var(--gold);
    opacity: 0.8;
    margin-bottom: 0.75rem;
  }

  .section-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2.2rem, 5vw, 3.5rem);
    font-weight: 300;
    line-height: 1.1;
    margin-bottom: 3rem;
  }

  /* AFFICHE WIDGET */
  .affiche-container {
    display: grid;
    grid-template-columns: 1fr 1.8fr;
    gap: 4rem;
    align-items: start;
  }

  .affiche-frame {
    position: relative;
    aspect-ratio: 2/3;
    background: #1a1614;
    border: 1px solid var(--border);
    overflow: hidden;
    cursor: pointer;
    transition: border-color 0.3s;
  }

  .affiche-frame:hover { border-color: var(--gold); }

  .affiche-frame img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    transition: opacity 0.5s;
  }

  .affiche-overlay {
    position: absolute;
    inset: 0;
    background: rgba(14,12,10,0.7);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    opacity: 0;
    transition: opacity 0.3s;
    gap: 0.75rem;
  }

  .affiche-frame:hover .affiche-overlay { opacity: 1; }

  .affiche-overlay-icon {
    width: 48px;
    height: 48px;
    border: 1px solid var(--gold);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .affiche-overlay-icon svg { width: 20px; height: 20px; fill: var(--gold); }

  .affiche-overlay-text {
    font-family: 'DM Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
  }

  .affiche-frame-label {
    position: absolute;
    bottom: 0; left: 0; right: 0;
    padding: 1rem;
    background: linear-gradient(transparent, rgba(14,12,10,0.9));
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.1rem;
    font-style: italic;
    color: var(--cream);
    text-align: center;
  }

  .affiche-controls {
    display: flex;
    flex-direction: column;
    gap: 2rem;
  }

  .affiche-info h3 {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.8rem;
    font-weight: 300;
    margin-bottom: 0.5rem;
  }

  .affiche-info p {
    color: var(--text-muted);
    font-size: 0.9rem;
    line-height: 1.7;
  }

  .affiche-upload-zone {
    border: 1px dashed rgba(201,168,76,0.35);
    padding: 2.5rem;
    text-align: center;
    cursor: pointer;
    transition: all 0.3s;
    position: relative;
  }

  .affiche-upload-zone:hover {
    border-color: var(--gold);
    background: rgba(201,168,76,0.03);
  }

  .affiche-upload-zone input[type=file] {
    position: absolute;
    inset: 0;
    opacity: 0;
    cursor: pointer;
    width: 100%;
    height: 100%;
  }

  .upload-icon {
    width: 40px;
    height: 40px;
    margin: 0 auto 1rem;
    border: 1px solid var(--border);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .upload-icon svg { width: 18px; height: 18px; stroke: var(--gold); fill: none; }

  .upload-label {
    font-family: 'DM Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 0.4rem;
  }

  .upload-sub {
    font-size: 0.8rem;
    color: var(--text-muted);
  }

  .affiche-thumbs {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 0.5rem;
  }

  .thumb {
    aspect-ratio: 2/3;
    background: #1a1614;
    border: 1px solid var(--border);
    overflow: hidden;
    cursor: pointer;
    transition: border-color 0.2s;
  }

  .thumb.active { border-color: var(--gold); }
  .thumb:hover { border-color: rgba(201,168,76,0.6); }

  .thumb img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }

  .thumb-placeholder {
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .thumb-placeholder svg { width: 16px; height: 16px; stroke: var(--border); fill: none; }

  /* ─── DIVIDER ─── */
  .divider {
    width: 100%;
    height: 1px;
    background: var(--border);
    margin: 0 3rem;
    max-width: calc(100% - 6rem);
  }

  /* ─── INFO SECTION ─── */
  .info-grid {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 2px;
    border: 1px solid var(--border);
  }

  .info-cell {
    padding: 2.5rem;
    border-right: 1px solid var(--border);
  }

  .info-cell:last-child { border-right: none; }

  .info-cell-label {
    font-family: 'DM Mono', monospace;
    font-size: 0.6rem;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--gold);
    opacity: 0.7;
    margin-bottom: 0.75rem;
  }

  .info-cell-value {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.3rem;
    font-weight: 300;
    line-height: 1.4;
  }

  .info-cell-value a {
    color: var(--cream);
    text-decoration: none;
    border-bottom: 1px solid var(--border);
    transition: border-color 0.2s;
  }

  .info-cell-value a:hover { border-color: var(--gold); color: var(--gold); }

  /* ─── REVIEWS ─── */
  .reviews-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
  }

  .review-card {
    border: 1px solid var(--border);
    padding: 2rem;
    position: relative;
    transition: border-color 0.3s;
  }

  .review-card:hover { border-color: rgba(201,168,76,0.5); }

  .review-card::before {
    content: '"';
    font-family: 'Cormorant Garamond', serif;
    font-size: 5rem;
    line-height: 1;
    color: var(--gold);
    opacity: 0.2;
    position: absolute;
    top: 0.5rem;
    left: 1.5rem;
  }

  .review-stars {
    display: flex;
    gap: 3px;
    margin-bottom: 1rem;
  }

  .star {
    width: 12px;
    height: 12px;
    background: var(--gold);
    clip-path: polygon(50% 0%, 61% 35%, 98% 35%, 68% 57%, 79% 91%, 50% 70%, 21% 91%, 32% 57%, 2% 35%, 39% 35%);
  }

  .star.half { opacity: 0.4; }

  .review-text {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.05rem;
    font-style: italic;
    line-height: 1.7;
    color: var(--cream);
    margin-bottom: 1.5rem;
    opacity: 0.9;
  }

  .review-author {
    font-family: 'DM Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--text-muted);
  }

  .review-platform {
    display: inline-block;
    margin-top: 0.4rem;
    font-size: 0.6rem;
    color: var(--gold);
    opacity: 0.7;
    letter-spacing: 0.1em;
  }

  /* ─── BILLETERIE CTA ─── */
  .ticket-section {
    background: linear-gradient(135deg, rgba(139,26,26,0.15), rgba(201,168,76,0.08));
    border: 1px solid var(--border);
    padding: 5rem 4rem;
    text-align: center;
    position: relative;
    overflow: hidden;
    margin: 4rem 0;
  }

  .ticket-section::before, .ticket-section::after {
    content: '';
    position: absolute;
    width: 200px;
    height: 200px;
    border: 1px solid rgba(201,168,76,0.1);
    border-radius: 50%;
  }

  .ticket-section::before { top: -80px; left: -80px; }
  .ticket-section::after { bottom: -80px; right: -80px; }

  .ticket-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2rem, 5vw, 3.5rem);
    font-weight: 300;
    margin-bottom: 1rem;
  }

  .ticket-title em { font-style: italic; color: var(--gold); }

  .ticket-sub {
    color: var(--text-muted);
    margin-bottom: 2.5rem;
    font-size: 0.95rem;
  }

  /* ─── FOOTER ─── */
  footer {
    border-top: 1px solid var(--border);
    padding: 3rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 1rem;
  }

  .footer-logo {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.2rem;
    font-weight: 300;
    color: var(--gold);
    letter-spacing: 0.1em;
  }

  .footer-info {
    font-family: 'DM Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.1em;
    color: var(--text-muted);
    text-align: center;
    line-height: 2;
  }

  .footer-links {
    display: flex;
    gap: 1.5rem;
  }

  .footer-links a {
    font-family: 'DM Mono', monospace;
    font-size: 0.62rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--text-muted);
    text-decoration: none;
    transition: color 0.2s;
  }

  .footer-links a:hover { color: var(--gold); }

  /* ─── ANIMATIONS ─── */
  .fade-in {
    opacity: 0;
    transform: translateY(20px);
    animation: fadeIn 0.8s forwards;
  }

  @keyframes fadeIn {
    to { opacity: 1; transform: translateY(0); }
  }

  .fade-in:nth-child(1) { animation-delay: 0.1s; }
  .fade-in:nth-child(2) { animation-delay: 0.25s; }
  .fade-in:nth-child(3) { animation-delay: 0.4s; }
  .fade-in:nth-child(4) { animation-delay: 0.55s; }

  /* ─── RESPONSIVE ─── */
  @media (max-width: 900px) {
    nav { padding: 1.2rem 1.5rem; }
    nav ul { display: none; }
    .section { padding: 4rem 1.5rem; }
    .affiche-container { grid-template-columns: 1fr; }
    .affiche-frame { max-width: 280px; }
    .reviews-grid { grid-template-columns: 1fr; }
    .info-grid { grid-template-columns: 1fr; }
    .info-cell { border-right: none; border-bottom: 1px solid var(--border); }
    .ticket-section { padding: 3rem 1.5rem; }
    footer { flex-direction: column; text-align: center; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a href="#" class="nav-logo">Odéon<span> Morges</span></a>
  <ul>
    <li><a href="#programme">Programme</a></li>
    <li><a href="#affiche">Affiche</a></li>
    <li><a href="#avis">Avis</a></li>
    <li><a href="#infos">Infos</a></li>
  </ul>
  <a href="https://www.advance-ticket.ch/omniticket/cinemaodeon" target="_blank" class="nav-ticket">Billeterie →</a>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-bg"></div>
  <div class="hero-filmstrip"></div>
  <div class="hero-filmstrip hero-filmstrip-bottom"></div>

  <div class="hero-content">
    <p class="hero-eyebrow fade-in">Place Dufour 4, Morges — depuis 1940</p>
    <h1 class="hero-title fade-in">Cinéma<br><em>Odéon</em></h1>
    <p class="hero-sub fade-in">Deux salles. Un seul amour du cinéma.</p>
    <div class="hero-cta-group fade-in">
      <a href="https://www.advance-ticket.ch/omniticket/cinemaodeon" target="_blank" class="btn-primary">Réserver mes places</a>
      <a href="#programme" class="btn-secondary">Voir le programme</a>
    </div>
  </div>

  <div class="hero-scroll">
    <div class="scroll-line"></div>
  </div>
</section>

<!-- INFO GRID -->
<div style="padding: 0 3rem;" id="infos">
  <div class="info-grid">
    <div class="info-cell">
      <p class="info-cell-label">Adresse</p>
      <p class="info-cell-value">Place Charles-Dufour 4<br>1110 Morges</p>
    </div>
    <div class="info-cell">
      <p class="info-cell-label">Contact</p>
      <p class="info-cell-value">
        <a href="tel:+41218024701">021 802 47 01</a><br>
        <a href="mailto:info@cinemaodeon.ch">info@cinemaodeon.ch</a>
      </p>
    </div>
    <div class="info-cell">
      <p class="info-cell-label">Salles</p>
      <p class="info-cell-value">Salle 1 — 172 places<br>Salle 2 — 90 places</p>
    </div>
  </div>
</div>

<!-- AFFICHE SECTION -->
<section class="section" id="affiche">
  <p class="section-label">Vitrine d'affichage</p>
  <h2 class="section-title">L'affiche<br><em style="font-style:italic; font-family:'Cormorant Garamond',serif;">à la devanture</em></h2>

  <div class="affiche-container">
    <!-- Affiche frame -->
    <div>
      <div class="affiche-frame" id="afficheFrame">
        <img id="afficheImg" src="" alt="Affiche du film" style="display:none;" />
        <div id="afichePlaceholder" style="width:100%;height:100%;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:1rem;background:#100e0c;">
          <svg width="48" height="48" viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg">
            <rect x="4" y="4" width="40" height="40" rx="2" stroke="rgba(201,168,76,0.3)" stroke-width="1"/>
            <path d="M4 16h4M4 24h4M4 32h4M40 16h4M40 24h4M40 32h4" stroke="rgba(201,168,76,0.3)" stroke-width="1"/>
            <circle cx="24" cy="22" r="5" stroke="rgba(201,168,76,0.4)" stroke-width="1"/>
            <path d="M16 36c0-4.4 3.6-8 8-8s8 3.6 8 8" stroke="rgba(201,168,76,0.4)" stroke-width="1"/>
          </svg>
          <span style="font-family:'DM Mono',monospace;font-size:0.62rem;letter-spacing:0.2em;text-transform:uppercase;color:rgba(201,168,76,0.4);">Aucune affiche</span>
        </div>
        <div class="affiche-overlay">
          <div class="affiche-overlay-icon">
            <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="M12 5v14M5 12h14"/></svg>
          </div>
          <span class="affiche-overlay-text">Changer l'affiche</span>
        </div>
        <div class="affiche-frame-label" id="afficheTitle" style="display:none;"></div>
      </div>
    </div>

    <!-- Controls -->
    <div class="affiche-controls">
      <div class="affiche-info">
        <h3 id="currentFilmTitle" style="font-family:'Cormorant Garamond',serif;">Gérez votre vitrine</h3>
        <p id="currentFilmDesc" style="color:var(--text-muted);font-size:0.9rem;line-height:1.7;margin-top:0.5rem;">
          Chargez une affiche de film pour mettre à jour l'affichage de votre devanture.
          Glissez-déposez une image ou cliquez sur la zone ci-dessous.
        </p>
      </div>

      <!-- Upload zone -->
      <div class="affiche-upload-zone" id="uploadZone">
        <input type="file" accept="image/*" id="fileInput" />
        <div class="upload-icon">
          <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" stroke-width="1.5">
            <path d="M4 16v2a2 2 0 002 2h12a2 2 0 002-2v-2M12 12V4M8 8l4-4 4 4" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </div>
        <p class="upload-label">Importer une affiche</p>
        <p class="upload-sub">JPG, PNG ou WEBP — glisser-déposer ou cliquer</p>
      </div>

      <!-- Film name input -->
      <div>
        <label style="font-family:'DM Mono',monospace;font-size:0.62rem;letter-spacing:0.2em;text-transform:uppercase;color:var(--gold);opacity:0.7;display:block;margin-bottom:0.6rem;">Titre du film</label>
        <input type="text" id="filmTitleInput" placeholder="Ex: Dune — Partie 2"
          style="width:100%;background:transparent;border:1px solid var(--border);color:var(--cream);padding:0.75rem 1rem;font-family:'Outfit',sans-serif;font-size:0.95rem;outline:none;transition:border-color 0.2s;"
          onfocus="this.style.borderColor='rgba(201,168,76,0.6)'"
          onblur="this.style.borderColor='var(--border)'" />
      </div>

      <button onclick="applyAffiche()"
        style="background:var(--gold);color:var(--dark);border:none;padding:0.9rem 2rem;font-family:'DM Mono',monospace;font-size:0.7rem;letter-spacing:0.2em;text-transform:uppercase;cursor:pointer;width:100%;transition:background 0.2s;"
        onmouseover="this.style.background='#E8D5A3'"
        onmouseout="this.style.background='var(--gold)'">
        Afficher en vitrine
      </button>

      <!-- Thumbnails -->
      <div>
        <p style="font-family:'DM Mono',monospace;font-size:0.6rem;letter-spacing:0.2em;text-transform:uppercase;color:var(--text-muted);margin-bottom:0.75rem;">Affiches récentes</p>
        <div class="affiche-thumbs" id="thumbsGrid">
          <div class="thumb" id="thumb0"><div class="thumb-placeholder"><svg viewBox="0 0 24 24" stroke-width="1"><rect x="3" y="3" width="18" height="18" rx="1"/><path d="M3 9h18M3 15h18M9 3v18M15 3v18"/></svg></div></div>
          <div class="thumb" id="thumb1"><div class="thumb-placeholder"><svg viewBox="0 0 24 24" stroke-width="1"><rect x="3" y="3" width="18" height="18" rx="1"/><path d="M3 9h18M3 15h18M9 3v18M15 3v18"/></svg></div></div>
          <div class="thumb" id="thumb2"><div class="thumb-placeholder"><svg viewBox="0 0 24 24" stroke-width="1"><rect x="3" y="3" width="18" height="18" rx="1"/><path d="M3 9h18M3 15h18M9 3v18M15 3v18"/></svg></div></div>
          <div class="thumb" id="thumb3"><div class="thumb-placeholder"><svg viewBox="0 0 24 24" stroke-width="1"><rect x="3" y="3" width="18" height="18" rx="1"/><path d="M3 9h18M3 15h18M9 3v18M15 3v18"/></svg></div></div>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- BILLETERIE CTA -->
<section class="section">
  <div class="ticket-section" id="programme">
    <p class="section-label" style="margin-bottom:1rem;">Réservation en ligne</p>
    <h2 class="ticket-title">Réservez vos places<br>en toute <em>simplicité</em></h2>
    <p class="ticket-sub">Choisissez votre séance, votre salle, et payez en ligne.<br>Vos billets sont disponibles immédiatement.</p>
    <a href="https://www.advance-ticket.ch/omniticket/cinemaodeon" target="_blank" class="btn-primary" style="font-size:0.8rem;padding:1.1rem 3rem;display:inline-block;">
      Accéder à la billetterie →
    </a>
    <p style="margin-top:1.5rem;font-family:'DM Mono',monospace;font-size:0.62rem;letter-spacing:0.15em;color:var(--text-muted);">Paiement sécurisé — Bons cinéma acceptés</p>
  </div>
</section>

<!-- REVIEWS -->
<section class="section" id="avis">
  <p class="section-label">Ce que disent nos spectateurs</p>
  <h2 class="section-title">Avis <em style="font-family:'Cormorant Garamond',serif;font-style:italic;">Google</em></h2>

  <div class="reviews-grid">
    <div class="review-card">
      <div class="review-stars">
        <div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div>
      </div>
      <p class="review-text">Tellement précieux d'avoir notre petit cinéma à Morges et de ne pas devoir aller dans un de ces grands complexes à Lausanne ou Genève. Merci au personnel qui travaille dur pour que ce lieu persiste.</p>
      <p class="review-author">Spectatrice fidèle</p>
      <span class="review-platform">Google · 2021</span>
    </div>

    <div class="review-card">
      <div class="review-stars">
        <div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div>
      </div>
      <p class="review-text">Cinéma sympathique, prix raisonnable, personnel agréable. Programme intéressant avec une belle sélection de films d'auteur et de productions hollywoodiennes.</p>
      <p class="review-author">Spectateur</p>
      <span class="review-platform">Google · 2018</span>
    </div>

    <div class="review-card">
      <div class="review-stars">
        <div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div>
      </div>
      <p class="review-text">Un cinéma de quartier comme on les aime — chaleureux, bien entretenu, avec des fauteuils portant les noms de grands acteurs. L'ambiance est unique et le son excellent.</p>
      <p class="review-author">Cinéphile morgien</p>
      <span class="review-platform">Google · 2023</span>
    </div>

    <div class="review-card">
      <div class="review-stars">
        <div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div>
      </div>
      <p class="review-text">Nous revenons régulièrement depuis des années. La salle 2 est parfaite pour les films d'art et d'essai. Un vrai bijou culturel pour la région morgienne.</p>
      <p class="review-author">Habitué</p>
      <span class="review-platform">Google · 2022</span>
    </div>

    <div class="review-card">
      <div class="review-stars">
        <div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div><div class="star half"></div>
      </div>
      <p class="review-text">Rénové en 2010 et ça se voit — les sièges sont confortables, l'image est nette en numérique, et la 3D fonctionne très bien. Personnel accueillant et passionné.</p>
      <p class="review-author">Visiteur de passage</p>
      <span class="review-platform">Google · 2023</span>
    </div>

    <div class="review-card">
      <div class="review-stars">
        <div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div>
      </div>
      <p class="review-text">Le Morges Open Air au Château est une initiative magnifique ! Voir un film sous les étoiles dans ce cadre historique, c'est une expérience inoubliable. Bravo à l'Odéon.</p>
      <p class="review-author">Festivalier</p>
      <span class="review-platform">Google · 2024</span>
    </div>
  </div>

  <div style="text-align:center;margin-top:2.5rem;">
    <a href="https://www.google.com/maps/place/Cin%C3%A9ma+Od%C3%A9on/@46.5163,6.4980,17z" target="_blank" class="btn-secondary">Laisser un avis sur Google →</a>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">Cinéma Odéon</div>
  <div class="footer-info">
    Place Charles-Dufour 4 · 1110 Morges · Suisse<br>
    021 802 47 01 · info@cinemaodeon.ch
  </div>
  <div class="footer-links">
    <a href="https://www.advance-ticket.ch/omniticket/cinemaodeon" target="_blank">Billetterie</a>
    <a href="https://www.cinemaodeon.ch" target="_blank">Site officiel</a>
    <a href="https://www.facebook.com/cinema.odeon.morges" target="_blank">Facebook</a>
  </div>
</footer>

<script>
  let pendingImageSrc = null;
  const storedAffiches = [];

  const fileInput = document.getElementById('fileInput');
  const afficheImg = document.getElementById('afficheImg');
  const afichePlaceholder = document.getElementById('afichePlaceholder');
  const afficheTitle = document.getElementById('afficheTitle');
  const uploadZone = document.getElementById('uploadZone');

  fileInput.addEventListener('change', function(e) {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = function(ev) {
      pendingImageSrc = ev.target.result;
      afficheImg.src = pendingImageSrc;
      afficheImg.style.display = 'block';
      afichePlaceholder.style.display = 'none';
    };
    reader.readAsDataURL(file);
  });

  uploadZone.addEventListener('dragover', function(e) {
    e.preventDefault();
    uploadZone.style.borderColor = 'var(--gold)';
    uploadZone.style.background = 'rgba(201,168,76,0.05)';
  });

  uploadZone.addEventListener('dragleave', function() {
    uploadZone.style.borderColor = 'rgba(201,168,76,0.35)';
    uploadZone.style.background = 'transparent';
  });

  uploadZone.addEventListener('drop', function(e) {
    e.preventDefault();
    uploadZone.style.borderColor = 'rgba(201,168,76,0.35)';
    uploadZone.style.background = 'transparent';
    const file = e.dataTransfer.files[0];
    if (!file || !file.type.startsWith('image/')) return;
    const reader = new FileReader();
    reader.onload = function(ev) {
      pendingImageSrc = ev.target.result;
      afficheImg.src = pendingImageSrc;
      afficheImg.style.display = 'block';
      afichePlaceholder.style.display = 'none';
    };
    reader.readAsDataURL(file);
  });

  function applyAffiche() {
    const title = document.getElementById('filmTitleInput').value.trim();
    if (!pendingImageSrc) { alert('Veuillez d\'abord importer une affiche.'); return; }

    if (title) {
      afficheTitle.textContent = title;
      afficheTitle.style.display = 'block';
      document.getElementById('currentFilmTitle').textContent = title;
      document.getElementById('currentFilmDesc').textContent = 'Film actuellement affiché en vitrine. Importez une nouvelle image pour mettre à jour l\'affichage.';
    }

    storedAffiches.unshift({ src: pendingImageSrc, title: title || '' });
    if (storedAffiches.length > 4) storedAffiches.pop();
    updateThumbs();
  }

  function updateThumbs() {
    storedAffiches.forEach(function(item, idx) {
      const thumb = document.getElementById('thumb' + idx);
      if (!thumb) return;
      thumb.innerHTML = '<img src="' + item.src + '" alt="' + (item.title || 'Affiche') + '" />';
      thumb.classList.add('active');
      thumb.onclick = function() {
        afficheImg.src = item.src;
        afficheImg.style.display = 'block';
        afichePlaceholder.style.display = 'none';
        afficheTitle.textContent = item.title;
        afficheTitle.style.display = item.title ? 'block' : 'none';
        pendingImageSrc = item.src;
        document.getElementById('filmTitleInput').value = item.title;
        document.getElementById('currentFilmTitle').textContent = item.title || 'Affiche sélectionnée';
      };
    });
  }

  // Intersection observer for subtle reveals
  const observer = new IntersectionObserver(function(entries) {
    entries.forEach(function(entry) {
      if (entry.isIntersecting) {
        entry.target.style.opacity = '1';
        entry.target.style.transform = 'translateY(0)';
      }
    });
  }, { threshold: 0.1 });

  document.querySelectorAll('.review-card, .info-cell').forEach(function(el) {
    el.style.opacity = '0';
    el.style.transform = 'translateY(16px)';
    el.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
    observer.observe(el);
  });
</script>
</body>
</html>
