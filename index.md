---
layout: default
title: Joaquin Perez
---

<style>
    .jp { --accent: #B31B1B; --line: rgba(127,127,127,.22); --muted: rgba(127,127,127,.95);
        width: min(1200px, 94vw); position: relative; left: 50%; transform: translateX(-50%); margin: 0; }
  .jp * { box-sizing: border-box; }

  /* hero */
  .jp-hero { display: flex; gap: 2rem; align-items: center; margin: 1.5rem 0 2.25rem; }
  .jp-photo { width: 180px; height: 180px; flex-shrink: 0; border-radius: 50%; object-fit: cover; border: 3px solid var(--accent); box-shadow: 0 10px 30px rgba(0,0,0,.18); }
  .jp-eyebrow { font-size: .78rem; letter-spacing: .14em; text-transform: uppercase; color: var(--accent); font-weight: 700; margin: 0 0 .35rem; }
  .jp-name { font-size: 2.6rem; line-height: 1.05; margin: 0 0 .6rem; font-weight: 800; letter-spacing: -.02em; }
  .jp-tagline { font-size: 1.08rem; line-height: 1.5; margin: 0 0 1rem; color: var(--muted); }
  .jp-chips { display: flex; flex-wrap: wrap; gap: .45rem; }
  .jp-chip { font-size: .8rem; padding: .3rem .7rem; border: 1px solid var(--line); border-radius: 999px; white-space: nowrap; }

  /* stats */
  .jp-stats { display: grid; grid-template-columns: repeat(4, 1fr); border: 1px solid var(--line); border-radius: 14px; overflow: hidden; margin-bottom: 2.25rem; }
  .jp-stat { padding: 1rem .9rem; text-align: center; border-right: 1px solid var(--line); }
  .jp-stat:last-child { border-right: none; }
  .jp-stat b { display: block; font-size: 1.5rem; font-weight: 800; color: var(--accent); line-height: 1.1; }
  .jp-stat span { font-size: .78rem; color: var(--muted); }

  /* sections */
  .jp h2 { font-size: .85rem; letter-spacing: .14em; text-transform: uppercase; margin: 0 0 .9rem; padding-bottom: .45rem; border-bottom: 1px solid var(--line); }
  .jp-about p { font-size: 1.02rem; line-height: 1.7; margin: 0 0 1rem; }
  .jp-section { margin-bottom: 2.25rem; }

  /* cards */
  .jp-cards { display: grid; grid-template-columns: repeat(2, 1fr); gap: .9rem; }
  .jp-card { border: 1px solid var(--line); border-left: 3px solid var(--accent); border-radius: 10px; padding: 1rem 1.1rem; transition: transform .15s ease, box-shadow .15s ease; }
  .jp-card:hover { transform: translateY(-2px); box-shadow: 0 8px 22px rgba(0,0,0,.12); }
  .jp-card-role { font-size: .74rem; letter-spacing: .1em; text-transform: uppercase; color: var(--accent); font-weight: 700; margin: 0 0 .25rem; }
  .jp-card-title { font-weight: 700; font-size: 1.02rem; margin: 0 0 .35rem; }
  .jp-card-body { font-size: .9rem; line-height: 1.5; color: var(--muted); margin: 0; }

  /* buttons */
  .jp-cta { display: flex; gap: .75rem; flex-wrap: wrap; margin-top: .5rem; }
  .jp-btn { display: inline-block; padding: .7rem 1.3rem; border-radius: 8px; font-weight: 700; font-size: .95rem; text-decoration: none !important; border: 2px solid var(--accent); transition: all .15s ease; }
  .jp-btn-primary { background: var(--accent); color: #fff !important; }
  .jp-btn-primary:hover { filter: brightness(1.1); transform: translateY(-1px); }
  .jp-btn-ghost { color: var(--accent) !important; }
  .jp-btn-ghost:hover { background: var(--accent); color: #fff !important; }

  @media (max-width: 680px) {
    .jp-hero { flex-direction: column; text-align: center; }
    .jp-chips { justify-content: center; }
    .jp-name { font-size: 2.1rem; }
    .jp-stats { grid-template-columns: repeat(2, 1fr); }
    .jp-stat:nth-child(2) { border-right: none; }
    .jp-stat:nth-child(-n+2) { border-bottom: 1px solid var(--line); }
    .jp-cards { grid-template-columns: 1fr; }
  }
</style>

<div class="jp">

  <div class="jp-hero">
    <img src="{{ '/assets/images/profile-pic.JPG' | relative_url }}" alt="Joaquin Perez" class="jp-photo">
    <div>
      <p class="jp-eyebrow">Mechanical Engineering · Cornell '28</p>
      <h1 class="jp-name">Joaquin Perez</h1>
      <p class="jp-tagline">Engineer by training, operator by instinct. I work where technical problems meet business decisions.</p>
      <div class="jp-chips">
        <span class="jp-chip">San Juan, PR → Ithaca, NY</span>
        <span class="jp-chip">Incoming @ L'Oréal</span>
        <span class="jp-chip">Cornell Hyperloop</span>
        <span class="jp-chip">Eagle Scout</span>
      </div>
    </div>
  </div>

  <div class="jp-stats">
    <div class="jp-stat"><b>3.77</b><span>GPA</span></div>
    <div class="jp-stat"><b>30+</b><span>Corporate partners managed</span></div>
    <div class="jp-stat"><b>2×</b><span>Event attendance at ALPFA</span></div>
    <div class="jp-stat"><b>200+</b><span>Hours on Eagle project</span></div>
  </div>

  <div class="jp-section jp-about">
    <h2>About</h2>
    <p>
      I'm a Mechanical Engineering student at Cornell from San Juan, Puerto Rico. I like the technical side, but what pulls me in is the layer above it: how projects get scoped, funded, sold and run. That's where I want to build my career.
    </p>
    <p>
      I've worked on both sides of that line. At Jacobs I worked in project controls on water infrastructure in Puerto Rico. On Cornell Hyperloop I work on magnetic levitation, and before that I led marketing and sponsorships. As VP of Outreach for ALPFA, I managed relationships with 30+ corporate partners. This summer I'm joining L'Oréal on the commercial side in NYC.
    </p>
    <p>
      Outside of work you'll find me in the gym, watching football, or getting deep into fashion and fragrances.
    </p>
  </div>

  <div class="jp-section">
    <h2>What I've Been Up To</h2>
    <div class="jp-cards">
      <div class="jp-card">
        <p class="jp-card-role">Summer 2027 · Incoming</p>
        <p class="jp-card-title">L'Oréal: Commercial Intern</p>
        <p class="jp-card-body">Joining the commercial side of the world's largest beauty company in New York City.</p>
      </div>
      <div class="jp-card">
        <p class="jp-card-role">Summer 2026</p>
        <p class="jp-card-title">Jacobs: Project Controls Intern</p>