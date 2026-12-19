---
layout: academic
title: Ongoing Research & Projects
permalink: /research/
description: "Automated DNA knot identification in AFM images, and open tools for AI education, child development and learning in Bengali."
---

<p class="lede">I test where AI tools for microscopy fail, and I build free tools that help students question AI, parents follow their child's development, and students learn in their own language.</p>

## Automated DNA knot identification in AFM images

<img src="{{ '/images/research/banner-afm-knots.jpg' | relative_url }}" alt="Crossings traced in atomic force microscopy images of knotted DNA, with the two strands at each crossing marked in red and blue" style="width: 100%; border-radius: 8px; margin: 0.5rem 0 0.75rem;">

Atomic force microscopy (AFM) can show the crossings of a single knotted DNA molecule, so the knot type can in principle be read from one image. Using a public dataset of 721 molecules, I measured how often automated methods get the knot type right. Image classifiers scored well on imaging sessions they had seen but fell to near chance on new ones, because they had learned to recognise the session, not the knot. Working through the image-to-knot pipeline step by step, I found that the main limit is closely spaced crossings, which are hard to resolve. A strand pairing method I designed, based on DNA length and stiffness, traced most molecules correctly, but the knot type was still rarely right, because closely spaced crossings had already been merged. [Preprint on bioRxiv](https://www.biorxiv.org/content/10.64898/2026.11.12.766324v1)

### Ongoing Work

- **Simulated knot images.** I am now generating simulated AFM images of knotted DNA, where the knot type and every crossing are known, to train machine learning models and measure how much they improve knot identification.
- **Dense crossings.** When crossings sit close together, current methods merge them and lose which strand goes over. Resolving these crossings is what now limits automated knot identification.

<hr>

## Inferring synaptic connectivity from membrane potentials

Voltage imaging can record the membrane potential of many neurons at once. Event-based methods infer connections from the timing of postsynaptic potentials, which must first be detected in a noisy recording. I fit a neuron model to the membrane potential directly and attribute what the model cannot explain to input from other neurons. In simulated networks, this was far more accurate than event-based inference with the event detectors I tested, but less accurate than event-based inference given perfect event times when only part of the network was recorded. [Codes on GitHub](https://github.com/musabbirsammak/synaptic-connectivity-from-membrane-potential)

### Open problems

- **Fair comparison.** Testing against stronger event detectors, and with synapse models my method does not know.
- **Unrecorded neurons.** The method attributes input from unrecorded neurons to recorded ones, which is the normal case in voltage imaging.
- **Real data.** Moving from simulations to membrane voltage extracted from fluorescence images.

<hr>

## Refute

<img src="{{ '/images/research/banner-refute.jpg' | relative_url }}" alt="Refute screenshots: a student arguing with the AI character, the teacher's class summary, and a student's result" style="width: 100%; border-radius: 8px; margin: 0.5rem 0 0.75rem;">

An AI character confidently defends a wrong claim, such as a newspaper article that reads too much into a correlation, and students win only by explaining, with reasoning, why it is wrong. A hidden judge checks each student's reasoning after every message, so insisting, flattering or asking for the answer never works. Teachers write the tasks and see which points the whole class missed. Refute is already in use in my Introduction to Statistics course. In a recent study in my class, students who did well on multiple-choice questions often could not convince the AI through reasoning. [Software on GitHub](https://github.com/musabbirsammak/refute)

### Open problems

- **Marking that counts.** Aligning the marking criteria with the Bangladesh Accreditation Council's standards and with department rubrics, so a Refute score can count toward course assessment.
- **Students' own reasoning.** Preventing students from using another AI to write their arguments for them.
- **Fair results.** Letting students flag a wrong result, or a debate where the AI did not concede even though their reasoning was correct, so the teacher can review it.

<hr>

## Faculty Skills Bridge
<img src="{{ '/images/research/banner-faculty-skills-bridge.jpg' | relative_url }}" alt="How Faculty Skills Bridge works: each teacher's profile stays private, leaders see only totals, and both meet in shared spaces" style="width: 100%; border-radius: 8px; margin: 0.5rem 0 0.75rem;">

Universities are rewriting their curricula for the AI era. Some courses are retired, and the teachers who taught them are often left without a clear path. In this web app, a teacher enters their skills and sees which courses they could teach now, after short preparation, or as a stretch. The matching is a simple weighted method that anyone can check by hand. A teacher's skills stay private, and leaders see only anonymised totals. Teachers also take part in course and policy decisions through shared proposals, comments and a course redesign space. It runs on the university's own server. [Software on GitHub](https://github.com/musabbirsammak/faculty-skills-bridge)

### Open problems

- **Trust.** In closed testing, teachers worried that promoting this tool could put courses at risk that are not in danger today. Before it can be used widely, teachers need to trust that it opens new paths for them rather than marking their courses for removal.

<hr/>

## Kuri (কুঁড়ি)

<img src="{{ '/images/research/banner-kuri.jpg' | relative_url }}" alt="The Kuri app icon and three screens: today's play tasks, a milestone checklist, and a research fact for parents" style="width: 100%; border-radius: 8px; margin: 0.5rem 0 0.75rem;">

In my classroom, I saw final-year university students struggle with questions written for school students. As I argued in [an essay](/posts/our-hsc-is-singapores-grade-six), the gap does not start at university. It starts in the first years of life and grows at every level. So I built Kuri for the very bottom, the years from birth to age five, at home. 

It is a free Android app that helps Bangladeshi parents follow their child's development, fully in Bengali. It suggests short daily play tasks built on household routines, shows milestone checklists based on the CDC's 2022 checklists with corrected age for premature babies, and tells parents calmly when to talk to a doctor. It has no streaks, scores or comparisons, works fully offline, and keeps every child's data on the phone. The app is currently under closed beta testing in Google Play.

### Open problems

- **Local standards.** Adapting the CDC milestones, which come from the United States, to Bangladeshi standards.
- **Pictures and animation.** Designing illustrations and short animations for the play tasks and milestones.
- **Vaccination.** Adding vaccination reminders and information for parents.

<hr>

## Bangla Open Learning Lab

<img src="{{ '/images/research/banner-bangla-open-learning.jpg' | relative_url }}" alt="Bangla Open Learning Lab logo: বাংলায় মুক্তশিক্ষা ল্যাব" style="width: 100%; border-radius: 8px; margin: 0.5rem 0 0.75rem;">

Open, free textbooks on AI subjects in Bengali, starting with *Statistics with Python in Bengali*, built from my Introduction to Statistics lectures. Each chapter asks students to predict a result before they see it, works each method by hand before running it in Python, and ends with an exercise where students find the errors planted in an AI's report. It runs at no cost, on free hosting and Google Colab, with nothing to install. [Read the textbook](https://banglaopenlearning.github.io/statistics-with-python-in-bengali/) · [GitHub](https://github.com/banglaopenlearning)

### Ongoing work

- **Remaining chapters.** Writing the chapters on summary statistics and the shape of distributions.

<hr>

All of these projects are open source. Students interested in working on any of them, whether for a thesis or as a contributor, are welcome to [get in touch](mailto:sammak@diu.edu.bd).
