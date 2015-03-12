##Motivation

Filter XML elements with a javascript  (java rhino) expression to reduce the size of the document during streaming, before processing with XSLT for example.

Context contain '__element__' the current element. It implementsthe interface Tag described in com.github.lindenb.jvarkit.tools.misc.SkipXmlElements

```java
	public interface Tag
		{
		public Tag getParent();
		/** get depth root element=1 */
		public int getDepth();
		public javax.xml.namespace.QName getQName();
		public String getLocalName();
		public String getNamespaceURI();
		public String getPrefix();
		public List<javax.xml.stream.events.Attribute> getAttributes();
		}

```
the script should return a number:

* 0 remove node and descendants
* 1 keep element
* 2 keep element and descendants


##Compilation

See also [[Compilation]].

```bash
$  make skipxmlelements
```

##Synopsis

```
$ java -jar dist/skipxmlelements.jar [options] (stdin|file) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>-f (file)</td><td>javascript file </td></tr>
<tr><td>-e (expression)</td><td>javascript expression  </td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/SkipXmlElements.java

##Example

```bash
$  java -jar dist-1.128/skipxmlelements.jar -e 'element.depth < 5;'  out.blastn.xml 
```
output:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE BlastOutput PUBLIC "-//NCBI//NCBI BlastOutput/EN" "http://www.ncbi.nlm.nih.gov/dtd/NCBI_BlastOutput.dtd">
<BlastOutput>
  <BlastOutput_program>blastn</BlastOutput_program>
  <BlastOutput_version>BLASTN 2.2.30+</BlastOutput_version>
  <BlastOutput_reference>Stephen F. Altschul, Thomas L. Madden, Alejandro A. Sch&amp;auml;ffer, Jinghui Zhang, Zheng Zhang, Webb Miller, and David J. Lipman (1997), "Gapped BLAST and PSI-BLAST: a new generation of protein database search programs", Nucleic Acids Res. 25:3389-3402.</BlastOutput_reference>
  <BlastOutput_db>GPIPE/9606/current/all_top_level GPIPE/9606/current/rna</BlastOutput_db>
  <BlastOutput_query-ID>1113</BlastOutput_query-ID>
  <BlastOutput_query-def>gi|11051787</BlastOutput_query-def>
  <BlastOutput_query-len>728</BlastOutput_query-len>
  <BlastOutput_param>
    <Parameters>
      <Parameters_expect>10</Parameters_expect>
      <Parameters_sc-match>2</Parameters_sc-match>
      <Parameters_sc-mismatch>-3</Parameters_sc-mismatch>
      <Parameters_gap-open>5</Parameters_gap-open>
      <Parameters_gap-extend>2</Parameters_gap-extend>
      <Parameters_filter>L;R -d repeatmasker/repeat_9606;m;</Parameters_filter>
    </Parameters>
  </BlastOutput_param>
  <BlastOutput_iterations>
    <Iteration>
      <Iteration_iter-num>1</Iteration_iter-num>
      <Iteration_query-ID>1113</Iteration_query-ID>
      <Iteration_query-def>gi|11051787</Iteration_query-def>
      <Iteration_query-len>728</Iteration_query-len>
      <Iteration_hits>
</Iteration_hits>
      <Iteration_stat>
  </Iteration_stat>
    </Iteration>
    <Iteration>
      <Iteration_iter-num>2</Iteration_iter-num>
      <Iteration_query-ID>1114</Iteration_query-ID>
      <Iteration_query-def>gi|10812511</Iteration_query-def>
      <Iteration_query-len>331</Iteration_query-len>
      <Iteration_hits>
</Iteration_hits>
      <Iteration_stat>
  </Iteration_stat>
    </Iteration>
    <Iteration>
      <Iteration_iter-num>3</Iteration_iter-num>
      <Iteration_query-ID>1115</Iteration_query-ID>
      <Iteration_query-def>gi|10811235</Iteration_query-def>
      <Iteration_query-len>629</Iteration_query-len>
      <Iteration_hits>
</Iteration_hits>
      <Iteration_stat>
  </Iteration_stat>
    </Iteration>
  </BlastOutput_iterations>
</BlastOutput>
```


## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

##See also

* https://gist.github.com/lindenb/6bfb49fd8bc3dd27d99f

##History

* 2015 : Creation

## License

The project is licensed under the MIT license.

