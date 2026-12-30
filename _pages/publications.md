---
layout: page
permalink: /publications/
title: publications
description: "* Equal contribution"
nav: true
nav_order: 2
---

<div class="publications">

<h2>Conference Papers</h2>

{% bibliography --group_by none --query @*[category=conference]* %}

<h2>Workshop Papers and Demos</h2>

{% bibliography --group_by none --query @*[category=workshop]* %}

<h2>Preprints</h2>

{% bibliography --group_by none --query @*[category=preprint]* %}

</div>
