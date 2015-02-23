##Motivation

Plot the coverage of one or more BAMs. Save a picture as JPG.

Duplicates are removed.

##Compilation

See also [[Compilation]].

```bash
$ make bamgenscan
```

##Synopsis

```
$ java -jar dist/bamgenscan.jar [options] -o fileout.jpg \
           sample1a.bam:sample1b.bam:sample1c.bam \
           sample2a.bam \
           sample3a.bam:sample3b.bam
```

##Options

Please use option '**-h**' to get a complete list of the available options.

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-o (file.jpg) </th><td>file out</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/genscan/BamGenScan.java

##Example

```bash
$  java -jar dist/bamgenscan.jar  --max-y 20 --image-size 2000x800  -o out.jpg f1.bam f2.bam f3.bam
```
the figure displays the mean, min, max, median of the coverage. 

![bamgenscan](https://pbs.twimg.com/media/Bfnu__LCAAEcJu4.jpg:large)

##See also

* [[GenScan]]

##History

* 2014
