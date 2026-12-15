---
layout: default
title: Teaching & Service
permalink: /teaching/
---

{% assign courses = site.data.teaching %}

<h2>Graduate Student Instructor</h2>
<p class="lede">Department of Industrial and Operations Engineering, University of Michigan</p>

<ul class="courses">
{% for c in courses %}
  <li class="course">
    <div class="course-tile course-{{ c.level | downcase }}">
      <span class="course-dept">{{ c.dept }}</span>
      <span class="course-number">{{ c.number }}</span>
    </div>
    <div class="course-body">
      <div class="course-title">{{ c.title }}</div>
      <div class="course-meta">
        <span class="level-tag level-{{ c.level | downcase }}">{{ c.level }}</span>
        {% if c.students %}<span class="students">{% include icon.html name="users" %}<b>{{ c.students }}</b> students</span>{% endif %}
        {% for t in c.terms %}{% if c.upcoming contains t %}<span class="term term-upcoming">{{ t }} · Upcoming</span>{% else %}<span class="term">{{ t }}</span>{% endif %}{% endfor %}
      </div>
    </div>
  </li>
{% endfor %}
</ul>

<h2>Mentoring</h2>
<p class="lede">Mentored ten undergraduate and master’s students across five academic and industry research projects. I guide students through the full research process, from formulating problems to developing methods and communicating results.</p>
<ul class="courses" data-collapse="3" data-label="mentoring" data-more="Full mentoring list" data-less="Show less">
{% for m in site.data.mentoring %}
  <li class="course mentor-card">
    <div class="course-tile mentor-tile{% if m.logo %} logo-tile{% endif %}{% if m.logo_fill %} logo-fill{% endif %}">{% if m.logo %}<img src="{{ m.logo | relative_url }}" alt="{{ m.program }} logo" width="44" height="44"{% if m.logo_credit %} title="{{ m.logo_credit }}"{% endif %}>{% else %}{% include icon.html name=m.icon %}{% endif %}</div>
    <div class="course-body">
      <div class="mentor-top">
        <div class="course-title">{{ m.role }}{% if m.url %}, <a href="{{ m.url }}">{{ m.program }}</a>{% else %}, {{ m.program }}{% endif %}</div>
        {% if m.date %}<span class="mentor-date">{{ m.date }}</span>{% endif %}
      </div>
      {% if m.org or m.details %}<div class="mentor-sub">{% if m.org %}<span class="level-tag">{{ m.org }}</span>{% endif %}{% if m.details %}<span class="mentor-details">{{ m.details | markdownify | remove: "<p>" | remove: "</p>" }}</span>{% endif %}</div>{% endif %}
      <dl class="mentor-rows">
        {% if m.project %}<dt>Project</dt><dd class="project-title">{{ m.project }}</dd>{% endif %}
        {% if m.mentees %}<dt>{% if m.mentees.size > 1 %}Mentees{% else %}Mentee{% endif %}</dt><dd class="mentees">{% for st in m.mentees %}<span class="mentee"><strong>{{ st.name }}</strong>{% if st.info %} <span class="muted">({{ st.info }})</span>{% endif %}</span>{% endfor %}</dd>{% endif %}
      </dl>
    </div>
  </li>
{% endfor %}
</ul>

<h2>Service</h2>
{% assign sv = site.data.service %}

<h3 class="service-head">{% include icon.html name="users" %}Conference Service</h3>
<ul class="sessions">
{% for x in sv.sessions %}
  <li class="session">
    <span class="session-year">{{ x.year }}</span>
    <div>
      <div class="project-title">{{ x.title }}</div>
      <div class="session-meta news-text"><span class="session-role">{{ x.role }}</span><strong>{{ x.event }} {{ x.year }}</strong> · {{ x.track }}{% if x.location %}<span class="news-place">{% include icon.html name="pin" %}{{ x.location }}</span>{% endif %}</div>
    </div>
  </li>
{% endfor %}
</ul>

<div class="service-cols">
  <div>
    <h3 class="service-head">{% include icon.html name="file" %}Journal Peer Review</h3>
    <ul class="service-list">{% for j in sv.reviewer %}<li><em>{{ j }}</em></li>{% endfor %}</ul>
  </div>
  <div>
    <h3 class="service-head">{% include icon.html name="star" %}Professional Affiliations</h3>
    <ul class="service-list">{% for m in sv.memberships %}<li>{{ m }}</li>{% endfor %}</ul>
  </div>
</div>
