Split a BAM by chromosome group. Create EMPTY bams if no reads was found for a given group.

![dot file](https://chart.googleapis.com/chart?chl=+digraph+G+%7B%0D%0ABWA+-%3E+SPLITBAM%5Blabel%3D%22stdout%22%5D%3B%0D%0A+++SPLITBAM-%3ECHR1_bam%3B%0D%0A+++SPLITBAM-%3ECHR2_bam%3B%0D%0A+++SPLITBAM-%3ECHR3_bam%3B+%0D%0A+++CHR1_bam+-%3E+CHR1_vcf%3B%0D%0A+++CHR2_bam+-%3E+CHR2_vcf%3B%0D%0A+++CHR3_bam+-%3E+CHR3_vcf%3B%0D%0A+++CHR1_vcf+-%3E+merged_vcf%3B%0D%0A+++CHR2_vcf+-%3E+merged_vcf%3B%0D%0A+++CHR3_vcf+-%3E+merged_vcf%3B%0D%0A+%7D%0D%0A++++++++&cht=gv)
## Compilation
See also [[Compilation]].

```bash
$ make splitbam
```

# Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>REF=File</td><td>Indexex reference  Required. </td></tr>
<tr><td>IN=File</td><td>BAM file to process. Default stdin.  </td></tr>
<tr><td>GENERATE_EMPTY_BAM=Boolean</td><td>generate EMPTY bams for chromosome having no read mapped.   Default value: false. </td></tr>
<tr><td>CHROM_GROUP=File</td><td>Chromosome group file. </td></tr>
<tr><td>ADD_MOCK_RECORD=Boolean</td><td>add a mock pair of sam records to the bam.</td></tr>
<tr><td>OUT_FILE_PATTERN=String</td><td>**MUST** contain __CHROM__ and end with .bam.   Default value: .</td></tr>
<tr><td>UNDERTERMINED_NAME=String</td><td>Unmapped chromosome name.   Default value: Unmapped.</td></tr>
<tr><td>INPUT_IS_SORTED=Boolean</td><td>input is sorted.   Default value: false.</td></tr>
</table>

## Example

the content of 'split_g1k_v37_01.txt'

```
CHROMS_01_09	1 2 3 4 5 6 7 8 9
CHROMS_10_0Y	10 11 12 13 14 15 16 17 18 19 20 21 22 X Y 
CHROMS_OTHER	MT GL000207.1 GL000226.1 GL000229.1 GL000231.1 GL000210.1 GL000239.1 GL000235.1 GL000201.1 GL000247.1 GL000245.1 GL000197.1 GL000203.1 GL000246.1 GL000249.1 GL000196.1 GL000248.1 GL000244.1 GL000238.1 GL000202.1 GL000234.1 GL000232.1 GL000206.1 GL000240.1 GL000236.1 GL000241.1 GL000243.1 GL000242.1 GL000230.1 GL000237.1 GL000233.1 GL000204.1 GL000198.1 GL000208.1 GL000191.1 GL000227.1 GL000228.1 GL000214.1 GL000221.1 GL000209.1 GL000218.1 GL000220.1 GL000213.1 GL000211.1 GL000199.1 GL000217.1 GL000216.1 GL000215.1 GL000205.1 GL000219.1 GL000224.1 GL000223.1 GL000195.1 GL000212.1 GL000222.1 GL000200.1 GL000193.1 GL000194.1 GL000225.1 GL000192.1 
```

split the output of bwa sampe on the fly:

```bash
bwa sampe (...) |\
java -jar dist/splitbam.jar \
	VALIDATION_STRINGENCY=LENIENT  \
	OUT_FILE_PATTERN=TESTSPLITBAM/__CHROM__.bam \
	REF=human_g1k_v37.fasta \
	ADD_MOCK_RECORD=true \
	GENERATE_EMPTY_BAM=true \
	GP=split_g1k_v37_01.txt 


[Fri Jul 26 13:25:56 CEST 2013] Executing as lindenb@master on Linux 2.6.32-358.6.2.el6.x86_64 amd64; OpenJDK 64-Bit Server VM 1.7.0_19-mockbuild_2013_04_17_19_18-b00; Picard version: null
INFO	2013-07-26 13:25:56	SplitBam	reading stdin
INFO	2013-07-26 13:25:56	SplitBam	opening TESTSPLITBAM/CHROMS_01_09.bam
INFO	2013-07-26 13:25:57	SplitBam	opening TESTSPLITBAM/CHROMS_10_0Y.bam
INFO	2013-07-26 13:25:58	SplitBam	opening TESTSPLITBAM/CHROMS_OTHER.bam
INFO	2013-07-26 13:35:58	SplitBam	closing group CHROMS_01_09
INFO	2013-07-26 13:35:59	SplitBam	closing group CHROMS_10_0Y
INFO	2013-07-26 13:35:59	SplitBam	closing group CHROMS_OTHER
INFO	2013-07-26 13:36:00	SplitBam	closing group Unmapped
Runtime.totalMemory()=1916600320
```

##Source code
main source code at : https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/splitbam/SplitBam.java?source=cc

