## motivation

Generate Statistics for FASTQs.

## History

* 2013-10-31 :  added options EXCLUDE_REGEXES, INCLUDE_REGEXES, COUNT_INDEX
* moved to a standard 'getopt' command line

## Compilation
see also [[Compilation]]

```bash
$ make ilmnfastqstats
```

## Options
<table>
<tr><th>Option</th><th>Description</th></tr>

<tr><td>-o (File)</td><td>Output Name (Directory or .zip file)  Required. </td></tr>
<tr><td>-X (Integer)</td><td>maximum number of DNA indexes to print. memory consuming if not 0. </td></tr>
<tr><td>-v</td><td>Prints version and exists</td></tr>
<tr><td>-L (log-level)</td><td>java.util.logging.Level. Optional.</td></tr>
<tr><td>-h</td><td>get help</td></tr>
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
* indexes most frequent indexes

## Example
``` bash
$ find dir1 dir2 -type f -name "*.fastq.gz" |\
   grep -v SAMPLE1234 |\
   java -jar dist/ilmnfastqstats.jar \
   O=OUTDIR

$ ls JETER 
bases.tsv
counts.tsv
histpos2qual.tsv
histquals.tsv
lengths.tsv
names.tsv
notfastq.tsv
quals.tsv

$ find dir1 dir2 -type f -name "*.fastq.gz" |\
   grep -v SAMPLE1234 |\
   java -jar dist/ilmnfastqstats.jar \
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
