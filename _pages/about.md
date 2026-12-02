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
    <p class="lede">I am a Senior Lecturer in the Department of Software Engineering at <a href="https://daffodilvarsity.edu.bd/department/swe" target="_blank">Daffodil International University</a>, Dhaka. My work, in research and in teaching, keeps returning to one question, how people come to trust AI and how they learn to question it.</p>

    <ul class="lede" style="list-style: none; padding: 0; margin: 0.75rem 0 1.25rem;">
      <li style="display: flex; gap: 0.75rem; align-items: flex-start; margin-bottom: 0.6rem;"><span aria-hidden="true" style="flex-shrink: 0;">🔬</span><span>In the laboratory, the question is whether a biologist can check what a model claims to see in a microscope image.</span></li>
      <li style="display: flex; gap: 0.75rem; align-items: flex-start; margin-bottom: 0.6rem;"><span aria-hidden="true" style="flex-shrink: 0;">🧑‍🏫</span><span>In the classroom, it is whether students who now ask a chatbot before they ask me can tell when it is wrong.</span></li>
      <li style="display: flex; gap: 0.75rem; align-items: flex-start; margin-bottom: 0.6rem;"><span aria-hidden="true" style="flex-shrink: 0;">🌱</span><span>Beyond both lies a question of sustainability, whether children and students can grow up learning with AI without giving up their own thinking, whether teachers can adapt as the subjects they teach change, and whether all of this can happen in the language people think in, not only in English.</span></li>
    </ul>
  </div>
  <img class="intro__photo" src="{{ '/images/profile-square.jpg' | relative_url }}" alt="Portrait of Musabbir Hasan Sammak">
</div>

<hr>

<h2>Understanding Before Trust</h2>

<p class="thesis">Here is what that question looks like in practice</p>

<div class="two-col">
  <div>
    <h3>In research</h3>
    <p>A model that cannot explain itself is not ready for a laboratory or a clinic. I build explainable vision and risk models, and I am moving toward microscopy image analysis, where every measurement should be one a biologist can audit.</p>
  </div>

  <div>
    <h3>In teaching</h3>
    <p>A student who accepts every AI answer has not learned the subject. I teach statistics and machine learning theory first, and I have students argue with AI instead of copying from it, reasoning a model out of a wrong answer.</p>
  </div>

  <div>
    <h3>In their own language</h3>
    <p>A subject students cannot learn in their own language, on the computers their university can afford, is not yet theirs. I write open, Bangla-language, low-compute course material for AI subjects.</p>
  </div>

  <div>
    <h3>Beyond the classroom</h3>
    <p>When curricula change to keep up with AI, teachers whose courses disappear need a path forward too. I work on how faculty can move into new subjects as AI reshapes what we teach, and on making that change something teachers help shape rather than simply receive.</p>
  </div>
</div>

<h2>Appointments and Education</h2>
<ul class="dated">
  <li><span class="when">2026–now</span><span>Senior Lecturer, Department of Software Engineering<span class="where"><a href="https://daffodilvarsity.edu.bd/department/SWE" target="_blank">Daffodil International University</a>, Dhaka, Bangladesh</span><span class="where">Teaching statistics and supervising bachelor's theses. Module leader of Statistics I and member of the exam and thesis committees.</span></span></li>

  <li><span class="when">2025–2026</span><span>Graduate Coursework Towards M.Sc. in Quantitative Biology (33 ECTS, Average 28.36/30)<span class="where"><a href="https://www.unimi.it/en/education/master-programme/quantitative-biology" target="_blank">University of Milan</a>, Milan, Italy</span><span class="where">Selected Coursework: Programming in Python, Mathematical Modelling for Biology, Imaging in Living Cells, Cell Biophysics, Principles of Spectroscopy</span></span></li>

  <li><span class="when">2022–2025</span><span>Senior Lecturer, Department of Software Engineering<span class="where"><a href="https://daffodilvarsity.edu.bd/department/SWE" target="_blank">Daffodil International University</a>, Dhaka, Bangladesh</span><span class="where">Taught statistics and machine learning, developed the Data Science major curriculum and supervised bachelor's theses. Advisor to the DIU Data Science Lab and member of the exam and routine committees.</span></span></li>
  
  <li><span class="when">2019–2021</span><span>M.Sc. in Data Science and Analytics (CGPA 3.61/4.00)<span class="where"><a href="https://cs.usm.my/index.php/admissions-academics/postgraduate/master-of-data-science-coursework-mode" target="_blank">Universiti Sains Malaysia</a>, Penang, Malaysia</span><span class="where">Selected coursework: Machine Learning, Data Visualisation and Visual Analytics, Multimodal Information Retrieval, Big Data Storage and Management, Enabling Technologies and Infrastructures for Big Data</span></span></li>
  
  <li><span class="when">2012–2018</span><span>B.Sc. in Biotechnology and Genetic Engineering (CGPA 3.02/4.00)<span class="where"><a href="https://bge.mbstu.ac.bd/" target="_blank">Mawlana Bhashani Science and Technology University</a>, Tangail, Bangladesh</span><span class="where">Selected Coursework: Biostatistics, Bioinformatics, Biophysics, Molecular Biology, Research Methodology.</span></span></li>
</ul>

<h2>Recent</h2>
<ul class="dated">
  {% assign recent = site.posts | concat: site.publications | sort: 'date' | reverse %}
  {% for item in recent limit: 3 %}
    {% if item.collection == 'posts' %}
      {% assign label = 'Essay' %}
    {% elsif item.category == 'preprints' %}
      {% assign label = 'Preprint' %}
    {% else %}
      {% assign label = 'Paper' %}
    {% endif %}
  <li><span class="when">{{ item.date | date: '%b %Y' }}</span><span>{{ label }}: <a href="{{ item.url | relative_url }}">{{ item.title }}</a>{% if item.venue %} <span class="where">{{ item.venue }}</span>{% endif %}</span></li>
  {% endfor %}
</ul>

<h2>Where to find me</h2>
<p>
  <a href="{{ site.author.googlescholar }}"  target="_blank">Google Scholar</a> &middot;
  <a href="{{ site.author.researchgate }}" target="_blank">ResearchGate</a> &middot;
  <a href="https://github.com/{{ site.author.github }}" target="_blank">GitHub</a> &middot;
  <a href="https://x.com/{{ site.author.twitter }}" target="_blank">X</a>
</p>
<p>I am looking for graduate research positions in trustworthy computer vision and AI in education. Students interested in a thesis on interpretable image analysis or AI education, and researchers looking to collaborate, are welcome to get in touch.</p>
