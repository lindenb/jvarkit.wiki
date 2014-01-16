##Motivation

Finds JASPAR profiles in VCF ( http://jaspar.genereg.net/ )

##Compilation

See also [[Compilation]].

```bash
$  ant vcfjaspar
```

##Synopsis

```
$ java -jar dist/vcfjaspar.jar -J jaspar.pfm -R ref.fasta (stdin|file.vcf) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-J (uri)</th><td>jaspar PFM uri. required. example: http://jaspar.genereg.net/html/DOWNLOAD/JASPAR_CORE/pfm/nonredundant/pfm_vertebrates.txt </td></tr>
<tr><th>-R (fasta)</th><td>path to reference sequence indexed with picard. Required.</td></tr>
<tr><th>-f (0<ratio<1)</th><td>fraction of best score. default:0.95</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/jaspar/VcfJaspar.java

##Example

```bash

$ java -jar dist/vcfjaspar.jar  \
   -J jaspar.pfm \
   -R ref.fasta input.vcf.gz |\
grep -E '(JASPA|CHROM)' | cut -f 1-8


##INFO=<ID=JASPAR,Number=.,Type=String,Description="Jaspar pattern overlapping: Format: (Name|length|Score/1000|pos|strand)">
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO
21	16133900	.	G	A	999	.	AC1=1;AF1=0.0009901;DP=111730;DP4=55553,55260,56,71;FQ=999;JASPAR=(MA0007.1/Arnt::Ahr|6|957|16133899|+);MQ=50;PV4=0.18,1.5e-08,5.5e-107,1;RPB=6.741643e+00;VDB=4.316638e-01
21	16147540	.	G	A	999	.	AC1=2;AF1=0.00198;DP=134303;DP4=33057,100000,135,399;FQ=999;JASPAR=(MA0189.1/NFE2L1::MafG|6|986|16147540|-);MQ=50;PV4=0.8,0.01,0,1;RPB=1.275421e+01;VDB=5.201277e-01
21	16149050	.	G	A	999	.	AC1=1;AF1=0.0009901;DP=379132;DP4=184618,191640,225,217;FQ=999;JASPAR=(MA0003.1/Arnt::Ahr|6|957|16149045|-);MQ=49;PV4=0.45,7.9e-08,9.1e-178,1;RPB=8.890954e+00;VDB=9.818940e-11
21	16155525	.	G	A	145	.	AC1=1;AF1=0.0009901;DP=145035;DP4=81479,55899,197,36;FQ=145;JASPAR=(MA0589.1/KLF5|10|1000|16155525|+);MQ=49;PV4=1.2e-16,9.2e-71,4.3e-229,1;RPB=2.359170e+00;VDB=5.181676e-01
21	16156637	.	G	A	999	.	AC1=1;AF1=0.0009901;DP=319931;DP4=222355,92779,313,22;FQ=999;JASPAR=(MA0003.1/Arnt|6|1000|16156632|+);MQ=49;PV4=2.4e-25,2.9e-28,1.1e-171,1;RPB=1.627989e+01;VDB=7.589921e-21
21	16156868	.	G	A	131	.	AC1=2;AF1=0.002035;DP=12301;DP4=895,11327,1,14;FQ=131;JASPAR=(MA0461.1/Atoh1|8|979|16156866|+);MQ=49;PV4=1,0.26,0.00026,1;RPB=5.751797e+00;VDB=2.956324e-03
21	16158562	.	A	G	999	.	AC1=619;AF1=0.6129;DP=555112;DP4=158228,47130,256836,81463;FQ=999;JASPAR=(MA1089.1/NFE2L1::MafG|6|986|16158559|-);MQ=47;PV4=1.8e-21,0,0,1;RPB=-4.773974e+02;VDB=6.345308e-27

```

##See also

* [[GenomicJaspar]]
* http://www.biostars.org/p/90823/
* http://jaspar.genereg.net/

##History

* 2014: Creation

