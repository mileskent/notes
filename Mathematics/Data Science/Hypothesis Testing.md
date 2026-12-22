---
date: 2026-11-26
aliases:
  - Hypothesis Test
---

*Hypothesis Testing* is the process of making inference about a [[Parameter]] based on random sample [[Statistic|Statistics]].

The premise of a Hypothesis Test with
* parameter feature $\theta$
* status quo feature $\theta_{0}$
* status quo scenario $H_{0}$ (Null Hypothesis)
* alternative scenario $H_{1}$ (Alternative Hypothesis)
is expressed as the following, depending on the tailedness of $H_{1}$

$$
\begin{array}{ccc}
\begin{cases}
H_{0}: \theta = \theta_{0} \\
H_{1}: \theta \neq \theta_{0}
\end{cases}
&
\begin{cases}
H_{0}: \theta = \theta_{0} \\
H_{1}: \theta > \theta_{0}
\end{cases}
&
\begin{cases}
H_{0}: \theta = \theta_{0} \\
H_{1}: \theta < \theta_{0}
\end{cases} \\
\text{two-sided} & \text{right-tailed} & \text{left-tailed}
\end{array}
$$

The conclusion of a Hypothesis test
* Fail to reject $H_{0}$ 
	* Chosen when the sample statistic is consistent enough with $H_{0}$ that rejection is unjustified
	* It specifically does not mean that $H_{0}$ is neccessarily true. We can reject $H_{0}$ when it is true: Type 
* Reject $H_{0}$
	* Chosen when the sample statistic is so inconsistent with what would be expected given $H_{0}$ that $H_{0}$ can be confidently rejected
	* It specifically does not mean that $H_{0}$ is neccessarily false.


The Outcomes of a Hypothesis Test
$$
\begin{array}{c|cc}
 & \text{Reject } H_{0} & \text{Fail to reject } H_{0} \\
\hline
H_{0}\ \text{true} & \text{Type I error } (\alpha) & \text{Confidence } (1-\alpha) \\
H_{0}\ \text{false} & \text{Power } (1-\beta) & \text{Type II error } (\beta)
\end{array}
$$
![[Hypothesis-test-diagram-TwoSided.png|508]]
* Type I error $\alpha$ is when you erroneously reject $H_{0}$
	* e.g. Convicting an innocent defendant
* Confidence $1-\alpha$ is when you correctly fail to reject $H_{0}$ when it is true
	* e.g. Acquitting an innocent defendant
* Power $1-\beta$ is when you correctly reject $H_{0}$ when it is false
	* e.g. Convicting a guilty defendant
* Type II error $\beta$ is when you erroneously fail to reject $H_{0}$
	* e.g. Acquitting a guilty defendant
* $c$ is the critical value, e.g. $Z_{\alpha / 2}$
* $H_{0}$'s test statistic is $T_{0}$, e.g. $Z_{0}$
* $H_{1}$'s test statistic is $T_{1}$, e.g. $Z_{1}$
* Examples are $\text{HT}(X\sim N(\mu, \sigma^2),\ \theta=\mu)$

The Design of a Hypothesis Test
* State the null $H_{0}$ and alternative $H_{1}$ hypotheses, given a *sample size* $n$ and *signficance level* $\alpha$
* Define the *test statistic* and its distribution
* Method
	* Critical Region Method
		* Find *rejection region* and compare to test statistic
		* Reject $H_{0}$ iff test statistic is in rejection region
	* Confidence Interval
		* Find a $(1-\alpha)$ confidence interval about the parameter $\theta$
		* Reject $H_{0}$ iff the null parameter $\theta_{0}$ does not lie within the confidence interval
	* P-value
		* Find the p value
		* Reject $H_{0}$ iff $p \leq \alpha$


Inference approaches for different scenarios

$$
\begin{array}{}
\text{HT}(X\sim N(\mu, \sigma^2),\ \theta=\mu)\\

