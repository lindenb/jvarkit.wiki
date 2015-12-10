How to download and install **jvarkit**.


Since 2015-02-23 I've moved from **apache ant** to **GNU make**.

"Why ?": GNU make is **much** simple.

"Will you re-use Apache ant ?" NO NO NO NO NO

"How about using Apache Maven ?" NO NO NO NO NO NO NO NO NO

Since June 2014, I've moved the whole code from picard to htsjdk ( https://github.com/samtools/htsjdk/ ). See [[Htsjdk]].


## Requirements / Dependencies

* java 1.8 http://www.oracle.com/technetwork/java/index.html (**NOT the old java 1.7 or 1.6**) . Please check that this java is in the `${PATH}`. Setting JAVA_HOME is not enough : (e.g: https://github.com/lindenb/jvarkit/issues/23 )
* GNU Make > 3.81
* curl
* git
* apache ant is only required to compile htsjdk
* xsltproc http://xmlsoft.org/XSLT/xsltproc2.html


## Download & Install

```bash
$ git clone "https://github.com/lindenb/jvarkit.git"

```

## Compilation

to compile a specific tool, say vcffilterjs , type

```
$ cd jvarkit
$ make vcffilterjs
```

the required libraries will be downloaded and installed in the `dist-XXX` directory.

the target 'all' exists in the Makefile but it will generate a large number of tools I don't use/maintain anymore.

don't move things after compilation : https://github.com/lindenb/jvarkit/issues/15#issuecomment-140099011

## edit 'local.mk' (optional)

The a file **local.mk** can be created edited to override/add some paths.

For example it can be used to set the HTTP proxy.


## Third Party libraries

some tools require a few external libraries that should be downloaded in the Makefile.

* the BigWig library for java . See [[BigWigLibrary]].
* Oracle berkeleyDB . See [[BerkeleyDB]].
* the java driver for the SQL database . See [[Mysql]].


## proxy Settings

Working behind a proxy ? Edit the file **local.mk** in the main directory (create an empty file 'local.mk' if it's missing ) and add the following keys/values

```
http.proxy.host=your.host.com
http.proxy.port=124567
```

