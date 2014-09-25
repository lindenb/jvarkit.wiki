##Motivation

Annotate a VCF with the UCSC genome hub tracks for Ensembl Regulation.

##Compilation

This program **requires** the [[BigWigLibrary]] library for java.

See also [[Compilation]].

```bash
$  ant vcfensemblreg
```

##Synopsis

```
$ java -jar dist/vcfensemblreg.jar [options] (stdin|in.vcf) > out.vcf 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th> -d (url)</th><td>trackDB.txt URL. Default is: http://ngs.sanger.ac.uk/production/ensembl/regulation/hg19/trackDb.txt</td></tr>
<tr><th> -t (dir)</th><td>. Add a temporary directory.</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/ensemblreg/VcfEnsemblReg.java

##Example

```bash
$  curl -kLs "https://raw.githubusercontent.com/jamescasbon/PyVCF/master/vcf/test/gatk.vcf" |\
   java -jar dist/vcfensemblreg.jar > out.vcf

```

##See also

*

##History

* 2014: Creation

