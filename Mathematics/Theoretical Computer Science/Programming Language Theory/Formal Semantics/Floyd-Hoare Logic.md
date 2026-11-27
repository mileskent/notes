---
date: 2026-11-26
aliases:
  - Hoare Logic
---
*Floyd-Hoare Logic* is a system used to denote the [[Axiomatic Semantics]] of a [[Program]]. It composes axioms and inference rules, and is mainly suited to simple imperative languages. It is used to formally prove a property (the postcondition) of the state of a program after execution, assuming another property (the precondition) holds before it executes.

# Hoare Triple
The goal is to derive statements of the form
$$
\{P\}\ C\ \{Q\}
$$
* where $P$ is the precondition, a logical statement about the state
* where $C$ is the program
* where $Q$ is the postcondition, a logical statement about the state

For example, $\{x = 1\}\ x := x + 1\ \{x = 2\}$.

Each type of statement gets an axiom or inference rule. These are composed to build proofs for complex programs.

# Partial and Total Correctness
* $\{P\}\ C\ \{Q\}$ is a *partial correctness* statement
* $[P]\ C\ [Q]$ is a *total correctness* statement, which also requires proving that $C$ terminates

Everything below is partial correctness.

# Substitution
$P[e/v]$, sometimes written $P[v \leftarrow e]$, means replace every $v$ in $P$ by $e$. Keep parentheses around $e$.

> [!example]- Example
> $$
> (x + 2)[y - 1/x]
> $$
>
> > [!success]- Answer
> > $$
> > ((y - 1) + 2)
> > $$

# Assignment
$$
\{P[e/x]\}\ x := e\ \{P\}
$$

> [!example]- Examples
> $$
> \{\ ?\ \}\ x := y\ \{x = 2\}
> $$
>
> > [!success]- Answer
> > $$
> > \{(y) = 2\}\ x := y\ \{x = 2\}
> > $$
>
> $$
> \{\ ?\ \}\ x := x + y\ \{x + y = w - x\}
> $$
>
> > [!success]- Answer
> > $$
> > \{(x + y) + y = w - (x + y)\}\ x := x + y\ \{x + y = w - x\}
> > $$

# Precondition Strengthening
$$
\frac{P \implies P' \qquad \{P'\}\ C\ \{Q\}}{\{P\}\ C\ \{Q\}}
$$

> [!example]- Examples
> $$
> \frac{\{x \in (0, 5)\}\ x := x * x\ \{x < 25\}}{\{x = 3\}\ x := x * x\ \{x < 25\}}
> $$
>
> > [!success]- Answer
> > Correct. $P$ comes from the conclusion and $P'$ from the premise.
> > $$
> > P = (x = 3) \qquad P' = (x \in (0, 5))
> > $$
> > $P \implies P'$ holds, because $3 \in (0, 5)$. The formula applies:
> > $$
> > \frac{(x = 3) \implies (x \in (0, 5)) \qquad \{x \in (0, 5)\}\ x := x * x\ \{x < 25\}}{\{x = 3\}\ x := x * x\ \{x < 25\}}
> > $$
>
> $$
> \frac{\{x = 3\}\ x := x * x\ \{x < 25\}}{\{x \in (0, 5)\}\ x := x * x\ \{x < 25\}}
> $$
>
> > [!success]- Answer
> > Incorrect. $P$ comes from the conclusion and $P'$ from the premise.
> > $$
> > P = (x \in (0, 5)) \qquad P' = (x = 3)
> > $$
> > The formula needs $P \implies P'$:
> > $$
> > (x \in (0, 5)) \implies (x = 3)
> > $$
> > This is false: $x = 1$ satisfies $P$ but not $P'$. The formula cannot be applied. The implication only holds in the other direction, $P' \implies P$.
>
> $$
> \frac{\{x * x < 25\}\ x := x * x\ \{x < 25\}}{\{x \in (0, 5)\}\ x := x * x\ \{x < 25\}}
> $$
>
> > [!success]- Answer
> > Correct. $P$ comes from the conclusion and $P'$ from the premise.
> > $$
> > P = (x \in (0, 5)) \qquad P' = (x * x < 25)
> > $$
> > $P \implies P'$ holds, because $x * x < 25$ means $x \in (-5, 5)$, and $(0, 5) \subset (-5, 5)$. The formula applies:
> > $$
> > \frac{(x \in (0, 5)) \implies (x * x < 25) \qquad \{x * x < 25\}\ x := x * x\ \{x < 25\}}{\{x \in (0, 5)\}\ x := x * x\ \{x < 25\}}
> > $$

