##Motivation

Split interleaved Fastq files.

##Compilation

See also [[Compilation]].

```bash
$ make fastqsplitinterleaved
```

##Synopsis

```
$ java -jar dist/fastqsplitinterleaved.jar [options] (stdin|fastq) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-a file</th><td>(fastq1 file or '-' for stdout). Ignore 1st read if omitted. Optional.</td></tr>
<tr><th>-b file</th><td>(fastq2 file or '-' for stdout). Ignore 2nd read if omitted. Optional.</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/fastq/FastqSplitInterleaved.java

##Example

```bash
$ curl -sk "https://raw.githubusercontent.com/bigdatagenomics/adam/fff8ae259e8f6958eefd8de9a3ec39d33392fb21/adam-core/src/test/resources/interleaved_fastq_sample1.fq" |\
java -jar dist/fastqsplitinterleaved.jar  -a -  | grep "^@"

@H06HDADXX130110:2:2116:3345:91806/1
@H06HDADXX130110:1:2103:11970:57672/1
@H06JUADXX130110:1:1108:6424:55322/1

$ curl -sk "https://raw.githubusercontent.com/bigdatagenomics/adam/fff8ae259e8f6958eefd8de9a3ec39d33392fb21/adam-core/src/test/resources/interleaved_fastq_sample1.fq" |\
java -jar dist/fastqsplitinterleaved.jar  -b -  | grep "^@"
@H06HDADXX130110:2:2116:3345:91806/2
@H06HDADXX130110:1:2103:11970:57672/2
@H06JUADXX130110:1:1108:6424:55322/2

$ curl -sk "https://raw.githubusercontent.com/bigdatagenomics/adam/fff8ae259e8f6958eefd8de9a3ec39d33392fb21/adam-core/src/test/resources/interleaved_fastq_sample1.fq" |\
java -jar dist/fastqsplitinterleaved.jar  -a x1.fq.gz -b x2.fq.gz

```

##See also

* [[FastqShuffle]]

##History

* 2014: Creation

