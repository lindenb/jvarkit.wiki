##Motivation

Simple concatenation of VCF files.

##Compilation

See also [[Compilation]].

```bash
$ make vcfconcat
```


##Usage

```
$ java -jar dist/vcfconcat.jar (stdin|in1.vcf in2.vcf...) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/vcfconcat/VcfConcat.java

##Example

###From stdin

```bash
$ cat file1.vcf file2.vcf file3.vcf | java -jar dist/vcfconcat.jar > out.vcf
```
###From files

```bash
$ java -jar dist/vcfconcat.jar file1.vcf file2.vcf file3.vcf > out.vcf
```


##See also

* [[VcfMerge]]

##History

* 2013: Creation.

