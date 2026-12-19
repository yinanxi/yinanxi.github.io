---
layout: page
title: research
permalink: /projects/
description: Selected work in machine learning, biomedical engineering, and robotics.
nav: true
nav_order: 3
---

{% assign projects = site.projects | sort: "importance" %}
{% assign sections = "research,industry" | split: "," %}
{% for section in sections %}
{% assign entries = projects | where: "category", section %}
{% if entries.size > 0 %}
## {{ section | capitalize }} Experience

{% for project in entries %}
### [{{ project.title }}]({{ project.url | relative_url }})

_{{ project.period }} · {{ project.role }}_

{{ project.description }}

[Read more →]({{ project.url | relative_url }})

---
{% endfor %}
{% endif %}
{% endfor %}
