---
layout: default
title: About
---

## About Me

Hi! I am a fourth-year Ph.D. candidate in [Industrial and Operations Engineering](https://ioe.engin.umich.edu/) at the University of Michigan, where I am co-advised by Prof. Wenbo Sun ([UMTRI](https://www.umtri.umich.edu/)) and Prof. Judy Jin (IOE). Before that, I received an M.S. in Data Science from Columbia University and B.S. degrees in Computer Science and Mathematics from the University of Michigan.

My research develops uncertainty-aware machine learning methods for reliable decision-making in engineering systems. My recent work spans out-of-distribution detection, in-situ process monitoring and quality control for advanced manufacturing, digital twins, and data-driven transportation safety.

<p class="interests-label">Research interests</p>

- Uncertainty quantification and out-of-distribution detection
- Process monitoring and quality control in advanced manufacturing (additive manufacturing, multistage assembly)
- Digital twins for manufacturing and EV battery systems
- Machine learning for transportation and pedestrian safety
{: .interests}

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
