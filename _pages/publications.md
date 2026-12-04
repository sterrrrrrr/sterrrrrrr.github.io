---
layout: page
permalink: /publications/
title: publications
description: Manuscripts and conference publications.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

<h2 class="bibliography">Manuscripts</h2>

{% bibliography --group_by none --query @*[abbr=Manuscript] %}

<h2 class="bibliography">Conference Publications</h2>

{% bibliography --group_by none --sort_by year --order descending --query @*[abbr!=Manuscript] %}

</div>
