##Motivation

Set column FILTER in VCF if it intersects with BED

##Compilation

See also [[Compilation]].

```bash
$  make vcfbedsetfilter
```

##Synopsis

```
$ java -jar dist/vcfbedsetfilter.jar [options] (stdin|file.vcf) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-f (filter name)</th><td>FILTER Name. Required.</td></tr>
<tr><th>-d (filter description)</th><td>Optional.</td></tr>
<tr><th>-B (path)</th><td>BED file indexed with tribble/tabix</td></tr>
<tr><th>-V</th><td>inverse selection.</td></tr>
<tr><th>-o (file)</th><td>output file. default: stdout</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/vcfbed/VCFBedSetFilter.java

##Example

```bash
$   java -jar dist/vcfbedsetfilter.jar -f MYFILTER -d 'My filter'  -B in.bed in.vcf 

```

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

##See also

* 

##History

* 2015 : Creation

## License

The project is licensed under the MIT license.
