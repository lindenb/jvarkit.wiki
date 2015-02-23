## Motivation

Number of repeated REF bases around POS.
 
## Compilation
see also [[Compilation]].
```bash
$ make vcfpolyx
```

## Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>REF=File</td><td>Reference  Required. </td></tr>
<tr><td>IN=String</td><td>VCF file/URL to process. Default stdin. </td></tr>
<tr><td>OUT=File</td><td>VCF file to generate. Default stdout. </td></tr>
</table>

## Example
```bash
$ java  -jar dist/vcfpolyx.jar I=input.vcf REF=reference.fa
(...)
2	1133956	.	A	G	2468.84	.	POLYX=23
2	1133956	.	A	AG	3604.25	.	POLYX=23
2	2981671	.	T	G	47.18	.	POLYX=24
(...)
```
