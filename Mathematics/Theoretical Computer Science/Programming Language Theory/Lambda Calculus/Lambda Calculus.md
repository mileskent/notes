---
date: 2026-01-22
---
Lambda Calculus is a mathematical system for formally expressing the essence of computation, through [[Function Abstraction]] and [[Function Application]]. Specifically it is [[Turing Complete]] in its untyped form.

It comes in two flavors, typed and untyped.

# Syntax
There are only three kinds of [[Lambda Expression|expressions]], plus parenthesized expressions $(e)$.
* Variables: $x, y, z, w, \dots$
* Abstraction: $\lambda x.\,e$
* Application: $e_1\ e_2$


![[Function Abstraction]]

![[Function Application]]

# Binding
* An *occurrence* is a location of a subterm in a term
* $\lambda x.\,e$ is a *binding* of $x$ in $e$
* The *scope* of the binding is all of $e$, except subterms of the form $\lambda x.\,e'$ (the same $x$)
* A [[Bound Variable|bound occurrence]] is an occurrence of $x$ in $\lambda x.\,e$
* A *free occurrence* is one that is not bound
* The [[Free Variable|free variables]] of a term are the variables that have free occurrences in it

> [!example]- Example
> Which occurrences are free, and what binds the others?
> $$
> (\lambda x.\ y\ \lambda y.\ y\ (\lambda x.\ x\ y)\ x)\ x
> $$
>
> > [!success]- Answer
> > $$
> > (\lambda 1.\ 2\ \lambda 3.\ 3\ (\lambda 4.\ 4\ 3)\ 1)\ 5
> > $$
> > 2 and 5 are free.

# Alpha Conversion
[[Alpha Conversion]] is just valid variable renaming. Valid meaning that it does not change the semantics of the expression.
$$
\lambda x.\,e \xrightarrow{\alpha} \lambda y.\,(e[y/x])
$$
e.g. 
 $$
 \lambda x.\,(\lambda y.\,y)\ x \xrightarrow{\alpha} \lambda y.\,(\lambda y.\,y)\ y
 $$
# Congruence
A relation $\sim$ on lambda terms is a *congruence* if it is an enquivalence of interchangable terms.

## Alpha Equivalence
*$\alpha$ equivalence* is congruence via $\alpha$ conversion

# Substitution
$P[N/x]$ means replace every free occurrence of $x$ in $P$ by $N$. 

$$
\begin{aligned}
x[N/x] &= N\\
y[N/x] &= y && y \ne x\\
(e_1\ e_2)[N/x] &= (e_1[N/x])\ (e_2[N/x])\\
(\lambda x.\,e)[N/x] &= \lambda x.\,e\\
(\lambda y.\,e)[N/x] &= \lambda y.\,(e[N/x]) && y \ne x \text{ and } y \text{ not free in } N
\end{aligned}
$$

# Beta Reduction
[[Beta Reduction]] is the essence of computation in lambda calculus. It is usually defined on $\alpha$-equivalence classes of terms.
$$
(\lambda x.\,P)\ N \xrightarrow{\beta} P[N/x]
$$

> [!example]- Examples
> $$
> (\lambda z.\,(\lambda x.\,x\ y)\ z)\ (\lambda y.\,y\ z)
> $$
>
> > [!success]- Answer
> > $$
> > \begin{aligned}
> > &\xrightarrow{\beta} (\lambda x.\,x\ y)\ (\lambda y.\,y\ z)\\
> > &\xrightarrow{\beta} (\lambda y.\,y\ z)\ y\\
> > &\xrightarrow{\beta} y\ z
> > \end{aligned}
> > $$
>
> $$
> (\lambda x.\,x\ x)\ (\lambda x.\,x\ x)
> $$
>
> > [!success]- Answer
> > It reduces to itself forever.
> > $$
> > (\lambda x.\,x\ x)\ (\lambda x.\,x\ x) \xrightarrow{\beta} (\lambda x.\,x\ x)\ (\lambda x.\,x\ x) \xrightarrow{\beta} \dots
> > $$

## Order of Evaluation
* Not all terms reduce to a normal form
* Not all reduction strategies produce a normal form if one exists
* Lazy evaluation is more likely to terminate than eager evaluation
* The two may or may not reach the same normal form

### Lazy Evaluation
* Always reduce the left-most application in a top-most series of applications. Do not reduce inside an abstraction
* Stop when the term is not an application, or the left-most application is not an application of an abstraction to a term

### Eager Evaluation
1. Eagerly reduce the left of the top application to an abstraction
2. Then eagerly reduce the argument
3. Then $\beta$-reduce the application

### Transition Semantics
Both reduce the function part:
$$
\frac{E \to E''}{E\ E' \to E''\ E'}
$$

Lazy:
$$
(\lambda x.\,E)\ E' \to E[E'/x]
$$

Eager, where the value $V$ is a variable or an abstraction:
$$
\frac{E' \to E''}{(\lambda x.\,E)\ E' \to (\lambda x.\,E)\ E''} \qquad (\lambda x.\,E)\ V \to E[V/x]
$$

