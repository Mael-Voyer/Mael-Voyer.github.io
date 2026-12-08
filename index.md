---
layout: profile
title: Maël Voyer's Academic Website
home: true
---
<section class="hero"><div><h1>Maël Voyer</h1><p class="role">Postdoctoral researcher in astrophysics · CNRS & CEA Saclay</p><p>I use the James Webb Space Telescope to study the atmospheres of giant exoplanets and brown dwarfs. I focus on questions concerning the physics of atmospheres from understanding the mechanisms governing their structures to the identifying the properties inherited from their formations. Employing data-driven methodologies, I develop techniques to step back from individual target interpretation to population-level studies.  What</p><p>I follow the observations from detector images to atmospheric interpretation and develop open-source tools for <a href="https://www.taurex.space/"> TauREx</a> and the JWST pipeline. I’m now extending my work on directly imaged companions to comparisons across the populations of transiting planets.</p><div class="actions"><a href="projects.html">Explore my research</a>{% include cv-download.html %}<a href="publications.html">Publications</a></div></div>
<figure class="portrait">
  <img src="{{ '/assets/figures/mael-voyer.jpg' | relative_url }}" alt="Maël Voyer by the sea" width="1578" height="1442">
  <figcaption>Photography by <a href="https://www.instagram.com/marcelin_mathiez/">Marcelin Mathiez</a></figcaption>
</figure>
</section>
<h2>Featured research</h2><div class="cards">
{% for item in site.data.features %}
<article>{% include asset-slot.html file=item.file label=item.label alt=item.alt %}<h3><a href="projects.html#{{ item.id }}">{{ item.title }}</a></h3><p>{{ item.summary }}</p></article>
{% endfor %}</div>
<p><strong>Software release</strong> · My new TauREx plugin retrieves vertical abundance profiles for individual molecules. <a href="datasets.html#npoint-chemistry">Explore N-point chemistry</a>.</p>
<p><strong>Dataset update</strong> · Fe, Na2S, KCl, MgFeSiO4, SiC and Al2O3 optical properties are now available alongside the silicate and tholin grids. <a href="datasets.html">Explore the aerosol grids</a>.</p>
<h2>Selected publications</h2>
{% include papers-list.html limit=2 %}
<a href="publications.html">All selected publications</a>
