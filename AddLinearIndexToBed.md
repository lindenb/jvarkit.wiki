##Motivation

Use a Sequence dictionary to create a linear index for a BED file. Can be used as a X-Axis for a chart.

##Compilation

See also [[Compilation]].

```bash
$  ant addlinearindextobed
```

##Synopsis

```
$ java -jar dist/addlinearindextobed.jar -R ref.fa (stdin|file.bed) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-R (ref)</th><td> Fasta reference indexed with samtools, or sequence dictionary. Required</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/AddLinearIndexToBed.java

##Example

```bash

$ cat input.bed | java -jar dist/addlinearindextobed.jar -R  human_g1k_v37.fasta 

10000   1       10000   177417
227417  1       227417  267719
317719  1       317719  471368
(...)
3060255274      Y       23951428        28819361
3095123207      Y       58819361        58917656
3095271502      Y       58967656        59363566
```

##See also

* 

##History

* 2014: Creation

