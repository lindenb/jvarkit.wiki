##Motivation

shuffle or subsample BAM to fixed number of alignments. see https://www.biostars.org/p/145820/

##Compilation

See also [[Compilation]].

```bash
$  make biostar145820
```

##Synopsis

```
$ java -jar dist/biostar145820.jar [options] (stdin|file.bam) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-n (int)/th><td> number of reads. -1 = all reads (shuffle bam)</td></tr>
<tr><th>-o (file)/th><td> output file (default stdout)</td></tr>
<tr><th>-N (int) /th><td>max records in ram (optional)</td></tr>
<tr><th>-b /th><td>force binary for stdout (optional)</td></tr>
<tr><th>-T (dir)/th><td> add tmp directory (optional)</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/biostar/Biostar145820.java

##Example

```bash
$ java -jar dist/biostar145820.jar -n 10  -o out.bam  in.bam 

```

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues
- Source Code: http://github.com/lindenb/jvarkit

##See also

* https://www.biostars.org/p/145820/
* https://www.biostars.org/p/151102

##History

* 2015 : Creation

## License

The project is licensed under the MIT license.

