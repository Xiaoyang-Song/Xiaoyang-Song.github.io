---
layout: default
title: About
---

## About Me

Hi! I am a fourth-year Ph.D. candidate in [Industrial and Operations Engineering](https://ioe.engin.umich.edu/) (IOE) at the University of Michigan, where I am co-advised by Dr. Wenbo Sun ([UMTRI](https://www.umtri.umich.edu/)) and Dr. Judy Jin (IOE).

My research focuses on trustworthy machine learning and artificial intelligence for complex engineering systems, with an emphasis on uncertainty quantification and statistically principled decision-making. I develop methods that are aware of their own limitations, integrate heterogeneous multimodal data, and remain robust under changing operating conditions, drawing on statistical learning, generative modeling, and agentic AI. This work is motivated by, and validated in, real-world applications in advanced manufacturing, energy, and transportation systems.

{% comment %}
  JOB MARKET BOX: hidden for now (planned to turn on in 2027).
  To show it, change `if false` below to `if true`.
{% endcomment %}{% if false %}
<div class="job-market" role="note">
  <div class="job-market-body">
    <div class="job-market-title"><span class="job-market-dot" aria-hidden="true"></span>On the Job Market</div>
    <p>Currently, I am <strong>actively seeking faculty and research positions</strong>. I welcome conversations about opportunities and collaborations.</p>
  </div>
  {% assign e = site.author.email | split: "" | reverse | join: "" %}<a href="#" class="js-email job-market-cta" data-e="{{ e }}">Get in touch <span aria-hidden="true">&rarr;</span></a>
</div>
{% endif %}

<p class="interests-label">Research interests</p>

<div class="interests-grid">
  <div class="interest-panel">
    <div class="interest-head">Methodology</div>
    <ul>
      <li>Out-of-Distribution Learning</li>
      <li>Uncertainty Quantification</li>
      <li>Multimodal and Representation Learning</li>
      <li>Generative Models, Reinforcement Learning, and Agentic AI</li>
      <li>Digital Twins</li>
    </ul>
  </div>
  <div class="interest-panel interest-apps">
    <div class="interest-head">Applications</div>
    <ul>
      <li><strong>Advanced Manufacturing:</strong> in-situ process monitoring and quality control, from additive manufacturing to multistage assembly</li>
      <li><strong>Energy Systems:</strong> EV battery health estimation</li>
      <li><strong>Transportation Systems:</strong> crash reconstruction and pedestrian protection</li>
    </ul>
  </div>
</div>

<div class="venture">
  <span class="venture-label">Industry</span>
  <p>I am also the <strong class="venture-role">co-founder and CTO</strong> of <a class="venture-name" href="https://ergonosis.tech/">Ergonosis Inc.</a>, a startup developing data infrastructure that unifies fragmented, multi-source records into clean, connected, and auditable data, with AI agents built on top to automate downstream workflows.</p>
</div>

## News

<ul class="news" data-collapse="{{ site.news_limit }}" data-label="news">
{% for item in site.data.news %}
  <li><span class="news-date">{{ item.date }}</span> <span class="news-text">{{ item.text | markdownify | remove: '<p>' | remove: '</p>' }}{% if item.place %}<span class="news-place">{% include icon.html name="pin" %}{{ item.place }}</span>{% endif %}</span></li>
{% endfor %}
</ul>

## Selected Publications

<ul class="pubs">
{% for pub in site.data.publications %}{% if pub.selected %}{% include publication.html pub=pub compact=true %}{% endif %}{% endfor %}
</ul>

<p class="more"><a href="{{ '/publications/' | relative_url }}">Full publication list &rarr;</a></p>

## Education

<ul class="edu" data-collapse="3" data-label="education">
{% for e in site.data.education %}
  <li>
    <div class="edu-main"><div class="edu-degree">{{ e.degree }}</div><div class="edu-school">{{ e.school }}{% if e.gpa %}<span class="gpa">GPA {{ e.gpa }}</span>{% endif %}</div>{% if e.honors %}<div class="edu-honors">{% include icon.html name="star" %}{{ e.honors }}</div>{% endif %}{% if e.note %}<div class="edu-note">{{ e.note }}</div>{% endif %}</div>
    <div class="edu-side"><span class="edu-date">{{ e.date }}</span>{% if e.location %}<span class="talk-loc">{% include icon.html name="pin" %}{{ e.location }}</span>{% endif %}</div>
  </li>
{% endfor %}
</ul>
