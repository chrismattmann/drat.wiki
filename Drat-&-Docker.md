# Docker

The image is built from the [Dockerfile](https://github.com/chrismattmann/drat/blob/master/Dockerfile)
in this repo: `eclipse-temurin:21-jdk-jammy` plus the DRAT distribution tarball.
There is no current GitLab registry image to `docker pull`.

## Build

```bash
git clone https://github.com/chrismattmann/drat.git
cd drat
mvn clean install
docker build -t drat .
```

The `COPY` line expects `distribution/target/dms-distribution-1.1-SNAPSHOT-bin.tar.gz`.
That is what `mvn install` produces.

## Run

```bash
docker run --rm \
  -p 8080:8080 -p 9000:9000 -p 9001:9001 -p 9002:9002 \
  -e JAVA_HOME=/opt/java/openjdk \
  drat
```

The container sets `DRAT_HOME=/root/drat/deploy` and starts with
`$DRAT_HOME/bin/oodt start`, then tails `logs/oodt.out`.

UIs on the host: [Interacting with DRAT](Interacting-with-DRAT). To audit a
tree, exec in and run `drat go` against a path you have mounted.

Vagrant (`precise64`, Oracle Java 7, `apache/drat`) is under [Old](Old/Vagrant).
