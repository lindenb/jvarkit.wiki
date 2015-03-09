download 2DRQ : http://d2rq.org/ & unzip it.

```
$ curl -kLo d2rq-0.8.1.zip "https://github.com/downloads/d2rq/d2rq/d2rq-0.8.1.zip"
$ unzip d2rq-0.8.1.zip
$ cd d2rq-0.8.1
```

create anonymous mysql user

```sql
$ CREATE USER 'anonymous'@'localhost' ;
$ GRANT SELECT ON xdb.* TO 'anonymous'@'localhost'  ;
```

generate default mapping
```
bash generate-mapping -u anonymous "jdbc:mysql://localhost/xdb"
```

output:
```n3
(...)

map:database a d2rq:Database;
	d2rq:jdbcDriver "com.mysql.jdbc.Driver";
	d2rq:jdbcDSN "jdbc:mysql://localhost/xdb";
	d2rq:username "anonymous";
	jdbc:autoReconnect "true";
	jdbc:zeroDateTimeBehavior "convertToNull";
	.

# Table allele
map:allele a d2rq:ClassMap;
	d2rq:dataStorage map:database;
	d2rq:uriPattern "allele/@@allele.id@@";
	d2rq:class vocab:allele;
	d2rq:classDefinitionLabel "allele";
	.
(...)
```

start D2RQ server

```
$ bash ./d2r-server --verbose ~/src/jvarkit-git/src/main/resources/d2rq/d2rq_mapping.n3
```

open firefox at  http://localhost:2020/

# SPARQL

## List Sequence ontology terms

```sparql
SELECT  ?acn
WHERE
{
  ?so a owl:Class .
  ?so rdfs:label ?acn . 
} LIMIT 10
```
