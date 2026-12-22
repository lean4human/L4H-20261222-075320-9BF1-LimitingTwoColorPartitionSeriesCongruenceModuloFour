# Congruence modulo four for every eighth coefficient of the limiting two-color partition series

## Original statement

Let $C(q)=\sum_{n\ge0}c(n)q^n=\sum_{n\ge0}q^{2n+1}\frac{(-q^{2n+2};q^2)_\infty}{(q^{2n+1};q^2)_\infty^2}$, the limit as $k\to\infty$ of the two-color partition series $C_k(q)$. Then $c(8n+4)\equiv0\pmod 4$ for every $n\ge0$.

## Source or original work

George E. Andrews and Mohamed El Bachraoui, Periodicity of two-color partitions and their limits, arXiv version 1, Section 6, Remark 3, recalling Conjecture 1 of their arXiv preprint 2410.14190 version 2.

## Definitions and assumptions

$(a;q)_\infty=\prod_{j\ge0}(1-aq^j)$, and $C(q)$ is expanded as a formal power series in $q$ with integer coefficients.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Section 6, further questions and conjectures

https://arxiv.org/pdf/2612.08279v1

Paper 6b29fa7f003f8976b91607db / 6 / s6

SHA-256: da6f4959cb90528273c8c34a91666739f3d8e220023beaaba681b9da8a6f870a

Page 12, Section 6, Remark 3, first congruence

Remark 3. In [8, Conjectures 1–2] we conjectured that the coefficients c(n) of C(q) satisfy c(8n+4) ≡ 0 (mod 4) and c(8n+6) ≡ 0 (mod 8).
