---
layout: default
title: Speakers
description: Invited speakers and their lecture topics.
permalink: /speakers/
---
<div class="speaker-list">
{% for speaker in site.data.speakers %}
  <article class="speaker-row">
    {% if speaker.photo != "" %}<img src="{{ speaker.photo }}" alt="{{ speaker.name }}">{% else %}<div class="speaker-placeholder speaker-placeholder-small">∿</div>{% endif %}
    <div><h2>{% if speaker.website != "" %}<a href="{{ speaker.website }}">{{ speaker.name }}</a>{% else %}{{ speaker.name }}{% endif %}</h2><p class="muted">{{ speaker.affiliation }}</p><p>{{ speaker.talk }}</p></div>
  </article>
{% endfor %}
</div>
