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
<tr><td>-R (file)</td><td>indexed Fasta genome REFERENCE.  Required. </td></tr>
<tr><td>-k (uri)</td><td>KnownGene data URI/File. should look like http://hgdownload.cse.ucsc.edu/goldenPath/hg19/database/knownGene.txt.gz . Beware chromosome names are formatted the same as your REFERENCE.  Default value: http://hgdownload.cse.ucsc.edu/goldenPath/hg19/database/knownGene.txt.gz</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

## Usage 

```
java -jar dist/vcfpredictions.jar -R ref.fa -k knownGene.txt.hz (stdin|in.vcf) > out.vcf
```


## Example

```bash
java -jar  dist/vcfpredictions.jar  \
	-R human_g1k_v37.fasta \
	-k <(curl  "http://hgdownload.cse.ucsc.edu/goldenPath/hg19/database/knownGene.txt.gz" | gunzip -c | awk -F '   ' '{if($2 ~ ".*_.*") next; OFS="        "; gsub(/chr/,"",$2);print;}'  ) \
	I=~/WORK/variations.gatk.annotations.vcf.gz | bgzip > result.vcf.gz
```
## See also

*  http://plindenbaum.blogspot.fr/2013/10/yes-choice-of-transcripts-and-software.html

## History

* 2013-Dec : moved to a standard arg/argv command line.