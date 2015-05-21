##Motivation

replace ID in INFO/FILTER/FORMAT in VCF to avoid name collisions.

##Compilation

See also [[Compilation]].

```bash
$  make vcfreplacetag
```

##Synopsis

```
$ java -jar dist/vcfreplacetag.jar [options] (stdin|file) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-k (key-src/key-to)</th><td>replace this tag. Multiple.</td></tr>
<tr><th>-t (type)</th><td>replace type: one of FORMAT,FILTER,INFO. Required</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/vcfstripannot/VCFReplaceTag.java

##Example

```bash
$   java -jar dist/vcfreplacetag.jar -t INFO -k VDB/NEWNAME ~/jeter.vcf 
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

