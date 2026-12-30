# cito workshops

Material for workshops on the R package [cito](https://github.com/citoverse/cito), which fits deep neural networks with R's formula syntax on the torch backend and interprets them with explainable AI (xAI) methods.

Each workshop has its own folder and pages on the [website](https://citoverse.github.io/cito-workshop/), with material and installation instructions:

| Folder | Workshop |
|---|---|
| [2027-01-ISEC-Merida](2027-01-ISEC-Merida/) | Deep species distribution modeling with cito, ISEC 2027, Mérida, México, 9 January 2027 (in preparation) |
| [2024-10-CitoWorkshop](2024-10-CitoWorkshop/) | cito workshop 2024: DNNs, xAI, CNNs, embeddings, multi-species SDM |

## Editing the website

After changing a page (`*.qmd`), run `quarto render` and commit the page together with `_freeze/`, which holds the computed results. Changed data, sourced scripts or package versions are not detected; delete the folder of the page in `_freeze/` to compute it again.

## License

Texts and slides [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/), code MIT, see [LICENSE.md](LICENSE.md).
