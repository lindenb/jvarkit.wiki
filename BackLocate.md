##Motivation

Mapping a mutation on a protein back to the genome.

This tools uses the **UCSC mysql database** and the **UCSC DAS server**.

See http://plindenbaum.blogspot.fr/2011/03/mapping-mutation-on-protein-to-genome.html

##Compilation

This tool requires the [[Mysql]] driver
See also [[Compilation]].


```bash
$  ant backlocate
```
##Input

a tab delimted file: 1st column is protein name, second is mutation (aa1POSaa2) 

##Synopsis

```
$ java -jar dist/backlocate.jar (stdin|file) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-b</th><td>ucsc genome build. Default hg19</td></tr>
<tr><th>-p</th><td>Print  mRNA & protein sequences. </td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/backlocate/BackLocate.java

##Example
mutation P->M at 1090 in NOTCH2
```bash
$  echo -e "NOTCH2\tP1090M" | java -jar dist/backlocate.jar
```

```tsv
#User.Gene	AA1	petide.pos.1	AA2	knownGene.name	knownGene.strandknownGene.AA	index0.in.rna	codon	base.in.rna	chromosome	index0.in.genomic	exon
##uc001eik.3
NOTCH2	P	1090	M	uc001eik.3	NEGATIVE	P	3267	CCA	C	chr1	120480548	Exon 20
NOTCH2	P	1090	M	uc001eik.3	NEGATIVE	P	3268	CCA	C	chr1	120480547	Exon 20
NOTCH2	P	1090	M	uc001eik.3	NEGATIVE	P	3269	CCA	A	chr1	120480546	Exon 20
##uc001eil.3
NOTCH2	P	1090	M	uc001eil.3	NEGATIVE	P	3267	CCA	C	chr1	120480548	Exon 20
NOTCH2	P	1090	M	uc001eil.3	NEGATIVE	P	3268	CCA	C	chr1	120480547	Exon 20
NOTCH2	P	1090	M	uc001eil.3	NEGATIVE	P	3269	CCA	A	chr1	120480546	Exon 20
```

##See also

* http://plindenbaum.blogspot.fr/2011/03/mapping-mutation-on-protein-to-genome.html
* https://github.com/lindenb/jvarkit/issues/14
* https://github.com/lindenb/jvarkit/issues/13

##History

* 2014: Moved to jvarkit

