# DAC1-corticostriatal-connectivity
Code for corticostriatal tractography analysis in HCP 7T diffusion-weighted MRI. Builds on an earlier MGH 760 µm / DSI Studio analysis ([bioRxiv preprint](https://doi.org/10.1101/2022.08.04.502679)); this repo is the full mrtrix3 pipeline on 100 HCP 7T participants.

**Primary analysis excludes streamlines that pass through the globus pallidus** (`tckgen -exclude`), to support the claim that measured streamlines are direct corticostriatal projections rather than pallidal-relay pathways — see `docs/methods_connectome_normalisation.md`. N = 97 of 100 (3 participants lack the HCP 3T structural data needed to warp the exclusion mask; not a data-quality exclusion).

Superseded notebooks, scripts, and their outputs (earlier atlas version, earlier network scope, a no-exclusion comparison baseline) are kept in `archive/` rather than deleted.

## Code structure
1. Tractography
  - `mrtrix3_msmt.sh` — `dwi2response`, `dwi2fod`
  - `mrtrix3_tckgen_sift2.sh` — `tckgen`, `tcksift2 -out_mu` (SIFT2 proportionality coefficient µ, for cross-subject connectome scaling), `tckedit` (visualization-friendly reduced streamline file)
  - `sift2_mu.sh` – re-runs only `tcksift2 -out_mu` on existing streamlines, without re-running `tckgen`
  - `loop_mrtrix3.sh` – runs a per-subject script over all HCP subjects, `max_jobs` at a time (`xargs -P`)
2. Atlas generation
  - `atlas_construction.ipynb` – builds the mrtrix3-compatible atlas (8 striatal subdivisions from Tian S2 + 62 cortical ROIs = 70 total, `..._cort-aud-vis-prefrontal-v2`). `ATLAS_VERSION = 'v1'` builds the earlier 54-region atlas instead.
  - `applytransforms_MNI2009cAsym-to-MNINLin6Asym.sh` — MNI2009cAsym → MNI152NLin6Asym via ANTs (`ATLAS_BASE` selects the atlas version)
  - `applywarp_atlas_moving-mni_ref-subject.sh` — MNI152NLin6Asym → subject T1w space via FSL `applywarp` (`ATLAS_BASE` / `ATLAS_DESC` select the atlas version)
    - `loop_applywarp_atlas.sh` – loops the above over all subjects
  - `applywarp_GPmask_moving-mni_ref-subject.sh` — warps the combined GP exclusion mask (Tian S2 aGP+pGP, both hemispheres) into subject T1w space
3. Connectivity and statistics
  - `run_subject_gpexcl_v2.sh` – **primary pipeline**: `tckgen -exclude`s the warped GP mask, re-tracked against the 70-region v2 atlas; `tcksift2` → `tckedit` → `tck2connectome` → `connectome2tck`, then drops the ~12 GB tractogram. Idempotent. Run as `zsh loop_mrtrix3.sh run_subject_gpexcl_v2.sh 4`.
  - `run_v2_pipeline.sh` – unattended driver: v2 atlas → MNI152NLin6Asym → subject space → `run_subject_gpexcl_v2.sh` over all subjects. Run `atlas_construction.ipynb` (`ATLAS_VERSION = 'v2'`) first, then `nohup caffeinate -i zsh run_v2_pipeline.sh 8 > v2_pipeline.out 2>&1 & disown`.
  - `run_subject.sh` – no-exclusion baseline pipeline, kept for the comparison described in `docs/methods_connectome_normalisation.md`. Run as `zsh loop_mrtrix3.sh run_subject.sh 8`.
  - `msmt_connectome.sh` – standalone `tck2connectome` + `connectome2tck`; output is SIFT2-weighted edge sums **without** `-scale_invnodevol`.
    - `loop_connectome.sh` – loops the above over all subjects
  - `combine_tcks.sh` – merges per-edge striatum–cortex `.tck` files into per-striatal-ROI bundles for visualization
  - `gp_exclusion_edge_scan.py` – one-time validation (on the v1-atlas baseline connectomes) of how many streamlines `-exclude` removes per edge; writes `stats_exports/gp_exclusion_edge_scan.tsv` and `gp_exclusion_edge_summary.tsv`
  - `connectivity_statistics_gpexcl_visual-v2.ipynb` – **primary analysis notebook**: normalisation, per-network statistics, the network comparison, auditory/visual hierarchy analyses, and a log-transform sensitivity analysis, across four cortical networks (auditory, visual, prefrontal, motor). Outputs go to `stats_exports/gpexcl_visual-v2/` and `figures/gpexcl_visual-v2/`.
  - `stats_fmt.py` – APA-style formatting helpers; `export_anova` / `export_posthoc` write tidy TSVs from statsmodels or pingouin results; `export_cell_means` records per-cell means/medians

## Connectivity normalisation

The connectome CSVs hold raw SIFT2-weighted streamline sums. Each striatal–cortical edge (striatum *i*, cortex *j*) for subject *s* is normalised to

    C = µ_s · Σ(SIFT2 weights for the pair) / V_striatum(s, i)

- **µ_s** — the SIFT2 proportionality coefficient, making weights comparable across subjects.
- **V_striatum** — the striatal node's volume (mm³) in that subject's own parcellation, i.e. connectivity as a density per unit striatal tissue. The cortical node is left unnormalised.

`-scale_invnodevol` is **not** used: it scales an edge by `2/(Vᵢ+Vⱼ)`, entangling both node volumes rather than normalising by one. See `docs/methods_connectome_normalisation.md` for the manuscript-ready description.

## Statistics

- **Omnibus** repeated-measures ANOVAs on the (untransformed) connectivity values: `statsmodels` `AnovaRM` for 3–4 within-factor designs; `pingouin` `rm_anova` (Greenhouse–Geisser + partial η²) for 2-factor designs.
- **Pairwise post-hoc** comparisons use the **Wilcoxon signed-rank test** (`pg.pairwise_tests(parametric=False)`, Benjamini–Hochberg FDR), since connectivity values are strongly right-skewed with a spike at zero.
- Outputs: `stats_exports/gpexcl_visual-v2/` and `figures/gpexcl_visual-v2/`.
