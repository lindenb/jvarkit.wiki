##Motivation

Drawing a schematic genomic context tree. 

Ouput is a SVG file.

See also http://www.biostars.org/p/95652/


##Compilation

See also [[Compilation]].

```bash
$ make biostar95652
```

##Synopsis

```
$ java -jar dist/biostar95652.jar NCBI-ACN1 NCBI-ACN2 ....
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/biostar/Biostar95652.java

##Example

```bash
$ java -jar dist/biostar95652.jar \
   NP_077719.2 \
   XP_513697.3 XP_001114248.1 \
   XP_540266.3 XP_002686160.2 \
   NP_035058.2 NP_077334.1 \
   NP_001238962.1 NP_001108566.1 > result.svg
```

Result:

 ![Hosted by imgur.com](http://i.imgur.com/SYn6IAal.png)



##See also

* http://www.biostars.org/p/95652/

##History

* 2014: Creation

