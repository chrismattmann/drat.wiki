# DRAT

**DRAT** (Distributed Release Audit Tool) is a MapReduce wrapper around
[Apache RAT](https://creadur.apache.org/rat/). RAT checks a tree for license
headers. On a large repository it is too slow, not MIME-aware, and it prints
nothing until it finishes.

DRAT splits the tree by MIME type with [Apache Tika](http://tika.apache.org/),
indexes those files in [Apache Solr](https://lucene.apache.org/solr/), runs RAT
on k-sized chunks of the same type, and reduces the per-chunk logs into one
report.

It is powered by [Mnemosyne](https://github.com/chrismattmann/mnemosyne)
1.11.0 — the continuation of Apache OODT after the ASF retired it to the Attic
in 2023. Launcher names such as `oodt start` and Java packages
`org.apache.oodt.*` are unchanged on purpose.

```
crawl → index → map → reduce
 Tika    Solr    RAT    logs
```

Source and issues: <https://github.com/chrismattmann/drat>

Website: <https://chrismattmann.github.io/drat/>

# Getting started

1. [Installation](Installation) — JDK 21, Maven 3, unpack the distribution
2. [How to Run](How-to-Run) — `oodt start` then `drat go`
3. [Interacting with DRAT](Interacting-with-DRAT) — Proteus, OPSUI, Solr, CSV
4. [Re-running DRAT](Re-running-DRAT) — `drat reset` before the next tree

Working deployments: this repo. DRAT is itself a
[RADiX](https://github.com/chrismattmann/mnemosyne/wiki/RADiX-Powered-By-OODT)
stack on Mnemosyne.

# Commands

| Command | What it does |
|---|---|
| `drat go <repo>` | Crawl, index, map, reduce |
| `drat crawl / index / map / reduce` | The four steps by hand |
| `drat reset` | Clear crawl state; keep stats |
| `drat delstats` | Clear the statistics Solr core |
| `dratseq` | Many repos, one after another |
| `dratstats.py` | Per-repo stats into Solr |

# Heritage

DRAT ran license audits at DARPA XDATA scale and on the Computational
Infrastructure for Geodynamics. It was an Apache top-level project; Apache DRAT
was retired with OODT. This repository is the continuation (`ai.mattmann.drat`,
version `1.1-SNAPSHOT`).

A 2014 talk: [YouTube](https://www.youtube.com/watch?v=9w3fpnNWdIE).

Vagrant, Apache release process, and OODT 1.9 XML-RPC workarounds live under
[Old](Old).
