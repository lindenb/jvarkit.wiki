##Motivation

Find new/unknown splice sites in spliced reads (containing cigar Operator 'N').

##Compilation

See also [[Compilation]].

```bash
$ make findnewsplicesites
```

##Synopsis

```
$ java -jar dist/findnewsplicesites.jar -k (knownGenes.txt) (stdin|file.bam) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-k (uri)</th><td>UCSC Known Gene URI. Required. May be specified multiple times</td></tr>
<tr><th>-d (int)</th><td>max distance between known splice site and cigar end default:10</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/rnaseq/FindNewSpliceSites.java

##Example

```bash
$  java -jar dist/findnewsplicesites.jar \
     -k http://hgdownload.cse.ucsc.edu/goldenPath/hg19/database/knownGene.txt.gz \
      hg19.bam > out.sam
```

##See also

* BedTools: bamToBed

##History

* 2014: Creation
