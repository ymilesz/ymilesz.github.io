---

## title: Home

Welcome to the Zhang Systematics Lab at Birkbeck, University of London.

\<div class="columns"> \<div class="box box-dark" markdown="1">

## Lab Mission

We investigate three fundamental questions: *Why are there so many species of small wasps? What genetic and morphological traits define and distinguish them? How do they manipulate their hosts?*

Grounded in systematics and specimen-based natural history, our research spans multiple levels of biological organization, from species and evolutionary lineages to communities and genomes. We combine scientific inquiry with mentorship and training at every career stage, fostering scientific curiosity, critical thinking, and a lasting appreciation for nature.

\</div> \<div class="box box-light" markdown="1">

## Lab Vision

We strive to build a research community that brings together diverse disciplines through systematics, while creating opportunities for researchers from different backgrounds to connect, collaborate, and advance their work.

We see systematics as a foundation for understanding, appreciating, and safeguarding biodiversity and the natural world.

We are committed to cultivating an open and supportive environment where everyone share knowledge, exchange ideas, and develop best research practices. Through this collaborative culture, we aim to inspire curiosity, encourage excellence, and enable everyone in the lab to contribute meaningfully to scientific discovery.

\</div> \</div>

## Recent News

\<ul class="post-list">
{% for post in site.posts limit:5 %}
&#x20; \<li>\<a href="{{ post.url | relative_url }}">{{ post.title }}\</a>
&#x20; \<p class="entry-meta">{{ post.date | date: "%B %-d, %Y" }}\</p>\</li>
{% endfor %}
\</ul>

[All news](/news/)
