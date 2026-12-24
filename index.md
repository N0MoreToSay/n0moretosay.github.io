---
layout: home
image: /assets/forest.jpg
entries_layout: grid
posts_limit: 10
---
{% if site.posts.size == 0 %}
还没有公开的文章。
{% elsif site.posts.size > 10 %}
[全部文章 →]({{ '/archive/' | relative_url }})
{% endif %}
