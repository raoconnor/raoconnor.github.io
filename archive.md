---
layout: page
title: Blog Archive
---

{% for tag in site.tags %}
  <h3>{{ tag[0] }}</h3>
  <ul>
    {% for post in tag[1] %}
      <li><a href="{{ post.url }}">{{ post.date | date: "%B %Y" }} - {{ post.title }}</a></li>
    {% endfor %}
  </ul>
{% endfor %}



---
ES layout
---
{% if page.ref %}
  {% assign other = site.posts | where: "ref", page.ref | where_exp: "p", "p.lang != page.lang" | first %}
  {% if other %}
    <p><a href="{{ other.url | relative_url }}">
      {% if page.lang == 'es' %}Read in English{% else %}Leer en español{% endif %}
    </a></p>
  {% endif %}
{% endif %}

{%- if page.lang == 'es' -%}
  {%- assign date_format = "%d/%m/%Y" -%}
{%- else -%}
  {%- assign date_format = site.minima.date_format | default: "%b %-d, %Y" -%}
{%- endif -%}
