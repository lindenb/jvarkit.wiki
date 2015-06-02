##Motivation

Description: For my colleague Julien: VCF with one sample called using different callers. *Only keep variant if it was found in min<x=other-files<max


##Compilation

See also [[Compilation]].

```bash
$  make vcfcomparecallersonesample
```

##Synopsis

```
$ java -jar dist/vcfcomparecallersonesample.jar [options] (stdin|file) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-f (file.vcf|vcf.list)</th><td>can be specified multiple times. List of VCF to be challenged. Must be sorted on dict. Must contain a dict. Only VCF containing the same sample will be considered. Input file remove itself from the list</td></tr>
<tr><th>-m (int)</th><td>min number of challengers found, inclusive. default:0</td></tr>
<tr><th>-M (int)</th><td>max number of challengers found, inclusive. default:unbounded</td></tr>
<tr><th>-a (int)</th><td>ignore ALT</td></tr>
<tr><th>-o (fileout).</th><td>Optional. Default: stdout</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/vcfcmp/VcfCompareCallersOneSample.java

##Example

```bash
$ find ./ -name "*.vcf.gz" > vcf.list
$  java -jar dist/VcfCompareCallersOneSample.jar -f vcf.list in.vcf.gz > out.vcf

```

## Misc.

I used 
```
java -jar dist/VcfCompareCallersOneSample.jar  -m1 -M1 -f samtools.vcf gatk.vcf
java -jar dist/VcfCompareCallersOneSample.jar  -m1 -M1 -f gatk.vcf samtools.vcf
```

shouldn't I get the same number of variants in both files ?
**Answer** is "not always" in the following case:

in gatk.vcf:

```
11	244197	rs1128322	T	C
````

in samtools.vcf:
```
11	244197	rs1128322	T	C,G
```

in
```
java -jar dist/VcfCompareCallersOneSample.jar  -m1 -M1 -f samtools.vcf gatk.vcf
```
we keep the variant because we found 'C' in samtools and 'gatk'

```
java -jar dist/VcfCompareCallersOneSample.jar  -m1 -M1 -f gatk.vcf samtools.vcf
```

the variant is discarded because 'G' is found in samtools but not in 'gatk.vcf'



## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

##See also

* 

##History

* 2015 : Creation

## License

The project is licensed under the MIT license.


