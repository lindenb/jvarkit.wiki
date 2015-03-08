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
$ curl -skL "ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/release/20130502/ALL.wgs.phase3_shapeit2_mvncall_integrated_v5a.20130502.sites.vcf.gz" |\
 gunzip -c |\
java -jar dist/downsamplevcf.jar -n 100 > output.vcf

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

