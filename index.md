---
layout: default
title: Home
---

<style>
  @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600&display=swap');

    html, body { background: #0A0A0E !important; color: #EDEDF1 !important; }

  header, .site-header, .navbar, .masthead, .site-nav {
    background: rgba(10,10,14,.72) !important;
    backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px);
    border-bottom: 1px solid rgba(255,255,255,.08) !important;
    box-shadow: none !important;
    position: sticky; top: 0; z-index: 50;
  }
  header a, .site-header a, .navbar a, .site-nav a {
    font-family: 'Inter', system-ui, sans-serif !important;
    font-size: .95rem !important; font-weight: 500 !important;
    color: #9B9BA8 !important; text-decoration: none !important; transition: color .2s;
  }
  header a:hover, .site-header a:hover, .navbar a:hover, .site-nav a:hover { color: #fff !important; }
  header a:first-child, .site-title, .navbar-brand {
    font-family: 'Space Grotesk', sans-serif !important;
    font-size: 1.15rem !important; font-weight: 700 !important;
    letter-spacing: -.02em; color: #fff !important;
  }

  footer, .site-footer { background: #0A0A0E !important; color: #9B9BA8 !important; border-top: 1px solid rgba(255,255,255,.08) !important; }

   .jp {
    --accent: #E0393E; --accent2: #FF8A5B; --bg: #0A0A0E; --card: rgba(255,255,255,.035);
    --line: rgba(255,255,255,.09); --text: #EDEDF1; --muted: #9B9BA8;
    position: relative; left: 50%; transform: translateX(-50%);
    width: min(1240px, calc(100vw - 24px));
    background: transparent; color: var(--text);
    overflow: hidden; isolation: isolate;
    padding: clamp(20px, 4vw, 56px) clamp(20px, 4vw, 56px) clamp(40px, 6vw, 80px);
    margin: 0;
    font-family: 'Inter', system-ui, sans-serif; line-height: 1.6;
  }
  .jp *, .jp *::before, .jp *::after { box-sizing: border-box; }
  .jp h1, .jp h2, .jp h3, .jp p { margin: 0; padding: 0; border: 0; color: inherit; }
  .jp h1, .jp h2, .jp h3 { font-family: 'Space Grotesk', 'Inter', sans-serif; }
  .jp img { max-width: none; }

  /* ---------- background ---------- */
  .jp-bg { position: absolute; inset: 0; z-index: -1; pointer-events: none; }
  .jp-blob { position: absolute; border-radius: 50%; filter: blur(90px); opacity: .55; animation: jp-drift 18s ease-in-out infinite alternate; }
  .jp-blob.a { width: 520px; height: 520px; background: var(--accent); top: -220px; right: -120px; opacity: .32; }
  .jp-blob.b { width: 420px; height: 420px; background: var(--accent2); bottom: -200px; left: -140px; opacity: .18; animation-delay: -6s; }
  .jp-grid {
    position: absolute; inset: 0;
    background-image: linear-gradient(var(--line) 1px, transparent 1px), linear-gradient(90deg, var(--line) 1px, transparent 1px);
    background-size: 56px 56px; opacity: .35;
    mask-image: radial-gradient(ellipse 70% 55% at 50% 20%, #000 30%, transparent 75%);
    -webkit-mask-image: radial-gradient(ellipse 70% 55% at 50% 20%, #000 30%, transparent 75%);
  }
  @keyframes jp-drift { to { transform: translate(-60px, 50px) scale(1.12); } }

  /* ---------- hero ---------- */
  .jp-hero { display: grid; grid-template-columns: auto 1fr; gap: clamp(28px, 5vw, 64px); align-items: center; padding-bottom: clamp(40px, 6vw, 72px); }
  .jp-ring { position: relative; width: clamp(170px, 20vw, 230px); aspect-ratio: 1; isolation: isolate; }
  .jp-ring::before {
    content: ""; position: absolute; inset: -5px; border-radius: 50%; z-index: -1;
    background: conic-gradient(var(--accent), var(--accent2), transparent 35%, transparent 60%, var(--accent));
    animation: jp-spin 7s linear infinite;
  }
  .jp-ring::after { content: ""; position: absolute; inset: -40px; border-radius: 50%; z-index: -2; background: radial-gradient(circle, rgba(224,57,62,.35), transparent 65%); }
  .jp-ring img { width: 100%; height: 100%; border-radius: 50%; object-fit: cover; border: 5px solid var(--bg); display: block; }
  @keyframes jp-spin { to { transform: rotate(360deg); } }

  .jp-status {
    display: inline-flex; align-items: center; gap: .55rem;
    font-size: .8rem; font-weight: 500; padding: .4rem .85rem; border-radius: 999px;
    background: rgba(255,255,255,.05); border: 1px solid var(--line); margin-bottom: 1.1rem;
  }
  .jp-dot { width: 8px; height: 8px; border-radius: 50%; background: #3DDC84; box-shadow: 0 0 0 0 rgba(61,220,132,.6); animation: jp-pulse 2s infinite; }
  @keyframes jp-pulse { 70% { box-shadow: 0 0 0 9px rgba(61,220,132,0); } 100% { box-shadow: 0 0 0 0 rgba(61,220,132,0); } }

  .jp-name {
    font-size: clamp(2.8rem, 7.2vw, 5.6rem); line-height: .95; font-weight: 700; letter-spacing: -.035em;
    background: linear-gradient(180deg, #fff 30%, #8E8E9A); -webkit-background-clip: text; background-clip: text; color: transparent !important;
    margin-bottom: .9rem !important;
  }
  .jp-words { font-family: 'Space Grotesk', sans-serif; font-size: clamp(1.1rem, 2.2vw, 1.5rem); font-weight: 600; letter-spacing: -.01em; margin-bottom: .6rem !important; }
  .jp-words span { color: var(--accent); }
  .jp-sub { color: var(--muted) !important; font-size: 1.05rem; max-width: 52ch; }

  /* ---------- stats ---------- */
  .jp-stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 1px; background: var(--line); border: 1px solid var(--line); border-radius: 20px; overflow: hidden; margin-bottom: clamp(40px, 6vw, 72px); }
  .jp-stat { background: var(--bg); padding: clamp(18px, 2.5vw, 28px) 20px; }
  .jp-stat b { display: block; font-family: 'Space Grotesk', sans-serif; font-size: clamp(1.9rem, 3.6vw, 2.8rem); font-weight: 700; letter-spacing: -.03em; line-height: 1.05;
    background: linear-gradient(120deg, var(--accent), var(--accent2)); -webkit-background-clip: text; background-clip: text; color: transparent; }
  .jp-stat span { font-size: .85rem; color: var(--muted); }

  /* ---------- marquee ---------- */
  .jp-marquee { position: relative; overflow: hidden; border-top: 1px solid var(--line); border-bottom: 1px solid var(--line); padding: 16px 0; margin: 0 calc(-1 * clamp(28px, 5vw, 72px)) clamp(40px, 6vw, 72px);
    mask-image: linear-gradient(90deg, transparent, #000 12%, #000 88%, transparent); -webkit-mask-image: linear-gradient(90deg, transparent, #000 12%, #000 88%, transparent); }
  .jp-track { display: flex; width: max-content; animation: jp-scroll 38s linear infinite; }
  .jp-track span { font-family: 'Space Grotesk', sans-serif; font-size: 1.05rem; font-weight: 500; color: var(--muted); white-space: nowrap; padding: 0 1.4rem; }
  .jp-track span::after { content: "✦"; color: var(--accent); margin-left: 2.8rem; font-size: .75rem; vertical-align: middle; }
  .jp-marquee:hover .jp-track { animation-play-state: paused; }
  @keyframes jp-scroll { to { transform: translateX(-50%); } }

  /* ---------- sections ---------- */
  .jp-section { display: grid; grid-template-columns: 220px 1fr; gap: clamp(20px, 4vw, 56px); margin-bottom: clamp(48px, 7vw, 88px); }
  .jp-label { font-size: .75rem !important; font-family: 'Inter', sans-serif !important; font-weight: 600; letter-spacing: .18em; text-transform: uppercase; color: var(--muted) !important; position: sticky; top: 24px; align-self: start; }
  .jp-label::before { content: ""; display: inline-block; width: 22px; height: 2px; background: var(--accent); vertical-align: middle; margin-right: .7rem; }
  .jp-about p { font-size: clamp(1.05rem, 1.5vw, 1.2rem); line-height: 1.7; max-width: 68ch; margin-bottom: 1.1rem !important; color: #CFCFD6 !important; }
  .jp-about p strong { color: #fff; font-weight: 600; }
  .jp-lead { font-family: 'Space Grotesk', sans-serif; font-size: clamp(1.2rem, 1.9vw, 1.5rem) !important; line-height: 1.45 !important; letter-spacing: -.015em; color: #fff !important; }

  /* ---------- cards ---------- */
  .jp-cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 14px; }
  .jp-card {
    position: relative; overflow: hidden; border-radius: 18px; padding: 24px;
    background: var(--card); border: 1px solid var(--line);
    transition: transform .3s cubic-bezier(.2,.7,.2,1), border-color .3s;
  }
  .jp-card::before {
    content: ""; position: absolute; inset: 0; opacity: 0; transition: opacity .35s; pointer-events: none;
    background: radial-gradient(420px circle at var(--mx, 50%) var(--my, 50%), rgba(224,57,62,.18), transparent 45%);
  }
  .jp-card:hover { transform: translateY(-4px); border-color: rgba(224,57,62,.45); }
  .jp-card:hover::before { opacity: 1; }
  .jp-card-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 1.1rem; }
  .jp-tag { font-size: .7rem; font-weight: 600; letter-spacing: .12em; text-transform: uppercase; color: var(--accent); }
  .jp-when { font-size: .78rem; color: var(--muted); }
  .jp-card h3 { font-size: 1.25rem; font-weight: 600; letter-spacing: -.015em; margin-bottom: .2rem !important; }
  .jp-role { font-size: .9rem; color: #CFCFD6 !important; margin-bottom: .8rem !important; }
  .jp-card p.jp-desc { font-size: .9rem; color: var(--muted) !important; line-height: 1.55; }
  .jp-card.feature { grid-column: span 2; background: linear-gradient(135deg, rgba(224,57,62,.14), rgba(255,138,91,.05) 60%, var(--card)); border-color: rgba(224,57,62,.3); }

  /* ---------- cta ---------- */
  .jp-cta { position: relative; text-align: center; padding: clamp(36px, 6vw, 64px) 20px; border-radius: 22px; border: 1px solid var(--line); background: radial-gradient(ellipse at 50% 0%, rgba(224,57,62,.18), transparent 70%); }
  .jp-cta h2 { font-size: clamp(1.9rem, 4.5vw, 3.2rem); font-weight: 700; letter-spacing: -.03em; line-height: 1.05; margin-bottom: .7rem !important; }
  .jp-cta p { color: var(--muted) !important; margin-bottom: 1.8rem !important; }
  .jp-btns { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
  .jp-btn {
    position: relative; overflow: hidden; display: inline-flex; align-items: center; gap: .5rem;
    padding: .95rem 1.6rem; border-radius: 12px; font-weight: 600; font-size: .98rem;
    text-decoration: none !important; transition: transform .2s, box-shadow .2s, background .2s;
  }
  .jp-btn-primary { background: linear-gradient(120deg, var(--accent), var(--accent2)); color: #fff !important; box-shadow: 0 10px 30px -8px rgba(224,57,62,.65); }
  .jp-btn-primary::after { content: ""; position: absolute; top: 0; left: -120%; width: 60%; height: 100%; background: linear-gradient(90deg, transparent, rgba(255,255,255,.35), transparent); transform: skewX(-20deg); transition: left .6s; }
  .jp-btn-primary:hover::after { left: 140%; }
  .jp-btn-primary:hover { transform: translateY(-2px); box-shadow: 0 14px 36px -8px rgba(224,57,62,.8); }
  .jp-btn-ghost { color: var(--text) !important; border: 1px solid rgba(255,255,255,.18); background: rgba(255,255,255,.03); }
  .jp-btn-ghost:hover { background: rgba(255,255,255,.08); transform: translateY(-2px); }
  .jp-btn .arr { transition: transform .2s; }
  .jp-btn:hover .arr { transform: translateX(4px); }

  /* ---------- reveal ---------- */
  .jp-js .reveal { opacity: 0; transform: translateY(26px); transition: opacity .9s cubic-bezier(.2,.7,.2,1), transform .9s cubic-bezier(.2,.7,.2,1); transition-delay: var(--d, 0s); }
  .jp-js .reveal.in { opacity: 1; transform: none; }

  /* ---------- mobile ---------- */
  @media (max-width: 760px) {
    .jp { border-radius: 20px; }
    .jp-hero { grid-template-columns: 1fr; text-align: center; justify-items: center; }
    .jp-sub { margin: 0 auto; }
    .jp-stats { grid-template-columns: repeat(2, 1fr); }
    .jp-section { grid-template-columns: 1fr; }
    .jp-label { position: static; }
    .jp-card.feature { grid-column: auto; }
  }
  @media (prefers-reduced-motion: reduce) {
    .jp *, .jp *::before, .jp *::after { animation: none !important; transition: none !important; }
    .jp-js .reveal { opacity: 1; transform: none; }
  }
</style>

<div class="jp">
  <div class="jp-bg"><div class="jp-blob a"></div><div class="jp-blob b"></div><div class="jp-grid"></div></div>

  <!-- HERO -->
  <div class="jp-hero">
    <div class="jp-ring reveal">
      <img src="{{ '/assets/images/profile-pic.JPG' | relative_url }}" alt="Joaquin Perez">
    </div>
    <div>
      <div class="jp-status reveal" style="--d:.05s"><span class="jp-dot"></span>Incoming Commercial Intern @ L'Oréal · Summer '27</div>
      <h1 class="jp-name reveal" style="--d:.12s">Joaquin<br>Perez</h1>
      <p class="jp-words reveal" style="--d:.2s">Engineer<span>.</span> Operator<span>.</span> Builder<span>.</span></p>
      <p class="jp-sub reveal" style="--d:.28s">Mechanical Engineering at Cornell. I work where technical problems turn into business decisions.</p>
    </div>
  </div>

  <!-- STATS -->
  <div class="jp-stats reveal">
    <div class="jp-stat"><b data-count="3.77" data-dec="2">3.77</b><span>GPA · Cornell Engineering</span></div>
    <div class="jp-stat"><b data-count="30" data-suffix="+">30+</b><span>Corporate partners managed</span></div>
    <div class="jp-stat"><b data-count="2" data-suffix="×">2×</b><span>Event attendance at ALPFA</span></div>
    <div class="jp-stat"><b data-count="200" data-suffix="+">200+</b><span>Hours leading my Eagle project</span></div>
  </div>

  <!-- MARQUEE -->
  <div class="jp-marquee">
    <div class="jp-track">
      <span>Mechanical Engineering</span><span>Project Controls</span><span>Business Development</span><span>Corporate Partnerships</span><span>Magnetic Levitation</span><span>MATLAB</span><span>Supply Chain</span><span>Consulting</span><span>Leadership</span>
      <span>Mechanical Engineering</span><span>Project Controls</span><span>Business Development</span><span>Corporate Partnerships</span><span>Magnetic Levitation</span><span>MATLAB</span><span>Supply Chain</span><span>Consulting</span><span>Leadership</span>
    </div>
  </div>

  <!-- ABOUT -->
  <div class="jp-section">
    <h2 class="jp-label">About</h2>
    <div class="jp-about">
      <p class="jp-lead reveal">I'm from San Juan, Puerto Rico, studying Mechanical Engineering at Cornell. I care about the layer above the technical work: how projects get scoped, funded, sold and delivered.</p>
      <p class="reveal" style="--d:.08s">I've worked on both sides of that line. At <strong>Jacobs</strong> I worked in project controls on water infrastructure back home. On <strong>Cornell Hyperloop</strong> I work on magnetic levitation, and before that I led marketing and corporate sponsorships. As VP of Outreach for <strong>ALPFA</strong>, I managed relationships with 30+ corporate partners. Next summer I'm joining <strong>L'Oréal</strong> on the commercial side in New York.</p>
      <p class="reveal" style="--d:.16s">Eagle Scout since way back. Outside of work: the gym, football, fashion and fragrances.</p>
    </div>
  </div>

  <!-- EXPERIENCE -->
  <div class="jp-section">
    <h2 class="jp-label">Experience</h2>
    <div class="jp-cards">
      <div class="jp-card feature reveal">
        <div class="jp-card-top"><span class="jp-tag">Incoming</span><span class="jp-when">Summer 2027</span></div>
        <h3>L'Oréal</h3>
        <p class="jp-role">Commercial Intern · New York, NY</p>
        <p class="jp-desc">Joining the commercial side of the world's largest beauty company.</p>
      </div>
      <div class="jp-card reveal" style="--d:.06s">
        <div class="jp-card-top"><span class="jp-tag">Internship</span><span class="jp-when">Summer 2026</span></div>
        <h3>Jacobs</h3>
        <p class="jp-role">Project Controls Intern · Guaynabo, PR</p>
        <p class="jp-desc">Supported cost and schedule controls on water transmission infrastructure in Puerto Rico.</p>
      </div>
      <div class="jp-card reveal" style="--d:.12s">
        <div class="jp-card-top"><span class="jp-tag">Project Team</span><span class="jp-when">2025 – Present</span></div>
        <h3>Cornell Hyperloop</h3>
        <p class="jp-role">Magnetics Subteam · Former Marketing Lead</p>
        <p class="jp-desc">Working on electromagnetic levitation for the pod. Previously ran marketing, sponsorship procurement and corporate partnerships.</p>
      </div>
      <div class="jp-card reveal" style="--d:.06s">
        <div class="jp-card-top"><span class="jp-tag">Leadership</span><span class="jp-when">Cornell</span></div>
        <h3>ALPFA</h3>
        <p class="jp-role">Former VP of Outreach</p>
        <p class="jp-desc">Managed 30+ corporate partner relationships and doubled event attendance.</p>
      </div>
      <div class="jp-card reveal" style="--d:.12s">
        <div class="jp-card-top"><span class="jp-tag">Team Lead</span><span class="jp-when">Spring 2026</span></div>
        <h3>Stomp N' Scrape</h3>
        <p class="jp-role">Product Design Project</p>
        <p class="jp-desc">Led a team designing a handheld device for removing spotted lanternflies.</p>
      </div>
      <div class="jp-card reveal" style="--d:.18s">
        <div class="jp-card-top"><span class="jp-tag">Scouting</span><span class="jp-when">Since 2011</span></div>
        <h3>Eagle Scout</h3>
        <p class="jp-role">Eco Trail Project</p>
        <p class="jp-desc">Designed and built a park eco trail with 30+ volunteers. Ran the budget, fundraising and logistics.</p>
      </div>
    </div>
  </div>

  <!-- CTA -->
  <div class="jp-cta reveal">
    <h2>See the work.</h2>
    <p>Projects, technical write-ups and my full CV.</p>
    <div class="jp-btns">
      <a class="jp-btn jp-btn-primary" href="{{ '/projects/' | relative_url }}">View Projects <span class="arr">→</span></a>
      <a class="jp-btn jp-btn-ghost" href="{{ '/cv/' | relative_url }}">View CV <span class="arr">→</span></a>
    </div>
  </div>
</div>

<script>
(function () {
  var root = document.querySelector('.jp'); if (!root) return;
  root.classList.add('jp-js');
  var reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  function count(el) {
    var t = parseFloat(el.dataset.count), d = +(el.dataset.dec || 0), s = el.dataset.suffix || '';
    if (reduce) { el.textContent = t.toFixed(d) + s; return; }
    var start = null;
    function step(ts) {
      if (!start) start = ts;
      var p = Math.min((ts - start) / 1500, 1), e = 1 - Math.pow(1 - p, 3);
      el.textContent = (t * e).toFixed(d) + s;
      if (p < 1) requestAnimationFrame(step);
    }
    requestAnimationFrame(step);
  }

  var io = new IntersectionObserver(function (entries) {
    entries.forEach(function (e) {
      if (!e.isIntersecting) return;
      e.target.classList.add('in');
      e.target.querySelectorAll('[data-count]').forEach(count);
      io.unobserve(e.target);
    });
  }, { threshold: 0.15 });
  root.querySelectorAll('.reveal').forEach(function (el) { io.observe(el); });

  root.querySelectorAll('.jp-card').forEach(function (c) {
    c.addEventListener('mousemove', function (e) {
      var r = c.getBoundingClientRect();
      c.style.setProperty('--mx', (e.clientX - r.left) + 'px');
      c.style.setProperty('--my', (e.clientY - r.top) + 'px');
    });
  });
})();
</script>