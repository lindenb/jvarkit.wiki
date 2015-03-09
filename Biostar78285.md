## Motivation
Extract regions of genome that have 0 coverage See http://www.biostars.org/p/78285/

## Compilation

See also [[Compilation]].

```bash
$ make biostar78285
```
##Synopsis

```
$ java -jar dist/biostar78285.jar (stdin|file.bam) 
```



##Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source

https://github.com/lindenb/jvarkit/blob/HEAD/src/main/java/com/github/lindenb/jvarkit/tools/biostar/Biostar78285.java

##Example
```bash
 $ java -jar dist/biostar78285.jar  sorted.bam 
 	

seq1	1569	1575
seq2	1567	1584
```

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

##See also

* 

##History

* 2015 : rewrote with htsjdk. always use cigar.
* 2014 : Creation

## License

The project is licensed under the MIT license.
