---
layout: page
title: Research
permalink: /research/
description: The CORE Lab develops methods for modeling, control, and decision-making for autonomous vehicles, electrified machinery, and charging infrastructure.
nav: true
nav_order: 3
display_categories: ['Focus Areas', 'Experimental Platforms']
---

<div class="projects research-projects">
  {% for category in page.display_categories %}
    {% assign category_id = category | slugify %}
    {% assign projects = site.projects | where: 'category', category | sort: 'importance' %}
    <section aria-labelledby="{{ category_id }}">
      <h2 class="category" id="{{ category_id }}">{{ category }}</h2>
      <div class="research-grid">
        {% for project in projects %}
          {% include research_card.liquid %}
        {% endfor %}
      </div>
    </section>
  {% endfor %}
</div>