\begin{array}{}
\underbrace{H_{0}: \mu=\mu_{0}}_{\text{Null Hypothesis}} &
\underbrace{Z_{0}= \frac{\overline{X} - \mu_{0}}{\sigma / \sqrt{ n }}}_{\text{Test Statistic}} &
\underbrace{Z_{0} \sim N(0,1)}_{H_{0}\ \text{distribution}}\\
\end{array}\\

\begin{array}{}
H_{1}:\mu \neq \mu_{0} &
|Z_{0}| > Z_{\alpha/2} &
\mu \in \left[\overline{X} \pm Z_{\alpha / 2} \frac{\sigma}{\sqrt{ n }}\right] &
p=2\left[1 - \Phi(Z_{0})\right]
 \\


H_{1}:\mu > \mu_{0} &
Z_{0} > Z_{\alpha} &
\mu > \overline{X} - Z_{\alpha} \frac{\sigma}{\sqrt{ n }} &
p=1-\Phi(Z_{0})
 \\
 
H_{1}:\mu < \mu_{0} &
Z_{0} < -Z_{\alpha} &
\mu < \overline{X} + Z_{\alpha} \frac{\sigma}{\sqrt{ n }} &
p=\Phi(Z_{0})
\end{array}
\end{array}
$$

$$
\begin{array}{}
\text{HT}(X\sim N(\mu, \sigma^2=?),\ \theta=\mu)\\

\begin{array}{}
\underbrace{H_{0}: \mu=\mu_{0}}_{\text{Null Hypothesis}} &
\underbrace{t_{0}= \frac{\overline{X} - \mu_{0}}{S / \sqrt{ n }}}_{\text{Test Statistic}} &
\underbrace{t_{0} \sim t(n-1)}_{H_{0}\ \text{distribution}}\\
\end{array}\\

\begin{array}{}
H_{1}:\mu \neq \mu_{0} &
|t_{0}| > t_{\alpha/2,\,n-1} &
\mu \in \left[\overline{X} \pm t_{\alpha / 2,\,n-1} \frac{S}{\sqrt{ n }}\right] &
p=2\,t_{n-1}\left(|t_{0}|\right)
 \\


H_{1}:\mu > \mu_{0} &
t_{0} > t_{\alpha,\,n-1} &
\mu > \overline{X} - t_{\alpha,\,n-1} \frac{S}{\sqrt{ n }} &
p=t_{n-1}(t_{0})
 \\
 
H_{1}:\mu < \mu_{0} &
t_{0} < -t_{\alpha,\,n-1} &
\mu < \overline{X} + t_{\alpha,\,n-1} \frac{S}{\sqrt{ n }} &
p=1-t_{n-1}(t_{0})
\end{array}
\end{array}
$$

$$
\begin{array}{}
\text{HT}(X\sim N(\mu, \sigma^2),\ \theta=\sigma^2)\\

\begin{array}{}
\underbrace{H_{0}: \sigma^2=\sigma_{0}^2}_{\text{Null Hypothesis}} &
\underbrace{\chi_{0}^2= \frac{(n-1)S^2}{\sigma_{0}^2}}_{\text{Test Statistic}} &
\underbrace{\chi_{0}^2 \sim \chi^2(n-1)}_{H_{0}\ \text{distribution}}\\
\end{array}\\

\begin{array}{}
H_{1}:\sigma^2 \neq \sigma_{0}^2 &
\chi_{0}^2 \in \left[\chi^2_{1-\alpha/2,\,n-1},\ \chi^2_{\alpha/2,\,n-1}\right]^{C} &
\sigma^2 \in \left[\frac{(n-1)S^2}{\chi^2_{\alpha/2,\,n-1}},\ \frac{(n-1)S^2}{\chi^2_{1-\alpha/2,\,n-1}}\right] &
p=2\min\left\{\chi^2_{n-1}(\chi_{0}^2),\ 1-\chi^2_{n-1}(\chi_{0}^2)\right\}
 \\


H_{1}:\sigma^2 > \sigma_{0}^2 &
\chi_{0}^2 > \chi^2_{\alpha,\,n-1} &
\sigma^2 > \frac{(n-1)S^2}{\chi^2_{\alpha,\,n-1}} &
p=\chi^2_{n-1}(\chi_{0}^2)
 \\
 
