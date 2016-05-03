

##Motivation

Reads a stream of concatenated VCFs and insert them into a Zip file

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
$ make vcf2zip
```

by default, the libraries are not included in the jar file, so you shouldn't move them (https://github.com/lindenb/jvarkit/issues/15#issuecomment-140099011 ). You can create a bigger but standalone executable jar by addinging `standalone=yes` on the command line:


```bash
$ git clone "https://github.com/lindenb/jvarkit.git"
$ cd jvarkit
$ make vcf2zip standalone=yes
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
$ java -jar dist/vcf2zip.jar  [options] (stdin|file) 
```

## VCF Concatenation

This tool supports concatenated VCF on input.
For each VCf on input, a VCF will be printed in the output.
If there is more than one VCF on input, the output will be **NOT** a valid VCF but a file containing concatenated VCFs.


```bash
$ gunzip -c f1.vcf.gz f2.vcf.gz f3.vcf.gz |\
	java -jar dist/vcf2zip.jar > out_3_vcfs.txt
```

If the filename is defined and ends with '.zip': each output VCF will be stored into one zip entry.

```bash
$ gunzip -c f1.vcf.gz f2.vcf.gz f3.vcf.gz |\
	java -jar dist/vcf2zip.jar -o result.zip
```


## Options
  * -o|--output  (OUTPUT-FILE) Output file. Default:stdout. This tool supports concatenated VCF on input. For each VCf on input, a VCF will be printed in the output. If the filename is defined and ends with 'zip'. Each output VCF will be stored into one zip entry.
  * -p|--prefix  (VALUE) Prefix all zip entrues with this prefix Default value : "VCF".
  * -t|--title  (TITLE) Try to find ##(TITLE)=abcdefghijk in the VCF header and use it as the name of the inserted VCF file Default value : "".
  * -h|--help print help
  * -version|--version show version and exit


##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/vcfconcat/VcfToZip.java



## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues
- Source Code: http://github.com/lindenb/jvarkit

## License

The project is licensed under the MIT license.

## Citing

Should you cite **vcf2zip** ? https://github.com/mr-c/shouldacite/blob/master/should-I-cite-this-software.md

The current reference is:

http://dx.doi.org/10.6084/m9.figshare.1425030

> Lindenbaum, Pierre (2015): JVarkit: java-based utilities for Bioinformatics. figshare.
> http://dx.doi.org/10.6084/m9.figshare.1425030


