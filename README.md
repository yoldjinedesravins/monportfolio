<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mon Portfolio | Informatique & IA</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap');

:root {
  --bg: #080b1b;
  --panel: #11162d;
  --purple: #9b5cff;
  --cyan: #35d9ff;
  --pink: #ff55bd;
  --white: #f5f3ff;
  --muted: #a8abc5;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: 'Poppins', sans-serif;
  background: var(--bg);
  color: var(--white);
  overflow-x: hidden;
}

body::before {
  content: "";
  position: fixed;
  width: 500px;
  height: 500px;
  background: #712bff;
  filter: blur(180px);
  opacity: .17;
  top: -180px;
  left: -150px;
  z-index: -1;
}

body::after {
  content: "";
  position: fixed;
  width: 400px;
  height: 400px;
  background: #00d9ff;
  filter: blur(170px);
  opacity: .12;
  bottom: -150px;
  right: -100px;
  z-index: -1;
}

nav {
  position: fixed;
  top: 0;
  width: 100%;
  z-index: 100;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 8%;
  background: rgba(8,11,27,.88);
  backdrop-filter: blur(15px);
  border-bottom: 1px solid rgba(255,255,255,.07);
}

.logo {
  font-size: 23px;
  font-weight: 800;
  background: linear-gradient(90deg,var(--cyan),var(--purple),var(--pink));
  -webkit-background-clip: text;
  color: transparent;
}

nav ul {
  display: flex;
  gap: 28px;
  list-style: none;
}

nav a {
  color: var(--muted);
  text-decoration: none;
  font-size: 13px;
  transition: .3s;
}

nav a:hover {
  color: var(--cyan);
}

.menu-btn {
  display: none;
  background: none;
  border: 0;
  color: white;
  font-size: 25px;
  cursor: pointer;
}

section {
  padding: 110px 9%;
}

.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 50px;
  padding-top: 150px;
}

.hero-content {
  max-width: 650px;
}

.tag {
  display: inline-block;
  color: var(--cyan);
  background: rgba(53,217,255,.09);
  border: 1px solid rgba(53,217,255,.3);
  padding: 9px 18px;
  border-radius: 30px;
  font-size: 12px;
  margin-bottom: 25px;
}

.hero h1 {
  font-size: clamp(38px,6vw,68px);
  line-height: 1.15;
  margin-bottom: 20px;
}

.gradient {
  background: linear-gradient(90deg,var(--cyan),var(--purple),var(--pink));
  -webkit-background-clip: text;
  color: transparent;
}

.hero p {
  color: var(--muted);
  line-height: 1.9;
  max-width: 570px;
  font-size: 15px;
}

.buttons {
  display: flex;
  gap: 15px;
  margin-top: 30px;
  flex-wrap: wrap;
}

.btn {
  padding: 13px 23px;
  border-radius: 9px;
  text-decoration: none;
  font-weight: 600;
  font-size: 13px;
  transition: .3s;
  cursor: pointer;
  font-family: inherit;
}

.primary {
  color: #080b1b;
  background: linear-gradient(90deg,var(--cyan),var(--purple));
  border: none;
}

.secondary {
  color: white;
  border: 1px solid var(--purple);
  background: transparent;
}

.btn:hover {
  transform: translateY(-4px);
  box-shadow: 0 0 25px rgba(155,92,255,.25);
}