H_{1}:\sigma^2 < \sigma_{0}^2 &
\chi_{0}^2 < \chi^2_{1-\alpha,\,n-1} &
\sigma^2 < \frac{(n-1)S^2}{\chi^2_{1-\alpha,\,n-1}} &
p=1-\chi^2_{n-1}(\chi_{0}^2)
\end{array}
\end{array}
$$

$$
\begin{array}{}
\text{HT}(X\sim \text{Bern}(p),\ \theta=p,\ q_{0}=1-p_{0})\\

\begin{array}{}
\underbrace{H_{0}: p=p_{0}}_{\text{Null Hypothesis}} &
\underbrace{Z_{0}= \frac{\hat{p} - p_{0}}{\sqrt{ \frac{p_{0}q_{0}}{n} }}}_{\text{Test Statistic}} &
\underbrace{Z_{0} \overset{\cdot}{\sim} N(0,1)}_{H_{0}\ \text{asymptotic distribution}}\\
\end{array}\\

\begin{array}{}
H_{1}:p \neq p_{0} &
|Z_{0}| > Z_{\alpha/2} &
p \in \left[\hat{p} \pm Z_{\alpha / 2} \sqrt{ \frac{p_{0}q_{0}}{n} }\right] &
p=2\left[1 - \Phi(|Z_{0}|)\right]
 \\


H_{1}:p > p_{0} &
Z_{0} > Z_{\alpha} &
p > \hat{p} - Z_{\alpha} \sqrt{ \frac{p_{0}q_{0}}{n} } &
p=1-\Phi(Z_{0})
 \\
 
H_{1}:p < p_{0} &
Z_{0} < -Z_{\alpha} &
p < \hat{p} + Z_{\alpha} \sqrt{ \frac{p_{0}q_{0}}{n} } &
p=\Phi(Z_{0})
\end{array}
\end{array}
$$

$$
\begin{array}{}
\text{HT}(X\sim N(\mu_{1}, \sigma_{1}^2),\ Y\sim N(\mu_{2}, \sigma_{2}^2),\ \theta=\mu_{1}-\mu_{2})\\

\begin{array}{}
\underbrace{H_{0}: \mu_{1}-\mu_{2}=\Delta_{0}}_{\text{Null Hypothesis}} &
\underbrace{Z_{0}= \frac{(\overline{X}-\overline{Y}) - \Delta_{0}}{\sqrt{ \frac{\sigma_{1}^2}{n_{1}} + \frac{\sigma_{2}^2}{n_{2}} }}}_{\text{Test Statistic}} &
\underbrace{Z_{0} \sim N(0,1)}_{H_{0}\ \text{distribution}}\\
\end{array}\\

\begin{array}{}
H_{1}:\mu_{1}-\mu_{2} \neq \Delta_{0} &
|Z_{0}| > Z_{\alpha/2} &
\mu_{1}-\mu_{2} \in \left[(\overline{X}-\overline{Y}) \pm Z_{\alpha / 2} \sqrt{ \frac{\sigma_{1}^2}{n_{1}} + \frac{\sigma_{2}^2}{n_{2}} }\right] &
p=2\left[1 - \Phi(|Z_{0}|)\right]
 \\


H_{1}:\mu_{1}-\mu_{2} > \Delta_{0} &
Z_{0} > Z_{\alpha} &
\mu_{1}-\mu_{2} > (\overline{X}-\overline{Y}) - Z_{\alpha} \sqrt{ \frac{\sigma_{1}^2}{n_{1}} + \frac{\sigma_{2}^2}{n_{2}} } &
p=1-\Phi(Z_{0})
 \\
 
H_{1}:\mu_{1}-\mu_{2} < \Delta_{0} &
Z_{0} < -Z_{\alpha} &
\mu_{1}-\mu_{2} < (\overline{X}-\overline{Y}) + Z_{\alpha} \sqrt{ \frac{\sigma_{1}^2}{n_{1}} + \frac{\sigma_{2}^2}{n_{2}} } &
p=\Phi(Z_{0})
\end{array}
\end{array}
$$

