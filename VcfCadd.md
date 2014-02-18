##Motivation

Annotate a **VCF** with  **Combined Annotation Dependent Depletion (CADD**) (Kircher & al. A general framework for estimating the relative pathogenicity of human genetic variants. Nat Genet. 2014 Feb 2. doi: 10.1038/ng.2892. PubMed http://www.ncbi.nlm.nih.gov/pubmed/24487276. )


##Compilation

See also [[Compilation]].

```bash
$  ant vcfcadd
```

##Synopsis

```
$ java -jar dist/vcfcadd.jar [options] (stdin|file.vcf) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-u (uri)</th><td>Combined Annotation Dependent Depletion (CADD) Tabix index file/URL . Faster is the uri is a local file. Default: http://krishna.gs.washington.edu/download/CADD/v1.0/whole_genome_SNVs.tsv.gz</td></tr>
<tr><th>-d (int)</th><td>buffer size . Default:100000</td></tr>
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
      -u "http://krishna.gs.washington.edu/download/CADD/v1.0/1000G.tsv.gz" |\
 grep -E '(CADD|#)'


(...)
##INFO=<ID=CADD_CScore,Number=1,Type=Float,Description="CADD CScore. Suggests that that variant is likely to be  observed (negative values) vs simulated(positive values).However, raw values do have relative meaning, with higher values indicating that a variant is more likely to be simulated (or -not observed-) and therefore more likely to have deleterious effects">
##INFO=<ID=CADD_PHRED,Number=1,Type=Float,Description="CADD PHRED. Expressing the rank in order of magnitude terms. For example, reference genome single nucleotide variants at the 10th-% of CADD scores are assigned to CADD-10, top 1% to CADD-20, top 0.1% to CADD-30, etc">
(..)
##VcfCaddCmdLine=-u http://krishna.gs.washington.edu/download/CADD/v1.0/1000G.tsv.gz
##VcfCaddVersion=6123910f68df940c1f3986d142f9b0414f76a43a
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO
1	10583	rs58108140	G	A	100	PASS	CADD_CScore=-0.237167;CADD_PHRED=2.856;ERATE=0.0161;EUR_AF=0.21;LDAF=0.2327;RSQ=0.4319;SNPSOURCE=LOWCOV;THETA=0.0046;VT=SNP
1	10611	rs189107123	C	G	100	PASS	CADD_CScore=-0.203049;CADD_PHRED=3.015;ERATE=0.0048;EUR_AF=0.02;LDAF=0.0479;RSQ=0.3475;SNPSOURCE=LOWCOV;THETA=0.0077;VT=SNP
1	13302	rs180734498	C	T	100	PASS	CADD_CScore=-1.293455;CADD_PHRED=0.039;ERATE=0.0058;EUR_AF=0.14;LDAF=0.1573;RSQ=0.6281;SNPSOURCE=LOWCOV;THETA=0.0048;VT=SNP
1	13327	rs144762171	G	C	100	PASS	CADD_CScore=-1.998018;CADD_PHRED=0.007;ERATE=0.0012;EUR_AF=0.04;LDAF=0.0359;RSQ=0.6482;SNPSOURCE=LOWCOV;THETA=0.0204;VT=SNP
1	13980	rs151276478	T	C	100	PASS	CADD_CScore=-0.25518;CADD_PHRED=2.773;ERATE=0.0034;EUR_AF=0.02;LDAF=0.0525;RSQ=0.3603;SNPSOURCE=LOWCOV;THETA=0.0139;VT=SNP
1	30923	rs140337953	G	T	100	PASS	CADD_CScore=-0.934226;CADD_PHRED=0.371;ERATE=0.0183;EUR_AF=0.73;LDAF=0.6576;RSQ=0.5481;SNPSOURCE=LOWCOV;THETA=0.0162;VT=SNP
1	46402	rs199681827	C	CTGT	31	PASS	CADD_CScore=-0.534371;CADD_PHRED=1.57;ERATE=0.0072;LDAF=0.0903;RSQ=0.0960;THETA=0.0121;VT=INDEL
1	47190	rs200430748	G	GA	192	PASS	CADD_CScore=-0.604625;CADD_PHRED=1.302;ERATE=0.0041;LDAF=0.0628;RSQ=0.2883;THETA=0.0153;VT=INDEL
(..)
```

##See also

* http://www.ncbi.nlm.nih.gov/pubmed/24487276

##History

* 2014: Creation

