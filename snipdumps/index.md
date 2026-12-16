---
layout: default
title: Snipdumps
---

<!-- Listing template: raw HTML and the page h1 are intentional -->
<!-- markdownlint-disable MD025 MD033 -->

# Snipdumps

Short braindumps and code snippets by Thomas Geens.

<div class="content-grid">
  {% assign sorted_snipdumps = site.snipdumps | sort: "date" | reverse %}
  {% for snipdump in sorted_snipdumps %}
    <div class="card">
      <h3><a href="{{ snipdump.url | relative_url }}">{{ snipdump.title }}</a></h3>
      <p class="post-date">{{ snipdump.date | date: "%B %d, %Y" }}</p>
      <div class="card-labels">
      {% if snipdump.tags %}
        <span class="tags">
          {% for tag in snipdump.tags %}
            <span class="tag">{{ tag }}</span>
          {% endfor %}
        </span>
      {% endif %}
      {% if snipdump.categories %}
        <span class="categories">
          {% for category in snipdump.categories %}
            <span class="category">{{ category }}</span>
          {% endfor %}
        </span>
      {% endif %}
      </div>
    </div>
  {% endfor %}
</div>
