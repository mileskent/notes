---
date: 2025-12-01
aliases:
  - Topology
---
Given some [[Set]] $X$, we can define a *Topological Structure* or *Topology* on $X$ called $\tau$, which, in conjunction with $X$, forms a [[Topological Space]] $(X,\tau)$. The topology $\tau$ defines which points $p \in X$ are near which, without measuring distance.
* $U \subseteq X$ is Open $\iff U \in \tau$; Closed $\iff U^C \in \tau$
* A *Topology* $\tau$ on $X$ is $\tau \subseteq \mathcal{P}(X)$ where $\varnothing, X \in \tau$, and for $U_i \in \tau$, $\left(\bigcup_{i \in I} U_i\right) \in \tau \land \left(\bigcap_{i=1}^{n} U_i\right) \in \tau$, with $n < \infty$
