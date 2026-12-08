---
layout: default
title: Schedule
description: Scientific programme. All times are local.
permalink: /schedule/
---
<p class="callout">The programme is preliminary and may be subject to change.</p>
{% for day in site.data.schedule %}
<section class="schedule-day">
  <h2>{{ day.date }}</h2>
  <div class="schedule-table">
  {% for item in day.items %}
    <article class="schedule-item">
      <time>{{ item.time }}</time>
      <div><h3>{{ item.title }}</h3>{% if item.speaker != "" %}<p>{{ item.speaker }}</p>{% endif %}</div>
      <span class="tag">{{ item.type }}</span>
      <small>{{ item.location }}</small>
    </article>
  {% endfor %}
  </div>
</section>
{% endfor %}
