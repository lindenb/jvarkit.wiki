##Motivation

Rename chromosomes in a VCF (eg. convert hg19/ucsc to grch37/ensembl). Rename the CHROM in variant as well as  in the ##contig headers.

##Compilation

See also [[Compilation]].

```bash
$  ant vcfrenamechr
```


##Usage

```
$ java -jar dist/vcfrenamechr.jar -f mapping.tsv -C (stdin|in.vcf) > out.vcf 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-f (file.tsv)</th><td>Mapping file. Format   (chrom-source\tchrom-dest\n)+</td></tr>
<tr><th>-i</th><td> if no mapping found, skip that record.</td></tr>
<tr><th>-C</th><td>if no mapping found, use the original name instead of throwing an error. </td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code:

https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/ConvertVcfChromosomes.java

##Example

```bash

```

##See also

* [[VcfSampleRename]]
* http://plindenbaum.blogspot.fr/2013/07/g1kv37-vs-hg19.html

##History

* 2013: Creation