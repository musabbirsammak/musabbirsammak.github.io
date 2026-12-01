---
layout: academic
permalink: /
title: ""
description: "Musabbir Hasan Sammak: trustworthy computer vision for science and medicine, and AI education students can learn in their own language."
redirect_from:
  - /about/
  - /about.html
---

<div class="intro">
  <div>
    <p class="lede">I am a Lecturer (Senior Scale) in the Department of Software Engineering at <a href="https://daffodilvarsity.edu.bd/department/swe">Daffodil International University</a>, Dhaka. I work on <b>computer vision that scientists and clinicians can trust</b>, and on <b>AI education</b> that students in Bangladesh can learn in their own language.</p>
    <p>My research centres on images that carry evidence: microscope fields, clinical photographs, aerial surveys. I care less about the headline accuracy than about whether anyone should believe the answer: which features drove a decision, where the model fails, and how a domain expert can check it.</p>
    <p>My training runs from biotechnology and genetic engineering, through data science, to graduate coursework in quantitative biology at the University of Milan.</p>
  </div>
  <img class="intro__photo" src="{{ '/images/profile-square.jpg' | relative_url }}" alt="Portrait of Musabbir Hasan Sammak">
</div>

<hr>

<h2>Understanding before accuracy</h2>

<p class="thesis">My work asks one question of two audiences: can the person relying on an AI system see why it works?</p>

<div class="two-col">
  <div>
    <h3>In research</h3>
    <p>A model that cannot explain itself is not ready for a laboratory or a clinic. I build explainable vision and risk models, and I am moving toward <b>microscopy image analysis</b>, where every measurement should be one a biologist can audit. <a href="{{ '/research/' | relative_url }}">Research</a></p>
  </div>
  <div>
    <h3>In teaching</h3>
    <p>A subject students cannot learn in their own language, on the computers their university can afford, is not yet theirs. I teach statistics and machine learning <b>theory first</b>, and I am developing <b>Bangla-language, low-compute</b> AI courses. <a href="{{ '/teaching/' | relative_url }}">Teaching</a></p>
  </div>
</div>

<h2>Recent</h2>
<ul class="dated">
  {% assign latest_post = site.posts | first %}
  {% if latest_post %}
  <li><span class="when">{{ latest_post.date | date: '%b %Y' }}</span><span>Essay: <a href="{{ latest_post.url | relative_url }}">{{ latest_post.title }}</a></span></li>
  {% endif %}
  {% assign latest_pubs = site.publications | sort: 'date' | reverse %}
  {% for p in latest_pubs limit: 2 %}
  <li><span class="when">{{ p.date | date: '%b %Y' }}</span><span>Paper: <a href="{{ p.url | relative_url }}">{{ p.title }}</a> <span class="where">{{ p.venue }}</span></span></li>
  {% endfor %}
</ul>

<h2>Where to find me</h2>
<p>
  <a href="{{ site.author.googlescholar }}">Google Scholar</a> &middot;
  <a href="{{ site.author.researchgate }}">ResearchGate</a> &middot;
  <a href="https://github.com/{{ site.author.github }}">GitHub</a> &middot;
  <a href="https://x.com/{{ site.author.twitter }}">X</a>
</p>
<p>Students interested in a thesis on interpretable image analysis or AI education, and researchers looking to collaborate, are welcome to get in touch.</p>
