# Proteus

Proteus is the browser UI for DRAT. After `$DRAT_HOME/bin/oodt start`:

- UI: <http://localhost:8080/proteus-new/>
- REST: <http://localhost:8080/proteus/> — [API](DRAT-Proteus-REST-API)

From the UI you can run `go` / crawl / index / map / reduce against a local
directory, watch MIME and license breakdowns, and inspect unapproved files.

![Proteus](https://raw.githubusercontent.com/chrismattmann/drat/master/docs/images_for_wiki/viz_1.png)

Logs:

```bash
tail -f $DRAT_HOME/tomcat/logs/catalina.out | grep DRAT_LOG
```

The 2016 student requirements document and proposed mockups are under
[Old](Old/DRAT-Proteus-Requirements-Page).
