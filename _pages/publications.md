---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% include base_path %}

<p class="r-intro">Research on retirement security, older workers, caregiving and inequality. A full list is also on <a href="{{ site.author.googlescholar }}" target="_blank" rel="noopener">Google Scholar</a>.</p>

Books
===

<div class="book-card">
  <p class="book-card__title">The Cambridge History of Inequality</p>
  <p class="book-card__meta">Teresa Ghilarducci and <strong>Siavash Radpour</strong> (eds.) · Cambridge University Press · in preparation</p>
  <p class="book-card__desc">An edited volume that brings together scholars from across the social sciences to trace how economic inequality has developed over time and the forces that have shaped it.</p>
</div>

Journal Articles
===

{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}

Working Papers
===

{% for post in site.workingPapers reversed %}
  {% include archive-single.html %}
{% endfor %}

Policy Notes and Reports
===

{% for post in site.policyNotes reversed %}
  {% include archive-single.html %}
{% endfor %}
