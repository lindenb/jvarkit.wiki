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
$ java -jar dist/sam2tsv.jar -A  \
    -r samtools-0.1.18/examples/toy.fa 
      samtools-0.1.18/examples/toy.sam

r001	ref	0	T	7	T	M
r001	ref	1	T	8	T	M
r001	ref	2	A	9	A	M
r001	ref	3	G	10	G	M
r001	ref	4	A	11	A	M
r001	ref	5	T	12	T	M
r001	ref	6	A	13	A	M
r001	ref	7	A	14	A	M
r001	ref	8	A	.	.	I
r001	ref	9	G	.	.	I
r001	ref	10	A	.	.	I
r001	ref	11	G	.	.	I
r001	ref	12	G	15	G	M
r001	ref	13	A	16	A	M
r001	ref	14	T	17	T	M
r001	ref	15	A	18	A	M
r001	ref	.	.	19	G	D
r001	ref	16	C	20	C	M
r001	ref	17	T	21	T	M
r001	ref	18	G	22	G	M
:   ref        7 TTAGATAAAGAGGATA-CTG 22      
:                ||||||||    |||| |||
:  r001        1 TTAGATAA----GATAGCTG 19      
r002	ref	0	A	.	.	S
r002	ref	1	A	.	.	I
r002	ref	2	A	.	.	I
r002	ref	3	A	9	A	M
r002	ref	4	G	10	G	M
r002	ref	5	A	11	A	M
r002	ref	6	T	12	T	M
r002	ref	7	A	13	A	M
r002	ref	8	A	14	A	M
r002	ref	9	G	.	.	I
r002	ref	10	G	.	.	I
r002	ref	11	G	15	G	M
r002	ref	12	A	16	A	M
r002	ref	13	T	17	T	M
r002	ref	14	A	18	A	M
r002	ref	15	A	.	.	I
r002	ref	16	A	.	.	I
:   ref        8 AAAAGATAAGGGATAAA 18      
:                   ||||||  ||||  
:  r002        1 ---AGATAA--GATA-- 17      
r003	ref	0	A	9	A	M
r003	ref	1	G	10	G	M
r003	ref	2	C	11	A	M
r003	ref	3	T	12	T	M
r003	ref	4	A	13	A	M
r003	ref	5	A	14	A	M
:   ref        4 AGCTAA 14      
:                || |||
:  r003        1 AGATAA 6       
r004	ref	0	A	16	A	M
r004	ref	1	T	17	T	M
r004	ref	2	A	18	A	M
r004	ref	3	G	19	G	M
r004	ref	4	C	20	C	M
r004	ref	5	T	21	T	M
r004	ref	.	.	22	G	N
r004	ref	.	.	23	T	N
r004	ref	.	.	24	G	N
r004	ref	.	.	25	C	N
r004	ref	.	.	26	T	N
r004	ref	.	.	27	A	N
r004	ref	.	.	28	G	N
r004	ref	.	.	29	T	N
r004	ref	.	.	30	A	N
r004	ref	.	.	31	G	N
r004	ref	.	.	32	G	N
r004	ref	.	.	33	C	N
r004	ref	.	.	34	A	N
r004	ref	.	.	35	G	N
r004	ref	6	C	.	.	I
r004	ref	7	T	36	T	M
r004	ref	8	C	37	C	M
r004	ref	9	A	38	A	M
r004	ref	10	G	39	G	M
r004	ref	11	C	40	C	M
:   ref       16 ATAGCT--------------CTCAGC 40      
:                ||||||               |||||
:  r004        1 ATAGCTGTGCTAGTAGGCAG-TCAGC 12      
r003	ref	0	T	29	T	M
r003	ref	1	A	30	A	M
r003	ref	2	G	31	G	M
r003	ref	3	G	32	G	M
r003	ref	4	C	33	C	M
:   ref       23 TAGGC 33      
:                |||||
:  r003        1 TAGGC 5       
r001	ref	0	C	37	C	M
r001	ref	1	A	38	A	M
r001	ref	2	G	39	G	M
r001	ref	3	C	40	C	M
r001	ref	4	G	41	G	M
r001	ref	5	C	42	C	M
r001	ref	6	C	43	C	M
r001	ref	7	A	44	A	M
r001	ref	8	T	45	T	M
:   ref       37 CAGCGCCAT 45      
:                |||||||||
:  r001        1 CAGCGCCAT 9       
x1	ref2	0	A	1	a	M
x1	ref2	1	G	2	g	M
x1	ref2	2	G	3	g	M
x1	ref2	3	T	4	t	M
x1	ref2	4	T	5	t	M
x1	ref2	5	T	6	t	M
x1	ref2	6	T	7	t	M
x1	ref2	7	A	8	a	M
x1	ref2	8	T	9	t	M
x1	ref2	9	A	10	a	M
x1	ref2	10	A	11	a	M
x1	ref2	11	A	12	a	M
x1	ref2	12	A	13	a	M
x1	ref2	13	C	14	c	M
x1	ref2	14	A	15	a	M
x1	ref2	15	A	16	a	M
x1	ref2	16	A	17	t	M
x1	ref2	17	T	18	t	M
x1	ref2	18	A	19	a	M
x1	ref2	19	A	20	a	M
:  ref2        1 AGGTTTTATAAAACAAATAA 20      
:                |||||||||||||||| |||
:    x1        1 aggttttataaaacaattaa 20      
x2	ref2	0	G	2	g	M
x2	ref2	1	G	3	g	M
x2	ref2	2	T	4	t	M
x2	ref2	3	T	5	t	M
x2	ref2	4	T	6	t	M
x2	ref2	5	T	7	t	M
x2	ref2	6	A	8	a	M
x2	ref2	7	T	9	t	M
x2	ref2	8	A	10	a	M
x2	ref2	9	A	11	a	M
x2	ref2	10	A	12	a	M
x2	ref2	11	A	13	a	M
x2	ref2	12	C	14	c	M
x2	ref2	13	A	15	a	M
x2	ref2	14	A	16	a	M
x2	ref2	15	A	17	t	M
x2	ref2	16	T	18	t	M
x2	ref2	17	A	19	a	M
x2	ref2	18	A	20	a	M
x2	ref2	19	T	21	g	M
x2	ref2	20	T	22	t	M
:  ref2        2 GGTTTTATAAAACAAATAATT 22      
:                ||||||||||||||| ||| |
:    x2        1 ggttttataaaacaattaagt 21      
x3	ref2	0	T	6	t	M
x3	ref2	1	T	7	t	M
```
##History

* Moved to a standard argc/argv command line
##See also

* [[Biostar59647]]
