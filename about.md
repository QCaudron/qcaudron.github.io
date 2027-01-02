---
title: About
layout: default
permalink: /about/
body_class: page-about
---

<section class="page-hero">
  <div class="container">
    <p class="eyebrow">About</p>
    <h1 class="page-title">A computational scientist who builds teams and the systems they run on.</h1>
    <p class="page-lead">
      I like hard problems in the natural world, plain speaking, and helping people grow.
    </p>
  </div>
</section>

<section class="section">
  <div class="container">
    <div class="section-head">
      <p class="section-kicker">Career</p>
      <h2>Timeline</h2>
    </div>
    <ol class="timeline">
      {% for item in site.data.timeline %}
      <li class="timeline-entry">
        <span class="timeline-period">{{ item.period }}</span>
        <div class="timeline-content">
          <h3>{{ item.role }} <span class="timeline-org">· <a href="{{ item.url }}" target="_blank" rel="noopener">{{ item.org }}</a></span></h3>
          <p>{{ item.summary }}</p>
        </div>
      </li>
      {% endfor %}
    </ol>
  </div>
</section>

<section class="section section-alt">
  <div class="container">
    <div class="section-head">
      <p class="section-kicker">Community</p>
      <h2>Speaking &amp; leadership outside work</h2>
    </div>
    <ul class="compact-list">
      <li>
        <strong>Lead Instructor – <a href="https://longislandcwclub.org" target="_blank" rel="noopener">Long Island CW Club</a></strong>
        <span>Oversee the curriculum and 100+ instructors for a Morse code school with 6,000+ paying members across 60+ countries.</span>
      </li>
      <li>
        <strong>Speaker – Puget Sound Python (2026) &amp; PyData Seattle (2017)</strong>
        <span>Talk on full-stack weather models in production (PuPPy 2026); two-hour live-coded workshop for 400 attendees (PyData 2017).</span>
      </li>
      <li>
        <strong>Founder – ATOM Meetup (2017) &amp; PrincetonPy (2014)</strong>
        <span>Founded Seattle's Advanced Topics in Machine Learning meetup (Best Meetup, 2018) and Princeton's Python community (courses reaching 600+ learners).</span>
      </li>
    </ul>
  </div>
</section>

<section class="section">
  <div class="container">
    <div class="personal-grid">
      <figure class="personal-photo">
        <img src="/assets/quentin-tardigrade.jpg" alt="Quentin Caudron sitting on a giant tardigrade sculpture at ARTIS-Micropia in Amsterdam" loading="lazy">
        <figcaption>Making friends with a giant tardigrade at ARTIS-Micropia, Amsterdam.</figcaption>
      </figure>
      <div class="prose">
        <p class="section-kicker">Personal</p>
        <h2>Beyond the keyboard</h2>
        <p>
          Born in France, I've lived in the USA, the UK, Poland, Russia, and Canada before
          settling back in Brittany. I love big natural landscapes, different cultures,
          cooking, baking bread, and growing more of my own food.
        </p>
        <p>
          I'm also a licensed SCUBA diver, amateur radio operator
          (<a href="https://www.qrz.com/db/F4WGU" target="_blank" rel="noopener"><code>F4WGU</code></a> /
          <a href="https://www.qrz.com/db/K7DRQ" target="_blank" rel="noopener"><code>K7DRQ</code></a>),
          <a href="https://imgur.com/a/wZJT3eN" target="_blank" rel="noopener">photographer</a>,
          and avid reader of science fiction and fantasy.
        </p>
        <p class="contact-line">
          Get in touch by <a href="mailto:{{ site.author.email }}">email</a>
          or <a href="{{ site.author.calendly }}" target="_blank" rel="noopener">schedule a short chat</a>.
        </p>
      </div>
    </div>
  </div>
</section>

<section class="section section-alt">
  <div class="container">
    <div class="speaker-bio">
      <p class="section-kicker">Short bio</p>
      <h2>For talks &amp; introductions</h2>
      <blockquote class="bio-quote">
        Quentin Caudron, PhD is Head of Data Science at Arable Labs, where he leads
        statistical science, AI infrastructure, and production model platforms for weather and irrigation.
        Previously he led agronomic data science at Sound Agriculture, served as technical lead for data
        science on Corteva Agriscience's Carbon portfolio, and built CBRE Build's data science team from
        one to six. He holds a PhD in Computer Science and Complexity Science from the University of
        Warwick, completed postdoctoral research at Princeton University, and has co-authored ten
        peer-reviewed papers in journals including <em>Nature Ecology &amp; Evolution</em>,
        <em>Science Advances</em>, and <em>The Lancet Infectious Diseases</em>.
      </blockquote>
    </div>
  </div>
</section>
