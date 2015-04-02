##Motivation

Generate statistics about the flags and reads in a BAM.

Explore those statistics with a graphical user interface. Left-click shows a popup menu used to include/exclude categories.

##Compilation

See also [[Compilation]].

```bash
$  make bamstats02
```

##Synopsis

```
$ java -jar dist/bamstats02.jar [options] f1.bam f2.bam f3.bam 
$ java -jar dist/bamstats02.jar [options] bam.list
$ java -jar dist/bamstats02.jar gui input.tsv
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-o (file)</th><td>output. Default: stdout</td></tr>
<tr><th>-B (bed)</th><td>Optional capture.bed</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/bamstats01/BamStats02.java

##Example

```bash
$  find dir -name "*final.bam" | xargs  java -jar dist/bamstats02.jar -B capture.bed  > output.tsv
$  verticalize output.tsv

>>> 2
$1	#filename	dir/Sample0258.final.bam
$2	sampleName	Sample0258
$3	chromosome	2
$4	mapq	60
$5	inTarget	1
$6	READ_PAIRED	1
$7	READ_MAPPED_IN_PROPER_PAIR	1
$8	READ_UNMAPPED	0
$9	MATE_UNMAPPED	0
$10	READ_REVERSE_STRAND	1
$11	MATE_REVERSE_STRAND	0
$12	FIRST_IN_PAIR	0
$13	SECOND_IN_PAIR	1
$14	NOT_PRIMARY_ALIGNMENT	0
$15	READ_FAILS_VENDOR_QUALITY_CHECK	0
$16	READ_IS_DUPLICATE	0
$17	SUPPLEMENTARY_ALIGNMENT	0
$18	count	463982
<<< 2

>>> 3
$1	#filename	dir/Sample0258.final.bam
$2	sampleName	Sample0258
$3	chromosome	.
$4	mapq	0
$5	inTarget	-1
$6	READ_PAIRED	1
$7	READ_MAPPED_IN_PROPER_PAIR	0
$8	READ_UNMAPPED	1
$9	MATE_UNMAPPED	1
$10	READ_REVERSE_STRAND	0
$11	MATE_REVERSE_STRAND	0
$12	FIRST_IN_PAIR	1
$13	SECOND_IN_PAIR	0
$14	NOT_PRIMARY_ALIGNMENT	0
$15	READ_FAILS_VENDOR_QUALITY_CHECK	0
$16	READ_IS_DUPLICATE	0
$17	SUPPLEMENTARY_ALIGNMENT	0
$18	count	458630
<<< 3

>>> 4
$1	#filename	dir/Sample0258.final.bam
$2	sampleName	Sample0258
$3	chromosome	.
$4	mapq	0
$5	inTarget	-1
$6	READ_PAIRED	1
$7	READ_MAPPED_IN_PROPER_PAIR	0
$8	READ_UNMAPPED	1
$9	MATE_UNMAPPED	1
$10	READ_REVERSE_STRAND	0
$11	MATE_REVERSE_STRAND	0
$12	FIRST_IN_PAIR	0
$13	SECOND_IN_PAIR	1
$14	NOT_PRIMARY_ALIGNMENT	0
$15	READ_FAILS_VENDOR_QUALITY_CHECK	0
$16	READ_IS_DUPLICATE	0
$17	SUPPLEMENTARY_ALIGNMENT	0
$18	count	458630
<<< 4
```

explore the output:

```
java -jar dist/bamstats02.jar gui output.tsv
```

![http://i.imgur.com/xC6grmV.jpg](http://i.imgur.com/xC6grmV.jpg)

---
![http://i.imgur.com/cjItYY0.jpg](http://i.imgur.com/cjItYY0.jp)

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

##See also

* 

##History

* 2015 : Creation

## License

The project is licensed under the MIT license.


