##Motivation

Download data from **EVS** http://evs.gs.washington.edu/EVS as a BED chrom/start/end/XML.

Note: Before indexing with tabix, you should perform a `sort| uniq` to remove duplicate data.

For later use, see [[VCFTabixml]].

## Compilation

see also [[Compilation]].

```bash
ant evs2bed
```

## Example
```bash
$ java  -jar dist/evs2bed.jar L=10 2> /dev/null | cut -c 1-100
1	69427	69428	<snpList><positionString>1:69428</positionString><chrPosition>69428</chrPosition><alle..
1	69475	69476	<snpList><positionString>1:69476</positionString><chrPosition>69476</chrPosition><alle..
1	69495	69496	<snpList><positionString>1:69496</positionString><chrPosition>69496</chrPosition><alle..
1	69510	69511	<snpList><positionString>1:69511</positionString><chrPosition>69511</chrPosition><alle..
```
##See also
* [[VCFTabixml]].
* [[Evs2Xml]]
* [[VcfResetEvs]]

##History

* 2015 : Creation

## License

the project is licensed under the MIT license.
