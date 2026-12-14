---
date: 2026-12-13
---
In [[Statistics]], ANOVA (***AN**alysis **O**f **VA**riance*) is a [[Hypothesis Testing|Hypothesis Test]] of whether the mean parameters of multiple treatment populations are all equal, using a single test. It does this by testing whether the intertreatment variance is different from the intratreatment variance, where intertreatment variance proxies the variance of the unknown $\mu_{i}$'s and intratreatment variance proxies the overall population variance.
$$
\begin{array}{}
\begin{cases}
H_{0}:\forall \mu_{\{ 1..a \}}=\mu\\
H_{1}:\exists\mu_{\{ 1..a \}}\not=\mu\\
\end{cases} &
\text{or} &
\begin{cases}
H_{0}: \forall\tau_{\{ 1..a \}} = 0
\\
H_{1}: \exists \tau_{\{ 1..a \}} \neq 0 
\end{cases}\\
\text{where}\ \mu=\text{avg}\ \mu_{\{ 1..a \}}
&& \text{where } \mu_{i} = \mu + \tau_{i}
\end{array}
$$

The motivation for ANOVA is that without it, comparing $a$ treatments requires $C(a,2)=\frac{1}{2}a(a-1)$ hypothesis tests, e.g. $a=100$ would require you to do 4,950 tests. Yikes. $O(a^2)$.

Let's introduce the example that we will be using.

> *Q: Is Hardwood Concentration an important factor in improving Tensile Strength?*

$$
\text{Tensile Strength of Paper (psi)}\\
\begin{array}{c|cccccc|cc}
\text{Hardwood} & & \rlap{\textbf{Observations}} & & & & & & \\
\text{Conc. }(\%) & 1 & 2 & 3 & 4 & 5 & 6 & \text{Totals} & \text{Averages} \\
\hline
5 & 7 & 8 & 15 & 11 & 9 & 10 & 60 & 10.00 \\
10 & 12 & 17 & 13 & 18 & 19 & 15 & 94 & 15.67 \\
15 & 14 & 18 & 19 & 17 & 16 & 18 & 102 & 17.00 \\
20 & 19 & 25 & 22 & 23 & 18 & 20 & 127 & 21.17 \\
\hline
 & & & & & & & 383 & 15.96
\end{array}
$$

When we do ANOVA, we are looking at a *Factor* of interest. In this case, Hardwood Concentration. Different factor scenarios are called *Treatments*, e.g. 5%, 10%, etc. are all different treatments for the factor of hardwood concentration. For every treatment, we collect multiple *Observations*. Each particular observation is a *Replicate*.

The general form of a single factor experiment is

$$
\begin{array}{c|cccc|cc}
\text{Treatment} & \rlap{\text{Observations}} & & & & \text{Totals} & \text{Averages} \\
 & 1 & 2 & \cdots & n & & \\
\hline
1 & y_{11} & y_{12} & \cdots & y_{1n} & y_{1\cdot} & \bar{y}_{1\cdot} \\
2 & y_{21} & y_{22} & \cdots & y_{2n} & y_{2\cdot} & \bar{y}_{2\cdot} \\
\vdots & \vdots & \vdots & \ddots & \vdots & \vdots & \vdots \\
a & y_{a1} & y_{a2} & \cdots & y_{an} & y_{a\cdot} & \bar{y}_{a\cdot} \\
\hline
 & & & & & y_{\cdot\cdot} & \bar{y}_{\cdot\cdot}
\end{array}
$$

* where $i \in \{ 1..a \}$ indexes the treatments (particular factor levels)
* where $j \in \{ 1..n \}$ indexes the replicates (particular observations)
* where $N = an$ is the global replicate total
* where $y_{ij}$ is the is the $i^\text{th}$ treatment's $j^\text{th}$ replicate
* where $\displaystyle y_{i\cdot}=\sum_{j=1}^n y_{ij}$ is the total for the $i^\text{th}$ treatment
* where $\displaystyle y_{\cdot \cdot} = \sum^a_{i=1} \sum^n_{j=1} y_{ij}$ is the grand total
* where $\overline{y}_{i\cdot} = \displaystyle\frac{y_{i\cdot}.}{n}$ is the average for the $i^\text{th}$ treatment
	* where $\mu_{i}$ is the treatment mean parameter, and $\overline{y}_{i\cdot} = \hat{\mu}_{i}$