$$
\begin{array}{}
\text{HT}(X\sim N(\mu_{1}, \sigma_{1}^2=?),\ Y\sim N(\mu_{2}, \sigma_{2}^2=?),\ \theta=\mu_{1}-\mu_{2},\ \sigma_{1}^2=\sigma_{2}^2)\\

\begin{array}{}
\underbrace{H_{0}: \mu_{1}-\mu_{2}=\Delta_{0}}_{\text{Null Hypothesis}} &
\underbrace{t_{0}= \frac{(\overline{X}-\overline{Y}) - \Delta_{0}}{S_{p}\sqrt{ \frac{1}{n_{1}} + \frac{1}{n_{2}} }}}_{\text{Test Statistic}} &
\underbrace{S_{p}^2= \frac{(n_{1}-1)S_{1}^2 + (n_{2}-1)S_{2}^2}{n_{1}+n_{2}-2}}_{\text{Pooled Variance}} &
\underbrace{t_{0} \sim t(n_{1}+n_{2}-2)}_{H_{0}\ \text{distribution}}\\
\end{array}\\

\begin{array}{}
H_{1}:\mu_{1}-\mu_{2} \neq \Delta_{0} &
|t_{0}| > t_{\alpha/2,\,n_{1}+n_{2}-2} &
\mu_{1}-\mu_{2} \in \left[(\overline{X}-\overline{Y}) \pm t_{\alpha / 2,\,n_{1}+n_{2}-2}\, S_{p}\sqrt{ \frac{1}{n_{1}} + \frac{1}{n_{2}} }\right] &
p=2\,t_{n_{1}+n_{2}-2}\left(|t_{0}|\right)
 \\


H_{1}:\mu_{1}-\mu_{2} > \Delta_{0} &
t_{0} > t_{\alpha,\,n_{1}+n_{2}-2} &
\mu_{1}-\mu_{2} > (\overline{X}-\overline{Y}) - t_{\alpha,\,n_{1}+n_{2}-2}\, S_{p}\sqrt{ \frac{1}{n_{1}} + \frac{1}{n_{2}} } &
p=t_{n_{1}+n_{2}-2}(t_{0})
 \\
 
H_{1}:\mu_{1}-\mu_{2} < \Delta_{0} &
t_{0} < -t_{\alpha,\,n_{1}+n_{2}-2} &
\mu_{1}-\mu_{2} < (\overline{X}-\overline{Y}) + t_{\alpha,\,n_{1}+n_{2}-2}\, S_{p}\sqrt{ \frac{1}{n_{1}} + \frac{1}{n_{2}} } &
p=1-t_{n_{1}+n_{2}-2}(t_{0})
\end{array}
\end{array}
$$

$$
\begin{array}{}
\text{HT}(X\sim N(\mu_{1}, \sigma_{1}^2=?),\ Y\sim N(\mu_{2}, \sigma_{2}^2=?),\ \theta=\mu_{1}-\mu_{2},\ \sigma_{1}^2\neq\sigma_{2}^2)\\

\begin{array}{}
\underbrace{H_{0}: \mu_{1}-\mu_{2}=\Delta_{0}}_{\text{Null Hypothesis}} &
\underbrace{t_{0}= \frac{(\overline{X}-\overline{Y}) - \Delta_{0}}{\sqrt{ \frac{S_{1}^2}{n_{1}} + \frac{S_{2}^2}{n_{2}} }}}_{\text{Test Statistic}} &
\underbrace{t_{0} \approx t(\nu)}_{H_{0}\ \text{distribution}} &
\underbrace{\nu= \frac{\left(\frac{S_{1}^2}{n_{1}} + \frac{S_{2}^2}{n_{2}}\right)^2}{\frac{(S_{1}^2/n_{1})^2}{n_{1}-1} + \frac{(S_{2}^2/n_{2})^2}{n_{2}-1}}}_{\text{Degrees of Freedom}}\\
\end{array}\\

