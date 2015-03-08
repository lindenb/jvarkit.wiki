##Motivation

Downsample a VCF.

##Compilation

See also [[Compilation]].
```bash
$ make downsamplevcf
```


##Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-n (int)</th><td>number of variant to be printed. Optional</td></tr>
<tr><th>-N (long)</th><td> random seed. Optional</td></tr>
<tr><th>-h</th><td>get help (this screen)</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level .</td></tr>
</table>

##Example

```bash
$  java -jar dist/downsamplevcf.jar -n 100 < in.vcf > out.vcf
```


## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

##See also

* 

##History

* 2015 : Creation

## License

The project is licensed under the MIT license.