* where $\overline{y}_{\cdot\cdot} = \displaystyle\frac{y_{\cdot\cdot}}{N}$ is the grand average
	* where $\mu$ is the overall mean parameter, and $\overline{y}_{\cdot\cdot} = \hat{\mu}$

When we do ANOVA, we can think imagine the setup like that of a [[Linear Regression]], but with only a 1D fit, meaning slope is 0. Each $\tau_{i}$ yields its $\mu_i$ against $\mu$. ANOVA asks whether the horizontal $\mu_{i}$ lines explain the data better than the single horizontal $\mu$ line explains the data.

```tikz
\begin{document}
\begin{tikzpicture}[x=1.3cm, y=0.36cm, scale=0.5, transform shape]
  % frame and ticks
  \draw[thick] (0,6) rectangle (7,26);
  \foreach \x in {0,...,7} \draw (\x,6) -- ++(0,3pt) node[below=4pt, font=\scriptsize] {\x};
  \foreach \y in {6,8,...,24} \draw (0,\y) -- ++(3pt,0) node[left=4pt, font=\scriptsize] {\y};
   % treatment means
  \draw[blue, thick] (0,9) -- (7,9);
  \node[blue] at (-0.6,9) {$\mu_1$};
  \draw[green!50!black, thick] (0,15.8) -- (7,15.8);
  \node[green!50!black] at (-0.6,15.8) {$\mu_2$};
  \draw[red, thick] (0,18.3) -- (7,18.3);
  \node[red] at (-0.6,18.3) {$\mu_3$};
  \draw[orange, thick] (0,23) -- (7,23);
  \node[orange] at (-0.6,23) {$\mu_4$}; 
  % overall mean
  \draw[dashed] (0,16.25) -- (7,16.25) node[right] {$\mu$ overall mean};
  % treatment 1: dots
  \foreach \x/\y in {1/7, 2/8, 3/15, 4/11, 5/9, 6/10}
    \fill[blue] (\x,\y) circle (2pt);
  % treatment 2: crosses
  \foreach \x/\y in {1/12, 2/17, 3/13, 4/18, 5/19, 6/15}
    \draw[green!50!black, thick] (\x,\y) ++(-2.5pt,-2.5pt) -- ++(5pt,5pt) ++(-5pt,0) -- ++(5pt,-5pt);
  % treatment 3: squares
  \foreach \x/\y in {1/14, 2/18, 3/19, 4/17, 5/16, 6/18}
    \fill[red] (\x,\y) ++(-2.5pt,-2.5pt) rectangle ++(5pt,5pt);
  % treatment 4: diamonds
  \foreach \x/\y in {1/19, 2/25, 3/22, 4/23, 5/18, 6/20}
    \fill[orange] (\x,\y) ++(0,3.5pt) -- ++(3pt,-3.5pt) -- ++(-3pt,-3.5pt) -- ++(-3pt,3.5pt) -- cycle;
  % annotations (treatment 1)
  \draw[<->, blue] (1.03,7.2) -- (1.03,9);
  \node[left, text=blue] at (1,8) {$\varepsilon_{11}$};
  \draw[<->, blue] (6.65,9) -- node[left, text=blue] {$\tau_1$} (6.65,16.25);
  \draw[->, blue] (1.45,4) node[below, text=blue] {$y_{11}$} -- (1.05,6.8);
  % reserve space for the mu label
  \path (7.6,16.25);
\end{tikzpicture}
\end{document}
```
$$
y_{ij} = \mu_{i} + \epsilon_{ij} = \mu + \tau_{i} + \epsilon_{ij}
$$
* where $\epsilon_{ij} \sim\text{NID}(0,\sigma^2)$
	* explicitly, $\forall i,j \in \{ 1..a \}, \sigma^2_{i}= \sigma^2_{j}$
* where $\displaystyle \sum^a_{i=1}\tau_{i}=0$


