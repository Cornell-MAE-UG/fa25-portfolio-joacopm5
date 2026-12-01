---
layout: default
title: Home
---

<style>
  .home { max-width: 820px; margin: 2.5rem auto 3rem; }

  .home-intro { display: flex; gap: 2.25rem; align-items: flex-start; margin-bottom: 2.75rem; }
  .home-photo { width: 168px; height: 168px; flex-shrink: 0; border-radius: 50%; object-fit: cover; }
  .home-intro h1 { font-size: 2rem; margin: 0 0 .25rem; }
  .home-role { color: #6b6b6b; margin: 0 0 1rem; }
  .home-intro p { line-height: 1.7; margin: 0 0 .9rem; }

  .home h2 { font-size: .8rem; font-weight: 600; letter-spacing: .08em; text-transform: uppercase; color: #6b6b6b; margin: 0 0 .75rem; padding-bottom: .5rem; border-bottom: 1px solid #e3e3e3; }

  .home-list { list-style: none; padding: 0; margin: 0 0 2.5rem; }
  .home-list li { display: flex; justify-content: space-between; gap: 1rem; padding: .7rem 0; border-bottom: 1px solid #f0f0f0; }
  .home-list li:last-child { border-bottom: none; }
  .home-list .what { margin: 0; }
  .home-list .org { font-weight: 600; }
  .home-list .detail { display: block; color: #6b6b6b; font-size: .92rem; margin-top: .1rem; }
  .home-list .when { color: #6b6b6b; font-size: .92rem; white-space: nowrap; }

  .home-links a { margin-right: 1.25rem; font-weight: 600; }

  @media (max-width: 640px) {
    .home-intro { flex-direction: column; align-items: center; text-align: center; }
    .home-list li { flex-direction: column; gap: .15rem; }
  }
</style>

<div class="home">

  <div class="home-intro">
    <img src="{{ '/assets/images/profile-pic.JPG' | relative_url }}" alt="Joaquin Perez" class="home-photo">
    <div>
      <h1>Joaquin Perez</h1>
      <p class="home-role">Mechanical Engineering, Cornell University '28</p>
      <p>
        I'm from San Juan, Puerto Rico. I study mechanical engineering, and I'm most interested in where technical work meets business: how projects are scoped, funded and delivered.
      </p>
      <p>
        I've interned in project controls at Jacobs, worked on magnetic levitation and sponsorships for Cornell Hyperloop, and led corporate outreach for ALPFA. This summer I'm joining L'Oréal's commercial team in New York.
      </p>
    </div>
  </div>

  <h2>Experience</h2>
  <ul class="home-list">
    <li>
      <p class="what"><span class="org">L'Oréal</span><span class="detail">Commercial Intern (incoming), New York, NY</span></p>
      <span class="when">Summer 2027</span>
    </li>
    <li>
      <p class="what"><span class="org">Jacobs</span><span class="detail">Project Controls Intern, Guaynabo, PR</span></p>
      <span class="when">Summer 2026</span>
    </li>
    <li>
      <p class="what"><span class="org">Cornell Hyperloop</span><span class="detail">Magnetics Subteam; previously Marketing Lead</span></p>
      <span class="when">2025 – Present</span>
    </li>
    <li>
      <p class="what"><span class="org">ALPFA at Cornell</span><span class="detail">VP of Outreach, managed 30+ corporate partners</span></p>
      <span class="when">Past</span>
    </li>
    <li>
      <p class="what"><span class="org">Stomp N' Scrape</span><span class="detail">Team Lead, handheld spotted lanternfly removal device</span></p>
      <span class="when">Spring 2026</span>
    </li>
    <li>
      <p class="what"><span class="org">Boy Scouts of America</span><span class="detail">Eagle Scout, led a 30+ volunteer eco trail project</span></p>
      <span class="when">Since 2011</span>
    </li>
  </ul>

  <div class="home-links">
    <a href="{{ '/projects/' | relative_url }}">Projects →</a>
    <a href="{{ '/cv/' | relative_url }}">CV →</a>
  </div>

</div>