# Spectral edges of sampled projections and optimal frame performance

**Kenan Jiang and Chengjian Xu** · Preprint

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [In the collection](https://github.com/LabmemJiang/math/tree/main/sampled-frame-edges)

A successive Welch bound and a normalized Haar construction determine two asymptotic optima for uniformly sampled columns of unit norm frames. For coordinate compressions of projections under an entrywise bound, both nontrivial spectral edges converge almost surely. A binary frame example shows how one singular subset can make an unperturbed average infinite.

## Build the paper

The source uses the AMS article class and includes the bibliography. With TeX Live, run the command twice from the repository root. Replace `OUTPUT_DIRECTORY` with an existing directory outside the repository.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
