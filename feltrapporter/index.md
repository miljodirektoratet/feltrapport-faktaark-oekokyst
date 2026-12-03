---
layout: default
title: Feltrapporter
description: Feltrapporter fra siste gjennomførte overvåkingsår.
nav_order: 3
permalink: /feltrapporter/
has_children: true
dokumentseksjon: true
has_toc: false
---

# Feltrapporter
{: .fs-9 }

{{ page.description }} ({{site.feltrapport_aar}}) i ØKOKYST.
{: .fs-6 .fw-300 }

{% assign dokumenter = site.pages
 | where: "parent", page.title
 | sort: "nav_order" %}

{% if dokumenter.size == 0 %}
*Ingen dokumenter er publisert ennå.*
{% endif %}

{% for dok in dokumenter %}
- [{{ dok.title }}{% if dok.aar %}, {{ dok.aar }}{% endif %}]({{ dok.url | relative_url }})
{% endfor %}
