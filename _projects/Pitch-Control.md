---
layout: project
title: Aircraft Pitch Control
description: Building a state-space model of aircraft pitch with actuator, sensor, and turbulence dynamics
season: Fall
year: 2026
image: /assets/images/aircraft-cover-image.jpg
---

<!--
  SEARCH THIS FILE FOR "TODO" TO FIND EVERYTHING STILL TO FILL IN.
  Equations are shown as screenshots: latex-screenshot-1.png to latex-screenshot-4.png (see latex-sources.txt for the code).
  Verification numbers were computed with a Python check using the group's final constants.
  Rerun them in MATLAB before publishing (the MATLAB script in the Verification section does this).
-->

<style>
  @import url('https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=DM+Mono:wght@400;500&family=Instrument+Sans:wght@400;500;600&display=swap');

  main.container { max-width: 100% !important; padding-left: 4rem !important; padding-right: 4rem !important; }

  .ap-page { font-family: 'Instrument Sans', sans-serif; color: #1a1a18; padding: 2rem 0 4rem; }
  .ap-layout { display: grid; grid-template-columns: 210px minmax(0, 1fr); gap: 3rem; align-items: start; }

  /* Sticky table of contents */
  .ap-toc { position: sticky; top: 1.5rem; font-size: 13.5px; line-height: 1.4; }
  .ap-toc-label { font-family: 'DM Mono', monospace; font-size: 10.5px; letter-spacing: 0.14em; text-transform: uppercase; color: #9aaa8e; margin-bottom: 0.6rem; }
  .ap-toc a { display: block; padding: 0.35rem 0 0.35rem 0.75rem; color: #4a5a44; text-decoration: none; border-left: 2px solid #d4dece; }
  .ap-toc a:hover { color: #2a3328; border-left-color: #8aab7e; }
  .ap-toc a.ap-toc-sub { padding-left: 1.5rem; font-size: 12.5px; color: #7a8c6e; }

  /* Header */
  .ap-eyebrow { font-family: 'DM Mono', monospace; font-size: 11px; letter-spacing: 0.12em; text-transform: uppercase; color: #7a8c6e; margin: 0 0 0.5rem; }
  .ap-title { font-family: 'DM Serif Display', serif; font-size: clamp(2rem, 5vw, 3rem); font-weight: 400; line-height: 1.1; margin: 0 0 0.75rem; }
  .ap-subtitle { font-size: 17px; color: #5a6652; line-height: 1.5; max-width: 640px; margin: 0 0 1.5rem; }

  .ap-stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 0.75rem; margin: 1.25rem 0 2rem; }
  .ap-stat { background: #f7f9f5; border: 1px solid #d4dece; border-radius: 6px; padding: 0.75rem 1rem; }
  .ap-stat-num { font-family: 'DM Serif Display', serif; font-size: 1.5rem; color: #4a6741; line-height: 1.1; }
  .ap-stat-label { font-size: 12px; color: #7a8c6e; margin-top: 0.25rem; line-height: 1.35; }

  /* Sections */
  .ap-section { padding: 2.25rem 0; border-top: 1px solid #e2ece0; }
  .ap-section:first-of-type { border-top: none; padding-top: 0; }
  .ap-label { font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 0.14em; text-transform: uppercase; color: #7a8c6e; margin: 0 0 0.35rem; }
  .ap-h2 { font-family: 'DM Serif Display', serif; font-size: 1.7rem; font-weight: 400; margin: 0 0 1rem; line-height: 1.2; }
  .ap-h3 { font-size: 1.05rem; font-weight: 600; color: #2a3328; margin: 1.75rem 0 0.5rem; }
  .ap-body { font-size: 16px; line-height: 1.75; color: #2e3830; max-width: 860px; }
  .ap-body p { margin: 0 0 0.9rem; }
  .ap-body ul, .ap-body ol { margin: 0 0 0.9rem; padding-left: 1.4rem; }
  .ap-body li { margin-bottom: 0.35rem; }

  /* Tables */
  .ap-table-wrap { overflow-x: auto; margin: 1rem 0 1.25rem; }
  .ap-table { width: 100%; border-collapse: collapse; font-size: 14px; line-height: 1.5; }
  .ap-table th { text-align: left; font-family: 'DM Mono', monospace; font-size: 10.5px; letter-spacing: 0.08em; text-transform: uppercase; color: #7a8c6e; background: #f7f9f5; border-bottom: 2px solid #d4dece; padding: 0.55rem 0.75rem; white-space: nowrap; }
  .ap-table td { border-bottom: 1px solid #e8f0e4; padding: 0.6rem 0.75rem; vertical-align: top; }
  .ap-table td.ap-num { font-family: 'DM Mono', monospace; font-size: 13px; }
  .ap-pass { color: #3f7a34; font-weight: 600; }
  .ap-fail { color: #a8442f; font-weight: 600; }

  /* Callouts, code, steps */
  .ap-callout { background: #f7f9f5; border-left: 3px solid #8aab7e; border-radius: 0 6px 6px 0; padding: 0.85rem 1.1rem; margin: 1rem 0; font-size: 15px; line-height: 1.65; color: #3e4e38; max-width: 860px; }
  .ap-callout strong { color: #2a3328; }
  .ap-code { background: #1f2a1c; color: #dfe9d9; border-radius: 6px; padding: 1rem 1.25rem; font-family: 'DM Mono', monospace; font-size: 12.5px; line-height: 1.6; overflow-x: auto; margin: 1rem 0; }
  .ap-steps { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 0.75rem; margin: 1rem 0 1.5rem; }
  .ap-step { background: #f7f9f5; border: 1px solid #d4dece; border-radius: 6px; padding: 0.9rem 1rem; }
  .ap-step-num { font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 0.1em; color: #7a8c6e; margin-bottom: 0.25rem; }
  .ap-step-name { font-size: 15px; font-weight: 600; color: #2a3328; margin-bottom: 0.3rem; }
  .ap-step-desc { font-size: 14px; color: #5a6a54; line-height: 1.55; }

  /* Figures */
  .ap-caption { font-size: 12.5px; color: #7a8c6e; margin-top: 0.4rem; }
  .ap-fig { max-width: 760px; margin: 1rem 0; }
  .ap-fig-wide { max-width: 100%; margin: 1rem 0; }
  .ap-fig img, .ap-fig-wide img { width: 100%; height: auto; border-radius: 6px; border: 1px solid #d4dece; display: block; background: #ffffff; }
  .ap-eq { max-width: 760px; margin: 1rem 0 1.25rem; }
  .ap-eq img { max-width: 100%; height: auto; display: block; border-radius: 6px; border: 1px solid #e2ece0; background: #ffffff; padding: 0.75rem; }

  /* Placeholders for things still to add */
  .ap-todo { border: 1.5px dashed #b8c9b0; border-radius: 6px; padding: 1rem 1.25rem; margin: 1rem 0; background: #fbfcfa; font-size: 14.5px; line-height: 1.65; color: #5a6a54; max-width: 860px; }
  .ap-todo-title { font-family: 'DM Mono', monospace; font-size: 10.5px; letter-spacing: 0.12em; text-transform: uppercase; color: #a0753a; margin-bottom: 0.4rem; }

  @media (max-width: 900px) {
    main.container { padding-left: 1.25rem !important; padding-right: 1.25rem !important; }
    .ap-layout { grid-template-columns: 1fr; }
    .ap-toc { position: static; display: none; }
  }
</style>

<div class="ap-page">
<div class="ap-layout">

  <!-- ============ SIDE NAV ============ -->
  <nav class="ap-toc" aria-label="Page sections">
    <div class="ap-toc-label">Contents</div>
    <a href="#overview">Overview</a>
    <a href="#approach">Approach</a>
    <a href="#derivation">Model derivation</a>
    <a class="ap-toc-sub" href="#aircraft">Aircraft block</a>
    <a class="ap-toc-sub" href="#actuator-sensor">Actuator and sensor</a>
    <a class="ap-toc-sub" href="#gust">Gust disturbance</a>
    <a class="ap-toc-sub" href="#assembly">Assembly</a>
    <a href="#model">The full model</a>
    <a href="#verification">Verification</a>
    <a href="#takeaways">Takeaways</a>
    <a href="#team">Group project</a>
  </nav>

  <main class="ap-main">

  <!-- ============ OVERVIEW ============ -->
  <section class="ap-section" id="overview">
    <p class="ap-eyebrow">MAE 3260 · Fall 2026 · Final Group Work</p>
    <h1 class="ap-title">Aircraft Pitch Control</h1>
    <p class="ap-subtitle">
      A single state-space model of an aircraft's pitch dynamics, including the elevator actuator, a pitch-rate sensor with noise, and a turbulence disturbance. It is the backbone that the rest of our group's work plugs into.
    </p>

    <div class="ap-fig">
      <img src="{{ '/assets/images/aircraft-cover-image.jpg' | relative_url }}" alt="Cover image for the Aircraft Pitch Control project">
    </div>

    <div class="ap-stats">
      <div class="ap-stat"><div class="ap-stat-num">8 states</div><div class="ap-stat-label">3 aircraft, 1 actuator, 1 sensor, 3 gust filter</div></div>
      <div class="ap-stat"><div class="ap-stat-num">3 in · 2 out</div><div class="ap-stat-label">Inputs: elevator command, gust noise, sensor noise. Outputs: pitch angle, measured pitch rate</div></div>
      <div class="ap-stat"><div class="ap-stat-num">0.96 rad/s</div><div class="ap-stat-label">Short-period frequency, damping ratio about 0.39</div></div>
      <div class="ap-stat"><div class="ap-stat-num">0.05 s</div><div class="ap-stat-label">Actuator time constant. Sensor: 0.015 s</div></div>
      <div class="ap-stat"><div class="ap-stat-num">236 m/s</div><div class="ap-stat-label">Airspeed used for the gust model</div></div>
    </div>

    <div class="ap-body">
      <p>Our group studied pitch control of a fixed-wing aircraft. The controller's job is to hold straight, level flight even when turbulence pushes the aircraft off course. To design and test a controller, we first need a model of the aircraft that includes the parts that make control hard: an elevator that cannot move instantly, a sensor that is delayed and noisy, and wind gusts.</p>
      <p>My part was to build that model. Concretely, I:</p>
      <ul>
        <li>Started from the University of Michigan CTMS aircraft pitch model and put it in state-space form</li>
        <li>Added the elevator actuator and a pitch-rate sensor as extra states</li>
        <li>Added a third-order von Kármán gust filter as the disturbance input, and a sensor-noise input</li>
        <li>Combined everything into one model, <em>ẋ = Ax + Bu, y = Cx + Du</em>, and checked it against the original Michigan transfer function</li>
      </ul>
    </div>
  </section>

  <!-- ============ APPROACH ============ -->
  <section class="ap-section" id="approach">
    <p class="ap-label">Method</p>
    <h2 class="ap-h2">Approach and assumptions</h2>
    <div class="ap-body">
      <p>The model is built in blocks, so each piece can be derived and checked on its own before it is combined with the others.</p>
    </div>

    <div class="ap-steps">
      <div class="ap-step"><div class="ap-step-num">STEP 01</div><div class="ap-step-name">Aircraft block</div><div class="ap-step-desc">Start from the Michigan model with states α, q, θ and the elevator deflection δ as an input.</div></div>
      <div class="ap-step"><div class="ap-step-num">STEP 02</div><div class="ap-step-name">Actuator and sensor</div><div class="ap-step-desc">Turn δ into a state driven by the elevator command, and add a lagged pitch-rate sensor with additive noise.</div></div>
      <div class="ap-step"><div class="ap-step-num">STEP 03</div><div class="ap-step-name">Gust disturbance</div><div class="ap-step-desc">Drive a third-order von Kármán filter with white noise, and feed its output into the aircraft through angle of attack.</div></div>
      <div class="ap-step"><div class="ap-step-num">STEP 04</div><div class="ap-step-name">Assemble and verify</div><div class="ap-step-desc">Combine into one 8-state model, then check poles, the transfer function, controllability, and observability.</div></div>
    </div>

    <h3 class="ap-h3">Assumptions</h3>
    <div class="ap-table-wrap">
      <table class="ap-table">
        <thead><tr><th>Assumption</th><th>What it means</th></tr></thead>
        <tbody>
          <tr><td>Short-period, linearized</td><td>Small perturbations about steady, level flight at constant airspeed and altitude. Pitch decouples from lateral motion and reduces to three states: angle of attack α, pitch rate q, and pitch angle θ. The slow phugoid (speed) mode is neglected.</td></tr>
          <tr><td>Baseline aircraft</td><td>The University of Michigan CTMS pitch model, based on Boeing commercial aircraft data.</td></tr>
          <tr><td>First-order actuator and sensor</td><td>Time constants τ<sub>a</sub> = 0.05 s and τ<sub>s</sub> = 0.015 s.</td></tr>
          <tr><td>Gust through angle of attack</td><td>A vertical gust w<sub>g</sub> changes the effective angle of attack by w<sub>g</sub>/V, where V is airspeed.</td></tr>
          <tr><td>Linear time-invariant</td><td>All parameters are constant, so the state-space tools from class apply.</td></tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- ============ DERIVATION ============ -->
  <section class="ap-section" id="derivation">
    <p class="ap-label">Part 1</p>
    <h2 class="ap-h2">Model derivation</h2>

    <h3 class="ap-h3" id="aircraft">Aircraft block</h3>
    <div class="ap-body">
      <p>The Michigan model is already in state-variable form. Its states are angle of attack α, pitch rate q, and pitch angle θ, its input is the elevator deflection δ, and its output is θ. Michigan scales q by 56.7 s⁻¹ (the same 2V/c̄ factor Karen uses to find airspeed), so the physical pitch rate is 56.7·q.</p>
    </div>

    <h3 class="ap-h3" id="actuator-sensor">Actuator and sensor</h3>
    <div class="ap-body">
      <p>The elevator cannot move instantly, so δ becomes a state driven by the command δ<sub>cmd</sub>. In matrix form, the δ column moves from <em>B</em> into <em>A</em>. The sensor measures pitch rate through a first-order lag and adds noise <em>n</em>. Because the noise adds directly to the measurement, it enters through <em>D</em> and not <em>B</em>.</p>
    </div>
    <div class="ap-eq">
      <img src="{{ '/assets/images/latex-screenshot-1.png' | relative_url }}" alt="Michigan aircraft equations, actuator equation, and pitch-rate sensor equations">
      <p class="ap-caption">Aircraft, actuator, and sensor equations</p>
    </div>

    <h3 class="ap-h3" id="gust">Gust disturbance</h3>
    <div class="ap-body">
      <p>White noise <em>w</em> drives a third-order von Kármán gust filter. Karen Chen derived its constants from the von Kármán turbulence model. I wrote the filter in controllable canonical form (Ogata, Eq. 9-3) so it fits directly into the state-space structure, with three filter states x<sub>g1</sub>, x<sub>g2</sub>, x<sub>g3</sub> and an output w<sub>g</sub>.</p>
      <p>The gust shifts the effective angle of attack to α + w<sub>g</sub>/V. Since α appears in the α̇ and q̇ equations, the gust adds one term to each, scaled by the gains k<sub>α</sub> = −0.313/V and k<sub>q</sub> = −0.0139/V. It does not appear in the θ̇ equation, because θ̇ does not depend on α.</p>
    </div>
    <div class="ap-eq">
      <img src="{{ '/assets/images/latex-screenshot-2.png' | relative_url }}" alt="Gust filter transfer function and state equations, and the gust terms added to the alpha and q equations">
      <p class="ap-caption">Gust filter and its coupling into the aircraft</p>
    </div>

    <h3 class="ap-h3" id="assembly">Assembly</h3>
    <div class="ap-body">
      <p>The full model has state <em>x</em> = [α, q, θ, δ, q<sub>m</sub>, x<sub>g1</sub>, x<sub>g2</sub>, x<sub>g3</sub>], input <em>u</em> = [δ<sub>cmd</sub>, w, n], and output <em>y</em> = [θ, y<sub>q</sub>].</p>
    </div>
    <div class="ap-callout">
      <strong>Why the block structure matters.</strong> The actuator and gust states drive the aircraft, and the sensor reads it, but the aircraft never drives the actuator or the gust filter, and the sensor drives nothing. This makes <em>A</em> block-triangular, so the poles of the full model are just the poles of each block together. Adding the actuator, sensor, and gust therefore does not move the aircraft's own poles, which made each block easy to check on its own.
    </div>
  </section>

  <!-- ============ FULL MODEL ============ -->
  <section class="ap-section" id="model">
    <p class="ap-label">Part 2</p>
    <h2 class="ap-h2">The full model</h2>
    <div class="ap-body">
      <p>The matrices below are the model in symbolic form, followed by the constants the group agreed on.</p>
    </div>
    <div class="ap-eq">
      <img src="{{ '/assets/images/latex-screenshot-3.png' | relative_url }}" alt="Full state-space model with state, input, and output vectors and matrices A, B, C, D">
      <p class="ap-caption">Full state-space model, <em>ẋ = Ax + Bu, y = Cx + Du</em></p>
    </div>

    <div class="ap-table-wrap">
      <table class="ap-table">
        <thead><tr><th>Constant</th><th>Value</th><th>Source</th></tr></thead>
        <tbody>
          <tr><td>τ<sub>a</sub> (actuator)</td><td class="ap-num">0.05 s</td><td>Mateo Garces, based on a generic F-16 horizontal-tail model</td></tr>
          <tr><td>τ<sub>s</sub> (sensor)</td><td class="ap-num">0.015 s</td><td>Group value (Mateo's sensor model)</td></tr>
          <tr><td>V (airspeed)</td><td class="ap-num">236 m/s</td><td>Karen Chen, from 2V/c̄ = 56.7 with c̄ = 8.3 m</td></tr>
          <tr><td>a<sub>0</sub>, a<sub>1</sub>, a<sub>2</sub></td><td class="ap-num">0.0977, 0.9937, 2.482</td><td>Karen Chen, von Kármán filter (L = 762 m, σ = 2.13 m/s)</td></tr>
          <tr><td>b<sub>0</sub>, b<sub>1</sub>, b<sub>2</sub></td><td class="ap-num">0.3740, 3.318, 1.326</td><td>Karen Chen, von Kármán filter</td></tr>
          <tr><td>k<sub>α</sub>, k<sub>q</sub></td><td class="ap-num">−1.326×10⁻³, −5.890×10⁻⁵</td><td>−0.313/V and −0.0139/V</td></tr>
        </tbody>
      </table>
    </div>

    <div class="ap-body">
      <p>With these constants, the numerical <em>A</em> matrix and the <em>B</em> matrix are:</p>
    </div>
    <div class="ap-eq">
      <img src="{{ '/assets/images/latex-screenshot-4.png' | relative_url }}" alt="Numerical A and B matrices with the group's final constants">
      <p class="ap-caption">Numerical <em>A</em> and <em>B</em> with the final constants</p>
    </div>
    <div class="ap-body">
      <p>The gust-coupling entries in the first two rows are small (10⁻³ to 10⁻⁵) because the airspeed is large, so a gust of a few m/s changes the angle of attack by only a few thousandths of a radian.</p>
    </div>
  </section>

  <!-- ============ VERIFICATION ============ -->
  <section class="ap-section" id="verification">
    <p class="ap-label">Part 3</p>
    <h2 class="ap-h2">Verification</h2>
    <div class="ap-body">
      <p>I checked the model four ways, using the final constants from the table above.</p>
    </div>

    <div class="ap-table-wrap">
      <table class="ap-table">
        <thead><tr><th>Check</th><th>Result</th><th>Status</th></tr></thead>
        <tbody>
          <tr><td>Poles <code>eig(A)</code></td><td>8 poles: 0 and −0.37 ± 0.89j (aircraft short period, ω<sub>n</sub> ≈ 0.96 rad/s, ζ ≈ 0.39), −20 (actuator), −66.7 (sensor), and −2.01, −0.316, −0.154 (gust filter). Only the integrator at 0 (θ) is not asymptotically stable.</td><td class="ap-pass">✓ As expected</td></tr>
          <tr><td>Transfer function</td><td>δ<sub>cmd</sub> → θ matches Michigan's (1.151s + 0.1774) / (s³ + 0.739s² + 0.921s) times the actuator factor 1/(τ<sub>a</sub>s + 1), with a relative error of about 10⁻¹¹ over 0.01 to 100 rad/s.</td><td class="ap-pass">✓ Matches</td></tr>
          <tr><td>Controllability</td><td>With δ<sub>cmd</sub> alone, the three gust modes are uncontrollable, as expected because <em>w</em> drives them. With [δ<sub>cmd</sub>, w], all 8 modes are controllable.</td><td class="ap-pass">✓ As expected</td></tr>
          <tr><td>Observability</td><td>With y = [θ, y<sub>q</sub>], all 8 modes are observable, though the gust modes only weakly because the gust coupling is small. With pitch rate alone, the θ integrator is unobservable.</td><td class="ap-pass">✓ As expected</td></tr>
        </tbody>
      </table>
    </div>

    <h3 class="ap-h3">MATLAB implementation</h3>
    <div class="ap-body"><p>The script below builds the model and runs the pole and transfer-function checks.</p></div>
<pre class="ap-code">% Constants (group values)
V = 236; tau_a = 0.05; tau_s = 0.015;
a0 = 0.0977; a1 = 0.9937; a2 = 2.482;
b0 = 0.3740; b1 = 3.318;  b2 = 1.326;
k_alpha = -0.313/V;  k_q = -0.0139/V;

% State order: [alpha q theta delta q_m xg1 xg2 xg3]
A = zeros(8);
A(1,[1 2 4]) = [-0.313   56.7    0.232];
A(2,[1 2 4]) = [-0.0139 -0.426   0.0203];
A(3,2)       = 56.7;
A(4,4)       = -1/tau_a;
A(5,[2 5])   = [56.7/tau_s  -1/tau_s];
A(6,7) = 1;  A(7,8) = 1;
A(8,[6 7 8]) = [-a0 -a1 -a2];
A(1,[6 7 8]) = k_alpha*[b0 b1 b2];
A(2,[6 7 8]) = k_q*[b0 b1 b2];

B = zeros(8,3);  B(4,1) = 1/tau_a;  B(8,2) = 1;
C = zeros(2,8);  C(1,3) = 1;  C(2,5) = 1;
D = [0 0 0; 0 0 1];

sys = ss(A,B,C,D, ...
    'StateName', {'alpha','q','theta','delta','q_m','xg1','xg2','xg3'}, ...
    'InputName', {'delta_cmd','w','n'}, ...
    'OutputName',{'theta','y_q'});

eig(A)                                  % pole check

% Transfer function check: delta_cmd -> theta vs Michigan times actuator
P_mich = tf([1.151 0.1774],[1 0.739 0.921 0]);
G_act  = tf(1,[tau_a 1]);
bode(minreal(sys(1,1)), P_mich*G_act)   % curves should overlap</pre>
    <div class="ap-callout">
      <strong>Controllability and observability.</strong> The entries of <em>A</em> range from 10⁻⁵ to 3780, so MATLAB's <code>ctrb</code> and <code>obsv</code> rank tests are badly scaled and can report a rank deficit that is not real. I used the PBH test instead: at each pole <em>p</em>, the model is controllable if <code>rank([p*eye(8)-A, B])</code> is 8, and observable if <code>rank([p*eye(8)-A; C])</code> is 8.
    </div>
  </section>

  <!-- ============ TAKEAWAYS ============ -->
  <section class="ap-section" id="takeaways">
    <p class="ap-label">Part 4</p>
    <h2 class="ap-h2">Takeaways and limitations</h2>
    <div class="ap-body">
      <ul>
        <li><strong>State space as a common interface.</strong> Writing the model as separate blocks let my teammates' work drop in without changing the aircraft equations. When the group's final time constants and gust constants arrived, I only had to replace numbers.</li>
        <li><strong>Pitch rate alone is not enough.</strong> Because θ feeds no other state, a pitch-rate gyro cannot reconstruct pitch angle. A realistic controller needs an attitude measurement or an observer. The output θ in my model is ideal, so a controller built on it should account for that.</li>
        <li><strong>Linearization limits.</strong> The model is valid only for small motions around steady, level flight, and it neglects the slow phugoid mode. Large maneuvers or very different flight conditions would need a nonlinear model.</li>
        <li><strong>Checking a model matters.</strong> Matching the original Michigan transfer function, and checking that the poles split cleanly into blocks, gave confidence that adding the actuator, sensor, and gust did not break the aircraft dynamics.</li>
      </ul>
    </div>
  </section>

  <!-- ============ GROUP ============ -->
  <section class="ap-section" id="team">
    <p class="ap-label">Context</p>
    <h2 class="ap-h2">How this fits the group project</h2>
    <div class="ap-body">
      <p>This page covers my part. The other three parts connect to the model like this:</p>
    </div>
    <div class="ap-table-wrap">
      <table class="ap-table">
        <thead><tr><th>Teammate</th><th>Their part</th><th>How it connects to my model</th><th>Portfolio</th></tr></thead>
        <tbody>
          <tr><td>Gurjot Gill</td><td>Pitch-tracking performance requirements: overshoot, settling time, steady-state error</td><td>These are the limits a controller on my model is evaluated against</td><td><a href="https://cornell-mae-ug.github.io/fa25-portfolio-Gurjot-Gill/projects/aircraft-pitch/">Gurjot's portfolio</a></td></tr>
          <tr><td>Mateo Garces</td><td>Elevator actuator and pitch-rate sensor models</td><td>Provides the time constants and sensor noise level for the δ and q<sub>m</sub> states and the noise input <em>n</em></td><td>TODO: add link</td></tr>
          <tr><td>Karen Chen</td><td>Von Kármán gust model and the combined MATLAB simulation</td><td>Provides the gust filter constants and airspeed for the gust states and the input <em>w</em></td><td>TODO: add link</td></tr>
        </tbody>
      </table>
    </div>
  </section>

  </main>
</div><!-- end layout -->
</div><!-- end ap-page -->