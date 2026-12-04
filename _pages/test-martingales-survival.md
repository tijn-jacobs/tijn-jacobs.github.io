---
layout: page
permalink: /test-martingales-survival/
title: Test Martingales for Right-Censored Data
nav: false
---

<!-- _pages/test-martingales-survival.md
     Landing page for the poster QR code. Keep this URL fixed forever;
     only change the links below as the paper moves (PDF → arXiv → journal). -->

Dante E.M. de Roos and Tijn Jacobs

- 📄 [Read the paper (PDF)](/assets/pdf/test-martingales-survival.pdf)
- 💻 [Code on GitHub](https://github.com/tijn-jacobs/NeurIPS_survival_test_evalue)
- 📦 [R package esurvival](https://tijn-jacobs.github.io/esurvival/)

{% comment %} When the preprint is live, add to the list above (or replace the PDF line with):

- 📄 [arXiv:XXXX.XXXXX](https://arxiv.org/abs/XXXX.XXXXX)
  {% endcomment %}

### Abstract

We develop a class of two-sample tests for the equality of hazards with right-censored data that can be used to target both proportional and nonproportional hazard alternatives.
The tests are based on test martingales and are valid at every sample size.
We completely characterize all test martingales for this problem.
Specifically, all test martingales arise from a predictable weight process, which can be chosen to target alternatives of interest.
The power of the tests tends to one under mild regularity assumptions.
We derive the optimal weight against any specific alternative and work out two examples: delayed treatment effects and crossing hazards.
We study the power of the proposed tests through simulations and apply the tests to the VITAL trial which aims to detect a late treatment effect of vitamin D on cancer death.
