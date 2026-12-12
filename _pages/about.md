---
layout: single
title: "About"
author_profile: true
permalink: /
redirect_from:
  - /about/
---

I am an **M.S. student** at [AMI Lab](https://ami.kaist.ac.kr/), **KAIST**, where I also earned my B.S. in the School of Computing with a double major in Mathematical Sciences.

My research interests lie primarily in **Computer Vision**, with a strong focus on **Multimodal AI**, especially learning and reasoning across audio, vision, and language. I am particularly interested in developing human-centric AI that understands and reasons about the physical world to better support people in their everyday lives.

My broader goal is to bridge multimodal perception and real-world applications, with a particular interest in **assistive technology**.

I am open to research discussions and collaborations in these and related areas! Feel free to [email me](mailto:fairykhy02@kaist.ac.kr) or connect on [LinkedIn](https://www.linkedin.com/in/hyeyeon-kim-a464ab371/).

## Research interests

- Computer Vision
- Multimodal AI: audio, vision, and language
- Human-centric AI
- Assistive Technology

## Publications

{% assign publication_statuses = 'under-review,published' | split: ',' %}
<ul class="about-publications">
{% for status in publication_statuses %}
  {% for paper in site.publications reversed %}
    {% if paper.status == status %}
  <li>
    {% if paper.thumbnail %}
    <a class="about-publication-thumbnail" href="{{ paper.url | relative_url }}" tabindex="-1" aria-hidden="true">
      <img src="{{ paper.thumbnail | prepend: '/images/' | relative_url }}" alt="" loading="lazy">
    </a>
    {% endif %}
    <div class="about-publication-text">
    <a href="{{ paper.url | relative_url }}">{{ paper.title }}</a><br>
    {% if paper.status == 'under-review' %}<em>Under review</em>{% else %}{{ paper.venue_short }} {{ paper.year }}{% if paper.paperurl %} · <a href="{{ paper.paperurl }}">Paper</a>{% endif %}{% endif %}
    </div>
  </li>
    {% endif %}
  {% endfor %}
{% endfor %}
</ul>

[View all publications]({{ '/publications/' | relative_url }})
