##Motivation

Build a simple RDFS/XML ontology from Wikipedia Categories.

This application is available as a [[JavaWebStart]] application.

## Screenshot

![http://i.imgur.com/KfkVKao.jpg](http://i.imgur.com/KfkVKao.jpg)

## Compilation

See also [[Compilation]].

```bash
$  ant buildwpontology
```

##Synopsis

```
$ java -jar dist/buildwpontology.jar 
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

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/BuildWikipediaOntology.java

##Example

```bash
$  java -jar dist/buildwpontology.jar
```

##See also

* [[JavaWebStart]]

##History

* 2014: Creation

