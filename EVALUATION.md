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
**What changed:** Release 2 (July 2008, Santiago Bruno) patched the canonical
file's command-line **input loop** so it accepts more than one word per line.
**Important correction:** this is NOT the same as Vivake's 2002 `stem(text)`
method. Vivake independently solved multi-word handling **six years earlier** —
the 2002 omniscia version added a `stem(self, text)` API that stems whole
multi-word text. But Porter's hosted `python.txt` never adopted Vivake's 2002
method (it has no `stem()` method, confirmed); it instead received Bruno's 2008
input-loop change. So these are two *parallel* solutions to multi-word handling
in two different branches — Vivake's earlier (2002, an API) and Bruno's later
(2008, the CLI), not one covering the other.
**Verdict:** 🟡 keep as the canonical reference Porter hosts; note that our line
already had multi-word support (via `stem()`) years before Release 2, by a
different mechanism.

## `fork/hausa` — Bimba Andrew Thomas / Linas Valiukas (Hausa language)
**What changed:** a full **Hausa-language** stemmer built on Vivake's Porter
implementation — a language *adaptation*, not a refactor of the English stemmer.
**Assessment:** the most distant branch of the family tree; valuable as evidence
of reach (your code seeded stemmers for other languages) but not mergeable into
the English line.
**Verdict:** ✅ preserve as a derivative/reference; do not merge.

## Net recommendation
Keep the **Python 3 line** as the canonical current version (faithful to
Vivake's original behaviour), and cherry-pick Gensim's performance optimizations
into it as a follow-up. NLTK stays a respected sibling, not a merge.
