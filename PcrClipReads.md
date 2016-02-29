##Motivation

 Soft clip BAM files based on PCR target regions https://www.biostars.org/p/147136/

* mapping quality is set to zero if a read on strand - overlap the 5' side of the PCR fragment
* mapping quality is set to zero if a read on strand + overlap the 3' side of the PCR fragment
* mapping quality is set to zero if no PCR fragment is found
* after processing the BAM file should be sorted, processed with samtools calmd and picard fixmate


##Compilation

See also [[Compilation]].

```bash
$  make pcrclipreads
```

##Synopsis

```
$ java -jar dist/pcrclipreads.jar [options] -b pcr.bed (stdin|file) 
```


##Options

```
    -B,--bed <bedFile>                  Bed file containing non-overlapping PCR
                                        fragments
    -flag,--flag <onlyFlag>             Only run on reads having sam flag
                                        (flag). -1 = all reads. (as
                                        https://github.com/lindenb/jvarkit/issue
                                        s/43). default: -1
    -formatout,--formatout <FORMAT>     output format : sam or bam.  if stdout
                                        is used. default: sam
    -largest,--largest                  see if a read overlaps two bed intervals
                                        use the bed region sharing the longest
                                        sequence with a read. see
                                        https://github.com/lindenb/jvarkit/issue
                                        s/44 . default: false
    -h,--help                           show help (this screen)
    -o,--output <OUTPUT-FILE>           Output file. Default:stdout
    -version,--version                  show version and exit
    -pr,--programId                     add a program ID to the clipped SAM
                                        records. default: false

```

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/pcr/PcrClipReads.java

##Example


```bash
echo  "seq2\t1100\t1200" > test.bed
java -jar dist-1.133/pcrclipreads.jar -B test.bed -b  samtools-0.1.19/examples/ex1.bam  |\
	samtools  view -q 1 -F 4 -bu  -  |\
	samtools  sort - clipped && samtools index clipped.bam

samtools tview -p seq2:1100  clipped.bam  samtools-0.1.19/examples/ex1.fa
```
output:

![http://i.imgur.com/bjDEnMW.jpg](http://i.imgur.com/bjDEnMW.jpg)

```
    1091      1101      1111      1121      1131      1141      1151      1161      1171      1181      1191
AAACAAAGGAGGTCATCATACAATGATAAAAAGATCAATTCAGCAAGAAGATATAACCATCCTACTAAATACATATGCACCTAACACAAGACTACCCAGATTCATAAAACAAATNNNNN
              ...................................                               ..................................
              ,,,                                                               ..................................
              ,,,,,                                                              .................................
              ,,,,,,,,,,,                                                        .............................N...
              ,,,,,,,,                                                             ...............................
              ,,g,,,,,,,,,,,,,                                                        ............................
              ,,,,,,,,,,,,,,,,,,,,                                                    ............................
              ,,,,,,,,,,,,,,,,,,,                                                       ..........................
              ,,,,,,,,,,,,,,,,,,,,,,                                                    ..........................
              ,,,,,,,,,,,,,,,,,,,,,,,                                                       ......................
              ,,,,,,,,,,,,,,,,,,,,,,,,,,                                                        ..................
              ,,,,,,,,,,,,,,,,,,,,,,,,,,                                                        ..................
              ,,,,,,,,,,,,,,,,,,,,,,,,,,,,                                                       .................
              ,,,,,,,,,,,,,,,,,,,,,,,,,,,,,                                                       ................
              ,,,,,,,,,,,,,,,,,,,,,,,,,,,,,                                                        ...............
              ,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,                                                         ............
              ,,,,,,,,,,,,a,,,,,,,,,,,,,,,,,,,                                                             .......
              ,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,                                                            ......
              ,,a,,,a,,,,,,,,,,,,,,,,,,,,,,,,,,,                                                              ....
              ,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,                                                             ....
              ,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,                                                                .
                                                                                                                 .
```



## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues
- Source Code: http://github.com/lindenb/jvarkit

##See also

* https://www.biostars.org/p/147136/

##History

* 2015 : Creation

## License

The project is licensed under the MIT license.

