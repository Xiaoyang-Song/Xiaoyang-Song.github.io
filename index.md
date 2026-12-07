---
layout: default
title: About
---

## About Me

Hi! I am a fourth-year Ph.D. candidate in [Industrial and Operations Engineering](https://ioe.engin.umich.edu/) at the University of Michigan, where I am co-advised by Prof. Wenbo Sun ([UMTRI](https://www.umtri.umich.edu/)) and Prof. Judy Jin (IOE).

My research develops uncertainty-aware machine learning methods for reliable decision-making in engineering systems. My recent work spans Out-of-Distribution learning, in-situ process monitoring and quality control for advanced manufacturing, digital twins, and data-driven transportation safety.

<p class="interests-label">Research interests</p>

<div class="interests-grid">
  <div class="interest-panel">
    <div class="interest-head">Methodology</div>
    <ul>
      <li>Uncertainty quantification</li>
      <li>Out-of-Distribution learning</li>
      <li>Multimodal and representation learning</li>
      <li>Generative models, reinforcement learning, and agentic AI</li>
      <li>Digital twins</li>
    </ul>
  </div>
  <div class="interest-panel interest-apps">
    <div class="interest-head">Applications</div>
    <ul>
      <li><strong>Advanced manufacturing:</strong> in-situ process monitoring and quality control, from additive manufacturing to multistage assembly</li>
      <li><strong>Energy systems:</strong> EV battery health estimation</li>
      <li><strong>Transportation systems:</strong> crash reconstruction and pedestrian protection</li>
    </ul>
  </div>
</div>

<div class="venture">
  <span class="venture-label">Industry</span>
  <p>I am also the co-founder and CTO of <a class="venture-name" href="https://ergonosis.tech/">Ergonosis Inc.</a>, where we build data infrastructure that turns scattered, messy records into clean, connected, and auditable data, with AI agents on top that put it to work.</p>
</div>

## News

<ul class="news">
{% for item in site.data.news limit: site.news_limit %}
  <li><span class="news-date">{{ item.date }}</span> <span>{{ item.text | markdownify | remove: '<p>' | remove: '</p>' }}</span></li>
{% endfor %}
</ul>

## Selected Publications

<ul class="pubs">
{% for pub in site.data.publications %}{% if pub.selected %}{% include publication.html pub=pub compact=true %}{% endif %}{% endfor %}
</ul>

<p class="more"><a href="{{ '/publications/' | relative_url }}">Full publication list &rarr;</a></p>

## Education

<ul class="edu">
{% for e in site.data.education %}
  <li>
    <div class="edu-main"><div class="edu-degree">{{ e.degree }}</div><div class="edu-school">{{ e.school }}{% if e.gpa %}<span class="gpa">GPA {{ e.gpa }}</span>{% endif %}</div>{% if e.note %}<div class="edu-note">{{ e.note }}</div>{% endif %}</div>
    <span class="edu-date">{{ e.date }}</span>
  </li>
{% endfor %}
</ul>
