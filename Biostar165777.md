##Motivation

split a XML file e.g: https://www.biostars.org/p/165777/

##Compilation

See also [[Compilation]].

```bash
$  make biostar165777
```

##Synopsis

```
$ java -jar dist-1.139/biostar165777.jar -o output__SPLIT__.xml -T Hit -N 100 blastn.xml  (stdin|file.xml) 
```

##Options

*    -N,--count <count>             Number of files to be created. default: 100
*    -o,--output <FILENAME>         output file.  Default: stdout
*    -T,--tag <tagName>             XML tag to be split.e.g 'Hit' in blast

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/g
ithub/lindenb/jvarkit/tools/biostar/Biostar165777.java

##Example

```bash
$  java -jar dist-1.139/biostar165777.jar -o out__SPLIT__.xml -T Hit -N 5 ~/blastn.xml

$ ls -la ~/blastn.xml out*.xml
-rw-rw-r-- 1 lindenb lindenb 422606 nov.  14 12:47 /home/lindenb/blastn.xml
-rw-rw-r-- 1 lindenb lindenb  86319 nov.  14 16:17 out001.xml
-rw-rw-r-- 1 lindenb lindenb  83570 nov.  14 16:17 out002.xml
-rw-rw-r-- 1 lindenb lindenb  85096 nov.  14 16:17 out003.xml
-rw-rw-r-- 1 lindenb lindenb  88297 nov.  14 16:17 out004.xml
-rw-rw-r-- 1 lindenb lindenb  87123 nov.  14 16:17 out005.xml


$ grep -cF "<Hit>" ~/blastn.xml out*.xml
/home/lindenb/blastn.xml:100
out001.xml:20
out002.xml:20
out003.xml:20
out004.xml:20
out005.xml:20

```

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues
- Source Code: http://github.com/lindenb/jvarkit

##See also

* https://www.biostars.org/p/165777/

##History

* 2015 : Creation

## License

The project is licensed under the MIT license.

