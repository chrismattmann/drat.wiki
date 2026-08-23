# Sequential

`dratseq` runs DRAT on many local trees, one after another, and copies
`$DRAT_HOME/data` aside after each. Use it when you have a list of checkouts
and want a separate dump per repo.

Needs `JAVA_HOME` (JDK 21) and `DRAT_HOME`.

```bash
$DRAT_HOME/bin/dratseq run /path/to/repos.txt /path/to/output
$DRAT_HOME/bin/dratseq help
```

`repos.txt` — one absolute path per line:

```
/src/tika
/src/nutch
```

For each line that exists, the script starts the stack, runs DRAT, stops,
copies `$DRAT_HOME/data` to a subdirectory of the output path, and resets.
The subdirectory name is the path with `/` turned into `_`, plus a
`YYYYmmddHHMMSS` timestamp (`src_tika_20150919090532`).
