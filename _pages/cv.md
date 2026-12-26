---
title: CV
permalink: /cv/
---

{% assign me = site.author %}
- Office Address: {{ me.office }}.
- Twitter: [@{{ me.twitter }}](https://twitter.com/{{ me.twitter }})
- Email address: [{{ me.email }}](mailto:{{ me.email }})
- LinkedIn: <https://www.linkedin.com/in/{{ me.linkedin }}/>
- GitHub: <https://github.com/{{ me.github }}>
- CV: A copy of my CV can be downloaded [here]({{ me.cv | relative_url }}){:target="_blank"}.
