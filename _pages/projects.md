---
layout: default
title: Toby Young - Portfolio
permalink: /projects/
---

<style>
  .gallery-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 2rem;
  }

  .semester-heading {
    width: 100%;
    max-width: 960px;
    margin: 2rem 0 1rem;
    padding-bottom: 0.4rem;
    border-bottom: 1px solid #ddd;
    font-size: 1.4rem;
  }

  .project-gallery {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 220px));
    gap: 1.5rem;
    justify-content: center;
  }

  .gallery-item {
    width: 220px;
  }

  .gallery-item a {
    display: block;
    text-decoration: none;
    color: inherit;
  }

  .gallery-item-img {
    width: 220px;
    height: 160px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: #f0f0eb;
    border: 1px solid #ddd;
    border-radius: 6px;
    overflow: hidden;
  }

  .gallery-item-img img {
    width: 100%;
    height: 100%;
    object-fit: contain;
    padding: 8px;
    box-sizing: border-box;
  }

  .gallery-item a:hover .gallery-item-img {
    border-color: #aaa;
    background: #e8e8e2;
  }

  .gallery-item p {
    margin: 0.5rem 0 0;
    font-size: 14px;
    text-align: center;
    color: #333;
    line-height: 1.4;
  }
</style>

{% assign years = site.projects | map: "year" | uniq | sort | reverse %}
{% assign seasons = "Fall,Summer,Spring" | split: "," %}

<div class="gallery-container">
  {% for year in years %}
    {% for season in seasons %}
      {% assign items = site.projects | where: "year", year | where: "season", season %}
      {% if items.size > 0 %}
    <h2 class="semester-heading">{{ season }} {{ year }}</h2>
    <div class="project-gallery">
      {% for project in items %}
        <div class="gallery-item">
          <a href="{{ project.url | relative_url }}">
            <div class="gallery-item-img">
              <img src="{{ project.image | relative_url }}" alt="{{ project.title }}" />
            </div>
            <p>{{ project.title }}<small style="display:block;color:#777;font-size:12px;">{{ project.description }}</small></p>
          </a>
        </div>
      {% endfor %}
    </div>
      {% endif %}
    {% endfor %}
  {% endfor %}
</div>