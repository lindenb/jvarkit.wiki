

##Motivation

Create a TreeMap from one or more VCF. Ouput is a SVG file.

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
$ make vcftreepack
```

by default, the libraries are not included in the jar file, so you shouldn't move them (https://github.com/lindenb/jvarkit/issues/15#issuecomment-140099011 ). You can create a bigger but standalone executable jar by addinging `standalone=yes` on the command line:


```bash
$ git clone "https://github.com/lindenb/jvarkit.git"
$ cd jvarkit
$ make vcftreepack standalone=yes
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
$ java -jar dist/vcftreepack.jar  [options] (stdin|file) 
```

## Options
  * -o|--output  (OUTPUT-FILE) Output file. Default:stdout
  * -list|--list List available components and exit. Default value : "false".
  * -e|--expression  (VALUE) path1 path2 path3 path4 ... A list of observed components. Default value : "".
  * -x|--dimension  (VALUE) dimension of the output rectangle Default value : "1000x1000".
  * -h|--help print help
  * -version|--version show version and exit


##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/treepack/VcfTreePack.java



### Synopsis


```
$ java -jar dist/vcftreepack.jar -e 'expression' (stdin|vcf1 vcf2 vcf3) > out.svg
```



### Example


```
$ echo 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16 17 18 19 20 21 22 X Y MT |\
tr " " "\n" |\
awk '{printf("ftp://ftp.ncbi.nih.gov/snp/organisms/human_9606/VCF/ByPopulation/YRI-1412-%s.vcf.gz\n",$1);}' |\
xargs java -jar dist/vcftreepack.jar -e 'sample genotype' -x 5000x5000 > output.svg

```


![https://pbs.twimg.com/media/BeR15u-CAAAwE9Z.png:large](https://pbs.twimg.com/media/BeR15u-CAAAwE9Z.png:large)


### See also


  * [BamTreePack](BamTreePack)
  * [http://www.cs.umd.edu/hcil/treemap-history/](http://www.cs.umd.edu/hcil/treemap-history/)






## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues
- Source Code: http://github.com/lindenb/jvarkit

## License

The project is licensed under the MIT license.

## Citing

Should you cite **vcftreepack** ? https://github.com/mr-c/shouldacite/blob/master/decision-tree.md

The current reference is:

http://dx.doi.org/10.6084/m9.figshare.1425030

> Lindenbaum, Pierre (2015): JVarkit: java-based utilities for Bioinformatics. figshare.
> http://dx.doi.org/10.6084/m9.figshare.1425030


