##Motivation

Index and sort a BED on the fly with Tabix (Used in knime5bio)

##Compilation

See also [[Compilation]].

```bash
$  make bedindextabix
```

##Synopsis

```
$ java -jar dist/bedindextabix.jar [options] -o out.bed.gz (stdin|file) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-o (file)</th><td>filename.bed.gz out. Required.</td></tr>
<tr><th>-s</th><td>sort BED prior to saving.</td></tr>
<tr><th>-n (max-record-in-ram)</th><td>If defined, vcf will be sorted using this cache size.</td></tr>
<tr><th>-T (tmp)</th><td>add tmp dir. optional</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/BedIndexTabix.java

##Example

```bash
  java -jar dist/bedindextabix.jar -s -o out.bed.gz input.bed

```

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

##See also

* http://bioinformatics.oxfordjournals.org/content/27/5/718.full

##History

* 2015 : Creation
* [[VcfIndexTabix]]

## License

The project is licensed under the MIT license.


