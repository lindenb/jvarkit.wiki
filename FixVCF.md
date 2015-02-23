##Motivation
Fix a VCF HEADER when I forget to declare a FILTER or an INFO field in the HEADER

##History
* Dec 2013 : Moved to std argc/argv command. fix bug in output

##Compilation

See also [[Compilation]].

```bash
$ make fixvcf
```
##Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-o</th><td>(filenameout) optional. default stdout.</td></tr>
<tr><th>-T</th><td>Tmp directory. Optional"</td></tr>
<tr><th>-h</th><td>get help (this screen)</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level .</td></tr>
</table>

##Example
```bash
$ java -jar dist/fixvcf.jar < bad.vcf > ok.vcf
```
