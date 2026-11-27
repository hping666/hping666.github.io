---
permalink: /
title: "About Me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

Hi! I am a fourth-year Ph.D. student in Computer Engineering at the [University of Southern California (USC)](https://www.usc.edu/), advised by Prof. [Paul Bogdan](https://cps.usc.edu/). Before USC, I received my B.Eng. in Integrated Circuit Design and Integrated System from [Huazhong University of Science and Technology (HUST)](https://english.hust.edu.cn/) in 2023.

My research spans two directions:

- **AI for EDA**: LLM agents, evolutionary search and reinforcement learning for RTL generation and PPA optimization, and graph learning for chip design.
- **LLM agents**: multi-agent systems, agent memory and reasoning, and reinforcement-learning post-training with learned reward models.

<div class="notice--info seeking" markdown="1">
🔍 **I am looking for Summer 2027 research internships** in AI for EDA and LLM agents. Please feel free to reach out at [hping@usc.edu](mailto:hping@usc.edu).
</div>

## 🔥 News

<ul class="news-list">
{%- for n in site.data.news %}
<li><span class="news-date">{{ n.date }}</span><span class="news-icon">{{ n.icon }}</span>{{ n.text | markdownify | remove: '<p>' | remove: '</p>' | strip }}</li>
{%- endfor %}
</ul>

## 📝 Selected Publications

<p class="pub-note">* equal contribution &nbsp;·&nbsp; <a href="{{ '/publications/' | relative_url }}">Full list</a> &nbsp;·&nbsp; <a href="https://scholar.google.com/citations?user=7c8rCeQAAAAJ&amp;hl=en">Google Scholar</a></p>

{% include pub-list.html selected=true %}

## 🎓 Education

<div class="exp-item">
<img class="exp-logo" src="{{ '/images/logos/usc.png' | relative_url }}" alt="University of Southern California logo">
<div class="exp-body">
<div class="exp-head"><span><strong>University of Southern California</strong>, Los Angeles, CA</span><span class="exp-date">Sep 2023 – May 2028 (expected)</span></div>
<div>Ph.D. in Computer Engineering · Advisor: Prof. Paul Bogdan</div>
</div>
</div>

<div class="exp-item">
<img class="exp-logo" src="{{ '/images/logos/hust.png' | relative_url }}" alt="Huazhong University of Science and Technology logo">
<div class="exp-body">
<div class="exp-head"><span><strong>Huazhong University of Science and Technology</strong>, Wuhan, China</span><span class="exp-date">Sep 2019 – Jun 2023</span></div>
<div>B.Eng. in Integrated Circuit Design and Integrated System</div>
</div>
</div>

## 💼 Internship Experience

<div class="exp-item">
<img class="exp-logo" src="{{ '/images/logos/meta.png' | relative_url }}" alt="Meta logo">
<div class="exp-body">
<div class="exp-head"><span><strong>Meta</strong>, GenAI · Research Scientist Intern</span><span class="exp-date">May 2025 – Aug 2025</span></div>
<div>Built a multi-agent LLM assistant that answers advertiser inquiries, with escalation to live support, evaluation sets drawn from user-interaction data and real-time quality monitoring.</div>
</div>
</div>

## 🏆 Honors and Awards

- **Qualcomm Innovation Fellowship Finalist**, 2026
- **First Prize**, Final of the National Mathematical Contest for College Students, 2021 (ranked 17th nationally, top 0.01% of about 170,000 participants)

{% include visitor-map.html %}
