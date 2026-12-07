---
layout: default
title: Publications
permalink: /publications/
---

{% assign journal    = site.data.publications | where: "type", "journal" %}
{% assign conference = site.data.publications | where: "type", "conference" %}
{% assign review     = site.data.publications | where: "type", "review" %}
{% assign preprint   = site.data.publications | where: "type", "preprint" %}

<div class="pub-legend">
  <span><i class="swatch swatch-published"></i>Published</span>
  <span><i class="swatch swatch-review"></i>Under review</span>
  <span><i class="swatch swatch-working"></i>Working paper</span>
  <span><i class="swatch swatch-preprint"></i>Preprint</span>
  <span class="legend-note"><sup>*</sup> Equal contribution · <a href="{{ site.author.google_scholar }}">Google Scholar</a></span>
</div>

<h2>Published</h2>

<h3>Journal Articles</h3>
<ol class="pubs">{% for pub in journal %}{% capture label %}J{{ forloop.index }}{% endcapture %}{% include publication.html pub=pub label=label %}{% endfor %}</ol>

<h3>Conference &amp; Workshop Papers</h3>
<ol class="pubs">{% for pub in conference %}{% capture label %}C{{ forloop.index }}{% endcapture %}{% include publication.html pub=pub label=label %}{% endfor %}</ol>

<h2>Under Review &amp; Working Papers</h2>
<ol class="pubs">{% for pub in review %}{% capture label %}W{{ forloop.index }}{% endcapture %}{% include publication.html pub=pub label=label %}{% endfor %}</ol>

<h2>Preprints</h2>
<ol class="pubs">{% for pub in preprint %}{% capture label %}P{{ forloop.index }}{% endcapture %}{% include publication.html pub=pub label=label %}{% endfor %}</ol>
