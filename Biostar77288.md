##Motivation
Low resolution sequence alignment visualization http://www.biostars.org/p/77288/

##Compilation
See also [[Compilation]].
```bash
$ make biostar77288
```
##Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>-W Integer</td><td>Alignment width  Default value: 1000. This option can be set to 'null' to clear the default value. </td></tr>
<tr><td>-S </td><td>Input is seqLogo (see https://github.com/lindenb/jvarkit#sam4weblogo)  Default value: false. This option can be set to 'null' to clear the default value. Possible values: {true, false} </td></tr>
<tr><td>-r </td><td>no styling ( https://github.com/lindenb/jvarkit/issues/28 )</td></tr>
</table>

##Example
```bash
curl -s "http://www.tcoffee.org/Courses/Exercises/saragosa_pb_2010/practicals/practical_2/ex.1.19/file/clustalw.msa" |\
	java -jar dist/biostar77288.jar  > result.svg
```
![ScreenShot](https://raw.github.com/lindenb/jvarkit/master/doc/biostar77288.png)
```bash
$ java -jar dist/sam4weblogo.jar IN=in.bam   REGION="1:630-719" |\
	java -jar dist/biostar77288.jar  SEQLOGO=true > result.svg
```

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/biostar/Biostar77288.java


## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

##See also

* http://www.biostars.org/p/77288/

##History

* 2014 : Creation
* 2015 : fixed https://github.com/lindenb/jvarkit/issues/28 and changed the command line

## License

The project is licensed under the MIT license.
