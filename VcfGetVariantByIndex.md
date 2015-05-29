##Motivation

access a (plain or tabix-indexed) VCF file by the i-th index.

the program creates and uses an index file with a '.ith' prefix. (8 bytes-long pointer offsets)


##Compilation

See also [[Compilation]].

```bash
$  make vcfgetvariantbyindex
```

##Synopsis

```
$ java -jar dist/vcfgetvariantbyindex.jar (file.vcf.gz|file.vcf)
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-o (out)</th><td>output file index</td></tr>
<tr><th>-i (query-file)</th><td>list of 1-based indexes</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/VcfGetVariantByIndex.java

##Example

```bash
# get random indexes
$ gunzip -c input.vcf.gz | grep -v "#" | awk '{print NR;}' | shuf | head -n 15 > index.list
# get those 15 variants
java -jar dist/vcfgetvariantbyindex.jar -i index.list input.vcf.gz > output.vcf

```

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

##See also

* https://twitter.com/aaronquinlan/status/604093117768146944

##History

* 2015 : Creation

## License

The project is licensed under the MIT license.

