##Motivation

Stupid program Fastq->Fasta. Mostly for testing API etc...

##Compilation

see also [[Compilation]].

```bash
$ make fastq2fasta
```

##Options
<table>
<tr><th>Name</th><th>Description</th></tr>
<tr><th>-o (file)</th><td>Filename out. Optional. Default=stdout</td></tr>
<tr><th>-N (len)</th><td>Fasta line length</td></tr>
<tr><th>-b</th><td>trim header after space</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-h</th><td>get help</td></tr>
<tr><th>-L </td><td>(level) log level. One of java.util.logging.Level </td></tr>
</table>

## Example
```bash
$ java -jar dist/fastq2fasta.jar  -N60 -b file.fastq.gz

>HWI-1KL149:61:D2C11TCXX:2:1213:4591:29626
GAGTTGCTTTGTTTGAATATAGGTTGACTATACGAAGTGTGCGAGGACCTGCACCACGCA
GTAGGCCAAGATCAACTGAAACAGTGCTATCTGCACGACAA
>HWI-1KL149:61:D2C11TCXX:2:1213:4525:29650
CCTAGTAGTTCGTGGCCCCGGGCCCCTACTTAAACTCCTAGAACCACTCCTAGAAAGGGG
TGTTGCAGTTCGGCTCAGTCCCCGTGGTCGACTACTGTTTC
>HWI-1KL149:61:D2C11TCXX:2:1213:4569:29706
GCGCAGAGTTGTTTTAGCTATGCTGTGTTTGCATGGTTAGGTGGTGTACCTAGTGGTTTT
CTGAGACTTCTCTGAGGTTCTTGAGTAGATTAATACATCCC
>HWI-1KL149:61:D2C11TCXX:2:1213:4594:29713

```
