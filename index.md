---
layout: default
---
Placeholder: one or two lines about me.

## Posts

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url }}) ({{ post.date | date: "%Y-%m-%d" }})
{% endfor %}
