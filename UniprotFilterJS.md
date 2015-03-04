##Motivation

Filters Uniprot XML with a javascript  (java rhino) expression. Context contains 'entry' an uniprot entry created with 

```
xjc -p org.uniprot  "http://www.uniprot.org/support/docs/uniprot.xsd"
```

and 'index', the index in the XML file

##Compilation

See also [[Compilation]].

```bash
$  make uniprotfilterjs
```

##Synopsis

```
$ java -jar dist/uniprotfilterjs.jar (stdin|file) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>-f (file)</td><td>javascript file </td></tr>
<tr><td>-e (expression)</td><td>javascript expression  </td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/UniprotFilterJS.java

##Example
the following script get the human (id=9606) uniprot entries having an id in ensembl:

```javascript
function accept(e)
	{
	var ok=0,i;
	/* check organism is human */
	if(e.getOrganism()==null) return false;
	var L= e.getOrganism().getDbReference();
	if(L==null) return false;
	for(i=0;i<L.size();++i)
		{
		if(L.get(i).getId()=="9606") {ok=1;break;}
		}
	if(ok==0) return false;
	ok=0;
	L= e.getDbReference();
	if(L==null) return false;
	for(i=0;i<L.size();++i)
		{
		if(L.get(i).getType()=="Ensembl") {ok=1;break;}
		}
	return ok==1;
	}
accept(entry);
```


```bash
$   curl -skL "ftp://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/complete/uniprot_sprot.xml.gz" | gunzip -c |\
java -jar dist/uniprotfilterjs.jar  -f filter.js > output.xml
```

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

##See also

* [[PubmedFilterJS]]

##History

* 2015 : Creation

## License

The project is licensed under the MIT license.
