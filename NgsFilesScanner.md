##Motivation

Build a persistent database of NGS file. Dump as XML.

Files handled:

* illumina fastq files
* bam files
* vcf files

##Compilation

This tool requires [[BerkeleyDB]].

See also [[Compilation]].

```bash
$ make ngsfilesscanner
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
## setting-up a CRON job

content of `/etc/cron.daily/ngsfilesscanner.cron`
```bash
#!/bin/bash
/usr/bin/java -cp /path/to/picard-tools-1.100/picard-1.100.jar:/path/to/picard-tools-1.100/sam-1.100.jar:/path/to/picard-tools-1.100/tribble-1.100.jar:/path/to/picard-tools-1.100/variant-1.100.jar:/path/to/picard-tools-1.100/commons-jexl-2.1.1.jar:/path/to/picard-tools-1.100/commons-logging-1.1.1.jar:/path/to/je-5.0.34/lib/je-5.0.34.jar:/path/to/jvarkit-git/ngsfilesscanner.jar com.github.lindenb.jvarkit.tools.ngsfiles.NgsFilesScanner -B /var/www/cgi-bin/ngsfiles /commun/data/
```
set permissions
```
$ sudo chown root:root /etc/cron.daily/ngsfilesscanner.cron
$ sudo chmod u+x ngsfilesscanner.cron
```
## creating a CGI dumping the results:

content of `/var/www/cgi-bin/ngsfiles.cgi`
```bash
#!/bin/bash

echo "Content-Type: text/xml"
echo ""
/usr/bin/java -cp /path/to/picard-tools-1.100/picard-1.100.jar:/path/to/picard-tools-1.100/sam-1.100.jar:/path/to/picard-tools-1.100/tribble-1.100.jar:/path/to/picard-tools-1.100/variant-1.100.jar:/path/to/picard-tools-1.100/commons-jexl-2.1.1.jar:/path/to/picard-tools-1.100/commons-logging-1.1.1.jar:/path/to/je-5.0.34/lib/je-5.0.34.jar:/path/to/jvarkit-git/ngsfilesscanner.jar com.github.lindenb.jvarkit.tools.ngsfiles.NgsFilesScanner -B /var/www/cgi-bin/ngsfiles  -D
```

set permissions
```
$ sudo chown root:root /var/www/cgi-bin/ngsfiles.cgi
$ sudo chmod u+x /var/www/cgi-bin/ngsfiles.cgi
```

check URL: `curl -s http://localhost/cgi-bin/ngsfiles.cgi | xmllint --format -`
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
