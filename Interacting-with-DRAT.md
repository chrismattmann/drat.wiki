# Interacting with DRAT

With `$DRAT_HOME/bin/oodt start` up:

| URL | What |
|---|---|
| <http://localhost:8080/proteus/> | Vue Proteus UI |
| <http://localhost:8080/proteus-services/> | CXF REST API — [docs](DRAT-Proteus-REST-API) |
| <http://localhost:8080/opsui/> | Mnemosyne OPSUI |
| <http://localhost:8983/solr/> | Solr admin (`drat` and `statistics` cores) |

Proteus logs:

```bash
tail -f $DRAT_HOME/tomcat/logs/catalina.out | grep DRAT_LOG
```

## Aggregate RAT CSV

DRAT writes combined counts to `$DRAT_HOME/data/archive/rataggregate/*.csv`:

```
Notes,Binaries,Archives,Standards,Apache,Generated,Unknown
0,2,0,530,497,0,33
```

| Category | Meaning |
|---|---|
| Notes | Notes file |
| Binaries | Binary, no license |
| Archives | tar/zip/etc, no license |
| Standards | OSI license that is not ALv2 (BSD, MIT, LGPL, …) |
| Apache | Apache License |
| Generated | Generated source or binary |
| Unknown | License not recognized |

GUI walkthrough: [Proteus](Proteus---A-GUI-for-DRAT).
