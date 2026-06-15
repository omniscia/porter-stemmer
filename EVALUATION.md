# Evaluating the downstream forks

Each fork is an open PR against the canonical line. This is the review of what
each one changed and whether it's worth merging back into the Python 3 line.

## `fork/gensim` — Lars Buitinck (Gensim)
**What changed:** performance optimizations and code cleanup; same algorithm,
same public behaviour, retains Vivake Gupta's authorship credit.
**Assessment:** the highest-value fork. The optimizations are real and the code
stays faithful to the original algorithm. One behavioural nit: it diverges on a
few short words (e.g. `ties` → `ti` vs the original `tie`) because of how it
handles the length-1/2 `--DEPARTURE--`.
**Verdict:** ✅ worth adopting the performance work; keep the original
short-word behaviour unless we deliberately choose Porter's published form.

## `fork/nltk` — the NLTK team
**What changed:** a much larger rewrite (≈717 lines) adding two modes
(`NLTK_EXTENSIONS`, `ORIGINAL_ALGORITHM`), extensive special-casing, and a
maintained test surface.
**Assessment:** valuable as a feature-complete, well-tested stemmer, but it has
diverged far enough that it is its own project rather than a patch to ours.
**Verdict:** 🟡 adopt *ideas* selectively (the explicit ORIGINAL_ALGORITHM mode
is a nice touch); not a clean merge.

## `fork/release2` — Santiago Bruno / Martin Porter (canonical `python.txt`)
**What changed:** Release 2 (July 2008) allowed input not restricted to one word
per line — a capability the 2002 omniscia `stem()` already provides.
**Assessment:** this is the reference copy Martin Porter hosts; mostly the
original with the multi-word convenience.
**Verdict:** ✅ already covered by our 2002 `stem()`; keep as the canonical
reference point.

## Net recommendation
Keep the **Python 3 line** as the canonical current version (faithful to
Vivake's original behaviour), and cherry-pick Gensim's performance optimizations
into it as a follow-up. NLTK stays a respected sibling, not a merge.
