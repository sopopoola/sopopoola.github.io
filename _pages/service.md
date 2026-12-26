---
title: Service and Awards
permalink: /service/
---

## Thesis and Dissertation Committee

<ul>
{%- for item in site.data.service.committees %}
  <li>{{ item.role }}, {{ item.committee }} - {{ item.student }}. “{{ item.title | escape }}”.{% if item.year %} {{ item.year }}{% endif %}</li>
{%- endfor %}
</ul>

## Academic Service

{% include role-list.html items=site.data.service.academic %}

## Other Service

{% include role-list.html items=site.data.service.other %}

## Grants

{% include text-list.html items=site.data.honors.grants %}

## Awards

{% include text-list.html items=site.data.honors.awards %}

## Selected Training

{% include text-list.html items=site.data.honors.training %}
