# Chapter 2 — Basic quantities of survival analysis

Working notes on Klein & Moeschberger, *Survival Analysis: Techniques for Censored and Truncated Data*.
Only results that have been **understood and checked** are listed here; detailed proofs are in [`proofs/`](proofs/).

---

## 2.2–2.3 Survival, hazard, cumulative hazard

$`T \ge 0`$ is the time until the event (death, loan default…).

| Quantity | Definition | Remark |
|---|---|---|
| Survival function | $`S(t) = \mathbb{P}(T > t)`$ | non-increasing, right-continuous |
| Hazard rate | $`h(t) = \dfrac{f(t)}{S(t)}`$ if $`T`$ has a density $`f`$ | **a rate, not a probability**: it can exceed 1 and depends on the time unit |
| Cumulative hazard | $`H(t) = -\log S(t)`$ | $`S = e^{-H}`$, and $`H(t) = \int_0^t h`$ in the continuous case |

## 2.4 Mean residual life (mrl)

> **Theorem.** For every random variable $`T`$ with finite values and every $`x`$ such that $`S(x) > 0`$,
> ```math
> \mathrm{mrl}(x) := \mathbb{E}[T - x \mid T > x] = \frac{1}{S(x)}\int_{[x,+\infty[} S \thinspace d\lambda \quad \text{in } [0,+\infty],
> ```
> with no density or integrability assumption. In particular, $`\mathbb{E}[T] = \int_{[0,+\infty[} S \thinspace d\lambda`$.

- Full proof: [`proofs/ch02_mrl.md`](proofs/ch02_mrl.md). The idea: a non-negative number is the length of an interval, then swap the integrals with Fubini-Tonelli.
- For an exponential distribution, $`\mathrm{mrl} = 1/\lambda`$ is constant: this is the memoryless property.

### Coming next (2.4)

- Quantiles and median: $`x_p = \inf\lbrace t : S(t) \le 1 - p\rbrace`$
- Discrete case (mrl and median)
