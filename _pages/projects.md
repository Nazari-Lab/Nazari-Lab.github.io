---
layout: page
title: Research
permalink: /research/
description: The CORE Lab develops methods for modeling, control, and decision-making for autonomous vehicles, electrified machinery, and charging infrastructure.
nav: true
nav_order: 3
display_categories: ['Focus Areas', 'Experimental Platforms']
horizontal: true
---

<div class="projects research-projects">
  {% if site.enable_project_categories and page.display_categories %}
    {% for category in page.display_categories %}
      {% assign category_id = category | slugify %}
      {% assign projects = site.projects | where: 'category', category | sort: 'importance' %}
      <section aria-labelledby="{{ category_id }}">
        <h2 class="category" id="{{ category_id }}">{{ category }}</h2>
        <div class="container">
          <div class="row row-cols-1 {% if page.horizontal %}row-cols-md-2{% else %}row-cols-md-3{% endif %}">
            {% for project in projects %}
              {% if page.horizontal %}
                {% include projects_horizontal.liquid %}
              {% else %}
                {% include projects.liquid %}
              {% endif %}
            {% endfor %}
          </div>
        </div>
      </section>
    {% endfor %}
  {% else %}
    {% assign projects = site.projects | sort: 'importance' %}
    <div class="container">
      <div class="row row-cols-1 {% if page.horizontal %}row-cols-md-2{% else %}row-cols-md-3{% endif %}">
        {% for project in projects %}
          {% if page.horizontal %}
            {% include projects_horizontal.liquid %}
          {% else %}
            {% include projects.liquid %}
          {% endif %}
        {% endfor %}
      </div>
    </div>
  {% endif %}
</div>
