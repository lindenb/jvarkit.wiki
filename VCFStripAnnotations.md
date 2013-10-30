## Motivation

Removes one or more field from the INFO column of a VCF.

## Compilation

See also [[Compilation]]

```bash
ant vcfstripannot
```
## Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>IN=File</td><td>VCF file to process. Default stdin. </td></tr>
<tr><td>OUT=File</td><td>VCF file to generate. Default stdout.   Default value: null. </td></tr>
<tr><td>KEY=String</td><td>remove this INFO key  This option may be specified 0 or more times. </td></tr>
<tr><td>RESET_FILTER=Boolean</td><td>Reset the FILTER column  Default value: false. This option can be set to 'null' to clear the default value. Possible values: {true, false} </td></tr>
</table>
<br/>

## Example

```bash
$ java -jar dist/vcfstripannot.jar K=DP4 K=AC1 < in.vcf > out.vcf 
```