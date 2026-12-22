---
layout: default
title: home
---
<section class="home-intro">
  <div>
    <p class="home-kicker">Engineering / Research / Strategy</p>
    <h1>{{ site.author | escape }}</h1>
    <p class="home-role">Enterprise AI Engineering &amp; Distributed Systems</p>
    <p class="home-tagline">I build intelligent systems and explore how artificial intelligence changes the way organizations engineer, operate and make decisions.</p>
    <p class="home-location">New York City · Principal Engineer · Published Researcher</p>
    <div class="home-actions">
      <a class="primary-link" href="#selected-writing">Selected writing</a>
      <a href="{{ '/files/Daniel-Cook-CV.pdf' | relative_url }}" download>Download CV (PDF)</a>
    </div>
  </div>
  <img class="home-fractal" src="{{ '/files/fractal.gif' | relative_url }}" alt="" />
</section>
<section class="home-section" aria-labelledby="focus-title">
  <h2 id="focus-title">Areas of focus</h2>
  <div class="focus-grid">
    <div><h3>Enterprise AI</h3><p>Agent architectures, evaluation and intelligent automation.</p></div>
    <div><h3>Distributed systems</h3><p>Reliability, infrastructure and production engineering.</p></div>
    <div><h3>AI strategy</h3><p>Organizational adoption, governance and build-versus-buy economics.</p></div>
    <div><h3>Cognitive science</h3><p>Human cognition, perception and hierarchical representation.</p></div>
  </div>
</section>
<section class="home-section" aria-labelledby="selected-writing">
  <h2 id="selected-writing">Selected writing</h2>
  <ul class="writing-list">
    <li><time datetime="2024-01-11">Jan 11, 2024</time><a href="{{ '/blog/2024/01/11/Site-Reliability-Engineering-with-LLMs.html' | relative_url }}">Site Reliability Engineering with LLMs</a></li>
    <li><time datetime="2023-12-26">Dec 26, 2023</time><a href="{{ '/blog/2023/12/26/Reactive-vs.-Proactive-Alerting.html' | relative_url }}">Reactive vs. Proactive Alerting</a></li>
    {% assign router = site.posts | where_exp: "post", "post.slug == 'llm-tool-router'" | first %}
    {% if router %}<li><time datetime="{{ router.date | date_to_xmlschema }}">{{ router.date | date: "%b %-d, %Y" }}</time><a href="{{ router.url | relative_url }}">{{ router.title | escape }}</a></li>{% endif %}
  </ul>
  <a class="section-link" href="{{ '/blog.html' | relative_url }}">All writing &rarr;</a>
</section>
<section class="home-section" id="research" aria-labelledby="research-title">
  <h2 id="research-title">Selected research</h2>
  <ul class="research-list">
    <li><a href="https://doi.org/10.1007/s00426-026-02252-2">Recursion beyond language: Lexical and arithmetic interference in visual hierarchical embedding</a><p>Martins, Cook &amp; Villringer · Psychological Research · 2026</p></li>
    <li><a href="https://doi.org/10.12775/3991-1.016">How domain-specific is Merge?</a><p>Cook, Martins &amp; Villringer · 2018</p></li>
  </ul>
</section>
