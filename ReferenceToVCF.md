##Motivation

Creates a VCF containing all the possible substitutions from a Reference Genome.

##Compilation

See also [[Compilation]].

```bash
$  ant referencetovcf
```

##Synopsis

```
$ java -jar dist/referencetovcf.jar [options] reference.fa
```
The reference must be indexed with samtools faidx

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-L (file)</th><td>limit to this BED file.</th></tr>
<tr><th>-d (int)</th><td>generate deletions (size).</th></tr>
<tr><th>-i (int)</th><td>generate insertions (size).</th></tr>
<tr><th>-g</th><td>group ALT for same REF.</th></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/ReferenceToVCF.java

##Example

```bash
$   java -jar dist/referencetovcf.jar -L regions.bed -i 1 -d 1  human_g1k_v37.fasta | cut -f 1-5

#CHROM	POS	ID	REF	ALT
1	10874	.	A	C
1	10874	.	A	G
1	10874	.	A	T
1	10874	.	AC	AGC
1	10874	.	ACA	AA
1	10875	.	C	A
1	10875	.	C	G
1	10875	.	C	T
1	10875	.	CA	CTA

```

##See also

* 

##History

* 2014: Creation

