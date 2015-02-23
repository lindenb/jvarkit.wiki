##Motivation

My colleague Estelle asked: in all the BAM we sequenced, can you give me the depth at a given position ?

##Compilation

See also [[Compilation]].

```bash
$ make findallcoverageatposition
```

##Synopsis

```
$ java -jar dist/findallcoverageatposition.jar -p [pos] (stdin|file) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-p (chrom:pos)</th><td>Set position to find. Required.</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/FindAllCoverageAtPosition.java

##Example

```bash
$ find ./  -type f -name "*.bam" |\
   java -jar dist/findallcoverageatposition.jar -p "chr2:1234" 


#File	CHROM	POS	SAMPLE	DEPTH	M	I	D	N	S	H	P	EQ	X
/path/to/Sample1.bam	2	1234	SAMPLE1	10	10	0	1	0	0	0	0	0	0
/path/to/Sample2.bam	2	1234	SAMPLE2	10	0	0	0	1	0	0	0	5	5
/path/to/Sample3.bam	2	1234	SAMPLE3	10	10	0	0	0	0	0	0	0	0

```

##See also

* https://twitter.com/pjacock/status/538300664334798848
* https://twitter.com/yokofakun/status/538300434109456385
* https://twitter.com/pjacock/status/538299549455233024
* [[FindAVariation]]

##History

* 2014: Creation

