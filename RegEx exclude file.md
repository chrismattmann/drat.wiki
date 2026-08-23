# Exclude files

`drat crawl` and `drat go` take `--exclude <name>` to skip files and directories
whose path contains that name (`.git`, `.svn`, `node_modules`, …).

```bash
$DRAT_HOME/bin/drat crawl --exclude .svn /path/to/repo
$DRAT_HOME/bin/drat go --exclude .git /path/to/repo
```

The script turns the name into a path regex and sets `DRAT_EXCLUDE` for the
crawler's `RegExExcludeComparator`. You pass the literal name (`.git`), not a
hand-escaped pattern.
