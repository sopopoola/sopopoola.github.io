---
title: Research Team
permalink: /research-team/
---

{% for group in site.data.team %}
## {{ group.group }}

<ul>
{%- for member in group.members %}
  <li><strong>{{ member.name }}</strong>{% if member.project %}. “{{ member.project | escape }}”{% if member.year %}, {{ member.year }}{% endif %}{% endif %}</li>
{%- endfor %}
</ul>
{% endfor %}