.profile {
  width: 300px;
  height: 300px;
  flex-shrink: 0;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 100px;
  background: linear-gradient(145deg,#1a2550,#21103d);
  border: 3px solid transparent;
  background-clip: padding-box;
  box-shadow: 0 0 50px rgba(155,92,255,.3);
  position: relative;
}

.profile::after {
  content: "";
  position: absolute;
  inset: -7px;
  border-radius: 50%;
  border: 2px solid var(--cyan);
  opacity: .6;
}

.section-title {
  text-align: center;
  margin-bottom: 55px;
}

.section-title span {
  color: var(--cyan);
  font-size: 12px;
  letter-spacing: 3px;
  text-transform: uppercase;
}

.section-title h2 {
  font-size: 35px;
  margin-top: 10px;
}

.section-title p {
  color: var(--muted);
  margin-top: 12px;
  font-size: 14px;
}

.about-box {
  background: linear-gradient(135deg,rgba(155,92,255,.10),rgba(53,217,255,.05));
  border: 1px solid rgba(155,92,255,.22);
  border-radius: 20px;
  padding: 35px;
  line-height: 2;
  color: var(--muted);
  max-width: 900px;
  margin: auto;
}

.about-box strong {
  color: white;
}

.grid {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 22px;
}

.card {
  padding: 28px;
  background: var(--panel);
  border: 1px solid rgba(255,255,255,.07);
  border-radius: 16px;
  transition: .35s;
}

.card:hover {
  transform: translateY(-8px);
  border-color: var(--purple);
  box-shadow: 0 12px 35px rgba(155,92,255,.13);
}

.card-icon {
  font-size: 32px;
  margin-bottom: 17px;
}

.card h3 {
  font-size: 17px;
  margin-bottom: 12px;
}

.card p {
  color: var(--muted);
  font-size: 13px;
  line-height: 1.8;
}

.course {
  max-width: 850px;
  margin: auto;
  background: linear-gradient(135deg,#171d3c,#17102e);
  border: 1px solid rgba(53,217,255,.25);
  border-radius: 20px;
  padding: 35px;
}

.course-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
  flex-wrap: wrap;
  margin-bottom: 25px;
}

.status {
  color: #5df0bb;
  background: rgba(93,240,187,.1);
  padding: 8px 14px;
  border-radius: 20px;
  font-size: 12px;
}

.course h3 {
  font-size: 23px;
  margin-bottom: 12px;
}

.course p {
  color: var(--muted);
  line-height: 1.8;
  font-size: 14px;
}

.progress-info {
  display: flex;
  justify-content: space-between;
  margin: 25px 0 10px;
  font-size: 13px;
}

.progress {
  height: 10px;
  background: #292e4c;
  border-radius: 20px;
  overflow: hidden;
}

.progress div {
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg,var(--cyan),var(--purple),var(--pink));
  border-radius: 20px;
}

.course-details {
  display: flex;
  gap: 30px;
  margin-top: 25px;
  flex-wrap: wrap;
  color: var(--muted);
  font-size: 13px;
}

.course-details strong {
  color: white;
  display: block;
  margin-top: 5px;
}

.project-card {
  min-height: 190px;
}

.project-card a {
  display: inline-block;
  color: var(--cyan);
  text-decoration: none;
  margin-top: 18px;
  font-size: 13px;
}

.goals {
  text-align: center;
  max-width: 750px;
  margin: auto;
  background: linear-gradient(135deg,rgba(155,92,255,.16),rgba(53,217,255,.07));
  border: 1px solid rgba(155,92,255,.3);
  padding: 40px;
  border-radius: 20px;
}

.goals p {
  color: var(--muted);
  line-height: 1.9;
  font-size: 14px;
}

footer {
  text-align: center;
  padding: 35px 15px;
  border-top: 1px solid rgba(255,255,255,.08);
  color: var(--muted);
  font-size: 12px;
}

footer span {
  color: var(--cyan);
}

.reveal {
  opacity: 0;
  transform: translateY(25px);
  transition: .8s;
}

.reveal.show {
  opacity: 1;
  transform: translateY(0);
}

/* FENÊTRE DE CONTACT */

