# Proteus REST API

The REST API is a CXF JAX-RS application in
[`webapps/proteus-services`](https://github.com/chrismattmann/drat/tree/master/webapps/proteus-services).
After `$DRAT_HOME/bin/oodt start` it is mounted at:

**Base URL:** `http://localhost:8080/proteus-services`

The Vue UI lives separately at `http://localhost:8080/proteus/` and calls this
API under `/proteus-services/...`. Jackson is the JSON provider. There is no
Wicket mount and no Apiary copy of this surface.

UI: [Proteus](Proteus---A-GUI-for-DRAT)

## DRAT actions

`DratRestResource` — `@Path("/drat")`

JSON body for `go` / `index` / `crawl` (`DratRequestWrapper`):

```json
{
  "id": "",
  "repo": "/absolute/path/to/tree",
  "name": "optional display name",
  "loc_url": "",
  "description": "",
  "type": "project"
}
```

`repo` is the path DRAT crawls. The old `dirPath` field is not read.

| Method | Path | Body | Response |
|---|---|---|---|
| POST | `/drat/go` | JSON above | empty (204/void) |
| POST | `/drat/index` | JSON above | empty |
| POST | `/drat/crawl` | JSON above | empty |
| POST | `/drat/map` | none | empty |
| POST | `/drat/reduce` | none | empty |
| POST | `/drat/reset` | none | empty — live crawl state, keeps stats |
| POST | `/drat/fullReset` | none | empty — also clears stats |
| GET | `/drat/currentrepo` | — | `text/plain` current `repo` path |
| GET | `/drat/log` | — | `text/plain` DRAT temp log, or `Log is empty!` |

```bash
curl -X POST http://localhost:8080/proteus-services/drat/go \
  -H 'Content-Type: application/json' \
  -d '{"repo":"/tmp/example-src","name":"example"}'

curl -s http://localhost:8080/proteus-services/drat/currentrepo
curl -s http://localhost:8080/proteus-services/service/status/drat
```

The Vue control bar posts to `/proteus-services/drat/{go,crawl,index,map,reduce,reset}` with that JSON (`repo` is the path field in the bar).

## Status and catalog

`ServicesRestResource` — `@Path("/service")`

| Method | Path | Query | Response |
|---|---|---|---|
| GET | `/service/status/drat` | — | `text/plain` DRAT step: `IDLE`, `CRAWL`, `INDEX`, `MAP`, `REDUCE`, `RESET`, … (uppercased) |
| GET | `/service/status/oodt` | — | JSON string `"true"` or `"false"` — File/Workflow/Resource Manager all `UP` on localhost 9000/9001/9002 |
| GET | `/service/status/oodt/raw` | — | raw PCS health-monitor JSON |
| GET | `/service/products` | `topn` is **ignored** | JSON array of recent File Manager products |
| GET | `/service/repo/breakdown/mime` | `limit` (optional int; default `0`) | MIME breakdown |
| GET | `/service/repo/breakdown/license` | — | license breakdown from RAT logs |
| GET | `/service/repo/size` | `dir` (optional path) | `{ "numberOfFiles": N, "memorySize": bytes }` |
| GET | `/service/repo/licenses/unapproved` | — | unapproved files per RAT instance |

Product objects (`ProductItem`):

```json
{
  "title": "…",
  "description": "…",
  "pubDate": "…",
  "casSource": "…",
  "source": "…",
  "link": "…"
}
```

Breakdown objects (`BreakdownItem`):

```json
{
  "type": "application/json",
  "numberOfObjects": 12,
  "weight": 0.4
}
```

`weight` is `numberOfObjects / total`. MIME breakdown is filled during crawl.
License breakdown and unapproved files come from RAT logs after map/reduce.

Unapproved (`UnapprovedLicensesItem`):

```json
{
  "ratId": 3,
  "unapprovedFiles": ["/path/to/file"]
}
```

`/service/repo/size` with no `dir` defaults to DRAT's temp unzip directory
(`FileConstants.DRAT_TEMP_UNZIPPED_PATH`), not `$DRAT_HOME/data/staging`.

## File Manager

`FileManagerRestResource` — `@Path("/filemanager")`

| Method | Path | Response |
|---|---|---|
| GET | `/filemanager/progress` | `{ "crawledFiles": N }` — count of `GenericFile` products, or `0` if File Manager is down |

The Vue statistics pane polls this during a run.

## Workflow

`WorkflowRestResource` — `@Path("/workflowservice")`

| Method | Path | Body | Response |
|---|---|---|---|
| POST | `/workflowservice/dynamic` | `{ "taskIds": ["urn:drat:MimePartitioner"] }` | `text/plain` `OK` or `Failed to connect to client Url` |

`taskIds` is a list of workflow task URNs (for example `urn:drat:MimePartitioner`, `urn:drat:RatAggregator`).

## Notes

- Context path is **`/proteus-services`**, not `/proteus`. `/proteus` is the Vue app.
- CXF servlet maps `/*` on that context (`web.xml`).
- `map` / `reduce` / `reset` / `fullReset` take no JSON body.
- `/service/products?topn=` is still sent by the UI; the resource does not read `topn`.
- `/service/repo/breakdown/license` has no `limit` parameter.
- Solr queries used by the Vue charts (`/solr/drat/...`, `/solr/statistics/...`) are Solr, not this API. Solr admin is `http://localhost:8983/solr/`.
