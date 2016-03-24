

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
  * -c|--config  (CONFIG.XML) XML config file
  * -x|--dimension  (VALUE) dimension of the output rectangle Default value : "1000x1000".
  * -h|--help print help
  * -version|--version show version and exit


##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/treepack/VcfTreePack.java



### Synopsis


```
$ java -jar dist/vcftreepack.jar -c config.xml (stdin|vcf1 vcf2 vcf3) > out.svg
```



### XML config

XML root is <treepack>. children are '<node>' or '<sample>'.
A '<node>' has an attribute 'name'. The text content of the <node> will be evaluated as a javascript expression with the embedded javascript engine.
<<<<<<< HEAD
The javascript engine injects :

  * **variant** a [https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/variantcontext/VariantContext.html](https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/variantcontext/VariantContext.html)
  * **header** a [https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/vcf/VCFHeader.html](https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/vcf/VCFHeader.html).
  * **style** a java.util.concurrent.atomic.AtomicReference<String> that, if it is not empty, will be used as the SVG/CSS style of the current node.


=======
The javascript engine injects **variant** a https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/variantcontext/VariantContext.html and
**header** https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/vcf/VCFHeader.html.
>>>>>>> 7e3d397a1ad5c2c01ec5659a183732bc247be9ad
A special node '<sample>' can be called once. <sample> will generate a new node splitting by sample name and injects a new variable '**genotype**' a https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/variantcontext/Genotype.html .
A special node '<alt>' can be called once. <sample> will generate a new node splitting by ALT allele name and injects a new variable '**alt**' a https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/variantcontext/Allele.html .


### Example


```
$ cat config.xml

<?xml version="1.0"?>
<treepack>
  <samples/>
  <node name="ref">variant.getReference()</node>
  <node name="alt">variant.getAlternateAlleles()</node>
</treepack>

<<<<<<< HEAD
```




```xml

<?xml version="1.0"?>
<treepack>
  <samples/>
  <node name="indels">
  function fun() {
	  if(variant.isSNP()) return null;
	  if(genotype.isNoCall() || genotype.isHomRef()) return null;
	  return "INDEL";
	  }
fun(); 
  </node>
</treepack>

=======


>>>>>>> 7e3d397a1ad5c2c01ec5659a183732bc247be9ad
$ echo 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16 17 18 19 20 21 22 X Y MT |\
tr " " "\n" |\
awk '{printf("ftp://ftp.ncbi.nih.gov/snp/organisms/human_9606/VCF/ByPopulation/YRI-1412-%s.vcf.gz\n",$1);}' |\
xargs java -jar dist/vcftreepack.jar -c config.xml -x 5000x5000 > output.svg

```


![https://pbs.twimg.com/media/BeR15u-CAAAwE9Z.png:large](https://pbs.twimg.com/media/BeR15u-CAAAwE9Z.png:large)


### See also


  * [BamTreePack](BamTreePack)
  * [FastqRecordTreePack](FastqRecordTreePack)
  * [http://www.cs.umd.edu/hcil/treemap-history/](http://www.cs.umd.edu/hcil/treemap-history/)






## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues
- Source Code: http://github.com/lindenb/jvarkit

## License

The project is licensed under the MIT license.

## Citing

Should you cite **vcftreepack** ? https://github.com/mr-c/shouldacite/blob/master/should-I-cite-this-software.md

The current reference is:

http://dx.doi.org/10.6084/m9.figshare.1425030

> Lindenbaum, Pierre (2015): JVarkit: java-based utilities for Bioinformatics. figshare.
> http://dx.doi.org/10.6084/m9.figshare.1425030