We don't actually know any of the $\mu_{i}$'s, all we have is a observational sample distribution for each treatment. I will reiterate that without ANOVA, we would have to do a t test for every pair of $\mu_{i}$'s, and only after all of them fail to reject their own $H_{0}$ can we say that there is insufficient evidence to suggest that the statement $\forall \mu_{\{ 1..a \}}=\mu$ is false. 

```tikz
\begin{document}
\begin{tikzpicture}[x=1.3cm, y=0.36cm, scale=0.5, transform shape]
  % frame and ticks
  \draw[thick] (0,6) rectangle (7,26);
  \foreach \x in {0,...,7} \draw (\x,6) -- ++(0,3pt) node[below=4pt, font=\scriptsize] {\x};
  \foreach \y in {6,8,...,24} \draw (0,\y) -- ++(3pt,0) node[left=4pt, font=\scriptsize] {\y};
  % treatment averages
  \draw[blue, thick] (0,10) -- (7,10);
  \node[blue] at (-0.7,10) {$\bar{y}_{1\cdot}$};
  \draw[green!50!black, thick] (0,15.67) -- (7,15.67);
  \node[green!50!black] at (-0.7,15.67) {$\bar{y}_{2\cdot}$};
  \draw[red, thick] (0,17) -- (7,17);
  \node[red] at (-0.7,17) {$\bar{y}_{3\cdot}$};
  \draw[orange, thick] (0,21.17) -- (7,21.17);
  \node[orange] at (-0.7,21.17) {$\bar{y}_{4\cdot}$};
  % grand average
  \draw[dashed] (0,15.96) -- (7,15.96) node[right] {$\bar{y}_{\cdot\cdot}$ grand average};
  % treatment 1: dots
  \foreach \x/\y in {1/7, 2/8, 3/15, 4/11, 5/9, 6/10}
    \fill[blue] (\x,\y) circle (2pt);
  % treatment 2: crosses
  \foreach \x/\y in {1/12, 2/17, 3/13, 4/18, 5/19, 6/15}
    \draw[green!50!black, thick] (\x,\y) ++(-2.5pt,-2.5pt) -- ++(5pt,5pt) ++(-5pt,0) -- ++(5pt,-5pt);
  % treatment 3: squares
  \foreach \x/\y in {1/14, 2/18, 3/19, 4/17, 5/16, 6/18}
    \fill[red] (\x,\y) ++(-2.5pt,-2.5pt) rectangle ++(5pt,5pt);
  % treatment 4: diamonds
  \foreach \x/\y in {1/19, 2/25, 3/22, 4/23, 5/18, 6/20}
    \fill[orange] (\x,\y) ++(0,3.5pt) -- ++(3pt,-3.5pt) -- ++(-3pt,-3.5pt) -- ++(-3pt,3.5pt) -- cycle;
  % annotations (treatment 1)
  \draw[<->, blue] (1.03,7.2) -- (1.03,10);
  \node[left, text=blue] at (1,8.5) {$\hat{\varepsilon}_{11}$};
  \draw[<->, blue] (6.65,10) -- node[left, text=blue] {$\hat{\tau}_1$} (6.65,15.96);
  \draw[->, blue] (1.45,4) node[below, text=blue] {$y_{11}$} -- (1.05,6.8);
  % reserve space for the grand average label
  \path (10,15.96);
\end{tikzpicture}
\end{document}
```

With ANOVA, we are able to just do a single F test that achieves the same goal of testing whether all the parameter means are the same, but by comparing intertreatment and intratreatment variation. 
$$
\begin{aligned}
SS_{T} &= \sum^a_{i=1} \sum^n_{j=1} (y_{ij} - \overline{y}_{\cdot \cdot})^2
	        && \text{Total Variation}\\
SS_{B} &= \sum^a_{i=1} \sum^n_{j=1} (\overline{y}_{i\cdot} - \overline{y}_{\cdot \cdot})^2
			&& \text{Intertreatment Variation}\\
SS_{W} &= \sum^a_{i=1} \sum^n_{j=1} (y_{ij} - \overline{y}_{i \cdot})^2
			&& \text{Intratreatment Variation}\\
