

##Motivation

Split VCF Using a Burden Splitter (by gene, transcript, etc..)

##Compilation

### Requirements / Dependencies

Since 2016-05-30 the compilation of the "Java API for high-throughput sequencing data (HTS) formats" (htsjdk) library requires gradle http://gradle.org

* java compiler SDK 1.8 http://www.oracle.com/technetwork/java/index.html (**NOT the old java 1.7 or 1.6**) . Please check that this java is in the `${PATH}`. Setting JAVA_HOME is not enough : (e.g: https://github.com/lindenb/jvarkit/issues/23 )
* GNU Make > 3.81
* curl/wget
* git
* gradle http://gradle.org is only required to compile the "Java API for high-throughput sequencing data (HTS) formats" (htsjdk)
* xsltproc http://xmlsoft.org/XSLT/xsltproc2.html


### Download and Compile

```bash
$ git clone "https://github.com/lindenb/jvarkit.git"
$ cd jvarkit
$ make vcfburdensplitter
```

by default, the libraries are not included in the jar file, so you shouldn't move them (https://github.com/lindenb/jvarkit/issues/15#issuecomment-140099011 ). You can create a bigger but standalone executable jar by addinging `standalone=yes` on the command line:


```bash
$ git clone "https://github.com/lindenb/jvarkit.git"
$ cd jvarkit
$ make vcfburdensplitter standalone=yes
```

The required libraries will be downloaded and installed in the `dist` directory.

### edit 'local.mk' (optional)

The a file **local.mk** can be created edited to override/add some definitions.

For example it can be used to set the HTTP proxy:

```
http.proxy.host=your.host.com
http.proxy.port=124567
```

to set the gradle user home ( https://docs.gradle.org/current/userguide/build_environment.html#sec:gradle_properties_and_system_properties )

```
gradle.user.home=/dir1/dir2/gradle_user_home
```



##Synopsis

```bash
$ java -jar dist/vcfburdensplitter.jar  [options] (stdin|file.vcf|file.vcf.gz) 
```
## Options
  * -o|--output  (OUTPUT-FILE) Output file. Default:stdout. 
  * -maxRecordsInRam|--maxRecordsInRam  (NUMBER) When writing files that need to be sorted, this will specify the number of records stored in RAM before spilling to disk. Increasing this number reduces the number of file handles needed to sort a SAM/VCF/... file, and increases the amount of RAM needed. Default value : "500000".
  * -tmpdir|--tmpdir  (TMPDIR) Set temporary directory
  * -ls|--listsplitters List available splitters and exit Default value : "false".
  * -sp|--splitterName  (VALUE) Splitter Name Default value : "vepso".
  * -if|--ignorefilter accept variants having a FILTER column. Default is ignore variants with a FILTER column Default value : "false".
  * -gh|--galaxyhtml  (VALUE) When used with galaxy, the files will be expanded in that path.  Default value : "".
  * -vepFeature|--vepFeature enable VEP 'FEATURE' (transcript) Default value : "false".
  * -vepHgnc|--vepHgnc enable VEP 'HGNC' Default value : "false".
  * -vepEnsg|--vepEnsg enable VEP 'ENSG' Default value : "false".
  * -vepEnst|--vepEnst enable VEP 'FEATURE' starting with 'ENST' Default value : "false".
  * -vepEnsp|--vepEnsp enable VEP 'ENSP' Default value : "false".
  * -vepSymbol|--vepSymbol enable VEP 'SYMBOL' Default value : "false".
  * -vepRefSeq|--vepRefSeq enable VEP 'SYMBOL'= XM_ or NM_ Default value : "false".
  * -all_nm|--all_nm enable grouping by ALL_NM : gene not empty and transcript starting with NM_  Default value : "false".
  * -all_refseq|--all_refseq enable grouping by ALL_REFSEQ: gene not empty and transcript NOT starting with ENST Default value : "false".
  * -all_enst|--all_enst enable grouping by ALL_ENST: gene starting with ENST Default value : "false".
  * -all_transcripts|--all_transcripts enable grouping by all transcript for a gene Default value : "false".
  * -h|--help print help
  * -version|--version show version and exit


##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/burden/VcfBurdenSplitter.java



### Description
This tools reads a VCF  (it should be sorted on chrom/POS and annotated with Ensembl Variation Predictor) and split data into genomic area of interest (géne, transcripts...).
For each area, a small VCF is produced and a Fished test is computed.
The final output is a set of concatenated VCF files. You could insert in a database using VcfDerby01




## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues
- Source Code: http://github.com/lindenb/jvarkit

## License

The project is licensed under the MIT license.

## Citing

Should you cite **vcfburdensplitter** ? https://github.com/mr-c/shouldacite/blob/master/should-I-cite-this-software.md

The current reference is:

http://dx.doi.org/10.6084/m9.figshare.1425030

> Lindenbaum, Pierre (2015): JVarkit: java-based utilities for Bioinformatics. figshare.
> http://dx.doi.org/10.6084/m9.figshare.1425030


