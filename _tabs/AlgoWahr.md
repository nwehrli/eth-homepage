---
icon: fa-solid fa-dice
order: 3
title: Algorithms & Probability - Spring 2024
categories: Courses AlgoWahr
tags: teaching
---

## General Information

Exercise Session is held on Thursday 16:15-18:00 at LFW E13 (G-13).

You can contact me by [mail](mailto:nwehrl@student.ethz.ch) or on Discord @Nicolas[AnW].

> The current version of the summary can be found [here](https://polybox.ethz.ch/index.php/s/PMBZQkEtFmnxADb).
{: .prompt-info }

> Main Polybox folder with all AnW files: [AnW Polybox](https://polybox.ethz.ch/index.php/s/GJgjdBjtNCdbHS6)
{: .prompt-tip }

## Weekly Notes

{% assign course = site.data.courses.algo_wahr %}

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
      <tr>
        <td>{{ week.week }}</td>
        <td>{{ week.keywords }}</td>
        <td>{% if week.url %}<a href="{{ week.url }}">{{ week.file_label }}</a>{% else %}-{% endif %}</td>
      </tr>
    {% endfor %}
  </tbody>
</table>

## Additional Material

> See Julian's [terminology sheet]({{ '/assets/documents/AnD/and-graph-terminology.pdf' | relative_url }}) for a helpful overview of keywords.
{: .prompt-tip }

> See this [compilation](https://create.kahoot.it/details/f0f7b1ce-4515-4614-897e-5fc4efb9c221) of biweekly kahoot questions I prepared with some TA's last year.
{: .prompt-tip }

> See this [final kahoot](https://create.kahoot.it/share/anw-summary/dadaa311-551f-4195-980a-0b131cf5573f) used in the last exercise session. You can find the solutions with explanations [here]({{ '/assets/documents/AlgoWahr/BigKahoot_solutions.pdf' | relative_url }}).
{: .prompt-tip }

> You can find the Java source file of an implementation of the Hamilton DP [here]({{ '/assets/documents/AlgoWahr/hamiltonDP.java' | relative_url }}) (from my TA Oliver). This should be low on your priority list for exam prep. 
{: .prompt-tip }