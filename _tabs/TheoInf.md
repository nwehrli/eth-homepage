---
title: Theoretical Computer Science - Autumn 2024
icon: fa-solid fa-layer-group
categories: [Courses, TheoInf]
tags: [TheoInf]
author: 1
pin: true
order: 2
---

## General Information

Tuesday 14:15 - 16:00 at ~~LFW B2~~ CAB G59

> Here you can find last year's version of the [summary]({{ '/assets/documents/summaries/Beweisideen101.pdf' | relative_url }}). 
Small update for midterm, not significant.
{: .prompt-info}

If you spot any mistakes, I'm always grateful for a small message pointing it out or/and giving suggestions.

## Slides

{% assign course = site.data.courses.theo_inf %}

> Here you can find [slides]({{ '/assets/documents/summaries/extra_lessonhs26.pdf' | relative_url }}) to my substitution lesson in HS26. 
{: .prompt-info}

<table>
  <thead>
    <tr>
      <th>Week</th>
      <th>Keywords</th>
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
        <td>{{ week.keywords }}</td>
        <td><a href="{{ week_url }}">{{ week.file_label }}</a></td>
      </tr>
    {% endfor %}
  </tbody>
</table>
