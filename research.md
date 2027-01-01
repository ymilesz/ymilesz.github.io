---
permalink: /research/
title: Research
---

Research in our lab broadly focuses on the diversity and evolution of parasitic wasps and how they interact with their hosts. These organisms, though often tiny, are estimated to make up around 20% of terrestrial animal species and play important roles in many ecosystems, including the natural control of insect pests. Yet the evolutionary forces that drove their explosive diversification remain poorly understood. We combine phylogenomics, genome sequencing, population genetics, morphology and evolutionary ecology to address foundational questions about the origins and maintenance of Hymenoptera biodiversity, often with implications for conservation and biological control. Our work is strongly specimen-based, drawing on world-renowned natural history collections, local collections, and community science observations such as those on iNaturalist.

![Collaboration Map](/assets/img/research/Collaboration.png)
Past (blue) and current (gold) collaboration map

**Our projects address (and generally integrate across) three overarching questions:**<br>
***What drives the diversification of parasitic wasps and their relatives?*** Parasitoid and gall-inducing wasps are among the most species-rich animal groups, yet much of their diversity is undescribed or hidden within cryptic species complexes. We reconstruct their evolutionary histories using Ultraconserved Elements and other genomic data, from family-level studies of Eurytomidae and Platygastridae to species-level studies of oak gall wasps and their parasitoids. We ask how often speciation is associated with shifts in host plant, host organ or habitat, and how lineages move into and out of plant feeding. Along the way we describe new species and build the classifications, keys and species hypotheses that make this diversity usable for others.<br>
***How do tritrophic interactions between plants, herbivores and natural enemies evolve?*** Galls are tiny ecosystems: a plant, a gall inducer, and a community of parasitoids and inquilines that depend on it. We use oak and rose gall communities as models to ask how these associations are gained, lost and tracked over evolutionary time, and whether natural enemies follow the phylogeny of their hosts, the host plant, or the gall itself. We combine phylogenies with interaction network data, and we study the behavioral and genetic mechanisms of host tracking and local adaptation in plant-feeding wasps. This work helps us predict how these communities respond to environmental change, invasive species and the introduction of biocontrol agents.<br>
***What is the genomic basis of herbivory and gall induction?*** Plant feeding and gall induction have evolved repeatedly in wasps that were ancestrally predators or parasites of other insects. We generate chromosome-level genomes of gall-inducing wasps and use comparative genomics to ask what genes and genomic features underlie these transitions. Recent examples include horizontal gene transfers from bacteria that facilitated herbivory in cynipoid wasps, and repeat-driven genome expansion in a blueberry stem gall wasp. Our goal is to connect genome evolution to ecological innovation, and to build the genomic resources needed to understand and manage wasps that are important as pests, biocontrol agents and model systems.<br>

## Projects and areas of ongoing research
{% comment %}
This list builds itself from the .md files in the research/ folder, using each file's title.
Files with "order: 1", "order: 2", ... in their front matter come first; the rest follow alphabetically.
{% endcomment %}
{%- assign projects = site.pages | where_exp: "p", "p.path contains 'research/'" -%}
{%- assign ordered = projects | where_exp: "p", "p.order" | sort: "order" -%}
{%- assign unordered = projects | where_exp: "p", "p.order == nil" | sort: "title" -%}
{%- assign projects = ordered | concat: unordered %}
{% for p in projects %}
- [{{ p.title }}]({{ p.url | relative_url }})
{%- endfor %}