.email-modal {
  display: none;
  position: fixed;
  inset: 0;
  z-index: 200;
  background: rgba(0,0,0,.8);
  backdrop-filter: blur(10px);
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.email-content {
  position: relative;
  background: #11162d;
  border: 1px solid var(--purple);
  box-shadow: 0 0 35px rgba(155,92,255,.3);
  border-radius: 20px;
  padding: 40px 25px;
  text-align: center;
  max-width: 420px;
  width: 100%;
  animation: apparition .3s ease;
}

@keyframes apparition {
  from {
    opacity: 0;
    transform: scale(.9);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.email-content h3 {
  font-size: 23px;
}

.email-content p {
  color: var(--muted);
  margin: 15px 0;
  font-size: 13px;
}

.email-address {
  color: var(--cyan);
  background: #080b1b;
  border: 1px solid rgba(53,217,255,.2);
  padding: 14px;
  border-radius: 10px;
  margin: 20px 0;
  overflow-wrap: anywhere;
}

.close-btn {
  position: absolute;
  top: 12px;
  right: 17px;
  background: none;
  border: none;
  color: white;
  font-size: 27px;
  cursor: pointer;
}

#copieMessage {
  color: #5df0bb;
  min-height: 20px;
}

@media(max-width:850px) {
  nav ul {
    display: none;
    position: absolute;
    top: 70px;
    left: 0;
    width: 100%;
    padding: 25px;
    background: #10152d;
    flex-direction: column;
    text-align: center;
  }

  nav ul.active {
    display: flex;
  }

  .menu-btn {
    display: block;
  }

  .hero {
    flex-direction: column-reverse;
    text-align: center;
    padding-top: 140px;
  }

  .hero p {
    margin: auto;
  }

  .buttons {
    justify-content: center;
  }

  .profile {
    width: 220px;
    height: 220px;
    font-size: 75px;
  }

  .grid {
    grid-template-columns: repeat(2,1fr);
  }
}

@media(max-width:550px) {
  section {
    padding: 85px 6%;
  }

  .grid {
    grid-template-columns: 1fr;
  }

  .section-title h2 {
    font-size: 28px;
  }

  .about-box,.course,.goals {
    padding: 23px;
  }
}
</style>
</head>

<body>

<nav>
  <div class="logo">MY PORTFOLIO.</div>

  <button class="menu-btn" id="menuBtn" aria-label="Ouvrir le menu">☰</button>

  <ul id="navLinks">
    <li><a href="#home">Accueil</a></li>
    <li><a href="#about">À propos</a></li>
    <li><a href="#skills">Compétences</a></li>
    <li><a href="#formation">Formation</a></li>
    <li><a href="#projects">Projets</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- ACCUEIL -->
<section class="hero" id="home">
  <div class="hero-content reveal">
    <span class="tag">✦ ÉTUDIANTE • TECHNOLOGIE • INNOVATION</span>

    <h1>
      Bonjour, je suis<br>
      <span class="gradient">DESRAVINS Yoldjine</span>
    </h1>

    <p>
      Passionnée par les sciences, l'informatique et les nouvelles
      technologies, je développe mes connaissances afin de mieux
      comprendre le monde numérique et participer à son évolution.
    </p>

    <div class="buttons">
      <a href="#about" class="btn primary">Découvrir mon profil</a>
      <a href="#projects" class="btn secondary">Mes réalisations</a>
    </div>
  </div>

  <div class="profile reveal">👩‍💻</div>
</section>

<!-- À PROPOS -->
<section id="about">
  <div class="section-title reveal">
    <span>QUI SUIS-JE ?</span>
    <h2>À propos de <span class="gradient">moi</span></h2>
    <p>Découvre mon parcours et mes ambitions.</p>
  </div>

  <div class="about-box reveal">
    Je suis <strong>DESRAVINS Yoldjine</strong>, une étudiante
    curieuse, créative et motivée par l'apprentissage.

    <br><br>

    Je m'intéresse particulièrement aux sciences, à l'informatique
    et à l'intelligence artificielle. J'aime découvrir de nouvelles
    connaissances, relever des défis et développer des projets.

    <br><br>

    Mon objectif est de continuer à apprendre, de renforcer mes
    compétences numériques et de mettre la technologie au service
    de projets utiles.
  </div>
</section>

<!-- COMPÉTENCES -->
<section id="skills">
  <div class="section-title reveal">
    <span>MON SAVOIR-FAIRE</span>
    <h2>Mes <span class="gradient">compétences</span></h2>
    <p>Les connaissances que je développe en informatique.</p>
  </div>

  <div class="grid">
    <div class="card reveal">
      <div class="card-icon">💻</div>
      <h3>Développement web</h3>
      <p>Découverte de la création de pages web et de la structure HTML.</p>
    </div>

    <div class="card reveal">
      <div class="card-icon">🎨</div>
      <h3>Design web</h3>
      <p>Découverte du CSS pour organiser et personnaliser l'apparence des sites.</p>
    </div>

    <div class="card reveal">
      <div class="card-icon">⚙️</div>
      <h3>JavaScript</h3>
      <p>Découverte de la programmation et des interactions sur les pages web.</p>
    </div>

    <div class="card reveal">
      <div class="card-icon">🤖</div>
      <h3>Intelligence artificielle</h3>
      <p>Compréhension des principes fondamentaux de l'intelligence artificielle.</p>
    </div>

    <div class="card reveal">
      <div class="card-icon">🧠</div>
      <h3>Machine Learning</h3>
      <p>Découverte de l'apprentissage automatique et de ses applications.</p>
    </div>

    <div class="card reveal">
      <div class="card-icon">🔐</div>
      <h3>Responsabilité numérique</h3>
      <p>Sensibilisation à l'utilisation responsable des technologies.</p>
    </div>
  </div>
</section>

<!-- FORMATION CISCO -->
<section id="formation">
  <div class="section-title reveal">
    <span>MON PARCOURS</span>
    <h2>Ma formation <span class="gradient">Cisco</span></h2>
    <p>Une étape importante de mon apprentissage numérique.</p>
  </div>

  <div class="course reveal">
    <div class="course-top">
      <div>🌐 Cisco Networking Academy</div>
      <span class="status">✓ Formation terminée</span>
    </div>

    <h3>Introduction to Modern AI</h3>

    <p>
      Cette formation m'a permis d'explorer les notions fondamentales
      de l'intelligence artificielle, ses possibilités et ses
      applications dans différents domaines.
    </p>

    <div class="progress-info">
      <span>Progression</span>
      <strong>100 %</strong>
    </div>

    <div class="progress">
      <div></div>
    </div>

    <div class="course-details">
      <div>STATUT<strong>Terminé</strong></div>
      <div>NIVEAU<strong>Intermédiaire</strong></div>
      <div>PLATEFORME<strong>Cisco NetAcad</strong></div>
    </div>
  </div>
</section>

<!-- PROJETS -->
<section id="projects">
  <div class="section-title reveal">
    <span>MES TRAVAUX</span>
    <h2>Mes <span class="gradient">réalisations</span></h2>
    <p>Les projets et travaux qui illustrent mon apprentissage.</p>
  </div>

  <div class="grid">
    <div class="card project-card reveal">
      <div class="card-icon">🌐</div>
      <h3>Mon portfolio personnel</h3>
      <p>Création d'un site web pour présenter mon profil, mes compétences et mon parcours.</p>
      <a href="#home">Projet actuel ↗</a>
    </div>

    <div class="card project-card reveal">
      <div class="card-icon">🤖</div>
      <h3>Formation en intelligence artificielle</h3>
      <p>Exploration des notions étudiées dans le cours Introduction to Modern AI de Cisco.</p>
      <a href="#formation">Voir ma formation ↗</a>
    </div>

    <div class="card project-card reveal">
      <div class="card-icon">💡</div>
      <h3>Mes futurs projets</h3>
      <p>Développer de nouvelles idées et appliquer mes connaissances dans des projets concrets.</p>
      <a href="#contact">En savoir plus ↗</a>
    </div>
  </div>
</section>

<!-- OBJECTIFS ET CONTACT -->
<section id="contact">
  <div class="section-title reveal">
    <span>ET DEMAIN ?</span>
    <h2>Mes <span class="gradient">ambitions</span></h2>
  </div>

  <div class="goals reveal">
    <div class="card-icon">🚀</div>
    <h3>Apprendre, créer et innover</h3>
    <br>
    <p>
      Je souhaite approfondir mes connaissances en informatique,
      explorer les possibilités de l'intelligence artificielle et
      développer des projets qui peuvent contribuer positivement
      à la société.
    </p>
    <br>

    <button class="btn primary" onclick="ouvrirEmail()">
      ✉ Me contacter
    </button>
  </div>
</section>

<!-- FENÊTRE QUI AFFICHE L'EMAIL -->
<div id="emailModal" class="email-modal">
  <div class="email-content">

    <button class="close-btn" onclick="fermerEmail()" aria-label="Fermer">×</button>

    <div class="card-icon">✉️</div>

    <h3>Contactez-moi</h3>

    <p>Vous pouvez me joindre à cette adresse :</p>

    <div class="email-address" id="monEmail">
      yoldjinedesravins23@gmail.com
    </div>

    <button class="btn primary" onclick="copierEmail()">
      📋 Copier mon email
    </button>

    <p id="copieMessage"></p>

  </div>
</div>

<footer>
  <p>© <span id="year"></span> <span>MY PORTFOLIO</span> — Créé avec passion.</p>
</footer>

<script>
// Menu mobile
const menuBtn = document.getElementById("menuBtn");
const navLinks = document.getElementById("navLinks");

menuBtn.addEventListener("click", () => {
  navLinks.classList.toggle("active");
});

// Fermer le menu après avoir cliqué sur un lien
document.querySelectorAll("#navLinks a").forEach(link => {
  link.addEventListener("click", () => {
    navLinks.classList.remove("active");
  });
});

// Année automatique
document.getElementById("year").textContent =
  new Date().getFullYear();

// Animations au défilement
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add("show");
    }
  });
}, { threshold: 0.12 });

document.querySelectorAll(".reveal").forEach(element => {
  observer.observe(element);
});

// Ouvrir la fenêtre email
function ouvrirEmail() {
  document.getElementById("emailModal").style.display = "flex";
}

// Fermer la fenêtre email
function fermerEmail() {
  document.getElementById("emailModal").style.display = "none";
  document.getElementById("copieMessage").textContent = "";
}

// Fermer en cliquant à l'extérieur de la fenêtre
document.getElementById("emailModal").addEventListener("click", function(event) {
  if (event.target === this) {
    fermerEmail();
  }
});

// Copier l'adresse email
function copierEmail() {
  const email = document.getElementById("monEmail").textContent.trim();
  const message = document.getElementById("copieMessage");

  navigator.clipboard.writeText(email).then(() => {
    message.textContent = "✓ Adresse e-mail copiée !";
  }).catch(() => {
    message.textContent = "Copie impossible. Sélectionnez l'adresse manuellement.";
  });
}

// Fermer avec la touche Échap
document.addEventListener("keydown", function(event) {
  if (event.key === "Escape") {
    fermerEmail();
  }
});
</script>

</body>
</html>
