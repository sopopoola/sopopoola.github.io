---
title: Research and Publications
permalink: /research/
---

## Research Areas

My major research interests are in the areas of software engineering and computing education. I also work on the intersection of the two fields. I will discuss some sample research interest below.

### Computing Education

Computing education research is a discipline-based research that aims to make new discoveries about teaching and learning. The research covers a wide area including software engineering, cybersecurity, AI, data, ethics, psychology of learning, ethics, information, and so on. My work in this field includes: investigating strategies to teach a large and diverse class, analysis of program written by novice programmers, and analysis of learner's discussion on social media platforms.

### Large Language Models and Student Learning

Large Language Models such as ChatGPT and Gemini are increasingly being used by students. While these models have the potential to enhance student learning, there are concerns about their impact on academic integrity and the quality of student work. My research in this area focuses on understanding how students use LLMs for their assignments, the challenges they face, and the implications for teaching and learning in computing education.

### Analysis of Software Artifacts

Software artifacts such as code, models, test cases, and so on are the primary outputs of software engineering activities. These artifacts are often complex and large, making it challenging to understand their structure, behavior, and quality. My research in this area focuses on developing novel techniques for analyzing software artifacts to extract useful information that can help improve software quality, maintainability, and evolution.

### Software Evolution

Change is constant, and software engineering artifacts are continuously updated due to changing requirements, new features, bug fixing, and so on. The changes applied to software artifacts might have a lot of unintended effects like introducing new errors, break dependencies, increase in code complexities, and so on. Overtime, these changes become complex, the rationale behind the changes are lost, and it may become more challenging to fix or update them to modern standards. My research explores novel approaches for investigating these changes such as studying the impact of software changes, understanding the rationale behind the changes, and automated classification of these changes.

## Publications

{% assign years = site.data.publications | group_by: "year" | sort: "name" | reverse %}
{% for year in years %}
### {{ year.name }}

<ul>
{% for pub in year.items %}{% include publication.html pub=pub %}
{% endfor %}</ul>
{% endfor %}
