##Motivation

alter the SAM cigar string by changed the 'M' (match) to either '=' (same base) or 'X' (mismatch).

## Compilation
see also [[Compilation]].
```bash
$ make samfixcigar
```
##Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-h</th><td>get help (this screen)</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level .</td></tr>
<tr><th>-r (file)</th><td> fasta sequence file indexed with samtools faidx.</td></tr>
<tr><th>-o (file)</th><td>SAM/BAM file out. Optional. Default stdout.</td></tr>
<tr><th>-C (int)</th><td>set zip compression level for Bam output. Optional.</td></tr>
</table>

##History

* 2013-12: added option '-C'

##Example

the input file
```bash
$ cat toy.sam

@SQ	SN:ref	LN:45
@SQ	SN:ref2	LN:40
r001	163	ref	7	30	8M4I4M1D3M	=	37	39	TTAGATAAAGAGGATACTG	*	XX:B:S,12561,2,20,112
r002	0	ref	9	30	1S2I6M1P1I1P1I4M2I	*	0	0	AAAAGATAAGGGATAAA	*
r003	0	ref	9	30	5H6M	*	0	0	AGCTAA	*
r004	0	ref	16	30	6M14N1I5M	*	0	0	ATAGCTCTCAGC	*
r003	16	ref	29	30	6H5M	*	0	0	TAGGC	*
r001	83	ref	37	30	9M	=	7	-39	CAGCGCCAT	*
x1	0	ref2	1	30	20M	*	0	0	aggttttataaaacaaataa	????????????????????
x2	0	ref2	2	30	21M	*	0	0	ggttttataaaacaaataatt	?????????????????????
x3	0	ref2	6	30	9M4I13M	*	0	0	ttataaaacAAATaattaagtctaca	??????????????????????????
x4	0	ref2	10	30	25M	*	0	0	CaaaTaattaagtctacagagcaac	?????????????????????????
x5	0	ref2	12	30	24M	*	0	0	aaTaattaagtctacagagcaact	????????????????????????
x6	0	ref2	14	30	23M	*	0	0	Taattaagtctacagagcaacta	???????????????????????
```

processing with samfixcigar
```bash
$ java -jar dist/samfixcigar.jar \
     -r samtools-0.1.19/examples/toy.fa \
     samtools-0.1.19/examples/toy.sam
@HD	VN:1.4	SO:unsorted
@SQ	SN:ref	LN:45
@SQ	SN:ref2	LN:40
r001	163	ref	7	30	8=4I4=1D3=	=	37	39	TTAGATAAAGAGGATACTG	*	XX:B:S,12561,2,20,112
r002	0	ref	9	30	1S2I6=1P1I1P1I1X1=2X2I	*	0	0	AAAAGATAAGGGATAAA	*
r003	0	ref	9	30	2=1X3=	*	0	0	AGCTAA	*
r004	0	ref	16	30	6=14N1I5=	*	0	0	ATAGCTCTCAGC	*
r003	16	ref	29	30	5=	*	0	0	TAGGC	*
r001	83	ref	37	30	9=	=	7	-39	CAGCGCCAT	*
x1	0	ref2	1	30	16=1X3=	*	0	0	AGGTTTTATAAAACAAATAA	????????????????????
x2	0	ref2	2	30	15=1X3=1X1=	*	0	0	GGTTTTATAAAACAAATAATT	?????????????????????
x3	0	ref2	6	30	9=4I13=	*	0	0	TTATAAAACAAATAATTAAGTCTACA	??????????????????????????
x4	0	ref2	10	30	1X3=1X20=	*	0	0	CAAATAATTAAGTCTACAGAGCAAC	?????????????????????????
x5	0	ref2	12	30	2=1X21=	*	0	0	AATAATTAAGTCTACAGAGCAACT	????????????????????????
x6	0	ref2	14	30	1X22=	*	0	0	TAATTAAGTCTACAGAGCAACTA	???????????????????????

```

##Source Code

Main code is: 
https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/samfixcigar/SamFixCigar.java

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues
- Source Code: http://github.com/lindenb/jvarkit

## See also

* https://www.biostars.org/p/157634/

##History

* 2015 : Creation

## License

The project is licensed under the MIT license.


