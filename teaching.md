---
layout: default
title: Teaching
permalink: /teaching/
---

<h2>Graduate Student Instructor</h2>
<p class="lede">University of Michigan, Department of Industrial and Operations Engineering</p>
<ul class="cv-list">
{% for c in site.data.teaching %}
  <li><div><span class="course-code">{{ c.code }}</span>{{ c.title }}</div><span class="muted">{{ c.terms }}</span></li>
{% endfor %}
</ul>
