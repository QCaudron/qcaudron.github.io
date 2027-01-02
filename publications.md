---
title: Publications
layout: default
permalink: /publications/
body_class: page-publications
---

<section class="page-hero">
  <div class="container container--narrow">
    <p class="eyebrow">Publications</p>
    <h1 class="page-title">Peer-reviewed research &amp; doctoral thesis</h1>
    <p class="page-lead">
      10 peer-reviewed papers in epidemiology, ecology, and computational biology — four as first author —
      plus doctoral thesis. Full citation record on
      <a href="https://scholar.google.com/citations?user={{ site.author.scholar }}" target="_blank" rel="noopener">Google Scholar</a>.
    </p>
  </div>
</section>

<section class="section">
  <div class="container container--narrow">
    <ol class="pub-list">
      {% for pub in site.data.publications %}
      <li class="pub-item{% if pub.is_thesis %} pub-item--thesis{% endif %}">
        <span class="pub-year">{{ pub.year }}</span>
        <div class="pub-body">
          <a class="pub-title" href="{{ pub.url }}" target="_blank" rel="noopener">{{ pub.title }}</a>
          <p class="pub-authors">{{ pub.authors }}</p>
          <div class="pub-meta">
            <span class="pub-venue">{{ pub.venue }}</span>
            {% if pub.details %}<span class="pub-details">{{ pub.details }}</span>{% endif %}
            {% if pub.doi %}<a class="pub-doi" href="https://doi.org/{{ pub.doi }}" target="_blank" rel="noopener">doi:{{ pub.doi }}</a>{% endif %}
            {% if pub.badge %}<span class="pub-badge">{{ pub.badge }}</span>{% endif %}
          </div>
        </div>
      </li>
      {% endfor %}
    </ol>
  </div>
</section>
