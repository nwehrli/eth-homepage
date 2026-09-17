---
title: Algorithms & Datastructures - Autumn 2022
icon: fa-solid fa-code-compare
categories: [Courses, AnD]
order: 4
---

## Slides

{% assign course = site.data.courses.and %}

<table>
  <thead>
    <tr>
      <th>Week</th>
      <th>File</th>
    </tr>
  </thead>
  <tbody>
    {% for week in course.weeks %}
      {% assign week_url = week.url %}
      {% unless week_url contains '://' %}
        {% assign week_url = week_url | relative_url %}
      {% endunless %}
      <tr>
        <td>{{ week.week }}</td>
        <td><a href="{{ week_url }}">{{ week.file_label }}</a></td>
      </tr>
    {% endfor %}
  </tbody>
</table>

## Additional Materials

[Graphterminology Cheatsheet (Julian)]({{ '/assets/documents/AnD/and-graph-terminology.pdf' | relative_url }})

[Graphical Simulation of Algorithms](https://www.cs.usfca.edu/~galles/visualization/Algorithms.html)

[Graphical Simulation of AVL-Trees](https://www.cs.usfca.edu/~galles/visualization/AVLtree.html)
