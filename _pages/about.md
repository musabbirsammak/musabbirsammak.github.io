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
    <p class="lede">I am a Senior Lecturer in the Department of Software Engineering at <a href="https://daffodilvarsity.edu.bd/department/swe">Daffodil International University</a>, Dhaka. My work, in research and in teaching, keeps returning to one question of how do people come to trust AI, and how do they learn to question it?</p>

    <ul class="lede" style="list-style: none; padding: 0; margin: 0.75rem 0 1.25rem;">
      <li style="display: flex; gap: 0.75rem; align-items: flex-start; margin-bottom: 0.6rem;"><span aria-hidden="true" style="flex-shrink: 0;">🔬</span><span>In the laboratory, the question is whether a biologist can check what a model claims to see in a microscope image.</span></li>
      <li style="display: flex; gap: 0.75rem; align-items: flex-start; margin-bottom: 0.6rem;"><span aria-hidden="true" style="flex-shrink: 0;">🧑‍🏫</span><span>In the classroom, it is whether students who now ask a chatbot before they ask me can tell when it is wrong.</span></li>
      <li style="display: flex; gap: 0.75rem; align-items: flex-start; margin-bottom: 0.6rem;"><span aria-hidden="true" style="flex-shrink: 0;">🌱</span><span>Beyond both lies a question of sustainability, whether children and students can grow up learning with AI without giving up their own thinking, whether teachers can adapt as the subjects they teach change, and whether all of this can happen in the language people think in, not only in English.</span></li>
    </ul>
  </div>
  <img class="intro__photo" src="{{ '/images/profile-square.jpg' | relative_url }}" alt="Portrait of Musabbir Hasan Sammak">
</div>

<hr>

<h2>Understanding Before Accuracy</h2>

<p class="thesis">Here is what that question looks like in practice</p>

<div class="two-col">
  <div>
    <h3>In research</h3>
    <p>A model that cannot explain itself is not ready for a laboratory or a clinic. I build explainable vision and risk models, and I am moving toward microscopy image analysis, where every measurement should be one a biologist can audit.</p>
  </div>

  <div>
    <h3>In their own language</h3>
    <p>A subject students cannot learn in their own language, on the computers their university can afford, is not yet theirs. I write open, Bangla-language, low-compute course material for AI subjects.</p>
  </div>

  <div>
    <h3>In teaching</h3>
    <p>A student who accepts every AI answer has not learned the subject. I teach statistics and machine learning theory first, and I have students argue with AI instead of copying from it, reasoning a model out of a wrong answer. I collect their feedback and data to study how this shapes learning. A subject students cannot learn in their own language, on the computers their university can afford, is not yet theirs, so I also write open, Bangla-language, low-compute course material for AI subjects.</p>
  </div>

  <div>
    <h3>Beyond the classroom</h3>
    <p>When curricula change to keep up with AI, teachers whose courses disappear need a path forward too. I developed the curriculum for our Data Science major and serve on my department's accreditation, exam and thesis committees, so I see curriculum change from the inside. I work on how faculty can move into new subjects as AI reshapes what we teach, and on making that change something teachers help shape rather than simply receive.</p>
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
