---
layout: page
title: Tools
permalink: /tools/
---

These are the Maya tools I've written and use every day. I've had so much help over the years from people sharing their scripts that I've always wanted to do the same. They're free under the MIT licence, so use, share and change them as you like.

The easiest way to get all of them, and keep them up to date, is to clone the [ml_tools repository](https://github.com/morganloomis/ml_tools) and add it to Maya as a module, as its [README](https://github.com/morganloomis/ml_tools#readme) explains. There's also an [animation shelf](https://github.com/morganloomis/ml_tools/tree/master/shelves) that puts the animation tools in one place.

<table class="tool-table">
  <thead><tr><th></th><th>Tool</th><th>What it does</th></tr></thead>
  <tbody>
  {% for t in site.data.tools %}
    <tr>
      <td>{% if t.icon %}<img src="https://raw.githubusercontent.com/morganloomis/ml_tools/master/icons/{{ t.name }}.png" alt="" loading="lazy">{% endif %}</td>
      <td>{% if t.doc %}<a href="{{ '/tool/' | append: t.name | append: '/' | relative_url }}">{{ t.name }}</a>{% else %}<a href="https://github.com/morganloomis/ml_tools/blob/master/scripts/{{ t.name }}.py">{{ t.name }}</a>{% endif %}{% if t.new %} <mark>new</mark>{% endif %}</td>
      <td>{{ t.desc }}</td>
    </tr>
  {% endfor %}
  </tbody>
</table>
