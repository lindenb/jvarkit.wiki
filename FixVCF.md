#Motivation
Fix a VCF HEADER when I forget to declare a FILTER or an INFO field in the HEADER

#Compilation

See also [[Compilation]].

```bash
ant fixvcf
```
## Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>IN=String</td><td>VCF file/URL to process. Default stdin. </td></tr>
<tr><td>OUT=File</td><td>VCF file to generate. Default stdout.</td></tr>
</table>
