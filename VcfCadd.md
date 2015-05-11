##Motivation

Annotate a **VCF** with  **Combined Annotation Dependent Depletion (CADD**) (Kircher & al. A general framework for estimating the relative pathogenicity of human genetic variants. Nat Genet. 2014 Feb 2. doi: 10.1038/ng.2892. PubMed http://www.ncbi.nlm.nih.gov/pubmed/24487276. )


##Compilation

See also [[Compilation]].

```bash
$ make vcfcadd
```

##Synopsis

```
$ java -jar dist/vcfcadd.jar [options] (stdin|file.vcf) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-u (uri)</th><td>Combined Annotation Dependent Depletion (CADD) Tabix index file/URL . Faster is the uri is a local file. Default: http://krishna.gs.washington.edu/download/CADD/v1.2/whole_genome_SNVs.tsv.gz</td></tr>
<tr><th>-o (out)</th><td>filename out. Default:stdout</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/VcfCadd.java

##Example

```bash
$  curl -s  "https://raw2.github.com/arq5x/gemini/master/test/ALL.wgs.phase1_release_v3.20101123.snps_indels_sv.sites.snippet.vcf" | \
 java -jar dist/vcfcadd.jar \
      -u "http://krishna.gs.washington.edu/download/CADD/v1.2/whole_genome_SNVs.tsv.gz" |\
 grep -E '(CADD|#)'

(...)
##INFO=<ID=CADD,Number=.,Type=String,Description="(Allele|Score|Phred) Score suggests that that variant is likely to be  observed (negative values) vs simulated(positive 
values).However, raw values do have relative meaning, with higher values indicating that a variant is more likely to be simulated (or -not observed-) and therefore more l
ikely to have deleterious effects.PHRED expressing the rank in order of magnitude terms. For example, reference genome single nucleotide variants at the 10th-% of CADD sc
ores are assigned to CADD-10, top 1% to CADD-20, top 0.1% to CADD-30, etc">
(..)
##VcfCaddCmdLine=-u http://krishna.gs.washington.edu/download/CADD/v1.0/1000G.tsv.gz
##VcfCaddVersion=6123910f68df940c1f3986d142f9b0414f76a43a
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO
1	1308871	.	A	T	6.20	.	AC1=2;AF1=1;CADD=T|-0.549120|0.089;...
1	1308982	.	A	G	6.98	.	AC1=2;AF1=1;CADD=G|-0.000088|3.329;...
1	1657021	.	T	C	3.02	.	AC1=2;AF1=1;CADD=C|-0.271229|0.740;...
(..)
```

##See also

* http://www.ncbi.nlm.nih.gov/pubmed/24487276

##History

* 2015: changed: now handle multiple alleles, only one INFO is set (ALT|Score|phred)
* 2014: Creation

