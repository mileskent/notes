---
date: 2026-12-26
---
A *Simplicial Complex* $\mathcal{K}$ on a [[Set]] of [[Vertex|vertices]] $V$ is a collection of $k$-[[Simplex|simplices]] such that $\mathcal{K} \subseteq \mathcal{P}(V) - \{ \emptyset \}$ and $\sigma_{i} \in \mathcal{K}$, where $\sigma_{i}$ is a simplex.
![[Pasted image 20261226170625.png|294]]
* A face $\sigma'$ is a simplex such that $\sigma' \subseteq \sigma_{i}$
* A subcomplex of $\mathcal{K}$ is a subset of $\mathcal{K}$ that is itself a simplicial complex
* $\mathcal{K}$ has *closure* iff $\forall \sigma_{i} \in \mathcal{K}, \mathcal{P}(\sigma_{i}) - \{ \emptyset \} \subseteq \mathcal{K}$
* $\mathcal{K}$ is *pure* iff $\displaystyle\mathcal{K} = \bigcup_{\substack{\sigma \in \mathcal{K} \\ |\sigma| = k+1}} \left( \mathcal{P}(\sigma)\right) - \{\emptyset\}$
* To topologically interpret $\mathcal{K}$ is to imagine $V$ and $\sigma_{i}$'s within a [[Topological Space]]
* To geometrically interpret $\mathcal{K}$ is to imagine $V$ and $\sigma_{i}$'s within a [[Geometrical Space]], such as [[Euclidean Space|Euclidean]] $\mathbb{R}^n$
