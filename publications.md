---
layout: default
title: Publications
permalink: /publications/
---

{% assign journal    = site.data.publications | where: "type", "journal" %}
{% assign conference = site.data.publications | where: "type", "conference" %}
{% assign review     = site.data.publications | where: "type", "review" %}
{% assign preprint   = site.data.publications | where: "type", "preprint" %}

<h2>Published</h2>

<h3>Journal Articles</h3>
<ul class="pubs">{% for pub in journal %}{% include publication.html pub=pub %}{% endfor %}</ul>

<h3>Conference &amp; Workshop Papers</h3>
<ul class="pubs">{% for pub in conference %}{% include publication.html pub=pub %}{% endfor %}</ul>

<h2>Under Review &amp; Working Papers</h2>
<ul class="pubs">{% for pub in review %}{% include publication.html pub=pub %}{% endfor %}</ul>

<h2>Preprints</h2>
<ul class="pubs">{% for pub in preprint %}{% include publication.html pub=pub %}{% endfor %}</ul>
