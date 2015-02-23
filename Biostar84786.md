## Motivation

Answer to  "Memory-efficient way to transpose csv/text file" ( http://www.biostars.org/p/84786/ )

## Compilation

see [[Compilation]]

```bash
$ make  biostar84786
```

## Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>IN=File</td><td>input stream . Default: stdin.</td></tr>
<tr><td>DELIM=String</td><td>delimiter. Default is tabulation</td></tr>
<tr><td>MAX_RECORDS_IN_RAM=Integer</td><td>number of records stored in RAM before spilling to disk (optional)</td></tr>
</table>

## Example:
```bash
java -jar dist/biostar84786.jar  IN=/path/to/input.tsv 
```
