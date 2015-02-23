##Motivation

Extends a BED file by 'X' bases.

Deprecated: use `bedtools slop` http://bedtools.readthedocs.org/en/latest/content/tools/slop.html

##Compilation

See also [[Compilation]].

```bash
$ make extendbed
```

## Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>IN=String</td><td>BED Input URI/file. default: stdin  Default value: null. </td></tr>
<tr><td>REF=File</td><td>Reference  Required. </td></tr>
<tr><td>OUT=File</td><td>output name (default: stdout)</td></tr>
<tr><td>EXTEND=Integer</td><td>extend by 'X' bases.  Default value: 0. This option can be set to 'null' to clear the default value. </td></tr>
</table>

##Example

```bash
head test.bed |\
	java -jar dist/extendbed.jar \
	X=100 REF=human_g1k_v37.fa
```

## See also

* bedtools slop http://bedtools.readthedocs.org/en/latest/content/tools/slop.html
