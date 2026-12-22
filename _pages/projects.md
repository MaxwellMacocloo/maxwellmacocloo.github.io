---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true
---

<style>
.proj-group { display: flex; gap: 2rem; margin-bottom: 1.5rem; }
.proj-cat { flex: 0 0 160px; font-size: 0.8em; text-transform: uppercase; letter-spacing: 0.05em; opacity: 0.75; padding-top: 0.3em; }
.proj-items { flex: 1; }
.proj-item { margin-bottom: 1.6rem; }
.proj-title { font-size: 1.15em; font-weight: 700; text-decoration: none; }
.proj-desc { margin: 0.3em 0 0.8em 0; opacity: 0.85; }
.proj-btn { display: inline-block; padding: 0.25em 0.8em; margin-right: 0.5em; border: 1px solid currentColor; border-radius: 4px; font-size: 0.85em; text-decoration: none !important; }
.proj-btn:hover { opacity: 0.7; }
@media (max-width: 600px) { .proj-group { flex-direction: column; gap: 0.5rem; } }
</style>

{% assign sorted = site.projects | sort: "order" %}
{% assign groups = sorted | group_by: "category" %}
{% for group in groups %}
<div class="proj-group">
<div class="proj-cat">{{ group.name }}</div>
<div class="proj-items">
{% for p in group.items %}
<div class="proj-item">
<a class="proj-title" href="{{ p.demo | default: p.code | default: p.paper }}">{{ p.title }}</a>
<p class="proj-desc">{{ p.excerpt }}</p>
{% if p.code %}<a class="proj-btn" href="{{ p.code }}">Code</a>{% endif %}
{% if p.demo %}<a class="proj-btn" href="{{ p.demo }}">Demo</a>{% endif %}
{% if p.paper %}<a class="proj-btn" href="{{ p.paper }}">Paper</a>{% endif %}
{% if p.report %}<a class="proj-btn" href="{{ p.report }}">Report</a>{% endif %}
</div>
{% endfor %}
</div>
</div>
{% endfor %}
