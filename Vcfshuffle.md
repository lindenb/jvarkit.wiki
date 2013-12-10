##Motivation

Shuffle a VCF

##Compilation

See also [[Compilation]].
```bash
$  ant vcfshuffle
```


##Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-T (dir)</th><td>tmp directory. Optional</td></tr>
<tr><th>-N (long)</th><td> random seed. Optional</td></tr>
<tr><th>-m (int)</th><td>max records in RAM. Optional</td></tr>
<tr><th>-h</th><td>get help (this screen)</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level .</td></tr>
</table>

##Example

```bash
$  java -jar dist/vcfshuffle.jar < in.vcf > out.vcf
```