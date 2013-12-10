##Motivation

Print  the first variants of a VCF.

##Compilation

See also [[Compilation]].
```bash
$  ant vcfhead
```


##Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-n (int)</th><td>number of variants to be printed. Optional</td></tr>
<tr><th>-h</th><td>get help (this screen)</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level .</td></tr>
</table>

##Example

```bash
$  java -jar dist/vcfhead.jar -n 10 < in.vcf > out.vcf
```