---
layout: page
permalink: /research/
title: research
description: articles, preprints, and R packages.
nav: true
nav_order: 1
---

<!-- _pages/research.md -->

<h2>articles</h2>

<div class="publications">

{% bibliography --query @article %}

</div>

<h2>software</h2>

<div class="publications">

{% bibliography --query @manual --group_by none %}

</div>
