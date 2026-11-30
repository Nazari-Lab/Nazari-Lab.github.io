---
layout: about
title: About
permalink: /
subtitle: University of California, Davis

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

{%
  include figure.liquid
  loading="eager"
  path="assets/img/lab-group-pic.png"
  class="img-fluid w-100"
  alt="CORE Lab group photo"
  sizes="100vw"
%}

The Control, Optimization, Robotics, and Electrification (CORE) Lab at UC Davis develops methods for modeling, control, and decision-making in transportation. We use data-driven modeling and model predictive control to control vehicles in real time, and game theory to study how autonomous agents respond to one another.

We apply these methods to autonomous vehicles, electrified powertrains, and off-road machinery. Our work also includes planning how to deploy mobile fast chargers for electric vehicle fleets. Explore our [research and experimental platforms]({{ '/research/' | relative_url }}).
