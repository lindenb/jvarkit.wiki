##Motivation

SigFrame displays CGH/ position+values in a GUI

It is a copy of an old program I wrote ( https://code.google.com/p/code915/source/browse/trunk/sigframe/src/java/fr/inserm/umr915/sigframe/gui/SigFrame.java?r=277 ) but this version uses **tabix** datafiles.

![screenshot](https://raw.githubusercontent.com/lindenb/jvarkit/master/doc/sigframe.jpg)


##Compilation

See also [[Compilation]].

```bash
$ make sigframe
```
##Input file:

tab delimited text file, compressed with **tabix/bgzip** and indexed with **tabix/tabix.**
Columns are:
* chrom (string)
* start (int)
* end (int)
* value (double)
* color (optional: 3 comma-separated integers [0-255] for R,G,B )

```tsv
chrM	0	10	0.005661	120,120,120
chrM	0	10	0.114468	
chrM	0	10	-0.877466
chrM	0	10	1.456670	120,220,120
chrM	0	10	-1.720711
chrM	1	11	-1.427848
chrM	1	11	-1.433984
chrM	1	11	1.891983
chrM	1	11	2.255700
```
##Synopsis
```
$ java -jar dist/sigframe.jar
```
or start from the command-line
```
$ java -jar dist/sigframe.jar -R ref.fasta tabix1.gz tabix2.gz  tabix3.gz 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-R</th><td>The reference sequence as a FASTA file and indexed with samtools faidx or simply, the faidx file itself (used to get the number & the order of the chromosomes). Required</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/sigframe/SigFrame.java

##Example

```bash
$  java -jar dist/sigframe.jar -R ref.fa tabix1.gz tabix2.gz  tabix3.gz 
```

##See also

* 

##History

* 2014: Creation

