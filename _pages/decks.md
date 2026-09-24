---
layout: archive
title: "Talks & Slide Decks"
permalink: /decks/
author_profile: true
---

{% include base_path %}

Slide decks from talks I have delivered on various occasions. Click a thumbnail to view or download the PDF.

<div class="deck-grid">
{% for deck in site.data.decks %}
<a class="deck-card" href="/deck/{{ deck.file }}" target="_blank" rel="noopener">
  <div class="deck-card__media">
    <img src="/images/decks/{{ deck.image }}" alt="{{ deck.title }}">
  </div>
  <div class="deck-card__body">
    <h3 class="deck-card__title">{{ deck.title }}</h3>
    {% if deck.subtitle %}<p class="deck-card__subtitle">{{ deck.subtitle }}</p>{% endif %}
    <p class="deck-card__meta">
      {% if deck.event %}{{ deck.event }}{% endif %}{% if deck.event and deck.date %} &middot; {% endif %}{% if deck.date %}{{ deck.date | date: "%B %Y" }}{% endif %}
    </p>
  </div>
</a>
{% endfor %}
</div>
