# Chapter 2.4 — Mean residual life: $`\mathrm{mrl}(x) = \dfrac{\int_{[x,+\infty[} S \thinspace d\lambda}{S(x)}`$

**Theorems used.** Every theorem, proposition and definition used in the proof is stated in full in [section 4](#4-theorems-used-full-statements).

---

## Why this proof?

Klein & Moeschberger is an applied book: many results are stated without a complete proof. I do not want to use a formula without knowing why it holds and under which assumptions, so I prove the main results in full, using the measure theory I learned in my third-year undergraduate courses (L3, the final year of a French bachelor's degree).

Here, the work pays off. The usual derivation integrates by parts, which assumes a density and $`\mathbb{E}[T] < \infty`$. The proof below uses Fubini-Tonelli and needs neither, so it also covers discrete distributions and heavy tails with infinite mean.

---

## 1. Statement

**Setting.**

- $`(\Omega, \mathcal{A}, \mathbb{P})`$ is a probability space.
- $`T : \Omega \to [0, +\infty[`$ is a real random variable, i.e. an $`(\Omega,\mathcal{A})`$–$`(\mathbb{R},\mathcal{B}(\mathbb{R}))`$ measurable function.
- $`S(u) = \mathbb{P}(T > u)`$ for $`u \in \mathbb{R}`$.
- $`\lambda`$ is the Lebesgue measure on $`(\mathbb{R}, \mathcal{B}(\mathbb{R}))`$.
- Fix $`x \in \mathbb{R}`$ such that $`S(x) > 0`$, and set $`B = \lbrace T > x\rbrace`$.

**Definition (conditional expectation given an event).** For a non-negative measurable $`Y : \Omega \to [0,+\infty]`$, set

```math
\mathbb{E}[Y \mid B] := \int_\Omega Y \thinspace d\mathbb{P}_B \in [0, +\infty].
```

The usual definition (Def. 16) is stated for $`X \in \mathcal{L}^1(\mathbb{P})`$. We extend it here to non-negative variables, so that **no** integrability assumption is needed.

**Definition (mean residual life).**

```math
\mathrm{mrl}(x) := \mathbb{E}[T - x \mid B] := \int_\Omega (T - x)^+ \thinspace d\mathbb{P}_B .
```

Why go through $`(T-x)^+`$: $`\mathbb{P}_B(T \le x) = \mathbb{P}(\lbrace T \le x\rbrace \cap \lbrace T > x\rbrace) / \mathbb{P}(B) = 0`$. Hence $`T - x = (T-x)^+`$ $`\mathbb{P}_B`$-almost surely (Def. 6), and the definition agrees with Def. 16 when $`T \in \mathcal{L}^1`$ (Prop. 12 bis (ii)).

> **Theorem.** With no density or integrability assumption,
>
> ```math
> \mathrm{mrl}(x) = \frac{1}{S(x)} \int_{[x,+\infty[} S \thinspace d\lambda, \qquad \text{equality in } [0, +\infty].
> ```

The $`\int_x^\infty S(u)\thinspace du`$ of Klein & Moeschberger should be read as this Lebesgue integral.

---

## 2. Intuition

For each outcome $`\omega`$, draw the segment $`[x, T(\omega)[`$ (empty if $`T(\omega) \le x`$). Then compute the area of the picture in two ways:

- **by rows**: the average length of a segment is $`\mathbb{E}[(T-x)^+]`$;
- **by columns**: for fixed $`u`$, the proportion of segments covering $`u`$ is $`\mathbb{P}(T > u) = S(u)`$, and we integrate over $`u`$.

**Toy example.** $`x = 2`$, and $`T \in \lbrace 3, 7\rbrace`$ with probability $`1/2`$ each.

```
u :       2   3   4   5   6   7
T = 3 :   ████                    → length 1
T = 7 :   ████████████████████    → length 5
```

- By rows: $`(1 + 5)/2 = 3`$.
- By columns: $`1 \times 1 + 4 \times \tfrac12 = 3`$.

Fubini-Tonelli is exactly the theorem that justifies this double counting.

---

## 3. Proof

### Step (a) — Starting point

By definition, $`\mathrm{mrl}(x) = \int_\Omega (T-x)^+ \thinspace d\mathbb{P}_B`$.

**$`(T-x)^+`$ is measurable.** The map $`t \mapsto \max(t - x, 0)`$ is continuous from $`\mathbb{R}`$ to $`\mathbb{R}`$, hence Borel (Cor. 3). Its composition with $`T`$ is measurable (Prop. 2).

### Step (b) — Lemma: $`\mathbb{E}[Y \mid B] = \mathbb{E}[Y \mathbf{1}_B] / \mathbb{P}(B)`$ for measurable $`Y \ge 0`$

**(1)** **$`\mathbb{P}_B`$ is a probability measure** on $`(\Omega, \mathcal{A})`$ (Prop. 14).

**(2)** **The density.** Set $`h = \mathbf{1}_B / \mathbb{P}(B)`$. It is measurable, since $`\mathbf{1}_B`$ is measurable because $`B \in \mathcal{A}`$ (Prop. 1), and it is non-negative. For every $`A \in \mathcal{A}`$, the measure with density $`h`$ (Def. 11) is

```math
(h\mathbb{P})(A) = \int_\Omega h \mathbf{1}_A \thinspace d\mathbb{P} = \frac{1}{\mathbb{P}(B)} \int_\Omega \mathbf{1}_{A \cap B} \thinspace d\mathbb{P} = \frac{\mathbb{P}(A \cap B)}{\mathbb{P}(B)} = \mathbb{P}_B(A).
```

We used $`\mathbf{1}_A \mathbf{1}_B = \mathbf{1}_{A\cap B}`$ (Prop. 8), positive linearity (Prop. 12 (i)) and $`\int \mathbf{1}_C \thinspace d\mathbb{P} = \mathbb{P}(C)`$ (Def. 9). The two measures agree on $`\mathcal{A}`$, so $`\mathbb{P}_B = h\mathbb{P}`$.

**(3)** **Integral against a measure with density** (Prop. 13), then positive linearity (Prop. 12 (i)), give

```math
\int_\Omega Y \thinspace d\mathbb{P}_B = \int_\Omega Y h \thinspace d\mathbb{P} = \frac{1}{\mathbb{P}(B)} \int_\Omega Y \mathbf{1}_B \thinspace d\mathbb{P} = \frac{\mathbb{E}[Y \mathbf{1}_B]}{\mathbb{P}(B)}
```

by definition of the expectation (Def. 15). $`\square`$

Applying the lemma with $`Y = (T-x)^+`$:

```math
\mathrm{mrl}(x) = \frac{\mathbb{E}[(T-x)^+ \mathbf{1}_B]}{\mathbb{P}(B)}.
```

### Step (c) — Simplification

**Numerator.** $`(T-x)^+ \mathbf{1}_B = (T-x)^+`$ at every point $`\omega`$:

- if $`T(\omega) > x`$, then $`\mathbf{1}_B(\omega) = 1`$;
- if $`T(\omega) \le x`$, both sides are $`0`$.

**Denominator.** $`\mathbb{P}(B) = S(x)`$. Hence

```math
\mathrm{mrl}(x) = \frac{\mathbb{E}[(T-x)^+]}{S(x)}. \tag{1}
```

### Step (d) — $`(T-x)^+`$ as an integral, for fixed $`\omega`$

Set $`C_\omega = [x, T(\omega)[`$ if $`T(\omega) > x`$, and $`C_\omega = \emptyset`$ otherwise.

- For every $`u \in \mathbb{R}`$, $`\mathbf{1}\lbrace x \le u < T(\omega)\rbrace = \mathbf{1}_{C_\omega}(u)`$.
- $`C_\omega`$ is a Borel set, since it is an interval or the empty set.
- $`\mathbf{1}_{C_\omega}`$ is a non-negative simple function with canonical decomposition $`0 \cdot \mathbf{1}_{C_\omega^c} + 1 \cdot \mathbf{1}_{C_\omega}`$. By definition (Def. 9), $`\int_\mathbb{R} \mathbf{1}_{C_\omega} \thinspace d\lambda = 0 \cdot \lambda(C_\omega^c) + 1 \cdot \lambda(C_\omega) = \lambda(C_\omega)`$, with the convention $`0 \times (+\infty) = 0`$.
- $`\lambda([x, T(\omega)[) = T(\omega) - x`$ (Thm. 7), and $`\lambda(\emptyset) = 0`$ (Def. 6).

Hence, **for every $`\omega \in \Omega`$**,

```math
(T(\omega) - x)^+ = \int_\mathbb{R} \mathbf{1}\lbrace x \le u < T(\omega)\rbrace \thinspace d\lambda(u),
```

and, integrating over $`\omega`$:

```math
\mathbb{E}[(T-x)^+] = \int_\Omega \left( \int_\mathbb{R} G(\omega,u) \thinspace d\lambda(u) \right) d\mathbb{P}(\omega), \qquad G(\omega,u) := \mathbf{1}\lbrace x \le u < T(\omega)\rbrace. \tag{2}
```

### Step (e) — Hypotheses of Fubini-Tonelli (Thm. 17)

We apply it with $`(\Omega_1, \mathcal{A}_1, \mu_1) = (\Omega, \mathcal{A}, \mathbb{P})`$, $`(\Omega_2, \mathcal{A}_2, \mu_2) = (\mathbb{R}, \mathcal{B}(\mathbb{R}), \lambda)`$ and $`f = G`$.

**(i) σ-finiteness.** $`\mathbb{P}`$ is finite: take the sequence $`A_n = \Omega`$, with $`\mathbb{P}(\Omega) = 1 < \infty`$ (Def. 6). $`\lambda`$ is σ-finite (Prop. 7 bis).

**(ii) Non-negativity.** $`G`$ takes values in $`\lbrace 0, 1\rbrace \subset [0, +\infty]`$.

**(iii) Measurability of $`G`$ for $`\mathcal{A} \otimes \mathcal{B}(\mathbb{R})`$.** Write $`G = \mathbf{1}_E`$ with $`E = E_1 \cap E_2`$.

- $`\pi_1(\omega, u) = \omega`$ and $`\pi_2(\omega, u) = u`$ are measurable for the product σ-algebra (Prop. 4).
- $`E_1 = \lbrace(\omega,u) : u \ge x\rbrace = \pi_2^{-1}([x,+\infty[) \in \mathcal{A} \otimes \mathcal{B}(\mathbb{R})`$, by definition of the measurability of $`\pi_2`$ (Def. 5).
- $`T \circ \pi_1`$ is measurable (Prop. 2), and $`E_2 = \lbrace(\omega,u) : T(\omega) > u\rbrace = \lbrace T \circ \pi_1 > \pi_2\rbrace \in \mathcal{A} \otimes \mathcal{B}(\mathbb{R})`$ (Prop. 5 bis).
- $`E = E_1 \cap E_2`$ belongs to the σ-algebra, so $`G = \mathbf{1}_E`$ is measurable (Prop. 1).

The hypotheses hold, so the order of integration in (2) can be swapped:

```math
\mathbb{E}[(T-x)^+] = \int_\mathbb{R} \left( \int_\Omega G(\omega,u) \thinspace d\mathbb{P}(\omega) \right) d\lambda(u). \tag{3}
```

### Step (f) — The inner integral, for fixed $`u`$

$`G(\omega,u) = \mathbf{1}_{[x,+\infty[}(u) \cdot \mathbf{1}_{\lbrace T > u\rbrace}(\omega)`$ (Prop. 8). For fixed $`u`$, the first factor is a constant $`c \in \lbrace 0,1\rbrace`$.

- **If $`u < x`$**: $`G(\cdot,u) = 0`$, so the integral is $`0`$.
- **If $`u \ge x`$**: $`G(\cdot,u) = \mathbf{1}_{\lbrace T>u\rbrace}`$, with $`\lbrace T > u\rbrace = T^{-1}(]u,+\infty[) \in \mathcal{A}`$, so the integral is $`\mathbb{P}(T > u) = S(u)`$ (Def. 9).

In both cases,

```math
\int_\Omega G(\omega,u) \thinspace d\mathbb{P}(\omega) = \mathbf{1}_{[x,+\infty[}(u) \thinspace S(u).
```

The function $`u \mapsto \mathbf{1}_{[x,+\infty[}(u) S(u)`$ is measurable, by the second point of Fubini-Tonelli applied with the roles of $`\mathbb{P}`$ and $`\lambda`$ swapped. It can also be checked directly: $`S`$ is non-increasing, so $`\lbrace S > a\rbrace`$ is an interval (Cor. 2 bis), and a product of measurable functions is measurable.

### Step (g) — Conclusion

By (3) and the notation $`\int_A f \thinspace d\mu := \int f \mathbf{1}_A \thinspace d\mu`$,

```math
\mathbb{E}[(T-x)^+] = \int_{[x,+\infty[} S \thinspace d\lambda .
```

Plugging into (1) and dividing by $`S(x) \in\thinspace ]0,1]`$, with the convention $`(+\infty)/c = +\infty`$ for $`c > 0`$:

```math
\boxed{\thinspace \mathrm{mrl}(x) = \frac{1}{S(x)} \int_{[x,+\infty[} S \thinspace d\lambda \quad \text{in } [0,+\infty].\thinspace } \qquad \blacksquare
```

### Remarks

- **"Equality in $`[0,+\infty]`$".** Either both sides are finite and equal, e.g. $`1/\lambda`$ for an exponential distribution; or both are $`+\infty`$, e.g. for a Pareto distribution with $`\theta \le 1`$. If $`\mathbb{E}[T] < \infty`$, then $`\int_{[x,+\infty[} S \thinspace d\lambda \le \int_{[0,+\infty[} S \thinspace d\lambda = \mathbb{E}[T] < \infty`$.
- **Assumptions actually used**:
  - measurability of $`T`$ (for $`B`$, $`\lbrace T>u\rbrace`$ and $`G`$);
  - $`S(x) > 0`$ (for $`\mathbb{P}_B`$ and the division);
  - $`T`$ takes **finite** values (for $`\lambda([x,T(\omega)[) = T(\omega) - x`$).

  Non-negativity of $`T`$ is not used anywhere in the proof.
- **If $`\mathbb{P}(T = +\infty) = p > 0`$** (loans that never default): the proof adapts with $`+\infty - x = +\infty`$. Then $`S \ge p`$ on $`\mathbb{R}`$, so $`\mathrm{mrl}(x) = +\infty`$ (the setting of *cure models*).

---

## 4. Theorems used (full statements)

The numbers are the ones used in the proof above.

**1. Proposition.** Let $`(\Omega, \mathcal{A})`$ be a measurable space and $`A \in \mathcal{P}(\Omega)`$ a subset of $`\Omega`$. Then
$`\mathbf{1}_A`$ is $`(\Omega,\mathcal{A})`$–$`(\mathbb{R},\mathcal{B}(\mathbb{R}))`$ measurable $`\iff A \in \mathcal{A}`$.

**2. Proposition (Composition of measurable functions).** Let $`(\Omega,\mathcal{A})`$, $`(\Omega',\mathcal{A}')`$ and $`(\Omega'',\mathcal{A}'')`$ be three measurable spaces, and $`f : \Omega \to \Omega'`$, $`g : \Omega' \to \Omega''`$ two functions. If $`f`$ is $`(\Omega,\mathcal{A})`$–$`(\Omega',\mathcal{A}')`$ measurable and $`g`$ is $`(\Omega',\mathcal{A}')`$–$`(\Omega'',\mathcal{A}'')`$ measurable, then $`g \circ f`$ is $`(\Omega,\mathcal{A})`$–$`(\Omega'',\mathcal{A}'')`$ measurable.

**2 bis. Corollary.** Let $`(\Omega, \mathcal{A})`$ be a measurable space and $`f : \Omega \to \mathbb{R}`$ a real-valued function. Then
$`f`$ is $`(\Omega,\mathcal{A})`$–$`(\mathbb{R},\mathcal{B}(\mathbb{R}))`$ measurable $`\iff \forall a \in \mathbb{R},\ f^{-1}(]-\infty, a]) \in \mathcal{A}`$.
Moreover, the intervals of the form $`]-\infty, a]`$ can be replaced by intervals of any other form.

**3. Corollary.** Let $`(E, d)`$ and $`(E', d')`$ be two metric spaces and $`f : E \to E'`$ a function. Then
$`f`$ continuous from $`E`$ to $`E'`$ $`\Longrightarrow`$ $`f`$ is $`(E, \mathcal{B}(E))`$–$`(E', \mathcal{B}(E'))`$ measurable.

**4. Proposition.** Let $`(\Omega_1,\mathcal{A}_1)`$ and $`(\Omega_2,\mathcal{A}_2)`$ be two measurable spaces. Let $`\pi_1 : \Omega_1 \times \Omega_2 \to \Omega_1`$ and $`\pi_2 : \Omega_1 \times \Omega_2 \to \Omega_2`$ be the "first coordinate" and "second coordinate" maps, defined by $`\pi_1(\omega_1,\omega_2) = \omega_1`$ and $`\pi_2(\omega_1,\omega_2) = \omega_2`$ for all $`(\omega_1,\omega_2) \in \Omega_1 \times \Omega_2`$. Then $`\pi_1`$ is $`(\Omega_1\times\Omega_2, \mathcal{A}_1\otimes\mathcal{A}_2)`$–$`(\Omega_1,\mathcal{A}_1)`$ measurable and $`\pi_2`$ is $`(\Omega_1\times\Omega_2, \mathcal{A}_1\otimes\mathcal{A}_2)`$–$`(\Omega_2,\mathcal{A}_2)`$ measurable.

**5. Definition (Measurable function).** Let $`(\Omega,\mathcal{A})`$ and $`(\Omega',\mathcal{A}')`$ be two measurable spaces and $`f : \Omega \to \Omega'`$ a function. $`f`$ is called $`(\Omega,\mathcal{A})`$–$`(\Omega',\mathcal{A}')`$ measurable if $`f^{-1}(\mathcal{A}') \subset \mathcal{A}`$, i.e. if $`\forall A' \in \mathcal{A}',\ f^{-1}(A') \in \mathcal{A}`$.

**5 bis. Proposition.** Let $`(\Omega,\mathcal{A})`$ be a measurable space and $`f, g : \Omega \to \mathbb{R}`$ two functions. Assume $`f`$ and $`g`$ are measurable. Then the sets $`\lbrace f < g\rbrace`$, $`\lbrace f > g\rbrace`$, $`\lbrace f \le g\rbrace`$ and $`\lbrace f \ge g\rbrace`$ belong to the σ-algebra $`\mathcal{A}`$.

**6. Definition.** Let $`(\Omega,\mathcal{A})`$ be a measurable space.
- A measure on $`(\Omega,\mathcal{A})`$ is any map $`\mu : \mathcal{A} \to \overline{\mathbb{R}}_+ = [0,+\infty]`$ such that $`\mu(\emptyset) = 0`$ and, for every sequence $`(A_n)_{n\in\mathbb{N}} \subset \mathcal{A}`$ of pairwise disjoint measurable sets, $`\mu\big(\bigcup_{n=0}^{+\infty} A_n\big) = \sum_{n=0}^{+\infty} \mu(A_n)`$.
- $`\mu`$ is finite if $`\mu(\Omega) < +\infty`$. If moreover $`\mu(\Omega) = 1`$, $`\mu`$ is a probability measure.
- $`\mu`$ is σ-finite if there is a sequence $`(A_n)_{n\in\mathbb{N}} \subset \mathcal{A}`$ with $`\forall n \in \mathbb{N},\ \mu(A_n) < +\infty`$ and $`\bigcup_{n=0}^{+\infty} A_n = \Omega`$.
- A property $`P(\omega)`$ holds $`\mu`$-almost everywhere if there is $`A \in \mathcal{A}`$ with $`\mu(A^c) = 0`$ and $`P(\omega)`$ true for all $`\omega \in A`$. If $`\mu = \mathbb{P}`$ is a probability, one says "almost surely".

**7. Theorem (Existence of the Lebesgue measure on $`\mathbb{R}`$).** There is a unique measure on $`(\mathbb{R},\mathcal{B}(\mathbb{R}))`$, called the Lebesgue measure on $`\mathbb{R}`$ and denoted $`\lambda`$, such that, for all $`a, b \in \mathbb{R}`$ with $`a < b`$:
- $`\lambda(]-\infty,b]) = \lambda(]-\infty,b[) = \lambda([a,+\infty[) = \lambda(]a,+\infty[) = +\infty`$;
- $`\lambda([a,b]) = \lambda([a,b[) = \lambda(]a,b]) = \lambda(]a,b[) = b - a`$;
- $`\lambda(\lbrace a\rbrace) = 0`$.

**7 bis. Proposition.** The Lebesgue measure $`\lambda`$ on $`(\mathbb{R},\mathcal{B}(\mathbb{R}))`$ is σ-finite.

**8. Proposition.** Let $`\Omega`$ be any set and $`A, B \subset \Omega`$. Then:
(i) $`\mathbf{1}_{A^c} = 1 - \mathbf{1}_A`$; (ii) $`\mathbf{1}_{A\cap B} = \mathbf{1}_A \mathbf{1}_B = \min(\mathbf{1}_A, \mathbf{1}_B)`$; (iii) $`\mathbf{1}_{A\cup B} = \min(\mathbf{1}_A + \mathbf{1}_B, 1)`$; (iv) $`\mathbf{1}_{A\cup B} + \mathbf{1}_{A\cap B} = \mathbf{1}_A + \mathbf{1}_B`$.

**9. Definition (Integral of a non-negative simple function).** Let $`(\Omega,\mathcal{A},\mu)`$ be a measure space and $`f : \Omega \to \mathbb{R}_+`$ a non-zero non-negative simple function with canonical decomposition $`f = \sum_{i=1}^n a_i \mathbf{1}_{A_i}`$, where $`0 \le a_1 < a_2 < \dots < a_n`$ and $`(A_1,\dots,A_n)`$ is a partition of $`\Omega`$. The integral of $`f`$ over $`\Omega`$ is the element of $`\overline{\mathbb{R}}_+`$ defined by
$`\int_\Omega f \thinspace d\mu = \sum_{i=1}^n a_i \thinspace \mu(A_i)`$, with the convention "$`0 \times (+\infty) = 0`$". Moreover, if $`f`$ is the zero function, its integral is $`0`$ by definition.

**10. Definition (Integral of a non-negative measurable function).** Let $`(\Omega,\mathcal{A},\mu)`$ be a measure space and $`f : \Omega \to \overline{\mathbb{R}}_+`$ a non-negative measurable function. The integral of $`f`$ over $`\Omega`$ is the element of $`\overline{\mathbb{R}}_+`$ defined by $`\int_\Omega f \thinspace d\mu = \lim_{n\to+\infty} \int_\Omega f_n \thinspace d\mu`$, where $`(f_n)_{n\in\mathbb{N}}`$ is any non-decreasing sequence of non-negative simple functions converging pointwise to $`f`$.
*(Such a sequence exists by the characterisation of non-negative measurable functions, and the limit does not depend on the sequence by the lemma.)*

**11. Definition (Measure with density).** Let $`(\Omega,\mathcal{A},\mu)`$ be a measure space and $`f : \Omega \to \overline{\mathbb{R}}_+`$ a non-negative measurable function. The measure with density $`f`$ with respect to $`\mu`$ is the measure $`\nu = f\mu`$ on $`(\Omega,\mathcal{A})`$ defined by $`\nu(A) = \int_A f \thinspace d\mu = \int_\Omega (f\mathbf{1}_A) \thinspace d\mu`$ for $`A \in \mathcal{A}`$.

**12. Proposition.** Let $`(\Omega,\mathcal{A},\mu)`$ be a measure space.
(i) *(Positive linearity)* Let $`f, g : \Omega \to \overline{\mathbb{R}}_+`$ be non-negative measurable functions and $`\alpha, \beta \in \mathbb{R}_+`$. Then $`\int_\Omega (\alpha f + \beta g) \thinspace d\mu = \alpha \int_\Omega f \thinspace d\mu + \beta \int_\Omega g \thinspace d\mu`$.
(ii) *(Monotonicity)* If $`f \le g`$, then $`\int_\Omega f \thinspace d\mu \le \int_\Omega g \thinspace d\mu`$.

**12 bis. Proposition.** (i) If $`A \in \mathcal{A}`$ satisfies $`\mu(A) = 0`$ and $`f`$ is non-negative measurable, then $`\int_A f \thinspace d\mu = 0`$. (ii) If $`f, g`$ are non-negative measurable and $`f = g`$ almost everywhere, then $`\int_\Omega f \thinspace d\mu = \int_\Omega g \thinspace d\mu`$.

**13. Proposition.** Let $`(\Omega,\mathcal{A},\mu)`$ be a measure space, $`f : \Omega \to \overline{\mathbb{R}}_+`$ a non-negative measurable function and $`\nu = f\mu`$ the measure with density $`f`$ with respect to $`\mu`$. For every non-negative measurable function $`g : \Omega \to \overline{\mathbb{R}}_+`$,
$`\int_\Omega g \thinspace d\nu = \int_\Omega g \thinspace d(f\mu) = \int_\Omega (fg) \thinspace d\mu`$.

**14. Definition and Proposition (Conditional probability).** Let $`(\Omega,\mathcal{A},\mathbb{P})`$ be a probability space and $`A, B \in \mathcal{A}`$ with $`\mathbb{P}(B) \ne 0`$. The conditional probability of $`A`$ given $`B`$ is the real number $`\mathbb{P}(A \mid B) = \mathbb{P}(A\cap B)/\mathbb{P}(B)`$.
The map $`\mathbb{P}_B : \mathcal{A} \to [0,1]`$, $`A \mapsto \mathbb{P}(A \mid B)`$, is a probability measure on $`(\Omega,\mathcal{A})`$, called the conditional probability given $`B`$.

**15. Definition (Expectation).** Let $`(\Omega,\mathcal{A},\mathbb{P})`$ be a probability space and $`X : \Omega \to \mathbb{R}`$ a real random variable.
- If $`X`$ is non-negative, the expectation of $`X`$ is the element of $`\overline{\mathbb{R}}_+`$ defined by $`\mathbb{E}[X] = \int_\Omega X \thinspace d\mathbb{P} = \int_\mathbb{R} x \thinspace d\mathbb{P}_X(x)`$.
- If $`X \in \mathcal{L}^1_\mathbb{R}(\Omega,\mathcal{A},\mathbb{P})`$, i.e. $`\mathbb{E}[|X|] < +\infty`$, the expectation of $`X`$ is the real number $`\mathbb{E}[X] = \int_\Omega X \thinspace d\mathbb{P} = \int_\mathbb{R} x \thinspace d\mathbb{P}_X(x)`$.

**16. Definition (Conditional expectation given an event).** Let $`(\mathcal{X},\mathcal{F},\mathbb{P})`$ be a probability space and $`B \in \mathcal{F}`$ with $`\mathbb{P}(B) > 0`$. Since $`\mathbb{P}_B`$ is a probability on $`(\mathcal{X},\mathcal{F})`$, integrals with respect to $`\mathbb{P}_B`$ are defined. For $`X \in \mathcal{L}^1(\mathbb{P})`$: $`\mathbb{E}[X \mid B] := \int_\mathcal{X} X \thinspace d\mathbb{P}_B`$.
*Exercise:* $`\mathbb{E}[X \mid B] = \mathbb{E}[X \mathbf{1}_B]/\mathbb{P}(B)`$.

**17. Theorem (Fubini-Tonelli for non-negative measurable functions).** Let $`(\Omega_1,\mathcal{A}_1,\mu_1)`$ and $`(\Omega_2,\mathcal{A}_2,\mu_2)`$ be two measure spaces with $`\mu_1`$ and $`\mu_2`$ σ-finite. Let $`f : \Omega_1\times\Omega_2 \to \overline{\mathbb{R}}_+`$ be a non-negative $`(\Omega_1\times\Omega_2, \mathcal{A}_1\otimes\mathcal{A}_2)`$–$`(\overline{\mathbb{R}}_+, \mathcal{B}(\overline{\mathbb{R}}_+))`$ measurable function. Then:
- for every $`\omega_1 \in \Omega_1`$, the function $`\omega_2 \mapsto f(\omega_1,\omega_2)`$ is non-negative and $`(\Omega_2,\mathcal{A}_2)`$–$`(\overline{\mathbb{R}}_+,\mathcal{B}(\overline{\mathbb{R}}_+))`$ measurable;
- the function $`F : \Omega_1 \to \overline{\mathbb{R}}_+`$ defined by $`F(\omega_1) = \int_{\Omega_2} f(\omega_1,\omega_2) \thinspace d\mu_2(\omega_2)`$ is non-negative and $`(\Omega_1,\mathcal{A}_1)`$–$`(\overline{\mathbb{R}}_+,\mathcal{B}(\overline{\mathbb{R}}_+))`$ measurable;
- $`\int_{\Omega_1} F(\omega_1) \thinspace d\mu_1(\omega_1) = \int_{\Omega_1\times\Omega_2} f \thinspace d(\mu_1\otimes\mu_2)`$;
- the roles of $`\mu_1`$ and $`\mu_2`$ can be swapped, so that
```math
\int_{\Omega_1\times\Omega_2} f \thinspace d(\mu_1\otimes\mu_2) = \int_{\Omega_1}\left(\int_{\Omega_2} f(\omega_1,\omega_2) \thinspace d\mu_2(\omega_2)\right) d\mu_1(\omega_1) = \int_{\Omega_2}\left(\int_{\Omega_1} f(\omega_1,\omega_2) \thinspace d\mu_1(\omega_1)\right) d\mu_2(\omega_2).
```
