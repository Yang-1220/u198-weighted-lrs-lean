# The Weighted Leck–Roberts–Simpson Union-Closure Conjecture

**alphaXiv:** [2612.weighted-union-closure-conjecture](https://www.alphaxiv.org/abs/2612.weighted-union-closure-conjecture)

**Paper DOI:** [10.83249/vn6y-ea83](https://doi.org/10.83249/vn6y-ea83) (DataCite; companion alphaXiv preprint)

This Lean 4 formal proof and reproducibility archive covers the **weighted union-closure conjecture** of [Leck, Roberts and Simpson (2012), Conjecture 6](https://ajc.maths.uq.edu.au/pdf/52/ajc_v52_p067.pdf#page=7), and [Jafari (2026), Conjecture 1.2](https://arxiv.org/abs/2609.11358). For a given number of distinct sets of size `k`, the initial segment in max-lex order minimizes the total weight of its union-closure for every nonnegative, nondecreasing real weight that depends only on set size. Threshold weights give Jafari's bound on the number of unions at or above each size cutoff. There is no fixed-height or support-size restriction.

## Release and citation

- [v1.0.0: paper, source, and Lean replay bundle](https://github.com/Yang-1220/u198-weighted-lrs-lean/releases/tag/v1.0.0)
- [Paper PDF](paper/U198.pdf) and [LaTeX source](paper/U198.tex)
- [Lean source, pinned dependencies, replay script, and verification log](lean/U198-Lean-Reproduction.zip)
- [Artifact SHA-256 sums](SHA256SUMS)
- [Suggested citation and BibTeX](CITATION.md)

**Yang Chen — sole human author.** Yang Chen is the sole human author, consistent with the alphaXiv paper linked above. AI agents performed the mathematical derivation, Lean formalization, and technical review. See [contributions and AI disclosure](CONTRIBUTIONS.md), which is retained in full.

This wording aligns the README authorship statement with the alphaXiv paper. It does not alter the first public record: the v1.0.0 tag and Release, their assets and checksums, and the original commit history remain unchanged.

## Scope and verification

The result concerns minimizing the number of unions and, more generally, minimizing the weight of a union-closure. For the separate paper titled [*Minimizing the Number of Unions*](https://doi.org/10.37236/13702), see Ranđelović's unweighted results. This result is not a proof of Frankl's general union-closed sets conjecture.

The Lean 4.36.0 project was rebuilt from proof sources in clean directories. The named entry points are `U198.lrs_real_2012_finite` (Leck Roberts Simpson Conjecture 6) and `U198.lrs_tail` (Jafari Conjecture 1.2). Follow the instructions inside the Lean package. The archived log has its local absolute path removed from the first line; the proof sources are unchanged.

This is a public research archive, not a journal publication. No claim of human peer review is made. No additional open license is granted by this release; any applicable upstream terms remain in force.
