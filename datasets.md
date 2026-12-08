---
layout: profile
title: Software & data
permalink: /datasets.html
---
<style>
h2:has(.software-mark) { display: flex; align-items: center; gap: 1rem; }
h2 .software-mark { order: -1; flex: none; width: clamp(3rem, 8vw, 5rem); height: clamp(3rem, 8vw, 5rem); object-fit: contain; }
</style>

## TauREx-PCQ and the aerosol grids <img class="software-mark" alt="" src="{{ '/assets/logos/taurex-pcq_logo.jpg' | relative_url }}">

I developed TauREx-PCQ to fit clouds without repeating a Mie calculation for every atmospheric model. The grids tabulate extinction efficiency, scattering efficiency and the scattering asymmetry parameter across particle radius and wavelength. The paper covers seven condensate materials, including silicates, Titan tholins. The collection now also includes water ice, Fe, KCl, Na2S, MgFeSiO4, SiC, and Al2O3. The grids have created significant interest in the community with already >2 000 downloads.

[Download the grids](https://zenodo.org/records/24947225) · [Source code and example parameter file](https://github.com/groningen-exoatmospheres/taurex-PCQ#-usage-example-in-a-taurex-parameter-file-or-parfile) · [Cite Voyer & Changeat (2026)](https://doi.org/10.1051/0004-6361/202558469) ·[Research context](projects.html#aerosol-retrievals)

### Use the grids

Grid extinction is integrated into TauREx from version 3.4. For a standalone plugin installation:

```sh
pip install taurex-pcq
```

Download the extinction grid for your condensate, then set `mie_species_path` to its local HDF5 path in the linked example. The species, mean particle radius and cloud pressure can be set independently for each cloud.

## TauREx N-point chemistry <img class="software-mark" alt="" src="{{ '/assets/logos/npoint.png' | relative_url }}">
{: #npoint-chemistry}

I developed this TauREx 3 plugin to test how a molecule’s abundance varies with altitude. It retrieves the volume mixing ratio at a set of pressure levels and interpolates between them in log pressure and log abundance. Each molecule can use its own profile, so a retrieval can fit a vertical water gradient while keeping methane vertically uniform.

The [four-node water example](https://github.com/Mael-Voyer/taurex-NPointChemistry#four-node-water-profile) shows how to fit four abundances at fixed pressures. The plugin also supports fitting interior pressure levels and smoothing the interpolated profile.

[Source code and installation instructions](https://github.com/Mael-Voyer/taurex-NPointChemistry#installation)

## TauREx and circumplanetary disks <img class="software-mark" alt="" src="{{ '/assets/logos/taurex-disk_logo.jpg' | relative_url }}">

I contribute to [TauREx](https://github.com/ucl-exoplanets/taurex3) and develop extensions for directly imaged spectra. My TauREx-disk models combine atmospheric emission with a thermal continuum or emission from silicate particles in a circumplanetary disk. 
