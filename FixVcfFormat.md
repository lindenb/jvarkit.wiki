##Motivation

Fix PL format in VCF. Problem is described in http://gatkforums.broadinstitute.org/discussion/3453

##Compilation

See also [[Compilation]].
```bash
$ make fixvcfformat
```


##Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-h</th><td>get help (this screen)</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level .</td></tr>
</table>

##Example

```bash
$  java -jar dist/fixvcfformat.jar < bad.vcf > ok.vcf
```

