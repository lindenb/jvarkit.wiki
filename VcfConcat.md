##Motivation

Simple concatenation of VCF files.
Files must be **SORTED** and contain the same set of individuals.
Genotypes and Variant WON'T BE merged but a INFO field will be added to specify the original path.

##Compilation

See also [[Compilation]].

```bash
$ make vcfconcat
```


##Usage

```
$ java -jar dist/vcfconcat.jar (stdin|in1.vcf in2.vcf in3.list ...) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-o (out)</th><td>File out , or default: stdout</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/vcfconcat/VcfConcat.java

##Example

###From stdin

```bash
$ find ./ -name "*.vcf" | grep Sample1 | java -jar dist/vcfconcat.jar > out.vcf
```
###From files

```bash
$ java -jar dist/vcfconcat.jar Sample1.samtools.vcf Sample1.gatk.vcf > out.vcf
```


##See also

* [[VcfMerge]]

##History

* 2015: re-wrote new version.
* 2013: Creation.

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

## License

The project is licensed under the MIT license.

