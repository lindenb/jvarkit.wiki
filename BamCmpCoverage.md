##Motivation

Creates the figure of a comparative view of the depths sample vs sample.

Memory consideration: the tool alloc an array of bits which size is: `  (MIN(maxdepth-mindepth,pixel_width_for_one_sample) * count_samples)^2`

##Compilation

See also [[Compilation]].

```bash
$ make bamcmpcoverage
```

##Synopsis

```
$ java -jar dist/bamcmpcoverage.jar -o out.png file1.bam file2.bam fileN.bam
$ java -jar dist/bamcmpcoverage.jar -o out.png bam_path.list
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-o (file.png)</th><td> output image name . Required</th></tr>
<tr><th>-w (int) </th><td>image width . Default: 1000</th></tr>
<tr><th>-m (int) </th><td>min depth . Default: 0</th></tr>
<tr><th>-M (int) </th><td>max depth . Default: 1000</th></tr>
<tr><th>-r (chrom:start-end) </th><td>region . Optional.</th></tr>
<tr><th>-b (befile) </th><td>Limit to this BED . Optional.</th></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/BamCmpCoverage.java

## Screenshot

![screenshot](https://pbs.twimg.com/media/B3in9wrIAAElLz8.jpg)


##Example

```bash
$  java -jar distBamCmpCoverage.jar  -o out.png file1.bam file2.bam fileN.bam
```

##See also

* https://twitter.com/yokofakun/status/608198929470128128

##History

* Nov 2014: Creation
* Dec 2014: improved memory, added option -b (bedfile)

