##Motivation

Monitor/interrupt/break a SAM/BAM stream with java JMX http://www.oracle.com/technetwork/articles/java/javamanagement-140525.html . When multiple workflows are running, this tool gives the opportunity to visualize the current context in a **jconsole** (  https://docs.oracle.com/javase/7/docs/technotes/guides/management/jconsole.html ) and to interrupt the stream.

##Compilation

See also [[Compilation]].

```bash
$  make samjmx
```

##Synopsis

```
$ java -jar dist/samjmx.jar (stdin|file) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-p (stream-identifier)</th><td>will be displayed in the JMX console to identify the stream, Optional.</td></tr>
<tr><th>-o (file)</th><td>output file. Default: stdout</td></tr>
<tr><th>-T (format)</th><td>output format. optional. One of sam bam </td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/jmx/SamJmx.java

##Example

```bash
$   java -jar dist/samjmx.jar  -T bam -p MyWorkflow1 input.bam > /dev/null
```

while the stream is running, open a new jconsole https://docs.oracle.com/javase/7/docs/technotes/guides/management/jconsole.html . here you can get the number of records, the elapsed time. Two operation are available:

* doBreak: interrupt current streaming , exit with success (0)
* doAbort: interrupt current streaming , exit with failure (-1)



## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues
- Source Code: http://github.com/lindenb/jvarkit

##See also

* http://plindenbaum.blogspot.fr/2015/05/monitoring-java-application-with-mbeans.html
* [[VcfJmx]]

##History

* 2015 : Creation

## License

The project is licensed under the MIT license.

