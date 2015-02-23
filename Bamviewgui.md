## Motivation
Simple java-Swing-based Bam viewer.

![ScreenShot](https://raw.github.com/lindenb/jvarkit/master/doc/bamview.jpg)

## Compilation

See also [[Compilation]]

```bash
$ make bamviewgui
```
## Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>-H (IGV_HOST=String)</td><td>IGV host. example: '127.0.0.1'   Default value: null. </td></tr>
<tr><td>-P (IGV_PORT=Integer)</td><td>IGV IP. example: '60151'   Default value: null. </td></tr>
<tr><th>-h</th><td>get help (this screen)</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level</td></tr>
</table>

##Source code

https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/bamviewgui/BamViewGui.java

## Examples

### Example 1
Open a select dialog:

```bash
$ java -jar dist/bamviewgui.jar
```
### Example 2
Open some BAM files
```bash
$ java -jar dist/bamviewgui.jar file1.bam file2.bam file3.bam
```


