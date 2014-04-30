##Motivation

Build a persistent database of NGS file. Dump as XML.

##Compilation

This tool requires [[BerkeleyDB]].

See also [[Compilation]].

```bash
$  ant ngsfilesscanner
```

##Synopsis

```
$ java -jar dist/ngsfilesscanner.jar -B dir [options] (path)
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-B</th><td>(dir) Directory for storing data in a BerkeleyDB database ( http://www.oracle.com/technetwork/database/database-technologies/berkeleydb/overview/index.html.</td></tr>
<tr><th>-D</th><td>dump as XML to stdout and exit</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/ngsfiles/NgsFilesScanner.java

##Example

### Example 01 : scanning all files:

we scan all files under /common/data/projects.
all missing files/dir previously inserted will be deleted from the berkeley database

```bash
$ java -jar dist/ngsfilesscanner.jar -B /path/to/bdbdir /commun/data/projects/
```
### Example 02 : dumping the database

we scan all files under /common/data/projects.

```bash
$ java -jar dist/ngsfilesscanner.jar -B /path/to/bdbdir -D 
```
```xml
<?xml version="1.0" encoding="UTF-8"?>
<ngs-files>
  <fastq-dir directory="/commun/data/projects/Project_P1/Samplex1">
    <samples>
      <sample size="2834419615">x1</sample>
    </samples>
  </fastq-dir>
  (...)
 <vcf timestamp="1398643093000" file="/commun/data/projects/path/Samples/S2/S2.varscan.annotations.vcf.gz" filename="S2.varscan.annotations.vcf.gz" modified="Mon Apr 28 01:58:13 CEST 2014" size="21053412">
    <samples>
      <sample>S2</sample>
    </samples>
  </vcf>
</ngs-files>
```



##See also

* [[NgsFilesSummary]]

##History

* 2014: Creation
