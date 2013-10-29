## motivation

Generate Statistics for FASTQs.

## Compilation
see also [[Compilation]]

```bash
ant ilmnfastqstats
```

## Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>IN=File</td><td>Directories to process  Required. </td></tr>
<tr><td>OUT=File</td><td>Output Name (Directory or .zip file)  Required. </td></tr>
</table>

## Output
the software generates a directory or a zip file.

it contains the following files:

* names.tsv : file path with sample, index, lane, side , split, file size
* counts.tsv:  file path,total reads, read_fail_filter, read_do_not_fail_filter
* histopos2qual:  file path, position, mean-qual, count bases (excluding read_fail_filter)
* histquals: file path, [quality[, count reads
* lengths: file path, length, count reads (excluding read_fail_filter)
* notfastq: problem with that fastq
* quals : file, mean-quality (excluding read_fail_filter)
* bases! file, A,T,G,C,N (excluding read_fail_filter)

## Example
``` bash
$ java -jar dist/ilmnfastqstats.jar \
   I=dir1 I=dir2  \
   O=OUTDIR

$ $ ls JETER 
bases.tsv
counts.tsv
histpos2qual.tsv
histquals.tsv
lengths.tsv
names.tsv
notfastq.tsv
quals.tsv

$ java -jar dist/ilmnfastqstats.jar \
   I=dir1 I=dir2  \
   O=OUTDIR.zip


$ unzip -t OUTDIR.zip 
Archive:  OUTDIR.zip
    testing: names.tsv                OK
    testing: counts.tsv               OK
    testing: quals.tsv                OK
    testing: notfastq.tsv             OK
    testing: histquals.tsv            OK
    testing: histpos2qual.tsv         OK
    testing: bases.tsv                OK
    testing: lengths.tsv              OK
```
