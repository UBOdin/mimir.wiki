This page outlines how to interact with mimir on the command line.

## Getting Mimir

#### Install with Homebrew

```
$> brew tap UBOdin/ubodin
$> brew install mimir
$> mimir --help
```

#### Download the Jar

Download the latest self-contained jar:
* [v0.2-SNAPSHOT](http://maven.mimirdb.info/info/mimirdb/mimir-core_2.10/0.2-SNAPSHOT/Mimir.jar)
* [v0.1](http://maven.mimirdb.info/info/mimirdb/mimir-core_2.10/0.1/Mimir.jar)

Run it with 
```
$> java -jar Mimir.jar [options]
```

## Command Line Options

* **--db [db path]**: Specify the path to the db to use.  (Default: 'debug.db)
* **--driver [sqlite|oracle|gprom]**: Specify which database driver to use.
* **-X[experimental-opt]**: Activate an experimental option
    * **-XINLINE-VG**: Enable variable generation inlining (makes queries faster, but only supported in SQLite)
    * **-XSILENT-TEST**: Iterate through, but do not print the results of queries (for performance testing)
    * **-XNO-BG-CACHE**: Disable best guess cache construction.