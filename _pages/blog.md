---
layout: page
title: blog
permalink: /blog/
nav: true
nav_order: 4
description: Occasional notes on research, reading, and life.
---

<style>
  .yi-blog { margin: 2rem 0; }
  .yi-blog-entry { display: grid; grid-template-columns: 8rem minmax(0, 1fr); gap: 1rem; padding: 1.35rem 0; border-top: 1px solid var(--global-divider-color); }
  .yi-blog-entry time { padding-top: .25rem; font-variant-numeric: tabular-nums; color: var(--global-text-color-light); font-size: .92rem; }
  .yi-blog-entry h2 { margin: 0; font-size: 1.4rem; line-height: 1.35; overflow-wrap: anywhere; }
  .yi-blog-entry p { margin: .5rem 0 0; line-height: 1.65; overflow-wrap: anywhere; }
  .yi-blog-feed { margin-top: 1.25rem; font-size: .95rem; }
  .yi-blog-empty { border-top: 1px solid var(--global-divider-color); padding-top: 1.5rem; }
  @media (max-width: 576px) {
    .yi-blog-entry { grid-template-columns: minmax(0, 1fr); gap: .35rem; }
    .yi-blog-entry time { padding: 0; }
  }
</style>

<div class="yi-blog" markdown="0">
  {% assign entries = site.posts | sort: 'date' | reverse %}
  {% for entry in entries %}
    <div class="yi-blog-entry">
      <time datetime="{{ entry.date | date_to_xmlschema }}">{{ entry.date | date: "%b %-d, %Y" }}</time>
      <div>
        <h2><a href="{{ entry.url | relative_url }}">{{ entry.title | escape }}</a></h2>
        {% assign summary = entry.description | default: entry.excerpt | strip_html | strip_newlines | strip %}
        {% if summary != empty %}<p>{{ summary | truncate: 185 | escape_once }}</p>{% endif %}
      </div>
    </div>
  {% else %}
    <p class="yi-blog-empty">No posts yet.</p>
  {% endfor %}
  <p class="yi-blog-feed"><a href="{{ '/feed.xml' | relative_url }}" type="application/atom+xml"><i class="fa-solid fa-rss" aria-hidden="true"></i> Subscribe via RSS</a></p>
</div>
