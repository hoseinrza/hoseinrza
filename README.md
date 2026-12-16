<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Amirhossein Rezazadeh — Profile</title>
<style>
:root{color-scheme:dark;--bg:#0d1117;--panel:#111827;--line:#263244;--text:#e6edf3;--muted:#aab6c5;--purple:#a78bfa;--teal:#5eead4}
*{box-sizing:border-box}
body{margin:0;background:#080d16;color:var(--text);font:15px/1.7 Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",sans-serif}
a{color:#8ab4ff;text-decoration:none}a:hover{text-decoration:underline}
main{width:min(100% - 32px,1000px);margin:32px auto 60px;background:var(--bg);border:1px solid var(--line);border-radius:16px;overflow:hidden;box-shadow:0 24px 80px #0008}
.hero{min-height:220px;padding:48px 24px 36px;text-align:center;display:flex;flex-direction:column;justify-content:center;background:linear-gradient(115deg,#101426 0%,#30245f 48%,#176b78 100%);position:relative}
.hero:after{content:"";position:absolute;left:-5%;right:-5%;bottom:-35px;height:65px;background:var(--bg);border-radius:50% 50% 0 0/65% 65% 0 0}
h1{font-size:clamp(28px,5vw,42px);letter-spacing:.045em;line-height:1.15;margin:0 0 10px;color:white}
.kicker{font-size:12px;letter-spacing:.19em;color:#d8d9ff}
.content{padding:24px clamp(20px,5vw,54px) 42px;position:relative}
.intro{text-align:center;margin:0 auto 34px;max-width:760px}
h2{font-size:22px;margin:36px 0 14px;padding-bottom:9px;border-bottom:1px solid var(--line);color:#f0f3f8}
h3{font-size:18px;margin:0 0 5px}
p{margin:8px 0 14px;color:var(--muted)}
strong{color:#e8edf5}
.links{display:flex;justify-content:center;flex-wrap:wrap;gap:9px;margin:18px 0 8px}
.pill{display:inline-flex;align-items:center;padding:8px 13px;border-radius:7px;background:#202938;border:1px solid #344256;color:#e8edf5;font-size:12px;font-weight:700;letter-spacing:.04em}
.pill.github{background:#24292f}.pill.linkedin{background:#0a66c2}.pill.email{background:#5546a5}
.projects{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}
.project{background:linear-gradient(145deg,#121b2a,#101722);border:1px solid var(--line);border-radius:12px;padding:20px;min-height:205px}
.project.wide{grid-column:1/-1;min-height:150px}
.project a{color:#c4b5fd}
.eyebrow{font-size:11px;text-transform:uppercase;letter-spacing:.12em;color:var(--teal);font-weight:700}
.tags{display:flex;flex-wrap:wrap;gap:7px;margin-top:14px}
.tag{font-size:11px;color:#d5dcf0;background:#202b3d;border:1px solid #34445a;padding:3px 8px;border-radius:5px}
ul{padding-left:21px;color:var(--muted)}li{margin:6px 0}
.tech{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px}
.techbox{border:1px solid var(--line);border-radius:10px;padding:15px;background:#101722}
.techbox h3{font-size:14px;color:var(--teal);margin-bottom:10px}
.techbox .tag{display:inline-block;margin:3px 2px}
.interests{padding:15px 17px;border-radius:10px;background:#101722;border:1px solid var(--line);color:#cbd5e1}
.stats{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.stat{border:1px solid var(--line);background:#101722;border-radius:10px;padding:18px;text-align:center}
.stat strong{display:block;color:var(--purple);font-size:24px}
.stat span{font-size:12px;color:var(--muted)}
footer{text-align:center;padding:25px 10px 0;color:#d8d9ff}
.wave{height:65px;margin:32px -54px -42px;background:linear-gradient(115deg,#101426,#30245f 48%,#176b78);clip-path:ellipse(75% 55% at 50% 100%)}
@media(max-width:680px){.projects,.tech,.stats{grid-template-columns:1fr}.project.wide{grid-column:auto}.hero{min-height:190px}.content{padding-left:20px;padding-right:20px}.wave{margin-left:-20px;margin-right:-20px}}
</style>
</head>
<body>
<main>
<header class="hero">
  <h1>AMIRHOSSEIN REZAZADEH</h1>
  <div class="kicker">SOFTWARE ENGINEERING · COMPUTATIONAL CHEMISTRY</div>
</header>
<section class="content">
  <div class="intro">
    <h2 style="border:0;margin:8px 0 4px">Software Developer | Computational Chemistry &amp; Scientific ML</h2>
    <p>Building useful software, exploring molecular models, and connecting engineering with science.</p>
    <nav class="links">
      <a class="pill github" href="https://github.com/hoseinrza">GITHUB · HOSEINRZA</a>
      <a class="pill linkedin" href="https://www.linkedin.com/in/amirhossein-rezazadeh-3906602a9/">LINKEDIN · CONNECT</a>
      <a class="pill email" href="mailto:amir1382re@gmail.com">EMAIL · CONTACT</a>
    </nav>
  </div>

  <h2>About</h2>
  <p>I am a software developer with a <strong>BSc in Chemistry from Shahid Beheshti University</strong>. My interests span backend engineering, scientific computing, and computational chemistry.</p>
  <p>At <strong>Tamland (EdTech)</strong>, I work on PHP-based WordPress and WooCommerce systems, developing custom plugins, Elementor components, REST APIs, role-based workflows, and data-intensive administrative tools. I care about maintainable architecture, database performance, and reliable integrations.</p>
  <p>Outside my professional work, I build research-oriented projects in <strong>molecular machine learning</strong> and <strong>atomistic modelling</strong>. My approach is verification-first: understand the assumptions, establish meaningful baselines, test the implementation, and report limitations clearly.</p>

  <h2>Selected Projects</h2>
  <div class="projects">
    <article class="project">
      <div class="eyebrow">Molecular ML · Rust · QM9</div>
      <h3><a href="https://github.com/hoseinrza/Molecular-Intelligence">Molecular Intelligence ↗</a></h3>
      <p>A modular, Rust-first framework for predicting molecular properties, focusing on HOMO, LUMO, and HOMO–LUMO gap using QM9.</p>
      <div class="tags"><span class="tag">Rust</span><span class="tag">Machine Learning</span><span class="tag">QM9</span></div>
    </article>
    <article class="project">
      <div class="eyebrow">Materials Modelling · Physics-informed ML</div>
      <h3><a href="https://github.com/hoseinrza/Atomistic-Intelligence-Lab">Atomistic Intelligence Lab ↗</a></h3>
      <p>A verification-first research project investigating physics-informed neural networks for aluminium bond-order potentials.</p>
      <div class="tags"><span class="tag">Python</span><span class="tag">Computational Materials</span><span class="tag">Scientific ML</span></div>
    </article>
    <article class="project wide">
      <div class="eyebrow">Frontend Engineering · React · TypeScript</div>
      <h3><a href="https://github.com/hoseinrza/portfolio">Personal Portfolio ↗</a></h3>
      <p>A personal portfolio built with React, TypeScript, Vite, and modern frontend tooling.</p>
      <div class="tags"><span class="tag">React</span><span class="tag">TypeScript</span><span class="tag">Vite</span></div>
    </article>
  </div>

  <h2>Professional Experience</h2>
  <h3>PHP Developer — Tamland | EdTech</h3>
  <ul>
    <li>Develop and maintain custom WordPress and WooCommerce functionality.</li>
    <li>Build reusable Elementor widgets and REST API endpoints.</li>
    <li>Implement role-based workflows and administrative dashboards.</li>
    <li>Investigate database queries and improve performance in data-heavy features.</li>
    <li>Integrate platform components while preserving existing business logic and compatibility.</li>
  </ul>
  <p><small>Production details and internal code are not published where they are confidential.</small></p>

  <h2>Technology</h2>
  <div class="tech">
    <div class="techbox"><h3>Backend &amp; Platform</h3><span class="tag">PHP</span><span class="tag">WordPress</span><span class="tag">WooCommerce</span><span class="tag">MySQL</span></div>
    <div class="techbox"><h3>Frontend</h3><span class="tag">JavaScript</span><span class="tag">React</span><span class="tag">TypeScript</span></div>
    <div class="techbox"><h3>Scientific Computing</h3><span class="tag">Python</span><span class="tag">Rust</span></div>
  </div>

  <h2>Research Interests</h2>
  <div class="interests">Computational Chemistry · Molecular Machine Learning · Atomistic Modelling · Scientific Computing · Physics-informed ML</div>

  <h2>GitHub Activity</h2>
  <div class="stats">
    <div class="stat"><strong>GitHub</strong><span>Profile statistics<br><a href="https://github.com/hoseinrza">View repositories ↗</a></span></div>
    <div class="stat"><strong>Projects</strong><span>Research and software<br><a href="https://github.com/hoseinrza?tab=repositories">Explore work ↗</a></span></div>
  </div>

  <footer>
    <strong>Interested in the intersection of reliable software and rigorous science.</strong><br>
    <a href="mailto:amir1382re@gmail.com">Get in touch</a> ·
    <a href="https://www.linkedin.com/in/amirhossein-rezazadeh-3906602a9/">LinkedIn</a>
  </footer>
  <div class="wave"></div>
</section>
</main>
</body>
</html>
