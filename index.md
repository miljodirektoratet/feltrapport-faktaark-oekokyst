---
layout: default
title: Hjem
nav_order: 1
---

# ØKOKYST
{: .fs-9 }

Faktaark for delprogrammene i ØKOKYST og feltrapporter fra siste gjennomførte overvåkingsår ({{site.feltrapport_aar}}).
{: .fs-6 .fw-300 }

[Vis på GitHub](https://github.com/miljodirektoratet/feltrapport-faktaark-oekokyst){: .btn .fs-5 .mb-4 .mb-md-0 }

{% assign seksjoner = site.pages | where: "dokumentseksjon", true | sort: "nav_order" %}

{% for seksjon in seksjoner %}

## [{{ seksjon.title }}]({{ seksjon.url | relative_url }})

{{ seksjon.description }}

{% assign dokumenter = site.pages | where: "parent", seksjon.title | sort: "nav_order" %}

{% if dokumenter.size == 0 %}
*Ingen dokumenter er publisert ennå.*
{% endif %}

{% for dok in dokumenter %}
- [{{ dok.title }}{% if dok.aar %}, {{ dok.aar }}{% endif %}]({{ dok.url | relative_url }})
{% endfor %}

{% endfor %}
