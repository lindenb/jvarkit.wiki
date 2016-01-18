##Motivation

make a bam file smaller by removing unwanted information see also https://www.biostars.org/p/173114/

##Compilation

See also [[Compilation]].

```bash
$  make biostar173114
```

##Synopsis

```
$ java -jar dist/biostar173114.jar  [options ] (stdin|file) 
```

## Options
    -formatout,--formatout <FORMAT>     output format : sam or bam.  if stdout
                                        is used. default: sam
    -h,--help                           show help (this screen)
    -M,--mapq <minMapQ>                 min mapQ. default: 30
    -o,--output <OUTPUT-FILE>           Output file. Default:stdout
    -version,--version                  show version and exit

## Example

```bash
$ java -jar dist/biostar173114.jar --formatout sam  my.bam  | samtools view -h | head -n 100

@HD	VN:1.5	GO:none	SO:coordinate
@SQ	SN:1	LN:249250621
@SQ	SN:2	LN:243199373
(...)
@SQ	SN:GL000192.1	LN:547496
R0	0	1	822010	55	51M	*	0	0	*	*
R1	16	1	822010	55	51M	*	0	0	*	*
R2	0	1	829084	60	87M13S	*	0	0	*	*
R3	0	1	829084	60	87M13S	*	0	0	*	*
R4	0	1	829084	60	87M13S	*	0	0	*	*
R5	16	1	829122	59	48M36D52M	*	0	0	*	*
R6	16	1	829122	59	48M36D52M	*	0	0	*	*
R7	16	1	829122	59	48M36D52M	*	0	0	*	*
R8	0	1	848195	46	19S20M3S	*	0	0	*	*
R9	16	1	848195	46	19S20M3S	*	0	0	*	*
Ra	0	1	908830	60	47M	*	0	0	*	*
Rb	16	1	908830	60	47M	*	0	0	*	*
Rc	0	1	922930	60	100M	*	0	0	*	*
Rd	0	1	922930	60	100M	*	0	0	*	*
Re	0	1	922930	60	100M	*	0	0	*	*
```


##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/biostar/Biostar173114.java


## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues
- Source Code: http://github.com/lindenb/jvarkit

## Example




##History

* 2016 : Creation

## License

The project is licensed under the MIT license.

