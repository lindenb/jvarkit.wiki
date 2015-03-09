download 2DRQ : http://d2rq.org/ & unzip it.

```
$ curl -kLo d2rq-0.8.1.zip "https://github.com/downloads/d2rq/d2rq/d2rq-0.8.1.zip"
$ unzip d2rq-0.8.1.zip
$ cd d2rq-0.8.1
```

create anonymous mysql user

```sql
$ CREATE USER 'anonymous'@'localhost' ;
$ GRANT SELECT ON user_lindenb.* TO 'anonymous'@'localhost'  ;
```

generate default mapping
```
bash generate-mapping -u anonymous "jdbc:mysql://localhost/user_lindenb"
```

output:
```n3
@prefix map: <#> .
@prefix db: <> .
@prefix vocab: <vocab/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix d2rq: <http://www.wiwiss.fu-berlin.de/suhl/bizer/D2RQ/0.1#> .
@prefix jdbc: <http://d2rq.org/terms/jdbc/> .

map:database a d2rq:Database;
	d2rq:jdbcDriver "com.mysql.jdbc.Driver";
	d2rq:jdbcDSN "jdbc:mysql://localhost/user_lindenb";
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
map:allele__label a d2rq:PropertyBridge;
	d2rq:belongsToClassMap map:allele;
	d2rq:property rdfs:label;
	d2rq:pattern "allele #@@allele.id@@";
	.
map:allele_id a d2rq:PropertyBridge;
	d2rq:belongsToClassMap map:allele;
	d2rq:property vocab:allele_id;
	d2rq:propertyDefinitionLabel "allele id";
	d2rq:column "allele.id";
	d2rq:datatype xsd:integer;
	.
map:allele_bases a d2rq:PropertyBridge;
	d2rq:belongsToClassMap map:allele;
	d2rq:property vocab:allele_bases;
	d2rq:propertyDefinitionLabel "allele bases";
	d2rq:column "allele.bases";
	.

# Table chromosome
map:chromosome a d2rq:ClassMap;
	d2rq:dataStorage map:database;
	d2rq:uriPattern "chromosome/@@chromosome.id@@";
	d2rq:class vocab:chromosome;
	d2rq:classDefinitionLabel "chromosome";
	.

```



