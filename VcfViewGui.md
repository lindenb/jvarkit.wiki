## Motivation
Simple java-Swing-based VCF viewer.

![ScreenShot](https://raw.github.com/lindenb/jvarkit/master/doc/vcfview.png)

## Compilation

See also [[Compilation]]

```bash
$ make vcfviewgui
```
## Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>-O (IGV_HOST)</td><td>IGV host. example: '127.0.0.1'   Default value: null. </td></tr>
<tr><td>-P (IGV_PORT) Integer</td><td>IGV IP. example: '60151'   Default value: null. </td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/vcfviewgui/VcfViewGui.java

##Example

```bash
$  java -jar dist/vcfviewgui.jar
```

```bash
$  java -jar dist/vcfviewgui.jar file1.vcf.gz file2.vcf.gz 
```

##See also

* [[JavaWebStart]]

##History

* 2013: Creation
* 2014: moved to standard argc/argv