---
last_modified_at: Thu Dec 31 22:00:00 PST 2026
layout: single
title: Mathematics
excerpt: "Eight subjects, each told twice: once as a story, once as a proof."
permalink: /math
toc: true
toc_label: "&nbsp;Table of Contents"
toc_icon: "fa-solid fa-list"
toc_sticky: true
date: Wed Jul 30 10:32:17 PDT 2025
usemathjax: true
classes: mathpage
# The words of the page are here. The look and the three infographics are in _includes/math-diptych.html.
# Titles, links and dates come from the posts themselves, found by "story", "proof" and "post" (the permalinks).
start:
  name: It Began as Notes to Myself
  post: /math/landscape
  text: I made LaTeX slides so that my future self would not forget. They grew to almost a thousand pages. Somewhere along the way I saw that it was never only about mathematics. I was looking for something true everywhere.
  audio: "https://sungheeyun-podcasts.github.io/resource/posts/2025-02-03-PDT - math - landscape/NotebookLM/Mathematical Beauty_ A Thousand-Page Odyssey - 01.wav"
  audio_title: "Mathematical Beauty: A Thousand-Page Odyssey"
  audio_length: "9:50"
parts:
  - id: structure
    name: Structure
    asks: What is left when the details are gone?
    subjects:
      - name: Linear Algebra
        ask: Why vectors? Why matrices?
        story: /math/linear-algebra
        told: A curious colleague at Samsung asked me that one day. The answer starts with ancient equations and ends inside today's AI.
        proof: /math/rig/linear-algebra
        tex: '\(\displaystyle |\mathcal B| = |\mathcal B''| = \dim V\)'
        shown: Choose any basis of a finite-dimensional space. It always has the same number of vectors.
      - name: Abstract Algebra
        ask: Why is there no formula for the fifth degree?
        story: /math/abstract-algebra
        told: In high school I read the axioms of a group. The book never said what the operation was. It did not have to. I was utterly fascinated.
        proof: /math/rig/abstract-algebra
        tex: '\(\displaystyle |\mathrm{Gal}(K/k)| = [K:k]\)'
        shown: In a finite Galois extension, there are exactly as many symmetries as dimensions. This is the road to the unsolvable quintic.
      - name: Topological Spaces
        ask: What is a space without distance?
        story: /math/topological-spaces
        told: Some ideas capture your attention. Compactness captured my heart. It is a romance that never ended.
        proof: /math/rig/topological-spaces
        tex: '\(\displaystyle \exists\, x^\ast \in X \;\; \forall x \in X : \; f(x) \leq f(x^\ast)\)'
        shown: On a compact space, every continuous real-valued function reaches its maximum.
  - id: measure
    name: Measure
    asks: How big is it, and how likely?
    subjects:
      - name: Measure Theory
        ask: How much room do all the fractions take?
        story: /math/measure-theory
        told: In 1902 Henri Lebesgue, 27 years old, won the race to fix the integral. I was thrilled when I learned of that moment.
        proof: /math/rig/measure-theory
        tex: '\(\displaystyle \int_{[0,1]} \chi_{\mathbb Q}\, d\mu = \mu\big(\mathbb Q \cap [0,1]\big) = 0\)'
        shown: Fractions are everywhere, and together they take no room at all. Riemann's integral cannot say this. Lebesgue's can.
      - name: Abstract Measure Theory
        ask: Can we measure what has no length?
        story: /math/abstract-measure-theory
        told: Lebesgue was solving a problem about the real line. Take the line away, and his theory is still standing.
        proof: /math/rig/abstract-measure-theory
        tex: '\(\displaystyle F(g) = \int f g \, d\mu\)'
        shown: "The Riesz representation theorem: every bounded linear functional on \\(L^p\\), for \\(1 < p < \\infty\\), is an integral in disguise."
      - name: Measure-Theoretic Statistics
        ask: Why does chance settle down?
        story: /math/measure-theoretic-statistics
        told: Statistics can look like a box of practical tricks. Underneath, it has a mathematical soul, and that soul is measure theory.
        proof: /math/rig/measure-theoretic-treatment-of-statistics
        tex: '\(\displaystyle \frac{1}{n}\sum_{i=1}^{n} X_i \;\longrightarrow\; \mathbf{E}\, X_1 \quad \text{a.s.}\)'
        shown: "The strong law of large numbers: with independent, identically distributed draws and a finite mean, the average arrives with probability 1."
  - id: bounds
    name: Bounds
    asks: What is the best that can be done?
    subjects:
      - name: Inequalities
        ask: Why calculate when one line will do?
        story: /math/inequalities
        told: The romance began around fifteen, while I was preparing for Mathematics Olympiads. A page of calculation could become a single line.
        proof: /math/rig/algebra
        tex: '\(\displaystyle \Big(\sum_i a_i b_i\Big)^{2} \leq \sum_i a_i^2 \, \sum_i b_i^2\)'
        shown: The Cauchy-Schwarz inequality, in all its forms. Number theory shares the page, up to Euler's theorem.
      - name: Convex Optimization
        ask: When does every path lead to success?
        story: /math/cvxopt
        told: At Stanford, with Stephen Boyd, I saw optimization turn from an art of clever tricks into a science with guaranteed success.
        proof: /math/rig/convex-optimization
        tex: '\(\displaystyle p^\ast = d^\ast\)'
        shown: "Slater's theorem: when a convex problem has a strictly feasible point, its optimal value equals that of its dual."
    extra:
      name: Duality, in a Bottle of Vitamins
      post: /prajna/glimpse-of-universal-truths-via-shadow-prices
      text: The lowest cost of the nutrients you need equals the most those nutrients could be worth. Why should two different questions have one answer?
whole:
  name: All of It at Once
  cards:
    - post: /math/rig/math-stories
      name: The Theorems Called Fundamental
      text: Arithmetic, algebra, calculus and cyclic groups each have a fundamental theorem. Here they stand side by side.
    - post: /math/rig/everything
      name: One Very Long Page
      text: The definitions, theorems and proofs of these subjects, gathered in one place.
---

{% include math-diptych.html %}