# Postcondition Weakening
$$
\frac{\{P\}\ C\ \{Q'\} \qquad Q' \implies Q}{\{P\}\ C\ \{Q\}}
$$

> [!example]- Example
> $$
> \frac{\{z = z \land z = z\}\ x := z;\ y := z\ \{x = z \land y = z\}}{\{z = z \land z = z\}\ x := z;\ y := z\ \{x = y\}}
> $$
>
> > [!success]- Answer
> > Correct. $Q'$ comes from the premise and $Q$ from the conclusion.
> > $$
> > Q' = (x = z \land y = z) \qquad Q = (x = y)
> > $$
> > $Q' \implies Q$ holds, because $x$ and $y$ both equal $z$. The formula applies:
> > $$
> > \frac{\{z = z \land z = z\}\ x := z;\ y := z\ \{x = z \land y = z\} \qquad (x = z \land y = z) \implies (x = y)}{\{z = z \land z = z\}\ x := z;\ y := z\ \{x = y\}}
> > $$

# Rule of Consequence
Precondition strengthening and postcondition weakening combined.
$$
\frac{P \implies P' \qquad \{P'\}\ C\ \{Q'\} \qquad Q' \implies Q}{\{P\}\ C\ \{Q\}}
$$

# Sequencing
$$
\frac{\{P\}\ C_1\ \{Q\} \qquad \{Q\}\ C_2\ \{R\}}{\{P\}\ C_1;\ C_2\ \{R\}}
$$

> [!example]- Example
> $$
> \begin{array}{c}
> \{z = z \land z = z\}\ x := z\ \{x = z \land z = z\}\\
> \{x = z \land z = z\}\ y := z\ \{x = z \land y = z\}\\
> \hline
> \{z = z \land z = z\}\ x := z;\ y := z\ \{x = z \land y = z\}
> \end{array}
> $$
>
> > [!success]- Answer
> > Correct. $P$, $C_1$ and $Q$ come from the first premise, $C_2$ and $R$ from the second.
> > $$
> > \begin{gathered}
> > P = (z = z \land z = z) \qquad Q = (x = z \land z = z) \qquad R = (x = z \land y = z)\\
> > C_1 = (x := z) \qquad C_2 = (y := z)
> > \end{gathered}
> > $$
> > The postcondition of the first premise and the precondition of the second are both $Q$, and the conclusion is $\{P\}\ C_1;\ C_2\ \{R\}$. The formula applies.

# If Then Else
$$
\frac{\{P \land B\}\ C_1\ \{Q\} \qquad \{P \land \neg B\}\ C_2\ \{Q\}}{\{P\}\ \texttt{if}\ B\ \texttt{then}\ C_1\ \texttt{else}\ C_2\ \texttt{fi}\ \{Q\}}
$$
# While
$$
\frac{\{P \land B\}\ C\ \{P\}}{\{P\}\ \texttt{while}\ B\ \texttt{do}\ C\ \texttt{od}\ \{P \land \neg B\}}
$$

* The loop may never execute, so for $P$ to hold after it, $P$ had better hold before it
* Entering the body we know $P \land B$, and $P$ must hold again when the body finishes
* When the loop finishes we also know $\neg B$

## Loop Invariant
A $P$ satisfying the while rule is a *loop invariant*: it holds before and after each iteration of the loop. To prove a postcondition, $P$ must:
1. Hold before the loop starts
2. Be preserved by the body: $\{P \land B\}\ C\ \{P\}$
3. Give the goal at exit: $(P \land \neg B) \implies$ postcondition

There is **no algorithm** for computing the correct $P$. It requires intuition and an understanding of why the program works.

The while rule generally needs to be used together with precondition strengthening and postcondition weakening.

# Weakest Precondition
$$
\begin{align*}
\{P\}\ C\ \{Q\} \iff
wp(Q,C) = P
\end{align*}
$$

*Weakest precondition* (WP) calculus is an equivalent formulation of Floyd-Hoare logic that is well suited to implementation. Starting from the end of the program, it propagates the postcondition $Q$ backwards to get the weakest precondition $P$ that still satisfies the calculus.
