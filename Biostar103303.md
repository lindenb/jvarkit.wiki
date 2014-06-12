##Motivation
Calculate Percent Spliced In (PSI) See https://www.biostars.org/p/103303/)

##Compilation

See also [[Compilation]].

```bash
$  ant biostar103303
```

##Synopsis

```
$ java -jar dist/biostar103303.jar -G file.gtf (stdin|file.bam) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-g (GTF uri)</th><td> (uri) GTF file. required</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/biostar/Biostar103303.java

##Example

```bash
$   curl -s "http://hgdownload-test.cse.ucsc.edu/goldenPath/hg19/encodeDCC/wgEncodeCshlLongRnaSeq/wgEncodeCshlLongRnaSeqA549CellLongnonpolyaAlnRep1.bam" |\
  java -jar dist/biostar103303.jar -g "http://atgu.mgh.harvard.edu/plinkseq/dist/aux/gencodeBasicV11-hg19.gtf.gz"  > result.tsv
```

##See also

* https://www.biostars.org/p/103303/

##History

* 2014: Creation

