---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

<div class="publication-intro">
  <p class="eyebrow">Research / Publications</p>
  <p>My research spans scientific machine learning, from surrogate models and digital twins to world models for physical systems.</p>
  {% if site.author.googlescholar %}
    <a class="action-link" href="{{ site.author.googlescholar }}">Google Scholar <span aria-hidden="true">↗</span></a>
  {% endif %}
</div>

<div class="publication-list">
  {% assign papers = site.publications | sort: 'date' | reverse %}
  {% for post in papers %}
    {% include publication-card.html paper=post %}
  {% endfor %}
</div>
