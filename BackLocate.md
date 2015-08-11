##Motivation

Mapping a mutation on a protein back to the genome.


See http://plindenbaum.blogspot.fr/2011/03/mapping-mutation-on-protein-to-genome.html

##Compilation

See also [[Compilation]].


```bash
$ make backlocate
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
<tr><th> -R (fasta)</th><td>The reference sequence as a FASTA file and indexed with samtools faidx.  </td></tr>
<tr><th> -k (knownGene)</th><td>UCSC KnownGene URI/File . e.g: http://hgdownload.cse.ucsc.edu/goldenPath/hg19/database/knownGene.txt.gz chromosomes must be named the same way than the REF sequence. Default http://hgdownload.cse.ucsc.edu/goldenPath/hg19/database/kgXref.txt.gz </td></tr>
<tr><th> -x (kgXRef uri/file)</th><td> UCSC kgXref URI/File  Default:http://hgdownload.cse.ucsc.edu/goldenPath/hg19/database/kgXref.txt.gz </td></tr>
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
$  echo -e "NOTCH2\tP1090M" | java -jar dist/backlocate.jar -R hg19.fa
(...)
[WARNING/BackLocate] 2014-11-05 12:03:08 "The reference doesn't contain chromosome chr17_ctg5_hap1"
[WARNING/BackLocate] 2014-11-05 12:03:15 "The reference doesn't contain chromosome chr4_ctg9_hap1"
[WARNING/BackLocate] 2014-11-05 12:03:16 "The reference doesn't contain chromosome chr6_apd_hap1"
[WARNING/BackLocate] 2014-11-05 12:03:16 "The reference doesn't contain chromosome chr6_cox_hap2"
[WARNING/BackLocate] 2014-11-05 12:03:16 "The reference doesn't contain chromosome chr6_dbb_hap3"
[WARNING/BackLocate] 2014-11-05 12:03:16 "The reference doesn't contain chromosome chr6_mann_hap4"
[WARNING/BackLocate] 2014-11-05 12:03:16 "The reference doesn't contain chromosome chr6_mcf_hap5"
[WARNING/BackLocate] 2014-11-05 12:03:16 "The reference doesn't contain chromosome chr6_qbl_hap6"
[WARNING/BackLocate] 2014-11-05 12:03:16 "The reference doesn't contain chromosome chr6_ssto_hap7"
(...)
[INFO/BackLocate] 2014-11-05 12:03:18 "genes:78963"
[INFO/BackLocate] 2014-11-05 12:03:18 "loading http://hgdownload.cse.ucsc.edu/goldenPath/hg19/database/kgXref.txt.gz"
[INFO/BackLocate] 2014-11-05 12:03:24 "kgxref:28493"
(...)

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
* https://www.biostars.org/p/116366/

##History


* 2014: Moved to jvarkit
* Nov 2014 : removed all the dependencies to SQL and DAS; use a local indexed genome.
* Aug 2015 : Added a new column "potention var codon" (as https://twitter.com/_ramrs/status/631123002005061633 ) , renamed "codon" to "wild codon"
