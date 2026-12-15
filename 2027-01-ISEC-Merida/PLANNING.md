# Planning notes: ISEC 2027 cito workshop

Working document for the instructors. Participant information goes into [README.md](README.md).

## Decisions (15 December 2026)

- **Audience:** ISEC participants: method-savvy, know R and GLMs, basic idea of deep learning. No introduction to R or regression; a short recap of how neural networks work.
- **Language:** all material in English.
- **CNN example:** needs an ecological dataset, either from an existing deep SDM paper (small, openly licensed) or built by us. The 2024 flower images are not used (not ecological, 277 MB download).
- **Movement ecology:** at most a short side note, not a full block, although the announcement mentions movement ecology examples.
- **Split of blocks between instructors:** later.

## Draft schedule (one day; start and end times not announced, 9:00-17:00 assumed)

| Time | Block | Exercise |
|---|---|---|
| 9:00-9:30 | SDMs as regression; from GLM/GAM/RF to deep models; what cito does | Setup check |
| 9:30-10:45 | First deep SDM with `dnn()`: architecture, loss, convergence (learning rate, epochs, baseline) | 1 |
| 10:45-11:00 | Break | |
| 11:00-12:15 | Tuning and evaluation: `validation =`, regularization, `tune()` (random search with cross-validation), evaluation on held-out and spatially blocked data (blocks made by hand or with blockCV), comparison with a GLM | 2 |
| 12:15-13:15 | Lunch | |
| 13:15-14:30 | Interpretation with xAI: variable importance (`summary()`), ALE/PDP, conditional effects and interactions, bootstrap confidence intervals, prediction maps | 3 |
| 14:30-14:45 | Break | |
| 14:45-15:15 | Several species jointly: multi-response models, `loss = "mvp"` | 4a |
| 15:15-16:00 | CNN on environmental or image patches | 4b |
| 16:00-16:40 | Outlook: residual checks with DHARMa, embeddings for grouping variables, custom likelihoods, movement ecology (step selection, citoMove) as a side note | - |
| 16:40-17:00 | Wrap-up, common pitfalls, resources | - |

## Planned folder content

- `README.md`: event, schedule, setup instructions for participants.
- `check_setup.R`: participants run it before the workshop to check that cito, torch and the data work.
- Numbered scripts per block with exercises, and their solutions.
- `data/` with its own README (source, licence, how it is created) and `.gitignore` for downloaded files.

## Open points

- **SDM dataset for blocks 1-3:** the 2024 material uses `EcoData::elephant`, which has no coordinates, so spatially blocked evaluation and prediction maps need another dataset. Ideally the same region and species as the CNN example.
- **CNN dataset:** a search of deep SDM papers (15 December 2026) found no small, openly licensed patch dataset:
  - GeoLifeCLEF 2020-2022, GeoPlant (arXiv 2408.13928), DeepOrchidSeries (doi 10.5281/zenodo.4972594) and Deepbiosphere (Gillespie et al. 2024, PNAS 121(37): e2318296121) are tens to hundreds of GB.
  - Deneu et al. 2021 (doi 10.1371/journal.pcbi.1008856) points to https://gitlab.inria.fr/bdeneu/cnn-sdm (64x64 patches, French plants, presence-only); its content, size and licence could not be read.

  Recommended: our own dataset, with real rasters for a region (e.g. Mexico), patches around points, and a virtual species with a known neighbourhood effect, so that participants can see what a CNN gains over a point-based model. WorldClim does not allow redistribution, so participants create the patches themselves from a script (geodata, terra) with a fixed seed. Check the Deneu GitLab by hand as a real-data alternative.
- **2024 scripts as a base:** they need updating for cito 1.2.1 (see known issues in `../2024-10-CitoWorkshop/README.md`). They evaluate on in-sample data only and have no prediction maps and no exercises.
- Check before use that the DHARMa residual workflow and custom losses work with cito 1.2.1.
- Remove the link from README.md to this file once the final schedule is in the README.
