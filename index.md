---
title: Quentin Caudron, PhD
layout: default
permalink: /
body_class: page-home
---

<section class="home-stage">
  <div class="hero-bg" aria-hidden="true"></div>
  <div class="container home-inner">
    <div class="home-header">
      <div class="home-header-text">
        <p class="eyebrow">Head of Data Science, Arable Labs · Brittany, France</p>
        <h1 class="home-title">Building teams, science, and AI for living systems, from research to the real world.</h1>
      </div>
      <img class="home-portrait" src="/assets/quentin-portrait.jpg" alt="Quentin Caudron">
    </div>

    <div class="home-bio">
      <p>
        I'm <strong>Quentin Caudron, PhD</strong> — Head of Data Science at
        <a href="https://arable.com" target="_blank" rel="noopener">Arable Labs</a>.
        I lead data science and AI strategy end to end, from patent-pending spatial weather science
        to production model platforms and internal AI infrastructure.
      </p>
      <p>
        Since 2013, I've built and led scientific and data science teams across academia, enterprise,
        and agtech, with a PhD from Warwick and 10 peer-reviewed papers across epidemiology, ecology,
        and biology (including <em>Nature Ecology &amp; Evolution</em>, <em>Science Advances</em>, and
        <em>The Lancet Infectious Diseases</em>). I care most about agriculture and food, where they
        meet climate and conservation.
      </p>
      <p>
        Originally from France and back in Brittany after years in the US and UK. Outside of work&nbsp;:
        Lead Instructor at the
        <a href="https://longislandcwclub.org" target="_blank" rel="noopener">Long Island CW Club</a>
        (6,000+ members, 100+ instructors),
        <a href="https://www.qrz.com/db/F4WGU" target="_blank" rel="noopener">amateur radio operator</a> (<code>F4WGU</code>),
        <a href="https://imgur.com/a/wZJT3eN" target="_blank" rel="noopener">photographer</a>,
        bread baker, gardener, and reader of science fiction and fantasy.
      </p>
    </div>

    <div class="glance-block">
      <div class="glance-head">
        <span class="section-kicker">Experience</span>
        <a class="section-more" href="/about/">Full story &rarr;</a>
      </div>
      <ol class="glance-list">
        {% for item in site.data.timeline limit:5 %}
        <li class="glance-row">
          <span class="glance-period">{{ item.period }}</span>
          <span class="glance-role"><strong>{{ item.role }}</strong></span>
          <span class="glance-org"><a href="{{ item.url }}" target="_blank" rel="noopener">{{ item.org }}</a></span>
        </li>
        {% endfor %}
      </ol>
    </div>

    <div class="open-block">
      <p>
        Always happy to connect with people working on agriculture, climate, or conservation —
        whether for informal technical advice, speaking, or advisory conversations.
        Reach me at <a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a>.
      </p>
      <ul class="quiet-links" aria-label="Links">
        <li><a href="/publications/">Publications (10 papers)</a></li>
        <li><a href="/resume/">Resume (PDF)</a></li>
        <li><a href="https://www.linkedin.com/in/{{ site.author.linkedin }}" target="_blank" rel="noopener">LinkedIn</a></li>
        <li><a href="https://github.com/{{ site.author.github }}" target="_blank" rel="noopener">GitHub</a></li>
        <li><a href="https://scholar.google.com/citations?user={{ site.author.scholar }}" target="_blank" rel="noopener">Google Scholar</a></li>
      </ul>
    </div>
  </div>
</section>