SS_{T} &= SS_{B} + SS_{W}
\end{aligned}
$$

* Intertreatment variation (**B**etween) measures the variation between treatment averages and the global average. It measures the variation of treatments from each other.
* Intratreatment variation (**W**ithin) measures the variation between each replicate and its treatment average. It measures the variation of replicates within the same treatment against each other.
The idea is that if all the $\mu_{i}$'s are the same, then the variation within each treatment and between different treatments should not be different beyond a statistically insignificant margin.
```tikz
\begin{document}
\begin{tikzpicture}[x=1.3cm, y=0.36cm, scale=0.6, transform shape]
  % ===== LEFT: within treatments =====
  \begin{scope}
    \draw[thin] (0,6) rectangle (7,26);
    \foreach \x in {1,...,6} \draw (\x,6) -- ++(0,3pt) node[below=4pt, font=\scriptsize] {\x};
    \foreach \y in {6,8,...,24} \draw (0,\y) -- ++(3pt,0) node[left=4pt, font=\scriptsize] {\y};
    \node[above] at (3.5,26) {$SS_W$};
    \draw[blue, thick] (0,10) -- (7,10);
    \node[blue] at (-0.7,10) {$\bar{y}_{1\cdot}$};
    \draw[green!50!black, thick] (0,15.67) -- (7,15.67);
    \node[green!50!black] at (-0.7,15.67) {$\bar{y}_{2\cdot}$};
    \draw[red, thick] (0,17) -- (7,17);
    \node[red] at (-0.7,17) {$\bar{y}_{3\cdot}$};
    \draw[orange, thick] (0,21.17) -- (7,21.17);
    \node[orange] at (-0.7,21.17) {$\bar{y}_{4\cdot}$};
    \draw[dashed] (0,15.96) -- (7,15.96) node[right] {$\bar{y}_{\cdot\cdot}$};
    % dotted squares
    \filldraw[draw=blue, fill=blue, fill opacity=0.15, thin, densely dotted] (0.76,10) rectangle (1.591,7);
    \filldraw[draw=blue, fill=blue, fill opacity=0.15, thin, densely dotted] (1.76,10) rectangle (2.314,8);
    \filldraw[draw=blue, fill=blue, fill opacity=0.15, thin, densely dotted] (2.76,10) rectangle (4.145,15);
    \filldraw[draw=blue, fill=blue, fill opacity=0.15, thin, densely dotted] (3.76,10) rectangle (4.037,11);
    \filldraw[draw=blue, fill=blue, fill opacity=0.15, thin, densely dotted] (4.76,10) rectangle (5.037,9);
    \filldraw[draw=green!50!black, fill=green!50!black, fill opacity=0.15, thin, densely dotted] (0.92,15.67) rectangle (1.936,12);
    \filldraw[draw=green!50!black, fill=green!50!black, fill opacity=0.15, thin, densely dotted] (1.92,15.67) rectangle (2.288,17);
    \filldraw[draw=green!50!black, fill=green!50!black, fill opacity=0.15, thin, densely dotted] (2.92,15.67) rectangle (3.659,13);
    \filldraw[draw=green!50!black, fill=green!50!black, fill opacity=0.15, thin, densely dotted] (3.92,15.67) rectangle (4.565,18);
    \filldraw[draw=green!50!black, fill=green!50!black, fill opacity=0.15, thin, densely dotted] (4.92,15.67) rectangle (5.842,19);
    \filldraw[draw=green!50!black, fill=green!50!black, fill opacity=0.15, thin, densely dotted] (5.92,15.67) rectangle (6.106,15);
    \filldraw[draw=red, fill=red, fill opacity=0.15, thin, densely dotted] (1.08,17) rectangle (1.911,14);
    \filldraw[draw=red, fill=red, fill opacity=0.15, thin, densely dotted] (2.08,17) rectangle (2.357,18);
    \filldraw[draw=red, fill=red, fill opacity=0.15, thin, densely dotted] (3.08,17) rectangle (3.634,19);
    \filldraw[draw=red, fill=red, fill opacity=0.15, thin, densely dotted] (5.08,17) rectangle (5.357,16);
    \filldraw[draw=red, fill=red, fill opacity=0.15, thin, densely dotted] (6.08,17) rectangle (6.357,18);
    \filldraw[draw=orange, fill=orange, fill opacity=0.15, thin, densely dotted] (1.24,21.17) rectangle (1.841,19);
    \filldraw[draw=orange, fill=orange, fill opacity=0.15, thin, densely dotted] (2.24,21.17) rectangle (3.301,25);
    \filldraw[draw=orange, fill=orange, fill opacity=0.15, thin, densely dotted] (3.24,21.17) rectangle (3.470,22);
    \filldraw[draw=orange, fill=orange, fill opacity=0.15, thin, densely dotted] (4.24,21.17) rectangle (4.747,23);
    \filldraw[draw=orange, fill=orange, fill opacity=0.15, thin, densely dotted] (5.24,21.17) rectangle (6.118,18);
    \filldraw[draw=orange, fill=orange, fill opacity=0.15, thin, densely dotted] (6.24,21.17) rectangle (6.564,20);
    \foreach \x/\y in {0.76/7, 1.76/8, 2.76/15, 3.76/11, 4.76/9, 5.76/10}
      \draw[blue, thin] (\x,\y) -- (\x,10);
    \foreach \x/\y in {0.76/7, 1.76/8, 2.76/15, 3.76/11, 4.76/9, 5.76/10}
      \fill[blue] (\x,\y) circle (2pt);
    \foreach \x/\y in {0.92/12, 1.92/17, 2.92/13, 3.92/18, 4.92/19, 5.92/15}
      \draw[green!50!black, thin] (\x,\y) -- (\x,15.67);
    \foreach \x/\y in {0.92/12, 1.92/17, 2.92/13, 3.92/18, 4.92/19, 5.92/15}
      \draw[green!50!black, thick] (\x,\y) ++(-2.5pt,-2.5pt) -- ++(5pt,5pt) ++(-5pt,0) -- ++(5pt,-5pt);
    \foreach \x/\y in {1.08/14, 2.08/18, 3.08/19, 4.08/17, 5.08/16, 6.08/18}
      \draw[red, thin] (\x,\y) -- (\x,17);
    \foreach \x/\y in {1.08/14, 2.08/18, 3.08/19, 4.08/17, 5.08/16, 6.08/18}
      \fill[red] (\x,\y) ++(-2.5pt,-2.5pt) rectangle ++(5pt,5pt);
    \foreach \x/\y in {1.24/19, 2.24/25, 3.24/22, 4.24/23, 5.24/18, 6.24/20}
      \draw[orange, thin] (\x,\y) -- (\x,21.17);
    \foreach \x/\y in {1.24/19, 2.24/25, 3.24/22, 4.24/23, 5.24/18, 6.24/20}
      \fill[orange] (\x,\y) ++(0,3.5pt) -- ++(3pt,-3.5pt) -- ++(-3pt,-3.5pt) -- ++(-3pt,3.5pt) -- cycle;
  \end{scope}
  % ===== RIGHT: between treatments =====
  \begin{scope}[shift={(0,-26)}]
    \draw[thin] (0,6) rectangle (7,26);
    \foreach \x in {1,...,6} \draw (\x,6) -- ++(0,3pt) node[below=4pt, font=\scriptsize] {\x};
    \foreach \y in {6,8,...,24} \draw (0,\y) -- ++(3pt,0) node[left=4pt, font=\scriptsize] {\y};
    \node[above] at (3.5,26) {$SS_B$};
    \foreach \x/\y in {0.76/7, 1.76/8, 2.76/15, 3.76/11, 4.76/9, 5.76/10}
      \fill[blue!35] (\x,\y) circle (2pt);
    \foreach \x/\y in {0.92/12, 1.92/17, 2.92/13, 3.92/18, 4.92/19, 5.92/15}
      \draw[green!50!black!35, thick] (\x,\y) ++(-2.5pt,-2.5pt) -- ++(5pt,5pt) ++(-5pt,0) -- ++(5pt,-5pt);
    \foreach \x/\y in {1.08/14, 2.08/18, 3.08/19, 4.08/17, 5.08/16, 6.08/18}
      \fill[red!35] (\x,\y) ++(-2.5pt,-2.5pt) rectangle ++(5pt,5pt);
    \foreach \x/\y in {1.24/19, 2.24/25, 3.24/22, 4.24/23, 5.24/18, 6.24/20}
      \fill[orange!35] (\x,\y) ++(0,3.5pt) -- ++(3pt,-3.5pt) -- ++(-3pt,-3.5pt) -- ++(-3pt,3.5pt) -- cycle;
    \draw[blue, thick] (0,10) -- (7,10);
    \node[blue] at (-0.7,10) {$\bar{y}_{1\cdot}$};
    \draw[green!50!black, thick] (0,15.67) -- (7,15.67);
    \node[green!50!black] at (-0.7,15.67) {$\bar{y}_{2\cdot}$};
    \draw[red, thick] (0,17) -- (7,17);
    \node[red] at (-0.7,17) {$\bar{y}_{3\cdot}$};
    \draw[orange, thick] (0,21.17) -- (7,21.17);
    \node[orange] at (-0.7,21.17) {$\bar{y}_{4\cdot}$};
    \draw[dashed] (0,15.96) -- (7,15.96) node[right] {$\bar{y}_{\cdot\cdot}$};
    % dotted squares
    \filldraw[draw=blue, fill=blue, fill opacity=0.15, thin, densely dotted] (1.5,15.96) rectangle (3.150,10);
    \filldraw[draw=green!50!black, fill=green!50!black, fill opacity=0.15, thin, densely dotted] (2.5,15.96) rectangle (2.580,15.67);
    \filldraw[draw=red, fill=red, fill opacity=0.15, thin, densely dotted] (4.5,15.96) rectangle (4.788,17);
    \filldraw[draw=orange, fill=orange, fill opacity=0.15, thin, densely dotted] (5.5,15.96) rectangle (6.943,21.17);
    \draw[<->, blue, thin] (1.5,15.96) -- node[right] {$\hat{\tau}_{1}$} (1.5,10);
    \draw[green!50!black, thin] (2.5,15.96) -- (2.5,15.67);
    \node[green!50!black, below] at (2.5,15.67) {$\hat{\tau}_{2}$};
    \draw[red, thin] (4.5,15.96) -- (4.5,17);
    \node[red, above] at (4.5,17) {$\hat{\tau}_{3}$};
    \draw[<->, orange, thin] (5.5,15.96) -- node[right] {$\hat{\tau}_{4}$} (5.5,21.17);
  \end{scope}
\end{tikzpicture}
\end{document}
```

