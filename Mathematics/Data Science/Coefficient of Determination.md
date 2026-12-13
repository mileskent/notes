---
date: 2026-11-26
aliases:
  - R Squared
---
The *Coefficient of Determination* $R^2$ is the main measure of the adequacy of a regression model.

$$
\begin{align*}
R^2 &= 1 - \frac{SS_{E}}{SS_{T}}\\
&=
1-
\frac{\displaystyle
\sum^n_{i} \epsilon_{i}^2
}{\displaystyle
\sum_{i}^n (Y_{i} - \overline{Y})^2
}\\

&=
1-
\frac{\displaystyle
\sum^n_{i} (Y_{i} - \hat{Y}_{i})^2
}{\displaystyle
\sum_{i}^n (Y_{i} - \overline{Y})^2
}
\end{align*}
$$

# Adjusted R Squared
One of the limitations of $R^2$ is that it does not account for the uncertainty of the estimators that form the model it is describing. A more accurate way to measure the adequacy of a model is by dividing both square sums by their degrees of freedom.
$$
R^2_{\text{adj}} = 1 - \frac{SS_{E}/k_{E}}{SS_{T}/k_{T}} = 1 - \frac{SS_{E}/(n-p)}{SS_{T}/(n-1)}
$$

* where $p$ is the count of regression coefficients that the model uses

In the case of [[Linear Regression]] this looks like
$$
R^2_{\text{adj}} = 1 - \frac{\hat{\sigma}^2}{S^2_{Y}}
$$
