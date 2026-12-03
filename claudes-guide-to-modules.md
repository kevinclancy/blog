---
layout: page
title: "Claude's Guide to Modules"
permalink: /claudes-guide-to-modules/
is_series: true
published: false
---

[← Back](/)

# Claude's Guide to Modules

A guide to OCaml's module system, written by Claude for programmers who know basic OCaml.

<ul class="post-list">
{% assign guide_posts = site.categories.claudes-guide-to-modules | reverse %}
{% for post in guide_posts %}
  <li>
    <span class="post-meta">{{ post.date | date: "%b %-d, %Y" }}</span>
    <h3>
      <a class="post-link" href="{{ post.url | relative_url }}">
        {{ post.title | escape }}
      </a>
    </h3>
  </li>
{% endfor %}
</ul>
