---
layout: about
title: about
permalink: /
subtitle: PhD Student at <a href='https://www.tum.de' target='_blank'>TU Munich</a>

profile:
  align: right
  image: 863a9578-6ef9-4fa3-bee0-6203a62e9691.jpg
  image_circular: true # crops the image to make it circular
  more_info: >
    <p>PhD Student @ TUM</p>
    <p>EML &amp; CVAI Labs</p>
    <p>📧 niklas.schweiger@tum.de</p>

selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
---

Hi! I am a PhD student at the [Technical University of Munich (TUM)](https://www.tum.de), jointly supervised by [Prof. Zeynep Akata](https://www.eml-munich.de/people/zeynep-akata) and [Prof. Daniel Cremers](https://cvg.cit.tum.de/members/cremers). My research focuses on **diffusion and flow models**, particularly how to steer and align them toward desired criteria. Application-wise, I am interested in **computer vision** as well as scientific domains such as **molecule and protein design**.

Previously, I completed my Master's in **Robotics, Cognition, Intelligence** and my Bachelor's in **Electrical Engineering and Information Technology** at TUM. Before my Master's, I interned at **Siemens AG**, where I applied ML to 3D part retrieval in industrial manufacturing, and during my Master's I spent an exchange semester at [Chalmers University of Technology](https://www.chalmers.se) in Gothenburg, Sweden.

## Projects

<div class="projects">
  <div class="row row-cols-1">
    {% assign sorted_projects = site.projects | sort: "importance" %}
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
  </div>
</div>
