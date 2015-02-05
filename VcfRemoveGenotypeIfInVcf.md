##Motivation

Reset Genotypes in VCF if they've been found in another VCF indexed with tabix


##Compilation

See also [[Compilation]].

```bash
$  ant vcfresetvcf
```

##Synopsis

```
$ java -jar dist/vcfresetvcf.jar -x another.vcf.gz  (stdin|file.vcf) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-x (file.vcf.gz)</th><td>Tabix indexed VCF file. Required</td></tr>
<tr><th>-r (file.vcf.gz)</th><td>remove variant if there is no called genotype.</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/VcfRemoveGenotypeIfInVcf.java

##Example

```bash
$  java -jar dist/vcfresetvcf.jar -x data.vcf < in.vcf > out.vcf
```

## Contribute

- Issue Tracker: github.com/lindenb/jvarkit/issues`
- Source Code: github.com/lindenb/jvarkit

##See also

* 

##History

* 2015 : Creation

## License

the project is licensed under the MIT license.
