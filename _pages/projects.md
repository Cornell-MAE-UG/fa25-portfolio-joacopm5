---
layout: default
title: Projects
permalink: /projects/
---

<style>
  .projects { max-width: 980px; margin: 2.5rem auto 3rem; padding: 0 1rem; }
  .projects h1 { font-size: 2rem; margin: 0 0 .35rem; }
  .projects-sub { color: #6b6b6b; margin: 0 0 2rem; }

  .projects-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 1.5rem; }

  .project-card { display: block; text-decoration: none !important; color: inherit !important; }
  .project-thumb {
    aspect-ratio: 4 / 3; border-radius: 8px; overflow: hidden;
    background: #fff; border: 1px solid #e3e3e3;
    display: flex; align-items: center; justify-content: center;
  }
  .project-thumb img { width: 100%; height: 100%; object-fit: cover; display: block; transition: transform .25s ease; }
  .project-thumb img.is-logo { width: 62%; height: 62%; object-fit: contain; }
  .project-card:hover .project-thumb img { transform: scale(1.03); }

  .project-title { font-weight: 600; line-height: 1.35; margin: .75rem 0 .2rem; }
  .project-card:hover .project-title { text-decoration: underline; }
  .project-meta { color: #6b6b6b; font-size: .92rem; margin: 0; }
</style>

<div class="projects">
  <h1>Projects</h1>
  <p class="projects-sub">Course projects, lab work and design builds from Cornell.</p>

  <div class="projects-grid">
    {% for project in site.projects %}
      <a class="project-card" href="{{ project.url | relative_url }}">
        <div class="project-thumb">
          <img src="{{ project.image | relative_url }}" alt="{{ project.title }}"
               {% if project.image contains 'logo' %}class="is-logo"{% endif %}>
        </div>
        <p class="project-title">{{ project.title }}</p>
        {% if project.description %}<p class="project-meta">{{ project.description }}</p>{% endif %}
      </a>
    {% endfor %}
  </div>
</div>