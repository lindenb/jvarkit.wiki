(under development)
## Motivation
Save a BAM alignment as a PNG image.

## Options
<table>
<tr><th>Option</th><th>Description</th></tr>

<tr><td>-o</td><td>Image name.  Required. </td></tr>
<tr><td>-r (region)</td><td>restrict to that region (chr:start-end). REQUIRED</td></tr>
<tr><td>-N</td><td>print read Name</td></tr>
<tr><td>-R (File)</td><td>Indexex reference. Optional</td></tr>
<tr><td>-w (Integer)</td><td>image width. Optional</td></tr>
</table>

## Compilation

See also [[Compilation]]

```bash
$ make bam2raster
```
## History

*  2013-11-08 : moved to a more standard getopt.
*  2013-11-26 : fixed bug with soft clip 5'

## Example

```bash
java -jar dist/bam2raster.jar \
	-o ~/jeter.png \
        -r 2:17379500-17379550 \
        -R  human_g1k_v37.fasta \
        sample.bam
```
![ScreenShot](https://raw.github.com/lindenb/jvarkit/master/doc/bam2graphics.png)