* Intertreatment variation has several closely related measures
	* $\sigma^2_{B}$ population variance
	* $SS_{B}$ sample sum of squared residuals
	* $S^2_{B}$ sample variance
	* $MS_{B}$ mean squared residuals
	* $S^2_{B} = MS_{B}=\hat{\sigma}^2_{B} = SS_{B}/\nu_{B}$
* Intratreatment variation has several closely related measures
	* $\sigma^2_{W}$ population variance
	* $SS_{W}$ sample sum of squared residuals
	* $S^2_{W}$ sample variance
	* $MS_{W}$ mean squared residuals
	* $S^2_{W} = MS_{W}=\hat{\sigma}^2_{W} = SS_{W}/\nu_{W}$

In short, we test $H_{0}:\sigma^2_{B} = \sigma^2_{W}$ which allows us to reject $\forall \mu_{\{ 1..a \}}=\mu$ by doing a hypothesis test with $\displaystyle F_{0} = \frac{S^2_{B}}{S^2_{W}}$, where $F_{0}>F_{\alpha,a-1,a(n-1)} \implies\text{Rej}\ H_{0}$

Specifically the critical value is
$$
\Large F_{\alpha,\nu_{B}, \nu_{W}} 
= F_{\alpha, a-1, a(n-1)} 
= F_{\alpha, a-1, N-a} 
$$

