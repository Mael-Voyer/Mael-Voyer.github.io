---
layout: profile
title: Research
permalink: /projects.html
---
<style>
.research-links { display:flex; gap:.3rem; overflow-x:auto; border-bottom:1px solid var(--line); }
.research-links a { flex:1 0 auto; padding:.7rem .8rem; text-align:center; text-decoration:none; border-bottom:3px solid transparent; }
.research-links a[aria-selected="true"] { border-color:var(--teal); background:#e8efec; font-weight:600; }
.research-topic img { display:block; width:auto; max-width:100%; max-height:34rem; margin:1.5rem auto; }
.research-topic[hidden] { display:none; }
</style>
<div class="research-links" aria-label="Research topics">
<a id="tab-cold-companion" href="#cold-companion">WD 0806−661 b</a>
<a id="tab-comparative-spectroscopy" href="#comparative-spectroscopy">EXOMIRI</a>
<a id="tab-aerosol-retrievals" href="#aerosol-retrievals">Cloud retrievals</a>
<a id="tab-current-directions" href="#current-directions">Current directions</a>
</div>
<section class="research-topic" id="cold-companion" markdown="1">

## Atmospheric chemistry around a white dwarf

WD 0806−661 b is cold enough for methane and ammonia to leave prominent signatures in its mid-infrared spectrum. I reduced its JWST/MIRI observations and used atmospheric retrievals to measure water, ammonia and methane. This work illustrates how much we can learn about a cold companion from the light it emits. [Read the paper](https://doi.org/10.3847/2041-8213/adbd46).

{% assign topic = site.data.features | where: "id", "cold-companion" | first %}
{% if topic.file %}<a href="{{ topic.file | relative_url }}"><img src="{{ topic.file | relative_url }}" alt="{{ topic.label | escape }}" loading="lazy"></a>{% endif %}

</section>

<section class="research-topic" id="comparative-spectroscopy" markdown="1">

## Comparing directly imaged atmospheres

Within EXOMIRI, I led the analysis of MIRI-LRS spectra for four directly imaged objects spanning roughly 300–2,000 K. Applying the same reduction and retrieval approach lets me trace how molecular absorption and silicate cloud signatures vary across the L, T and Y spectral types. I’m particularly interested in where vertical mixing drives molecular abundances away from chemical equilibrium.

{% assign topic = site.data.features | where: "id", "comparative-spectroscopy" | first %}
{% if topic.file %}<a href="{{ topic.file | relative_url }}"><img src="{{ topic.file | relative_url }}" alt="{{ topic.label | escape }}" loading="lazy"></a>{% endif %}

</section>

<section class="research-topic" id="aerosol-retrievals" markdown="1">

## Bringing clouds into atmospheric retrievals

Cloud particles absorb and scatter light in ways that depend on their size, composition and wavelength. I developed TauREx-PCQ so retrievals can interpolate these optical properties from published grids. In our four-cloud benchmark this reduced runtime by a factor of 17. [Paper](https://doi.org/10.1051/0004-6361/202558469) · [Code](https://github.com/groningen-exoatmospheres/taurex-PCQ) · [Grids](https://zenodo.org/records/18784056).

{% assign topic = site.data.features | where: "id", "aerosol-retrievals" | first %}
{% if topic.file %}<a href="{{ topic.file | relative_url }}"><img src="{{ topic.file | relative_url }}" alt="{{ topic.label | escape }}" loading="lazy"></a>{% endif %}

</section>

<section class="research-topic" id="current-directions" markdown="1">

## Current directions

**From individual transits to populations.** I’m developing a programme to compare about 40 giant planets observed with JWST/NIRSpec G395H. A common reduction and retrieval framework will let me test which relationships between atmospheric enrichment, planetary mass and irradiation survive changes in modelling assumptions. Simulated Ariel observations will test how reliably a future survey can recover those relationships.

**Atmospheres and circumplanetary disks.** Young planetary-mass objects can emit infrared light from both their atmosphere and surrounding dust. I’m developing models that fit these contributions together to investigate which spectral features originate in the atmosphere and which could arise in a disk.

{% assign outlook = site.static_files | where: "path", "/assets/figures/current-directions.png" | first %}
{% if outlook %}<img src="{{ outlook.path | relative_url }}" alt="Current research directions" loading="lazy">{% endif %}

</section>

<script>
(() => {
  const bar = document.querySelector('.research-links');
  const tabs = Array.from(bar.querySelectorAll('a'));
  const panels = tabs.map(tab => document.getElementById(tab.hash.slice(1)));
  function select(index) {
    tabs.forEach((tab, i) => {
      tab.setAttribute('aria-selected', String(i === index));
      tab.tabIndex = i === index ? 0 : -1;
      panels[i].hidden = i !== index;
    });
  }
  function fromHash() {
    select(Math.max(0, tabs.findIndex(tab => tab.hash === location.hash)));
  }
  bar.setAttribute('role', 'tablist');
  tabs.forEach((tab, i) => {
    tab.setAttribute('role', 'tab');
    tab.setAttribute('aria-controls', panels[i].id);
    panels[i].setAttribute('role', 'tabpanel');
    panels[i].setAttribute('aria-labelledby', tab.id);
    panels[i].tabIndex = 0;
    tab.addEventListener('click', event => {
      if (event.ctrlKey || event.metaKey || event.shiftKey || event.altKey) return;
      event.preventDefault();
      if (location.hash !== tab.hash) history.pushState(null, '', tab.hash);
      select(i);
    });
    tab.addEventListener('keydown', event => {
      const next = {ArrowRight:(i+1)%tabs.length, ArrowLeft:(i+tabs.length-1)%tabs.length,
                    Home:0, End:tabs.length-1}[event.key];
      if (next === undefined) return;
      event.preventDefault();
      tabs[next].focus();
      tabs[next].click();
    });
  });
  window.addEventListener('popstate', fromHash);
  window.addEventListener('hashchange', fromHash);
  fromHash();
})();
</script>
