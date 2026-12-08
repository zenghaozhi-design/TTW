---
layout: default
title: Organizers
description: Scientific and organizing committees.
permalink: /organizers/
---
{% for group in site.data.organizers %}
<section class="committee-group">
  <h2>{{ group.group }}</h2>
  <div class="committee-grid">
  {% for member in group.members %}
    <article><h3>{{ member.name }}</h3><p>{{ member.affiliation }}</p></article>
  {% endfor %}
  </div>
</section>
{% endfor %}
