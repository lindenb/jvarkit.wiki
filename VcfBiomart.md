##Motivation

annotate a VCF file with [Biomart](http://www.ensembl.org/biomart/martview) Data

##Compilation

See also [[Compilation]].

```bash
$ make vcfbiomart
```


##Synopsis

```
$ java -jar dist/vcfbiomart.jar -X mart.xml (stdin|in.vcf) > out.vcf 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-X (XML-file)</th><td>XML biomart template. Required</td></tr>
<tr><th>-n (int)</th><td>batch size. default:200</td></tr>
<tr><th>-T (string)</th><td>VCF output tag. Default:"BIOMART"</td></tr>
<tr><th>-C (int)</th><td>column index (1-based) for chromosome . Optional.</td></tr>
<tr><th>-S (int)</th><td>column index (1-based) for start . Optional.</td></tr>
<tr><th>-E (int)</th><td>column index (1-based) for end . Optional.</td></tr>
<tr><th>-u (url)</th><td>biomart service url. default: http://www.biomart.org/biomart/martservice/result</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/vcfbiomart/VcfBiomart.java .
java

##Example

Let's annotate a VCF with the gene-ncbi/gene-start/gene-end/gene-ncbiGeneId .

From Ensembl, we've downloaded the following XML file:

```xml
<!DOCTYPE Query>
<Query  virtualSchemaName = "default" formatter = "TSV" header = "0" uniqueRows = "0" count = "" datasetConfigVersion = "0.6" >
			
	<Dataset name = "hsapiens_gene_ensembl" interface = "default" >
		<Attribute name = "chromosome_name" />
		<Attribute name = "start_position" />
		<Attribute name = "end_position" />
		<Attribute name = "entrezgene" />
	</Dataset>
</Query>
```
This file is used  as follow:

```bash
$  curl -s "https://raw.github.com/arq5x/gemini/master/test/test5.vep.snpeff.vcf" |\
  sed 's/chr//g' |\
 java -jar dist/vcfbiomart.jar -X mart.xml -T NCBIGENE  -C 1 -S 2 -E 3 |\
 grep NCBIGENE

##INFO=<ID=NCBIGENE,Number=.,Type=String,Description="Biomart query. Format:chromosome_name|start_position|end_position|entrezgene">
1	145273345	.	T	C	289.85	.	NCBIGENE=1|145209119|145291972|388677,1|145209145|145319796|	GT:AD:DP:GQ:PL	0/0:226,22:250:99:0,158,4259	0/1:224,24:250:5.77:6,0,5314	0/1:219,28:249:57.30:57,0,5027	0/1:215,34:250:99:269,0,3796
10	1142208	.	T	C	3404.30	.	NCBIGENE=10|1095478|1178237|22884	GT:AD:DP:GQ:PL	1/1:1,37:39:87.16:940,87,0	1/1:0,29:29:78.20:899,78,0	1/1:0,24:24:66.14:729,66,0	1/1:0,30:30:75.18:836,75,0
10	135210791	.	T	C	65.41	.	NCBIGENE=10|135204338|135233999|,10|135207598|135234811|92170	GT:AD:DP:GQ:PL	0/0:4,0:4:9:0,9,84	1/1:0,3:3:6.02:74,6,0	1/1:0,1:1:3.01:37,3,0	0/0:3,0:3:9.02:0,9,100
```
###XML attributes: @chrom/@start/@end.
By adding the attributes chrom=true, start=true end=true the column for chrom/start/end can be specified in the XML
```XML
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE Query>
<Query  virtualSchemaName = "default" formatter = "TSV" header = "0" uniqueRows = "0" count = "" datasetConfigVersion = "0.6" >
			
	<Dataset name = "hsapiens_gene_ensembl" interface = "default" >
		<Attribute name = "chromosome_name" chrom="true"/>
		<Attribute name = "start_position" start="true"/>
		<Attribute name = "end_position" end="true" />
		<Attribute name = "entrezgene" />
	</Dataset>
</Query>
```
```bash
$  curl -s "https://raw.github.com/arq5x/gemini/master/test/test5.vep.snpeff.vcf" |\
  sed 's/chr//g' |\
 java -jar dist/vcfbiomart.jar -X mart.xml -T NCBIGENE  |\
 grep NCBIGENE

##INFO=<ID=NCBIGENE,Number=.,Type=String,Description="Biomart query. Format:chromosome_name|start_position|end_position|entrezgene">
1	145273345	.	T	C	289.85	.	NCBIGENE=1|145209119|145291972|388677,1|145209145|145319796|	GT:AD:DP:GQ:PL	0/0:226,22:250:99:0,158,4259	0/1:224,24:250:5.77:6,0,5314	0/1:219,28:249:57.30:57,0,5027	0/1:215,34:250:99:269,0,3796
10	1142208	.	T	C	3404.30	.	NCBIGENE=10|1095478|1178237|22884	GT:AD:DP:GQ:PL	1/1:1,37:39:87.16:940,87,0	1/1:0,29:29:78.20:899,78,0	1/1:0,24:24:66.14:729,66,0	1/1:0,30:30:75.18:836,75,0
10	135210791	.	T	C	65.41	.	NCBIGENE=10|135204338|135233999|,10|135207598|135234811|92170	GT:AD:DP:GQ:PL	0/0:4,0:4:9:0,9,84	1/1:0,3:3:6.02:74,6,0	1/1:0,1:1:3.01:37,3,0	0/0:3,0:3:9.02:0,9,100
```
###Hiding columns: @visible=false
By adding the attribute visible=false, some columns can be removed from the result.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE Query>
<Query  virtualSchemaName = "default" formatter = "TSV" header = "0" uniqueRows = "0" count = "" datasetConfigVersion = "0.6" >
			
	<Dataset name = "hsapiens_gene_ensembl" interface = "default" >
		<Attribute name = "chromosome_name" chrom="true" visible="false"/>
		<Attribute name = "start_position" start="true" visible="false"/>
		<Attribute name = "end_position" end="true" visible="false"/>
		<Attribute name = "entrezgene" />
	</Dataset>
</Query>
```

```bash
$  curl -s "https://raw.github.com/arq5x/gemini/master/test/test5.vep.snpeff.vcf" |\
  sed 's/chr//g' |\
 java -jar dist/vcfbiomart.jar -X mart.xml -T NCBIGENE  |\
 grep NCBIGENE

##INFO=<ID=NCBIGENE,Number=.,Type=String,Description="Biomart query. Format:entrezgene">
1	145273345	.	T	C	289.85	.	NCBIGENE=388677	GT:AD:DP:GQ:PL	0/0:226,22:250:99:0,158,4259	0/1:224,24:250:5.77:6,0,5314	0/1:219,28:249:57.30:57,0,5027	0/1:215,34:250:99:269,0,3796
10	1142208	.	T	C	3404.30	.	NCBIGENE=22884	GT:AD:DP:GQ:PL	1/1:1,37:39:87.16:940,87,0	1/1:0,29:29:78.20:899,78,0	1/1:0,24:24:66.14:729,66,0	1/1:0,30:30:75.18:836,75,0
10	135210791	.	T	C	65.41	.	NCBIGENE=92170	GT:AD:DP:GQ:PL	0/0:4,0:4:9:0,9,84	1/1:0,3:3:6.02:74,6,0	1/1:0,1:1:3.01:37,3,0	0/0:3,0:3:9.02:0,9,100
```
if all the attributes are set to visible=false, the INFO is set to 'Flag'
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE Query>
<Query  virtualSchemaName = "default" formatter = "TSV" header = "0" uniqueRows = "0" count = "" datasetConfigVersion = "0.6" >
			
	<Dataset name = "hsapiens_gene_ensembl" interface = "default" >
		<Attribute name = "chromosome_name" chrom="true" visible="false"/>
		<Attribute name = "start_position" start="true" visible="false"/>
		<Attribute name = "end_position" end="true" visible="false"/>
		<Attribute name = "entrezgene" visible="false"/>
	</Dataset>
</Query>
```

```bash
$  curl -s "https://raw.github.com/arq5x/gemini/master/test/test5.vep.snpeff.vcf" |\
  sed 's/chr//g' |\
 java -jar dist/vcfbiomart.jar -X mart.xml -T NCBIGENE  |\
 grep NCBIGENE

##INFO=<ID=NCBIGENE,Number=0,Type=Flag,Description="Biomart query.">
1	145273345	.	T	C	289.85	.	NCBIGENE	GT:AD:DP:GQ:PL	0/0:226,22:250:99:0,158,4259	0/1:224,24:250:5.77:6,0,5314	0/1:219,28:249:57.30:57,0,5027	0/1:215,34:250:99:269,0,3796
10	1142208	.	T	C	3404.30	.	NCBIGENE	GT:AD:DP:GQ:PL	1/1:1,37:39:87.16:940,87,0	1/1:0,29:29:78.20:899,78,0	1/1:0,24:24:66.14:729,66,0	1/1:0,30:30:75.18:836,75,0
10	135210791	.	T	C	65.41	.	NCBIGENE	GT:AD:DP:GQ:PL	0/0:4,0:4:9:0,9,84	1/1:0,3:3:6.02:74,6,0	1/1:0,1:1:3.01:37,3,0	0/0:3,0:3:9.02:0,9,100
```

##See also

* 

##History

* Dec 2013: Creation

