##Motivation

grep read-names in a bam file

## Compilation

see also [[Compilation]]

```bash
ant samgrep
```
# Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>INPUT=File</td><td>A BAM file to process.  Required. </td></tr>
<tr><td>OUTPUT=File</td><td>The output file. default: stdout  Default value: null. </td></tr>
<tr><td>NAMES=File</td><td>file containing a list of read names  Required. </td></tr>
<tr><td>INVERSE=Boolean</td><td>inverse </td></tr>
<tr><td>REMOVEREAD=Boolean</td><td>when found, remove the read from the list of names (increase speed)  Default value: false.</td></tr>
</table>

## Example
```bash
java -jar dist/samgrep.jar IN=my.bam NAMES=names.txt 
```
