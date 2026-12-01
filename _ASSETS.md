# Adding your figures and CV

Paths are relative to this folder. On the next Jekyll build each image replaces its labelled placeholder automatically. The CV download appears on the homepage and the CV page when the PDF is present.

| File to add | Content |
| --- | --- |
| assets/figures/storm-planet.png | Wide thesis cover artwork, with the planet and ring composed together. |
| assets/figures/wd0806-spectrum.jpeg | Published WD 0806−661 b spectrum with labelled molecular bands. |
| assets/figures/exomiri-spectra.png | Four spectra on a common wavelength axis, ordered by temperature. |
| assets/figures/pcq-benchmark.png | PCQ versus direct Mie runtime comparison. |
| assets/figures/tutorial-spectrum.png | Spectrum produced by the introductory notebooks. |
| assets/Mael_Voyer_CV.pdf | Public academic CV. The link shows the PDF file modification month at build time. |

Edit _data/features.yml for card captions and alt text, and _data/selected_papers.yml for publications. Hero and tutorial alt text are in index.md and teaching.md. In production use the normal GitHub Pages Jekyll build. Opening Markdown directly does not render Liquid.
