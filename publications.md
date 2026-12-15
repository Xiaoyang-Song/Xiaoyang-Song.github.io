---
layout: default
title: Publications
permalink: /publications/
---

{% assign main       = site.data.publications | where_exp: "x", "x.group != 'additional'" %}
{% assign journal    = main | where: "type", "journal" %}
{% assign conference = main | where: "type", "conference" %}
{% assign review     = main | where: "type", "review" %}
{% assign additional = site.data.publications | where: "group", "additional" %}
{% assign under_review = site.data.publications | where_exp: "x", "x.review_status" %}


{% assign n_pub = 0 %}{% assign n_rev = 0 %}{% assign n_ready = 0 %}{% assign n_prep = 0 %}{% assign n_pre = 0 %}
{% for x in site.data.publications %}{% case x.type %}{% when "journal", "conference" %}{% assign n_pub = n_pub | plus: 1 %}{% when "review" %}{% if x.review_status %}{% assign n_rev = n_rev | plus: 1 %}{% elsif x.target and x.stage != "prep" %}{% assign n_ready = n_ready | plus: 1 %}{% else %}{% assign n_prep = n_prep | plus: 1 %}{% endif %}{% else %}{% assign n_pre = n_pre | plus: 1 %}{% endcase %}{% endfor %}
<div class="pub-legend">
  <div class="legend-keys">
    <span class="legend-key key-published">Published<b>{{ n_pub }}</b></span>
    {% if n_rev > 0 %}<span class="legend-key key-review">Under review<b>{{ n_rev }}</b></span>{% endif %}
    <span class="legend-key key-ready">Manuscript completed<b>{{ n_ready }}</b></span>
    <span class="legend-key key-prep">In preparation<b>{{ n_prep }}</b></span>
    <span class="legend-key key-preprint">Preprint<b>{{ n_pre }}</b></span>
  </div>
  <div class="legend-foot">
    <span><sup>*</sup> Equal contribution</span>
    <span><sup>†</sup> Corresponding author</span>
    <a class="legend-scholar" href="{{ site.author.google_scholar }}">{% include icon.html name="scholar" %}Google Scholar</a>
  </div>
</div>

<h2>Journal Publications</h2>
<ol class="pubs">{% for pub in journal %}{% capture label %}J{{ forloop.index }}{% endcapture %}{% include publication.html pub=pub label=label %}{% endfor %}</ol>
{% if conference.size > 0 %}
<h2>Conference &amp; Workshop Papers</h2>
<ol class="pubs">{% for pub in conference %}{% capture label %}C{{ forloop.index }}{% endcapture %}{% include publication.html pub=pub label=label %}{% endfor %}</ol>
{% endif %}
<h2>Research Manuscripts</h2>
<ol class="pubs">{% for pub in review %}{% capture label %}M{{ forloop.index }}{% endcapture %}{% include publication.html pub=pub label=label %}{% endfor %}</ol>

<h2>Additional Research Publications &amp; Manuscripts</h2>
<p class="lede">Complementary research beyond my primary research agenda, focusing on the evaluation and inference of Large Language Models (LLMs).</p>
<ol class="pubs">{% for pub in additional %}{% capture label %}A{{ forloop.index }}{% endcapture %}{% include publication.html pub=pub label=label %}{% endfor %}</ol>