\begin{array}{}
H_{1}:\mu_{1}-\mu_{2} \neq \Delta_{0} &
|t_{0}| > t_{\alpha/2,\,\nu} &
\mu_{1}-\mu_{2} \in \left[(\overline{X}-\overline{Y}) \pm t_{\alpha / 2,\,\nu} \sqrt{ \frac{S_{1}^2}{n_{1}} + \frac{S_{2}^2}{n_{2}} }\right] &
p=2\,t_{\nu}\left(|t_{0}|\right)
 \\


H_{1}:\mu_{1}-\mu_{2} > \Delta_{0} &
t_{0} > t_{\alpha,\,\nu} &
\mu_{1}-\mu_{2} > (\overline{X}-\overline{Y}) - t_{\alpha,\,\nu} \sqrt{ \frac{S_{1}^2}{n_{1}} + \frac{S_{2}^2}{n_{2}} } &
p=t_{\nu}(t_{0})
 \\
 
H_{1}:\mu_{1}-\mu_{2} < \Delta_{0} &
t_{0} < -t_{\alpha,\,\nu} &
\mu_{1}-\mu_{2} < (\overline{X}-\overline{Y}) + t_{\alpha,\,\nu} \sqrt{ \frac{S_{1}^2}{n_{1}} + \frac{S_{2}^2}{n_{2}} } &
p=1-t_{\nu}(t_{0})
\end{array}
\end{array}
$$

$$
\begin{array}{}
\text{HT}(X\sim N(\mu_{1}, \sigma_{1}^2=?),\ Y\sim N(\mu_{2}, \sigma_{2}^2=?),\ \theta=\mu_{1}-\mu_{2})\\
d_{i}=X_{i}-Y_{i}\sim N(\mu_{d}, \sigma_{d}^2=?),\ \mu_{d}=\mu_{1}-\mu_{2}\\

\begin{array}{}
\underbrace{H_{0}: \mu_{d}=\Delta_{0}}_{\text{Null Hypothesis}} &
\underbrace{t_{0}= \frac{\overline{d} - \Delta_{0}}{S_{d} / \sqrt{ n }}}_{\text{Test Statistic}} &
\underbrace{t_{0} \sim t(n-1)}_{H_{0}\ \text{distribution}}\\
\end{array}\\

\begin{array}{}
H_{1}:\mu_{d} \neq \Delta_{0} &
|t_{0}| > t_{\alpha/2,\,n-1} &
\mu_{d} \in \left[\overline{d} \pm t_{\alpha / 2,\,n-1} \frac{S_{d}}{\sqrt{ n }}\right] &
p=2\,t_{n-1}\left(|t_{0}|\right)
 \\


H_{1}:\mu_{d} > \Delta_{0} &
t_{0} > t_{\alpha,\,n-1} &
\mu_{d} > \overline{d} - t_{\alpha,\,n-1} \frac{S_{d}}{\sqrt{ n }} &
p=t_{n-1}(t_{0})
 \\
 
H_{1}:\mu_{d} < \Delta_{0} &
t_{0} < -t_{\alpha,\,n-1} &
\mu_{d} < \overline{d} + t_{\alpha,\,n-1} \frac{S_{d}}{\sqrt{ n }} &
p=1-t_{n-1}(t_{0})
\end{array}
\end{array}
$$

$$
\begin{array}{}
\text{HT}(X\sim N(\mu_{1}, \sigma_{1}^2=?),\ Y\sim N(\mu_{2}, \sigma_{2}^2=?),\ \theta=\sigma_{1}^2/\sigma_{2}^2)\\

\begin{array}{}
\underbrace{H_{0}: \sigma_{1}^2=\sigma_{2}^2}_{\text{Null Hypothesis}} &
\underbrace{F_{0}= \frac{S_{1}^2}{S_{2}^2}}_{\text{Test Statistic}} &
\underbrace{F_{0} \sim F(n_{1}-1,\,n_{2}-1)}_{H_{0}\ \text{distribution}}\\
\end{array}\\

