---
layout: single
title: "MEEP and FDTD Series"
permalink: /meep-fdtd/
author_profile: false
series: meep-fdtd
excerpt: "A structured tutorial series for learning MEEP and finite-difference time-domain simulation from the fundamentals to one-, two-, and three-dimensional simulations."
toc: true
toc_sticky: true
classes: wide
---

This series is a structured learning resource for understanding MEEP (MIT Electromagnetic Equation Propagation).


## 1. Introduction



{% assign introduction_posts = site.posts | where: "series", page.series | where: "series_section", "introduction" | sort: "series_order" %}

{% if introduction_posts.size > 0 %}
<ol class="series-post-list">
  {% for post in introduction_posts %}
    <li>
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %d, %Y" }}</time>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ol>
{% endif %}


## 2. MEEP in One Dimension

{% assign one_dimensional_posts = site.posts | where: "series", page.series | where: "series_section", "one-dimension" | sort: "series_order" %}

{% if one_dimensional_posts.size > 0 %}
<ol class="series-post-list">
  {% for post in one_dimensional_posts %}
    <li>
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %d, %Y" }}</time>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ol>
{% else %}
*Posts for one-dimensional MEEP simulations will be added here as they are published.*
{% endif %}

## 3. MEEP in Two Dimensions

{% assign two_dimensional_posts = site.posts | where: "series", page.series | where: "series_section", "two-dimension" | sort: "series_order" %}

{% if two_dimensional_posts.size > 0 %}
<ol class="series-post-list">
  {% for post in two_dimensional_posts %}
    <li>
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %d, %Y" }}</time>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ol>
{% else %}
*This section is under development. Posts for two-dimensional MEEP simulations will be added here as they are published.*
{% endif %}

## 4. MEEP in Three Dimensions

{% assign three_dimensional_posts = site.posts | where: "series", page.series | where: "series_section", "three-dimension" | sort: "series_order" %}

{% if three_dimensional_posts.size > 0 %}
<ol class="series-post-list">
  {% for post in three_dimensional_posts %}
    <li>
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %d, %Y" }}</time>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ol>
{% else %}
*This section is planned for the future. Posts for three-dimensional MEEP simulations will be added here as they are published.*
{% endif %}