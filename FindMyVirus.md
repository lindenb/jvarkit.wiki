##Motivation

For Adrien Leger.

Experiment about VIRUS and HOST cell.

Split a paired BAM by categories (virus-only, host-only, host+virus, unmapped... )

BAM statistics for VIRUS and HOST chromosomes.


##Compilation

See also [[Compilation]].

```bash
$ make findmyvirus
```

##Usage

```
$ java -jar dist/findmyvirus.jar -o file -V virus_chr1 -V virus_chr2 (stdin|file) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-o (file)</th><td>bam out prefix</td></tr>
<tr><th>-V (name)</th><td>virus chrom name (may be called multiple times)</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

## Material and Methods


The reference ( sequences virus and host ) were concatenated and indexed with bwa ( version 0.7.6a ). The reads of each samples were mapped on this new reference with [bwa-mem](http://www.ncbi.nlm.nih.gov/pubmed/20080505) (option -M) . The resulting BAM files were sorted with [samtools](http://www.ncbi.nlm.nih.gov/pubmed/19505943 ) (version 0.1.19), the duplicate reads were flagged with picard MarkDuplicates (version 1.104) . The files were then processed using FindMyVirus.java . Basically, this program scans the
reads in a BAM and count the number of reads in each of the following categories:

* read and mate both mapping the mouse genome
* read and mate  both mapping the viral genome
* read and mate mapping two genomes
* read and mate both unmapped,
* etc...

This program also uses the ability of bwa-mem to detect spliced alignments to report those reads that map both genomes too.

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/mem/FindMyVirus.java

##Example

```bash
$  java -jar dist/findmyvirus.jar -V virus_chr -o category in.bam
```

##See also

* 

##History

* 2014: Creation
