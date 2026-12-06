---
layout: default
title: Talks & Awards
permalink: /talks/
---

<h2>Talks</h2>
<ul class="talks">
{% for t in site.data.talks %}
  <li class="talk">
    <div class="talk-title">“{{ t.title }}”</div>
    <div class="talk-meta">{{ t.role }}, <em>{{ t.event }}</em> · {{ t.location }} · {{ t.date }}</div>
    {% if t.note %}<div class="pub-note"><span class="badge">{{ t.note }}</span></div>{% endif %}
  </li>
{% endfor %}
</ul>

<h2>Awards &amp; Honors</h2>
<ul class="cv-list">
{% for a in site.data.awards %}
  <li><div>{{ a.name }}</div><span class="muted">{{ a.date }}</span></li>
{% endfor %}
</ul>
