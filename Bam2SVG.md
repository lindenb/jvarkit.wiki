##Motivation

display a BAM as **SVG**

##Compilation

See also [[Compilation]].

```bash
$ make bam2svg
```

##Synopsis

```
$ java -jar dist/bam2svg.jar [options] (stdin|file.bam) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-R (file)</th><td>The reference sequence as a FASTA file and indexed with samtools faidx. </td></tr>
<tr><th>-S (file)</th><td>add VCF indexed with tabix. Optinal. the Samples's name must be the same than in the BAM.</td></tr>
<tr><th>-i position</th><td>(chrom:start-end) interval. Required.</td></tr>
<tr><th>-w (width)</th><td>Page width</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/bam2svg/BamToSVG.java

##Example

```bash
$ java -jar dist/bam2svg.jar \
    -R human_g1k_v37.fasta \
    -i "19:252-260" \
    -S variants.vcf.gz \
    file.bam > out.svg
```

## Gallery

https://twitter.com/yokofakun/status/523031098541232128

![bam2svg](https://pbs.twimg.com/media/B0IuAw2IgAAYfNM.jpg)

https://twitter.com/yokofakun/status/522415314425090048

![bam2svg-2](https://pbs.twimg.com/media/Bz_99ayIMAAK57s.jpg)

##See also

*

##History

* 2014: Creation

