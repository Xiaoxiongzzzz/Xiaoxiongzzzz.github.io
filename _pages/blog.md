---
layout: archive
title: "Writing"
intro: "Notes on robot learning, world models, and things I'm figuring out along the way."
permalink: /blog/
redirect_from:
  - /writing/
description: "Xiaoxiong Zhang's writing — notes on robot learning, world models, and large-scale pre-training."
---

{% if site.posts.size == 0 %}
<p class="ed-page-intro">No notes yet &mdash; check back soon.</p>
{% else %}
<div class="ed-writing-list">
  {% for post in site.posts %}
  <article class="ed-writing-item">
    <time class="ed-writing-item__date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %-d, %Y" }}</time>
    <div>
      <h2 class="ed-writing-item__title">
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      </h2>
      {% if post.excerpt %}
      <p class="ed-writing-item__excerpt">{{ post.excerpt | markdownify | strip_html | strip_newlines | truncate: 220 }}</p>
      {% endif %}
      {% if post.tags and post.tags.size > 0 %}
      <div class="ed-writing-item__tags">{{ post.tags | join: " · " }}</div>
      {% endif %}
    </div>
  </article>
  {% endfor %}
</div>
{% endif %}
