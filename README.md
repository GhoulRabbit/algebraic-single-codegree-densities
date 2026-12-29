# Prescribed algebraic codegree densities of single hypergraphs

> [!IMPORTANT]
> **This preprint has been superseded by [A computational characterization of Turán densities of finite families](https://ghoulrabbit.github.io/finite-turan-spectrum/), version 2.0.**
> [Read the consolidated PDF](https://ghoulrabbit.github.io/finite-turan-spectrum/paper.pdf) · [Cite version 2.0](https://github.com/GhoulRabbit/finite-turan-spectrum/tree/v2.0) · [Archived edition](https://github.com/GhoulRabbit/algebraic-single-codegree-densities/tree/v2.0)
>
> The original paper, source, citation and version history remain available here.

Zirun Nie · Qiuzhen College, Tsinghua University · Version 2.0, 29 December 2026

[Paper](https://ghoulrabbit.github.io/algebraic-single-codegree-densities/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/algebraic-single-codegree-densities/) · [Version 2.0](https://github.com/GhoulRabbit/algebraic-single-codegree-densities/tree/v2.0) · [Version 1.0](https://github.com/GhoulRabbit/algebraic-single-codegree-densities/tree/v1.0)

For every k ≥ 3, each real algebraic number in [0,1) is the codegree Turán density of a single finite k-uniform hypergraph. The triple construction recovers pair symbols from neighborhoods.

## Exact densities of single forbidden triple systems

Can every real algebraic number in [0,1) occur as the codegree Turán density of a single forbidden 3-graph?

Yes. Theorem 1.1 realizes the specified value for every uniformity k ≥ 3, including k = 3.

Gao, Pikhurko, Rong and Sun asked in Conjecture 1.2 whether each rational number in [0,1) can be realized by a single forbidden hypergraph in every uniformity k ≥ 3. The rational case was settled in the earlier preprint on rational codegree densities, version 2.1. Xiao and Yang constructed generators of each real number field arbitrarily close to one.

Here the value itself can be prescribed throughout the interval. For example, a single forbidden 3-graph has codegree Turán density √2/10. Version 1.0 treated k ≥ 4. The new argument for triples represents the constraints on pairs by finite sets of labels for their neighbors. A pair has too many neighbors for two distinct symbols to be possible. This recovers the symbols after projecting a product to a single factor.

Theorem 1.2 combines finite families of r-graphs and t-graphs of positive codegree densities x and y into a single (r + t − 2)-graph of density xy/(x + y) for r,t ≥ 4. For any r ≥ 3 and a finite family of r-graphs of density x, a single k-graph realizes x/(1 + x) whenever k ≥ r + 2.

## 单个禁图的指定代数共度图兰密度

单个三元禁图的共度图兰密度能否取遍实代数数？定理 1.1 对每个 k ≥ 3 和 [0,1) 中每个实代数数给出一张共度图兰密度恰为该值的有限 k 一致超图。Gao、Pikhurko、Rong 和 Sun 的猜想 1.2 所问的有理数情形见此前有理数预印本的第 2.1 版。本文第一版实现了 k ≥ 4 的全部指定代数值。第二版补齐三元情形，通过邻域识别顶点对的标记，解决了乘积投影可能丢失链接图中大团的困难。

## Problem and related results

- [Gao, Pikhurko, Rong and Sun, Conjecture 1.2, p. 2](https://arxiv.org/pdf/2601.00758#page=2)
- [Xiao and Yang, prescribed number fields](https://arxiv.org/abs/2611.41011v2)
- [Xiao and Yang, denseness and reciprocal sums](https://arxiv.org/abs/2612.20082)
- [Prescribed values for finite families, Proposition 8.1](https://github.com/GhoulRabbit/algebraic-degree-turan-densities/tree/v1.0)
- [Rational values for one k-graph in every uniformity k ≥ 3, Theorem 1.1](https://github.com/GhoulRabbit/rational-single-codegree-turan/tree/v2.1)
- [Rational values in uniformity four](https://github.com/GhoulRabbit/single-codegree-densities-four/tree/v2.0)

## Verification

The arguments are given in the paper. No Lean formalization is included in this version.

## Citation

Zirun Nie. Prescribed algebraic codegree densities of single hypergraphs. Preprint, version 2.0, 29 December 2026. https://github.com/GhoulRabbit/algebraic-single-codegree-densities/tree/v2.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)
