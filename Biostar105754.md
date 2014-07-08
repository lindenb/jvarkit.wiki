##Motivation


bigwig: peak distance from specific genomic region

https://www.biostars.org/p/105754/

##Compilation

This tool requires the BIGWIG library for java: See [[BigWigLibrary]]

See also [[Compilation]].

```bash
$  ant biostar105754
```

##Synopsis

```
$ java -jar dist/biostar105754.jar -B file.bw  (stdin|file1.bed file2.bed...) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-B (file.bw)</th><td>Big Wig File. REQUIRED.</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/biostar/Biostar105754.java

##Example

```bash
$  echo -e "1\t1000\t20000\n3\t100\t200\nUn\t10\t11"  |\
  java -jar dist/biostar105754.jar -B path/to//All_hg19_RS_noprefix.b


#no data found for	Un	10	11
1	1000	1001	0.0	1	1000	20000
3	100	101	0.0	3	100	200
```



##See also

* https://www.biostars.org/p/105754/

##History

* 2014: Creation

