---
layout: page
title: Blog
permalink: /blog/
---

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) <small>({{ post.date | date: "%d %B %Y" }})</small>
{% else %}
My first blog post is coming soon.
{% endfor %}
