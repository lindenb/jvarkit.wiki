

## Motivation
Generate the SQL code to insert a VCF into mysql. http://www.sqlite.org/


## Compilation
See also [[Compilation]]

```bash
$ make vcf2sql
```

##Synopsis

```
$ java -jar dist/vcf2sql.jar file.vcf
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>


## Examples

```bash
java -jar dist/vcf2sql.jar  file.vcf | mysql -u user -p -D vcf_db 
```
## Database schema
![Schema](https://chart.googleapis.com/chart?cht=gv&chl=digraph{HEADER->FILE;VARIATION->FILE;ALT->VARIATION;FILTER->VARIATION;INFO->VARIATION;SAMPLE->GENOTYPE;GENOTYPE->VARIATION;GTPROP->GENOTYPE;EXTRAINFO->INFO;EXTRAINFOPROP->EXTRAINFO;})

## See also

*  [[VCF2XML]]
