---
title: Contributors
permalink: contributors
page_img: /icons/icon-idea.svg
description: The people who lead and contribute to ELITMa modules.
---

ELITMa is built by the Nodes, for the Nodes. These are the people who lead its modules and contribute to them. To add yourself, see [Crediting contributions](how-to-contribute#crediting-contributions).

## Who to contact

For questions about a module, or to help develop one, contact its lead:

| Module | Contact |
|---|---|
| 1. ELIXIR introduction and governance | [Ana Teresa Freitas](mailto:ana.freitas@tecnico.ulisboa.pt) |
| 2. Node data management strategy | [Mijke Jetten](mailto:mijke.jetten@health-ri.nl) |
| 3. Strategic management | [Juan Arenas](mailto:juan.arenas@elixir-europe.org) |
| 4. Leading teams in ELIXIR | [Celia van Gelder](mailto:celia.vangelder@health-ri.nl) |
| 5. Legal and ethical issues | [Louiza Kalokairinou](mailto:louiza.kalokairinou@elixir-europe.org) |
| 6. Communication | [Xènia Pérez Sitjà](mailto:xenia.perez-sitja@earlham.ac.uk) |
| 7. Financial management | [Juan Arenas](mailto:juan.arenas@elixir-europe.org) |
| 8. Project management | [Juan Arenas](mailto:juan.arenas@elixir-europe.org) |
| 9. Impact | [Luciana Peixoto](mailto:lucianapeixoto@biodata.pt) |
| 10. Carbon footprint | [Luciana Peixoto](mailto:lucianapeixoto@biodata.pt) |

## Module leads

{% include contributor-tiles-all.html role="Lead" %}

{%- assign contributor_count = 0 -%}
{%- for person in site.data.CONTRIBUTORS -%}
  {%- assign person_role = person[1].role | downcase -%}
  {%- if person_role == "contributor" -%}{%- assign contributor_count = contributor_count | plus: 1 -%}{%- endif -%}
{%- endfor -%}
{%- if contributor_count > 0 %}

## Contributors

{% include contributor-tiles-all.html role="Contributor" %}
{%- endif %}
