##Motivation

Bam to fixedStep Wiggle converter. http://genome.ucsc.edu/goldenPath/help/wiggle.html

Parses the cigar String to get the depth

Memory intensive: must alloc sizeof(int)*size(chrom)

## Compilation
see also [[Compilation]].
```bash
$ make bam2wig
```
##Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-t</th><td>print a UCSC custom track header.</td></tr>
<tr><th>-s (int)</th><td>window shift . Default:25</td></tr>
<tr><th>-w (int)</th><td>window size . Default:100</td></tr>
<tr><th>-q (int)</th><td>min qual . Default:0</td></tr>
<tr><th>-i</th><td>cast to integer.</td></tr>
<tr><th>-g (int)</th><td>minimal zero-coverage length before writing a new header. Default:200</td></tr>
<tr><th>-d (int)</th><td>minimal depth before setting depth to zero . Default:0</td></tr>
<tr><th>-h</th><td>get help (this screen)</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level .</td></tr>
</table>

##Source code

Main source code: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/bam2wig/Bam2Wig.java

##Example

the input file
```bash
java -jar dist/bam2wig.jar -w 1 -s 3 -i -t -L OFF examples/toy.bam

track type=wiggle_0 name="__REPLACE_WIG_NAME__" description="__REPLACE_WIG_DESC__"
fixedStep chrom=ref start=7 step=3 span=1
1
3
3
3
1
1
0
0
1
0
2
2
1
fixedStep chrom=ref2 start=1 step=3 span=1
1
2
3
4
5
6
6
5
4
3
3
3

```
