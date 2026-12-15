---
date: 2026-11-26
---
# Linear Regression
Recall the goal of *Regression* is to create a function $f$ in the form $\vec{Y}_{i} =  f(\vec{X}_{i})$ by using our [[Sample|sample data]]. 
* $\vec{X}$, the *predictor*, i.e. a vector of independent variable(s); domain
* $\vec{Y}$, the *response*, i.e. a vector of dependent variable(s); codomain

Let us consider $\vec{X}, \vec{Y} \in \mathbb{R}$, i.e. $X, Y$

*Linear Regression* is a kind of [[Regression]] where $f$ is a [[Linear Equation|Linear]] [[Mathematics/Set Theory/Function|Function]]:
$$
Y_{i} = \beta_{0} + \beta_{1}X_{i} = f(X_{i})
$$

However, the above equation is only true if $f$ perfectly models every single datum. Because we are just seeking accuracy, we must add an error term for each datum in order to account for the amount by which it misses the response value.

$$
Y_{i} = \beta_{0} + \beta_{1} X_{i} + \epsilon_{i}
$$

However, this is still not quite there. In order to actually do our regression, we will have to [[Estimation|estimate]] the $\beta$ regression coefficients. 
$$
Y_{i} = \hat{\beta_{0}} + \hat{\beta_{1}} X_{i} + \epsilon_{i} = \hat{Y}_{i} + \epsilon_{i}
$$

* $\hat{Y}_{i} = \hat{\beta}_{0} + \hat{\beta}_{1}X_{i}$ is the fitted (estimated) regression model
* $\epsilon_{i} = Y_{i} - \hat{Y_{i}}$ is called the *residual* or *error*
* $\epsilon_{i} \sim\text{NID}(0,\sigma^2)$

Now we actually have to find the estimations of the regression coefficients. 

We can achieve this by minimizing the sum of squared errors $SS_{E}$
$$
\text{SS}_{E} = 
\sum^n_{i} \epsilon_{i}^2  = 
\sum^n_{i} \left(Y_{i} - \beta_{0} - \beta_{1} X_{i} \right)^2
$$
like this
$$
\begin{align}
SS_{E}(\beta_{0}, \beta_{1}) = 
\sum^n_{i} \epsilon_{i}^2  = 
\sum^n_{i} \left(Y_{i} - \beta_{0} - \beta_{1} X_{i} \right)^2\\

\frac{\partial}{\partial \beta_{0}} SS_{E} = 
-2 \sum^n_{i} \left(Y_{i} - \beta_{0} - \beta_{1} X_{i} \right) = 0
\\

\frac{\partial}{\partial \beta_{1}} SS_{E} = 
-2 \sum^n_{i} X_{i} \left(Y_{i} - \beta_{0} - \beta_{1} X_{i} \right) = 0

\end{align}
$$

> [!help]- $\hat{\beta_{0}}$ derivation
> Continue the minimizing derivation
> $$
> \begin{align*}
> \frac{\partial}{\partial \beta_{0}} SS_{E} = 
> -2 \sum^n_{i} \left(Y_{i} - \beta_{0} - \beta_{1} X_{i} \right) = 0\\
> \sum^n_{i} \left(Y_{i} - \beta_{0} - \beta_{1} X_{i} \right) = 0\\
> \sum^n_{i} Y_{i} - \sum^n_{i}\beta_{0} - \sum^n_{i}\beta_{1} X_{i} = 0\\
> - \sum^n_{i}\beta_{0} = \sum^n_{i}\beta_{1} X_{i}-\sum^n_{i} Y_{i} \\
> - n \beta_{0} = \beta_{1}\sum^n_{i} X_{i}-\sum^n_{i} Y_{i} \\
> \beta_{0} = \frac{1}{n}\sum^n_{i} Y_{i} -\beta_{1} \frac{1}{n}\sum^n_{i} X_{i}\\
> \beta_{0} = \overline{Y} -\beta_{1} \overline{X}\\
> \therefore \hat{\beta_{0}} = \overline{Y} - \hat{\beta_{1}} \overline{X}\\
> \end{align*}
> $$

