##Motivation

Merge VCF Files.

##Compilation

See also [[Compilation]].

```bash
$  ant vcfmerge
```

##Synopsis

```
$ java -jar dist/vcfmerge.jar f1.vcf f2.vcf.gz f3.vcf.gz f4.vcf > out.vcf
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-s</th><td>Files are known to be sorted.</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/vcfmerge/VCFMerge2.java

##Example

```bash
$  find ./ -name "*.vcf.gz" | xargs java -jar dist/vcfmerge.jar   > out.vcf
```

##See also

* GATK CombineVariants https://www.broadinstitute.org/gatk/gatkdocs/org_broadinstitute_gatk_tools_walkers_variantutils_CombineVariants.php
* vcftools : http://vcftools.sourceforge.net/perl_module.html#vcf-merge

##History

* 2014: Creation

