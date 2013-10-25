Basic Variant Effect prediction

## Motivation

Basic Variant Effect prediction . First described in http://plindenbaum.blogspot.fr/2011/01/my-tool-to-annotate-vcf-files.html

Transcripts structure : it uses a file designed like the UCSC knownGenes. See http://genome.ucsc.edu/FAQ/FAQformat.html#format9

## Compilation

See also [[Compilation]]

```bash
ant vcfpredictions
```
## Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>REF=File</td><td>indexed Fasta genome REFERENCE.  Required. </td></tr>
<tr><td>KGURI=String</td><td>KnownGene data URI/File. should look like http://hgdownload.cse.ucsc.edu/goldenPath/hg19/database/knownGene.txt.gz . Beware chromosome names are formatted the same as your REFERENCE.  Default value: http://hgdownload.cse.ucsc.edu/goldenPath/hg19/database/knownGene.txt.gz</td></tr>
<tr><td>IN=String</td><td>VCF file/URL to process. Default stdin.  </td></tr>
<tr><td>OUT=File</td><td>VCF file to generate. Default stdout.</td></tr>
</table>

## Example

```bash
java -jar  dist/vcfpredictions.jar  \
	REF=human_g1k_v37.fasta \
	kgUri=<(curl  "http://hgdownload.cse.ucsc.edu/goldenPath/hg19/database/knownGene.txt.gz" | gunzip -c | awk -F '   ' '{if($2 ~ ".*_.*") next; OFS="        "; gsub(/chr/,"",$2);print;}'  ) \
	I=~/WORK/variations.gatk.annotations.vcf.gz | bgzip > result.vcf.gz
```
## See also

*  http://plindenbaum.blogspot.fr/2013/10/yes-choice-of-transcripts-and-software.html