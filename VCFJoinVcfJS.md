##Motivation

Description: Join two VCF files and accept/exclude variant with javascript (java rhino). The script injects in the javascript context :
* 'variant' htsjdk.variant.variantcontext.VariantContext (https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/variantcontext/VariantContext.html)
* 'header' ( htsjdk.variant.vcf.VCFHeader https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/vcf/VCFHeader.html )
* 'dbvariants' java.util.List<htsjdk.variant.variantcontext.VariantContext> (https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/variantcontext/VariantContext.html)
* 'dbheader' ( htsjdk.variant.vcf.VCFHeader https://samtools.github.io/htsjdk/javadoc/htsjdk/htsjdk/variant/vcf/VCFHeader.html )


##Compilation

See also [[Compilation]].

```bash
$  make vcfjoinvcfjs
```

##Synopsis

```
$ java -jar dist/vcfjoinvcfjs.jar -d (tribble.vcf|tabix.vcf.gz) (stdin|in.vcf)
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>-d (database vcf file)</td><td>a tribble or a tabix file. REQUIRED.</td></tr>
<tr><td>-f (file)</td><td>javascript file </td></tr>
<tr><td>-e (expression)</td><td>javascript expression  </td></tr>
<tr><td>-o (file)</td><td>output file. Default: stdout </td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/vcffilterjs/VCFJoinVCFJS.java

##Example

we are searching for the variants in **ExAC** joining on hapmap_3.3.b37 . There must be a joined variant where the list of ALT alleles is not the same and where the AF/(Allele Frequency) is greater than 0.5.

The javascript filter:

```js
/** accept AF attribute if value > 0.5 */
function acceptAF(af)
	{
	if(af==null) return false;
	if(af instanceof java.util.List)	
		{
		for(var i=0;i<af.size();++i)
			{
			if( acceptAF(af.get(i)) ) return true; 
			}
		return false;
		}
	return parseFloat(af)>0.5;
	}
	
/* accept variant if not same set of ALT alleles and acceptAF() returns true */
function acceptVariant(v,L)
	{
	var i,other,af;
	if(L.isEmpty()) return false;
	for(i=0;i<L.size();++i)
		{
		other = L.get(i);
		if(other.getStart()!=v.getStart()) continue;
		if(other.getEnd()!=v.getEnd()) continue;
		if(!other.getReference().equals(v.getReference())) continue;
		if(!acceptAF(other.getAttribute("AF")))  continue;
		
		
		if(!v.getAlternateAlleles().containsAll( other.getAlternateAlleles())) return true;
		}
	return false;
	}	
acceptVariant(variant,dbvariants);
```


```bash
$ java -jar dist/vcfjoinvcfjs.jar \
       -d hapmap_3.3.b37.vcf \
       -f filter.js  \
       exac/0.3/ExAC.r0.3.sites.vep.vcf.gz |\
grep -v "##" | cut -f 1,2,3,4,5 | head -n 20

#CHROM	POS	ID	REF	ALT
1	949370	.	G	T
1	1222506	rs2229832	C	T
1	1247494	rs12103	T	C
1	1289761	.	G	A
1	1696659	rs75906779	A	G
1	11272529	rs28730685	G	A
1	11863511	rs13306559	A	G
1	12064067	rs12069578	G	A,C
1	20945055	rs1048977	C	T
1	25255535	rs12093025	C	T
1	25679393	rs113677244	G	A,T
1	28793041	rs11539548	G	A
1	28800277	rs36099122	C	A,G
1	29028914	rs2306476	A	C
1	40661363	rs12085717	T	C
1	44456114	rs2231285	G	A
1	44460862	rs11580847	G	A
1	45244325	.	C	G
1	45296646	rs11573576	G	A
```

check a few variants in hapmap_3.3.b37.vcf :

```
$ awk '($2==949370 || $2==1222506 || $2==1247494 || $2==1289761 || $2==1696659 )'  bundle/1.5/b37/hapmap_3.3.b37.vcf
1	949370	rs1126573	G	T,C	.	PASS	AC=1,169;AF=5.882e-03,0.994;AN=170
1	1222506	rs2229832	C	A,G	.	PASS	AC=13,1529;AF=8.431e-03,0.992;AN=1542
1	1247494	rs12103	T	A,G	.	PASS	AC=2028,748;AF=0.731,0.269;AN=2776
1	1289761	rs4534327	G	C,A	.	PASS	AC=782,12;AF=0.985,0.015;AN=794
1	1696659	rs5021859	A	C,T	.	PASS	AC=1987,803;AF=0.712,0.288;AN=2790
```

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

##See also

* [[VCFFilterJS]]

##History

* 2015 : Creation

## License

The project is licensed under the MIT license.


