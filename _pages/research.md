---
layout: academic
title: Research & Projects
permalink: /research/
description: "Ongoing research on trustworthy microscopy image analysis, and open projects in AI education, Bengali-language learning and child development."
---

<p class="lede">My ongoing research and projects. The research tests whether computer vision for microscopy can be trusted. The projects build open, low-cost tools for students, teachers and parents in Bangladesh.</p>

## Research

### Automated DNA knot identification in AFM images

*Preprint · under review at TMLR*

Atomic force microscopy can show the crossings of a single knotted DNA molecule, so the knot type can in principle be read from one image. I tested how often automated tools get it right, using a public dataset of 721 molecules. Image classifiers scored well on imaging sessions they had seen, but fell to near chance on new sessions, because they had learned to recognise the session, not the knot. TopoStats, the open-source pipeline for this task, named the correct knot type for fewer than 8% of molecules. I traced the failure to one step that merges close crossings, and replaced its strand pairing with one based on DNA length and stiffness, which traced 84% of molecules correctly. I did this work in Bangladesh, without access to a microscope, using only open data and open code.

[Preprint on bioRxiv](https://www.biorxiv.org/content/10.64898/2026.11.12.766324v1)

### Trustworthy computer vision for fluorescence microscopy

*In progress*

The same question in a second kind of microscopy: when a model segments or classifies cells in fluorescence images, can a biologist check why, and will it still work on images from another lab? I am building an evaluation that tests models on unseen data and checks whether their explanations point to the structures a biologist would look at, using public datasets only.

## Projects

### Refute

*In use in Statistics 101 · open source (MIT)*

An AI character confidently defends a wrong claim, such as "a 12,000-person Facebook poll predicts the national vote", and students win only by explaining, with reasoning, why it is wrong. A hidden judge checks each student's reasoning after every message, so insisting, flattering or asking for the answer never works. Teachers write the scenarios and see which points the whole class missed. It costs nothing to run, because the AI runs from each student's browser with a free API key or a small downloaded model. I am now collecting student feedback and data for a study of how arguing with AI shapes learning.

[Code on GitHub](https://github.com/musabbirsammak/refute)

### Faculty Skills Bridge

*Working prototype · open source (AGPL-3.0)*

When curricula change for the AI era, some teachers lose the courses they taught. In this web app, a teacher enters their skills and sees which courses they could teach now, after short preparation, or as a stretch. The matching is a simple weighted method that anyone can check by hand. Teachers' data stays private, leaders see only anonymised totals, and teachers take part in course and policy decisions through shared proposals and comments. It is tested with demo data and not yet deployed.

### Bangla Open Learning Lab

*Ongoing · 13 chapters drafted*

Open, free textbooks on AI subjects in Bengali, starting with *Statistics with Python in Bengali*, built from my Statistics 101 lectures. Each chapter asks students to predict a result before they see it, works each method by hand before running it in Python, and ends with an exercise where students find the errors planted in an AI's report. It runs at no cost, on free hosting and Google Colab, with nothing to install.

[Read the textbook](https://banglaopenlearning.github.io/statistics-with-python-in-bengali/) · [GitHub](https://github.com/banglaopenlearning)

### Kuri (কুঁড়ি)

*Beta · closed testing on Google Play*

A free Android app that helps Bangladeshi parents follow their child's development from birth to age five, fully in Bengali. It suggests short daily play tasks built on household routines, shows milestone checklists based on the CDC's 2022 checklists (with corrected age for premature babies), and tells parents calmly when to talk to a doctor. It has no streaks, scores or comparisons, works fully offline, and keeps every child's data on the phone.

<hr>

For earlier work on explainable health risk models, medical image classification and drone imagery, see [Publications]({{ '/publications/' | relative_url }}).