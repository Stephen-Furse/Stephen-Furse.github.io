---
permalink: /
title: "About me!"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
---
Welcome! I am Stephen, currently Studying Games Programming (BSC) at Anglia Ruskin University! This is a showcase of the projects I have done at University but also at College and in my free time! Some of these are playable games within the browser and some are only downloadable unfortunatley.

{% include base_path %}


{% for post in site.portfolio limit:3 %}
  {% include archive-single.html %}
{% endfor %}