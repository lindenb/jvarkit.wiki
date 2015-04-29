## Motivation

Number of repeated REF bases around POS.
 
## Compilation
see also [[Compilation]].
```bash
$ make vcfpolyx
```

## Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>-R ref.fa</td><td>Indexed Fasta Reference   Required. </td></tr>
<tr><td>-o (file)</td><td>output file. Default stdout. </td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/VCFPolyX.java

## Example
```bash
$ java  -jar dist/vcfpolyx.jar -R reference.fa input.vcf
(...)
2	1133956	.	A	G	2468.84	.	POLYX=23
2	1133956	.	A	AG	3604.25	.	POLYX=23
2	2981671	.	T	G	47.18	.	POLYX=24
(...)
```

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

##See also

* 

##History

* 2015 : moved to standard argc/argv

## License

The project is licensed under the MIT license.
