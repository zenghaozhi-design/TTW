---
layout: default
title: Participants
description: Registered participants.
permalink: /participants/
---
<p class="callout">This list is illustrative. Replace it with the confirmed participant list, and obtain consent before publishing personal information.</p>
<div class="participant-list">
{% for person in site.data.participants %}
  <div class="participant"><strong>{{ person.name }}</strong><span>{{ person.affiliation }}</span></div>
{% endfor %}
</div>
