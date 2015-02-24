##Motivation

Only prints variants that are contained/not contained into another VCF.

##Compilation

See also [[Compilation]].

```bash
$ make vcfin
```

##Synopsis

```
$ java -jar dist/vcfin.jar database.vcf.gz (stdin|file.vcf) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-t</th><td>The VCF-database is a TABIX indexed database</td></tr>
<tr><th>-i</th><td>inverse. Print variants that are not part of the VCF-database</td></tr>
<tr><th>-A</th><td>When set: requires that all user ALT alleles are found in the VCF-database</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/vcfcmp/VcfIn.java

##Example

list variants found with gatk AND samtools, keep the variants with http://www.sequenceontology.org/browser/current_release/term/SO:0001818 , remove variants found in a previous alignment (samtools or gatk)

```bash
#!/bin/bash

ls Samples | while read S
do
gunzip -c NEWALIGN/{S}.gatk.vcf.gz |\
        java -jar jvarkit-git/dist/vcffilterso.jar -A SO:0001818 |\
        java -jar jvarkit-git/dist/vcfin.jar NEWALIGN/{S}.samtools.vcf.gz |\
        java -jar jvarkit-git/dist/vcfin.jar -i OLDALIGN/{S}.samtools.vcf.gz |
        java -jar jvarkit-git/dist/vcfin.jar -i OLDALIGN/${S}.gatk.vcf.gz |
        grep -vE '^#' |
        awk -v S=${S} -F '      ' '{printf("%s\t%s\t%s\t%s\t%s\t%s\t%s\n",S,$1,$2,$3,$4,$5,$8);}' 
done

```

##See also

##History

* 2015-02-24: rewritten. all files must be sorted: avoid to sort on disk. Support for tabix. Option -A
* 2015-01-26: changed option '-v' to option '-i' (-v is for version)
* 2014: Creation

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

##History

* 2015 : Creation

## License

The project is licensed under the MIT license.
