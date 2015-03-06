

### DEPRECATED (I'm currently working on this... )











## Motivation
Generate the SQL code to insert a VCF into sqlite3. http://www.sqlite.org/


## Compilation
See also [[Compilation]]

```bash
$ make vcf2sql
```

## Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>IN=File</td><td>VCF files to process.  This option may be specified 0 or more times. </td></tr>
<tr><td>SUFFIX=String</td><td>Table suffix  Default value: (empty).</td></tr>
<tr><td>USE_VEP=Boolean</td><td>Use  and explode VEP predictions  Default value: true. Possible values: {true, false} </td></tr>
<tr><td>USE_SNPEFF=Boolean</td><td>Use and explode SNPEFF predictions  Default value: true. Possible values: {true, false} </td></tr>
<tr><td>ENGINE=String</td><td>sql engine [sqlite,hsql]  Default value: sqlite. This option can be set to 'null' to clear the default value. </td></tr>
<tr><td>SPLIT4=Boolean</td><td>Split DP4  Default value: false. This option can be set to 'null' to clear the default value. Possible values: {true, false} </td></tr>
</table>

## Examples

```bash
java -jar dist/vcf2sql.jar I=file.vcf | sqlite3 db.sqlite 
```
## Database schema
![Schema](https://chart.googleapis.com/chart?cht=gv&chl=digraph{HEADER->FILE;VARIATION->FILE;ALT->VARIATION;FILTER->VARIATION;INFO->VARIATION;SAMPLE->GENOTYPE;GENOTYPE->VARIATION;GTPROP->GENOTYPE;EXTRAINFO->INFO;EXTRAINFOPROP->EXTRAINFO;})

## See also

*  [[VCF2XML]]
