##Motivation

Create a [TreeMap](http://www.cs.umd.edu/hcil/treemap-history/) from one or more Fastq file.
Ouput is a SVG file.

##Compilation

See also [[Compilation]].

```bash
$  ant fastqrecordtreepack
```

##Synopsis

```
$ java -jar dist/fastqrecordtreepack.jar -e 'expression' (stdin|fq1.gz fq2.gz ...) > out.svg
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

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/treepack/FastqRecordTreePack.java

##Example

```bash
$ $ curl -s "ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data/NA21144/sequence_read/ERR047877.filt.fastq.gz" |\
   gunzip -c | java -jar dist/fastqrecordtreepack.jar -e 'word5'  > output.svg
```
![fastq](https://pbs.twimg.com/media/Bem-_tVCEAA9uT1.jpg:large)

##See also

* [[BamTreePack]]
* [[VcfTreePack]]
* http://www.cs.umd.edu/hcil/treemap-history/

##History

* 2014: Creation

