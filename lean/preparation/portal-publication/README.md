# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős–Ulam Problem on Dense Rational Distance Sets

## Original statement

    Does there exist a subset $S \subseteq \mathbb{R}^2$ that is dense in the plane and such that the Euclidean distance $d(x,y)$ belongs to $\mathbb{Q}$ for every pair of distinct points $x,y \in S$?

## Source or original work

    Stanisław Marcin Ulam's question, recorded by Paul Erdős in Some unsolved problems (1961), page 246, section III, item 8. Erdős Problems number 212.

## Definitions and assumptions

    Use the Euclidean metric $d$ on $\mathbb{R}^2$. A set $S$ is dense if every nonempty open disk in the plane meets $S$.

## Source attribution

Authors: Stanisław Marcin Ulam

Location: Paul Erdős, Some unsolved problems (1961), p. 246, section III, item 8, the question explicitly attributed to Ulam.

Ulam posed the question. Erdős recorded it and expected a negative answer. Tao, Shaffaf, and Pasten obtained conditional negative answers. The Formal Conjectures authors stated the existence proposition in Lean.

Previous manuscript commit: `42017182399ed79dadab516ec43462889ce349a6`

## 中文题名

埃尔德什–乌拉姆问题：平面上的稠密有理距离集

## 中文题面

是否存在子集 $S \subseteq \mathbb{R}^2$，使得 $S$ 在整个平面中稠密，并且对 $S$ 中任意两个不同的点 $x,y$，欧氏距离 $d(x,y)$ 都属于 $\mathbb{Q}$？

## 中文假设

在 $\mathbb{R}^2$ 上取欧氏距离 $d$。稠密指平面上每个非空开圆盘都与 $S$ 相交。

## 中文来源说明

斯坦尼斯瓦夫·马尔钦·乌拉姆提出的问题，载于保罗·埃尔德什《一些未解问题》（1961 年）第 246 页，第三节第 8 项。Erdős Problems 第 212 题。
