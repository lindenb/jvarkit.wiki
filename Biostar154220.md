##Motivation

Capping coverage in bam file . 

BAM Input **MUST** be sorted on REF/read-name (see [[SortSamRefName]] ).

MAPQ=0,Secondary, supplementary, duplicate are ignored  in the depth calculation.

unmapped reads are ignored but are part of the ouput. 

For each set of reads having the same name, it checks if after adding those reads, the depth would be lower than the expected depth. If true, those reads are added to the BAM.

##Compilation

See also [[Compilation]].

```bash
$  make biostar154220
```

##Synopsis

```
$ java -jar dist/biostar154220.jar [options] (stdin|file.fam) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-n (int)</th><td>number of reads. -1: all reads</td></tr>
<tr><th>-o (file)</th><td>utput file. Default: stdout</td></tr>
<tr><th>-T (format)</th><td>output format. optional. One of sam bam </td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/biostar/Biostar154220.java

##Example

```bash
$ java -jar dist/sortsamrefname.jar -T bam /input.bam  |\
  java -jar dist/biostar154220.jar  -n 20 -T bam |\
  samtools sort - output


$ samtools mpileup output.bam  | cut -f 4 | sort | uniq -c

  12692 0
 596893 1
  94956 10
  56715 11
  76947 12
  57912 13
  66585 14
  51961 15
  63184 16
  47360 17
  65189 18
  65014 19
 364524 2
 169064 20
  72078 3
 118288 4
  54802 5
  82555 6
  53175 7
  78474 8
  54052 9

```

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues
- Source Code: http://github.com/lindenb/jvarkit

##See also

* [[SortSamRefName]]
* https://github.com/lindenb/jvarkit/wiki/Biostar154220

##History

* 2015 : Creation

## License

The project is licensed under the MIT license.


