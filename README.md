<title>Abdullah Hasni · Flow Field</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Sora:wght@500;700;800&family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap">
<style>
/* Layout: full-bleed live flow-field hero with fluid portrait, then a ledger of publications, conferences, projects, certifications */
:root{
  --abyss:#060d18; --deep:#0b1a2c; --panel:#0e2236; --line:#1d3a55;
  --cyan:#45d6e6; --foam:#c8f4ff; --text:#dbe8f2; --muted:#8aa4ba; --gold:#e8c46a;
  --f-display:"Sora","Segoe UI",system-ui,sans-serif;
  --f-body:"IBM Plex Sans","Segoe UI",system-ui,sans-serif;
  --f-mono:"IBM Plex Mono",ui-monospace,Menlo,Consolas,monospace;
  color-scheme:dark;
}
*{box-sizing:border-box}
body{background:var(--abyss);color:var(--text);font-family:var(--f-body);font-size:15px;line-height:1.6;margin:0}
a{color:var(--cyan)} a:focus-visible,button:focus-visible{outline:2px solid var(--foam);outline-offset:3px}
.hero{position:relative;overflow:hidden;background:radial-gradient(ellipse at 72% 45%,#0f3550 0%,var(--deep) 45%,var(--abyss) 100%);min-height:600px}
#flow{position:absolute;inset:0;width:100%;height:100%;display:block;cursor:crosshair;touch-action:none}
.hero-inner{position:relative;z-index:1;max-width:1240px;margin:0 auto;padding-block:72px 64px;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));pointer-events:none;display:flex;flex-direction:column;gap:18px;max-width:1240px}
.hero-inner>*{max-width:560px}
.eyebrow{font-family:var(--f-mono);font-size:13px;letter-spacing:.14em;text-transform:uppercase;color:var(--cyan)}
h1{font-family:var(--f-display);font-weight:800;font-size:clamp(40px,6.4vw,76px);line-height:1;margin:0;letter-spacing:-.02em;text-wrap:balance;text-shadow:0 2px 24px #060d18}
h1 span{display:block;color:var(--cyan)}
.roles{color:var(--muted);font-size:16px;margin:0;text-shadow:0 1px 12px #060d18}
.stats{display:flex;flex-wrap:wrap;gap:28px;font-family:var(--f-mono);font-variant-numeric:tabular-nums}
.stats div{display:flex;flex-direction:column}
.stats b{font-family:var(--f-display);font-size:28px;color:var(--foam)}
.stats small{color:var(--muted);font-size:12px;letter-spacing:.08em;text-transform:uppercase}
.links{display:flex;flex-wrap:wrap;gap:10px;pointer-events:auto}
.links a{font-family:var(--f-mono);font-size:13px;text-decoration:none;color:var(--foam);border:1px solid var(--line);background:#0b1a2ccc;padding:8px 14px;border-radius:999px}
.links a:hover{border-color:var(--cyan)}
.hint{font-family:var(--f-mono);font-size:12px;color:var(--muted)}
.eq{position:absolute;right:max(16px,env(safe-area-inset-right,0px));bottom:16px;z-index:1;font-family:var(--f-mono);font-size:12px;color:#5a7a94;pointer-events:none}
main{max-width:1240px;margin:0 auto;padding-block:56px 80px;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));display:flex;flex-direction:column;gap:64px}
section{display:grid;grid-template-columns:220px 1fr;gap:32px}
section>header{position:relative}
section h2{font-family:var(--f-display);font-size:24px;margin:0;line-height:1.2;text-wrap:balance}
section h2+p{color:var(--muted);font-family:var(--f-mono);font-size:12px;margin:6px 0 0;letter-spacing:.06em;text-transform:uppercase}
.list{display:flex;flex-direction:column;min-width:0}
.item{display:grid;grid-template-columns:1fr auto;gap:4px 24px;padding-block:18px;border-top:1px solid var(--line)}
.item:last-child{border-bottom:1px solid var(--line)}
.item h3{font-size:16px;font-weight:600;margin:0;color:var(--foam);line-height:1.4}
.item .when{font-family:var(--f-mono);font-size:12px;color:var(--cyan);white-space:nowrap;font-variant-numeric:tabular-nums}
.item .venue{grid-column:1/-1;color:var(--muted);font-size:14px}
.item p{grid-column:1/-1;margin:4px 0 0;font-size:14px;max-width:72ch}
.tag{display:inline-block;font-family:var(--f-mono);font-size:11px;color:var(--gold);border:1px solid #5a4a22;padding:1px 8px;border-radius:4px;margin-left:8px;vertical-align:2px}
.kv{font-family:var(--f-mono);font-size:12px;color:var(--muted);grid-column:1/-1;margin-top:6px}
.certs{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:1px;background:var(--line);border:1px solid var(--line);min-width:0}
.cert{background:var(--abyss);padding:18px}
.cert h3{font-family:var(--f-mono);font-size:12px;letter-spacing:.1em;text-transform:uppercase;color:var(--cyan);margin:0 0 8px}
.cert ul{margin:0;padding-left:16px;font-size:14px;display:flex;flex-direction:column;gap:6px}
.cert li span{color:var(--muted)}
footer{border-top:1px solid var(--line);padding-block:24px;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));text-align:center;font-family:var(--f-mono);font-size:12px;color:var(--muted)}
@media (max-width:820px){
  section{grid-template-columns:1fr;gap:16px}
  .hero{min-height:860px}
  .hero-inner{padding-block:40px 380px}
}
</style>

<div class="hero">
  <canvas id="flow" aria-label="Portrait of Abdullah Hasni drawn in water particles. Click or drag to stir the flow."></canvas>
  <div class="hero-inner">
    <div class="eyebrow">Mechanical Engineer · NED UET Karachi</div>
    <h1>Abdullah Hasni<span>Engineering flow.</span></h1>
    <p class="roles">Sustainable engineering · Clean energy systems &amp; net zero · Aerospace &amp; propulsion · Machine learning &amp; Bayesian UQ · Human-in-the-loop systems</p>
    <div class="stats">
      <div><b>2</b><small>Q2 journal papers</small></div>
      <div><b>10+</b><small>Conferences</small></div>
      <div><b>12,000 N</b><small>Turbojet thrust</small></div>
      <div><b>3.01</b><small>CGPA · Top 10%</small></div>
    </div>
    <div class="links">
      <a href="https://hasni-2002.github.io/Hasni_PhD/" target="_blank" rel="noopener">Portfolio ↗</a>
      <a href="https://github.com/Hasni-2002" target="_blank" rel="noopener">GitHub ↗</a>
    </div>
    <div class="hint">Click or drag on the water to stir it. It settles back into place.</div>
  </div>
  <div class="eq">Re = ρuL/μ · ∇·u = 0 · ω = ∇×u</div>
</div>

<main>
  <section id="publications">
    <header><h2>Journal publications</h2><p>Peer-reviewed</p></header>
    <div class="list">
      <article class="item"><h3>Twin turbojet engine: experimental and computational optimization of twin-turbocharged cross-dual tubular turbojet</h3><span class="when">May 2025</span>
        <div class="venue">International Journal of Aeronautical and Space Sciences · Springer Nature <span class="tag">Q2 · Lead author</span></div>
        <p>12,000 N thrust (3.3% CFD deviation), SFC of 0.047 kg/N·h, supersonic performance at Mach 1.75–1.8 with stable combustion at 2400–2500 K. High-fidelity CFD with residuals ≤10⁻⁴; optimized 30–60° swirler design (K = 1.3).</p></article>
      <article class="item"><h3>Chemical Mechanical Polishing: velocity anisotropy and slurry hydrodynamics with machine learning</h3><span class="when">Feb 2026</span>
        <div class="venue">Jordan Journal of Mechanical &amp; Industrial Engineering <span class="tag">Q2 · Lead author</span></div>
        <p>A kinematic-ML framework showing a 71/59 RPM ratio maximizes material removal rate (62.36 nm/min). Random Forest regression identifies RPM ratio as the main efficiency driver. Results support sub-5 nm planarization and HBM manufacturing.</p></article>
      <article class="item"><h3>Transferable digital twin-integrated explainable ML for least-cost decarbonization of existing hydrogen production</h3><span class="when">In review</span>
        <div class="venue">A. Hasni, H. Ahmed, S.M. Raza, S.M.U.A. Siddiqui, M. Junaid, M.H. Qureshi · Int. J. Hydrogen Energy (manuscript)</div></article>
    </div>
  </section>

  <section id="conferences">
    <header><h2>Conferences &amp; talks</h2><p>Papers, posters, invited</p></header>
    <div class="list">
      <article class="item"><h3>Resilient refinery hydrogen for global decarbonization</h3><span class="when">2026</span><div class="venue">Oxford Energy Day · Oxford Energy Research Network, University of Oxford <span class="tag">Judged poster</span></div></article>
      <article class="item"><h3>SMR hydrogen decarbonization with exergy analysis, explainable AI and carbon capture</h3><span class="when">Jan 2026</span><div class="venue">15th International Mechanical Engineering Conference · GetInnovative4Impact, European Union <span class="tag">Gold · Best Paper</span></div>
        <p>Refinery-scale SMR-PSA exergy analysis at ~39 bar, 800–900 °C. 99.9–99.999% hydrogen purity via XGBoost + SHAP with HFMM membranes for CCS-based CO₂ capture.</p></article>
      <article class="item"><h3>Integrated experimental and computational optimization of twin turbocharged turbojet engines</h3><span class="when">Apr 2025</span><div class="venue">14th International Mechanical Engineering Conference · GetInnovative4Impact, European Union <span class="tag">Young Research Prodigy</span></div></article>
      <article class="item"><h3>Digital twin of an operating SMR-PSA unit</h3><span class="when">Oct 2026</span><div class="venue">FORGE 2026 · Ghulam Ishaq Khan Institute <span class="tag">2nd · Oral</span></div>
        <p>60–64% of stack CO₂ sits in high-pressure syngas, recoverable at US$119/t abated, half the cost of 90% capture.</p></article>
      <article class="item"><h3>Exergy-ML framework for in-situ SMR decarbonization vs. green hydrogen</h3><span class="when">Jun 2026</span><div class="venue">EU-CONEXUS Smart Sustainability Conference · Athens, Greece</div></article>
      <article class="item"><h3>Syngas CO₂ recovery and levelized cost of hydrogen</h3><span class="when">Oct 2026</span><div class="venue">GRID 2026 · Karachi School of Business &amp; Leadership</div><p>Syngas CO₂ recovery raises the levelized cost of hydrogen only from US$1.92 to US$2.53/kg, against US$243/t for 90% capture and US$279/t for electrolysis.</p></article>
      <article class="item"><h3>XGBoost-SHAP surrogate on 1,500 scenarios (R² 0.9898)</h3><span class="when">Nov 2026</span><div class="venue">IMC 2026 · University of Engineering and Technology, Lahore</div></article>
      <article class="item"><h3>Transferability of a 20,126 kg/h SMR plant</h3><span class="when">2026</span><div class="venue">IC-WEES 2026 · NUST School of Chemical and Materials Engineering</div></article>
      <article class="item"><h3>Twin turbojet engine applications and combustion efficiency</h3><span class="when">Jan 2025</span><div class="venue">Asian Materials and Design Engineering Symposium · Nanyang Technological University, Singapore <span class="tag">Invited speaker</span></div></article>
    </div>
  </section>

  <section id="projects">
    <header><h2>Research projects</h2><p>Design · CFD · ML</p></header>
    <div class="list">
      <article class="item"><h3>Twin turbojet engine development</h3><span class="when">NED · NGRI</span><p>Led design, CFD and testing of a twin turbojet, focusing on combustion optimization, swirler design and sustainable materials.</p><div class="kv">SolidWorks · Ansys · Fusion 360 · Python</div></article>
      <article class="item"><h3>Grey-to-blue/green hydrogen with CCS optimization</h3><span class="when">National Refinery</span><p>Decarbonization strategies for hydrogen pathways using ML-driven modelling and exergy analysis for industrial-scale emissions reduction.</p><div class="kv">Ansys · COMSOL Multiphysics · SU2 · Python · C++</div></article>
      <article class="item"><h3>Digital twin of an operating SMR-PSA hydrogen plant (HPU-305)</h3><span class="when">National Refinery</span><p>3D digital twin of a 12,838 Nm³/h unit; simulated syngas to PSA (904.5–908.2 kmol/h) tracked the plant balance (906.38 kmol/h).</p><div class="kv">SolidWorks · Ansys · COMSOL · Python · C++</div></article>
      <article class="item"><h3>Computational and experimental analysis of semiconductor CMP</h3><span class="when">NED</span><p>CMP velocity anisotropy and slurry flow with ML for predictive surface modeling.</p><div class="kv">Kinematic-ML · Random Forest regression</div></article>
      <article class="item"><h3>Smart manufacturing and predictive maintenance</h3><span class="when">Amreli Steels</span><p>3D CAD models for roller cutting tables, Power BI dashboards and a predictive maintenance system with RAG.</p><div class="kv">3D CAD · Power BI · LangChain · SQL/NoSQL</div></article>
      <article class="item"><h3>CFD and ML gas-flow monitoring</h3><span class="when">National Refinery</span><p>Predictive maintenance model with 65% accuracy, saving PKR 40 million in fuel and maintenance costs and raising plant profitability by 12%.</p></article>
      <article class="item"><h3>Energy management command center and OT approval flow</h3><span class="when">Getz Pharma</span><p>3D dashboards for utility bills and KPIs, plus a paperless overtime approval system with Outlook notifications.</p><div class="kv">three.js · WebGL · R3F</div></article>
      <article class="item"><h3>IoT automated water-level detection and suction</h3><span class="when">NED</span><p>Sensor and relay-based detection and suction system programmed in C.</p></article>
    </div>
  </section>

  <section id="certifications">
    <header><h2>Certifications</h2><p>Courses &amp; credentials</p></header>
    <div class="certs">
      <div class="cert"><h3>SOLIDWORKS · Dassault Systèmes</h3><ul><li>CSWA Design Associate <span>2026</span></li><li>CSWP Design Professional <span>2026</span></li><li>Sustainability, Additive Manufacturing, Weldments, Surfacing, CAM, Simulation, Flow Simulation</li></ul></div>
      <div class="cert"><h3>Sustainability &amp; energy</h3><ul><li>Applied Sustainability Engineering <span>CU Boulder &amp; Siemens</span></li><li>CCSx: Carbon Capture and Storage <span>U. Edinburgh, edX</span></li><li>Supply Chain Sustainability <span>Airbus</span></li></ul></div>
      <div class="cert"><h3>Engineering &amp; manufacturing</h3><ul><li>Semiconductor Fabrication 101 <span>Purdue · UT Austin · Intel</span></li><li>Thermal Conductivity &amp; Capacitance <span>Ansys</span></li><li>Combustion Processes <span>Schneider Electric</span></li><li>Vibration Analysis ISO 18436-2 Cat I <span>Istec</span></li><li>CAD/CAE Modeling <span>ASME</span></li></ul></div>
      <div class="cert"><h3>AI, data &amp; computing</h3><ul><li>Uncertainty Quantification <span>Johns Hopkins</span></li><li>AI Infrastructure &amp; Operations <span>NVIDIA</span></li><li>Industrial AI Fundamentals <span>Aspen Technology</span></li><li>OpenCV · PyTorch · TensorFlow Keras <span>OpenCV University</span></li><li>MATLAB Onramp <span>MathWorks</span></li><li>Generative AI Application Developer, Top Performer <span>Pak Angels, Silicon Valley</span></li></ul></div>
      <div class="cert"><h3>International seminars</h3><ul><li>Aero &amp; Control Seminar <span>Imperial College London</span></li><li>Additive Manufacturing of Metallic Alloys <span>The Welding Institute</span></li><li>Enhanced Geothermal Systems <span>Clean Air Task Force</span></li><li>Electric Propulsion <span>Horizon Europe DEEP-PPU</span></li></ul></div>
      <div class="cert"><h3>Project management &amp; language</h3><ul><li>Foundations of Project Management <span>Google</span></li><li>Generative AI for Project Managers <span>PMI</span></li><li>IELTS 7.5 (CEFR C1) <span>IDP</span></li><li>Goethe-Zertifikat A1 <span>Goethe-Institut</span></li></ul></div>
    </div>
  </section>
</main>
<footer>Abdullah Hasni · Mechanical Engineer · Karachi, Pakistan</footer>

<script>
(()=>{
const cv=document.getElementById('flow'),ctx=cv.getContext('2d');
const reduce=matchMedia('(prefers-reduced-motion: reduce)').matches;
let W,H,DPR,P=[],A=[],mouse={x:-1e4,y:-1e4,down:false,vx:0,vy:0},vort=[];
const img=new Image();img.src='data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAQDAwMDAgQDAwMEBAQFBgoGBgUFBgwICQcKDgwPDg4MDQ0PERYTDxAVEQ0NExoTFRcYGRkZDxIbHRsYHRYYGRj/2wBDAQQEBAYFBgsGBgsYEA0QGBgYGBgYGBgYGBgYGBgYGBgYGBgYGBgYGBgYGBgYGBgYGBgYGBgYGBgYGBgYGBgYGBj/wAARCAE9ANIDASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtRAAAgEDAwIEAwUFBAQAAAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRolJicoKSo0NTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWWl5iZmqKjpKWmp6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3+Pn6/8QAHwEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL/8QAtREAAgECBAQDBAcFBAQAAQJ3AAECAxEEBSExBhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6/9oADAMBAAIRAxEAPwD3kdaWkHWlqSh6/dpaRfu0tBEkFKKUAZpcCgVxR0pGdI0MkjKiL1ZjgD8awvGPizTfBPg678RaqHaC3XiNPvSMeij3NfEnxK+PHjLxxPPYi4Om6UzfLZ27YOPRmHJoFufYPif4x/D3wm5j1DX4JZgMmK2PmN+leM+NP2tbY6PLa+DtLkS7bI+1XPIQeoHevk15JJFJLE46mosZFNIdju774r+N7m6a8Pi3VTcTMSwExCj8BxWzY/tA/Ea28M/2FJqnnxKytHPIMyIQc9R1H1rzi0EEsT28yEN1Rx1FRPbNGwIdQCcfN3qgse9T/ta/EKVrVLW00+AxqBJti3eafXB6ZrobL9sPxEFEN94VsHlx95XZcn6V842mn+ZJ84KN0AYZU/iKvm2jiBN5bySxp3Qgso9R6ipsVY+nNL/au1ATCTV/DVtJbE9LeQrIo+h61614M+N3gTxtcRWVnftZ38pIW0uxsYkeh6GvgdpbJ4N8UrSoR8roNrKfSm213KpULMS6fMssZwTjuO4IosFj9PsDtRt96+XfhD+0TPFdWvhXx3IHTKwW+qHuewk/TmvqFHSSNXjYMrDIYHIIpk2EI56U3b7VLim96CSOlBp20elIQBSsAmKSlzzRx1qlIAxRj3ozzQaOYBaKbRU3ApDrS0maWkbD1+7S0i9KeOlBL1FHWlpB1rzr4z/EO1+H/wANLu7WZf7RuFMNpFnkuR976AUEtHzh+0r8UJvE3jF/Cek3OdJ01sSbGyJpu5P06V4IoLv8ylmPSpjI89y88qvJI7F3YHJJJyaulVtFjvRE2wdQRyKCkhLfS5ZLcSLHmNjjOe9M/sqVOWUKynDIffuKnTU7hkaOJhJA5yY27e1aNno+sX5B0qO6IJ+4/wAwH4mlKaS1LhBzdooxxp5ikWRnVl6YHUGtIwad9k8y5klkiIGMfMR9R1Feh+HfhD4i1UL/AGirxqx5OM7a7m1+AdnboVlvpHB/vDpXPPF047s7KeXVp9D5zkOlpkWU89q3YjJQ/UdqLbVruO5WOWb7pyD1/Kvb9S+BEKO5s7vJz0IxmuP1j4NaxaSBrdTIo646mnDFU31Cpl1aG6PPLmdWl861CLM3DAD5ZPqOxplvKi3Ec0K7CTkr6N6fiK1NS8Ha1pytJNZyKq98VhsJIWZnGDjn610RkpapnHOEoO0kbUrKR52CFK5BAr6b/Z4+NUjyxeB/FV6CnCWF3KeSTwIyf5V80QSpcaI8RHzxsHXv8p61Shmm0/VEkjldGRgyOp5U9QRTIZ+pGMdRSEc9K81+CfxIHxA+H8JvmUavZqIrlQMbwOA/4/zr0ymTYbj2prVIelRt0ppCG4zSYPoaWnUOIhmD6GjB9DT6M1NgGbaKdn2oo0AoheetOC0inmnikasAOKcBxSU4dKL3JbsA2jJckDHavgz49eKbvXPiFqEdzdK8EFwUhjjfcuBxnHY19q+NtZXw/wDD7VtXY48i3YjjPJGB+tfnT4paO51c3SSJIXJLFBgbief50CWpX06FjbtKkWHbO1yfSi1t9QuLs2ytJKXOMEHj3qbTLW4l8qO3Yh3O0cZ619B/D/4cQRJBc3qhpsbmLDrXPXrKkrs78JhZV5WRy/gX4LzX8sd5qTeXERnBHJr37QfBumaNaJBb2seB/EVHNa1lbJbxJBGoVR6CtaFEA5rxquIlUZ9PhsJCitFqQR2gRMKqj6DFMe0J7itNY0I5oMae9YNNnXojn59OVjkqAPYVl3llhm9uhrrJkAOBWZeRD5jTRWjPOda0u3mjZZLcNn1GRXi/jPwNBKJJrOMRk5zgV9Damgf5K4nVLZCzBgCD1FdeHqtOx5+Mw0JxbaPmJra60i8RZwTjKk9ip4x+tPvk8uAqhDEEoGxk47H616p4t8KJeWcklvFlsZwo715JJC1vdSw3OY9nUNnk5r24S5j5OrSdN2PZ/gD4h1Sw8eaZcwXC29vK621yWbHmLz279q+6cqeV6HkV+aunMbBre7sZzYys+5IS2GXjJ3D046193fB3xdJ41+EWmazNEI5gDBIuc/MnBP0rUwkjuj0phGaeelNoJG7felxS0UAJik2+9O70uKllcozb70U/FFKwrGav3qfTF+9T6Roxw6U7tTR0pQaCWcf8UbO8v/hXq1vZsoPklnVujqOSK/PXW4IRqbJA21N2cDovtX6QeMLKbUfAOsWUH+tltJFX67TX5u3ELJfyRyZBViCD25oegR3O8+GGgpf+KbWW7GUiO7b1FfU+lKEjXaMADFfN3wnnjg1ZQ78vgAGvpPTcfZ+OmOK8XHy94+oyn4DZiIDg8VeQ9KoRRs5BxxWlFAWAxxivPVz2m7Dw5ApfMGOal+zcbmbP0qNo9pxWliOYqzv82M81RudzBsA9K0Jotx4/lVZ4ypK9qTRSkcnqAOCcVx+pREsT2r0jULdSu8L161xuq2w3sFHBq6bszOqro5i0gE1x5TLuzXjnxF0SG28TzSRx7A7An8a9xsUEepLkclsVwXxe0xrbUEk8rKSLndj24/nXvYeV43Pk8dG0zxm0gaS9+1AkBDgEknIr7V/Zae4Hwv1CCVcQpeloj/vKCa+O7a32WyMAAudpHqetfX37K080nw41SBiPLjvflGcnJXk103POZ70elNNPPSmEUyLCUUUUCW4UUUUmaXCiiikTzGcvWn0xfvU+pKdxw6UDrQOlA60DFZVdGRxuVgQR6ivzr8a6fa23xJ1yG3Ty4Uu5UVT2w3av0Vr4h+P3h5tB+MV3LCEEV0PtQOO7dRRIaML4eQPL4rtY4lxtYA96+rNMtyI1THTrXhvwR0JZLCbWpY8sX2qSOQfWvTNe+I+i+Fg1lEWur9R9yMZCfX/CvFxcXUnZH02XyjSpc0j0iC3X5VAIFX40UDivm+b4ueOL4vFo9lJITkhUjLY96y7fWvi1qd6TPcahagtkl/lGM+npWccNy7s6XjebSKPqfjGKgkTJ6V5joOs+JLXTVS8uDPKuDhj96u8stSN1bq7AgkZIqGrG0W5K5cdQOTxVSaSJSSzAD1NZWt62LNivJGK8217xPNfRPbxzmPJOcNg0ox5i+blR2GueNPD2mIyXN0CwzkJzXHnx14S1V2W31FVfnKyjYRXJf8INHrUnnTXcoJHGW6U2b4M6cls8k2rM3cbSOPyreNOmviZxzq12/dRvJrWlS6skUF7GzE5XDdTXReMPCn/CU+DkmjANxEnBx1wOleHav8N77TrhZtL1IHByozlq9u+DOraxP4el0bXEeQxcxytzkehr08NZK0WeNjOZv31Y+ZryzazjdWyrCU/L2HavqT9lSK4TwxrLMD5DSrtI6bh1/mK8W+LOhjRPH2pWyR4hnAuIuMDB64/Gvon9mSzaD4QSTupDS3bckdgAK6bnmSVj2crx1ppGBUp6c1G1WTIYetJmlPWkoMtQopAeaWhlJhRRRUWKM5fvU+o809aRbHDpSjrik4oAw+aZI+vmf9qnSsX2gaoIxskEkMjYySQAQK+mh0r50/aA1uTXNBh0iTSJIDa3mROz4YcEdMdDUVJRitTWjSlNu3QrfDWwntPhPaxwnZNOrOCw6E9KWDwd4d0gG/1eT7TKT87ufvE+1dZoFkLbw3YWkWB5dug/8dFc74z0HUL4j7NI645yD0+leHUqe+7M+soULUtVclTxt4a0graR/YrZpCFiiMZeVyeg2r0P1rjr/wCJrajfzQ6bNuWNyjfuGXBBwc+ldbF4U8J3PgWHRntZrS9hk80X33pGfHJJPJqHw94c0/wvbT2umwLdyTEgyyRbhgnnAP8AOtoqklq7mL9u52SsiXw/qV1qMHmqBuUZytd1pM7m0UsuCOCKzNO0ySNXu5Y0ikZcGOKNUX64FbFpB5cQCknJ3Vy1Wk9D06EG1qc14vm8u2lKL0Ga8etBc3WuqD83zbtp6HNe4+KbZJLFxjkjrXkUdo9prhI4Gcj3rSkrpsxxStJHVaBoFx4k1qTT9Mmgu5YBmWaeQpDEfRFH3ua4Pxjq/jWw1iPRFjgWeN5EudtptRcNhdrZyxI/KvQLZiqrPbIkb4xlRg5/CqGqf2lcXYumceaowHZdzfma3hUgt0cdXD1Ju6lY4C9fXvDv2a41so0dwCElhcny2wOHQ84zxmvQ/AnitYZQrIsJc4dRyK5xra4muJDqCi4Mg27mGeKk0zTRZ3haP5EB3AHnHtXTGrG/unnVKFSzUjoPjno8V3o+n+IYsl4z5D+m1uR+tU/h38c5fDngy18PaNocTW9kWkvbu6c4JJ52gV2XiGBNb+Fd9A43OsHmqPdea8V0+zsLL4Z61aRJvvknhkmlI6hm+6PpmuuUmldHHSpKc7SPtvQ9UTWvDllqqJsW6iWUL6ZGautXL/Da9TUPhXos6IF22yxke6jFdQ1ax1VzhqLlk0Rt1opT1pKoysMJ460mfegj5abTQIdn3optFMZSxjmnK2M8U3NKorE2HZzTxn1po604U2Roh4JxXkfxmsra90meeRQWiaNQ3q2e9etjpXlvxPsWm0fUlcnYqG5XjuMVyYp+4vU9HLrSqP0IdIXaI0zkBQP0rVa2WUfMAR71iaFMJYIXHG5V/kK6pEBUdxXhVF7x9fRa5LGd/ZlueSv5U6PTE3jy1P4GtdI1bqg/KrKw7PQD0poUrGabRY4iGABFRRjjAP5Vcv3VLFypyTwPrVOyjddqsRuPapabNabsrmX4igLaWzBctivKtVTyJI5HXBHU+1e2+ILAro5xyxXOBXlGp2H222dG44xXZh9LpnFjnezRb0kJcWaug6+lax0szJhlByOuK4/wfqDaRrf9gagQ5PzxSHuD2r122hjkg3dPpWc1ZlU5KUTgbjw+VbOM1nSacsM2CD9a9C1K3CoQD2rkLtdsmKuk9UZ14+6zc0qJZvD88TLkGNkI9sGvnvw/LcXfjPV/DUib1vEkRR3DLyvP1Ar6F0OQjSpvl6K38jXhnhGCRf2htGuFtpGgmugjELwScgivX3R898Mrn2H4G0f+wPh3pWlFAskUC+YB/eIya3GPNOG0DavQU1iM8VvDax5lSXNJvuNPWmbuelKzEGmd60sZgW46UzNKRxTaEAuaKSimBSB55p461HkUoIrE2JF61IKgGM09SBQJokPSuP8AiFF5vh6RQvMkEkZwPauvBGetZuv2hvNFlRRuZQWA9eOaxrw5oNG+EqKnVTZ5F4Numn0W1lYcqm0j6cV3dvJ5iAjj2ry/wTcGH7VZMfmimYY9BmvSrQgfpXh1o2kfXYapeFjctkUDPeoNQvY4EI3YPrUJuyiHkDjtXNX082o6itrE+yMEGRvQVN9DdFy91FhpoukjEgjbdt9a5nSvE3ia51t57qxtE07ftVo5PnT3I75rq28iO3EYK7VGCPQVz95DYK3m2sKiUdSinAHqaIlydloa2q+KLZrImSeMqBnBPSvnXxh8QNUk1OSw0SaOK3WTLz9zz0Art/EzWeo3n2KBd7qvPl5AJ75rzmXw4kMrSHAAOACOmK7KCS3PMxcm7RWxY0K91TV/EttqFxK+2343Ebd5r6D8N6xJPaiKcYK8D3FfP1lqMdi4V9sbDjHavT/CHiS2uLYRsVDZxkUq8bu6KwtSNrNne6jchmOSMY9a4/UZiJQQVxWlc3fztggqa5vULrEoLgYH6VlS3RviHaFzqtFnxp1wOv7thx9KPg5oscsz37xbsXHmAsM7dvp+Jrm9M1XbDMrABdp6GvYvhhpsFh4AtpIyS8+ZGyMYJ7fSvagrny9epy3Z3HQVG1BPHSmMfWtUecLSd6buHrSZHPNUIU/dNMooyKpAFFGRRTAz6UUh6UA1iaEg6U7tUYPFLmgokU85p33uMVFuxT1anYhvU8N8Uaevhf4uzGNVjtdRTzUVV/76/Wur068V4kOetM+MWitc6PZeIIFHm6dL85/6Zt15+tc1pGrRvaBo5FLkhQleRjKVpXR9LlddOHK3qdpcOXQgcGuP1vW4fD4O1WkmYdj0rpbK7S4Ta52uDjaa57xPoP8AaUrJFJhnBUN/dz1rhi+567ba0MzS/F+n31nJ9p1GEPu+ZFOWUemK04da0Eo6IlzMrcM2CBjpWDZfD3TPDF7Ff2EO25KFZJ8btxPUMDwa7jw7rGoaa159psrbUYrh1kjxGE8gBcBABnIJGa3jCL6kpVFrY5Z7jwrpiloLOTfyfvnJ9q47VNYh1BmitdDzs5+SPJPuTXudzrNjdahFcT6PaJlCZN0GcHsBx+tcnrer3iancTWGmWFtC0BjU7erHPPat404rqZzdWW0D508T6hqNuXjbSAsjEYAGD64rT8DrqsIkluIBF5nzqM5KkDpXQalCLi/D3G+4ucjL7cDOMZArofD9miQh5Y1POcEUVJLlsjmjQaldm1E5OnJcynG4c1yut6nDFKw5Oeetb/iDUEtdHYINuBkGvKJbz7fforMzFjj8KjDwu9QxlflXKdppd35+lSiNd00h8tQO+TX1H4YsJNN8J2NrKQZFiXP5V89/Czw/Jq3jWziMbfZrMedIccAjoD+NfTR6V69NaXPmMTK7sIWwOlMJzQxNNzW1rHMLRRkUZFJgIabmgtTc0kx2HZopuaKLsdilSim5pcipKHUo6imgjFKCMigCSlUYNN3D1pQRV3Aiv7K31DTZ7G5RXimQoysM8GvlzxFa3PhjxRcaJeFl8iQSRyrkbkzwRX1SSPWuC+KPgpfFfhSae0jH9o2ql4mXq4HVa569LnidGGxCpTucJo2rq08awsH8wbt2ea7KB0mnjaQYIrxDwxraRybHGyWLjZ0IPeu+sNfV75JDLkEfMF7V4tWnyux9Th8RGcbnoUiI4KuoIPY1lTQvZStNaj5Dj5PT6VYtL1bqMHIzj86lliEybSSPpWUdGdzloYVxqeoTEhrVyBxndWZeRTXabWZUPua6S509QgKFsDk96zZLDBZw+R15rXmM+eXQ5CSwgjdlRQ8jN37U+Qx2MWx3CjFbk1vBHE0m0Buua838Va0sE7r5uCASM960gnN2Rz16iprme5T8U6v54FvFJ8vpWFo8KLcfaXkAK9F7k+1VZbn7YrXAYBF9Tkk1u+DYY9T1mPzLcCGFh9/of8A61ejShZI8CvW53dn1F8KdDTSfAEV28eLq9PnSMevsPwrtz92uf8ACGr2l3oyWCzRiaFQRHnBK+oHpW+zDHWuyKPJqfERtTCac/U1HnmqZMUOzRmkyKMioKEzSUpIxSZFNCYUUm4etFVYLlBck0/FAHNLWZYmccUoPNIetIOtMB+aevemDrT14BJpoA71jeKPE+meEPDFzrurShLeBScZ5duyj3NHijxTo3hDQZNW1m6WKJVJRM/NKf7qjua+Mfiz8V9T+Iutw2yhrXSYXzFa5+9/tMR1NO5HLqa3ikCbVV8YaePKh1L/AEp4QeFLc4rK0/xhPaXHmOzFs5AB6f8A1q1vhjeWmu+FLjw7fbHltiTEH/usf5DpXM+MPCt1pGos6wu8XqB0/wDrV5ujk4vc9tKcacalPY9r8IeL4pbZJJZhIS3zf7NelWepW09qs29eRnivjjRvEEul5VWbZyHUHrkdq9A0r4lGKwjhZwJMAqC2BxXPPD66HZQxycbTPouXULUgeXKpJIUisPUNVghLqjZIBrxyH4oQL9o3zEFznIbgGs29+IsUir5U5Zn4Y5yD6ip9hLsdDx1OOqZ3HiLxQLeNoxIScgEDsD3rx/xJq73d2JH28OVyeBx/jVbXPE01zMfmCAKQoznNczJevNGRcNvXcNvPIGP8a7qFLlWp42KxLqSNqPVpJUNtAyFSRlQuM11ej60+nzwWNqR5zYLsOdi+n1rzyKSRiTFHlgchqWXUZ9LQm3k23UnAbOCPet1q9DlWiuz1jWviVqWkeMF8R6PO+NFlhgcBvlmU8SKfUfNj8K+xfDuu2XibwrZa3YMDBcxCQDP3cjpX5yXknkeBprYsWaR1LOxyWbOSfr1r3L4Q/FKfwhpFhHdbp9NkQJNFnJGP4l9/aulKxyS11PrpqjPWqmj65pPiHSY9S0e8S5t5BwVPKn0I7GrhGDSZKdhpODRuz2pG600HFFgQ7dniijNFSVdMKKKKB3RVoqO4uILSIyXU8cKAZLSMFGK4bXfjJ8PdAV1udfhnmU48q3+c/pxU2NLo73ApDgDJ6Cvm/wAQ/tTwoHi8N6CZOCFmu2xg+uBXkfiH4zfEDxGzLc69JbQN/wAsLX92MemRzTsJs+2dS8S6Bo0Rl1TWLK0UDJ86ZVOPpnNeYeKv2j/B2jW8sWgF9Wux8qso2xA+u7vXx/PfXV5O0s8skpP3nkYsx/E0xeBxTSJOp8ZeO/EXjbWTf61fvIQf3cK8JH/uiuLZ8aqPYEmrbElKzUYNqkuDyABVcokze8P61c+H/EUGqWh+eNvmX++vcV9LWUmk+NPCUGpWOx1ddpzzhu6tXyxgH8K63wD40u/Buv8An/NNp8xC3Ntngj+8P9oVxYqg5rmjuj08BilSfJP4WdH4j+HrWs8smnx+VIT80Z6HntXGXXhjW4U+a1kbHPyDvX01cwWPiPSIdU0q5Sa3lTKyKc8eh9DWE9gFYi5thI3QMB2rghinHRnqVcvjP3onzbJp99Hw9tKDnGCKalpcpyEZSOle/XegWrhnS35PUFcVzs3hXMhZYgFJz05reOKTOWWWyvoeSGxu3OWUljWrY+HZ2AecMM/wjn869Mt/CsQfAUgnpuWsbxlq9v4Rs10+2VJNSlXdt/55D1b/AAq41nN8sSZ4SNGPNUOQ1Z7PQIQG2Gdl+WMHn6n2rj1uJbm/8+dizH9KbdSz3Vy9xcyvLK5yWbnNNj+QFjXfTp8u55Natz6R2L2rXBdIbUdM7iPwrqNKuCuiRRDPyrXDJIbu5edjwPlWumsJXSzVdx6VqYo9C8FfEfX/AATqouNMuiYGI823c5Rx9PWvpDw38fvBOtukGpXR0m5YdLgYQ/RulfFk0zKxIYgVG92ZYdpI3Kcj39qQrH6RWep6dqMAn0+9t7uMgEPDIHH6VaAB6Cvzm0PxdregXCz6ZqNzbbTn925HP06V7J4Z/aV8SWaqmrRQagoPLMNjY/CkJpn1rgUteRaF+0F4K1URpftNpszYB81dyZ+o7V6bpetaXrNotzpmoW91G3IaJwf0oJtY0KKTI9aKLD1Pzk1rxl4n8QTtJrGuX12T2eU4/IcVhs8jtkux+ppwjNPEVPQ1IgGPWnBM0/bhulTKFI4XBpWJZGqdlFSBOOmKeFprOq5Bzu9qdgGuBtNYtoS2pzvjAzitpzlCfaseMASCUHq5OfxpjSL4qQdAaRU4HPWlbgcUDO4+Hnju78IassU7tLpMzYnhz9z/AG1r6XtjY6pYRX9kUnt5VDJInX8a+LlkI6mvTPhT8S7jwzq6aRqMrSaZO21Qx/1RP9K8vGYTm9+J7OXZg4P2c9u59CNpAYchSD2NUzoSmXaIAFHViOK6y3nhnsBcoVaJl3bgcjFeA/E74zySSXPh7whPsjUmOfUEPJ7FY/8A4qvNoU51JcqR7eJxFOjHmmxPiR8QLPw0ZdD8OmOfVRxNcnDLbey+rfyrwS6uLm8vJLq7meaaRizSO24sfrU7kuxZiWJOSSckn1NV5SqoTmvco0VTWh8picVOvK7ITgcmqkzlgwUkVI5ZzxnFRsoRNz+uAPUntXSjlsWLKApZqxX7xJrUhlKqAScVEqKkYRRjApw4FMGSytubv0qqxw2cc1Lu4phGaAsKOGC54PIp+dmMZqFhiP3ByPepeWAOKALEV5IhGSSBW7o3i/WNEuRcaXqd1aSDvFIVrm+cUDIoHY9gj+PfxCSJV/twnAAyYwSaK8h3GigLEgBzTwOKMccUDqKlEMMUxhzncRj0p+7JwAfrShQKoaGq8mMNj6ilxnJNLxmloKGSErESAOBWTGCbRH7HJ/OtO7bbYzN6IaoQITp0Yx/CDQBctX3W4yeV4qbjBNVIGRULNkDHbnNZd3Nf3ziKJHit88joce9AHp2nfDm+uNVi0rXL+38P3Nxbi4tzqMUgjcHoC6ghSRz361Y1P4XSeHdNK+L9Xl0W7lkZbZxb+daTgDjM6nEZJx1H5VB8OfiZ4u8LXi21tqdrexErs07XCJbN3GApBbmM+mCBmvZIb7w7r2gXcFnb/wDCN+LryJmOhapcefpV6S3OJG43MR8uTwe9ZyQHkl1q3xBsPBp8JC4vvIEatLEifPJG3QpIOJEPqpzXBFOvzh9pKkg5wR2r1i+aY2H2PVbPULfS45jFe6ddkxy6BMMYntpDjMPT5Tn07g1yet3+n6Lr7y6nJZ3BG221VLMfJdBwTHdKCMBiMEkd8etRCKjsi51JT+JnFzEr04qm+5mO7mnLqFveyyrFldjEAE5yO3NLtwRkVqQNVAFLMQABnmq1un2+8S424hjPyD1I70XbmaVLKLOTzKcdF9K0YEWMBF7dqoCY9c0ZApD1pKAFYhVLdh1qukk9wR5EYVP779fyqzk7alUAUAMjtFA3SO0je/QVKUGelOBOOaUGgCIrxSbfepsDHTNNKk9BQBHt96Kftb0ooC5KBxSdDQDSMaCQUdT70/FNQ4U07NBSExzilC8UnfNPHSgChqz+VpchzwRt/PimRDbarHjouKNYf/R4oQOXkApw7igCKJuNuOlPdwjDPeoRlbrHWp3Tenv1oATYsgwPrXsnw+1iCfTNY+2aXJrelR28f2rSQEZrNhwLm33c4GACgGCcZ4rxiFiJAte2fBnSZbWYeIbDSk1DXpfMGl/aCBbWYj/1lzKTxxkAA8dSe1SwON8Y61rV9eW9xq2oS6o9nugjvpyYzd2T9Y5EPR0yOD6+gFeWalcTajdw2yzO7QxC3Lk9VUnaPwHFe0fFKC31291DXbFhq9zMxuNR1ZMm2t5FAVo4s9ctjB7jpwK8h0yBQDNt57E1KAlt7VIIAvU+9TbWUHBBHYVLilx61dgK1tAYEaSbDOx3E1PbkvI79ugptxJsh4xz60trlbUD15pgTHrQBSU4dKAF7YFOXPrTetA60ASgkdTUdvMZUL/wknH0qvfSFEEaZ3yHaMdverMSLHEsa4GBigCbJPQ04HFMWlyPWgB2aKbketFArB2pKdg7aaRxg0DHr0padH9wClJ4NADB1p46mmjg04daAMzUsvqFrGD0JbmpFGSar3AaTxAvA2xx5985qyjEPj1oArSZS7B9atAHp6VWu8iYGrMbALnHWgBsVtLNfxxwRs7yMFVVGSSegAr6n8NWOmf8Khk0LWLOTw3oV0Ujt7KO4xeaperjzAGcfLExGMkYB6ZNfO3he1v5vEUN5p8TyPZss52DLZ3AKAPUkgD619KXttqt6q6r4f8AJ1bxDO7eZqV7KrWnh8Io3qD90lMnDnj0yamQHnniKJ5vCy+HNd0618PW87BtI8L2TEztIM4kuG5J3DHLck4wAK8RuLC50rUrnTL1VS5gfbKinOxu6n3HQ/SvpKKCObTL/XvAl5ZajrsIMWu+MdSBSOzG3Hm26sON3TdjeT0AzXhnjOzsRrkGtaRDdvYXoZDfXMbIbydT+8kUHgKScge/PNJAc7ikIzTj1pkjbYyasCjOWebaTxmr6qFQKOgFUoB5lzkjgVeJGaAClFJSigBR1p1NHWmzSeTbtJ6Dj60AQjM2o7/4YeB/vVaHHSoLSIxWqg/eb5m+pqfIoAXccUZPrSZooAduGKKbRQBZ/hpDikRieDTyOM0AKp4ozzTAeKO9AD80oPBpgPNOFOwGSMtqty2ehC/pVgcMDVe1JeS4cnO6Q8/TirGKQEV58yhqfG26IMaW4j/0duM8VqeDfD9x4l8SWekQ3dtbeYxeS4uWxHDGvLu3sAOnU9KAPX/hT4M1O90O80iSePSbjUYhdNciPdNbwJyHb0zyEXqxOe1ejGfRovAy6Re258PfDyZRDFbyHF9qk4I2yk43feHJxtUEgZrKu5tP0zVNMl8N2sl1pF8Vk07T4g3n6zer8plmHVIIyPlUHuPUmux8Q2F4rW+uWKW2teOpgLa6czK9poUirkyc8A4zz91SDjJqGByC2P8AZNxbnx9GNO0gFrfTvBGl8veK3G+bHIBGDvb5mOMAV578etLn0+40+TWtYiF+spjsNFs4tlvZ2RB2nHRGOB8vJ67jmvZ7AT+INPuv+EY1WG71/Tolj1nxreRHYIDncYnPIK9N33mGMYrzP4pz6fP8Dk0zw/pNydKstSRRr16F87UH+YuBn5lTPIC5x/FyaSA8C71Wun2x49as1TuD5tyqjoOtWhDrRSI8kdanP3qROEApT96mMWlFJTgKAFHWoJ8S3UUAIIB3sParIwELZxgZ5qrbfPvuj1lbgHsBwKALNNPWjdRkUAGcUhJ7UE0xmwOtAD99FV/MNFK4GhH96pGPFMXpQTwaqwAh+QZPNOyKiyaVSc0WAkHWlY4Rj7UlRXLlLWRh1Ck/pSe4FDTgTZBm5JZiT+NWuxqGyG3Toh0+WpGICEk0ASq25QD0xg16F8G9DstT1bU3XTDrWtQRE6dou7at02eS57qo529+a87hdfL6g4Ne/fByPUND8FXGs2kEPh+EyrJqHiK4TfJNFnK21up6lgOQOvfAFJgd14Kjea/1nQX1xZdZZA994miK/Z9Lk4UWlqPQrlcrjJAA4BNXbSDTBp7re283h/wLua1uTOv+naw+cZ9eD83Hyp702TT9HtdL03W5NKli8PXR83RPDMKFZry5J+Z5yOcA9COcEAYGa6HWItQ1zW7fWHs4NU8YxIkLaQJQ1ppJ5xM6ngEY5XO0Hkk9KgDG1KWbwzqMH9oxi0sLeUjRPCelMSb/ACMCSY9SjAjluWzgDFebftE6fFYaVplxql/cy6jduDY6Vaoq2ekwj78BI4MiscYH1JzXr1oZL2xvrbRdbS88RWaZuvFtxHujgjdv3kNuepYdm6kZC4rxP4tT3afCe1i0TRPJ8Km/G3U79x9qv5/4nVSfu8cheBxkk0IDweQlQSegqvEN0jSYwCannBKkHqaSNQqACtAHgfLTT9/rTjTe9ADqevSmd6kUAjrQBBdsxjSBTgyHH4DrUm0AAAYA6Cooys17LKM7U/drn9TU5PFADeKaTigmmGgB26mMwPBob7tR5AJzSYBxRTciikBqKwxSFhzSBty49KStACnL1ptOXvQA/NVtRcJpVw/ohqxVTUzjSZvcY/WkAy24soh/siic4iogBEKA9hTbroPoKQC225kZV5J4H1r7H8HaQz/DnQdL8RaRa3Ov2FqbrRPCocruVgCWuPc/fCnluc4FfK3w8tbq9+J2hW9lp/2+b7ZGwtzjBAOSSTwABzk8cV9eLp9zp3iC8h8OawJN5+1ap43um3AxEn5Ij+GOOWII4FRLUCzoNzqTapqOkyayt7r9wpmvdZDL9j0NsbVWJum7B2Er04AzjNV7K5sdFsr+1t7SbT/DcZe01vVr5CLrU5SMGKJeoweQo6dWNR65FoV14fs9VhWSz8FNIZVs4lKXeqXgOCGx0BPzA9FB45q9exXt3ZWniPXNJF/4ltgq2PhqJ98VsrH93NMhOcjgEHrgFqSAytaEWh3WkPqaPaaJG6T6B4f09j9p1RyPlmmI5GcgEnnqFHevOf2j7aOaTStYv9Une+nISLSYgv2fSAqDfbkg/eBIwAOnXmvTrKTWPEGr3OhWmswX3i22iknuPEk0e630xGIMlvG4/iwDgjoRheteJ/GLUbaLw/p2k+GdHkXQFuGaXV7xP3+o3IU5bJ5CjJ+Ucc880IDxeXDXB744pygZApHyXzQvLZ9KtMBSMGm96U9aQdTTAUdabNL5NuzdWPyqPc04daifEuohBgLEuT9TQBLDH5FukeckDJPqaRmx1pSaic5oAQvz0o3Cm0UrgOLAjFRN0Jp9QyHKkHigBMj1FFQbhRSuidDZBINOya843v8A32/Oje/99vzo5ij0ge7AU8DA4rzTe/8Afb86PMfP32/OnzAel59jVHVn26eBz80ir+tcJ58n94/nR50n94/nRzAehKAqAE847VWum6giuG86T+8fzo85/U/nSuB798FPCjeIvE95q95qUmnaJpEHnajNEcyOjHAjQdyx454HU19Owvp+s+ErGyv9FjtrCB2m8O6CJ9st7wdxm4+YMQDk8scgV+c6Xl1GCIp5IweCFYjNTxX967hmu5yw4DeYcjHpSYH6MaK93YeKPseszLeeKtRjGy3iCtbaBGqny3ZegdSRxwFGe9ZenwjSdX1Cxju2NpbuT4m8TXan96p5MEOecNnjuxwegr8+zf36zMft1wS2QSZDk0831+I1U31wVPJVpCR+VID7x14Wmk3dhIjnT/CFvIlxoml2Ep+1axMRlZZWHPHQk9OgFeb/ALSWlzibw94j1fVNuq3aGGTQ4sGPTMLu28HClshguM8nNfLP2u7LK5upty/dO88fT0qGe6neUtLLJIx5LOxYk/jTW4HbnpnFNQnafqa4WSZzH1P51Bvf++351T0Ej0Ek5pR9K893v/eb86eXfC/O350uYZ37ukcZkc4C8morZT5G9uGkO8/U1w+9v7x/Oje/94/nRzAd2xGfb1qIlcn5q4bzn9T+dAlb1P50XuwO7Qrjk4NLsB5xXB+a3PJ/OlEz+p/OhasDuiqgfeX86rSqhJBZj64rjTIx7n86QySYAMjEDoM02rAdXst/+eJ/77NFcp50v/PV/wDvo0VNxWP/2Q==';
function pal(l){const s=[[0,[16,60,96]],[.35,[30,140,190]],[.62,[69,214,230]],[.85,[200,244,255]],[1,[255,255,255]]];
 for(let i=1;i<s.length;i++)if(l<=s[i][0]){const t=(l-s[i-1][0])/(s[i][0]-s[i-1][0]),a=s[i-1][1],b=s[i][1];return [a[0]+(b[0]-a[0])*t|0,a[1]+(b[1]-a[1])*t|0,a[2]+(b[2]-a[2])*t|0]}return[255,255,255]}
function build(){
 const r=cv.getBoundingClientRect();DPR=Math.min(2,devicePixelRatio||1);W=r.width;H=r.height;cv.width=W*DPR;cv.height=H*DPR;ctx.setTransform(DPR,0,0,DPR,0,0);
 const narrow=W<820,ph=narrow?380:Math.min(H*0.92,560),pw=ph*210/317;
 const cx=narrow?W/2:Math.max(W*0.7,640),top=H-ph;
 const S=2.2,gw=Math.round(pw/S),gh=Math.round(ph/S),o=document.createElement('canvas');o.width=gw;o.height=gh;
 const oc=o.getContext('2d');oc.drawImage(img,0,0,gw,gh);const d=oc.getImageData(0,0,gw,gh).data;
 P=[];
 for(let y=0;y<gh;y++)for(let x=0;x<gw;x++){
  const i=(y*gw+x)*4,R=d[i]/255,G=d[i+1]/255,B=d[i+2]/255,l=.299*R+.587*G+.114*B,mx=Math.max(R,G,B),mn=Math.min(R,G,B),sat=(mx-mn)/(mx+1e-6);
  if(l>.72&&sat<.12)continue;
  const ex=(x/gw-.5)/.5,ey=(y/gh-.45)/.62;if(ex*ex+ey*ey>1)continue;
  const ll=Math.min(1,Math.max(0,(l-.05)/.85));
  if(Math.random()>.25+.75*ll)continue;
  const hx=cx-pw/2+x*S+(Math.random()-.5)*S,hy=top+y*S+(Math.random()-.5)*S,c=pal(ll);
  P.push({hx,hy,x:hx+(Math.random()-.5)*400,y:hy+(Math.random()-.5)*400,vx:0,vy:0,r:ll>.55?1.6:1.15,c:`rgba(${c[0]},${c[1]},${c[2]},${.45+.55*ll})`});
 }
 A=[];const n=narrow?140:320;for(let i=0;i<n;i++)A.push({x:Math.random()*W,y:Math.random()*H,r:Math.random()<.1?2+Math.random()*3:.6+Math.random()*1.2});
 vort=[[W*.62,H*.2,1],[W*.85,H*.8,-1],[W*.4,H*.75,1],[W*.95,H*.25,-1],[W*.15,H*.3,1]];
}
function field(x,y){let u=.35,v=0;for(const[a,b,s]of vort){const dx=x-a,dy=y-b,r2=dx*dx+dy*dy+4000;u+=-s*dy*90/r2;v+=s*dx*90/r2}return[u,v]}
function stir(x,y,str){vort.push([x,y,str,1])}
let last=performance.now();
function frame(t){
 const dt=Math.min(2,(t-last)/16.67);last=t;
 ctx.fillStyle='rgba(6,13,24,0.32)';ctx.clearRect(0,0,W,H);
 // ambient droplets / streams
 for(const a of A){const[u,v]=field(a.x,a.y);a.x+=u*dt;a.y+=v*dt;
  for(const p of vort)if(p[3]!==undefined){const dx=a.x-p[0],dy=a.y-p[1],r2=dx*dx+dy*dy+600;a.x+=-p[2]*dy*p[3]*600/r2*dt;a.y+=p[2]*dx*p[3]*600/r2*dt}
  if(a.x>W+10)a.x=-10;if(a.x<-10)a.x=W+10;if(a.y>H+10)a.y=-10;if(a.y<-10)a.y=H+10;
  ctx.beginPath();ctx.arc(a.x,a.y,a.r,0,7);ctx.fillStyle=a.r>2?'rgba(140,230,255,.35)':'rgba(120,210,240,.4)';ctx.fill();
  if(a.r>2){ctx.beginPath();ctx.arc(a.x-a.r*.35,a.y-a.r*.35,a.r*.3,0,7);ctx.fillStyle='rgba(255,255,255,.7)';ctx.fill()}}
 // decay transient vortices
 for(let i=vort.length-1;i>=0;i--){const p=vort[i];if(p[3]!==undefined){p[3]*=Math.pow(.965,dt);if(p[3]<.02)vort.splice(i,1)}}
 // portrait particles
 const mx=mouse.x,my=mouse.y;
 for(const p of P){
  let ax=(p.hx-p.x)*.012,ay=(p.hy-p.y)*.012;
  // idle shimmer
  ax+=Math.sin(t*.0015+p.hy*.05)*.02;ay+=Math.cos(t*.0012+p.hx*.05)*.02;
  for(const q of vort)if(q[3]!==undefined){const dx=p.x-q[0],dy=p.y-q[1],r2=dx*dx+dy*dy+400,f=q[3]*q[2]*2200/r2;ax+=-dy*f*.05+dx*q[3]*60/r2;ay+=dx*f*.05+dy*q[3]*60/r2}
  if(mouse.down){const dx=p.x-mx,dy=p.y-my,r2=dx*dx+dy*dy;if(r2<9000){const k=(1-r2/9000);ax+=mouse.vx*k*.25;ay+=mouse.vy*k*.25}}
  p.vx=(p.vx+ax*dt)*Math.pow(.9,dt);p.vy=(p.vy+ay*dt)*Math.pow(.9,dt);p.x+=p.vx*dt;p.y+=p.vy*dt;
  ctx.fillStyle=p.c;ctx.fillRect(p.x-p.r/2,p.y-p.r/2,p.r,p.r);
 }
 if(!reduce||vort.some(q=>q[3]!==undefined))requestAnimationFrame(frame);else running=false;
}
let running=false;function go(){if(!running){running=true;last=performance.now();requestAnimationFrame(frame)}}
function pos(e){const r=cv.getBoundingClientRect();return[e.clientX-r.left,e.clientY-r.top]}
cv.addEventListener('pointerdown',e=>{const[x,y]=pos(e);mouse.down=true;mouse.x=x;mouse.y=y;stir(x,y,Math.random()<.5?1:-1);go()});
cv.addEventListener('pointermove',e=>{const[x,y]=pos(e);mouse.vx=x-mouse.x;mouse.vy=y-mouse.y;mouse.x=x;mouse.y=y;
 if(mouse.down&&Math.hypot(mouse.vx,mouse.vy)>6&&Math.random()<.3)stir(x,y,Math.sign(mouse.vx||1)*.6)});
addEventListener('pointerup',()=>{mouse.down=false});
img.onload=()=>{build();if(reduce){for(const p of P){p.x=p.hx;p.y=p.hy}}go()};
let rt;addEventListener('resize',()=>{clearTimeout(rt);rt=setTimeout(()=>{build();go()},150)});
})();
</script>
