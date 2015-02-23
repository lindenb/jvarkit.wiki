##Motivation

Builds a binary sorted list of read names to be searched with [[BamQueryReadNames]]

##Compilation

See also [[Compilation]].

```bash
$ make bamindexreadnames
```

##Synopsis

```
$ java -jar dist/bamindexreadnames.jar file.bam
```

will create a binary file `file.bam.names.idx`
with the following format:

```
8 bytes: number of reads (long)
4 bytes: max read name (int)
1 - number-of-reads reads ordered on name/tid/position
```
a read : 
```
0-max-read-name: read name ( C-string ending with '0')
4 bytes: chromosome id or -1 if read unmapped
4 byte: position or 0
```


##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/bamindexnames/BamIndexReadNames.java

##Example

```bash
$  java -jar dist/bamindexreadnames.jar file.bam
```

##See also

*   [[BamQueryReadNames]]

##History

* 2014: Creation

