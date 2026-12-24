---
title: Theses
# nav:
#   order: 30
#   tooltip: Theses by lab members
---

<style>
table.theses { width: 100%; table-layout: fixed; }
table.theses th, table.theses td { text-align: left; vertical-align: top; line-height: 1.6; padding: 10px 14px; }
table.theses th:nth-child(1), table.theses td:nth-child(1) { width: 4.5em; text-align: center; }
table.theses th:nth-child(2), table.theses td:nth-child(2) { width: 11em; }
table.theses th:nth-child(4), table.theses td:nth-child(4) { width: 4.5em; text-align: center; }
table.theses .ja { color: #555; font-size: 0.95em; }
</style>

# {% include icon.html icon="fa-solid fa-graduation-cap" %}Theses

{% assign this_year = site.time | date: "%Y" | plus: 0 %}
{% assign degrees = "phd,master,bachelor" | split: "," %}
{% assign labels = "Doctoral theses -- 博士論文,Master's theses -- 修士論文,Bachelor's theses -- 卒業論文" | split: "," %}

{% for d in degrees %}
## {{ labels[forloop.index0] }}

<table class="theses">
  <thead>
    <tr><th>Year</th><th>Name</th><th>Title</th><th>PDF</th></tr>
  </thead>
  <tbody>
  {%- for y in (2017..this_year) reversed -%}
    {%- for m in site.members -%}
      {%- for t in m.theses -%}
        {%- if t.degree == d and t.year == y %}
    <tr>
      <td>{{ t.year }}</td>
      <td>{{ m.name }}{% if m.name_j %}<br><span class="ja">{{ m.name_j }}</span>{% endif %}</td>
      <td>{{ t.title }}{% if t.title_j %}<br><span class="ja">{{ t.title_j }}</span>{% endif %}</td>
      <td>{% if t.link %}<a href="{{ t.link }}" target="_blank" rel="noopener noreferrer">PDF</a>{% endif %}</td>
    </tr>
        {%- endif -%}
      {%- endfor -%}
    {%- endfor -%}
    {%- for t in site.data.theses -%}
      {%- if t.degree == d and t.year == y %}
    <tr>
      <td>{{ t.year }}</td>
      <td>{{ t.name }}{% if t.name_j %}<br><span class="ja">{{ t.name_j }}</span>{% endif %}</td>
      <td>{{ t.title }}{% if t.title_j %}<br><span class="ja">{{ t.title_j }}</span>{% endif %}</td>
      <td>{% if t.link %}<a href="{{ t.link }}" target="_blank" rel="noopener noreferrer">PDF</a>{% endif %}</td>
    </tr>
      {%- endif -%}
    {%- endfor -%}
  {%- endfor %}
  </tbody>
</table>
{% endfor %}