##Motivation
Sort an 'almost' sorted VCF. 
Most variants should be sorted but a few  consecutive lines might have been switched by a caller/annotator.


##Compilation

See also [[Compilation]].

```bash
$  ant almostsortedvcf
```

##Synopsis

```
$ java -jar dist/almostsortedvcf.jar (stdin|file.vcf) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-N (int)</th><td> -N (int) max records in ram. Optional</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/sortvcfonref/AlmostSortedVcf.java

##Example

```bash
$  java -jar dist/almostsortedvcf.jar < in.vcf > out.vcf
```

##See also

* [[SortVCFOnRef2]]

##History

* 2014: Creation

