##Motivation

Create a [TreeMap](http://www.cs.umd.edu/hcil/treemap-history/) from one or more SAM/BAM file.
Ouput is a SVG file.

##Compilation

See also [[Compilation]].

```bash
$  ant bamtreemap
```

##Synopsis

```
$ java -jar dist/bamtreemap.jar -e 'expression' (stdin|bam1 bam2 ....) > out.svg
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-e 'path1 path2 path3 path4 ...</th><td>A list of observed components. Use option -h to get a list of the available components</td></tr>
<tr><th>-x {width}x{height}</th><td>dimension of the output rectangle. default:1000x1000</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/treepack/BamTreePack.java

##Example

```bash
$ java  -jar dist/bamtreepack.jar -e 'sample samflag'  \
  "ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/phase1/data/NA12340/alignment/NA12340.mapped.ILLUMINA.bwa.CEU.low_coverage.20101123.bam" \
  "ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/phase1/data/NA12273/alignment/NA12273.mapped.ILLUMINA.bwa.CEU.low_coverage.20101123.bam" > out.svg

```
![sample/genotype](https://pbs.twimg.com/media/BeR15u-CAAAwE9Z.png:large)

##See also

* [[VcfTreePack]]
* http://www.cs.umd.edu/hcil/treemap-history/

##History

* 2014: Creation

