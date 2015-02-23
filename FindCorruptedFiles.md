## Motivation
Reads filename from stdin and prints corrupted NGS files (VCF/BAM/FAST/BED). 

When a parallel workflow/Makefile/cluster/qmake fails, some files may be truncated, this tool will detect the files having a problem.

## Compilation

See also [[Compilation]].

```bash
$ make findcorruptedfiles
```

## Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>-N (number)</td><td> Number of records to test in each file (BAM, FASTQ, VCF...). Optional</td></tr>
<tr><td>-E</td><td>empty file is an error.</td></tr>
<tr><td>-V (arg)</td><td>picard validation stringency</td></tr>
<tr><td>-N (Long)</td><td>number of features (sam-record, variant, fastq, Bed) to read. -1= read everything.   Default value: 100.</td></tr>
</table>

## Example

```bash
find  DIR1 DIR2 -type f |\
java -jar dist/findcorruptedfiles.jar \
	-V SILENT 2> /dev/null > redo.txt
	
```
## History

* 2014-09-20 added BAI/TBI support. Option -E
* 2014-06-20 added BED support.
 
