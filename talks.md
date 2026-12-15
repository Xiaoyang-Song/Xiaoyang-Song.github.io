---
layout: default
title: Talks & Awards
permalink: /talks/
---

<h2>Talks</h2>
<ol class="timeline" data-collapse="4" data-label="talks">
{% for t in site.data.talks %}
  <li>
    <div class="tl-date">{{ t.date }}</div>
    <div class="tl-body">
      <div class="talk-title">{{ t.title }}</div>
      <div class="talk-meta">{{ t.role }} · <em>{{ t.event }}</em>{% if t.location %}<span class="talk-loc">{% include icon.html name="pin" %}{{ t.location }}</span>{% endif %}</div>
      {% if t.note %}<div class="pub-meta">{% include badge.html text=t.note %}</div>{% endif %}
    </div>
  </li>
{% endfor %}
</ol>

<h2>Awards &amp; Honors</h2>
{% comment %}Simple = bullets, fancy = cards. Set `design.awards` in _config.yml.{% endcomment %}
{% if site.design.awards == "fancy" %}
<ul class="awards" data-collapse="4" data-label="awards">
{% for a in site.data.awards %}
  <li class="award{% if a.highlight %} award-hl{% endif %}">
    <span class="award-icon">{% include icon.html name=a.icon %}</span>
    <div class="award-text">
      <div class="award-title">{{ a.title }}</div>
      <div class="award-org">{{ a.org }}</div>
    </div>
    <span class="award-year">{{ a.year }}</span>
  </li>
{% endfor %}
</ul>
{% else %}
<ul class="service-list gsi-list">
{% for a in site.data.awards %}
  <li><span class="news-place">{{ a.year }}</span><strong>{{ a.title }}</strong>, {{ a.org }}</li>
{% endfor %}
</ul>
{% endif %}
