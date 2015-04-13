##Motivation

Extracts GC% and depth for multiple bam using a sliding window


##Compilation

See also [[Compilation]].

```bash
$ make gcanddepth
```

##Synopsis

```
$ java -jar dist/gcanddepth.jar -R ref.fasta -b capture.bed 1.bam 2.bam ...
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-R (fasta)</th><td>The reference sequence as a FASTA file and indexed with samtools faidx. Required</td></tr>
<tr><th>-B (file)</th><td>Capture bed. (optional). If not defined: use whole genome. Warning memory consumming: must alloc sizeof(int)*win.size()*num(samples).</td></tr>
<tr><th>-w (window size)</th><td>default:100</td></tr>
<tr><th>-s (window shift)</th><td>default:50</td></tr>
<tr><th>-N (file)</th><td>chrom name file helper (name1)(tab2)(name2) Optional.</td></tr>
<tr><th>-m (int)</th><td>min depth :0</td></tr>
<tr><th>-n</th><td>skip window if Reference contains one 'N'.</td></tr>
<tr><th>-o (file)</th><td>output file (stdout)</td></tr>
<tr><th>-x</th><td>don't print genomic index (1st column) </td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/GcPercentAndDepth.java

##Example

```bash
$ java -jar dist/gcanddepth.jar -R ref.fasta -b capture.bed 1.bam 2.bam ... > result.tsv
```

##See also

* 

##History

* Nov-2014: now use cigar string for coverage. Added a extra column with the index in genome.
* 2014: Creation


## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit


## License

The project is licensed under the MIT license.


