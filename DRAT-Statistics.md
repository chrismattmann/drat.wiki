# Statistics

`dratstats.py` walks a list of repositories, records timing and RAT counts, and
posts them to the Solr `statistics` core (and to a dump directory). License
fields are stored as `license_*`, MIME facets as `mime_*`.

Needs `DRAT_HOME`, `JAVA_HOME` (JDK 21), `SOLR_DRAT_URL`, and `WORKFLOW_URL`.
Python 3.

```bash
python3 $DRAT_HOME/bin/dratstats.py /path/to/repos.txt /path/to/output
```

Each `repos.txt` line is:

```
/absolute/path  DisplayName  https://git-url  description
```

A sample file:
[`distribution/src/main/resources/conf/repos.txt`](https://github.com/chrismattmann/drat/blob/master/distribution/src/main/resources/conf/repos.txt).

Output directories follow the same path-flattening as [Sequential](DRAT-Sequential).

Counts captured: crawl/index/map/reduce start and end; Notes, Binaries,
Archives, Standards, Apache, Generated, Unknown; MIME facet counts from the
`drat` core.

The helper still has a couple of Python 2 print leftovers in `help()`. If
`help()` blows up, run it with the two path arguments instead.
