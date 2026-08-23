# How to Run

`$DRAT_HOME` is the unpacked distribution from [Installation](Installation).
Start the stack, then point DRAT at a local tree.

```bash
$DRAT_HOME/bin/oodt start
```

Wait until File Manager (`9000`), Workflow (`9001`), Resource Manager (`9002`),
and Tomcat (`8080`) are up. A running manager at `http://localhost:9000/`
answers `Method GET not implemented (try POST)`.

## Automated

```bash
$DRAT_HOME/bin/drat go $HOME/your-repo
```

That crawls the tree, indexes it into Solr, partitions by MIME type, runs RAT
on each partition, and reduces the logs.

Options:

```bash
$DRAT_HOME/bin/drat go --exclude .git $HOME/your-repo
$DRAT_HOME/bin/drat go --full-wipe $HOME/your-repo
```

`--exclude` skips paths matching that name (see [RegEx exclude file](RegEx-exclude-file)).
`--full-wipe` also clears the statistics Solr core before the run. `go` always
resets live crawl state first.

## Manual

```bash
$DRAT_HOME/bin/drat crawl $HOME/your-repo
$DRAT_HOME/bin/drat index $HOME/your-repo
$DRAT_HOME/bin/drat map
$DRAT_HOME/bin/drat reduce
```

`map` fires `urn:drat:MimePartitioner`. `reduce` fires `urn:drat:RatAggregator`
and will ask before running if mapper PGEs are still up.

```
$DRAT_HOME/bin/drat help
```

When you are done: `$DRAT_HOME/bin/oodt stop`.

UIs and CSV output: [Interacting with DRAT](Interacting-with-DRAT).
Another tree: [Re-running DRAT](Re-running-DRAT).
Many trees: [DRAT Sequential](DRAT-Sequential).
