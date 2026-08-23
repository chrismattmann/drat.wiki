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

## Environment

```bash
export JAVA_HOME=/path/to/jdk-21
export DRAT_HOME=$HOME/drat/deploy
export FILEMGR_URL=http://localhost:9000
export WORKFLOW_URL=http://localhost:9001
export RESMGR_URL=http://localhost:9002
export SOLR_DRAT_URL=http://localhost:8080/solr/drat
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
