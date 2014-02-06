##Motivation

remove clipped bases from BAM. See: http://www.biostars.org/p/84452/

##Compilation

See also [[Compilation]].

```bash
$  ant biostar84452
```


##Synopsis

```
$ java -jar dist/biostar84452.jar (stdin|in.bam|in.sam) > out.sam
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-b</th><td>binary output</td></tr>
<tr><th>-c (integer)</th><td>compression level</td></tr>
<tr><th>-o (file.bam)</th><td>output (default:stdout)</td></tr>
<tr><th>-t (tag)</th><td>tag to flag samrecord as processed. default:XS</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/biostar/Biostar84452.java

##Example

```bash


$  java -jar dist/biostar84452.jar samtools-0.1.18/examples/toy.sam > out.sam

@HD	VN:1.4	SO:unsorted
@SQ	SN:ref	LN:45
@SQ	SN:ref2	LN:40
@PG	ID:0	PN:com.github.lindenb.jvarkit.tools.biostar.Biostar84452	VN:b5ebf67dd2926d8a6afadb4d1e36a4959508057f	CL:samtools-0.1.18/examples/toy.sam
(...)
r002	0	ref	9	0	2I6M1P1I1P1I4M2I	*	0	0	AAAGATAAGGGATAAA	*
(...)


$ grep r002 samtools-0.1.18/examples/toy.sam
r002	0	ref	9	30	1S2I6M1P1I1P1I4M2I	*	0	0	AAAAGATAAGGGATAAA	*

```

##See also

* http://www.biostars.org/p/84452/

##History

* 2013: Creation
* 2014-Fev: modified for Jean-Marc Lassance. Added option -t for compatibility with cufflinks.

