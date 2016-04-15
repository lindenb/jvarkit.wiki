

##Motivation

Burden filter 2 - Fisher Case / Controls 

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
$ make vcfburdenf2
```

by default, the libraries are not included in the jar file, so you shouldn't move them (https://github.com/lindenb/jvarkit/issues/15#issuecomment-140099011 ). You can create a bigger but standalone executable jar by addinging `standalone=yes` on the command line:


```bash
$ git clone "https://github.com/lindenb/jvarkit.git"
$ cd jvarkit
$ make vcfburdenf2 standalone=yes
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
$ java -jar dist/vcfburdenf2.jar  [options] (stdin|file.vcf|file.vcf.gz) 
```

## Options
  * -o|--output  (OUTPUT-FILE) Output file. Default:stdout
  * -cas|--cases  (VALUE) Path to a pedigree )containing the names of the CASES. A pedigree file is a text file containing the following columns: FAMILY-ID INDIVIDUAL-ID FATHER-ID(or 0) MOTHER-ID(or 0) SEX(1 male, 2 female, 0 unknown) PHENOTYPE (1 affected, 0 unaffected, 9 not available)
  * -ctrl|--controls  (VALUE) Path to a pedigree containing the names of the CONTROLS. A pedigree file is a text file containing the following columns: FAMILY-ID INDIVIDUAL-ID FATHER-ID(or 0) MOTHER-ID(or 0) SEX(1 male, 2 female, 0 unknown) PHENOTYPE (1 affected, 0 unaffected, 9 not available)
  * -maxMAF|--maxMAF  (VALUE) if MAF of cases OR MAF of control is greater than maxMAF, the the FILTER Column is Filled  Default value : "0.05".
  * -fisher|--minFisherPValue  (VALUE) if p-value fisher(case/control vs have alt/have not alt) lower than 'fisher' the the FILTER Column is Filled  Default value : "0.05".
  * -h|--help print help
  * -version|--version show version and exit


##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/burden/VcfBurdenFilter2.java


Variant in that VCF should have one and **only one** ALT allele. Use [https://github.com/lindenb/jvarkit/wiki/VcfMultiToOneAllele](https://github.com/lindenb/jvarkit/wiki/VcfMultiToOneAllele) if needed.

### Output


#### INFO column

  * **BurdenF2MAFCas** : MAF cases
  * **BurdenF2MAFControls** : MAF controls
  * **BurdenF1Fisher** : Fisher test




#### FILTER column

  * **BurdenF2MAFCas** : MAF for cases  doesn't meet  user's requirements
  * **BurdenF2MAFControls** : MAF for controls  doesn't meet  user's requirements
  * **BurdenF2MAFCaseOrControls** : MAF for controls or cases  doesn't meet  user's requirements
  * **BurdenF1Fisher** :Fisher test doesn't meet  user's requirements




### see also

  * [VcfBurdenFilter3](VcfBurdenFilter3)






## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues
- Source Code: http://github.com/lindenb/jvarkit

## License

The project is licensed under the MIT license.

## Citing

Should you cite **vcfburdenf2** ? https://github.com/mr-c/shouldacite/blob/master/should-I-cite-this-software.md

The current reference is:

http://dx.doi.org/10.6084/m9.figshare.1425030

> Lindenbaum, Pierre (2015): JVarkit: java-based utilities for Bioinformatics. figshare.
> http://dx.doi.org/10.6084/m9.figshare.1425030


