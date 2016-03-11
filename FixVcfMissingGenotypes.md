##Motivation

after a VCF-merge, read a VCF, look back at some BAMS to tells if the missing genotypes were homozygotes-ref or not-called. If the number of reads is greater than __min.depth__, then the missing genotypes is said hom-ref.

##Compilation

See also [[Compilation]].

```bash
$ make fixvcfmissinggenotypes
```

##Synopsis

```
$ java -jar dist/fixvcfmissinggenotypes.jar [options] (stdin|in.vcf)
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-f (file.list)</th><td>file containing the list of path to indexed BAM path with read Groups. End args with '--'</td></tr>
<tr><th>-d (int)</th><td>minimal depth</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/FixVcfMissingGenotypes.java

##Example

```bash
$ yourtool-mergingvcf 1.vcf 2.vcf 3.vcf > merged.vcf
$ find ./ -name "*.bam" > bams.list
$  java -jar dist/fixvcfmissinggenotypes.jar -f bams.list < merged.vcf > out.vcf
```

```bash
$ find DIR1 -name "PREFIX_*_variations.gatk.annotations.vcf.gz" |\
grep -E '(S1|S2|S3|S4)' |\
xargs perl  vcftools_0.1.12b/perl vcftools_0.1.12b/bin/vcf-merge |\
java -jar dist/fixvcfmissinggenotypes.jar -d 10 -f <( find DIR1 -name "PREFIX_*final.bam"  | grep -E '(S1|S2|S3|S4)' ) |\
gzip --best > out.vcf.gz
```

##See also

* https://www.biostars.org/p/119007/

##History

* 2014: Creation

