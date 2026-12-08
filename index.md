---
layout: default
title: Home
permalink: /
---

<div class="intro-grid">
  <section class="intro-copy">
    <p class="section-kicker">WELCOME</p>
    <h2>About the conference</h2>
    <p>We are pleased to announce the <strong>{{ site.data.site.name }}</strong>. The conference will bring together researchers working in geometry, topology and related areas to share recent progress, exchange ideas and foster new collaborations.</p>
    <p>The programme will include invited lectures and opportunities for discussion. Further details will be posted on this website as they become available.</p>
    <a class="text-link" href="{{ '/venue/' | relative_url }}">Practical information →</a>
  </section>
  <aside class="quick-facts">
    <h3>Important information</h3>
    <dl>
      <dt>Dates</dt><dd>{{ site.data.site.dates }}</dd>
      <dt>Venue</dt><dd>{{ site.data.site.venue }}</dd>
      <dt>Location</dt><dd>{{ site.data.site.city }}</dd>
      <dt>Abstract deadline</dt><dd>{{ site.data.site.abstract_deadline }}</dd>
      <dt>Registration deadline</dt><dd>{{ site.data.site.registration_deadline }}</dd>
    </dl>
    <a class="button button-primary button-full" href="{{ site.data.site.registration_url }}">Register / Submit</a>
  </aside>
</div>

<section class="section-block">
  <div class="section-title-row"><div><p class="section-kicker">INVITED LECTURES</p><h2>Featured speakers</h2></div><a class="text-link" href="{{ '/speakers/' | relative_url }}">All speakers →</a></div>
  <div class="speaker-grid">
    {% for speaker in site.data.speakers limit:3 %}
    <article class="speaker-card">
      {% if speaker.photo != "" %}<img src="{{ speaker.photo }}" alt="{{ speaker.name }}">{% else %}<div class="speaker-placeholder">∿</div>{% endif %}
      <div><h3>{% if speaker.website != "" %}<a href="{{ speaker.website }}">{{ speaker.name }}</a>{% else %}{{ speaker.name }}{% endif %}</h3><p>{{ speaker.affiliation }}</p><small>{{ speaker.talk }}</small></div>
    </article>
    {% endfor %}
  </div>
</section>

<section class="notice-band">
  <div><p class="section-kicker">JOIN US</p><h2>We look forward to welcoming you.</h2><p>For questions, please contact <a href="mailto:{{ site.data.site.email }}">{{ site.data.site.email }}</a>.</p></div>
  <a class="button button-light" href="{{ '/schedule/' | relative_url }}">Explore the programme</a>
</section>
