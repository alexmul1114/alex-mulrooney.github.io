---
layout: about
title: about
permalink: /
subtitle: 

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <div style="font-family: var(--bs-body-font-family, Roboto, sans-serif); line-height: 2">
    <div>Newark, DE</div>
    <div><a href="mailto:alexmul@udel.edu" style="color: inherit"><i class="fa-solid fa-envelope fa-fw"></i> Email</a></div>
    <div><a href="https://scholar.google.com/citations?user=e7nBKM4AAAAJ&amp;hl=en" style="color: inherit"><i class="fa-solid fa-graduation-cap fa-fw"></i> Google Scholar</a></div>
    <div><a href="https://github.com/alexmul1114" style="color: inherit"><i class="fa-brands fa-github fa-fw"></i> GitHub</a></div>
    </div>

selected_papers: false # includes a list of papers marked as "selected={true}"
social: false # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: false # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: false # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

Hello! I am currently a second year PhD student at the University of Delaware in the Department of Electrical and Computer Engineering, advised by David Hong. I am fortunate to be supported by an NSF Graduate Research Fellowship. My research interests include tensor decompositions, deep learning, and optimization.

<style>
  /* keep bio and papers in their own column beside the photo */
  .profile + .clearfix { display: flow-root; }
  /* narrower photo column, except on phones */
  @media (min-width: 576px) {
    .profile.float-right { width: 22%; min-width: 180px; margin-left: 2rem; }
  }
  /* on phones, stack a smaller photo and the links above the bio */
  @media (max-width: 575.98px) {
    .profile.float-right { float: none; max-width: 220px; margin-left: 0; margin-bottom: 1.5rem; }
  }
</style>

## Publications

<div class="publications">

{% bibliography --file papers.bib %}

</div>

## Preprints

<div class="publications">

{% bibliography --file preprints.bib %}

</div>
