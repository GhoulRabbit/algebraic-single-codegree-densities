# Prescribed algebraic codegree densities of single hypergraphs

Zirun Nie · Qiuzhen College, Tsinghua University · Version 1.0, 29 December 2026

[Paper](https://ghoulrabbit.github.io/algebraic-single-codegree-densities/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/algebraic-single-codegree-densities/) · [Version 1.0](https://github.com/GhoulRabbit/algebraic-single-codegree-densities/tree/v1.0)

For every k ≥ 4, each real algebraic number in [0,1) is the codegree Turán density of a single finite k-uniform hypergraph. An exact transfer combines two finite forbidden families into one forbidden hypergraph.

## Exact codegree densities of a single forbidden graph

Which real algebraic numbers can occur as the codegree Turán density of a single forbidden hypergraph in each uniformity?

Gao, Pikhurko, Rong and Sun asked in Conjecture 1.2 whether every rational number in [0,1) occurs for a single forbidden k-graph when k ≥ 3. The rational cases k ≥ 4 were proved in two earlier preprints. Xiao and Yang realized generators of any real number field arbitrarily close to one.

Theorem 1.1 prescribes the value itself for every k ≥ 4. For instance, one can require the exact value √2/10 in uniformity four. The case k = 3 remains open.

Theorem 1.2 combines finite families of r-graphs and t-graphs of positive codegree densities x and y into a single (r + t − 2)-graph of density xy/(x + y) whenever r,t ≥ 4. For any r ≥ 3 and any finite family of r-graphs of density x, a single k-graph realizes x/(1 + x) in every uniformity k ≥ r + 2.

Paths in graph links keep the obstruction size bounded as the excess in codegree tends to zero. A tournament construction and a further extension step supply the missing triple completions needed in uniformity four.

## 单个禁图的指定代数共度图兰密度

单个禁图的共度图兰密度能否取遍实代数数？定理 1.1 对每个 k ≥ 4 和 [0,1) 中的每个实代数数，给出一张共度图兰密度恰好等于指定值的有限 k 一致超图。Gao、Pikhurko、Rong 和 Sun 的猜想 1.2 问的是所有有理数。此前的两篇预印本已解出 k ≥ 4 的有理数情形。这里进一步精确实现指定的无理代数数，例如四元情形的 √2/10。定理 1.2 还给出了将两个有限禁图族合为一个禁图的密度公式。三元情形仍待解决。

## Problem and related results

- [Gao, Pikhurko, Rong and Sun, Conjecture 1.2, p. 2](https://arxiv.org/pdf/2601.00758#page=2)
- [Xiao and Yang, generators of prescribed number fields](https://arxiv.org/abs/2611.41011v2)
- [Xiao and Yang, denseness and reciprocal sums](https://arxiv.org/abs/2612.20082)
- [Prescribed values for finite families, Proposition 8.1](https://github.com/GhoulRabbit/algebraic-degree-turan-densities/tree/v1.0)
- [Rational values for one 4-graph](https://github.com/GhoulRabbit/single-codegree-densities-four/tree/v2.0)
- [Rational values for one k-graph when k ≥ 5](https://github.com/GhoulRabbit/rational-single-codegree-turan/tree/v1.0)

## Verification

The proofs are in the paper. Version 1.0 has no computational supplement or Lean formalization.

## Citation

Zirun Nie. Prescribed algebraic codegree densities of single hypergraphs. Preprint, version 1.0, 29 December 2026. https://github.com/GhoulRabbit/algebraic-single-codegree-densities/tree/v1.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)