> [!help]- $\hat{\beta_{1}}$ derivation
> Continue the minimizing derivation
>
> $$
> \begin{align*}
> \frac{\partial}{\partial \beta_{1}} SS_{E} = 
> -2 \sum^n_{i} X_{i} \left(Y_{i} - \beta_{0} - \beta_{1} X_{i} \right) = 0\\
> \sum^n_{i} X_{i} \left(Y_{i} - \beta_{0} - \beta_{1} X_{i} \right) = 0\\
> \sum^n_{i} X_{i} \left(Y_{i} - \overline{Y} + \beta_{1} \overline{X} - \beta_{1} X_{i} \right) = 0\\
> \sum^n_{i} X_{i} (Y_{i} - \overline{Y}) - \beta_{1} \sum^n_{i} X_{i} (X_{i} - \overline{X}) = 0\\
> \beta_{1} = \frac{\displaystyle\sum^n_{i} X_{i} (Y_{i} - \overline{Y})}{\displaystyle\sum^n_{i} X_{i} (X_{i} - \overline{X})}\\
> \end{align*}
> $$
>
> $$\text{Recall: }\sum^n_{i} (Y_{i} - \overline{Y}) = \sum^n_{i} (X_{i} - \overline{X}) = 0$$
>
> $$
> \begin{align*}
> \beta_{1}
> &= \frac{\displaystyle\sum^n_{i} X_{i} (Y_{i} - \overline{Y})}
> {\displaystyle\sum^n_{i} X_{i} (X_{i} - \overline{X})}\\
> &= \frac{\displaystyle\sum^n_{i} X_{i} (Y_{i} - \overline{Y}) - \overline{X} \sum^n_{i} (Y_{i} - \overline{Y})}
> {\displaystyle\sum^n_{i} X_{i} (X_{i} - \overline{X}) - \overline{X} \sum^n_{i} (X_{i} - \overline{X})}\\
> &= \frac{\displaystyle\sum^n_{i} (X_{i} - \overline{X}) (Y_{i} - \overline{Y})}
> {\displaystyle\sum^n_{i} (X_{i} - \overline{X}) (X_{i} - \overline{X})}\\
> &= \frac{\displaystyle\sum^n_{i} Y_{i} (X_{i} - \overline{X}) - \overline{Y} \sum^n_{i} (X_{i} - \overline{X})}
> {\displaystyle\sum^n_{i} (X_{i} - \overline{X})^2}\\
> &= \frac{\displaystyle\sum^n_{i} Y_{i} (X_{i} - \overline{X})}
> {\displaystyle\sum^n_{i} (X_{i} - \overline{X})^2}\\
> \therefore \hat{\beta_{1}} &= \frac{S_{xy}}{S_{xx}}
> \end{align*}
> $$

> [!tip]- Generalized linear correlation coefficient derivation
> The process of deriving these coefficients in this manner is a pain in the ass. See [[Least Squares]] for how we can make this more straightforward.


By minimizing $SS_{E}$ with the corresponding $\beta$ values, we get our estimations

$$
\begin{align*}
\hat{\beta_{0}} &= \overline{Y} - \hat{\beta_{1}} \overline{X}\\
\hat{\beta}_{1} &= \frac{S_{xy}}{S_{xx}}= \frac{\displaystyle \sum^n_{i} Y_{i}(X_{i} - \overline{X})}
{\displaystyle \sum^n_{i}(X_{i} - \overline{X})^2}\\
S_{xy} &= \sum^n_{i=1} x_{i}^2 - \frac{1}{n}\left(\sum^n_{i=1} x_{i}\right)^2\\
S_{xy} &= \sum^n_{i=1}x_{i}y_{i} - \frac{1}{n} \sum^n_{i=1}x_{i} \sum^n_{i=1}y_{i}
\end{align*}
$$


# Pearson Correlaion
![[Pearson Correlation]]

We can also estimate correlation.

$$
\hat{\rho} = 
\frac{\displaystyle
\sum_{i}^n(X_{i} - \overline{X})(Y_{i} - \overline{Y})
}
{\displaystyle
\sqrt{ \sum_{i}^n (X_{i} - \overline{X})^2\ \cdot\ \sum_{i}^n(Y_{i} - \overline{Y})^2 }
}
\quad
|\hat{\rho}| \leq 1
$$


And this means that we can do inference on correlation

$$
\begin{align*}
&\begin{cases}
H_{0}:\rho=0 \\
H_{1}:\rho \neq 0
\end{cases}\\
T_{0}&= \frac{\hat{\rho}\sqrt{ n-2 }}{\sqrt{ 1-\hat{\rho}^2 }} \sim t_{n-2}\\
|T_{0}| &> t_{\alpha / 2,n-2} \implies \text{Rej}\ H_{0}
\end{align*}
$$

# Regression Coefficient Estimation and Inference
We can do a [[Confidence Interval]] on regression coefficients

We need to create a test statistic of the form
$$
\frac{X-E(X)}{\sqrt{ V(X) }}
$$

First we need to establish estimator properties so that we can create the test statistic
$$
\begin{align*}
E(\hat{\beta}_{1}) &= \beta_{1}&&
V(\hat{\beta}_{1}) = \frac{\sigma^2}{S_{xx}}\\
E(\hat{\beta_{0}}) &= \beta_{0}&&
V(\hat{\beta_{0}}) = \sigma^2 \left[\frac{1}{n} + \frac{\overline{X}^2}{S_{xx}}\right]
\end{align*}
$$

We don't actually know $\sigma^2$ however, so we need an unbiased estimator
$$
\begin{align*}
\hat{\sigma}^2 &= \frac{SS_{E}}{n-2}\\
SS_{E}&=SS_{T}-\hat{\beta_{1}} S_{xy}\\
SS_{T} &= \sum_{i}^n (Y_{i} - \overline{Y})^2
\end{align*}
$$

