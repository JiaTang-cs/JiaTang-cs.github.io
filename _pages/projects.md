---
layout: page
title: Projects / 项目
permalink: /projects/
description: Research and technical projects by Jia Tang. 唐嘉的科研与技术项目。
nav: true
nav_order: 3
---

Verified research and technical projects will be published here. Each project will include its motivation, methods, results, and related resources when available.

经核实的科研与技术项目将在此发布。每个项目将根据实际情况介绍研究动机、方法、结果与相关资源。

{% if site.projects.size > 0 %}

<div class="projects">
  <div class="grid">
    {% assign sorted_projects = site.projects | sort: "importance" %}
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
{% endif %}
