How to download and install **jvarkit**.

## Requirements / Dependencies

* java 1.7 http://www.oracle.com/technetwork/java/index.html (**NOT the new Java 8**)
* Apache Ant http://ant.apache.org/ ( tested with 1.7.1 , my linux distribution also contains *ant-optional* http://stackoverflow.com/questions/8944128 )

Since June 2014, I've moved the whole code from picard ( http://picard.sourceforge.net/ ) to htsjdk ( https://github.com/samtools/htsjdk/ ). See [[Htsjdk]].

## Download & Install

```bash
$ git clone "https://github.com/lindenb/jvarkit.git"
$ cd jvarkit
$ git submodule init
$ git submodule update
$ cd htsjdk
$ ant clean
$ ant
$ cd ..
```
### Got a SaxException ?

```
 /usr/local/genome/jvarkit/build.xml:8: java.util.InvalidPropertiesFormatException: org.xml.sax.SAXParseException; lineNumber: 1; columnNumber: 1; Content is not allowed in prolog.
(...)
```
solve the issue here: https://github.com/lindenb/jvarkit/issues/11

## Update

(is it the right way to update a submodule ?)
```
$ cd jvarkit
$ git pull origin
$ git submodule update
$ cd htsjdk
$ ant clean
$ ant
$ cd ..
```


## edit 'build.properties' (optional)

The file **build.properties** can be edited to override/add some paths.
By default it is empty, or all lines are commented.
For example, it is the place to set the path  for [[BerkeleyDB]]. 


## Compilation

there is no 'compile-all', each target should be compiled independently

## BigWig (OPTIONAL)

optional: a few tools require the BigWig library for java . See [[BigWigLibrary]].

## berkeleyDB (OPTIONAL)

optional: a few tools require oracle berkeleyDB . See [[BerkeleyDB]].

## Mysql (OPTIONAL)

optional: a few tools require the java driver for the SQL database . See [[Mysql]].


## proxy Settings

Working behind a proxy ? Edit the file build.dtd.
Change it to:
```xml
<!ENTITY httpProxyHost "proxy-upgrade.univ-nantes.prive">
<!ENTITY httpProxyPort "3128">
<!ENTITY xjcproxyarg " <arg value='-httpproxy'/> <arg value='&httpProxyHost;:&httpProxyPort;'/>">
(...)
```
no proxy, set build.dtd to

```xml
<!ENTITY httpProxyHost "">
<!ENTITY httpProxyPort "">
<!ENTITY xjcproxyarg "">
(...)
```


## note to self
to tell git ignore the config' changes:
```
git update-index --assume-unchanged build.properties 
git update-index --assume-unchanged build.dtd
```
