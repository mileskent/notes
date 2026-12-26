---
aliases:
  - Affine Map
date: 2026-12-26
---

An *Affine Transformation* is a [[Linear Transformation]] followed by a translation
$$T: \mathbb{R}^n \rightarrow \mathbb{R}^m,\ T(\vec{v}) = A \vec{v} + \vec{b}$$
# Homogeneous Coordinates
Adding one coordinate turns an affine map into a single matrix multiplication:
$$
\begin{bmatrix}
T(\vec{v}) \\ 1
\end{bmatrix}
=
\begin{bmatrix}
A & \vec{b} \\
\vec{0} & 1
\end{bmatrix}
\begin{bmatrix}
\vec{v} \\ 1
\end{bmatrix}
$$
See [[Homogenous Coordinates]], where this is how translation is combined with rotation and scaling in graphics.
