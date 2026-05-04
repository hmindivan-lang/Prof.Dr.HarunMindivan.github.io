<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Prof. Dr. Harun Mindivan | Tribology, Surface Engineering & Mechanical Engineering</title>
  <meta name="description" content="CV-based academic website for Prof. Dr. Harun Mindivan, Department of Mechanical Engineering, Bilecik Şeyh Edebali University. Research in tribology, tribocorrosion, surface engineering, coatings, heat treatment and advanced manufacturing." />
  <style>
    :root {
      --bg: #f5f7fb;
      --card: #ffffff;
      --primary: #0b3554;
      --primary-2: #123f63;
      --secondary: #147d8f;
      --accent: #d9a441;
      --accent-2: #fff5db;
      --text: #1f2933;
      --muted: #667085;
      --line: #d8e1ea;
      --dark: #061827;
      --soft: #edf5f7;
      --success: #1f7a4d;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: "Inter", "Segoe UI", Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.65;
    }
    a { color: inherit; text-decoration: none; }
    .container { width: min(1200px, 92%); margin: auto; }

    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(255,255,255,.94);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--line);
    }
    .nav {
      height: 76px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 22px;
    }
    .brand { display: flex; flex-direction: column; line-height: 1.18; }
    .brand strong { color: var(--primary); font-size: 1.05rem; letter-spacing: .2px; }
    .brand span { color: var(--muted); font-size: .82rem; }
    .nav-links { display: flex; align-items: center; gap: 17px; font-size: .92rem; color: #2f3a48; }
    .nav-links a:hover { color: var(--secondary); }
    .pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 8px 12px;
      border-radius: 999px;
      border: 1px solid var(--line);
      background: #fff;
      color: var(--primary);
      font-weight: 800;
      font-size: .82rem;
    }

    .hero {
      color: white;
      padding: 94px 0 76px;
      background:
        radial-gradient(circle at 15% 15%, rgba(217,164,65,.26), transparent 30%),
        radial-gradient(circle at 85% 25%, rgba(20,125,143,.24), transparent 35%),
        linear-gradient(120deg, rgba(6,24,39,.98), rgba(11,53,84,.93));
    }
    .hero-grid {
      display: grid;
      grid-template-columns: 1.15fr .85fr;
      gap: 46px;
      align-items: center;
    }
    .eyebrow {
      display: inline-block;
      color: #ffdf8a;
      font-weight: 900;
      text-transform: uppercase;
      letter-spacing: 1.1px;
      font-size: .84rem;
      margin-bottom: 18px;
    }
    .hero h1 {
      font-size: clamp(2.2rem, 5vw, 4.5rem);
      line-height: 1.04;
      letter-spacing: -1.4px;
      margin-bottom: 20px;
    }
    .hero h1 span { color: #ffdf8a; }
    .hero p {
      max-width: 760px;
      color: #dce9f3;
      font-size: 1.08rem;
      margin-bottom: 28px;
    }
    .cta-row { display: flex; flex-wrap: wrap; gap: 12px; }
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      border-radius: 14px;
      padding: 13px 18px;
      font-weight: 900;
      border: 1px solid transparent;
      transition: .2s ease;
    }
    .btn:hover { transform: translateY(-2px); box-shadow: 0 16px 32px rgba(0,0,0,.16); }
    .btn-primary { background: var(--accent); color: #161616; }
    .btn-outline { color: white; border-color: rgba(255,255,255,.34); }

    .profile-card {
      border-radius: 30px;
      padding: 28px;
      background: rgba(255,255,255,.09);
      border: 1px solid rgba(255,255,255,.18);
      box-shadow: 0 26px 72px rgba(0,0,0,.26);
    }
    .portrait {
      min-height: 270px;
      border-radius: 22px;
      background:
        linear-gradient(135deg, rgba(217,164,65,.28), rgba(20,125,143,.36)),
        linear-gradient(180deg, #123f63, #061827);
      display: grid;
      place-items: center;
      text-align: center;
      padding: 28px;
      margin-bottom: 20px;
      border: 1px solid rgba(255,255,255,.14);
    }
    .profile-row { border-top: 1px solid rgba(255,255,255,.15); padding: 13px 0; }
    .profile-row:first-of-type { border-top: 0; }
    .profile-row small { display: block; color: #bdd0df; margin-bottom: 2px; }
    .profile-row strong { font-size: 1.02rem; }

    .metrics {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 16px;
      margin-top: -34px;
      position: relative;
      z-index: 5;
    }
    .metric {
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: 22px;
      padding: 23px;
      box-shadow: 0 16px 40px rgba(11,53,84,.08);
    }
    .metric strong {
      display: block;
      color: var(--primary);
      font-size: 2rem;
      line-height: 1;
      margin-bottom: 8px;
    }
    .metric span { color: var(--muted); font-size: .92rem; }

    section { padding: 82px 0; }
    .section-title { max-width: 850px; margin-bottom: 38px; }
    .section-title h2 {
      color: var(--primary);
      font-size: clamp(1.82rem, 3vw, 2.75rem);
      line-height: 1.15;
      letter-spacing: -.7px;
      margin-bottom: 12px;
    }
    .section-title p { color: var(--muted); font-size: 1.02rem; }

    .grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 22px; }
    .grid-2 { display: grid; grid-template-columns: repeat(2, 1fr); gap: 22px; }
    .card {
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: 24px;
      padding: 26px;
      box-shadow: 0 14px 34px rgba(11,53,84,.065);
    }
    .icon {
      width: 48px;
      height: 48px;
      border-radius: 16px;
      background: var(--soft);
      color: var(--secondary);
      display: grid;
      place-items: center;
      font-size: 1.45rem;
      margin-bottom: 16px;
    }
    .card h3 { color: var(--primary); font-size: 1.18rem; margin-bottom: 10px; }
    .card p, .card li { color: var(--muted); font-size: .96rem; }
    .card ul { margin-top: 12px; margin-left: 18px; }

    .about {
      background: linear-gradient(180deg, #fff, #f5f7fb);
    }
    .about-grid {
      display: grid;
      grid-template-columns: .9fr 1.1fr;
      gap: 28px;
      align-items: start;
    }
    .timeline {
      display: grid;
      gap: 14px;
    }
    .timeline-item {
      background: #fff;
      border: 1px solid var(--line);
      border-radius: 18px;
      padding: 18px;
    }
    .timeline-item small { display: block; color: var(--secondary); font-weight: 900; margin-bottom: 4px; }
    .timeline-item strong { color: var(--primary); }

    .research-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 9px;
      margin-top: 18px;
    }
    .tag {
      display: inline-flex;
      align-items: center;
      border-radius: 999px;
      padding: 7px 11px;
      font-size: .82rem;
      font-weight: 800;
      color: var(--secondary);
      background: #eef8fa;
      border: 1px solid #cde9ee;
    }

    .publications { background: #eef4f8; }
    .split {
      display: grid;
      grid-template-columns: .88fr 1.12fr;
      gap: 30px;
      align-items: start;
    }
    .highlight-panel {
      background: var(--primary);
      color: white;
      border-radius: 28px;
      padding: 30px;
      position: sticky;
      top: 100px;
    }
    .highlight-panel h3 { font-size: 1.48rem; margin-bottom: 12px; }
    .highlight-panel p { color: #d8e7f1; margin-bottom: 14px; }
    .highlight-panel .tag {
      color: #fff6dc;
      border-color: rgba(255,255,255,.18);
      background: rgba(255,255,255,.1);
    }

    .pub-list { display: grid; gap: 15px; }
    .publication {
      background: #fff;
      border: 1px solid var(--line);
      border-radius: 18px;
      padding: 20px;
    }
    .publication h3 { color: var(--primary); font-size: 1.03rem; margin-bottom: 8px; }
    .publication p { color: var(--muted); font-size: .94rem; }
    .pub-meta { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 12px; }
    .pub-meta span {
      border-radius: 999px;
      border: 1px solid var(--line);
      padding: 5px 9px;
      color: var(--secondary);
      font-size: .78rem;
      font-weight: 900;
      background: #f8fbfc;
    }

    .projects .project {
      background: #fff;
      border: 1px solid var(--line);
      border-radius: 24px;
      padding: 25px;
      display: grid;
      grid-template-columns: 1fr auto;
      gap: 16px;
      margin-bottom: 16px;
      box-shadow: 0 14px 34px rgba(11,53,84,.055);
    }
    .project h3 { color: var(--primary); margin-bottom: 8px; }
    .project p { color: var(--muted); max-width: 880px; }
    .status {
      align-self: start;
      white-space: nowrap;
      border-radius: 999px;
      padding: 8px 12px;
      font-size: .78rem;
      font-weight: 900;
      background: var(--accent-2);
      color: #7a5200;
      border: 1px solid #f0d994;
    }

    .supervision { background: #fff; }
    .thesis-list { display: grid; gap: 13px; }
    .thesis {
      padding: 17px 18px;
      border: 1px solid var(--line);
      border-radius: 18px;
      background: #fbfdff;
    }
    .thesis strong { color: var(--primary); display: block; margin-bottom: 4px; }
    .thesis span { color: var(--muted); font-size: .93rem; }

    .lab {
      background: var(--dark);
      color: white;
    }
    .lab .section-title h2 { color: #fff; }
    .lab .section-title p { color: #cbd8e3; }
    .lab-card {
      background: rgba(255,255,255,.07);
      border: 1px solid rgba(255,255,255,.13);
      border-radius: 22px;
      padding: 24px;
    }
    .lab-card h3 { color: #ffdf8a; margin-bottom: 9px; }
    .lab-card p, .lab-card li { color: #cbd8e3; font-size: .95rem; }
    .lab-card ul { margin-left: 18px; margin-top: 10px; }

    .service-card {
      border-left: 4px solid var(--accent);
    }

    .bilingual {
      background: linear-gradient(135deg, #fff, #eef6f8);
    }
    .language-box {
      background: #fff;
      border: 1px solid var(--line);
      border-radius: 24px;
      padding: 26px;
    }
    .language-box h3 { color: var(--primary); margin-bottom: 10px; }
    .language-box p { color: var(--muted); }

    .contact-card {
      background: var(--primary);
      color: white;
      border-radius: 30px;
      padding: 38px;
      display: grid;
      grid-template-columns: 1.2fr .8fr;
      gap: 28px;
      align-items: center;
    }
    .contact-card h2 { font-size: 2rem; margin-bottom: 10px; }
    .contact-card p { color: #d8e7f1; }
    .contact-list {
      background: rgba(255,255,255,.08);
      border: 1px solid rgba(255,255,255,.15);
      border-radius: 20px;
      padding: 18px;
      display: grid;
      gap: 8px;
      color: #e9f2f7;
      font-size: .94rem;
    }

    footer {
      background: #04101b;
      color: #b7c6d3;
      padding: 28px 0;
      font-size: .9rem;
    }
    .footer-inner { display: flex; justify-content: space-between; gap: 18px; flex-wrap: wrap; }

    @media (max-width: 960px) {
      .hero-grid, .about-grid, .split, .contact-card { grid-template-columns: 1fr; }
      .metrics, .grid-3, .grid-2 { grid-template-columns: repeat(2, 1fr); }
      .nav-links { display: none; }
      .highlight-panel { position: static; }
    }
    @media (max-width: 620px) {
      .metrics, .grid-3, .grid-2 { grid-template-columns: 1fr; }
      .projects .project { grid-template-columns: 1fr; }
      .hero { padding: 68px 0 62px; }
    }
  </style>
</head>
<body>
  <header>
    <div class="container nav">
      <a class="brand" href="#top">
        <strong>Prof. Dr. Harun Mindivan</strong>
        <span>Mechanical Engineering · Tribology · Surface Engineering</span>
      </a>
      <nav class="nav-links">
        <a href="#about">About</a>
        <a href="#research">Research</a>
        <a href="#publications">Publications</a>
        <a href="#projects">Projects</a>
        <a href="#supervision">Supervision</a>
        <a href="#laboratory">Laboratory</a>
        <a href="#contact">Contact</a>
        <a class="pill" href="#bilingual">TR / EN</a>
      </nav>
    </div>
  </header>

  <main id="top">
    <section class="hero">
      <div class="container hero-grid">
        <div>
          <span class="eyebrow">Tribology · Tribocorrosion · Surface Modification · Advanced Materials</span>
          <h1>Prof. Dr. Harun Mindivan<br><span>Mechanical Engineering & Surface Engineering</span></h1>
          <p>
            Professor of Mechanical Engineering at Bilecik Şeyh Edebali University with long-standing research experience in
            tribology, tribocorrosion, impact wear, impact-sliding wear, surface treatment of metals and alloys, electroless coatings,
            plasma nitriding, boriding, thermal sprayed coatings, aluminum/magnesium alloys and metal matrix composites.
          </p>
          <div class="cta-row">
            <a class="btn btn-primary" href="#research">Research Profile</a>
            <a class="btn btn-outline" href="#publications">Selected Publications</a>
            <a class="btn btn-outline" href="#projects">Projects</a>
          </div>
        </div>
        <aside class="profile-card">
          <div class="portrait">
            <div>
              <strong>Professional Portrait / Laboratory Visual</strong><br>
              Recommended visual: portrait + tribology/surface characterization background.
            </div>
          </div>
          <div class="profile-row"><small>Current Position</small><strong>Professor, Department of Mechanical Engineering</strong></div>
          <div class="profile-row"><small>Institution</small><strong>Bilecik Şeyh Edebali University, Türkiye</strong></div>
          <div class="profile-row"><small>Academic Web</small><strong>avesis.bilecik.edu.tr/harun.mindivan</strong></div>
        </aside>
      </div>
    </section>

    <div class="container metrics">
      <div class="metric"><strong>50+</strong><span>International journal articles</span></div>
      <div class="metric"><strong>30+</strong><span>Research projects</span></div>
      <div class="metric"><strong>20+</strong><span>Graduate theses supervised</span></div>
      <div class="metric"><strong>25+</strong><span>Years of academic experience</span></div>
    </div>

    <section id="about" class="about">
      <div class="container about-grid">
        <div>
          <div class="section-title">
            <h2>Academic Profile</h2>
            <p>
              Research and academic leadership profile built around materials performance, surface integrity, wear-corrosion synergy
              and engineering durability.
            </p>
          </div>
          <div class="card">
            <h3>Education</h3>
            <ul>
              <li><strong>PhD:</strong> Istanbul Technical University, Metallurgy and Materials Engineering, Materials Division, 2001–2007.</li>
              <li><strong>MSc:</strong> Istanbul Technical University, Metallurgy and Materials Engineering, Materials Division, 1998–2001.</li>
              <li><strong>BSc:</strong> Atatürk University, Mechanical Engineering, 1993–1997.</li>
            </ul>
          </div>
        </div>
        <div class="timeline">
          <div class="timeline-item"><small>Since 2017</small><strong>Professor</strong><br>Department of Mechanical Engineering, Bilecik Şeyh Edebali University.</div>
          <div class="timeline-item"><small>2018–2024</small><strong>Head of Department</strong><br>Department of Mechanical Engineering, Bilecik Şeyh Edebali University.</div>
          <div class="timeline-item"><small>2018–2019</small><strong>Vice Rector</strong><br>Bilecik Şeyh Edebali University.</div>
          <div class="timeline-item"><small>2017–2022</small><strong>Technology Transfer Office Coordinator</strong><br>Bilecik Şeyh Edebali University.</div>
          <div class="timeline-item"><small>2014–2017</small><strong>Director</strong><br>Central Research Laboratory Application and Research Center (BARUM).</div>
        </div>
      </div>
    </section>

    <section id="research">
      <div class="container">
        <div class="section-title">
          <h2>Research Areas</h2>
          <p>
            The research portfolio focuses on the link between processing route, microstructure, surface modification,
            tribological degradation and corrosion-assisted wear performance.
          </p>
        </div>
        <div class="grid-3">
          <article class="card">
            <div class="icon">⚙</div>
            <h3>Tribology & Wear</h3>
            <p>Dry sliding wear, impact wear, impact-sliding wear, high-temperature wear and wear map development.</p>
            <div class="research-tags">
              <span class="tag">Impact wear</span><span class="tag">Wear maps</span><span class="tag">Friction</span>
            </div>
          </article>
          <article class="card">
            <div class="icon">🧪</div>
            <h3>Tribocorrosion & Corrosion-Wear</h3>
            <p>Synergistic mechanical and electrochemical degradation of coatings, biomedical alloys and engineering materials.</p>
            <div class="research-tags">
              <span class="tag">Tribocorrosion</span><span class="tag">OCP</span><span class="tag">Polarization</span>
            </div>
          </article>
          <article class="card">
            <div class="icon">🔥</div>
            <h3>Surface Engineering</h3>
            <p>Boriding, electrochemical boriding, plasma nitriding, gas nitrocarburizing, thermal oxidation and heat treatment.</p>
            <div class="research-tags">
              <span class="tag">Boriding</span><span class="tag">Nitriding</span><span class="tag">Heat treatment</span>
            </div>
          </article>
          <article class="card">
            <div class="icon">🧲</div>
            <h3>Coatings</h3>
            <p>Electroless Ni-P, Ni-B, Ni-P-B, Ni-P-B-W coatings, thermal sprayed coatings and duplex coating architectures.</p>
            <div class="research-tags">
              <span class="tag">Ni-P-B</span><span class="tag">HVOF</span><span class="tag">Duplex coatings</span>
            </div>
          </article>
          <article class="card">
            <div class="icon">🔩</div>
            <h3>Advanced Metallic Materials</h3>
            <p>Steels, aluminum alloys, magnesium alloys, titanium alloys, Co-Cr alloys and metal matrix composites.</p>
            <div class="research-tags">
              <span class="tag">Ti-6Al-4V</span><span class="tag">AISI steels</span><span class="tag">MMCs</span>
            </div>
          </article>
          <article class="card">
            <div class="icon">🏭</div>
            <h3>Manufacturing & Sustainability</h3>
            <p>Recycling of aluminum and magnesium chips, electrochemical machining and surface performance of manufactured parts.</p>
            <div class="research-tags">
              <span class="tag">ECM</span><span class="tag">Recycling</span><span class="tag">SLM/L-PBF</span>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section id="publications" class="publications">
      <div class="container split">
        <aside class="highlight-panel">
          <h3>Publication Identity</h3>
          <p>
            The publication portfolio includes tribology, coatings, surface modification, corrosion, tribocorrosion and composite materials
            in journals such as Wear, Surface & Coatings Technology, Materials & Design, Applied Surface Science, Advanced Engineering Materials,
            Journal of Materials Engineering and Performance, Industrial Lubrication and Tribology and Journal of Engineering Tribology.
          </p>
          <div class="research-tags">
            <span class="tag">Wear</span>
            <span class="tag">Surface & Coatings Technology</span>
            <span class="tag">Advanced Engineering Materials</span>
            <span class="tag">Materials & Design</span>
          </div>
        </aside>
        <div>
          <div class="section-title">
            <h2>Selected Publications</h2>
            <p>Representative CV-based publication records. DOI and database links can be added in the production version.</p>
          </div>
          <div class="pub-list">
            <article class="publication">
              <h3>Plasma Nitriding of R260 Rail Steel for Impact-Sliding Wear Applications</h3>
              <p>Proceedings of the Institution of Mechanical Engineers, Part F: Journal of Rail and Rapid Transit, 2026.</p>
              <div class="pub-meta"><span>Rail steel</span><span>Plasma nitriding</span><span>Impact-sliding wear</span></div>
            </article>
            <article class="publication">
              <h3>Wear Maps of the Ti-6Al-4V Alloy and a Tribo-Informatics Approach for Predicting Wear Rate</h3>
              <p>Next Research, 2025, Article 100710.</p>
              <div class="pub-meta"><span>Ti-6Al-4V</span><span>Wear maps</span><span>Machine learning</span></div>
            </article>
            <article class="publication">
              <h3>The Electroless Monolayer and Duplex Ni-B and Ni-P Coatings for 316L Stainless Steel</h3>
              <p>Advanced Engineering Materials, 25(10), 2023, 2201501.</p>
              <div class="pub-meta"><span>Electroless coatings</span><span>Wear-corrosion synergy</span><span>316L steel</span></div>
            </article>
            <article class="publication">
              <h3>High-Temperature Wear and Oxidation Behavior of Electrochemically Borided Low Carbon Steel</h3>
              <p>Journal of the Faculty of Engineering and Architecture of Gazi University, 38(2), 2023, 937–946.</p>
              <div class="pub-meta"><span>Electrochemical boriding</span><span>Oxidation</span><span>High-temperature wear</span></div>
            </article>
            <article class="publication">
              <h3>Pulsed Plasma Nitriding of HVOF-Sprayed Inconel 625 Coatings</h3>
              <p>Proceedings of the Institution of Mechanical Engineers, Part J: Journal of Engineering Tribology, 236(10), 2021, 1950–1961.</p>
              <div class="pub-meta"><span>Inconel 625</span><span>HVOF</span><span>Plasma nitriding</span></div>
            </article>
            <article class="publication">
              <h3>Wear Behavior of Plasma and HVOF Sprayed WC-12Co+6% ETFE Coatings on AA2024-T6 Aluminum Alloy</h3>
              <p>Surface and Coatings Technology, 204(12–13), 2010, 1870–1874.</p>
              <div class="pub-meta"><span>Thermal spray</span><span>WC-Co</span><span>Aluminum alloy</span></div>
            </article>
            <article class="publication">
              <h3>Tribological Behavior of Squeeze Cast Aluminum Matrix Composites</h3>
              <p>Wear, 265(5–6), 2008, 645–654.</p>
              <div class="pub-meta"><span>Al matrix composites</span><span>Tribology</span><span>Wear</span></div>
            </article>
          </div>
        </div>
      </div>
    </section>

    <section id="projects" class="projects">
      <div class="container">
        <div class="section-title">
          <h2>Research Projects & Technology Transfer</h2>
          <p>
            Project portfolio includes TÜBİTAK, BAP, BEBKA and university-supported research in surface engineering,
            coatings, electrochemical boriding, tribology, laboratory infrastructure and technology transfer.
          </p>
        </div>

        <article class="project">
          <div>
            <h3>Electrochemical Boriding Phase Homogenization (PHEB) Process for Qualified Steel Parts</h3>
            <p>Supervisor, Bilecik Şeyh Edebali University Scientific Research Fund, 2023–2024.</p>
            <div class="research-tags"><span class="tag">Electrochemical boriding</span><span class="tag">Steel parts</span><span class="tag">Surface homogenization</span></div>
          </div>
          <span class="status">Featured</span>
        </article>

        <article class="project">
          <div>
            <h3>Enhancement of Wear, Corrosion and Tribocorrosion Performance of Low-Carbon Steel by Ni-P-B and Ni-P-B-W Coatings</h3>
            <p>Supervisor, Bilecik Şeyh Edebali University Scientific Research Fund, 2021–2022.</p>
            <div class="research-tags"><span class="tag">Ni-P-B</span><span class="tag">Ni-P-B-W</span><span class="tag">Tribocorrosion</span></div>
          </div>
          <span class="status">Coatings</span>
        </article>

        <article class="project">
          <div>
            <h3>Improvement of Surface Properties of Ti-6Al-4V Alloy</h3>
            <p>Supervisor, Master’s thesis project, Bilecik Şeyh Edebali University Scientific Research Fund, TEZ-Y-2024-509, 2024–2025.</p>
            <div class="research-tags"><span class="tag">Ti-6Al-4V</span><span class="tag">Biomedical surfaces</span><span class="tag">Anodization</span></div>
          </div>
          <span class="status">Biomedical</span>
        </article>

        <article class="project">
          <div>
            <h3>Recycling of Aluminum Machining Chips and Production of Fly Ash Reinforced Aluminum Matrix Composite</h3>
            <p>Supervisor, TÜBİTAK 108M574, completed in 2012.</p>
            <div class="research-tags"><span class="tag">TÜBİTAK</span><span class="tag">Recycling</span><span class="tag">Al composites</span></div>
          </div>
          <span class="status">TÜBİTAK</span>
        </article>

        <article class="project">
          <div>
            <h3>Bilecik Şeyh Edebali University Technology Transfer Office Entrepreneurship Center</h3>
            <p>Supervisor, BEBKA project TR41/19/GİR/0010, 2019–2022.</p>
            <div class="research-tags"><span class="tag">Technology transfer</span><span class="tag">Entrepreneurship</span><span class="tag">Regional development</span></div>
          </div>
          <span class="status">TTO</span>
        </article>
      </div>
    </section>

    <section id="supervision" class="supervision">
      <div class="container">
        <div class="section-title">
          <h2>Graduate Supervision</h2>
          <p>
            Supervision portfolio covers PhD and MSc theses in tribology, surface engineering, coating systems,
            titanium biomedical surfaces, rail steel, hot work tool steels, ductile irons and additively manufactured materials.
          </p>
        </div>

        <div class="grid-2">
          <div class="card">
            <h3>Selected PhD Theses</h3>
            <div class="thesis-list">
              <div class="thesis"><strong>Graphene/TiO₂ Composite Slippery Surfaces</strong><span>Production of titanium oxide added graphene composite slippery surfaces and smart material performance, 2025.</span></div>
              <div class="thesis"><strong>R260 Rail Steel Surface Engineering</strong><span>Effect of shot peening and plasma nitriding on surface properties and wear behavior of R260 rail steel, 2025.</span></div>
              <div class="thesis"><strong>Additively Manufactured Inconel 718</strong><span>Electrochemical boronizing of additively manufactured and cast Inconel 718 superalloy, 2025; co-supervisor.</span></div>
            </div>
          </div>

          <div class="card">
            <h3>Selected MSc Theses</h3>
            <div class="thesis-list">
              <div class="thesis"><strong>Ti-6Al-4V ELI Biomedical Coatings</strong><span>Anodization and PCL/GNP nanocomposite coatings for biomedical applications, 2026.</span></div>
              <div class="thesis"><strong>AISI H13 Boriding and Tribocorrosion</strong><span>Pack and electrochemical boriding for corrosion, tribological and tribocorrosion performance, 2024.</span></div>
              <div class="thesis"><strong>Ni-P-B / Ni-P-B-W Coatings</strong><span>Electroless coatings for low-carbon steel under wear, corrosion and tribocorrosion conditions, 2022.</span></div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="laboratory" class="lab">
      <div class="container">
        <div class="section-title">
          <h2>Laboratory Experience & Capabilities</h2>
          <p>
            Experimental expertise covers specimen preparation, mechanical testing, metallography, surface characterization,
            heat treatment and corrosion/tribocorrosion laboratories.
          </p>
        </div>

        <div class="grid-3">
          <div class="lab-card">
            <h3>Mechanical Tests</h3>
            <ul>
              <li>Macrohardness and microhardness</li>
              <li>Tensile, compression, impact and fatigue</li>
              <li>Wear testing and mechanical performance evaluation</li>
            </ul>
          </div>
          <div class="lab-card">
            <h3>Surface Characterization</h3>
            <ul>
              <li>Surface profilometry</li>
              <li>Scratch testing and ultra-microhardness</li>
              <li>Tribology, tribocorrosion, impact and impact-sliding wear</li>
            </ul>
          </div>
          <div class="lab-card">
            <h3>Heat Treatment</h3>
            <ul>
              <li>Heat treatment of steels</li>
              <li>Salt/oil bath isothermal annealing</li>
              <li>Solution annealing, quenching, ageing and retrogression/re-ageing</li>
            </ul>
          </div>
          <div class="lab-card">
            <h3>Corrosion</h3>
            <ul>
              <li>Corrosion of steels, composites and coatings</li>
              <li>Ni-P, Ni-B, Ni-P-B and Ni-P-B-W coatings</li>
              <li>Co-Cr, copper, aluminum and magnesium alloys</li>
            </ul>
          </div>
          <div class="lab-card">
            <h3>Metallography</h3>
            <ul>
              <li>Specimen preparation</li>
              <li>Microstructural examination</li>
              <li>Quantitative metallographic analysis</li>
            </ul>
          </div>
          <div class="lab-card">
            <h3>Research Infrastructure</h3>
            <ul>
              <li>Surface modification workflows</li>
              <li>Coating performance assessment</li>
              <li>Wear-corrosion mechanism interpretation</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <section id="service">
      <div class="container">
        <div class="section-title">
          <h2>Academic Service & Editorial Activity</h2>
          <p>
            International reviewing, conference organization and professional society memberships strengthen the academic visibility of the profile.
          </p>
        </div>
        <div class="grid-3">
          <div class="card service-card">
            <h3>Journal Refereeing</h3>
            <p>Reviewer for journals including Wear, Tribology International, Applied Surface Science, Surface & Coatings Technology, Journal of Cleaner Production, Materials & Design, Journal of Materials Research and Technology and Results in Engineering.</p>
          </div>
          <div class="card service-card">
            <h3>Conference Leadership</h3>
            <p>Chairman of Malaysian International Tribology Conference 2013 and TURKEYTRIB’15; organizing committee member for NanoTR-9.</p>
          </div>
          <div class="card service-card">
            <h3>Memberships</h3>
            <p>Professional memberships include ACerS, ASM, TMS, E-MRS, COM, CIMA and ECCM.</p>
          </div>
        </div>
      </div>
    </section>

    <section id="bilingual" class="bilingual">
      <div class="container">
        <div class="section-title">
          <h2>Bilingual Website Strategy</h2>
          <p>The website is structured for both international scientific visibility and national project/industry communication.</p>
        </div>
        <div class="grid-2">
          <div class="language-box">
            <h3>English Version</h3>
            <p>Designed for international collaborators, journal editors, reviewers, graduate applicants, project partners and indexing visibility.</p>
          </div>
          <div class="language-box">
            <h3>Türkçe Versiyon</h3>
            <p>TÜBİTAK projeleri, BAP çıktıları, laboratuvar altyapısı, lisansüstü danışmanlık ve sanayi iş birlikleri için yapılandırılmıştır.</p>
          </div>
        </div>
      </div>
    </section>

    <section id="contact">
      <div class="container contact-card">
        <div>
          <h2>Contact & Collaboration</h2>
          <p>
            For research collaboration, graduate supervision, tribology/tribocorrosion testing, coating development,
            surface engineering problems and project partnerships.
          </p>
        </div>
        <div class="contact-list">
          <div><strong>Address:</strong> Bilecik Şeyh Edebali University, Engineering Faculty, Department of Mechanical Engineering, 11210 Gülümbe / Bilecik, Türkiye</div>
          <div><strong>Email:</strong> harun.mindivan@bilecik.edu.tr</div>
          <div><strong>Email:</strong> hmindivan@gmail.com</div>
          <div><strong>Web:</strong> avesis.bilecik.edu.tr/harun.mindivan</div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container footer-inner">
      <span>© 2026 Prof. Dr. Harun Mindivan · CV-Based Academic Website</span>
      <span>Tribology · Surface Engineering · Mechanical Engineering</span>
    </div>
  </footer>
</body>
</html>
