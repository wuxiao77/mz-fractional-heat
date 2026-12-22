# Merle–Zaag-type classification for the fully fractional heat equation

**WuXiao** — School of Mathematics, Yunnan Normal University, Kunming 650500, China

---

## Abstract

We classify nonnegative ancient weak solutions of the semilinear fully fractional heat equation $(\partial_t-\Delta)^\sigma u=u^p$ on $\mathbb{R}^n\times(-\infty,T)$ under the global bound $u(x,t)\le M(T-t)^{-\beta}$, where $\beta=\sigma/(p-1)$, $0<\sigma<1$, $p>1$, $(n-2\sigma)p<n+2\sigma$, and $\kappa=[\Gamma(\beta+\sigma)/\Gamma(\beta)]^{1/(p-1)}$. Each solution is either zero or $u(x,t)=\kappa(T_*-t)^{-\beta}$ for some $T_*\ge T$, with $\kappa$ as above. In similarity variables the nonstationary trajectories form one orbit up to time translation. We combine the endpoint results of Sire, Wei, Wu and Ye with the Robin–Hermite spectrum of the canonical extension to exclude the spatial modes and identify this orbit.

**Keywords:** Fully fractional heat equation, similarity variables, Merle-Zaag classification, nonlinear boundary condition, Robin spectrum.

## Files

| File | Description |
| --- | --- |
| [`paper/mz_fractional_heat.pdf`](paper/mz_fractional_heat.pdf) | English version, 31 pp |
| [`paper/mz_fractional_heat.tex`](paper/mz_fractional_heat.tex) | LaTeX source of the English version (compile with `pdflatex`) |
| [`paper/mz_fractional_heat_zh.pdf`](paper/mz_fractional_heat_zh.pdf) | 中文版，22 页 |
| [`paper/mz_fractional_heat_zh.tex`](paper/mz_fractional_heat_zh.tex) | 中文版 LaTeX 源码（`xelatex`） |

## Contents

1. Introduction
2. Preliminaries
3. The two endpoint limits
4. Robin spectrum, boundary estimates and the trichotomy
5. Identification of the time branch
6. Exclusion of the first spatial mode
7. The quadratic branch and the end of the proof
8. Ancient solutions in the original variables
- Appendix A. Canonical extension and weak correspondence
- Appendix B. Mild formulation for the boundary source

## How to compile

```bash
pdflatex mz_fractional_heat.tex    # run three times for the cross-references
```

The English version uses only standard `amsart` + `times` + `amsmath/amssymb/amsthm`
and needs no other package beyond `geometry`, `esint` and `hyperref`.

## 中文说明

本文分类半线性完全分数阶热方程 $(\partial_t-\Delta)^\sigma u=u^p$ 在
$\mathbb{R}^n\times(-\infty,T)$ 上的非负古弱解，在整体 Type I 界
$u\le M(T-t)^{-\beta}$ 下证明：解或者恒为零，或者为显式幂解
$u=\kappa(T_*-t)^{-\beta}$（$T_*\ge T$）。非定常解在相似变量下构成唯一一条把边界迹
$\kappa$ 连到零的轨道。证明按 Merle–Zaag 的框架，把 Sire–Wei–Wu–Ye 的端点结果与规范延拓的
Robin–Hermite 谱结合起来，排除空间模态并识别这条轨道。

## Citation

```bibtex
@misc{wu2026mzfrac,
  author = {WuXiao},
  title  = {Merle--Zaag-type classification for the fully fractional heat equation},
  year   = {2026},
  note   = {Preprint, School of Mathematics, Yunnan Normal University},
  url    = {https://github.com/USERNAME/REPO}
}
```

> 把 `USERNAME/REPO` 换成你自己的仓库地址。
