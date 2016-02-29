##Motivation

Reset Genotype in VCF using a javascript expression

##Compilation

See also [[Compilation]].

```bash
$  make vcfremovegenotypejs
```

##Synopsis

```
$ java -jar dist/vcfremovegenotypejs.jar  [options ] (stdin|file) 
```

## Options

  * -o Output file. Default:stdout 
  * -f Javascript file
  * -e Javascript expression
  * -g Remove variants having no called genotype or all home Ref
  * -homref Replace variant with homref instead of nocall  * -e (expression) javascript expression
  * -f (file) javascript file
  * -o,--output <FILENAME> output file.
  * -h,--help print help
  * -version,--version show version and exit


##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/VcfRemoveGenotypeJs.java



The script injects in the context:

  * **header** a [https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/vcf/VCFHeader.html](https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/vcf/VCFHeader.html)
  * **variant** a [https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/variantcontext/VariantContext.html](https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/variantcontext/VariantContext.html)
  * **genotype** a [https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/variantcontext/Genotype.html](https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/variantcontext/Genotype.html)



if the returned value is false, the genotype is set to no call or to hom-ref.



## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues
- Source Code: http://github.com/lindenb/jvarkit

##History

* 2016 : Creation

## License

The project is licensed under the MIT license.