\begin{array}{}
H_{1}:\sigma_{1}^2 \neq \sigma_{2}^2 &
F_{0} \in \left[F_{1-\alpha/2,\,n_{1}-1,\,n_{2}-1},\ F_{\alpha/2,\,n_{1}-1,\,n_{2}-1}\right]^{C} &
\frac{\sigma_{1}^2}{\sigma_{2}^2} \in \left[\frac{S_{1}^2}{S_{2}^2}F_{1-\alpha/2,\,n_{2}-1,\,n_{1}-1},\ \frac{S_{1}^2}{S_{2}^2}F_{\alpha/2,\,n_{2}-1,\,n_{1}-1}\right]
 \\


H_{1}:\sigma_{1}^2 > \sigma_{2}^2 &
F_{0} > F_{\alpha,\,n_{1}-1,\,n_{2}-1} &
\frac{\sigma_{1}^2}{\sigma_{2}^2} > \frac{S_{1}^2}{S_{2}^2}F_{1-\alpha,\,n_{2}-1,\,n_{1}-1}
 \\
 
H_{1}:\sigma_{1}^2 < \sigma_{2}^2 &
F_{0} < F_{1-\alpha,\,n_{1}-1,\,n_{2}-1} &
\frac{\sigma_{1}^2}{\sigma_{2}^2} < \frac{S_{1}^2}{S_{2}^2}F_{\alpha,\,n_{2}-1,\,n_{1}-1}
\end{array}
\end{array}
$$

$$
\begin{array}{}
\text{HT}(X\sim \text{Bern}(p_{1}),\ Y\sim \text{Bern}(p_{2}),\ \theta=p_{1}-p_{2})\\
\hat{p}_{1}=\frac{X_{1}}{n_{1}},\ \hat{p}_{2}=\frac{X_{2}}{n_{2}},\ X_{1}=\sum_{i=1}^{n_{1}}X_{i},\ X_{2}=\sum_{i=1}^{n_{2}}Y_{i}\\
\hat{q}=1-\hat{p}\\

\begin{array}{}
\underbrace{H_{0}: p_{1}=p_{2}}_{\text{Null Hypothesis}} &
\underbrace{Z_{0}= \frac{\hat{p}_{1} - \hat{p}_{2}}{\sqrt{ \hat{p}\hat{q}\left(\frac{1}{n_{1}} + \frac{1}{n_{2}}\right) }}}_{\text{Test Statistic}} &
\underbrace{\hat{p}= \frac{X_{1}+X_{2}}{n_{1}+n_{2}}}_{\text{Pooled Proportion}} &
\underbrace{Z_{0} \overset{\cdot}{\sim} N(0,1)}_{H_{0}\ \text{asymptotic distribution}}\\
\end{array}\\

\begin{array}{}
H_{1}:p_{1} \neq p_{2} &
|Z_{0}| > Z_{\alpha/2} &
p_{1}-p_{2} \in \left[(\hat{p}_{1}-\hat{p}_{2}) \pm Z_{\alpha / 2} \sqrt{ \hat{p}\hat{q}\left(\frac{1}{n_{1}} + \frac{1}{n_{2}}\right) }\right] &
p=2\left[1 - \Phi(|Z_{0}|)\right]
 \\


H_{1}:p_{1} > p_{2} &
Z_{0} > Z_{\alpha} &
p_{1}-p_{2} > (\hat{p}_{1}-\hat{p}_{2}) - Z_{\alpha} \sqrt{ \hat{p}\hat{q}\left(\frac{1}{n_{1}} + \frac{1}{n_{2}}\right) } &
p=1-\Phi(Z_{0})
 \\
 
H_{1}:p_{1} < p_{2} &
Z_{0} < -Z_{\alpha} &
p_{1}-p_{2} < (\hat{p}_{1}-\hat{p}_{2}) + Z_{\alpha} \sqrt{ \hat{p}\hat{q}\left(\frac{1}{n_{1}} + \frac{1}{n_{2}}\right) } &
p=\Phi(Z_{0})
\end{array}
\end{array}
$$


# ANOVA
![[ANOVA]]