> [!example]- Examples
> Evaluate lazily and eagerly.
> $$
> (\lambda z.\,\lambda x.\,x)\ ((\lambda y.\,y\ y)\ (\lambda y.\,y\ y))
> $$
>
> > [!success]- Answer
> > Lazy discards the argument without evaluating it.
> > $$
> > \to \lambda x.\,x
> > $$
> > Eager reduces the argument first, which reduces to itself, so it never terminates.
> > $$
> > \to (\lambda z.\,\lambda x.\,x)\ ((\lambda y.\,y\ y)\ (\lambda y.\,y\ y)) \to \dots
> > $$
>
> $$
> (\lambda x.\,x\ x)\ ((\lambda y.\,y\ y)\ (\lambda z.\,z))
> $$
>
> > [!success]- Answer
> > Lazy:
> > $$
> > \begin{aligned}
> > &\to ((\lambda y.\,y\ y)\ (\lambda z.\,z))\ ((\lambda y.\,y\ y)\ (\lambda z.\,z))\\
> > &\to ((\lambda z.\,z)\ (\lambda z.\,z))\ ((\lambda y.\,y\ y)\ (\lambda z.\,z))\\
> > &\to (\lambda z.\,z)\ ((\lambda y.\,y\ y)\ (\lambda z.\,z))\\
> > &\to (\lambda y.\,y\ y)\ (\lambda z.\,z)\\
> > &\to (\lambda z.\,z)\ (\lambda z.\,z)\\
> > &\to \lambda z.\,z
> > \end{aligned}
> > $$
> > Eager:
> > $$
> > \begin{aligned}
> > &\to (\lambda x.\,x\ x)\ ((\lambda z.\,z)\ (\lambda z.\,z))\\
> > &\to (\lambda x.\,x\ x)\ (\lambda z.\,z)\\
> > &\to (\lambda z.\,z)\ (\lambda z.\,z)\\
> > &\to \lambda z.\,z
> > \end{aligned}
> > $$

## Normal Form
A term is in *normal form* if no subterm is $\alpha$-equivalent to a term that can be $\beta$-reduced.

## Alpha Beta Equivalence
*$\alpha\beta$-equivalence* is the smallest congruence containing $\alpha$-equivalence and $\beta$-reduction.

*Church-Rosser:* if $e_1$ and $e_2$ are $\alpha\beta$-equivalent and both are in normal form, then they are $\alpha$-equivalent.

> [!example]- Example
> Are the two terms $\alpha\beta$-equivalent? Are they $\alpha$-equivalent?
> $$
> (\lambda x.\,x)\ y \qquad y
> $$
>
> > [!success]- Answer
> > They are $\alpha\beta$-equivalent, since $(\lambda x.\,x)\ y \xrightarrow{\beta} y$. They are not $\alpha$-equivalent, since one is an application and the other is a variable. Only $y$ is in normal form.

# Typed Lambda Calculus
* The pure lambda calculus has no notion of type: $(f\ f)$ is a legal expression
* Types restrict which applications are valid
* Types are not syntactic sugar, since they disallow some terms
* [[Simply Typed Lambda Calculus]] is less powerful than the untyped lambda calculus. It is not [[Turing Complete]], since it has no recursion. It is equivalent to [[Propositional Logic]], via the [[Curry-Howard Correspondence]].

# Church Numerals
This representation of the natural numbers is called *Church numerals*. The numeral $n$ applies a function to its argument $n$ times.
$$
\begin{aligned}
0 &\equiv \lambda f\ x.\,x\\
Suc &\equiv \lambda n\ f\ x.\,f\ (n\ f\ x)\\
n &\equiv \lambda f\ x.\,f^n\ x
\end{aligned}
$$

> [!example]- Examples
> $$
> Suc\ 0
> $$
>
> > [!success]- Answer
> > $$
> > \begin{aligned}
> > &(\lambda n\ f\ x.\,f\ (n\ f\ x))\ (\lambda f\ x.\,x)\\
> > &\to \lambda f\ x.\,f\ ((\lambda f\ x.\,x)\ f\ x)\\
> > &\to \lambda f\ x.\,f\ ((\lambda x.\,x)\ x)\\
> > &\to \lambda f\ x.\,f\ x
> > \end{aligned}
> > $$
>
> $$
> Suc\ (Suc\ 0)
> $$
>
> > [!success]- Answer
> > $$
> > \begin{aligned}
> > &(\lambda n\ f\ x.\,f\ (n\ f\ x))\ (\lambda f\ x.\,f\ x)\\
> > &\to \lambda f\ x.\,f\ ((\lambda f\ x.\,f\ x)\ f\ x)\\
> > &\to \lambda f\ x.\,f\ ((\lambda x.\,f\ x)\ x)\\
> > &\to \lambda f\ x.\,f\ (f\ x)
> > \end{aligned}
> > $$

# Combinators
A [[Combinator]] is a lambda expression with no free variables. Some others:
$$
\begin{aligned}
I &= \lambda x.\,x\\
K &= \lambda x.\,\lambda y.\,x\\
K_* &= \lambda x.\,\lambda y.\,y\\
S &= \lambda x.\,\lambda y.\,\lambda z.\,x\ z\ (y\ z)
\end{aligned}
$$

See [[Combinatory Logic]] and [[SKI Combinator]].
