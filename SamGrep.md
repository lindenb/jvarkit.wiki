##Motivation

grep read-names in a bam file

## Compilation

see also [[Compilation]]

```bash
ant samgrep
```
# Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-f (file)</th><td>file containing a list of read names.</td></tr>
<tr><th>-R (name)</th><td>add the read.</td></tr>
<tr><th>-n (int)</th><td>when found, remove the read from the list of names when found more that 'n' time (increase speed).</td></tr>
<tr><th>-V </th><td>invert.</td></tr>
<tr><th>-o (filename)</th><td>output file. default: stdout.</td></tr>
<tr><th>-c (int)</th><td>compression level.</td></tr>
<tr><th>-b</th><td>force binary.</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>


## Example
```bash
java -jar dist/samgrep.jar -f names.txt my.bam
```

##See also

* [[SamJs]]

##History

* 2013: Creation
* 2014-Jan: updated program to a std argc/argv program
