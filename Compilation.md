How to download and install jvarkit.

## Dependencies

Tested with java **1.7** and the Picard library **1.100** ( http://sourceforge.net/projects/picard/)


## Download & Install

```bash
git clone "https://github.com/lindenb/jvarkit.git"
cd jvarkit.git
```
## edit 'build.properties'

edit **build.properties** to configure the project. Something like:

```
picard.version=1.100
picard.dir=/home/lindenb/package/picard-tools-${picard.version}
picard.jar=${picard.dir}/picard-${picard.version}.jar
sam.jar=${picard.dir}/sam-${picard.version}.jar
variant.jar=${picard.dir}/variant-${picard.version}.jar
tribble.jar=${picard.dir}/tribble-${picard.version}.jar
```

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
