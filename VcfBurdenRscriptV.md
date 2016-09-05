

##Motivation

Prepare R Script from a stream of VCF files.

##Compilation

### Requirements / Dependencies

* java compiler SDK 1.8 http://www.oracle.com/technetwork/java/index.html (**NOT the old java 1.7 or 1.6**) . Please check that this java is in the `${PATH}`. Setting JAVA_HOME is not enough : (e.g: https://github.com/lindenb/jvarkit/issues/23 )
* GNU Make >= 3.81
* curl/wget
* git
* xsltproc http://xmlsoft.org/XSLT/xsltproc2.html (tested with "libxml 20706, libxslt 10126 and libexslt 815")


### Download and Compile

```bash
$ git clone "https://github.com/lindenb/jvarkit.git"
$ cd jvarkit
$ make vcfburdenrscriptv
```

by default, the libraries are not included in the jar file, so you shouldn't move them (https://github.com/lindenb/jvarkit/issues/15#issuecomment-140099011 ). You can create a bigger but standalone executable jar by adding `standalone=yes` on the command line:


```bash
$ git clone "https://github.com/lindenb/jvarkit.git"
$ cd jvarkit
$ make vcfburdenrscriptv standalone=yes
```

The required libraries will be downloaded and installed in the `dist` directory.

### edit 'local.mk' (optional)

The a file **local.mk** can be created edited to override/add some definitions.

For example it can be used to set the HTTP proxy:

```
http.proxy.host=your.host.com
http.proxy.port=124567
```




##Synopsis

```bash
$ java -jar dist/vcfburdenrscriptv.jar  [options] (stdin|file.vcf|file.vcf.gz) 
```
## Options
  * -o|--output  (OUTPUT-FILE) Output file. Default:stdout. 
  * -if|--ignorefilter accept variants having a FILTER column. Default is ignore variants with a FILTER column Default value : "false".
  * -f|--function  (VALUE) User defined R function to be called after each VCF Default value : "".
  * -t|--title  (TITLE) Try to find ##(TITLE)=abcdefghijk in the VCF header and use it as the name of the VCF chunk Default value : "".
  * -minusnineiszero|--minusnineiszero No Call is '0' (default is -9) Default value : "false".
  * -h|--help print help
  * -version|--version show version and exit


##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/burden/VcfBurdenRscriptV.java



### Output


#### INFO column

  * **BurdenF1Fisher** : Fisher test




#### FILTER column

  * **BurdenF1Fisher** :Fisher test doesn't meet  user's requirements




### see also

  * [VcfBurdenFilter3](VcfBurdenFilter3)






## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues
- Source Code: http://github.com/lindenb/jvarkit

## License

The project is licensed under the MIT license.

## Citing

Should you cite **vcfburdenrscriptv** ? https://github.com/mr-c/shouldacite/blob/master/should-I-cite-this-software.md

The current reference is:

http://dx.doi.org/10.6084/m9.figshare.1425030

> Lindenbaum, Pierre (2015): JVarkit: java-based utilities for Bioinformatics. figshare.
> http://dx.doi.org/10.6084/m9.figshare.1425030


