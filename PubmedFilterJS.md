##Motivation

Filters Pubmed/XML using javascript (Apache Rhino)

Context contain 'article' a  PubmedBookArticle or a PubmedArticle 
and 'index', the index in the XML file.

##Compilation

See also [[Compilation]].

```bash
$ make pubmedfilterjs
```

##Synopsis

```
$ java -jar dist//pubmedfilterjs.jar (stdin|file.xml) 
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

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/pubmed/PubmedFilterJS.java

##Example

<blockquote class="twitter-tweet" lang="en"><p>Same first and last author. Did you see this before? (via <a href="https://twitter.com/joedunckley">@joedunckley</a>) <a href="http://t.co/D0CEqC8UOu">http://t.co/D0CEqC8UOu</a></p>&mdash; Nicolas Robine (@notSoJunkDNA) <a href="https://twitter.com/notSoJunkDNA/statuses/506169374953447424">August 31, 2014</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

The javascript file:

```javascript
function getNamePart(author,type)
	{
	var L= author.lastNameOrForeNameOrInitialsOrSuffixOrCollectiveName;
	for(var i=0;i< L.size();++i)
		{
		if(L.get(i).getClass().getSimpleName().equals(type))
			{
			return L.get(i).value;
			}
		}
	return "";
	}

function lastName(author)
	{
	return getNamePart(author,"LastName");
	}
function foreName(author)
	{
	return getNamePart(author,"ForeName");
	}


function accept(article)
	{
	var authorList= article.medlineCitation.article.authorList;
	if(! authorList ) return false;
	var authors =authorList.author;
	if(!authors || authors.size()<3) return false;
	var first= authors.get(0);
	var last= authors.get( authors.size()-1);

	return  lastName(first).equals(lastName(last)) && 
		foreName(first).equals(foreName(last)) && 
		lastName(first).length() >0 &&
		foreName(first).length() >0 
		;
	}


accept(article);
```


```bash
java -jar dist/pubmeddump.jar '"Neuro Oncol"[TA]' |\
java -jar dist/pubmedfilterjs.jar -f authors.js |\
xmllint  --format -  | grep PMID

      <PMID Version="1">25165367</PMID>
      <PMID Version="1">25165328</PMID>
      <PMID Version="1">25165312</PMID>
      <PMID Version="1">25165305</PMID>
      <PMID Version="1">25165259</PMID>
      <PMID Version="1">25165229</PMID>
      <PMID Version="1">25165197</PMID>
```



##See also

* https://gist.github.com/lindenb/6bfb49fd8bc3dd27d99f
* [[PubmedDump]]
* [[SamJS]]
* [[VCFFilterJS]]
* [[UniprotFilterJS]]

##History

* 2014: Creation

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

## License

The project is licensed under the MIT license.

