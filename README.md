# Porter Stemmer (Python) — the canonical lineage

This is the home of **Vivake Gupta's Python port of the Porter stemming
algorithm** — the implementation Martin Porter listed on his canonical
[PorterStemmer page](https://tartarus.org/martin/PorterStemmer/) and which went
on to seed Gensim, NLTK, and many other projects.

This repository reconstructs the code's **full history as version control**:
every released version is committed in chronological order (with original
authorship and dates), and the major downstream forks are preserved as
**branches / pull requests** so their improvements can be evaluated and, where
worthwhile, merged back.

## The lineage (main branch)

| Date | Version | Notes |
|---|---|---|
| Jan 2001 | **Release 1** (`v@nano.com`) | Original port, submitted to Martin Porter |
| 2002 | **2002 revision** (omniscia.org) | `adjust_case()`, whole-text `stem()`, memo pool |
| 2026 | **Python 3** | Mechanical modernization of the 2002 code; algorithm unchanged |

`porter_stemmer.py` always holds the **current** version (now Python 3).
`git log porter_stemmer.py` walks the whole evolution.

## Downstream forks (branches → PRs to evaluate)

Other people improved this code over the years. Each is a branch and an open PR
against the canonical line, so the changes can be reviewed on their merits:

- `fork/gensim` — Lars Buitinck's optimizations & cleanup (as shipped in Gensim)
- `fork/nltk` — the NLTK team's heavily-extended version
- `fork/release2` — the canonical version Martin Porter hosts (incl. Santiago
  Bruno's 2008 multi-word-input change)

See [EVALUATION.md](EVALUATION.md) for the review of each.

## Usage

```python
from porter_stemmer import PorterStemmer
p = PorterStemmer()
print(p.stem("The quick brown foxes were jumping"))
```

## License

GPL-2.0-or-later, per Vivake Gupta's original headers.
