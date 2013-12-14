## Motivation
display a tabular view of each base of the reads vs the reference.
## Compilation
See also [[Compilation]].
```bash
ant sam2tsv
```

## Synopsis 

```bash
$ java -jar dist/sam2tsv.jar [options] -r ref.fa (stdin |file1.sam.. fileX.bam) > out.txt
```

## Options 
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-r (fasta)</th><td>indexed fasta reference</td></tr>
<tr><th>-A</th><td>print Alignments</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.
</td></tr>
</table>


## Example 
```bash
java -jar dist/sam2tsv.jar \
	-r genome.fa \
	file.sam


M00491:12:000000000-A3FL3:1:1101:16929:4287	147	1	A	20	chr22	544289	A	M	=
M00491:12:000000000-A3FL3:1:1101:16929:4287	147	2	G	28	chr22	544290	G	M	=
M00491:12:000000000-A3FL3:1:1101:16929:4287	147	3	A	32	chr22	544291	C	M	X
M00491:12:000000000-A3FL3:1:1101:16929:4287	147	4	T	37	chr22	544292	T	M	=
M00491:12:000000000-A3FL3:1:1101:16929:4287	147	5	C	36	chr22	544293	C	M	=
```
##History

* Moved to a standard argc/argv command line
##See also

* [[Biostar59647]]