$$
\begin{align*}
T_{0} &= \frac{\hat{\beta}_{0} - E(\hat{\beta}_{0})}{\sqrt{ V(\hat{\beta}_{0}) }}
&&
T_{1} = \frac{\hat{\beta}_{1} - E(\hat{\beta}_{1})}{\sqrt{ V(\hat{\beta}_{1}) }}
\\
&= \frac{\hat{\beta}_{0} - \beta_{0}}{\sqrt{ \hat{\sigma}^2 \left[\frac{1}{n} + \frac{\overline{X}^2}{S_{xx}}\right] }} \sim t_{n-2}
&&
\phantom{T_{1}} = \frac{\hat{\beta}_{1} - \beta_{1}}{\sqrt{ \frac{\hat{\sigma}^2}{S_{xx}} }} \sim t_{n-2}
\\ \\
1-\alpha &= P\left(-t_{\alpha / 2, n-2} \leq T_{0} \leq t_{\alpha / 2, n-2}\right)
&&
1-\alpha = P\left(-t_{\alpha / 2, n-2} \leq T_{1} \leq t_{\alpha / 2, n-2}\right)
\\ \\
\beta_{0} &\in \hat{\beta}_{0} \pm t_{\alpha / 2, n-2} \sqrt{ \hat{\sigma}^2 \left[\frac{1}{n} + \frac{\overline{X}^2}{S_{xx}}\right] }
&&
\beta_{1} \in \hat{\beta}_{1} \pm t_{\alpha / 2, n-2} \sqrt{ \frac{\hat{\sigma}^2}{S_{xx}} }
\end{align*}
$$

and with this we can do inference on the coefficients
$$
\begin{align*}
&\begin{cases}
H_{0}: \beta_{0} = \beta_{0,0} \\
H_{1}: \beta_{0} \neq \beta_{0,0}
\end{cases}
&&
\begin{cases}
H_{0}: \beta_{1} = \beta_{1,0} \\
H_{1}: \beta_{1} \neq \beta_{1,0}
\end{cases}
\\ \\
T_{0} &= \frac{\hat{\beta}_{0} - E(\hat{\beta}_{0})}{\sqrt{ V(\hat{\beta}_{0}) }}
&&
T_{1} = \frac{\hat{\beta}_{1} - E(\hat{\beta}_{1})}{\sqrt{ V(\hat{\beta}_{1}) }}
\\
&= \frac{\hat{\beta}_{0} - \beta_{0,0}}{\sqrt{ \hat{\sigma}^2 \left[\frac{1}{n} + \frac{\overline{X}^2}{S_{xx}}\right] }} \sim t_{n-2}
&&
\phantom{T_{1}} = \frac{\hat{\beta}_{1} - \beta_{1,0}}{\sqrt{ \frac{\hat{\sigma}^2}{S_{xx}} }} \sim t_{n-2}
\\ \\
|T_{0}| &> t_{\alpha / 2, n-2} \implies \text{Rej}\ H_{0}
&&
|T_{1}| > t_{\alpha / 2, n-2} \implies \text{Rej}\ H_{0}
\end{align*}
$$

And now for $\hat{Y}(x_{0})$ CI given predictor $x_{0}$
$$
\begin{aligned}
T &= \frac{\hat{Y}(x_0) - E(Y \mid x_0)}{\sqrt{\hat{\sigma}^2 \left( \frac{1}{n} + \frac{(x_0 - \bar{x})^2}{S_{xx}} \right)}} \sim t_{n-2}\\
E(Y \mid x_0) &\in \hat{Y}(x_0) \pm t_{\alpha/2,\, n-2} \sqrt{\hat{\sigma}^2 \left( \frac{1}{n} + \frac{(x_0 - \bar{x})^2}{S_{xx}} \right)}

\end{aligned}
$$
# Residual Plot
Earlier we defined the error terms $\epsilon_{i}$ as $\epsilon_{i} \sim\text{NID}(0,\sigma^2)$, which is *Normally and Independently Distributed*, which means that the errors follow a normal distribution about 0, with a variance of $\sigma^2$, such that all errors are independent from one another.

Because of this we expect the residual plot of our regression to be randomly scattered with no clear pattern. This is figure **a**. All of the other figures have some kind of pattern.
![[Pasted image 20261126154520.png|271]]

When the residual plot has a pattern, this indicates that our regression is bad, because it has failed to capture information about the data. Whatever information the residuals contain, is exactly what the regression does not capture. Ideally whatever is leftover is just noise, which is what we expect when our regression is ideal. The clearest demonstration of a poor regression's representation in the residual plot is figure **d**. Clearly the data is parabolic, and we used a linear regression. 

# Regression Adequacy
![[Coefficient of Determination|R Squared]]
