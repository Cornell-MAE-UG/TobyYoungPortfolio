---
layout: project
title: Torque Wrench Design
description: Design Project — MAE3270
season: Fall
year: 2026
image: /assets/images/torque-wrench-cover.png
hide_image: true
---

<!--
  SEARCH THIS FILE FOR "TODO" TO FIND EVERYTHING STILL TO FILL IN.
  Final-design numbers below are from the script run with L = 20 in, h = 0.55 in, b = 0.26 in (TMZF).
  If you rerun the script with a new margin or limits, update the worked example and the summary strip.
-->

<style>
  @import url('https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=DM+Mono:wght@400;500&family=Instrument+Sans:wght@400;500;600&display=swap');

  main.container { max-width: 100% !important; padding-left: 4rem !important; padding-right: 4rem !important; }

  .tw-page { font-family: 'Instrument Sans', sans-serif; color: #1a1a18; padding: 2rem 0 4rem; }
  .tw-layout { display: grid; grid-template-columns: 210px minmax(0, 1fr); gap: 3rem; align-items: start; }

  /* Sticky table of contents */
  .tw-toc { position: sticky; top: 1.5rem; font-size: 13.5px; line-height: 1.4; }
  .tw-toc-label { font-family: 'DM Mono', monospace; font-size: 10.5px; letter-spacing: 0.14em; text-transform: uppercase; color: #9aaa8e; margin-bottom: 0.6rem; }
  .tw-toc a { display: block; padding: 0.35rem 0 0.35rem 0.75rem; color: #4a5a44; text-decoration: none; border-left: 2px solid #d4dece; }
  .tw-toc a:hover { color: #2a3328; border-left-color: #8aab7e; }
  .tw-toc a.tw-toc-sub { padding-left: 1.5rem; font-size: 12.5px; color: #7a8c6e; }

  /* Applied by the script when the contents nav moves under the project image */
  .tw-layout.tw-moved { grid-template-columns: minmax(0, 1fr); }
  .tw-toc.tw-toc-moved { margin-top: 1.5rem; width: 100%; max-height: calc(100vh - 3rem); overflow-y: auto; }

  /* Header */
  .tw-eyebrow { font-family: 'DM Mono', monospace; font-size: 11px; letter-spacing: 0.12em; text-transform: uppercase; color: #7a8c6e; margin: 0 0 0.5rem; }
  .tw-title { font-family: 'DM Serif Display', serif; font-size: clamp(2rem, 5vw, 3rem); font-weight: 400; line-height: 1.1; margin: 0 0 0.75rem; }
  .tw-subtitle { font-size: 17px; color: #5a6652; line-height: 1.5; max-width: 640px; margin: 0 0 1.5rem; }

  .tw-stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(130px, 1fr)); gap: 0.75rem; margin: 1.25rem 0 2rem; }
  .tw-stat { background: #f7f9f5; border: 1px solid #d4dece; border-radius: 6px; padding: 0.75rem 1rem; }
  .tw-stat-num { font-family: 'DM Serif Display', serif; font-size: 1.5rem; color: #4a6741; line-height: 1.1; }
  .tw-stat-label { font-size: 12px; color: #7a8c6e; margin-top: 0.25rem; line-height: 1.35; }

  /* Sections */
  .tw-section { padding: 2.25rem 0; border-top: 1px solid #e2ece0; }
  .tw-section:first-of-type { border-top: none; padding-top: 0; }
  .tw-label { font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 0.14em; text-transform: uppercase; color: #7a8c6e; margin: 0 0 0.35rem; }
  .tw-h2 { font-family: 'DM Serif Display', serif; font-size: 1.7rem; font-weight: 400; margin: 0 0 1rem; line-height: 1.2; }
  .tw-h3 { font-size: 1.05rem; font-weight: 600; color: #2a3328; margin: 1.75rem 0 0.5rem; }
  .tw-body { font-size: 16px; line-height: 1.75; color: #2e3830; max-width: 1100px; }
  .tw-body p { margin: 0 0 0.9rem; }
  .tw-body ul, .tw-body ol { margin: 0 0 0.9rem; padding-left: 1.4rem; }
  .tw-body li { margin-bottom: 0.35rem; }

  /* Tables */
  .tw-table-wrap { overflow-x: auto; margin: 1rem 0 1.25rem; }
  .tw-table { width: 100%; border-collapse: collapse; font-size: 14px; line-height: 1.5; }
  .tw-table th { text-align: left; font-family: 'DM Mono', monospace; font-size: 10.5px; letter-spacing: 0.08em; text-transform: uppercase; color: #7a8c6e; background: #f7f9f5; border-bottom: 2px solid #d4dece; padding: 0.55rem 0.75rem; white-space: nowrap; }
  .tw-table td { border-bottom: 1px solid #e8f0e4; padding: 0.6rem 0.75rem; vertical-align: top; }
  .tw-table td.tw-eq, .tw-table td.tw-num { font-family: 'DM Mono', monospace; font-size: 13px; }
  .tw-pass { color: #3f7a34; font-weight: 600; }
  .tw-fail { color: #a8442f; font-weight: 600; }

  /* Callouts, code, steps */
  .tw-callout { background: #f7f9f5; border-left: 3px solid #8aab7e; border-radius: 0 6px 6px 0; padding: 0.85rem 1.1rem; margin: 1rem 0; font-size: 15px; line-height: 1.65; color: #3e4e38; max-width: 860px; }
  .tw-callout strong { color: #2a3328; }
  .tw-code { background: #1f2a1c; color: #dfe9d9; border-radius: 6px; padding: 1rem 1.25rem; font-family: 'DM Mono', monospace; font-size: 12.5px; line-height: 1.6; overflow-x: auto; margin: 1rem 0; }
  .tw-steps { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 0.75rem; margin: 1rem 0 1.5rem; }
  .tw-step { background: #f7f9f5; border: 1px solid #d4dece; border-radius: 6px; padding: 0.9rem 1rem; }
  .tw-step-num { font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 0.1em; color: #7a8c6e; margin-bottom: 0.25rem; }
  .tw-step-name { font-size: 15px; font-weight: 600; color: #2a3328; margin-bottom: 0.3rem; }
  .tw-step-desc { font-size: 14px; color: #5a6a54; line-height: 1.55; }

  /* Placeholders for things still to add */
  .tw-todo { border: 1.5px dashed #b8c9b0; border-radius: 6px; padding: 1rem 1.25rem; margin: 1rem 0; background: #fbfcfa; font-size: 14.5px; line-height: 1.65; color: #5a6a54; max-width: 860px; }
  .tw-todo-title { font-family: 'DM Mono', monospace; font-size: 10.5px; letter-spacing: 0.12em; text-transform: uppercase; color: #a0753a; margin-bottom: 0.4rem; }
  .tw-todo ul { margin: 0.3rem 0 0; padding-left: 1.3rem; }
  .tw-fig-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1rem; margin: 1rem 0; }
  .tw-fig-slot { aspect-ratio: 4 / 3; border: 1.5px dashed #b8c9b0; border-radius: 6px; background: #fbfcfa; display: flex; align-items: center; justify-content: center; text-align: center; padding: 1rem; font-size: 13px; color: #7a8c6e; }
  .tw-caption { font-size: 12.5px; color: #7a8c6e; margin-top: 0.4rem; }
  .tw-fig { max-width: 760px; margin: 1rem 0; }
  .tw-fig img, .tw-fig-grid img { width: 100%; height: auto; border-radius: 6px; border: 1px solid #d4dece; display: block; }

  @media (max-width: 900px) {
    main.container { padding-left: 1.25rem !important; padding-right: 1.25rem !important; }
    .tw-layout { grid-template-columns: 1fr; }
    .tw-toc { position: static; display: none; }
  }
</style>

<div class="tw-page">
<div class="tw-layout">

  <!-- ============ SIDE NAV ============ -->
  <nav class="tw-toc" aria-label="Page sections">
    <div class="tw-toc-label">Contents</div>
    <a href="#overview">Overview</a>
    <a href="#hand-calcs">Hand calculations</a>
    <a href="#script">MATLAB design script</a>
    <a href="#baseline">Baseline design</a>
    <a href="#design">Final design</a>
    <a class="tw-toc-sub" href="#cad">CAD model</a>
    <a class="tw-toc-sub" href="#material">Material</a>
    <a class="tw-toc-sub" href="#fem">FEM analysis</a>
    <a class="tw-toc-sub" href="#cost-env">Weight, cost, environment</a>
    <a href="#reflection">Reflection</a>
  </nav>

  <main class="tw-main">

  <!-- ============ OVERVIEW ============ -->
  <section class="tw-section" id="overview">
    <p class="tw-eyebrow">MAE3270 · Fall 2026 · Last HW Design Project</p>
    <h1 class="tw-title">Torque Wrench Design</h1>
    <p class="tw-subtitle">
      A non-ratcheting, 3/8 in drive, horizontally indicating torque wrench rated for 600 in-lbf, designed with hand calculations, a MATLAB screening tool, Granta material data, and finite element analysis in ANSYS.
    </p>
    <p class="tw-caption">Worked with: Mateo Garces, mag497, https://mateogarces497.github.io/projects/torque-wrench-design.html</p>

    <div class="tw-stats">
      <div class="tw-stat"><div class="tw-stat-num">TMZF Ti</div><div class="tw-stat-label">Material (Ti-12Mo-6Zr-2Fe beta titanium)</div></div>
      <div class="tw-stat"><div class="tw-stat-num">20 × 0.55 × 0.26</div><div class="tw-stat-label">L × h × b (in)</div></div>
      <div class="tw-stat"><div class="tw-stat-num">2.01 in</div><div class="tw-stat-label">Deflection at 600 in-lbf (FEM). Hand: 1.995 in</div></div>
      <div class="tw-stat"><div class="tw-stat-num">52.2 ksi</div><div class="tw-stat-label">Peak normal stress (FEM, at the drive). Hand: 45.8 ksi</div></div>
      <div class="tw-stat"><div class="tw-stat-num">0.52 lb</div><div class="tw-stat-label">Handle weight</div></div>
    </div>

    <div class="tw-body">
      <p>The wrench transduces torque through the deflection of the handle, so the design goal is to maximize deflection at the rated torque while surviving static loading, crack growth, and fatigue. The requirements are:</p>
      <ul>
        <li>Deflection of at least 1 in at T = 600 in-lbf</li>
        <li>Safety factor of 2 against yield (ductile) or fracture (brittle)</li>
        <li>Safety factor of 2 against crack growth from an assumed 0.04 in (1 mm) edge crack</li>
        <li>Fatigue stress safety factor of 1.5 under fully reversed T = ±600 in-lbf for 10⁵ cycles</li>
        <li>Low cost, good machinability, low weight, recyclable, corrosion resistant</li>
      </ul>
    </div>
  </section>

  <!-- ============ HAND CALCULATIONS ============ -->
  <section class="tw-section" id="hand-calcs">
    <p class="tw-label">Method</p>
    <h2 class="tw-h2">Hand calculations: a worked example</h2>
    <div class="tw-body">
      <p>The handle is modeled as a cantilever beam clamped at the drive, with a force P applied a distance L away so that P = T/L. The cross section is a rectangle of width h (in the bending direction) and thickness b. The same eight formulas are applied below to the final design (TMZF titanium) and, for comparison, to the assignment's baseline (M42 steel).</p>
    </div>

    <div class="tw-table-wrap">
      <table class="tw-table">
        <thead>
          <tr><th>Quantity</th><th>Formula</th><th>Final design (TMZF)</th><th>Baseline (M42)</th><th>Requirement</th></tr>
        </thead>
        <tbody>
          <tr><td>Load at the end</td><td class="tw-eq">P = T / L</td><td class="tw-num">600 / 20 = 30.0 lbf</td><td class="tw-num">37.5 lbf</td><td>n/a</td></tr>
          <tr><td>Second moment of area</td><td class="tw-eq">I = b h³ / 12</td><td class="tw-num">0.26 (0.55)³ / 12 = 3.605×10⁻³ in⁴</td><td class="tw-num">3.797×10⁻³ in⁴</td><td>n/a</td></tr>
          <tr><td>Max normal stress</td><td class="tw-eq">σ = M c / I = 6T / (b h²)</td><td class="tw-num">3600 / (0.26 · 0.3025) = <strong>45.8 ksi</strong></td><td class="tw-num">35.56 ksi</td><td>n/a</td></tr>
          <tr><td>Load point deflection</td><td class="tw-eq">δ = P L³ / (3 E I)</td><td class="tw-num">30 (20)³ / (3 · 11.12×10⁶ · 3.605×10⁻³) = <strong>1.995 in</strong></td><td class="tw-num">0.421 in</td><td>≥ 1.0 in <span class="tw-pass">✓</span></td></tr>
          <tr><td>Static safety factor</td><td class="tw-eq">X<sub>σ</sub> = S<sub>y</sub> / σ  (S<sub>u</sub> if brittle)</td><td class="tw-num">130.0 / 45.8 = <strong>2.84</strong></td><td class="tw-num">10.4</td><td>≥ 2.0 <span class="tw-pass">✓</span></td></tr>
          <tr><td>Stress intensity</td><td class="tw-eq">K<sub>I</sub> = F σ √(π a)</td><td class="tw-num">1.12 (45.8)(0.3545) = 18.2 ksi√in</td><td class="tw-num">14.1 ksi√in</td><td>n/a</td></tr>
          <tr><td>Crack growth safety factor</td><td class="tw-eq">X<sub>K</sub> = K<sub>IC</sub> / K<sub>I</sub></td><td class="tw-num">80.1 / 18.2 = <strong>4.41</strong></td><td class="tw-num">1.06</td><td>≥ 2.0 <span class="tw-pass">✓</span></td></tr>
          <tr><td>Fatigue safety factor</td><td class="tw-eq">X<sub>S</sub> = S<sub>f</sub> / σ  (R = −1)</td><td class="tw-num">69.2 / 45.8 = <strong>1.51</strong></td><td class="tw-num">4.22</td><td>≥ 1.5 <span class="tw-pass">✓</span></td></tr>
          <tr><td>Weight and cost</td><td class="tw-eq">W = ρ b h L,  cost = W × price</td><td class="tw-num">0.1805 (0.26)(0.55)(20) = 0.516 lb → $7.84</td><td class="tw-num">1.04 lb → $6.26</td><td>n/a</td></tr>
        </tbody>
      </table>
    </div>

    <p class="tw-caption">Inputs: E = 11.12 Msi, S<sub>y</sub> = 130.0 ksi, S<sub>f</sub> = 69.2 ksi (Granta, 10⁷ cycles), K<sub>IC</sub> = 80.1 ksi√in, F = 1.12, a = 0.04 in, ρ = 0.1805 lb/in³, price = $15.2/lb. The baseline column reproduces the values given in the assignment.</p>

    <h3 class="tw-h3">Working backwards: sizing the handle</h3>
    <div class="tw-body">
      <p>To choose dimensions, each safety-factor requirement is turned into a maximum allowable stress. The lowest one governs, and the thinnest thickness that keeps σ at that limit is the lightest, most flexible choice.</p>
    </div>
    <div class="tw-table-wrap">
      <table class="tw-table">
        <thead><tr><th>Limit</th><th>Formula</th><th>TMZF</th></tr></thead>
        <tbody>
          <tr><td>Static</td><td class="tw-eq">σ<sub>allow</sub> = S<sub>y</sub> / 2</td><td class="tw-num">65.0 ksi</td></tr>
          <tr><td>Crack growth</td><td class="tw-eq">σ<sub>allow</sub> = K<sub>IC</sub> / (2 F √(π a))</td><td class="tw-num">100.9 ksi</td></tr>
          <tr><td>Fatigue (governs)</td><td class="tw-eq">σ<sub>allow</sub> = S<sub>f</sub> / 1.5</td><td class="tw-num"><strong>46.1 ksi</strong></td></tr>
          <tr><td>Required thickness</td><td class="tw-eq">b = 6T / (σ<sub>allow</sub> h²)</td><td class="tw-num">3600 / (46,100 · 0.55²) = 0.258 in → <strong>0.26 in</strong></td></tr>
        </tbody>
      </table>
    </div>
    <div class="tw-callout">
      <strong>Why deflection favors this material.</strong> At the stress limit, deflection becomes δ = 2 σ<sub>allow</sub> L² / (3 E h). Deflection rises with allowable stress and falls with stiffness E and width h, so a material with a high strength-to-modulus ratio, like this beta titanium (low E for a high-strength alloy), reaches the 1 in requirement in a shorter, wider handle.
    </div>
  </section>

  <!-- ============ MATLAB SCRIPT ============ -->
  <section class="tw-section" id="script">
    <p class="tw-label">Method</p>
    <h2 class="tw-h2">The MATLAB design script</h2>
    <div class="tw-body">
      <p>Doing the calculations above by hand for dozens of materials and hundreds of dimension combinations is not practical, so the same formulas were coded into a MATLAB script (<code>wrench_screening.m</code>) that screens materials and sizes the handle for each one. It works in four steps.</p>
    </div>

    <div class="tw-steps">
      <div class="tw-step"><div class="tw-step-num">STEP 01</div><div class="tw-step-name">Validate</div><div class="tw-step-desc">The script runs the assignment's baseline (M42, L = 16, h = 0.45, b = 0.5) and compares seven outputs with the given values. All match within 1%, so the formulas are correct before anything else is trusted.</div></div>
      <div class="tw-step"><div class="tw-step-num">STEP 02</div><div class="tw-step-name">Enter Granta data</div><div class="tw-step-desc">Each candidate material is entered in Granta's units (MPa, GPa, kg/m³, USD/kg) and converted to psi, inches, and pounds. Lower bounds are used for strength and toughness, and the upper bound for price.</div></div>
      <div class="tw-step"><div class="tw-step-num">STEP 03</div><div class="tw-step-name">Size the handle</div><div class="tw-step-desc">For every combination of L and h, the script finds the governing σ<sub>allow</sub> and the thinnest b that meets it (the "working backwards" calculation above), then checks all four requirements with the forward formulas.</div></div>
      <div class="tw-step"><div class="tw-step-num">STEP 04</div><div class="tw-step-name">Score and rank</div><div class="tw-step-desc">Designs that pass are scored from 1 to 10, the best design for each material is kept, and materials are ranked. Materials that cannot meet the requirements are reported as failures with the reason.</div></div>
    </div>

    <h3 class="tw-h3">The core of the script</h3>
    <div class="tw-body"><p>The function below is the hand calculation table, written once and applied to every candidate design at once.</p></div>
<pre class="tw-code">P        = req.T ./ L;                       % load at distance L
I        = b .* h.^3 / 12;                   % second moment of area
r.sigma  = 6*req.T ./ (b .* h.^2);           % max normal stress
r.defl   = P .* L.^3 ./ (3 * m.E .* I);      % load point deflection
K        = req.F_geom .* r.sigma .* sqrt(pi*req.a);
r.SF_static = m.sStatic ./ r.sigma;          % static safety factor
r.SF_K      = m.KIC ./ K;                    % crack growth safety factor
r.SF_fat    = m.sFat ./ r.sigma;             % fatigue safety factor
r.weight = m.rho .* b .* h .* L;             % lb
r.cost   = r.weight .* m.cost;               % USD</pre>

    <h3 class="tw-h3">Design space and scoring</h3>
    <div class="tw-table-wrap">
      <table class="tw-table">
        <thead><tr><th>Setting</th><th>Value</th><th>Reason</th></tr></thead>
        <tbody>
          <tr><td>Length L</td><td class="tw-num">8 to 20 in</td><td>Practical wrench length; longer handles deflect more but weigh more</td></tr>
          <tr><td>Width h</td><td class="tw-num">0.5 to 1.0 in</td><td>At least as wide as the 3/8 in drive</td></tr>
          <tr><td>Thickness b</td><td class="tw-num">0.25 to 1.5 in</td><td>At least 0.25in thick so the user would have a comfortable enough grip on the wrench</td></tr>
          <tr><td>Crack geometry factor F</td><td class="tw-num">1.12</td><td>Reproduces the baseline crack safety factor of 1.06</td></tr>
          <tr><td>Fatigue strength</td><td class="tw-num">Granta, 10⁷ cycles</td><td>Conservative, since the requirement is 10⁵ cycles</td></tr>
        </tbody>
      </table>
    </div>

    <div class="tw-table-wrap">
      <table class="tw-table">
        <thead><tr><th>Score category</th><th>Weight</th><th>0 to 1 sub-score</th></tr></thead>
        <tbody>
          <tr><td>Deflection</td><td class="tw-num">0.30</td><td>0 at 1 in, 1 at 2 in or more</td></tr>
          <tr><td>Machinability</td><td class="tw-num">0.30</td><td>From the rating word (see note below)</td></tr>
          <tr><td>Weight</td><td class="tw-num">0.10</td><td>1 at 1 lb or less, 0 at 3 lb or more</td></tr>
          <tr><td>Material cost</td><td class="tw-num">0.10</td><td>1 at $2 or less, 0 at $10 or more</td></tr>
          <tr><td>Corrosion resistance</td><td class="tw-num">0.10</td><td>Granta fresh-water rating</td></tr>
          <tr><td>Recyclability</td><td class="tw-num">0.10</td><td>1 if recyclable, 0 if not</td></tr>
        </tbody>
      </table>
    </div>
    <p class="tw-caption">Overall score = 1 + 9 × Σ (weight × sub-score). Machinability is rated from Granta's machining speed, using alloy-family ease of machining as a guide: titanium alloys are "difficult", stainless steels "moderate". TODO: update the weights above if you change them in section 3 of the script.</p>

    <h3 class="tw-h3">Screening results</h3>
    <div class="tw-table-wrap">
      <table class="tw-table">
        <thead><tr><th>Material</th><th>Governing limit</th><th>Result</th><th>Score</th><th>Best design (L × h × b, in)</th></tr></thead>
        <tbody>
          <tr><td>Ti-12Mo-6Zr-2Fe (TMZF)</td><td>Fatigue</td><td class="tw-pass">PASS</td><td class="tw-num">7.3</td><td class="tw-num">20.0 × 0.55 × 0.26</td></tr>
          <tr><td>Elgiloy/Phynox Co superalloy</td><td>Fatigue</td><td class="tw-pass">PASS</td><td class="tw-num">4.7</td><td class="tw-num">20.0 × 0.50 × 0.25</td></tr>
          <tr><td>300M low-alloy steel, Q&amp;T</td><td>Crack growth</td><td class="tw-fail">FAIL</td><td class="tw-num">n/a</td><td>Best deflection 0.99 in (needs 1.0)</td></tr>
          <tr><td>4140 low-alloy steel, OQ&amp;T</td><td>Fatigue</td><td class="tw-fail">FAIL</td><td class="tw-num">n/a</td><td>Best deflection 0.76 in</td></tr>
          <tr><td>Custom 450 stainless</td><td>Fatigue</td><td class="tw-fail">FAIL</td><td class="tw-num">n/a</td><td>Best deflection 0.69 in</td></tr>
          <tr><td>M42 steel (baseline)</td><td>Crack growth</td><td class="tw-fail">FAIL</td><td class="tw-num">n/a</td><td>Best deflection 0.31 in</td></tr>
        </tbody>
      </table>
    </div>
    <div class="tw-body">
      <p>With the width limited to at least the 3/8 in drive, only the two low-modulus, high-toughness materials meet the deflection requirement, and TMZF scores highest. The steels fail because their higher stiffness makes 1 in of deflection unreachable inside the allowed length and width.</p>
    </div>
    <div class="tw-fig">
      <img src="{{ '/assets/images/script_scores_chart.png' | relative_url }}" alt="Bar chart of material scores from the MATLAB screening script">
      <p class="tw-caption">Material scores from <code>wrench_screening.m</code> (0 = fails a hard requirement)</p>
    </div>
  </section>

  <!-- ============ 5.1 BASELINE ============ -->
  <section class="tw-section" id="baseline">
    <p class="tw-label">Part 1</p>
    <h2 class="tw-h2">The baseline design</h2>

    <h3 class="tw-h3">Results</h3>
    <div class="tw-table-wrap">
      <table class="tw-table">
        <thead><tr><th>Quantity</th><th>Hand calculation</th><th>FEM (ANSYS)</th><th>Difference</th></tr></thead>
        <tbody>
          <tr><td>Max normal stress (ksi)</td><td class="tw-num">35.56</td><td class="tw-num">96.2 (peak at the drive, assumed singularity)</td><td class="tw-num">+170% at the peak</td></tr>
          <tr><td>Load point deflection (in)</td><td class="tw-num">0.421</td><td class="tw-num">0.467</td><td class="tw-num">+10.9%</td></tr>
        </tbody>
      </table>
    </div>
    <div class="tw-fig-grid">
      <div><img src="{{ '/assets/images/baseline_fem_deformation.png' | relative_url }}" alt="ANSYS total deformation contour for the baseline M42 wrench"><p class="tw-caption">Baseline FEM deformation</p></div>
      <div><img src="{{ '/assets/images/baseline_fem_stress.png' | relative_url }}" alt="ANSYS normal stress contour for the baseline M42 wrench"><p class="tw-caption">Baseline FEM normal stress</p></div>
    </div>

    <h3 class="tw-h3">Questions</h3>
    <div class="tw-body">
      <p><strong>1. How do the FEM and hand-calculated maximum normal stresses compare?</strong></p>
      <p>They differ significantly. The hand calculation gives a maximum normal stress of 35.56 ksi, while the FEM maximum is 96.2 ksi (with a minimum of −81.3 ksi), about 2.7 times higher. The difference is local. Beam theory assumes a uniform bending stress along the handle and no stress concentrations, but in the FEM model the handle joins the drive at a sharp corner, where the stress rises sharply. Beam bending alone would also give equal tension and compression, and the asymmetry in the FEM result shows the peaks come from the junction and not from bending. No mesh-refinement study was run, so the peak at the drive is assumed to be a stress singularity from the sharp clamped corner, which is not a physical stress and keeps rising as the mesh is refined. A probe reading on the final design away from the drive (see the final design section) agrees with beam theory to about 3%, which supports using the hand calculation for the handle itself.</p>
    </div>
    <div class="tw-body">
      <p><strong>2. How do the FEM and hand-calculated displacements compare?</strong></p>
      <p>They agree reasonably well. The FEM load point deflection is 0.467 in, compared with 0.421 in from the hand calculation, a difference of 10.9%. The hand calculation treats the handle as a cantilever with a perfectly rigid clamp at its root and ignores shear deformation. In the FEM model the load is carried through the drive, which is fixed only over its upper 0.4 in, so the joint between the drive and the handle adds some flexibility. The slender handle (length about 35 times its width) means shear deformation is a minor contribution, so the clamp compliance explains most of the difference.</p>
    </div>
  </section>

  <!-- ============ 5.2 FINAL DESIGN ============ -->
  <section class="tw-section" id="design">
    <p class="tw-label">Part 2</p>
    <h2 class="tw-h2">The final design</h2>

    <h3 class="tw-h3" id="cad">CAD model</h3>
    <div class="tw-fig-grid">
      <div><img src="{{ '/assets/images/wrench_cad_iso.png' | relative_url }}" alt="Dimensioned CAD model of the final torque wrench design"><p class="tw-caption">Final design, dimensioned</p></div>
      <div><img src="{{ '/assets/images/wrench_cad_drive.png' | relative_url }}" alt="Close-up CAD view of the 3/8 in drive"><p class="tw-caption">Drive detail</p></div>
    </div>

    <h3 class="tw-h3" id="material">Material and properties</h3>
    <div class="tw-body"><p>Ti-12Mo-6Zr-2Fe (TMZF), a beta titanium alloy used in orthopaedic implants. It was selected because it is the only candidate besides Elgiloy that meets the deflection requirement, and it scored highest overall. The Elgiloy's modulus is 28 Msi against 11.1 Msi for TMZF. At the stress limit, deflection scales as σ_allow / E, so the stiffness penalty (2.5×) outweighs the strength advantage (1.5×), and TMZF comes out about 1.6× ahead per unit of handle. Both materials' cost, weight, and machineability are approximately the same, so the TMZF's deflection is what makes gives it its edge.</p></div>
    <div class="tw-table-wrap">
      <table class="tw-table">
        <thead><tr><th>Property</th><th>Value used</th></tr></thead>
        <tbody>
          <tr><td>Yield strength</td><td class="tw-num">130 ksi (896 MPa), lower bound</td></tr>
          <tr><td>Fatigue strength</td><td class="tw-num">69.2 ksi at 10⁷ cycles, lower bound</td></tr>
          <tr><td>Fracture toughness K<sub>IC</sub></td><td class="tw-num">80.1 ksi√in (88.0 MPa√m), lower bound</td></tr>
          <tr><td>Young's modulus E</td><td class="tw-num">11.1 Msi (76.7 GPa), midpoint</td></tr>
          <tr><td>Poisson's ratio</td><td class="tw-num">0.33</td></tr>
          <tr><td>Density</td><td class="tw-num">0.1805 lb/in³</td></tr>
        </tbody>
      </table>
    </div>

    <h3 class="tw-h3">Loads and boundary conditions</h3>
    <div class="tw-fig-grid">
      <div><img src="{{ '/assets/images/wrench_bc_diagram.png' | relative_url }}" alt="ANSYS setup showing the fixed support on the drive and the 30 lbf force on the handle end"><p class="tw-caption">Boundary conditions applied in ANSYS</p></div>
    </div>
    <div class="tw-body"><p>The wrench is clamped over the upper 0.4 in of the drive, and a 30 lbf force (600 in-lbf ÷ 20 in) is applied to the end face of the handle, perpendicular to the width h.</p></div>

    <h3 class="tw-h3" id="fem">FEM results</h3>
    <div class="tw-fig-grid">
      <div><img src="{{ '/assets/images/wrench_fem_stress.png' | relative_url }}" alt="ANSYS normal stress contour for the final design at 600 in-lbf"><p class="tw-caption">Normal stress at T = 600 in-lbf</p></div>
      <div><img src="{{ '/assets/images/wrench_fem_deformation.png' | relative_url }}" alt="ANSYS total deformation contour for the final design at 600 in-lbf"><p class="tw-caption">Total deformation at T = 600 in-lbf</p></div>
    </div>
    <div class="tw-table-wrap">
      <table class="tw-table">
        <thead><tr><th>Quantity</th><th>Hand calculation</th><th>FEM</th><th>Requirement</th></tr></thead>
        <tbody>
          <tr><td>Max normal stress (ksi)</td><td class="tw-num">45.8</td><td class="tw-num">52.2 tension, −46.3 compression (peak at the drive)</td><td>Fatigue SF ≥ 1.5 means σ ≤ 46.1</td></tr>
          <tr><td>Load point deflection (in)</td><td class="tw-num">1.995</td><td class="tw-num">2.014</td><td>≥ 1.0 <span class="tw-pass">✓</span></td></tr>
        </tbody>
      </table>
    </div>
    <div class="tw-body">
      <p><strong>Deflection.</strong> The FEM load point deflection is 2.014 in against 1.995 in from the hand calculation, a difference of 1.0%. The design meets the 1 in requirement with a wide margin, and the hand calculation is validated.</p>
      <p><strong>Stress.</strong> The FEM peak is 52.2 ksi in tension and −46.3 ksi in compression, both at the junction between the handle and the drive. The compression value is within 1.2% of the hand calculation (45.8 ksi), while the tension peak is 14% higher. A probe reading about 4.9 in from the drive gives 35.7 ksi, 3.3% above the beam theory value of 34.6 ksi at that section, so the hand calculation describes the handle well away from the clamp.</p>
      <p><strong>Safety factors at the FEM peak.</strong> Taking the 52.2 ksi peak at face value gives a static safety factor of 2.49 and a crack growth safety factor of 3.87, both above the required 2.0, and a fatigue safety factor of 1.33 against the required 1.5. The compression side gives a fatigue safety factor of 1.49. The tension peak sits at the sharp corner where the handle meets the clamped drive. No mesh-refinement study was run, so the peak is assumed to be a stress singularity of the idealized corner and not a converged physical stress. That assumption was not tested, so the fatigue requirement at the junction is not conclusively verified. Adding a fillet at the junction, or increasing the thickness b, would reduce the peak.</p>
    </div>

    <h3 class="tw-h3" id="cost-env">Weight, cost, and environmental factors</h3>
    <div class="tw-table-wrap">
      <table class="tw-table">
        <thead><tr><th>Factor</th><th>Result</th></tr></thead>
        <tbody>
          <tr><td>Weight (handle)</td><td class="tw-num">0.516 lb</td></tr>
          <tr><td>Material cost</td><td class="tw-num">$7.84 (0.516 lb at $15.2/lb)</td></tr>
          <tr><td>Recyclable</td><td>Yes</td></tr>
          <tr><td>Corrosion resistance (fresh water)</td><td>Excellent</td></tr>
          <tr><td>Machinability</td><td>Poor: machining speed 50 sfm, titanium alloys are "difficult" to machine</td></tr>
        </tbody>
      </table>
    </div>
    <div class="tw-callout">
      <strong>Material cost is not part cost.</strong> Because titanium is slow to machine, machining time would likely cost more than the $7.84 of raw material. Cheaper steels fail the deflection requirement under this geometry, so this is the trade-off accepted for the design.
    </div>
  </section>

  <!-- ============ REFLECTION ============ -->
  <section class="tw-section" id="reflection">
    <p class="tw-label">Part 3</p>
    <h2 class="tw-h2">Reflection</h2>

    <div class="tw-todo">
      <div class="tw-todo-title">1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?</div>
      If I were going to manufacture and sell a wrench, I'd first understand the quantity I aim to produce because this informs the supplier and machinery decisions I make. Minimizing scrap material is also essential to the design because it reduces cost and environmental impact. For example, I would design the wrench to maximize how many fit on one titanium block, or reuse the titanium scrap and chips. As for safety, I'd eliminate any sharp corners a user could cut themselves on and design an ergonomic handle. A rubber handle might improve comfort and add safety by guarding against unlikely electrocution.
    </div>
    <div class="tw-todo">
      <div class="tw-todo-title">2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?</div>
      I'd seek out the specific machinery needed to cut and work with titanium. On the business side, I'd want to understand current wrench demand to inform my intended supply and learn the titanium supplier landscape to find the right supplier for my needs. To create the wrench properly, I'd need to be comfortable with the necessary machines, such as a CNC mill and belt grinder. Becoming adept at chamfering sharp corners, among other machine skills, would also be vital. I'd also become familiar with the safety procedures specific to titanium, since it differs from materials I have used previously, such as aluminum. For example, titanium dust is combustible and burns violently.
    </div>
    <div class="tw-todo">
      <div class="tw-todo-title">3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information? </div>
      I'd start with the plentiful resources at Cornell, such as professors and even peers. I'd learn from a machine shop expert and earn red, green, and blue apron certifications to get full machine shop access. To work with the correct titanium alloy, I'd reach out to its maker, who is listed in Granta, to find out where to purchase it in bulk.
    </div>
    <div class="tw-todo">
      <div class="tw-todo-title">4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?</div>
      Lifelong learning is essential for engineers because they constantly create new solutions. As technology, materials, manufacturing processes, and environmental standards evolve, engineers must continuously adapt and develop knowledge to keep up with new challenges. An engineer who stops learning risks maintaining outdated processes and overlooking more effective solutions. In my career, I'll keep using my peers as resources and learn from how they work. I'm naturally curious, and as I make my own methods and processes more efficient, I'll keep finding new ways of doing things. Asking questions is the simplest way to keep learning.
    </div>
  </section>

  </main>
</div><!-- end layout -->
</div><!-- end tw-page -->

<script>
document.addEventListener('DOMContentLoaded', function () {
  var page = document.querySelector('.tw-page');
  var layout = document.querySelector('.tw-layout');
  var toc = document.querySelector('.tw-toc');
  if (!page || !layout || !toc) { return; }

  // Find the project image that the layout places beside the page content
  var imgs = Array.prototype.slice.call(document.querySelectorAll('img'));
  var hero = null;
  for (var i = 0; i < imgs.length; i++) {
    if (!page.contains(imgs[i]) && imgs[i].getBoundingClientRect().width > 120) { hero = imgs[i]; break; }
  }
  console.log('[toc] images on page:', imgs.length, '| hero image:', hero ? hero.getAttribute('src') : 'none');
  if (!hero) { return; }

  // Climb to the column that holds the image (a sibling branch of the page content)
  var col = hero;
  while (col.parentElement && !col.parentElement.contains(page)) { col = col.parentElement; }
  var colRight = col.getBoundingClientRect().right;
  var pageLeft = page.getBoundingClientRect().left;
  console.log('[toc] image column right edge:', Math.round(colRight), '| content left edge:', Math.round(pageLeft));
  if (colRight > pageLeft + 8) { console.log('[toc] image is not in a left column, leaving nav in place'); return; }

  if (col === hero) {
    var wrap = document.createElement('div');
    hero.parentElement.insertBefore(wrap, hero);
    wrap.appendChild(hero);
    col = wrap;
  }
  col.style.alignSelf = 'stretch';
  col.appendChild(toc);
  toc.classList.add('tw-toc-moved');
  layout.classList.add('tw-moved');
  console.log('[toc] moved under image, column:', col.tagName, col.className);
});
</script>