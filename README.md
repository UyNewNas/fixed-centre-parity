# Parity in Analytic Number Theory

奇偶解析数论

English | [简体中文](README_CN.md)

**An exploratory research programme on arithmetic parity, identifiability, and separation in analytic number theory.**

The initial research focus is parity-sensitive arithmetic information at fixed additive centres.

## The question

Fix an even integer $N$. Divisor counts, congruence statistics, and sieve estimates may describe the integers $n$ and $N-n$ accurately without determining whether both are prime.

This is a fixed-centre form of the **parity barrier**: certain arithmetic observations cannot reliably distinguish prime factors from composite-factor patterns.

The guiding question is:

> Which independently estimable arithmetic correlations can distinguish genuine prime-pair configurations from composite configurations that appear identical to conventional sieve observations?

## Mathematical setting

Write $P(n)=\mathbf{1}_{\mathbb P}(n)$ for the prime indicator. Given arithmetic weights $f,g$ and an interval $I_N\subseteq\{1,\ldots,N-1\}$, define

$$
\mathcal B_N(f,g)=\sum_{n\in I_N}f(n)g(N-n).
$$

For $I_N=\{1,\ldots,N-1\}$, the condition $\mathcal B_N(P,P)>0$ is exactly the existence of a Goldbach representation of $N$.

An **arithmetic observable** is a specified statistic of this fixed-centre table: a divisor sum, congruence count, signed weight, or joint correlation. Two tables can agree on many observables yet differ on whether they contain prime-pair edges. The central task is to determine what information is missing.

## Research programme

1. **Indistinguishability:** Identify classes of observations compatible with both prime-bearing and prime-free models. Construct countermodels while specifying precisely what arithmetic data they preserve.
2. **Parity-sensitive detection:** Develop statistics sensitive to prime-pair events at their natural scale, rather than merely to the larger-scale density of primes.
3. **Irreducible correlations:** Separate one-variable marginal effects from genuinely joint arithmetic information, without subtracting away the signal being sought.
4. **Fixed-centre transfer:** Prove estimates directly for each fixed $N$, with explicit control of errors and of subsets selected after observing the data.
5. **Parity separation:** Seek a non-circular, independently estimable inequality that excludes every relevant prime-free alternative.

A guiding objective is to find an observable $T_N$ and a positive separation scale $H_N$ for which the genuine prime table and all admissible prime-free models satisfy provably incompatible bounds. Merely defining such an observable is not enough: the separating estimate must be derived from independent arithmetic input.

## Why this matters

A statement holding for almost all even integers need not hold for a prescribed one. Likewise, a full-table estimate need not control an exceptional subtable chosen afterward. The theory therefore treats **fixed-centre quantifiers, genuine integer factorisation, joint dependence, and detection scale** as fundamental rather than technical details.

Binary Goldbach and constrained prime–semiprime representations provide natural testing grounds, but the framework is intended to address the broader problem of parity-sensitive information in additive prime number theory.

## Research status

This is an **early-stage research framework**, not an established theory or a proof that the parity barrier has been overcome. Its terminology and proposed principles are provisional. The fixed-centre pairing is elementary; the desired independent parity-separation theorems remain open research objectives.
