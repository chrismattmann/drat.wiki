# Proteus

Proteus is the Vue.js UI for DRAT. It lives in
[`webapps/proteus`](https://github.com/chrismattmann/drat/tree/master/webapps/proteus)
(formerly `proteus-new`). After `$DRAT_HOME/bin/oodt start`:

| URL | What |
|---|---|
| <http://localhost:8080/proteus/> | Vue UI |
| <http://localhost:8080/proteus-services/> | CXF REST API — [docs](DRAT-Proteus-REST-API) |

Tomcat’s ROOT page redirects to `/proteus`. The old Wicket UI that used to be
`webapps/proteus` is gone; that module was renamed to `proteus-services` and
now only serves JSON.

From the bar you can **Go** (crawl + index + map + reduce), or run **Crawl**,
**Index**, **Map**, **Reduce**, or **Reset** against a local path. The UI polls
`/proteus-services` for DRAT status, File Manager progress, and recent
products. Solr charts talk to `/solr/drat` and `/solr/statistics` on the
same origin as the UI; Solr itself is the bundled server on
[8983](Installation).

## Summary

Projects table, MIME bubble chart, license and MIME pies. Empty until a run
has posted stats.

![Proteus summary](https://raw.githubusercontent.com/wiki/chrismattmann/drat/images/proteus-summary.png)

## Run a tree

**RUN** opens the dialog. `repo` is the absolute path. Action defaults to
**Go**.

![Proteus run dialog](https://raw.githubusercontent.com/wiki/chrismattmann/drat/images/proteus-run.png)

While a run is in progress the summary is replaced by the operations pane:
file list, progress (current DRAT step), crawl/index counts, RAT instance
counts, license and MIME breakdowns.

![Proteus during a run](https://raw.githubusercontent.com/wiki/chrismattmann/drat/images/proteus-run-progress.png)

## Audit

The Audit item in the drawer is the license audit summary (horizontal bars
once Solr has `type:software` stats).

![Proteus audit](https://raw.githubusercontent.com/wiki/chrismattmann/drat/images/proteus-audit.png)

Logs:

```bash
tail -f $DRAT_HOME/tomcat/logs/catalina.out | grep DRAT_LOG
curl -s http://localhost:8080/proteus-services/drat/log
```

The 2016 student requirements document and the old viz mockups are under
[Old](Old/DRAT-Proteus-Requirements-Page).
