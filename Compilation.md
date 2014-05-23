How to download and install jvarkit.

## Requirements / Dependencies


* java 1.7 http://www.oracle.com/technetwork/java/index.html
* Apache Ant http://ant.apache.org/ ( tested with 1.7.1 )
* The picard Library **1.100** http://sourceforge.net/projects/picard/


## Download & Install

```bash
git clone "https://github.com/lindenb/jvarkit.git"
cd jvarkit.git
```
for the branch htsjdk (currently in dev) 
```
$ git submodule init
$ git submodule update
$ git submodule foreach git pull origin master
$ cd htsjdk
# the JAVA6_HOME : the path to the java directory containing the java dev-kit.
# for example On my computer it is /commun/data/package/jdk1.7.0_01
$ JAVA6_HOME=/your/path/to/JAVA_HOME ant
$ cd ..

```


## edit 'build.properties'

edit **build.properties** to configure the project. Something like:

```
picard.version=1.100
picard.dir=/home/lindenb/package/picard-tools-${picard.version}
```

## berkeleyDB (OPTIONAL)

optional: a few tools required oracle berkeleyDB . See [[BerkeleyDB]].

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
