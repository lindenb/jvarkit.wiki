##Motivation

Pad empty fastq sequence/qual with N/#"

compiled version of awk:

```awk
{if(NR%4==2 && length($0)==0) { printf("NNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNN\n");} else if(NR%4==0 && length($0)==0) { printf("##################################################\n");} else {print;}}
```

##Compilation
See also [[Compilation]].

```bash
$ make pademptyfastq
```

##Options
<table>
<tr><th>Name</th><th>Description</th></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-o (filename)</td><td>Filename out. Default: stdout.</td></tr>
<tr><th>-N (int)</th><td>number of bases/qual to add . Default: length of the first non empty read found.</td></tr>
</table>

##Example
```bash
$ cutadapt -a AGATCGGAAGAGCGTCGT  2> /dev/null in.fastq.gz |\
  java -jar dist/pademptyfastq.jar -o pad.fastq.gz
```