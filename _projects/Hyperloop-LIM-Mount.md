---
layout: project
title: Variable Height LIM Mount
description: Project for Cornell Hyperloop
season: Fall
year: 2026
technologies: [SolidWorks, ANSYS, 3D Printing, Machining]
image: /assets/images/LIM-Mount-V3.png
---

<style>
  .container { max-width: 1000px; padding: 0 1.5rem; }
  .project-image { display: none; }

  .pc { font-size: 1.05rem; line-height: 1.8; color: #333; }
  .pc h1 { font-size: 2.2rem; margin: 0 0 0.5rem; }
  .pc h2 { font-size: 1.45rem; margin: 2.25rem 0 0.75rem; border-bottom: 2px solid #d0d4e0; padding-bottom: 0.3rem; }
  .pc p { margin: 0 0 1rem; }
  .pc ul { margin: 0 0 1rem 1.3rem; }
  .pc li { margin-bottom: 0.4rem; }
  .pc hr { border: none; border-top: 1px solid #e2e4ec; margin: 2rem 0; }

  .stat-bar { display: flex; gap: 12px; margin: 1.25rem 0 1.5rem; flex-wrap: wrap; }
  .stat-box { flex: 1; min-width: 130px; background: #eceef5; border-radius: 8px; padding: 0.75rem 1rem; }
  .stat-box .val { font-size: 1.35rem; font-weight: 700; color: #3a3f58; line-height: 1; }
  .stat-box .lbl { font-size: 0.72rem; color: #666; margin-top: 4px; text-transform: uppercase; letter-spacing: 0.04em; }

  .sbs { display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; align-items: center; margin: 1rem 0 1.5rem; }
  .sbs img, .img-full img { width: 100%; height: auto; border-radius: 8px; box-shadow: 0 3px 10px rgba(0,0,0,0.13); display: block; }
  .img-full { width: 90%; margin: 1.25rem auto; }
  .img-caption { font-size: 0.75rem; color: #777; text-align: center; margin-top: 5px; font-style: italic; }

  .issue { background: #fff6e5; border-left: 4px solid #e0a030; border-radius: 0 6px 6px 0; padding: 0.7rem 1rem; margin: 1rem 0; }

  .steps { counter-reset: step; list-style: none; margin: 0; padding: 0; }
  .steps li { counter-increment: step; display: flex; gap: 0.9rem; align-items: center; padding: 0.5rem 0; border-bottom: 1px solid #e2e4ec; }
  .steps li::before { content: counter(step); flex: 0 0 1.8rem; height: 1.8rem; line-height: 1.8rem; text-align: center; border-radius: 50%; background: #3a3f58; color: #fff; font-size: 0.85rem; font-weight: 700; }
  .steps li:last-child { border-bottom: none; }

  .goals { background: #eceef5; border-radius: 8px; padding: 0.9rem 1.2rem 0.4rem; margin: 1rem 0; }
  .ver { border: 1px solid #d0d4e0; border-radius: 10px; padding: 1.1rem 1.3rem 0.4rem; margin: 1.5rem 0; background: #fff; }
  .ver h3 { margin: 0 0 0.5rem; font-size: 1.2rem; color: #3a3f58; }
  .tag { display: inline-block; font-size: 0.72rem; font-weight: 700; letter-spacing: 0.04em; text-transform: uppercase; padding: 2px 9px; border-radius: 99px; margin: 0 6px 6px 0; }
  .tag-bad { background: #fbe4e0; color: #a8442f; }
  .tag-good { background: #e0f0e0; color: #3a7d44; }
  .tag-wip { background: #fff0cf; color: #9a6a10; }
  .ver img { width: 100%; height: auto; border-radius: 8px; box-shadow: 0 3px 10px rgba(0,0,0,0.13); display: block; }
  @media (max-width: 700px) { .sbs { grid-template-columns: 1fr; } }
</style>

<div class="pc">

<h1>Variable Height LIM Mount</h1>
<p>Cornell Hyperloop's pod uses a linear induction motor (LIM) for propulsion. I redesigned the LIM mounting hardware so the motor can be adjusted relative to the track, serviced easily, and cooled.</p>

<div class="stat-bar">
  <div class="stat-box"><div class="val">FS = 6</div><div class="lbl">Minimum safety factor</div></div>
  <div class="stat-box"><div class="val">150 lb</div><div class="lbl">Simulated propulsion load</div></div>
  <div class="stat-box"><div class="val">Fall 2026</div><div class="lbl">Cornell Hyperloop</div></div>
</div>

<h2>Design Goals</h2>
<div class="goals">
  <ul>
    <li><strong>Support the LIM</strong> under propulsion loads</li>
    <li><strong>Stay out of the way of the cooling system</strong></li>
    <li><strong>Adjustable height:</strong> 3 mm to 6 mm above the track</li>
    <li><strong>Keep the LIM level</strong> to the track at every height</li>
  </ul>
</div>
<p>The hard part is an adjustment that is strong enough to carry the LIM, holds its height without rattling out of position, and keeps the LIM level. I considered a rack and pinion and linear guide rails, and my main questions were strength, whether they hold a set height, and whether I could source the right parts.</p>

<h2>Design Process</h2>

<div class="ver">
  <h3>Version 1: Original</h3>
  <span class="tag tag-good">Clears cooling</span><span class="tag tag-bad">Too high (~150-200 mm from track)</span>
  <div class="sbs">
    <img src="{{ '/assets/images/LIM-Mount-V1.png' | relative_url }}" alt="LIM mount version 1">
    <p>The first design sits a few inches above the track, well outside the 3-6 mm target, but it leaves the cooling system completely unobstructed.</p>
  </div>
</div>

<div class="ver">
  <h3>Version 2: Low, fixed height</h3>
  <span class="tag tag-good">~25-50 mm from track</span><span class="tag tag-bad">Blocks cooling</span><span class="tag tag-bad">Fixed height</span>
  <div class="sbs">
    <img src="{{ '/assets/images/LIM-Mount-V2.png' | relative_url }}" alt="LIM mount version 2">
    <p>This version sits much lower, and washers on the four corner screws can bring it down to about 6 mm. It interferes with the cooling system, though. If the pod's wheels can sit deeper in the pod, this design becomes viable, but an adjustable version is better for future pod iterations.</p>
  </div>
</div>

<div class="ver">
  <h3>Version 3: Adjustable height, clear of cooling</h3>
  <span class="tag tag-good">Adjustable height</span><span class="tag tag-good">Clears cooling</span><span class="tag tag-wip">Going on the pod</span>
  <div class="sbs">
    <img src="{{ '/assets/images/LIM-Mount-V3.png' | relative_url }}" alt="LIM mount version 3">
    <p>On 11/4 I reworked Version 2 into a variable-height mount that leaves gaps for the cooling system. This is the design I expect to go on the pod.</p>
  </div>
</div>

<h2>Cooling Integration</h2>
<div class="img-full">
  <img src="{{ '/assets/images/LIM-Mount-Cooling.png' | relative_url }}" alt="Cooling system mounted above the LIM mount">
  <p class="img-caption">Cooling system sitting above the mount</p>
</div>

<h2>LIM Cover with Access Port</h2>
<div class="sbs">
  <div>
    <img src="{{ '/assets/images/LIM-Core.png' | relative_url }}" alt="Custom LIM core built from stacked metal sheets">
    <p class="img-caption">Our custom LIM so far: stacked metal sheets held together by threaded rods</p>
  </div>
  <p>The LIM is built from a stack of thin metal sheets clamped together by threaded rods. Taking those rods out to get at the motor would mean disassembling the whole stack, so a cover that bolts directly over the LIM would make every repair a teardown. I designed the cover with a removable access port so the LIM can be serviced without touching the hardware that holds the sheets together.</p>
</div>

<div class="sbs">
  <ul>
    <li>Thin, heat-resistant plastic cover protects the LIM</li>
    <li>Removable, so the LIM can be serviced without removing the bolts that hold the metal sheets together</li>
    <li>LIM teeth sit in grooves in the bottom plate</li>
  </ul>
  <div>
    <img src="{{ '/assets/images/LIM-Cover.png' | relative_url }}" alt="LIM cover CAD">
    <p class="img-caption">Cover with removable access port</p>
  </div>
</div>
<div class="issue"><strong>Open issue:</strong> we don't have a 3D printer large enough to print the cover, so I'm weighing outsourcing against a modular design.</div>

<h2>ANSYS Results</h2>
<div class="img-full">
  <img src="{{ '/assets/images/LIM-Mount-Ansys-FOS.png' | relative_url }}" alt="ANSYS safety factor results">
  <p class="img-caption">ANSYS Static Structural: safety factor</p>
</div>
<p>I simulated gravity plus a 150 lb load representing propulsion force. The <strong>minimum factor of safety is 6</strong>, which gave me enough confidence to move to manufacturing.</p>

<h2>Next Steps</h2>
<ol class="steps">
  <li>Update BOM: confirm what we have in the ELL vs. what to order, and finalize the cover material and print method</li>
  <li>Order materials the week we return in the spring</li>
  <li>Manufacture</li>
  <li>Assemble</li>
  <li>Test</li>
  <li>Integrate</li>
  <li>Report</li>
</ol>

</div>