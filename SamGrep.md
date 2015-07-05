##Motivation

grep read-names in a bam file.


See also: picard **FilterSamReads** https://broadinstitute.github.io/picard/command-line-overview.html 

## Compilation

see also [[Compilation]]

```bash
$ make samgrep
```
# Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-f (file)</th><td>file containing a list of read names.</td></tr>
<tr><th>-R (name)</th><td>add the read.</td></tr>
<tr><th>-n (int)</th><td>when found, remove the read from the list of names when found more that 'n' time (increase speed).</td></tr>
<tr><th>-V </th><td>invert.</td></tr>
<tr><th>-o (filename)</th><td>output file. default: stdout.</td></tr>
<tr><th>-b</th><td>force binary.</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>


## Example
###Example1
```bash
java -jar  dist/samgrep.jar -R r001  samtools-0.1.18/examples/toy.sam 

@HD	VN:1.4	SO:unsorted
@SQ	SN:ref	LN:45
@SQ	SN:ref2	LN:40
@PG	ID:0	PN:com.github.lindenb.jvarkit.tools.samgrep.SamGrep	VN:dac03b80e9fd88a15648b22550e57d10c9bed725	CL:-R r001 samtools-0.1.18/examples/toy.sam
r001	163	ref	7	30	8M4I4M1D3M	=	37	39	TTAGATAAAGAGGATACTG	*	XX:B:S,12561,2,20,112
r001	83	ref	37	30	9M	=	7	-39	CAGCGCCAT	*
```
###Example2
```bash
java -jar  dist/samgrep.jar -R r001 -n 1 samtools-0.1.18/examples/toy.sam 

@HD	VN:1.4	SO:unsorted
@SQ	SN:ref	LN:45
@SQ	SN:ref2	LN:40
@PG	ID:0	PN:com.github.lindenb.jvarkit.tools.samgrep.SamGrep	VN:dac03b80e9fd88a15648b22550e57d10c9bed725	CL:-R r001 -n 1 samtools-0.1.18/examples/toy.sam
r001	163	ref	7	30	8M4I4M1D3M	=	37	39	TTAGATAAAGAGGATACTG	*	XX:B:S,12561,2,20,112
```


##See also

* [[SamJs]]
* **FilterSamReads** https://broadinstitute.github.io/picard/command-line-overview.html 

##History

* 2013: Creation
* 2014-Jan: updated program to a std argc/argv program
