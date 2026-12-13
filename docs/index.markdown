---
layout: default
title: ''
---
<section class="intro">
<img class="intro-photo" src="/assets/brain_fun.png" alt="Illustration of a brain"/>
<div class="intro-text" markdown="1">

## Hi, I'm Adi.

I'm a neuroscientist interested in how we process sensory information, make decisions, and execute motor actions.

I'm a PhD candidate  with MSSCABBY (Drs. [Matt Smith](https://smithlab.net/){:target="_blank"}, [Steve Chase](https://chaselab.github.io/){:target="_blank"}, [Aaron Batista](https://smile.pitt.edu/){:target="_blank"} & [Byron Yu](https://users.ece.cmu.edu/~byronyu/){:target="_blank"}) at the [University of Pittsburgh](https://www.cnup.pitt.edu/about){:target="_blank"} and the [Center for the Neural Basis of Cognition](https://www.cnbc.cmu.edu/){:target="_blank"}. Before that, I was a research assistant with Dr. Sridharan Devarajan at IISc Bangalore, and studied Engineering Physics at NIT Calicut.

I've benefitted a lot from mentorship and hope to pay it forward. If you think I can help with anything, please [reach out](mailto:adithyanarayan101@gmail.com).

</div>
</section>

{% include links.html %}

<section class="updates">
  <h2 class="section-heading">Updates</h2>
  <ul class="news-list">
    {%- for item in site.data.news -%}
    <li>
      <span class="news-date">{{ item.date }}</span>
      <span class="news-text">{{ item.text | markdownify | remove: '<p>' | remove: '</p>' | strip }}</span>
    </li>
    {%- endfor -%}
  </ul>
</section>