When you actually want to calculate $F_{0}$ the following is easiest
$$
\begin{aligned}
F_{0} &= \frac{SS_{B}/(a-1)}{SS_{W}/(a(n-1))}\\
SS_{T} &= \left(\sum^a_{i=1} \sum^n_{j=1} y^2_{ij}\right) - \frac{y^2_{\cdot \cdot}}{N} \\
SS_{B}&=\sum^a_{i=1} \left( \frac{y^2_{i\cdot}}{n}\right) - \frac{y^2_{\cdot \cdot}}{N}\\
SS_{T} &= SS_{B} + SS_{W} \implies SS_{W}=SS_{T}-SS_{B}\\

F_{0} &= \frac{\displaystyle \frac{1}{a-1}\left(\sum^a_{i=1} \left( \frac{y^2_{i\cdot}}{n}\right) - \frac{y^2_{\cdot \cdot}}{N}\right)}
{\displaystyle
\frac{1}{a(n-1)}
\left(
\left(\sum^a_{i=1} \sum^n_{j=1} y^2_{ij}\right) - \frac{y^2_{\cdot \cdot}}{N} - \left(\sum^a_{i=1} \left( \frac{y^2_{i\cdot}}{n}\right) - \frac{y^2_{\cdot \cdot}}{N}\right)
\right)
}\\
\end{aligned}
$$

