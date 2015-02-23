##Motivation

Print  the last variants of a VCF.

##Compilation

See also [[Compilation]].
```bash
$ make vcftail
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
$  curl -s "https://raw.github.com/arq5x/gemini/master/test/test1.snpeff.vcf" |\
java -jar dist/vcftail.jar -n2 |\
grep -v "##"| cut -f 1,2,4,5

#CHROM	POS	REF	ALT
chr1	935492	G	T
chr1	1334052	CTAGAG	C
```