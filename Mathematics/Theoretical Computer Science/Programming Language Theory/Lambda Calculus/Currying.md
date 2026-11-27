---
date: 2026-01-22
---
*Currying* is the idea that a function of multiple arguments is equivalent to a chain of partially applied functions. However: https://en.wikipedia.org/wiki/Currying#Contrast_with_partial_function_application.

For example, a function that sums 3 numbers, where $W, X, Y, Z \in \mathbb{R}$:
$$
f : (W \times X \times Y) \to Z \qquad f(w, x, y): z\ \{ w + x + y\}
$$
Currying $f$ gives
$$
\text{curry}(f) : W \to (X \to (Y \to Z))
$$
such that
$$
f(w, x, y) = \text{curry}(f)(w)(x)(y)
$$
Applying one argument at a time:
$$
\begin{align*}
\text{curry}(f)(1) &: X \to (Y \to Z)\\
\text{curry}(f)(1)(2) &: Y \to Z\\
\text{curry}(f)(1)(2)(3) &= 6
\end{align*}
$$

