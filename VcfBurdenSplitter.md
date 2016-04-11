

##Motivation

Split VCF Using a Burden Splitter (by gene, transcript, etc..)

##Compilation

### Requirements / Dependencies

* java 1.8 http://www.oracle.com/technetwork/java/index.html (**NOT the old java 1.7 or 1.6**) . Please check that this java is in the `${PATH}`. Setting JAVA_HOME is not enough : (e.g: https://github.com/lindenb/jvarkit/issues/23 )
* GNU Make > 3.81
* curl/wget
* git
* apache ant is only required to compile htsjdk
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

The a file **local.mk** can be created edited to override/add some paths.

For example it can be used to set the HTTP proxy:

```
http.proxy.host=your.host.com
http.proxy.port=124567
```



##Synopsis

```bash
$ java -jar dist/vcfburdensplitter.jar  [options] (stdin|file.vcf|file.vcf.gz) 
```

## Options
  * -o|--output  (OUTPUT-FILE) Output file. Default:stdout
  * -maxRecordsInRam|--maxRecordsInRam  (NUMBER) When writing files that need to be sorted, this will specify the number of records stored in RAM before spilling to disk. Increasing this number reduces the number of file handles needed to sort a SAM/VCF/... file, and increases the amount of RAM needed. Default value : "500000".
  * -tmpdir|--tmpdir  (TMPDIR) Set temporary directory
  * -cas|--cases  (VALUE) Path to a pedigree containing the names of the CASES. A pedigree file is a text file containing the following columns: FAMILY-ID INDIVIDUAL-ID FATHER-ID(or 0) MOTHER-ID(or 0) SEX(1 male, 2 female, 0 unknown) PHENOTYPE (1 affected, 0 unaffected, 9 not available)
  * -ctrl|--controls  (VALUE) Path to a pedigree containing the names of the CONTROLS. A pedigree file is a text file containing the following columns: FAMILY-ID INDIVIDUAL-ID FATHER-ID(or 0) MOTHER-ID(or 0) SEX(1 male, 2 female, 0 unknown) PHENOTYPE (1 affected, 0 unaffected, 9 not available)
  * -zipdir|--zipdir  (VALUE) Base zip entry Default value : "burden".
  * -ls|--listsplitters List available splitters and exit Default value : "false".
  * -sp|--splitterName  (VALUE) Splitter Name Default value : "vepso".
  * -if|--ignorefilter accept variants having a FILTER column. Default is ignore variants with a FILTER column Default value : "false".
  * -gh|--galaxyhtml  (VALUE) When used with galaxy, the files will be expanded in that path.  Default value : "".
  * -vepFeature|--vepFeature Ignore VEP 'FEATURE' (transcript) Default value : "false".
  * -vepHgnc|--vepHgnc Ignore VEP 'HGNC' Default value : "false".
  * -vepEnsg|--vepEnsg Ignore VEP 'ENSG' Default value : "false".
  * -vepEnst|--vepEnst Ignore VEP 'FEATURE' starting with 'ENST' Default value : "false".
  * -vepEnsp|--vepEnsp Ignore VEP 'ENSP' Default value : "false".
  * -vepSymbol|--vepSymbol Ignore VEP 'SYMBOL' Default value : "false".
  * -vepRefSeq|--vepRefSeq Ignore VEP 'SYMBOL'= XM_ or NM_ Default value : "false".
  * -all_nm|--all_nm Ignore grouping by ALL_NM : gene not empty and transcript starting with NM_  Default value : "false".
  * -all_refseq|--all_refseq Ignore grouping by ALL_REFSEQ: gene not empty and transcript NOT starting with ENST Default value : "false".
  * -all_enst|--all_enst Ignore grouping by ALL_ENST: gene starting with ENST Default value : "false".
  * -all_transcripts|--all_transcripts Ignore grouping by all transcript for a gene Default value : "false".
  * -rpath|--rpath  (VALUE) Path to #Rstat (required for SKAT...) Default value : "/usr/bin/R".
  * -noSkat|--noSkat Ignore SKAT test Default value : "false".
  * -h|--help print help
  * -version|--version show version and exit


##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/burden/VcfBurdenSplitter.java


This tools reads a VCF  (it should be annotated with VEP) and split data into genomic area of interest (géne, transcripts...).
For each area, a small VCF is produced and a Fished test is computed.
The final output is a zip file containing the VCFs as well as a summary file 'fisher.bed' 


```
$ unzip -t out.zip
Archive:  jeter.zip
    testing: burden/ENSG_1_ENSG00000007400.vcf   OK
    testing: burden/ENSG_1_ENSG00000038912.vcf   OK
    testing: burden/ENSG_1_ENSG00000050460.vcf   OK
    testing: burden/ENSG_1_ENSG00000097360.vcf   OK

    (...)
    testing: burden/fisher.bed        OK

```



#### Fisher.bed file


```
$ unzip jeter.zip burden/fisher.bed
Archive:  out.zip
  inflating: burden/fisher.bed       

$ more burden/fisher.bed 
#chrom  start   end key Fisher  Count_Variants  Count_non_filtered_Variants
12  7156291    71690259    ENSG_10_105    0.7855502803319143  15  14
12  1280   1292668   ENSG_10_173    0.47257890414433446 33  31
12  9506    9524944    ENSG_10_26   0.5642965529949753  64  61
12  7583    75845    ENSG_10_74   0.6112264683630495  25  25
12  75830    7587    ENSG_10_ENSG03 0.6112264683630495  25  25
12  9506    952194    ENSG_10_ENSG19 0.6144896143655698  67  62
12  1287   12968   ENSG_10_ENSG760 0.47257890414433446 33  31
12  715    71031    ENSG_10_ENSG67 1.0 17  16
13  74    7469    ENSG_11_108   0.42098345305788265 3   3
13  101   1035   ENSG_11_25  0.3999191285392515  10  9
(...)

```


In the VCF file, I added the Fisher value into the field: 'VCFBurdenSplitFisher':

```

(...)
##VCFBurdenSplitFisher=0.013575884259900603
(...)

```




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


