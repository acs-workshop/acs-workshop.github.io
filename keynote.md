---
layout: default
title: Keynote
edition: '2027'
permalink: /keynote/
---

{% assign speakers = site.data.keynotes[page.edition] %}
{% if speakers and speakers.size > 0 %}
{% include keynote-speakers.html %}
{% else %}
Keynote speakers will be announced soon.
{% endif %}
