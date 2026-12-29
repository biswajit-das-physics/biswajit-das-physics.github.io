---
layout: page
permalink: /publications/
title: Publications
description:
nav: true
nav_order: 3
---

<style>
/* Publication section headings */
.publication-section-title {
  font-size: 1.65rem;
  font-weight: 500;
  color: #005A9C;
  border-bottom: 2px solid #005A9C;
  padding-bottom: 8px;
  margin-top: 35px;
  margin-bottom: 25px;
}

/* Author list first, paper title second */
.bibliography li .row > div:has(> .title):has(> .author) {
  display: flex;
  flex-direction: column;
}

.bibliography li .author {
  order: -2;
}

.bibliography li .title {
  order: -1;
}

/* DOI button text in Classic Blue */
.bibliography .links a[href*="doi.org"] {
  color: #0000FF !important;
}

/* DOI button hover effect */
.bibliography .links a[href*="doi.org"]:hover {
  color: #0000CC !important;
}
</style>

{% include bib_search.liquid %}

<div class="publications">

<h2 class="publication-section-title">Journal Articles</h2>

{% bibliography --query @article --group_by year --group_order descending %}

<h2 class="publication-section-title">Conference Proceedings</h2>

{% bibliography --query @inproceedings --group_by year --group_order descending %}

</div>
