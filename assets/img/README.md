# Image sources

## Homepage portrait

`portrait-3mt.webp` is an optimized copy of the published photograph of Juan Pablo Carvajal presenting at 3MT UC 2026. The user selected the on-stage crop on 2026-09-06. No retouching or generated details were applied; the square crop is set in the webpage CSS.

- Publication: https://astro.uc.cl/noticias/juan-pablo-carvajal-obtiene-primer-lugar-en-concurso-tesis-en-tres-minutos-uc-con-investigacion-sobre-galaxias-enanas/
- Original image: https://astro.uc.cl/wp-content/uploads/2026/08/4O0A6468-2048x1112-1.jpg
- Photography: César Dellepiane / UC; event photography credit appears in https://www.uc.cl/noticias/con-investigacion-sobre-galaxias-enanas-alumno-de-doctorado-en-astrofisica-gana-concurso-3mt/
- Original dimensions: 2048 × 1112; optimized WebP: 1536 × 834.
- Approved square crop in original coordinates: x=735, y=65, width=800, height=800.

## NGC 1427A cartoon

`ngc1427a_fig10_cartoon_dark.svg` is the approved dark web export. Editable white/dark masters, PNG exports, provenance and the regeneration script are organized in BrainPP under `outputs/ngc1427a/cartoon/` and `scripts/export_ngc1427a_cartoon.py`.

## Dark paper plots

`ngc1427a_fig3_hi_optical_dark.svg` and `ngc1427a_figD1_kinematic_pa_dark.svg` are derived from the BrainPP paper project's `journal/figs_v2/ngc1427a_rgb_meerkatHI_ALL_t06_new.pdf` and `journal/figs_v2/disk_fit_results_visual.pdf`. The user designated these BrainPP PDFs as authoritative on 2026-09-06; the H I PDF has six contour levels rather than the previous webpage PNG's five.

White page/axes backgrounds become black, and black axes, ticks and necessary text become white. Existing white annotations, black annotation boxes, colored curves, colormaps and raster data are preserved. PDF embedded image and soft-mask streams are byte-identical to the sources. Embedded SVG images are losslessly re-encoded only when smaller, with decoded RGBA equality verified.

The source PDFs are untouched. Derived PDFs, PNGs, SVGs and verification are in BrainPP `outputs/ngc1427a/dark-plots/`. Regenerate with `python3 scripts/export_ngc1427a_dark_plots.py` in BrainPP.
