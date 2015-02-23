##Motivation

Unmark duplicates. **Deprecated**: use picard/RevertSam http://broadinstitute.github.io/picard/command-line-overview.html#RevertSam

https://www.biostars.org/p/106668/

##Compilation

See also [[Compilation]].

```bash
$ make biostar106668
```

##Synopsis

```
$ java -jar dist/biostar106668.jar [-b] (stdin|file.bam) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-b</th><td>generate binary output (BAM)</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/biostar/Biostar106668.java

##Example

```bash
$ curl -s "ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/phase1/technical/ncbi_varpipe_data/alignment/NA12751/NA12751.chrom20.ILLUMINA.mosaik.CEU.low_coverage.20101123.bam" |\
samtools view -h - |\
head -n 10000 |\
java -jar dist/biostar106668.jar -b | \
samtools view -c -
```

##See also

* https://www.biostars.org/p/106668/

##History

* 2014: Creation

