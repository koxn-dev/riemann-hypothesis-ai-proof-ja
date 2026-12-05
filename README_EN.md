# A Japanese Guide to the Lean 4 Formalization of the Riemann Hypothesis

**Language:** [日本語](README.md) · [Easy Japanese](README_SIMPLE_JA.md) · **English**

> This repository is an explanatory project. It helps readers understand and examine two public Lean developments: the shorter formalization in [lsernau/grh-lean](https://github.com/lsernau/grh-lean) and the large original archive mirrored at [Tomodovodoo/Riemann](https://github.com/Tomodovodoo/Riemann). This repository is not a new proof, a peer-reviewed paper, or an independent reconstruction of the proof.

## What this repository contains

The Japanese materials explain the mathematical statements, the broad proof strategy, the structure of the Lean source, and the difference between machine verification and mathematical exposition.

| Guide | What it covers |
|---|---|
| [Proof guide (Japanese)](docs/PROOF_GUIDE_JA.md) | The statements, the proof strategy, the main inequalities, Theorems A, B and C, and how they relate to Lean files |
| [Human review checklist (Japanese)](docs/REVIEW_CHECKLIST_JA.md) | Questions to check when examining the statements, one-sided criterion, main inequality, background results and mathematical assumptions |
| [Original archive source analysis (Japanese)](docs/ARCHIVE_REPOSITORY_ANALYSIS_JA.md) | A source-level study of the 17,374,215-line archive, its theorem structure, and connections among automorphic, Galois and p-adic mathematics |

The detailed documents are currently written in Japanese. This file is an English translation of the project overview and its main explanations; it is not a line-by-line translation of every detailed Japanese document.

## 1. The two source repositories

The project distinguishes two related but different source repositories:

- **[lsernau/grh-lean](https://github.com/lsernau/grh-lean):** a shorter rewrite of the formal proof. It provides a readable edition of about 300,000 lines of code and a compact edition of about 76,000 lines. Both editions state the same five headline theorems.
- **[Tomodovodoo/Riemann](https://github.com/Tomodovodoo/Riemann):** a mirror of the much larger original Lean archive. Its README reports 17,374,215 lines of Lean source. The mirror's README does not include its own build log or kernel-check report.

Results reported for one repository must not automatically be attributed to the other. In particular, the third-party verification records linked below identify the exact source and edition they checked.

## 2. The mathematical problem

Prime numbers do not appear at regular intervals. Number theorists study their distribution using functions such as the Riemann zeta function and Dirichlet L-functions.

The **Riemann Hypothesis (RH)** says that every non-trivial zero of the Riemann zeta function has real part one half:

$$
\mathrm{Re}(s)=\frac{1}{2}.
$$

Here, a zero is an input at which a function has value zero. The variable s is a complex number, and its real part is the ordinary real-number component.

The **Generalized Riemann Hypothesis (GRH) for Dirichlet L-functions** extends a related statement to L-functions associated with Dirichlet characters. These functions are important tools for studying primes in arithmetic progressions.

## 3. What the Lean project states

According to the source repository, the shorter development proves five headline theorems:

1. **riemannHypothesis:** Mathlib's formal statement of the Riemann Hypothesis.
2. **riemannZeta_eq_zero_re:** the corresponding statement about the real parts of the non-trivial zeros of the zeta function, with its trivial zeros and pole handled separately.
3. **LFunction_ne_zero_of_half_lt_re:** a Dirichlet L-function does not vanish when the real part of s is greater than one half, except for the pole at s = 1 for the principal character.
4. **LFunction_eq_zero_re:** every zero of a Dirichlet L-function in the critical strip, where 0 < Re(s) < 1, has real part one half.
5. **LFunction_eq_zero_re_of_isPrimitive:** the corresponding special case for primitive Dirichlet characters.

The project states these results for all positive moduli and Dirichlet characters, including primitive and non-primitive characters. The last three statements do not make claims about zeros with real part less than or equal to zero.

## 4. The broad proof strategy

At a high level, the argument turns a question about the locations of zeros into a question about estimates for sums involving primes.

The outline is:

1. Construct upper and lower bounds for certain spaces of automorphic forms and related objects.
2. Compare these bounds to obtain an estimate for an error term in a weighted prime sum.
3. Use a one-sided criterion to show that the relevant Dirichlet L-functions do not vanish to the right of the line Re(s) = 1/2.
4. Use the functional equation, which relates values on opposite sides of the critical strip, to rule out zeros to the left of that line as well.

The development combines several advanced areas of mathematics, including automorphic forms, theta lifting, Hecke operators, lattices, determinant estimates, Galois representations and arithmetic geometry. This overview describes the role of these areas only at a high level. The detailed Japanese guide discusses the source structure and the relevant declarations.

## 5. Formalization in Lean 4

Lean 4 is a proof assistant: a programming environment in which mathematical definitions, statements and proofs can be written in a precise formal language.

A Lean theorem is accompanied by a proof term. Lean's small trusted kernel checks whether that term proves the stated proposition under the rules of the system. This makes it possible to check the formal proof mechanically, rather than relying only on a reader's inspection of informal prose.

The shorter repository reports that its five theorems depend only on the three standard Lean axioms:

- `propext`
- `Classical.choice`
- `Quot.sound`

The repository is built on Mathlib, Lean's mathematical library. The source repository says that its proof files compile without `sorry` placeholders.

## 6. Editions and build requirements

The shorter repository has two editions:

| Edition | Approximate code size | Purpose |
|---|---:|---|
| `grh/` | About 300,000 lines of code | Readability and a guided reading order |
| `grh-compact/` | About 76,000 lines of code | A more compact presentation of the same five theorems |

The two editions differ in organization and some proof steps. Their line counts should not be interpreted as a measure of mathematical strength.

The upstream README specifies Lean v4.35.0 and Mathlib at a pinned commit. It reports a typical build time of one to two hours on a machine with 12 cores and 24 GB of memory. The exact requirements and commands are documented in the upstream repository.

The following commands are run from either the `grh/` or `grh-compact/` project directory:

Download the required Mathlib cache:

```bash
lake exe cache get
```

Build the project:

```bash
lake build
```

Print the axioms used by the theorems:

```bash
lake env lean scripts/PrintAxioms.lean
```

For reproducibility, use the Lean and Mathlib versions pinned by the selected edition.

## 7. Verification status: what has been checked

It is important to distinguish the original archive from the shorter rewrite, and to distinguish machine verification from a human-readable mathematical exposition.

### 7.1 Third-party machine checks

The following checks have been publicly reported:

- **Original Lean archive:** Andrew Sutherland (MIT) reports that all 175,187 modules in the published source, comprising 17,374,215 lines, compiled. His record also reports replay through Lean's kernel, checks with independently implemented kernels including nanoda and con-leche, acceptance by lean4lean, and comparisons confirming the five headline theorem statements. His page records an independent sandboxed rebuild as well.
- **Shorter rewrite:** Sutherland maintains a separate verification page for lsernau/grh-lean. It records checks of both the readable and compact editions, including builds, axiom checks and theorem-statement comparisons. The compact edition was also checked with multiple kernels.
- **Independent check at the University of Waterloo:** Michael Rubinstein's page links to checks of the original and shorter proofs. For the compact edition, the page reports a successful build of 794 modules, kernel replay, and a Comparator run accepted by six kernels. The report notes that this run did not use Comparator's sandbox; Sutherland's separate checks did include sandboxed runs.

These reports apply to the particular source snapshots and environments described on the respective pages. They should not be treated as a verification report for every mirror, later modification or arbitrary commit.

### 7.2 Machine verification and mathematical exposition are different tasks

A successful machine check is strong evidence that the formal proof terms establish the exact propositions stated in Lean, under the checked environment and axioms. It does not, by itself, provide an accessible explanation of every mathematical idea behind the proof.

Expository work is also under way. Michael Rubinstein's page lists:

- a 45-page outline of the shorter proof, version 1.5 dated 27 November 2026;
- a 265-page working guide to the original proof for the Riemann zeta function, version 2 dated 22 November 2026.

These documents are useful guides, but they are not complete informal proofs. The shorter outline explains the overall mechanism and outlines Theorems A, B and C, while their proofs still rely on the formal development. The longer guide reduces the main inequality to thirteen numbered hypotheses but does not prove all of them. Both are described as works in progress.

A careful summary is therefore: the formal proofs have passed several reported machine checks, while the task of presenting and assessing the underlying mathematics in a fully human-readable form continues.

## 8. How this Japanese guide should be used

This repository is intended to help readers navigate the source, understand the theorem statements and identify questions worth checking. It does not replace the Lean source, the upstream documentation, or specialist mathematical review.

When reading the project, keep these distinctions in mind:

1. A theorem's formal statement is not the same thing as an informal description of that statement.
2. A successful Lean kernel check confirms a formal derivation in the specified system; it does not automatically explain the mathematical ideas to a human reader.
3. A check of the shorter edition is not automatically a check of the original archive mirror, and vice versa.
4. A draft exposition should not be described as a completed proof unless it actually proves all the required steps.

## 9. References and further reading

### Source repositories

- [lsernau/grh-lean](https://github.com/lsernau/grh-lean) — the shorter Lean development.
- [Tomodovodoo/Riemann](https://github.com/Tomodovodoo/Riemann) — the large original archive mirror.
- [Levent Alpöge, “A remark”](https://alpo.ge/remark.pdf) — the original announcement and proof material.

### Verification and exposition

- [Andrew Sutherland (MIT): verification of the original Lean proof](https://math.mit.edu/~drew/grh/)
- [Andrew Sutherland (MIT): verification of the shorter Lean proof](https://math.mit.edu/~drew/shortgrh/)
- [Michael Rubinstein (University of Waterloo): exposition and verification resources](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)
- [Michael Rubinstein: verification of the compact edition](https://mrubinst.github.io/grh-lean-compact-check/)
- [Michael Rubinstein: verification of the original proof](https://mrubinst.github.io/grh-lean-verification/)

### Japanese materials in this repository

- [Proof guide](docs/PROOF_GUIDE_JA.md)
- [Human review checklist](docs/REVIEW_CHECKLIST_JA.md)
- [Original archive source analysis](docs/ARCHIVE_REPOSITORY_ANALYSIS_JA.md)

---

*This English document is an explanatory translation of the project's overview. It is not the original proof, a peer-reviewed paper, or an independent verification. The verification summary is based on the source repositories and the public records available in late November 2026.*
