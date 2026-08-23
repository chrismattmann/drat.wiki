# Re-running DRAT

## Same tree, run again

`drat go` already resets live crawl state. To do it by hand while the stack is
up:

```bash
$DRAT_HOME/bin/drat reset
```

That removes runtime workflow state, the File Manager catalog, the `drat` Solr
core data, and `$DRAT_HOME/data/archive` / `data/jobs`. Historical stats in the
`statistics` core stay. Restart if the script tells you to:

```bash
$DRAT_HOME/bin/oodt stop
$DRAT_HOME/bin/oodt start
```

To drop stats as well:

```bash
$DRAT_HOME/bin/drat delstats
# or
$DRAT_HOME/bin/drat go --full-wipe $HOME/your-repo
```

File Manager aliases from [Installation](Installation) can delete leftover
products:

```bash
fmquery "ProductType:RatLog" | fmdel
fmquery "ProductType:RatAggregateLog" | fmdel
```

## A different tree

```bash
$DRAT_HOME/bin/oodt stop
$DRAT_HOME/bin/drat reset
$DRAT_HOME/bin/oodt start
$DRAT_HOME/bin/drat go $HOME/other-repo
```

OODT-306 / `java.ext.dirs` notes are under [Old](Old/Re-running-DRAT).
