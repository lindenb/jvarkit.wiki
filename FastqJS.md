##Motivation

Description: Filters a FASTQ file using javascript( java rhino engine).

The script puts 'rec' a **Record** , or 'pair' a **Pair** for an interleaved input, into the script context . See https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/fastq/FastqJavascript.java for a definition of both classes.



##Compilation

See also [[Compilation]].

```bash
$  ant fastqjs
```

##Synopsis

```
$ java -jar dist/fastqjs.jar [options] (stdin|files) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-f (script)</th><td>script file</td></tr>
<tr><th>-e (script)</th><td>script expression</td></tr>
<tr><th>-N (limit:int)</th><td>limit to 'N' records</td></tr>
<tr><th>-X (fail.fastq)</th><td>Save dicarded reads in that file. Optional. Default: no file.</td></tr>
<tr><th>-i/th><td>interleaved input.</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/fastq/FastqJavascript.java

##Example

```bash
$ todo
```

##See also

* [[VCFFilterJS]]
* [[SamJS]]

##History

* 2014: Creation

