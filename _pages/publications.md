---
layout: page
permalink: /publications/
title: publications
description: Latest preprint first, followed by papers grouped by year.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography --group_by none --query @*[arxiv=2611.35365] %}

{% bibliography --query @*[arxiv!=2611.35365] %}

</div>
