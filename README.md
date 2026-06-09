# Portfolio

<style>
  @import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500&family=Inter:wght@300;400;500&display=swap');
  *{box-sizing:border-box;margin:0;padding:0}
  :root{
    --ml-bg:#0a0e14;
    --ml-surface:#111720;
    --ml-border:#1e2d3d;
    --ml-accent:#00d9a6;
    --ml-accent2:#7c5cbf;
    --ml-text:#e2e8f0;
    --ml-muted:#64748b;
    --ml-code:#f59e0b;
    --font-mono:'JetBrains Mono',monospace;
    --font-sans:'Inter',sans-serif;
  }
  body{background:var(--ml-bg);color:var(--ml-text);font-family:var(--font-sans)}
  .wrapper{max-width:900px;margin:0 auto;padding:2rem 1.5rem}
  .terminal-bar{display:flex;gap:6px;align-items:center;padding:10px 14px;background:#1a2332;border-radius:8px 8px 0 0;border:1px solid var(--ml-border)}
  .dot{width:10px;height:10px;border-radius:50%}
  .dot-r{background:#ff5f57}.dot-y{background:#febc2e}.dot-g{background:#28c840}
  .terminal-title{font-family:var(--font-mono);font-size:11px;color:var(--ml-muted);margin-left:auto}
  .hero-card{background:var(--ml-surface);border:1px solid var(--ml-border);border-top:none;border-radius:0 0 12px 12px;padding:2rem;margin-bottom:2rem;position:relative;overflow:hidden}
  .hero-card::before{content:'';position:absolute;top:0;right:0;width:300px;height:300px;background:radial-gradient(circle,rgba(0,217,166,0.05) 0%,transparent 70%);pointer-events:none}
  h1{font-family:var(--font-mono);font-size:28px;font-weight:500;color:var(--ml-text);letter-spacing:-0.5px;line-height:1.2;margin-bottom:6px}
  h1 .cursor{display:inline-block;width:3px;height:26px;background:var(--ml-accent);margin-left:4px;vertical-align:middle;animation:blink 1s step-end infinite}
  @keyframes blink{0%,100%{opacity:1}50%{opacity:0}}
  .tagline{font-size:14px;color:var(--ml-muted);font-family:var(--font-mono);margin-bottom:1.25rem}
  .tagline .hl{color:var(--ml-accent)}
  .badge-row{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:1.5rem}
  .badge{font-family:var(--font-mono);font-size:11px;padding:4px 10px;border-radius:4px;border:1px solid;letter-spacing:0.3px}
  .badge-p{border-color:rgba(124,92,191,0.4);color:#a78bfa;background:rgba(124,92,191,0.08)}
  .badge-y{border-color:rgba(245,158,11,0.4);color:var(--ml-code);background:rgba(245,158,11,0.08)}
  .links-row{display:flex;gap:12px;flex-wrap:wrap}
  .link-btn{display:inline-flex;align-items:center;gap:6px;font-family:var(--font-mono);font-size:12px;padding:7px 14px;border-radius:6px;text-decoration:none;transition:all 0.15s;border:1px solid}
  .link-btn-a{border-color:var(--ml-accent);color:var(--ml-accent);background:rgba(0,217,166,0.08)}
  .link-btn-a:hover{background:rgba(0,217,166,0.15)}
  .link-btn-b{border-color:var(--ml-border);color:var(--ml-muted);background:transparent}
  .link-btn-b:hover{border-color:var(--ml-muted);color:var(--ml-text)}
  .section-label{font-family:var(--font-mono);font-size:11px;color:var(--ml-accent);text-transform:uppercase;letter-spacing:2px;margin-bottom:1rem;display:flex;align-items:center;gap:8px}
  .section-label::after{content:'';flex:1;height:1px;background:var(--ml-border)}
  .grid2{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:2rem}
  @media(max-width:600px){.grid2{grid-template-columns:1fr}}
  .project-card{background:var(--ml-surface);border:1px solid var(--ml-border);border-radius:10px;padding:1.25rem;transition:border-color 0.2s,transform 0.2s;cursor:pointer;text-decoration:none;display:block;color:inherit}
  .project-card:hover{border-color:var(--ml-accent);transform:translateY(-2px)}
  .proj-head{display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:8px;gap:8px}
  .proj-name{font-family:var(--font-mono);font-size:14px;font-weight:500;color:var(--ml-text)}
  .proj-lang{font-family:var(--font-mono);font-size:10px;padding:2px 8px;border-radius:3px;background:rgba(245,158,11,0.1);border:1px solid rgba(245,158,11,0.3);color:var(--ml-code);white-space:nowrap}
  .proj-desc{font-size:12px;color:var(--ml-muted);line-height:1.6;margin-bottom:10px}
  .proj-tags{display:flex;gap:6px;flex-wrap:wrap}
  .proj-tag{font-family:var(--font-mono);font-size:10px;color:var(--ml-muted);background:#0d1a27;border:1px solid var(--ml-border);padding:2px 7px;border-radius:3px}
  .skills-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:10px;margin-bottom:2rem}
  .skill-group{background:var(--ml-surface);border:1px solid var(--ml-border);border-radius:8px;padding:1rem}
  .skill-group-name{font-family:var(--font-mono);font-size:11px;color:var(--ml-accent);margin-bottom:8px}
  .skill-pills{display:flex;flex-wrap:wrap;gap:5px}
  .skill-pill{font-family:var(--font-mono);font-size:11px;color:var(--ml-muted);background:#0d1a27;border:1px solid var(--ml-border);padding:3px 8px;border-radius:4px}
  .exp-row{background:var(--ml-surface);border:1px solid var(--ml-border);border-left:3px solid var(--ml-accent);border-radius:0 8px 8px 0;padding:1rem 1.25rem;margin-bottom:10px}
  .exp-top{display:flex;justify-content:space-between;align-items:flex-start;gap:8px;flex-wrap:wrap}
  .exp-role{font-family:var(--font-mono);font-size:13px;font-weight:500;color:var(--ml-text)}
  .exp-co{font-size:12px;color:var(--ml-muted);margin-top:2px}
  .exp-date{font-family:var(--font-mono);font-size:11px;color:var(--ml-muted);background:#0d1a27;border:1px solid var(--ml-border);padding:2px 8px;border-radius:4px;white-space:nowrap}
  .exp-bullets{margin-top:8px;padding-left:0;list-style:none}
  .exp-bullets li{font-size:12px;color:var(--ml-muted);line-height:1.7;padding-left:14px;position:relative}
  .exp-bullets li::before{content:'›';position:absolute;left:0;color:var(--ml-accent)}
  .stats-row{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-bottom:2rem}
  @media(max-width:500px){.stats-row{grid-template-columns:repeat(2,1fr)}}
  .stat-box{background:var(--ml-surface);border:1px solid var(--ml-border);border-radius:8px;padding:1rem;text-align:center}
  .stat-num{font-family:var(--font-mono);font-size:22px;font-weight:500;color:var(--ml-accent)}
  .stat-lbl{font-size:10px;color:var(--ml-muted);margin-top:3px}
  .contact-card{background:var(--ml-surface);border:1px solid var(--ml-border);border-radius:10px;padding:1.5rem;display:flex;flex-wrap:wrap;gap:1rem;align-items:center;justify-content:space-between}
  .contact-text .ct{font-family:var(--font-mono);font-size:14px;color:var(--ml-text)}
  .contact-text .cs{font-size:12px;color:var(--ml-muted);margin-top:3px}
  .contact-links{display:flex;gap:8px;flex-wrap:wrap}
</style>

<div class="wrapper">

  <div class="terminal-bar">
    <div class="dot dot-r"></div>
    <div class="dot dot-y"></div>
    <div class="dot dot-g"></div>
    <span class="terminal-title">tushar@portfolio ~ model.py</span>
  </div>

  <div class="hero-card">
    <h1>Tushar Baghel<span class="cursor"></span></h1>
    <div class="tagline">
      <span class="hl">AI/ML Engineer</span> · B.Tech CSE (AI-ML) · Anand Engineering College
    </div>
    <div class="badge-row">
      <span class="badge badge-p">3rd Year · AKTU</span>
      <span class="badge badge-y">Research · XAI · Computer Vision</span>
    </div>
    <div class="links-row">
      <a href="https://github.com/TUZHAR-404" class="link-btn link-btn-a" target="_blank">
        <i class="ti ti-brand-github" aria-hidden="true"></i> github.com/TUZHAR-404
      </a>
      <a href="https://www.linkedin.com/in/tushar-baghel05/" class="link-btn link-btn-b" target="_blank">
        <i class="ti ti-brand-linkedin" aria-hidden="true"></i> linkedin/tushar-baghel05
      </a>
      <a href="mailto:tusharbaghel05@gmail.com" class="link-btn link-btn-b">
        <i class="ti ti-mail" aria-hidden="true"></i> tusharbaghel05@gmail.com
      </a>
    </div>
  </div>

  <div class="stats-row">
    <div class="stat-box"><div class="stat-num">6+</div><div class="stat-lbl">Projects</div></div>
    <div class="stat-box"><div class="stat-num">2</div><div class="stat-lbl">Internships</div></div>
    <div class="stat-box"><div class="stat-num">2×</div><div class="stat-lbl">SIH Qualifier</div></div>
    <div class="stat-box"><div class="stat-num">XAI</div><div class="stat-lbl">Research Focus</div></div>
  </div>

  <div class="section-label">// projects</div>

  <div class="grid2">
    <a href="https://github.com/TUZHAR-404/NEXT-GEN" class="project-card" target="_blank">
      <div class="proj-head"><div class="proj-name">NEXT-GEN</div><span class="proj-lang">Jupyter</span></div>
      <div class="proj-desc">Explainable deep learning pipeline for COVID-19 chest X-ray classification using ResNet-50 & ViT-B/16 with 6 XAI methods and novel RA-AOPC metric.</div>
      <div class="proj-tags"><span class="proj-tag">ResNet-50</span><span class="proj-tag">ViT-B/16</span><span class="proj-tag">XAI</span><span class="proj-tag">RA-AOPC</span></div>
    </a>
    <a href="https://github.com/TUZHAR-404/Drone-Detection-System" class="project-card" target="_blank">
      <div class="proj-head"><div class="proj-name">Drone Detection System</div><span class="proj-lang">Python</span></div>
      <div class="proj-desc">Real-time aerial drone detection pipeline using YOLOv5 and OpenCV. 80% precision on live video feeds.</div>
      <div class="proj-tags"><span class="proj-tag">YOLOv5</span><span class="proj-tag">OpenCV</span><span class="proj-tag">Computer Vision</span></div>
    </a>
    <a href="https://github.com/TUZHAR-404/Disaster-Alert-System" class="project-card" target="_blank">
      <div class="proj-head"><div class="proj-name">Disaster Alert System</div><span class="proj-lang">Python</span></div>
      <div class="proj-desc">Full-stack real-time disaster alert platform with live environmental data APIs, safe shelter navigation, and responsive web UI.</div>
      <div class="proj-tags"><span class="proj-tag">Streamlit</span><span class="proj-tag">FastAPI</span><span class="proj-tag">Maps API</span></div>
    </a>
    <a href="https://github.com/TUZHAR-404/Mis-Information-Trend-Detection-Dashboard" class="project-card" target="_blank">
      <div class="proj-head"><div class="proj-name">Misinfo Trend Detector</div><span class="proj-lang">Python</span></div>
      <div class="proj-desc">Gen AI Hackathon project — dashboard for detecting and visualizing misinformation trends using generative AI techniques.</div>
      <div class="proj-tags"><span class="proj-tag">Gen AI</span><span class="proj-tag">NLP</span><span class="proj-tag">Dashboard</span></div>
    </a>
  </div>

  <div class="section-label">// experience</div>

  <div style="margin-bottom:2rem">
    <div class="exp-row">
      <div class="exp-top">
        <div>
          <div class="exp-role">Data Analyst Intern</div>
          <div class="exp-co">Accenture (Virtual)</div>
        </div>
        <span class="exp-date">Oct 2024 – Dec 2024</span>
      </div>
      <ul class="exp-bullets">
        <li>Performed data cleaning, visualization, and interpretation using Excel and Python.</li>
        <li>Derived actionable insights from real-world analytics workflows.</li>
      </ul>
    </div>
  </div>

  <div class="section-label">// tech stack</div>

  <div class="skills-grid">
    <div class="skill-group">
      <div class="skill-group-name">Languages</div>
      <div class="skill-pills"><span class="skill-pill">Python</span><span class="skill-pill">C</span><span class="skill-pill">SQL</span></div>
    </div>
    <div class="skill-group">
      <div class="skill-group-name">ML / AI</div>
      <div class="skill-pills"><span class="skill-pill">Scikit-learn</span><span class="skill-pill">XGBoost</span><span class="skill-pill">OpenCV</span><span class="skill-pill">YOLOv5</span><span class="skill-pill">SMOTE</span></div>
    </div>
    <div class="skill-group">
      <div class="skill-group-name">Frameworks</div>
      <div class="skill-pills"><span class="skill-pill">FastAPI</span><span class="skill-pill">Streamlit</span><span class="skill-pill">Pandas</span><span class="skill-pill">NumPy</span></div>
    </div>
    <div class="skill-group">
      <div class="skill-group-name">Research & XAI</div>
      <div class="skill-pills"><span class="skill-pill">ResNet-50</span><span class="skill-pill">ViT-B/16</span><span class="skill-pill">GRAD-CAM</span><span class="skill-pill">LIME</span><span class="skill-pill">SHAP</span></div>
    </div>
    <div class="skill-group">
      <div class="skill-group-name">Data & DB</div>
      <div class="skill-pills"><span class="skill-pill">PostgreSQL</span><span class="skill-pill">EDA</span><span class="skill-pill">Excel</span></div>
    </div>
    <div class="skill-group">
      <div class="skill-group-name">Tools</div>
      <div class="skill-pills"><span class="skill-pill">Git</span><span class="skill-pill">GitHub</span><span class="skill-pill">Jupyter</span><span class="skill-pill">Colab</span></div>
    </div>
  </div>

  <div class="section-label">// leadership</div>

  <div style="margin-bottom:2rem;display:flex;flex-direction:column;gap:8px">
    <div class="exp-row" style="border-left-color:#f59e0b">
      <div class="exp-role" style="font-size:12px">Technical Executive · Google Developer Group (GDGOC), Sharda University Agra</div>
    </div>
    <div class="exp-row" style="border-left-color:#f59e0b">
      <div class="exp-role" style="font-size:12px">Team Lead · Smart India Hackathon — Advanced to first round in both SIH iterations</div>
    </div>
    <div class="exp-row" style="border-left-color:#f59e0b">
      <div class="exp-role" style="font-size:12px">Team Lead · NASA Space Apps Challenge — International innovation competition</div>
    </div>
    <div class="exp-row" style="border-left-color:#f59e0b">
      <div class="exp-role" style="font-size:12px">Team Member · AI & Cybersecurity Cell — 1+ year, security protocols & initiatives</div>
    </div>
  </div>

  <div class="section-label">// contact</div>

  <div class="contact-card">
    <div class="contact-text">
      <div class="ct">Open to ML Research & SDE roles</div>
      <div class="cs">India · Remote · Available for opportunities</div>
    </div>
    <div class="contact-links">
      <a href="mailto:tusharbaghel05@gmail.com" class="link-btn link-btn-a">
        <i class="ti ti-mail" aria-hidden="true"></i> Email
      </a>
      <a href="https://github.com/TUZHAR-404" class="link-btn link-btn-b" target="_blank">
        <i class="ti ti-brand-github" aria-hidden="true"></i> GitHub
      </a>
      <a href="https://www.linkedin.com/in/tushar-baghel05/" class="link-btn link-btn-b" target="_blank">
        <i class="ti ti-brand-linkedin" aria-hidden="true"></i> LinkedIn
      </a>
    </div>
  </div>

  <div style="text-align:center;margin-top:2rem;font-family:'JetBrains Mono',monospace;font-size:11px;color:#2d3f54">
    // model trained on curiosity · deployed with intent
  </div>

</div>
