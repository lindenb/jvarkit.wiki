##Motivation

Extract Clipped Sequences from a SAM. Ouput is a FASTQ

##Compilation

See also [[Compilation]].

```bash
$  ant samextractclip
```

##Synopsis

```
$ java -jar dist/__TODO__.jar (stdin|file.bam|file.sam) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-m (int)</th><td>Min size of clipped read. default:5</td></tr>
<tr><th>-c</th><td>print Clipped read</td></tr>
<tr><th>-r</th><td>print original Read</td></tr>
<tr><th>-o (file.fastq)</th><td>file out. Default:stdout</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/structvar/SamExtractClip.java

##Example

```bash
$  java -jar dist/samextractclip.jar in.bam > out.fastq
```

##See also

* https://www.biostars.org/p/125874

##History

* 2014: Creation

