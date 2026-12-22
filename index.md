---
layout: default
title: home
---
<section class="home-intro">
  <div>
    <h1>{{ site.author | escape }}</h1>
    <p class="home-role">Site Reliability Engineer</p>
    <p><a href="{{ '/about.html' | relative_url }}">About</a> · <a href="{{ '/blog.html' | relative_url }}">Writing</a> · <a href="{{ '/files/Daniel-Cook-CV.pdf' | relative_url }}" download>Download CV (PDF)</a></p>
  </div>
  <img class="home-fractal" src="{{ '/files/fractal.gif' | relative_url }}" alt="" />
</section>
<section class="writing-section">
  <h2>Recent writing</h2>
  <ul class="writing-list">
    {% for post in site.posts limit: 5 %}
    <li><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %-d, %Y" }}</time><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></li>
    {% endfor %}
  </ul>
  <a href="{{ '/blog.html' | relative_url }}">All writing</a>
</section>
