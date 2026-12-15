# cito workshops

Material for workshops on the R package [cito](https://github.com/citoverse/cito), which fits deep neural networks with R's formula syntax on the torch backend and interprets them with explainable AI (xAI) methods.

Each workshop has its own folder with its scripts and a README describing the event:

| Folder | Workshop |
|---|---|
| [2024-10-CitoWorkshop](2024-10-CitoWorkshop/) | First cito workshop (October 2024): DNNs, xAI, CNNs, embeddings, multi-species SDM |
| [2027-01-ISEC-Merida](2027-01-ISEC-Merida/) | Deep species distribution modeling with cito, ISEC 2027, Mérida, México, 9 January 2027 (in preparation) |

## Software setup

You need a recent version of R. Install cito from CRAN, then the torch backend (libtorch, downloaded once, a few hundred MB):

```r
install.packages("cito")
torch::install_torch()
```

Check that torch works:

```r
library(cito)
torch::torch_is_installed()   # should be TRUE
```

Most examples use data from the EcoData package, which is only on GitHub:

```r
install.packages("remotes")
remotes::install_github("TheoreticalEcology/EcoData", dependencies = FALSE, build_vignettes = FALSE)
```

Further packages used by single scripts are loaded at the top of each script.
