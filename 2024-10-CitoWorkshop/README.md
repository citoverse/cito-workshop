# Cito Workshop (October 2024)

First cito workshop; the material was added to this repository on 8 October 2024. Event details were not recorded.

Known issues with cito 1.2.1 (tested December 2026; the scripts are kept as they were used):

- `03_CNN.R`: the `cnn()` call sets `epochs` twice and fails; `cnn()` now needs the labels as a factor, character vector or matrix instead of a numeric vector; the transfer-learning block predicts from `cnn.fit` instead of `resnet`. On Windows, `EcoData::dataset_flower()` saves a corrupt file because it downloads in text mode; download it manually with `download.file("https://www.dropbox.com/s/slgml71w22of4n4/flower.rda?raw=1", path.expand("~/.EcoData/flower.rda"), mode = "wb")`.
- `04_Embeddings.R`: the `Salamanders` data need `library(glmmTMB)`.

Install the packages as described in the [repository README](../README.md#software-setup).

## 1 - Introduction to cito

- How to fit simple fully-connected neural networks
- Adjusting learning rate and epochs to improve convergence
- Regularization in cito
- Automatic hyperparameter tuning in cito

```
01_Intro.R
```


## 2 - Inference with cito (using explainable AI)

- PDP, ALE, Feature Importance, and Average conditional effects in cito
- Confidence intervals

```
02_xAI.R
```

## 3 - Convolutional neural networks

- Multi-class task - predicting flower species from images

```
03_CNN.R
```

Trouble shooting for the flower dataset: see the known issues above.


## 4 - Bonus

- Embeddings
- Likelihoods and residual checks

```
04_Embeddings.R
```

- Multi-Species SDM

```
05_MultiSpecies.R
```

