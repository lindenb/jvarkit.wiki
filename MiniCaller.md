##Motivation

Simple and Stupid Variant Caller designed for @AdrienLeger2

##Compilation

See also [[Compilation]].

```bash
$  make minicaller
```

##Synopsis

```
$ java -jar dist/minicaller.jar -R (bam.list| f1.bam f2.bam ... fN.bam) > jeter.vcf
```



##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-R (fasta)</th><td>Fasta sequence indexed with tabix</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/calling/MiniCaller.java

##Example

```bash
$  java -jar dist/minicaller.jar -R ref.fa  bam.list > out.vcf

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


