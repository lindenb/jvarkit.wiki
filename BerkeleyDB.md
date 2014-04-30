

Some tools require berkeleyDB java edition: http://www.oracle.com/technetwork/database/database-technologies/berkeleydb/downloads/index.html



## edit 'build.properties'

edit build.properties to configure the project: add the path to je-*.jar Something like:

```
(...)
berkeleydb.jar=/commun/data/packages/je-5.0.34/lib/je-5.0.34.jar
(...)
```

### See also

*  [[Compilation]]