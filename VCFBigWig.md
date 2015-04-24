##Motivation
Annotate a VCF with the data of a bigwig file.

##Compilation

See also [[Compilation]].

```bash
$ make vcfbigwig
```
##Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>-B (Fil)e</td><td> Path to the bigwig file. The chromosome must have the same names than in the VCF. Required.</td></tr>
<tr><td>-T (String)</td><td>name of the INFO tag. default: name of the bigwig.</td></tr>
<tr><td>-c</td><td>Specifies wig values must be contained by region. if false: return any intersecting region values</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Example
```bash
 java -jar dist/vcfbigwig.jar \
 	-T GERP \
 	-B gerp.bw input.vcf.gz 
	
##INFO=<ID=GERP,Number=1,Type=Float,Description="Values from bigwig file: com.github.lindenb.jvarkit.tools.vcfbigwig.VCFBigWig BIGWIG=gerp.bw TAG=GERP IN=input.vcf.gz    VERBOSITY=INFO QUIET=false VALIDATION_STRINGENCY=STRICT COMPRESSION_LEVEL=5 MAX_RECORDS_IN_RAM=500000 CREATE_INDEX=false CREATE_MD5_FILE=false">
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO(...)
A	33926	.	G	A	182	.	GERP=-6.35(...)
A	45365	.	A	G	222	.	GERP=-3.55(...)
```
## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

##See also

* 

##History

* April 2015: moved to a std command line
* 2014 : Creation

## License

The project is licensed under the MIT license.

