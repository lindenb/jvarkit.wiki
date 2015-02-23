## Motivation
Extract regions of genome that have 0 coverage See http://www.biostars.org/p/78285/

## Compilation

See also [[Compilation]].

```bash
$ make biostar78285
```

##Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>IN=File</td><td>BAM file (sorted on coordinate). Default:stdin  Default value: null. </td></tr>
<tr><td>USECIGAR=Boolean</td><td>scan the CIGAR string & detect the gaps in the reads. Slower & requires more memory  Default value: false.</td></tr>
</table>

##Source

https://github.com/lindenb/jvarkit/blob/HEAD/src/main/java/com/github/lindenb/jvarkit/tools/biostar/Biostar78285.java

##Example
```bash
 $ java -jar dist/biostar78285.jar \
 	I=sorted.bam \
 	USECIGAR=false \
 	VALIDATION_STRINGENCY=LENIENT

seq1	1569	1575
seq2	1567	1584
```
