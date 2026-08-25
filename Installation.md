# Installation

Runtime: **JDK 21**, **Maven 3**, **Python 3** with `requests`. Coordinates:
`ai.mattmann.drat` / `1.1-SNAPSHOT`, on [Mnemosyne](https://github.com/chrismattmann/mnemosyne)
`1.11.0` from Maven Central. Do not mix `org.apache.oodt:*` onto the classpath.

Clone **this** repo, not `apache/drat`.

```bash
git clone https://github.com/chrismattmann/drat.git
cd drat
python3 -m pip install requests
mvn clean install
mkdir -p ~/drat/deploy
tar -C ~/drat/deploy -xzf distribution/target/dms-distribution-*-bin.tar.gz
```

## Solr

Solr is bundled. It runs as its own application on port 8983 with its own
Jetty, started and stopped by `bin/oodt` alongside everything else, and is no
longer a war inside DRAT's Tomcat.

That change was forced rather than chosen: Solr deprecated the war in 5.x and
removed it in 6.0, so the 4.2.1 war DRAT used could not be moved forward at
all. It now ships Solr 10.

Two directories, and the distinction matters if you upgrade later:

| | |
|---|---|
| `solr-server/` | the engine -- `bin/solr`, `server/`, its Jetty. Replaceable wholesale |
| `solr/` | the Solr home -- the `drat` and `statistics` cores, their configuration and their data |

`SOLR_PORT` overrides the default 8983 if something else already has it.

**Indexes do not carry over.** Lucene reads one major version back and this is
4.x to 10, so an existing `solr/*/data` cannot be opened. DRAT's Solr content
is derived rather than authoritative -- `drat reset` wipes both cores as a
matter of course -- so this is a re-run of the audit, not lost data. Delete
the old `data` directories and let DRAT rebuild them.

## Environment

```bash
export JAVA_HOME=/path/to/jdk-21
export DRAT_HOME=$HOME/drat/deploy
export FILEMGR_URL=http://localhost:9000
export WORKFLOW_URL=http://localhost:9001
export RESMGR_URL=http://localhost:9002
export SOLR_DRAT_URL=http://localhost:8983/solr/drat
export WORKFLOW_HOME=$DRAT_HOME/workflow
export FILEMGR_HOME=$DRAT_HOME/filemgr
export PGE_ROOT=$DRAT_HOME/pge
export PCS_HOME=$DRAT_HOME/pcs
export PATH=$JAVA_HOME/bin:$DRAT_HOME/bin:$PATH
```

`GANGLIA_URL` still appears in some launchers. You can leave it unset unless you
actually have a Ganglia host.

## File Manager aliases

`java.ext.dirs` is gone (Java 9 removed the extension mechanism). Use `-cp`:

```bash
alias fmquery="java -Dorg.apache.oodt.cas.filemgr.properties=\$FILEMGR_HOME/etc/filemgr.properties -cp \"\$FILEMGR_HOME/lib/*\" org.apache.oodt.cas.filemgr.tools.QueryTool --url \$FILEMGR_URL --lucene -query "
alias fmdel="java -Dorg.apache.oodt.cas.filemgr.properties=\$FILEMGR_HOME/etc/filemgr.properties -cp \"\$FILEMGR_HOME/lib/*\" org.apache.oodt.cas.filemgr.tools.DeleteProduct --fileManagerUrl \$FILEMGR_URL --read"
alias metdump="java -cp \"\$FILEMGR_HOME/lib/*\" org.apache.oodt.cas.filemgr.tools.MetadataDumper --url \$FILEMGR_URL --out . --productId "
```

## macOS open-file limits

Proteus and the managers open a lot of files. If you hit `Too many open files`
on macOS, raise `ulimit -n` (and the corresponding `launchctl` limit). The
old XML-RPC-era Mac FAQ is under [Old](Old/Running-DRAT-on-Mac---FAQ).

## Next

[How to Run](How-to-Run). Docker: [Drat & Docker](Drat-&-Docker).
Vagrant-based installs are under [Old](Old/Vagrant).
