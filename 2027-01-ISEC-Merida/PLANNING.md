# Planning notes: ISEC 2027 cito workshop

State of 15 December 2026. The current program is on the workshop page (`index.qmd`), and the 2024 material has since been updated.

Working document for the instructors. Participant information goes into [README.md](README.md).

## Decisions (15 December 2026)

- **Audience:** ISEC participants: method-savvy, know R and GLMs, basic idea of deep learning. No introduction to R or regression; a short recap of how neural networks work.
- **Language:** all material in English.
- **Multi-species regression:** a full block of its own.
- **CNN example:** needs an ecological dataset (options below). The 2024 flower images are not used (not ecological, 277 MB download).
- **Movement ecology:** at most a short side note, not a full block, although the announcement mentions movement ecology examples.
- **Split of blocks between instructors:** later.

## Learning goals

Participants can

1. fit a deep regression model (single species) with `dnn()` and check that it converged,
2. tune and evaluate it honestly (held-out and spatially blocked data) against a GLM,
3. interpret it with xAI methods, with uncertainty,
4. fit several species jointly and interpret species-specific effects,
5. use image-like predictors (environmental patches) with a CNN and judge what it gains over a point-based model.

## Time plan (one day; start and end times not announced, 9:00-17:00 assumed)

| Time | Block | Content | Exercise |
|---|---|---|---|
| 9:00-9:30 | 0. Introduction | SDMs as regression; from GLM/GAM/RF to deep models; short recap of neural networks; what cito does | Setup check |
| 9:30-10:45 | 1. First deep SDM | `dnn()` with formula syntax, architecture, loss and link, convergence (learning rate, epochs, baseline loss) | 1: fit an SDM, fix a model that did not converge |
| 10:45-11:00 | Break | | |
| 11:00-12:15 | 2. Tuning and evaluation | `validation =`, early stopping, regularization (lambda, alpha, dropout), `tune()` (random search with cross-validation), evaluation on held-out and spatially blocked data (blocks made by hand or with blockCV), comparison with a GLM | 2: tune the model and compare it with a GLM on blocked data |
| 12:15-13:15 | Lunch | | |
| 13:15-14:30 | 3. Interpretation with xAI | variable importance (`summary()`), ALE/PDP, conditional effects and interactions, bootstrap confidence intervals, prediction maps | 3: interpret the tuned model and map it |
| 14:30-14:45 | Break | | |
| 14:45-15:30 | 4. Multi-species regression | several responses in one network (`cbind()` response), shared hidden layers, `loss = "mvp"` for species associations, species-specific xAI, comparison with single-species models | 4: fit a community, compare joint and separate models |
| 15:30-16:15 | 5. CNN on environmental patches | `cnn()` and `create_architecture()`, patches around points as predictors, comparison with the point-based `dnn()` | 5: fit a CNN and compare it with block 1-3 |
| 16:15-16:40 | 6. Outlook | residual checks with DHARMa, embeddings for grouping variables, custom likelihoods, movement ecology (step selection, citoMove) as a side note | - |
| 16:40-17:00 | Wrap-up | common pitfalls, resources, questions | - |

## Data options

One dataset for blocks 1-5 is preferable (same region and species throughout). The 2024 data do not suffice: `EcoData::elephant` has no coordinates, so no spatial blocking, maps or patches.

**A. Virtual species on real rasters (built by us).** Real environmental rasters for one region (e.g. Mexico) from WorldClim and elevation via geodata, patches around sampled points with terra, and one or several virtual species with known responses, including a neighbourhood effect that a point-based model cannot see.
- Pro: small, known truth for all blocks (participants can check what tuning, xAI and the CNN recover), a virtual community serves block 4.
- Contra: not real data. WorldClim does not allow redistribution, so participants create the data themselves from a script with a fixed seed.

**B. Deneu et al. 2021** (doi 10.1371/journal.pcbi.1008856). French plant occurrences with 64x64 patches of 33 environmental variables; the paper points to https://gitlab.inria.fr/bdeneu/cnn-sdm.
- Pro: real data from a published deep SDM, many species (also usable for block 4).
- Contra: presence-only (pseudo-absences needed). Checked 15 December 2026: the repository holds `full_dataset.csv` (10 MB; 97,683 records of 4,520 species, at most 778 per species, 42 species with at least 200) and `rasters.zip` (504 MB); patches are cut by Python code (`lib/raster.py`); no licence file.

Other datasets from deep SDM papers were checked on 15 December 2026 and are too large for a workshop (tens to hundreds of GB): GeoLifeCLEF 2020-2022, GeoPlant (arXiv 2408.13928), DeepOrchidSeries (doi 10.5281/zenodo.4972594), Deepbiosphere (Gillespie et al. 2024, PNAS 121(37): e2318296121).

For block 4 the 2024 example `eucalypts` (presence-absence of 12 eucalypt species, from the s-jSDM repository) is a fallback.

## Planned folder content

- `README.md`: event, schedule, setup instructions for participants.
- `check_setup.R`: participants run it before the workshop to check that cito, torch and the data work.
- Numbered scripts per block with exercises, and their solutions.
- `data/` with its own README (source, licence, how it is created) and `.gitignore` for downloaded files.

## Open points

- Choose the data (A, B or both) after checking both.
- The 2024 scripts are only a base: they need updating for cito 1.2.1 (see known issues in `../2024-10-CitoWorkshop/README.md`), evaluate on in-sample data only and have no prediction maps and no exercises.
- Check before use that `loss = "mvp"`, the DHARMa residual workflow and custom losses work with cito 1.2.1.
- Remove the link from README.md to this file once the final schedule is in the README.