Constructing a table like this can be helpful too.
$$
\begin{array}{c|cccc}
\text{Source of} &&&&\\
\text{Variation} & SS & df & MS & F_{0}\\
\hline{}
\text{Treatments}\ (B) & SS_{\text{tr}} & a-1 & MS_{\text{tr}} & MS_{\text{tr}}/MS_{\text{err}}\\
\text{Error}\ (W) & SS_{\text{err}} & a(n-1) & MS_{\text{err}} & \xcancel{}\\
\text{Total} & SS_{\text{total}} & N-1 & \xcancel{} & \xcancel{}\\
\end{array}
$$

ANOVA Treatment Mean Confidence Interval

$$
\mu_{i} \in \overline{y}_{i \cdot} \pm t_{\alpha / 2, a(n-1)} \sqrt{ \frac{S^2_{W}}{n}}
$$
# Unbalanced Experiment ANOVA
Everything is pretty much the same except
* $\nu_{W}: a(n-1) \longrightarrow N-a$
* $\nu_{T}: an-1 \longrightarrow N-1$
* $\displaystyle SS_{B}: \sum^a_{i=1} \left( \frac{y^2_{i\cdot}}{n}\right) - \frac{y^2_{\cdot \cdot}}{N} \longrightarrow \sum^a_{i=1} \left( \frac{y^2_{i\cdot}}{n_{i}}\right) - \frac{y^2_{\cdot \cdot}}{N}$
* $\displaystyle SS_{T}: \left(\sum^a_{i=1} \sum^n_{j=1}y^2_{ij}\right) - \frac{y^2_{\cdot \cdot}}{N} \longrightarrow \left(\sum^a_{i=1} \sum^{n_{i}}_{j=1} y^2_{ij}\right) - \frac{y^2_{\cdot \cdot}}{N}$

$$
\begin{aligned}
\mu_{i} - \mu_{j} &\in \overline{y}_{i \cdot} - \overline{y}_{j \cdot} \pm \text{LSD}\\
\text{LSD} &= t_{\alpha / 2, a(n-1)} \sqrt{ S^2_{W} \left(\frac{1}{n_{i}} + \frac{1}{n_{j}} \right)}\\
n_{i} = n_{j} = n \implies \text{LSD} &= t_{\alpha / 2, a(n-1)} \sqrt{ \frac{2S^2_{W}}{n} }
\end{aligned}
$$
$$
T_{0}=\frac{(\overline{y}_{i \cdot} - \overline{y}_{j \cdot}) - (\mu_{i} - \mu_{j})}{\sqrt{ S^2_{W} \left( \frac{1}{n_{i}} + \frac{1}{n_{j}}\right)}}
$$
$$
\begin{aligned}
\text{Rej}\ H_{0} &\iff |T_{0}| \geq t_{\alpha / 2, N-a}\\
&\iff |\overline{y}_{i \cdot} - \overline{y}_{j \cdot}| \geq \text{LSD}
\end{aligned}
$$

