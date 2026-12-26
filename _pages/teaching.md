---
title: Teaching
permalink: /teaching/
---

I love teaching and I am motivated by the positive impact my teaching methods have had on students. My research on computing education also enables me to explore new ways to improve my teaching and evaluate the impact of my teaching on student engagement and satisfaction. I have taught a number of classes at the University of Cincinnati.

<ul>
{%- for course in site.data.courses %}
  <li>{{ course.code }}: {{ course.title | escape }}. {{ course.description | escape }}</li>
{%- endfor %}
</ul>
