---
date: 2026-10-15
aliases:
  - RV
---
A *Random Variable* is a [[Mathematics/Set Theory/Function|Function]] $X$ that maps each [[Outcome]] $\omega$ of the [[Sample Space]] $S$ of a [[Random Experiment]] to a [[Real Number]] $x \in \mathbb{R}$

$$
X: \omega \in S \rightarrow x \in \mathbb{R}
$$

* the Random Variable is always denoted with a capital letter, and the real number is the corresponding lowercase letter, e.g. $X$ and $x$, $Y$ and $y$, etc.
* a Random Variable can be discrete or continuous
* $X,Y\in\text{RV},\ X\sim N(\mu_{X}, \sigma^2_{X}), Y\sim N(\mu_{Y},\sigma^2_{Y})$
	* $X+Y\sim N(\mu_{X}+\mu_{Y}, \sigma^2_{X}+\sigma^2_{Y})=N(\mu_{X}, \sigma^2_{X}) * N(\mu_{Y},\sigma^2_{Y})$
	* $X-Y\sim N(\mu_{X}-\mu_{Y}, \sigma^2_{X}+\sigma^2_{Y})=N(\mu_{X}, \sigma^2_{X}) * N(-\mu_{Y},\sigma^2_{Y})$
	* where the resulting distribution is a [[Convolution]], which makes it obvious why the result is also [[Continuous Normal Distribution|Normal]]
