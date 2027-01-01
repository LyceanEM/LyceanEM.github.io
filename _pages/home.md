---
permalink: /
title: "Electromagnetics modelling for antenna arrays, power beaming and radar"
excerpt: "Electromagnetics tutorials, the open-source LyceanEM package, and engineering services from Lycean Solutions."
author_profile: true
---

This site teaches practical electromagnetics modelling, documents the open-source LyceanEM package, and is the home of Lycean Solutions, the company led by LyceanEM's author.

Learn electromagnetics
------
Tutorials on antenna arrays, beamforming, the far field and microwave power transfer, in a suggested reading order.

[Start the reading path](/learn/){: .btn .btn--info}

Use LyceanEM
------
An open-source Python package for modelling radiation and scattering on structures many wavelengths across. It runs on any computer, with or without a graphics card.

[Install and run LyceanEM](/lyceanem/){: .btn .btn--info}

Work with Lycean Solutions
------
Performance predictions for antenna arrays on real platforms, wireless power transfer studies, radar cross section work and training.

[See what Lycean Solutions offers](/LyceanSolutions/){: .btn .btn--info}

Latest posts
------
{% for post in site.posts limit:3 %}
* [{{ post.title }}]({{ post.url }}), {{ post.date | date: "%-d %B %Y" }}
{% endfor %}

[All blog posts](/year-archive/)
