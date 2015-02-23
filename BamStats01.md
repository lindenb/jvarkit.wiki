##Motivation
Statistics about the reads in a BAM.

##Compilation

See also [[Compilation]].

```bash
$ make bamstats01
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>IN=File</td><td>BAM files to process.  This option must be specified at least 1 times. </td></tr>
<tr><td>OUT=File</td><td>Ouput. Default stdout.</td></tr>
<tr><td>QUAL=Double</td><td>Default treshold quality  Default value: 30.0. </td></tr>
<tr><td>BEDILE=File</td><td>BED File (capture). Optional</td></tr>
</table>

##History
* Dec 2013 Added PROPER_PAIR_HMQ for @SolenaLS
* Dec 2013 Added X and Y for @SolenaLS

##Ouput

See also: http://picard.sourceforge.net/explain-flags.html
### counts

* TOTAL : total number of reads (not PAIRS of reads)
* PAIRED: total number of reads paired (should be equals to ALL for a paired-end assay)
* UNMAPPED : count unmapped reads 
* MAPPED  : count mapped reads
* PROPER_PAIR  : count reads in proper pair (forward+reverse, same chromosome, distance is OK)
* PROPER_PAIR_HMQ  : proper pairs with mapping quality >= user qual
* PLUS : reads on plus strand
* MINUS : reads on minus strand
* PRIMARY_ALIGNMENT : alignment flagged as primary alignment (not alternative position)
* FAIL_MAPPING_QUALITY : MAQ < user qual
* DUPLICATE : the flag 'duplicate' was set
* FAIL_VENDOR_QUALITY : the flag "read fails platform/vendor quality checks" was set
* OK_FOR_PE_CALLING : reads ok for Paired-end mapping ( properly paired, not dup, not fails_vendor_qual,  not fails_mapping_qual, primary align )
* X and Y : number of reads mapping the chromosomes X/chrX and Y/chrY

### categories

* ALL: all reads
* IN_TARGET: reads overlapping user's BED (if provided)
* OFF_TARGET: reads with no overlap with user's BED (if provided)

## Example

```bash
$  java -jar dist/bamstats01.jar \
		IN=my.bam \
		BED=capture.bed

(...)
#Filename	Sample	ALL_TOTAL	ALL_PAIRED	ALL_UNMAPPED	ALL_MAPPED	ALL_PROPER_PAIR	ALL_PLUS_STRAND	ALL_MINUS_STRAND	ALL_PRIMARY_ALIGNMENT	ALL_FAIL_MAPPING_QUALITY	ALL_DUPLICATE	ALL_FAIL_VENDOR_QUALITY	IN_TARGET_TOTAL	IN_TARGET_PAIRED	IN_TARGET_UNMAPPED	IN_TARGET_MAPPED	IN_TARGET_PROPER_PAIR	IN_TARGET_PLUS_STRAND	IN_TARGET_MINUS_STRAND	IN_TARGET_PRIMARY_ALIGNMENT	IN_TARGET_FAIL_MAPPING_QUALITY	IN_TARGET_DUPLICATE	IN_TARGET_FAIL_VENDOR_QUALITY	OFF_TARGET_TOTAL	OFF_TARGET_PAIRED	OFF_TARGET_UNMAPPED	OFF_TARGET_MAPPED	OFF_TARGET_PROPER_PAIR	OFF_TARGET_PLUS_STRAND	OFF_TARGET_MINUS_STRAND	OFF_TARGET_PRIMARY_ALIGNMENT	OFF_TARGET_FAIL_MAPPING_QUALITY	OFF_TARGET_DUPLICATE	OFF_TARGET_FAIL_VENDOR_QUALITY
my.bam	Sample	1617984	1617984	3966	1614018	1407862	806964	807054	1614018	56980	0	0	1293922	1293922	0	1293922	1133808	644741	649181	1293922	14087	0	0	320096	320096	0	320096	274054	162223	157873	320096	42893	0	0
(...)
```

