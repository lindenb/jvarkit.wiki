##Motivation
Takes IGV pictures in batch. Save as HTML+png images or OpenOffice/ODP.

This application is available as a [[JavaWebStart]] application.


##Screenshot

![screenshot](http://i.imgur.com/pasROkt.jpg)

##WebStart

see [[JavaWebStart]]


##Compilation

See also [[Compilation]].

```bash
$  ant batchigvpictures
```

##Synopsis

```
$ java -jar distbatchigvpictures.jar
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/batchpicts/BatchIGVPictures.java

##See also

* http://plindenbaum.blogspot.fr/2011/07/controlling-igv-through-port-my.html
* [[JavaWebStart]]

##History

* 2014: Creation

