---
permalink: /
title: "Nicolas Larue"
description: "Nicolas Larue is a machine learning researcher working on deepfake detection, model evaluation and continual learning."
author_profile: true
redirect_from:
  - /about/
  - /about.html
featured_publications:
  - /publication/2023-10-02-seeable
  - /publication/2026-ctrue
  - /publication/2026-rcr
---

I am a machine learning researcher in Paris. I study how vision models handle new types of deepfakes and how classifiers learn new classes without forgetting old ones.

I defended my joint PhD in October 2026 at CY Cergy Paris Université and the University of Ljubljana. Open to relocation.

<ul class="research-links" aria-label="Profile links">
  <li><a href="{{ '/cv/' | relative_url }}">CV</a></li>
  <li><a href="{{ site.author.googlescholar }}">Google Scholar</a></li>
  <li><a href="https://github.com/{{ site.author.github }}">GitHub</a></li>
  <li><a href="mailto:{{ site.author.email }}">Email</a></li>
</ul>

<section class="research-highlights" aria-labelledby="selected-research">
  <h2 id="selected-research">Selected Research</h2>
  {% for path in page.featured_publications %}
    {% assign paper = site.publications | where: "url", path | first %}
    {% if paper %}
      <article class="research-highlight">
        <h3><a href="{{ paper.url | relative_url }}">{{ paper.short_title | escape }}</a></h3>
        <span class="research-highlight__venue">{{ paper.venue | escape }}{% assign year = paper.date | date: '%Y' %}{% unless paper.venue contains year %} {{ year }}{% endunless %}</span>
        <p>{{ paper.highlight | escape }}</p>
        <ul class="research-links" aria-label="{{ paper.short_title | escape }} resources">
          <li><a href="{{ paper.paperurl }}">Paper<span class="sr-only">: {{ paper.short_title | escape }}</span></a></li>
          {% if paper.codeurl %}<li><a href="{{ paper.codeurl }}">Code<span class="sr-only">: {{ paper.short_title | escape }}</span></a></li>{% endif %}
        </ul>
      </article>
    {% endif %}
  {% endfor %}
  <p class="research-highlights__all"><a href="{{ '/publications/' | relative_url }}">All publications</a></p>
</section>

## Where deepfake datasets overlap

[Deepfake dataset provenance]({{ '/posts/2022/10/deepfakes-datasets/' | relative_url }}): I traced 1,540 altered variants in a DeeperForensics subset to 140 original source clips.
