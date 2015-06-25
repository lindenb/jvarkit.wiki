##Motivation

Extending ends of REF sequence with the help of reads in BAM https://www.biostars.org/p/148089/

##Compilation

See also [[Compilation]].

```bash
$  make extendrefwithreads
```

##Synopsis

```
$ java -jar dist/extendrefwithreads.jar -R ref.fasta [ptions] (f1.bam f2.bam ... fN.bam | bam.list)
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-R (ref)</th><td>The reference sequence as a FASTA file and indexed with samtools faidx.  Required</td></tr>
<tr><th>-N (int)</th><td>consider only gaps with size>=N default:100</td></tr>
<tr><th>-f (0.0<float<=1.0)</th><td>new base must have fraction greater than this number :0.8</td></tr>
<tr><th>-d (int)</th><td>min depth. default:1</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/ExtendReferenceWithReads.java

##Example

```bash
$  java   -jar dist/extendrefwithreads.jar \
     -R human_g1k_v37.fasta -f 0.3 \
     f1.bam f2.bam f3.bam 2> /dev/null |\
  cat -n | grep -E '(>|[atgc])' 

     1	>1
   167	NNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNncgattaccctaacgctcac
   168	cctaaccctcnccctntnccnncnncccnncttcttccgaTAACCCTAACCCTAACCCTA
  3791	NNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNatt
  3792	tatgcNctttntgctgtGATTCATGGCTGAAATCGTGTTTGACCAGCTATGTGTGTCTCT
  8691	NNNNNNNNNNNNNNNNNNNNNNNNctagGATCCTTGAAGCGCCCCCAAGGGCATCTTCTC
 64089	TGGTGAGGGAAATTAGAACCACGACAATTTGGGAACTTAGCTTCTGCCctgctccNNNNN
 66589	NNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNgagtAGCTGAGACTAC
```

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues
- Source Code: http://github.com/lindenb/jvarkit

##See also

* https://www.biostars.org/p/148089/

##History

* 2015 : Creation

## License

The project is licensed under the MIT license.

