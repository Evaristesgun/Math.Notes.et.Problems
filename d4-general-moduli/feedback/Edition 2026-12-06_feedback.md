# 6 December 2026 · Proof review

Your equations (3)–(11) establish the Fourier identity and its exact normalization for every modulus. The first unsupported restriction is earlier, in D1(a). The first unsupported extension is in D1(c), just before (12). For the proof map, separate the domain of each identity from the domain of the bound inserted into it.

**G1 remains open.** The submission supplies the normalization, several exact exponent calculations and a first map. The character step, the dependencies of the map and the checked parametrized exponent are still incomplete. The item budgets count independently of these judgments. D2(d) is optional.

## D1 · From the variance to residue classes

| Part | Status | Evidence and next check |
| --- | --- | --- |
| (a) | PARTIAL · E-NT-001 | The transform and compact support are present. Lemma 1 needs coprimality. You added primality and mixed v1's abbreviated companions with the journal formula. Keep the two versions separate. |
| (b) | PASS | (3)–(11) use the two given main-term identities, all frequencies and the correct factor $1/q$. In (9) label the second dummy frequency independently as in (10). |
| (c) | PARTIAL · E-NT-001 | The inequality and your saving for small $\varepsilon$ work. The phrase “for all” before (12) drops the prime hypothesis of Theorem 1. Your weaker saving is valid after allowing slack in $\varepsilon$. |
| (d) | PARTIAL · E-NT-001 | Correct for the transformations. Name the input that still carries a restriction when you assert the numerical bound. |

**Source correction.** Both [v1, §1](https://arxiv.org/pdf/2404.04749v1#page=2) and the journal use $x<n\le 2x$ for $\Delta$. Disregard the old key's endpoint note. Squaring a perturbed norm also produces a cross term. Lemma 1 checked against IJNT p. 1747 and p. 1748, interval checked against IJNT p. 1746, final reduction checked against IJNT p. 1762 and p. 1763.

## D2 · Balancing the errors

| Part | Status | Evidence and next check |
| --- | --- | --- |
| (a) | PARTIAL · E-NT-006 | Your $Y$ and both substituted monomials in (13) are right. Compare the first with the second by division. The lower constraint and the reverse direction of the upper constraint still need justification. |
| (b) | PARTIAL · E-NT-006 | Both $T/Q$ and (15) are right. Locate the $d^{7/4}Q$ term in Lemma 7(A) and give the range of both indices in its application. Your (14) combines estimates. The ratio alone cannot discard $Q<n\le T$. |
| (c) | PARTIAL · E-NT-006 | The factor $2^{-9/8}$, the power $x^{7/8}$ and the crossing $6/11$ are correct. Finish the comparison over the stated range and say explicitly whether the theorem changes. |
| (d) | PARTIAL · E-NT-002, E-NT-006 · optional | The selected scales are correct. Re-square the second scale in (20) and check the exponent of $q$. The stated ranges and the passage from a restricted sum to all frequencies are missing. No carry-over. |

The journal's (18) prints $5/8$ after substitution. Your $7/8$ follows from the integrand and is covered by the last term. No deduction for this difference. The earlier key's claim that the range above $Q$ is empty is also withdrawn. Lemma 6 checked against IJNT p. 1753, Lemma 7(A) checked against IJNT p. 1755, (18) checked against IJNT p. 1759, (23) checked against IJNT p. 1760, final balance checked against IJNT p. 1762. Compare [v1, §3](https://arxiv.org/pdf/2404.04749v1#page=10).

## R2 · Reading a theorem at its stated scope

| Part | Status | Evidence and next check |
| --- | --- | --- |
| (i) | FAIL · E-NT-003 | (21) is background. Theorem 1 itself does not impose the proposed cutoff. Separate a range of useful saving from a hypothesis. |
| (ii) | PARTIAL · E-NT-006 | The prime-power reduction and final divisor bound are recognizable. In (22) keep the second triple independent of the first, as required by (24). |
| (iii) | PARTIAL · E-NT-003, E-NT-006 | You obtain the right variance scale. (25)–(28) already assume the congruence. Locate the step introducing it, then compare the scale with $x^2$ to obtain the modulus threshold. |
| (iv) | NOT ATTEMPTED | The two template judgments are blank. |

Source — [Parry's method comparison, Theorem 1, Lemmas 2–4 and the last display in §3](https://arxiv.org/pdf/2409.00428v1). This item counts as a comparison only.

## R3 · The dependency table

**PARTIAL · E-NT-001, E-NT-006.** Row 1 identifies the factor-divisibility step and row 5 correctly points back to Lemma 6. The other rows need the following distinctions.

- Row 2 needs the actual use of primality in evaluating the remaining sum after removing the first factor.
- Row 3 changes the summation domain. Keep the unit restriction in D3(a). In row 4 isolate a single character before discussing the average.
- Row 6 has the right conclusion. Give the correspondence between a frequency and its reduced denominator.
- Row 7 also uses Lemma 3. Check what the noncoprime condition says about the two factors when the modulus is composite.
- Row 8 needs separate reasons for the variance estimate and for the Fourier implication.

Locations checked against IJNT p. 1749, p. 1750, p. 1755, p. 1759 (v1 (9) corresponds to (16)), p. 1761 and p. 1762.

## D3 · Two different uses of the prime modulus

| Part | Status | Evidence and next check |
| --- | --- | --- |
| (a) | PASS | (31)–(33) isolate the exceptional residue. You identify why the nonzero representatives are exactly the units. |
| (b) | PASS | The six terms and the exact comparison at $9$ are correct. The following unprimed sum changes the question. No general identity for the restricted sum follows from the example. |
| (c) | PARTIAL · E-NT-006 | The Ramanujan expansion and conjugated coefficient in (42) are correct for the intended ranges. In (37)–(39) include a unit representative at $q=1$. In (40)–(41) state the zero-sum property used and treat a nonunit $m$. The comparison of the conventions and its effect on the bound are missing. |
| (d) | FAIL · E-NT-005 | You correctly flag (41) as suspect, but the claimed value does not agree with the defining sum. Keep exactly the six units from (34) and change only the weight. Identify the missing character property. |
| Log | NOT ATTEMPTED | No separate research log appears after the prompt. The observation about the companion terms in D1(a) is acknowledged. |

Use [v1, Lemma 6](https://arxiv.org/pdf/2404.04749v1#page=7) and [Aydemir–Boran v2, Lemma 9](https://arxiv.org/pdf/2601.12601v2#page=9) with the convention in the question. For the journal locations, Lemma 3 checked against IJNT p. 1750 and the character expansion checked against IJNT p. 1755. Keep the coefficient attached to its character sum before taking absolute values.
