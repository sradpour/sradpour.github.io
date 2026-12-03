---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

Books
===

**The Cambridge History of Inequality**<br>
Teresa Ghilarducci and Siavash Radpour (eds.). Cambridge University Press, in preparation.

An edited volume that brings together scholars from across the social sciences to trace how economic inequality has developed over time, and how institutions such as labor markets, social insurance and retirement systems have shaped who gets what.

Journal Articles
===

{% if author.googlescholar %}
  You can also find my articles on <u><a href="{{author.googlescholar}}">my Google Scholar profile</a>.</u>
{% endif %}

{% include base_path %}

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
